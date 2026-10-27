# Đường cơ sở yêu cầu (Requirement Baseline) — Trích xuất và gói dispatch

> **Mốc:** VTX-6 · **Trạng thái:** Bản nháp để triển khai (làn thiết kế A, coordinator viết) · **Nguồn:** [docs/design/vtx-6-requirement-baseline.md](https://github.com/hvantoan/vtx/blob/main/docs/design/vtx-6-requirement-baseline.md)

## Tổng quan

VTX-6 biến một issue Jira thành **dispatch packet** mà agent lập trình sẽ chạy dựa trên: một yêu cầu đã được chuẩn hoá và đóng băng, kèm đường cơ sở kiểm thử được ghi trên `base_sha` của lượt chạy *trước khi* agent chạm vào mã nguồn. Nó tạo ra hai trong ba đầu vào mà FR-AGT-001 yêu cầu — phạm vi và đường cơ sở kiểm thử — còn đầu vào thứ ba (repo/worktree) đến từ VTX-4.

Giai đoạn này chạy bên trong `preparing`. Các artifact của nó là điều kiện tiên quyết cho bước chuyển `preparing → coding`, nên không agent nào có thể khởi động dựa trên một yêu cầu chưa được ghi nhận hoặc một đường cơ sở chưa được đo.

## Phạm vi / Yêu cầu

| SRS ID | Yêu cầu | Quyết định thiết kế |
|---|---|---|
| FR-AGT-001 | Agent nhận phạm vi + repo/worktree + đường cơ sở kiểm thử; phát ra artifact/SHA/log | `AgentDispatch` là hợp đồng dispatch duy nhất: `run_id`, `worktree_path`, `branch`, `base_sha`, `requirement` đã đóng băng, `baseline`, `attempt`. Đầu ra của agent vẫn thuộc VTX-7/8. |
| FR-JIRA-003 | Lấy lại danh tính/trạng thái trước khi tin tưởng | Dùng cùng cổng `IssueFetcher`, cùng cơ chế thử lại có giới hạn và che thông tin như lúc tiếp nhận; ghi `fetched_at` để QA phát hiện packet cũ. |
| FR-REG-007 | Các giai đoạn phía sau không được giả lập chạy | `preparing → coding` yêu cầu có một dòng `run_requirements` **và** một dòng `verification_runs` loại baseline cho `(run_id, base_sha)`; thiếu một trong hai sẽ trả `ErrEvidenceInvalid` (409). |
| FR-QA-002/003 | Cổng cần bằng chứng thật gắn với một SHA | Đường cơ sở được khoá theo `subject_commit_sha=base_sha`; phần kiểm chứng sau agent được khoá theo SHA của agent; phép so sánh được nêu tường minh trong điều kiện của cổng (VTX-10 C4). |
| NFR-AUD-001 | Truy vết issue → intent → run → SHA → PR | `run_requirements.intent_id` cùng `issue_snapshot` đóng băng những gì Jira nói tại thời điểm dispatch; `requirement_hash` được ghi vào `task_run_events.metadata`. |
| NFR-REL-001 | Không mất trạng thái khi sự cố | Dòng yêu cầu, dòng đường cơ sở và các sự kiện outbox đều được ghi trong một transaction riêng; việc trích xuất và đo đường cơ sở có tính idempotent. |
| NFR-OPS-001 | Có thể quan sát | Sự kiện `run.requirement_ready.v1` và `run.baseline_recorded.v1`; `RunDetailView` hiển thị số lượng AC và trạng thái đường cơ sở. |
| UC-04 | Hành trình lập trình + QA độc lập | Nửa đầu của UC-04: bằng chứng sẵn sàng để dispatch tồn tại trước khi agent chạy, và VTX-9 dùng lại đúng packet đó để QA đánh giá yêu cầu, chứ không đánh giá bản tóm tắt của agent. |

## Thiết kế

### Mô hình dữ liệu: `run_requirements`

Một dòng cho mỗi lượt chạy (`run_id` là khoá chính), được ghi bởi migration `00006_requirements.sql`.

| Cột | Kiểu | Mục đích |
|---|---|---|
| `run_id` | `UUID` PK | FK tới `task_runs`, xoá theo cascade |
| `intent_id` | `UUID` | FK tới `execution_intents`; bảo toàn chuỗi kiểm toán |
| `jira_site_id`, `issue_id`, `issue_key` | `TEXT` | Danh tính Jira ghi lại tại thời điểm fetch |
| `requirement_version` | `TEXT` | Phiên bản schema của packet, ví dụ `vtx-req/v1` |
| `requirement_hash` | `TEXT` | SHA-256 của packet chuẩn hoá; các giai đoạn sau ghim vào giá trị này |
| `summary` | `TEXT` | Tóm tắt issue đã chuẩn hoá |
| `acceptance_criteria` | `JSONB` | `string[]` tiêu chí chấp nhận đã chuẩn hoá |
| `issue_snapshot` | `JSONB` | Các trường đã fetch với thông tin bí mật được loại bỏ |
| `fetched_at` | `TIMESTAMPTZ` | Thời điểm fetch lại Jira (tín hiệu cho biết dữ liệu cũ) |
| `created_at` | `TIMESTAMPTZ` | Thời điểm tạo dòng |

Đường cơ sở **không** có bảng riêng. Nó dùng lại `verification_runs` của VTX-8 với `kind='baseline'`, `subject_commit_sha=base_sha`, và `status IN ('passed','failed','inconclusive')`, nhờ đó mọi loại bằng chứng đã thực thi nằm trong một bảng để VTX-8/9/10 đọc.

### Bố cục package

```
internal/requirement/
  extractor.go   // FetchIssue → normalize → persist
  packet.go      // RequirementPacket struct + canonical hash
  baseline.go    // BaselineRecorder: run suite on base_sha
  dispatch.go    // AgentDispatch assembler (VTX-7 handoff)
  ports.go       // Store + JiraFetcher + SuiteRunner interfaces
```

### Quy tắc trích xuất

- **Thứ tự ưu tiên nguồn AC:** trường tuỳ biến `JIRA_AC_FIELD` → phân tích tiêu đề `## Acceptance Criteria` → các mục checklist `- [ ]` → danh sách rỗng. Kết quả rỗng được ghi là `ac_count=0` và **không bao giờ được tự tạo**. Cổng vẫn có thể đạt dựa trên bằng chứng của suite; QA gắn cờ `no_ac` trong ngữ cảnh phán quyết của mình.
- **Nội dung snapshot:** summary, description (markdown), nhãn, độ ưu tiên, `issuelinks` (`blocks` / `is blocked by`), khoá subtask, `fixVersions`. Thông tin xác thực và nội dung bình luận bị loại trừ theo NFR-SEC-001.
- **Hash:** SHA-256 trên JSON chuẩn hoá với các khoá đã sắp xếp.
- **Phiên bản hoá:** một dòng cho mỗi lượt chạy (PK). Chỉ được trích xuất lại khi lượt chạy còn ở `preparing` và ghi đè một cách nguyên tử, không tăng bất kỳ phiên bản nào. Hash trong metadata kiểm toán chính là thứ các giai đoạn sau ghim vào.
- **Ranh giới tin cậy:** issue luôn được fetch lại qua `IssueFetcher`; payload webhook không bao giờ được tin tưởng (theo tiền lệ FR-JIRA-003).

### Quy tắc đường cơ sở

- Lệnh lấy từ `BASELINE_CMD` (mặc định `make test`), được VTX-8 `Runner` thực thi trong worktree của lượt chạy, dưới cùng ranh giới thực thi và cùng cách thu thập đầu ra.
- `base_sha` là base đã ghi của worktree (`worktrees.base_sha`).
- Đường cơ sở `failed` **không chặn dispatch**. Nó được ghi là `baseline_status='failed'` trong `AgentDispatch`, và QA coi các hồi quy trong suite của agent là delta.
- Timeout là `BASELINE_TIMEOUT` (mặc định 15 phút); khi timeout sẽ ghi `status='inconclusive'`.

### Hợp đồng bàn giao `AgentDispatch`

```json
{
  "run_id": "uuid", "attempt": 1,
  "worktree_path": "…", "branch": "vtx/run-<id>", "base_sha": "…",
  "requirement": {
    "issue_key": "VTX-3", "summary": "…",
    "acceptance_criteria": ["…"],
    "requirement_version": "vtx-req/v1", "requirement_hash": "…"
  },
  "baseline": {
    "suite": "make test", "status": "passed|failed|inconclusive",
    "passed": 41, "failed": 0, "artifact_ids": ["…"]
  }
}
```

Tài liệu này **chính là** phía VTX-6 của hợp đồng định dạng prompt thuộc lane B (D7-12). Hình thức truyền tải cho IPC của agent vẫn nằm trong `contract-drafts/vtx7-8-agent-ipc.md`; VTX-6 chỉ định nghĩa payload.

## Luồng xử lý

```mermaid
flowchart TD
    A[queued → preparing do scheduler] --> B[FetchIssue qua IssueFetcher]
    B -->|ok| C[Chuẩn hoá AC + snapshot]
    B -->|hết lượt thử lại có giới hạn| X[block: jira_fetch_failed]
    C --> D[Ghi run_requirements + requirement_hash]
    D --> E[phát run.requirement_ready.v1]
    E --> F[VTX-4 cấp phát worktree]
    F --> G[Chạy BASELINE_CMD trên base_sha]
    G --> H[Chèn verification_runs kind=baseline]
    H --> I[phát run.baseline_recorded.v1]
    I --> J{cả hai dòng đều tồn tại?}
    J -- yes --> K[guard preparing → coding đạt]
    J -- no --> L[409 ErrEvidenceInvalid]
```

### Tương tác với máy trạng thái

| Điểm | Hành vi |
|---|---|
| `queued → preparing` | Scheduler (VTX-5); toàn bộ công việc yêu cầu và đường cơ sở diễn ra bên trong `preparing`. |
| Guard `preparing → coding` | Chỉ hoạt động khi tồn tại một dòng `run_requirements` **và** một dòng `verification_runs(kind='baseline')` cho `(run_id, base_sha)`. Nếu không, trả `ErrEvidenceInvalid` (409) — không bao giờ còn `ErrStageNotOperational` sau khi VTX-6 được triển khai. |
| Lỗi hạ tầng của đường cơ sở | `block(actor=policy, error_code='baseline_infra')` hoặc `schedule_retry` theo phân loại của VTX-11. Lỗi của *suite* đường cơ sở là dữ liệu, không phải lỗi chuyển trạng thái. |
| Không kết nối được Jira khi trích xuất | Thử lại có giới hạn (cùng chính sách như lúc tiếp nhận), sau đó `block` với `error_code='jira_fetch_failed'`; người vận hành khôi phục bằng cách trích xuất lại. |

## Ghi chú vận hành / Xử lý sự cố

| Sự cố | Phân loại | Cách xử lý |
|---|---|---|
| Jira 401/403 | config | `block` (policy), `jira_auth` |
| Jira 404/410 (issue không còn) | permanent | `block`, `jira_issue_gone`; người vận hành quyết định có huỷ hay không |
| Jira 5xx / lỗi mạng | retryable | Backoff theo mặc định VTX-11; cạn ngân sách → `block` |
| Lệnh đường cơ sở trả mã khác 0 | data | Ghi `status='failed'`; dispatch vẫn tiếp tục với cờ cảnh báo |
| Timeout / OOM của đường cơ sở | infra | `status='inconclusive'` + `schedule_retry` (ngân sách 2) |
| Thiếu dòng worktree | vi phạm bất biến | `block`, `worktree_missing` |

Việc ghi yêu cầu và ghi đường cơ sở đều có tính transaction và idempotent. Nếu sự cố xảy ra giữa lúc trích xuất và lúc đo đường cơ sở, hệ thống vào lại một cách sạch sẽ: dòng yêu cầu khoá theo `run_id`, dòng đường cơ sở khoá theo `(run_id, attempt, suite)`, nên việc phát lại không tạo bằng chứng trùng lặp.

## Ma trận kiểm thử

| ID | Kịch bản | Loại |
|---|---|---|
| REQ-01 | Issue có trường AC ⇒ `ac_count` đúng, hash ổn định qua các lần phân tích lại | unit |
| REQ-02 | Issue không có nguồn AC ⇒ ghi `ac_count=0`, không tự tạo | unit |
| REQ-03 | Jira 401 ⇒ `block` + `jira_auth`; 500×3 ⇒ `block` sau khi hết ngân sách | fake HTTP |
| REQ-04 | Đường cơ sở trên fixture đã biết là xanh ⇒ dòng `verification_runs` `passed` tại `base_sha` | integration |
| REQ-05 | Đường cơ sở đỏ ⇒ dòng `failed`, `AgentDispatch.baseline.status='failed'` | integration |
| REQ-06 | `preparing → coding` khi thiếu dòng yêu cầu ⇒ 409; khi có cả hai dòng ⇒ được phép | integration |
| REQ-07 | `AgentDispatch` hợp lệ theo hợp đồng này và schema của lane B | contract |
| REQ-08 | Sự cố giữa trích xuất và đường cơ sở ⇒ việc vào lại phát lại idempotent | fault |

## Hạng mục mở

| ID | Câu hỏi | Hướng xử lý |
|---|---|---|
| S-6.1 | Thứ tự ưu tiên nguồn AC và tên trường tuỳ biến theo từng tenant Jira? | **STAKEHOLDER** (OD-01) — biến môi trường `JIRA_AC_FIELD` với chuỗi dự phòng như trên. |
| S-6.2 | Đường cơ sở đỏ có nên chặn dispatch? | **STAKEHOLDER** — mặc định là tiếp tục kèm cờ cảnh báo; cổng so sánh theo delta. |
| S-6.3 | `BASELINE_CMD` theo từng repo hay dùng chung? | **DECIDED** — dùng biến môi trường chung cho MVP; ghi đè theo repo là cấu hình bổ sung. |
| S-6.4 | Có trích xuất lại yêu cầu nếu issue bị sửa giữa lượt chạy? | **DECIDED** — không; packet được đóng băng tại thời điểm dispatch như một thuộc tính kiểm toán. Intent mới sẽ có lượt chạy mới. |

## Liên quan

- [Home](Home)
- [Architecture](Architecture)
- [Lập lịch (Scheduler)](Scheduler)
- [Vòng đời worktree](Worktree-Lifecycle)
- [Môi trường chạy agent](Agent-Runtime)
- [Bộ chuyển đổi thực thi](Execution-Adapters)
- [QA độc lập](Independent-QA)
- [Cổng chất lượng](Quality-Gate)
- [Tiếp nhận webhook Jira](Jira-Webhook-Intake)
