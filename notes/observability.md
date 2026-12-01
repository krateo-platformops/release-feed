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


