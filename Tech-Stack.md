# Công nghệ sử dụng (Tech Stack)

> **Nguồn:** [docs/tech-stack.md](https://github.com/hvantoan/vtx/blob/main/docs/tech-stack.md) · **Phiên bản:** 1.0.0 · **Trạng thái:** Approved & locked

---

## Công nghệ theo bề mặt

| Bề mặt / Khu vực | Công nghệ | Phiên bản / Đặc tả | Vai trò |
|---|---|---|---|
| Backend lõi | **Go** | 1.23+ (toolchain 1.25) | Một `apps/backend/go.mod` duy nhất; binary tĩnh, bộ nhớ ổn định |
| Bộ định tuyến HTTP | `go-chi/chi/v5` | v5.2.1+ | Sub-router và middleware `net/http` theo phong cách idiomatic |
| Ghi log | stdlib `log/slog` | tích hợp sẵn | Log JSON có cấu trúc, không dùng logger bên thứ ba |
| Driver CSDL | `jackc/pgx/v5` | v5.7.0+ | Giao thức wire và pooling gốc của PostgreSQL 17 |
| Định kiểu SQL | `sqlc` | v1.30.0 | Sinh struct và query Go theo hướng SQL-first |
| Migration | `Goose` | v3.27.0+ | Migration `.sql` có phiên bản với các khối Up/Down |
| Workflow | Temporal Go SDK | v1.33.0+ | Điều phối bền vững, tất định kèm cơ chế thử lại |
| Web | **Next.js 15** + React 19 | 15.x / 19 | App Router, server/client component, TS strict |
| Tạo kiểu | Tailwind CSS + Lucide icons | v3/v4 | Giao diện cockpit tối, đáp ứng (responsive) |
| Host agent | **Node.js** + TypeScript | Node 22.x | Adapter Pi/OMP trên JSON-RPC 2.0 stdio |
| Trình quản lý gói | **pnpm** | 10.x | Chỉ áp dụng cho `apps/web` và `apps/agent-runtime` |
| Hạ tầng cục bộ | Docker + Compose | v2.38+ | PostgreSQL 17, Temporal, UI, API, web |
| Điểm vào build | GNU Make | 4.x+ | `make dev/build/test/lint/doctor` |
| CI | GitHub Actions | v4 runners | Workflow nhận biết đường dẫn qua `dorny/paths-filter` + cổng trạng thái |

Chế độ strict của JavaScript/TypeScript là bắt buộc. `: any` và `as any` bị cấm; hãy dùng `unknown`, kiểu miền (domain type), generic hoặc type guard.

---

## Bản ghi quyết định kiến trúc (tóm tắt)

### ADR-0001 — Goose cho migration

- **Bối cảnh:** migration có thể dự đoán và idempotent cho PostgreSQL 17.
- **Quyết định:** Goose v3 với các tệp SQL chuẩn (`-- +goose Up` / `-- +goose Down`).
- **Hệ quả:** không phụ thuộc ORM runtime; migration chạy từ CLI hoặc từ Go nhúng khi container khởi động.

### ADR-0002 — `log/slog` của thư viện chuẩn

- **Bối cảnh:** ghi log JSON có cấu trúc kèm metadata ngữ cảnh xuyên các dịch vụ.
- **Quyết định:** `log/slog` của thư viện chuẩn với JSON handler ghi ra stdout.
- **Hệ quả:** không biến động do logger bên ngoài; lan truyền ngữ cảnh và lọc mức log theo chuẩn.

### ADR-0003 — Router Chi

- **Bối cảnh:** REST (`/health`, `/ready`), SSE có xác thực (`/events`), tuân thủ OpenAPI.
- **Quyết định:** `go-chi/chi/v5`.
- **Hệ quả:** tương thích gốc với `http.Handler`; middleware đơn giản cho CORS, request ID, logging, xác thực Bearer.

### ADR-0004 — Đóng khung NDJSON cho IPC của agent

- **Bối cảnh:** supervisor Go sinh và điều phối các host Node.js Pi/OMP qua stdio.
- **Quyết định:** JSON phân cách theo dòng (JSON-RPC 2.0).
- **Hệ quả:** tái đồng bộ theo dòng sau một frame hỏng mà không chặn bộ đệm ống dẫn; supervisor quản lý nhóm tiến trình (`syscall.Setpgid`) và dọn toàn bộ cây tiến trình khi huỷ/hết thời gian.

### ADR-0005 — Cách ly module Go không dùng `go.work`

- **Bối cảnh:** backend Go nằm cạnh các ứng dụng TypeScript trong cùng một kho mã.
- **Quyết định:** một `go.mod` tại `apps/backend/go.mod`; `GOWORK=off` trong Makefile và CI.
- **Hệ quả:** không rò rỉ cấu hình máy trạm, không vô tình tạo `go.work`, build tái lập được.

Một quyết định cấp sản phẩm khác — [cấu hình ưu tiên UI](Decisions) — được ghi nhận ngày 2026-10-15.

---

## Quy tắc ranh giới gắn với công nghệ

| Quy tắc | Cách thực thi |
|---|---|
| Một module Go, không có `go.work` | `check-boundaries.sh`, `GOWORK=off` |
| Không import chéo ứng dụng | `check-boundaries.sh` |
| Không có secret ở frontend | `check-boundaries.sh` + kiểm tra cấu hình |
| Workflow tất định | review mã + kiểm thử replay Temporal |
| Dọn dẹp nhóm tiến trình | triển khai supervisor + kiểm thử |

---

## Liên quan

- [Trang chủ](Home)
- [Kiến trúc](Architecture)
- [Phát triển](Development)
- [Quyết định](Decisions)
- [Runtime agent](Agent-Runtime)
