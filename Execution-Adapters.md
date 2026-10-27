# Execution Adapters — Verification Evidence at an Exact SHA

> **Milestone:** VTX-8 · **Status:** Design spec for implementation; related contract delta in `contract-drafts/vtx7-8-agent-ipc.md` · **Source:** [docs/design/vtx-8-execution-adapters.md](https://github.com/hvantoan/vtx/blob/main/docs/design/vtx-8-execution-adapters.md)

## Overview

VTX-8 supplies the **verification stage** of the run pipeline. After the coding agent commits inside the run worktree (VTX-7), execution/build adapters run the repository's own verification commands — for this monorepo the `make` contract `test-boundaries → vet → typecheck → test → build` — **inside the run worktree**, and persist every result as durable evidence keyed to the exact commit SHA evaluated.

Core properties:

1. **Exact-SHA evidence.** Every row records the `HEAD` SHA at suite start. If the SHA drifts later (agent amends, human push), existing rows go stale and never satisfy the gate.
2. **Deterministic command set.** Suites are a fixed allowlist of make targets run via `make -C <worktree>`, never shell-interpolated agent or operator input.
3. **Append-only, idempotent.** One row per `(run_id, attempt, suite)`; a retried verification is a new attempt, and evidence is never deleted or rewritten.
4. **Failure classification.** A failing test suite is different from a crashed runner: `failed` sends the run back to `coding`; `error`/`timeout` may re-run `verifying` — the distinction drives `resume_state`.

## Non-goals

The quality-gate decision itself (VTX-10 consumes `verification_runs`), retry budget (VTX-11), the QA agent (VTX-9), and artifact/log object storage beyond a filesystem sink (OD-06).

## Scope / Requirements

| SRS ID | Requirement | Design decision |
|---|---|---|
| FR-AGT-001 | Coding-agent output is verified (artifacts/SHA/logs) | `VerificationService` resolves the allocated worktree and `task_runs.commit_sha`, asserts `git rev-parse HEAD == commit_sha` before running, and executes the fixed make suite. Every suite writes a row with command, exit code, duration, and log reference+digest. |
| FR-QA-002 | Gate on objective evidence, not LLM opinion | This epic produces the objective substrate: deterministic exit codes and logs per suite at a pinned SHA. VTX-10 reads those rows; no LLM text enters the gate input generated here. |
| FR-QA-003 | SHA change after QA/verification invalidates old evidence | `commit_sha` is immutable per row. `IsEvidenceCurrent(run_id, head_sha)` answers "does a full passing suite set exist at this SHA". Drift detected pre-run is refused and marked; drift found later simply fails the lookup. `status='superseded'` marking rows show *why* evidence stopped counting. |
| FR-ERR-001 | Bounded retry, terminal failure, evidence | Per-suite and whole-stage timeouts bound execution; classification maps to `schedule_retry`/`fail`; the retry budget is VTX-11's. Each retry is an `attempt+1` row set. |
| FR-REG-006/007 | States; no fake downstream success | `coding → verifying` flips operational with this epic; `verifying → qa` stays `operational:false` until VTX-9. The service calls `TransitionRun` (actor `orchestrator`, CAS + lease fence) and never writes `task_runs` directly. |
| FR-REG-005 | CAS + lease fencing on transitions | Verification runs only while holding the run lease; a lost-lease rejection aborts remaining suites and kills in-flight processes. A fenced-out worker leaves `error`/`aborted` rows, never `passed`. |
| NFR-MAINT-001 | Path-aware CI / conformance at exact SHA | Executes the repository's own `Makefile` targets, identical to the CI contract in `AGENTS.md`; rows pin the SHA. |
| NFR-AUD-001 | Linked audit chain | Rows join `run_id → attempt → commit_sha → suite → log`; `log_digest` (SHA-256) makes tampering detectable; env is a fixed minimal allowlist and commands are constants. |
| NFR-REL-001 | No lost state on crash; replay safe | Crash mid-suite leaves the row `running` (never `passed`); the reconciler marks `error`/`crash` and the stage re-runs as a new attempt. `UNIQUE(run_id, attempt, suite)` makes suite retry idempotent. |
| NFR-SEC-001 | Least privilege, no injection | Commands are a compile-time allowlist of make targets; no user/agent string reaches `exec`; process runs as the worker user with an env allowlist; worktree path is canonicalized. |
| FR-SCH-002/003 | Lease + worktree isolation | Runs only inside the run's allocated worktree, resolved from `worktrees` and canonicalized — two runs can never share a verification cwd. |

## Design

### Data model (`00008_verification.sql`)

`verification_runs` is append-only: retries insert a new attempt, and only `running` rows may transition to a terminal status.

| Column | Notes |
|---|---|
| `kind` | `baseline` or `verification`; default `verification` |
| `verification_id` | UUID primary key |
| `run_id` | FK to `task_runs`, cascade delete |
| `attempt` | Verification attempt (≥1), independent of the agent attempt |
| `suite` | e.g. `make-test-boundaries`, `make-vet` |
| `command` | Exact rendered argv, e.g. `make -C <path> test` |
| `subject_commit_sha` | `HEAD` at suite start — the FR-QA-003 anchor |
| `status` | `running`, `passed`, `failed`, `error`, `timeout`, `skipped`, `superseded` |
| `exit_code`, `duration_ms` | Execution result |
| `log_ref`, `log_tail`, `log_digest` | Artifact URI (or `inline`), bounded tail ≤64 KiB, SHA-256 of the full log |
| `error_detail` | Spawn/classification detail, never raw env |
| `started_at`, `finished_at`, `created_at` | Timestamps; unique `(run_id, attempt, suite)` |

Indexes: `(run_id, subject_commit_sha, suite)` for the gate lookup, and a partial index on `status='running'` for the reconcile sweep.

Post-suite, the service also inserts an `evidence_artifacts(kind='test_results', producer='verifier')` row in the same transaction, with `metadata.status='all_green'` only on a full pass. That row is what VTX-10 gate condition C3 and the `verifying → qa` guard read. Whoever updates `task_runs.commit_sha` (the VTX-7 agent-result path) emits `run.evidence_invalidated.v1` in the same transaction when a newer SHA supersedes evidence bound to an older one — that event now has an owner.

**Status vocabulary:** `passed` = exit 0; `failed` = nonzero exit (verdict on code); `error` = runner/infra failure (spawn, IO, lost lease); `timeout` = killed by deadline; `skipped` = short-circuited by an earlier mandatory failure; `superseded` = SHA-drift marking.

Queries (`db/queries/verification.sql`): `InsertVerificationRun`, `FinishVerificationRun` (guarded `WHERE status='running'`), `ListVerificationRuns`, `GetSuiteSetAtSHA`, `MarkSuperseded` (the only mutation of terminal rows), `ListStaleRunning`.

### `internal/execcmd` — process boundary

Every verification subprocess goes through this package, with an injectable `Runner` mirroring `gitops.Git.Runner`.

| Type | Shape / behavior |
|---|---|
| `CmdSpec` | `Name`, `Argv` (fully resolved, canonical dir), `Dir`, `Env` (minimal allowlist: `PATH`, `HOME`, `GOPATH`/`GOCACHE`, pnpm store vars). No shell, ever. |
| `Result` | `ExitCode`, `TimedOut`, bounded `Output`, `Truncated`, `Duration` |
| `Runner` | `Run(ctx, spec) (Result, error)`; the deadline maps to `Result.TimedOut`, not an opaque ctx error |
| `ProcessRunner` | Production `os/exec` implementation; `FakeRunner` in tests |
| `SuitePlan` | Ordered allowlist of five mandatory targets, rendered as argv with `-C <worktree>` |

Capture is bounded: the first 64 KiB is kept for `log_tail`, while the full stream is tee'd to the artifact sink and hashed into `log_ref` + `log_digest`. Adding a suite is a code change plus a migration-free row — the allowlist lives in code, so nothing user-supplied reaches `exec`.

### `VerificationService`

```go
type VerificationStore interface {
    BeginSuite(ctx, row VerificationRun) (VerificationRun, error)  // unique → idempotent replay
    FinishSuite(ctx, id string, f Finish) error                    // only status='running'
    SuiteSet(ctx, runID, sha string) ([]VerificationRun, error)
    MarkSuperseded(ctx, runID, currentSHA string) error
    StaleRunning(ctx, before time.Time) ([]VerificationRun, error)
}
func (s *VerificationService) VerifyRun(ctx context.Context, cmd VerifyCommand) (VerifyOutcome, error)
```

`VerifyCommand` carries `RunID`, `TaskID`, `Attempt`, `LeaseOwner`, `LeaseEpoch`. `VerifyOutcome` returns `AllPassed`, `SHA`, `Failed` (suite names for the retry prompt), `Verdict` (`passed`/`failed`/`error`/`timeout`/`stale_sha`/`lease_lost`), `Retryable`, and `ResumeTo` (`coding` or `verifying`).

`VerifyRun` flow:

1. Resolve the worktree row (`status='allocated'`) → `CanonicalPath`; read `HeadSHA(path)`.
2. **SHA gate:** if `HEAD != task_runs.commit_sha` → `MarkSuperseded` + verdict `stale_sha` → `schedule_retry` with `resume_state=coding`. Never auto-reverify a drifted tree — evidence must track the SHA the agent was asked to produce.
3. For each suite in order: `BeginSuite(status='running', commit_sha=sha)` → `runner.Run` (per-suite timeout) → `FinishSuite(terminal status, exit_code, duration, log_ref, digest)`. The first mandatory `failed` marks remaining suites `skipped`; a re-run gets a fresh attempt.
4. Verdict → `TransitionRun`: all passed → `advance` verifying→qa (still gated `operational:false` until VTX-9); `failed` → `schedule_retry` `resume_state=coding` with the failed-suite list persisted for the fix prompt; `error`/`timeout` → `schedule_retry` `resume_state=verifying`; lease rejection mid-stage → abort the loop, mark the current row `error`/`lease_lost`, and escalate process kill.

`LogSink` writes captured output under `<EvidenceRoot>/<run_id>/<attempt>/<suite>.log` and returns `log_ref`. If the sink write fails, it falls back to `log_ref='inline'` plus `log_tail` — evidence is never dropped for a storage fault.

## Flows

```mermaid
flowchart TD
    A[coding -> verifying by orchestrator] --> B[Resolve worktree + HeadSHA]
    B --> C{HEAD == task_runs.commit_sha?}
    C -- no --> D[MarkSuperseded, verdict stale_sha]
    D --> R1[schedule_retry -> resume coding]
    C -- yes --> E[Next suite: BeginSuite running]
    E --> F[execcmd.Run with per-suite timeout]
    F --> G{Exit 0?}
    G -- yes --> H[FinishSuite passed]
    H --> I{More suites?}
    I -- yes --> E
    I -- no --> J[advance verifying -> qa]
    G -- "nonzero exit (mandatory)" --> K[FinishSuite failed; rest skipped]
    K --> R2[schedule_retry -> resume coding]
    F -->|timeout / spawn error| L[FinishSuite timeout or error]
    L --> R3[schedule_retry -> resume verifying]
```

### State machine interactions

| Interaction | Action / actor | Notes |
|---|---|---|
| Enter stage | `advance` coding→verifying, `orchestrator` (issued by VTX-7) | Becomes `operational:true` with this epic, since `VerifyRun` is the real executor. |
| All suites pass at pinned SHA | `advance` verifying→qa, `orchestrator` | Requires a full `passed` suite set at `commit_sha` (`GetSuiteSetAtSHA`); hop remains `operational:false` until VTX-9 lands a QA consumer. |
| Suite `failed` (real test failure) | `schedule_retry`, `policy`; `resume_state=coding` | The agent must fix; failed-suite names and log digests feed the retry prompt. |
| `error` / `timeout` / `stale_sha` | `schedule_retry`, `policy`; `resume_state` per table | Infra flake → re-run verification; drift → back to coding. |
| Budget exhausted / non-retryable | `fail`, `policy` | Terminal; evidence rows remain for post-mortem and the DLQ view. |
| Operator block/cancel mid-suite | `block`/`cancel` | In-flight process is killed (ctx cancel → `error` row); remaining rows `skipped`. |
| Crash mid-suite | reconciler | `StaleRunning` sweep marks `error`/`worker_crash`; lease expiry lets a new attempt start; `UNIQUE(run_id,attempt,suite)` prevents split-brain writes. |

## Operational notes / Failure handling

| Outcome | Detection | Row status | Run action | Retryable |
|---|---|---|---|---|
| Suite exit 0 | `ExitCode == 0` | `passed` | Continue / `advance` | n/a |
| Suite exit ≠ 0 | nonzero | `failed` | `schedule_retry` → `coding` | yes (agent fix) |
| Deadline hit | `TimedOut` | `timeout` | `schedule_retry` → `verifying` | yes, bounded |
| Spawn failure | `runner.Run` error | `error` | `schedule_retry` → `verifying` | yes |
| HEAD drift pre-run | `HeadSHA != commit_sha` | `superseded` (+ marking rows) | `schedule_retry` → `coding` | yes |
| Lease lost / stale epoch | `TransitionRun` reject | `error` (`lease_lost`) | None — fenced out | n/a |
| Worker crash | `StaleRunning` sweep | `error` (`worker_crash`) | Next attempt | yes |
| Log sink failure | Sink error | Terminal status kept, `log_ref='inline'` | None — degraded evidence never blocks | n/a |

Fixed bounds (configurable): per-suite timeout 10 min; whole-stage timeout 30 min; `log_tail` ≤64 KiB; full log capped at 32 MiB per file with a truncation marker. No suite is re-run in place — a re-run is a new `attempt`, keeping every prior verdict auditable. Backoff and retry cadence belong to VTX-11; this service only declares `Retryable` and `ResumeTo`.

## Test matrix

| ID | Test | Evidence for |
|---|---|---|
| EXEC-01 | FakeRunner exit 0 for all suites → 5 `passed` rows at pinned SHA, gate lookup green | happy path |
| EXEC-02 | `make test` exits 1 → row `failed`, later suites `skipped`, `resume=coding` | FR-ERR-001 |
| EXEC-03 | Runner timeout → row `timeout`, `resume=verifying` | bounded execution |
| EXEC-04 | Spawn error → `error`, retryable | infra class |
| EXEC-05 | HEAD drift pre-run → `stale_sha`, prior rows `superseded`, lookup at new SHA empty | FR-QA-003 |
| EXEC-06 | Crash simulation: rows left `running`, `StaleRunning` marks `error`, new attempt inserts cleanly | NFR-REL-001 |
| EXEC-07 | Same `(run_id, attempt, suite)` replay → idempotent, no double row | exactly-once effect |
| EXEC-08 | Workspace traversal/symlink refused before exec | NFR-SEC-001 |
| EXEC-09 | `SuitePlan` argv contains no caller/agent strings; injection-shaped input cannot reach `exec` | NFR-SEC-001 |
| EXEC-10 | Log sink down → `log_ref='inline'`, tail ≤64 KiB, digest present | degraded evidence |
| EXEC-11 | Output flood → `Truncated=true`, tail preserved, digest over full stream | backpressure analog |
| EXEC-12 | Lease rejection mid-stage → process killed, row `error`/`lease_lost`, no advance | FR-SCH-002 |
| EXEC-13 | Real worktree integration: allocate via VTX-4, run a fast target, row persisted with real SHA | baseline tests |
| EXEC-14 | `coding→verifying` operational; `verifying→qa` still `ErrStageNotOperational` pre-VTX-9 | FR-REG-007 |
| EXEC-15 | Operator cancel mid-suite → process killed, current row terminal, rest `skipped`, run `cancelled` | E2E-07 (partial) |

## Open items

| ID | Decision | Status |
|---|---|---|
| D8-1 | Fixed make-target allowlist in code (`test-boundaries, vet, typecheck, test, build`) | **DECIDED** — matches `AGENTS.md`; a `suite` column keeps rows open to future entries. |
| D8-2 | Evidence keyed to exact SHA; drift ⇒ `superseded` + `resume=coding`, never silent re-verify | **DECIDED** — direct FR-QA-003 mechanism; gate reads stay a pure SHA lookup. |
| D8-3 | `failed` → resume `coding`; `error`/`timeout` → resume `verifying` | **DECIDED** — a test verdict needs agent action; infra failure does not. |
| D8-4 | Full log → filesystem sink + digest; ≤64 KiB inline tail fallback | **DECIDED** — bounded memory, tamper-evident digest, evidence survives sink outage. |
| D8-5 | One row per `(run_id, attempt, suite)`; verification attempt independent of agent attempt | **DECIDED** — verification can re-run on the same commit without a new coding attempt. |
| D8-6 | In-flight kill on lease loss/block; row → `error`, not `running` | **DECIDED** — a fenced-out worker must not leave a green-looking row. |
| D8-7 | `verification_attempt` storage | **DECIDED** — computed `MAX(attempt)+1` via query; avoids new run-table writes/CAS contention. |
| D8-8 | Artifact/log storage root and retention (filesystem vs object store) | **STAKEHOLDER** — binds to SRS OD-06; filesystem sink under `EvidenceRoot` is the recommended MVP; ops must confirm durability. |
| D8-9 | Which suites are mandatory gate inputs vs advisory | **STAKEHOLDER** — gate policy is VTX-10's; recommendation: all five mandatory in MVP. |
| D8-10 | pnpm store / Go cache warm-up inside fresh worktrees | **STAKEHOLDER** — perf/cost call (NFR-PERF-001 TBD); recommend shared caches per worker. |
| D8-11 | Who issues `verifying→qa`: this service or the orchestrator | **DECIDED** — the orchestrator issues transitions after consuming `VerifyOutcome`; this service stays verdict-only. |
| D8-12 | Concurrent-suite execution | **DECIDED** — sequential only in MVP under the ≤3-run admission cap; revisit if NFR-PERF-001 demands. |

## Related

- [Home](Home)
- [Architecture](Architecture)
- [Agent Runtime](Agent-Runtime)
- [Requirement Baseline](Requirement-Baseline)
- [Independent QA](Independent-QA)
- [Quality Gate](Quality-Gate)
- [Retry Orchestration](Retry-Orchestration)
- [Worktree Lifecycle](Worktree-Lifecycle)
