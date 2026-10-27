# Tech Stack

> **Source:** [docs/tech-stack.md](https://github.com/hvantoan/vtx/blob/main/docs/tech-stack.md) · **Version:** 1.0.0 · **Status:** Approved & locked

---

## Stack by surface

| Surface / Area | Technology | Version / Spec | Role |
|---|---|---|---|
| Core backend | **Go** | 1.23+ (toolchain 1.25) | Single `apps/backend/go.mod`; static binaries, predictable memory |
| HTTP router | `go-chi/chi/v5` | v5.2.1+ | Idiomatic `net/http` sub-routers and middleware |
| Logging | stdlib `log/slog` | built-in | Structured JSON logs, no third-party logger |
| DB driver | `jackc/pgx/v5` | v5.7.0+ | Native PostgreSQL 17 wire protocol and pooling |
| SQL typing | `sqlc` | v1.30.0 | SQL-first generation of Go structs and queries |
| Migrations | `Goose` | v3.27.0+ | Versioned `.sql` migrations with Up/Down blocks |
| Workflows | Temporal Go SDK | v1.33.0+ | Durable, deterministic orchestration with retries |
| Web | **Next.js 15** + React 19 | 15.x / 19 | App Router, server/client components, strict TS |
| Styling | Tailwind CSS + Lucide icons | v3/v4 | Responsive dark cockpit UI |
| Agent host | **Node.js** + TypeScript | Node 22.x | Pi/OMP adapters over JSON-RPC 2.0 stdio |
| Package manager | **pnpm** | 10.x | Scoped to `apps/web` and `apps/agent-runtime` only |
| Local infra | Docker + Compose | v2.38+ | PostgreSQL 17, Temporal, UI, API, web |
| Build entrypoint | GNU Make | 4.x+ | `make dev/build/test/lint/doctor` |
| CI | GitHub Actions | v4 runners | Path-aware workflows via `dorny/paths-filter` + status gate |

JavaScipt/TypeScript strict mode is mandatory. `: any` and `as any` are forbidden; prefer `unknown`, domain types, generics, or type guards.

---

## Architecture decision records (summary)

### ADR-0001 — Goose for migrations

- **Context:** predictable, idempotent migrations for PostgreSQL 17.
- **Decision:** Goose v3 with standard SQL files (`-- +goose Up` / `-- +goose Down`).
- **Consequences:** no ORM runtime dependency; migrations run from CLI or embedded Go at container start.

### ADR-0002 — stdlib `log/slog`

- **Context:** structured JSON logging with context metadata across services.
- **Decision:** standard library `log/slog` with a JSON handler to stdout.
- **Consequences:** no external logger churn; standard context propagation and level filtering.

### ADR-0003 — Chi router

- **Context:** REST (`/health`, `/ready`), authenticated SSE (`/events`), OpenAPI compliance.
- **Decision:** `go-chi/chi/v5`.
- **Consequences:** native `http.Handler` interop; simple middleware for CORS, request IDs, logging, Bearer auth.

### ADR-0004 — NDJSON framing for agent IPC

- **Context:** Go supervisor spawns and coordinates Node.js Pi/OMP hosts over stdio.
- **Decision:** line-delimited JSON (JSON-RPC 2.0).
- **Consequences:** line-based resynchronisation after a corrupt frame without blocking pipe buffers; supervisor manages process groups (`syscall.Setpgid`) and tears down the whole tree on cancel/timeout.

### ADR-0005 — Go module isolation without `go.work`

- **Context:** Go backend alongside TypeScript apps in one repo.
- **Decision:** one `go.mod` at `apps/backend/go.mod`; `GOWORK=off` in Makefile and CI.
- **Consequences:** no workstation leakage, no accidental `go.work`, reproducible builds.

A further product-level decision — [UI-first configuration](Decisions) — was recorded on 2026-10-15.

---

## Boundary rules tied to the stack

| Rule | Enforcement |
|---|---|
| One Go module, no `go.work` | `check-boundaries.sh`, `GOWORK=off` |
| No cross-app imports | `check-boundaries.sh` |
| No frontend secrets | `check-boundaries.sh` + config validation |
| Deterministic workflows | code review + Temporal replay tests |
| Process-group cleanup | supervisor implementation + tests |

---

## Related

- [Home](Home)
- [Architecture](Architecture)
- [Development](Development)
- [Decisions](Decisions)
- [Agent Runtime](Agent-Runtime)
