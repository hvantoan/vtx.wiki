# Requirement Baseline — Extraction and Dispatch Packet

> **Milestone:** VTX-6 · **Status:** Draft for implementation (design lane A, coordinator-written) · **Source:** [docs/design/vtx-6-requirement-baseline.md](https://github.com/hvantoan/vtx/blob/main/docs/design/vtx-6-requirement-baseline.md)

## Overview

VTX-6 turns a Jira issue into the **dispatch packet** a coding agent runs against: a normalized, frozen requirement plus a test baseline recorded on the run's `base_sha` *before* the agent touches code. It produces the first two of the three inputs FR-AGT-001 requires — scope and test baseline — while the third (repo/worktree) comes from VTX-4.

The stage runs inside `preparing`. Its artifacts are prerequisites for the `preparing → coding` transition, so no agent can start against an unrecorded requirement or an unmeasured baseline.

## Scope / Requirements

| SRS ID | Requirement | Design decision |
|---|---|---|
| FR-AGT-001 | Agent gets scope + repo/worktree + test baseline; emits artifacts/SHA/logs | `AgentDispatch` is the single dispatch contract: `run_id`, `worktree_path`, `branch`, `base_sha`, frozen `requirement`, `baseline`, `attempt`. Agent outputs remain in VTX-7/8. |
| FR-JIRA-003 | Re-fetch identity/state before trusting | Uses the same `IssueFetcher` port, bounded retry, and redaction as intake; records `fetched_at` so QA can detect stale packets. |
| FR-REG-007 | Downstream stages must not fake-run | `preparing → coding` requires a `run_requirements` row **and** a baseline `verification_runs` row for `(run_id, base_sha)`; missing either returns `ErrEvidenceInvalid` (409). |
| FR-QA-002/003 | Gate needs real evidence bound to a SHA | Baseline is keyed to `subject_commit_sha=base_sha`; the post-agent verification is keyed to the agent SHA; the comparison is explicit in the gate condition (VTX-10 C4). |
| NFR-AUD-001 | issue → intent → run → SHA → PR traceability | `run_requirements.intent_id` plus `issue_snapshot` freeze what Jira said at dispatch; `requirement_hash` lands in `task_run_events.metadata`. |
| NFR-REL-001 | No lost state on crash | Requirement row, baseline row, and outbox events are each written in one transaction; extraction and baseline are idempotent. |
| NFR-OPS-001 | Observable | `run.requirement_ready.v1` and `run.baseline_recorded.v1` events; `RunDetailView` surfaces AC count and baseline status. |
| UC-04 | Coding + independent QA journey | First half of UC-04: dispatch-ready evidence exists before the agent runs, and VTX-9 consumes the same packet so QA judges the requirement, not the agent's summary. |

## Design

### Data model: `run_requirements`

One row per run (`run_id` is the primary key), written by migration `00006_requirements.sql`.

| Column | Type | Purpose |
|---|---|---|
| `run_id` | `UUID` PK | FK to `task_runs`, cascade delete |
| `intent_id` | `UUID` | FK to `execution_intents`; preserves the audit chain |
| `jira_site_id`, `issue_id`, `issue_key` | `TEXT` | Jira identity captured at fetch time |
| `requirement_version` | `TEXT` | Packet schema version, e.g. `vtx-req/v1` |
| `requirement_hash` | `TEXT` | SHA-256 of the canonical packet; downstream pins to this |
| `summary` | `TEXT` | Normalized issue summary |
| `acceptance_criteria` | `JSONB` | Normalized `string[]` of ACs |
| `issue_snapshot` | `JSONB` | Fetched fields with secrets stripped |
| `fetched_at` | `TIMESTAMPTZ` | Jira re-fetch time (staleness signal) |
| `created_at` | `TIMESTAMPTZ` | Row creation |

The baseline does **not** get its own table. It reuses VTX-8's `verification_runs` with `kind='baseline'`, `subject_commit_sha=base_sha`, and `status IN ('passed','failed','inconclusive')`, keeping every executed evidence type in one table for VTX-8/9/10 reads.

### Package layout

```
internal/requirement/
  extractor.go   // FetchIssue → normalize → persist
  packet.go      // RequirementPacket struct + canonical hash
  baseline.go    // BaselineRecorder: run suite on base_sha
  dispatch.go    // AgentDispatch assembler (VTX-7 handoff)
  ports.go       // Store + JiraFetcher + SuiteRunner interfaces
```

### Extraction rules

- **AC source precedence:** `JIRA_AC_FIELD` custom field → a `## Acceptance Criteria` heading parse → `- [ ]` checklist items → empty list. An empty result is recorded as `ac_count=0` and is **never synthesized**. The gate can still pass on suite evidence; QA flags `no_ac` in its verdict context.
- **Snapshot contents:** summary, description (markdown), labels, priority, `issuelinks` (`blocks` / `is blocked by`), subtask keys, `fixVersions`. Credentials and comment bodies are excluded per NFR-SEC-001.
- **Hash:** SHA-256 over canonical JSON with sorted keys.
- **Versioning:** one row per run (PK). A re-extract is allowed only while the run is in `preparing` and overwrites atomically, bumping nothing. The hash in audit metadata is what downstream stages pin to.
- **Trust boundary:** the issue is always re-fetched through `IssueFetcher`; webhook payloads are never trusted (FR-JIRA-003 precedent).

### Baseline rules

- Command comes from `BASELINE_CMD` (default `make test`), executed in the run's worktree by VTX-8's `Runner` under the same exec boundary and output capture.
- `base_sha` is the worktree's recorded base (`worktrees.base_sha`).
- A `failed` baseline **does not block dispatch**. It is recorded as `baseline_status='failed'` in `AgentDispatch`, and QA treats agent-suite regressions as the delta.
- Timeout is `BASELINE_TIMEOUT` (default 15 min); a timeout records `status='inconclusive'`.

### `AgentDispatch` handoff contract

```json
{
  "run_id": "uuid", "attempt": 1,
  "worktree_path": "…", "branch": "vtx/run-<id>", "base_sha": "…",
  "requirement": {
    "issue_key": "VTX-3", "summary": "…",
    "acceptance_criteria": ["…"],
    "requirement_version": "vtx-req/v1", "requirement_hash": "…"
  },
  "baseline": {
    "suite": "make test", "status": "passed|failed|inconclusive",
    "passed": 41, "failed": 0, "artifact_ids": ["…"]
  }
}
```

This document **is** the VTX-6 side of the lane-B prompt-format contract (D7-12). The transport shape for the agent IPC stays in `contract-drafts/vtx7-8-agent-ipc.md`; VTX-6 only defines the payload.

## Flows

```mermaid
flowchart TD
    A[queued -> preparing by scheduler] --> B[FetchIssue via IssueFetcher]
    B -->|ok| C[Normalize ACs + snapshot]
    B -->|bounded retry exhausted| X[block: jira_fetch_failed]
    C --> D[Persist run_requirements + requirement_hash]
    D --> E[emit run.requirement_ready.v1]
    E --> F[Worktree allocated by VTX-4]
    F --> G[Run BASELINE_CMD on base_sha]
    G --> H[Insert verification_runs kind=baseline]
    H --> I[emit run.baseline_recorded.v1]
    I --> J{both rows exist?}
    J -- yes --> K[preparing -> coding guard passes]
    J -- no --> L[409 ErrEvidenceInvalid]
```

### State machine interactions

| Point | Behavior |
|---|---|
| `queued → preparing` | Scheduler (VTX-5); all requirement and baseline work happens inside `preparing`. |
| `preparing → coding` guard | Operational only when a `run_requirements` row exists **and** a `verification_runs(kind='baseline')` row exists for `(run_id, base_sha)`. Otherwise `ErrEvidenceInvalid` (409) — never `ErrStageNotOperational` once VTX-6 ships. |
| Baseline infrastructure failure | `block(actor=policy, error_code='baseline_infra')` or `schedule_retry` per VTX-11 classification. A baseline *suite* failure is data, not a transition error. |
| Jira unreachable at extract | Bounded retry (same policy as intake), then `block` with `error_code='jira_fetch_failed'`; the operator resumes by re-extracting. |

## Operational notes / Failure handling

| Failure | Class | Handling |
|---|---|---|
| Jira 401/403 | config | `block` (policy), `jira_auth` |
| Jira 404/410 (issue gone) | permanent | `block`, `jira_issue_gone`; operator decides whether to cancel |
| Jira 5xx / network | retryable | Backoff via VTX-11 defaults; exhaustion → `block` |
| Baseline command exit ≠ 0 | data | Record `status='failed'`; dispatch proceeds flagged |
| Baseline timeout / OOM | infra | `status='inconclusive'` + `schedule_retry` (budget 2) |
| Missing worktree row | invariant violation | `block`, `worktree_missing` |

Requirement and baseline writes are each transactional and idempotent. A crash between extraction and baseline re-enters cleanly: the requirement row is keyed by `run_id`, the baseline row by `(run_id, attempt, suite)`, so replay does not duplicate evidence.

## Test matrix

| ID | Scenario | Type |
|---|---|---|
| REQ-01 | Issue with an AC field ⇒ correct `ac_count`, hash stable across re-parse | unit |
| REQ-02 | Issue with no AC source ⇒ `ac_count=0` persisted, no synthesis | unit |
| REQ-03 | Jira 401 ⇒ `block` + `jira_auth`; 500×3 ⇒ `block` after budget | fake HTTP |
| REQ-04 | Baseline on a known-green fixture ⇒ `verification_runs` row `passed` at `base_sha` | integration |
| REQ-05 | Baseline RED ⇒ row `failed`, `AgentDispatch.baseline.status='failed'` | integration |
| REQ-06 | `preparing → coding` without a requirement row ⇒ 409; with both rows ⇒ allowed | integration |
| REQ-07 | `AgentDispatch` validates against this contract and the lane-B schema | contract |
| REQ-08 | Crash between extract and baseline ⇒ re-entry replays idempotently | fault |

## Open items

| ID | Question | Disposition |
|---|---|---|
| S-6.1 | AC source precedence and custom-field name per Jira tenant? | **STAKEHOLDER** (OD-01) — `JIRA_AC_FIELD` env with the fallback chain above. |
| S-6.2 | Should a RED baseline block dispatch? | **STAKEHOLDER** — default is to proceed flagged; the gate compares deltas. |
| S-6.3 | `BASELINE_CMD` per-repo vs global? | **DECIDED** — global env for MVP; per-repo override is additive config. |
| S-6.4 | Re-extract the requirement if the issue is edited mid-run? | **DECIDED** — no; the packet is frozen at dispatch as an audit property. New intents get new runs. |

## Related

- [Home](Home)
- [Architecture](Architecture)
- [Scheduler](Scheduler)
- [Worktree Lifecycle](Worktree-Lifecycle)
- [Agent Runtime](Agent-Runtime)
- [Execution Adapters](Execution-Adapters)
- [Independent QA](Independent-QA)
- [Quality Gate](Quality-Gate)
- [Jira Webhook Intake](Jira-Webhook-Intake)
