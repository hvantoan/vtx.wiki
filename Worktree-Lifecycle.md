# Vòng đời worktree (Worktree Lifecycle)

> **Khu vực:** Vận hành · **Nguồn:** [docs/runbooks/worktree-lifecycle.md](https://github.com/hvantoan/vtx/blob/main/docs/runbooks/worktree-lifecycle.md)

## Tổng quan

Dịch vụ worktree (VTX-4, migration `00005_worktrees.sql`) cấp cho mỗi lượt chạy
một git worktree riêng trên nhánh riêng của nó, sở hữu lease của lượt chạy để
fencing các worker chạy song song, và là bề mặt mà scheduler (VTX-5) sẽ gọi tới;
VTX-7 thực thi bên trong worktree đã được cấp phát.

Quyền sở hữu được chia tách có chủ đích:

| Thành phần | Sở hữu |
|---|---|
| VTX-3 (registry) | Các dòng `task_runs`, các cột `task_runs.lease_*`, `task_runs.branch`, máy trạng thái của lượt chạy |
| VTX-4 (dịch vụ này) | Bảng `worktrees`, toàn bộ ghi vào `task_runs.lease_*`, vòng đời thư mục worktree, cache kho mã nguồn |
| VTX-5 (scheduler) | Tiếp nhận và lập lịch — bên gọi dự kiến của allocate/release |
| VTX-7 (agent runtime) | Thực thi bên trong đường dẫn và nhánh đã được cấp phát |

Các bất biến then chốt:

- **Fencing bằng lease.** `AllocateWorktree` tăng `task_runs.lease_epoch` và
  đặt `lease_owner` / `lease_expires_at` trong *cùng một transaction* với thao
  tác chèn dòng worktree. Bất kỳ bên nào giữ epoch cũ hơn đều là stale và phải
  dừng lại.
- **Idempotency theo `run_id`.** `worktrees.run_id` là `UNIQUE`; một lần cấp
  phát được thử lại sẽ trả về dòng đã tồn tại với `existing=true` thay vì tạo
  cây thứ hai.
- **Đường dẫn tất định.** Worktree nằm tại `<WORKTREE_ROOT>/<run_id>`, nhờ đó
  các thư mục mồ côi do crash có thể được nhận diện qua reconciliation.
- **Danh tính kho mã nguồn chỉ được lưu một lần.** URL repo được gắn ở lần cấp
  phát đầu tiên (`SetRegistryTaskRepoURL`, có bảo vệ NULL) và được dùng lại về
  sau. `UpsertRegistryTask` dùng COALESCE cho `repo_url` để một bên gọi không
  hay biết không bao giờ xóa mất nó.
- **Trạng thái bẩn được cách ly (quarantine), không bao giờ bị xóa.** Mọi trạng
  thái tracked hoặc untracked chưa commit đều khiến thư mục được chuyển sang
  `WORKTREE_QUARANTINE_ROOT` và dòng ghi nhận `quarantined`. `git worktree
  remove` chỉ chạy trên cây sạch; `--force` không bao giờ được dùng.
- **Mỗi tác vụ chỉ có một worktree đang hoạt động** được đảm bảo bởi partial
  unique index `idx_worktrees_active_per_task` (song ánh với bất biến I-03 của
  lượt chạy). Về lý thuyết điều này không thể chạm tới qua dịch vụ vì I-03 đã
  giới hạn số lượt chạy đồng thời, nhưng vẫn được phòng vệ.

## Điều kiện tiên quyết / Cấu hình

Dịch vụ cần PostgreSQL (schema registry) và Temporal. Temporal worker phải
đăng ký các activity và workflow reconcile.

| Env | Mặc định | Ý nghĩa |
|---|---|---|
| `WORKTREE_ROOT` | `./var/worktrees` | Thư mục cha; mỗi lượt chạy một thư mục con |
| `WORKTREE_QUARANTINE_ROOT` | `./var/worktrees-quarantine` | Đích đến cho cây bẩn và worktree mồ côi do crash |
| `REPO_CACHE_ROOT` | `./var/repo-cache` | Mỗi `repo_url` một bản clone; worktree được tạo từ đó |
| `WORKTREE_LEASE_TTL` | `2m` | Thời hạn lease được ghi khi cấp phát |
| `WORKTREE_RECONCILE_INTERVAL` | `5m` | Chu kỳ của Temporal schedule `vtx-worktree-reconcile` |
| `WORKTREE_OWNER` | `worktree-service` | Giá trị ghi vào `task_runs.lease_owner` |

Mọi đường dẫn đều được chuẩn hóa theo các root đã cấu hình trước khi thực hiện
bất kỳ thao tác filesystem hay git nào (`gitops.CanonicalPath`), nhờ đó path
traversal và symlink escape bị từ chối.

**Hỗ trợ nền tảng:** backend nhắm tới unix (Linux/macOS trong CI và triển khai).
Lock của repo-cache có cả hai phiên bản `flock` (`internal/gitops/lock_unix.go`)
và `LockFileEx` (`lock_windows.go`), nên `internal/gitops` biên dịch được ở mọi
nơi. Việc giám sát process-group của `internal/agent` (`Setpgid`, tín hiệu
PGID âm) chỉ dành cho unix theo build constraint; một agent supervisor cho
Windows sẽ cần một bản port dùng Job Object, chứ không phải một shim syscall.

## Quy trình

### 1. Cấp phát worktree

Gọi activity `AllocateWorktree` từ giai đoạn `preparing`, hoặc dùng HTTP:

```http
POST /api/v1/worktrees/allocate
{ "run_id": "<uuid>", "repo_url": "git@github.com:org/repo.git", "base_ref": "main" }
```

- `repo_url` là tùy chọn nhưng **bắt buộc phải được cung cấp ở lần cấp phát đầu
  tiên của một tác vụ**; các lần cấp phát sau cho cùng tác vụ dùng lại giá trị
  đã lưu.
- Phản hồi là `201` khi tạo worktree mới và `200` kèm `existing=true` khi lượt
  chạy đã sở hữu một worktree. Hãy coi `existing=true` là "một lần thử trước đó
  đang sở hữu dòng này", không phải lỗi.
- Phản hồi mang `path` và `branch`; VTX-7 chạy agent với `cwd = path` trên
  `branch` đã được tạo sẵn.

Các endpoint đọc:

| Phương thức | Đường dẫn | Mục đích |
|---|---|---|
| GET | `/api/v1/worktrees` | Liệt kê worktree |
| GET | `/api/v1/worktrees/runs/{run_id}` | Worktree của một lượt chạy |
| POST | `/api/v1/worktrees/runs/{run_id}/release` | Giải phóng (`{reason?}`) |

Bề mặt HTTP được mount trong nhóm `RegistryActorMiddleware`, nên áp dụng đúng
các quy tắc actor-token như API registry.

### 2. Giữ lease còn sống

Lên lịch `RenewWorktreeLease` với nhịp **ngắn hơn `WORKTREE_LEASE_TTL`** thì
lease mới có ý nghĩa. Cho tới khi VTX-7 nối được bên gọi gia hạn, mọi lease
đang sống đều hết hạn sau một TTL kể từ lúc cấp phát, nên việc hết hạn không
thể phân biệt worker đã chết với worker còn sống.

### 3. Giải phóng khi hoàn tất

Gọi `ReleaseWorktree` khi lượt chạy kết thúc. Cây sạch được gỡ bằng
`git worktree remove`; cây bẩn được chuyển sang quarantine và dòng ghi nhận
chuyển thành `quarantined`. Nhờ vậy đầu ra chưa commit của agent không bao giờ
bị mất một cách âm thầm. Các dòng `worktrees` được giữ lại sau khi giải phóng
như lịch sử, giống `task_run_events`.

### 4. Reconciliation

`ReconcileWorktrees` chạy theo hai cách: một lần khi worker khởi động, và theo
Temporal schedule `vtx-worktree-reconcile` mỗi `WORKTREE_RECONCILE_INTERVAL`.
Mỗi lượt chạy sẽ:

1. thu hồi các worktree thuộc về **các lượt chạy đã kết thúc (terminal)**;
2. cách ly các thư mục mồ côi do crash nằm dưới `WORKTREE_ROOT`;
3. tiếp tục vượt qua từng lỗi riêng lẻ (được báo trong `errors[]`).

Các lease đã hết hạn trên những lượt chạy **chưa kết thúc** hiện *chưa* được thu
hồi. Đây là một đánh đổi có chủ đích: khi chưa có gia hạn lease, dịch vụ không
thể chứng minh một worker đã chết, nên worktree của worker chết sẽ bị rò rỉ cho
tới khi lượt chạy chuyển trạng thái.

### 5. Xử lý các thư mục đã cách ly

Các thư mục đã cách ly không bao giờ bị tự động xóa. Người vận hành kiểm tra
từng thư mục (đầu ra của agent có thể có giá trị), trục vớt hoặc bỏ nó, rồi xóa
thủ công. Làm tương tự với các dòng stale, nhưng chỉ sau khi xác nhận lượt chạy
đã kết thúc.

## Kiểm chứng

1. **Vòng lặp cấp phát.** Gọi allocate hai lần cho cùng `run_id`; lần thứ hai
   phải trả về `200` với `existing=true` và cùng `path`.
2. **Lease đã được ghi.** Kiểm tra dòng của lượt chạy:

   ```sql
   SELECT lease_epoch, lease_owner, lease_expires_at, branch
   FROM task_runs WHERE run_id = '<run_id>';
   ```

   `lease_epoch` phải đã tăng và `lease_owner` phải bằng `WORKTREE_OWNER`.
3. **Bố cục thư mục.** Xác nhận `<WORKTREE_ROOT>/<run_id>` tồn tại và là một
   worktree đã đăng ký (`git -C <REPO_CACHE_ROOT>/<repo> worktree list`).
4. **Schedule reconcile.** Xác nhận schedule tồn tại và đang chạy trên Temporal
   UI hoặc qua `tctl`. Kiểm tra log của worker để thấy dòng tổng kết
   `worktree_reconcile` cùng các con số đếm.
5. **Hành vi giải phóng.** Giải phóng một lượt chạy có tệp chưa commit; kỳ vọng
   có một thư mục dưới `WORKTREE_QUARANTINE_ROOT` và `status='quarantined'`,
   không bao giờ là xóa.
6. **Thu hồi lượt chạy terminal.** Hoàn tất/hủy một lượt chạy, chờ một lượt
   reconcile, rồi xác nhận dòng worktree đã được giải phóng và thư mục đã biến
   mất (cây sạch) hoặc đã được cách ly (cây bẩn).

## Xử lý sự cố / Các kiểu lỗi

| Triệu chứng | Nguyên nhân khả dĩ | Hành động |
|---|---|---|
| Allocate bị chặn lâu | Lần `git clone` đầu tiên của một repo lớn chạy bên trong transaction cấp phát, giữ row lock; các bên gọi đồng thời cùng lượt chạy bị chặn phía sau | Chờ; nếu độ trễ thấy rõ, chuyển bước clone sang một pre-stage |
| Allocation trả về `200` ngoài dự kiến | Thử lại một lần trước đó; `existing=true` | Xác nhận `path`/`branch` trả về, không tạo cây thứ hai |
| Release thất bại với worktree hợp lệ | Thiếu bản clone trong cache kho mã nguồn; `git worktree remove` cần nó | Khôi phục bản clone dưới `REPO_CACHE_ROOT`, rồi thử lại release |
| Cây bẩn không bị xóa | Theo thiết kế — cây bẩn được cách ly | Kiểm tra `WORKTREE_QUARANTINE_ROOT`, trục vớt, xóa thủ công |
| `errors[]` của reconcile khác rỗng | Lỗi từng mục, ví dụ thư mục không thể di chuyển (quyền, mount) | Khắc phục vấn đề filesystem; lượt chạy đã tiếp tục, sẽ chạy lại ở nhịp kế tiếp |
| Worktree của worker chết không bao giờ trở về | Lượt chạy của nó chưa kết thúc và chưa có gia hạn lease | Chuyển lượt chạy sang trạng thái terminal (hoặc hủy nó) để reconcile có thể thu hồi |
| Lease hết hạn trong khi worker vẫn sống | Không có bên gọi `RenewWorktreeLease`, hoặc gia hạn chậm hơn `WORKTREE_LEASE_TTL` | Nối/giảm chu kỳ gia hạn; coi epoch là nguồn chân lý |
| Không thể xóa schedule reconcile | Schedule được tạo bởi worker khởi động trước và không có bề mặt quản trị | Dùng `tctl` hoặc Temporal UI |
| Đường dẫn bị từ chối | Chuẩn hóa phát hiện traversal hoặc symlink escape | Chỉ dùng đường dẫn nằm dưới các root đã cấu hình |

## Liên quan

- [Trang chủ](Home)
- [Kiến trúc](Architecture)
- [Sổ đăng ký tác vụ](Task-Registry)
- [Bộ lập lịch](Scheduler)
- [Agent Runtime](Agent-Runtime)
- [Bộ chuyển đổi thực thi](Execution-Adapters)
- [Điều phối thử lại](Retry-Orchestration)
- [Bản nháp PR](Draft-PR)
