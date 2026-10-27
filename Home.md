# VTX — Autonomous Development Pipeline

> **Repository:** [hvantoan/vtx](https://github.com/hvantoan/vtx) · **Phase:** 0 (Bootstrap) · **Wiki source:** `docs/` on `main`

VTX is an enterprise-grade monorepo for an **autonomous development pipeline**. It takes work items from Jira, orchestrates them through durable Temporal workflows, runs coding agents inside isolated Git worktrees, verifies the result through an independent QA stage and a deterministic quality gate, and finally opens a Draft PR — with a real-time operator cockpit on top.

---

## Pipeline at a glance

```mermaid
flowchart LR
    A[Jira issue<br/>Ready to Dev] --> B[Webhook / poller intake]
    B --> C[Requirement baseline]
    C --> D[Scheduler<br/>admission + leases]
    D --> E[Isolated worktree]
    E --> F[Agent runtime<br/>Pi / OMP over JSON-RPC]
    F --> G[Independent QA<br/>exact SHA]
    G --> H{Quality gate}
    H -- PASS --> I[Draft PR]
    H -- FAIL --> J[Bounded retry<br/>with audit]
    J --> E
    D --> K[Operator dashboard<br/>SSE telemetry]
    G --> K
    H --> K
    I --> K
```

---

## What is in the box

| Surface | Description |
|---|---|
| **Backend** (`apps/backend`) | Single Go module: Chi HTTP API, Temporal worker, platform CLI, PostgreSQL persistence, agent supervisor |
| **Agent runtime** (`apps/agent-runtime`) | Node.js/TypeScript host for Pi and OMP coding agents, JSON-RPC 2.0 over stdio (NDJSON) |
| **Web cockpit** (`apps/web`) | Next.js 15 dashboard: health matrix, readiness probes, SSE event stream |
| **Contracts** (`contracts/`) | OpenAPI 3.1, JSON-RPC agent IPC schemas, SSE event schemas |
| **Infra** (`infra/`) | Docker Compose (PostgreSQL 17, Temporal, API, web, nginx gateway), bootstrap and boundary scripts |

Technology: **Go 1.23+**, **Temporal 1.26**, **PostgreSQL 17**, **Next.js 15 / React 19**, **Node.js 22**, **pnpm 10**, **Docker Compose**. Full rationale in [Tech Stack](Tech-Stack).

---

## Quickstart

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

Run the services:

```bash
./apps/backend/bin/api                  # API on :49080
pnpm --filter @vtx/web dev              # cockpit on :49030
```

Verify everything:

```bash
make test            # boundaries + Go (-race) + agent runtime + web
make lint
make typecheck
```

On a clean Debian/Ubuntu or Fedora host, `infra/scripts/setup-vtx-host.sh` performs the whole bootstrap (Docker, secrets, gateway certs, compose, migrations, agent runtime). See [Development](Development) for prerequisites, targets and conventions.

### Local ports

| Service | Port |
|---|---|
| Web cockpit | `49030` |
| Backend API | `49080` |
| PostgreSQL 17 | `49432` |
| Temporal gRPC | `49233` |
| Temporal Web UI | `49234` |
| Nginx gateway (Jira webhooks) | `49443` |

---

## Repository map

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

## Wiki index

### Overview
- [Architecture](Architecture) — system context, components, boundary invariants
- [Tech Stack](Tech-Stack) — versions, ADR summary
- [Design System](Design-System) — cockpit tokens, typography, AX surfaces
- [Decisions](Decisions) — ADR log, including the UI-first configuration decision

### Pipeline milestones
| Page | Milestone |
|---|---|
| [Requirement Baseline](Requirement-Baseline) | VTX-6 |
| [Scheduler](Scheduler) | VTX-5 — admission, leases, fencing |
| [Agent Runtime](Agent-Runtime) | VTX-7 — session registry, host protocol |
| [Execution Adapters](Execution-Adapters) | VTX-8 — verification runs |
| [Independent QA](Independent-QA) | VTX-9 — exact-SHA evidence and verdicts |
| [Quality Gate](Quality-Gate) | VTX-10 — deterministic gate decisions |
| [Retry Orchestration](Retry-Orchestration) | VTX-11 — bounded retries, outbox/DLQ |
| [Draft PR](Draft-PR) | VTX-12 — PR only after gate PASS |
| [Dashboard](Dashboard) | VTX-13 — operator API, audit, settings |
| [Orchestrator Extension](Orchestrator-Extension) | Coding-stage orchestrator launcher |

### Operations
- [Worktree Lifecycle](Worktree-Lifecycle)
- [Task Registry](Task-Registry)
- [Jira Webhook Intake](Jira-Webhook-Intake)
- [Jira Master Poller](Jira-Master-Poller)

### Development
- [Development](Development) — bootstrap, make targets, conventions, PR checklist

---

## Core API surface

| Endpoint | Method | Auth | Description |
|---|---|---|---|
| `/health` | GET | Public | Liveness probe |
| `/ready` | GET | Public | PostgreSQL + Temporal readiness |
| `/api/v1/system/status` | GET | Public | Runtime engine status |
| `/api/v1/workers` | GET | Public | Temporal worker status and queues |
| `/api/v1/events` | GET | Bearer / `?token=` | Server-Sent Events telemetry stream |

OpenAPI 3.1 specification: [`contracts/openapi/v1/openapi.yaml`](https://github.com/hvantoan/vtx/blob/main/contracts/openapi/v1/openapi.yaml).
