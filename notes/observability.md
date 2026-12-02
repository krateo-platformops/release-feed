## 3.1.140 — 2026-12-02

## 3.1.140

### Alerts

**`sre-rbac-denied-burst` now counts only user-driven denials.** Previously the alert fired on snowplow's own background warm-up and identity-refresh requests, which legitimately lack access and are not actionable. A `work_origin = 'customer'` filter restricts the match to customer-originated requests. Over a 7-day window, all 407 previously-matched lines were background traffic — no customer denials were being surfaced.

The attempted addition of a companion `sre-snowplow-sa-denied` alert (tracking 403s via `sa_dial = true`) was withdrawn after the snowplow owner confirmed `sa_dial` indicates endpoint provenance, not who was denied. All related tests, count pins, docs, and render-claim entries were removed.

Both alerts remain at the extended tier; the default render is unchanged from 0.1.74.

### CI

Shared reusable workflows pinned from 2.2.0 (`705b79c738b9`) to 3.5.1 (`5da099340d33`) across all four callers: `release-oci`, `release-notes`, `security`, `lint-docs`.


## 3.1.19 — 2026-10-20

## 3.1.19

### otel-collector-daemonset 0.1.11 — dedicated audit log pipeline and `krateo_audit` table

Audit records (produced by snowplow when `OTEL_LOGS_ENABLED` is set) now flow through their own OpenTelemetry pipeline and land in a separate ClickHouse table rather than sharing the main pod-log pipeline.

**What changed**

- A new `logs/audit` pipeline routes OTLP log input to a dedicated `clickhouse/audit` exporter that creates and writes the `krateo_audit` table.
- `krateo_audit` has a TTL of **8760 h (365 days)**. Previously, audit records would have inherited the shared `otel_logs` TTL of 168 h (7 days).
- The main `logs` pipeline (filelog → clickhouse) is unchanged.
- The `transform` processor — including JWT redaction (`eyJ…` → `<REDACTED-JWT>`) — is carried forward onto the audit pipeline. Trace/span IDs are preserved as columns, so joins to `otel_traces` still work.

**Activation note**

This change is inert until snowplow's `OTEL_LOGS_ENABLED` flag is enabled (a separate snowplow-chart change). No action is required on upgrade unless you are simultaneously enabling that flag.

**Known drift (not fixed here)**

`ops/otel-collectors/daemonset.yaml` (the standalone manual-install values file) has diverged independently; its metrics pipeline lacks the `otlp` receiver that this chart carries.


