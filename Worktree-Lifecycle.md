# Git Worktree Lifecycle & Lease

> **Area:** Operations · **Source:** [docs/runbooks/worktree-lifecycle.md](https://github.com/hvantoan/vtx/blob/main/docs/runbooks/worktree-lifecycle.md)

## Overview

The worktree service (VTX-4, migration `00005_worktrees.sql`) gives every run a
private git worktree on a private branch, and owns the run lease that fences
concurrent workers. It is the expected caller surface for the scheduler (VTX-5)
and the execution environment for the agent runtime (VTX-7).

Ownership is split deliberately:

| Component | Owns |
|---|---|
| VTX-3 (registry) | `task_runs` rows, `task_runs.lease_*` columns, `task_runs.branch`, the run state machine |
| VTX-4 (this service) | `worktrees` table, all writes to `task_runs.lease_*`, worktree directory lifecycle, repository cache |
| VTX-5 (scheduler) | Admission and scheduling — the expected caller of allocate/release |
| VTX-7 (agent runtime) | Execution inside the allocated path and branch |

Key invariants:

- **Lease fencing.** `AllocateWorktree` increments `task_runs.lease_epoch` and
  sets `lease_owner` / `lease_expires_at` in the *same transaction* that inserts
  the worktree row. Any holder of an older epoch is stale and must stop.
- **Idempotency on `run_id`.** `worktrees.run_id` is `UNIQUE`; a retried
  allocation returns the existing row with `existing=true` instead of creating a
  second tree.
- **Deterministic paths.** A worktree lives at `<WORKTREE_ROOT>/<run_id>`, so
  crash-orphan directories can be identified by reconciliation.
- **Repo identity is stored once.** The repo URL is bound on the first
  allocation (`SetRegistryTaskRepoURL`, NULL-guarded) and reused afterwards.
  `UpsertRegistryTask` COALESCEs `repo_url` so an unaware caller never erases it.
- **Dirt is quarantined, never deleted.** Any uncommitted tracked or untracked
  state moves the directory to `WORKTREE_QUARANTINE_ROOT` and marks the row
  `quarantined`. `git worktree remove` runs only on a clean tree; `--force` is
  never used.
- **One active worktree per task** is enforced by the partial unique index
  `idx_worktrees_active_per_task` (mirrors invariant I-03 for runs). It should
  be unreachable through the service because I-03 already caps active runs, but
  it is guarded anyway.

## Prerequisites / Configuration

The service requires PostgreSQL (registry schema) and Temporal. The Temporal
worker must register the activities and the reconcile workflow.

| Env | Default | Meaning |
|---|---|---|
| `WORKTREE_ROOT` | `./var/worktrees` | Parent directory; one child per run |
| `WORKTREE_QUARANTINE_ROOT` | `./var/worktrees-quarantine` | Destination for dirty trees and crash orphans |
| `REPO_CACHE_ROOT` | `./var/repo-cache` | One clone per `repo_url`; worktrees are created from it |
| `WORKTREE_LEASE_TTL` | `2m` | Lease expiry written on acquire |
| `WORKTREE_RECONCILE_INTERVAL` | `5m` | Interval of the `vtx-worktree-reconcile` Temporal schedule |
| `WORKTREE_OWNER` | `worktree-service` | Value written to `task_runs.lease_owner` |

All paths are canonicalized against the configured roots before any filesystem
or git operation (`gitops.CanonicalPath`), so path traversal and symlink escapes
are rejected.

**Platform support:** the backend targets unix (Linux/macOS in CI and
deployment). The repo-cache lock has both `flock` (`internal/gitops/lock_unix.go`)
and `LockFileEx` (`lock_windows.go`) implementations, so `internal/gitops`
compiles everywhere. `internal/agent` process-group supervision (`Setpgid`,
negative-PGID signals) is unix-only by build constraint; a Windows agent
supervisor would need a Job Object port, not a syscall shim.

## Procedure

### 1. Allocate a worktree

Call the activity `AllocateWorktree` from the `preparing` stage, or use HTTP:

```http
POST /api/v1/worktrees/allocate
{ "run_id": "<uuid>", "repo_url": "git@github.com:org/repo.git", "base_ref": "main" }
```

- `repo_url` is optional but **must be supplied on the first allocation for a
  task**; later allocations for the same task reuse the stored value.
- Response is `201` on a new worktree and `200` with `existing=true` when the
  run already owns one. Treat `existing=true` as "a previous attempt owns this
  row", not as an error.
- The response carries `path` and `branch`; VTX-7 runs the agent with
  `cwd = path` on the already-created `branch`.

Read endpoints:

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/v1/worktrees` | List worktrees |
| GET | `/api/v1/worktrees/runs/{run_id}` | Worktree for a run |
| POST | `/api/v1/worktrees/runs/{run_id}/release` | Release (`{reason?}`) |

The HTTP surface is mounted in the `RegistryActorMiddleware` group, so the same
actor-token rules as the registry API apply.

### 2. Keep the lease alive

Schedule `RenewWorktreeLease` on a cadence **shorter than
`WORKTREE_LEASE_TTL`** for the lease to be meaningful. Until VTX-7 wires a
renewal caller, every live lease expires one TTL after allocation, so expiry
cannot distinguish a dead worker from a live one.

### 3. Release on completion

Call `ReleaseWorktree` when the run finishes. A clean tree is removed via
`git worktree remove`; a dirty tree is moved to quarantine and the row flips to
`quarantined`. Uncommitted agent output is therefore never lost silently.
`worktrees` rows are retained after release as history, like
`task_run_events`.

### 4. Reconciliation

`ReconcileWorktrees` runs in two ways: once at worker boot, and on the Temporal
schedule `vtx-worktree-reconcile` every `WORKTREE_RECONCILE_INTERVAL`. A pass:

1. reclaims worktrees belonging to **terminal runs**;
2. quarantines crash-orphan directories under `WORKTREE_ROOT`;
3. continues past individual failures (reported in `errors[]`).

Expired leases on **non-terminal** runs are *not* reclaimed yet. This is a
deliberate trade-off: without lease renewal the service cannot prove a worker
is dead, so a dead worker's worktree leaks until the run transitions.

### 5. Handle quarantined directories

Quarantined directories are never auto-deleted. An operator inspects each one
(agent output may be valuable), salvages or discards it, then removes it
manually. Do the same for stale rows only after confirming the run is terminal.

## Verification

1. **Allocation round-trip.** Call allocate twice for the same `run_id`; the
   second call must return `200` with `existing=true` and the same `path`.
2. **Lease written.** Check the run row:

   ```sql
   SELECT lease_epoch, lease_owner, lease_expires_at, branch
   FROM task_runs WHERE run_id = '<run_id>';
   ```

   `lease_epoch` must have advanced and `lease_owner` must equal
   `WORKTREE_OWNER`.
3. **Directory layout.** Confirm `<WORKTREE_ROOT>/<run_id>` exists and is a
   registered worktree (`git -C <REPO_CACHE_ROOT>/<repo> worktree list`).
4. **Reconcile schedule.** Confirm the schedule exists and is running in the
   Temporal UI or via `tctl`. Inspect the worker log for the
   `worktree_reconcile` summary line with its counts.
5. **Release behaviour.** Release a run with an uncommitted file; expect a
   directory under `WORKTREE_QUARANTINE_ROOT` and `status='quarantined'`, never
   a deletion.
6. **Terminal-run reclaim.** Complete/cancel a run, wait one reconcile pass, and
   confirm the worktree row is released and the directory is gone (clean tree)
   or quarantined (dirty tree).

## Troubleshooting / Failure modes

| Symptom | Likely cause | Action |
|---|---|---|
| Allocate blocks for a long time | First `git clone` of a large repo runs inside the allocation transaction, holding a row lock; concurrent same-run callers block behind it | Wait; if latency is visible, move the clone to a pre-stage |
| Allocation returns `200` unexpectedly | Retry of an earlier attempt; `existing=true` | Confirm the returned `path`/`branch`, do not create a second tree |
| Release fails for a valid worktree | Repository cache clone is missing; `git worktree remove` requires it | Restore the clone under `REPO_CACHE_ROOT`, then retry release |
| Dirty tree was not deleted | By design — dirty trees quarantine | Inspect `WORKTREE_QUARANTINE_ROOT`, salvage, delete manually |
| Reconcile `errors[]` non-empty | Per-item failure, e.g. a directory that could not be moved (permissions, mount) | Fix the filesystem issue; the pass already continued, re-run on the next tick |
| Worktree of a dead worker never returns | Its run is non-terminal and no lease renewal exists yet | Transition the run to a terminal state (or cancel it) so reconcile can reclaim |
| Lease expired while the worker is alive | No `RenewWorktreeLease` caller, or renewal slower than `WORKTREE_LEASE_TTL` | Wire/shorten renewal; treat the epoch as authoritative |
| Cannot delete the reconcile schedule | It is created by whichever worker boots first and has no admin surface | Use `tctl` or the Temporal UI |
| Path rejected | Canonicalization detected traversal or a symlink escape | Use paths under the configured roots only |

## Related

- [Home](Home)
- [Architecture](Architecture)
- [Task-Registry](Task-Registry)
- [Scheduler](Scheduler)
- [Agent-Runtime](Agent-Runtime)
- [Execution-Adapters](Execution-Adapters)
- [Retry-Orchestration](Retry-Orchestration)
- [Jira-Master-Poller](Jira-Master-Poller)
