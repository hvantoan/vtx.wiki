# Jira Master Poller (MCP)

> **Area:** Operations · **Source:** [docs/runbooks/jira-master-poller.md](https://github.com/hvantoan/vtx/blob/main/docs/runbooks/jira-master-poller.md)

## Overview

The master poller is the deterministic intake for tickets in `Ready To
Develope`. It replaces the LLM-per-tick Jira polling used by the Orca automation
(`jira-ready-cook-automation.md`) with a fixed, inspectable loop.

Every `VTX_JIRA_POLL_INTERVAL_MS` (default **30 minutes**) the poller:

1. queries Jira through the `vtx-jira` MCP server (`mcp-atlassian`, stdio);
2. compares each issue's version (`statuscategorychangedate`, else `updated`)
   with the cursor in `var/master/jira-state.json`;
3. appends newly discovered or changed issues to `var/master/jira-queue.jsonl`
   as JSON lines, one `{discoveredAt, version, issue}` per entry;
4. advances the cursor.

No LLM is involved in polling. The LLM/orchestration phase consumes the queue
later (see `vtx-orchestrator-extension.md` §3).

## Prerequisites / Configuration

| Path | Purpose |
|---|---|
| `.pi/mcp.json` | MCP server config (`vtx-jira`). Gitignored — holds credentials. |
| `var/master/jira-state.json` | Seen cursor: `key -> {version, summary, status, firstSeenAt, lastSeenAt}`. |
| `var/master/jira-queue.jsonl` | Append-only handoff queue. `var/` is gitignored. |

The MCP server must be reachable and the Jira credentials in `.pi/mcp.json`
valid; a one-shot poll is the health check for both.

| Variable | Default | Meaning |
|---|---|---|
| `VTX_JIRA_POLL_INTERVAL_MS` | `1800000` (30 min) | Tick interval, clamped to `[1000, 24h]` |
| `VTX_JIRA_PAGE_SIZE` | `50` | Page size, clamped to `[1, 50]` (MCP limit) |
| `VTX_JIRA_JQL` | `project = VTX AND status = "Ready To Develope" ORDER BY updated ASC` | Selection query |
| `VTX_MASTER_STATE_DIR` | `<repo>/var/master` | Cursor + queue directory |
| `VTX_JIRA_MCP_CONFIG` | `<repo>/.pi/mcp.json` | MCP config path |
| `VTX_JIRA_MCP_SERVER` | `vtx-jira` | Server key inside `mcpServers` |
| `VTX_MASTER_BASELINE` | `1` | `0` disables baseline-first-run |

**Durability contract.** State is written atomically (temp file + rename). The
queue is appended **before** the cursor is saved, so a crash in between re-emits
entries rather than losing them: delivery is at-least-once, and downstream
intake must be idempotent.

## Procedure

### 1. Health-check with a one-shot poll

```bash
make master-once
```

This performs exactly one tick and is also the check that MCP and the Jira
credentials work. Inspect the emitted `jira_poll` line before scheduling
anything.

### 2. Run the loop

```bash
make master
```

Runs in the foreground (Ctrl-C to stop). The loop ticks immediately on start,
then every interval. If a tick is still running when the next fires, the new
tick is skipped and logged as `jira_poll_overlap`.

### 3. Install as a service

```bash
sudo bash infra/scripts/install-jira-master.sh
journalctl -u vtx-jira-master.service -f
```

The systemd unit restarts automatically and runs as the repo owner with
`NoNewPrivileges=true` and `PrivateTmp=true`.

### 4. Respect the first-run baseline

On the first tick `baselineDone=false`: all currently matching issues are
recorded as seen and **nothing is queued**. This prevents pre-existing tickets
from being auto-dispatched after installation.

| Goal | Action |
|---|---|
| Keep baseline behaviour | Leave `VTX_MASTER_BASELINE=1` (default) |
| Queue everything on first run | Set `VTX_MASTER_BASELINE=0` before the first tick |
| Re-baseline later | Stop the poller, delete `var/master/jira-state.json`, restart |

Deleting only the state file keeps the older queue entries; treat them as
already delivered at-least-once events.

## Verification

1. **One-shot exits cleanly** and logs `jira_poll` with `fetched`, `queued`,
   `skipped`, and `jql` fields.
2. **State file exists** at `var/master/jira-state.json` and contains one entry
   per issue seen, with `lastSeenAt` advancing between ticks.
3. **Queue is append-only JSONL** at `var/master/jira-queue.jsonl`; each line
   parses as `{discoveredAt, version, issue}`.
4. **Version filter works.** Touch a VTX issue in `Ready To Develope`; after the
   next tick exactly one new queue line appears. Without a change, `queued` is
   zero.
5. **Service health:**

   ```bash
   systemctl status vtx-jira-master.service
   journalctl -u vtx-jira-master.service -n 50
   ```

   Expect `jira_master_start` once, then periodic `jira_poll` lines.

## Troubleshooting / Failure modes

All output is one JSON object per line. Use these names to filter:

| Log line | Meaning | Action |
|---|---|---|
| `jira_master_start` | Config summary (no secrets) | Confirm interval, JQL, state dir, MCP server |
| `jira_poll_baseline` | First tick; `fetched` / `marked` | Expected once; nothing is queued |
| `jira_poll` | Normal tick; `fetched` / `queued` / `skipped` / `jql` | Compare `fetched` vs `queued` when intake looks idle |
| `jira_poll_overlap` | Previous tick still running; this one skipped | Normal under slow Jira/MCP; lower the interval or investigate latency |
| `jira_poll_error` | Tick failed; the loop keeps running | Inspect the error, fix MCP/Jira, wait for the next tick |
| `jira_master_fatal` | Start-up failure (bad config or MCP connect) | Process exits non-zero; fix config before systemd restarts |
| `jira_master_stop` | SIGINT/SIGTERM cleanup | Expected on stop/restart |

Common situations:

- **Nothing queued after install** — baseline behaviour; see step 4.
- **Repeated `jira_poll_error`** — check the MCP server config path, the
  `vtx-jira` key, and token validity.
- **Duplicate queue entries** — expected after a crash between queue append and
  cursor save; downstream intake must be idempotent.
- **Tickets missed** — confirm `VTX_JIRA_JQL` still matches the status name
  exactly and page size was not capped below the result count.
- **Service flapping** — `jira_master_fatal` exits non-zero; systemd restarts it,
  so the journal shows a repeating start/fatal cycle.

## Security

`.pi/mcp.json` contains a plaintext Jira API token and is gitignored. It is
tracked as risk `OD-ORCH-05`, pending a move to a secret store plus rotation.
The poller never logs the token; the systemd unit runs as the repo owner with
`NoNewPrivileges=true` and `PrivateTmp=true`.

## Related

- [Home](Home)
- [Orchestrator-Extension](Orchestrator-Extension)
- [Jira-Webhook-Intake](Jira-Webhook-Intake)
- [Task-Registry](Task-Registry)
- [Scheduler](Scheduler)
- [Agent-Runtime](Agent-Runtime)
