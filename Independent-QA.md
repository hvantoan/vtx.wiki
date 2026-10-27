# QA độc lập (Independent QA) — Phán quyết gắn với đúng một commit

> **Mốc:** VTX-9 · **Trạng thái:** Bản nháp để triển khai (làn thiết kế C) · **Nguồn:** [docs/design/vtx-9-independent-qa.md](https://github.com/hvantoan/vtx/blob/main/docs/design/vtx-9-independent-qa.md)

## Tổng quan

FR-QA-001 yêu cầu QA phải được thực hiện bởi một agent **không cùng danh tính** với agent lập trình, đánh giá **đúng commit SHA** mà lượt chạy tạo ra cùng với bằng chứng kiểm thử. VTX-9 triển khai điều đó thành ba mối quan tâm riêng biệt:

1. **Thu thập bằng chứng** — mọi artifact làm căn cứ cho một phán quyết (đầu ra kiểm thử, log build, độ phủ, ghi chú đánh giá của QA) được lưu thành một dòng `evidence_artifacts` bất biến, gắn với `commit_sha` và `run_id`/`attempt`.
2. **Đánh giá độc lập** — một session agent QA được khởi tạo qua môi trường chạy VTX-7 dưới một profile `qa` riêng: session ID riêng, principal riêng (`qa-agent`), công cụ chỉ đọc (không commit, không push, không ghi ra ngoài vùng nháp). Agent QA chạy lại đường cơ sở kiểm thử trong worktree của lượt chạy, được checkout tại đúng `commit_sha` đã ghi trên `task_runs` lúc khởi tạo.
3. **Ghi nhận phán quyết** — phán quyết là một dòng trong cơ sở dữ liệu, không phải một tin nhắn chat. `QAService.SubmitVerdict` ghi `qa_verdicts` + liên kết bằng chứng + kiểm toán + outbox trong một transaction, theo đúng mẫu claim → mutate → audit → outbox như `RegistryService`.

Phán quyết **không** tự nó đưa lượt chạy tiến lên. Orchestrator chỉ advance `qa → quality_gate` sau khi đã có một dòng phán quyết cho `commit_sha` hiện tại của lượt chạy; guard chuyển trạng thái dùng chung (với VTX-10) thực thi điều này một cách nguyên tử bên trong transaction chuyển trạng thái.

### Tính độc lập, được thực thi ở ba tầng

| Tầng | Cơ chế |
|---|---|
| Danh tính | QA chạy dưới profile agent `qa` với principal của session là `qa-agent`. Phán quyết lưu `qa_session_id` và `qa_agent_identity`, và service từ chối phán quyết có QA session ID trùng với session ID lập trình đã ghi. |
| Dữ liệu | QA nhận đường dẫn worktree, `commit_sha`, và manifest đường cơ sở kiểm thử — không bao giờ nhận bản ghi hội thoại, tự đánh giá hay lý lẽ của agent lập trình. |
| Thời điểm | QA tự thực thi lại kiểm thử. Đầu ra của agent lập trình được chấp nhận như bằng chứng *bổ sung* (`producer='coding_agent'`) nhưng không bao giờ thoả mãn điều kiện bắt buộc "lần chạy kiểm thử do QA thực thi". |

## Phạm vi / Yêu cầu

| SRS ID | Yêu cầu | Quyết định thiết kế |
|---|---|---|
| FR-QA-001 | QA độc lập, danh tính riêng, đúng SHA + bằng chứng kiểm thử | QA chạy qua VTX-7 dưới `QAProfile`; danh tính session được khẳng định là khác biệt trong `SubmitVerdict`; phán quyết được ràng buộc vào một cột `commit_sha`. |
| FR-QA-003 | SHA thay đổi sau QA làm bằng chứng trước đó mất hiệu lực | Bằng chứng và phán quyết khoá theo SHA. Các guard `qa→quality_gate` và `quality_gate→pr_draft` yêu cầu `verdict.commit_sha == task_runs.commit_sha`, được đánh giá trên dòng đã khoá `FOR UPDATE`. `run.evidence_invalidated.v1` được phát khi SHA thay đổi. |
| FR-AGT-002 | Bắt tay host agent, huỷ, streaming, dọn dẹp | QA dùng lại cổng `AgentRunner` của VTX-7 với `QAProfile`; việc huỷ được gọi khi lượt chạy chuyển sang `cancel`/`fail`. |
| FR-REG-005 | Các bước chuyển thực thi actor/CAS/lease một cách nguyên tử | Guard `qa→quality_gate` chạy bên trong chính `pgx.Tx` đang khoá dòng của lượt chạy; không có quyết định guard nào được đưa ra ngoài khoá. |
| FR-ERR-001 | Thử lại có giới hạn, thất bại kết thúc kèm bằng chứng | Sự cố QA được phân loại `agent_crashed`/`lease_lost` (có thể thử lại theo VTX-11). Phán quyết `fail` là một kết quả chức năng, không phải lỗi hạ tầng (quyết định mở D-9.4). |
| NFR-AUD-001 | Truy vết issue→intent→run→SHA→PR; không có bí mật | Phán quyết mang `correlation_id`, `run_id`, `commit_sha`, `qa_session_id`; bản ghi kiểm toán nhận `metadata.qa_verdict_id`; giá trị `uri` của bằng chứng lưu object key, không bao giờ lưu thông tin xác thực. |
| NFR-CON-001 | Nhiều bên ghi đồng thời, chỉ một lần commit thắng | Việc gửi phán quyết khoá dòng của lượt chạy; bên gửi thứ hai cho cùng `(run_id, attempt)` sẽ đụng unique index → 409 `ErrQAVerdictConflict`. |
| NFR-REL-001 | Không mất trạng thái khi sự cố | Phán quyết + bằng chứng + outbox commit nguyên tử; sự cố trước khi commit để lượt chạy ở `qa` cho sweeper phục hồi của VTX-11. |
| NFR-MAINT-001 | Tuân thủ hợp đồng tại đúng SHA | `qa.verdict_recorded.v1` được đánh phiên bản schema trong `contract-drafts/vtx9-11-events.json`; một contract test ghim payload. |
| NFR-SEC-001 | Đặc quyền tối thiểu, API nội bộ fail-closed | `SubmitVerdict` chỉ truy cập được trên listener nội bộ với principal `qa-agent`; các header danh tính giả bị loại bỏ tại gateway. |

## Thiết kế

### Mô hình dữ liệu (migration `00009`, chỉ bổ sung)

**`evidence_artifacts`** — bằng chứng bất biến; `commit_sha` là ràng buộc làm cho FR-QA-003 có thể thực thi được.

| Cột | Ghi chú |
|---|---|
| `artifact_id` | khoá chính UUID |
| `run_id`, `task_id`, `attempt` | FK tới run/task và attempt tại thời điểm tạo |
| `kind` | `test_results`, `build_log`, `lint_report`, `coverage`, `qa_review`, `qa_test_run`, `ci_status`, `diff_summary` |
| `uri` | Object key hoặc đường dẫn tương đối trong repo; không bao giờ là URL chứa thông tin xác thực |
| `sha256` | Hash nội dung; kiểm tra phát hiện sửa đổi khi truy xuất |
| `commit_sha` | SHA chính xác được đánh giá |
| `producer` | `coding_agent`, `verifier`, `qa_agent`, `github_ci`, `system` |
| `producer_session_id` | Session agent khi bên tạo là agent |
| `metadata`, `created_at` | Metadata tự do và mốc thời gian |

**`qa_verdicts`** — đúng một phán quyết cho mỗi `(run_id, attempt)`; các lần thử lại có dòng mới và lịch sử chỉ ghi thêm.

| Cột | Ghi chú |
|---|---|
| `verdict_id` | khoá chính UUID |
| `run_id`, `task_id`, `attempt` | Danh tính; duy nhất trên `(run_id, attempt)` |
| `commit_sha` | SHA chính xác mà agent QA đã đánh giá |
| `verdict` | `pass`, `fail`, `inconclusive` |
| `findings` | Mảng JSONB gồm `{severity: blocker / major / minor / info, category, summary, path?, line?, evidence_artifact_id?}` |
| `qa_session_id`, `qa_agent_identity` | Session và principal của VTX-7 (ví dụ `qa-agent:pi@0.x`) |
| `coding_session_id` | Bản chụp phục vụ việc khẳng định tính độc lập |
| `evaluated_at`, `correlation_id`, `created_at` | Các trường kiểm toán |

**`qa_verdict_evidence`** là bảng nối `(verdict_id, artifact_id)`. Bằng chứng của QA phải có ít nhất một dòng với `producer='qa_agent'` và `kind='qa_test_run'`; điều này được thực thi ở tầng service, không phải bằng ràng buộc, để bằng chứng bổ sung có thể đến độc lập. `task_runs` không cần cột mới — `commit_sha`, `attempt`, và `correlation_id` đã có sẵn.

### Kiểu miền và lỗi

Các giá trị trên đường truyền của `QAVerdict` được đóng băng theo hợp đồng: `pass`, `fail`, `inconclusive`. Các lỗi có kiểu ánh xạ sang HTTP 409:

| Lỗi | Ý nghĩa |
|---|---|
| `ErrQAVerdictConflict` | Đã tồn tại một phán quyết cho attempt này |
| `ErrQASessionNotUnique` | Session QA trùng với session lập trình |
| `ErrQAEvidenceMissing` | Thiếu bằng chứng `qa_test_run` bắt buộc |
| `ErrQASHAMismatch` | SHA của phán quyết không khớp với lượt chạy |

### Các cổng (ports)

| Cổng | Trách nhiệm |
|---|---|
| `QAService` | `LaunchSession`, `SubmitVerdict`, `VerdictForSHA`, `ListEvidence` — đường ghi duy nhất cho kết quả QA |
| `QAStore` | `SubmitVerdictTx` (khoá lượt chạy, kiểm tra SHA, kiểm tra tính độc lập, phán quyết + liên kết + kiểm toán + outbox trong một `pgx.Tx`), `GetVerdict`, `LatestVerdictForSHA`, `ListEvidence`, `InsertEvidence` |
| `AgentRunner` | Điểm nối VTX-7: `StartSession(profile, workSpec)`, `CancelSession`; VTX-9 cung cấp profile, không tạo cơ chế truyền tải mới |
| `WorktreeReader` | `PathForRun`, `HeadSHA` (`git rev-parse HEAD`), `CheckoutSHA` (checkout detached) |

`LaunchQACommand` mang `RunID` và `ExpectedVersion` (CAS: lượt chạy vẫn phải ở `qa` tại phiên bản đó). `SubmitVerdictCommand` mang `RunID`, `CommitSHA`, `Verdict`, `Findings`, `EvidenceIDs`, `QASessionID`, `QAIdentity`, `CodingSessionID`, và `CorrelationID`.

### Quy tắc gửi phán quyết (`SubmitVerdictTx`)

1. `GetTaskRunForUpdate`; lượt chạy phải tồn tại, đang ở `qa`, và chưa kết thúc.
2. `cmd.CommitSHA == locked.commit_sha`, nếu không → `ErrQASHAMismatch`.
3. `cmd.QASessionID !=` session ID lập trình đã khoá, nếu không → `ErrQASessionNotUnique` (session ID lập trình được chụp từ `task_run_events.metadata.coding_session_id` lúc khởi tạo).
4. `EvidenceIDs` phải gồm ≥1 artifact với `producer='qa_agent'`, `kind='qa_test_run'`, và `commit_sha` khớp, nếu không → `ErrQAEvidenceMissing`.
5. Chèn phán quyết; unique index biến bên gửi thứ hai thành `ErrQAVerdictConflict` (409).
6. Chèn các dòng nối `qa_verdict_evidence` và thêm `qa.verdict_recorded.v1` trong cùng transaction.

Việc tải lên bằng chứng là idempotent theo nội dung: khử trùng lặp theo `(uri, sha256)` trong service, các dòng chỉ được chèn, và tải lại nội dung giống hệt sẽ trả về dòng đã có.

### API nội bộ (chi)

| Phương thức | Đường dẫn | Principal | Mục đích |
|---|---|---|---|
| POST | `/internal/v1/runs/{run_id}/qa/session` | `orchestrator` | Khởi tạo session QA (idempotent theo run+attempt) |
| POST | `/internal/v1/runs/{run_id}/qa/verdict` | `qa-agent` | Gửi phán quyết kèm các ID bằng chứng |
| GET | `/internal/v1/runs/{run_id}/qa/verdict?sha=` | `operator`, `orchestrator` | Đọc phán quyết cho một SHA chính xác |
| GET | `/internal/v1/runs/{run_id}/evidence?sha=` | `operator`, `orchestrator` | Liệt kê bằng chứng cho dashboard |

`POST …/qa/verdict` xác thực `qa-agent` đúng theo cách xác thực nội bộ của webhook — fail-closed. Agent QA không bao giờ gọi `TransitionRun`; nó là bên tạo bằng chứng, không phải actor chuyển trạng thái, nên enum actor không thay đổi.

## Luồng xử lý

```mermaid
flowchart TD
    A[verifying → qa: bằng chứng VTX-8 tại commit_sha] --> B[LaunchSession: lượt chạy bị khoá ở qa tại ExpectedVersion, lease hợp lệ]
    B --> C[Tiến trình con QA: checkout detached tại commit_sha]
    C --> D[Chạy lại kiểm thử; ghi artifact qa_test_run + qa_review]
    D --> E[Transaction SubmitVerdict]
    E --> F{các kiểm tra}
    F -->|SHA không khớp| G[409 ErrQASHAMismatch]
    F -->|session trùng session coding| H[409 ErrQASessionNotUnique]
    F -->|thiếu qa_test_run| I[409 ErrQAEvidenceMissing]
    F -->|tất cả đạt| J[Chèn phán quyết + liên kết + outbox qa.verdict_recorded.v1]
    J --> K{phán quyết}
    K -->|pass hoặc fail| L[cho phép advance qa → quality_gate]
    K -->|inconclusive| M[giữ ở qa để người vận hành quyết định]
```

### Tương tác với máy trạng thái

- **Đầu vào:** `verifying --advance--> qa` trở nên hoạt động khi có bằng chứng VTX-8 cho `task_runs.commit_sha` (guard do VTX-10 sở hữu, dùng chung triển khai).
- **Khi ở `qa`:** `LaunchSession` yêu cầu lượt chạy đã khoá phải ở `qa` tại `ExpectedVersion` với lease hợp lệ. Khởi tạo là một tác dụng phụ cần lease, do actor orchestrator thực hiện.
- **Đầu ra:** `qa --advance--> quality_gate` (actor `orchestrator`, cần lease) được bảo vệ bởi một dòng phán quyết có `commit_sha` bằng với SHA của lượt chạy đã khoá và phán quyết là `pass` hoặc `fail`. `inconclusive` chặn việc advance và được đưa lên cho người vận hành — xử lý như `blocked`, không thử lại một cách mù quáng.
- **SHA thay đổi khi đang ở `qa`** (một lần amend muộn bất thường): phán quyết đang chờ sẽ thất bại `ErrQASHAMismatch`; phán quyết đã ghi trước đó vẫn nằm trong lịch sử nhưng không guard nào chấp nhận nó. Nhánh ghi commit của VTX-8 phát `run.evidence_invalidated.v1`.
- **Thử lại:** `retry_wait --retry_due--> qa` vào lại QA và yêu cầu một phán quyết *mới*, vì phán quyết khoá theo `(run_id, attempt)`.

## Ghi chú vận hành / Xử lý sự cố

| Sự cố | Phân loại | Cách xử lý |
|---|---|---|
| Tiến trình QA bị sự cố / timeout | `agent_crashed` (có thể thử lại) | `CancelSession`, sau đó VTX-11 `schedule_retry`; lượt chạy dừng ở `retry_wait`, khôi phục về `qa`. |
| Mất lease giữa session | `lease_lost` (có thể thử lại, có giới hạn) | Việc gửi phán quyết thất bại do fencing; sweeper phục hồi áp dụng chính sách VTX-11. |
| SHA của phán quyết không khớp | `ErrQASHAMismatch` | 409; không thử lại thao tác ghi. Orchestrator chỉ khởi tạo lại QA nếu lượt chạy vẫn cần phán quyết, nếu không thì coi là `agent_error`. |
| Phán quyết trùng lặp | `ErrQAVerdictConflict` | 409; đường đọc idempotent trả về phán quyết đã có. |
| Thiếu bằng chứng do QA thực thi | `ErrQAEvidenceMissing` | 409; orchestrator khởi tạo lại hoặc đánh dấu thất bại theo ngân sách attempt. |
| Phán quyết `inconclusive` | không phải lỗi | Lượt chạy vẫn ở `qa`; bản ghi kiểm toán ghi sự kiện phán quyết; người vận hành quyết định block hay lên lịch lại. |

## Ma trận kiểm thử

| ID | Kiểm thử | Bằng chứng SRS |
|---|---|---|
| QA-01 | Luồng thành công ghi phán quyết + dòng nối + outbox một cách nguyên tử | FR-QA-001 |
| QA-02 | SHA không khớp khi gửi → `ErrQASHAMismatch`, không ghi dòng nào | FR-QA-003 |
| QA-03 | `qa_session_id == coding_session_id` → `ErrQASessionNotUnique` | tính độc lập FR-QA-001 |
| QA-04 | Phán quyết không có bằng chứng `qa_test_run` → `ErrQAEvidenceMissing` | bằng chứng kiểm thử FR-QA-001 |
| QA-05 | Hai bên gửi đồng thời cho một attempt → đúng một dòng, bên thứ hai nhận 409 | NFR-CON-001 |
| QA-06 | `qa→quality_gate` bị từ chối trước khi có phán quyết, được chấp nhận sau đó | FR-REG-005 / OD-05 |
| QA-07 | `commit_sha` mới sau khi có phán quyết → guard từ chối advance; `run.evidence_invalidated.v1` trong outbox | E2E-05 |
| QA-08 | Sự cố giữa transaction phán quyết và ACK → phát lại là no-op (biên nhận inbox) | NFR-REL-001 |
| QA-09 | `qa.verdict_recorded.v1` hợp lệ theo schema hợp đồng | NFR-MAINT-001 |
| QA-10 | E2E trên staging: session QA thật chạy lại kiểm thử tại SHA, phán quyết được ghi, dashboard hiển thị bằng chứng | E2E-01 |

## Hạng mục mở

| ID | Quyết định | Trạng thái |
|---|---|---|
| D-9.1 | Agent QA là bên tạo bằng chứng, không phải actor chuyển trạng thái mới | **DECIDED** — giữ bề mặt phân quyền của FR-REG-005 khép kín; danh tính session đã được ghi trên phán quyết. |
| D-9.2 | Mang danh tính session lập trình trong `task_run_events.metadata.coding_session_id` và chụp lại trên phán quyết; không thêm cột `task_runs` | **DECIDED** — metadata là điểm nối mở rộng kiểm toán; YAGNI cho tới khi một truy vấn cần cột thật. |
| D-9.3 | `inconclusive` giữ lượt chạy ở `qa` cho người vận hành thay vì tự thử lại | **DECIDED (khuyến nghị)** — "bằng chứng chưa đủ" là ranh giới cần phán đoán của con người; tự thử lại có nguy cơ "mua phán quyết". Được nêu để stakeholder phê duyệt vì nó thêm một bước cho người vận hành. |
| D-9.4 | Phán quyết `fail` không tự thử lại coding trong cùng lượt chạy; cổng ghi `fail` và VTX-11 đánh dấu lượt chạy thất bại (kết thúc) | **STAKEHOLDER** — E2E-04 nói việc thử lại có giới hạn, nhưng SRS §5 không có cạnh `qa→coding`. Các cách hiểu: (a) thử lại = chỉ chạy lại giai đoạn tạm thời [khuyến nghị]; (b) thêm `retry_target` ngược trong VTX-11, sửa ngữ nghĩa miền của VTX-3. |
| D-9.5 | Backend cho `uri` của bằng chứng trong MVP: đường dẫn filesystem dưới `.vtx/evidence/` của worktree, lưu dưới dạng key tương đối trong repo | **DECIDED (khuyến nghị)** — object storage là thay thế về sau, nằm sau `EvidenceStore`; `sha256` giữ cho việc truy xuất có thể kiểm chứng. |
| D-9.6 | QA có phải đánh giá cả diff (review mã) ngoài việc chạy lại kiểm thử? | **STAKEHOLDER** — SRS nói mã/kiểm thử/bằng chứng; phạm vi MVP khuyến nghị là chạy lại kiểm thử cộng với findings có cấu trúc dạng tự do, vì văn bản review của LLM dù sao cũng không thể là điều kiện của cổng. |

## Liên quan

- [Home](Home)
- [Architecture](Architecture)
- [Cổng chất lượng](Quality-Gate)
- [Đường cơ sở yêu cầu](Requirement-Baseline)
- [Bộ chuyển đổi thực thi](Execution-Adapters)
- [Môi trường chạy agent](Agent-Runtime)
- [Điều phối thử lại](Retry-Orchestration)
- [Dashboard](Dashboard)
