# Cổng chất lượng tất định (Quality Gate) — VTX-10

> **Mốc:** VTX-10 · **Trạng thái:** Bản nháp để triển khai (làn thiết kế C) · **Nguồn:** [docs/design/vtx-10-quality-gate.md](https://github.com/hvantoan/vtx/blob/main/docs/design/vtx-10-quality-gate.md)

## Tổng quan

FR-QA-002 yêu cầu cổng của đường ống chỉ PASS **khi** các điều kiện bắt buộc được thỏa mãn — không bao giờ chỉ dựa vào ý kiến của LLM. VTX-10 hiện thực hóa stage `quality_gate` như một **hàm thuần túy, tất định trên các dòng bằng chứng đã được lưu**, đồng thời là điểm nghẽn duy nhất cho phép `quality_gate --advance--> pr_draft`, và do đó là con đường duy nhất dẫn tới một GitHub Draft PR (FR-PR-001).

Cổng không biết gì về prompt, model hay phần diễn giải review. Phần tường thuật phán quyết QA được coi là metadata của bằng chứng; quyết định chỉ đọc enum phán quyết, ràng buộc SHA, sự hiện diện của artifact và trạng thái lease. Cổng tiêu thụ `evidence_artifacts`, `qa_verdicts` (VTX-9) và `task_runs`, rồi sinh ra các dòng `gate_decisions` bất biến cùng sự kiện outbox `quality_gate.decision.v1`.

## Phạm vi / Yêu cầu

Ba điểm thực thi định hình thiết kế:

1. **Hàm quyết định** — `GateService.Evaluate(runID)` nạp lượt chạy đã khóa, đánh giá một danh sách có thứ tự và có phiên bản gồm các điều kiện bắt buộc dựa trên bằng chứng gắn với `commit_sha` hiện tại, rồi lưu một dòng kiểm toán bất biến + sự kiện outbox trong một transaction.
2. **Guard chuyển trạng thái** — `quality_gate → pr_draft` không thể commit trừ khi `Evaluate` trả về PASS *bên trong transaction chuyển trạng thái*, trên dòng đã được khóa bằng `FOR UPDATE`. Không bao giờ tin PASS từ lịch sử; nó được tính lại tại thời điểm advance, nên nếu SHA thay đổi giữa một PASS trước đó và lúc advance thì sẽ bị phát hiện (TOCTOU / FR-QA-003).
3. **Khả năng vận hành (OD-05)** — cùng bộ máy guard quyết định một hop có "operational" hay không: một hop có hệ thống hạ nguồn tồn tại nhưng thiếu bằng chứng sẽ trả `ErrEvidenceInvalid` (409), khác với `ErrStageNotOperational`.

| SRS ID | Yêu cầu | Phản hồi thiết kế |
|---|---|---|
| FR-QA-002 | Chỉ PASS từ các điều kiện bắt buộc | Checklist tất định `vtx-gate-policy/v1`; mọi điều kiện quy về một boolean + tham chiếu artifact/phán quyết, không có văn bản tự do |
| FR-QA-003 | Thay đổi SHA làm vô hiệu bằng chứng | Các điều kiện gắn với `task_runs.commit_sha` đọc trên dòng đã khóa; bằng chứng SHA cũ sẽ trượt C3/C4 |
| FR-PR-001 | Chỉ tạo Draft PR sau PASS | Guard `quality_gate→pr_draft` chạy `Evaluate` trong transaction; không có đường thứ hai nào tới được `pr_draft` |
| FR-REG-005 | Actor/CAS/lease nguyên tử | Guard chạy bên trong `RegistryStore.TransitionRun`, sau `GetTaskRunForUpdate` và trước `UpdateTaskRunState` |
| FR-REG-007 | Không có thành công giả cho stage chưa hiện thực | Ba kết cục: stage-not-operational, evidence-invalid, verified pass |
| FR-ERR-001 | Thử lại có giới hạn, thất bại kết thúc + bằng chứng | Quyết định `fail` là bằng chứng được lưu; được ánh xạ sang policy của VTX-11 |
| NFR-AUD-001 | Truy vết issue→intent→run→SHA→PR | `gate_decisions` lưu SHA, phiên bản policy, ID artifact theo từng điều kiện; ID quyết định nằm trong metadata kiểm toán của chuyển trạng thái |
| NFR-CON-001 | Đúng một commit khi có cạnh tranh | Các dòng chỉ ghi thêm; kiểm tra có thẩm quyền được tính lại trên dòng đã khóa |
| NFR-REL-001 | Không mất trạng thái khi crash | Quyết định + outbox + cập nhật trạng thái nằm trong một transaction; việc đánh giá là idempotent (chỉ đọc) |
| NFR-OPS-001 | Quyết định quan sát được | Sự kiện mang danh sách điều kiện đầy đủ; `GET /gate` phơi bày quyết định mới nhất |
| NFR-MAINT-001 | Tuân thủ contract tại đúng SHA | Schema `GateDecisionRecord` được đánh phiên bản trong `contract-drafts/vtx9-11-events.json` |
| OD-05 | Stage chỉ operational khi có bằng chứng đã kiểm chứng | `operational: true` chỉ được đặt khi một guard đã được hiện thực và đăng ký |

## Thiết kế

### Mô hình dữ liệu (migration `00010_quality_gate.sql`)

Kiểm toán chỉ ghi thêm cho mọi lần đánh giá. **Quyết định hiệu lực** cho một SHA là `evaluated_at` mới nhất của `(run_id, commit_sha)`; nhiều dòng cho cùng một SHA là hợp lệ vì mỗi lần đánh giá lại là một bản ghi kiểm toán mới. Guard tại thời điểm advance không bao giờ đọc lịch sử — nó tính lại — nên không có "dòng hiện tại" nào cần giữ nhất quán.

| Cột | Kiểu | Ghi chú |
|---|---|---|
| `decision_id` | UUID PK | |
| `run_id` / `task_id` / `attempt` | UUID / UUID / INT | FK tới `task_runs` và `registry_tasks` |
| `subject_commit_sha` | TEXT NOT NULL | SHA được sao từ dòng lượt chạy đã khóa tại thời điểm đánh giá |
| `verified_head_sha` | TEXT | SHA được phân giải lại độc lập từ worktree (`WorktreeReader.HeadSHA`); lệch với subject tự nó là FAIL (C2), cả hai đều được lưu để kiểm toán |
| `policy_name` / `policy_version` | TEXT | ví dụ `vtx-gate-policy` / `v1` — một snapshot cấu hình, không phải FK |
| `decision` | TEXT CHECK | `pass` \| `fail` |
| `conditions` | JSONB | Theo thứ tự `[{name, satisfied, blocking, detail?, evidence_artifact_ids[]?}]` |
| `blocking_reasons` | TEXT[] | |
| `evaluator` | TEXT default `gate-engine` | Danh tính hệ thống, không bao giờ là người |
| `correlation_id` / `evaluated_at` | | |

Index `idx_gate_decisions_run_sha (run_id, subject_commit_sha, evaluated_at DESC)`. Không cần thay đổi `task_runs`: một lượt chạy ở `pr_draft` tự nó đã là bằng chứng rằng một PASS đã tồn tại tại thời điểm advance.

### Điểm nối `EvidenceGuard` (dùng chung cho VTX-9/10/11/12)

```go
var ErrEvidenceInvalid = errors.New("registry: required evidence missing or stale") // 409

type EvidenceGuard interface {
    Check(ctx context.Context, q Querier /* tx-bound */, locked RunSnapshot, cmd TransitionCommand) error
}
```

Các guard chạy **bên trong** transaction chuyển trạng thái, sau `GetTaskRunForUpdate` và `domain.Evaluate`, trước `UpdateTaskRunState`. Chúng được đăng ký theo `(from_state, action)`; một guard nil cho một hop đang operational là lỗi cấu hình lúc khởi động — service sẽ từ chối khởi động.

| Chuyển trạng thái được guard | Guard | Điều kiện pass |
|---|---|---|
| `verifying → qa` | `VerificationEvidenceGuard` | ≥1 artifact `test_results` từ `verifier` tại SHA đã khóa với status `all_green` |
| `qa → quality_gate` | `QAVerdictGuard` | Dòng `qa_verdicts` cho SHA đó với `verdict ∈ {pass, fail}` |
| `quality_gate → pr_draft` | `GatePassGuard` | `gate.Evaluate` trả về PASS (tính lại trong transaction) |
| `pr_draft → completed` | `DraftPRGuard` (do VTX-12 xây dựng) | Dòng draft-PR của VTX-12 tồn tại cho SHA đó |

### Cổng giao tiếp (`internal/gate`)

- `GateService.Evaluate(ctx, q, locked RunSnapshot) (GateDecision, error)` — tất định thuần; lưu quyết định + outbox trong transaction của bên gọi (đường advance) hoặc transaction riêng (kiểm tra lại độc lập).
- `GateService.LatestDecision(ctx, runID, commitSHA)`.
- `GateStore`: `InsertDecision`, `LatestForSHA`, `ListEvidenceForSHA`, `LatestVerdictForSHA` — tất cả đều theo phạm vi SHA.
- `WorktreeReader.HeadSHA(path)` (cùng điểm nối như VTX-9) và một `Clock` dùng lại được.

### Policy `vtx-gate-policy/v1` — C1–C7, đánh giá theo thứ tự

Việc đánh giá dừng ở điều kiện **blocking** đầu tiên không thỏa mãn để tiết kiệm thời gian, nhưng vẫn ghi lại mọi điều kiện: phần đuôi chưa đánh giá được ghi là `satisfied=false, detail="not evaluated"`, không bao giờ bị bỏ qua, nhờ vậy một checklist dở dang không thể giả dạng thành PASS.

| # | Điều kiện | Thỏa mãn khi |
|---|---|---|
| C1 | `run_in_quality_gate` | trạng thái đã khóa = `quality_gate`, chưa kết thúc |
| C2 | `sha_binding` | `commit_sha` khác null VÀ `HeadSHA(worktree) == commit_sha` |
| C3 | `verification_green` | artifact `test_results` từ `verifier` tại SHA với `metadata.status='all_green'` |
| C4 | `qa_verdict_pass` | phán quyết mới nhất cho SHA là `pass` VÀ `qa_session_id != coding_session_id` (tính độc lập được khẳng định lại ở cấp cổng) |
| C5 | `qa_executed_tests` | ≥1 artifact `qa_test_run` từ `qa_agent` gắn với phán quyết đó |
| C6 | `lease_fencing` | chủ sở hữu lease + epoch + thời hạn hợp lệ (do `domain.Evaluate` thực thi; cổng ghi lại epoch đã thấy) |
| C7 | `no_superseding_attempt` | `qa_verdicts.attempt == locked.attempt` |

Cả bảy điều kiện đều blocking: PASS ⇔ mọi điều kiện đều thỏa mãn. Không có chấm điểm, trọng số hay đầu vào văn bản tự do. Thêm một điều kiện đòi hỏi tăng `policy_version`; các quyết định cũ vẫn là lịch sử hợp lệ nhưng guard luôn đánh giá phiên bản hiện tại.

### API nội bộ (chi)

| Phương thức | Đường dẫn | Principal | Mục đích |
|---|---|---|---|
| POST | `/internal/v1/runs/{run_id}/gate/evaluate` | `orchestrator`, `policy` | Đánh giá độc lập (lưu một dòng, KHÔNG advance) |
| GET | `/internal/v1/runs/{run_id}/gate/decision?sha=` | `operator`, `orchestrator` | Quyết định mới nhất cho một SHA (bằng chứng cho dashboard) |
| GET | `/internal/v1/runs/{run_id}/gate/history` | `operator` | Tất cả quyết định của lượt chạy (kiểm toán) |

Đường advance không phải một endpoint riêng: đó là lệnh `TransitionRun` sẵn có (`action=advance`, actor `orchestrator`) mà guard của nó kích hoạt `Evaluate`.

## Luồng xử lý

```mermaid
stateDiagram-v2
    [*] --> quality_gate: vào qua advance từ qa (QAVerdictGuard)
    quality_gate --> quality_gate: Evaluate (ghi độc lập)
    quality_gate --> pr_draft: advance + GatePassGuard PASS (tính lại trong tx)
    quality_gate --> retry_wait: FAIL evidence_pending (VTX-11)
    retry_wait --> quality_gate: retry_due
    quality_gate --> failed: FAIL do lỗi chức năng (error_code=gate_fail)
    pr_draft --> completed: complete (DraftPRGuard)
```

- Khi vào `quality_gate`, orchestrator gọi `Evaluate` độc lập, lưu dòng quyết định đầu tiên + `quality_gate.decision.v1`.
- Nếu PASS, orchestrator phát `advance`; `GatePassGuard` tính lại trong transaction và chuyển trạng thái, dòng kiểm toán mang `metadata.gate_decision_id`, cùng `task_run.state_changed.v1` được commit cùng nhau.
- FAIL chỉ với các nguyên nhân `evidence_pending` (ví dụ artifact `ci_status` bất đồng bộ vẫn chưa có) sẽ đi theo VTX-11 `schedule_retry` → `retry_wait` → `retry_due`, trong giới hạn ngân sách.
- FAIL do lỗi chức năng (`qa_verdict_fail`, test thất bại) phát `fail` → `failed` kết thúc với `error_code='gate_fail'`; dòng quyết định chính là bằng chứng (E2E-04).
- Lệch SHA sau một PASS được bắt một cách có cấu trúc tại thời điểm advance (E2E-05) — không cần job dọn dẹp nào.
- `quality_gate→pr_draft` và `qa→quality_gate` chuyển sang `operational: true` khi guard của chúng được đăng ký; `verifying→qa` chuyển khi guard của VTX-8 được đưa vào. Các hop chưa hiện thực vẫn giữ `ErrStageNotOperational`.

## Ghi chú vận hành / Xử lý lỗi

| Tình huống | Kết quả |
|---|---|
| Thiếu bằng chứng của guard khi advance | `ErrEvidenceInvalid` → 409; bên gọi chọn `schedule_retry` hoặc `fail`; trạng thái không đổi |
| Lệch SHA giữa lần gọi độc lập và lúc advance | Việc tính lại hủy bỏ chuyển trạng thái; `run.evidence_invalidated.v1` được phát bởi đường ghi SHA |
| Hai orchestrator đánh giá đồng thời | Quyết định chỉ ghi thêm, không mất cập nhật; CAS khi advance (`version`) bảo đảm đúng một commit |
| Crash sau khi ghi dòng quyết định, trước khi advance | Lượt chạy vẫn ở `quality_gate`; đánh giá lại tái tạo đúng quyết định y hệt (hàm thuần) |
| Đọc đầu vào của cổng thất bại (lỗi DB) | Lỗi thường, không phải một quyết định, không ghi dòng nào; bên gọi thử lại lệnh idempotent |
| Tăng phiên bản policy giữa chừng | Guard luôn chạy phiên bản **hiện tại** — một PASS v1 không bao giờ cho phép advance theo v2 |

Ma trận kiểm thử (rút gọn): QG-01 kết quả từng điều kiện, QG-02 tính thuần, QG-03 không có đường văn bản tự do, QG-04 advance khi không có PASS, QG-05 trạng thái+kiểm toán+outbox nguyên tử, QG-06 SHA di chuyển làm vô hiệu, QG-07 20 advance đồng thời → một commit, QG-08 trùng session-id → FAIL, QG-09 schema contract, QG-10 E2E staging PASS→PR / FAIL→không PR.

## Hạng mục mở

| ID | Quyết định | Trạng thái |
|---|---|---|
| D-10.1 | "Operational" = cờ trong bảng **và** guard đã đăng ký; thiếu guard lúc khởi động = lỗi khởi động | DECIDED |
| D-10.2 | Quyết định chỉ ghi thêm; guard tính lại thay vì đọc dòng mới nhất | DECIDED |
| D-10.3 | Điều kiện C1–C7; đánh phiên bản qua chuỗi `policy_version` đóng dấu vào từng quyết định | DECIDED (recommended) |
| D-10.4 | Liệu trạng thái GitHub CI (`ci_status`) có bắt buộc trong MVP hay không | **STAKEHOLDER** — CI là bất đồng bộ; khuyến nghị chỉ bật cờ `require_ci: true` khi `repo_url` trỏ tới GitHub Actions (mặc định false cho tới khi có webhook của VTX-12) |
| D-10.5 | Phán quyết `inconclusive` ⇒ C4 không thỏa ⇒ FAIL (`qa_verdict_not_pass`) | DECIDED |
| D-10.6 | Chỉ `orchestrator` + `policy` được gọi đánh giá độc lập; operator chỉ đọc | DECIDED |
| D-10.7 | Cổng chạy trong tiến trình (không phải service/activity riêng) để quyết định commit trong transaction chuyển trạng thái | DECIDED (recommended) |

**Ngoài phạm vi:** không có đầu vào LLM hay prompt, không có mô hình chấm điểm, không có dòng quyết định do người viết, không có microservice cổng riêng.

## Liên quan

- [Trang chủ](Home)
- [QA độc lập](Independent-QA) — tạo ra các phán quyết và artifact mà cổng tiêu thụ
- [Điều phối thử lại](Retry-Orchestration) — ánh xạ các quyết định FAIL sang policy thử lại/thất bại
- [Draft PR](Draft-PR) — bên tiêu thụ duy nhất được một PASS cho phép
- [Sổ đăng ký tác vụ](Task-Registry) — hạt nhân chuyển trạng thái, CAS và lease fencing
- [Bộ lập lịch](Scheduler) — điều khiển các đợt quét thử lại
- [Kiến trúc](Architecture)
