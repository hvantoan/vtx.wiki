# Decisions (ADR log)

> **Sources:** [docs/tech-stack.md](https://github.com/hvantoan/vtx/blob/main/docs/tech-stack.md) · [docs/decisions/](https://github.com/hvantoan/vtx/tree/main/docs/decisions)

Technical ADRs 0001–0005 are summarized below; the product-level decision on UI-first configuration is recorded in full.

---

## ADR index

| ADR | Decision | Status |
|---|---|---|
| ADR-0001 | Goose for database migrations | Accepted |
| ADR-0002 | Go standard library `log/slog` | Accepted |
| ADR-0003 | Chi router for HTTP transport | Accepted |
| ADR-0004 | NDJSON framing for agent IPC | Accepted |
| ADR-0005 | Go module isolation without `go.work` | Accepted |
| DEC-2026-10-15 | UI-first configuration for Dev/BA personas | Accepted |

Details for ADR-0001…0005 are in [Tech Stack](Tech-Stack#architecture-decision-records-summary).

---

## UI-first configuration — target personas Dev & BA

**Date:** 2026-10-15 · **Status:** Accepted · **Epic:** VTX-1
**Source:** [docs/decisions/2026-10-15-ui-first-configuration.md](https://github.com/hvantoan/vtx/blob/main/docs/decisions/2026-10-15-ui-first-configuration.md)

### Context

VTX-2 (Jira webhook intake) shipped with environment-variable configuration. The platform's target users are **Dev and BA personas** — strong analysts, not infrastructure engineers.

### Decision

All **business-facing configuration** must be manageable through the UI, not via environment variables, `.env` files, or shell access.

### Rationale

Users operate at the requirement/pipeline level: project allowlists, status mappings ("which Jira status triggers intake"), webhook registration, retry/schedule policies, preview/QA settings. Requiring them to edit `.env`, restart containers, or rotate secrets via `docker compose` blocks adoption and invites misconfiguration of a security-sensitive pipeline.

Environment variables remain correct for **deploy-time infrastructure secrets** (DB credentials, `GATEWAY_INTERNAL_AUTH_TOKEN`, API tokens) — set once by the deployer, never touched by Dev/BA operators.

### Scope split

| Layer | Mechanism | Owner |
|---|---|---|
| Business config (project allowlist, status ID mappings, pipeline policies, JQL filters, thresholds) | Admin/Settings UI backed by a `platform_config` table + REST API | Dev/BA operator |
| Deploy-time infra secrets (DB URL, internal tokens, Jira API token) | Environment / secret store | Deployer (one-time) |

### Consequences

1. VTX-13 (Operations Dashboard) absorbs a Settings/Configuration surface: config CRUD, validation, masked secret display, audit trail.
2. `platform_config` (key-value, versioned) and `GET/PUT /api/v1/config/*` become required scope. Environment values act as bootstrap defaults; UI-managed rows override at runtime.
3. VTX-2 env wiring (`JIRA_PROJECT_ALLOWLIST`, `JIRA_READY_TO_DEV_STATUS_ID`, webhook secrets) stays valid for MVP but should move behind UI management; status-ID verification and secret rotation become guided UI flows.
4. Config changes are auditable (who/when/what) and should not require a container restart where avoidable.

---

## Related

- [Home](Home)
- [Tech Stack](Tech-Stack)
- [Dashboard](Dashboard)
- [Jira Webhook Intake](Jira-Webhook-Intake)
