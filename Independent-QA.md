# Independent QA — Verdicts Bound to an Exact Commit

> **Milestone:** VTX-9 · **Status:** Draft for implementation (design lane C) · **Source:** [docs/design/vtx-9-independent-qa.md](https://github.com/hvantoan/vtx/blob/main/docs/design/vtx-9-independent-qa.md)

## Overview

FR-QA-001 requires QA to be performed by an agent that is **not the same identity** as the coding agent, evaluating the **exact commit SHA** the run produced together with test evidence. VTX-9 implements that as three separate concerns:

1. **Evidence capture** — every artifact that substantiates a verdict (test output, build log, coverage, QA review notes) is persisted as an immutable `evidence_artifacts` row bound to `commit_sha` and `run_id`/`attempt`.
2. **Independent evaluation** — a QA agent session is launched through the VTX-7 runtime under a dedicated `qa` profile: separate session ID, separate principal (`qa-agent`), read-only tooling (no commit, no push, no writes outside a scratch area). The QA agent re-runs the test baseline in the run worktree, checked out at the exact `commit_sha` recorded on `task_runs` at launch.
3. **Verdict recording** — the verdict is a database row, not a chat message. `QAService.SubmitVerdict` writes `qa_verdicts` + evidence links + audit + outbox in one transaction using the same claim → mutate → audit → outbox pattern as `RegistryService`.

The verdict does **not** advance the run by itself. The orchestrator advances `qa → quality_gate` only after a verdict row exists for the run's current `commit_sha`; the shared transition guard (with VTX-10) enforces this atomically inside the transition transaction.

### Independence, enforced at three levels

| Level | Mechanism |
|---|---|
| Identity | QA runs under agent profile `qa` with session principal `qa-agent`. The verdict stores `qa_session_id` and `qa_agent_identity`, and the service rejects a verdict whose QA session ID equals the recorded coding session ID. |
| Data | QA receives the worktree path, `commit_sha`, and test baseline manifest — never the coding agent's transcript, self-assessment, or rationale. |
| Temporal | QA re-executes tests itself. Coding-agent output is admissible as *supplementary* evidence (`producer='coding_agent'`) but never satisfies the mandatory "QA-executed test run" condition. |

## Scope / Requirements

| SRS ID | Requirement | Design decision |
|---|---|---|
| FR-QA-001 | Independent QA, distinct identity, exact SHA + test evidence | QA runs via VTX-7 under `QAProfile`; session identity is asserted distinct in `SubmitVerdict`; the verdict is bound to a `commit_sha` column. |
| FR-QA-003 | SHA change after QA invalidates prior evidence | Evidence and verdicts are keyed by SHA. The `qa→quality_gate` and `quality_gate→pr_draft` guards require `verdict.commit_sha == task_runs.commit_sha`, evaluated on the row locked `FOR UPDATE`. `run.evidence_invalidated.v1` is emitted when the SHA moves. |
| FR-AGT-002 | Agent host handshake, cancellation, streaming, cleanup | QA reuses the VTX-7 `AgentRunner` port with `QAProfile`; cancellation is invoked on run `cancel`/`fail` transitions. |
| FR-REG-005 | Transitions enforce actor/CAS/lease atomically | The `qa→quality_gate` guard executes inside the same `pgx.Tx` that locks the run row; no guard decision is taken outside the lock. |
| FR-ERR-001 | Bounded retry, terminal failure with evidence | QA crashes classify as `agent_crashed`/`lease_lost` (retryable per VTX-11). A `fail` verdict is a functional outcome, not an infra failure (open decision D-9.4). |
| NFR-AUD-001 | Traceability issue→intent→run→SHA→PR; no secrets | Verdicts carry `correlation_id`, `run_id`, `commit_sha`, `qa_session_id`; audit gets `metadata.qa_verdict_id`; evidence `uri` values store object keys, never credentials. |
| NFR-CON-001 | Concurrent writers, single commit wins | Verdict submission locks the run row; a second submitter for the same `(run_id, attempt)` hits the unique index → 409 `ErrQAVerdictConflict`. |
| NFR-REL-001 | No lost state on crash | Verdict + evidence + outbox commit atomically; a crash before commit leaves the run in `qa` for the VTX-11 recovery sweeper. |
| NFR-MAINT-001 | Contract conformance at exact SHA | `qa.verdict_recorded.v1` is schema-versioned in `contract-drafts/vtx9-11-events.json`; a contract test pins the payload. |
| NFR-SEC-001 | Least privilege, fail-closed internal API | `SubmitVerdict` is reachable only on the internal listener with the `qa-agent` principal; forged identity headers are stripped at the gateway. |

## Design

### Data model (migration `00009`, additive only)

**`evidence_artifacts`** — immutable evidence; `commit_sha` is the binding that makes FR-QA-003 enforceable.

| Column | Notes |
|---|---|
| `artifact_id` | UUID primary key |
| `run_id`, `task_id`, `attempt` | Run/task FKs and the attempt at production time |
| `kind` | `test_results`, `build_log`, `lint_report`, `coverage`, `qa_review`, `qa_test_run`, `ci_status`, `diff_summary` |
| `uri` | Object key or repo-relative path; never a credential-bearing URL |
| `sha256` | Content hash; tamper check on retrieval |
| `commit_sha` | Exact SHA evaluated |
| `producer` | `coding_agent`, `verifier`, `qa_agent`, `github_ci`, `system` |
| `producer_session_id` | Agent session when the producer is an agent |
| `metadata`, `created_at` | Free-form metadata and timestamp |

**`qa_verdicts`** — exactly one verdict per `(run_id, attempt)`; retries get fresh rows and history is append-only.

| Column | Notes |
|---|---|
| `verdict_id` | UUID primary key |
| `run_id`, `task_id`, `attempt` | Identity; unique on `(run_id, attempt)` |
| `commit_sha` | The exact SHA the QA agent evaluated |
| `verdict` | `pass`, `fail`, `inconclusive` |
| `findings` | JSONB array of `{severity: blocker / major / minor / info, category, summary, path?, line?, evidence_artifact_id?}` |
| `qa_session_id`, `qa_agent_identity` | VTX-7 session and principal (e.g. `qa-agent:pi@0.x`) |
| `coding_session_id` | Snapshot for the independence assertion |
| `evaluated_at`, `correlation_id`, `created_at` | Audit fields |

**`qa_verdict_evidence`** is a join table `(verdict_id, artifact_id)`. QA evidence must include at least one row with `producer='qa_agent'` and `kind='qa_test_run'`; this is enforced in the service layer, not as a constraint, so supplementary evidence can arrive independently. `task_runs` needs no new columns — `commit_sha`, `attempt`, and `correlation_id` already exist.

### Domain types and errors

`QAVerdict` wire values are contract-frozen: `pass`, `fail`, `inconclusive`. Typed errors map to HTTP 409:

| Error | Meaning |
|---|---|
| `ErrQAVerdictConflict` | A verdict already exists for the attempt |
| `ErrQASessionNotUnique` | QA session equals the coding session |
| `ErrQAEvidenceMissing` | No mandatory `qa_test_run` evidence |
| `ErrQASHAMismatch` | Verdict SHA does not match the run |

### Ports

| Port | Responsibilities |
|---|---|
| `QAService` | `LaunchSession`, `SubmitVerdict`, `VerdictForSHA`, `ListEvidence` — the only write path for QA outcomes |
| `QAStore` | `SubmitVerdictTx` (run lock, SHA check, independence check, verdict + links + audit + outbox in one `pgx.Tx`), `GetVerdict`, `LatestVerdictForSHA`, `ListEvidence`, `InsertEvidence` |
| `AgentRunner` | VTX-7 seam: `StartSession(profile, workSpec)`, `CancelSession`; VTX-9 supplies the profile, not a new transport |
| `WorktreeReader` | `PathForRun`, `HeadSHA` (`git rev-parse HEAD`), `CheckoutSHA` (detached checkout) |

`LaunchQACommand` carries `RunID` and `ExpectedVersion` (CAS: the run must still be in `qa` at that version). `SubmitVerdictCommand` carries `RunID`, `CommitSHA`, `Verdict`, `Findings`, `EvidenceIDs`, `QASessionID`, `QAIdentity`, `CodingSessionID`, and `CorrelationID`.

### Submission rules (`SubmitVerdictTx`)

1. `GetTaskRunForUpdate`; the run must exist, be in `qa`, and be nonterminal.
2. `cmd.CommitSHA == locked.commit_sha`, else `ErrQASHAMismatch`.
3. `cmd.QASessionID !=` the locked coding session ID, else `ErrQASessionNotUnique` (coding session ID is snapshotted from `task_run_events.metadata.coding_session_id` at launch).
4. `EvidenceIDs` must include ≥1 artifact with `producer='qa_agent'`, `kind='qa_test_run'`, and a matching `commit_sha`, else `ErrQAEvidenceMissing`.
5. Insert the verdict; the unique index turns a second submitter into `ErrQAVerdictConflict` (409).
6. Insert `qa_verdict_evidence` join rows and append `qa.verdict_recorded.v1` in the same transaction.

Evidence upload is idempotent by content: `(uri, sha256)` dedupe in the service, insert-only rows, and re-upload of identical content returns the existing row.

### Internal API (chi)

| Method | Path | Principal | Purpose |
|---|---|---|---|
| POST | `/internal/v1/runs/{run_id}/qa/session` | `orchestrator` | Launch QA session (idempotent on run+attempt) |
| POST | `/internal/v1/runs/{run_id}/qa/verdict` | `qa-agent` | Submit verdict plus evidence IDs |
| GET | `/internal/v1/runs/{run_id}/qa/verdict?sha=` | `operator`, `orchestrator` | Read the verdict for an exact SHA |
| GET | `/internal/v1/runs/{run_id}/evidence?sha=` | `operator`, `orchestrator` | List evidence for the dashboard |

`POST …/qa/verdict` authenticates `qa-agent` exactly like webhook internal auth — fail-closed. The QA agent never calls `TransitionRun`; it is an evidence producer, not a transition actor, so the actor enum is unchanged.

## Flows

```mermaid
flowchart TD
    A[verifying -> qa: VTX-8 evidence at commit_sha] --> B[LaunchSession: run locked in qa at ExpectedVersion, lease valid]
    B --> C[QA subprocess: detached checkout of commit_sha]
    C --> D[Re-run tests; write qa_test_run + qa_review artifacts]
    D --> E[SubmitVerdict transaction]
    E --> F{checks}
    F -->|SHA mismatch| G[409 ErrQASHAMismatch]
    F -->|same session as coding| H[409 ErrQASessionNotUnique]
    F -->|missing qa_test_run| I[409 ErrQAEvidenceMissing]
    F -->|all pass| J[Insert verdict + links + outbox qa.verdict_recorded.v1]
    J --> K{verdict}
    K -->|pass or fail| L[qa -> quality_gate advance allowed]
    K -->|inconclusive| M[stay in qa for operator decision]
```

### State machine interactions

- **Entry:** `verifying --advance--> qa` becomes operational when VTX-8 evidence exists for `task_runs.commit_sha` (guard owned by VTX-10, shared implementation).
- **While in `qa`:** `LaunchSession` requires the locked run to be in `qa` at `ExpectedVersion` with a valid lease. Launch is a lease-requiring side effect performed by the orchestrator actor.
- **Exit:** `qa --advance--> quality_gate` (actor `orchestrator`, lease required) is guarded by a verdict row whose `commit_sha` equals the locked run's and whose verdict is `pass` or `fail`. `inconclusive` blocks the advance and is surfaced to the operator — treated like `blocked`, not retried blindly.
- **SHA change while in `qa`** (an abnormal late amend): the pending verdict fails `ErrQASHAMismatch`; a previously recorded verdict stays in history but no guard accepts it. The VTX-8 commit-recording path emits `run.evidence_invalidated.v1`.
- **Retry:** `retry_wait --retry_due--> qa` re-enters QA and requires a *new* verdict, because verdicts are keyed `(run_id, attempt)`.

## Operational notes / Failure handling

| Failure | Class | Handling |
|---|---|---|
| QA process crash / timeout | `agent_crashed` (retryable) | `CancelSession`, then VTX-11 `schedule_retry`; run parks in `retry_wait`, resumes to `qa`. |
| Lease lost mid-session | `lease_lost` (retryable, bounded) | Verdict submission fails fencing; the recovery sweeper applies VTX-11 policy. |
| Verdict SHA mismatch | `ErrQASHAMismatch` | 409; no retry of the write. Orchestrator relaunches QA only if the run still expects a verdict, else treats it as `agent_error`. |
| Duplicate verdict | `ErrQAVerdictConflict` | 409; the idempotent-read path returns the existing verdict. |
| Missing QA-executed evidence | `ErrQAEvidenceMissing` | 409; orchestrator relaunches or fails per attempt budget. |
| `inconclusive` verdict | non-error | Run stays in `qa`; audit records the verdict event; operator decides block/reschedule. |

## Test matrix

| ID | Test | SRS evidence |
|---|---|---|
| QA-01 | Happy path writes verdict + join rows + outbox atomically | FR-QA-001 |
| QA-02 | SHA mismatch on submit → `ErrQASHAMismatch`, no rows written | FR-QA-003 |
| QA-03 | `qa_session_id == coding_session_id` → `ErrQASessionNotUnique` | FR-QA-001 independence |
| QA-04 | Verdict without `qa_test_run` evidence → `ErrQAEvidenceMissing` | FR-QA-001 test evidence |
| QA-05 | Two concurrent submits for one attempt → exactly one row, second gets 409 | NFR-CON-001 |
| QA-06 | `qa→quality_gate` rejected before a verdict, accepted after | FR-REG-005 / OD-05 |
| QA-07 | New `commit_sha` after a verdict → guard rejects advance; `run.evidence_invalidated.v1` in outbox | E2E-05 |
| QA-08 | Crash between verdict tx and ACK → replay is a no-op (inbox receipt) | NFR-REL-001 |
| QA-09 | `qa.verdict_recorded.v1` validates against the contract schema | NFR-MAINT-001 |
| QA-10 | Staging E2E: real QA session re-runs tests at SHA, verdict recorded, dashboard shows evidence | E2E-01 |

## Open items

| ID | Decision | Status |
|---|---|---|
| D-9.1 | QA agent is an evidence producer, not a new transition actor | **DECIDED** — keeps FR-REG-005's authorization surface closed; session identity is already captured on the verdict. |
| D-9.2 | Carry coding-session identity in `task_run_events.metadata.coding_session_id` and snapshot it on the verdict; no new `task_runs` column | **DECIDED** — metadata is the audit-extension seam; YAGNI until a query needs a column. |
| D-9.3 | `inconclusive` parks the run in `qa` for an operator instead of auto-retrying | **DECIDED (recommended)** — "evidence insufficient" is a human-judgment boundary; auto-retry risks verdict-shopping. Flagged for stakeholder sign-off because it adds an operator step. |
| D-9.4 | A `fail` verdict does not auto-retry coding within the same run; the gate records `fail` and VTX-11 marks the run failed (terminal) | **STAKEHOLDER** — E2E-04 says retries are bounded, but SRS §5 has no `qa→coding` edge. Readings: (a) retry = transient stage re-run only [recommended]; (b) add a backward `retry_target` in VTX-11, amending VTX-3 domain semantics. |
| D-9.5 | MVP evidence `uri` backend: filesystem path under the worktree's `.vtx/evidence/`, stored as a repo-relative key | **DECIDED (recommended)** — object storage is a later swap behind `EvidenceStore`; `sha256` keeps retrieval verifiable. |
| D-9.6 | Must QA also review the diff (code review) beyond test re-execution? | **STAKEHOLDER** — SRS says code/tests/evidence; recommended MVP scope is test re-execution plus free-form structured findings, since LLM review text cannot be a gate condition anyway. |

## Related

- [Home](Home)
- [Architecture](Architecture)
- [Quality Gate](Quality-Gate)
- [Requirement Baseline](Requirement-Baseline)
- [Execution Adapters](Execution-Adapters)
- [Agent Runtime](Agent-Runtime)
- [Retry Orchestration](Retry-Orchestration)
- [Dashboard](Dashboard)
