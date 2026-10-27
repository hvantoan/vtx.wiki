# Phát triển (Development)

> **Nguồn:** [README.md](https://github.com/hvantoan/vtx/blob/main/README.md) · [CONTRIBUTING.md](https://github.com/hvantoan/vtx/blob/main/CONTRIBUTING.md) · [AGENTS.md](https://github.com/hvantoan/vtx/blob/main/AGENTS.md) · [Makefile](https://github.com/hvantoan/vtx/blob/main/Makefile)

Mọi thứ chạy qua `Makefile` ở gốc kho mã. Không bao giờ gọi trực tiếp toolchain từ các thư mục con trong script hay CI.

---

## Điều kiện tiên quyết

| Công cụ | Tối thiểu | Kiểm tra |
|---|---|---|
| Go | 1.23+ (toolchain 1.25+) | `go version` |
| Node.js | 20+ (ghim 22.23.2) | `node -v` |
| pnpm | 10.x | `pnpm -v` |
| Docker & Compose | Docker 28+, Compose v2.38+ | `docker compose version` |
| Goose | v3.27+ | `goose -version` |
| sqlc | v1.30+ | `sqlc version` |

```bash
make doctor
```

---

## Khởi tạo

### Một lệnh duy nhất (Debian/Ubuntu hoặc Fedora mới)

```bash
git clone https://github.com/hvantoan/vtx.git ~/vtx
~/vtx/infra/scripts/setup-vtx-host.sh
```

Script này cài Docker và các phụ thuộc, sinh secret cho `.env` và chứng chỉ gateway, khởi động stack compose, chạy migration, và build agent runtime phía host (fnm/Node/pnpm/pi).

- `--check` kiểm chứng một bản cài đặt hiện có (compose, `/health`, phiên bản migration, pi).
- `--skip-agents` bỏ qua Node/pi/agent-runtime.
- Lượt chạy tương tác sẽ hỏi cấu hình tiếp nhận Jira và sinh `jira.local.yaml`.
- Chạy `pi` một lần rồi `/login` — OAuth của provider không thể tự động hoá.

### Thủ công

```bash
cp .env.example .env
pnpm install
make compose-up
./infra/scripts/wait-for-it.sh localhost 49432 30
./infra/scripts/wait-for-it.sh localhost 49233 30
make migrate-up
make build
```

---

## Các target của make

| Target | Chức năng |
|---|---|
| `make doctor` | Kiểm tra toolchain và môi trường cục bộ |
| `make build` | Build binary backend, bundle Next.js, agent runtime |
| `make test` | Ranh giới + Go (`-race`) + agent runtime + web |
| `make test-boundaries` | Kiểm tra ranh giới kiến trúc của monorepo |
| `make test-backend` / `test-agent` / `test-web` | Các bộ kiểm thử theo phạm vi |
| `make test-integration` | Kiểm thử tích hợp Go trên một PostgreSQL dùng-một-lần (bắt buộc có `TEST_DATABASE_URL`) |
| `make lint` | `go vet` + ESLint cho web và agent runtime |
| `make typecheck` | TypeScript strict trên web và agent runtime |
| `make migrate-up` / `migrate-down` / `migrate-status` | Migration Goose |
| `make compose-up` / `compose-down` / `compose-logs` | Hạ tầng cục bộ |
| `make master` / `master-once` | Vòng lặp master poller Jira (30 phút) / một lượt duy nhất |
| `make orchestrate` / `orchestrate-once` | Bộ khởi chạy orchestrator cho giai đoạn coding |
| `make clean` | Xoá các sản phẩm build |

Kiểm thử tích hợp sở hữu và đặt lại cơ sở dữ liệu mà chúng trỏ tới. Luôn dùng DSN dùng-một-lần:

```bash
make test-integration \
  TEST_DATABASE_URL='postgres://vtx_user:vtx_password@localhost:49432/vtx_test?sslmode=disable'
```

---

## Quy trình kiểm chứng

Chạy trước khi hoàn thành bất kỳ tác vụ nào:

```bash
make test-boundaries
make vet
make typecheck
make test
make build
```

Mọi kiểm tra phải đạt, không có cảnh báo hay lỗi.

---

## Quy ước

### Backend Go

- Router: `go-chi/chi/v5`.
- Ghi log: chỉ dùng `log/slog`.
- Lưu trữ: `pgx/v5` + `sqlc`; không bao giờ viết SQL thô trong tệp Go — thêm query vào `db/queries/` rồi chạy `sqlc generate`.
- Temporal: workflow tất định tuyệt đối; mọi I/O nằm trong activity. Dùng `workflow.Now(ctx)` và `workflow.Sleep(ctx, d)`.
- Lỗi: bọc bằng `fmt.Errorf("...: %w", err)`; không bao giờ bỏ qua một cách âm thầm.

### Migration và sqlc

```bash
goose -dir apps/backend/db/migrations create add_feature_table sql
cd apps/backend && sqlc generate
```

Migration phải idempotent (`CREATE TABLE IF NOT EXISTS`, v.v.). Không bao giờ sửa tay `apps/backend/internal/persistence/db/*`; đó là mã được sinh tự động.

### Agent runtime

- Chỉ dùng NDJSON JSON-RPC 2.0. `stdout` được dành riêng cho các frame hợp lệ; chẩn đoán đi ra `stderr` (`logStderr`).
- Tác vụ chạy dài phải tôn trọng cơ chế huỷ qua `AbortSignal`.

### TypeScript

- `strict: true`; không dùng `: any` hay `as any`.
- Ưu tiên `Promise.withResolvers()` thay vì `new Promise((resolve, reject) => …)`.
- Không dùng timer thời gian thực trong kiểm thử (`ts-no-test-timers`); dùng fake timer hoặc tín hiệu promise.

---

## Checklist pull request

- [ ] `make test-boundaries` đạt với zero vi phạm.
- [ ] `make test` đạt các bộ Go, agent runtime và web.
- [ ] `make lint` và `make typecheck` đạt với zero lỗi.
- [ ] `make build` biên dịch binary và bundle sạch.
- [ ] Không commit secret, khoá hay thông tin xác thực nội bộ.
- [ ] Không có `go.work`, không có `apps/desktop` / `apps/mobile` / gói UI dùng chung mang tính dự phòng.

---

## Liên quan

- [Trang chủ](Home)
- [Kiến trúc](Architecture)
- [Công nghệ sử dụng](Tech-Stack)
- [Quyết định](Decisions)
