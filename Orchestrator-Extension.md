# Orchestrator Extension — Pi-Native Run Driver

> **Milestone:** VTX-ORCH · **Status:** Design spec for review; supersedes the fixed `RunExecutionWorkflow` Temporal chain · **Source:** [docs/design/vtx-orchestrator-extension.md](https://github.com/hvantoan/vtx/blob/main/docs/design/vtx-orchestrator-extension.md)

## Overview

The implemented pipeline stops being automatic after `preparing`. The Go state machine defines `coding → verifying → qa → quality_gate → pr_draft → completed`, and every downstream service exists behind a clean seam (`VerificationService.VerifyRun`, `qa.Service.LaunchSession/SubmitVerdict`, `gate.Evaluate`, `PRService.OpenDraftPR`) — but **no component drives the chain**:

- No workflow or activity transitions a run past `coding` (no `ExecutionWorkflow` exists).
- `qa.Service.Runner` is never assigned, so QA fails closed.
- `WorktreeActivities.RenewWorktreeLease` has no caller, so a long coding run loses its lease.

Instead of building a new deterministic Temporal driver, **decision A1** makes Pi's own orchestration the driver. Pi v1.4.0 ships native delegation (the `subagent` example: specialist `.md` agents spawned as isolated `pi` subprocesses in single/parallel/chain modes) and a lifecycle-hook extension system. One VTX Pi **extension** wires that orchestration into the existing Go services and enforces VTX invariants from inside the agent loop.

**Guiding principle — "AI decides, deterministic rails enforce."** The orchestrator chooses *which* tool to call and *with what arguments*; it can never forge evidence, self-approve a gate, bypass QA independence, or exceed admission/budget. Those stay owned by the Go spine and are re-checked by fail-closed hooks.

## Goals and Non-goals

**Goals:** drive a run end-to-end (`preparing → … → completed`) with Pi-native planning and delegation; reuse existing Go services unchanged, adding only a thin tool server; preserve gate-not-LLM-alone, QA independence + exact SHA, lease fencing, admission ≤3, bounded retry, and linked audit; operate **headless** (`--mode json`, no TTY/UI).

**Non-goals:** auto-merge or deploy (FR-PR-001 keeps Draft-PR only); replacing scheduler/admission, worktree lifecycle, or outbox/DLQ (A1 consumes them); building a new agent framework (Pi is the framework); backward retry edges (D-11.2 in VTX-11 — the state machine stays a DAG).

## Architecture

```mermaid
flowchart LR
    SPEC[Clear spec from Jira / VTX-6] --> ORCH[Orchestrator Pi session --mode json]
    ORCH -->|native subagent| CODER[vtx-coder]
    ORCH -->|native subagent| QA[vtx-qa]
    ORCH -->|native subagent| REV[vtx-reviewer]
    ORCH -->|unix socket, JSON lines| SPINE[Go spine tool server]
    SPINE --> SVC[VerifyRun · QA · gate.Evaluate · OpenDraftPR · TransitionRun · RenewLease]
    SPINE --> DB[(PostgreSQL)]
    DB --> SSE[SSE dashboard]
```

Two channels, deliberately separate:

1. **Delegation channel** — orchestrator → specialist `pi` subprocesses via the native `subagent` tool, with isolated context windows and worktree-scoped cwd.
2. **Authority channel** — extension → Go spine tool server (unix socket) → existing services → Postgres. All state transitions, gate decisions, lease renewals, and PR creation flow here and **only** here; the orchestrator never talks to Postgres or GitHub directly and holds no credentials for them.

## Design

### Specialist agents (`.pi/agents/*.md`)

Project-local definitions discovered by Pi's agent loader (frontmatter `name`, `description`, `tools`, `model`, `systemPrompt`) and invoked through `subagent` single/parallel/chain modes.

| Agent | Profile | Tool allowlist | Role |
|---|---|---|---|
| `vtx-coder` | coding | read, edit, write, bash, grep, find, ls | Implements the spec in the run worktree; commits. Maps to `AgentWorkSpec.Profile="coding"`. |
| `vtx-qa` | qa (read-only) | read, grep, find, ls, bash (test-only) | Independently evaluates the exact commit SHA + test evidence; MUST NOT commit or push. Maps to `Profile="qa"`, `ReadOnly=true`. |
| `vtx-reviewer` | review | read, grep, find | Optional static/security review feeding gate evidence. |

Delegation chain (`.pi/prompts/vtx-run.md`): `vtx-coder → commit SHA → vtx-qa → verdict → gate → open_pr`. Concurrency is capped by the spine's `MaxAdmissionSlots = 3`, and `subagent`'s own `MAX_CONCURRENCY` is set to match so the agent cannot outrun admission.

QA independence is enforced twice: `vtx-qa` runs in a separate `pi` process with its own session id, and `qa.Service.LaunchSession` already rejects a QA session equal to the coding session (`ErrQASessionNotUnique`) or a SHA mismatch (`ErrQASHAMismatch`).

### Extension tools (`vtx-orchestrator.ts`)

Registered with `pi.registerTool`, typed `parameters` via TypeBox, `outputSchema` + `structuredContent` for evidence. Each tool is a thin RPC to the spine; the service decides, not the agent.

| Tool | Exposure | Annotations | Backing call | Rail |
|---|---|---|---|---|
| `vtx_plan` | `direct` | readOnly | `RegistryService` metadata + outbox event | Persists the task DAG; emits SSE |
| native `subagent` | `model-only` (Pi) | — | Foreground `pi` child | `tool_call` gate: agent allowlist, delegation budget, lease, cwd/scope pinned; `workflow`/`chain`/`tasks`/`async`/`model` overrides refused |
| `vtx_verify` | `direct` | readOnly | `VerificationService.VerifyRun` | Evidence row required |
| `vtx_qa` | `direct` | readOnly | `qa.LaunchSession` / `SubmitVerdict` | QA ≠ coding, exact SHA |
| `vtx_gate` | `direct` | readOnly | `gate.Evaluate` | Reads DB evidence; agent input cannot set PASS |
| `vtx_open_pr` | `direct` | `destructiveHint` | `PRService.OpenDraftPR` | Refuses unless gate PASS (already enforced by the service) |
| `vtx_advance` | `direct` | — | `RegistryService.TransitionRun` | Version CAS + lease epoch fence |
| `vtx_block` / `vtx_escalate` | `direct` | — | `TransitionRun(block)` + operator event | Audit actor/reason/correlation |

`vtx_gate` and `vtx_open_pr` take **no verdict argument**; they pass `run_id` and the spine recomputes the decision from committed evidence. This is the concrete realization of FR-QA-002.

### Lifecycle hooks (`pi.on`)

| Hook | Purpose | Fail behavior |
|---|---|---|
| `session_start` | Open the spine socket, register the run, fetch spec/context, start heartbeat → `RenewLease` | Spine unreachable ⇒ do not proceed (fail closed) |
| `session_shutdown` | Idempotent socket close, final evidence flush, stop heartbeat | Must converge across cancel/reload/exit |
| `before_agent_start` | Inject spec + acceptance criteria into `systemPromptOptions`; set active tools per stage | Preserve fields it does not own |
| `tool_call` | Authorize every tool: allowlist, budget, lease-held precondition, spine reachability; rewrite the native `subagent` input to pin cwd/agent scope and force foreground | Block `{block:true, reason}` on any failed check; handler failure blocks |
| `turn_end` / `agent_before_settle` | Budget and stop-condition guard; cap continuations | Stop continuing; emit `vtx_block` on runaway loops |
| `tool_result` | Redact secrets before persist/sync | — |

Long-lived resources (socket, heartbeat timer) start in `session_start`, **never** in the factory — Pi loads extensions without starting a session in some invocations. Durable non-context state (task DAG, budget counters, delegation ids) uses `pi.appendEntry()`; branch-sensitive state is rebuilt from `ctx.sessionManager.getBranch()` on start. Evidence for the dashboard returns as tool `structuredContent` and is pushed to the spine, which owns persistence.

### Go spine tool server

New internal server exposing existing services over a unix socket (JSON lines), consumed only by the extension. It adds **no business logic** — authenticate, decode, call the service, return a structured result — and reuses the existing `QA_AGENT_AUTH_TOKEN`-style auth pattern.

```
internal/orchestration/spineserver/   (new)
  server.go   — unix-socket listener, request routing, auth, redaction
  tools.go    — one handler per vtx_* tool → existing service call
cmd/worker/spine.go                   — `worker spine` process mode (Postgres-only; no Temporal)
```

Handlers map 1:1 to services already constructed in `cmd/api/main.go` (`WithQuality`, `WithPullRequests`), exposed on a socket instead of HTTP. Where a service needs a lease epoch or version, the extension passes what the spine gave it at `session_start` and the service re-validates via CAS. The `worker spine` mode follows the "one process boundary per mode" rule and is independent of Temporal availability.

### Spec contract

Produced by VTX-6 `requirement.Service` and injected via `before_agent_start`:

```yaml
run_id: <uuid>
goal: <one-line objective>
acceptance_criteria: [<criterion>, ...]   # QA verifies against the exact SHA
repo: { url, base_ref, worktree_path }
test_baseline: <command(s) + expected>
allowed_tools: [vtx_plan, vtx_verify, vtx_qa, vtx_gate, vtx_open_pr, vtx_advance, vtx_block]
delegation: { agents: [vtx-coder, vtx-qa, vtx-reviewer], max_parallel: 3, qa_independent: true }
budget: { max_turns: N, max_tokens: M, wall_clock_ms: T, max_delegations: K }
stop_conditions: [gate_pass_and_pr_open, budget_exhausted, blocked, no_progress]
lease: { owner, epoch, expires_at, renew_interval_ms }
```

`max_parallel` equals `MaxAdmissionSlots`; `qa_independent` is an invariant, not negotiable by the spec. Spec content originating from Jira is **untrusted input**.

### Transport

Unix domain socket (path via env, mirroring `HERDR_SOCKET_PATH`), newline-delimited JSON. Request `{ id, tool, run_id, lease_epoch, args }`; response `{ id, ok, structuredContent | error }`. The extension initiates only; the spine never does. Heartbeat is an extension-side timer calling `RenewLease`; socket EOF or heartbeat loss makes the spine mark the session crashed and the run goes `retry_wait`/`failed` via policy — never silently `completed`.

### Mapping to Pi ExtensionAPI

Grounded in Pi v1.4.0: `registerTool(ToolDefinition)` with TypeBox `parameters`, `outputSchema`, and `structuredContent`; `exposure:"model-only"` with `reachesTools`/`prepareLoadout`; `examples/extensions/subagent` plus `.pi/agents/*.md` frontmatter; `before_agent_start` and `setActiveTools`; `tool_call` returning `{block, reason}` (handler failure blocks, per `permission-gate.ts`); `session_start`/`session_shutdown`/`ctx.shutdown()`; `appendEntry`/`getBranch`; `tool_result` redaction.

## Invariant coverage

| SRS ID | How A1 preserves it |
|---|---|
| FR-QA-001 / FR-QA-002 / FR-QA-003 | Separate `vtx-qa` subprocess plus unchanged identity/SHA checks; `vtx_gate` takes no verdict and `gate.Evaluate` reads committed evidence; `vtx_open_pr` re-reads gate state. |
| FR-PR-001 | `OpenDraftPR` refuses before any GitHub call unless the gate passes; no auto-merge or deploy. |
| FR-SCH-001 / FR-SCH-002 / FR-SCH-003 / FR-SCH-004 | `MaxAdmissionSlots` in the spine; every mutating RPC carries `lease_epoch` and CAS re-validates (stale ⇒ discard + kill session); `subagent` cwd is pinned to the allocated worktree; reconcile stays in VTX-4. |
| FR-AGT-001/002/003, FR-ERR-001 | Reuses VTX-7 supervisor/adapters; `test_double=true` cannot satisfy real-agent acceptance; zero in-band retry per attempt, budget owned by VTX-11. |
| NFR-AUD/REL/SEC-001 | Evidence synced through the spine (single writer); `tool_result` redaction; socket EOF ⇒ crashed session; extension holds no DB/GitHub credentials; all gates fail closed. |

## Operational notes / Failure handling

### Headless constraint (critical)

VTX invokes Pi as `pi --mode json -p --no-session <prompt>`. In JSON/print mode `ctx.hasUI === false` and there is **no** `ctx.ui.confirm`:

- The orchestrator session must **drop `--no-session`** (it needs a persistent session for the task DAG) — a new adapter/profile, not the specialist coding adapter.
- All authorization is programmatic and fail-closed; the `permission-gate.ts` UI-confirm pattern is unusable. Dangerous tools (`vtx_open_pr`) are gated by spine state, not a human prompt; operators act through the existing dashboard/operator API.
- The native `subagent` child keeps `--mode json` and does not load the orchestrator extension, so it never reaches the spine. Pi 0.83 registers `subagent` with `model-only` exposure, which `ctx.executeTool()` cannot call — a wrapper is impossible, so the model calls `subagent` directly and the `tool_call` gate rewrites it.

### Security and trust

- **Extension = full OS permissions in-process; project-local agents are repo-controlled prompts.** Load `vtx-orchestrator.ts` only from the repo; `.pi/agents/*.md` can instruct read/bash, so they live in-repo under review with minimal profile allowlists (`vtx-qa` read-only).
- **Untrusted spec/Jira content ⇒ prompt injection.** Acceptance criteria and issue text are data, not instructions. Mitigations: fixed tool allowlist, `tool_call` gate, spine-side authorization, no credentials in agent env, and gate/PR decisions recomputed from evidence — an injected "approve" cannot pass.
- **Secrets.** Child env is limited to allowlisted names, values are never serialized, and `tool_result` redaction runs before persistence. **Known exposure:** `.pi/.mcp.json` holds a plaintext Jira API token (gitignored, not committed) — move it to an env/secret store and rotate (OD-ORCH-05).

### Failure modes

| Failure | Detection | Response |
|---|---|---|
| Runaway delegation/loop | `turn_end`/`agent_before_settle` budget guard (turns/tokens/wall-clock/delegations) | Stop continuing; `vtx_block` + escalate |
| Spine unreachable | socket connect/EOF, RPC error | Fail closed: block the tool, mark session crashed, policy → `retry_wait`/`failed` |
| Lease lost mid-run | `RenewLease` returns `ErrStaleEpoch`/`ErrWorktreeLeaseLost` | Discard attempt, kill session group (`lease_lost`), apply no side effects |
| QA session == coding session | `ErrQASessionNotUnique` | Reject; re-delegate to a fresh QA subprocess |
| SHA drift after QA | `ErrQASHAMismatch` | Invalidate evidence; gate cannot PASS |
| Agent claims success without a commit | Spine captures SHA via `gitops.Git.HeadSHA` | No SHA ⇒ no advance; retry/fail |

## Rollout phases

- **Phase 0 — Grounding (this doc).** Confirm A1, ExtensionAPI signatures, spine seams. *(done)*
- **Phase 1 — Spine tool server.** `internal/orchestration/spineserver` + `worker spine` mode over a unix socket; auth, redaction, one test per handler; driven by a test client.
- **Phase 2 — Extension skeleton.** Socket lifecycle, all `vtx_*` tools, fail-closed `tool_call` gate, spec injection; headless verified.
- **Phase 3 — Specialist agents + delegation.** `.pi/agents/{vtx-coder,vtx-qa,vtx-reviewer}.md`, `.pi/prompts/vtx-run.md`, `subagent` wiring, lease heartbeat.
- **Phase 4 — Budget/guardrails + evidence→SSE→dashboard.** Stop conditions, redaction, plan/delegation surfaced in the cockpit.
- **Phase 5 — E2E evidence.** E2E-01/03/04/05/06/07 against a real `pi` orchestrator; anything not verifiable is reported BLOCKED/NOT VERIFIED, never auto-PASS. Every phase ends with `make test-boundaries vet typecheck test build` clean.

## Open items

| ID | Question | Recommendation |
|---|---|---|
| OD-ORCH-01 | Transport: unix socket vs internal HTTP | **Unix socket** — herdr precedent, no port/egress, simplest auth via socket perms + token. |
| OD-ORCH-02 | Delegation: Pi `subagent` (spawn `pi`) vs `ctx.executeTool` in-process | **`subagent`** — isolated context windows match per-run isolation. |
| OD-ORCH-03 | Orchestrator location: new `worker orch` mode vs agent-runtime host | Reuse the **agent-runtime host** with a new `orchestrator` adapter/profile (drops `--no-session`). |
| OD-ORCH-04 | Model routing: single model vs orchestrator ≠ specialist models | Optional `registerVirtualModel` / per-agent `model:` frontmatter; decide after Phase 3 cost data. |
| OD-ORCH-05 | Jira token in `.pi/.mcp.json` | Move to env/secret store; **rotate** the exposed token. |
| OD-ORCH-06 | Does the orchestrator write code itself or only delegate? | **Only delegate** — orchestrator plans/gates; `vtx-coder` writes. Keeps cost, latency, and audit clean. |

## Verification plan

- **Unit:** each spine handler against the real service with a fake socket client (auth, redaction, lease-epoch CAS); TS `tool_call` gate, spec injection, headless guard (`ctx.hasUI === false`).
- **Integration / invariant / E2E:** a seeded run `preparing → completed` with a real `pi` (or a labeled double reported NOT VERIFIED); gate cannot PASS without evidence; QA ≠ coding; SHA drift invalidates; admission ≤3; lease loss fences side effects; SRS §9.2 E2E-01/03/04/05/06/07 at a pinned SHA.

## Related

- [Home](Home)
- [Architecture](Architecture)
- [Agent Runtime](Agent-Runtime)
- [Scheduler](Scheduler)
- [Independent QA](Independent-QA)
- [Quality Gate](Quality-Gate)
- [Draft PR](Draft-PR)
- [Dashboard](Dashboard)
- [Worktree Lifecycle](Worktree-Lifecycle)
