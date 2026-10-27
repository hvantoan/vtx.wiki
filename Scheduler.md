# Lập lịch (Scheduler) — Admission, lease và thăng hạng bị hoãn

> **Mốc:** VTX-5 · **Trạng thái:** Bản nháp để triển khai (làn thiết kế A, coordinator viết) · **Nguồn:** [docs/design/vtx-5-scheduler.md](https://github.com/hvantoan/vtx/blob/main/docs/design/vtx-5-scheduler.md)

## Tổng quan

VTX-5 biến scheduler actor vốn chỉ là hợp đồng ở VTX-3 thành một thành phần đang chạy thực sự. Nó quyết định **ai được giữ một slot lập trình**: kết nạp (admission) các lượt chạy `queued` theo thứ tự FIFO dưới một giới hạn cứng là **ba lượt thực thi lập trình đồng thời**, cấp và gia hạn lease có fencing, thăng hạng các intent bị hoãn khi có slot trống, và phục hồi những lượt chạy mà worker đã chết.

Scheduler **không** cấp phát worktree (việc đó do `WorktreeService` của VTX-4 làm bên trong `preparing`), không chạy agent (VTX-7), và không đánh giá bằng chứng (VTX-9/10). Nó chỉ sở hữu admission, vòng đời lease, việc thăng hạng intent bị hoãn, và phục hồi.

## Phạm vi / Yêu cầu

| SRS ID | Yêu cầu (diễn giải) | Quyết định thiết kế |
|---|---|---|
| FR-SCH-001 | Kết nạp ≤3 tác vụ lập trình; công bố chính sách tràn | Sổ cái slot sống được suy ra từ `task_runs`; giới hạn được thực thi trong cơ sở dữ liệu dưới `pg_advisory_xact_lock`, không dùng bộ đếm trong bộ nhớ. Các lượt chạy vượt giới hạn vẫn ở `queued` (FIFO); chính sách được công bố qua `GET /operator/overview.admission`. |
| FR-SCH-002 | Chủ sở hữu lease, epoch đơn điệu tăng, hết hạn, gia hạn; worker cũ bị fencing | Dùng lại nguyên văn các truy vấn của VTX-4: `AcquireRunLease` (CAS tăng epoch), `RenewRunLease` (owner+epoch+chưa hết hạn), `ReleaseRunLease`. Mọi lệnh gọi thay đổi trạng thái đều mang `expected_lease_epoch`. |
| FR-SCH-003 | Worktree riêng cho mỗi lượt chạy; không dùng lại giữa các lượt | Việc cấp phát diễn ra bên trong `preparing` qua `WorktreeService.Allocate(runID)`; scheduler chỉ kích hoạt `begin`. Các bảo đảm cách ly vẫn thuộc VTX-4. |
| FR-SCH-004 | Phục hồi sau sự cố vẫn rõ quyền sở hữu; dọn dẹp không bao giờ giải phóng worktree đang có lease sống | `RecoverySweeper` chặn các lượt chạy có lease hết hạn với `error_code=lease_lost`; slot vẫn bị tính cho tới khi xác nhận đã dừng. |
| FR-REG-004 | Mỗi task có ≥1 lượt chạy đã kết nạp và chưa kết thúc; intent được hoãn một cách bền vững | `DeferredPromoter` rút `deferred_intents` theo FIFO cho các task không còn lượt chạy hoạt động, đánh dấu intent là `admitted`, và tạo một lượt chạy `queued` mới trong cùng một transaction. |
| FR-REG-005 | CAS + phân quyền actor + lease fencing trên mọi bước chuyển | Mọi thay đổi đi qua `RegistryTransitioner.TransitionRun` với `expected_version`, `expected_lease_epoch`, và actor `scheduler` cho `begin`/`retry_due`. |
| FR-EVT-001/004 | Định tuyến consumer theo `event_type`; không có ACK ma | Một `Dispatcher` consumer thứ hai tên `scheduler` tiêu thụ `task_run.created.v1` và `task_run.state_changed.v1`; consumer của registry không bao giờ ACK các sự kiện này. |
| UC-03 | Lượt chạy được kết nạp hoặc hoãn tuỳ năng lực | `admitted` hay `deferred` được quyết định lúc tiếp nhận (VTX-3); VTX-5 quyết định riêng `queued → preparing` dựa trên slot còn trống. Hai cổng, cả hai đều bền vững. |
| UC-06 | Sự cố không làm mất trạng thái; lease cũ bị từ chối | Admission là một transaction duy nhất; sự cố giữa transaction để lượt chạy ở `queued` và nó sẽ được chọn lại ở nhịp kế tiếp. |
| NFR-CON-001 | ≥2 tiến trình ghi, đúng một tiến trình thắng | Advisory lock tuần tự hoá phép tính slot; CAS trên `task_runs.version` là lớp phòng vệ thứ hai. |
| NFR-OPS-001 | Quan sát được admission và độ trễ | `task_run.admitted.v1` mang `live_slots`; `worker_heartbeats` cung cấp dữ liệu cho `/operator/workers`. |
| NFR-AUD-001 | Truy vết được actor và lý do | Các dòng `task_run_events` mang actor `scheduler`/`policy` và `correlation_id` được lan truyền; `run.lease_lost.v1` ghi lại bằng chứng fencing. |

## Thiết kế

### Mô hình dữ liệu

Bảng mới duy nhất là `worker_heartbeats`. Sổ cái admission được **suy ra** từ `task_runs`, nên không có nguồn sự thật thứ hai cần đối chiếu.

| Cột | Kiểu | Ghi chú |
|---|---|---|
| `worker_id` | `TEXT` | ví dụ `scheduler-01`, `agent-host-<run>` |
| `worker_kind` | `TEXT` | `temporal`, `dispatcher`, `scheduler`, `agent_host`, `sweeper` |
| `run_id` | `UUID` | Chỉ các dòng agent-host; `ON DELETE SET NULL` |
| `queue` | `TEXT` | Tên hàng đợi, nếu có |
| `active_runs` | `INT` | Trường báo cáo, mặc định 0 |
| `last_beat_at` | `TIMESTAMPTZ` | Mốc để đánh giá độ tươi |
| `metadata` | `JSONB` | Phiên bản, host, pid, ghi chú về năng lực |
| `started_at` | `TIMESTAMPTZ` | Thời điểm tiến trình khởi động |
| PK | `(worker_id, worker_kind)` | Một host có thể chạy nhiều loại worker |

Một worker được coi là **`up`** khi `now() - last_beat_at < 3 × beat interval` (mặc định 15 giây). Trạng thái được tính tại thời điểm đọc — không có cột trạng thái ("đo được, không hardcode").

### Truy vấn (`db/queries/scheduler.sql`)

| Truy vấn | Mục đích |
|---|---|
| `ListQueuedRunsForAdmission` | Lấy ứng viên `queued` theo FIFO sắp xếp theo `created_at, run_id`, `LIMIT n FOR UPDATE SKIP LOCKED` để các replica lấy được các lượt chạy khác nhau. |
| `CountLiveAdmissionSlots` | Đếm các lượt chạy chưa kết thúc ở `preparing`/`coding`, các lượt có `lease_expires_at > now`, hoặc `blocked` với `error_code='lease_lost'`. |
| `ListExpiredLeaseRuns` | Đầu vào cho RecoverySweeper: các lượt chạy chưa kết thúc có lease đã hết hạn. |
| `ClaimDeferredForTask` | Chuyển intent đầu FIFO `pending_deferred` sang `admitted` và trả về intent đó. |
| `UpsertWorkerHeartbeat` | Làm mới `last_beat_at`, `run_id` và metadata của một worker. |

### Bố cục package và các cổng (ports)

```
internal/scheduler/
  scheduler.go   // SchedulerService: main loop + admission path
  admission.go   // AdmissionLedger + Admit() tx (slot check → lease → begin)
  promotion.go   // DeferredPromoter: drain FIFO on terminal transition
  heartbeat.go   // Heartbeat writer + staleness reader
  sweeper.go     // RecoverySweeper: expired leases → block via policy actor
  ports.go       // SchedulerStore interfaces
```

`SchedulerStore` cung cấp `ListQueuedRunsForAdmission`, `CountLiveAdmissionSlots`, `AcquireRunLease`, `TransitionRun`, `ListExpiredLeaseRuns`, `ClaimDeferredForTask`, `HasActiveRunForTask`, `CreateRunForIntent`, và `UpsertWorkerHeartbeat`. Mọi lệnh gọi admission và thăng hạng đều chạy trong một `pgx.Tx` duy nhất, đúng kỷ luật ranh giới transaction của VTX-3/4.

### Mô hình kích hoạt

- **Đường nhanh hướng sự kiện** — consumer dispatcher `scheduler` phản ứng với `task_run.created.v1` (lượt chạy queued mới → thử kết nạp) và `task_run.state_changed.v1` (chuyển sang trạng thái kết thúc → thăng hạng intent bị hoãn, rồi thử kết nạp).
- **Dự phòng theo nhịp** — `SCHEDULER_TICK` (mặc định 5 giây) quét lại đúng hai quy trình trên. Sự kiện chỉ là tối ưu độ trễ, không bao giờ là đầu vào cho tính đúng đắn.
- **Heartbeat** — mỗi replica scheduler ghi một heartbeat `scheduler` mỗi `BEAT_INTERVAL` (15 giây); heartbeat `agent_host` do VTX-7 ghi, khoá theo `run_id`.

### Transaction admission (bất biến ≤3)

```mermaid
sequenceDiagram
    participant D as Dispatcher (consumer scheduler)
    participant S as Scheduler replica
    participant DB as PostgreSQL
    D->>S: task_run.created.v1 / tick
    S->>DB: BEGIN
    S->>DB: pg_advisory_xact_lock(hashtext('vtx-admission'))
    S->>DB: CountLiveAdmissionSlots()
    alt live < 3
        S->>DB: ListQueuedRunsForAdmission(3 - live) FOR UPDATE SKIP LOCKED
        S->>DB: AcquireRunLease(owner=scheduler-<id>, ttl=120s)
        S->>DB: TransitionRun(begin → preparing, expected_lease_epoch)
        S->>DB: emit task_run.admitted.v1 {run_id, lease_epoch, live_slots}
    end
    S->>DB: COMMIT
```

Thứ tự là yếu tố then chốt: `begin` yêu cầu phải có lease, nên **việc cấp lease đứng trước bước chuyển trạng thái trong cùng transaction**. `pg_advisory_xact_lock` làm cho phép đếm + cấp lease trở nên nguyên tử giữa các replica; `SKIP LOCKED` bảo đảm hai replica không tranh nhau cùng một lượt chạy.

### Chính sách lease

| Tham số | Mặc định | Ghi chú |
|---|---|---|
| `LEASE_TTL` | 120 giây | Được cấp khi admission; host VTX-7 gia hạn mỗi 15 giây trong quá trình thực thi. |
| `BEAT_INTERVAL` | 15 giây | Nhịp heartbeat của scheduler và agent-host; `up` = thời gian từ heartbeat cuối < 3× khoảng nhịp. |
| Gia hạn | 15 giây | Giữ lease còn sống trong suốt thời gian agent chạy. |
| Giải phóng | owner+epoch | Các bước chuyển sang trạng thái kết thúc hoặc bị chặn giải phóng qua `ReleaseRunLease`. |

Việc từ chối lease cũ mang tính cấu trúc chứ không phải logic mới: `RenewRunLease` trả về không dòng nào khi sai owner/epoch/lease đã hết hạn, và các lệnh `TransitionRun` phía sau đều mang `expected_lease_epoch`. VTX-5 chỉ đơn giản là nơi ghi đầu tiên *cấp* lease — trước đó VTX-4 chỉ cấp lease bên trong bước cấp phát worktree.

### Thăng hạng intent bị hoãn

Khi một lượt chạy rời khỏi tập hoạt động, promoter kiểm tra `HasActiveRunForTask`; nếu không còn lượt chạy hoạt động nào, nó nhận intent đầu FIFO (`ClaimDeferredForTask`), tạo một lượt chạy `queued` **mới** cho intent đó (`CreateRunForIntent`), và phát `task_run.created.v1` cùng `deferred_intent.promoted.v1`. Lượt chạy cũ vẫn là lịch sử đã kết thúc. `deferred_intents.admitted` đánh dấu việc đã tiêu thụ, và biên nhận inbox bảo đảm intent chỉ có một hiệu ứng được lưu bền vững.

### Kiểm tra điều kiện trước khi kết nạp

`SCHEDULER_JIRA_GUARD` (mặc định `off`) là một kiểm tra trước admission được điều khiển bằng cấu hình. Khi bật `on`, admission gọi `IssueFetcher.FetchIssue` và bỏ qua lượt chạy (để nguyên ở `queued`) nếu issue không còn đủ điều kiện hoặc một liên kết `blocked by` chưa được giải quyết — "không đọc được Jira ⇒ không kết nạp". Mặc định là `off` vì khả năng kết nối Jira trong mạng của MVP vẫn là một quyết định chưa chốt (OD-01); cờ này biến việc kiểm tra thành lựa chọn của môi trường triển khai thay vì hành vi ẩn.

## Luồng xử lý

```mermaid
flowchart TD
    A[có lượt chạy queued] --> B{số slot sống < 3?}
    B -- no --> C[giữ nguyên queued, FIFO]
    B -- yes --> D[khoá + đếm dưới advisory lock]
    D --> E{đủ điều kiện?}
    E -- no --> C
    E -- yes --> F[AcquireRunLease epoch++]
    F --> G[TransitionRun begin → preparing]
    G --> H[phát task_run.admitted.v1 + kiểm toán]
    H --> I[preparing: cấp phát worktree trong VTX-4]
    I --> J[orchestrator chuyển → coding]
    J --> K{đã kết thúc?}
    K -- yes --> L[thăng hạng intent bị hoãn theo FIFO]
    L --> A
```

### Tương tác với máy trạng thái

| Bước | Actor | Ghi chú |
|---|---|---|
| `queued --begin--> preparing` | `scheduler` | Chỉ bên trong transaction admission, sau khi đã cấp lease. |
| `preparing --advance--> coding` | `orchestrator` | Được mở hoạt động nhờ mức sẵn sàng của VTX-6/8, không phải VTX-5. |
| `* --schedule_retry--> retry_wait` | `policy` | Ngân sách là quyết định của VTX-11. |
| `retry_wait --retry_due--> resume` | `scheduler`, `policy` | Scheduler quét các dòng có `retry_due_at <= now` ở mỗi nhịp. |
| `* --block--> blocked` | `operator`, `policy` | Sweeper dùng `policy` khi mất lease; người vận hành thao tác qua dashboard. |
| `* --cancel/fail--> terminal` | `operator`, `policy` | Các trạng thái kết thúc không bao giờ được tính vào giới hạn. |

### Hạch toán slot

Một slot được giữ từ lúc cấp lease cho tới khi lượt chạy ở trạng thái kết thúc **và** agent lập trình được xác nhận đã dừng. Trạng thái `blocked` với `error_code='lease_lost'` vẫn tiếp tục được tính, vì agent có thể vẫn đang chạy — cách hiểu thận trọng của FR-SCH-004. Lệnh `cancel` của người vận hành hoặc sự kiện xác nhận agent đã thoát từ VTX-7 sẽ giải phóng slot.

Các giai đoạn phía sau (`verifying`, `qa`, `quality_gate`, `pr_draft`) vẫn giữ lease để fencing, nhưng đặc tả này **thu hẹp** quy tắc "chỉ giai đoạn coding chiếm slot" trong khuyến nghị trước đó, vì an toàn cho MVP: bất kỳ lượt chạy chưa kết thúc nào còn lease sống đều được tính, nên giới hạn là mức trần cho *các lượt thực thi đường ống đồng thời*. Cờ STAKEHOLDER S-5.1 ghi lại phương án nới lỏng hơn là chỉ tính giai đoạn coding.

## Ghi chú vận hành / Xử lý sự cố

| Sự cố | Cách xử lý |
|---|---|
| Transaction admission sự cố giữa lúc commit | Rollback để lượt chạy ở `queued`; nhịp kế tiếp kết nạp lại. Việc tăng lease/epoch nằm trong transaction nên phát lại vẫn idempotent. |
| Replica scheduler bị chết | `SKIP LOCKED` giải phóng các ứng viên; heartbeat trở nên cũ nên `/operator/workers` hiển thị `down`; replica khác tiếp tục. |
| Worker agent chết giữa lúc coding | Lease hết hạn → sweeper chặn lượt chạy (`policy`, `lease_lost`) và phát `run.lease_lost.v1`; slot vẫn bị giữ cho tới khi người vận hành huỷ hoặc có xác nhận agent đã thoát. |
| `retry_due_at` đã đến hạn | Sweeper gọi `TransitionRun(retry_due, actor=scheduler)` và khôi phục về `resume_state`. |
| Sự cố khi thăng hạng intent bị hoãn | Việc nhận intent và tạo lượt chạy dùng chung một transaction; phát lại không nhận lại gì vì `disposition` đã được lật bên trong transaction đó. |
| Ứng viên độc hại/lỗi | Không thử lại một cách âm thầm: lượt chạy vẫn ở `queued`, lỗi được ghi log kèm `correlation_id`, và ba lần kết nạp thất bại liên tiếp sẽ chặn lượt chạy với `error_code=admission_failed` (có giới hạn theo FR-ERR-001). |

## Ma trận kiểm thử

| ID | Kịch bản | Loại |
|---|---|---|
| SCH-01 | 5 lượt chạy queued ⇒ đúng 3 được kết nạp, 2 vẫn queued, `live_slots=3` | pgx integration |
| SCH-02 | Hai replica tranh nhau 6 lượt chạy ⇒ số slot sống không bao giờ > 3, không trùng `task_run_events.version` | 2-process integration |
| SCH-03 | `begin` không có lease ⇒ `ErrStaleLease`; có lease ⇒ `preparing` | unit |
| SCH-04 | Worker cũ gia hạn/chuyển trạng thái ở epoch cũ ⇒ không dòng nào / `ErrStaleLease` | integration |
| SCH-05 | Lease hết hạn ⇒ sweeper chặn, sự kiện được phát, slot vẫn được tính | integration |
| SCH-06 | Có lượt chạy hoạt động + intent mới ⇒ bị hoãn; khi hoàn tất, promoter tạo lượt chạy queued mới theo FIFO | integration |
| SCH-07 | Kill giữa lúc admission ⇒ lượt chạy `queued`, không có lease hay sự kiện dở dang | fault injection |
| SCH-08 | `retry_due_at` đã qua ⇒ khôi phục đúng `resume_state` | integration |
| SCH-09 | Heartbeat cũ ⇒ `/operator/workers` báo `down` sau 3× khoảng nhịp | integration |
| SCH-10 | Jira guard `on` + fetch lỗi ⇒ không được kết nạp; `off` ⇒ được kết nạp | unit + fake |

## Hạng mục mở

| ID | Câu hỏi | Hướng xử lý |
|---|---|---|
| S-5.1 | Slot = mọi lượt chạy chưa kết thúc còn lease sống (đặc tả này) hay chỉ giai đoạn coding (khuyến nghị trước đó)? | **STAKEHOLDER** — khuyến nghị phương án thận trọng cho MVP; nới lỏng sau này là thay đổi bổ sung. |
| S-5.2 | Giá trị mặc định của `SCHEDULER_JIRA_GUARD` và liệu các liên kết `blocked by` có chặn admission? | **STAKEHOLDER** (phụ thuộc OD-01); phát hành với `off`. |
| S-5.3 | Lease TTL cho các giai đoạn phía sau (không phải coding): giữ 120 giây hay theo từng giai đoạn? | **DECIDED** — một `LEASE_TTL` duy nhất và cùng nhịp gia hạn; sẽ xem lại khi có số đo thực tế (NFR-PERF-001 chưa chốt). |
| S-5.4 | Vị trí đặt scheduler: service trong tiến trình `cmd/worker` hay Temporal workflow? | **DECIDED** — vòng lặp trong tiến trình `cmd/worker`, vòng đời độc lập theo FR-EVT-006; điều phối bằng Temporal là giai đoạn sau. |
| S-5.5 | Ưu tiên admission ngoài FIFO (theo độ ưu tiên Jira)? | **DECIDED** — FIFO cho MVP; ưu tiên là thay đổi bổ sung ở `ORDER BY`. |

## Liên quan

- [Home](Home)
- [Architecture](Architecture)
- [Sổ đăng ký tác vụ](Task-Registry)
- [Vòng đời worktree](Worktree-Lifecycle)
- [Môi trường chạy agent](Agent-Runtime)
- [Điều phối thử lại](Retry-Orchestration)
- [Tiện ích mở rộng Orchestrator](Orchestrator-Extension)
