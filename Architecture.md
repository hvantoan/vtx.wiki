# Kiến trúc (Architecture)

> **Nguồn:** [docs/architecture.md](https://github.com/hvantoan/vtx/blob/main/docs/architecture.md) · **Phiên bản tài liệu:** 1.0.0 · **Trạng thái:** Approved

Nền tảng là một monorepo gồm ba ứng dụng có thể chạy được (backend Go, cockpit Next.js, agent runtime Node) và một lớp hạ tầng Docker Compose. Mọi giao tiếp đều đi qua các hợp đồng tường minh — không có import chéo ngôn ngữ và không có thông tin đăng nhập cơ sở dữ liệu nào bị chia sẻ xuống trình duyệt.

---

## Bối cảnh hệ thống

```mermaid
flowchart TB
    OP[Lập trình viên / Người vận hành] -->|make &lt;target&gt; / CLI| ROOT[VTX Monorepo]

    subgraph ROOT
        WEB[apps/web<br/>Next.js 15 · React 19]
        API[apps/backend · cmd/api<br/>Chi HTTP · SSE]
        WORKER[apps/backend · cmd/worker<br/>Temporal worker]
        DB[(internal/persistence<br/>pgx + sqlc + Goose)]
        SUP[internal/agent<br/>bộ giám sát tiến trình]
        RT[apps/agent-runtime<br/>Pi / OMP hosts]

        WEB -->|HTTP REST / SSE<br/>xác thực Bearer| API
        API --> DB
        WORKER --> DB
        API --> SUP
        WORKER --> SUP
        SUP -->|JSON-RPC 2.0<br/>NDJSON qua stdio<br/>cách ly Setpgid| RT
    end

    subgraph INFRA[infra/compose]
        PG[(postgres:17<br/>vtx_platform, temporal)]
        TS[temporalio/auto-setup:1.26.2]
        TUI[temporalio/ui:2.34.0<br/>:49234]
        NGX[cổng nginx<br/>:49443]
    end

    API --- PG
    WORKER --- PG
    WORKER --- TS
    TS --- PG
    NGX --> API
```

### Thành phần

| Thành phần | Trách nhiệm |
|---|---|
| `cmd/api` | Liveness/readiness, trạng thái hệ thống, trạng thái worker, luồng sự kiện SSE có xác thực |
| `cmd/worker` | Đăng ký các workflow và activity Temporal tất định; đồng thời chạy bộ khởi chạy orchestrator |
| `cmd/cli` | Kiểm tra môi trường và trạng thái worker của `platform doctor` |
| `internal/persistence` | Truy cập PostgreSQL qua `pgx/v5`, sinh mã bởi `sqlc`, migrate bởi Goose |
| `internal/orchestration` | Workflow Temporal (tất định) và activity (toàn bộ I/O) |
| `internal/agent` | Khởi tạo và giám sát các tiến trình con Node trong nhóm tiến trình Unix |
| `apps/agent-runtime` | Host JSON-RPC bao bọc các coding agent Pi và OMP |
| `apps/web` | Cockpit cho người vận hành, tiêu thụ SSE, không có secret backend, không có Docker socket |

---

## Bất biến ranh giới

1. **Một module Go duy nhất.** Đúng một `go.mod`, đặt tại `apps/backend/go.mod`. `go.work` / `go.work.sum` bị cấm; Makefile và CI đặt `GOWORK=off`.
2. **Không import chéo ranh giới.** `apps/web` không bao giờ import mã của backend hay agent-runtime; việc tích hợp đi qua `contracts/` (OpenAPI trên HTTP/SSE).
3. **Không rò rỉ secret.** Frontend không bao giờ nhận chuỗi kết nối DB, endpoint gRPC Temporal hay secret của supervisor.
4. **Cách ly Docker socket.** Ứng dụng web không bao giờ mount `/var/run/docker.sock`.
5. **Tính tất định của workflow.** Workflow không bao giờ gọi `time.Now()`, `rand.Int()` hay thực hiện I/O. Các hiệu ứng bên ngoài chỉ nằm trong activity.
6. **Dọn dẹp nhóm tiến trình.** Tiến trình con của agent được sinh với `Setpgid: true` và toàn bộ nhóm tiến trình bị kết thúc khi huỷ hoặc hết thời gian, ngăn chặn tiến trình mồ côi.

`infra/scripts/check-boundaries.sh` (qua `make test-boundaries`) thực thi các quy tắc này trong CI.

---

## Tiếp nhận webhook Jira — xác thực hai lớp

Webhook quản trị của Jira Cloud Free không thể gửi header `Authorization` tuỳ chỉnh hay chữ ký HMAC. Vì vậy ingress sử dụng hai lớp thông tin xác thực độc lập:

```mermaid
sequenceDiagram
    participant J as Jira Cloud
    participant N as Cổng Nginx :49443
    participant A as Backend Go :49080

    J->>N: POST /webhooks/{path-secret}/jira
    N->>N: xác thực path secret (luân chuyển primary/secondary)
    Note over N: không khớp → 403
    N->>N: rewrite loại bỏ secret
    N->>N: ghi đè Authorization: Bearer GATEWAY_INTERNAL_AUTH_TOKEN
    N->>A: POST /webhooks/jira (token nội bộ)
    A->>A: so sánh thời gian hằng trong GatewayAuthMiddleware
    A-->>N: 2xx
```

- **Lớp 1 — secret trong đường dẫn URL (nginx).** Một `map` tạo mẫu bằng envsubst so sánh đoạn đường dẫn với `WEBHOOK_PATH_SECRET_PRIMARY` / `_SECONDARY` (chồng lấn khi luân chuyển); `rewrite … break` loại bỏ secret để nó không bao giờ lọt vào log của Go.
- **Lớp 2 — token nội bộ được chèn (Go).** Gateway ghi đè `Authorization` vô điều kiện; giá trị do client cung cấp bị loại bỏ. `GatewayAuthMiddleware` so sánh theo thời gian hằng với `GATEWAY_INTERNAL_AUTH_TOKEN`.
- **Việc tách biệt token là bắt buộc.** `API_AUTH_TOKEN` có mặt trong bundle trình duyệt (`NEXT_PUBLIC_API_AUTH_TOKEN`), nên route webhook không bao giờ được dùng lại nó. `config.Validate()` làm khởi động thất bại nếu token gateway rỗng hoặc bằng token API.
- **Cổng API đã công bố vẫn giữ nguyên.** `${VTX_API_PORT}:49080` vẫn truy cập được cho dashboard; bảo vệ webhook đến từ lớp 2, không phải từ việc ẩn cổng.

Xem [Tiếp nhận webhook Jira](Jira-Webhook-Intake) để biết runbook vận hành.

---

## Hạ tầng

| Dịch vụ | Image | Cổng | Mục đích |
|---|---|---|---|
| PostgreSQL | `postgres:17-alpine` | `49432` | Cơ sở dữ liệu `vtx_platform` và `temporal` |
| Temporal | `temporalio/auto-setup:1.26.2` | `49233` | Engine workflow bền vững |
| Temporal UI | `temporalio/ui:2.34.0` | `49234` | Kiểm tra workflow |
| Backend API | build từ `apps/backend` | `49080` | REST + SSE |
| Web cockpit | build từ `apps/web` | `49030` | Giao diện người vận hành |
| Cổng Nginx | `infra/compose` | `49443` | Ingress webhook Jira |

`infra/postgres/init-dbs.sql` tạo cả hai cơ sở dữ liệu trong lần khởi động đầu tiên. Compose đọc tường minh tệp `.env` ở gốc kho mã (`--env-file`) để việc nội suy `${JIRA_*}`, `${GATEWAY_*}` và `${WEBHOOK_*}` hoạt động.

---

## Liên quan

- [Trang chủ](Home)
- [Công nghệ sử dụng](Tech-Stack)
- [Phát triển](Development)
- [Tiếp nhận webhook Jira](Jira-Webhook-Intake)
- [Runtime agent](Agent-Runtime)
- [Bộ lập lịch](Scheduler)
