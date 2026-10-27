# Operator Dashboard (VTX-13)

> **Milestone:** VTX-13 · **Status:** Design spec — implementation-grade · **Source:** [docs/design/vtx-13-dashboard.md](https://github.com/hvantoan/vtx/blob/main/docs/design/vtx-13-dashboard.md)

## Overview

VTX-13 turns the Phase-0 cockpit (a platform-health-only `/` page) into an **operator console** for the pipeline: measured subsystem readiness, live run inventory with stage progress, per-run drill-down (timeline, audit, evidence, commit SHA, PR link, error disposition), and authenticated, audited operator mutations (block / resume / cancel / DLQ redrive / PR sync). Realtime updates flow over the existing SSE stream, hardened and extended.

The dashboard **reads** registry/worktree/PR data through typed views and **mutates** only through the existing transition endpoint plus two new operator actions. It never bypasses the state machine — there is no "set state" endpoint.

## Scope / Requirements

Three honesty rules carried over from `design-guidelines.md` and the SRS:

1. **Measured, not hardcoded** (FR-UI-001): every status tile traces to a real probe or table — `/health`, extended `/ready`, `worker_heartbeats`, `outbox_events` aggregates, `task_runs`. Unknown/unpolled renders as `UNKNOWN`, never a fabricated value.
2. **Authenticated mutations with audit** (FR-UI-003): the only run-mutation path stays `POST /api/v1/registry/runs/{run_id}/transitions` under the `operator` actor token; audit records actor + sanitized reason + correlation. A new `operator_audit_log` covers mutations that produce no `task_run_events` row (DLQ redrive, PR sync).
3. **Credential in header, always** (FR-UI-004): SSE keeps the `fetch` + `Authorization: Bearer` pattern (EventSource cannot set headers — that is why `fetch` streaming is used). A `?token=` query parameter is **not** a credential and must never be accepted.

| SRS ID | Design response |
|---|---|
| FR-UI-001 | `GET /operator/overview` (state histogram, deferred count, admission 0–3 from live `task_runs`), `/operator/workers` (staleness = 3× beat interval), `/ready` with a real `outbox` probe; stage progress derived from state position |
| FR-UI-002 | `GET /operator/runs/{run_id}` aggregates run (sha/branch/error), timeline, worktree, PR + `ci_status`, gate decision evidence, last `error_code`/`error_message` |
| FR-UI-003 | Mutations via existing transitions endpoint (`actor_type=human`) plus redrive/sync, all under `RegistryActorMiddleware`; `X-Operator-Id` carried into audit metadata |
| FR-UI-004 | `GET /api/v1/events` keeps Bearer auth; any request carrying `token`/`access_token`/`auth` query params is rejected 401 `credential_in_query` |
| §7 Registry API | Reuses the existing `/api/v1/registry/*` surface; new `/api/v1/operator/*` shares the error envelope and status semantics |
| §7 Web | Fetch-streaming SSE (not EventSource); readiness tiles show actual dependency statuses including `degraded`; stale data (>3×poll) is dimmed |
| UC-06/UC-07 | `OperatorActions` → transitions; `OutboxPanel` → outbox stats, DLQ list, audited redrive |
| NFR-OPS-001 | `/ready` gains `dependencies.outbox` (`up`/`degraded`/`down` by `READY_OUTBOX_LAG_WARN`, default 5m); outbox stats per event type |
| NFR-SEC-001 | No new unauthenticated route; operator surface is a separate middleware group from the dashboard token; audit rows store actor names/ids, never tokens |
| NFR-PRIV-001 | Operator token supplied via env (`REGISTRY_ACTOR_OPERATOR_TOKEN`); no secrets committed; Next.js receives only non-secret config |
| NFR-AUD-001 | Run detail joins `registry_tasks → execution_intents/task_runs → commit_sha/branch → pull_requests`; `X-Operator-Id` is display attribution, not a credential |
| NFR-CON-001 | Mutations go through `TransitionRun` CAS; UI always sends `expected_version` and surfaces `stale_version` as "refresh and retry" — never auto-retries |
| OD-03 | Dashboard SSE does **not** consume/ACK outbox events — a read-only tailer sidesteps multi-consumer ACK semantics entirely |
| OD-06 | Poll cadences and heartbeat intervals are config, not hardcoded; placeholder thresholds are flagged |

## Design

### Data model (migration `00013_ops.sql`, shared with VTX-11)

```sql
CREATE TABLE IF NOT EXISTS worker_heartbeats (
    worker_id TEXT NOT NULL,
    worker_kind TEXT NOT NULL CHECK (worker_kind IN
        ('temporal', 'dispatcher', 'scheduler', 'agent_host')),
    queue TEXT,
    started_at TIMESTAMPTZ NOT NULL,
    last_beat_at TIMESTAMPTZ NOT NULL,
    active_runs INT NOT NULL DEFAULT 0,
    metadata JSONB,              -- version, host, config digest — display only
    PRIMARY KEY (worker_id, worker_kind)
);

CREATE TABLE IF NOT EXISTS operator_audit_log (
    audit_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    actor TEXT NOT NULL, operator_id TEXT,
    action TEXT NOT NULL,        -- 'dlq.redrive' | 'pull_request.sync' | ...
    target_type TEXT NOT NULL, target_id TEXT NOT NULL,
    reason TEXT, correlation_id VARCHAR(128), request_id VARCHAR(128),
    outcome TEXT NOT NULL CHECK (outcome IN ('applied', 'rejected', 'error')),
    detail JSONB, created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Each loop that can hold a lease (outbox dispatcher, temporal worker, scheduler, future agent-runtime bridge) upserts its heartbeat row on a beat interval; staleness is computed at read time (older than 3× interval ⇒ `down`), never stored. `operator_audit_log` **complements** `task_run_events`, never replaces it. Also adds `outbox_events.redrive_count` (declared in 00012 too, `IF NOT EXISTS` in both) and indexes `idx_task_runs_state_updated (state, updated_at DESC)` and a partial index on `outbox_events(dead_lettered_at)`.

New sqlc file `db/queries/operator.sql`: `RunStateHistogram`, `CountDeferredIntents`, `ListRunsFiltered` (state/issue_key, cursor on `(updated_at, run_id)`), `OutboxStatsByType`, `ListDeadLettered`, `RedriveDeadLetter` (clears `dead_lettered_at`, resets `next_attempt_at`, increments `redrive_count` in one UPDATE), `UpsertWorkerHeartbeat`, `ListWorkerHeartbeats`, `InsertOperatorAudit`.

### Ports

- `OperatorReader`: `RunStateHistogram`, `ListRuns(f, cursor, limit)`, `GetRunDetail(runID)`, `OutboxStats`, `ListDeadLettered`, `ListWorkerHeartbeats`.
- `OperatorMutator.RedriveDeadLetter(outboxID, audit)` — clears dead-letter state and writes the audit row in **one** transaction; idempotent because the UPDATE's `WHERE dead_lettered_at IS NOT NULL` affects 0 rows ⇒ `ErrNotDeadLettered`.
- `OperatorMutator.InsertOperatorAudit`, `HeartbeatWriter.Beat(hb)`.

`RunDetailView` composes existing `RunView`/`TaskView`/`EventView` plus `WorktreeView`, `PullRequestView` (VTX-12) and `GateVerdictView{verdict, policy_version, evidence, decided_at}` — one JSON document per run, so the detail page makes exactly one request.

### HTTP surface (`RegistryActorMiddleware` group)

| Route | Actors | Purpose |
|---|---|---|
| `GET /api/v1/operator/overview` | operator, policy | `{runs_by_state, deferred_count, admission:{max:3, active}, outbox:{pending,retrying,dead_lettered,oldest_age_seconds}, workers_up/down}` |
| `GET /api/v1/operator/runs?state=&issue_key=&cursor=&limit=` | operator, policy | Paginated run list joined to task (`issue_key`), `pr_url`, `commit_sha` |
| `GET /api/v1/operator/runs/{run_id}` | operator, policy | `RunDetailView` aggregate |
| `GET /api/v1/operator/outbox` | operator, policy | Per-event-type pending / retrying / dead-lettered / oldest age |
| `GET /api/v1/operator/outbox/dlq?after=&limit=` | operator, policy | Dead-lettered events (id, type, reason, attempts, redrive_count, dead_lettered_at) |
| `POST /api/v1/operator/outbox/dlq/{outbox_id}/redrive` | **operator only** | Body `{reason}`; writes audit + clears DL in one tx; 409 `not_dead_lettered` |
| `GET /api/v1/operator/workers` | operator, policy | Heartbeats + computed `up`/`down` + merged Temporal worker list |

Policy actors keep read access so automation (retry orchestrator) can observe without a second credential; **mutations are operator-only** — a scheduler/orchestrator token gets 403 `forbidden`, matching `domain.Evaluate`'s actor gating. Errors use the same envelope: `unauthorized` 401, `forbidden` 403, `not_found` 404, `invalid_request` 400, `not_dead_lettered` 409, `credential_in_query` 401, `sync_throttled` 409. A token that authenticates but isn't permitted is always 403, never silent.

`X-Operator-Id` is optional (≤64 chars, whitespace-flattened), copied to context, injected as `metadata.operator_id` on transitions and as `operator_id` in `operator_audit_log`. It is **not** a credential — display-level attribution pending a real IdP.

### SSE hardening and feed

- **Auth:** `EventStreamAuthMiddleware` accepts the console's operator/policy tokens with the read allowlist while retaining the legacy dashboard bearer token. Scheduler/orchestrator ⇒ 403; gateway, unknown, or missing credentials ⇒ 401. `RejectQueryCredentials` turns "never in the query string" into a server-enforced contract.
- **Feed source:** `sse_tailer.go` polls `outbox_events` read-only for `task_run.created.v1`, `task_run.state_changed.v1`, `task_run.intent_deferred.v1`, `pull_request.opened.v1` every `SSE_TAIL_INTERVAL` (default 2s), ordered by `created_at > cursor`. It **never claims or ACKs**, so the outbox stays owned by its real consumers.
- **Dedup/resume:** the SSE `id:` field is `outbox_id`; `Last-Event-ID` (or `?last_event_id=`) resumes the cursor. The in-memory hub keeps no history beyond the current poll window — the DB is the buffer.
- **Filter:** optional `?run_id=<uuid>` narrows the tail server-side. `system.heartbeat` frames every 15s keep proxies from closing the stream.

### Config (`ValidateOperator()`)

`SSE_TAIL_INTERVAL` (2s), `SSE_TAIL_BATCH` (200), `WORKER_HEARTBEAT_INTERVAL` (15s), `WORKER_STALE_FACTOR` (3 ⇒ down after 45s), `READY_OUTBOX_LAG_WARN` (5m ⇒ `degraded`), `OPERATOR_PAGE_MAX` (200, matching registry `maxPageLimit`), `DASHBOARD_API_TOKEN`. All env-backed with dev defaults; production values pending the OD-06 baseline.

## Flows

```mermaid
flowchart LR
    A[Operator UI] -->|Bearer + X-Operator-Id| B{RegistryActorMiddleware}
    B -->|operator| C[POST /registry/runs/id/transitions]
    B -->|operator| D[POST /operator/outbox/dlq/id/redrive]
    B -->|operator| E[POST /pull_requests/id/sync]
    B -->|operator, policy| F[GET /operator/*]
    C --> G[(task_runs + task_run_events)]
    D --> H[(outbox_events + operator_audit_log)]
    E --> I[(pull_requests)] --> J[(operator_audit_log)]
    G --> K[SSE tailer /api/v1/events]
    H --> K
    K -->|state_changed = invalidation| A
```

### Operator-driven actions

| UI action | Transition call | Actor | From states | To |
|---|---|---|---|---|
| Block | `block` + reason | operator | any nonterminal | `blocked` (`resume_state` parked) |
| Resume | `resume` | operator | `blocked` | stored `resume_state` |
| Cancel | `cancel` + reason | operator | any nonterminal | `cancelled` (terminal) |
| Redrive DLQ | *not a run transition* — outbox mutation + audit | operator | — | event re-queued for its consumer |

`schedule_retry`/`retry_due`/`fail`/`advance`/`begin`/`complete` are **not** exposed in the UI — they belong to scheduler/policy/orchestrator actors, and humans must not impersonate them.

Stage progress is a pure function: position of `state` in `[preparing, coding, verifying, qa, quality_gate, pr_draft, completed]`; `queued` → 0% "awaiting admission", `blocked`/`retry_wait` → badge on the parked stage, `failed`/`cancelled` → terminal badge with no percent. Nothing is stored, so it can never disagree with the state machine. Admission visibility (`{max: 3, active: count(nonterminal runs)}`) is displayed from live rows — a counter above 3 is a real bug signal.

## Frontend (`apps/web`)

| Route / component | Data |
|---|---|
| `/` PlatformStatus | `/health`, `/ready` (+`outbox` dep), `/api/v1/system/status`, `/operator/workers`, `/operator/overview` |
| `/runs` RunListPage | overview histogram + cursor-paginated `GET /operator/runs` ("Load more") |
| `/runs/[runId]` RunDetailPage | `GET /operator/runs/{id}` + `GET /registry/runs/{id}/events` + SSE `?run_id=` |
| `OutboxPanel` | `GET /operator/outbox`, `GET /operator/outbox/dlq` |
| `OperatorActions` | `POST /registry/runs/{id}/transitions` |
| `DlqPanel` redrive | `POST /operator/outbox/dlq/{id}/redrive` |

Components: `RunStateBadge` (all 12 states → `MetricBadge` variant, label always present), `StageProgressBar` (6-segment rail + completed cap, parked/terminal overlays), `RunTimeline` (`role="log"`, ordered by `version`, showing action/actor/state/reason, `operator_id` sub-label for humans), `EvidencePanel` (SHA, branch, gate verdict + policy + evidence JSON, PR card with draft badge and CI status), `ErrorDispositionCard` (`error_code`, `retry_due_at`, `attempt`, last failed transition), `OperatorActions` (confirm dialog with mandatory reason ≥3 chars, `expected_version` from the loaded run, 409 → toast + auto-refetch), `OutboxPanel`/`DlqTable`/`RedriveConfirm`, `WorkerHeartbeatCard`.

`lib/api.ts` gains typed fetchers (`fetchOperatorOverview`, `listRuns`, `getRunDetail`, `fetchOutboxStats`, `listDlq`, `redriveDlq`, `postTransition`) with `cache: "no-store"`, `{data, error, latencyMs}` returns, and no `any`. Token resolution: `sessionStorage['vtx.operator_token']` (set via a `/settings` field) → `NEXT_PUBLIC_API_AUTH_TOKEN` read-only fallback; mutations add `X-Operator-Id` from `sessionStorage['vtx.operator_id']`.

Realtime wiring extends the existing fetch reader: an event is an **invalidation signal, never a state patch** — the DB stays source of truth. Accessibility and honesty: skeletons, stale dimming, `UNKNOWN` badges, focus rings, `prefers-reduced-motion`, no emoji, no raw tokens or connection strings rendered (only `pr_url`, repo name, SHA).

## Open items

| # | Decision | Status |
|---|---|---|
| D1 | SSE feed via read-only outbox tailer (no claim/ACK) | DECIDED — sidesteps OD-03; DB is the buffer |
| D2 | Operator mutations reuse the existing transitions endpoint | DECIDED — duplicating it would fork audit truth |
| D3 | MVP credential: operator token in `sessionStorage` (settings UI), `NEXT_PUBLIC_*` read-only fallback on private network | DECIDED (MVP) + **STAKEHOLDER** (hardening) — before any non-private deployment, move behind a route-handler session or real IdP; owner Platform Administrator |
| D4 | `X-Operator-Id` free-text subprincipal (no IdP yet) | DECIDED (MVP); **STAKEHOLDER** follow-up: SSO/IdP-backed principal |
| D5 | Worker liveness via `worker_heartbeats` upsert, 3× beat staleness | DECIDED |
| D6 | `/ready` adds `dependencies.outbox` with `READY_OUTBOX_LAG_WARN=5m` | DECIDED — value is a placeholder, mechanism is decided |
| D7 | Policy actor may read `/operator/*`, never mutate | DECIDED |
| D8 | Run-list cursor on `(updated_at, run_id)` descending | DECIDED — stable under concurrent updates |
| D9 | Page cap 200 (`OPERATOR_PAGE_MAX`) | DECIDED — matches registry `maxPageLimit` |
| D10 | Whether `/operator/*` also serves machine actors via a fifth "dashboard" token | **STAKEHOLDER** — only if external monitoring must read the surface; owner Tech Lead |
| D11 | CI evidence honesty: show `ci_status` verbatim; unknown renders `UNKNOWN` | DECIDED — mirrors OD-05 posture |

Test matrix (abridged): UI-01 auth/403 per route, UI-02 `credential_in_query` rejection, UI-03 SSE filter + `Last-Event-ID` resume, UI-04 tailer never claims, UI-05 overview counts and ≤3 admission, UI-06 heartbeat staleness, UI-07 `/ready` outbox degradation, UI-08 human audit fields, UI-09 concurrent double-submit `stale_version`, UI-10/11 redrive applied vs `not_dead_lettered`, UI-12 single-payload run detail, UI-13 `X-Operator-Id` sanitization, UI-14 badge/progress mapping for all 12 states (vitest), UI-15 dialog requires reason, no auto-retry (vitest + RTL), UI-16 SSE client never appends credentials to the URL, UI-17 migration 00013 up/down on a populated DB, UI-18 no token material in any response or audit row.

## Related

- [Home](Home)
- [Design-System](Design-System) — `MetricBadge`, stale/dimmed states, accessibility rules
- [Task-Registry](Task-Registry) — transitions endpoint and audit events
- [Quality-Gate](Quality-Gate) — verdict shown in `EvidencePanel`
- [Draft-PR](Draft-PR) — PR card, CI status, sync endpoint
- [Retry-Orchestration](Retry-Orchestration) — DLQ redrive, `delivery_redrives`, blocked triage
- [Scheduler](Scheduler) — heartbeats and retry sweeps
