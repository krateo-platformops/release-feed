## 3.1.229 — 2027-01-02

### krateo-observability Chart 0.1.146

The `krateo-observability` chart has been updated to version 0.1.146.

**Audit Page Table Enhancements**
The `krateo_audit_page` view now supports a third set of columns (columns_version 3). The prepared table includes six new fields:
*   Impersonator flag (whether a record names an impersonator of the identity provider)
*   Impersonator name and ID
*   Acting user ID
*   Decision reason
*   Identity provider resource path

The view transitions to the new table structure automatically once populated and checked. Documentation in `docs/audit-page-table.md` describes the column sets and update process.


## 3.1.228 — 2027-01-02

### 3.1.228

### Observability Chart 0.1.145

- The `auditPage.refreshSeconds` configuration value now accepts integers between 10 and 120.
- The `krateo_audit_page` view includes 24 additional columns. Data populates in a secondary table and switches into the main view once daily filling and checks are complete.
- A new `krateo_audit_page_state` view indicates whether the prepared table is ready, its completion timestamp, and the active column set.


## 3.1.227 — 2027-01-02

*   `krateo-otlp-receiver` 0.1.1 now takes certificates from cert-manager.
*   `clickhouse-operator` 0.1.8 has updated rights in the namespaces it watches.
*   `otel-collector-daemonset` 0.1.78 node agent reads kubelet `nodes/stats` and `nodes/pods`.
*   `krateo-observability` 0.1.144 records security log table reads (off by default).
*   `krateo-store-backup` 0.1.10 adds frequent backup sets and checks of earlier copies (off by default).
*   `otel-collector-export` updated to 0.1.11.


## 3.1.226 — 2027-01-01

### Breaking

*   **krateo-portal-rollup 0.1.7**: Existing installations must recreate views and tables and perform a new backfill. The feature is off by default. See `docs/portal-rollups.md`.

### New Features

*   **krateo-otlp-receiver 0.1.0**: New chart available to receive platform telemetry export over HTTP/gRPC with TLS and token. Logs arrivals and optionally stores records to a volume when `store.enabled` is set. Certificate and token are sourced from Secrets.

### Improvements

*   **krateo-observability 0.1.143**: Audit page table and views now accept time ranges, preventing full table reads for day-specific queries. Login snowplow_reader can query `otel_traces_trace_id_ts`.
*   **krateo-llm-usage-writer 0.4.1**: Writer bounds reads on Timestamp and TimestampTime; views accept time ranges.


## 3.1.225 — 2027-01-01

### Breaking

*   Upgrade `otel-collector-daemonset` before updating programs that write `krateo.request.claimed_addresses`. Downgrading below version 0.1.77 requires resetting senders of this field first.
*   Enabling `config.securityLogs` in `otel-collector-daemonset` requires `krateo-observability` 0.1.134 with `securityLogs` enabled.

### Changes

*   **otel-collector-daemonset 0.1.77**: `krateo.request.claimed_addresses` in audit records is shortened similarly to `krateo.request.source_ips`. If there are more than 8 entries, the first 8 and the last remain, with `::/0` representing the others. Non-audit log records no longer keep this field.
*   **otel-collector-daemonset 0.1.76**: Added `config.securityLogs` (off by default). When enabled, the gateway's access log and logs of listed containers are written to a separate table with permitted fields only and addresses as networks. The exact client address is kept on `idp.account.impersonated`. Five audit keys are deleted from log records that are not audit records.
*   **krateo-sse-proxy 0.1.47**: Uses sse-proxy image 1.13.1. `GET /events` compares its time window on both time columns of `otel_logs`.
*   **Authn**: `session.id` is stored as its fingerprint.


## 3.1.224 — 2027-01-01

### Breaking
- Metric alerts configured to open incidents (`opensIncident`) require `alert-provider` version 0.2.110 or later.

### Changes
- **otel-collector-tailsampling 0.1.34**: Pods serve for 40 seconds during shutdown; `terminationGracePeriodSeconds` is 75.
- **krateo-store-backup 0.1.9**: Supports restoring backups created with a shorter retention period.
- **krateo-observability 0.1.142**: Seven default alerts now use `opensIncident`. `sre-platform-part-down` renders one alert per entry in `defaultAlerts.platformParts`.
- **krateo-observability 0.1.141**: Snowplow register alerts updated (`sre-snowplow-memory-full`, `sre-snowplow-watch-quiet`) to match snowplow 1.12.104.
- **otel-collector-daemonset 0.1.75**: Exact client address retained on six additional actions. Seven audit keys removed from non-audit log records.
- **krateo-sse-proxy 0.1.46**: Uses sse-proxy 1.13.0. Optional sign-in check applies to every route accepting a token (disabled by default).


## 3.1.223 — 2027-01-01

### Breaking
- `krateo-audit-worm` verifier pods now use the label `app: <name>-verify`. Update network policies admitting clients to the key service to allow this label.

### Changes
- New alert `sre-export-records-not-delivered` reports undelivered export records or collector startup errors. Requires `otel-collector-export` 0.1.10 or later with `selfTelemetry.endpoint`.
- Seal table schema adds four columns automatically without restart.
- ClickHouse schema Job uses fixed query IDs to prevent concurrent schema changes. Jobs fail if a change runs longer than 10 minutes.
- Runbooks updated for `sre-collector-export-copies-dropped`, `sre-audit-page-table-doubled`, and `sre-audit-page-table-behind`.
- Bumps `krateo-observability` to 0.1.140 and `krateo-audit-worm` to 0.2.12.


## 3.1.222 — 2027-01-01

## Breaking

*   Updated alerts receive a new rule mark (`observability.krateo.io/alert-rule`). If an updated alert is firing during the upgrade, it will open a second incident.

## Changes

*   **OOM Detection:** `sre-pod-oomkilled` reports containers stopped at their memory limit on the first occurrence. This requires `otel-collector-deployment 0.3.41` or later; older versions only count events.
*   **Event Alerts:** Eleven Kubernetes event alerts now judge by when the event was last seen. Old events written again no longer trigger counts.
*   **Audit Alerts:**
    *   `sre-audit-retention-too-short` reports if `krateo_audit` or `krateo_security_logs` deletes rows earlier than set or if the limit cannot be read.
    *   `sre-audit-export-failing` reads additional lines regarding audit records that were given up.
    *   Setting `defaultAlerts.containerLogs` to `false` now renders six additional alerts (including `sre-audit-queue-not-sent` and `sre-collector-losing-data`).
    *   `sre-pod-oomkilled` and the new audit alerts carry the annotation `observability.krateo.io/records: context`.
*   **RBAC Alerts:** `sre-rbac-denied-burst` (extended tier) matches more shapes of refused requests containing `403 Forbidden`, excluding `HTTP error: 403 Forbidden`.
*   **Export Resilience:** During export pod replacement, collectors queue copies in memory (4 MiB per signal) and resend them 1 to 5 seconds apart. Requests are tried for at most 120 seconds. This applies to `otel-collector-daemonset 0.1.74`, `otel-collector-deployment 0.3.42`, and `otel-collector-tailsampling 0.1.33`.
*   **ClickHouse:** The `portal_reader_snowplow` profile writes out two server defaults without requiring a restart.


## 3.1.221 — 2026-12-31

### Breaking

- `auditCollector.resources.limits.memory` default is now 1 GiB.
- Collector pods restart once during upgrade. Update the tail-sampling collector first, then node agents when Ready.
- Before reverting to `otel-collector-daemonset` 0.1.72, remove values: `gatewayLogNamespaces`, `platformNamesOnPushedMetrics`, `jsonOnlyContainers`, `networkPolicy`, and `auditCollector.memory`.

### Changes

- `otel-collector-daemonset` updated to 0.1.73.
- New value `jsonOnlyContainers` (default `[kagent]`). Non-JSON lines are logged with specific error text.
- New values `platformNamesOnPushedMetrics` (default `count`) and `gatewayLogNamespaces`.
- Pushed log rows with timestamps more than five minutes ahead are stored as arrival time. Child mode records without scope default to `otlp`.
- Gateway row and span `method` and `a2a` fields now have limits.
- New audit collector memory settings: `auditCollector.memory.goMemLimit` and `auditCollector.memory.limiterCheckInterval`.
- `networkPolicy.enabled` (default `false`) adds a NetworkPolicy for collectors' OTLP ports.
- Transform statement paths now carry context (e.g., `log.attributes`, `resource.attributes`).


## 3.1.220 — 2026-12-30

### Breaking

*   **otel-collector-export**: Memory limit behavior changed for every installation. `GOMEMLIMIT` is set to 80% of the container limit. The memory limiter checks every second and refuses from 45% usage. Requests are limited to 4 MiB when the queue is in memory.
*   **krateo-audit-worm**: Seal CronJob work volume increased to 16Mi (was 4Mi).

### Changes

*   **otel-collector-export 0.1.10**: Added `delivery.queueStorage` (off by default). Enables StatefulSet with volume per replica for disk-based queue. Includes init container for queue file handling.
*   **otel-collector-export**: Added `selfTelemetry.endpoint` (empty by default). Sends undelivered record counters to a collector writing to the store.
*   **krateo-audit-worm 0.2.11**: Seal table schema extended to support four additional columns. Existing tables will receive columns in a later version. No Deployment restarts required. Do not change `seal.periodDays` or `verify.pin` defaults.


## 3.1.219 — 2026-12-29

### Prerequisites
*   The `sre-assistant-crashed` alert requires `otel-collector-daemonset` version 0.1.73 to report crashes accurately. Restarts are counted without this version.

### New Alerts
*   `sre-assistant-crashed`
*   `sre-authn-sign-in-errors`
*   `sre-check-scripts-namespace-differs`
*   Two nightly review alerts (disabled by default)

### Improvements
*   **Authn Certificate Alerts:** Now evaluate independently of authn's metrics.
*   **Alert Annotations:** Alerts where the rows are not the root cause now indicate this in their annotations.
*   **Audit Page:** The view now displays information from gap records.

### Configuration
*   `charts/krateo-observability/values.yaml` updated to support new alerts and configurations.


## 3.1.218 — 2026-12-29

### Changes
- **krateo-observability 0.1.137**: Alerts now ingest controller error lines, explicitly name the monitored program, and include executable queries.
- **otel-collector-deployment 0.3.41**: Metrics for terminated containers now expose the `k8s.container.status.last_terminated_reason` resource attribute. The collector pod restarts once during this upgrade.


## 3.1.217 — 2026-12-29

### Breaking

*   **krateo-sse-proxy:** The new image `sse-proxy 1.12.1` refuses tokens with an audience unless the audience names this proxy or is listed in the new value `auth.tokenAudiences` (default `[]`). The chart and image must be upgraded together.
*   **otel-collector-daemonset:** The new value `scriptOutput.namespaces` must name `incident-provider`'s `checks.namespace`.

### Changes

*   **krateo-sse-proxy 0.1.45:** `GET /audit` reads outcome and object under current and older names. Includes 0.1.44: `GET /events` supports filtering by `reason` and `involved_object_uid`. Pods restart once; open streams reconnect.
*   **otel-collector-daemonset 0.1.72 / otel-collector-deployment 0.3.40:** Check/repair script output and assistant tool call details now read "(text not stored)" instead of storing text. Gateway proxy console lines are masked and cut at 16384 bytes. `telemetry.source` is deleted from pushed telemetry. Gateway audit record outcomes read the gateway's error fields. Incident-provider reports with reason `ChecksUnknown` read "(text not stored)". Pods restart once on upgrade.

### Fixes

*   **ops/audit-reconcile-join:** Queries read audit outcome and object under current and older names for compatibility.


## 3.1.216 — 2026-12-28

### krateo-audit-worm

The chart is updated to version 0.2.10. Alerts and the query for a head's log line now include the namespace name. No values are added, removed, or renamed, and no restarts are required.


## 3.1.215 — 2026-12-27

### Changes

*   **otel-collector-daemonset** upgraded to 0.1.71 and **otel-collector-deployment** to 0.3.39.
*   Query parameters `session_state`, `session_code`, and `id_token_hint` are now masked in addresses. The `state` parameter is masked only when the text also contains `code=` or `session_state=`.
*   Gateway proxy warnings regarding unreadable answers no longer store the answer text. Time, level, module, and message fields remain.
*   The span `krateo.live.list.dropped` is excluded from span metrics but remains in `otel_traces`.
*   Collector pods restart once during upgrade. No configuration values were added, renamed, or removed.


## 3.1.214 — 2026-12-27

### Breaking

- `clickstack.hyperdx.config.EXTERNAL_API_RATE_LIMIT_MAX` default is now "600". Values must be digits at least "100". Setting this key in `clickstack.hyperdx.deployment.env` is refused. HyperDX restarts once upon upgrade unless the key already held this text.

### New Alerts

Six default alerts added (73 total):

- **Compositions:** `sre-krateo-composition-release-lost` (composition deleted after Helm release gone), `sre-krateo-composition-objects-shared` (object belongs to two Helm releases).
- **Snowplow:** `sre-snowplow-register-filling`, `sre-snowplow-register-full`, `sre-snowplow-object-not-refreshed`, `sre-snowplow-api-server-unreachable`.
- **Jobs:** `sre-job-failed` now reports a Job that a rule of its podFailurePolicy ended.

New alerts are silent without the event, line or metric they read.


## 3.1.213 — 2026-12-27

- Updates `krateo-audit-worm` to 0.2.9: verifier checks that every signed head names the previous one, and comparison log lines include the new field `krateo.audit.compare.server_time_zone`.


## 3.1.212 — 2026-12-27

## 3.1.212

### New Authn Alerts

Two new high-severity alerts are available for authentication services, disabled by default:
- `sre-authn-not-running`: Fires if no authn pod writes the `authn is running` line for 130 minutes while other logs arrive.
- `sre-authn-signing-key-changed`: Fires if the line's `keyThumbprint` changes or pods show different ones for over an hour.

Enable these by setting `defaultAlerts.gates.authnRunningLine: true`. Ensure installed authn writes the required log line, otherwise `sre-authn-not-running` fires continuously. Configure the namespace via `defaultAlerts.authn.namespace` (defaults to release namespace).

### Alert Logic Updates

- **`sre-audit-queue-not-sent`**: Now counts log lines where the message matches the expected sentence exactly (forms `msg`, `message`, or plain text). Lines quoting the sentence elsewhere no longer trigger the alert.
- **`sre-audit-export-failing`**: Reads the expected sentence from `msg`, or `message` if `msg` is absent.

### Configuration

- New value `defaultAlerts.gates.authnRunningLine` (boolean).
- New value `defaultAlerts.authn.namespace` (string).
- `authnRunningLine` is now an allowed `gate` value for alerts.

### Downgrade

Reverting to version 0.1.134 requires removing the new values from your configuration first, as the older schema does not recognize them.


## 3.1.211 — 2026-12-26

### Breaking
- Upgrading triggers one ClickHouse restart to configure new logins, even if security logs remain disabled.
- Rolling back to an earlier release requires manual removal of three views if the security log table was ever enabled. Statements are in `docs/security-log-table.md`.

### Security Logs
A dedicated table for security logs is available, disabled by default (`securityLogs.enabled: false`). When enabled, the schema applier creates:
- Database `krateo_security` with table `krateo_security_logs` (includes `otel_logs` columns plus `Source` and `Class`).
- Separate expiry settings: `global.otelRetention.securityLogDays` (default 732) and `securityLogOrdinaryDays` (default 366 for class B).
- A check table `default.security_log_check` tracking expected sources.

Three new logins are created: `security_writer` (INSERT), `security_reader` (SELECT), and `security_check` (internal check). `chart_ddl` gains rights to create these objects.

### Audit Page
Setting `auditPage.enabled: false` now removes the audit page's three views. Tables persist. Re-enabling restores views and fills missing data. Readers of `krateo_audit_page` must read `krateo_audit` first.

### Configuration
New values: `securityLogs.enabled`, `securityLogs.checkSeconds`, `securityLogs.sources`, `global.otelRetention.securityLogDays`, and `global.otelRetention.securityLogOrdinaryDays`. The chart refuses to render if the table is enabled without a source or if `schemaApplier.enabled` is false.


## 3.1.210 — 2026-12-26

### Increased Capacity for Foreign Workload Alerts

Entries in `defaultAlerts.foreignWorkloads` sharing the same `name` and `exceptName` now share a single condition term with namespace patterns joined by `|`. This allows several hundred entries (e.g., 532) before hitting HyperDX's 10,000-character condition limit, compared to approximately 20 previously.

Patterns containing `(?` or `\Q` remain separate terms.

**Validation**
The chart fails rendering if condition lengths exceed 9,000 characters for list decisions or 10,000 for other conditions. The error message identifies the specific alert.

**Upgrade Behavior**
Alert conditions change text where entries are joined. Alert-provider writes these to HyperDX once. From alert-provider 0.2.114 on, existing open incidents belong to the previous condition; the next firing opens a new incident marked as related.


## 3.1.209 — 2026-12-26

Health records now expire in new installations based on `global.otelRetention.healthDays` (default 400 days). The schema Job creates `cmp.health_records` with an expiry counted from `checked_at`.

Existing tables are not altered automatically. If a table lacks expiry or differs from the expected value, the schema Job logs a warning starting with `schema: WARN table cmp.health_records:`. This message includes the current expiry, the expected value, and a manual SQL statement to align them. The schema Job logs this at every install and upgrade; the CronJob logs it once daily.

### Configuration

- `global.otelRetention.healthDays`: Accepts integers 1–36500.

### Upgrade

No login, grant, or ClickHouse setting changes are required.


## 3.1.208 — 2026-12-26

### Breaking

- `krateo-llm-usage-writer` 0.4.0 requires updating `auth.readers` in values to include metrics `llm_cost_usd` and `llm_live_session_seconds`. The list is replaced entirely; existing entries must be retained.
- `krateo-llm-usage-writer` `concurrencyPolicy` now accepts `Forbid` only.

### Changes

- `krateo-observability` 0.1.131 adds two default alerts: `sre-llm-usage-not-accepted` (High) and `sre-llm-usage-record-refused` (Medium). Both rely on fixed log lines from `krateo-llm-usage-writer` 0.4.0.
- `krateo-llm-usage-writer` 0.4.0 now compares older usage blocks (up to 32 hours) with showback sums and sends missing records. Current windows are sent first.
- `krateo-sse-proxy` 0.1.43 uses image 1.11.2. Events stored up to 30 seconds older than the newest event now reach the `/notifications` live stream. Pods restart on upgrade.


## 3.1.207 — 2026-12-26

## 3.1.207

### Observability Chart Updates

The `krateo-observability` chart is updated to version 0.1.130.

**New Alert**
*   `sre-krateo-composition-refused` (High, core): Fires when a composition chart is refused due to schema violations or rendering errors. It requires the log line `composition refused` to persist for 5 minutes within a 15-minute window.

**Alert Logic Changes**
*   `sre-krateo-composition-observe-failure`: Excludes events from compositions covered by the new `sre-krateo-composition-refused` alert to prevent duplication.
*   `sre-audit-export-failing`: Now compares log lines per pod. A functioning replica no longer silences the alert for a failing pod.
*   `sre-rbac-denied-burst`: Recognizes bare `403 Forbidden` errors at the start of a log line.
*   `sre-job-failed`: Now reports Jobs that exceed their deadline.
*   Foreign workload alerts: Descriptions now state the entry count if the exclusion list is long.

**Counts**
Default alerts: 65. Extended tier: 72. Total: 82.

**Upgrade**
No new values, tables, or restarts required. The new alert can be disabled via `defaultAlerts.disabled`.


## 3.1.206 — 2026-12-26

### Breaking
- ClickHouse restarts once on update, also with `auditPage.enabled: false`.
- OpenTelemetry collector pods restart on roll.
- The statement copying `k8s.pod.labels.krateo.io/composition-id` to log attributes is gone; a pod's label is now the resource attribute `k8s.io/composition-id`.
- `container.cpu.usage`, `k8s.pod.cpu.usage`, and `k8s.node.cpu.usage` are averages over 60 s and have no value on the first scrape after start.

### Changes
- OpenTelemetry collector updated to 0.167.0 in the daemonset, gateway, tailsampling, and export charts. ClickHouse exporters now name `sending_queue.batch`.
- Kubelet metrics now carry a `ResourceSchemaUrl`.
- Audit page uses a prepared table (`krateo_audit_page`) with refreshable materialized views.
- New config values `auditPage.refreshSeconds` (default 30) and `auditPage.firstFillMinutes` (default 60) control audit table refresh.
- Four new ClickHouse logins added: `page_ddl`, `page_feed`, `page_view`, and `audit_comparer`.
- Three new alerts added: `sre-audit-page-table-behind`, `sre-audit-page-table-doubled`, and `sre-audit-page-check-stopped`.
- A read-only job compares the source audit table with its sealed copy per day.
- `krateo-audit-worm` CronJobs name their ServiceAccount in both `serviceAccountName` and `serviceAccount` fields.


## 3.1.205 — 2026-12-26

### Breaking

- Gateway log fields now enforce length limits (e.g., 128–1024 bytes); excess data is truncated with `...TRUNCATED`.
- Gateway console lines exceeding 16384 bytes are truncated.
- Enabling HyperDX ClickHouse TLS requires pod annotation `krateo.io/clickhouse-tls`.

### Alerts

- New alert `sre-krateo-definition-waiting-for-controller` fires when a CompositionDefinition waits >10 minutes for a controller. Requires `otel-collector-deployment` 0.3.38 or later.
- `sre-audit-export-failing` now waits 5 minutes before firing.
- `sre-image-pull-failure` counts a pod only after a failing pull persists for 3 minutes.
- Certificate Authority alerts added (off by default via `defaultAlerts.gates.certificateAuthorities`).

### TLS and Security

- HyperDX ClickHouse connections support TLS via `hyperdxClickhouse.tls` (off by default).
- Audit Worm jobs support encrypted ClickHouse ports via `clickhouse.tls` (off by default).
- Certificate Probe adds `serverAddresses` and `authorities` lists (off by default).
- Audit Worm verifier checks that every signed head names the predecessor.

### Log Processing

- Gateway console lines mask `source_xff` values as `<REDACTED>`.
- `mcp.session.id` values are hashed to SHA-256 prefix.
- `raw_peer_address` added to `addressMinimisation.textKeys`.
- Non-gateway log lines processed with reduced CPU cost.

### Dependencies

- `otel-collector-daemonset` 0.1.69
- `krateo-audit-worm` 0.2.7
- `krateo-observability` 0.1.128
- `krateo-certificate-probe` 0.1.3


## 3.1.204 — 2026-12-25

## TLS Option for ClickHouse Clients

TLS between ClickHouse and its clients is now available as an option, off by default. When disabled, chart renders remain identical to the previous release, except collector pods will roll once due to an optional volume mount. ClickHouse, Keeper, and MongoDB do not restart when the option is off.

**Configuration**
*   **krateo-observability:** `clickstack.clickhouse.cluster.spec.settings.tls` and `clickstack.clickhouse.keeper.spec.settings.tls` (enabled, required, serverCertSecret, caBundle).
*   **Collectors:** `config.clickhouseTls` switch moves ClickHouse exporters together; CA read from optional ConfigMap.
*   **Backup/Rollups/Writer:** `clickhouse.tls` (enabled, port, mountPath, caConfigMap).
*   **krateo-sse-proxy:** Own tls block.

**Limitations**
Do not enable `required` TLS while using `krateo-audit-worm` or HyperDX (clickstack subchart), as their connections are not yet moved by this option.

**Chart Updates**
*   `krateo-observability` 0.1.126
*   `otel-collector-*` (daemonset, deployment, gateway, tailsampling)
*   `krateo-store-backup` 0.1.8, `krateo-slo-rollup` 0.1.11, `krateo-portal-rollup` 0.1.6, `krateo-llm-usage-writer` 0.3.5, `krateo-sse-proxy` 0.1.41
*   `krateo-audit-worm` 0.2.5

**krateo-audit-worm 0.2.5**
A sealing run now recognises its own seal by its own sealing time. `sealed_at` includes a random part below one millisecond. No restarts required; change is in the chart's ConfigMap script.

**Documentation**
See `docs/clickhouse-tls.md` for values, switching order, renewal, and coverage details.


## 3.1.203 — 2026-12-25

### Alerts
- New `sre-audit-queue-not-sent` fires when programs fail to send audit records (`krateo.audit.queue.not_sent` counter or log line).
- New `sre-collector-requests-refused` counts unreadable or oversized requests.
- New `sre-collector-audit-queue-copy-gone` alerts when an audit collector copy stops reporting with queued records.
- Existing alerts recognize additional error messages (DNS lookup failed, peer does not speak TLS).

### Audit Collector
- Waits for pod list before accepting records (`auditCollector.waitForPods`, default `30s`).
- Optional disk queue (`auditCollector.queue.disk.enabled`) survives pod crashes; requires volume configuration.
- Loss counters include `signal` attribute to distinguish dropped telemetry.

### Reliability
- ClickHouse client calls in Jobs have connection and query timeouts (`clickhouse.connectTimeoutSeconds`, `queryTimeoutSeconds`).
- Schema Job waits up to 120s for late rights (code 497) before failing.
- Object store retries transient errors (5xx, timeouts) for 60s (`s3.retry`).

### Configuration
- `networkPolicy.apiServerEgress` supports `port` and `cilium` modes alongside `address` to fix Cilium matching issues.
- Optional `jwksDuplicates` CronJob checks platform signing keys.
- HyperDX deployment allows webhook notifications to `krateo-alert-provider` (`WEBHOOK_HOSTNAME_ALLOWLIST`).


## 3.1.202 — 2026-12-24

# 3.1.202

## Breaking

- Install `krateo-observability 0.1.122` **before** collector charts. The schema Job now creates `otel_*`, `krateo_audit`, and trace-id lookup tables; collectors no longer create tables.
- Collectors start without ClickHouse, retrying for 6 hours. Exporters run with `create_schema: false` and no `ttl`.

## Changes

- **krateo-observability 0.1.122**: New value `global.otelRetention` sets TTL for tables (default 7 days, `auditDays` 732). Deduplication window clause added only when `otelDedup.window` > 0. `chart_ddl` gains rights to create tables and view.
- **Alerts**: New default alert `sre-collector-queue-filling` triggers when exporter queue is above half full for 15 minutes. Backup-alert runbook explains `archiving_failed` and `archiving_time_unreadable`. Gauge alerts read the last reading of a window.
- **Collectors** (daemonset 0.1.64, deployment 0.3.36, tailsampling 0.1.29): Sending queue sized in bytes; blocks only as last resort. Memory limiter checks every second. Node agent copies `event_name` to `event.name` attribute in `otel_logs` pipelines. Empty `a2a.method` excluded from gateway audit projection.
- **krateo-sse-proxy 0.1.40**: `service.nodePort` written only when `service.type` is NodePort.
- **krateo-certificate-probe 0.1.1**: NetworkPolicy names API server by port (default 6443), address, or Cilium entity. Render refuses unknown keys.
- **krateo-postgres-backup-check 0.1.1**: Failing WAL archiving reported on new databases after `archivingGraceMinutes` (default 60).
- **otel-collector-gateway 0.1.8**: Values comment updated to match published version.


## 3.1.201 — 2026-12-24

### Changes

*   **Configuration Validation:** Named configurations containing template syntax or invalid YAML are now rejected.
*   **Maintenance:** Default alerts now include a maintenance policy. A new alert triggers if a maintenance window remains open longer than expected. See `docs/maintenance-windows.md`.
*   **Data Privacy:** OTel Collector agents no longer store failure text from model or tool calls. Agent content is removed under additional keys.
*   **Logging:** The ClickHouse operator now logs at `INFO` level.
*   **SSE Proxy:** Added an optional check to verify sign-in status (disabled by default).
*   **Export:** Signals without a requested destination are accepted and discarded.

### Dependencies

*   Updated `krateo-observability` to 0.1.121, `clickhouse-operator` to 0.1.7, `krateo-sse-proxy` to 0.1.39, OTel Collector charts (daemonset 0.1.63, export 0.1.8, deployment 0.3.35, gateway 0.1.7, tailsampling 0.1.28), and `release-oci` workflow to 3.17.0.


## 3.1.200 — 2026-12-24

## Breaking

- Damage-reporting alerts now ignore declared maintenance windows.

## Changes

- **krateo-audit-worm 0.2.3**: Database calls for sealer and verifier enforce time limits; verifier budget added; timeouts trigger new `verifier-out-of-time` alert instead of appearing as shorter chains.
- **krateo-observability 0.1.120**: Image-pull alerts persist during pull failures; seven default alerts carry `observability.krateo.io/ok-means-recovered`; ClickHouse portal returns clean errors for stopped queries; Snowplow refusal alert refined.
- **CI/CD**: Release workflows no longer halt on unexpected mirror responses or old collector pins during tests.


## 3.1.199 — 2026-12-24

### Breaking

- The default TTL for newly created `krateo_audit` tables is now 17568h (732 days). Existing tables retain their current TTL.

### Changes

- **otel-collector-daemonset (0.1.62)**: Node agent configuration size reduced from 859KB to 365KB with identical output. Collectors using this chart will restart once during upgrade.
- **otel-collector-export (0.1.7)**: `scope.include` entries can now name the kinds they apply to. `separateUnverifiedFilter` now counts markers refused by the marker.
- **krateo-audit-worm (0.2.2)**: Implements an hourly fast check and a daily full check. Adds alerts for unreadable status, shorter chains, and chains not fully checked.


## 3.1.198 — 2026-12-24

### New Features

- Added `krateo-postgres-backup-check` chart (0.1.0). A CronJob monitors CloudNativePG Cluster backup status for barman-cloud plugins or built-in stores. Disabled by default.
- Added two alerts for Postgres backup checks (`sre-postgres-backup-bad`, `sre-postgres-backup-check-silent`) behind `defaultAlerts.gates.postgresBackupCheck`.
- Added two alerts for session relay permissions (`sre-session-relay-permissions-unhealthy`, `sre-session-relay-permissions-corrupt`) behind `defaultAlerts.sessionRelay.enabled`.
- All shipped Alerts now include the annotation `observability.krateo.io/about-composition: "false"`. This prevents platform alerts from appearing as composition alerts in the portal. `extraAlerts` can override this via `metadataAnnotations`.

### Changes

- ClickHouse `mcp_reader` user permissions restricted to SELECT on logs, traces, and metrics tables for assistants' login. Configuration reloads without restart.
- Updated `krateo-observability` chart to 0.1.119 and tenant-shipper collector to 0.1.61.


## 3.1.197 — 2026-12-23

### Breaking

- The diagnostic log field `error_full` is removed at intake and dropped on export. Queries or alerts depending on this field will fail.

### Changes

- **krateo-observability 0.1.118**: Adds `defaultAlerts.foreignWorkloads` to exclude hosted platform workloads (e.g., virtual cluster syncs) from workload alerts like `sre-pod-crashloop`.
- **Alert Updates**: `sre-volume-attach-failure` ignores missing Secret or ConfigMap volumes for foreign pods. `sre-gateway-config-skipped` now triggers on `udp_route/` warnings.
- **Audit Logging**: Nine additional sign-in and administration actions retain the exact address by default.
- **Upgrade Test**: Fails if ClickHouse Keeper configuration sends crash reports.

### Versions

- `krateo-observability`: 0.1.118
- `otel-collector-daemonset`: 0.1.61
- `otel-collector-export`: 0.1.6


## 3.1.196 — 2026-12-23

### Breaking

*   HyperDX usage statistics and ClickHouse crash reports are now off by default.
*   The sealing login may change the settings of the seal table.

### Changes

*   Volume and gateway alerts no longer trigger for normal customer orders.
*   New alerts monitor certificate probe log lines and dropped outside copies.
*   Store backup alerts now evaluate each namespace separately.
*   Documentation clarifies backup retention duration and restore requirements.
*   OTel collector export supports allow lists for scope and fields; both are off by default.

### CI

*   Preflight checks now use the organization's shared reusable workflow. Local scripts and allowlist entries were removed.


## 3.1.195 — 2026-12-23

### Breaking

*   `krateo-store-backup 0.1.4` requires Kubernetes 1.27 or later.
*   Install `otel-collector-daemonset 0.1.60` before or with `krateo-observability 0.1.115`; volume alerts will not fire without the new agents.
*   Existing audit seal tables require `ALTER MODIFY SETTING` to avoid `seal_unguarded` warnings and ensure chain integrity.
*   CronJobs now default to `timeZone: Etc/UTC`.
*   ClickHouse operator disables external version checks by default; operator pods restart.

### New Features

*   **Certificate Probe:** Optional CronJob verifies certificates on public addresses (Gateway API listeners and HTTPRoutes), logging validity and expiry.
*   **New Alerts:** Seven default alerts added, covering volume filling, refused alerts, audit export failures, collector data loss, and widget request loops.
*   **Collector Telemetry:** Collectors report their own data losses via `config.selfTelemetry`.

### Fixes

*   **Audit Worm:** Prevents chain breakage when two seals are written in the same second.
*   **Gateway Config Alerts:** Evaluation frequency increased from once daily to every 15 minutes.
*   **Snowplow Credential Alert:** Threshold corrected so the alert now exists.
*   **Audit Roles:** `user.roles` in gateway audit records now correctly handles group names containing commas.
*   **Log Lookback:** Alerts looking back one day now use the `otel_logs` text index, reducing data read by over 99%.

### Components

*   Updated `otel-collector-daemonset` (0.1.60), `otel-collector-gateway` (0.1.6), `otel-collector-tailsampling` (0.1.27), `otel-collector-deployment` (0.3.34), `krateo-observability` (0.1.115), `krateo-store-backup` (0.1.4), and `clickhouse-operator` (0.1.6).


## 3.1.194 — 2026-12-22

### Breaking

- **krateo-audit-worm**: Requires `krateo-observability` 0.1.108 or later. Containers now run with the default seccomp profile and group 65534. `export.alerting.failedWindow` defaults to 2d; values under one day are refused.
- **otel-collector-daemonset**: Public visitor addresses are stored as networks (/24 IPv4, /48 IPv6) by default. Audit records omit client addresses for most events. Set `config.addressMinimisation.enabled` to false to keep full addresses. If using PROXY protocol, install this version on all platforms and tenants first.

### Changes

- **krateo-audit-worm** 0.2.0: Optional signed head (`checkpoint.enabled`) and signed export (`export.signing`) verify audit trail integrity. Alerts evaluate every 15 minutes and function when the release name differs from the chart name. New value `verify.silentAfterSeconds` (default 5400).
- **krateo-sse-proxy** 0.1.38: Tenants see audit records and events from namespace creation onwards. New value `auditNamespaceSince` allows setting a start time for named namespaces.
- **krateo-store-backup** 0.1.3: Backups fail immediately with reason `table_missing` if databases or tables do not exist. Restore instructions updated to include `CHECK TABLE`.

### Fixes

- **krateo-audit-worm**: Verifier reports `store_unreachable` when ClickHouse is unavailable. Database passwords starting with a dash are now supported.
- **krateo-store-backup**: Restore reports success even if the backup is damaged; `CHECK TABLE` detects corruption.


## 3.1.193 — 2026-12-22

### Breaking Changes and Required Actions

*   **krateo-llm-usage-writer:** The CronJob `suspend` field is now `false`. If you manually suspended this job for a restore, it will run again after this upgrade. Pause the composition instead to keep it suspended.
*   **krateo-store-backup alerts:** After upgrading, the "no recent successful backup" alert remains red until the first successful run with the new version completes. You can trigger a run from the CronJob to clear it immediately.
*   **krateo-store-backup 0.1.0 withdrawn:** This version is retracted because backups contained a database password. Use 0.1.1 or later.

### New Features

*   **krateo-page-monitor 0.1.0:** A new optional chart that monitors portal response times by opening configured pages in a real browser. It requires a Secret with user credentials and does not expose passwords in logs or environment variables.
*   **krateo-store-backup 0.1.2:** Restore instructions now include steps for pausing compositions, identifying showback versions, and ending resources marked as running to prevent billing during outages.

### Fixes

*   **krateo-store-backup:** Backup alerts now function correctly on real installations where the release name differs from the chart name.
*   **krateo-store-backup:** Failed backup runs are now reported within 15 minutes instead of at the end of the day.
*   **krateo-store-backup:** The "last run failed" alert threshold is now valid; alerts previously stuck in `Invalid` phase will become `Synced`.
*   **krateo-llm-usage-writer 0.3.3:** ClickHouse login credentials are now passed via environment variables instead of process arguments.
*   **krateo-store-backup:** The `alerting.failedWindow` configuration no longer has an effect, though it is still accepted.


## 3.1.192 — 2026-12-22

### Breaking

**krateo-store-backup**: Do not use 0.1.0. A backup of the showback database made with it would contain the database password in plaintext. Use 0.1.1 or later.

**krateo-store-backup**: A backup of the showback database taken at schema version ≤ 0.13.3 requires `sets[].exceptTables: [showback.price_dict]` to avoid capturing the credential that lives in that table.

**otel-collector-daemonset 0.1.57** has a known gap: a pod inside a child cluster could forge its identity by setting `vcluster.loft.sh/name`/`namespace` annotations before the syncer ran. Upgrade to 0.1.58.

---

### krateo-store-backup 0.1.1

- New field `sets[].exceptTables` (list of `database.table` strings): named tables are excluded from an otherwise whole-database backup set. Required workaround for tables that hold credentials (see above).
- New preflight check: a backup run is refused with reason `secret_in_definition` if a definition in the set carries a credential, because ClickHouse would write it unmasked. Use `exceptTables` to exclude the offending table.
- The chart README now documents a step-by-step procedure for restoring into a freshly installed platform, with every database statement verified in CI. The billing/showback restore step is marked incomplete: showback must not be started until it is finished.

### krateo-observability 0.1.114

Four new default alerts covering agentgateway configuration loss:

- `sre-gateway-config-rejected` — fires when the controller logs an `ADS: ACK ERROR` line (xDS config rejected by the gateway). Window: 1 day (the line is written once; the alert clears after a day, leaving the incident as the durable record).
- `sre-gateway-config-skipped` — fires on `ADS: CONFIG WARNING` (config accepted but partially dropped).
- Two xDS counter metrics (`agentgateway_xds_*`) complement the log-based alerts.

The rejects-metric alert is shipped disabled until its counter name can be confirmed from a live instance.

### otel-collector-daemonset 0.1.58

- **Bug fix (tenant shipper):** Pod identity is now read from `vcluster.loft.sh/object-name` and `vcluster.loft.sh/object-namespace`, which the syncer always overwrites. The previous annotations (`vcluster.loft.sh/name`/`namespace`) were only filled when empty, so a pod could set them before the syncer and appear under another pod's identity. Pods without the new annotations are dropped rather than misidentified.
- New Prometheus scrape job (`prometheus/agentgateway`) targets the agentgateway controller (`app.kubernetes.io/name=agentgateway`, excluding proxy pods) and collects `agentgateway_xds_*` metrics.
- Gateway `SERVER` spans now have the full query string removed (consistent with how log rows are masked).

### otel-collector-gateway 0.1.5

- Child collector peers now require the syncer's namespace label. Previously the label was absent from peer configuration, so a pod from another child namespace could send telemetry through the wrong child collector.

### krateo-audit-worm 0.1.16

New optional feature: daily write-once export of sealed audit records to S3-compatible object storage with Object Lock retention.

- Two writer modes: `readBack` (default — uploads then reads back to verify) and `writeOnly` (exactly `PutObject` + `PutObjectRetention`, no reads; suited for a least-privilege write-only key).
- Separate verifier CronJob (reader key, its own database login and table) that checks object lock dates and hash integrity; runs repair uploads on findings; alerts only on new findings.
- Lock date is bounded by the server's real clock in both the producer and the store helper independently — a wrong clock or a stolen sealer login cannot push a lock date into the future.
- `covers_until` is recorded per exported day; `retentionDays` defaults to 730. Raising `retentionDays` extends the retention of every day already exported.
- Auditors' verification script selects the object version the database recorded by hash.


## 3.1.191 — 2026-12-22

### otel-collector: credential fingerprint and URL masking (0.1.57 / 0.3.33 / 0.1.26)

All three collector charts (daemonset, deployment, tailsampling) now carry a pod annotation that fingerprints the ClickHouse login Secret. Pods roll automatically when the Secret's password or uid changes; a reconcile that changes nothing changes nothing.

**Bug fixed:** the fingerprint read the fixed key `password` instead of the key named by `CH_PASSWORD`. With a non-default key name the annotation stayed unset and pods never rolled.

URL masking is extended across all three charts:

- OIDC sign-in codes (`code`, `code_verifier`, `SAMLResponse`, `assertion`, `client_assertion`) in URLs are now redacted; the agent gateway's callback path (`/cb?code=…`) was previously stored in otel_logs.
- For the deployment collector: URLs quoted inside Kubernetes Events are masked the same way the node agent masks them.
- For the daemonset collector: the agent gateway's own access-log rows lose their entire query string; `url.query` becomes `<REDACTED>`.

### otel-collector-export: ExternalSecrets support (0.1.3)

`externalSecrets` (default empty list) renders one `external-secrets.io/v1 ExternalSecret` per item, creating the Secret that a destination's `secretKeyRef`, `caSecretRef`, or `clientCertSecretRef` references. The render validates that each item is complete, not duplicated, and that any referenced key is actually produced by the item.

### krateo-store-backup: new chart (0.1.0)

Runs ClickHouse backups to any S3-compatible store. Key properties:

- One CronJob per named set of databases/tables; supports full and incremental backups (incremental against the latest full).
- Credentials come from an existing Secret or from an ExternalSecret rendered from values; the secret key reaches ClickHouse on stdin, where ClickHouse masks it.
- Two Prometheus Alerts per set: last run failed; no successful backup within `maxAge`.
- `metadata.json` written beside each good backup: per-table row counts (before/after, with `FINAL` counts for merging engines and TTL tables), engine, and an `exact` flag.
- Automatic new-chain start when the ClickHouse server version differs from the base backup's version.
- Store writes are retried up to three times with growing pauses; each failed attempt is logged.
- The render refuses a bucket name that is not a DNS label (prevents path-style/virtual-hosted-style mismatch between the AWS CLI and ClickHouse).
- **Requires krateo-observability 0.1.113 or later.**

### krateo-observability: backup profile and new ClickHouse users (0.1.113)

- The `backup` profile now allows 8 concurrent queries (up from 4) to accommodate overlapping hourly and nightly sets that each poll `system.backups` and count rows.
- New ClickHouse users added for the evidence export's independent verification: `audit_export_verifier` and `audit_export_reader`, each with a generated credential Secret and minimal grants. The `backup` user gains `BACKUP` and `SELECT` on both audit export tables.

### preflight

Fixed: registries that answer an anonymous manifest request with `401` and a standard Bearer challenge (e.g. `public.ecr.aws`) are now followed once (HTTPS realm only, no credentials sent), so public images on such registries resolve correctly while missing tags still fail.


## 3.1.190 — 2026-12-22

## 3.1.190

### krateo-observability 0.1.112

#### Security: no published ClickHouse passwords

Previously the chart shipped with well-known default passwords for the ClickHouse `app` and `otelcollector` users. Those credentials are now generated at deploy time and injected via Kubernetes Secrets (`clickhouse-app-credentials`, `otel-clickhouse-credentials`). The two formerly-published keys in `clickstack-secret` are now empty. HyperDX's ClickHouse connection is likewise moved to a Secret, and its pod rewrites any stored connection string on startup. The ClickHouse `default` user is closed (no login) unless explicitly re-opened via the new `clickhouse.defaultUser.open` switch. Any deployment that relies on the old published passwords will need to supply credentials through the new Secret mechanism after upgrade.

A new test (`tests/no-published-passwords.py`) scans every chart render for credentials published by vendored dependencies.

#### New: ClickHouse backup user

A dedicated ClickHouse user `backup` is provisioned via Secret `clickhouse-backup-credentials` with `BACKUP` and `SELECT` on `showback.*` and the four audit tables, plus S3 `READ`/`WRITE`. Its resource profile caps sessions at 6 h, 2 GiB, 4 threads, and 2 concurrent queries.

#### New: analyst reads SLO tables

The analyst sidecar can now query the SLO tables in ClickHouse.

#### Sidecar image source

The krateo-observability sidecar image is now pulled from `quay.io` instead of its previous registry.

### CI / tests

- The tenant-shipper kind test pins `otel-collector-daemonset` to 0.1.56.
- One gitleaks finding (a planted test HTTP header containing no real key) is accepted by fingerprint in `.gitleaksignore`.


## 3.1.189 — 2026-12-21

## otel-collector-daemonset 0.1.56

### Changed default collector image registry

The default OTel collector image now comes from GHCR (the upstream registry) instead of the previous registry. Any deployment that does not pin `image.repository` will pull from the new location after upgrade.

### DaemonSet mode: node agent on every node

The `otel-collector-daemonset` chart now deploys the collector as a true DaemonSet, placing one agent pod on every node. Previously the chart did not guarantee per-node placement.

### `krateo_audit` TTL extended to 730 days

The ClickHouse TTL for the `krateo_audit` table has been raised from its previous value to 730 days (2 years). The TTL is applied at deploy time; no manual ClickHouse migration is required, but be aware that the table will now retain data for longer, which increases disk usage over time.

### Toleration schema fix

The DaemonSet chart's `values.schema.json` toleration field previously included enum constraints that were too restrictive. These have been removed so arbitrary toleration values validate correctly.

### Other

- All four collector charts (`daemonset`, `export`, `gateway`, `tailsampling`) bump their collector image reference to the GHCR default.
- Docs updated: `configuration.md`, `overview.md`, `gateway.md`, `export.md`, `log.md`, `clickhouse-disk-full.md`, `audit-reconcile-join/README.md`.
- New render tests for collector priority (`collector-priority-render.py`) and expanded sender render tests (`export-senders-render.py`).
- OTLP log routing test significantly expanded.
- Tenant-shipper tests pin to the 0.1.55 published artifact.


## 3.1.188 — 2026-12-21

### otel-collector-daemonset 0.1.55

**Fix: kubelet metrics collection fails on clusters where node names do not resolve in DNS.**

The `kubeletstats` receiver was configured to reach the kubelet via the node's hostname, which many cloud providers do not make resolvable. The chart now uses `status.hostIP` from the downward API instead — matching upstream's approach. The kind-based CI test no longer overrides this value, so CI now exercises the same default that ships to users.

Files changed: `charts/otel-collector-daemonset/` templates and values, related render tests.

### Tests

The showback-migration gate now also accepts a full commit SHA as a candidate identifier, so a showback build can be validated before its release tag exists.


## 3.1.178 — 2026-12-15

### krateo-audit-worm 0.1.14

Both Alerts in `krateo-audit-worm` now carry a `severity` field, using the optional `spec.severity` added to the Alert CRD in `alert-provider-crd` 0.2.94.

- `chain-not-ok` (audit chain integrity check failed — log may have been tampered with) is **Critical**.
- `verifier-silent` (no verification for over an hour, not yet showing as broken) is **High**.

Severity values are hardcoded literals in the template; no new values key is required. The `check-audit-verify` CI job enforces that every Alert in this chart declares one of the four valid severities (`Critical`, `High`, `Medium`, `Low`).

Only the two Alert objects and the chart version label change in the rendered output.


## 3.1.177 — 2026-12-14

### krateo-observability 0.1.107

#### Severity field on alerts

The `Alert` CRD gains an optional `spec.severity` field (accepted values: `Critical`, `High`, `Medium`, `Low`; no default). Incidents created from an alert copy its severity. The field is validated by the schema and omitted from rendered Alert CRs when not set, so existing alerts without it are unaffected.

All 48 default alerts now carry an assigned severity, documented with a one-line rationale in `values.yaml` and in `docs/alerts.md`. Final distribution: 11 Critical, 15 High, 17 Medium, 5 Low.

Notable severity assignments:
- **Critical**: credential-leak rules (`sre-jwt-in-telemetry`, `sre-jwt-in-traces`, `sre-credential-header-in-traces`), `sre-alert-provider-stalled`, and the two relay credit-state rules (missing, corrupt).
- **High**: `sre-krateo-composition-reconcile-error`, `sre-krateo-composition-observe-failure`, `sre-krateo-provider-connection-failure`.

`defaultAlerts.alerts` and `extraAlerts` items accept the same optional `severity` field.

No ClickHouse CR, user, grant, or setting changes.

#### Docs fix

Alert counts in `docs/alerts.md` front matter corrected: 40 default, 47 with extended, 48 with session-relay enabled (previous text omitted `sre-session-relay-silent` and carried stale container-log counts).

#### Test

Tenant-shipper kind test pins `otel-collector-daemonset` to `0.1.52` to match the last published release.


## 3.1.164 — 2026-12-08

### krateo-observability 0.1.98

#### Alert customisation without losing defaults

`defaultAlerts.alerts` is a Helm array, so any `values.yaml` override that added a single alert silently dropped all the built-in defaults. Two new keys fix this:

- **`defaultAlerts.extraAlerts`** — add alerts in the same item shape as the defaults (tier, signal, `NOT_PAUSED`, `metricRef`, checks) without touching the defaults list. The render fails if an extra alert shares a name with a default or appears twice.
- **`defaultAlerts.disabled`** — remove individual default alerts by name. The render fails if a listed name matches no default. `disabled` does not apply to extras.

The default render (no extra config) is unchanged.

Both keys are declared in `values.schema.json`, sharing a single item schema with `defaultAlerts.alerts`.

#### Documentation

- `docs/alerts.md` documents `extraAlerts` and `disabled` with examples.
- `docs/SLO.md` adds a note on `observedGeneration` for `oasgen`-generated kinds.
- `docs/configuration.md` and `docs/log.md` add guidance on confirming a dashboard change reached HyperDX.

#### CI

The render-comparison workflow step now baselines against the 0.1.97 release commit (previously 0.1.96) and asserts that at both default and extended values every object is identical — including the SLO dashboard ConfigMap and the ClickHouseCluster — and no Secret gains or loses a key. A new test file (`tests/default-alerts-customise.py`) covers the extraAlerts/disabled logic.


## 3.1.163 — 2026-12-08

### krateo-observability 0.1.97

The SLO dashboard now opens with a full-width markdown tile that directs operators to the portal's **Observability > SLOs tab** (available in portal 1.8.281 and later, visible to platform admins). That tab is the primary SLO view; the HyperDX dashboard remains the operators' deep-dive tool.

The 12 existing SLI tiles are unchanged in content; their `y` positions each shift by +3 to accommodate the new tile. The dashboard's `slo` and `cmp` tags are a stable contract that the portal uses to locate it.

`docs/SLO.md` and `ops/slo-alert/README.md` are updated to reflect that the dashboard is chart-provisioned (13 tiles) and the portal tab is live, not future work. Tests that counted 12 tiles now count 13 and assert the first tile is the markdown type.


## 3.1.162 — 2026-12-08

### krateo-sse-proxy 0.1.32

**Bug fix:** `auditScoping.verb` now defaults to `list` instead of `get`. The portal's audit pages use the `list` verb to gate access, so the previous default (`get`) meant a caller needed two separate grants to use both the portal pages and the `/audit` endpoint. With this fix, one `list auditrecords.audit.krateo.io` grant covers both. No image change — Helm chart and schema update only.


## 3.1.161 — 2026-12-08

## 3.1.161

### krateo-sse-proxy 0.1.31

**`rbacScoping.enabled` now defaults to `true`.**  Previously the default left every signed-in user's notification stream carrying events from every namespace. The chart now enables RBAC event scoping by default, adds the `-event-scoping` ClusterRole and binding to the default render, and gates `/audit` on a new `auditScoping` permission (`get auditrecords.audit.krateo.io`). Cluster-wide admins continue to pass; a tenant reads a namespace's audit rows only after a RoleBinding is granted there. The permission fails closed.

To preserve the old open behaviour set `rbacScoping.enabled: false` in your values. Setting all three scoping keys to `null` falls back to sharing the events permission for `/audit` (see sse-proxy#29). No image change.

### CI

Shared workflow pins bumped from 3.10.1 to 3.10.2 (`2be040f`). Interfaces are unchanged.

### Tests

Fixture dates in the `llm-usage-writer` and `otel-dedup-window` Docker tests are now derived from the current UTC date rather than hard-coded values, preventing rows from ageing out of ClickHouse's 7-day TTL and causing spurious failures.


## 3.1.160 — 2026-12-08

### Fixes

- **Paused CompositionDefinitions no longer fire definition alerts** (0.1.93). The three alerts `sre-krateo-definition-not-ready`, `-stuck-converging`, and `-converging-too-long` now exclude rows whose conditions carry a pause witness: `Synced/False/ReconcilePaused` (core-provider ≤ 2.13.163) or `Ready/Unknown/ReconcilePaused` (core-provider ≥ 2.13.164 when a spec change is pending). The witness token `%NOT_PAUSED%` is defined once in `default-alerts.yaml` and referenced in all three alert `where` clauses.

  Known edge case: `converging-too-long` reads Ready's original `lastTransitionTime`, so a definition paused while still Creating can fire on the first unpaused pull if it has exceeded the bound.

- **`values.schema.json` corrected for clickstack 3.8.0** (0.1.94). The schema previously declared `clickstack.clickhouse.image`, `.persistence`, and `.resources`; clickstack 3.8.0 rejects all three at render time, meaning a values file could pass schema validation and then fail `helm template`. Those keys are removed. The keys that 3.8.0 actually reads are now declared: `clickhouse.cluster.spec.dataVolumeClaimSpec.resources.requests.storage`, `containerTemplate.resources`, `containerTemplate.image.tag`, and `clickstack.clickstack.deployment.readinessProbe`. The deprecated `clickstack.hyperdx.deployment` key remains, as 3.8.0 still reads it.

### Chores

- **core-provider pin updated to 2.13.164** (0.1.96). The reason gate accepts a healthy non-True Ready row only when the `where` holds the `%NOT_PAUSED%` token and the pair is a Ready triple matching the token's expansion. Comments, docs, and CI scripts updated; the rendered output is unchanged.

- **Pause witness authorship documented** (0.1.95). `Synced/False/ReconcilePaused` is written by provider-runtime's reconciler (since before v1.27.0), not by core-provider's own code. From core-provider 2.13.164 (provider-runtime v1.31.0), provider-runtime also writes `Ready/Unknown/ReconcilePaused` when a spec change is pending. Comments in `default-alerts.yaml`, `values.yaml`, `docs/alerts.md`, and the definition alert test now reflect this. No SQL, expression, or values key changed.

- **Ready-reason checks follow core-provider 2.13.162** (0.1.92). `CompositionDefinition` moves `Ready/Unknown/NotObserved` to converging and adds five failed reasons. The checker passes unchanged; comments in `values.yaml` updated to reference the new tag.

### Tests

- Checkpoint exporter test reads output document by document.
- Tenant-shipper kind test pinned to `otel-collector-daemonset` 0.1.49.
- Definition-alerts test gains paused, 2.13.164, negative-control, and unpause cases for each alert.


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


