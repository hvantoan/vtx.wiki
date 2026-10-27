# Task Registry & State Machine

> **Area:** Operations · **Source:** [docs/runbooks/task-registry.md](https://github.com/hvantoan/vtx/blob/main/docs/runbooks/task-registry.md)

## Overview

The registry (VTX-3) is the system of record for tasks, runs, and their audit trail. It has two halves:

- **Intake dispatcher** — `registry-worker` runs `worker registry`. It claims
  `execution_intent.created.v1` events from the transactional outbox and, in one
  database transaction, creates the task, the run, the audit event, and any
  outgoing outbox rows. It opens PostgreSQL only and **never dials Temporal**,
  so a Temporal outage cannot stop registry intake (D8 / TR-08).
- **HTTP read/transition API** — internal callers read state and perform the only
  mutation path, a guarded state transition.

Delivery is outbox-based: VTX-2 commits an intent plus an outbox row atomically,
the dispatcher claims it, and `task_run.*` events wait for VTX-5.

## Prerequisites / Configuration

| Item | Requirement |
|---|---|
| PostgreSQL | Registry schema applied (tasks, runs, events, inbox, outbox, deferred intents) |
| `DATABASE_URL` | Reachable DSN; the worker exits if `Ping` fails at startup |
| `REGISTRY_CONSUMER_NAME` | Outbox consumer identity; default `registry-intake`, shared by all replicas |
| Actor tokens | `REGISTRY_ACTOR_SCHEDULER_TOKEN`, `REGISTRY_ACTOR_ORCHESTRATOR_TOKEN`, `REGISTRY_ACTOR_OPERATOR_TOKEN`, `REGISTRY_ACTOR_POLICY_TOKEN`; all four required by `cmd/api` (`ValidateRegistry` fails closed) |

The actor tokens must differ from each other and from `API_AUTH_TOKEN` and
`GATEWAY_INTERNAL_AUTH_TOKEN`. The operator token is the human principal
(`human`); the others are `system`, and the token — never the body — sets it.
There is no backfill switch or checkpoint file.

## Procedure

### 1. Start the dispatcher

```bash
docker compose up -d registry-worker
```

Enabling the worker *is* the backfill: every intent committed while it was down
is picked up on start. N replicas are safe — claims use `FOR UPDATE SKIP LOCKED`
and `claimed_until` leases expire after 30s, so a `SIGKILL`ed replica's
in-flight events are reclaimed by a sibling.

### 2. Understand the state machine

The run path is `queued → preparing → coding → verifying → qa → quality_gate →
pr_draft → completed`. Side paths: `blocked`, `retry_wait`, `failed`,
`cancelled`. Terminal states are `completed`, `failed`, `cancelled`; `blocked`
and `retry_wait` are non-terminal by contract.

**Phase-1 operational subset.** Only `block`, `resume`, `schedule_retry`,
`retry_due`, `cancel`, `fail`, and `begin` from `queued` have a runtime path.
Pipeline hops (`advance`, and `complete` from `quality_gate`/`pr_draft`) exist
in the contract but return **409 `stage_not_operational`** because their
downstream systems (VTX-4 coding, VTX-5 orchestration, VTX-7 gates, VTX-13 PR)
do not exist yet. The registry refuses rather than forging evidence, so
`commit_sha` stays NULL in Phase 1 by design.

### 3. Operate the outbox

- One consumer identity, `registry-intake`, is shared by all replicas.
- Delivery is at-least-once with exactly-once *persisted effect*: the effect
  (`ConsumeIntent`) commits in its own transaction, then `published_at` is
  stamped. A crash between the two replays the event, and the
  `inbox_consumptions` receipt makes the replay a no-op.
- A routing guard means only `execution_intent.created.v1` is claimed, so
  registry-emitted `task_run.*` events can never feed back into intake. Those
  rows stay `published_at IS NULL` until VTX-5 exists — the intended signal,
  **not** a stuck queue.

### 4. Inspect with the operational queries

Active runs by state (also the Phase-1 "runs in flight" metric):

```sql
SELECT state, count(*) AS run_count FROM task_runs
WHERE state NOT IN ('completed', 'failed', 'cancelled')
GROUP BY state ORDER BY state;
```

Outbox lag for the registry consumer (pending count + age of the oldest):

```sql
SELECT count(*), min(created_at) FROM outbox_events
WHERE published_at IS NULL AND dead_lettered_at IS NULL
  AND event_type = 'execution_intent.created.v1';
```

> Every "is there work left?" query **must** include
> `AND dead_lettered_at IS NULL`, or dead-lettered rows look like a permanent
> backlog.

Dead-letter queue inspection:

```sql
SELECT outbox_id, event_type, attempt, dead_letter_reason, created_at
FROM outbox_events WHERE dead_lettered_at IS NOT NULL
ORDER BY dead_lettered_at DESC;
```

Deferred intents (FIFO queue awaiting a free task; VTX-5 drains it) live in
`deferred_intents` with `disposition = 'pending_deferred'`, ordered by
`received_at, intent_id`.

### 5. Redrive a dead-lettered event

Poison events (malformed payload, unknown required field, missing
`execution_intents` row) are dead-lettered with a reason instead of retried
forever. Transient failures retry with bounded exponential backoff plus jitter
up to `MaxAttempts`, then dead-letter.

1. Read `dead_letter_reason` and fix the cause (repair the payload, insert the
   missing intent).
2. Reset the row:

   ```sql
   UPDATE outbox_events
   SET dead_lettered_at = NULL, dead_letter_reason = NULL,
       attempt = 0, next_attempt_at = NULL
   WHERE outbox_id = '<outbox_id>';
   ```

3. Watch the lag query. If the event is still poison it dead-letters again —
   that is the loop guard, not a failure.

### 6. Use the HTTP API

Base path `/api/v1/registry`:

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/v1/registry/tasks/{site_id}/{issue_id}` | Task by Jira identity |
| GET | `/api/v1/registry/runs/{run_id}` | One run |
| GET | `/api/v1/registry/runs/{run_id}/events` | Audit trail (cursor `after_version`) |
| POST | `/api/v1/registry/runs/{run_id}/transitions` | The only mutation path |

Errors: `404 not_found`; `409 stale_version | stale_lease | already_terminal | invalid_transition | conflict_active_run | stage_not_operational`;
`403 forbidden` when the token's actor may not perform the action or the body
claimed another actor. Nothing is written when a conflict is returned.

**No public ingress.** The production gateway proxies only the Jira webhook path
and the prod overlay publishes no backend port; Phase-1 callers are internal
processes on the compose/k8s network (later, the VTX-5 scheduler).

## Verification

```bash
# Unit + integration (needs a throwaway database)
TEST_DATABASE_URL=... make test-integration

# E2E: 2 replicas, SIGKILL replay, DLQ + redrive, routing guard, backfill, metric queries
./infra/scripts/test-registry-outbox.sh | tee registry-evidence.log
```

## Troubleshooting / Failure modes

| Symptom | Meaning | Action |
|---|---|---|
| Dispatcher restarts repeatedly | DB unreachable or bad DSN | Check `DATABASE_URL`; the process exits on `Ping` failure |
| Events pending, nothing published | All replicas down | `docker compose up -d registry-worker` |
| One event stuck at high `attempt` | Transient failure repeating | Inspect `dead_letter_reason`, then redrive per step 5 |
| `task_run.*` pending forever | Expected in Phase 1 | No action until VTX-5 exists |
| Temporal down, registry still consuming | Expected (D8) | No action |
| Transition returns `409 stale_lease` | No live `lease_epoch`/`lease_owner` | Phase-1 limit: no lease-granting API until VTX-5 |

Known Phase-1 limits: no lease-granting API (proven by SQL-level integration tests), no downstream consumer for `task_run.*`, no Prometheus
exporter (metrics are the two SQL queries above), and stages past `queued` are
contract-only.

## Related

- [Home](Home)
- [Architecture](Architecture)
- [Jira-Webhook-Intake](Jira-Webhook-Intake)
- [Scheduler](Scheduler)
- [Worktree-Lifecycle](Worktree-Lifecycle)
- [Retry-Orchestration](Retry-Orchestration)
