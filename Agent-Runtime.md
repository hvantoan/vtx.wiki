# Agent Runtime — Real Coding Agent Execution

> **Milestone:** VTX-7 · **Status:** Design spec for implementation; contract delta in `contract-drafts/vtx7-8-agent-ipc.md` · **Source:** [docs/design/vtx-7-agent-runtime.md](https://github.com/hvantoan/vtx/blob/main/docs/design/vtx-7-agent-runtime.md)

## Overview

VTX-7 turns the bootstrap IPC double into a real coding-agent runtime while keeping the existing architecture: a Go **supervisor** (`internal/agent`) spawns one Node.js **host** (`apps/agent-runtime`) per run attempt, speaks JSON-RPC 2.0 over NDJSON stdio, and kills the whole process group on teardown.

What changes:

1. Pi and OMP adapters stop simulating and shell out to the real agent CLI inside the run worktree (Pi primary, OMP secondary).
2. The IPC contract moves to **v1.1**: version negotiation, `host/heartbeat` watchdog, `exit` handshake, `test_double` honesty flag, artifacts, and richer `task/event` kinds.
3. Sessions and streamed events become durable evidence (`agent_sessions`, `agent_events`), so the audit chain `issue → intent → run → session → SHA → PR` holds.
4. `preparing → coding` becomes operational. VTX-7 flips that hop; VTX-8 flips `coding → verifying`.

**Non-goals:** scheduler/admission (VTX-5), worktree lifecycle (VTX-4 — VTX-7 consumes an allocated path and never creates one), retry budget policy (VTX-11 — VTX-7 only classifies failures), and QA/gate (VTX-9/10).

## Scope / Requirements

| SRS ID | Requirement | Design decision |
|---|---|---|
| FR-AGT-001 | Agent gets scope, repo/worktree, test baseline; emits artifacts/SHA/logs | `task/execute` carries `task_id=run_id`, `attempt`, `prompt` (built by VTX-6), `workspace_path`, `test_baseline`. **Commit SHA is captured by the Go supervisor** via `gitops.Git.HeadSHA(worktree)` after `succeeded` — never trusted from agent self-report — and written to `task_runs.commit_sha` in the same `TransitionRun` bookkeeping. |
| FR-AGT-002 | Handshake/version negotiation, cancellation, streaming, process-group cleanup | `initialize` negotiates `protocol_version` and capabilities (`heartbeat_ms`, `max_event_bytes`); mismatch → `-32001` + group kill. Cancellation = `task/cancel` → `AbortController` → SIGTERM → 3 s → SIGKILL, with a terminal `cancelled` result still required. Streaming = `task/event` with per-task `seq`. Cleanup = `Setpgid` + group signals + `cmd.Wait()` + `WaitDelay`, plus the v1.1 ordered drain and watchdog. |
| FR-AGT-003 | Pi/OMP simulation labelled test double; never real-CLI evidence | `isSimulation` is surfaced as `adapters[].test_double` and `TaskExecuteResult.test_double`, persisted on `agent_sessions.is_test_double`. Consumers treat `true` as proof of IPC plumbing only; real-agent acceptance MUST be NOT VERIFIED when only doubles ran. A real adapter that cannot exec the CLI fails preflight (`-32003`) rather than degrading silently. |
| FR-REG-005 | Actor authz, version CAS, lease fencing, atomic audit+outbox | The service never writes `task_runs` directly; every state move goes through `RegistryService.TransitionRun` with `Actor=orchestrator`, current version, and the run lease. Agent-side writes are limited to its own tables. |
| FR-REG-006/007 | State set; unimplemented transitions must not fake success | `preparing → coding` flips operational here; `coding → verifying` stays closed until VTX-8. Failed attempts use `schedule_retry`/`fail`, never a forged `advance`. |
| FR-ERR-001 | Bounded retry, terminal failure, evidence | **Zero in-band retries**: one `task/execute` = one attempt = one host process. Classification maps to `schedule_retry` (policy actor) or `fail`; every attempt leaves an `agent_sessions` row. |
| FR-SCH-002 | Lease fencing: stale worker cannot write state or side effects | Receives `(run_id, lease_epoch)` at attempt start; before applying results (commit SHA, advance) it re-validates lease ownership. On `ErrWorktreeLeaseLost`/`ErrStaleEpoch` the attempt is discarded and the host killed with reason `lease_lost`. |
| FR-SCH-003/004 | Worktree per run, isolation, crash recovery | Validates `workspace_path` via `gitops.CanonicalPath` under `Layout.WorktreeRoot`; refuses escapes (`-32004`, non-retryable). Host crash never deletes the worktree; reconcile stays in VTX-4. |
| NFR-AUD-001 | Linked audit; no tokens or secrets | Sessions link run → attempt → agent/version/`test_double`/outcome; events are keyed `(session_id, seq)`. Env carries secret **names** only; values are never serialized; stderr is logged with redaction. |
| NFR-REL-001 | No lost state; replay safe | Host death is detectable (stdout EOF / heartbeat loss) → session `crashed`, run goes `retry_wait`/`failed` via policy — never silently `completed`. Event appends are idempotent on `(session_id, seq)`. |
| NFR-SEC-001 / NFR-OPS-001 | Least privilege, fail-closed, observable | Child inherits only allowlisted env; supervisor runs the host as the worker user; spawn failures fail closed. slog fields include `run_id`, `session_id`, `agent_type`, `attempt`, `pid`, `pgid`, heartbeat misses, escalation steps; `agent_sessions.status` feeds the dashboard. |

## Design

### Data model (future migration `00007_agent_runtime.sql`)

**`agent_sessions`** — one durable row per spawned host process; `UNIQUE (run_id, attempt)` is the idempotency key for spawn retries.

| Column group | Columns | Notes |
|---|---|---|
| Identity | `session_id` (PK), `run_id` (FK), `attempt` | `attempt` aligns with `task_runs.attempt` |
| Agent | `agent_type` (`pi`/`omp`), `agent_version`, `protocol_version` | Negotiated version, e.g. `1.1` |
| Honesty | `is_test_double` | Evidence consumers reject `true` for real-agent acceptance |
| Lifecycle | `status`, `worktree_path`, `pid`, `exit_reason`, `error_code`, `error_message` | Status: `starting`, `ready`, `running`, `succeeded`, `failed`, `cancelled`, `crashed`, `killed`, `agent_unavailable` |
| Timing | `started_at`, `finished_at`, `created_at`, `updated_at` | |

**`agent_events`** is the append-only `task/event` stream: `event_id` (identity PK), `session_id`, `run_id`, `seq`, `event_type`, `payload` (≤64 KiB), `data` (JSONB structured form), `event_ts`. Event types: `stdout`, `stderr`, `progress`, `status_change`, `tool_call`, `file_diff`, `error`, `log`. `UNIQUE (session_id, seq)` makes appends replay-safe.

Queries (`db/queries/agent.sql`): `InsertAgentSession`, `UpdateAgentSessionStatus`, `GetAgentSession`, `AppendAgentEvent` (`ON CONFLICT (session_id, seq) DO NOTHING`), `ListAgentEvents`, `ListActiveAgentSessions`. The optional `agent_session.finished.v1` outbox event is recommended for dashboard drill-down but not required for correctness.

### Go packages

`supervisor.go` stays the transport owner; `client.go` adds a typed API, `lifecycle.go` owns the heartbeat watchdog and ordered shutdown, `errors.go` classifies outcomes.

| Surface | Contents |
|---|---|
| `Client` | `Initialize`, `ExecuteTask`, `CancelTask` (notification), `Events()` channel, `Shutdown` |
| `HostConfig` | `Command`, `Args`, filtered `Env`, `HeartbeatMiss` (3), `HeartbeatKill` (5), `InitTimeout` (10 s) |
| Sentinels | `ErrVersionMismatch` (-32001), `ErrHostBusy` (-32002), `ErrAgentUnavailable` (-32003), `ErrWorkspaceInvalid` (-32004), `ErrHostDied` |

`Supervisor` gains negotiated-version storage, a `heartbeats` channel, a monotonic `lastHeartbeat` tracked by a watchdog goroutine (cancel at 3 misses, kill at 5), and a `Close` implementing the v1.1 ordered drain while retaining the old escalation ladder as fallback.

### `AgentRunService`

The application layer follows the `worktree_ports.go` discipline: one production implementation per port, fakes in tests, and the store owns transactions.

| Port | Methods / purpose |
|---|---|
| `AgentHostFactory` | `Spawn(ctx, HostConfig) (AgentHost, error)`; `AgentHost` is the typed client |
| `AgentSessionStore` | `BeginSession` (unique `run_id+attempt`), `FinishSession`, `AppendEvents` (batched, idempotent), `ActiveSessions` |
| Reused | `WorktreeGit` (`HeadSHA`), `gitops.CanonicalPath`, `WorktreeStore`, `RegistryService`, `Clock` |

`RunCodingAttempt(ctx, CodingCommand)` is the entry point while `run.state == 'coding'`; it owns exactly one attempt end to end. `CodingCommand` carries `RunID`, `TaskID`, `Attempt`, `LeaseOwner`, `LeaseEpoch`, `Prompt` and `TestBaseline` (opaque from VTX-6), `TimeoutMs`, and `AgentType` (`pi` default; `omp` only when policy/task requests). `CodingOutcome` returns `SessionID`, `Status` (`succeeded`/`failed`/`cancelled`/`infra_error`), `CommitSHA`, `Retryable`, and `ErrorCode`.

**Attempt steps** (each step's writes are durable before the next starts):

1. Resolve the allocated worktree row → `CanonicalPath` check → `BeginSession(status='starting')`.
2. `Spawn` the host (`Setpgid`, env filtered to allowlist) → `initialize` with `protocol_version:"1.1"`, `run_id`, `agent_type`; persist negotiated version, `agent_version`, `is_test_double`; status `ready`.
3. `task/execute` with workspace, prompt, baseline, timeout, attempt; status `running`. Forward `Events()` into a batching writer → `AppendEvents`; drain stderr to slog.
4. Terminal result: if `succeeded`, call `git.HeadSHA(worktree)` and set `CommitSHA`; then `FinishSession(status)`.
5. Apply the outcome through `RegistryService.TransitionRun` **inside the lease**: success → `advance` coding→verifying with `commit_sha` set; failure → `schedule_retry`/`fail`; `cancelled` → the run's operator-driven transition is authoritative, and a cancelled attempt never advances.
6. `Shutdown(ctx)` — always reaped, including panic paths via `defer`. If the host dies, the session is `killed`; the run decision is left to the reconciler/policy, never a phantom advance.

`AgentEventWriter` uses a bounded channel, flushes every 100 events or 500 ms, and on overflow drops with a `log` event marker. It never blocks the host — the supervisor must always keep reading.

### TypeScript side (`apps/agent-runtime`)

- `adapters/pi.ts`: real `PiCliAdapter` spawns the CLI in `workspace_path` with env picked from the allowlist and `detached:false`, so children stay in the host's process group and group kill reaches them. Pipes stdout/stderr into `onEvent`; exit 0 → `succeeded`, otherwise `failed`; signal → SIGTERM → 3 s → SIGKILL. `isSimulation=false`.
- `adapters/omp.ts`: same shape with OMP flags; used only when `agent_type=omp`.
- Existing doubles remain for tests, renamed so double status is unmistakable (`test_double: true`).
- `host.ts`: emits `host/heartbeat` while a task is active, implements the `exit` notification, honors the negotiated version (v1.0 supervisor → no heartbeat), populates `adapters[].test_double` and `result.test_double`, and routes `console.*` into `task/event{event_type:"log"}`.

## Flows

```mermaid
sequenceDiagram
    participant O as Orchestrator
    participant S as AgentRunService
    participant G as Go supervisor
    participant H as Node host
    participant A as Pi/OMP CLI
    participant DB as PostgreSQL
    O->>S: RunCodingAttempt(CodingCommand)
    S->>DB: BeginSession(starting)
    S->>G: Spawn(Setpgid, env allowlist)
    G->>H: node dist/host.js
    S->>G: initialize(protocol 1.1)
    G->>H: JSON-RPC initialize
    H-->>G: InitializeResult(version, test_double)
    S->>DB: persist negotiated version, ready
    S->>G: task/execute
    H->>A: spawn CLI in worktree
    A-->>H: stdout / stderr
    H-->>G: task/event(seq)
    G-->>S: Events()
    S->>DB: AppendEvents (100 events / 500 ms batches)
    A-->>H: exit
    H-->>G: terminal result
    S->>G: git HeadSHA (never agent self-report)
    S->>DB: FinishSession + TransitionRun(advance, commit_sha)
    S->>G: Shutdown -> exit -> escalate
```

### State machine interactions

| Interaction | Action / actor | Effect |
|---|---|---|
| Admission complete, worktree allocated | `advance` preparing→coding, `orchestrator` | Becomes operational here; preconditions are `worktrees.status='allocated'` and a session `starting` row. |
| `succeeded` + `HeadSHA` captured | `advance` coding→verifying, `orchestrator`, CAS on version + lease epoch; `task_runs.commit_sha` set | Hand-off to VTX-8; the hop stays `operational:false` until VTX-8 lands. |
| Retryable `failed` / `ErrHostDied` / timeout | `schedule_retry`, `policy` | `resume_state=coding`, `retry_due_at` per VTX-11; the next attempt spawns a new host and session (`attempt+1`). |
| Non-retryable failure (`-32001`, `-32003`, `-32004`) or budget exhausted | `fail`, `policy` | Terminal `failed`; the session row keeps the error code. |
| Operator `block`/`cancel` | `block`/`cancel` (authorized actors) | Supervisor sends `task/cancel` with `operator_block`/`operator_cancel`, then drains the host. |
| Worker death mid-attempt | reconciler path | Lease expiry marks the session `crashed` (stale `running` + dead pid) and drives `schedule_retry`; the worktree is untouched. |

## Operational notes / Failure handling

The escalation ladder is fixed: `task/cancel` → `shutdown`/`exit` → group SIGTERM (3 s) → group SIGKILL → `cmd.Wait()` (`WaitDelay` 10 s). Heartbeat defaults are `heartbeat_ms=5000`, cancel at 3 misses, kill at 5.

| Outcome | Detection | Session status | Run action | Retryable |
|---|---|---|---|---|
| `succeeded` | terminal result | `succeeded` | `advance` → verifying (+`commit_sha`) | n/a |
| `failed` | terminal result | `failed` | `schedule_retry` (budget VTX-11) | yes, resume `coding` |
| `cancelled` | terminal result after `task/cancel` | `cancelled` | Follow the transition already requested | per operator |
| Execute timeout | host timer → abort | `cancelled` (reason `timeout`) | `schedule_retry` | yes, bounded |
| stdout EOF / pid dead | read loop ends | `crashed` | `schedule_retry` | yes |
| 3 heartbeat misses | watchdog | `running` → `task/cancel(heartbeat_timeout)` | Wait for terminal, else escalate | — |
| 5 heartbeat misses | watchdog | `killed` (SIGKILL group) | `schedule_retry` | yes |
| `-32001` version | `initialize` error | `failed` / `agent_unavailable` | `fail` | no — config fix |
| `-32003` CLI missing | preflight probe | `agent_unavailable` | `fail` (or block pending ops fix) | no |
| `-32004` bad worktree | pre-spawn validation | `failed` | `fail` | no — supervisor bug |
| Lease lost at apply | `TransitionRun` reject | `killed` (`lease_lost`) | None — new owner decides | n/a |
| Spawn failure | `Spawn` error | `failed` | `schedule_retry` (infra) | yes |

The host never retries `task/execute` internally. Retrying always means a fresh session and attempt row, preserving evidence for every attempt — including crashed or killed ones.

## Test matrix

| ID | Test | Evidence for |
|---|---|---|
| AGT-01 / AGT-02 | Golden NDJSON transcript (init→execute→events→terminal→shutdown/exit) parses identically in Go and TS; corrupt lines are skipped and later messages processed | contract v1.1, resync |
| AGT-03 / AGT-04 | Major version mismatch → `-32001` → pgid killed, session `failed`; v1.1 supervisor ↔ v1.0 host proceeds without heartbeat | negotiation, backward compatibility |
| AGT-05 / AGT-06 | `task/cancel` mid-execute → terminal `cancelled`; group dead, zero zombies; CLI grandchildren reaped | cancellation, cleanup |
| AGT-07 | Heartbeat stall → cancel at 3 misses, kill at 5; session `killed` | watchdog |
| AGT-08 | `test_double` propagates to the session; evidence query distinguishes fake from real | FR-AGT-003 |
| AGT-09 | Second `task/execute` same `task_id` → `-32600`; concurrent different task → `-32002` | single-task discipline |
| AGT-10 | Host killed mid-execute → session `crashed`, run → `retry_wait` via policy; replay-safe | NFR-REL-001 |
| AGT-11 | Stale lease epoch at apply → no state write, host killed `lease_lost` | FR-SCH-002 |
| AGT-12 / AGT-13 | Workspace traversal/symlink → `-32004`; env allowlist enforced; no secret string in events | NFR-SEC-001 |
| AGT-14 | Real Pi CLI smoke (flagged): executes, commits, `HeadSHA` persisted, `test_double=false` | real-agent integration |
| AGT-15 | `(session_id, seq)` conflict deduped; restart-safe append | idempotent evidence |
| AGT-16 | `preparing→coding` operational; `coding→verifying` still `ErrStageNotOperational` | FR-REG-007 |
| AGT-17 | Event flood keeps the host unblocked; writer drops logged, cap enforced | backpressure |

## Open items

| ID | Decision | Status |
|---|---|---|
| D7-1 / D7-2 | Keep NDJSON-over-stdio; one host process per attempt, no multiplexing or pooling | **DECIDED** — resync property plus trivial `seq`, cancellation, and pgid cleanup; respawn cost is irrelevant at ≤3 runs. |
| D7-3 / D7-4 | Supervisor captures the SHA; no Pi→OMP fallback inside a run (`agent_type` fixed per attempt) | **DECIDED** — self-reported SHAs are unverifiable; mixed agents blur evidence and fallback belongs to VTX-11. |
| D7-5 / D7-6 | Heartbeat defaults (5000 ms, 3/5 misses); ordered `shutdown`→`exit`→SIGTERM→SIGKILL drain | **DECIDED** — configurable via `HostConfig`; old direct-kill path remains fallback. |
| D7-7 / D7-10 | `env_allowlist` names-only; emit `agent_session.finished.v1` | **DECIDED** — prevents secret leakage; the dashboard already consumes outbox events. |
| D7-8 | Pi CLI headless flags and exact binary name | **STAKEHOLDER** — depends on Pi packaging (SRS OD-07); verify on a real install. Owner: platform admin. |
| D7-9 | Node.js version pin for `apps/agent-runtime` | **STAKEHOLDER** — ops decision; affects `host.node_version` in initialize. Owner: platform admin. |
| D7-11 | `agent_events` retention/volume cap beyond 64 KiB/event | **STAKEHOLDER** — ties to OD-06; recommend time-based retention, size TBD. |
| D7-12 | Prompt/scope format consumed from VTX-6 | **STAKEHOLDER** — owned jointly with lane A; passed opaquely as `prompt` + `test_baseline`. |

## Related

- [Home](Home)
- [Architecture](Architecture)
- [Scheduler](Scheduler)
- [Requirement Baseline](Requirement-Baseline)
- [Execution Adapters](Execution-Adapters)
- [Independent QA](Independent-QA)
- [Orchestrator Extension](Orchestrator-Extension)
