# Vòng đời GitHub Draft PR — VTX-12

> **Mốc:** VTX-12 · **Trạng thái:** Đặc tả thiết kế — cấp độ triển khai · **Nguồn:** [docs/design/vtx-12-draft-pr.md](https://github.com/hvantoan/vtx/blob/main/docs/design/vtx-12-draft-pr.md)

## Tổng quan

VTX-12 khép kín đường ống tự động. Sau khi Cổng chất lượng tất định (VTX-10) ghi một **PASS tại một commit SHA chính xác**, nền tảng mở một **GitHub Draft Pull Request** nhắm tới base branch đã cấu hình, ghi lại danh tính PR một cách bền vững, và chuyển lượt chạy `quality_gate → pr_draft → completed`. "Completed" nghĩa là *một draft PR đã tồn tại và đã được ghi lại* — không bao giờ merge, không bao giờ deploy. Con người review và merge trên GitHub.

Thiết kế tái sử dụng kinh nghiệm từ `infra/scripts/pr_pipeline.py`: idempotency dựa trên sự thật bên ngoài, thử lại có giới hạn, và lập trường không bao giờ tự động merge. Phần review-agent / trả kết quả về Jira của script đó **nằm ngoài phạm vi** và thuộc về một epic review sau này.

## Phạm vi / Yêu cầu

Năm bất biến cứng ràng buộc mọi lựa chọn thiết kế:

1. **Không có PR nếu cổng chưa PASS.** `quality_gate → pr_draft` được chặn bởi một dòng `gate_decisions` đã lưu cho `(run_id, commit_sha)` — không phải một cờ trong body của request.
2. **Ràng buộc SHA chính xác (FR-QA-003).** Bằng chứng đánh giá SHA `X`; PR phải công bố SHA `X`. Nếu head trên remote đã di chuyển, phán quyết là cũ và không có PR nào được tạo.
3. **Chỉ draft, không bao giờ merge.** Không có đường mã nào để merge. `draft` không phải đầu vào — nó là hằng `true`.
4. **Tối đa một PR cho mỗi lượt chạy (E2E-02):** khử trùng ở phía DB (`UNIQUE(run_id)`) và phía GitHub (liệt kê trước khi tạo + nhận nuôi).
5. **Mọi bước đều được kiểm toán và an toàn khi replay:** bản ghi PR và sự kiện outbox của nó được ghi trong một transaction; GitHub không bao giờ bị gọi bên trong một transaction DB.

| SRS ID | Phản hồi thiết kế |
|---|---|
| FR-PR-001 | `PRService.OpenDraftPR` yêu cầu một PASS đã lưu cho đúng SHA; `GitHubPort` không có mutation merge; `draft` được hardcode `true` |
| FR-QA-002 | VTX-12 đọc `gate_decisions` (chỉ được ghi bởi danh tính của cổng) và từ chối nếu thiếu/không khớp |
| FR-QA-003 | Hai kiểm tra: SHA của quyết định cổng == SHA của lượt chạy tại thời điểm chuyển trạng thái; `heads/{branch}` trên remote == `commit_sha` tại thời điểm tạo. Không khớp ⇒ `gate_decision_stale` / `head_sha_mismatch`, không có PR, lượt chạy `blocked` |
| FR-ERR-001 | Phân loại lỗi tách các lỗi GitHub có thể thử lại khỏi các lỗi bằng chứng/cấu hình vĩnh viễn; ngân sách `PR_MAX_ATTEMPTS=5`, cạn ngân sách ⇒ `fail` + `pull_requests.status='failed'` |
| FR-REG-005 | Trạng thái lượt chạy chỉ bị thay đổi qua endpoint transitions với actor `orchestrator`, kèm `expected_version` + `expected_lease_epoch` |
| FR-REG-006/007 | Bật `operational=true` trên hai dòng sẵn có `quality_gate→pr_draft` và `pr_draft→completed`; không thêm trạng thái hay hành động mới |
| §7 GitHub API | `GetRepo`, `GetRefSHA`, `GetCommit`, `ListOpenPRsForHead`, `CreateDraftPR`, `GetPR`, `GetCheckRollup` |
| §6 outbox | `pull_request.opened.v1` mới được ghi trong cùng transaction với dòng `pull_requests` |
| NFR-AUD-001 | `pull_requests.run_id` + `task_runs.pr_url` cho phép join một bước; metadata chuyển trạng thái mang `gate_decision_id`, `pr_url`, `pr_number`; token không bao giờ bị ghi log |
| NFR-REL-001 | Crash trước khi gọi GitHub sẽ replay; crash sau khi gọi GitHub và trước khi ghi DB được chữa lành nhờ nhận nuôi; `UNIQUE(run_id)` giới hạn bản ghi ở con số một |
| NFR-SEC-001 | Client chỉ HTTPS (base GHES có thể cấu hình), PAT giới hạn phạm vi `pull_requests:write, contents:read, checks:read` trên một repo |
| NFR-MAINT-001 | Migration Goose bổ sung 00012, các truy vấn sqlc trong `db/queries/pullrequests.sql`, delta OpenAPI trong contract drafts |
| E2E-01/02/04/05 | PR-14 luồng thành công, PR-05/06 ngăn trùng lặp, PR-01/02/03 không PR khi QA thất bại, PR-04 lệch SHA |

## Thiết kế

### Trình tự

```mermaid
sequenceDiagram
    participant O as Orchestrator
    participant S as PRService
    participant D as Postgres
    participant G as GitHub

    O->>S: OpenDraftPR(run, lease, expected_version)
    S->>D: xác minh gate_decisions PASS (run_id, sha)
    S->>G: GetRepo / GetRefSHA(base) / GetRefSHA(head)
    Note over S,G: head SHA phải bằng run.commit_sha
    S->>D: tx1: advance quality_gate → pr_draft (metadata gate_decision_id)
    S->>D: khử trùng: đã có dòng pull_requests? nhận nuôi PR đang mở cho head?
    S->>G: POST /repos/{o}/{r}/pulls {draft: true}
    S->>D: tx2: insert pull_requests + task_runs.pr_url + outbox pull_request.opened.v1
    S->>D: tx3: complete pr_draft → completed (đã ghi status='open')
```

Các bước 4, 7, 8 là ba transaction riêng biệt có chủ đích: lời gọi GitHub nằm *giữa* các trạng thái bền vững, nên một crash để lại hoặc "vẫn ở `quality_gate`" (replay an toàn) hoặc "PR đã tồn tại, lượt chạy ở `pr_draft`" (được chữa lành nhờ nhận nuôi).

### Mô hình dữ liệu (migration `00012_draft_pr.sql`)

Chỉ bổ sung (không drop, không rename): bảng `pull_requests` mới, hai cột bổ sung và một loại sự kiện outbox mới. VTX-12 **không** tự định nghĩa kho phán quyết — nó đọc `gate_decisions` (chỉ ghi thêm, của VTX-10); PASS hiệu lực là dòng `evaluated_at` mới nhất với `decision='pass'` cho `(run_id, subject_commit_sha)`. Nếu VTX-10 xuất xưởng một bảng tên khác, chỉ cổng `GateEvidenceReader` cần thích ứng.

| Cột (`pull_requests`) | Ghi chú |
|---|---|
| `pr_id` UUID PK | |
| `run_id` UUID **UNIQUE** FK | Một bản ghi PR cho mỗi lượt chạy, mãi mãi; đồng thời là khóa idempotency khi tạo |
| `repo_owner`, `repo_name` | `UNIQUE (repo_owner, repo_name, pr_number)` |
| `pr_number` INT | Chỉ NULL khi `status='requested'` |
| `pr_url`, `head_branch`, `head_sha`, `base_branch` | `head_sha` == `task_runs.commit_sha` tại thời điểm tạo |
| `draft` BOOLEAN | `CHECK (draft IS TRUE)` — một dòng không phải draft là bất khả thi về mặt cấu trúc |
| `status` | `requested` \| `open` \| `closed` \| `merged` \| `failed` |
| `github_pr_id` BIGINT | ID pull bất biến của GitHub khi đã biết |
| `ci_status` | `none` \| `pending` \| `success` \| `failure` \| `error` (có thể null) |
| `last_synced_at`, `opened_at`, `closed_at` | |
| `error_code`, `error_detail` | Phân loại ở dưới; chi tiết giới hạn 500 ký tự |
| `created_at`, `updated_at` | |

Thêm `ALTER TABLE task_runs ADD COLUMN pr_url TEXT` (ghi trong cùng transaction với dòng PR) và `ALTER TABLE outbox_events ADD COLUMN redrive_count INT DEFAULT 0` (dùng chung với migration của dashboard; bên nào được áp dụng trước sẽ sở hữu nó dưới `IF NOT EXISTS`). Partial index trên `pull_requests(status)` cho `requested`/`open`.

**Payload `pull_request.opened.v1`:** `event_id`, `run_id`, `task_id`, `intent_id`, `pr_number`, `pr_url`, `repo`, `head_sha`, `base_branch`, `draft: true`, `correlation_id`, `occurred_at`. `contracts/events/v1/events.json` có thêm định nghĩa `PullRequestOpenedV1` và kiểu này trong enum `PlatformEvent.type`.

Các truy vấn sqlc mới: `InsertPullRequest`, `GetPullRequestByRun`, `GetPullRequestByNumber`, `MarkPullRequestStatus`, `UpdatePullRequestSync`, `SetRunPrURL`, `GetGateVerdict(run_id, sha)`, `ListPullRequestsByStatus`.

### `GitHubPort` và `PRService`

`GitHubPort` nằm trong `internal/integrations/github/` (song song với `integrations/jira`, chỉ là client, không có nghiệp vụ): `net/http` thuần + `encoding/json`, Bearer token, `Accept: application/vnd.github+json`, `X-GitHub-Api-Version: 2022-11-28`, timeout 15 giây mỗi lời gọi. Nó ánh xạ `Retry-After`, giới hạn rate 403, 5xx và 422 thành các lỗi có kiểu. **Không có đầu vào `MergePR`, `UpdateBranch` hay `draft`** — `CreateDraftPR` luôn serialize `"draft": true` vô điều kiện.

`PRService` cung cấp `OpenDraftPR`, `SyncPullRequest(runID)` và `ReconcileRequested` (sweeper cho các dòng `requested` cũ, bao phủ cửa sổ GitHub-thành-công/DB-crash).

Các bước của `OpenDraftPR`:

1. Nạp lượt chạy; yêu cầu `state == quality_gate` và một phán quyết PASS tại `run.commit_sha` — nếu không thì `ErrPRPrecondition` với **không một lời gọi GitHub nào**.
2. Phân giải `owner/repo` từ `registry_tasks.repo_url`, thực thi `GITHUB_REPO_ALLOWLIST` nếu được cấu hình, suy ra `base_branch` từ `PR_BASE_BRANCH`.
3. Kiểm tra remote: repo tồn tại, base ref tồn tại, `heads/{head_branch}` == `run.commit_sha` (nếu không thì `ErrHeadSHAMismatch`).
4. `TransitionRun(advance)` với `gate_decision_id` + metadata SHA → `pr_draft`.
5. Khử trùng: đã có dòng ⇒ trả về dòng đó; nếu không, `ListOpenPRsForHead` ⇒ nhận nuôi (xác minh `draft`; nếu gặp PR không phải draft vẫn nhận nuôi và ghi log như một bất thường — nền tảng vẫn không merge nó).
6. `CreateDraftPR` — tiêu đề `[{issue_key}] {summary}`, body mang marker `<!-- vtx-pipeline -->` cùng ID phán quyết cổng, SHA, run id.
7. Một transaction: `InsertPullRequest` + `SetRunPrURL` + sự kiện outbox.
8. `TransitionRun(complete)` — policy hoàn tất đọc dòng `status='open'` đã lưu, không đọc từ bộ nhớ.

`SyncPullRequest` đọc `GetPR` + `GetCheckRollup(head_sha)` và ghi `ci_status`, `status` quan sát được (`open`/`closed`/`merged` — không bao giờ do nó gây ra), `last_synced_at`. Nó chạy một lần sau khi tạo, tại `POST /api/v1/pull_requests/{run_id}/sync`, và tùy chọn từ một sweeper định kỳ.

### Bề mặt HTTP và cấu hình

| Route | Actor | Mục đích |
|---|---|---|
| `GET /api/v1/registry/runs/{run_id}/pull_request` | cả 4 (đọc) | Bản ghi PR của một lượt chạy; 404 khi không có |
| `GET /api/v1/pull_requests?status=&limit=&cursor=` | cả 4 (đọc) | Danh sách vận hành cho dashboard |
| `POST /api/v1/pull_requests/{run_id}/sync` | orchestrator, policy | Làm mới status/CI; giới hạn 60 giây mỗi lượt chạy (409 `sync_throttled`) |

Không có route thay đổi trạng thái mới: các thay đổi vẫn nằm trên endpoint `transitions` sẵn có. `ValidateGitHub()` đóng theo hướng an toàn: `GITHUB_TOKEN` (bắt buộc khi đã nối), `GITHUB_API_BASE_URL` (bắt buộc `https://`), `GITHUB_REPO_ALLOWLIST` (rỗng = bất kỳ repo github.com nào, mặc định cho dev), `PR_BASE_BRANCH` (`dev`), `PR_MAX_ATTEMPTS` (5), `PR_RETRY_BASE_DELAY` (30s). Token phải khác mọi token actor của registry/dashboard.

## Luồng xử lý

```mermaid
stateDiagram-v2
    state "quality_gate" as QG
    state "pr_draft" as PR
    [*] --> QG
    QG --> PR: advance (cổng PASS + head remote khớp)
    PR --> completed: complete (pull_requests.status='open')
    QG --> retry_wait: schedule_retry (github_rate_limited / github_unavailable)
    retry_wait --> QG: retry_due
    QG --> blocked: block (head_sha_mismatch / gate_decision_stale)
    QG --> failed: fail (pr_retry_exhausted hoặc lỗi vĩnh viễn)
```

| Tình huống | Chuyển trạng thái | Kết quả |
|---|---|---|
| Lỗi GitHub tạm thời, còn lượt thử | `schedule_retry` (policy) | `retry_wait`, `resume_state=quality_gate` |
| Đến hạn thử lại | `retry_due` | quay lại `quality_gate` |
| Lỗi bằng chứng vĩnh viễn | `block` kèm lý do + `error_code` | `blocked`, có thể resume sau khi kiểm chứng lại |
| Cạn ngân sách | `fail` (policy) | `failed`, `error_code=pr_retry_exhausted` |
| Người vận hành dừng lượt chạy | `cancel`/`resume` | ngữ nghĩa không đổi |

Dùng `block` thay vì `fail` cho lệch SHA là có chủ đích: một commit mới là công việc mới hợp lệ cần phán quyết mới — đúng mục đích tồn tại của `blocked` + `resume`.

## Ghi chú vận hành / Xử lý lỗi

Backoff: `retry_due_at = now + min(30s·2^attempt, 15m)`, hoặc `Retry-After` nếu lớn hơn; `attempt++` qua cơ chế `RunUpdate` sẵn có. Lỗi 422 "A pull request already exists" không bao giờ được thử lại mù quáng — `ListOpenPRsForHead` → nhận nuôi; nếu không tìm thấy gì ⇒ `github_validation_failed`.

Phân loại `error_code`: `gate_evidence_missing`, `gate_decision_stale`, `head_sha_mismatch`, `repo_not_found`, `repo_forbidden`, `repo_not_allowed`, `base_ref_missing`, `head_ref_missing`, `github_validation_failed` (đều không thể thử lại); `github_rate_limited`, `github_unavailable` (có thể thử lại); `pr_retry_exhausted` (bao kết thúc).

Phục hồi sau crash: trước advance ⇒ replay toàn bộ; giữa advance và GitHub ⇒ vào lại tại bước khử trùng; giữa GitHub 201 và transaction DB ⇒ `ReconcileRequested`/nhận nuôi tìm thấy PR đang mở và hoàn tất; sau transaction ⇒ trả về idempotent dòng sẵn có; lease bị mất được chữa lành bởi chủ sở hữu kế tiếp cùng việc nhận nuôi. Lease chặn ghi DB, không bao giờ chặn đọc GitHub.

Bảo mật: token chỉ lấy từ env; `Authorization` không bao giờ bị ghi log; `error_detail` chỉ lưu `message` đã làm sạch của GitHub; kiểm tra allowlist chạy trước khi bất kỳ request mang token nào rời đi.

Ma trận kiểm thử (rút gọn): PR-01/02 không có phán quyết hoặc `fail` ⇒ hủy với không lời gọi GitHub; PR-03 quyết định cũ ⇒ `blocked`; PR-04 head remote không khớp; PR-05/06 ngăn trùng lặp và nhận nuôi; PR-07 backoff khi bị rate limit; PR-08 cạn ngân sách với 5xx; PR-09 nhận nuôi khi 422; PR-10 chữa lành sau crash-201; PR-11 từ chối lease/actor; PR-12 metadata + schema sự kiện; PR-13 CHECK `draft`; PR-14 luồng thành công; PR-15 ánh xạ CI rollup; PR-16 xác thực API; PR-17 migration up/down; PR-18 lint contract.

## Hạng mục mở

| # | Quyết định | Trạng thái |
|---|---|---|
| D1 | Contract bằng chứng: `gate_decisions(run_id, commit_sha, verdict, policy_version, evidence)` — VTX-10 ghi, VTX-12 đọc | DECIDED (ghi chú phối hợp, không phải blocker) |
| D2 | Hai lần chuyển trạng thái với lời gọi GitHub ở giữa | DECIDED |
| D3 | Điều kiện tiên quyết được thực thi trong `PRService`, không phải `domain.Evaluate` | DECIDED — giữ hạt nhân trạng thái thuần khiết |
| D4 | Lệch SHA ⇒ `block`, không phải `fail` | DECIDED |
| D5 | Nhận nuôi thay vì tạo mới khi gặp 422/trùng trong danh sách | DECIDED |
| D6 | CI rollup qua check-runs API, dự phòng combined-status | DECIDED |
| D7 | Cơ chế đồng bộ CI: chỉ endpoint thủ công/theo lịch; **không có webhook GitHub đi vào trong MVP** | **STAKEHOLDER** — cần ingress + quản lý secret webhook (NFR-PRIV-001); chủ sở hữu Platform Administrator + Tech Lead |
| D8 | Vật liệu xác thực: PAT fine-grained vs token cài đặt GitHub App | **STAKEHOLDER** — PAT là đường MVP đã được tài liệu hóa; chủ sở hữu Platform Administrator (NFR-SEC-001, OD-06) |
| D9 | Mẫu body PR / nội dung marker `<!-- vtx-pipeline -->` | DECIDED — không có bí mật, không có URL nội bộ Jira |
| D10 | Ai gọi `OpenDraftPR`: Temporal activity hay orchestrator phía dispatcher | **STAKEHOLDER** — phụ thuộc OD-04; service không phụ thuộc orchestrator, bên gọi phải giữ lease và dùng actor `orchestrator` |

## Liên quan

- [Trang chủ](Home)
- [Cổng chất lượng](Quality-Gate) — tạo ra PASS mà stage này tiêu thụ
- [Điều phối thử lại](Retry-Orchestration) — policy retry/fail/block cho các lỗi GitHub
- [Vòng đời worktree](Worktree-Lifecycle) — branch và head SHA do agent tạo ra
- [Bảng điều khiển](Dashboard) — thẻ PR, trạng thái CI, hành động sync
- [Sổ đăng ký tác vụ](Task-Registry) — chuyển trạng thái, lease fencing
- [Kiến trúc](Architecture)
