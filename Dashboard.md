# Bảng điều khiển cho người vận hành (Dashboard) — VTX-13

> **Mốc:** VTX-13 · **Trạng thái:** Đặc tả thiết kế — cấp độ triển khai · **Nguồn:** [docs/design/vtx-13-dashboard.md](https://github.com/hvantoan/vtx/blob/main/docs/design/vtx-13-dashboard.md)

## Tổng quan

VTX-13 biến buồng lái Phase-0 (trang `/` chỉ hiển thị sức khỏe nền tảng) thành một **bảng điều khiển cho người vận hành** đường ống: mức sẵn sàng của từng hệ thống con được đo thực tế, danh mục lượt chạy trực tiếp kèm tiến độ theo stage, xem chi tiết từng lượt chạy (timeline, kiểm toán, bằng chứng, commit SHA, liên kết PR, cách xử lý lỗi), và các thao tác thay đổi có xác thực, có kiểm toán của người vận hành (block / resume / cancel / DLQ redrive / PR sync). Cập nhật thời gian thực chảy qua luồng SSE sẵn có, được gia cố và mở rộng.

Bảng điều khiển **đọc** dữ liệu registry/worktree/PR qua các view có kiểu và chỉ **thay đổi** qua endpoint chuyển trạng thái sẵn có cùng hai hành động mới của người vận hành. Nó không bao giờ đi vòng qua máy trạng thái — không có endpoint "set state".

## Phạm vi / Yêu cầu

Ba nguyên tắc trung thực kế thừa từ `design-guidelines.md` và SRS:

1. **Đo được, không hardcode** (FR-UI-001): mọi ô trạng thái đều truy vết về một probe hoặc bảng thật — `/health`, `/ready` mở rộng, `worker_heartbeats`, các tổng hợp `outbox_events`, `task_runs`. Giá trị không biết/chưa poll được hiển thị là `UNKNOWN`, không bao giờ là giá trị bịa ra.
2. **Thay đổi có xác thực kèm kiểm toán** (FR-UI-003): đường duy nhất thay đổi lượt chạy vẫn là `POST /api/v1/registry/runs/{run_id}/transitions` dưới token actor `operator`; kiểm toán ghi lại actor + lý do đã làm sạch + correlation. Một `operator_audit_log` mới bao phủ các thay đổi không sinh dòng `task_run_events` (DLQ redrive, PR sync).
3. **Thông tin xác thực luôn nằm trong header** (FR-UI-004): SSE giữ mẫu `fetch` + `Authorization: Bearer` (EventSource không thể đặt header — đó là lý do dùng `fetch` streaming). Tham số query `?token=` **không** phải thông tin xác thực và không bao giờ được chấp nhận.

| SRS ID | Phản hồi thiết kế |
|---|---|
| FR-UI-001 | `GET /operator/overview` (histogram trạng thái, số intent bị hoãn, admission 0–3 từ `task_runs` trực tiếp), `/operator/workers` (độ cũ = 3× khoảng beat), `/ready` với probe `outbox` thật; tiến độ stage suy ra từ vị trí trạng thái |
| FR-UI-002 | `GET /operator/runs/{run_id}` tổng hợp lượt chạy (sha/branch/error), timeline, worktree, PR + `ci_status`, bằng chứng quyết định cổng, `error_code`/`error_message` gần nhất |
| FR-UI-003 | Thay đổi qua endpoint transitions sẵn có (`actor_type=human`) cùng redrive/sync, tất cả dưới `RegistryActorMiddleware`; `X-Operator-Id` được mang vào metadata kiểm toán |
| FR-UI-004 | `GET /api/v1/events` giữ xác thực Bearer; mọi request mang tham số query `token`/`access_token`/`auth` bị từ chối 401 `credential_in_query` |
| §7 Registry API | Dùng lại bề mặt `/api/v1/registry/*` sẵn có; `/api/v1/operator/*` mới chia sẻ envelope lỗi và ngữ nghĩa status |
| §7 Web | SSE dạng fetch-streaming (không phải EventSource); các ô mức sẵn sàng hiển thị trạng thái phụ thuộc thực tế, kể cả `degraded`; dữ liệu cũ (>3×poll) bị làm mờ |
| UC-06/UC-07 | `OperatorActions` → transitions; `OutboxPanel` → thống kê outbox, danh sách DLQ, redrive có kiểm toán |
| NFR-OPS-001 | `/ready` có thêm `dependencies.outbox` (`up`/`degraded`/`down` theo `READY_OUTBOX_LAG_WARN`, mặc định 5m); thống kê outbox theo loại sự kiện |
| NFR-SEC-001 | Không có route chưa xác thực mới; bề mặt người vận hành là một nhóm middleware tách biệt với token của dashboard; các dòng kiểm toán lưu tên/id actor, không bao giờ lưu token |
| NFR-PRIV-001 | Token operator được cấp qua env (`REGISTRY_ACTOR_OPERATOR_TOKEN`); không commit bí mật; Next.js chỉ nhận cấu hình không phải bí mật |
| NFR-AUD-001 | Chi tiết lượt chạy join `registry_tasks → execution_intents/task_runs → commit_sha/branch → pull_requests`; `X-Operator-Id` chỉ là quy gán hiển thị, không phải thông tin xác thực |
| NFR-CON-001 | Các thay đổi đi qua CAS của `TransitionRun`; UI luôn gửi `expected_version` và hiển thị `stale_version` là "làm mới và thử lại" — không bao giờ tự động thử lại |
| OD-03 | SSE của dashboard **không** tiêu thụ/ACK sự kiện outbox — một tailer chỉ đọc tránh hoàn toàn ngữ nghĩa ACK nhiều consumer |
| OD-06 | Nhịp poll và khoảng heartbeat là cấu hình, không hardcode; các ngưỡng tạm thời được đánh dấu |

## Thiết kế

### Mô hình dữ liệu (migration `00013_ops.sql`, dùng chung với VTX-11)

```sql
CREATE TABLE IF NOT EXISTS worker_heartbeats (
    worker_id TEXT NOT NULL,
    worker_kind TEXT NOT NULL CHECK (worker_kind IN
        ('temporal', 'dispatcher', 'scheduler', 'agent_host')),
    queue TEXT,
    started_at TIMESTAMPTZ NOT NULL,
    last_beat_at TIMESTAMPTZ NOT NULL,
    active_runs INT NOT NULL DEFAULT 0,
    metadata JSONB,              -- version, host, config digest — display only
    PRIMARY KEY (worker_id, worker_kind)
);

CREATE TABLE IF NOT EXISTS operator_audit_log (
    audit_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    actor TEXT NOT NULL, operator_id TEXT,
    action TEXT NOT NULL,        -- 'dlq.redrive' | 'pull_request.sync' | ...
    target_type TEXT NOT NULL, target_id TEXT NOT NULL,
    reason TEXT, correlation_id VARCHAR(128), request_id VARCHAR(128),
    outcome TEXT NOT NULL CHECK (outcome IN ('applied', 'rejected', 'error')),
    detail JSONB, created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Mỗi vòng lặp có thể giữ lease (dispatcher outbox, temporal worker, scheduler, cầu agent-runtime trong tương lai) upsert dòng heartbeat của nó theo khoảng beat; độ cũ được tính tại thời điểm đọc (cũ hơn 3× khoảng ⇒ `down`), không bao giờ được lưu. `operator_audit_log` **bổ sung** cho `task_run_events`, không bao giờ thay thế. Migration cũng thêm `outbox_events.redrive_count` (cũng được khai báo trong 00012, `IF NOT EXISTS` ở cả hai) và các index `idx_task_runs_state_updated (state, updated_at DESC)` cùng một partial index trên `outbox_events(dead_lettered_at)`.

Tệp sqlc mới `db/queries/operator.sql`: `RunStateHistogram`, `CountDeferredIntents`, `ListRunsFiltered` (state/issue_key, cursor trên `(updated_at, run_id)`), `OutboxStatsByType`, `ListDeadLettered`, `RedriveDeadLetter` (xóa `dead_lettered_at`, đặt lại `next_attempt_at`, tăng `redrive_count` trong một UPDATE), `UpsertWorkerHeartbeat`, `ListWorkerHeartbeats`, `InsertOperatorAudit`.

### Cổng giao tiếp

- `OperatorReader`: `RunStateHistogram`, `ListRuns(f, cursor, limit)`, `GetRunDetail(runID)`, `OutboxStats`, `ListDeadLettered`, `ListWorkerHeartbeats`.
- `OperatorMutator.RedriveDeadLetter(outboxID, audit)` — xóa trạng thái dead-letter và ghi dòng kiểm toán trong **một** transaction; idempotent vì `WHERE dead_lettered_at IS NOT NULL` của UPDATE ảnh hưởng 0 dòng ⇒ `ErrNotDeadLettered`.
- `OperatorMutator.InsertOperatorAudit`, `HeartbeatWriter.Beat(hb)`.

`RunDetailView` kết hợp các `RunView`/`TaskView`/`EventView` sẵn có cùng `WorktreeView`, `PullRequestView` (VTX-12) và `GateVerdictView{verdict, policy_version, evidence, decided_at}` — một tài liệu JSON cho mỗi lượt chạy, nên trang chi tiết chỉ thực hiện đúng một request.

### Bề mặt HTTP (nhóm `RegistryActorMiddleware`)

| Route | Actor | Mục đích |
|---|---|---|
| `GET /api/v1/operator/overview` | operator, policy | `{runs_by_state, deferred_count, admission:{max:3, active}, outbox:{pending,retrying,dead_lettered,oldest_age_seconds}, workers_up/down}` |
| `GET /api/v1/operator/runs?state=&issue_key=&cursor=&limit=` | operator, policy | Danh sách lượt chạy phân trang, join với task (`issue_key`), `pr_url`, `commit_sha` |
| `GET /api/v1/operator/runs/{run_id}` | operator, policy | Tổng hợp `RunDetailView` |
| `GET /api/v1/operator/outbox` | operator, policy | Theo loại sự kiện: pending / retrying / dead-lettered / tuổi lâu nhất |
| `GET /api/v1/operator/outbox/dlq?after=&limit=` | operator, policy | Các sự kiện dead-letter (id, type, reason, attempts, redrive_count, dead_lettered_at) |
| `POST /api/v1/operator/outbox/dlq/{outbox_id}/redrive` | **chỉ operator** | Body `{reason}`; ghi kiểm toán + xóa DL trong một transaction; 409 `not_dead_lettered` |
| `GET /api/v1/operator/workers` | operator, policy | Heartbeat + `up`/`down` đã tính + danh sách Temporal worker đã hợp nhất |

Các actor policy giữ quyền đọc để tự động hóa (retry orchestrator) có thể quan sát mà không cần thông tin xác thực thứ hai; **các thay đổi chỉ dành cho operator** — token scheduler/orchestrator nhận 403 `forbidden`, khớp với việc chặn actor của `domain.Evaluate`. Lỗi dùng cùng envelope: `unauthorized` 401, `forbidden` 403, `not_found` 404, `invalid_request` 400, `not_dead_lettered` 409, `credential_in_query` 401, `sync_throttled` 409. Một token xác thực được nhưng không có quyền luôn nhận 403, không bao giờ im lặng.

`X-Operator-Id` là tùy chọn (≤64 ký tự, gộp khoảng trắng), được sao vào context, chèn làm `metadata.operator_id` trên các chuyển trạng thái và làm `operator_id` trong `operator_audit_log`. Nó **không** phải thông tin xác thực — chỉ là quy gán ở mức hiển thị, chờ một IdP thật.

### Gia cố SSE và luồng dữ liệu

- **Xác thực:** `EventStreamAuthMiddleware` chấp nhận token operator/policy của console theo allowlist đọc, đồng thời giữ token bearer cũ của dashboard. Scheduler/orchestrator ⇒ 403; gateway, không rõ hoặc thiếu thông tin xác thực ⇒ 401. `RejectQueryCredentials` biến "không bao giờ nằm trong query string" thành một contract do server thực thi.
- **Nguồn luồng:** `sse_tailer.go` poll `outbox_events` ở chế độ chỉ đọc cho `task_run.created.v1`, `task_run.state_changed.v1`, `task_run.intent_deferred.v1`, `pull_request.opened.v1` mỗi `SSE_TAIL_INTERVAL` (mặc định 2s), sắp theo `created_at > cursor`. Nó **không bao giờ claim hay ACK**, nên outbox vẫn thuộc về các consumer thật của nó.
- **Khử trùng/tiếp tục:** trường `id:` của SSE là `outbox_id`; `Last-Event-ID` (hoặc `?last_event_id=`) tiếp tục cursor. Hub trong bộ nhớ không giữ lịch sử ngoài cửa sổ poll hiện tại — DB là bộ đệm.
- **Lọc:** `?run_id=<uuid>` tùy chọn thu hẹp tail ở phía server. Các frame `system.heartbeat` mỗi 15 giây ngăn proxy đóng luồng.

### Cấu hình (`ValidateOperator()`)

`SSE_TAIL_INTERVAL` (2s), `SSE_TAIL_BATCH` (200), `WORKER_HEARTBEAT_INTERVAL` (15s), `WORKER_STALE_FACTOR` (3 ⇒ down sau 45s), `READY_OUTBOX_LAG_WARN` (5m ⇒ `degraded`), `OPERATOR_PAGE_MAX` (200, khớp `maxPageLimit` của registry), `DASHBOARD_API_TOKEN`. Tất cả đều lấy từ env với giá trị mặc định cho dev; giá trị production chờ baseline OD-06.

## Luồng xử lý

```mermaid
flowchart LR
    A[Giao diện người vận hành] -->|Bearer + X-Operator-Id| B{RegistryActorMiddleware}
    B -->|operator| C[POST /registry/runs/id/transitions]
    B -->|operator| D[POST /operator/outbox/dlq/id/redrive]
    B -->|operator| E[POST /pull_requests/id/sync]
    B -->|operator, policy| F[GET /operator/*]
    C --> G[(task_runs + task_run_events)]
    D --> H[(outbox_events + operator_audit_log)]
    E --> I[(pull_requests)] --> J[(operator_audit_log)]
    G --> K[SSE tailer /api/v1/events]
    H --> K
    K -->|state_changed = invalidation| A
```

### Hành động do người vận hành điều khiển

| Hành động UI | Lời gọi chuyển trạng thái | Actor | Từ trạng thái | Đến |
|---|---|---|---|---|
| Block | `block` + lý do | operator | mọi trạng thái chưa kết thúc | `blocked` (`resume_state` được đỗ lại) |
| Resume | `resume` | operator | `blocked` | `resume_state` đã lưu |
| Cancel | `cancel` + lý do | operator | mọi trạng thái chưa kết thúc | `cancelled` (kết thúc) |
| Redrive DLQ | *không phải chuyển trạng thái lượt chạy* — thay đổi outbox + kiểm toán | operator | — | sự kiện được xếp lại hàng đợi cho consumer của nó |

`schedule_retry`/`retry_due`/`fail`/`advance`/`begin`/`complete` **không** được phơi ra trên UI — chúng thuộc về các actor scheduler/policy/orchestrator, và con người không được mạo danh chúng.

Tiến độ stage là một hàm thuần: vị trí của `state` trong `[preparing, coding, verifying, qa, quality_gate, pr_draft, completed]`; `queued` → 0% "đang chờ admission", `blocked`/`retry_wait` → badge trên stage đang đỗ, `failed`/`cancelled` → badge kết thúc không kèm phần trăm. Không có gì được lưu, nên nó không bao giờ có thể mâu thuẫn với máy trạng thái. Khả năng hiển thị admission (`{max: 3, active: count(nonterminal runs)}`) được hiển thị từ các dòng trực tiếp — bộ đếm vượt quá 3 là dấu hiệu lỗi thật.

## Frontend (`apps/web`)

| Route / component | Dữ liệu |
|---|---|
| `/` PlatformStatus | `/health`, `/ready` (+ phụ thuộc `outbox`), `/api/v1/system/status`, `/operator/workers`, `/operator/overview` |
| `/runs` RunListPage | histogram overview + `GET /operator/runs` phân trang theo cursor ("Load more") |
| `/runs/[runId]` RunDetailPage | `GET /operator/runs/{id}` + `GET /registry/runs/{id}/events` + SSE `?run_id=` |
| `OutboxPanel` | `GET /operator/outbox`, `GET /operator/outbox/dlq` |
| `OperatorActions` | `POST /registry/runs/{id}/transitions` |
| `DlqPanel` redrive | `POST /operator/outbox/dlq/{id}/redrive` |

Các component: `RunStateBadge` (cả 12 trạng thái → biến thể `MetricBadge`, nhãn luôn hiện diện), `StageProgressBar` (ray 6 đoạn + nắp completed, lớp phủ đỗ/kết thúc), `RunTimeline` (`role="log"`, sắp theo `version`, hiển thị action/actor/state/reason, nhãn phụ `operator_id` cho người), `EvidencePanel` (SHA, branch, phán quyết cổng + policy + JSON bằng chứng, thẻ PR với badge draft và trạng thái CI), `ErrorDispositionCard` (`error_code`, `retry_due_at`, `attempt`, lần chuyển trạng thái thất bại cuối), `OperatorActions` (hộp thoại xác nhận với lý do bắt buộc ≥3 ký tự, `expected_version` từ lượt chạy đã nạp, 409 → toast + tự fetch lại), `OutboxPanel`/`DlqTable`/`RedriveConfirm`, `WorkerHeartbeatCard`.

`lib/api.ts` có thêm các fetcher có kiểu (`fetchOperatorOverview`, `listRuns`, `getRunDetail`, `fetchOutboxStats`, `listDlq`, `redriveDlq`, `postTransition`) với `cache: "no-store"`, trả về `{data, error, latencyMs}`, và không có `any`. Cách phân giải token: `sessionStorage['vtx.operator_token']` (đặt qua trường ở `/settings`) → dự phòng chỉ đọc `NEXT_PUBLIC_API_AUTH_TOKEN`; các thao tác thay đổi thêm `X-Operator-Id` từ `sessionStorage['vtx.operator_id']`.

Phần nối thời gian thực mở rộng fetch reader sẵn có: một sự kiện là **tín hiệu vô hiệu hóa, không bao giờ là bản vá trạng thái** — DB vẫn là nguồn sự thật. Khả năng tiếp cận và tính trung thực: skeleton, làm mờ dữ liệu cũ, badge `UNKNOWN`, focus ring, `prefers-reduced-motion`, không emoji, không hiển thị token hay chuỗi kết nối thô (chỉ `pr_url`, tên repo, SHA).

## Hạng mục mở

| # | Quyết định | Trạng thái |
|---|---|---|
| D1 | Luồng SSE qua tailer outbox chỉ đọc (không claim/ACK) | DECIDED — né OD-03; DB là bộ đệm |
| D2 | Các thay đổi của người vận hành dùng lại endpoint transitions sẵn có | DECIDED — nhân bản nó sẽ phân nhánh sự thật kiểm toán |
| D3 | Thông tin xác thực MVP: token operator trong `sessionStorage` (UI settings), dự phòng chỉ đọc `NEXT_PUBLIC_*` trên mạng riêng | DECIDED (MVP) + **STAKEHOLDER** (gia cố) — trước mọi triển khai không phải mạng riêng, chuyển ra sau session của route-handler hoặc IdP thật; chủ sở hữu Platform Administrator |
| D4 | `X-Operator-Id` là subprincipal văn bản tự do (chưa có IdP) | DECIDED (MVP); **STAKEHOLDER** theo dõi tiếp: principal dựa trên SSO/IdP |
| D5 | Độ sống của worker qua upsert `worker_heartbeats`, độ cũ 3× beat | DECIDED |
| D6 | `/ready` thêm `dependencies.outbox` với `READY_OUTBOX_LAG_WARN=5m` | DECIDED — giá trị là tạm thời, cơ chế đã quyết |
| D7 | Actor policy được đọc `/operator/*`, không bao giờ thay đổi | DECIDED |
| D8 | Cursor danh sách lượt chạy trên `(updated_at, run_id)` giảm dần | DECIDED — ổn định khi cập nhật đồng thời |
| D9 | Giới hạn trang 200 (`OPERATOR_PAGE_MAX`) | DECIDED — khớp `maxPageLimit` của registry |
| D10 | Liệu `/operator/*` có phục vụ cả actor máy qua token "dashboard" thứ năm hay không | **STAKEHOLDER** — chỉ nếu giám sát bên ngoài cần đọc bề mặt này; chủ sở hữu Tech Lead |
| D11 | Tính trung thực của bằng chứng CI: hiển thị `ci_status` nguyên văn; không biết thì hiển thị `UNKNOWN` | DECIDED — phản chiếu lập trường OD-05 |

Ma trận kiểm thử (rút gọn): UI-01 xác thực/403 theo từng route, UI-02 từ chối `credential_in_query`, UI-03 lọc SSE + tiếp tục bằng `Last-Event-ID`, UI-04 tailer không bao giờ claim, UI-05 số đếm overview và admission ≤3, UI-06 độ cũ của heartbeat, UI-07 suy giảm outbox trên `/ready`, UI-08 các trường kiểm toán của người, UI-09 gửi đôi đồng thời `stale_version`, UI-10/11 redrive được áp dụng vs `not_dead_lettered`, UI-12 chi tiết lượt chạy một payload, UI-13 làm sạch `X-Operator-Id`, UI-14 ánh xạ badge/tiến độ cho cả 12 trạng thái (vitest), UI-15 hộp thoại bắt buộc lý do, không tự thử lại (vitest + RTL), UI-16 client SSE không bao giờ gắn thông tin xác thực vào URL, UI-17 migration 00013 up/down trên DB có dữ liệu, UI-18 không có vật liệu token trong bất kỳ response hay dòng kiểm toán nào.

## Liên quan

- [Trang chủ](Home)
- [Hệ thống thiết kế](Design-System) — `MetricBadge`, trạng thái cũ/mờ, quy tắc tiếp cận
- [Sổ đăng ký tác vụ](Task-Registry) — endpoint transitions và sự kiện kiểm toán
- [Cổng chất lượng](Quality-Gate) — phán quyết hiển thị trong `EvidencePanel`
- [Draft PR](Draft-PR) — thẻ PR, trạng thái CI, endpoint sync
- [Điều phối thử lại](Retry-Orchestration) — redrive DLQ, `delivery_redrives`, phân loại blocked
- [Bộ lập lịch](Scheduler) — heartbeat và các đợt quét thử lại
