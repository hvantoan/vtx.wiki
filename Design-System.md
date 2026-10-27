# Design System

> **Sources:** [DESIGN.md](https://github.com/hvantoan/vtx/blob/main/DESIGN.md) · [docs/design/design-guidelines.md](https://github.com/hvantoan/vtx/blob/main/docs/design/design-guidelines.md) · **Status:** Approved

The cockpit targets operations and orchestration telemetry work: high information density, dark terminal aesthetics, and live data that must not shift layout.

---

## Brand tokens

| Token | Hex | Purpose | Contrast vs background |
|---|---|---|---|
| `--background` | `#0B0F19` | Page background (deep midnight slate) | base |
| `--surface` | `#111827` | Primary card background | elevated |
| `--surface-elevated` | `#1E293B` | Interactive elements, borders, pills | 4.8:1 |
| `--accent` | `#3B82F6` | Primary actions and highlights | 6.2:1 |
| `--success` | `#10B981` | Healthy: 200 OK, ready, succeeded | 7.4:1 |
| `--warning` | `#F59E0B` | Degraded, reconnecting, retrying | 8.1:1 |
| `--destructive` | `#EF4444` | Down, disconnected, failed | 5.5:1 |
| `--text-primary` | `#F8FAFC` | Headings and values | 14.2:1 |
| `--text-secondary` | `#94A3B8` | Labels, timestamps, subtitles | 7.1:1 |

Semantic colours are reserved for status. Never use `--success` or `--destructive` decoratively.

---

## Typography

- **UI and prose:** `-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", sans-serif`
- **Telemetry and code:** `ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace`
- **Tabular figures:** every numeric metric (latency, counts, uptime) uses `tabular-nums` so live polling does not cause layout shift.

---

## Component hierarchy

1. **Top cockpit bar** — sticky header with platform status, environment pill, live poll heartbeat, manual refresh.
2. **Health matrix** — four responsive cards: API liveness, orchestration readiness, worker pools, runtime metrics.
3. **Subsystem probes** — deep-dive cards for PostgreSQL 17 and Temporal Server with latency meters and error disclosure.
4. **Telemetry event stream** — terminal-styled log box with pause/clear controls and auto-scrolling items.
5. **Settings / configuration** (VTX-13) — UI-managed business configuration, per [Decisions](Decisions).

---

## Interaction rules

- Live values must show *measured* state, never hardcoded placeholders (FR-UI-001).
- Connection loss is visible: SSE reconnection shows `--warning`, disconnection `--destructive`.
- Mutating operator actions require an authenticated principal, authorisation, and an audit record (actor, reason, correlation).
- SSE authentication uses a header or session, never a query-string token in production surfaces.

---

## AI-experience (AX) surfaces

| Surface | Location |
|---|---|
| `robots.txt` | `/robots.txt` |
| `sitemap.xml` | `/sitemap.xml` |
| `llms.txt` | `/llms.txt` — machine-readable platform and API index |
| OpenAPI 3.1 | [`contracts/openapi/v1/openapi.yaml`](https://github.com/hvantoan/vtx/blob/main/contracts/openapi/v1/openapi.yaml) |

These expose the platform to agents and crawlers without leaking authenticated data.

---

## Related

- [Home](Home)
- [Dashboard](Dashboard) — VTX-13 operator surface
- [Architecture](Architecture)
