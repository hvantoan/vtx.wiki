# Bộ chuyển đổi thực thi (Execution Adapters) — Bằng chứng kiểm chứng tại đúng một SHA

> **Mốc:** VTX-8 · **Trạng thái:** Đặc tả thiết kế để triển khai; phần thay đổi hợp đồng liên quan nằm trong `contract-drafts/vtx7-8-agent-ipc.md` · **Nguồn:** [docs/design/vtx-8-execution-adapters.md](https://github.com/hvantoan/vtx/blob/main/docs/design/vtx-8-execution-adapters.md)

## Tổng quan

VTX-8 cung cấp **giai đoạn kiểm chứng** của đường ống lượt chạy. Sau khi agent lập trình commit bên trong worktree của lượt chạy (VTX-7), các adapter thực thi/build chạy chính các lệnh kiểm chứng của repository — với monorepo này là hợp đồng `make` `test-boundaries → vet → typecheck → test → build` — **bên trong worktree của lượt chạy**, và lưu mọi kết quả thành bằng chứng bền vững khoá theo đúng commit SHA được đánh giá.

Các thuộc tính cốt lõi:

1. **Bằng chứng gắn đúng SHA.** Mỗi dòng đều ghi lại SHA của `HEAD` tại thời điểm bắt đầu suite. Nếu SHA sau đó bị lệch (agent amend, người dùng push), các dòng hiện có trở nên cũ và không bao giờ thoả mãn cổng.
2. **Tập lệnh xác định.** Các suite là một allowlist cố định gồm các make target, chạy qua `make -C <worktree>`, không bao giờ nội suy qua shell từ đầu vào của agent hay người vận hành.
3. **Chỉ ghi thêm, idempotent.** Một dòng cho mỗi `(run_id, attempt, suite)`; một lần kiểm chứng thử lại là một attempt mới, và bằng chứng không bao giờ bị xoá hay ghi đè.
4. **Phân loại thất bại.** Suite kiểm thử thất bại khác với runner bị sự cố: `failed` đưa lượt chạy trở lại `coding`; `error`/`timeout` có thể chạy lại `verifying` — sự phân biệt này quyết định `resume_state`.

## Ngoài phạm vi

Bản thân quyết định của cổng chất lượng (VTX-10 tiêu thụ `verification_runs`), ngân sách thử lại (VTX-11), agent QA (VTX-9), và việc lưu trữ artifact/log trong object storage ngoài một sink trên filesystem (OD-06).

## Phạm vi / Yêu cầu

| SRS ID | Yêu cầu | Quyết định thiết kế |
|---|---|---|
| FR-AGT-001 | Đầu ra của agent lập trình được kiểm chứng (artifact/SHA/log) | `VerificationService` phân giải worktree đã cấp phát và `task_runs.commit_sha`, khẳng định `git rev-parse HEAD == commit_sha` trước khi chạy, rồi thực thi suite make cố định. Mỗi suite ghi một dòng gồm lệnh, mã thoát, thời lượng, và tham chiếu + digest của log. |
| FR-QA-002 | Cổng dựa trên bằng chứng khách quan, không dựa trên ý kiến LLM | Epic này tạo ra nền tảng khách quan: mã thoát và log xác định cho từng suite tại một SHA được ghim. VTX-10 đọc các dòng đó; không có văn bản LLM nào lọt vào đầu vào của cổng được tạo ra ở đây. |
| FR-QA-003 | SHA thay đổi sau QA/kiểm chứng làm bằng chứng cũ mất hiệu lực | `commit_sha` là bất biến trên từng dòng. `IsEvidenceCurrent(run_id, head_sha)` trả lời câu hỏi "có tồn tại một bộ suite đạt đầy đủ tại SHA này không". Lệch SHA phát hiện trước khi chạy sẽ bị từ chối và đánh dấu; lệch SHA phát hiện sau đó chỉ đơn giản làm truy vấn tra cứu thất bại. Các dòng được đánh dấu `status='superseded'` cho thấy *vì sao* bằng chứng không còn được tính. |
| FR-ERR-001 | Thử lại có giới hạn, thất bại kết thúc, bằng chứng | Timeout theo từng suite và cho toàn giai đoạn giới hạn thời gian thực thi; phân loại ánh xạ sang `schedule_retry`/`fail`; ngân sách thử lại thuộc VTX-11. Mỗi lần thử lại là một bộ dòng `attempt+1`. |
| FR-REG-006/007 | Các trạng thái; không giả thành công ở phía sau | `coding → verifying` trở nên hoạt động với epic này; `verifying → qa` vẫn `operational:false` cho tới VTX-9. Service gọi `TransitionRun` (actor `orchestrator`, CAS + lease fence) và không bao giờ ghi trực tiếp vào `task_runs`. |
| FR-REG-005 | CAS + lease fencing trên các bước chuyển | Kiểm chứng chỉ chạy khi đang giữ lease của lượt chạy; một lần từ chối do mất lease sẽ huỷ các suite còn lại và kill các tiến trình đang chạy. Worker bị fence ra ngoài để lại các dòng `error`/`aborted`, không bao giờ `passed`. |
| NFR-MAINT-001 | CI nhận biết đường dẫn / tuân thủ hợp đồng tại đúng SHA | Thực thi chính các target trong `Makefile` của repository, giống hệt hợp đồng CI trong `AGENTS.md`; các dòng ghim SHA. |
| NFR-AUD-001 | Chuỗi kiểm toán có liên kết | Các dòng nối `run_id → attempt → commit_sha → suite → log`; `log_digest` (SHA-256) làm cho việc sửa đổi có thể phát hiện được; env là một allowlist tối thiểu cố định và các lệnh là hằng số. |
| NFR-REL-001 | Không mất trạng thái khi sự cố; phát lại an toàn | Sự cố giữa suite để dòng ở `running` (không bao giờ `passed`); reconciler đánh dấu `error`/`crash` và giai đoạn chạy lại như một attempt mới. `UNIQUE(run_id, attempt, suite)` làm cho việc thử lại suite trở nên idempotent. |
| NFR-SEC-001 | Đặc quyền tối thiểu, không bị injection | Các lệnh là allowlist các make target được chốt tại thời điểm biên dịch; không có chuỗi nào từ người dùng/agent đi tới `exec`; tiến trình chạy dưới user của worker với env allowlist; đường dẫn worktree được chuẩn hoá. |
| FR-SCH-002/003 | Lease + cách ly worktree | Chỉ chạy bên trong worktree đã cấp phát cho lượt chạy, phân giải từ `worktrees` và được chuẩn hoá — hai lượt chạy không bao giờ có thể dùng chung thư mục làm việc kiểm chứng. |

## Thiết kế

### Mô hình dữ liệu (`00008_verification.sql`)

`verification_runs` chỉ ghi thêm: các lần thử lại chèn một attempt mới, và chỉ những dòng `running` mới được chuyển sang trạng thái kết thúc.

| Cột | Ghi chú |
|---|---|
| `kind` | `baseline` hoặc `verification`; mặc định `verification` |
| `verification_id` | khoá chính UUID |
| `run_id` | FK tới `task_runs`, xoá theo cascade |
| `attempt` | Attempt kiểm chứng (≥1), độc lập với attempt của agent |
| `suite` | ví dụ `make-test-boundaries`, `make-vet` |
| `command` | argv chính xác sau khi dựng, ví dụ `make -C <path> test` |
| `subject_commit_sha` | `HEAD` tại thời điểm bắt đầu suite — mốc neo của FR-QA-003 |
| `status` | `running`, `passed`, `failed`, `error`, `timeout`, `skipped`, `superseded` |
| `exit_code`, `duration_ms` | Kết quả thực thi |
| `log_ref`, `log_tail`, `log_digest` | URI của artifact (hoặc `inline`), phần đuôi giới hạn ≤64 KiB, SHA-256 của toàn bộ log |
| `error_detail` | Chi tiết spawn/phân loại, không bao giờ chứa env thô |
| `started_at`, `finished_at`, `created_at` | Mốc thời gian; duy nhất `(run_id, attempt, suite)` |

Chỉ mục: `(run_id, subject_commit_sha, suite)` cho việc tra cứu của cổng, và một partial index trên `status='running'` cho đợt quét đối soát.

Sau khi suite kết thúc, service còn chèn một dòng `evidence_artifacts(kind='test_results', producer='verifier')` trong cùng transaction, với `metadata.status='all_green'` chỉ khi toàn bộ đều đạt. Đó là dòng mà điều kiện C3 của cổng VTX-10 và guard `verifying → qa` đọc. Bất kỳ ai cập nhật `task_runs.commit_sha` (nhánh ghi kết quả agent của VTX-7) sẽ phát `run.evidence_invalidated.v1` trong cùng transaction khi một SHA mới thay thế bằng chứng gắn với SHA cũ hơn — sự kiện này giờ đã có chủ sở hữu.

**Từ vựng trạng thái:** `passed` = exit 0; `failed` = exit khác 0 (phán quyết về mã nguồn); `error` = lỗi runner/hạ tầng (spawn, IO, mất lease); `timeout` = bị kill do hết hạn; `skipped` = bị bỏ qua do một thất bại bắt buộc trước đó; `superseded` = đánh dấu do lệch SHA.

Truy vấn (`db/queries/verification.sql`): `InsertVerificationRun`, `FinishVerificationRun` (có ràng buộc `WHERE status='running'`), `ListVerificationRuns`, `GetSuiteSetAtSHA`, `MarkSuperseded` (thao tác thay đổi duy nhất trên các dòng đã kết thúc), `ListStaleRunning`.

### `internal/execcmd` — ranh giới tiến trình

Mọi tiến trình con kiểm chứng đều đi qua package này, với một `Runner` có thể tiêm vào, phản chiếu `gitops.Git.Runner`.

| Kiểu | Hình dạng / hành vi |
|---|---|
| `CmdSpec` | `Name`, `Argv` (đã phân giải đầy đủ, thư mục chuẩn hoá), `Dir`, `Env` (allowlist tối thiểu: `PATH`, `HOME`, `GOPATH`/`GOCACHE`, các biến store của pnpm). Không bao giờ dùng shell. |
| `Result` | `ExitCode`, `TimedOut`, `Output` có giới hạn, `Truncated`, `Duration` |
| `Runner` | `Run(ctx, spec) (Result, error)`; việc hết hạn ánh xạ thành `Result.TimedOut`, không phải lỗi ctx mờ mịt |
| `ProcessRunner` | Triển khai production dùng `os/exec`; `FakeRunner` trong kiểm thử |
| `SuitePlan` | Allowlist có thứ tự gồm năm target bắt buộc, được dựng thành argv với `-C <worktree>` |

Việc thu thập đầu ra có giới hạn: 64 KiB đầu tiên được giữ cho `log_tail`, còn toàn bộ luồng được tee vào sink artifact và băm thành `log_ref` + `log_digest`. Thêm một suite là thay đổi mã cộng thêm một dòng không cần migration — allowlist nằm trong mã, nên không có gì do người dùng cung cấp đi tới `exec`.

### `VerificationService`

```go
type VerificationStore interface {
    BeginSuite(ctx, row VerificationRun) (VerificationRun, error)  // unique → idempotent replay
    FinishSuite(ctx, id string, f Finish) error                    // only status='running'
    SuiteSet(ctx, runID, sha string) ([]VerificationRun, error)
    MarkSuperseded(ctx, runID, currentSHA string) error
    StaleRunning(ctx, before time.Time) ([]VerificationRun, error)
}
func (s *VerificationService) VerifyRun(ctx context.Context, cmd VerifyCommand) (VerifyOutcome, error)
```

`VerifyCommand` mang `RunID`, `TaskID`, `Attempt`, `LeaseOwner`, `LeaseEpoch`. `VerifyOutcome` trả về `AllPassed`, `SHA`, `Failed` (tên các suite để đưa vào prompt thử lại), `Verdict` (`passed`/`failed`/`error`/`timeout`/`stale_sha`/`lease_lost`), `Retryable`, và `ResumeTo` (`coding` hoặc `verifying`).

Luồng `VerifyRun`:

1. Phân giải dòng worktree (`status='allocated'`) → `CanonicalPath`; đọc `HeadSHA(path)`.
2. **Cổng SHA:** nếu `HEAD != task_runs.commit_sha` → `MarkSuperseded` + phán quyết `stale_sha` → `schedule_retry` với `resume_state=coding`. Không bao giờ tự kiểm chứng lại một cây đã lệch — bằng chứng phải bám theo SHA mà agent được yêu cầu tạo ra.
3. Với từng suite theo thứ tự: `BeginSuite(status='running', commit_sha=sha)` → `runner.Run` (timeout theo suite) → `FinishSuite(trạng thái kết thúc, exit_code, duration, log_ref, digest)`. Suite bắt buộc đầu tiên `failed` sẽ đánh dấu các suite còn lại là `skipped`; một lần chạy lại sẽ có attempt mới.
4. Phán quyết → `TransitionRun`: tất cả đạt → `advance` verifying→qa (vẫn bị chặn `operational:false` cho tới VTX-9); `failed` → `schedule_retry` `resume_state=coding` với danh sách suite thất bại được lưu lại để đưa vào prompt sửa lỗi; `error`/`timeout` → `schedule_retry` `resume_state=verifying`; bị từ chối lease giữa giai đoạn → dừng vòng lặp, đánh dấu dòng hiện tại `error`/`lease_lost`, và leo thang việc kill tiến trình.

`LogSink` ghi đầu ra thu được vào `<EvidenceRoot>/<run_id>/<attempt>/<suite>.log` và trả về `log_ref`. Nếu ghi vào sink thất bại, nó lui về `log_ref='inline'` cộng `log_tail` — bằng chứng không bao giờ bị mất vì lỗi lưu trữ.

## Luồng xử lý

```mermaid
flowchart TD
    A[orchestrator: coding → verifying] --> B[Phân giải worktree + HeadSHA]
    B --> C{HEAD == task_runs.commit_sha?}
    C -- no --> D[MarkSuperseded, phán quyết stale_sha]
    D --> R1[schedule_retry → quay lại coding]
    C -- yes --> E[Suite kế tiếp: BeginSuite running]
    E --> F[execcmd.Run với timeout theo suite]
    F --> G{Exit 0?}
    G -- yes --> H[FinishSuite passed]
    H --> I{Còn suite?}
    I -- yes --> E
    I -- no --> J[advance verifying → qa]
    G -->|exit khác 0| K[FinishSuite failed, phần còn lại skipped]
    K --> R2[schedule_retry → quay lại coding]
    F -->|timeout / lỗi spawn| L[FinishSuite timeout hoặc error]
    L --> R3[schedule_retry → quay lại verifying]
```

### Tương tác với máy trạng thái

| Tương tác | Hành động / actor | Ghi chú |
|---|---|---|
| Vào giai đoạn | `advance` coding→verifying, `orchestrator` (do VTX-7 phát) | Trở thành `operational:true` với epic này, vì `VerifyRun` là bộ thực thi thật. |
| Mọi suite đạt tại SHA được ghim | `advance` verifying→qa, `orchestrator` | Yêu cầu một bộ suite `passed` đầy đủ tại `commit_sha` (`GetSuiteSetAtSHA`); bước chuyển vẫn `operational:false` cho tới khi VTX-9 có consumer QA. |
| Suite `failed` (lỗi kiểm thử thật) | `schedule_retry`, `policy`; `resume_state=coding` | Agent phải sửa; tên các suite thất bại và digest log được đưa vào prompt thử lại. |
| `error` / `timeout` / `stale_sha` | `schedule_retry`, `policy`; `resume_state` theo bảng | Sự cố hạ tầng → chạy lại kiểm chứng; lệch SHA → quay lại coding. |
| Cạn ngân sách / không thể thử lại | `fail`, `policy` | Kết thúc; các dòng bằng chứng vẫn được giữ để điều tra sau và cho chế độ xem DLQ. |
| Người vận hành block/cancel giữa suite | `block`/`cancel` | Tiến trình đang chạy bị kill (cancel ctx → dòng `error`); các dòng còn lại `skipped`. |
| Sự cố giữa suite | reconciler | Đợt quét `StaleRunning` đánh dấu `error`/`worker_crash`; lease hết hạn cho phép một attempt mới bắt đầu; `UNIQUE(run_id,attempt,suite)` ngăn việc ghi kiểu split-brain. |

## Ghi chú vận hành / Xử lý sự cố

| Kết quả | Cách phát hiện | Trạng thái dòng | Hành động cho lượt chạy | Có thể thử lại |
|---|---|---|---|---|
| Suite exit 0 | `ExitCode == 0` | `passed` | Tiếp tục / `advance` | không áp dụng |
| Suite exit ≠ 0 | khác 0 | `failed` | `schedule_retry` → `coding` | có (agent sửa) |
| Chạm hạn thời gian | `TimedOut` | `timeout` | `schedule_retry` → `verifying` | có, có giới hạn |
| Lỗi spawn | lỗi `runner.Run` | `error` | `schedule_retry` → `verifying` | có |
| HEAD lệch trước khi chạy | `HeadSHA != commit_sha` | `superseded` (+ các dòng đánh dấu) | `schedule_retry` → `coding` | có |
| Mất lease / epoch cũ | `TransitionRun` từ chối | `error` (`lease_lost`) | Không — đã bị fence ra ngoài | không áp dụng |
| Worker bị sự cố | đợt quét `StaleRunning` | `error` (`worker_crash`) | Attempt kế tiếp | có |
| Lỗi sink log | lỗi sink | Giữ trạng thái kết thúc, `log_ref='inline'` | Không — bằng chứng suy giảm không bao giờ chặn | không áp dụng |

Các giới hạn cố định (có thể cấu hình): timeout mỗi suite 10 phút; timeout toàn giai đoạn 30 phút; `log_tail` ≤64 KiB; toàn bộ log giới hạn 32 MiB mỗi file kèm dấu đánh dấu bị cắt. Không suite nào được chạy lại tại chỗ — chạy lại là một `attempt` mới, giữ mọi phán quyết trước đó có thể kiểm toán được. Backoff và nhịp thử lại thuộc VTX-11; service này chỉ khai báo `Retryable` và `ResumeTo`.

## Ma trận kiểm thử

| ID | Kiểm thử | Bằng chứng cho |
|---|---|---|
| EXEC-01 | FakeRunner exit 0 cho mọi suite → 5 dòng `passed` tại SHA được ghim, tra cứu của cổng đạt | luồng thành công |
| EXEC-02 | `make test` exit 1 → dòng `failed`, các suite sau `skipped`, `resume=coding` | FR-ERR-001 |
| EXEC-03 | Runner timeout → dòng `timeout`, `resume=verifying` | thực thi có giới hạn |
| EXEC-04 | Lỗi spawn → `error`, có thể thử lại | lớp lỗi hạ tầng |
| EXEC-05 | HEAD lệch trước khi chạy → `stale_sha`, các dòng trước đó `superseded`, tra cứu tại SHA mới rỗng | FR-QA-003 |
| EXEC-06 | Mô phỏng sự cố: các dòng còn `running`, `StaleRunning` đánh dấu `error`, attempt mới chèn sạch sẽ | NFR-REL-001 |
| EXEC-07 | Phát lại cùng `(run_id, attempt, suite)` → idempotent, không có dòng trùng | hiệu ứng exactly-once |
| EXEC-08 | Đường dẫn thoát worktree/symlink bị từ chối trước khi exec | NFR-SEC-001 |
| EXEC-09 | argv của `SuitePlan` không chứa chuỗi từ bên gọi/agent; đầu vào dạng injection không thể tới `exec` | NFR-SEC-001 |
| EXEC-10 | Sink log không hoạt động → `log_ref='inline'`, đuôi ≤64 KiB, có digest | bằng chứng suy giảm |
| EXEC-11 | Đầu ra tràn → `Truncated=true`, phần đuôi được giữ, digest trên toàn bộ luồng | tương tự backpressure |
| EXEC-12 | Bị từ chối lease giữa giai đoạn → tiến trình bị kill, dòng `error`/`lease_lost`, không advance | FR-SCH-002 |
| EXEC-13 | Tích hợp worktree thật: cấp phát qua VTX-4, chạy một target nhanh, dòng được lưu với SHA thật | kiểm thử nền |
| EXEC-14 | `coding→verifying` hoạt động; `verifying→qa` vẫn trả `ErrStageNotOperational` trước VTX-9 | FR-REG-007 |
| EXEC-15 | Người vận hành huỷ giữa suite → tiến trình bị kill, dòng hiện tại kết thúc, phần còn lại `skipped`, lượt chạy `cancelled` | E2E-07 (một phần) |

## Hạng mục mở

| ID | Quyết định | Trạng thái |
|---|---|---|
| D8-1 | Allowlist make target cố định trong mã (`test-boundaries, vet, typecheck, test, build`) | **DECIDED** — khớp với `AGENTS.md`; cột `suite` giữ cho các dòng mở rộng được trong tương lai. |
| D8-2 | Bằng chứng khoá theo đúng SHA; lệch SHA ⇒ `superseded` + `resume=coding`, không bao giờ kiểm chứng lại âm thầm | **DECIDED** — cơ chế trực tiếp của FR-QA-003; phía đọc của cổng vẫn chỉ là một phép tra SHA thuần. |
| D8-3 | `failed` → khôi phục `coding`; `error`/`timeout` → khôi phục `verifying` | **DECIDED** — một phán quyết kiểm thử cần agent hành động; lỗi hạ tầng thì không. |
| D8-4 | Toàn bộ log → sink filesystem + digest; dự phòng đuôi inline ≤64 KiB | **DECIDED** — bộ nhớ có giới hạn, digest phát hiện sửa đổi, bằng chứng sống sót qua sự cố sink. |
| D8-5 | Một dòng cho mỗi `(run_id, attempt, suite)`; attempt kiểm chứng độc lập với attempt của agent | **DECIDED** — kiểm chứng có thể chạy lại trên cùng commit mà không cần attempt coding mới. |
| D8-6 | Kill tiến trình đang chạy khi mất lease/bị block; dòng → `error`, không phải `running` | **DECIDED** — worker bị fence ra ngoài không được để lại một dòng trông như đang xanh. |
| D8-7 | Lưu trữ `verification_attempt` | **DECIDED** — tính `MAX(attempt)+1` qua truy vấn; tránh ghi mới vào bảng run/tranh chấp CAS. |
| D8-8 | Gốc lưu trữ artifact/log và thời gian lưu (filesystem hay object store) | **STAKEHOLDER** — gắn với SRS OD-06; sink filesystem dưới `EvidenceRoot` là khuyến nghị cho MVP; ops phải xác nhận độ bền vững. |
| D8-9 | Những suite nào là đầu vào bắt buộc của cổng, những suite nào chỉ để tham khảo | **STAKEHOLDER** — chính sách cổng thuộc VTX-10; khuyến nghị: cả năm đều bắt buộc trong MVP. |
| D8-10 | Khởi động trước pnpm store / cache Go trong worktree mới | **STAKEHOLDER** — quyết định về hiệu năng/chi phí (NFR-PERF-001 chưa chốt); khuyến nghị dùng cache chia sẻ theo worker. |
| D8-11 | Ai phát `verifying→qa`: service này hay orchestrator | **DECIDED** — orchestrator phát các bước chuyển sau khi tiêu thụ `VerifyOutcome`; service này chỉ đưa ra phán quyết. |
| D8-12 | Thực thi suite đồng thời | **DECIDED** — chỉ tuần tự trong MVP dưới giới hạn admission ≤3 lượt chạy; xem lại nếu NFR-PERF-001 yêu cầu. |

## Liên quan

- [Home](Home)
- [Architecture](Architecture)
- [Môi trường chạy agent](Agent-Runtime)
- [Đường cơ sở yêu cầu](Requirement-Baseline)
- [QA độc lập](Independent-QA)
- [Cổng chất lượng](Quality-Gate)
- [Điều phối thử lại](Retry-Orchestration)
- [Vòng đời worktree](Worktree-Lifecycle)
