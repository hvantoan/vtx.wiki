# Scheduler — Admission, Leases, and Deferred Promotion

> **Milestone:** VTX-5 · **Status:** Draft for implementation (design lane A, coordinator-written) · **Source:** [docs/design/vtx-5-scheduler.md](https://github.com/hvantoan/vtx/blob/main/docs/design/vtx-5-scheduler.md)

## Overview

VTX-5 turns the contract-only scheduler actor introduced in VTX-3 into a running component. It decides **who may hold a coding slot**: it admits `queued` runs in FIFO order under a hard cap of **three concurrent coding executions**, grants and renews fencing leases, promotes deferred intents when a slot frees up, and recovers runs whose worker died.

The scheduler does **not** allocate worktrees (VTX-4's `WorktreeService` does that inside `preparing`), does not run agents (VTX-7), and does not judge evidence (VTX-9/10). It only owns admission, lease lifecycle, deferred-intent promotion, and recovery.

## Scope / Requirements

| SRS ID | Requirement (paraphrased) | Design decision |
|---|---|---|
| FR-SCH-001 | Admit ≤3 coding tasks; overflow policy published | Live-slot ledger derived from `task_runs`; cap enforced in the database under `pg_advisory_xact_lock`, not by an in-memory counter. Overflow runs stay `queued` (FIFO); policy is exposed via `GET /operator/overview.admission`. |
| FR-SCH-002 | Lease owner, monotonic epoch, expiry, renew; stale worker fenced | Reuses VTX-4 queries verbatim: `AcquireRunLease` (epoch++ CAS), `RenewRunLease` (owner+epoch+unexpired), `ReleaseRunLease`. Every mutating call carries `expected_lease_epoch`. |
| FR-SCH-003 | Per-run worktree; no cross-run reuse | Allocation happens inside `preparing` via `WorktreeService.Allocate(runID)`; the scheduler only triggers `begin`. Isolation guarantees stay in VTX-4. |
| FR-SCH-004 | Crash recovery keeps ownership clear; cleanup never frees a live-leased worktree | `RecoverySweeper` blocks expired-lease runs with `error_code=lease_lost`; the slot stays counted until stop is confirmed. |
| FR-REG-004 | ≥1 admitted nonterminal run per task; intents deferred durably | `DeferredPromoter` drains `deferred_intents` FIFO for tasks with no active run, marks the intent `admitted`, and creates a new `queued` run in one transaction. |
| FR-REG-005 | CAS + actor authz + lease fencing on every transition | Mutations go through `RegistryTransitioner.TransitionRun` with `expected_version`, `expected_lease_epoch`, and actor `scheduler` for `begin`/`retry_due`. |
| FR-EVT-001/004 | Consumer routing by `event_type`; no phantom ACKs | A second `Dispatcher` consumer named `scheduler` consumes `task_run.created.v1` and `task_run.state_changed.v1`; the registry's consumer never ACKs them. |
| UC-03 | Run admitted or deferred per capacity | `admitted` vs `deferred` is decided at intake (VTX-3); VTX-5 separately decides `queued → preparing` by slot availability. Two gates, both durable. |
| UC-06 | Crash loses no state; stale lease rejected | Admission is a single transaction; a mid-transaction crash leaves the run `queued` and it is re-picked on the next tick. |
| NFR-CON-001 | ≥2 writer processes, exactly one wins | Advisory lock serializes slot math; CAS on `task_runs.version` is the second line of defence. |
| NFR-OPS-001 | Observable admission and lag | `task_run.admitted.v1` carries `live_slots`; `worker_heartbeats` feeds `/operator/workers`. |
| NFR-AUD-001 | Traceable actor and reason | `task_run_events` rows carry actor `scheduler`/`policy` and the propagated `correlation_id`; `run.lease_lost.v1` records fencing evidence. |

## Design

### Data model

The only new table is `worker_heartbeats`. The admission ledger is **derived** from `task_runs`, so there is no second source of truth to reconcile.

| Column | Type | Notes |
|---|---|---|
| `worker_id` | `TEXT` | e.g. `scheduler-01`, `agent-host-<run>` |
| `worker_kind` | `TEXT` | `temporal`, `dispatcher`, `scheduler`, `agent_host`, `sweeper` |
| `run_id` | `UUID` | Agent-host rows only; `ON DELETE SET NULL` |
| `queue` | `TEXT` | Queue name, where applicable |
| `active_runs` | `INT` | Reporting field, defaults to 0 |
| `last_beat_at` | `TIMESTAMPTZ` | Freshness anchor |
| `metadata` | `JSONB` | Version, host, pid, capacity notes |
| `started_at` | `TIMESTAMPTZ` | Process start |
| PK | `(worker_id, worker_kind)` | One host may run several worker kinds |

A worker is **`up`** when `now() - last_beat_at < 3 × beat interval` (default 15 s). Status is computed at read time — there is no status column ("measured, not hardcoded").

### Queries (`db/queries/scheduler.sql`)

| Query | Purpose |
|---|---|
| `ListQueuedRunsForAdmission` | FIFO `queued` candidates ordered by `created_at, run_id`, `LIMIT n FOR UPDATE SKIP LOCKED` so replicas grab distinct runs. |
| `CountLiveAdmissionSlots` | Counts nonterminal runs in `preparing`/`coding`, runs with `lease_expires_at > now`, or `blocked` with `error_code='lease_lost'`. |
| `ListExpiredLeaseRuns` | RecoverySweeper input: nonterminal runs with a lapsed lease. |
| `ClaimDeferredForTask` | Flips the FIFO head `pending_deferred` intent to `admitted` and returns it. |
| `UpsertWorkerHeartbeat` | Refreshes `last_beat_at`, `run_id`, and metadata for a worker. |

### Package layout and ports

```
internal/scheduler/
  scheduler.go   // SchedulerService: main loop + admission path
  admission.go   // AdmissionLedger + Admit() tx (slot check → lease → begin)
  promotion.go   // DeferredPromoter: drain FIFO on terminal transition
  heartbeat.go   // Heartbeat writer + staleness reader
  sweeper.go     // RecoverySweeper: expired leases → block via policy actor
  ports.go       // SchedulerStore interfaces
```

`SchedulerStore` exposes `ListQueuedRunsForAdmission`, `CountLiveAdmissionSlots`, `AcquireRunLease`, `TransitionRun`, `ListExpiredLeaseRuns`, `ClaimDeferredForTask`, `HasActiveRunForTask`, `CreateRunForIntent`, and `UpsertWorkerHeartbeat`. Every admission and promotion call runs inside a single `pgx.Tx`, matching the VTX-3/4 transaction boundary discipline.

### Trigger model

- **Event-driven fast path** — dispatcher consumer `scheduler` reacts to `task_run.created.v1` (new queued run → try to admit) and `task_run.state_changed.v1` (terminal transition → promote deferred, then try admission).
- **Tick fallback** — `SCHEDULER_TICK` (default 5 s) sweeps the same two routines. Events are a latency optimization, never a correctness input.
- **Beats** — each scheduler replica writes a `scheduler` heartbeat every `BEAT_INTERVAL` (15 s); `agent_host` beats are written by VTX-7 keyed to `run_id`.

### Admission transaction (the ≤3 invariant)

```mermaid
sequenceDiagram
    participant D as Dispatcher (consumer scheduler)
    participant S as Scheduler replica
    participant DB as PostgreSQL
    D->>S: task_run.created.v1 / tick
    S->>DB: BEGIN
    S->>DB: pg_advisory_xact_lock(hashtext('vtx-admission'))
    S->>DB: CountLiveAdmissionSlots()
    alt live < 3
        S->>DB: ListQueuedRunsForAdmission(3 - live) FOR UPDATE SKIP LOCKED
        S->>DB: AcquireRunLease(owner=scheduler-<id>, ttl=120s)
        S->>DB: TransitionRun(begin → preparing, expected_lease_epoch)
        S->>DB: emit task_run.admitted.v1 {run_id, lease_epoch, live_slots}
    end
    S->>DB: COMMIT
```

Order is load-bearing: `begin` requires a lease, so the **lease grant precedes the transition inside the same transaction**. `pg_advisory_xact_lock` makes count+grant atomic across replicas; `SKIP LOCKED` means two replicas never fight over the same run.

### Lease policy

| Parameter | Default | Notes |
|---|---|---|
| `LEASE_TTL` | 120 s | Granted at admission; the VTX-7 host renews every 15 s during execution. |
| `BEAT_INTERVAL` | 15 s | Scheduler and agent-host heartbeat cadence; `up` = beat < 3× interval. |
| Renewal | 15 s | Keeps the lease alive for the duration of agent runtime. |
| Release | owner+epoch | Terminal or blocked transitions release via `ReleaseRunLease`. |

Stale-lease rejection is structural rather than new logic: `RenewRunLease` returns zero rows for a wrong owner/epoch/expired lease, and downstream `TransitionRun` calls carry `expected_lease_epoch`. VTX-5 is simply the first writer that *grants* leases — VTX-4 previously granted them only inside worktree allocation.

### Deferred promotion

When a run leaves the active set, the promoter checks `HasActiveRunForTask`; if no active run remains, it claims the FIFO head (`ClaimDeferredForTask`), creates a **new** `queued` run for the intent (`CreateRunForIntent`), and emits `task_run.created.v1` plus `deferred_intent.promoted.v1`. The old run stays terminal history. `deferred_intents.admitted` marks consumption, and the inbox receipt guarantees the intent's single persisted effect.

### Eligibility guard

`SCHEDULER_JIRA_GUARD` (default `off`) is a config-gated pre-admission check. When `on`, admission calls `IssueFetcher.FetchIssue` and skips the run (leaving it `queued`) if the issue is no longer eligible or a `blocked by` link is unresolved — "can't read Jira ⇒ don't admit". It defaults to `off` because Jira reachability in the MVP network is an open decision (OD-01); the flag makes the guard a deployment choice rather than hidden behavior.

## Flows

```mermaid
flowchart TD
    A[queued run exists] --> B{live slots < 3?}
    B -- no --> C[stay queued, FIFO]
    B -- yes --> D[lock + count under advisory lock]
    D --> E{eligible?}
    E -- no --> C
    E -- yes --> F[AcquireRunLease epoch++]
    F --> G[TransitionRun begin -> preparing]
    G --> H[emit task_run.admitted.v1 + audit]
    H --> I[preparing: worktree allocation in VTX-4]
    I --> J[advance -> coding by orchestrator]
    J --> K{terminal?}
    K -- yes --> L[promote deferred intents FIFO]
    L --> A
```

### State machine interactions

| Hop | Actor | Note |
|---|---|---|
| `queued --begin--> preparing` | `scheduler` | Only inside the admission transaction, after lease grant. |
| `preparing --advance--> coding` | `orchestrator` | Flipped operational by VTX-6/8 readiness, not VTX-5. |
| `* --schedule_retry--> retry_wait` | `policy` | Budgets are VTX-11's decision. |
| `retry_wait --retry_due--> resume` | `scheduler`, `policy` | Scheduler sweeps rows with `retry_due_at <= now` on its tick. |
| `* --block--> blocked` | `operator`, `policy` | Sweeper uses `policy` for lease loss; operators act via the dashboard. |
| `* --cancel/fail--> terminal` | `operator`, `policy` | Terminal states never count toward the cap. |

### Slot accounting

A slot is held from lease grant until the run is terminal **and** the coding agent is confirmed stopped. `blocked` with `error_code='lease_lost'` keeps counting, because the agent may still be running — the conservative reading of FR-SCH-004. The operator's `cancel` or a confirmed agent-exit event from VTX-7 frees it.

Downstream stages (`verifying`, `qa`, `quality_gate`, `pr_draft`) hold a lease for fencing, but this spec **narrows** the prior advise's "only coding occupies a slot" rule for MVP safety: any nonterminal run with a live lease counts, so the cap is a ceiling on *concurrent pipeline executions*. STAKEHOLDER flag S-5.1 records the looser coding-only alternative.

## Operational notes / Failure handling

| Failure | Handling |
|---|---|
| Admission transaction crashes mid-commit | Rollback leaves the run `queued`; the next tick re-admits. Lease/epoch bump is inside the transaction, so replay is idempotent. |
| Scheduler replica crashes | `SKIP LOCKED` releases candidates; heartbeats go stale so `/operator/workers` shows `down`; another replica continues. |
| Agent worker dies mid-coding | Lease lapses → sweeper blocks the run (`policy`, `lease_lost`) and emits `run.lease_lost.v1`; slot stays held until operator cancel or agent-exit confirmation. |
| `retry_due_at` due | Sweeper calls `TransitionRun(retry_due, actor=scheduler)` and resumes into `resume_state`. |
| Deferred promotion crash | Claim and run creation share one transaction; replay re-claims nothing because `disposition` flipped inside it. |
| Poison candidate | Not retried silently: the run stays `queued`, the error is logged with `correlation_id`, and three consecutive failed admissions block the run with `error_code=admission_failed` (bounded per FR-ERR-001). |

## Test matrix

| ID | Scenario | Type |
|---|---|---|
| SCH-01 | 5 queued runs ⇒ exactly 3 admitted, 2 stay queued, `live_slots=3` | pgx integration |
| SCH-02 | Two replicas race 6 runs ⇒ live count never > 3, no duplicate `task_run_events.version` | 2-process integration |
| SCH-03 | `begin` without a lease ⇒ `ErrStaleLease`; with a lease ⇒ `preparing` | unit |
| SCH-04 | Stale worker renew/transition at old epoch ⇒ zero rows / `ErrStaleLease` | integration |
| SCH-05 | Lease lapse ⇒ sweeper blocks, event emitted, slot still counted | integration |
| SCH-06 | Active run + new intent ⇒ deferred; on completion the promoter creates a new queued run FIFO | integration |
| SCH-07 | Kill mid-admission ⇒ run `queued`, no partial lease or events | fault injection |
| SCH-08 | `retry_due_at` past ⇒ resumes the correct `resume_state` | integration |
| SCH-09 | Heartbeat staleness ⇒ `/operator/workers` reports `down` after 3× interval | integration |
| SCH-10 | Jira guard `on` + fetch failure ⇒ not admitted; `off` ⇒ admitted | unit + fake |

## Open items

| ID | Question | Disposition |
|---|---|---|
| S-5.1 | Slot = any live-lease nonterminal run (this spec) vs coding stage only (prior advise)? | **STAKEHOLDER** — conservative recommended for MVP; relaxing later is additive. |
| S-5.2 | `SCHEDULER_JIRA_GUARD` default and whether `blocked by` links block admission? | **STAKEHOLDER** (OD-01 dependent); shipped `off`. |
| S-5.3 | Lease TTL for downstream (non-coding) stages: same 120 s or per-stage? | **DECIDED** — single `LEASE_TTL` and identical renewal cadence; revisit with real timings (NFR-PERF-001 TBD). |
| S-5.4 | Scheduler placement: in-process service in `cmd/worker` vs Temporal workflow? | **DECIDED** — in-process loop in `cmd/worker`, independent lifecycle per FR-EVT-006; Temporal orchestration is a later phase. |
| S-5.5 | Admission priority beyond FIFO (Jira priority)? | **DECIDED** — FIFO for MVP; priority is an additive `ORDER BY` change. |

## Related

- [Home](Home)
- [Architecture](Architecture)
- [Task Registry](Task-Registry)
- [Worktree Lifecycle](Worktree-Lifecycle)
- [Agent Runtime](Agent-Runtime)
- [Retry Orchestration](Retry-Orchestration)
- [Orchestrator Extension](Orchestrator-Extension)
