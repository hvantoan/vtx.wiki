# VTX — Đường ống phát triển tự động

> **Kho mã:** [hvantoan/vtx](https://github.com/hvantoan/vtx) · **Giai đoạn:** 0 (Bootstrap) · **Nguồn wiki:** `docs/` trên `main`

VTX là monorepo cấp doanh nghiệp cho một **đường ống phát triển tự động**. Hệ thống nhận hạng mục công việc từ Jira, điều phối chúng qua các Temporal workflow bền vững, chạy coding agent bên trong những Git worktree cô lập, kiểm chứng kết quả qua một giai đoạn QA độc lập và một cổng chất lượng tất định, rồi cuối cùng mở Draft PR — kèm theo một cockpit vận hành thời gian thực ở lớp trên cùng.

---

## Toàn cảnh đường ống

```mermaid
flowchart LR
    A[Jira issue<br/>Ready to Dev] --> B[Tiếp nhận webhook / poller]
    B --> C[Baseline yêu cầu]
    C --> D[Bộ lập lịch<br/>admission + lease]
    D --> E[Worktree cô lập]
    E --> F[Runtime agent<br/>Pi / OMP qua JSON-RPC]
    F --> G[QA độc lập<br/>đúng SHA]
    G --> H{Cổng chất lượng}
    H -- PASS --> I[Draft PR]
    H -- FAIL --> J[Thử lại có giới hạn<br/>kèm audit]
    J --> E
    D --> K[Bảng điều khiển người vận hành<br/>telemetry SSE]
    G --> K
    H --> K
    I --> K
```

---

## Thành phần chính

| Bề mặt | Mô tả |
|---|---|
| **Backend** (`apps/backend`) | Một module Go duy nhất: API HTTP Chi, Temporal worker, CLI nền tảng, lưu trữ PostgreSQL, supervisor agent |
| **Agent runtime** (`apps/agent-runtime`) | Host Node.js/TypeScript cho coding agent Pi và OMP, JSON-RPC 2.0 qua stdio (NDJSON) |
| **Web cockpit** (`apps/web`) | Dashboard Next.js 15: ma trận sức khoẻ, probe mức sẵn sàng, luồng sự kiện SSE |
| **Contracts** (`contracts/`) | OpenAPI 3.1, schema IPC JSON-RPC của agent, schema sự kiện SSE |
| **Infra** (`infra/`) | Docker Compose (PostgreSQL 17, Temporal, API, web, cổng nginx), script bootstrap và kiểm tra ranh giới |

Công nghệ: **Go 1.23+**, **Temporal 1.26**, **PostgreSQL 17**, **Next.js 15 / React 19**, **Node.js 22**, **pnpm 10**, **Docker Compose**. Lý do đầy đủ trong [Công nghệ sử dụng](Tech-Stack).

---

## Bắt đầu nhanh

```bash
git clone https://github.com/hvantoan/vtx.git ~/vtx
cd ~/vtx
cp .env.example .env
pnpm install
make doctor          # verify local toolchain
make compose-up      # PostgreSQL + Temporal (+ API/web containers)
make migrate-up      # Goose migrations
make build           # Go binaries, Next.js bundle, agent runtime
```

Chạy các dịch vụ:

```bash
./apps/backend/bin/api                  # API on :49080
pnpm --filter @vtx/web dev              # cockpit on :49030
```

Kiểm chứng toàn bộ:

```bash
make test            # boundaries + Go (-race) + agent runtime + web
make lint
make typecheck
```

Trên một máy Debian/Ubuntu hoặc Fedora sạch, `infra/scripts/setup-vtx-host.sh` thực hiện toàn bộ quá trình bootstrap (Docker, secret, chứng chỉ gateway, compose, migration, agent runtime). Xem [Phát triển](Development) để biết điều kiện tiên quyết, các target và quy ước.

### Cổng cục bộ

| Dịch vụ | Cổng |
|---|---|
| Web cockpit | `49030` |
| Backend API | `49080` |
| PostgreSQL 17 | `49432` |
| Temporal gRPC | `49233` |
| Temporal Web UI | `49234` |
| Cổng Nginx (webhook Jira) | `49443` |

---

## Sơ đồ kho mã

```
vtx/
├── Makefile                # sole entrypoint: build, test, dev, doctor
├── apps/
│   ├── backend/            # the ONLY Go module (github.com/vtx/platform)
│   ├── web/                # Next.js 15 App Router cockpit
│   └── agent-runtime/      # Pi / OMP host, JSON-RPC stdio
├── contracts/              # OpenAPI 3.1 + agent IPC + event schemas
├── docs/                   # architecture, ADRs, design specs, runbooks
├── infra/                  # compose stack, postgres init, scripts
└── tests/                  # cross-cutting and E2E evidence
```

---

## Mục lục wiki

### Tổng quan
- [Kiến trúc](Architecture) — bối cảnh hệ thống, các thành phần, bất biến ranh giới
- [Công nghệ sử dụng](Tech-Stack) — phiên bản, tóm tắt ADR
- [Hệ thống thiết kế](Design-System) — token cockpit, kiểu chữ, các bề mặt AX
- [Quyết định](Decisions) — nhật ký ADR, gồm quyết định cấu hình ưu tiên UI

### Các mốc đường ống
| Trang | Mốc |
|---|---|
| [Baseline yêu cầu](Requirement-Baseline) | VTX-6 |
| [Bộ lập lịch](Scheduler) | VTX-5 — admission, lease, fencing |
| [Runtime agent](Agent-Runtime) | VTX-7 — sổ đăng ký phiên, giao thức host |
| [Adapter thực thi](Execution-Adapters) | VTX-8 — các lượt chạy kiểm chứng |
| [QA độc lập](Independent-QA) | VTX-9 — bằng chứng và phán quyết theo SHA chính xác |
| [Cổng chất lượng](Quality-Gate) | VTX-10 — quyết định cổng tất định |
| [Điều phối thử lại](Retry-Orchestration) | VTX-11 — thử lại có giới hạn, outbox/DLQ |
| [Draft PR](Draft-PR) | VTX-12 — chỉ tạo PR sau khi cổng PASS |
| [Bảng điều khiển](Dashboard) | VTX-13 — API cho người vận hành, audit, cài đặt |
| [Tiện ích mở rộng Orchestrator](Orchestrator-Extension) | Bộ khởi chạy orchestrator cho giai đoạn coding |

### Vận hành
- [Vòng đời worktree](Worktree-Lifecycle)
- [Sổ đăng ký tác vụ](Task-Registry)
- [Tiếp nhận webhook Jira](Jira-Webhook-Intake)
- [Master poller Jira](Jira-Master-Poller)

### Phát triển
- [Phát triển](Development) — bootstrap, các target của make, quy ước, checklist PR

---

## Bề mặt API cốt lõi

| Endpoint | Phương thức | Xác thực | Mô tả |
|---|---|---|---|
| `/health` | GET | Public | Probe liveness |
| `/ready` | GET | Public | Mức sẵn sàng của PostgreSQL + Temporal |
| `/api/v1/system/status` | GET | Public | Trạng thái runtime engine |
| `/api/v1/workers` | GET | Public | Trạng thái worker Temporal và các hàng đợi |
| `/api/v1/events` | GET | Bearer / `?token=` | Luồng telemetry Server-Sent Events |

Đặc tả OpenAPI 3.1: [`contracts/openapi/v1/openapi.yaml`](https://github.com/hvantoan/vtx/blob/main/contracts/openapi/v1/openapi.yaml).
