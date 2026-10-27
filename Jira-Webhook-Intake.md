# Jira Webhook Intake & Deduplication

> **Area:** Operations · **Source:** [docs/runbooks/jira-webhook-intake.md](https://github.com/hvantoan/vtx/blob/main/docs/runbooks/jira-webhook-intake.md)

## Overview

Jira Cloud webhooks are the entry point for automated work (VTX-2 / SPEC-AUTO-01):

```
Jira Cloud ──HTTPS──▶ gateway (nginx :49443) ──▶ backend (:49080)
  Issue updated      layer 1: path secret          layer 2: internal bearer
  + changelog        map PRIMARY/SECONDARY          GatewayAuthMiddleware
                     rewrite → /api/v1/…            tx: inbox+intent+outbox
```

Three guarantees shape every operational decision:

- **Dedup key:** `(jira_site_id, issue_id, changelog_id, target_status_id)` — one intent per transition, however often Jira redelivers.
- **Single transaction:** an accepted event commits `jira_webhook_inbox` + `execution_intents` + `outbox_events` atomically (`pgx.Tx` via `WithTx`).
- **Retryable failure writes no inbox row.** A 503 leaves the dedup key unclaimed, so redelivery reprocesses cleanly. Ignorable traffic returns 202, because sustained 4xx makes Jira auto-disable the webhook.

## Prerequisites / Configuration

### Verified tenant configuration

| Setting | Value | Verified |
|---|---|---|
| `JIRA_BASE_URL` | `https://vtxsolution.atlassian.net` | 2026-10-15 |
| `JIRA_SITE_ID` | `vtxsolution.atlassian.net` | 2026-10-15 |
| `start_status_ids` (project VTX) | **`10007`** ("Ready To Develope", all issue types) | `GET /rest/api/3/project/VTX/statuses` |

The Jira UI's transition `id=2` for "Ready To Develope" is the **transition** ID,
not the status ID; status IDs here are `10000+`. Re-verify before any status change:

```bash
curl -u "$JIRA_API_EMAIL:$JIRA_API_TOKEN" "$JIRA_BASE_URL/rest/api/3/status"
```

### Intake policy: exactly one source of truth

1. **YAML (production path):** `infra/compose/config/jira.yaml`, mounted as
   `JIRA_CONFIG_PATH=/etc/vtx/jira.yaml`. Startup validation is strict and
   fail-closed: unparseable file, unknown keys, empty projects, or
   empty/duplicate/non-numeric `start_status_ids` are fatal.
2. **Legacy env (migration window only):** `JIRA_PROJECT_ALLOWLIST` x
   `JIRA_READY_TO_DEV_STATUS_ID`, valid only while `JIRA_CONFIG_PATH` is unset;
   setting both is a startup error.

Local stack: `cp .env.example .env`, `infra/compose/nginx/gen_certs.sh`,
`make compose-up`; E2E matrix: `./infra/scripts/test-jira-webhook.sh`.

## Procedure

### 1. Configure the Jira webhook

1. Open **System → Webhooks** in Jira Administration (availability on the Free
   plan varies by tenant — confirm first).
2. Create a webhook: **URL**
   `https://<public-host>/webhooks/<WEBHOOK_PATH_SECRET_PRIMARY>/jira`, event
   `Issue updated` (with changelog), JQL `project = VTX`.
3. Add no custom headers — auth is the URL path secret (layer 1) plus the
   gateway-injected internal token (layer 2).

### 2. Migrate env → YAML (production rollout order)

1. Write `jira.yaml` with resolved `start_status_ids`, verified against the
   tenant as shown above.
2. Deploy with `JIRA_CONFIG_PATH` set **and** the legacy keys removed in the
   same release; dual control aborts startup if both are present.
3. First healthy boot logs
   `jira intake config source=yaml projects=[...] status_ids=[...]`.
4. Rollback = revert to the previous release (env keys restored).

### 3. Rotate secrets (overlap, never reverse the order)

1. Set `WEBHOOK_PATH_SECRET_SECONDARY=<new-secret>` in `.env`.
2. `make compose-up` — the gateway accepts **both** secrets.
3. Update the webhook URL in Jira Admin to the new secret path.
4. Confirm deliveries on the new path (`outcome='accepted'`, masked access log).
5. Clear `SECONDARY`, promote `PRIMARY` to the new value, `make compose-up`.
   Only now is the old secret retired — zero delivery loss.

Apply the same overlap to `GATEWAY_INTERNAL_AUTH_TOKEN`: backend accepts the new
token first, then update gateway env, then restart the gateway.

### 4. Deploy to production

```bash
docker compose --env-file .env \
  -f infra/compose/docker-compose.yml \
  -f infra/compose/docker-compose.prod.yml up -d
```

The overlay removes every host port except the gateway's 49443; the backend
bearer token is a credential, not a boundary, so publishing 49080 bypasses layer-1 validation.

## Verification

1. **Only the gateway is published.**

   ```bash
   docker compose --env-file .env -f infra/compose/docker-compose.yml \
     -f infra/compose/docker-compose.prod.yml config | grep -A2 'ports:'
   # expected: only gateway publishes 49443 -> 443

   curl -s http://localhost:49080/api/v1/integrations/jira/webhooks
   # expected: connection refused
   ```

2. **Delivery succeeds.** Move a VTX issue to "Ready To Develope"; Jira records
   a successful delivery and the backend returns 202 `accepted`.
3. **Dedup and rows.** Replay the delivery (expect 200 `duplicate` with the
   existing `intent_id`), then confirm one `jira_webhook_inbox` row, one
   `webhook_receipts` row per request, and exactly one unpublished
   `execution_intent.created.v1` outbox row.

### Response / disposition map

| HTTP | disposition | meaning |
|---|---|---|
| 202 | `accepted` | intent + outbox committed |
| 200 | `duplicate` | same transition redelivered; returns existing `intent_id` |
| 202 | `ignored_stale` | Jira re-fetch: issue no longer in a start status |
| 202 | `ignored_scope` | non-status event, project not configured, missing changelog, or authoritative identity mismatch (forged payload) |
| 422 | `invalid_transition` | target is not a configured `start_status_id`; receipt only, no inbox row or intent |
| 400 | — | wrong Content-Type or malformed JSON |
| 401 | — | missing/invalid internal token |
| 413 | — | payload > 256 KiB |
| 503 | — | Jira API or DB transient failure; Jira redelivers |

## Troubleshooting / Failure modes

| Symptom | Cause | Recovery |
|---|---|---|
| 403 at gateway | wrong/stale path secret | compare the Jira webhook URL with `WEBHOOK_PATH_SECRET_PRIMARY` |
| 401 from backend | gateway/backend env mismatch | `GATEWAY_INTERNAL_AUTH_TOKEN` must match in both |
| Sustained 503 | Jira API or database down | Jira auto-redelivers; fix upstream; no manual replay |
| `startup fail: GATEWAY_INTERNAL_AUTH_TOKEN …` | token unset or equal to `API_AUTH_TOKEN` | set a distinct high-entropy token |
| Duplicate intents for one transition | impossible via the unique index — suspect `changelog_id` reuse | inspect `jira_webhook_inbox` rows |

### Outbox contract (for VTX-3 consumers)

Every accepted transition publishes exactly one row:

- `event_type` = `execution_intent.created.v1`; `intent_id` → `execution_intents.intent_id` with `status='pending'`.
- `payload` JSONB: `event_id`, `intent_id`, `issue_id`, `issue_key`, `jira_site_id`, `changelog_id`, `target_status_id`, `occurred_at`, `occurred_at_source`, `correlation_id`. `occurred_at` is RFC3339 UTC (envelope timestamp, else `received_at`; the source is recorded). `changelog_id` is the Jira `changelog.id`, not a workflow transition ID. No credentials or raw body are stored.

`published_at IS NULL` marks undelivered events (`idx_outbox_events_unpublished`); a consumer polls, publishes, then stamps it.

### Audit receipts and retention

Every authenticated request appends a `webhook_receipts` row (outcome,
`reason_code`, `request_id`, `payload_hash`, plus `issue_key` when the envelope
parsed), including malformed bodies and wrong-target transitions. Writes are
best-effort: a failure logs an error but never changes the response. 401/403
requests are rejected by `GatewayAuthMiddleware` before the handler and write
nothing.

`ignored_scope`, `invalid_transition`, and `rejected` rows older than 7 days are
deleted by a 6-hour ticker in `cmd/api`; `accepted`, `duplicate`,
`ignored_stale`, `failed_retryable`, and all `jira_webhook_inbox` rows are kept
as the audit record.

### Secret hygiene

- The path secret lives only in the nginx `map`; `rewrite … break` strips it
  before proxying, and access logs emit `$masked_uri` (`/webhooks/***/jira`).
- `GATEWAY_INTERNAL_AUTH_TOKEN` is gateway-injected, never client-supplied, and
  asserted distinct from `API_AUTH_TOKEN` at startup.
- `infra/compose/nginx/certs/` is gitignored; `check-boundaries.sh` greps all
  `PRIVATE KEY` PEM forms.

## Related

- [Home](Home)
- [Architecture](Architecture)
- [Task-Registry](Task-Registry)
- [Jira-Master-Poller](Jira-Master-Poller)
- [Scheduler](Scheduler)
- [Decisions](Decisions)
