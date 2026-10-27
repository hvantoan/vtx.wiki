# Bounded Retry & Error Orchestration (VTX-11)

> **Milestone:** VTX-11 · **Status:** Draft for implementation (design lane C) · **Source:** [docs/design/vtx-11-retry-orchestration.md](https://github.com/hvantoan/vtx/blob/main/docs/design/vtx-11-retry-orchestration.md)

## Overview

FR-ERR-001 demands that failures retry inside a bounded policy, never loop forever, and terminate with evidence. The VTX-3 state machine already supplies the *mechanics* (`schedule_retry`, `retry_due`, `fail`, `cancel`, `block`, `resume`). VTX-11 adds the **policy layer** that decides *whether* and *when* those verbs fire: classification, budget, scheduling, crash recovery, and the operator parking brake.

Nothing in this milestone adds a verb or a state — it is orchestration *around* the existing machine, which keeps the state-contract table intact. All decisions are executed through `RegistryService` as the `policy` actor, so CAS, lease fencing, and audit still apply.

## Scope / Requirements

| Concern | Design response |
|---|---|
| Classification | Every observed failure maps to a `FailureClass` by a **pure function** of error + run context — never an LLM call |
| Budget | Versioned `vtx-retry-policy/v1` caps attempts per run; exhaustion or non-retryable class yields `fail` → terminal `failed` with the full `task_run_events` chain as evidence |
| Scheduling | `retry_due_at = now + backoff(attempt)` — exponential with jitter, replacing VTX-3's placeholder fixed delay |
| Recovery | A sweeper reconciles nonterminal runs with expired leases (worker crash, E2E-03) into `retry_wait` or `blocked`, always with an audit row |
| Blocked/resume | `blocked` is the human-attention state; only `operator` may `resume`, and it targets the stored `resume_state` |

| SRS ID | Requirement | Design response |
|---|---|---|
| FR-ERR-001 | Bounded retry, terminal failure + evidence | `RetryPolicy` caps attempts (default `max_attempts=3`); exhaustion/non-retryable ⇒ `fail` with `error_code` + metadata `retry_policy_version`, `failure_class`, `attempts_used` |
| FR-REG-006 | `blocked`/`retry_wait` resumable; failed/cancelled/completed terminal | Resume paths unchanged; policy only *chooses* among existing verbs |
| FR-EVT-002 | Bounded claim, backoff, dead letter, audited redrive | Adds a redrive endpoint; redrive clears `dead_lettered_at` and writes a `delivery_redrives` row |
| FR-EVT-003 | ACK after consumer commit; crash ⇒ replay without dup effect | Unchanged; redelivery triggers retry logic, `inbox_consumptions` absorbs duplicates |
| FR-SCH-002/004 | Stale worker fenced; crash recovery with clear ownership | Sweeper only schedules transitions; `domain.Evaluate` still enforces lease/epoch fencing |
| FR-UI-003 | Operator mutations need authenticated principal + audit | Redrive/resume require `operator`; transition path audits actor/reason/correlation |
| NFR-REL-001 | Safe replay | All retry decisions go through `TransitionRun` (one tx); sweeper is idempotent by predicate + CAS |
| NFR-CON-001 | Concurrent writers ⇒ one commit | Sweeper and orchestrator race resolved by `stale_version` |
| NFR-AUD-001 | Traceability, no secrets | `failure_class`, `retry_policy_version`, `attempt`, `backoff_ms`, `next_due_at` in event metadata; `error_message` sanitized |
| NFR-OPS-001 | Observable retries/DLQ | `retry_wait` queryable by `retry_due_at`; DLQ depth via `OutboxLag`; `delivery_redrives` exposes redrive history |
| UC-06 | Retry/cancel/crash-recovery journey | Every branch mapped to actor + verb + policy path |

## Design

### Data model (migration `00013_ops.sql`)

```sql
ALTER TABLE task_runs ADD COLUMN IF NOT EXISTS failure_class TEXT;
ALTER TABLE task_runs ADD COLUMN IF NOT EXISTS retry_policy_version TEXT;

CREATE TABLE IF NOT EXISTS delivery_redrives (
    redrive_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    outbox_event_id UUID NOT NULL,      -- no FK: retention must not cascade
    consumer_name VARCHAR(64) NOT NULL,
    actor VARCHAR(64) NOT NULL, actor_type TEXT NOT NULL DEFAULT 'human',
    reason TEXT NOT NULL, correlation_id VARCHAR(128),
    redriven_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_task_runs_recovery ON task_runs (lease_expires_at)
    WHERE state NOT IN ('completed', 'failed', 'cancelled');
```

The `failure_class` / `retry_policy_version` columns exist so ops queries ("all runs failed with `lease_lost`") are cheap; the same values also ride audit metadata. `task_run_events` is unchanged — convention keys are `failure_class`, `retry_policy_version`, `backoff_ms`, `attempts_used`, `attempts_max`, `resume_state`.

`delivery_redrives` is the delivery-side bookkeeping; the dashboard's `operator_audit_log` (same migration) is the operator-side audit of the same action. A redrive transaction writes **both** rows and emits `outbox.delivery_redriven.v1`.

### Failure taxonomy

| Class | Meaning | Disposition |
|---|---|---|
| `agent_crashed` | process died / timeout | retry |
| `lease_lost` | stale fence detected | retry |
| `worktree_lost` | fs corruption | retry after realloc |
| `infra_transient` | DB/network blip | retry |
| `evidence_pending` | gate evidence not yet arrived | retry (shares the global budget) |
| `verification_failed` | tests red | fail |
| `qa_verdict_fail` | QA says bad | fail |
| `gate_fail` | mandatory gate condition unmet | fail |
| `non_retryable` | policy violation, poison payload | block |
| `operator_blocked` | parked for a human, not a failure | block |

### Policy and ports (`internal/retry`)

`RetryPolicy` (loaded from config, snapshotted onto the run at the first `schedule_retry` for audit stability): `Version='v1'`, `MaxAttempts=3`, `BaseDelay=30s`, `MaxDelay=10m`, `BackoffFactor=2.0`, `JitterFrac=0.2`, plus a `ClassAction map[FailureClass]Disposition` where `Disposition ∈ {retry, fail, block}`.

- `RetryService.Decide(run, cause, cls)` — pure decision returning `{action, retry_due_at, failure_class, policy_version, reason}`; the caller executes it through `RegistryService`.
- `RetryService.DueForRetry(limit)` — `retry_wait` runs with `retry_due_at <= now`.
- `RetryService.ExpiredLeaseRuns(limit)` — nonterminal runs with `lease_expires_at < now`.
- `Classifier.Classify(err, run) FailureClass` — pure mapping.
- `RetryStore`: `ListRetryWaitDue`, `ListExpiredLease`, `RedriveDelivery` (single tx: clear DLQ fields + insert `delivery_redrives`).

The decision is translated into a `TransitionCommand` with actor `policy` and `expected_version` from the locked run.

### Backoff

```
delay(n) = min(MaxDelay, BaseDelay * BackoffFactor^(n-1)) * (1 ± JitterFrac)
attempt:  incremented by the existing schedule_retry plan
budget:   allow schedule_retry while run.attempt < MaxAttempts
```

With `MaxAttempts=3`, a failure on attempt 3 is terminal. On `fail`, `error_code` is `retry_budget_exhausted` or the class name; the `task_run_events` chain **is** the evidence trail — no parallel log is added. Jitter is non-deterministic input to scheduling only: the delay is computed and persisted, then read back, so Temporal determinism is unaffected.

### Transport

| Method | Path | Principal | Purpose |
|---|---|---|---|
| POST | `/api/v1/operator/outbox/dlq/{outbox_id}/redrive` | `operator` | Audited DLQ redrive → `delivery_redrives` |
| GET | `/internal/v1/runs?state=retry_wait,blocked` | `operator` | Triage list for the dashboard |
| POST | `/internal/v1/runs/{id}/block` · `/resume` · `/cancel` | `operator` | Existing transition verbs — listed for completeness, no new endpoint |

## Flows

```mermaid
stateDiagram-v2
    [*] --> Stage
    Stage --> retry_wait: schedule_retry (policy)<br/>resume_state=Stage, attempt+1
    retry_wait --> Stage: retry_due (scheduler/policy) when due
    Stage --> failed: fail (budget exhausted or functional)
    Stage --> blocked: block (non_retryable / poison)
    blocked --> Stage: resume (operator only)
    Stage --> cancelled: cancel (operator, terminal)
    expired_lease --> retry_wait: sweeper (lease_lost)
    expired_lease --> blocked: sweeper (per class)
```

| Trigger | Path | Actor | Notes |
|---|---|---|---|
| Stage fails, retryable, budget left | `X --schedule_retry--> retry_wait` | `policy` | `resume_state=X`, `attempt+1`, backoff |
| `retry_due_at` reached | `retry_wait --retry_due--> X` | `scheduler`/`policy` | VTX-5 sweeper or in-process driver |
| Budget exhausted | `X --fail--> failed` | `policy` | `error_code=retry_budget_exhausted` |
| Functional fail | `X --fail--> failed` | `policy` | Verdict/decision rows already persisted |
| Non-retryable / poison | `X --block--> blocked` | `policy` | Operator triage |
| Worker crash (expired lease) | sweeper → `schedule_retry` (`lease_lost`) or `block` | `policy` | Stale worker cannot write (FR-SCH-002) |
| Operator cancel | `X --cancel--> cancelled` | `operator` | Terminal; never revives |

`resume_state` integrity (parked state required and validated) stays with `domain.Evaluate`. A `retry_wait` run re-enters its parked stage, so e.g. a `qa` re-entry needs a fresh verdict for the current attempt (VTX-9 keying).

## Operational notes / Failure handling

- **Idempotent sweeper.** Both sweeps select by predicate and act via `TransitionRun` with `expected_version`. Two replicas racing ⇒ one wins CAS, the other gets `stale_version` and skips.
- **Crash mid-decision.** `Decide` is pure and executed in the single transition tx; a crash before the tx leaves the run unchanged and the next sweep retries. No "half-parked" state exists.
- **DLQ semantics.** The dispatcher dead-letters after `MaxAttempts`. Redrive clears `dead_lettered_at`/`dead_letter_reason` and inserts `delivery_redrives` in one tx; redrive does **not** delete DLQ history — `attempt` and prior `dead_letter_*` stay visible via redrive rows. A second redrive is a no-op.
- **No silent loss.** Every outcome is either an audited transition or a logged-and-metered skip (`metric=retry_sweep_skip`, reason). Terminal runs are excluded by the partial index predicate and `IsTerminal()`.
- **Redrive authorization.** Operator principal required; actor/reason/correlation are audited in both `delivery_redrives` and `operator_audit_log`.

Test matrix (abridged): RT-01 classifier mapping, RT-02 backoff bounds and ±20% jitter, RT-03 retry vs fail at budget boundary, RT-04 poison → block, RT-05 `retry_due` before due ⇒ `invalid_transition`, RT-06 sweeper ignores terminal runs, RT-07 two replicas ⇒ one commit, RT-08 exhaustion audit chain, RT-09 redrive idempotence, RT-10 policy actor cannot `resume`, RT-11 staging worker-kill recovery, RT-12 QA-fail terminates with no Draft PR.

## Open items

| ID | Decision | Status |
|---|---|---|
| D-11.1 | Defaults `MaxAttempts=3`, `BaseDelay=30s`, `MaxDelay=10m`, factor 2, jitter ±20%, policy id `vtx-retry-policy/v1` stamped on run + audit | DECIDED (recommended) |
| D-11.2 | **Backward retry** (e.g. QA-fail → re-run `coding`) needs a `RetryTarget` field on `schedule_retry` — a VTX-3 domain amendment | **STAKEHOLDER** — MVP alternative: functional failures terminate and re-entry happens via a new Jira intent (fresh run, FR-REG-004); keeps the state machine a DAG |
| D-11.3 | Recovery sweeper is an in-process loop with `SKIP LOCKED`-style claim, not a Temporal activity | DECIDED (recommended) |
| D-11.4 | `non_retryable`/poison ⇒ `block` rather than immediate `fail` | DECIDED (recommended) — preserves evidence for investigation |
| D-11.5 | `evidence_pending` retries share the run's global `MaxAttempts` (no separate sub-budget) | DECIDED — simpler audit; a dedicated cap can be a policy-map entry later |
| D-11.6 | Who may `retry_due`: `scheduler` and `policy`; sweeper location is a deployment detail | DECIDED — contract unchanged |
| D-11.7 | `cancel` is operator/policy-only and terminal; no revive path | DECIDED — restated so no lane adds one |

## Related

- [Home](Home)
- [Quality-Gate](Quality-Gate) — source of `evidence_pending` / `gate_fail` classes
- [Draft-PR](Draft-PR) — consumes the same retry budget semantics for GitHub faults
- [Scheduler](Scheduler) — sweeper and `retry_due` driver
- [Task-Registry](Task-Registry) — transition verbs, CAS, lease fencing
- [Dashboard](Dashboard) — triage list, DLQ redrive UI
- [Orchestrator-Extension](Orchestrator-Extension)
