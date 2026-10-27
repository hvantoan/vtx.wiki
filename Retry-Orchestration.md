# Điều phối thử lại và lỗi có giới hạn (Retry Orchestration) — VTX-11

> **Mốc:** VTX-11 · **Trạng thái:** Bản nháp để triển khai (làn thiết kế C) · **Nguồn:** [docs/design/vtx-11-retry-orchestration.md](https://github.com/hvantoan/vtx/blob/main/docs/design/vtx-11-retry-orchestration.md)

## Tổng quan

FR-ERR-001 yêu cầu các thất bại phải được thử lại trong một policy có giới hạn, không bao giờ lặp vô hạn và phải kết thúc kèm bằng chứng. Máy trạng thái của VTX-3 đã cung cấp *phần cơ học* (`schedule_retry`, `retry_due`, `fail`, `cancel`, `block`, `resume`). VTX-11 bổ sung **lớp policy** quyết định *có* thử lại hay không và *khi nào* các động từ đó được phát: phân loại, ngân sách, lập lịch, phục hồi sau crash và phanh tay cho người vận hành.

Không có gì trong cột mốc này thêm một động từ hay một trạng thái — đây là việc điều phối *xung quanh* cỗ máy sẵn có, nhờ đó bảng contract trạng thái giữ nguyên. Mọi quyết định đều được thực thi qua `RegistryService` với actor `policy`, nên CAS, lease fencing và kiểm toán vẫn áp dụng.

## Phạm vi / Yêu cầu

| Mối quan tâm | Phản hồi thiết kế |
|---|---|
| Phân loại | Mọi thất bại quan sát được ánh xạ sang một `FailureClass` bằng **hàm thuần** của lỗi + ngữ cảnh lượt chạy — không bao giờ gọi LLM |
| Ngân sách | `vtx-retry-policy/v1` có phiên bản giới hạn số lần thử cho mỗi lượt chạy; cạn ngân sách hoặc lớp không thể thử lại dẫn tới `fail` → `failed` kết thúc với toàn bộ chuỗi `task_run_events` làm bằng chứng |
| Lập lịch | `retry_due_at = now + backoff(attempt)` — lũy thừa kèm jitter, thay cho độ trễ cố định tạm thời của VTX-3 |
| Phục hồi | Một sweeper đối soát các lượt chạy chưa kết thúc có lease hết hạn (worker crash, E2E-03) về `retry_wait` hoặc `blocked`, luôn kèm một dòng kiểm toán |
| Blocked/resume | `blocked` là trạng thái cần con người chú ý; chỉ `operator` được `resume`, và nó nhắm tới `resume_state` đã lưu |

| SRS ID | Yêu cầu | Phản hồi thiết kế |
|---|---|---|
| FR-ERR-001 | Thử lại có giới hạn, thất bại kết thúc + bằng chứng | `RetryPolicy` giới hạn số lần thử (mặc định `max_attempts=3`); cạn ngân sách/không thể thử lại ⇒ `fail` kèm `error_code` + metadata `retry_policy_version`, `failure_class`, `attempts_used` |
| FR-REG-006 | `blocked`/`retry_wait` có thể resume; failed/cancelled/completed là kết thúc | Các đường resume không đổi; policy chỉ *chọn* trong số các động từ sẵn có |
| FR-EVT-002 | Claim có giới hạn, backoff, dead letter, redrive có kiểm toán | Thêm endpoint redrive; redrive xóa `dead_lettered_at` và ghi một dòng `delivery_redrives` |
| FR-EVT-003 | ACK sau khi consumer commit; crash ⇒ replay không tạo hiệu ứng trùng | Không đổi; việc gửi lại kích hoạt logic thử lại, `inbox_consumptions` hấp thụ các bản trùng |
| FR-SCH-002/004 | Worker cũ bị fencing; phục hồi sau crash với quyền sở hữu rõ ràng | Sweeper chỉ lập lịch chuyển trạng thái; `domain.Evaluate` vẫn thực thi lease/epoch fencing |
| FR-UI-003 | Thao tác thay đổi của người vận hành cần principal đã xác thực + kiểm toán | Redrive/resume yêu cầu `operator`; đường chuyển trạng thái kiểm toán actor/reason/correlation |
| NFR-REL-001 | Replay an toàn | Mọi quyết định thử lại đều đi qua `TransitionRun` (một transaction); sweeper idempotent nhờ vị từ + CAS |
| NFR-CON-001 | Nhiều bên ghi đồng thời ⇒ một commit | Cuộc đua giữa sweeper và orchestrator được giải quyết bằng `stale_version` |
| NFR-AUD-001 | Truy vết, không chứa bí mật | `failure_class`, `retry_policy_version`, `attempt`, `backoff_ms`, `next_due_at` nằm trong metadata sự kiện; `error_message` được làm sạch |
| NFR-OPS-001 | Thử lại/DLQ quan sát được | `retry_wait` truy vấn được theo `retry_due_at`; độ sâu DLQ qua `OutboxLag`; `delivery_redrives` phơi bày lịch sử redrive |
| UC-06 | Hành trình thử lại/hủy/phục hồi sau crash | Mọi nhánh được ánh xạ tới actor + động từ + đường policy |

## Thiết kế

### Mô hình dữ liệu (migration `00013_ops.sql`)

```sql
ALTER TABLE task_runs ADD COLUMN IF NOT EXISTS failure_class TEXT;
ALTER TABLE task_runs ADD COLUMN IF NOT EXISTS retry_policy_version TEXT;

CREATE TABLE IF NOT EXISTS delivery_redrives (
    redrive_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    outbox_event_id UUID NOT NULL,      -- no FK: retention must not cascade
    consumer_name VARCHAR(64) NOT NULL,
    actor VARCHAR(64) NOT NULL, actor_type TEXT NOT NULL DEFAULT 'human',
    reason TEXT NOT NULL, correlation_id VARCHAR(128),
    redriven_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_task_runs_recovery ON task_runs (lease_expires_at)
    WHERE state NOT IN ('completed', 'failed', 'cancelled');
```

Các cột `failure_class` / `retry_policy_version` tồn tại để các truy vấn vận hành ("mọi lượt chạy thất bại với `lease_lost`") trở nên rẻ; các giá trị này cũng đi kèm metadata kiểm toán. `task_run_events` không đổi — các khóa quy ước là `failure_class`, `retry_policy_version`, `backoff_ms`, `attempts_used`, `attempts_max`, `resume_state`.

`delivery_redrives` là sổ ghi phía gửi; `operator_audit_log` của dashboard (cùng migration) là kiểm toán phía người vận hành cho cùng hành động. Một transaction redrive ghi **cả hai** dòng và phát `outbox.delivery_redriven.v1`.

### Phân loại thất bại

| Lớp | Ý nghĩa | Cách xử lý |
|---|---|---|
| `agent_crashed` | tiến trình chết / timeout | retry |
| `lease_lost` | phát hiện fence cũ | retry |
| `worktree_lost` | hỏng filesystem | retry sau khi cấp phát lại |
| `infra_transient` | sự cố tạm thời của DB/mạng | retry |
| `evidence_pending` | bằng chứng cổng chưa tới | retry (dùng chung ngân sách toàn cục) |
| `verification_failed` | test đỏ | fail |
| `qa_verdict_fail` | QA đánh giá không đạt | fail |
| `gate_fail` | điều kiện cổng bắt buộc không thỏa | fail |
| `non_retryable` | vi phạm policy, payload độc | block |
| `operator_blocked` | đỗ lại cho con người, không phải thất bại | block |

### Policy và các cổng giao tiếp (`internal/retry`)

`RetryPolicy` (nạp từ config, được chụp snapshot vào lượt chạy tại lần `schedule_retry` đầu tiên để kiểm toán ổn định): `Version='v1'`, `MaxAttempts=3`, `BaseDelay=30s`, `MaxDelay=10m`, `BackoffFactor=2.0`, `JitterFrac=0.2`, cùng một `ClassAction map[FailureClass]Disposition` trong đó `Disposition ∈ {retry, fail, block}`.

- `RetryService.Decide(run, cause, cls)` — quyết định thuần trả về `{action, retry_due_at, failure_class, policy_version, reason}`; bên gọi thực thi nó qua `RegistryService`.
- `RetryService.DueForRetry(limit)` — các lượt chạy `retry_wait` có `retry_due_at <= now`.
- `RetryService.ExpiredLeaseRuns(limit)` — các lượt chạy chưa kết thúc có `lease_expires_at < now`.
- `Classifier.Classify(err, run) FailureClass` — ánh xạ thuần.
- `RetryStore`: `ListRetryWaitDue`, `ListExpiredLease`, `RedriveDelivery` (một transaction: xóa các trường DLQ + chèn `delivery_redrives`).

Quyết định được chuyển thành một `TransitionCommand` với actor `policy` và `expected_version` lấy từ lượt chạy đã khóa.

### Backoff

```
delay(n) = min(MaxDelay, BaseDelay * BackoffFactor^(n-1)) * (1 ± JitterFrac)
attempt:  incremented by the existing schedule_retry plan
budget:   allow schedule_retry while run.attempt < MaxAttempts
```

Với `MaxAttempts=3`, thất bại ở lần thử thứ 3 là kết thúc. Khi `fail`, `error_code` là `retry_budget_exhausted` hoặc tên lớp; chuỗi `task_run_events` **chính là** vệt bằng chứng — không thêm log song song. Jitter chỉ là đầu vào không tất định cho việc lập lịch: độ trễ được tính và lưu, rồi đọc lại, nên tính tất định của Temporal không bị ảnh hưởng.

### Truyền tải

| Phương thức | Đường dẫn | Principal | Mục đích |
|---|---|---|---|
| POST | `/api/v1/operator/outbox/dlq/{outbox_id}/redrive` | `operator` | Redrive DLQ có kiểm toán → `delivery_redrives` |
| GET | `/internal/v1/runs?state=retry_wait,blocked` | `operator` | Danh sách phân loại cho dashboard |
| POST | `/internal/v1/runs/{id}/block` · `/resume` · `/cancel` | `operator` | Các động từ chuyển trạng thái sẵn có — liệt kê cho đầy đủ, không có endpoint mới |

## Luồng xử lý

```mermaid
stateDiagram-v2
    [*] --> Stage
    Stage --> retry_wait: schedule_retry (policy)<br/>resume_state=Stage, attempt+1
    retry_wait --> Stage: retry_due (scheduler/policy) khi đến hạn
    Stage --> failed: fail (cạn ngân sách hoặc lỗi chức năng)
    Stage --> blocked: block (non_retryable / poison)
    blocked --> Stage: resume (chỉ operator)
    Stage --> cancelled: cancel (operator, kết thúc)
    expired_lease --> retry_wait: sweeper (lease_lost)
    expired_lease --> blocked: sweeper (theo lớp)
```

| Kích hoạt | Đường | Actor | Ghi chú |
|---|---|---|---|
| Stage thất bại, có thể thử lại, còn ngân sách | `X --schedule_retry--> retry_wait` | `policy` | `resume_state=X`, `attempt+1`, backoff |
| `retry_due_at` đã tới | `retry_wait --retry_due--> X` | `scheduler`/`policy` | sweeper của VTX-5 hoặc driver trong tiến trình |
| Cạn ngân sách | `X --fail--> failed` | `policy` | `error_code=retry_budget_exhausted` |
| Thất bại chức năng | `X --fail--> failed` | `policy` | Các dòng phán quyết/quyết định đã được lưu |
| Không thể thử lại / độc | `X --block--> blocked` | `policy` | Người vận hành phân loại |
| Worker crash (lease hết hạn) | sweeper → `schedule_retry` (`lease_lost`) hoặc `block` | `policy` | Worker cũ không thể ghi (FR-SCH-002) |
| Người vận hành hủy | `X --cancel--> cancelled` | `operator` | Kết thúc; không bao giờ hồi sinh |

Tính toàn vẹn của `resume_state` (bắt buộc và được kiểm tra trạng thái đỗ) vẫn thuộc về `domain.Evaluate`. Một lượt chạy `retry_wait` quay lại stage đã đỗ, nên ví dụ một lần vào lại `qa` cần phán quyết mới cho lần thử hiện tại (khóa của VTX-9).

## Ghi chú vận hành / Xử lý lỗi

- **Sweeper idempotent.** Cả hai đợt quét đều chọn theo vị từ và hành động qua `TransitionRun` với `expected_version`. Hai replica đua nhau ⇒ một bên thắng CAS, bên kia nhận `stale_version` và bỏ qua.
- **Crash giữa lúc ra quyết định.** `Decide` là thuần và được thực thi trong transaction chuyển trạng thái duy nhất; crash trước transaction để lượt chạy nguyên vẹn và đợt quét sau sẽ thử lại. Không tồn tại trạng thái "đỗ một nửa".
- **Ngữ nghĩa DLQ.** Dispatcher đưa vào dead letter sau `MaxAttempts`. Redrive xóa `dead_lettered_at`/`dead_letter_reason` và chèn `delivery_redrives` trong một transaction; redrive **không** xóa lịch sử DLQ — `attempt` và các `dead_letter_*` trước đó vẫn hiển thị qua các dòng redrive. Lần redrive thứ hai không có tác dụng.
- **Không mất mát âm thầm.** Mọi kết cục hoặc là một chuyển trạng thái có kiểm toán, hoặc là một lần bỏ qua được ghi log và đo đếm (`metric=retry_sweep_skip`, lý do). Các lượt chạy kết thúc bị loại bởi vị từ của partial index và `IsTerminal()`.
- **Phân quyền redrive.** Yêu cầu principal operator; actor/reason/correlation được kiểm toán ở cả `delivery_redrives` và `operator_audit_log`.

Ma trận kiểm thử (rút gọn): RT-01 ánh xạ của classifier, RT-02 giới hạn backoff và jitter ±20%, RT-03 retry vs fail tại biên ngân sách, RT-04 poison → block, RT-05 `retry_due` trước hạn ⇒ `invalid_transition`, RT-06 sweeper bỏ qua các lượt chạy kết thúc, RT-07 hai replica ⇒ một commit, RT-08 chuỗi kiểm toán khi cạn ngân sách, RT-09 tính idempotent của redrive, RT-10 actor policy không thể `resume`, RT-11 phục hồi khi worker bị kill trên staging, RT-12 QA-fail kết thúc không có Draft PR.

## Hạng mục mở

| ID | Quyết định | Trạng thái |
|---|---|---|
| D-11.1 | Mặc định `MaxAttempts=3`, `BaseDelay=30s`, `MaxDelay=10m`, factor 2, jitter ±20%, policy id `vtx-retry-policy/v1` được đóng dấu lên lượt chạy + kiểm toán | DECIDED (recommended) |
| D-11.2 | **Thử lại lùi** (ví dụ QA-fail → chạy lại `coding`) cần trường `RetryTarget` trên `schedule_retry` — một sửa đổi domain của VTX-3 | **STAKEHOLDER** — phương án MVP: các thất bại chức năng kết thúc và việc vào lại diễn ra qua một intent Jira mới (lượt chạy mới, FR-REG-004); giữ máy trạng thái là một DAG |
| D-11.3 | Sweeper phục hồi là một vòng lặp trong tiến trình với claim kiểu `SKIP LOCKED`, không phải Temporal activity | DECIDED (recommended) |
| D-11.4 | `non_retryable`/poison ⇒ `block` thay vì `fail` ngay lập tức | DECIDED (recommended) — giữ bằng chứng để điều tra |
| D-11.5 | Các lần thử lại `evidence_pending` dùng chung `MaxAttempts` toàn cục của lượt chạy (không có ngân sách con riêng) | DECIDED — kiểm toán đơn giản hơn; một giới hạn riêng có thể trở thành mục trong policy-map sau này |
| D-11.6 | Ai được phép `retry_due`: `scheduler` và `policy`; vị trí sweeper là chi tiết triển khai | DECIDED — contract không đổi |
| D-11.7 | `cancel` chỉ dành cho operator/policy và là kết thúc; không có đường hồi sinh | DECIDED — nhắc lại để không làn nào thêm đường đó |

## Liên quan

- [Trang chủ](Home)
- [Cổng chất lượng](Quality-Gate) — nguồn của các lớp `evidence_pending` / `gate_fail`
- [Draft PR](Draft-PR) — dùng cùng ngữ nghĩa ngân sách thử lại cho các lỗi GitHub
- [Bộ lập lịch](Scheduler) — sweeper và driver `retry_due`
- [Sổ đăng ký tác vụ](Task-Registry) — các động từ chuyển trạng thái, CAS, lease fencing
- [Bảng điều khiển](Dashboard) — danh sách phân loại, UI redrive DLQ
- [Tiện ích mở rộng Orchestrator](Orchestrator-Extension)
