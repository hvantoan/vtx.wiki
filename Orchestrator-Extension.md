# Tiện ích mở rộng Orchestrator (Orchestrator Extension) — Bộ điều khiển lượt chạy kiểu Pi

> **Mốc:** VTX-ORCH · **Trạng thái:** Đặc tả thiết kế để xem xét; thay thế chuỗi Temporal cố định `RunExecutionWorkflow` · **Nguồn:** [docs/design/vtx-orchestrator-extension.md](https://github.com/hvantoan/vtx/blob/main/docs/design/vtx-orchestrator-extension.md)

## Tổng quan

Đường ống đã triển khai không còn tự động sau `preparing`. Máy trạng thái Go định nghĩa `coding → verifying → qa → quality_gate → pr_draft → completed`, và mọi service phía sau đều tồn tại sau một điểm nối sạch (`VerificationService.VerifyRun`, `qa.Service.LaunchSession/SubmitVerdict`, `gate.Evaluate`, `PRService.OpenDraftPR`) — nhưng **không có thành phần nào dẫn dắt chuỗi này**:

- Không có workflow hay activity nào chuyển lượt chạy qua khỏi `coding` (không tồn tại `ExecutionWorkflow`).
- `qa.Service.Runner` không bao giờ được gán, nên QA thất bại theo hướng fail-closed.
- `WorktreeActivities.RenewWorktreeLease` không có bên gọi, nên một lượt coding dài sẽ mất lease.

Thay vì xây một bộ điều khiển Temporal xác định mới, **quyết định A1** biến chính khả năng điều phối của Pi thành bộ điều khiển. Pi v1.4.0 có sẵn cơ chế uỷ thác gốc (ví dụ `subagent`: các agent chuyên trách dạng `.md` được spawn thành tiến trình con `pi` độc lập ở chế độ single/parallel/chain) và một hệ thống tiện ích mở rộng dựa trên lifecycle hook. Một **tiện ích mở rộng** Pi của VTX nối khả năng điều phối đó vào các service Go hiện có và thực thi các bất biến của VTX ngay từ bên trong vòng lặp của agent.

**Nguyên tắc chỉ đạo — "AI quyết định, đường ray xác định thực thi."** Orchestrator chọn *công cụ nào* để gọi và *với tham số nào*; nó không bao giờ có thể làm giả bằng chứng, tự phê duyệt một cổng, vượt qua tính độc lập của QA, hay vượt quá admission/ngân sách. Những điều đó vẫn thuộc về xương sống Go và được kiểm tra lại bởi các hook fail-closed.

## Mục tiêu và Ngoài phạm vi

**Mục tiêu:** dẫn dắt một lượt chạy từ đầu đến cuối (`preparing → … → completed`) bằng khả năng lập kế hoạch và uỷ thác gốc của Pi; dùng lại các service Go hiện có mà không thay đổi, chỉ thêm một tool server mỏng; giữ vững nguyên tắc cổng không chỉ dựa vào LLM, QA độc lập + đúng SHA, lease fencing, admission ≤3, thử lại có giới hạn, và kiểm toán có liên kết; vận hành **headless** (`--mode json`, không TTY/UI).

**Ngoài phạm vi:** tự động merge hay deploy (FR-PR-001 vẫn chỉ giữ Draft-PR); thay thế scheduler/admission, vòng đời worktree, hay outbox/DLQ (A1 tiêu thụ chúng); xây một framework agent mới (Pi chính là framework); các cạnh thử lại ngược (D-11.2 trong VTX-11 — máy trạng thái vẫn là một DAG).

## Kiến trúc

```mermaid
flowchart LR
    SPEC[Đặc tả rõ ràng từ Jira / VTX-6] --> ORCH[Session Pi orchestrator, chế độ JSON]
    ORCH -->|native subagent| CODER[vtx-coder]
    ORCH -->|native subagent| QA[vtx-qa]
    ORCH -->|native subagent| REV[vtx-reviewer]
    ORCH -->|unix socket, JSON lines| SPINE[Go spine tool server]
    SPINE --> SVC[VerifyRun · QA · gate.Evaluate · OpenDraftPR · TransitionRun · RenewLease]
    SPINE --> DB[(PostgreSQL)]
    DB --> SSE[SSE dashboard]
```

Hai kênh, được tách rời có chủ đích:

1. **Kênh uỷ thác** — orchestrator → các tiến trình con `pi` chuyên trách qua công cụ `subagent` gốc, với cửa sổ ngữ cảnh riêng biệt và cwd giới hạn trong worktree.
2. **Kênh thẩm quyền** — extension → Go spine tool server (unix socket) → các service hiện có → Postgres. Mọi bước chuyển trạng thái, quyết định của cổng, gia hạn lease, và tạo PR đều đi qua đây và **chỉ** qua đây; orchestrator không bao giờ nói chuyện trực tiếp với Postgres hay GitHub và không giữ thông tin xác thực cho chúng.

## Thiết kế

### Các agent chuyên trách (`.pi/agents/*.md`)

Các định nghĩa cục bộ trong dự án, được bộ nạp agent của Pi phát hiện (frontmatter `name`, `description`, `tools`, `model`, `systemPrompt`) và được gọi qua các chế độ single/parallel/chain của `subagent`.

| Agent | Profile | Allowlist công cụ | Vai trò |
|---|---|---|---|
| `vtx-coder` | coding | read, edit, write, bash, grep, find, ls | Triển khai đặc tả trong worktree của lượt chạy; commit. Ánh xạ tới `AgentWorkSpec.Profile="coding"`. |
| `vtx-qa` | qa (chỉ đọc) | read, grep, find, ls, bash (chỉ để chạy kiểm thử) | Đánh giá độc lập đúng commit SHA + bằng chứng kiểm thử; KHÔNG ĐƯỢC commit hay push. Ánh xạ tới `Profile="qa"`, `ReadOnly=true`. |
| `vtx-reviewer` | review | read, grep, find | Review tĩnh/bảo mật tuỳ chọn, cấp bằng chứng cho cổng. |

Chuỗi uỷ thác (`.pi/prompts/vtx-run.md`): `vtx-coder → commit SHA → vtx-qa → verdict → gate → open_pr`. Mức đồng thời bị giới hạn bởi `MaxAdmissionSlots = 3` của spine, và `MAX_CONCURRENCY` của chính `subagent` được đặt bằng mức đó để agent không thể vượt qua admission.

Tính độc lập của QA được thực thi hai lần: `vtx-qa` chạy trong một tiến trình `pi` riêng với session id riêng, và `qa.Service.LaunchSession` vốn đã từ chối session QA trùng với session lập trình (`ErrQASessionNotUnique`) hoặc SHA không khớp (`ErrQASHAMismatch`).

### Các công cụ của extension (`vtx-orchestrator.ts`)

Được đăng ký bằng `pi.registerTool`, `parameters` có kiểu qua TypeBox, `outputSchema` + `structuredContent` cho bằng chứng. Mỗi công cụ là một RPC mỏng tới spine; service quyết định, không phải agent.

| Công cụ | Mức phơi bày | Annotation | Lệnh gọi bên dưới | Đường ray |
|---|---|---|---|---|
| `vtx_plan` | `direct` | readOnly | Metadata của `RegistryService` + sự kiện outbox | Lưu DAG tác vụ; phát SSE |
| `subagent` gốc | `model-only` (Pi) | — | Tiến trình con `pi` chạy nền trước | Cổng `tool_call`: allowlist của agent, ngân sách uỷ thác, lease, ghim cwd/phạm vi; từ chối ghi đè `workflow`/`chain`/`tasks`/`async`/`model` |
| `vtx_verify` | `direct` | readOnly | `VerificationService.VerifyRun` | Bắt buộc có dòng bằng chứng |
| `vtx_qa` | `direct` | readOnly | `qa.LaunchSession` / `SubmitVerdict` | QA ≠ coding, đúng SHA |
| `vtx_gate` | `direct` | readOnly | `gate.Evaluate` | Đọc bằng chứng từ DB; đầu vào của agent không thể đặt PASS |
| `vtx_open_pr` | `direct` | `destructiveHint` | `PRService.OpenDraftPR` | Từ chối trừ khi cổng PASS (service đã thực thi điều này) |
| `vtx_advance` | `direct` | — | `RegistryService.TransitionRun` | CAS phiên bản + fence theo lease epoch |
| `vtx_block` / `vtx_escalate` | `direct` | — | `TransitionRun(block)` + sự kiện cho người vận hành | Kiểm toán actor/lý do/correlation |

`vtx_gate` và `vtx_open_pr` **không nhận tham số phán quyết**; chúng truyền `run_id` và spine tự tính lại quyết định từ bằng chứng đã commit. Đây là hiện thực cụ thể của FR-QA-002.

### Các lifecycle hook (`pi.on`)

| Hook | Mục đích | Hành vi khi lỗi |
|---|---|---|
| `session_start` | Mở socket tới spine, đăng ký lượt chạy, lấy đặc tả/ngữ cảnh, khởi động heartbeat → `RenewLease` | Không kết nối được spine ⇒ không tiếp tục (fail closed) |
| `session_shutdown` | Đóng socket idempotent, xả bằng chứng lần cuối, dừng heartbeat | Phải hội tụ qua cancel/reload/exit |
| `before_agent_start` | Tiêm đặc tả + tiêu chí chấp nhận vào `systemPromptOptions`; đặt công cụ hoạt động theo từng giai đoạn | Giữ nguyên các trường không thuộc quyền sở hữu của nó |
| `tool_call` | Phân quyền mọi công cụ: allowlist, ngân sách, điều kiện tiên quyết là đang giữ lease, khả năng kết nối spine; viết lại đầu vào của `subagent` gốc để ghim cwd/phạm vi agent và buộc chạy nền trước | Chặn bằng `{block:true, reason}` khi bất kỳ kiểm tra nào thất bại; handler lỗi cũng chặn |
| `turn_end` / `agent_before_settle` | Guard ngân sách và điều kiện dừng; giới hạn số lần tiếp tục | Dừng tiếp tục; phát `vtx_block` khi vòng lặp mất kiểm soát |
| `tool_result` | Che bí mật trước khi lưu/đồng bộ | — |

Các tài nguyên sống lâu (socket, timer heartbeat) được khởi tạo trong `session_start`, **không bao giờ** trong factory — trong một số lần gọi, Pi nạp extension mà không khởi tạo session. Trạng thái bền vững không thuộc ngữ cảnh (DAG tác vụ, bộ đếm ngân sách, id uỷ thác) dùng `pi.appendEntry()`; trạng thái phụ thuộc nhánh được dựng lại từ `ctx.sessionManager.getBranch()` khi khởi động. Bằng chứng cho dashboard được trả về dưới dạng `structuredContent` của công cụ và được đẩy tới spine, nơi sở hữu việc lưu trữ.

### Go spine tool server

Một server nội bộ mới phơi bày các service hiện có qua unix socket (JSON lines), chỉ extension tiêu thụ. Nó **không thêm logic nghiệp vụ** — xác thực, giải mã, gọi service, trả về kết quả có cấu trúc — và dùng lại đúng mẫu xác thực kiểu `QA_AGENT_AUTH_TOKEN` hiện có.

```
internal/orchestration/spineserver/   (new)
  server.go   — unix-socket listener, request routing, auth, redaction
  tools.go    — one handler per vtx_* tool → existing service call
cmd/worker/spine.go                   — `worker spine` process mode (Postgres-only; no Temporal)
```

Các handler ánh xạ 1:1 tới các service đã được dựng trong `cmd/api/main.go` (`WithQuality`, `WithPullRequests`), phơi bày qua socket thay vì HTTP. Khi một service cần lease epoch hay phiên bản, extension truyền những gì spine đã cấp cho nó tại `session_start` và service kiểm tra lại qua CAS. Chế độ `worker spine` tuân theo quy tắc "một ranh giới tiến trình cho mỗi chế độ" và độc lập với việc Temporal có sẵn hay không.

### Hợp đồng đặc tả

Do `requirement.Service` của VTX-6 tạo ra và được tiêm qua `before_agent_start`:

```yaml
run_id: <uuid>
goal: <one-line objective>
acceptance_criteria: [<criterion>, ...]   # QA verifies against the exact SHA
repo: { url, base_ref, worktree_path }
test_baseline: <command(s) + expected>
allowed_tools: [vtx_plan, vtx_verify, vtx_qa, vtx_gate, vtx_open_pr, vtx_advance, vtx_block]
delegation: { agents: [vtx-coder, vtx-qa, vtx-reviewer], max_parallel: 3, qa_independent: true }
budget: { max_turns: N, max_tokens: M, wall_clock_ms: T, max_delegations: K }
stop_conditions: [gate_pass_and_pr_open, budget_exhausted, blocked, no_progress]
lease: { owner, epoch, expires_at, renew_interval_ms }
```

`max_parallel` bằng `MaxAdmissionSlots`; `qa_independent` là bất biến, không thể thương lượng qua đặc tả. Nội dung đặc tả bắt nguồn từ Jira là **đầu vào không đáng tin**.

### Truyền tải

Unix domain socket (đường dẫn qua env, tương tự `HERDR_SOCKET_PATH`), JSON phân tách bằng dòng mới. Yêu cầu `{ id, tool, run_id, lease_epoch, args }`; phản hồi `{ id, ok, structuredContent | error }`. Chỉ extension khởi tạo; spine không bao giờ khởi tạo. Heartbeat là một timer phía extension gọi `RenewLease`; socket EOF hoặc mất heartbeat khiến spine đánh dấu session bị sự cố và lượt chạy chuyển `retry_wait`/`failed` qua policy — không bao giờ âm thầm `completed`.

### Ánh xạ tới Pi ExtensionAPI

Dựa trên Pi v1.4.0: `registerTool(ToolDefinition)` với `parameters` TypeBox, `outputSchema`, và `structuredContent`; `exposure:"model-only"` với `reachesTools`/`prepareLoadout`; `examples/extensions/subagent` cùng frontmatter `.pi/agents/*.md`; `before_agent_start` và `setActiveTools`; `tool_call` trả về `{block, reason}` (handler lỗi thì chặn, theo `permission-gate.ts`); `session_start`/`session_shutdown`/`ctx.shutdown()`; `appendEntry`/`getBranch`; che thông tin ở `tool_result`.

## Mức độ bảo đảm các bất biến

| SRS ID | Cách A1 bảo toàn |
|---|---|
| FR-QA-001 / FR-QA-002 / FR-QA-003 | Tiến trình con `vtx-qa` riêng biệt cùng các kiểm tra danh tính/SHA không đổi; `vtx_gate` không nhận phán quyết và `gate.Evaluate` đọc bằng chứng đã commit; `vtx_open_pr` đọc lại trạng thái của cổng. |
| FR-PR-001 | `OpenDraftPR` từ chối trước mọi lệnh gọi GitHub trừ khi cổng đạt; không tự merge hay deploy. |
| FR-SCH-001 / FR-SCH-002 / FR-SCH-003 / FR-SCH-004 | `MaxAdmissionSlots` trong spine; mọi RPC thay đổi trạng thái đều mang `lease_epoch` và CAS kiểm tra lại (lease cũ ⇒ loại bỏ + kill session); cwd của `subagent` được ghim vào worktree đã cấp phát; việc đối soát vẫn thuộc VTX-4. |
| FR-AGT-001/002/003, FR-ERR-001 | Dùng lại supervisor/adapter của VTX-7; `test_double=true` không thể thoả mãn nghiệm thu agent thật; không thử lại trong cùng phiên cho mỗi attempt, ngân sách thuộc VTX-11. |
| NFR-AUD/REL/SEC-001 | Bằng chứng được đồng bộ qua spine (một bên ghi duy nhất); che thông tin ở `tool_result`; socket EOF ⇒ session bị sự cố; extension không giữ thông tin xác thực DB/GitHub; mọi cổng đều fail closed. |

## Ghi chú vận hành / Xử lý sự cố

### Ràng buộc headless (quan trọng)

VTX gọi Pi bằng `pi --mode json -p --no-session <prompt>`. Ở chế độ JSON/print, `ctx.hasUI === false` và **không** có `ctx.ui.confirm`:

- Session orchestrator phải **bỏ `--no-session`** (nó cần một session bền vững cho DAG tác vụ) — đây là một adapter/profile mới, không phải adapter coding chuyên trách.
- Mọi phân quyền đều lập trình được và fail-closed; mẫu xác nhận UI của `permission-gate.ts` không dùng được. Các công cụ nguy hiểm (`vtx_open_pr`) được kiểm soát bởi trạng thái spine, không phải bởi prompt cho người; người vận hành thao tác qua dashboard/operator API hiện có.
- Tiến trình con của `subagent` gốc giữ `--mode json` và không nạp extension của orchestrator, nên nó không bao giờ chạm tới spine. Pi 0.83 đăng ký `subagent` với mức phơi bày `model-only`, mà `ctx.executeTool()` không gọi được — không thể bọc nó, nên model gọi trực tiếp `subagent` và cổng `tool_call` viết lại lệnh gọi đó.

### Bảo mật và tin cậy

- **Extension = toàn quyền OS trong cùng tiến trình; agent cục bộ trong dự án là prompt do repo kiểm soát.** Chỉ nạp `vtx-orchestrator.ts` từ repo; `.pi/agents/*.md` có thể chỉ dẫn read/bash, nên chúng nằm trong repo dưới sự review với allowlist profile tối thiểu (`vtx-qa` chỉ đọc).
- **Đặc tả/Jira không đáng tin ⇒ prompt injection.** Tiêu chí chấp nhận và nội dung issue là dữ liệu, không phải chỉ thị. Các biện pháp: allowlist công cụ cố định, cổng `tool_call`, phân quyền phía spine, không có thông tin xác thực trong env của agent, và các quyết định cổng/PR được tính lại từ bằng chứng — một lệnh "approve" bị tiêm vào cũng không thể đạt.
- **Bí mật.** Env của tiến trình con chỉ gồm các tên trong allowlist, giá trị không bao giờ được serialize, và việc che thông tin ở `tool_result` chạy trước khi lưu. **Rủi ro đã biết:** `.pi/.mcp.json` chứa Jira API token dạng văn bản thuần (đã gitignore, chưa commit) — hãy chuyển sang env/secret store và xoay vòng token (OD-ORCH-05).

### Các chế độ lỗi

| Sự cố | Cách phát hiện | Phản ứng |
|---|---|---|
| Uỷ thác/vòng lặp mất kiểm soát | Guard ngân sách ở `turn_end`/`agent_before_settle` (lượt/token/thời gian thực/ số lần uỷ thác) | Dừng tiếp tục; `vtx_block` + leo thang |
| Không kết nối được spine | kết nối socket/EOF, lỗi RPC | Fail closed: chặn công cụ, đánh dấu session bị sự cố, policy → `retry_wait`/`failed` |
| Mất lease giữa lượt chạy | `RenewLease` trả `ErrStaleEpoch`/`ErrWorktreeLeaseLost` | Loại bỏ lần thử, kill nhóm tiến trình session (`lease_lost`), không áp dụng tác dụng phụ nào |
| Session QA == session coding | `ErrQASessionNotUnique` | Từ chối; uỷ thác lại cho một tiến trình con QA mới |
| SHA lệch sau QA | `ErrQASHAMismatch` | Vô hiệu hoá bằng chứng; cổng không thể PASS |
| Agent tự nhận thành công mà không có commit | Spine thu SHA qua `gitops.Git.HeadSHA` | Không có SHA ⇒ không advance; thử lại/đánh dấu thất bại |

## Các giai đoạn triển khai

- **Giai đoạn 0 — Nền tảng (tài liệu này).** Xác nhận A1, chữ ký ExtensionAPI, các điểm nối của spine. *(đã xong)*
- **Giai đoạn 1 — Spine tool server.** `internal/orchestration/spineserver` + chế độ `worker spine` qua unix socket; xác thực, che thông tin, mỗi handler một bài kiểm thử; được điều khiển bởi một client kiểm thử.
- **Giai đoạn 2 — Bộ khung extension.** Vòng đời socket, toàn bộ công cụ `vtx_*`, cổng `tool_call` fail-closed, tiêm đặc tả; đã kiểm chứng headless.
- **Giai đoạn 3 — Agent chuyên trách + uỷ thác.** `.pi/agents/{vtx-coder,vtx-qa,vtx-reviewer}.md`, `.pi/prompts/vtx-run.md`, nối `subagent`, heartbeat lease.
- **Giai đoạn 4 — Ngân sách/guardrail + bằng chứng→SSE→dashboard.** Điều kiện dừng, che thông tin, kế hoạch/uỷ thác hiển thị trong buồng lái.
- **Giai đoạn 5 — Bằng chứng E2E.** E2E-01/03/04/05/06/07 với một orchestrator `pi` thật; bất cứ điều gì không thể kiểm chứng đều được báo BLOCKED/NOT VERIFIED, không bao giờ tự PASS. Mỗi giai đoạn kết thúc với `make test-boundaries vet typecheck test build` sạch.

## Hạng mục mở

| ID | Câu hỏi | Khuyến nghị |
|---|---|---|
| OD-ORCH-01 | Truyền tải: unix socket hay HTTP nội bộ | **Unix socket** — có tiền lệ herdr, không cần port/egress, xác thực đơn giản nhất qua quyền của socket + token. |
| OD-ORCH-02 | Uỷ thác: `subagent` của Pi (spawn `pi`) hay `ctx.executeTool` trong cùng tiến trình | **`subagent`** — cửa sổ ngữ cảnh riêng biệt khớp với cách ly theo từng lượt chạy. |
| OD-ORCH-03 | Vị trí orchestrator: chế độ `worker orch` mới hay host của agent-runtime | Dùng lại **host của agent-runtime** với adapter/profile `orchestrator` mới (bỏ `--no-session`). |
| OD-ORCH-04 | Định tuyến model: một model duy nhất hay orchestrator ≠ model chuyên trách | Tuỳ chọn `registerVirtualModel` / frontmatter `model:` theo từng agent; quyết định sau khi có dữ liệu chi phí của Giai đoạn 3. |
| OD-ORCH-05 | Jira token trong `.pi/.mcp.json` | Chuyển sang env/secret store; **xoay vòng** token đã bị lộ. |
| OD-ORCH-06 | Orchestrator tự viết mã hay chỉ uỷ thác? | **Chỉ uỷ thác** — orchestrator lập kế hoạch/ra cổng; `vtx-coder` viết mã. Giữ chi phí, độ trễ và kiểm toán trong sạch. |

## Kế hoạch kiểm chứng

- **Unit:** từng handler của spine chạy với service thật qua một client socket giả (xác thực, che thông tin, CAS theo lease epoch); cổng `tool_call` phía TS, tiêm đặc tả, guard headless (`ctx.hasUI === false`).
- **Tích hợp / bất biến / E2E:** một lượt chạy đã gieo dữ liệu đi từ `preparing → completed` với một `pi` thật (hoặc một double có dán nhãn được báo NOT VERIFIED); cổng không thể PASS khi thiếu bằng chứng; QA ≠ coding; lệch SHA làm mất hiệu lực; admission ≤3; mất lease fence các tác dụng phụ; SRS §9.2 E2E-01/03/04/05/06/07 tại một SHA được ghim.

## Liên quan

- [Home](Home)
- [Architecture](Architecture)
- [Môi trường chạy agent](Agent-Runtime)
- [Lập lịch (Scheduler)](Scheduler)
- [QA độc lập](Independent-QA)
- [Cổng chất lượng](Quality-Gate)
- [Draft PR](Draft-PR)
- [Dashboard](Dashboard)
- [Vòng đời worktree](Worktree-Lifecycle)
