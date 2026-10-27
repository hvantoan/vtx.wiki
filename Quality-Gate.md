# Deterministic Quality Gate (VTX-10)

> **Milestone:** VTX-10 · **Status:** Draft for implementation (design lane C) · **Source:** [docs/design/vtx-10-quality-gate.md](https://github.com/hvantoan/vtx/blob/main/docs/design/vtx-10-quality-gate.md)

## Overview

FR-QA-002 requires the pipeline gate to PASS **only** when mandatory conditions are met — never on an LLM's opinion alone. VTX-10 implements the `quality_gate` stage as a **pure, deterministic function over persisted evidence rows**, and it is the single choke point that authorizes `quality_gate --advance--> pr_draft`, and therefore the only path to a GitHub Draft PR (FR-PR-001).

The gate knows nothing about prompts, models, or review prose. QA verdict narrative is treated as evidence metadata; the decision reads only the verdict enum, SHA bindings, artifact presence, and lease state. It consumes `evidence_artifacts`, `qa_verdicts` (VTX-9) and `task_runs`, and produces immutable `gate_decisions` rows plus the `quality_gate.decision.v1` outbox event.

## Scope / Requirements

Three enforcement points define the design:

1. **Decision function** — `GateService.Evaluate(runID)` loads the locked run, evaluates an ordered, versioned list of mandatory conditions against evidence bound to the current `commit_sha`, and persists an immutable audit row + outbox event in one transaction.
2. **Transition guard** — `quality_gate → pr_draft` cannot commit unless `Evaluate` returns PASS *inside the transition transaction*, on the row already locked `FOR UPDATE`. A PASS is never trusted from history; it is recomputed at advance time, so a SHA change between an earlier PASS and the advance is caught (TOCTOU / FR-QA-003).
3. **Operationality (OD-05)** — the same guard machinery decides whether a hop is "operational": a hop whose downstream system exists but whose evidence is absent returns `ErrEvidenceInvalid` (409), distinct from `ErrStageNotOperational`.

| SRS ID | Requirement | Design response |
|---|---|---|
| FR-QA-002 | PASS only from mandatory conditions | Deterministic checklist `vtx-gate-policy/v1`; every condition resolves to a boolean + artifact/verdict reference, no free text |
| FR-QA-003 | SHA change invalidates evidence | Conditions bind to `task_runs.commit_sha` read on the locked row; stale-SHA evidence fails C3/C4 |
| FR-PR-001 | Draft PR only after PASS | `quality_gate→pr_draft` guard runs `Evaluate` in-tx; no second path reaches `pr_draft` |
| FR-REG-005 | Atomic actor/CAS/lease | Guard runs inside `RegistryStore.TransitionRun` after `GetTaskRunForUpdate`, before `UpdateTaskRunState` |
| FR-REG-007 | No fake success for unimplemented stages | Three outcomes: stage-not-operational, evidence-invalid, verified pass |
| FR-ERR-001 | Bounded retry, terminal failure + evidence | `fail` decision is persisted evidence; mapped to VTX-11 policy |
| NFR-AUD-001 | issue→intent→run→SHA→PR traceability | `gate_decisions` stores SHA, policy version, per-condition artifact IDs; decision id lands in transition audit metadata |
| NFR-CON-001 | Exactly one commit under concurrency | Append-only rows; authoritative check is recomputed on the locked row |
| NFR-REL-001 | No lost state on crash | Decision + outbox + state update are one tx; evaluation is idempotent (pure read) |
| NFR-OPS-001 | Observable decisions | Event carries the full condition list; `GET /gate` exposes the latest decision |
| NFR-MAINT-001 | Contract conformance at exact SHA | `GateDecisionRecord` schema is versioned in `contract-drafts/vtx9-11-events.json` |
| OD-05 | Stages operational only with verified evidence | `operational: true` is set only when a guard is implemented and registered |

## Design

### Data model (migration `00010_quality_gate.sql`)

Append-only audit of every evaluation. The **effective decision** for a SHA is the latest `evaluated_at` for `(run_id, commit_sha)`; multiple rows per SHA are legal because each re-evaluation is a new audit record. The advance-time guard never reads history — it recomputes — so there is no "current row" to keep consistent.

| Column | Type | Notes |
|---|---|---|
| `decision_id` | UUID PK | |
| `run_id` / `task_id` / `attempt` | UUID / UUID / INT | FK to `task_runs` and `registry_tasks` |
| `subject_commit_sha` | TEXT NOT NULL | SHA copied from the run row locked at evaluation time |
| `verified_head_sha` | TEXT | SHA independently re-resolved from the worktree (`WorktreeReader.HeadSHA`); divergence from subject is itself a FAIL (C2), both stored for audit |
| `policy_name` / `policy_version` | TEXT | e.g. `vtx-gate-policy` / `v1` — a config snapshot, not an FK |
| `decision` | TEXT CHECK | `pass` \| `fail` |
| `conditions` | JSONB | Ordered `[{name, satisfied, blocking, detail?, evidence_artifact_ids[]?}]` |
| `blocking_reasons` | TEXT[] | |
| `evaluator` | TEXT default `gate-engine` | System identity, never a human |
| `correlation_id` / `evaluated_at` | | |

Index `idx_gate_decisions_run_sha (run_id, subject_commit_sha, evaluated_at DESC)`. No `task_runs` change is needed: a run in `pr_draft` is itself proof that a PASS existed at advance time.

### The `EvidenceGuard` seam (shared by VTX-9/10/11/12)

```go
var ErrEvidenceInvalid = errors.New("registry: required evidence missing or stale") // 409

type EvidenceGuard interface {
    Check(ctx context.Context, q Querier /* tx-bound */, locked RunSnapshot, cmd TransitionCommand) error
}
```

Guards run **inside** the transition tx, after `GetTaskRunForUpdate` and `domain.Evaluate`, before `UpdateTaskRunState`. They are registered per `(from_state, action)`; a nil guard for an operational hop is a startup misconfiguration — the service refuses to boot.

| Guarded transition | Guard | Pass condition |
|---|---|---|
| `verifying → qa` | `VerificationEvidenceGuard` | ≥1 `test_results` artifact from `verifier` at locked SHA with status `all_green` |
| `qa → quality_gate` | `QAVerdictGuard` | `qa_verdicts` row for the SHA with `verdict ∈ {pass, fail}` |
| `quality_gate → pr_draft` | `GatePassGuard` | `gate.Evaluate` returns PASS (recomputed in-tx) |
| `pr_draft → completed` | `DraftPRGuard` (built by VTX-12) | VTX-12 draft-PR row present for the SHA |

### Ports (`internal/gate`)

- `GateService.Evaluate(ctx, q, locked RunSnapshot) (GateDecision, error)` — pure-deterministic; persists decision + outbox in the caller's tx (advance path) or its own tx (standalone re-check).
- `GateService.LatestDecision(ctx, runID, commitSHA)`.
- `GateStore`: `InsertDecision`, `LatestForSHA`, `ListEvidenceForSHA`, `LatestVerdictForSHA` — all SHA-scoped.
- `WorktreeReader.HeadSHA(path)` (same seam as VTX-9) and a reusable `Clock`.

### Policy `vtx-gate-policy/v1` — C1–C7, evaluated in order

Evaluation stops at the first unsatisfied **blocking** condition for speed, but records every condition anyway: an un-evaluated tail is written as `satisfied=false, detail="not evaluated"`, never omitted, so a partial checklist cannot masquerade as a PASS.

| # | Condition | Satisfied when |
|---|---|---|
| C1 | `run_in_quality_gate` | locked state = `quality_gate`, nonterminal |
| C2 | `sha_binding` | `commit_sha` non-null AND `HeadSHA(worktree) == commit_sha` |
| C3 | `verification_green` | `test_results` artifact from `verifier` at SHA with `metadata.status='all_green'` |
| C4 | `qa_verdict_pass` | latest verdict for SHA is `pass` AND `qa_session_id != coding_session_id` (independence re-asserted at gate level) |
| C5 | `qa_executed_tests` | ≥1 `qa_test_run` artifact from `qa_agent` linked to that verdict |
| C6 | `lease_fencing` | valid lease owner + epoch + expiry (enforced by `domain.Evaluate`; the gate re-records the epoch seen) |
| C7 | `no_superseding_attempt` | `qa_verdicts.attempt == locked.attempt` |

All seven are blocking: PASS ⇔ every condition satisfied. There is no scoring, weighting, or free-text input. Adding a condition requires a `policy_version` bump; old decisions remain valid history but guards always evaluate the current version.

### Internal API (chi)

| Method | Path | Principal | Purpose |
|---|---|---|---|
| POST | `/internal/v1/runs/{run_id}/gate/evaluate` | `orchestrator`, `policy` | Standalone evaluation (persists a row, does NOT advance) |
| GET | `/internal/v1/runs/{run_id}/gate/decision?sha=` | `operator`, `orchestrator` | Latest decision for a SHA (dashboard evidence) |
| GET | `/internal/v1/runs/{run_id}/gate/history` | `operator` | All decisions for the run (audit) |

The advance path is not a separate endpoint: it is the existing `TransitionRun` command (`action=advance`, actor `orchestrator`) whose guard fires `Evaluate`.

## Flows

```mermaid
stateDiagram-v2
    [*] --> quality_gate: entered via qa advance (QAVerdictGuard)
    quality_gate --> quality_gate: Evaluate (standalone record)
    quality_gate --> pr_draft: advance + GatePassGuard PASS (recomputed in-tx)
    quality_gate --> retry_wait: FAIL evidence_pending (VTX-11)
    retry_wait --> quality_gate: retry_due
    quality_gate --> failed: FAIL functional (error_code=gate_fail)
    pr_draft --> completed: complete (DraftPRGuard)
```

- On entry to `quality_gate` the orchestrator calls `Evaluate` standalone, persisting the first decision row + `quality_gate.decision.v1`.
- If PASS, the orchestrator issues `advance`; `GatePassGuard` recomputes in-tx and the transition, the audit row carrying `metadata.gate_decision_id`, and `task_run.state_changed.v1` commit together.
- FAIL with only `evidence_pending` causes (e.g. an async `ci_status` artifact still missing) routes to VTX-11 `schedule_retry` → `retry_wait` → `retry_due`, budget-bounded.
- FAIL functional (`qa_verdict_fail`, test failures) issues `fail` → terminal `failed` with `error_code='gate_fail'`; the decision row is the evidence (E2E-04).
- SHA drift after a PASS is caught structurally at advance time (E2E-05) — no cleanup job is involved.
- `quality_gate→pr_draft` and `qa→quality_gate` flip to `operational: true` once their guards are registered; `verifying→qa` flips when VTX-8's guard lands. Unimplemented hops keep `ErrStageNotOperational`.

## Operational notes / Failure handling

| Situation | Result |
|---|---|
| Guard evidence missing at advance | `ErrEvidenceInvalid` → 409; caller picks `schedule_retry` or `fail`; state does not move |
| SHA drift between standalone call and advance | Recomputation aborts the transition; `run.evidence_invalidated.v1` is emitted by the SHA-writing path |
| Two orchestrators evaluate concurrently | Append-only decisions, no lost update; advance CAS (`version`) ensures exactly one commit |
| Crash after decision row, before advance | Run stays in `quality_gate`; re-evaluation reproduces an identical decision (pure function) |
| Gate input read fails (DB error) | Plain error, not a decision, no row written; caller retries the idempotent command |
| Policy version bump mid-flight | Guard always runs the **current** version — a v1 PASS never authorizes a v2 advance |

Test matrix (abridged): QG-01 per-condition outcomes, QG-02 purity, QG-03 no free-text path, QG-04 advance without PASS, QG-05 atomic state+audit+outbox, QG-06 SHA-move invalidation, QG-07 20 concurrent advances → one commit, QG-08 session-id collision → FAIL, QG-09 contract schema, QG-10 staging E2E PASS→PR / FAIL→no PR.

## Open items

| ID | Decision | Status |
|---|---|---|
| D-10.1 | "Operational" = table flag **and** registered guard; missing guard at boot = startup failure | DECIDED |
| D-10.2 | Append-only decisions; guard recomputes instead of reading latest row | DECIDED |
| D-10.3 | Conditions C1–C7; versioning via `policy_version` string stamped per decision | DECIDED (recommended) |
| D-10.4 | Whether GitHub CI status (`ci_status`) is mandatory in MVP | **STAKEHOLDER** — CI is async; recommended flag `require_ci: true` only when `repo_url` targets GitHub Actions (default false until VTX-12 webhooks exist) |
| D-10.5 | `inconclusive` verdict ⇒ C4 unsatisfied ⇒ FAIL (`qa_verdict_not_pass`) | DECIDED |
| D-10.6 | Only `orchestrator` + `policy` may call standalone evaluate; operator is read-only | DECIDED |
| D-10.7 | Gate runs in-process (not a separate service/activity) so the decision commits in the transition tx | DECIDED (recommended) |

**Non-goals:** no LLM or prompt input, no scoring model, no human-written decision rows, no separate gate microservice.

## Related

- [Home](Home)
- [Independent-QA](Independent-QA) — produces the verdicts and artifacts the gate consumes
- [Retry-Orchestration](Retry-Orchestration) — maps FAIL decisions to retry/fail policy
- [Draft-PR](Draft-PR) — the only consumer authorized by a PASS
- [Task-Registry](Task-Registry) — transition kernel, CAS and lease fencing
- [Scheduler](Scheduler) — drives retry sweeps
- [Architecture](Architecture)
