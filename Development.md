# Development

> **Sources:** [README.md](https://github.com/hvantoan/vtx/blob/main/README.md) · [CONTRIBUTING.md](https://github.com/hvantoan/vtx/blob/main/CONTRIBUTING.md) · [AGENTS.md](https://github.com/hvantoan/vtx/blob/main/AGENTS.md) · [Makefile](https://github.com/hvantoan/vtx/blob/main/Makefile)

Everything runs through the root `Makefile`. Never invoke toolchains directly from subdirectories in scripts or CI.

---

## Prerequisites

| Tool | Minimum | Check |
|---|---|---|
| Go | 1.23+ (toolchain 1.25+) | `go version` |
| Node.js | 20+ (pinned 22.23.2) | `node -v` |
| pnpm | 10.x | `pnpm -v` |
| Docker & Compose | Docker 28+, Compose v2.38+ | `docker compose version` |
| Goose | v3.27+ | `goose -version` |
| sqlc | v1.30+ | `sqlc version` |

```bash
make doctor
```

---

## Bootstrap

### One command (fresh Debian/Ubuntu or Fedora)

```bash
git clone https://github.com/hvantoan/vtx.git ~/vtx
~/vtx/infra/scripts/setup-vtx-host.sh
```

The script installs Docker and dependencies, generates `.env` secrets and gateway certificates, starts the compose stack, runs migrations, and builds the host-side agent runtime (fnm/Node/pnpm/pi).

- `--check` verifies an existing install (compose, `/health`, migration version, pi).
- `--skip-agents` skips Node/pi/agent-runtime.
- Interactive runs prompt for Jira intake settings and generate `jira.local.yaml`.
- Run `pi` once and `/login` — provider OAuth cannot be automated.

### Manual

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

## Make targets

| Target | What it does |
|---|---|
| `make doctor` | Check local toolchain and environment |
| `make build` | Build backend binaries, Next.js bundle, agent runtime |
| `make test` | Boundaries + Go (`-race`) + agent runtime + web |
| `make test-boundaries` | Monorepo architectural boundary checks |
| `make test-backend` / `test-agent` / `test-web` | Scoped suites |
| `make test-integration` | Go integration tests against a throwaway PostgreSQL (`TEST_DATABASE_URL` required) |
| `make lint` | `go vet` + ESLint for web and agent runtime |
| `make typecheck` | Strict TypeScript across web and agent runtime |
| `make migrate-up` / `migrate-down` / `migrate-status` | Goose migrations |
| `make compose-up` / `compose-down` / `compose-logs` | Local infrastructure |
| `make master` / `master-once` | Jira master poller loop (30 min) / single pass |
| `make orchestrate` / `orchestrate-once` | Coding-stage orchestrator launcher |
| `make clean` | Remove build artifacts |

Integration tests own and reset the database they are pointed at. Always use a throwaway DSN:

```bash
make test-integration \
  TEST_DATABASE_URL='postgres://vtx_user:vtx_password@localhost:49432/vtx_test?sslmode=disable'
```

---

## Verification protocol

Run before completing any task:

```bash
make test-boundaries
make vet
make typecheck
make test
make build
```

All checks must pass with zero warnings or errors.

---

## Conventions

### Go backend

- Router: `go-chi/chi/v5`.
- Logging: `log/slog` only.
- Persistence: `pgx/v5` + `sqlc`; never write raw SQL in Go files — add queries to `db/queries/` and run `sqlc generate`.
- Temporal: workflows strictly deterministic; all I/O in activities. Use `workflow.Now(ctx)` and `workflow.Sleep(ctx, d)`.
- Errors: wrap with `fmt.Errorf("...: %w", err)`; never discard silently.

### Migrations and sqlc

```bash
goose -dir apps/backend/db/migrations create add_feature_table sql
cd apps/backend && sqlc generate
```

Migrations must be idempotent (`CREATE TABLE IF NOT EXISTS`, etc.). Never hand-edit `apps/backend/internal/persistence/db/*`; it is generated.

### Agent runtime

- NDJSON JSON-RPC 2.0 only. `stdout` is reserved for valid frames; diagnostics go to `stderr` (`logStderr`).
- Long-running tasks must honour cancellation via `AbortSignal`.

### TypeScript

- `strict: true`; no `: any` or `as any`.
- Prefer `Promise.withResolvers()` over `new Promise((resolve, reject) => …)`.
- No wall-clock timers in tests (`ts-no-test-timers`); use fake timers or promise signals.

---

## Pull request checklist

- [ ] `make test-boundaries` passes with zero violations.
- [ ] `make test` passes Go, agent runtime, and web suites.
- [ ] `make lint` and `make typecheck` pass with zero errors.
- [ ] `make build` compiles binaries and bundles cleanly.
- [ ] No secrets, keys, or internal credentials committed.
- [ ] No `go.work`, no speculative `apps/desktop` / `apps/mobile` / shared UI packages.

---

## Related

- [Home](Home)
- [Architecture](Architecture)
- [Tech Stack](Tech-Stack)
- [Decisions](Decisions)
