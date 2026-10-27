# GitHub Draft PR Lifecycle (VTX-12)

> **Milestone:** VTX-12 · **Status:** Design spec — implementation-grade · **Source:** [docs/design/vtx-12-draft-pr.md](https://github.com/hvantoan/vtx/blob/main/docs/design/vtx-12-draft-pr.md)

## Overview

VTX-12 closes the autonomous pipeline. After the deterministic Quality Gate (VTX-10) records a **PASS at an exact commit SHA**, the platform opens a **GitHub Draft Pull Request** against the configured base branch, records the PR identity durably, and moves the run `quality_gate → pr_draft → completed`. "Completed" means *a draft PR exists and is recorded* — never merge, never deploy. A human reviews and merges on GitHub.

The design reuses prior art from `infra/scripts/pr_pipeline.py`: idempotency by external truth, bounded retries, and a never-auto-merge posture. The review-agent / Jira hand-back half of that script is **out of scope** and belongs to a later review epic.

## Scope / Requirements

Five hard invariants constrain every design choice:

1. **No PR without gate PASS.** `quality_gate → pr_draft` is PASS-gated by a persisted `gate_decisions` row for `(run_id, commit_sha)` — not a flag in a request body.
2. **Exact-SHA binding (FR-QA-003).** Evidence evaluated SHA `X`; the PR must publish SHA `X`. If the remote head moved, the verdict is stale and no PR is created.
3. **Draft only, never merge.** There is no merge code path. `draft` is not an input — it is the constant `true`.
4. **At most one PR per run (E2E-02):** dedupe on the DB side (`UNIQUE(run_id)`) and the GitHub side (list-before-create + adoption).
5. **Every step audited and replay-safe:** the PR record and its outbox event are written in one transaction; GitHub is never called inside a DB transaction.

| SRS ID | Design response |
|---|---|
| FR-PR-001 | `PRService.OpenDraftPR` requires a persisted PASS for the exact SHA; `GitHubPort` has no merge mutation; `draft` hardcoded `true` |
| FR-QA-002 | VTX-12 reads `gate_decisions` (written only by the gate identity) and refuses if absent/mismatched |
| FR-QA-003 | Two checks: gate decision SHA == run SHA at transition; remote `heads/{branch}` == `commit_sha` at create. Mismatch ⇒ `gate_decision_stale` / `head_sha_mismatch`, no PR, run `blocked` |
| FR-ERR-001 | Error taxonomy splits retryable GitHub faults from permanent evidence/config errors; budget `PR_MAX_ATTEMPTS=5`, exhaustion ⇒ `fail` + `pull_requests.status='failed'` |
| FR-REG-005 | Run state mutated only via the transitions endpoint as actor `orchestrator` with `expected_version` + `expected_lease_epoch` |
| FR-REG-006/007 | Flips `operational=true` on the two existing rows `quality_gate→pr_draft` and `pr_draft→completed`; no new states or actions |
| §7 GitHub API | `GetRepo`, `GetRefSHA`, `GetCommit`, `ListOpenPRsForHead`, `CreateDraftPR`, `GetPR`, `GetCheckRollup` |
| §6 outbox | New `pull_request.opened.v1` written in the same tx as the `pull_requests` row |
| NFR-AUD-001 | `pull_requests.run_id` + `task_runs.pr_url` give one-hop joins; transition metadata carries `gate_decision_id`, `pr_url`, `pr_number`; token never logged |
| NFR-REL-001 | Pre-GitHub crash replays; post-GitHub/pre-DB crash heals via adoption; `UNIQUE(run_id)` caps records at one |
| NFR-SEC-001 | HTTPS-only client (GHES base configurable), PAT scoped to `pull_requests:write, contents:read, checks:read` on one repo |
| NFR-MAINT-001 | Additive Goose migration 00012, sqlc queries in `db/queries/pullrequests.sql`, OpenAPI delta in contract drafts |
| E2E-01/02/04/05 | PR-14 happy path, PR-05/06 duplicate prevention, PR-01/02/03 no-PR on QA failure, PR-04 SHA drift |

## Design

### Sequence

```mermaid
sequenceDiagram
    participant O as Orchestrator
    participant S as PRService
    participant D as Postgres
    participant G as GitHub

    O->>S: OpenDraftPR(run, lease, expected_version)
    S->>D: verify gate_decisions PASS (run_id, sha)
    S->>G: GetRepo / GetRefSHA(base) / GetRefSHA(head)
    Note over S,G: head SHA must equal run.commit_sha
    S->>D: tx1: advance quality_gate → pr_draft (metadata gate_decision_id)
    S->>D: dedupe: pull_requests row? adopt open PR for head?
    S->>G: POST /repos/{o}/{r}/pulls {draft: true}
    S->>D: tx2: insert pull_requests + task_runs.pr_url + outbox pull_request.opened.v1
    S->>D: tx3: complete pr_draft → completed (status='open' recorded)
```

Steps 4, 7, 8 are three separate transactions on purpose: the GitHub call sits *between* durable states, so a crash leaves either "still in `quality_gate`" (safe replay) or "PR exists, run in `pr_draft`" (healed by adoption).

### Data model (migration `00012_draft_pr.sql`)

Additive only (no drops, no renames): the new `pull_requests` table, two additive columns, and one new outbox event type. VTX-12 does **not** define its own verdict store — it reads `gate_decisions` (append-only, VTX-10); the effective PASS is the latest `evaluated_at` row with `decision='pass'` for `(run_id, subject_commit_sha)`. If VTX-10 ships a differently named table, only the `GateEvidenceReader` port adapts.

| Column (`pull_requests`) | Notes |
|---|---|
| `pr_id` UUID PK | |
| `run_id` UUID **UNIQUE** FK | One PR record per run forever; doubles as the create-idempotency key |
| `repo_owner`, `repo_name` | `UNIQUE (repo_owner, repo_name, pr_number)` |
| `pr_number` INT | NULL only while `status='requested'` |
| `pr_url`, `head_branch`, `head_sha`, `base_branch` | `head_sha` == `task_runs.commit_sha` at create |
| `draft` BOOLEAN | `CHECK (draft IS TRUE)` — a non-draft row is structurally impossible |
| `status` | `requested` \| `open` \| `closed` \| `merged` \| `failed` |
| `github_pr_id` BIGINT | GitHub's immutable pull id when known |
| `ci_status` | `none` \| `pending` \| `success` \| `failure` \| `error` (nullable) |
| `last_synced_at`, `opened_at`, `closed_at` | |
| `error_code`, `error_detail` | Taxonomy below; detail bounded to 500 chars |
| `created_at`, `updated_at` | |

Plus `ALTER TABLE task_runs ADD COLUMN pr_url TEXT` (written in the same tx as the PR row) and `ALTER TABLE outbox_events ADD COLUMN redrive_count INT DEFAULT 0` (shared with the dashboard migration; whichever lands first owns it under `IF NOT EXISTS`). Partial index on `pull_requests(status)` for `requested`/`open`.

**`pull_request.opened.v1` payload:** `event_id`, `run_id`, `task_id`, `intent_id`, `pr_number`, `pr_url`, `repo`, `head_sha`, `base_branch`, `draft: true`, `correlation_id`, `occurred_at`. `contracts/events/v1/events.json` gains a `PullRequestOpenedV1` definition and the type in the `PlatformEvent.type` enum.

New sqlc queries: `InsertPullRequest`, `GetPullRequestByRun`, `GetPullRequestByNumber`, `MarkPullRequestStatus`, `UpdatePullRequestSync`, `SetRunPrURL`, `GetGateVerdict(run_id, sha)`, `ListPullRequestsByStatus`.

### `GitHubPort` and `PRService`

`GitHubPort` lives in `internal/integrations/github/` (mirroring `integrations/jira`, client only, zero business rules): plain `net/http` + `encoding/json`, Bearer token, `Accept: application/vnd.github+json`, `X-GitHub-Api-Version: 2022-11-28`, 15s per-call timeout. It maps `Retry-After`, 403 rate limits, 5xx and 422 onto typed errors. **There is no `MergePR`, `UpdateBranch`, or `draft` input** — `CreateDraftPR` serializes `"draft": true` unconditionally.

`PRService` exposes `OpenDraftPR`, `SyncPullRequest(runID)` and `ReconcileRequested` (sweeper for stale `requested` rows covering the GitHub-success/DB-crash window).

`OpenDraftPR` steps:

1. Load run; require `state == quality_gate` and a PASS verdict at `run.commit_sha` — otherwise `ErrPRPrecondition` with **zero GitHub calls**.
2. Resolve `owner/repo` from `registry_tasks.repo_url`, enforce `GITHUB_REPO_ALLOWLIST` if configured, derive `base_branch` from `PR_BASE_BRANCH`.
3. Remote checks: repo exists, base ref exists, `heads/{head_branch}` == `run.commit_sha` (else `ErrHeadSHAMismatch`).
4. `TransitionRun(advance)` with `gate_decision_id` + SHA metadata → `pr_draft`.
5. Dedupe: existing row ⇒ return it; else `ListOpenPRsForHead` ⇒ adopt (verify `draft`; a non-draft hit is adopted and logged as an anomaly — the platform still did not merge it).
6. `CreateDraftPR` — title `[{issue_key}] {summary}`, body carries a `<!-- vtx-pipeline -->` marker plus gate verdict id, SHA, run id.
7. One tx: `InsertPullRequest` + `SetRunPrURL` + outbox event.
8. `TransitionRun(complete)` — completion policy reads the persisted `status='open'` row, not memory.

`SyncPullRequest` reads `GetPR` + `GetCheckRollup(head_sha)` and writes `ci_status`, observed `status` (`open`/`closed`/`merged` — never caused), `last_synced_at`. It runs once after creation, on `POST /api/v1/pull_requests/{run_id}/sync`, and optionally from a periodic sweeper.

### HTTP surface and config

| Route | Actors | Purpose |
|---|---|---|
| `GET /api/v1/registry/runs/{run_id}/pull_request` | all 4 (read) | PR record for a run; 404 when none |
| `GET /api/v1/pull_requests?status=&limit=&cursor=` | all 4 (read) | Ops list for the dashboard |
| `POST /api/v1/pull_requests/{run_id}/sync` | orchestrator, policy | Refresh status/CI; throttled 60s per run (409 `sync_throttled`) |

No new state-mutation route: mutations stay on the existing `transitions` endpoint. `ValidateGitHub()` is fail-closed: `GITHUB_TOKEN` (required when wired), `GITHUB_API_BASE_URL` (`https://` enforced), `GITHUB_REPO_ALLOWLIST` (empty = any github.com repo, dev default), `PR_BASE_BRANCH` (`dev`), `PR_MAX_ATTEMPTS` (5), `PR_RETRY_BASE_DELAY` (30s). The token must differ from all registry/dashboard actor tokens.

## Flows

```mermaid
stateDiagram-v2
    state "quality_gate" as QG
    state "pr_draft" as PR
    [*] --> QG
    QG --> PR: advance (gate PASS + remote head match)
    PR --> completed: complete (pull_requests.status='open')
    QG --> retry_wait: schedule_retry (github_rate_limited / github_unavailable)
    retry_wait --> QG: retry_due
    QG --> blocked: block (head_sha_mismatch / gate_decision_stale)
    QG --> failed: fail (pr_retry_exhausted or permanent error)
```

| Situation | Transition | Result |
|---|---|---|
| Transient GitHub fault, attempts left | `schedule_retry` (policy) | `retry_wait`, `resume_state=quality_gate` |
| Retry due | `retry_due` | back to `quality_gate` |
| Permanent evidence fault | `block` with reason + `error_code` | `blocked`, resumable after re-verification |
| Budget exhausted | `fail` (policy) | `failed`, `error_code=pr_retry_exhausted` |
| Operator stops the run | `cancel`/`resume` | unchanged semantics |

`block` rather than `fail` for SHA drift is deliberate: a new commit is legitimate new work that needs a fresh verdict — exactly what `blocked` + `resume` exists for.

## Operational notes / Failure handling

Backoff: `retry_due_at = now + min(30s·2^attempt, 15m)`, or `Retry-After` when larger; `attempt++` via existing `RunUpdate` machinery. A 422 "A pull request already exists" is never retried blindly — `ListOpenPRsForHead` → adopt; if nothing is found ⇒ `github_validation_failed`.

`error_code` taxonomy: `gate_evidence_missing`, `gate_decision_stale`, `head_sha_mismatch`, `repo_not_found`, `repo_forbidden`, `repo_not_allowed`, `base_ref_missing`, `head_ref_missing`, `github_validation_failed` (all non-retryable); `github_rate_limited`, `github_unavailable` (retryable); `pr_retry_exhausted` (terminal wrapper).

Crash recovery: before the advance ⇒ full replay; between advance and GitHub ⇒ re-enter at dedupe; between GitHub 201 and the DB tx ⇒ `ReconcileRequested`/adoption finds the open PR and completes; after the tx ⇒ idempotent return of the existing row; a lost lease is healed by the next owner plus adoption. The lease gates DB writes, never GitHub reads.

Security: token only from env; `Authorization` never logged; `error_detail` stores GitHub's sanitized `message` only; the allowlist check runs before any token-carrying request leaves.

Test matrix (abridged): PR-01/02 no verdict or `fail` ⇒ abort with zero GitHub calls; PR-03 stale decision ⇒ `blocked`; PR-04 remote head mismatch; PR-05/06 duplicate prevention and adoption; PR-07 rate-limit backoff; PR-08 5xx exhaustion; PR-09 422 adoption; PR-10 crash-after-201 healing; PR-11 lease/actor rejection; PR-12 metadata + event schema; PR-13 `draft` CHECK; PR-14 happy path; PR-15 CI rollup mapping; PR-16 API auth; PR-17 migration up/down; PR-18 contract lint.

## Open items

| # | Decision | Status |
|---|---|---|
| D1 | Evidence contract: `gate_decisions(run_id, commit_sha, verdict, policy_version, evidence)` — VTX-10 writes, VTX-12 reads | DECIDED (coordination note, not a blocker) |
| D2 | Two transitions with the GitHub call between them | DECIDED |
| D3 | Precondition enforced in `PRService`, not `domain.Evaluate` | DECIDED — keeps the state kernel pure |
| D4 | SHA drift ⇒ `block`, not `fail` | DECIDED |
| D5 | Adoption over creation on 422/list hit | DECIDED |
| D6 | CI rollup via check-runs API, combined-status fallback | DECIDED |
| D7 | CI sync mechanism: manual/scheduled endpoint only; **no inbound GitHub webhook in MVP** | **STAKEHOLDER** — needs ingress + webhook secret management (NFR-PRIV-001); owner Platform Administrator + Tech Lead |
| D8 | Auth material: fine-grained PAT vs GitHub App installation token | **STAKEHOLDER** — PAT is the documented MVP path; owner Platform Administrator (NFR-SEC-001, OD-06) |
| D9 | PR body template / `<!-- vtx-pipeline -->` marker contents | DECIDED — no secrets, no Jira-internal URLs |
| D10 | Who calls `OpenDraftPR`: Temporal activity vs dispatcher-side orchestrator | **STAKEHOLDER** — depends on OD-04; the service is orchestrator-agnostic, the caller must hold the lease and use actor `orchestrator` |

## Related

- [Home](Home)
- [Quality-Gate](Quality-Gate) — produces the PASS this stage consumes
- [Retry-Orchestration](Retry-Orchestration) — retry/fail/block policy for GitHub faults
- [Worktree-Lifecycle](Worktree-Lifecycle) — branch and head SHA produced by the agent
- [Dashboard](Dashboard) — PR card, CI status, sync action
- [Task-Registry](Task-Registry) — transitions, lease fencing
- [Architecture](Architecture)
