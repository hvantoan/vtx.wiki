# Môi trường chạy agent (Agent Runtime) — Thực thi agent lập trình thật

> **Mốc:** VTX-7 · **Trạng thái:** Đặc tả thiết kế để triển khai; phần thay đổi hợp đồng nằm trong `contract-drafts/vtx7-8-agent-ipc.md` · **Nguồn:** [docs/design/vtx-7-agent-runtime.md](https://github.com/hvantoan/vtx/blob/main/docs/design/vtx-7-agent-runtime.md)

## Tổng quan

VTX-7 biến bản giả lập IPC dùng để khởi động ban đầu thành một môi trường chạy agent lập trình thật, đồng thời giữ nguyên kiến trúc hiện có: một **supervisor** viết bằng Go (`internal/agent`) khởi tạo một **host** Node.js (`apps/agent-runtime`) cho mỗi lần thử của lượt chạy, giao tiếp JSON-RPC 2.0 qua NDJSON trên stdio, và kill toàn bộ process group khi dọn dẹp.

Những gì thay đổi:

1. Adapter của Pi và OMP ngừng giả lập và gọi thẳng CLI agent thật bên trong worktree của lượt chạy (Pi là chính, OMP là phụ).
2. Hợp đồng IPC chuyển lên **v1.1**: thương lượng phiên bản, watchdog `host/heartbeat`, bắt tay `exit`, cờ minh bạch `test_double`, artifact, và nhiều loại `task/event` phong phú hơn.
3. Session và các sự kiện dạng stream trở thành bằng chứng bền vững (`agent_sessions`, `agent_events`), nhờ đó chuỗi kiểm toán `issue → intent → run → session → SHA → PR` được bảo toàn.
4. Bước chuyển `preparing → coding` trở nên hoạt động được. VTX-7 lật bước chuyển này; VTX-8 lật `coding → verifying`.

## Ngoài phạm vi

Lập lịch/admission (VTX-5), vòng đời worktree (VTX-4 — VTX-7 dùng một đường dẫn đã được cấp phát và không bao giờ tự tạo worktree), chính sách ngân sách thử lại (VTX-11 — VTX-7 chỉ phân loại lỗi), và QA/cổng (VTX-9/10).

## Phạm vi / Yêu cầu

| SRS ID | Yêu cầu | Quyết định thiết kế |
|---|---|---|
| FR-AGT-001 | Agent nhận phạm vi, repo/worktree, đường cơ sở kiểm thử; phát ra artifact/SHA/log | `task/execute` mang `task_id=run_id`, `attempt`, `prompt` (do VTX-6 dựng), `workspace_path`, `test_baseline`. **Commit SHA do supervisor Go thu lại** qua `gitops.Git.HeadSHA(worktree)` sau khi nhận `succeeded` — không bao giờ tin vào báo cáo tự khai của agent — và được ghi vào `task_runs.commit_sha` trong cùng phần ghi sổ của `TransitionRun`. |
| FR-AGT-002 | Bắt tay/thương lượng phiên bản, huỷ, streaming, dọn process group | `initialize` thương lượng `protocol_version` và các năng lực (`heartbeat_ms`, `max_event_bytes`); không khớp → `-32001` + kill cả group. Huỷ = `task/cancel` → `AbortController` → SIGTERM → 3 giây → SIGKILL, nhưng vẫn bắt buộc có kết quả cuối `cancelled`. Streaming = `task/event` với `seq` riêng cho từng task. Dọn dẹp = `Setpgid` + tín hiệu tới group + `cmd.Wait()` + `WaitDelay`, cộng với cơ chế xả theo thứ tự và watchdog của v1.1. |
| FR-AGT-003 | Giả lập Pi/OMP phải được dán nhãn test double; không bao giờ dùng làm bằng chứng từ CLI thật | `isSimulation` được đưa ra ngoài dưới dạng `adapters[].test_double` và `TaskExecuteResult.test_double`, lưu vào `agent_sessions.is_test_double`. Bên tiêu thụ coi `true` chỉ là bằng chứng cho phần nối IPC; việc nghiệm thu agent thật BẮT BUỘC phải ở trạng thái NOT VERIFIED khi chỉ có double chạy. Adapter thật không exec được CLI sẽ thất bại ở preflight (`-32003`) thay vì suy giảm một cách âm thầm. |
| FR-REG-005 | Phân quyền actor, CAS phiên bản, lease fencing, kiểm toán + outbox nguyên tử | Service không bao giờ ghi trực tiếp vào `task_runs`; mọi bước chuyển trạng thái đều đi qua `RegistryService.TransitionRun` với `Actor=orchestrator`, phiên bản hiện tại, và lease của lượt chạy. Phía agent chỉ được ghi vào các bảng của chính nó. |
| FR-REG-006/007 | Tập trạng thái; các bước chuyển chưa triển khai không được giả thành công | `preparing → coding` được mở hoạt động tại đây; `coding → verifying` vẫn đóng cho tới VTX-8. Các lần thử thất bại dùng `schedule_retry`/`fail`, không bao giờ dùng `advance` giả. |
| FR-ERR-001 | Thử lại có giới hạn, thất bại kết thúc, bằng chứng | **Không thử lại trong cùng phiên**: một `task/execute` = một lần thử = một tiến trình host. Phân loại sẽ ánh xạ sang `schedule_retry` (actor policy) hoặc `fail`; mọi lần thử đều để lại một dòng `agent_sessions`. |
| FR-SCH-002 | Lease fencing: worker cũ không thể ghi trạng thái hay tác dụng phụ | Nhận `(run_id, lease_epoch)` khi bắt đầu lần thử; trước khi áp dụng kết quả (commit SHA, advance) nó kiểm tra lại quyền sở hữu lease. Khi gặp `ErrWorktreeLeaseLost`/`ErrStaleEpoch`, lần thử bị loại bỏ và host bị kill với lý do `lease_lost`. |
| FR-SCH-003/004 | Worktree riêng cho mỗi lượt chạy, cách ly, phục hồi sau sự cố | Kiểm tra `workspace_path` qua `gitops.CanonicalPath` dưới `Layout.WorktreeRoot`; từ chối mọi đường dẫn thoát ra ngoài (`-32004`, không thể thử lại). Host chết không bao giờ xoá worktree; việc đối soát vẫn thuộc VTX-4. |
| NFR-AUD-001 | Kiểm toán có liên kết; không có token hay bí mật | Session liên kết run → attempt → agent/version/`test_double`/kết quả; sự kiện khoá theo `(session_id, seq)`. Biến môi trường chỉ mang **tên** bí mật; giá trị không bao giờ được serialize; stderr được ghi log kèm che thông tin. |
| NFR-REL-001 | Không mất trạng thái; phát lại an toàn | Cái chết của host có thể phát hiện được (stdout EOF / mất heartbeat) → session `crashed`, lượt chạy chuyển `retry_wait`/`failed` qua policy — không bao giờ âm thầm `completed`. Việc thêm sự kiện là idempotent theo `(session_id, seq)`. |
| NFR-SEC-001 / NFR-OPS-001 | Đặc quyền tối thiểu, fail-closed, quan sát được | Tiến trình con chỉ kế thừa env nằm trong allowlist; supervisor chạy host dưới user của worker; lỗi spawn thì fail closed. Các trường slog gồm `run_id`, `session_id`, `agent_type`, `attempt`, `pid`, `pgid`, số lần mất heartbeat, các bước leo thang; `agent_sessions.status` cấp dữ liệu cho dashboard. |

## Thiết kế

### Mô hình dữ liệu (migration tương lai `00007_agent_runtime.sql`)

**`agent_sessions`** — một dòng bền vững cho mỗi tiến trình host được khởi tạo; `UNIQUE (run_id, attempt)` là khoá idempotency cho các lần thử spawn lại.

| Nhóm cột | Các cột | Ghi chú |
|---|---|---|
| Danh tính | `session_id` (PK), `run_id` (FK), `attempt` | `attempt` khớp với `task_runs.attempt` |
| Agent | `agent_type` (`pi`/`omp`), `agent_version`, `protocol_version` | Phiên bản đã thương lượng, ví dụ `1.1` |
| Minh bạch | `is_test_double` | Bên tiêu thụ bằng chứng từ chối `true` khi nghiệm thu agent thật |
| Vòng đời | `status`, `worktree_path`, `pid`, `exit_reason`, `error_code`, `error_message` | Trạng thái: `starting`, `ready`, `running`, `succeeded`, `failed`, `cancelled`, `crashed`, `killed`, `agent_unavailable` |
| Thời gian | `started_at`, `finished_at`, `created_at`, `updated_at` | |

**`agent_events`** là luồng `task/event` chỉ ghi thêm: `event_id` (PK danh tính), `session_id`, `run_id`, `seq`, `event_type`, `payload` (≤64 KiB), `data` (dạng cấu trúc JSONB), `event_ts`. Các loại sự kiện: `stdout`, `stderr`, `progress`, `status_change`, `tool_call`, `file_diff`, `error`, `log`. `UNIQUE (session_id, seq)` làm cho việc ghi thêm an toàn khi phát lại.

Truy vấn (`db/queries/agent.sql`): `InsertAgentSession`, `UpdateAgentSessionStatus`, `GetAgentSession`, `AppendAgentEvent` (`ON CONFLICT (session_id, seq) DO NOTHING`), `ListAgentEvents`, `ListActiveAgentSessions`. Sự kiện outbox tuỳ chọn `agent_session.finished.v1` được khuyến nghị để dashboard đào sâu chi tiết nhưng không bắt buộc cho tính đúng đắn.

### Các package Go

`supervisor.go` vẫn là nơi sở hữu phần truyền tải; `client.go` bổ sung API có kiểu, `lifecycle.go` sở hữu watchdog heartbeat và việc tắt theo thứ tự, `errors.go` phân loại kết quả.

| Bề mặt | Nội dung |
|---|---|
| `Client` | `Initialize`, `ExecuteTask`, `CancelTask` (notification), kênh `Events()`, `Shutdown` |
| `HostConfig` | `Command`, `Args`, `Env` đã lọc, `HeartbeatMiss` (3), `HeartbeatKill` (5), `InitTimeout` (10 giây) |
| Sentinel | `ErrVersionMismatch` (-32001), `ErrHostBusy` (-32002), `ErrAgentUnavailable` (-32003), `ErrWorkspaceInvalid` (-32004), `ErrHostDied` |

`Supervisor` được bổ sung chỗ lưu phiên bản đã thương lượng, một kênh `heartbeats`, một `lastHeartbeat` đơn điệu tăng do goroutine watchdog theo dõi (huỷ khi mất 3 nhịp, kill khi mất 5), và một `Close` thực hiện cơ chế xả theo thứ tự của v1.1 trong khi vẫn giữ thang leo thang cũ làm dự phòng.

### `AgentRunService`

Tầng ứng dụng theo kỷ luật của `worktree_ports.go`: mỗi cổng chỉ có một triển khai production, dùng fake trong kiểm thử, và store sở hữu transaction.

| Cổng | Phương thức / mục đích |
|---|---|
| `AgentHostFactory` | `Spawn(ctx, HostConfig) (AgentHost, error)`; `AgentHost` là client có kiểu |
| `AgentSessionStore` | `BeginSession` (duy nhất theo `run_id+attempt`), `FinishSession`, `AppendEvents` (theo lô, idempotent), `ActiveSessions` |
| Dùng lại | `WorktreeGit` (`HeadSHA`), `gitops.CanonicalPath`, `WorktreeStore`, `RegistryService`, `Clock` |

`RunCodingAttempt(ctx, CodingCommand)` là điểm vào khi `run.state == 'coding'`; nó sở hữu trọn vẹn đúng một lần thử từ đầu đến cuối. `CodingCommand` mang `RunID`, `TaskID`, `Attempt`, `LeaseOwner`, `LeaseEpoch`, `Prompt` và `TestBaseline` (không diễn giải, đến từ VTX-6), `TimeoutMs`, và `AgentType` (`pi` mặc định; `omp` chỉ khi chính sách/tác vụ yêu cầu). `CodingOutcome` trả về `SessionID`, `Status` (`succeeded`/`failed`/`cancelled`/`infra_error`), `CommitSHA`, `Retryable`, và `ErrorCode`.

**Các bước của một lần thử** (phần ghi của mỗi bước đều bền vững trước khi bước kế tiếp bắt đầu):

1. Tra dòng worktree đã cấp phát → kiểm tra `CanonicalPath` → `BeginSession(status='starting')`.
2. `Spawn` host (`Setpgid`, env đã lọc theo allowlist) → `initialize` với `protocol_version:"1.1"`, `run_id`, `agent_type`; lưu phiên bản đã thương lượng, `agent_version`, `is_test_double`; trạng thái `ready`.
3. `task/execute` với workspace, prompt, baseline, timeout, attempt; trạng thái `running`. Chuyển tiếp `Events()` vào bộ ghi theo lô → `AppendEvents`; xả stderr vào slog.
4. Kết quả cuối: nếu `succeeded`, gọi `git.HeadSHA(worktree)` và gán `CommitSHA`; sau đó `FinishSession(status)`.
5. Áp dụng kết quả qua `RegistryService.TransitionRun` **bên trong lease**: thành công → `advance` coding→verifying với `commit_sha` đã đặt; thất bại → `schedule_retry`/`fail`; `cancelled` → bước chuyển do người vận hành khởi tạo cho lượt chạy là nguồn sự thật, và một lần thử bị huỷ không bao giờ advance.
6. `Shutdown(ctx)` — luôn được thu hồi, kể cả trên nhánh panic nhờ `defer`. Nếu host chết, session là `killed`; quyết định cho lượt chạy do reconciler/policy đưa ra, không bao giờ là một lệnh advance ma.

`AgentEventWriter` dùng kênh có giới hạn, xả mỗi 100 sự kiện hoặc 500 ms, và khi tràn thì bỏ bớt kèm dấu `log`. Nó không bao giờ chặn host — supervisor phải luôn tiếp tục đọc.

### Phía TypeScript (`apps/agent-runtime`)

- `adapters/pi.ts`: `PiCliAdapter` thật spawn CLI trong `workspace_path` với env chọn từ allowlist và `detached:false`, để các tiến trình con ở lại trong process group của host và bị kill theo group. Nối stdout/stderr vào `onEvent`; exit 0 → `succeeded`, ngược lại `failed`; nhận tín hiệu → SIGTERM → 3 giây → SIGKILL. `isSimulation=false`.
- `adapters/omp.ts`: cùng hình dạng với các cờ của OMP; chỉ dùng khi `agent_type=omp`.
- Các double hiện có vẫn được giữ cho kiểm thử, đổi tên để trạng thái double không thể nhầm lẫn (`test_double: true`).
- `host.ts`: phát `host/heartbeat` khi một task đang hoạt động, triển khai notification `exit`, tôn trọng phiên bản đã thương lượng (supervisor v1.0 → không heartbeat), điền `adapters[].test_double` và `result.test_double`, và định tuyến `console.*` vào `task/event{event_type:"log"}`.

## Luồng xử lý

```mermaid
sequenceDiagram
    participant O as Orchestrator
    participant S as AgentRunService
    participant G as Go supervisor
    participant H as Node host
    participant A as Pi/OMP CLI
    participant DB as PostgreSQL
    O->>S: RunCodingAttempt(CodingCommand)
    S->>DB: BeginSession(starting)
    S->>G: Spawn(Setpgid, env allowlist)
    G->>H: node dist/host.js
    S->>G: initialize(protocol 1.1)
    G->>H: JSON-RPC initialize
    H-->>G: InitializeResult(version, test_double)
    S->>DB: lưu phiên bản đã thương lượng, ready
    S->>G: task/execute
    H->>A: spawn CLI trong worktree
    A-->>H: stdout / stderr
    H-->>G: task/event(seq)
    G-->>S: Events()
    S->>DB: AppendEvents (lô 100 sự kiện / 500 ms)
    A-->>H: exit
    H-->>G: kết quả cuối
    S->>G: git HeadSHA (không tin agent tự khai)
    S->>DB: FinishSession + TransitionRun(advance, commit_sha)
    S->>G: Shutdown -> exit -> leo thang
```

### Tương tác với máy trạng thái

| Tương tác | Hành động / actor | Tác dụng |
|---|---|---|
| Admission hoàn tất, worktree đã cấp phát | `advance` preparing→coding, `orchestrator` | Trở nên hoạt động tại đây; điều kiện tiên quyết là `worktrees.status='allocated'` và một dòng session `starting`. |
| `succeeded` + đã thu `HeadSHA` | `advance` coding→verifying, `orchestrator`, CAS trên phiên bản + lease epoch; `task_runs.commit_sha` được đặt | Bàn giao cho VTX-8; bước chuyển vẫn `operational:false` cho tới khi VTX-8 được triển khai. |
| `failed` có thể thử lại / `ErrHostDied` / timeout | `schedule_retry`, `policy` | `resume_state=coding`, `retry_due_at` theo VTX-11; lần thử tiếp theo spawn host và session mới (`attempt+1`). |
| Thất bại không thể thử lại (`-32001`, `-32003`, `-32004`) hoặc cạn ngân sách | `fail`, `policy` | Kết thúc `failed`; dòng session giữ lại mã lỗi. |
| Người vận hành `block`/`cancel` | `block`/`cancel` (actor được phân quyền) | Supervisor gửi `task/cancel` với `operator_block`/`operator_cancel`, rồi xả host. |
| Worker chết giữa lần thử | nhánh reconciler | Lease hết hạn đánh dấu session `crashed` (`running` cũ + pid đã chết) và kích hoạt `schedule_retry`; worktree không bị đụng tới. |

## Ghi chú vận hành / Xử lý sự cố

Thang leo thang là cố định: `task/cancel` → `shutdown`/`exit` → SIGTERM tới group (3 giây) → SIGKILL tới group → `cmd.Wait()` (`WaitDelay` 10 giây). Mặc định heartbeat là `heartbeat_ms=5000`, huỷ khi mất 3 nhịp, kill khi mất 5 nhịp.

| Kết quả | Cách phát hiện | Trạng thái session | Hành động cho lượt chạy | Có thể thử lại |
|---|---|---|---|---|
| `succeeded` | kết quả cuối | `succeeded` | `advance` → verifying (+`commit_sha`) | không áp dụng |
| `failed` | kết quả cuối | `failed` | `schedule_retry` (ngân sách VTX-11) | có, khôi phục về `coding` |
| `cancelled` | kết quả cuối sau `task/cancel` | `cancelled` | Theo đúng bước chuyển đã được yêu cầu | tuỳ người vận hành |
| Timeout thực thi | host hết giờ → abort | `cancelled` (lý do `timeout`) | `schedule_retry` | có, có giới hạn |
| stdout EOF / pid đã chết | vòng lặp đọc kết thúc | `crashed` | `schedule_retry` | có |
| Mất 3 nhịp heartbeat | watchdog | `running` → `task/cancel(heartbeat_timeout)` | Chờ kết quả cuối, nếu không thì leo thang | — |
| Mất 5 nhịp heartbeat | watchdog | `killed` (SIGKILL cả group) | `schedule_retry` | có |
| `-32001` phiên bản | lỗi `initialize` | `failed` / `agent_unavailable` | `fail` | không — sửa cấu hình |
| `-32003` thiếu CLI | dò preflight | `agent_unavailable` | `fail` (hoặc block chờ ops sửa) | không |
| `-32004` worktree sai | kiểm tra trước khi spawn | `failed` | `fail` | không — lỗi supervisor |
| Mất lease khi áp dụng | `TransitionRun` từ chối | `killed` (`lease_lost`) | Không — chủ sở hữu mới quyết định | không áp dụng |
| Lỗi spawn | lỗi `Spawn` | `failed` | `schedule_retry` (infra) | có |

Host không bao giờ tự thử lại `task/execute` bên trong. Thử lại luôn có nghĩa là một session và một dòng attempt mới, giữ lại bằng chứng cho mọi lần thử — kể cả những lần bị crash hay bị kill.

## Ma trận kiểm thử

| ID | Kiểm thử | Bằng chứng cho |
|---|---|---|
| AGT-01 / AGT-02 | Bản ghi NDJSON vàng (init→execute→events→terminal→shutdown/exit) được phân tích giống hệt nhau trong Go và TS; các dòng hỏng bị bỏ qua và các thông điệp sau vẫn được xử lý | hợp đồng v1.1, resync |
| AGT-03 / AGT-04 | Lệch phiên bản major → `-32001` → kill pgid, session `failed`; supervisor v1.1 ↔ host v1.0 vẫn chạy tiếp mà không có heartbeat | thương lượng, tương thích ngược |
| AGT-05 / AGT-06 | `task/cancel` giữa lúc execute → kết quả cuối `cancelled`; group đã chết, không còn zombie; các tiến trình cháu của CLI được thu hồi | huỷ, dọn dẹp |
| AGT-07 | Heartbeat đình trệ → huỷ khi mất 3 nhịp, kill khi mất 5; session `killed` | watchdog |
| AGT-08 | `test_double` được lan truyền tới session; truy vấn bằng chứng phân biệt được giả và thật | FR-AGT-003 |
| AGT-09 | `task/execute` thứ hai cùng `task_id` → `-32600`; task khác chạy đồng thời → `-32002` | kỷ luật một task tại một thời điểm |
| AGT-10 | Host bị kill giữa lúc execute → session `crashed`, lượt chạy → `retry_wait` qua policy; an toàn khi phát lại | NFR-REL-001 |
| AGT-11 | Lease epoch cũ khi áp dụng → không ghi trạng thái, host bị kill `lease_lost` | FR-SCH-002 |
| AGT-12 / AGT-13 | Đường dẫn thoát worktree/symlink → `-32004`; allowlist env được thực thi; không có chuỗi bí mật trong sự kiện | NFR-SEC-001 |
| AGT-14 | Smoke test CLI Pi thật (có cờ): thực thi, commit, `HeadSHA` được lưu, `test_double=false` | tích hợp agent thật |
| AGT-15 | Xung đột `(session_id, seq)` được khử trùng lặp; ghi thêm an toàn khi khởi động lại | bằng chứng idempotent |
| AGT-16 | `preparing→coding` hoạt động; `coding→verifying` vẫn trả `ErrStageNotOperational` | FR-REG-007 |
| AGT-17 | Bão sự kiện không chặn host; việc bỏ bớt được ghi log, giới hạn được thực thi | backpressure |

## Hạng mục mở

| ID | Quyết định | Trạng thái |
|---|---|---|
| D7-1 / D7-2 | Giữ NDJSON qua stdio; một tiến trình host cho mỗi lần thử, không multiplexing hay pooling | **DECIDED** — nhờ đặc tính resync cùng `seq` đơn giản, huỷ và dọn pgid gọn gàng; chi phí spawn lại không đáng kể ở mức ≤3 lượt chạy. |
| D7-3 / D7-4 | Supervisor thu SHA; không dự phòng Pi→OMP bên trong một lượt chạy (`agent_type` cố định cho từng lần thử) | **DECIDED** — SHA do agent tự khai không thể kiểm chứng; trộn agent làm mờ bằng chứng và việc dự phòng thuộc VTX-11. |
| D7-5 / D7-6 | Mặc định heartbeat (5000 ms, mất 3/5 nhịp); xả theo thứ tự `shutdown`→`exit`→SIGTERM→SIGKILL | **DECIDED** — cấu hình được qua `HostConfig`; đường kill trực tiếp cũ vẫn là dự phòng. |
| D7-7 / D7-10 | `env_allowlist` chỉ mang tên; phát `agent_session.finished.v1` | **DECIDED** — ngăn rò rỉ bí mật; dashboard đã tiêu thụ sự kiện outbox. |
| D7-8 | Cờ chạy headless và tên binary chính xác của CLI Pi | **STAKEHOLDER** — phụ thuộc cách đóng gói Pi (SRS OD-07); cần xác minh trên bản cài thật. Chủ sở hữu: platform admin. |
| D7-9 | Ghim phiên bản Node.js cho `apps/agent-runtime` | **STAKEHOLDER** — quyết định của ops; ảnh hưởng `host.node_version` trong initialize. Chủ sở hữu: platform admin. |
| D7-11 | Giới hạn lưu trữ/khối lượng của `agent_events` ngoài mức 64 KiB mỗi sự kiện | **STAKEHOLDER** — gắn với OD-06; khuyến nghị lưu theo thời gian, kích thước chưa chốt. |
| D7-12 | Định dạng prompt/phạm vi được tiêu thụ từ VTX-6 | **STAKEHOLDER** — sở hữu chung với lane A; được truyền nguyên dạng dưới dạng `prompt` + `test_baseline`. |

## Liên quan

- [Home](Home)
- [Architecture](Architecture)
- [Lập lịch (Scheduler)](Scheduler)
- [Đường cơ sở yêu cầu](Requirement-Baseline)
- [Bộ chuyển đổi thực thi](Execution-Adapters)
- [QA độc lập](Independent-QA)
- [Tiện ích mở rộng Orchestrator](Orchestrator-Extension)
