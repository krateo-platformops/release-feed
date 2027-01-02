### [krateo-platformops/installer 0.3.1124](https://github.com/krateo-platformops/installer/releases/tag/0.3.1124) — 2027-01-02

- Scripts reading `/api-info/names`, `/capabilities`, or `/swagger/doc.json` must now send a token or receive 401.
- Monitors checking `/readyz` must rely on status code instead of body content.
- Alerts counting `POST /jq` failures as 5xx must be updated to count 400.

[full note](notes/installer.md)

---

### [krateo-platformops/portal 1.8.335](https://github.com/krateo-platformops/portal/releases/tag/1.8.335) — 2027-01-02

Reader roles for developers, SREs, and reader groups now explicitly reference the RESTActions shipped in the release namespace. All three role types derive permissions from a single source list.
A new lint script ensures the permission list, shipped RESTActions, and RBAC roles remain synchronized. Updates to `docs/configuration.md` reflect the current role definitions.

[full note](notes/portal.md)

---

### [krateo-platformops/oasgen-provider 1.26.3](https://github.com/krateo-platformops/oasgen-provider/releases/tag/1.26.3) — 2027-01-02

- Resources no longer remain stuck in the `Creating` state indefinitely when a delegated create fails before leaving the process (e.g., name resolution failure, connection refused). This issue often occurred when the service restarted during creation. Previously, this prevented deletion and required manual annotation removal to recover.
- Connection reuse is disabled for delegated create calls to prevent duplicate provisioning sequences if a connection closes before answering.
- The ClusterRole now specifies explicit verbs (`create`, `get`, `update`, `delete`) on ServiceAccounts instead of using wildcards.

[full note](notes/oasgen-provider.md)

---

### [krateo-platformops/installer 0.3.1123](https://github.com/krateo-platformops/installer/releases/tag/0.3.1123) — 2027-01-02

*   Updates no longer trigger unnecessary Helm revisions for `alert-provider` and `krateo-observability`. Previously, the update step wrote unset settings even when they were absent, leaving empty settings behind. Now, settings are only cleared if present.
*   Declared `componentValues.keycloak-config-kog.snowplow.restActionsNamespace` and `componentValues.keycloak-config-kog.snowplow.endpointSecretName`. Neither has a default.
*   The Installer creates the namespace specified in `restActionsNamespace` but refuses names conflicting with other components or starting with `kube-`.

[full note](notes/installer.md)

---

### [krateo-platformops/observability 3.1.229](https://github.com/krateo-platformops/observability/releases/tag/3.1.229) — 2027-01-02

The `krateo-observability` chart has been updated to version 0.1.146.
**Audit Page Table Enhancements**
The `krateo_audit_page` view now supports a third set of columns (columns_version 3). The prepared table includes six new fields:

[full note](notes/observability.md)

---

### [krateo-platformops/installer 0.3.1122](https://github.com/krateo-platformops/installer/releases/tag/0.3.1122) — 2027-01-02

*   **Prerequisite:** `krateo-observability` version 0.1.130 or later must run before updating.
*   **Configuration:** Remove `core-provider.chartInspector.kinds` from your values if set; older charts refuse this setting.
*   **Rollback:** Rolling back below 0.3.1121 with `gate-writer` enabled requires manually lifting gates via ConfigMap edits before disabling the feature.

[full note](notes/installer.md)

---

### [krateo-platformops/showback 0.19.1](https://github.com/krateo-platformops/showback/releases/tag/0.19.1) — 2027-01-02

- Usage collector marks are no longer offered as tags.
- Tenant page Role and RoleBinding objects use new names (`showback-page-access`, `showback-costs-access`, `showback-budgets-access`). An upgrade Job removes the old objects.
- The default peers of the ingress rule now include the collector's child-reader.

[full note](notes/showback.md)

---

### [krateo-platformops/core-provider 2.13.210](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.210) — 2027-01-02

The composition controller no longer remains stuck on "no names found for …" when a kind is served late by the API server. Previously, querying a kind before it was fully available resulted in an empty answer cached for 48 hours or until restart. Empty answers are no longer stored, allowing subsequent passes to retry successfully.
Chart-inspector no longer fails to delete compositions when a hook of such a kind receives no rule in the derived role.
- All modules updated from plumbing v1.158.0 to v1.158.1.

[full note](notes/core-provider.md)

---

### [krateo-platformops/identity-lifecycle 0.38.1](https://github.com/krateo-platformops/identity-lifecycle/releases/tag/0.38.1) — 2027-01-02

*   Reads (list or single person) now wait at most five seconds total for identity provider interactions. If unanswered, the service stops querying and returns existing record data.
*   Errors affecting a specific person mark that row as unknown but allow the reading process to continue for others.
*   Missing tokens are treated as errors.

[full note](notes/identity-lifecycle.md)

---

### [krateo-platformops/installer 0.3.1121](https://github.com/krateo-platformops/installer/releases/tag/0.3.1121) — 2027-01-02

*   **Downgrade Path:** To downgrade below 0.3.1104, you must stop at 0.3.1103 first.
*   **Rollback to 0.3.1120:** If `gate-writer` was enabled, set `features.gateWriter` to `false` and remove `componentValues.gate-writer*` settings before downgrading.
*   **Deprecation:** `childAccess.collectorServiceAccount` is deprecated in `child-platform-profile-crd`. Use `childAccess.readers`.

[full note](notes/installer.md)

---

### [krateo-platformops/observability 3.1.228](https://github.com/krateo-platformops/observability/releases/tag/3.1.228) — 2027-01-02

- The `auditPage.refreshSeconds` configuration value now accepts integers between 10 and 120.
- The `krateo_audit_page` view includes 24 additional columns. Data populates in a secondary table and switches into the main view once daily filling and checks are complete.
- A new `krateo_audit_page_state` view indicates whether the prepared table is ready, its completion timestamp, and the active column set.

[full note](notes/observability.md)

---

### [krateo-platformops/installer 0.3.1120](https://github.com/krateo-platformops/installer/releases/tag/0.3.1120) — 2027-01-02

- Updates `oasgen-provider`, `oasgen-provider-crd`, and `controller-render-service` from 1.18.0 to 1.24.2.
- All controllers generated by `oasgen-provider` will restart once during the upgrade.
- Controller pods now include the `ogen.krateo.io/api-group` label.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1119](https://github.com/krateo-platformops/installer/releases/tag/0.3.1119) — 2027-01-02

*   **Custom Policy Roles:** If you have policies targeting kinds other than Pods, Services, Deployments, StatefulSets, DaemonSets, ReplicaSets, Jobs, or CronJobs, apply the necessary read role before upgrading.
*   **Downgrade Path:** To downgrade below version 0.3.1104, you must stop at 0.3.1103 first. When downgrading to 0.3.1118, remove `componentValues.kyverno.kyverno.secretTriggers.enabled` from your values.
*   Updated Kyverno chart from 3.9.6 to 3.9.7.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1118](https://github.com/krateo-platformops/installer/releases/tag/0.3.1118) — 2027-01-02

- Keycloak restarts once during upgrade; sign-in is unavailable until pods are ready.
- `KeycloakUser` resources with inline password `value` must be updated to use `valueSecretRef` or `secretDataSecretRef` before upgrading. Inline values are now refused.
- Set `db.cloudnativepg.serviceAccount` to `existing` and define `db.cloudnativepg.imageName` for existing databases before applying. Once set, `imageName` must not be removed.

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.8.256](https://github.com/krateo-platformops/frontend/releases/tag/1.8.256) — 2027-01-02

- The assistant's panel now displays publish stages with their state during a build. Stage names follow the selected language.
- Long notes in list rows wrap within the row.
- On mobile, the date range calendar opens next to the field and stays within the window.

[full note](notes/frontend.md)

---

### [krateo-platformops/core-provider 2.13.209](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.209) — 2027-01-02

A new setting `chartInspector.kinds.mode` controls which Kubernetes kinds the chart-inspector can read. The default is `off`, preserving previous rendering behavior.
*   **`on`**: Reads only kinds listed in the chart, cluster CRDs, and `chartInspector.kinds.additional`.
*   **`report`**: Reads every kind but logs what `on` would restrict.

[full note](notes/core-provider.md)

---

### [krateo-platformops/installer 0.3.1117](https://github.com/krateo-platformops/installer/releases/tag/0.3.1117) — 2027-01-02

- **git-provider 0.19.0:** `secretRef`, `usernameRef`, and `configMapKeyRef` must reference objects in the resource's own namespace. Cross-namespace references are refused.
- **Kubernetes version:** Kubernetes 1.30 or later is required.
- **Upgrade:** Count resources requiring changes before updating. If `git-provider` and `git-provider-crd` are in `components`, update both to 0.19.0 or remove both.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1116](https://github.com/krateo-platformops/installer/releases/tag/0.3.1116) — 2027-01-02

*   **Downgrade Steps:** To downgrade below this version, remove new settings from your values first. Older versions drop them without warning.
    *   To downgrade below `0.3.1113`, stop at `0.3.1113` first (older versions do not recognize `zendesk-organisations-crd`).
    *   To downgrade below `0.3.1104`, stop at `0.3.1103` first (older versions do not recognize `gate-writer`).

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1115](https://github.com/krateo-platformops/installer/releases/tag/0.3.1115) — 2027-01-02

- If `customRoles.namePrefix` was changed in `krateo-capability-roles`, set `componentValues.portal.adminReadCustomRolePrefix` to the same value.
- To downgrade to 0.3.1114, remove `componentValues.portal.adminReadCustomRolePrefix`, `componentValues.resources-page.logsNamespace`, and `componentValues.clusters-page.serviceDeskNamespace` from values first.
- To downgrade below 0.3.1104, stop at 0.3.1103 first.

[full note](notes/installer.md)

---

### [krateo-platformops/core-provider 2.13.208](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.208) — 2027-01-02

The `core-provider` Helm chart now explicitly lists verbs in its ClusterRole. A new test enforces this configuration to prevent broader permissions.
There are no changes to CRDs, status fields, or controller logic. Upgrade paths have been verified without Helm revision issues or API server refusals.

[full note](notes/core-provider.md)

---

### [krateo-platformops/cmp-usage-collector 0.16.0](https://github.com/krateo-platformops/cmp-usage-collector/releases/tag/0.16.0) — 2027-01-02

**Order Labels as Cost Tags**
The collector can now propagate order labels as tags on compute and storage records and ledger entries. Enable via `childReader.orderTags.enabled` (off by default).
*   Only keys on a published list are taken, limited to 16 per order.

[full note](notes/cmp-usage-collector.md)

---

### [krateo-platformops/observability 3.1.227](https://github.com/krateo-platformops/observability/releases/tag/3.1.227) — 2027-01-02

*   `krateo-otlp-receiver` 0.1.1 now takes certificates from cert-manager.
*   `clickhouse-operator` 0.1.8 has updated rights in the namespaces it watches.
*   `otel-collector-daemonset` 0.1.78 node agent reads kubelet `nodes/stats` and `nodes/pods`.

[full note](notes/observability.md)

---

### [krateo-platformops/installer 0.3.1114](https://github.com/krateo-platformops/installer/releases/tag/0.3.1114) — 2027-01-02

Downgrading to 0.3.1113 or earlier requires manual cleanup. You must remove declared settings from your values and the Installer object before reverting. Specifically, remove all keys under `selfservicePlatform`. If present, even as empty text, the older Installer cannot render charts (conditions `ChartRenderable` and `Ready` become `False`).
*   If `child-tenancy-tenants` was used, end tenancy according to `selfservice-krateo` documentation before removing settings.
*   To downgrade below 0.3.1104, stop at 0.3.1103 first due to the `gate-writer` component.

[full note](notes/installer.md)

---

### [krateo-platformops/core-provider 2.13.207](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.207) — 2027-01-02

*   **Failed upgrades and installs no longer spam revisions.** Retries now use growing pauses (30s–10m for Kubernetes refusals, 1s–30s for others) instead of ~6 attempts per minute. If you repair a failure externally, request a reconciliation (`krateo.io/reconcile-requested-at`) to avoid waiting up to 10 minutes for the next attempt.
*   **Authn tokens refresh immediately on 401.** Definitions and compositions no longer stagnate after authn key rotation or ServiceAccount mapping changes. Requires snowplow plumbing v1.36.0+.
*   **Controller Deployments preserve annotations and labels.** Writes no longer strip `deployment.kubernetes.io/revision` or manual annotations, preventing unnecessary restarts and generation bumps.

[full note](notes/core-provider.md)

---

### [krateo-platformops/installer 0.3.1113](https://github.com/krateo-platformops/installer/releases/tag/0.3.1113) — 2027-01-02

*   **Database Backup:** Back up the showback database before updating. The schema changes on first start.
*   **Billing Calculation:** Compute amounts may decrease. Billing now uses request alone unless `childReader.useFigures: "bill"` is configured.
*   **Service Interruption:** Showback restarts during update; cost pages may be unavailable for up to one minute.

[full note](notes/installer.md)

---

### [krateo-platformops/identity-lifecycle 0.38.0](https://github.com/krateo-platformops/identity-lifecycle/releases/tag/0.38.0) — 2027-01-02

- Update the CRDs before applying this release.
- `UserLifecycle` resources accept a new optional `spec.deletedAccountID` field to identify an account removed from the identity provider.
- When `userLifecycle.platformUsername.retire` is enabled, the controller ends remaining access and retires the username so it is preserved but unassignable.

[full note](notes/identity-lifecycle.md)

---

### [krateo-platformops/identity-lifecycle 0.37.0](https://github.com/krateo-platformops/identity-lifecycle/releases/tag/0.37.0) — 2027-01-02

- **Groups service:** Group changes are now processed sequentially across all service copies, restoring behavior from version 0.34.2.
- **People service:** The OpenAPI 3.1 document is now served at `GET <people.prefix>/openapi.json`.
- **Account list tracking:** The `userLifecycle.accountList` setting (off by default) enables the controller to maintain a list of blocked and deleted accounts in object storage.

[full note](notes/identity-lifecycle.md)

---

### [krateo-platformops/alert-provider 0.2.125](https://github.com/krateo-platformops/alert-provider/releases/tag/0.2.125) — 2027-01-02

- The `key-bootstrap` Job now deploys within the release's namespace.
- The analysis role now names the four role kinds.

[full note](notes/alert-provider.md)

---

### [krateo-platformops/identity-lifecycle 0.36.0](https://github.com/krateo-platformops/identity-lifecycle/releases/tag/0.36.0) — 2027-01-02

*   **Account Deletion:** Accounts can be requested for deletion and withdrawn in the people service. A specific right controls this action.
*   **Username Lifecycle:** Usernames can be blocked at authentication when access ends. Upon account deletion, usernames are retired; the name is kept but cannot be reassigned.
*   **Invitations:** Invitations can be configured to delete after a period.

[full note](notes/identity-lifecycle.md)

---

### [krateo-platformops/openbao 0.3.1](https://github.com/krateo-platformops/openbao/releases/tag/0.3.1) — 2027-01-02

*   **Store Isolation:** Deletion rules, request policies, sign-in bindings, and Roles are now named using namespace, release, and a short hash. Multiple stores with the same release name can now run in different namespaces with isolated rules. Upgrading from 0.2.1 ensures exactly one set of these objects remains.
*   **Backup Status:** The status line and status ConfigMap now report the time of the last successful backup.
*   **Alerts:** New alerts trigger if a backup is overdue or before the KMIP client certificate expires.

[full note](notes/openbao.md)

---

### [krateo-platformops/installer 0.3.1112](https://github.com/krateo-platformops/installer/releases/tag/0.3.1112) — 2027-01-02

*   Remove the temporary `authn-crd` component entry from your values file if it was added for the 0.3.1111 upgrade.
*   Updated `authn` and `authn-crds` to 0.126.0.
*   Enables username moving and retirement, account hashing in tokens, and new audit counters.

[full note](notes/installer.md)

---

### [krateo-platformops/identity-lifecycle 0.34.2](https://github.com/krateo-platformops/identity-lifecycle/releases/tag/0.34.2) — 2027-01-02

Changes to a single group are now made one after the other. A change holds a Lease from the first read of its group to its end, in every copy of the service.
The Helm chart creates the Leases and the rights to get and update them.
A deletion reads the people once more right before it.

[full note](notes/identity-lifecycle.md)

---

### [krateo-platformops/portal 1.8.334](https://github.com/krateo-platformops/portal/releases/tag/1.8.334) — 2027-01-01

The audit page now displays labels for more records, shows emergency access details, and indicates who received what. The activity chart counts each record once at the time of first delivery.
Blueprints currently being deleted now display their status, and no new versions are submitted for them. Compositions with unknown health status now explain why.
Grant names and labels are valid for every group name. Roles written by the admins policy are checked by the API server. The list of recurring errors reads the log once.

[full note](notes/portal.md)

---

### [krateo-platformops/observability 3.1.226](https://github.com/krateo-platformops/observability/releases/tag/3.1.226) — 2027-01-01

*   **krateo-portal-rollup 0.1.7**: Existing installations must recreate views and tables and perform a new backfill. The feature is off by default. See `docs/portal-rollups.md`.
*   **krateo-otlp-receiver 0.1.0**: New chart available to receive platform telemetry export over HTTP/gRPC with TLS and token. Logs arrivals and optionally stores records to a volume when `store.enabled` is set. Certificate and token are sourced from Secrets.
*   **krateo-observability 0.1.143**: Audit page table and views now accept time ranges, preventing full table reads for day-specific queries. Login snowplow_reader can query `otel_traces_trace_id_ts`.

[full note](notes/observability.md)

---

### [krateo-platformops/installer 0.3.1111](https://github.com/krateo-platformops/installer/releases/tag/0.3.1111) — 2027-01-01

- `otel-collector-tailsampling` 0.1.34 requires Kubernetes 1.30 or later.
- Custom `otel-collector-daemonset` configurations for `addressMinimisation.audit.exactAddress.actions` or `processors.transform.log_statements` now override chart defaults which have changed. Compare your values with the new defaults.
- Rollback below 0.3.1104 requires stopping at 0.3.1103 first due to the `gate-writer` component.

[full note](notes/installer.md)

---

### [krateo-platformops/showback 0.18.3](https://github.com/krateo-platformops/showback/releases/tag/0.18.3) — 2027-01-01

Costs pages, usage tables, and exports now display quantities with human-readable units, such as core-hours, GiB-hours, instance-hours, counts, or amounts. Composition pages show the average price per unit. Where a quantity cannot be calculated, the interface explains why.
Existing costs, prices, ratings, and stored quantities remain unchanged.
*   `GET /v1/showback` and `GET /v1/composition-items` now return `usage`, `usageUnit`, and `usageState`.

[full note](notes/showback.md)

---

### [krateo-platformops/audit v0.40.0](https://github.com/krateo-platformops/audit/releases/tag/v0.40.0) — 2027-01-01

Events now support an optional `krateo.request.claimed_addresses` field. It records addresses named by `X-Forwarded-For` and `X-Real-Ip` headers in canonical form.
Limits for `claimed_addresses`:
- Last 32 entries.

[full note](notes/audit.md)

---

### [krateo-platformops/installer 0.3.1110](https://github.com/krateo-platformops/installer/releases/tag/0.3.1110) — 2027-01-01

*   **Downgrading below 0.3.1104:** You must stop at version 0.3.1103 first. Older versions refuse the step because they do not recognize the component gate-writer.
*   **Existing `expose: false` settings:** If your values already specify `expose: false` for a component with a public address, that address is now removed. Previously, this setting was ignored. The component's Service becomes `ClusterIP`, and its route, listener, and certificate name are removed. Consult `docs/api.md` before applying this to authn, snowplow, keycloak, or frontend.
*   `exposure.signInMaintenance`: Takes public sign-in routes offline for maintenance.

[full note](notes/installer.md)

---

### [krateo-platformops/observability 3.1.225](https://github.com/krateo-platformops/observability/releases/tag/3.1.225) — 2027-01-01

*   Upgrade `otel-collector-daemonset` before updating programs that write `krateo.request.claimed_addresses`. Downgrading below version 0.1.77 requires resetting senders of this field first.
*   Enabling `config.securityLogs` in `otel-collector-daemonset` requires `krateo-observability` 0.1.134 with `securityLogs` enabled.
*   **otel-collector-daemonset 0.1.77**: `krateo.request.claimed_addresses` in audit records is shortened similarly to `krateo.request.source_ips`. If there are more than 8 entries, the first 8 and the last remain, with `::/0` representing the others. Non-audit log records no longer keep this field.

[full note](notes/observability.md)

---

### [krateo-platformops/access-review 0.2.15](https://github.com/krateo-platformops/access-review/releases/tag/0.2.15) — 2027-01-01

- Upgrade `access-review-crds` before applying this release.
- **Revoked Grant Verification:** The controller now verifies revoked subjects against the apiserver before writing the report. Grants still present are reported as `StillGranted`; those unreadable within an hour are `NotConfirmed`. Revoked rights that are re-granted are listed in the status for 30 days after the campaign closes.
- **Deletion Performance:** Access review deletion completes faster when the receiver is temporarily unavailable. In tested scenarios, deletion took 30 to 33 seconds instead of 171 to 179 seconds.

[full note](notes/access-review.md)

---

### [krateo-platformops/installer 0.3.1109](https://github.com/krateo-platformops/installer/releases/tag/0.3.1109) — 2027-01-01

*   Downgrading to 0.3.1108 requires the `kyverno` and `cert-manager` namespaces to exist if their definitions are served.
*   Downgrading below 0.3.1104 requires stopping at 0.3.1103 first.
*   The Installer no longer blocks when a component with its own namespace (e.g., kyverno, cert-manager) is disabled but its definition remains served. Previously, the Installer stayed not Ready with `namespaces "kyverno" not found`.

[full note](notes/installer.md)

---

### [krateo-platformops/oasgen-provider 1.26.2](https://github.com/krateo-platformops/oasgen-provider/releases/tag/1.26.2) — 2027-01-01

- **Redaction of encoded values:** Value-based redaction now covers encoded forms of registered values. Previously, if an encoder rewrote a value (e.g., via JSON escaping), it was not matched against the dump and could appear unredacted. Sensitive data is now hidden regardless of wire formatting.
- **Release gate reliability:** The published-chart gate now correctly executes retry logic and has an increased timeout budget. Previously, the step exited immediately due to shell error handling, and the time budget was insufficient for actual release durations.
- README install pins updated from 1.26.1 to 1.26.2.

[full note](notes/oasgen-provider.md)

---

### [krateo-platformops/audit v0.39.0](https://github.com/krateo-platformops/audit/releases/tag/v0.39.0) — 2027-01-01

This release expands audit record fields for identity provider administration, impersonation, and access requests. Existing records without these fields are processed as in v0.38.0.
**Identity Provider Administration**
- `idp.admin.*` records now include the identity provider writer's person, group ID, group path, and groups associated with a created account.

[full note](notes/audit.md)

---

### [krateo-platformops/installer 0.3.1108](https://github.com/krateo-platformops/installer/releases/tag/0.3.1108) — 2027-01-01

- Updated `frontend` to 1.8.255, `alert-provider` to 0.2.122, and `krateo-tag-governance` to 0.13.0.
- `frontend-crds`, `builder-gate`, and `alert-provider-crd` were updated to match their respective components.
- The `alert-provider` now supports the `config.alertNotEvaluatingAfter` key (no default set).

[full note](notes/installer.md)

---

### [krateo-platformops/sse-proxy 1.13.1](https://github.com/krateo-platformops/sse-proxy/releases/tag/1.13.1) — 2027-01-01

- Corrected `GET /events` to compare time bounds on both `Timestamp` and `TimestampTime` columns. This prevents log entries from being skipped when `otel_logs` is partitioned or ordered by either column.

[full note](notes/sse-proxy.md)

---

### [krateo-platformops/showback 0.18.2](https://github.com/krateo-platformops/showback/releases/tag/0.18.2) — 2027-01-01

*   **Admin Costs Tab:** Fixed an issue where using the "Group by tag" or "Only this tag" filters could result in a notice or an empty table when combined with other filters.
*   Updated OpenTelemetry to 1.48.0 and brotli to 1.2.7.

[full note](notes/showback.md)

---

### [krateo-platformops/alert-provider 0.2.124](https://github.com/krateo-platformops/alert-provider/releases/tag/0.2.124) — 2027-01-01

*   `CheckNoVerdict` requests now restrict reason codes. Only five specific codes are retained, each mapped to a fixed provider sentence in the prompt. Any other code or form is dropped, though the exit code remains.
*   Additional text in the request does not reach the prompt, status, or logs.

[full note](notes/alert-provider.md)

---

### [krateo-platformops/observability 3.1.224](https://github.com/krateo-platformops/observability/releases/tag/3.1.224) — 2027-01-01

- Metric alerts configured to open incidents (`opensIncident`) require `alert-provider` version 0.2.110 or later.
- **otel-collector-tailsampling 0.1.34**: Pods serve for 40 seconds during shutdown; `terminationGracePeriodSeconds` is 75.
- **krateo-store-backup 0.1.9**: Supports restoring backups created with a shorter retention period.

[full note](notes/observability.md)

---

### [krateo-platformops/frontend 1.8.255](https://github.com/krateo-platformops/frontend/releases/tag/1.8.255) — 2027-01-01

- Install the `frontend-crds` chart of the same version together with the `frontend` chart.
- Snowplow version 1.12.101 or later is required.
- The chart value `config.api.SNOWPLOW_IDENTITY_INJECTION` no longer has an effect, though existing values files remain valid.

[full note](notes/frontend.md)

---

### [krateo-platformops/alert-provider 0.2.123](https://github.com/krateo-platformops/alert-provider/releases/tag/0.2.123) — 2027-01-01

The agent now answers correction requests with only the `howToFix` fields it changes, merging them into the first report instead of requesting a full report refresh.
*   **Configuration:** New option `config.correctionPatch` (default `true`). Set to `false` to always request the whole report during correction.
*   **Patch Consistency:** `apply`, `applyAction`, and `rollback` must be included together in a patch if changed. Removing `applyAction` requires setting it to `null`.

[full note](notes/alert-provider.md)

---

### [krateo-platformops/installer 0.3.1107](https://github.com/krateo-platformops/installer/releases/tag/0.3.1107) — 2027-01-01

*   **authn configuration:** If you set `componentValues.authn.env.AUTHN_PEOPLE_INCLUDE_ACCOUNT`, remove it. Use `componentValues.authn.people.includeAccount` instead. The chart refuses the old environment variable.
*   **alert-provider namespaces:** Alerts outside the platform's namespace now see only their own namespace rows. If you have existing Alerts outside the platform namespace, add their namespace to `componentValues.alert-provider.config.platformNamespaces`.
*   **Request form routing:** If your request form has its own route (`componentValues.identity-lifecycle.accessRequest.intake.route.enabled`), it no longer publishes on a second host. Use the address on the portal's host.

[full note](notes/installer.md)

---

### [krateo-platformops/oasgen-provider 1.26.1](https://github.com/krateo-platformops/oasgen-provider/releases/tag/1.26.1) — 2027-01-01

*   Controllers stuck in an unready state due to an older render now correctly receive updates when the provider is upgraded. Previously, the readiness gate incorrectly reported `ResourceUpToDate: true`, preventing the update path from re-rendering the controller.
*   Event messages and logs no longer incorrectly state that refused verbs (403) will not be retried. Refused verbs are retried on every resync; only the text was misleading.
*   Corrected documentation to reflect that the provider writes secretRef Roles, not the controller. The docs previously described behavior removed in 0.56.0. Role naming conventions and ownership details are updated for accuracy during privilege auditing.

[full note](notes/oasgen-provider.md)

---

### [krateo-platformops/audit v0.38.0](https://github.com/krateo-platformops/audit/releases/tag/v0.38.0) — 2027-01-01

- **Username Management:** Added `authn.username.move` to transfer usernames to a new account (3 keys, 9 denial reasons) and `authn.username.retire` to permanently retire usernames (1 key, 6 denial reasons).
- **Deletion Records:** Introduced `user.deletion_request`, `user.deletion_withdraw`, `accountinvitation.retention_delete`, and `userlifecycle.retention_delete` to schedule record deletion after a period.
- **Schema Updates:** Person ID (UUID) is now optional on four controller actions. Account realm is optional on nine controller and action writer actions.

[full note](notes/audit.md)

---

### [krateo-platformops/identity-lifecycle 0.35.0](https://github.com/krateo-platformops/identity-lifecycle/releases/tag/0.35.0) — 2027-01-01

*   Upgrade the CRDs chart before applying this version.
*   Added the optional `people` service (chart: `people`), disabled by default.
*   Allows members of a configured administrators group to list identity provider accounts, view access details, end access, and restore access by writing `UserLifecycle` objects.

[full note](notes/identity-lifecycle.md)

---

### [krateo-platformops/installer 0.3.1106](https://github.com/krateo-platformops/installer/releases/tag/0.3.1106) — 2027-01-01

*   `blueprint-render-service` limits outgoing connections by default. For chart sources on a private address, configure `config.privateChartHosts` and `networkPolicy` under `componentValues.blueprint-render-service`.
*   The installer no longer passes `vertexAI` to `model-configs`. Gemini is selected for three slots only when models do not go through the agent gateway and no local model is used.
*   Assistant conversations are retained for 90 days by default (`componentValues.kagent.postgres.retention.sessionDays`).

[full note](notes/installer.md)

---

### [krateo-platformops/observability 3.1.223](https://github.com/krateo-platformops/observability/releases/tag/3.1.223) — 2027-01-01

- `krateo-audit-worm` verifier pods now use the label `app: <name>-verify`. Update network policies admitting clients to the key service to allow this label.
- New alert `sre-export-records-not-delivered` reports undelivered export records or collector startup errors. Requires `otel-collector-export` 0.1.10 or later with `selfTelemetry.endpoint`.
- Seal table schema adds four columns automatically without restart.

[full note](notes/observability.md)

---

### [krateo-platformops/alert-provider 0.2.122](https://github.com/krateo-platformops/alert-provider/releases/tag/0.2.122) — 2027-01-01

Alerts whose queries fail continuously now trigger incidents in the Alert's namespace. This occurs when a query fails for the duration configured in `alertNotEvaluatingAfter` (default 30m, minimum 5m). Set this value to `0` to disable the feature.
*   Incidents name the Alert, severity, and failure type (`QUERY_ERROR` or `QUERY_TIMEOUT`).
*   Incidents carry the label `observability.krateo.io/not-evaluated` and close automatically after two successful evaluation passes.

[full note](notes/alert-provider.md)

---

### [krateo-platformops/sse-proxy 1.13.0](https://github.com/krateo-platformops/sse-proxy/releases/tag/1.13.0) — 2027-01-01

- Added optional sign-in validation for `/events`, `/audit`, `/openapi.json`, and notification streams via `SIGN_IN_CHECK_URL`. Disabled by default.
- Validation requires Snowplow 1.12.106 or later to set the check address correctly.
- Returns 401 for session end or missing credentials; 503 for blocked users or unavailable keys.

[full note](notes/sse-proxy.md)

---

### [krateo-platformops/portal 1.8.333](https://github.com/krateo-platformops/portal/releases/tag/1.8.333) — 2027-01-01

*   **Action Visibility:** Actions that cannot be used are now visible but greyed out, displaying the reason why they are unavailable instead of being hidden.
*   **Service Desk Queue:** The queue now lists all organization requests for users with read permissions.
*   **Blueprint Navigation:** Submitting a new blueprint version now redirects to the version's status page. Versions without critical actions explicitly indicate this status.

[full note](notes/portal.md)

---

### [krateo-platformops/alert-provider 0.2.121](https://github.com/krateo-platformops/alert-provider/releases/tag/0.2.121) — 2027-01-01

Alerts monitoring the provider's logs for error text must match the beginning of the line (e.g., `refused: HyperDX answered`) instead of searching for words within the error text.
- **Reanalysis:** `status.reanalysis.feedback` for `CheckNoVerdict` requests now provides the check and its exit code rather than printed output. This enables the assistant to run script reads directly to determine why a check gave no verdict.
- **Error Logging:** Log lines and incidents now identify the specific field and rule for failures, including scripts unable to run, values outside limits, failed calls by HTTP status, or timeouts.

[full note](notes/alert-provider.md)

---

### [krateo-platformops/cmp-usage-collector 0.15.0](https://github.com/krateo-platformops/cmp-usage-collector/releases/tag/0.15.0) — 2027-01-01

OpenStack usage records now include the name of the blueprint instance they belong to.
Servers, volumes, snapshots, and floating IPs can optionally generate individual records with their own tags. The project's sum remains unchanged. This feature is off by default.

[full note](notes/cmp-usage-collector.md)

---

### [krateo-platformops/openbao 0.3.0](https://github.com/krateo-platformops/openbao/releases/tag/0.3.0) — 2027-01-01

*   With `unseal.mode shamir`, every server must be unsealed by hand before the next one restarts. Read "Before you upgrade" in CHANGELOG.md before upgrading.
*   **Readiness:** Sealed servers are no longer `Ready`. Rolling updates stop at the first server that does not open. PodDisruptionBudget protects open servers and allows sealed eviction.
*   **Self-Initialization:** Added `selfInit` for key store self-initialisation (off by default). Pod 0 asks peers only while it could initialise.

[full note](notes/openbao.md)

---

### [krateo-platformops/alert-provider 0.2.120](https://github.com/krateo-platformops/alert-provider/releases/tag/0.2.120) — 2027-01-01

Alerts outside the release namespace now see only rows of their own namespace. To restore cross-namespace access, you must add the Alert's namespace to `config.platformNamespaces`.
Before upgrading, identify affected Alerts:
```

[full note](notes/alert-provider.md)

---

### [krateo-platformops/observability 3.1.222](https://github.com/krateo-platformops/observability/releases/tag/3.1.222) — 2027-01-01

*   Updated alerts receive a new rule mark (`observability.krateo.io/alert-rule`). If an updated alert is firing during the upgrade, it will open a second incident.
*   **OOM Detection:** `sre-pod-oomkilled` reports containers stopped at their memory limit on the first occurrence. This requires `otel-collector-deployment 0.3.41` or later; older versions only count events.
*   **Event Alerts:** Eleven Kubernetes event alerts now judge by when the event was last seen. Old events written again no longer trigger counts.

[full note](notes/observability.md)

---

### [krateo-platformops/installer 0.3.1105](https://github.com/krateo-platformops/installer/releases/tag/0.3.1105) — 2027-01-01

Helm template comments are now stripped before packaging. This reduces the size of the Helm release Secret, as comments previously accounted for over half of the template content. The rendered chart output remains unchanged.
New validation scripts verify consistency between source and packaged templates using Go's template parser. The shared release workflow was updated from 3.8.0 to 3.24.0 to support the `template_comments_strip` option.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1104](https://github.com/krateo-platformops/installer/releases/tag/0.3.1104) — 2026-12-31

*   **Selfservice Line Update:** Updates from 0.2.173 to 0.2.177.
*   **Pre-Update Configuration:** If `features.selfservice` is enabled, set `componentValues.child-platform-profile.childKrateo.ssoFederation.chart.version: "0.4.1"` before updating. Remove this setting once `selfservicePlatform.postgres-image` is set and selfservice-krateo reaches 0.2.177.
*   **Git Provider Tokens:** If the platform provides Git login, define customers in `selfservicePlatform.git-provider-token-tenants` before raising selfservice-krateo. If unset, no customers receive tokens.

[full note](notes/installer.md)

---

### [krateo-platformops/identity-lifecycle 0.34.1](https://github.com/krateo-platformops/identity-lifecycle/releases/tag/0.34.1) — 2026-12-31

*   Group responses now explicitly carry `"description": ""` when a group has no description, enabling clients to offer editing.
*   The `description` key is omitted only when the identity provider keeps no descriptions.
*   The OpenAPI document reflects this behavior.

[full note](notes/identity-lifecycle.md)

---

### [krateo-platformops/oasgen-provider 1.26.0](https://github.com/krateo-platformops/oasgen-provider/releases/tag/1.26.0) — 2026-12-31

- **Controller panic on paginated responses:** Fixed a panic ("cannot deep copy int") occurring when paginated `get` responses contain integer values. Previously, this caused the controller to enter BackOff and never become ready for affected kinds.
- **RBAC restoration:** Generated controllers now detect if rendered RBAC resources are deleted and redeploy them. Previously, the controller remained unready indefinitely if RBAC was removed manually.
- **Digest-key label:** Repaired digest-key label handling (carried from 1.25 line).

[full note](notes/oasgen-provider.md)

---

### [krateo-platformops/helm-render-service 0.11.0](https://github.com/krateo-platformops/helm-render-service/releases/tag/0.11.0) — 2026-12-31

- The `inspect` functionality now names the blueprint's resource and the Custom Resource Definitions (CRDs) shipped by the chart.
- Updated shared CI workflows to 3.20.0.

[full note](notes/helm-render-service.md)

---

### [krateo-platformops/installer 0.3.1103](https://github.com/krateo-platformops/installer/releases/tag/0.3.1103) — 2026-12-31

- Updated snowplow and snowplow-crd from 1.12.103 to 1.12.104; the snowplow component will restart once during upgrade and may use increased memory with many cached answers.

[full note](notes/installer.md)

---

### [krateo-platformops/identity-lifecycle 0.34.0](https://github.com/krateo-platformops/identity-lifecycle/releases/tag/0.34.0) — 2026-12-31

*   **UserLifecycle:** Deactivation now records `status.accountNotFound` when no account exists for the username. If an account appears later, it remains unchanged and the `NamesChecked` condition is set to `False` with reason `AccountChanged`.
*   **UserLifecycle:** Authentication is requested again immediately before an access mark is set.
*   **Dependencies:** OpenTelemetry modules updated to 1.48.0 (log exporter to 0.24.0). No change in behaviour.

[full note](notes/identity-lifecycle.md)

---

### [krateo-platformops/installer 0.3.1102](https://github.com/krateo-platformops/installer/releases/tag/0.3.1102) — 2026-12-31

*   **Helm Values Required:** New `otel-collector-export` keys must be set via Helm values files. `kubectl patch` or `kubectl edit` will drop them with only a warning.
*   **Upgrade Continuity:** Keep your `componentValues.otel-collector-export` block and its entry in `components` in every values file during upgrade. Omitting them reverts configuration to installer defaults.
*   **Chart Compatibility:** Keys for `child-platform-profile` and `showback` require chart versions newer than those pinned in this installer (e.g., `componentVersions` 0.2.175+). Older charts will refuse these keys.

[full note](notes/installer.md)

---

### [krateo-platformops/blueprint-contract-spec 2.1.0](https://github.com/krateo-platformops/blueprint-contract-spec/releases/tag/2.1.0) — 2026-12-31

- **SSO Authentication:** The `sso.requiresAcr` field defines the authentication level required to sign in to the service's console.
- **Tag Keys:** Tag keys now accept dots (`.`).
- **Compatibility:** Charts that validated previously continue to validate.

[full note](notes/blueprint-contract-spec.md)

---

### [krateo-platformops/observability 3.1.221](https://github.com/krateo-platformops/observability/releases/tag/3.1.221) — 2026-12-31

- `auditCollector.resources.limits.memory` default is now 1 GiB.
- Collector pods restart once during upgrade. Update the tail-sampling collector first, then node agents when Ready.
- Before reverting to `otel-collector-daemonset` 0.1.72, remove values: `gatewayLogNamespaces`, `platformNamesOnPushedMetrics`, `jsonOnlyContainers`, `networkPolicy`, and `auditCollector.memory`.

[full note](notes/observability.md)

---

### [krateo-platformops/provider-runtime v1.38.2](https://github.com/krateo-platformops/provider-runtime/releases/tag/v1.38.2) — 2026-12-31

Updates OpenTelemetry modules and OTLP exporters from 1.47.0 to 1.48.0.

[full note](notes/provider-runtime.md)

---

### [krateo-platformops/installer 0.3.1101](https://github.com/krateo-platformops/installer/releases/tag/0.3.1101) — 2026-12-31

- Upgrade CRDs before their corresponding charts: `frontend-crd` before `frontend`, `authn-crd` before `authn`, and `access-review-crd` before `access-review`.
- The `authn` chart now rejects malformed names, hosts, Secret keys, and image references. Verify `componentValues.authn`.
- The `access-review` telemetry endpoint must be reachable, or set `otel.auditLogs` to `off`.

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.8.254](https://github.com/krateo-platformops/frontend/releases/tag/1.8.254) — 2026-12-31

- Administrators must install the `frontend-crds` chart of the same version together with the frontend chart.
- **Navigation:** A back button is now available to return to the previous page where applicable.
- **Confirmations:** Forms can now require confirmation only when specific field values are present, such as when scaling a component to zero.

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.1100](https://github.com/krateo-platformops/installer/releases/tag/0.3.1100) — 2026-12-31

*   **Prerequisite Updates:** Before upgrading, ensure `krateo-observability` is at least `0.1.130` and `otel-collector-daemonset` is at least `0.1.60`.
*   **Environment Variables:** If `SECRET_REFERENCES_NAMESPACE` or `SECRET_REFERENCES_SERVER` are set manually in `env`, `cdc.env`, or `chartInspector.env`, remove them. Use `secretReferences` instead, or the core-provider chart will fail.
*   **CRD Persistence:** `core-provider-crds` now remain in the cluster after `helm uninstall`. **Warning:** Do not uninstall or switch off `core-provider-crds` on version `0.3.1099` before upgrading. Those CRDs are deleted during uninstall, which removes every definition.

[full note](notes/installer.md)

---

### [krateo-platformops/provider-runtime v1.38.1](https://github.com/krateo-platformops/provider-runtime/releases/tag/v1.38.1) — 2026-12-31

*   Fixed an issue where `RemoveFinalizer` was not called during cleanup of deleted objects carrying credential records if the runtime's finalizer was missing. Provider cleanup logic now executes correctly in this scenario.

[full note](notes/provider-runtime.md)

---

### [krateo-platformops/showback 0.18.1](https://github.com/krateo-platformops/showback/releases/tag/0.18.1) — 2026-12-31

*   Crossed budget thresholds now appear in the portal's notification bell. These events are classified as Warnings.

[full note](notes/showback.md)

---

### [krateo-platformops/installer 0.3.1099](https://github.com/krateo-platformops/installer/releases/tag/0.3.1099) — 2026-12-31

- `clickstack-agent` is no longer installed unless the ClickHouse server is also installed. Existing ClickHouse servers are retained and reported.
- Assistants no longer reference tool servers that are not installed. This prevents configuration errors where assistants name missing servers due to mismatched feature flags (e.g., `features.coreAgents` enabled while `features.specialistAgents` is disabled).
- The installer now disables references to tool servers if the server is disabled or set to `registerOnly`.

[full note](notes/installer.md)

---

### [krateo-platformops/showback 0.18.0](https://github.com/krateo-platformops/showback/releases/tag/0.18.0) — 2026-12-31

- Repair of unrated usage is now disabled by default.
- Requires frontend and frontend-crds minimum version 1.8.250.
- Costs pages indicate when compute usage was not measured for part of the period.

[full note](notes/showback.md)

---

### [krateo-platformops/frontend 1.8.253](https://github.com/krateo-platformops/frontend/releases/tag/1.8.253) — 2026-12-31

- `navigate` actions no longer accept the `resourceRefId` field. Custom Resource Definitions now require `path` or `pathValueKey`. Configurations using `resourceRefId` will fail validation.
- Actions triggered by widgets without forms (such as Button or Card) now correctly apply `payloadToOverride` fixed values and expressions. Previously, these values were silently dropped unless the action originated from a form submission.

[full note](notes/frontend.md)

---

### [krateo-platformops/portal 1.8.332](https://github.com/krateo-platformops/portal/releases/tag/1.8.332) — 2026-12-30

*   Sidebar navigation badges now display their counts. Previously, badges were not drawn because the RESTAction status was not resolved.
*   Sidebar navigation entries for pages with the same name in different namespaces now maintain separate references. Previously, these entries shared an ID, causing conflicts.

[full note](notes/portal.md)

---

### [krateo-platformops/frontend 1.8.252](https://github.com/krateo-platformops/frontend/releases/tag/1.8.252) — 2026-12-30

*   Page-level Menus no longer overwrite global navigation routes, preventing sidebar crashes and redirect loops.
*   Breadcrumb links now use the router to navigate without reloading the portal.
*   Pages with identical names in different namespaces open correctly based on namespace matching.

[full note](notes/frontend.md)

---

### [krateo-platformops/observability 3.1.220](https://github.com/krateo-platformops/observability/releases/tag/3.1.220) — 2026-12-30

*   **otel-collector-export**: Memory limit behavior changed for every installation. `GOMEMLIMIT` is set to 80% of the container limit. The memory limiter checks every second and refuses from 45% usage. Requests are limited to 4 MiB when the queue is in memory.
*   **krateo-audit-worm**: Seal CronJob work volume increased to 16Mi (was 4Mi).
*   **otel-collector-export 0.1.10**: Added `delivery.queueStorage` (off by default). Enables StatefulSet with volume per replica for disk-based queue. Includes init container for queue file handling.

[full note](notes/observability.md)

---

### [krateo-platformops/frontend 1.8.251](https://github.com/krateo-platformops/frontend/releases/tag/1.8.251) — 2026-12-30

The Listy widget now supports grouping items under headings based on a specific field value.
*   **Grouping:** Configure `groupBy: { field }` to split items into sections. Each section displays a heading with the group name and item count (e.g., "Failed 3").
*   **Ordering:** Use the `order` property to prioritize specific group values. Items without a value appear last under the `otherLabel` (default: "Other").

[full note](notes/frontend.md)

---

### [krateo-platformops/portal 1.8.331](https://github.com/krateo-platformops/portal/releases/tag/1.8.331) — 2026-12-30

*   **Missing Chart Workflow:** The Blueprint page and Marketplace entry now provide an "Add new registry" button when a chart is not found in the catalog. Previously, these pages displayed a message indicating the chart was unknown without offering a next step.
*   **Permission Indicators:** The "Add new registry" button is disabled with an explanatory reason for users who lack permission to add a registry.

[full note](notes/portal.md)

---

### [krateo-platformops/portal 1.8.330](https://github.com/krateo-platformops/portal/releases/tag/1.8.330) — 2026-12-30

*   Corrected the approval badge display for blueprints installed from OCI registries. Previously, the blueprint detail page incorrectly showed "Community" instead of "Approved here", and compositions based on these blueprints failed to display the approval name. The logic now consistently determines the installed version digest across onboarding records, catalog entries, and platform records to ensure the badge reflects the correct approval status on blueprint and composition pages.

[full note](notes/portal.md)

---

### [krateo-platformops/access-review 0.2.14](https://github.com/krateo-platformops/access-review/releases/tag/0.2.14) — 2026-12-30

*   Upgrade the `access-review-crds` Helm chart before upgrading the controller. This release introduces the new `AccessReviewAudit` CRD required for operation.
*   **Audit Persistence:** The controller now stores each audit record in an `AccessReviewAudit` object before sending it. Records persist across controller restarts, and external endpoint availability no longer blocks review progress.
*   **Campaign Deletion:** Deleting a campaign now waits until its audit records are accepted.

[full note](notes/access-review.md)

---

### [krateo-platformops/portal 1.8.329](https://github.com/krateo-platformops/portal/releases/tag/1.8.329) — 2026-12-30

- Blueprint tiles on `/blueprints` now correctly display "Approved here" for charts from HTTPS repositories. Previously, these were mislabeled as "Community" and excluded from the "Approved here" filter because the tile logic only checked `chart.digest` instead of `chart.archiveDigest`.
- Tile approval status logic now matches the blueprint detail page for the installed version.

[full note](notes/portal.md)

---

### [krateo-platformops/portal 1.8.328](https://github.com/krateo-platformops/portal/releases/tag/1.8.328) — 2026-12-30

- Requires `frontend` and `frontend-crds` 1.8.250 or later.
- Dashboard counts since previous sign-in require `authn` 0.100.0 or later.
- The `loginTimes.namespace` configuration for the dashboard page is no longer read.

[full note](notes/portal.md)

---

### [krateo-platformops/frontend 1.8.250](https://github.com/krateo-platformops/frontend/releases/tag/1.8.250) — 2026-12-30

*   **Content Security Policy:** If you enforce a custom CSP with `script-src 'self'`, add the inline script hash `'sha256-W3rvWQut9nVVhVo1kSt77dH3m1msb4jh5OHPeilNy4E='` to ensure the portal loading message appears. `style-src` must allow `'unsafe-inline'`.
*   **CRDs:** Install the `frontend-crds` chart of the same version together with the frontend chart to support new widget fields.
*   **Live Lists:** Parts now name their keys. Failed reads retry automatically until successful.

[full note](notes/frontend.md)

---

### [krateo-platformops/cmp-usage-collector 0.14.2](https://github.com/krateo-platformops/cmp-usage-collector/releases/tag/0.14.2) — 2026-12-29

*   **Usage Figure Transparency:** Compute rows billed by use now indicate when figures were missing. The `basis` field reports `max`, `some`, or `none`. Quantities, amounts, and record IDs remain unchanged. `off` and `report` modes produce the same records as previous versions.
*   **Platform Program Permissions:** Read access for the platform's own programs is now managed by a single fixed ClusterRole. A RoleBinding is created in every namespace labelled `krateo.io/tenant=true`. The binding is removed when the label is removed. The policy creating the binding reads Namespaces only. Default behavior remains unchanged if no selectors are set.
*   Verified on Kind with Kyverno 1.19.2 and 1.20.0, including upgrades from 0.14.0 and downgrades.

[full note](notes/cmp-usage-collector.md)

---

### [krateo-platformops/installer 0.3.1098](https://github.com/krateo-platformops/installer/releases/tag/0.3.1098) — 2026-12-29

- The chart root-schema gate now validates `service.type` configuration for exposed components. Pins targeting charts without `service.type` must set `serviceType: false`. Additionally, if a pinned chart cannot be pulled during verification, the run fails as NOT VERIFIED.
- Resolves an issue where initiating an upgrade immediately after a previous one caused the installer to wait indefinitely. The upgrade Job now explicitly records the version in every write to the `Installer` object. Existing stuck upgrades will resolve after upgrading to this version.
- Documentation and example commands now explicitly specify versions when writing to compositions.

[full note](notes/installer.md)

---

### [krateo-platformops/core-provider 2.13.206](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.206) — 2026-12-29

Audit records for Role and ClusterRole writes now include `krateo.audit.access.rules_added` and `rules_removed` fields to detail specific permission changes. Roles and bindings derived for a composition are now recorded as `rbac.apply` and `rbac.delete` events, linked to the composition as the cause. Writes that change no content, objects already gone, and conflicts are counted but not recorded.
Resolved an issue where adding a third served version to a CRD was refused if the definition's own applications held an older version. The system now moves the definition's applications to the currently served version (subject to `upgradePolicy`) to make room. Bindings are now written with the version that was read to ensure no-op writes are recognized correctly.
Helm chart icons now reference specific commit hashes instead of branch names. This ensures icon stability for published chart versions even if the branch content changes later.

[full note](notes/core-provider.md)

---

### [krateo-platformops/access-review 0.2.13](https://github.com/krateo-platformops/access-review/releases/tag/0.2.13) — 2026-12-29

Reviews now strictly associate snapshots and reports with their specific campaign using the `accessreview.krateo.io/campaign-uid` annotation. ConfigMaps written by earlier versions without this annotation belong to the campaign unless they are older than it.
*   **Review Start Conditions:** A review will not start if its name belongs to a kept snapshot or report of another campaign. It also will not start while older decisions under its name exist.
*   **Status Feedback:** If a review is blocked due to name conflicts, `status.blockedReason` indicates that a new review should be started with another name.

[full note](notes/access-review.md)

---

### [krateo-platformops/observability 3.1.219](https://github.com/krateo-platformops/observability/releases/tag/3.1.219) — 2026-12-29

*   The `sre-assistant-crashed` alert requires `otel-collector-daemonset` version 0.1.73 to report crashes accurately. Restarts are counted without this version.
*   `sre-assistant-crashed`
*   `sre-authn-sign-in-errors`

[full note](notes/observability.md)

---

### [krateo-platformops/identity-lifecycle 0.33.1](https://github.com/krateo-platformops/identity-lifecycle/releases/tag/0.33.1) — 2026-12-29

- Helm render fails if a list or map field cannot be written as YAML unchanged. The error message names the key.
- `userLifecycle.accessMark.namespaceSelector` keys and values must be valid label keys and values.
- All text fields in Helm templates are now quoted.

[full note](notes/identity-lifecycle.md)

---

### [krateo-platformops/installer 0.3.1097](https://github.com/krateo-platformops/installer/releases/tag/0.3.1097) — 2026-12-29

*   Downgrading is not supported if `namespaces.assistants` is configured. Reverting to a previous version removes `kagent` and stored conversations.
*   Component version updates introduce new rights for existing platforms even if the new setting is not used.
*   Added `namespaces.assistants` setting (empty by default). When configured, `kagent` and assistants run in a dedicated namespace; the platform and tool servers remain in the platform namespace.

[full note](notes/installer.md)

---

### [krateo-platformops/identity-lifecycle 0.33.0](https://github.com/krateo-platformops/identity-lifecycle/releases/tag/0.33.0) — 2026-12-29

Installations can now limit who may add people to chosen groups via the Helm chart. This is controlled by the new `groupMemberships.writers` configuration option. The feature is off by default. See the README section "Who may name which group" for details.

[full note](notes/identity-lifecycle.md)

---

### [krateo-platformops/portal 1.8.327](https://github.com/krateo-platformops/portal/releases/tag/1.8.327) — 2026-12-29

*   **Update Confirmations:** Updating blueprints or marketplace items now requires confirmation detailing impacts on compositions. Platform-owned blueprints do not show the Update option.
*   **Builder Publish Status:** Publish operations now display progress and indicate when waiting. Waiting states can be filtered and viewed separately.
*   **Approvals Page:** A new page lists blueprints requiring onboarding completion for users with approval rights.

[full note](notes/portal.md)

---

### [krateo-platformops/core-provider 2.13.205](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.205) — 2026-12-29

Derived roles now assign verbs per object name in `<release>-krateo-rbac`.
*   Objects the chart writes receive write verbs.
*   Objects the chart only looks up receive `get`, `list`, and `watch`.

[full note](notes/core-provider.md)

---

### [krateo-platformops/audit v0.37.0](https://github.com/krateo-platformops/audit/releases/tag/v0.37.0) — 2026-12-29

- Update the reader's library before a writer uses the new actions. Older `auditschema` or Check versions report the new actions, reasons, and markers as findings.
- Added `user.deactivate` and `user.reactivate` to audit ending and restoring a person's access.
- Added `user.read` to audit refused reads of a person or the list of people. Successful reads are not recorded. This action names only the person who asks, never the subject.

[full note](notes/audit.md)

---

### [krateo-platformops/installer 0.3.1096](https://github.com/krateo-platformops/installer/releases/tag/0.3.1096) — 2026-12-29

*   The installer now automatically fills the ClickHouse address for `krateo-observability` when login credentials are present.
*   `krateo-installed-versions` now includes `core-provider`.
*   Added optional values keys for `identity-lifecycle`. None are set by default; enabling them may alter data or permissions.

[full note](notes/installer.md)

---

### [krateo-platformops/observability 3.1.218](https://github.com/krateo-platformops/observability/releases/tag/3.1.218) — 2026-12-29

- **krateo-observability 0.1.137**: Alerts now ingest controller error lines, explicitly name the monitored program, and include executable queries.
- **otel-collector-deployment 0.3.41**: Metrics for terminated containers now expose the `k8s.container.status.last_terminated_reason` resource attribute. The collector pod restarts once during this upgrade.

[full note](notes/observability.md)

---

### [krateo-platformops/blueprint-contract-spec 2.0.0](https://github.com/krateo-platformops/blueprint-contract-spec/releases/tag/2.0.0) — 2026-12-29

Version 2 of the blueprint contract specification is now available.
- Includes the v2 contract schema and run-time interfaces.
- Provides a validator for the contract.

[full note](notes/blueprint-contract-spec.md)

---

### [krateo-platformops/core-provider 2.13.204](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.204) — 2026-12-29

- This release requires `krateo-observability` version 0.1.130 or later.
- The default values for `terminationGracePeriodSeconds` and `cdc.terminationGracePeriodSeconds` are now 75.
- The audit library is updated to v0.36.0 and used in core-provider and composition controllers.

[full note](notes/core-provider.md)

---

### [krateo-platformops/installer 0.3.1095](https://github.com/krateo-platformops/installer/releases/tag/0.3.1095) — 2026-12-29

*   When upgrading a running platform, apply `authn-crd` before `authn`.
*   Secrets referenced by sign-in configurations and users must reside in the `authn` namespace.
*   Updated `authn` and `authn-crd` dependencies from `0.100.0` to `0.114.0`.

[full note](notes/installer.md)

---

### [krateo-platformops/identity-lifecycle 0.32.0](https://github.com/krateo-platformops/identity-lifecycle/releases/tag/0.32.0) — 2026-12-29

Pod termination timeouts are increased to allow audit records to flush during shutdown. The controller pod now has 60 s to stop, and the groups service pod has 100 s.
The groups service now uses the audit library's export queue, aligning with the controller and events reader. Waiting audit records are sent before the process exits.
The last line of the log now reads `audit: stopped`, followed by the number of records that could not be sent.

[full note](notes/identity-lifecycle.md)

---

### [krateo-platformops/identity-lifecycle 0.31.1](https://github.com/krateo-platformops/identity-lifecycle/releases/tag/0.31.1) — 2026-12-29

*   The access-request intake and groups services now serve OpenAPI 3.1 documents describing their routes.
    *   `GET /request-access/api/v1/openapi.json` is available without sign-in.
    *   `GET <groups.prefix>/openapi.json` requires sign-in and rights to list groups.

[full note](notes/identity-lifecycle.md)

---

### [krateo-platformops/helm-render-service 0.10.0](https://github.com/krateo-platformops/helm-render-service/releases/tag/0.10.0) — 2026-12-29

- A NetworkPolicy restricting outgoing connections is now enabled by default. Before upgrading, list registries with private addresses and OCI registries without TLS in `config.privateChartHosts`. Configure additional addresses or ports in `networkPolicy.extraChartDestinations`.
- HTTPS archives, Helm repositories, and OCI registries now follow unified connection rules.
- OCI pulls enforce byte limits and deadlines.

[full note](notes/helm-render-service.md)

---

### [krateo-platformops/access-review 0.2.12](https://github.com/krateo-platformops/access-review/releases/tag/0.2.12) — 2026-12-29

*   Audit records buffered during operation are now sent when the controller stops, preventing data loss during restarts or lease loss (#44).
*   The Helm chart sets the pod termination grace period to 30 seconds to allow the shutdown sequence to complete (#44).
*   Audit records now include the controller version in the `service.version` field (#44).

[full note](notes/access-review.md)

---

### [krateo-platformops/cmp-usage-collector 0.14.0](https://github.com/krateo-platformops/cmp-usage-collector/releases/tag/0.14.0) — 2026-12-29

- Billing by use is now off by default. Set `childReader.useFigures` to `on` to report or bill based on usage.
- Platform programs on the cluster can be counted using label selectors via `childReader.platformPrograms.selectors`.
- Children that refuse the reader are reported, and pod metrics are requested again.

[full note](notes/cmp-usage-collector.md)

---

### [krateo-platformops/installer 0.3.1094](https://github.com/krateo-platformops/installer/releases/tag/0.3.1094) — 2026-12-29

*   Links under `/_krateo/` are no longer accepted.
*   Portal and pages updated to 1.8.326; frontend updated to 1.8.248. No values key or permission changes. The frontend pod restarts once.

[full note](notes/installer.md)

---

### [krateo-platformops/identity-lifecycle 0.31.0](https://github.com/krateo-platformops/identity-lifecycle/releases/tag/0.31.0) — 2026-12-29

**Installation Requirement**
Upgrade the CRDs chart before upgrading the controller.
**Configuration Changes**

[full note](notes/identity-lifecycle.md)

---

### [krateo-platformops/core-provider 2.13.203](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.203) — 2026-12-29

*   **Composition deletion no longer blocks** when another composition holds its Helm release name. Previously, deletion was refused indefinitely. The deletion now completes without uninstalling the held release, and RBAC owned by the deleted composition is removed correctly.
*   **Compositions containing only hooks are no longer updated** on every reconciliation loop. Previously, the empty manifest digest was misinterpreted as unrecorded.
*   **Charts writing an empty `annotations` value on their own line now install** successfully.

[full note](notes/core-provider.md)

---

### [krateo-platformops/observability 3.1.217](https://github.com/krateo-platformops/observability/releases/tag/3.1.217) — 2026-12-29

*   **krateo-sse-proxy:** The new image `sse-proxy 1.12.1` refuses tokens with an audience unless the audience names this proxy or is listed in the new value `auth.tokenAudiences` (default `[]`). The chart and image must be upgraded together.
*   **otel-collector-daemonset:** The new value `scriptOutput.namespaces` must name `incident-provider`'s `checks.namespace`.
*   **krateo-sse-proxy 0.1.45:** `GET /audit` reads outcome and object under current and older names. Includes 0.1.44: `GET /events` supports filtering by `reason` and `involved_object_uid`. Pods restart once; open streams reconnect.

[full note](notes/observability.md)

---

### [krateo-platformops/frontend 1.8.249](https://github.com/krateo-platformops/frontend/releases/tag/1.8.249) — 2026-12-29

Forms retain entered data when performing actions such as connection tests. Refused actions now specify the reason, including not found, name conflicts, concurrent changes, or policy refusals. If a session expires during a write operation, the sign-in window opens automatically. Drafts from previous years display the year in their date.
Lists and pages update more smoothly. Empty states appear only after new data arrives. Live lists display events once and reconnect automatically after interruptions. Widget errors are contained within the widget, keeping the rest of the page functional. File exports use the file name provided by the server.
In the Page Builder, unreadable draft files and invalid YAML chart files are identified by name and reason before publishing. Retried writes are no longer incorrectly marked as failed publishes. Previews now route through the platform rather than calling the render service directly from the browser.

[full note](notes/frontend.md)

---

### [krateo-platformops/portal 1.8.326](https://github.com/krateo-platformops/portal/releases/tag/1.8.326) — 2026-12-29

*   **List Status Clarity:** Pages now explicitly distinguish between lists that are empty and lists that could not be read.
*   **Blueprints:** Added a title for users who cannot install blueprints.
*   **Composition:** Failing conditions display first. Navigation to the graph requires two fewer reads. Addresses without a kind open the composition.

[full note](notes/portal.md)

---

### [krateo-platformops/installer 0.3.1093](https://github.com/krateo-platformops/installer/releases/tag/0.3.1093) — 2026-12-29

- The default API rate limit for HyperDX increased from 100 to 600 requests per minute per key to allow all alerts to be read every minute.
- The HyperDX pod will be replaced during the update.
- To maintain the previous limit of 100 requests per minute, set `componentValues.krateo-observability.clickstack.hyperdx.config.EXTERNAL_API_RATE_LIMIT_MAX` explicitly. Values set by the platform are preserved.

[full note](notes/installer.md)

---

### [krateo-platformops/core-provider 2.13.202](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.202) — 2026-12-28

*   Prevents compositions from entering the processing queue twice during resync. Fixes regression since 2.13.198 via `unstructured-runtime` v1.51.5. Improves efficiency at scale.

[full note](notes/core-provider.md)

---

### [krateo-platformops/installer 0.3.1092](https://github.com/krateo-platformops/installer/releases/tag/0.3.1092) — 2026-12-28

The audit collector's disk queue is now configurable. Settings are accepted under `componentValues.otel-collector-daemonset.auditCollector.queue`.
Available keys match the pinned chart 0.1.69:
- `disk`: `enabled`, `size`, `storageClassName`, `queueBytes`, `fsync`

[full note](notes/installer.md)

---

### [krateo-platformops/core-provider 2.13.201](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.201) — 2026-12-28

*   The `SecretReferenceRefused` reason is now recorded as released in version 2.13.201.
*   This release contains content intended for tag 2.13.200. The previous tag did not publish due to a validation check preventing unreleased reasons from shipping.
*   No runtime behavior changes.

[full note](notes/core-provider.md)

---

### [krateo-platformops/sse-proxy 1.12.1](https://github.com/krateo-platformops/sse-proxy/releases/tag/1.12.1) — 2026-12-28

- Tokens containing an audience (`aud`) claim are now validated. The audience must name this proxy. Tokens without an audience claim are accepted as before.
- The `GET /audit` endpoint response now includes the current names of the outcome and the object.

[full note](notes/sse-proxy.md)

---

### [krateo-platformops/frontend 1.8.248](https://github.com/krateo-platformops/frontend/releases/tag/1.8.248) — 2026-12-28

*   Routes, links, or redirects cannot use addresses under `/_krateo/` anymore.
*   **Performance:** Initial page load uses less code. Icons and page-specific modules load on demand. If a page component fails to fetch, the rest of the page remains functional.
*   **Themes:** Saved colors now apply correctly to their intended light or dark mode. Theme previews indicate which colors are unused in the current mode. Text contrast improved on buttons, menus, and pagination.

[full note](notes/frontend.md)

---

### [krateo-platformops/oasgen-provider 1.24.2](https://github.com/krateo-platformops/oasgen-provider/releases/tag/1.24.2) — 2026-12-28

*   **Corrected container image version:** In release `1.24.1`, Helm charts were stamped with version `1.24.1` but configured `appVersion` as `1.25.0`. Deploying chart `1.24.1` inadvertently pulled `1.25.0` images. This release aligns the `appVersion` with the chart version.
*   **Added release consistency checks:** The release workflow now validates that the chart version, `appVersion`, and container image tags match before publishing.
*   Updated `README.md` version pin.

[full note](notes/oasgen-provider.md)

---

### [krateo-platformops/observability 3.1.216](https://github.com/krateo-platformops/observability/releases/tag/3.1.216) — 2026-12-28

The chart is updated to version 0.2.10. Alerts and the query for a head's log line now include the namespace name. No values are added, removed, or renamed, and no restarts are required.

[full note](notes/observability.md)

---

### [krateo-platformops/portal 1.8.325](https://github.com/krateo-platformops/portal/releases/tag/1.8.325) — 2026-12-28

- **Marketplace:** Fixed an issue where manually typing a chart address and version prevented installation. Users can now enter these details by hand to install charts.

[full note](notes/portal.md)

---

### [krateo-platformops/oasgen-provider 1.24.1](https://github.com/krateo-platformops/oasgen-provider/releases/tag/1.24.1) — 2026-12-28

*   Fixed a deployment failure occurring when definition names exceeded 52 characters. The digest-key Secret's label previously incorporated the full controller name, exceeding the 63-character label value limit. This caused the Secret write to be refused, preventing the controller from updating its image. Labels now use a digest to ensure compliance.
*   Definition names of exactly 62 characters still fail on the ConfigMap label, which ends in `-controller`. This release repairs the Secret's label only.
*   Updated changelog and README version pin.

[full note](notes/oasgen-provider.md)

---

### [krateo-platformops/frontend 1.8.247](https://github.com/krateo-platformops/frontend/releases/tag/1.8.247) — 2026-12-28

*   **Form Reset:** Clicking Reset on a form with unsaved changes now prompts for confirmation before clearing inputs.
*   **Form Layout:** Small forms now render in a compact layout without a frame. Forms are framed only if they have three sections or two sections with more than eight fields.
*   **Navigation:** Canceling a form with changed composition fields now triggers a leave confirmation dialog.

[full note](notes/frontend.md)

---

### [krateo-platformops/observability 3.1.215](https://github.com/krateo-platformops/observability/releases/tag/3.1.215) — 2026-12-27

*   **otel-collector-daemonset** upgraded to 0.1.71 and **otel-collector-deployment** to 0.3.39.
*   Query parameters `session_state`, `session_code`, and `id_token_hint` are now masked in addresses. The `state` parameter is masked only when the text also contains `code=` or `session_state=`.
*   Gateway proxy warnings regarding unreadable answers no longer store the answer text. Time, level, module, and message fields remain.

[full note](notes/observability.md)

---

### [krateo-platformops/nightly-review 0.2.16](https://github.com/krateo-platformops/nightly-review/releases/tag/0.2.16) — 2026-12-27

*   Rendering now fails if a Certificate Authority is specified while database TLS is disabled.
*   Assistants can be configured to run in a dedicated namespace.
*   Database TLS is now an explicit setting.

[full note](notes/nightly-review.md)

---

### [krateo-platformops/observability 3.1.214](https://github.com/krateo-platformops/observability/releases/tag/3.1.214) — 2026-12-27

- `clickstack.hyperdx.config.EXTERNAL_API_RATE_LIMIT_MAX` default is now "600". Values must be digits at least "100". Setting this key in `clickstack.hyperdx.deployment.env` is refused. HyperDX restarts once upon upgrade unless the key already held this text.
Six default alerts added (73 total):
- **Compositions:** `sre-krateo-composition-release-lost` (composition deleted after Helm release gone), `sre-krateo-composition-objects-shared` (object belongs to two Helm releases).

[full note](notes/observability.md)

---

### [krateo-platformops/installer 0.3.1091](https://github.com/krateo-platformops/installer/releases/tag/0.3.1091) — 2026-12-27

*   Single-instance serving certificates now require `http.certificate.allowSingleInstance`.
*   `additionalOptions` entries must specify exactly one of `value` or `secret`.
*   The operator chart refuses a second installation in a cluster.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1090](https://github.com/krateo-platformops/installer/releases/tag/0.3.1090) — 2026-12-27

*   Downgrades to earlier chart versions are refused if the live Installer carries a component that the target version neither pins nor names.
*   `cmp-usage-collector` is pinned to 0.13.1 (previously 0.12.0); collector pods restart once during upgrade.
*   `childReader.requestDefaults.enabled` is declared in `componentValues['cmp-usage-collector']` without a default. Enable this only with a showback release that supports the `request-defaults` tag.

[full note](notes/installer.md)

---

### [krateo-platformops/unstructured-runtime v1.51.5](https://github.com/krateo-platformops/unstructured-runtime/releases/tag/v1.51.5) — 2026-12-27

*   Fixed an issue where controller passes incorrectly deleted queue marks belonging to other waiting looks. This caused objects to be queued multiple times during resync, leading to duplicate processing loops.
*   Queue marks now identify the specific event they belong to. A pass only deletes its own mark.
*   Failed or postponed looks now correctly retain their retry status even when a periodic look is waiting.

[full note](notes/unstructured-runtime.md)

---

### [krateo-platformops/observability 3.1.213](https://github.com/krateo-platformops/observability/releases/tag/3.1.213) — 2026-12-27

- Updates `krateo-audit-worm` to 0.2.9: verifier checks that every signed head names the previous one, and comparison log lines include the new field `krateo.audit.compare.server_time_zone`.

[full note](notes/observability.md)

---

### [krateo-platformops/installer 0.3.1088](https://github.com/krateo-platformops/installer/releases/tag/0.3.1088) — 2026-12-27

*   The installer now declares `componentValues.krateo-audit-worm.alerts.enabled`. Users can set this value to control audit worm alerts.
*   There is no installer default. If unset, the underlying chart's default (enabled) applies.

[full note](notes/installer.md)

---

### [krateo-platformops/identity-lifecycle 0.30.1](https://github.com/krateo-platformops/identity-lifecycle/releases/tag/0.30.1) — 2026-12-27

*   Upgrade the CRDs chart before upgrading the controller.
*   Accounts now receive only one set-password email for invitations and approved access requests.
*   If another email is due, the existing unsigned-in account is replaced: it is disabled, signed out, removed from groups, deleted, and recreated.

[full note](notes/identity-lifecycle.md)

---

### [krateo-platformops/installer 0.3.1087](https://github.com/krateo-platformops/installer/releases/tag/0.3.1087) — 2026-12-27

- Updates `incident-provider` to 0.22.1, applying a ResourceQuota to the records namespace that prevents pod scheduling and exposing new optional pod security configuration keys.

[full note](notes/installer.md)

---

### [krateo-platformops/nightly-review 0.2.15](https://github.com/krateo-platformops/nightly-review/releases/tag/0.2.15) — 2026-12-27

- The installer's component pins now include `github-property-definitions`, adding one new entry in `config.destinations.components`.

[full note](notes/nightly-review.md)

---

### [krateo-platformops/observability 3.1.212](https://github.com/krateo-platformops/observability/releases/tag/3.1.212) — 2026-12-27

Two new high-severity alerts are available for authentication services, disabled by default:
- `sre-authn-not-running`: Fires if no authn pod writes the `authn is running` line for 130 minutes while other logs arrive.
- `sre-authn-signing-key-changed`: Fires if the line's `keyThumbprint` changes or pods show different ones for over an hour.

[full note](notes/observability.md)

---

### [krateo-platformops/nightly-review 0.2.14](https://github.com/krateo-platformops/nightly-review/releases/tag/0.2.14) — 2026-12-27

- Uninstalling the release no longer removes the `Proposal` and `ReviewRun` CRDs or their instances. They persist in the cluster and must be removed manually if desired.
- Cluster-wide resources (ClusterRoles, ClusterRoleBindings, Admission Policies) now include the release namespace in their names (e.g., `nightly-review-<namespace>-...`). Each installation has cluster-wide objects of its own.
- On upgrade, cluster-wide objects are replaced to match the new naming convention.

[full note](notes/nightly-review.md)

---

### [krateo-platformops/installer 0.3.1086](https://github.com/krateo-platformops/installer/releases/tag/0.3.1086) — 2026-12-26

- Updated snowplow and snowplow-crd from 1.12.99 to 1.12.100.

[full note](notes/installer.md)

---

### [krateo-platformops/oasgen-provider 1.25.0](https://github.com/krateo-platformops/oasgen-provider/releases/tag/1.25.0) — 2026-12-26

*   **Paginated GET walks:** The `get` verb now supports a `pagination` block, allowing the controller to walk paginated responses to the end. Two new ready reasons indicate collection status: `PaginationPageUnreadable` and `PaginationIncompleteAtMaxPages`.
*   **Unverifiable deletions:** Delete verbs now accept `absenceNotObservable`. This releases finalizers based on the delete response (2xx) when vendors cannot confirm object absence via GET (e.g., Nova quota sets). This field is mutually exclusive with other absence signals.
*   **Controller hang on RBAC deletion:** Generated controllers no longer remain unready indefinitely if their rendered RBAC is deleted. The system now detects the missing RBAC and triggers redeployment. Previously, the controller stayed unready because the digest matched the render despite the resource missing.

[full note](notes/oasgen-provider.md)

---

### [krateo-platformops/core-provider 2.13.199](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.199) — 2026-12-26

*   Composition status now identifies specific fields refused by a chart's `values.schema.json`. When `ChartRenderable=False/ValuesSchemaViolation`, `status.refusedValues` lists up to 20 field paths and faults. This allows UI forms to mark specific configuration errors.
*   Generated CRDs for compositions include the new `refusedValues` status field.
*   Helm unknown field checks no longer decode the API description on every pass, improving validation performance.

[full note](notes/core-provider.md)

---

### [krateo-platformops/portal 1.8.324](https://github.com/krateo-platformops/portal/releases/tag/1.8.324) — 2026-12-26

*   Added RBAC templates for group managers and updated page reader permissions in the groups-page helm chart.
*   Updated onboarding gate and state templates.
*   Modified blueprint new version failure alert configuration.

[full note](notes/portal.md)

---

### [krateo-platformops/observability 3.1.211](https://github.com/krateo-platformops/observability/releases/tag/3.1.211) — 2026-12-26

- Upgrading triggers one ClickHouse restart to configure new logins, even if security logs remain disabled.
- Rolling back to an earlier release requires manual removal of three views if the security log table was ever enabled. Statements are in `docs/security-log-table.md`.
A dedicated table for security logs is available, disabled by default (`securityLogs.enabled: false`). When enabled, the schema applier creates:

[full note](notes/observability.md)

---

### [krateo-platformops/installer 0.3.1085](https://github.com/krateo-platformops/installer/releases/tag/0.3.1085) — 2026-12-26

- Updates `krateo-keycloak-realm` to 0.33.2. Requires `keycloak-config-kog` 0.31.0 or later. If `stepUpLadder.realmFlow` is enabled, sign-in flows include eight additional steps and both flow bindings have changed.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1084](https://github.com/krateo-platformops/installer/releases/tag/0.3.1084) — 2026-12-26

- Updated from 0.32.1 to 0.34.0, adding optional settings `keycloak.caSecretRef` and `auth.externalSecret.caProvider` (requires `oasgen-provider` 1.11.0 or later).

[full note](notes/installer.md)

---

### [krateo-platformops/core-provider 2.13.198](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.198) — 2026-12-26

*   New compositions now reach `Ready` status immediately after creation instead of waiting for periodic reconciliation. Previously, under load (e.g., 2,000 compositions), this delay could reach ten minutes.
*   Self-healing repairs no longer reset the `Ready` condition during ongoing Helm operations. `Ready=False/HelmOperationInProgress` persists correctly across generations.
*   Repeated repairs (5+ within an hour) now emit a `RepairedAgain` event, log `composition repaired again`, and increment the `composition_repeated_repairs_total` metric.

[full note](notes/core-provider.md)

---

### [krateo-platformops/installer 0.3.1083](https://github.com/krateo-platformops/installer/releases/tag/0.3.1083) — 2026-12-26

*   Added optional `auditNamespaceSince` to `componentValues` for `audit-page`, `compositions-page`, `dashboard-page`, and `settings-page`. This field accepts a map from namespace to a UTC time and is used by later versions of the page charts.
*   Updated `values.schema.json` to validate the new field.
*   Added tests for `audit_namespace_since` declaration.

[full note](notes/installer.md)

---

### [krateo-platformops/core-provider 2.13.197](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.197) — 2026-12-26

Compositions now correctly delete managed objects even if their Helm release is missing. Previously, the controller assumed "no release" meant "nothing to uninstall," leaving objects behind.
*   **Managed Objects:** Objects recorded in `status.managed` are deleted if they carry the release's marks. Objects with `helm.sh/resource-policy`, shared with other releases, or in namespaces being deleted are preserved.
*   **RBAC Rights:** Rights move to the new controller during deletion without requiring the chart to render. This prevents deletion hangs when charts refuse values or cannot be read.

[full note](notes/core-provider.md)

---

### [krateo-platformops/installer 0.3.1082](https://github.com/krateo-platformops/installer/releases/tag/0.3.1082) — 2026-12-26

*   Updated `portal-agents` and 19 page charts to version `1.8.322`. New optional settings: `tenancy.word`, `onboarding.recordsNamespace`, and `sandboxValuesNamespace`.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1081](https://github.com/krateo-platformops/installer/releases/tag/0.3.1081) — 2026-12-26

- Updated the portal chart to version 1.8.322.
- The marketplace list is now maintained as a platform copy, populated by a Job and refreshed by a CronJob.
- Added the `marketplace.blueprintsServerUrl` setting to configure the marketplace mirror endpoint.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1080](https://github.com/krateo-platformops/installer/releases/tag/0.3.1080) — 2026-12-26

- Installations with the Audit page now record changes made in the portal by default. To disable this, set `componentValues.snowplow.env.OTEL_LOGS_ENABLED: "false"`. Existing configurations are preserved.

[full note](notes/installer.md)

---

### [krateo-platformops/unstructured-runtime v1.51.4](https://github.com/krateo-platformops/unstructured-runtime/releases/tag/v1.51.4) — 2026-12-26

- `Ready` status now updates immediately after create or update operations. Previously, the follow-up check had `LowPriority` and could be delayed by minutes when thousands of objects waited for periodic resync. It now runs with `NormalPriority` before periodic looks.

[full note](notes/unstructured-runtime.md)

---

### [krateo-platformops/installer 0.3.1079](https://github.com/krateo-platformops/installer/releases/tag/0.3.1079) — 2026-12-26

Each host listed in `exposure.additionalRealmHosts` now receives a dedicated certificate (`realm-tls-<host>`) rather than being added as a name on the shared certificate.
*   Hosts already named on the shared certificate continue to be served by it until their individual certificate is ready.
*   No changes occur if no additional realm host entries are configured.

[full note](notes/installer.md)

---

### [krateo-platformops/core-provider 2.13.196](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.196) — 2026-12-26

Error messages displayed when a composition's chart refuses values are now shorter and uniform across conditions, events, logs, and traces. The `ChartRenderable`, `Ready`, and `Synced` conditions now specify the location and kind of fault.
*   **Chart failures:** Errors indicating a `fail` or `required` condition now include the specific file and line number (e.g., `<chart>/templates/<file>.yaml:<line>`).
*   **Schema validation:** Errors regarding `values.schema.json` indicate that values do not satisfy the schema.

[full note](notes/core-provider.md)

---

### [krateo-platformops/installer 0.3.1078](https://github.com/krateo-platformops/installer/releases/tag/0.3.1078) — 2026-12-26

- Update frontend, frontend-crd, and builder-gate to version 1.8.246.

[full note](notes/installer.md)

---

### [krateo-platformops/observability 3.1.210](https://github.com/krateo-platformops/observability/releases/tag/3.1.210) — 2026-12-26

Entries in `defaultAlerts.foreignWorkloads` sharing the same `name` and `exceptName` now share a single condition term with namespace patterns joined by `|`. This allows several hundred entries (e.g., 532) before hitting HyperDX's 10,000-character condition limit, compared to approximately 20 previously.
Patterns containing `(?` or `\Q` remain separate terms.
**Validation**

[full note](notes/observability.md)

---

### [krateo-platformops/identity-lifecycle 0.30.0](https://github.com/krateo-platformops/identity-lifecycle/releases/tag/0.30.0) — 2026-12-26

*   Rollback is restricted: downgrading is only supported to 0.29.0.
*   Upgrade requirement: The CRDs chart must be applied before deploying this version.
*   `accessRequest.retention.undecidedAfter`: Configures expiration for undecided access requests (disabled by default).

[full note](notes/identity-lifecycle.md)

---

### [krateo-platformops/portal 1.8.323](https://github.com/krateo-platformops/portal/releases/tag/1.8.323) — 2026-12-26

- The `audit-page` chart requires `frontend` version 1.8.246 or later.
Audit pages now display how recently the displayed records were read. This applies even when no records are found for the selected period. A descriptive sentence has been added under the page title to clarify the list contents.
The following charts now support an optional `auditNamespaceSince` value to filter audit records by namespace age. The default value is empty.

[full note](notes/portal.md)

---

### [krateo-platformops/installer 0.3.1077](https://github.com/krateo-platformops/installer/releases/tag/0.3.1077) — 2026-12-26

*   The Service Desk Zendesk address no longer has a preset value. Enabling the Service Desk now requires setting the address explicitly. Existing installations retain the address on their Installer object.
*   Updated `krateo-withheld-report` to name the missing key when the Service Desk address is not configured.
*   Updated `docs/configuration.md` to remove references to the portal passing values to builder-publish.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1076](https://github.com/krateo-platformops/installer/releases/tag/0.3.1076) — 2026-12-26

- Updated `krateo-audit-worm` to version 0.2.8.

[full note](notes/installer.md)

---

### [krateo-platformops/observability 3.1.209](https://github.com/krateo-platformops/observability/releases/tag/3.1.209) — 2026-12-26

Health records now expire in new installations based on `global.otelRetention.healthDays` (default 400 days). The schema Job creates `cmp.health_records` with an expiry counted from `checked_at`.
Existing tables are not altered automatically. If a table lacks expiry or differs from the expected value, the schema Job logs a warning starting with `schema: WARN table cmp.health_records:`. This message includes the current expiry, the expected value, and a manual SQL statement to align them. The schema Job logs this at every install and upgrade; the CronJob logs it once daily.
- `global.otelRetention.healthDays`: Accepts integers 1–36500.

[full note](notes/observability.md)

---

### [krateo-platformops/installer 0.3.1075](https://github.com/krateo-platformops/installer/releases/tag/0.3.1075) — 2026-12-26

- Updated `krateo-observability` dependency to version `0.1.130`.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1074](https://github.com/krateo-platformops/installer/releases/tag/0.3.1074) — 2026-12-26

- Updated `krateo-sse-proxy` to version `0.1.43`.

[full note](notes/installer.md)

---

### [krateo-platformops/provider-runtime v1.38.0](https://github.com/krateo-platformops/provider-runtime/releases/tag/v1.38.0) — 2026-12-26

*   `controller.Options` now includes `MinErrorRetryInterval` and `MaxErrorRetryInterval`. These options configure the wait time after an error. If unset, the wait remains between 1s and 60s.
*   Updated `plumbing` to v1.153.0.

[full note](notes/provider-runtime.md)

---

### [krateo-platformops/frontend 1.8.246](https://github.com/krateo-platformops/frontend/releases/tag/1.8.246) — 2026-12-26

Update `frontend-crds` and `frontend` together before installing pages that use the new settings. Widget CRD descriptions are now truncated to 150 characters in `kubectl explain` to stay within Secret size limits; full text remains in schema files and Portal Builder.
**Forms and Actions**
- Edit forms now send only changed fields as patches. If a conflict is detected (another change occurred meanwhile), the save fails safely.

[full note](notes/frontend.md)

---

### [krateo-platformops/portal 1.8.322](https://github.com/krateo-platformops/portal/releases/tag/1.8.322) — 2026-12-26

*   Compositions page requires `frontend` and `frontend-crds` 1.8.243, and `snowplow` 1.12.99.
*   Password reset in Settings requires `frontend` 1.8.246.
*   Pages now explicitly indicate when a read failed or was refused, replacing previous ambiguous states such as "0", "none", or a calm appearance.

[full note](notes/portal.md)

---

### [krateo-platformops/observability 3.1.208](https://github.com/krateo-platformops/observability/releases/tag/3.1.208) — 2026-12-26

- `krateo-llm-usage-writer` 0.4.0 requires updating `auth.readers` in values to include metrics `llm_cost_usd` and `llm_live_session_seconds`. The list is replaced entirely; existing entries must be retained.
- `krateo-llm-usage-writer` `concurrencyPolicy` now accepts `Forbid` only.
- `krateo-observability` 0.1.131 adds two default alerts: `sre-llm-usage-not-accepted` (High) and `sre-llm-usage-record-refused` (Medium). Both rely on fixed log lines from `krateo-llm-usage-writer` 0.4.0.

[full note](notes/observability.md)

---

### [krateo-platformops/installer 0.3.1073](https://github.com/krateo-platformops/installer/releases/tag/0.3.1073) — 2026-12-26

The namespace for the portal's read role can now be set. The configuration path `componentValues.openstack-capabilities.portalVisibility` is declared with support for `enabled`, `namespace`, and `groups`. These fields are available without defaults.
Component pins and schema validation have been updated to reflect this configuration.

[full note](notes/installer.md)

---

### [krateo-platformops/snowplow 1.12.100](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.100) — 2026-12-26

**Secrets Recovery**
Pods no longer require a restart if the initial Secrets LIST or WATCH fails. The in-memory Secrets cache now recovers automatically after the next successful list. During recovery, `/refreshes` and browser telemetry endpoints return 503 with `Retry-After`. `/health`, `/readyz`, and `/call` are unaffected. New metrics `snowplow_sign_in_unknown_total` and state `secrets_watch_broken` are available.
**Logging Redaction**

[full note](notes/snowplow.md)

---

### [krateo-platformops/installer 0.3.1072](https://github.com/krateo-platformops/installer/releases/tag/0.3.1072) — 2026-12-26

Updates no longer stop halfway through the post-upgrade hook process. Registering the definition, waiting for the CRD, and writing the Installer object now run as a single Kubernetes Job to completion without the helm client.
If the upgrade job fails while running, the Installer object will carry the annotation `krateo.io/update-unfinished`.
Documentation regarding upgrade rollback and usage has been updated to reflect these changes.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1071](https://github.com/krateo-platformops/installer/releases/tag/0.3.1071) — 2026-12-26

The release workflow now requires tag messages to include specific paragraphs ("For whoever updates" and "Way back"). These sections appear at the top of the release text. The release job fails if these sections are missing from the tag. Existing releases are not changed.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1070](https://github.com/krateo-platformops/installer/releases/tag/0.3.1070) — 2026-12-26

- Updated `krateo-capability-roles` to 0.13.0.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1069](https://github.com/krateo-platformops/installer/releases/tag/0.3.1069) — 2026-12-26

- Updated selfservice line to 0.2.173; the default OpenStack version for customer platforms moves from 0.3.77 to 0.3.82. Set `componentValues.child-platform-profile.childKrateo.openstack.version` to remain on 0.3.77.

[full note](notes/installer.md)

---

### [krateo-platformops/oasgen-provider 1.24.0](https://github.com/krateo-platformops/oasgen-provider/releases/tag/1.24.0) — 2026-12-26

*   **RestDefinition deletion completes for non-owners:** Deleting a `RestDefinition` that does not own its generated CRD now completes successfully. Previously, the deletion process would hang indefinitely.
*   **Prevents accidental RBAC deletion:** Teardown for non-owner definitions no longer removes the owning definition's RBAC resources. In 1.23.0, name collisions caused shared RBAC to be deleted during teardown, resulting in controllers repeatedly losing readiness.
*   **Protects credential grants:** `AuthSecretRoleName` and `SecretRefRoleName` are now skipped during teardown for non-owner definitions to prevent unintended deletion across namespaces.

[full note](notes/oasgen-provider.md)

---

### [krateo-platformops/installer 0.3.1068](https://github.com/krateo-platformops/installer/releases/tag/0.3.1068) — 2026-12-26

- Updated `krateo-postgres-backup-check` to 0.1.3, which now allows `apiServerEgress` port or cilium traffic without requiring CIDRs.

[full note](notes/installer.md)

---

### [krateo-platformops/sse-proxy 1.12.0](https://github.com/krateo-platformops/sse-proxy/releases/tag/1.12.0) — 2026-12-26

The `GET /events` endpoint now accepts two optional query parameters:
*   `reason`: Filters for events with exactly this reason. Must be at most 128 bytes of UTF-8 without control characters; invalid values return `400`.
*   `involved_object_uid`: Filters for events about the object with this UUID. Invalid UUIDs return `400`.

[full note](notes/sse-proxy.md)

---

### [krateo-platformops/observability 3.1.207](https://github.com/krateo-platformops/observability/releases/tag/3.1.207) — 2026-12-26

The `krateo-observability` chart is updated to version 0.1.130.
**New Alert**
*   `sre-krateo-composition-refused` (High, core): Fires when a composition chart is refused due to schema violations or rendering errors. It requires the log line `composition refused` to persist for 5 minutes within a 15-minute window.

[full note](notes/observability.md)

---

### [krateo-platformops/sse-proxy 1.11.2](https://github.com/krateo-platformops/sse-proxy/releases/tag/1.11.2) — 2026-12-26

*   Events stored late now reach the live stream via `GET /notifications`. Previously, rows stored seconds after newer ones due to batching were not always sent in order.
*   **Ordering:** An event can be up to 30 seconds older than the one before it. Clients displaying lists by time should sort them.
*   **Duplicates:** No event is sent twice while the same pod runs. After a restart, the new pod starts at most 30 seconds back.

[full note](notes/sse-proxy.md)

---

### [krateo-platformops/cmp-usage-collector 0.13.1](https://github.com/krateo-platformops/cmp-usage-collector/releases/tag/0.13.1) — 2026-12-26

- The health loop now accepts configuration.
- Added unit tests for the health collector and main entry points.
- Updated end-to-end testing infrastructure including new workflows and Kind scripts.

[full note](notes/cmp-usage-collector.md)

---

### [krateo-platformops/installer 0.3.1067](https://github.com/krateo-platformops/installer/releases/tag/0.3.1067) — 2026-12-26

Updates OpenTelemetry collectors to retain data longer during ClickHouse unavailability. ClickHouse table creation is now handled by `krateo-observability` v0.1.122 or later; no configuration changes are required.
*   Bumps `otel-collector-deployment` (0.3.34 → 0.3.38), `otel-collector-daemonset` (0.1.62 → 0.1.69), `otel-collector-gateway` (0.1.6 → 0.1.10), and `otel-collector-tailsampling` (0.1.27 → 0.1.31).

[full note](notes/installer.md)

---

### [krateo-platformops/core-provider 2.13.195](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.195) — 2026-12-26

*   Compositions no longer remain stuck in `Ready=False/Creating` when an object is deleted externally and subsequently omitted from chart rendering (for example, due to a `lookup`). The controller now writes a new Helm revision without the object, allowing the composition to recover automatically.
*   The controller now logs when objects are dropped because they were already gone: `Composition render dropped objects that were already gone; the release now records the change`.
*   Updated composition controller plumbing to v1.152.0. Recreated objects now carry Helm ownership marks immediately, and transient API unavailability triggers a retry instead of causing the release to forget the object.

[full note](notes/core-provider.md)

---

### [krateo-platformops/installer 0.3.1066](https://github.com/krateo-platformops/installer/releases/tag/0.3.1066) — 2026-12-26

*   Fresh installations no longer stall in a non-`Ready` state when `features.showback` is enabled. Previously, the `demo-pricing` component was installed automatically but failed to render without `priceSet` or `priceList` configuration.
*   The `demo-pricing` component is now installed only when `componentValues.demo-pricing` includes a `priceSet` or `priceList` and `componentValues.showback.compositionShowback.enabled` is true.
*   If installation is withheld due to missing configuration, `krateo-withheld-report` identifies the missing setting.

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.8.245](https://github.com/krateo-platformops/frontend/releases/tag/1.8.245) — 2026-12-26

*   Fixed an issue where actions triggered from forms in a drawer or dialog failed with "This action needs a value that isn't here". This occurred when the action path required page address parameters (e.g., `/${id}/people`). Forms in overlays are mounted beside the page route, and while data reads already accessed the page's address parameters, actions did not. Actions now correctly read the same page parameters as reads.
*   Added end-to-end tests covering drawer and dialog scenarios for POST and PATCH actions, including navigation changes while the shell remains mounted.

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.1065](https://github.com/krateo-platformops/installer/releases/tag/0.3.1065) — 2026-12-26

- Access to the ClickHouse tool now requires explicit named groups. If `clickhouse-mcp-server` is installed without configuration, the installer defaults to `adminsGroups` and `krateo:alert-provider` (if installed).
- Custom configurations for `componentValues.agentgateway-policies.mcpServerSubjects.clickhouse-mcp-server.groups` are no longer merged. If you define this entry, you must list all desired groups explicitly.
- Users requiring telemetry access for roles outside the defaults must update their configuration to include those groups.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1064](https://github.com/krateo-platformops/installer/releases/tag/0.3.1064) — 2026-12-26

Updates `krateo-observability` to 0.1.128 and `krateo-certificate-probe` to 0.1.3.
*   **Requirement:** The new CompositionDefinition alert requires `core-provider` 2.13.193 or later.
*   **Upgrade Impact:** The HyperDX pod is replaced once. The ClickHouse schema Job runs anew. ClickHouse, Keeper, and MongoDB do not restart.

[full note](notes/installer.md)

---

### [krateo-platformops/observability 3.1.206](https://github.com/krateo-platformops/observability/releases/tag/3.1.206) — 2026-12-26

- ClickHouse restarts once on update, also with `auditPage.enabled: false`.
- OpenTelemetry collector pods restart on roll.
- The statement copying `k8s.pod.labels.krateo.io/composition-id` to log attributes is gone; a pod's label is now the resource attribute `k8s.io/composition-id`.

[full note](notes/observability.md)

---

### [krateo-platformops/installer 0.3.1063](https://github.com/krateo-platformops/installer/releases/tag/0.3.1063) — 2026-12-26

- Updated `alert-provider` and `alert-provider-crds` from 0.2.114 to 0.2.115; alerts now join open incidents only if the same program is affected or a common cause is named.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1062](https://github.com/krateo-platformops/installer/releases/tag/0.3.1062) — 2026-12-26

The Keycloak OpenShift Route name now aligns with the hostname Keycloak uses when `exposure.hosts.keycloak` is not explicitly set. This applies to `exposure.type: Gateway` in host mode.
Previously, the Route was named after the Service while Keycloak answered on `componentValues.keycloak.keycloak.hostname`, creating an unreported mismatch.
*   **Precedence:** `exposure.hosts.keycloak` still takes precedence if defined.

[full note](notes/installer.md)

---

### [krateo-platformops/alert-provider 0.2.115](https://github.com/krateo-platformops/alert-provider/releases/tag/0.2.115) — 2026-12-26

*   Incident grouping now isolates workloads. A firing creates a new incident if the workload differs from open incidents, unless a shared cause is explicitly quoted in the root cause.
*   Incidents opened by firings carry the `observability.krateo.io/workloads` annotation listing affected workloads (max 20).
*   Workloads are identified by record labels (e.g., `service cart in namespace mobile` for spans/logs, `Pod cart-x in namespace mobile` for events).

[full note](notes/alert-provider.md)

---

### [krateo-platformops/installer 0.3.1061](https://github.com/krateo-platformops/installer/releases/tag/0.3.1061) — 2026-12-26

- Updated `blueprint-render-service` to 0.9.1 and `openstack-capabilities` to 0.3.84; `blueprint-render-service` will restart once during upgrade.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1060](https://github.com/krateo-platformops/installer/releases/tag/0.3.1060) — 2026-12-26

*   The weekly `restore-check` test no longer times out when the installer manages `cloudnative-pg`. Previously, the network policy restricted the database operator to the `cnpg-system` namespace, but the installer runs `cloudnative-pg` in the `platform` namespace. The `componentValues.restore-check.networkPolicy.keycloak.operator.namespace` value is now automatically populated with the correct namespace when unset and the installer's `cloudnative-pg` is enabled. Explicitly set values take precedence.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1059](https://github.com/krateo-platformops/installer/releases/tag/0.3.1059) — 2026-12-26

Fixed a crash-loop affecting new installations when `features.showback` is enabled without explicit ClickHouse login credentials.
Previously, showback attempted to connect as the default ClickHouse user without a password. Recent changes in `krateo-observability` require authentication and restrict the default user to localhost, causing showback to fail. The installer now automatically configures the login created by `krateo-observability` for showback, provided the address points to the platform's own ClickHouse and no `username`, `existingSecret`, or `existingSecretKey` are set in `componentValues`.
Documentation updated in `docs/configuration.md`.

[full note](notes/installer.md)

---

### [krateo-platformops/oasgen-provider 1.23.0](https://github.com/krateo-platformops/oasgen-provider/releases/tag/1.23.0) — 2026-12-26

*   Ambiguous definitions without an owner annotation are now refused. Previously, these were resolved by namespace alphabetical order. Clusters with multiple unowned definitions declaring the same kind must remove the ambiguity.
*   **Definition Ownership:** Corrected logic where the alphabetically earlier namespace took control of a kind regardless of ownership. Consumers previously read OpenAPI documents and server addresses from the wrong definition. Selection now enforces the CRD's owner annotation.
*   **Finalizer Stuckness:** Resolved a wedge where `manageFinalizers` counted instances incorrectly for refused definitions. This caused `Observe` to fail, preventing `Delete` from being called and leaving finalizers stuck on the owner. Ownership is now decided before counting.

[full note](notes/oasgen-provider.md)

---

### [krateo-platformops/installer 0.3.1058](https://github.com/krateo-platformops/installer/releases/tag/0.3.1058) — 2026-12-26

When access requests are enabled, the installer now automatically configures `identity-lifecycle` access request emails to redirect users to the portal's sign-in page after setting a password. This occurs without extra settings if both `accessRequest.email.clientId` and `.redirectUri` are unset.
This behavior requires:
*   `krateo-keycloak-realm` version 0.10.0 or later.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1057](https://github.com/krateo-platformops/installer/releases/tag/0.3.1057) — 2026-12-26

*   `github-provider-kog` and `github-provider-kog-config` 0.27.0 refuse property names or values that GitHub cannot store immediately. Configurations using invalid properties will now fail validation.
*   Components with `multiInstance: true` support extra named instances via `componentInstances.<component>[]`. Each instance creates a separate composition and Helm release (`<component>-<name>`) isolated to its own values.
*   `git-provider-token` and `github-provider-kog-config` support named instances.

[full note](notes/installer.md)

---

### [krateo-platformops/observability 3.1.205](https://github.com/krateo-platformops/observability/releases/tag/3.1.205) — 2026-12-26

- Gateway log fields now enforce length limits (e.g., 128–1024 bytes); excess data is truncated with `...TRUNCATED`.
- Gateway console lines exceeding 16384 bytes are truncated.
- Enabling HyperDX ClickHouse TLS requires pod annotation `krateo.io/clickhouse-tls`.

[full note](notes/observability.md)

---

### [krateo-platformops/installer 0.3.1056](https://github.com/krateo-platformops/installer/releases/tag/0.3.1056) — 2026-12-26

*   Updated `openstack-capabilities` dependency from 0.3.76 to 0.3.83. The values schema is unchanged; no component value updates are required.
*   When `features.openstack` is enabled, the installer now automatically creates the `openstack-system` namespace. This namespace is labeled with `helm.sh/resource-policy: keep`. Existing namespaces not managed by this release are left unchanged.
*   The `approve-compute-tier` capability and associated ClusterRole have been added. Setting or changing the compute-tier approval annotation now requires this permission.

[full note](notes/installer.md)

---

### [krateo-platformops/provider-runtime v1.37.0](https://github.com/krateo-platformops/provider-runtime/releases/tag/v1.37.0) — 2026-12-25

Error messages are now uniform across conditions, events, logs, spans, error hooks, and returned errors. Kubernetes API errors display their code and reason; other errors show the Go type of the innermost error. Programmatic error handling using `errors.Is`, `errors.As`, and Kubernetes predicates works as before.
*   Added `reconciler.WithErrorTexts` configuration option.
*   Added a log line and metric for unrecognized errors.

[full note](notes/provider-runtime.md)

---

### [krateo-platformops/installer 0.3.1055](https://github.com/krateo-platformops/installer/releases/tag/0.3.1055) — 2026-12-25

- Rendering now fails if `features.tenantOnboarding` is enabled while `authn.exactUsernames.enabled` is explicitly set to `false`.
- Enabling `features.tenantOnboarding` now automatically enables `authn.exactUsernames.enabled`. The `authn` chart default (`false`) previously prevented the writing of labels required by tenant onboarding rules.
- Upgrades with `tenantOnboarding` enabled will trigger a single `authn` restart to apply the configuration.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1054](https://github.com/krateo-platformops/installer/releases/tag/0.3.1054) — 2026-12-25

- Updated 18 selfservice line components from 0.2.171 to 0.2.172.
- Added `github-property-definitions` (0.2.172) as an opt-in component controlled by `features.githubPropertyDefinitions` (disabled by default).
- New chart keys are declared in the values schema without defaults.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1053](https://github.com/krateo-platformops/installer/releases/tag/0.3.1053) — 2026-12-25

- `componentValues.identity-lifecycle` now declares `userLifecycle` keys in the values schema.
- Types and limits are enforced via `chart/values.schema.json`.
- No default values are introduced; existing configurations without explicit `userLifecycle` settings will render unchanged.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1052](https://github.com/krateo-platformops/installer/releases/tag/0.3.1052) — 2026-12-25

- Updated `access-review` and `access-review-crds` to 0.2.11; campaign closures now generate an additional audit record per decided grant, and the `access-review` pod will restart once during the update.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1051](https://github.com/krateo-platformops/installer/releases/tag/0.3.1051) — 2026-12-25

* Updated `agentgateway-controller` and `agentgateway-policies` to 0.8.34; access-log field length is now limited.

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.8.244](https://github.com/krateo-platformops/frontend/releases/tag/1.8.244) — 2026-12-25

- The web server access log format is now JSON (time, method, path, status, bytes, duration, proxied answer status). Log pipelines parsing the previous format must be updated. See `docs/configuration.md`.
- **Theme Consistency:** Saved brand colors now apply to the entire portal, including cards, borders, tables, search fields, windows, drawers, and menus. Previously, some elements retained stock colors.
- **Text Contrast:** Lighter texts are derived from the saved text color to maintain a contrast ratio of 4.5:1 or better on pages, cards, and table headers. Menus use a readable color if no specific menu text color is saved.

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.1050](https://github.com/krateo-platformops/installer/releases/tag/0.3.1050) — 2026-12-25

The `keycloak` and `identity-lifecycle` components no longer report `FieldsDeclared=False` for the service type field. The installer now supports setting `serviceType: false` in component pins, preventing it from writing `spec.service` for components whose charts do not define a service type.
All other exposed components are written as before. No restarts or value changes are required when updating to this version.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1049](https://github.com/krateo-platformops/installer/releases/tag/0.3.1049) — 2026-12-25

- Updated `cmp-usage-collector` to 0.12.0. The collector pod restarts once during upgrade. Optional ClickHouse TLS configuration is available via `componentValues.cmp-usage-collector.health.clickhouse.tls` (serverName, caBundle). Usage windows are now written only from complete snapshots, merging rows that differ only in blueprint version. Downgrading to 0.3.1048 requires removing new keys from values first.

[full note](notes/installer.md)

---

### [krateo-platformops/cmp-usage-collector 0.13.0](https://github.com/krateo-platformops/cmp-usage-collector/releases/tag/0.13.0) — 2026-12-25

*   Added configuration for request defaults; disabled by default.
*   Updated Helm chart values and schema to support child reader defaults.
*   Improved handling for Kubernetes kinds where a specific version is no longer served.

[full note](notes/cmp-usage-collector.md)

---

### [krateo-platformops/installer 0.3.1048](https://github.com/krateo-platformops/installer/releases/tag/0.3.1048) — 2026-12-25

*   Cert-manager now automatically disables Gateway API support when Gateway API types are not present in the cluster. Previously, cert-manager would crash on startup in installations using `features.cnpgBackups` or `features.internalTls` without a gateway configured. This failure prevented users from signing in when `features.keycloak` was enabled.
*   A new configuration option `componentValues.cert-manager.cert-manager.config.gatewayAPI.enabled` is available. If set explicitly, this value overrides the automatic detection logic.
*   When enabling gateway features after installation, cert-manager pods may restart several times while waiting for Gateway API types to become available. This process typically takes about 45 seconds.

[full note](notes/installer.md)

---

### [krateo-platformops/git-provider 0.18.0](https://github.com/krateo-platformops/git-provider/releases/tag/0.18.0) — 2026-12-25

- When `enableUpdate` is false and a pushed commit is missing from the target branch, the status now sets `Ready=False` with reason `BlockedUntilSpecChange` instead of `Unavailable`. Waits fail immediately instead of holding until timeout.
- Updated Go toolchain to 1.26.12, golang.org/x modules to 0.64.0, OpenTelemetry to 1.47.0, and testify to 1.12.1.

[full note](notes/git-provider.md)

---

### [krateo-platformops/installer 0.3.1047](https://github.com/krateo-platformops/installer/releases/tag/0.3.1047) — 2026-12-25

- Updates `core-provider` and `core-provider-crds` from 2.13.192 to 2.13.194; expect a single restart of the core-provider and every composition controller during upgrade.

[full note](notes/installer.md)

---

### [krateo-platformops/helm-render-service 0.9.1](https://github.com/krateo-platformops/helm-render-service/releases/tag/0.9.1) — 2026-12-25

*   Replaced `hack/preflight-refs.py` with the shared preflight-refs reusable workflow pinned at 3.13.0. This fixes issues where image references written as split keys, bare Docker Hub names, or digests were missed or read differently.
*   Updated the release notes workflow to use shared CI 3.11.0.
*   Updated Go dependencies.

[full note](notes/helm-render-service.md)

---

### [krateo-platformops/installer 0.3.1046](https://github.com/krateo-platformops/installer/releases/tag/0.3.1046) — 2026-12-25

Updates keycloak-config-kog to 0.32.1; controllers restart once during update and downgrades below this version are refused.

[full note](notes/installer.md)

---

### [krateo-platformops/oasgen-provider 1.22.0](https://github.com/krateo-platformops/oasgen-provider/releases/tag/1.22.0) — 2026-12-25

*   Upgrading while async operations are in flight may duplicate resources at the vendor. Ensure no resources carry `krateo.io/async-operation-id` before upgrading.
*   Generated controllers no longer rewrite resources to the vendor when an unrelated part of a referenced Secret changes. Fingerprinting now uses a keyed HMAC of resolved values rather than the Secret's resourceVersion.
*   `Ready=False/Creating` conditions now always include a cause message.

[full note](notes/oasgen-provider.md)

---

### [krateo-platformops/observability 3.1.204](https://github.com/krateo-platformops/observability/releases/tag/3.1.204) — 2026-12-25

TLS between ClickHouse and its clients is now available as an option, off by default. When disabled, chart renders remain identical to the previous release, except collector pods will roll once due to an optional volume mount. ClickHouse, Keeper, and MongoDB do not restart when the option is off.
**Configuration**
*   **krateo-observability:** `clickstack.clickhouse.cluster.spec.settings.tls` and `clickstack.clickhouse.keeper.spec.settings.tls` (enabled, required, serverCertSecret, caBundle).

[full note](notes/observability.md)

---

### [krateo-platformops/identity-lifecycle 0.29.0](https://github.com/krateo-platformops/identity-lifecycle/releases/tag/0.29.0) — 2026-12-25

*   **Consent:** The `Consent` CRD now supports an optional `text` field (maximum 4096 characters). The service validates this field against SHA-256 but does not write it yet. Records with invalid copies do not query the CRM.
*   **AccessRequest:** New status fields are declared for CRM cleanup (`status.crm.recreatePhase`, `recreateOldContactId`, `recreateNewContactId`, `recreated`). These are understood but not written by this release. Requests carrying these fields are preserved without altering the contact.
*   **GroupMembership:** Resources missing `spec.accountId` can now recover it using `status.userId`. The `Ready` condition includes two new reasons: `AccountIDMissing` and `ExpectedUserIDMissing`.

[full note](notes/identity-lifecycle.md)

---

### [krateo-platformops/access-review 0.2.11](https://github.com/krateo-platformops/access-review/releases/tag/0.2.11) — 2026-12-25

- Every text element on the Access reviews page now has a translation key.
- Documentation describes the campaign report plainly.
- Internal auditing logic now uses `audit.ControllerActor` instead of a local copy.

[full note](notes/access-review.md)

---

### [krateo-platformops/showback 0.17.0](https://github.com/krateo-platformops/showback/releases/tag/0.17.0) — 2026-12-25

Introduced the `Budget` resource with a reconciliation loop and status reporting. Users receive notifications when cost thresholds are crossed.
Enhancements include grouping by tag, period selection, and decimal totals. The interface now hides empty Tag columns and maintains cost visibility on mobile devices. Currency symbols display immediately after values.
The full API is now documented via OpenAPI. `GET /v1/capabilities` announces `resourceTags`. Each HTTP call generates one OpenTelemetry server span.

[full note](notes/showback.md)

---

### [krateo-platformops/cmp-usage-collector 0.12.0](https://github.com/krateo-platformops/cmp-usage-collector/releases/tag/0.12.0) — 2026-12-25

*   **ClickHouse TLS:** Optional TLS support for ClickHouse connections is now available. Configuration includes CA bundle and server name via Helm values. TLS is disabled by default.
*   **Recording Logic:** The collector now emits one record per window and composition. Known state is preserved when processing partial answers.
*   Updated configuration and child-reader documentation.

[full note](notes/cmp-usage-collector.md)

---

### [krateo-platformops/identity-lifecycle 0.28.0](https://github.com/krateo-platformops/identity-lifecycle/releases/tag/0.28.0) — 2026-12-25

The `UserLifecycle` CRD and Helm chart now include `status.notedUsernames`. During deactivation, every username confirmed by authn is added to this list (up to 64) and kept until the person is active again. Access marks are removed under these noted names as well as under the confirmed ones.
`status.platformUsernames` remains what authn confirmed at the last pass that determined the names.

[full note](notes/identity-lifecycle.md)

---

### [krateo-platformops/frontend 1.8.243](https://github.com/krateo-platformops/frontend/releases/tag/1.8.243) — 2026-12-25

- First load is faster due to compression and single settings read.
- Users unable to open the page frame see an error page naming the account with a sign-out option.
- Content without an address displays a plain text message instead of failing.

[full note](notes/frontend.md)

---

### [krateo-platformops/nightly-review 0.2.13](https://github.com/krateo-platformops/nightly-review/releases/tag/0.2.13) — 2026-12-25

- `values.yaml` now includes destinations for `groups-page` and `keycloak-upstream-realm`.
- Drift findings caused by installer updates are warnings on pull requests instead of failures. Checks still fail on pushes to main, daily runs, and manual runs.
- Updated Go toolchain to 1.26.12 and `golang.org/x/net` to 0.64.0.

[full note](notes/nightly-review.md)

---

### [krateo-platformops/core-provider 2.13.194](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.194) — 2026-12-25

Child compositions now wait up to 2 minutes if the parent Helm release cannot be read during uninstallation. Previously, children were removed immediately even if the parent release was inaccessible, which could occur during parent upgrades.
*   `status.chartImages` is written less frequently. The `apiVersionsDigest` field now persists independently, preventing unnecessary updates when cluster API versions change but chart images do not.
*   Controller digest updates now correctly set `Ready=False/Creating` immediately upon rollout start, preventing stale `Ready=True` states.

[full note](notes/core-provider.md)

---

### [krateo-platformops/installer 0.3.1045](https://github.com/krateo-platformops/installer/releases/tag/0.3.1045) — 2026-12-25

Updates `keycloak` and `keycloak-operator` charts from `0.16.0` to `0.17.0` (default server image `26.8.3-0.3.0`); the Keycloak pod will restart during upgrade, causing a brief sign-in interruption.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1044](https://github.com/krateo-platformops/installer/releases/tag/0.3.1044) — 2026-12-25

The `components[]` array now supports an optional boolean `scaleToZero`. When set, this writes `spec.controller.scaleToZero` to the component's CompositionDefinition. This setting acts as an override on pinned components, similar to `pool`, `resources`, and `workers`.
The field is written whenever explicitly set, including `false`. If unset, the render remains byte-identical to previous versions.
Setting `scaleToZero: true` is refused during rendering if combined with:

[full note](notes/installer.md)

---

### [krateo-platformops/observability 3.1.203](https://github.com/krateo-platformops/observability/releases/tag/3.1.203) — 2026-12-25

- New `sre-audit-queue-not-sent` fires when programs fail to send audit records (`krateo.audit.queue.not_sent` counter or log line).
- New `sre-collector-requests-refused` counts unreadable or oversized requests.
- New `sre-collector-audit-queue-copy-gone` alerts when an audit collector copy stops reporting with queued records.

[full note](notes/observability.md)

---

### [krateo-platformops/identity-lifecycle 0.27.0](https://github.com/krateo-platformops/identity-lifecycle/releases/tag/0.27.0) — 2026-12-24

- **CRM (HubSpot):** When `contactRemoval` is configured with `erase`, `newsletterSubscriptionTypeId` is now required. The render and controller refuse the configuration without it. This feature is off by default.
- **Identity Provider TLS:** New optional field `identityProvider.caBundle` accepts a ConfigMap key containing a private CA. HTTPS calls to Keycloak (controllers, groups service, events reader) trust this CA alongside system roots. The CA is read at every call; renewal requires no restart. HTTP or insecure configurations work as before.
- **Consent Response:** Updated response text returns "text" instead of "consent".

[full note](notes/identity-lifecycle.md)

---

### [krateo-platformops/installer 0.3.1043](https://github.com/krateo-platformops/installer/releases/tag/0.3.1043) — 2026-12-24

- The default CPU request for the authn component has increased from `50m` to `100m`. Values explicitly set in `componentValues` remain unchanged.
- The namespace used for sign-in times is no longer retained. It is removed when `loginTimes.namespace` is emptied or authn is uninstalled, deleting any stored times.
- Updated `authn` and `authn-crds` dependencies from `0.97.0` to `0.100.0`.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1042](https://github.com/krateo-platformops/installer/releases/tag/0.3.1042) — 2026-12-24

- The default value for `config.maxCompareCandidates` is now 10 (previously 50). Existing values set in `componentValues` remain unchanged.
- `config.compareTimeoutSeconds` is declared without a default value (chart uses 60).
- Bumps `alert-provider` and `alert-provider-crds` to 0.2.114. The alert-provider pod restarts once and the bootstrap Job runs once.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1041](https://github.com/krateo-platformops/installer/releases/tag/0.3.1041) — 2026-12-24

Updates `identity-lifecycle` and `identity-lifecycle-crds` components from 0.22.0 to 0.26.0 (versions 0.23.0–0.25.0 are skipped).
*   Requires `keycloak-config-kog` version 0.32.0 or later.
*   Introduces optional `eventsReader` configuration (`enabled` and `realms`). Keys are unset by default; existing installations remain unaffected unless explicitly configured.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1040](https://github.com/krateo-platformops/installer/releases/tag/0.3.1040) — 2026-12-24

Updates `krateo-keycloak-realm` to 0.33.1 and declares eight new schema keys, all unset by default. Using `clients[].stepUp` requires `keycloak-config-kog` 0.19.0+ and `providerSignOut` requires `authn-crds` 0.94.0+.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1039](https://github.com/krateo-platformops/installer/releases/tag/0.3.1039) — 2026-12-24

Users with `features.certificateProbe` enabled must update their values files. The schema refuses previous network policy keys.
- Rename `networkPolicy.apiServerCidrs` to `networkPolicy.apiServerCIDRs`.
- Rename `networkPolicy.apiServerPort` to `networkPolicy.apiServerPorts`. This field is now a required list.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1038](https://github.com/krateo-platformops/installer/releases/tag/0.3.1038) — 2026-12-24

Updates `krateo-observability` to 0.1.122, moving database table creation (`krateo_audit`, trace-id lookup) to the database job and adding new alerts (`sre-collector-queue-filling`, `sre-maintenance-window-open-too-long`) and maintenance policy options; note that database job pods may fail transiently (up to 3 pods in the first 2 minutes) during upgrade before completing successfully.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1037](https://github.com/krateo-platformops/installer/releases/tag/0.3.1037) — 2026-12-24

*   **Alert Provider:** In default installations where agents are not installed, `config.autopilotA2aUrl` is now set to an empty string. Previously, this address was populated even when agents were absent, causing the alert-provider to restart once during installation. Existing incidents remain open for manual resolution.
*   **Schema Budget:** Updated schema size budget enforcement. The budget is now 600,000 bytes for two served versions on core-provider 2.13.192 and above (495,000 bytes for older versions). The validation gate warns when schema sizes approach 90% of limits, including the ConfigMap, the pair limit of 1,400,000 bytes, and the archive limit.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1036](https://github.com/krateo-platformops/installer/releases/tag/0.3.1036) — 2026-12-24

Updates `portal`, `portal-agents`, and page charts to version 1.8.321 (skipping 1.8.320), enabling six previously non-functional navigation buttons and granting dashboard reader groups in `krateo-system` `get` access to the `tenant-credit` ConfigMap.

[full note](notes/installer.md)

---

### [krateo-platformops/core-provider 2.13.193](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.193) — 2026-12-24

*   The `Ready` condition reason for composition definitions with `spec.controller.scaleToZero` has changed. While waiting for a controller pod, the reason is now `ControllerNotRunning` instead of `ScaledToZero`.
*   Composition definitions now include `status.scaleToZero.waitingSince` when `spec.controller.scaleToZero` is enabled. This timestamp tracks how long compositions have been waiting for a controller without an available pod. The field clears when a pod becomes available, the last composition is removed, or the definition opts out.
*   Reconciliation frequency for a resting controller's kind has been adjusted. Checks occur every 15 seconds while compositions wait for a controller, and every 5 minutes when no events occur.

[full note](notes/core-provider.md)

---

### [krateo-platformops/installer 0.3.1035](https://github.com/krateo-platformops/installer/releases/tag/0.3.1035) — 2026-12-24

- Updated `authn` and `authn-crds` from 0.92.0 to 0.97.0; `authn`'s pod restarts once and its Role may now update users' status in its own namespace.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1034](https://github.com/krateo-platformops/installer/releases/tag/0.3.1034) — 2026-12-24

*   The configuration key `accessRequest.smtp.tenantId` has been removed. Set `accessRequest.smtp.token.url` and `accessRequest.smtp.token.scope` instead.
*   `identity-lifecycle` and `identity-lifecycle-crds` updated from 0.19.0 to 0.22.0. New configuration keys are declared without defaults.
*   `groups-page` 1.8.319 added as a new component, disabled by default behind `features.groupsPage`.

[full note](notes/installer.md)

---

### [krateo-platformops/identity-lifecycle 0.26.0](https://github.com/krateo-platformops/identity-lifecycle/releases/tag/0.26.0) — 2026-12-24

- **Identity Provider Events Reader:** A new component reads user events stored in the Keycloak realm and writes them as audit records. This feature is off by default and configured via `eventsReader.*` values.
- **Event Coverage:** Captures sign-ins (success/failure), sign-outs, credential changes, address/profile updates, reset requests, setup links, external provider linking/unlinking, and account creation. Administrator changes in the identity provider are not included.
- **Privacy:** Audit records do not contain usernames, email addresses, tokens, session IDs, or external provider IDs. Sessions are recorded as hashes matching authentication records.

[full note](notes/identity-lifecycle.md)

---

### [krateo-platformops/installer 0.3.1033](https://github.com/krateo-platformops/installer/releases/tag/0.3.1033) — 2026-12-24

- The default for `realm.events.types` includes ten additional event types.
- Updated `krateo-keycloak-realm` from 0.30.0 to 0.32.0, declaring new configuration keys including `identityProviders[].existingAccounts` and `realm.internationalization`.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1032](https://github.com/krateo-platformops/installer/releases/tag/0.3.1032) — 2026-12-24

- Updates `keycloak-config-kog` from 0.28.1 to 0.32.0.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1030](https://github.com/krateo-platformops/installer/releases/tag/0.3.1030) — 2026-12-24

*   `keycloak-config-kog` is upgraded to 0.28.1; downgrading the installer below this version is not supported for this component as it will remain at 0.28.1 and report as not ready due to appended status fields.

[full note](notes/installer.md)

---

### [krateo-platformops/core-provider 2.13.192](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.192) — 2026-12-24

*   **Composition Version Updates:** Server-side apply operations no longer fail after a composition moves to a new chart version. The controller now updates `managedFields` to match the composition's current version automatically.
*   **Parent Upgrade Interruptions:** Child compositions removed during a parent upgrade now wait for the upgrade to complete. If a child composition returns in a later revision (e.g., after a rollback) within 5 minutes, its existing Helm release is preserved.
*   **Deleted Composition Cleanup:** Roles and RoleBindings granting access to a composition (labeled `krateo.io/shared-composition`) are now deleted when the composition no longer exists. Previously, these permissions could persist and serve outdated API versions. Cleanup occurs after two reads spaced two minutes apart.

[full note](notes/core-provider.md)

---

### [krateo-platformops/installer 0.3.1029](https://github.com/krateo-platformops/installer/releases/tag/0.3.1029) — 2026-12-24

*   Updates snowplow and snowplow-crd to 1.12.99; triggers a one-time restart with slower initial visits and adds optional `componentValues.snowplow.env.OTEL_EXPORTER_OTLP_LOGS_ENDPOINT` configuration (unset by default).

[full note](notes/installer.md)

---

### [krateo-platformops/identity-lifecycle 0.25.0](https://github.com/krateo-platformops/identity-lifecycle/releases/tag/0.25.0) — 2026-12-24

- `hubspot.pageUri` and `hubspot.pageName` are retired. Empty values are accepted; set values are refused at render.
- Upgrade the CRDs chart before deploying the controller to support new optional status fields.
- **Consent Texts:** The intake serves texts with a version. Requests record the version, SHA-256, and time. `processing.kind` is required when this feature is enabled. A version not offered is refused with 409.

[full note](notes/identity-lifecycle.md)

---

### [krateo-platformops/portal 1.8.321](https://github.com/krateo-platformops/portal/releases/tag/1.8.321) — 2026-12-24

Fixed an issue where clicking certain per-row buttons resulted in a 500 error ("This page couldn't be opened") instead of navigating to the intended page. The navigation paths were previously configured as unresolved placeholders, which the portal incorrectly interpreted as jq programs.
The following buttons now correctly resolve the row's address and open the target page:
- **Compositions:** Create button in the composition drawer.

[full note](notes/portal.md)

---

### [krateo-platformops/observability 3.1.202](https://github.com/krateo-platformops/observability/releases/tag/3.1.202) — 2026-12-24

- Install `krateo-observability 0.1.122` **before** collector charts. The schema Job now creates `otel_*`, `krateo_audit`, and trace-id lookup tables; collectors no longer create tables.
- Collectors start without ClickHouse, retrying for 6 hours. Exporters run with `create_schema: false` and no `ttl`.
- **krateo-observability 0.1.122**: New value `global.otelRetention` sets TTL for tables (default 7 days, `auditDays` 732). Deduplication window clause added only when `otelDedup.window` > 0. `chart_ddl` gains rights to create tables and view.

[full note](notes/observability.md)

---

### [krateo-platformops/core-provider 2.13.191](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.191) — 2026-12-24

Fixed an issue where a composition reported `Ready` prematurely immediately after an upgrade. Previously, the status was judged by children recorded for the revision before the upgrade, causing a brief period where the composition appeared ready before its new children were actually ready. The status now reflects the readiness of the new revision's children immediately.
The controller's request tracer no longer maintains a list of seen objects, and the upgrade exercise now waits until the state remains stable.

[full note](notes/core-provider.md)

---

### [krateo-platformops/installer 0.3.1028](https://github.com/krateo-platformops/installer/releases/tag/0.3.1028) — 2026-12-24

*   Updated `core-provider` and `core-provider-crds` to 2.13.190 and added the `FieldsDeclared` condition to `hack/ready-reasons.yaml`.

[full note](notes/installer.md)

---

### [krateo-platformops/snowplow 1.12.99](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.99) — 2026-12-24

- Audit records now truncate text values exceeding 4096 bytes and total records exceeding 120,000 bytes.
- RESTAction stages fail with 422 if the body contains data after the first YAML or JSON document.
- Page budget timeouts during body reads now return 504 instead of 500.

[full note](notes/snowplow.md)

---

### [krateo-platformops/frontend 1.8.242](https://github.com/krateo-platformops/frontend/releases/tag/1.8.242) — 2026-12-24

*   List cards now display a status line between the description and the note.
*   Card descriptions are truncated after two lines.
*   Row action labels and drawer titles can be derived from the row's own key.

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.1027](https://github.com/krateo-platformops/installer/releases/tag/0.3.1027) — 2026-12-24

*   Updates `frontend`, `frontend-crds`, and `builder-gate` to `1.8.241`; fixes an issue where create forms did not start again after a write was accepted.

[full note](notes/installer.md)

---

### [krateo-platformops/core-provider 2.13.190](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.190) — 2026-12-24

*   Fixed an issue where resources belonging to a composition lost their owner reference when the composition version changed. Owner references are now preserved during version updates.
*   Updated API and internals documentation to reflect owner reference handling changes.

[full note](notes/core-provider.md)

---

### [krateo-platformops/installer 0.3.1026](https://github.com/krateo-platformops/installer/releases/tag/0.3.1026) — 2026-12-24

Updates `otel-collector-export` from 0.1.2 to 0.1.8 and declares new keys in the Installer schema to prevent values from being dropped silently. Affected keys include `scope.include`, `fields`, `separateUnverifiedFilter`, `externalSecrets`, `global`, and network policy peers. When `features.otelExport` is enabled, the export collector pod restarts once and signals indicating no destination lists are accepted and discarded.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1025](https://github.com/krateo-platformops/installer/releases/tag/0.3.1025) — 2026-12-24

- Added `keycloak-upstream-realm` 0.3.0 as an opt-in component controlled by `features.keycloakUpstreamRealm` (default `false`). This realm supports demonstrations and tests by providing groups, users, and OIDC/SAML broker clients per downstream realm. Client secrets are generated by External Secrets. Routing is controlled by `exposure.keycloakPlatformRealmOnly` or `exposure.additionalRealmHosts`.
- Fixed CI validation to ignore failures from GitHub's native "Dependabot Updates" job when verifying pinned versions. Previously, these non-build jobs incorrectly blocked version pins.

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.8.241](https://github.com/krateo-platformops/frontend/releases/tag/1.8.241) — 2026-12-24

*   Forms configured to create resources now reset to their default values after a successful submission. Previously, input fields retained the entered data after creation.
*   End-to-end tests for signing out no longer hang when clicking the sign-out button during menu animation.

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.1024](https://github.com/krateo-platformops/installer/releases/tag/0.3.1024) — 2026-12-24

Updates `alert-provider` and `alert-provider-crds` to 0.2.113.
- Adds `config.notEvaluatingAfter` and `config.notEvaluatingMinAlerts` keys to the schema (no defaults set).
- All Alerts now include the `Evaluating` condition.

[full note](notes/installer.md)

---

### [krateo-platformops/core-provider 2.13.189](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.189) — 2026-12-24

Interrupted upgrades that remove a definition no longer require manual cleanup. Previously, if a controller restart occurred while removing a CustomResourceDefinition, recovery failed because Helm could not rollback to a revision referencing the removed kind. The controller now skips objects whose kind or version is no longer served during recovery. Child compositions now wait for parent upgrades to finish before uninstalling.
Compositions now report a `FieldsDeclared` condition indicating whether chart fields match the target kind's schema. This identifies fields the API server currently drops silently but will reject in Helm 4.
- Status `True` (`AllDeclared`): All fields are valid.

[full note](notes/core-provider.md)

---

### [krateo-platformops/alert-provider 0.2.114](https://github.com/krateo-platformops/alert-provider/releases/tag/0.2.114) — 2026-12-24

- The default for `config.maxCompareCandidates` is now 10 (was 50).
- Changing an Alert's `where`, threshold, comparator, or source now opens a new incident. Existing incidents without a digest are not affected and do not receive one. Modifications to description, display name, severity, or interval do not trigger a new incident.
- Comparison of firings with open incidents is significantly faster.

[full note](notes/alert-provider.md)

---

### [krateo-platformops/installer 0.3.1023](https://github.com/krateo-platformops/installer/releases/tag/0.3.1023) — 2026-12-24

*   Fixed an issue where customer orders could not reach the Ready state on fresh platform installations. The installer now automatically sets the `parent-sso-step-up-flow-alias` in the `selfservice-platform` ConfigMap when the realm component is installed and its step-up ladder is enabled. Explicitly configured values take precedence.
*   Added a new CI check (`check-realm-stepup-alias`) to validate consistency between the realm chart and installer helper configurations.

[full note](notes/installer.md)

---

### [krateo-platformops/identity-lifecycle 0.24.0](https://github.com/krateo-platformops/identity-lifecycle/releases/tag/0.24.0) — 2026-12-24

- `GroupMembership` providers whose CRD lacks the `spec.accountId` field are refused.
- Deleting a `GroupMembership` requires the right to patch `KeycloakUserGroupMembership` to prevent removing a person while another membership declares them.
- Memberships bound by account ID require `keycloak-config-kog` 0.32.0.

[full note](notes/identity-lifecycle.md)

---

### [krateo-platformops/installer 0.3.1022](https://github.com/krateo-platformops/installer/releases/tag/0.3.1022) — 2026-12-24

- `features.cnpgBackups` now automatically installs the `cert-manager` operator and CRDs. Previously, `cert-manager` was only available when enabling `features.ingress` or `features.internalTls`, even if only backup functionality was required.
- The component includes the operator and CRDs only; `cert-manager-issuers` and `trust-manager` are not included.
- The `barman-cloud` plugin now renders an Issuer and two Certificates.

[full note](notes/installer.md)

---

### [krateo-platformops/audit v0.32.0](https://github.com/krateo-platformops/audit/releases/tag/v0.32.0) — 2026-12-24

Recordings can now be stored in pieces. New fields track the number of pieces, the hash of the last piece, partial recording details, and the reason for partiality. Replay lists are now recorded as a distinct action.
Grant steps are now individually tracked. Events are emitted for the following steps:
- Request

[full note](notes/audit.md)

---

### [krateo-platformops/installer 0.3.1021](https://github.com/krateo-platformops/installer/releases/tag/0.3.1021) — 2026-12-24

- Ensure no access review campaigns are open before upgrading.
- Updated `access-review` and `access-review-crds` to 0.2.10. The access-review pod restarts once, and the controller writes an additional audit record per decided grant when a campaign closes.

[full note](notes/installer.md)

---

### [krateo-platformops/unstructured-runtime v1.51.3](https://github.com/krateo-platformops/unstructured-runtime/releases/tag/v1.51.3) — 2026-12-24

When a reconcile cannot determine whether an external resource exists, the `Ready` condition now carries the same error message as the `Synced` condition. Previously, `Ready` remained `False/Creating` with an empty message, leaving users without a hint that something was in the way when observing only the `Ready` status.

[full note](notes/unstructured-runtime.md)

---

### [krateo-platformops/alert-provider 0.2.113](https://github.com/krateo-platformops/alert-provider/releases/tag/0.2.113) — 2026-12-24

Alerts now expose an `Evaluating` condition to reflect query health:
*   `False (QueryFailing)`: Set when a HyperDX database query fails recently.
*   `Unknown`: Set when HyperDX does not answer or report status.

[full note](notes/alert-provider.md)

---

### [krateo-platformops/portal 1.8.320](https://github.com/krateo-platformops/portal/releases/tag/1.8.320) — 2026-12-24

*   The creator stamp policy is now a Kyverno `MutatingPolicy` replacing the `ClusterPolicy`. It applies only when `creatorStamp.enabled` is `true`. Install this version before moving to Kyverno 1.20.
*   **Failed Reads:** Interfaces now display errors when a read fails instead of showing 0, "none", or a calm state. Edit forms prevent saving until values load.
*   **Composition Sharing:** Share settings are accessible from a composition's page menu.

[full note](notes/portal.md)

---

### [krateo-platformops/installer 0.3.1020](https://github.com/krateo-platformops/installer/releases/tag/0.3.1020) — 2026-12-24

*   Fixed an issue where deploying multiple blueprints to the same namespace caused groups to lose read access. Previously, conflicting Role and RoleBinding names meant the second blueprint overwrote the first.
*   Resolved Helm deployment failures occurring when multiple blueprints targeted the same namespace. Duplicate Namespace resources are now rendered only once per distinct name.
*   Reader roles and bindings are now named per component (e.g., `<component>-blueprint-readers`) to prevent collisions when blueprints share a namespace.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1019](https://github.com/krateo-platformops/installer/releases/tag/0.3.1019) — 2026-12-24

- Updated `alert-provider` and `alert-provider-crds` to 0.2.112; Alert status objects now include five optional fields and the provider service will restart.

[full note](notes/installer.md)

---

### [krateo-platformops/provider-runtime v1.36.0](https://github.com/krateo-platformops/provider-runtime/releases/tag/v1.36.0) — 2026-12-24

- RBAC roles must now grant `get`, `list`, `watch`, and `update` permissions on every kind. The reconciler now reads the stored object before writing to ensure fields unknown to the controller's Go type are preserved.
- Prevented accidental deletion of fields unknown to the controller's Go type during writes. Previously, updating metadata could send the entire typed object, causing unknown fields to be deleted or the API server to refuse the write. Reconciler, finalizer, and status writes now send only changed fields merged with the stored object.
- Updated Go toolchain to 1.26.12 and `golang.org/x/net` to v0.64.0 (fixes GO-2026-7051 and GO-2026-7052). The `go` line remains at 1.26.0.

[full note](notes/provider-runtime.md)

---

### [krateo-platformops/authn 0.94.0](https://github.com/krateo-platformops/authn/releases/tag/0.94.0) — 2026-12-24

Basic `User` objects now expose a status subresource containing the `NameAvailable` condition. Previously, an administrator could create a `User` whose name belonged to another identity; authn refused sign-in, but the object appeared usable. Authn now writes this condition once per minute on the replica holding the Lease. The status indicates availability without revealing which identity holds the name.
This update modifies the `User` CRD and requires authn to have permissions on `users/status` in its namespace.
OIDC logout requests (`POST /oidc/logout`) can now end the session at the identity provider. This is controlled by the new `spec.providerSignOut` field in `OIDCConfig` (disabled by default).

[full note](notes/authn.md)

---

### [krateo-platformops/installer 0.3.1018](https://github.com/krateo-platformops/installer/releases/tag/0.3.1018) — 2026-12-24

Updates `krateo-observability` to 0.1.120, declaring two optional ClickHouse profile settings (`http_wait_end_of_query`, `http_response_buffer_size`) and updating queries or annotations on nine alerts.

[full note](notes/installer.md)

---

### [krateo-platformops/identity-lifecycle 0.23.0](https://github.com/krateo-platformops/identity-lifecycle/releases/tag/0.23.0) — 2026-12-24

A new opt-in feature allows marking a person's access as ended. Everything is off by default; with defaults, the chart renders as before.
*   **Namespace Labeling:** `userLifecycle.accessMark` adds a label to namespaces of a person whose access has ended. Removed when the person is Active again. Requires admission policies, a namespace selector, and the owner annotation.
*   **Admission Policies:** `userLifecycle.admissionPolicy` deploys two ValidatingAdmissionPolicies (requires Kubernetes 1.30 or later). One restricts who may write the mark; the other prevents users from deactivating themselves.

[full note](notes/identity-lifecycle.md)

---

### [krateo-platformops/installer 0.3.1017](https://github.com/krateo-platformops/installer/releases/tag/0.3.1017) — 2026-12-24

- Updates `krateo-audit-worm` to 0.2.3, enabling dual-speed audit verification (hourly recent seals, daily full chain via `verify-full` CronJob), five new alerts including `chain-shorter` (Critical), and ten optional configuration keys in the schema. If any of the new keys were manually set in values prior to this release, remove them from values and list them in `componentValuesUnset` to ensure compatibility with older versions during rollback.

[full note](notes/installer.md)

---

### [krateo-platformops/observability 3.1.201](https://github.com/krateo-platformops/observability/releases/tag/3.1.201) — 2026-12-24

*   **Configuration Validation:** Named configurations containing template syntax or invalid YAML are now rejected.
*   **Maintenance:** Default alerts now include a maintenance policy. A new alert triggers if a maintenance window remains open longer than expected. See `docs/maintenance-windows.md`.
*   **Data Privacy:** OTel Collector agents no longer store failure text from model or tool calls. Agent content is removed under additional keys.

[full note](notes/observability.md)

---

### [krateo-platformops/installer 0.3.1016](https://github.com/krateo-platformops/installer/releases/tag/0.3.1016) — 2026-12-24

*   **Downgrade requirements:** Reverting to portal 1.8.316 requires removing new value keys and listing them in `componentValuesUnset`. Older versions refuse these keys.
*   **Composition shares:** Downgrading hides composition shares by name in the portal. Remove shares labeled `krateo.io/shared-composition=true` before reverting.
*   **Permissions:** Administrators gain read access to `composition.krateo.io` only in this version if `krateo-capability-roles` policy was installed before the portal. Reverting removes this access.

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.8.240](https://github.com/krateo-platformops/frontend/releases/tag/1.8.240) — 2026-12-24

*   **Localization:** Corrected 281 catalogue keys for failed reads, audit events, Share drawer, agents, service desk, incidents, settings, and dashboard guide. Texts now display in the reader's language.
*   **Charts:** Legends wrap to prevent cutoff and follow data order. Counts display locale-specific thousands separators. "So far" labels render above bars.
*   **Table Export:** Prompts before saving incomplete files. Notices explain denied parts or row limit cuts.

[full note](notes/frontend.md)

---

### [krateo-platformops/authn 0.93.0](https://github.com/krateo-platformops/authn/releases/tag/0.93.0) — 2026-12-24

Users can now end all active sign-ins across every device and agent by calling `POST /logout` with their own token. Each verified logout call generates an `authn.logout` audit record. Refused sign-ins receive a `SessionEnded` header with `Retry-After`.
OIDC providers can now be configured to trust a private Certificate Authority. Set `OIDCConfig.spec.tlsCA` to a Secret key containing the CA certificate. This CA is used instead of system roots for discovery, token, and UserInfo calls. If the CA is invalid or unreadable, sign-in fails without falling back to system roots.
The `GET /strategies` endpoint now caches discovery documents, preventing one unavailable identity provider from blocking access to others.

[full note](notes/authn.md)

---

### [krateo-platformops/portal 1.8.319](https://github.com/krateo-platformops/portal/releases/tag/1.8.319) — 2026-12-24

- The **Create namespace** button in the Marketplace is now controlled by a separate switch `adminCreateNamespaces`, which is off by default. Administrators must enable it alongside `adminGroupWriteAccess` to allow users to create namespaces.
- An empty `tenancy.label` value now consistently means `krateo.io/tenant=true` across all pages. Previously it meant "any value" in some contexts.
- **Marketplace:** Operators and required blueprints are now shown together with an Operators tab. Certification evidence is grouped into a single panel. Deprecated charts show deprecation notices.

[full note](notes/portal.md)

---

### [krateo-platformops/alert-provider 0.2.112](https://github.com/krateo-platformops/alert-provider/releases/tag/0.2.112) — 2026-12-24

Grouped metric Alert incidents now close only when every series that breached has data again and the Alert has been OK for the `recoveredAfter` duration. The provider records series in the Alert's status (`alertedSeries`, `seriesTrackedSince`, `seriesSpecDigest`).
Incidents remain open if the Alert meaning changes, the CRD is old, the list is full, an incident is unrecorded or older, a series is silent, or a series breaches again. Close messages include a summary of times and counts.
Ungrouped aggregated Alerts now write `status.value` for prompts, while group text remains plain.

[full note](notes/alert-provider.md)

---

### [krateo-platformops/audit v0.31.0](https://github.com/krateo-platformops/audit/releases/tag/v0.31.0) — 2026-12-24

The audit schema now accepts two new authentication event keys:
*   `authn.logout`: Indicates a person ending their own access.
*   `authn.username.lookup`: Indicates which platform names belong to an identity.

[full note](notes/audit.md)

---

### [krateo-platformops/sse-proxy 1.11.1](https://github.com/krateo-platformops/sse-proxy/releases/tag/1.11.1) — 2026-12-24

*   Sign-in checks now end notification streams only for causes listed in `SIGN_IN_CHECK_ENDING_CAUSES`. Other causes are logged as warnings.
*   Added `SIGN_IN_CHECK_CLEAR_HEADER` response header to determine token validity.
*   The first ending answer for a token is final for all streams holding it.

[full note](notes/sse-proxy.md)

---

### [krateo-platformops/installer 0.3.1015](https://github.com/krateo-platformops/installer/releases/tag/0.3.1015) — 2026-12-24

*   Fresh installations enabling `features.breakGlass` no longer fail. Previously, required values existed only in the schema and were not propagated to the Installer object unless explicitly defined in `values.yaml`.
*   `values.yaml` now includes defaults for break-glass features and the ClickHouse address used by showback.
*   The schema no longer enforces that `agentiko` knowledge files are off; the chart's default now applies.

[full note](notes/installer.md)

---

### [krateo-platformops/access-review 0.2.10](https://github.com/krateo-platformops/access-review/releases/tag/0.2.10) — 2026-12-24

*   Review decisions are now recorded individually during audit campaigns.
*   Updated `audit` dependency to `v0.30.0`.
*   Added tests for audit decision logic and campaign environment interactions.

[full note](notes/access-review.md)

---

### [krateo-platformops/core-provider 2.13.188](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.188) — 2026-12-24

*   Chart credentials (Role or RoleBinding) are no longer lost during observation. Previously, lookup errors caused the Observe phase to end early, preventing drift reporting on every pass.
*   Compositions are no longer uninstalled incorrectly when their parent is removed during an upgrade where the definition also moved.
*   Compositions remain present when the definition taking them over has not reconciled yet.

[full note](notes/core-provider.md)

---

### [krateo-platformops/observability 3.1.200](https://github.com/krateo-platformops/observability/releases/tag/3.1.200) — 2026-12-24

- Damage-reporting alerts now ignore declared maintenance windows.
- **krateo-audit-worm 0.2.3**: Database calls for sealer and verifier enforce time limits; verifier budget added; timeouts trigger new `verifier-out-of-time` alert instead of appearing as shorter chains.
- **krateo-observability 0.1.120**: Image-pull alerts persist during pull failures; seven default alerts carry `observability.krateo.io/ok-means-recovered`; ClickHouse portal returns clean errors for stopped queries; Snowplow refusal alert refined.

[full note](notes/observability.md)

---

### [krateo-platformops/installer 0.3.1014](https://github.com/krateo-platformops/installer/releases/tag/0.3.1014) — 2026-12-24

- Added `krateo-postgres-backup-check` v0.1.0 as an opt-in component (`features.postgresBackupCheck`). It reads each CloudNativePG database hourly and logs the age of the newest good backup without modifying the cluster. Enabling this feature requires `networkPolicy.apiServerCidrs` to be set.
- Updated `krateo-observability` to v0.1.119.

[full note](notes/installer.md)

---

### [krateo-platformops/sse-proxy 1.11.0](https://github.com/krateo-platformops/sse-proxy/releases/tag/1.11.0) — 2026-12-24

Notification streams can now end automatically when a user's sign-in session expires. This feature is opt-in and disabled by default.
To enable it, set the `SIGN_IN_CHECK_URL` environment variable. When active, the proxy checks this address with the user's token when a stream opens and at intervals while it remains open.
*   If the check returns a 401 indicating the token is invalid, the stream ends and the 401 is passed through byte-for-byte.

[full note](notes/sse-proxy.md)

---

### [krateo-platformops/installer 0.3.1013](https://github.com/krateo-platformops/installer/releases/tag/0.3.1013) — 2026-12-24

Updates `alert-provider` and `alert-provider-crds` to 0.2.111. Alerts targeting metrics that do not exist yet now wait up to five minutes instead of failing immediately and support a new `spec.opensIncident` field (unset defaults to off). `krateo-postgres-backup-check` is added to allowed component removals to permit rollback across future releases.

[full note](notes/installer.md)

---

### [krateo-platformops/audit v0.30.0](https://github.com/krateo-platformops/audit/releases/tag/v0.30.0) — 2026-12-24

This release adds support for the following audit record types and fields:
*   Nightly comparison records.
*   Access review decisions including a single subject.

[full note](notes/audit.md)

---

### [krateo-platformops/showback 0.16.0](https://github.com/krateo-platformops/showback/releases/tag/0.16.0) — 2026-12-24

*   Implemented cost allocation by one or several tags, including an untagged remainder. Tags are now recorded on the ledger.
*   Added `GET /v1/observed/sum` to retrieve the exact total of what a feed saw, enabling tracking of metrics such as `llm_unpriced_requests`.
*   Added `hack/way-back` Job to support downgrading from version 0.15.x to 0.13.3.

[full note](notes/showback.md)

---

### [krateo-platformops/installer 0.3.1012](https://github.com/krateo-platformops/installer/releases/tag/0.3.1012) — 2026-12-24

- The installer now refuses configurations where `features.coreAgents` is enabled but `features.agentGateway` is disabled. This validation applies to the Installer schema and Helm render logic. Existing Installer objects with this combination are not refused during unrelated updates.
- Example profiles and runbooks updated to ensure `agentGateway` is set alongside agents.
- Added validation scripts and workflow checks for agent gateway requirements.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1011](https://github.com/krateo-platformops/installer/releases/tag/0.3.1011) — 2026-12-24

- **Changed Defaults:** Pinned `kagent` to 0.1.34. The tool server now offers only reading tools by default, and Secret values are masked in tool results (keys shown only). Enabling agents triggers a one-time restart of the tool server, agent gateway proxy, and all agents.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1010](https://github.com/krateo-platformops/installer/releases/tag/0.3.1010) — 2026-12-24

- The `error_full` log field is no longer stored.
- Nine additional audit actions now retain their exact address by default.
- Node agents, audit collectors, tenant shippers, and child collectors will restart once per node during upgrade.

[full note](notes/installer.md)

---

### [krateo-platformops/alert-provider 0.2.111](https://github.com/krateo-platformops/alert-provider/releases/tag/0.2.111) — 2026-12-24

Alerts now wait for their associated Metrics before being refused. Previously, if a Helm chart created an Alert resource before its corresponding Metric resource, the provider would immediately refuse the Alert and log the refusal, even if the Metric synced seconds later.
In this release:
*   An Alert missing its Metric enters a `Pending` phase with `Ready False` and `Unavailable` status.

[full note](notes/alert-provider.md)

---

### [krateo-platformops/installer 0.3.1009](https://github.com/krateo-platformops/installer/releases/tag/0.3.1009) — 2026-12-24

- Updated `agentgateway-policies` and `agentgateway-controller` from version `0.8.30` to `0.8.33` and declared associated optional values in `values.schema.json`.
- Added `openbao` to `allowed-component-removals.yaml`.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1008](https://github.com/krateo-platformops/installer/releases/tag/0.3.1008) — 2026-12-24

*   Update `snowplow` and `snowplow-crd` from 1.12.97 to 1.12.98 to address a security fix.

[full note](notes/installer.md)

---

### [krateo-platformops/alert-provider 0.2.110](https://github.com/krateo-platformops/alert-provider/releases/tag/0.2.110) — 2026-12-24

*   **Incident Recovery:** The `config.recoveredAfter` setting now requires the Alert to carry the label `observability.krateo.io/ok-means-recovered: "true"` to close an incident. Recovery also requires a complete evidence piece beginning after the recovery time. Alerts without this label will no longer auto-close incidents based on this configuration.
*   **Aggregated Alert Incidents:** Alerts comparing aggregated values can now open incidents via the new `spec.opensIncident` field.
*   **Group-Based Incidents:** Incidents for aggregated alerts are opened one per group, containing the rule, group, and value as evidence.

[full note](notes/alert-provider.md)

---

### [krateo-platformops/observability 3.1.199](https://github.com/krateo-platformops/observability/releases/tag/3.1.199) — 2026-12-24

- The default TTL for newly created `krateo_audit` tables is now 17568h (732 days). Existing tables retain their current TTL.
- **otel-collector-daemonset (0.1.62)**: Node agent configuration size reduced from 859KB to 365KB with identical output. Collectors using this chart will restart once during upgrade.
- **otel-collector-export (0.1.7)**: `scope.include` entries can now name the kinds they apply to. `separateUnverifiedFilter` now counts markers refused by the marker.

[full note](notes/observability.md)

---

### [krateo-platformops/installer 0.3.1007](https://github.com/krateo-platformops/installer/releases/tag/0.3.1007) — 2026-12-24

*   Updated `frontend`, `frontend-crds`, and `builder-gate` components to version 1.8.239.
*   Added `agentikoNotice` configuration option to display optional text (English and Italian, 1-240 characters) above the assistant's chat input.
*   Fixed an issue where the chat interface did not show the trial credit's state. The default configuration now sets the trial credit namespace to `krateo-dashboard`.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1006](https://github.com/krateo-platformops/installer/releases/tag/0.3.1006) — 2026-12-24

*   Updated `authn` and `authn-crds` components from `0.89.0` to `0.92.0`.
*   Added `pam.createRole` boolean value (default: `true`). Setting this to `false` prevents creation of a Role and RoleBinding in `pam.credentialsNamespace`, removing the requirement for that namespace to exist at install time.
*   The authn pod restarts once during upgrade.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1005](https://github.com/krateo-platformops/installer/releases/tag/0.3.1005) — 2026-12-24

*   Do not combine this upgrade with a collector rollout.
*   ClickHouse and HyperDX will restart once each on existing installations.
*   Updated `krateo-observability` from `0.1.114` to `0.1.118` and declared associated configuration keys.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1004](https://github.com/krateo-platformops/installer/releases/tag/0.3.1004) — 2026-12-24

- Updated `demo-pricing` component pin from 0.2.0 to 0.2.1.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1003](https://github.com/krateo-platformops/installer/releases/tag/0.3.1003) — 2026-12-24

- Bumps `krateo-keycloak-realm` from 0.25.0 to 0.30.0 and declares the keys it adds: `secondFactor`, `realm.editUsernameAllowed`, `realm.accountTheme`, `realm.bruteForce.preset`, `parentClient.baseUrl`, and `users[].generatedPassword`. Keys are closed with the chart's bounds; no defaults are set or removed. Updating requires no action.
- The component values coverage check now treats schema nodes with `properties` but no `additionalProperties` as closed. Previously, the check validated undeclared keys under these nodes as successful, though the compiled CRD dropped them. The check now closes these nodes before validation and reports an error with instructions if undeclared keys are found.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1002](https://github.com/krateo-platformops/installer/releases/tag/0.3.1002) — 2026-12-24

- Update selfservice line components from 0.2.170 to 0.2.171.

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.8.239](https://github.com/krateo-platformops/frontend/releases/tag/1.8.239) — 2026-12-24

Sign out now ends the session on every device. When configured, the process also ends the provider's session through the authentication service. The sign-out button disables while processing to prevent double-clicks. If the service is unavailable, a note appears on the subsequent sign-in page indicating the session ended on the current device.
*   **Tables:** Columns containing only a download control now fit the control width. On mobile, this prevents empty space from forcing content into wrapped text. Action columns no longer reserve width when all actions are hidden.
*   **Lists:** Statistic tiles in a grid now match the height of the tallest tile in their row.

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.1001](https://github.com/krateo-platformops/installer/releases/tag/0.3.1001) — 2026-12-24

- Updated Portal to 1.8.316 and Frontend, Frontend-CRD, Builder-Gate to 1.8.237.
- Declared new values keys: `settingsName` on `blueprint-onboarding-page` and `brandConfigMapName` on `frontend`.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.1000](https://github.com/krateo-platformops/installer/releases/tag/0.3.1000) — 2026-12-24

- The values schema no longer accepts 15 keys that were unread by pinned charts.
- The container claims key for 11 resources blocks has been removed; this configuration could not work previously.
- The shipped `values.schema.json` is approximately 11,000 bytes smaller.

[full note](notes/installer.md)

---

### [krateo-platformops/observability 3.1.198](https://github.com/krateo-platformops/observability/releases/tag/3.1.198) — 2026-12-24

- Added `krateo-postgres-backup-check` chart (0.1.0). A CronJob monitors CloudNativePG Cluster backup status for barman-cloud plugins or built-in stores. Disabled by default.
- Added two alerts for Postgres backup checks (`sre-postgres-backup-bad`, `sre-postgres-backup-check-silent`) behind `defaultAlerts.gates.postgresBackupCheck`.
- Added two alerts for session relay permissions (`sre-session-relay-permissions-unhealthy`, `sre-session-relay-permissions-corrupt`) behind `defaultAlerts.sessionRelay.enabled`.

[full note](notes/observability.md)

---

### [krateo-platformops/installer 0.3.999](https://github.com/krateo-platformops/installer/releases/tag/0.3.999) — 2026-12-24

*   `governance.remediation.targets[]` configuration now uses `group`, `kind`, and `resource` fields instead of `apiVersion`.
*   `krateo-tag-governance` component updated from 0.7.18 to 0.11.0.
*   New schema keys for `krateo-tag-governance` are declared; all are optional and disabled by default.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.998](https://github.com/krateo-platformops/installer/releases/tag/0.3.998) — 2026-12-24

*   Updated `krateo-capability-roles` from 0.7.18 to 0.11.0 and declared the new `customRoles.portalAdminsRead.release` key in the values schema.

[full note](notes/installer.md)

---

### [krateo-platformops/authn 0.92.0](https://github.com/krateo-platformops/authn/releases/tag/0.92.0) — 2026-12-24

*   OIDC sign-in and step-up tokens now carry `authentication_methods` claims describing the methods the verified ID token proved.
*   Ordinary OIDC sign-in tokens carry the provider's `auth_time`.
*   Delegated tokens do not carry these claims.

[full note](notes/authn.md)

---

### [krateo-platformops/installer 0.3.997](https://github.com/krateo-platformops/installer/releases/tag/0.3.997) — 2026-12-23

- `alert-provider` 0.2.107 and later requires `incident-provider` 0.22.0.
- Updated `alert-provider` and `alert-provider-crd` from 0.2.105 to 0.2.109; added optional `config.recoveredAfter` value without a default.

[full note](notes/installer.md)

---

### [krateo-platformops/snowplow 1.12.98](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.98) — 2026-12-23

*   Live-update streams now close automatically when the authentication token expires.
*   Tokens issued before a sign-in session ended are now refused with `401 SessionEnded`.
*   Pages for types not installed in the cluster now store a "not installed" answer instead of logging errors on every visit.

[full note](notes/snowplow.md)

---

### [krateo-platformops/installer 0.3.996](https://github.com/krateo-platformops/installer/releases/tag/0.3.996) — 2026-12-23

- **kagent bundled database:** The installer schema declares `componentValues.kagent.kagentapp.database.postgres.bundled.storageClassName`. This optional key has no default. Set it before the first installation: the class of an existing volume cannot be changed.
- Updated `clickhouse-operator` from 0.1.2 to 0.1.6.
- Configured `clickhouse-operator` manager arguments to disable version update checks (`--disable-version-update-checks`), preventing external requests to clickhouse.com.

[full note](notes/installer.md)

---

### [krateo-platformops/authn 0.91.0](https://github.com/krateo-platformops/authn/releases/tag/0.91.0) — 2026-12-23

- Added `pam.createRole` value (default `true`). When set to `false`, the chart omits the Role and RoleBinding in the break-glass namespace, allowing authn to install before that namespace exists.
- The identity backfill start line now includes counts for stripped credentials and entries without a username.
- Fixed a flaky cluster-check test where late DNS startup caused failures by waiting for the pod instead of a fixed duration.

[full note](notes/authn.md)

---

### [krateo-platformops/provider-runtime v1.35.0](https://github.com/krateo-platformops/provider-runtime/releases/tag/v1.35.0) — 2026-12-23

*   Fixed a defect where `UpdateCriticalAnnotations` could write onto a different object sharing the same name during credential-use re-reads. The reconciliation pass now terminates when another object matches the name.
*   API descriptions for `SecretKeySelector` and `ConfigMapKeySelector` now specify the name and namespace of the referenced Secret or ConfigMap to clarify configuration requirements.

[full note](notes/provider-runtime.md)

---

### [krateo-platformops/installer 0.3.995](https://github.com/krateo-platformops/installer/releases/tag/0.3.995) — 2026-12-23

- Bumped `cmp-usage-collector` from 0.11.4 to 0.11.5.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.994](https://github.com/krateo-platformops/installer/releases/tag/0.3.994) — 2026-12-23

*   Updated `access-review` and `access-review-crds` component pins from 0.2.8 to 0.2.9. The CRDs are identical.
*   Declared `otel.auditLogs`, `otel.tracing`, and `otel.endpoint` in the chart values. These fields are declared without defaults; the chart's own defaults apply when they are not set.
*   Consolidated 65 short CI workflows into six shared jobs in `checks.yaml`. Pull requests now start approximately 37 checks instead of 94. Failed steps mark the job as failed but other steps still run.

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.8.238](https://github.com/krateo-platformops/frontend/releases/tag/1.8.238) — 2026-12-23

- Redirect-based sign-in methods (OIDC, OAuth) now open in a small window, keeping the current page open instead of navigating away.
- The destination page (`?next=`) is preserved across provider sign-in flows and "start again" actions.
- Expired sign-in pages are identified correctly rather than displaying provider configuration errors.

[full note](notes/frontend.md)

---

### [krateo-platformops/observability 3.1.197](https://github.com/krateo-platformops/observability/releases/tag/3.1.197) — 2026-12-23

- The diagnostic log field `error_full` is removed at intake and dropped on export. Queries or alerts depending on this field will fail.
- **krateo-observability 0.1.118**: Adds `defaultAlerts.foreignWorkloads` to exclude hosted platform workloads (e.g., virtual cluster syncs) from workload alerts like `sre-pod-crashloop`.
- **Alert Updates**: `sre-volume-attach-failure` ignores missing Secret or ConfigMap volumes for foreign pods. `sre-gateway-config-skipped` now triggers on `udp_route/` warnings.

[full note](notes/observability.md)

---

### [krateo-platformops/nightly-review 0.2.12](https://github.com/krateo-platformops/nightly-review/releases/tag/0.2.12) — 2026-12-23

- `secrets.clickhouse.name` now defaults to `clickhouse-nightly-reader-credentials` instead of empty. The review job no longer relies on another chart's Secret by default. Missing Secrets cause graceful query failures rather than preventing job startup.
- The scheduled drift check passes again. Destinations were mapped for components pinned by the installer since mid-December, including `backup-copy`, `restore-check`, `break-glass`, `announcements`, `otel-collector-export`, `child-platform-profile`, `git-provider-token`, `blueprint-onboarding-page`, and `web-search-mcp-server`. `plugin-barman-cloud` and `demo-pricing` are recorded as deliberately unmapped. Destinations for `krateo-certificate-probe`, `krateo-store-backup`, and `krateo-page-monitor` were also added.
- Pushes to pull requests now cancel superseded workflow runs. Groups are defined per file to prevent unrelated workflows from cancelling each other.

[full note](notes/nightly-review.md)

---

### [krateo-platformops/portal 1.8.318](https://github.com/krateo-platformops/portal/releases/tag/1.8.318) — 2026-12-23

Manifest values marked as secret in the schema are now masked on the server. Values previously visible in the Manifest card appear as dots. This requires frontend 1.8.237.
Audit page visibility rules for privileged-access proxy requests have changed. Namespace members see limited information (who, what, when, result) for requests within their namespace. Administrators see full details. Records without a namespace are visible only to users who may list every namespace.
The Audit page now displays group changes, privileged-access proxy requests, and `grant.exchange` events. Group changes show intent and outcome. Performance improvements reduce data transfer for record lookups from 261 MB to 38 MB on large datasets.

[full note](notes/portal.md)

---

### [krateo-platformops/installer 0.3.993](https://github.com/krateo-platformops/installer/releases/tag/0.3.993) — 2026-12-23

- Updated `krateo-secret-stores` component from 0.9.0 to 0.11.0 and declared new optional keys: `stores[].providerAccess`, `secretReaders[]`, and `externalSecrets[]`.

[full note](notes/installer.md)

---

### [krateo-platformops/portal 1.8.317](https://github.com/krateo-platformops/portal/releases/tag/1.8.317) — 2026-12-23

*   Requires frontend version >= 1.8.237.
Two new pages, `/groups` and `/groups/{id}`, enable listing, reading, and changing identity provider groups based on the signed-in user's permissions.
*   **List:** View groups nested within groups.

[full note](notes/portal.md)

---

### [krateo-platformops/installer 0.3.992](https://github.com/krateo-platformops/installer/releases/tag/0.3.992) — 2026-12-23

*   Introduced `krateo-certificate-probe` v0.1.0 as an opt-in component via `features.certificateProbe`. The component is disabled by default.
*   When enabled, the probe verifies the certificate served by each public HTTPS address behind the Gateways every 6 hours.
*   Enabling `features.certificateProbe` requires `componentValues.krateo-certificate-probe.networkPolicy.apiServerCidrs`. Rendering fails if this value is empty.

[full note](notes/installer.md)

---

### [krateo-platformops/openbao 0.2.1](https://github.com/krateo-platformops/openbao/releases/tag/0.2.1) — 2026-12-23

*   **Consumer Network Policies:** `consumers[].podLabels` now requires at least one label. Network policies restrict access on port 8200 to matching pods only, rather than the entire namespace. Namespaces mixing labelled and unlabelled consumers are refused at render.
*   **OIDC Audience:** Audience claims now apply to consumer roles only. The chart's internal roles use the default token. Existing installations configuring OIDC audience must update their values to prevent reconciliation issues.
*   **ECDSA Support:** `transit.keys[].type` now accepts `ecdsa-p256` and `ecdsa-p384` for sign and verify consumers.

[full note](notes/openbao.md)

---

### [krateo-platformops/installer 0.3.991](https://github.com/krateo-platformops/installer/releases/tag/0.3.991) — 2026-12-23

Updates `core-provider` and `core-provider-crds` to version `2.13.187` ([release notes](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.187)).
Configures rollback compatibility for future releases. Four component names have been added to the allowed removals list, ensuring that downgrading from subsequent releases back to `0.3.991` will not be blocked by the appended-entry guard. Documentation and tests regarding upgrade and rollback procedures have been updated.

[full note](notes/installer.md)

---

### [krateo-platformops/authn 0.90.0](https://github.com/krateo-platformops/authn/releases/tag/0.90.0) — 2026-12-23

*   **Issuance timeout handling:** Previously, issuance waited up to 5 minutes for the cluster signer, while listeners closed responses after 20–50 seconds. If the signer was slow, credentials were stored but callers received a connection end without a status.
*   Each request now carries its listener's limit, and the wait ends 10 seconds before it.
*   On timeout, the caller gets a `500 IssuanceFailed` response, the CSR is deleted, and nothing is stored.

[full note](notes/authn.md)

---

### [krateo-platformops/installer 0.3.990](https://github.com/krateo-platformops/installer/releases/tag/0.3.990) — 2026-12-23

*   **otel-collector-gateway**: Default `networkPolicy.peers` for vcluster peers now require the label `vcluster.loft.sh/namespace=krateo-system`. Child platform collectors must run in the child's namespace.
*   **otel-collector-daemonset**: Visitor public addresses are stored as networks. Ordinary audit records lose the client address unless specific resources are named in installer values.
*   Bumped collector charts (daemonset 0.1.60, gateway 0.1.6, tailsampling 0.1.27, deployment 0.3.34), declared new `componentValues`, and added CI checks for ConfigMap size limits.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.989](https://github.com/krateo-platformops/installer/releases/tag/0.3.989) — 2026-12-23

- Updates `krateo-audit-worm` to 0.2.1, exposing new component values (`checkpoint`, `status`, `timeZone`, `verify.silentAfterSeconds`) without requiring restarts.

[full note](notes/installer.md)

---

### [krateo-platformops/oasgen-provider 1.21.0](https://github.com/krateo-platformops/oasgen-provider/releases/tag/1.21.0) — 2026-12-23

*   Upgrading restarts all generated controllers. `rdc.image.tag` now derives from the chart's `appVersion` instead of a hand-maintained pin.
*   Downgrading the CRD chart silently prunes the new `omitUnchanged` field from `RestDefinition` resources. Re-upgrading does not restore it.
*   Audit records now include named actor, verb, resource, and cause fields. The audit writer is declared, preventing `error.type` from being silently deleted.

[full note](notes/oasgen-provider.md)

---

### [krateo-platformops/installer 0.3.988](https://github.com/krateo-platformops/installer/releases/tag/0.3.988) — 2026-12-23

*   LDAP sign-ins no longer produce a picture address at an outside service.
*   `componentValues` schema is now closed for `people.namespace` and `people.includeGroups`; previously undocumented values may be rejected.
*   Updated `authn` and `authn-crds` components from 0.83.0 to 0.89.0.

[full note](notes/installer.md)

---

### [krateo-platformops/showback 0.15.2](https://github.com/krateo-platformops/showback/releases/tag/0.15.2) — 2026-12-23

*   Tenant namespaces labeled `identity.krateo.io/access=none` no longer receive Roles or RoleBindings from tenant page policies. Existing permissions generated by these policies are removed.
*   **Portal:** Failed data reads now display an error heading instead of empty tables. All page text now includes translation keys to support internationalization.
*   **Data Accuracy:** Usage derivation logic corrected to prevent duplicate rows when revisions are re-sent with different classes. Hourly roll-ups no longer group by units missing from the key, and usage counts per hour are corrected to prevent undercounting during level or version changes.

[full note](notes/showback.md)

---

### [krateo-platformops/observability 3.1.196](https://github.com/krateo-platformops/observability/releases/tag/3.1.196) — 2026-12-23

*   HyperDX usage statistics and ClickHouse crash reports are now off by default.
*   The sealing login may change the settings of the seal table.
*   Volume and gateway alerts no longer trigger for normal customer orders.

[full note](notes/observability.md)

---

### [krateo-platformops/installer 0.3.987](https://github.com/krateo-platformops/installer/releases/tag/0.3.987) — 2026-12-23

- Updates Keycloak and keycloak-operator from 0.14.0 to 0.16.0 (skipping 0.15.0). Sign-in is unavailable during pod restart. Adds optional `componentValues.keycloak.db.cloudnativepg.walStorage` configuration; once set, it cannot be removed.

[full note](notes/installer.md)

---

### [krateo-platformops/authn 0.89.0](https://github.com/krateo-platformops/authn/releases/tag/0.89.0) — 2026-12-23

*   Delegated tokens now correctly align their expiration with the source token. Previously, the remaining validity period was recalculated incorrectly after waiting for the credential's certificate.
*   Stripped credentials now retain username information. Users were previously refused access to their own session secrets when `exactUsernames` was enabled, as the stripping process removed the username before the certificate was processed.
*   Updated `docs/behavior.md` and `docs/log.md` regarding credential stripping and delegation behavior.

[full note](notes/authn.md)

---

### [krateo-platformops/frontend 1.8.237](https://github.com/krateo-platformops/frontend/releases/tag/1.8.237) — 2026-12-23

Tabs now prevent personal data leakage when switching users. If a different user signs in on another tab, this tab clears conversations, form drafts, and cached data before reloading. Tabs holding an expired session no longer retain data for the next user who signs in. Sign-in flows now land on the intended address after switching users.
Clearing a secret field after typing no longer overwrites the stored secret with an empty value. Step-up verification timeouts now display a notice instead of failing silently. Confirmation messages resolve row values at click time, ensuring correct context. Refused writes can now display help details behind the Details section. Write confirmations no longer show an empty payload box for DELETE requests.
Segmented controls scroll horizontally within their container on narrow screens. Stacked table values break correctly to avoid overlapping pinned columns. Timeline dots align after the longest title. Card cues are now clickable. Widget errors display plain words with technical text under Details. File input previews maintain consistent height side by side.

[full note](notes/frontend.md)

---

### [krateo-platformops/access-review 0.2.9](https://github.com/krateo-platformops/access-review/releases/tag/0.2.9) — 2026-12-23

- Audit records are now enabled by default via typed Helm values (`otel.auditLogs`, `otel.endpoint`, `otel.tracing`).
- Reviews close immediately after their deadline passes instead of waiting for the next poll interval.
- Approval dialog titles now match the action button ("Approve" instead of "Keep").

[full note](notes/access-review.md)

---

### [krateo-platformops/cmp-usage-collector 0.11.5](https://github.com/krateo-platformops/cmp-usage-collector/releases/tag/0.11.5) — 2026-12-23

- **Ledger:** Corrected an issue where changed rows incorrectly reused the start timestamp of an open revision.
- Bumped `krateo-platformops/.github` workflows and actions (`security.yml`, `lint-docs.yaml`, `chart-push`) from 3.10.2 to 3.10.8.
- Updated release notes generation workflow to use OVHcloud AI Endpoints.

[full note](notes/cmp-usage-collector.md)

---

### [krateo-platformops/portal 1.8.316](https://github.com/krateo-platformops/portal/releases/tag/1.8.316) — 2026-12-23

*   A **Reject** button now appears beside **Approve** when platform settings enable `decide.reject`. Administrators must provide a reason (10–500 characters). Rejection details are recorded and visible to the owner.
*   Approved blueprints can now receive a **new version**. The page compares the new version against the approved one, displays the workflow steps, and allows cancellation. Widgets declare extra state reads to prevent cache sharing between users.
*   **Write operations** (Pause, Resume, Sync, Delete, Edit) no longer shift a composition to an unintended version. Writes now target the composition's label version, definition version, or highest numeric version available.

[full note](notes/portal.md)

---

### [krateo-platformops/core-provider 2.13.187](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.187) — 2026-12-23

*   **Composition version holding:** Under `upgradePolicy: Paused` or `Manual` (without approval), non-definition versions previously treated themselves as retiring. This held back value changes while `Ready` remained `True`, and no other controller took over. Controllers now read the definition's policy and retire only when compositions actually move.
*   **Concurrent composition moves:** If an approval arrives while a held pass is writing, the old pass now stops instead of reverting the chart after the new version's controller upgrades the release.
*   **Stuck operation recovery:** Recovery logic now correctly handles drift repair and status write failures that were previously uncovered.

[full note](notes/core-provider.md)

---

### [krateo-platformops/identity-lifecycle 0.22.0](https://github.com/krateo-platformops/identity-lifecycle/releases/tag/0.22.0) — 2026-12-23

The controller now distinguishes between the identity provider's username and the platform username assigned by authn. Grants are removed only if the platform username belongs to the specific account (issuer and ID) recorded in `status.accountID`. This prevents grants from being deleted if a username is reused by a different account.
`status.deprovisionedAt` is now cleared when a user returns to Active status.
Cleanup results are no longer lost due to resource conflicts. The controller now updates only `status.crm.retention*` fields without a resource-version precondition. Interrupted cleanups no longer write duplicate retention intents under the same request ID. A new status field `status.crm.retentionIntentAt` tracks when the intent was accepted. The `retentionResult` status now includes a `removedearlier` state for contacts gone before cleanup.

[full note](notes/identity-lifecycle.md)

---

### [krateo-platformops/portal 1.8.315](https://github.com/krateo-platformops/portal/releases/tag/1.8.315) — 2026-12-23

*   Kyverno ClusterRoles for the `admins-read` policy are renamed. Platforms with `cdcRBACPolicy: Deny` exceptions listing the old names (`*-admins-read-kyverno`) must update to the new names (`*-kyverno-background-role-writer`, `*-kyverno-apiservice-reader`).
*   Service Desk request forms no longer accept `?subject=` or `?body=` URL parameters to prefill text.
*   **Service Desk:** Zendesk references no longer include the user name (`zr-<unix seconds>`). User identity remains in platform labels. "Need attention" counts now include requests marked "Not filed" due to missing Zendesk configuration.

[full note](notes/portal.md)

---

### [krateo-platformops/alert-provider 0.2.109](https://github.com/krateo-platformops/alert-provider/releases/tag/0.2.109) — 2026-12-23

*   Alerts deleted during warm-up now terminate immediately. Previously, the deletion finalizer remained until the warm-up period expired.
*   Alert recovery history is now persisted and read back on restart (up to 32 closes). Previously, only the first close was recorded after a restart, causing verified closes to be lost.
*   Alerts that recover simultaneously now close in the next pass instead of waiting up to ten minutes.

[full note](notes/alert-provider.md)

---

### [krateo-platformops/authn 0.88.0](https://github.com/krateo-platformops/authn/releases/tag/0.88.0) — 2026-12-23

Fixed a defect where blocking a user session did not immediately invalidate existing credentials. Previously, tokens issued shortly before a block event could remain valid, allowing blocked users to continue accessing services. This release ensures that when a block is applied, all prior sessions end and no tokens issued at the boundary bypass the restriction.
Added `Record` mode to `OIDCConfig spec.secondFactor.stepUp`. This configuration allows the system to record which second factor methods a provider sends without enforcing them immediately. This enables administrators to observe available methods before switching enforcement to `Require`, which remains the default behavior.

[full note](notes/authn.md)

---

### [krateo-platformops/frontend 1.8.236](https://github.com/krateo-platformops/frontend/releases/tag/1.8.236) — 2026-12-23

- **Form Nullable Objects:** Objects defined as `type: ["object", "null"]` now edit correctly. Previously, existing objects displayed `[object Object]` and could not be edited.
- **List Card Cues:** Clicks on card footer cues (e.g., "Open incident →") now navigate correctly. Previously, only the title was clickable.
- **Table Layout:** Stacked lines now wrap within the visible width on mobile. Folded action columns keep the main action visible instead of moving it to the menu.

[full note](notes/frontend.md)

---

### [krateo-platformops/observability 3.1.195](https://github.com/krateo-platformops/observability/releases/tag/3.1.195) — 2026-12-23

*   `krateo-store-backup 0.1.4` requires Kubernetes 1.27 or later.
*   Install `otel-collector-daemonset 0.1.60` before or with `krateo-observability 0.1.115`; volume alerts will not fire without the new agents.
*   Existing audit seal tables require `ALTER MODIFY SETTING` to avoid `seal_unguarded` warnings and ensure chain integrity.

[full note](notes/observability.md)

---

### [krateo-platformops/authn 0.87.0](https://github.com/krateo-platformops/authn/releases/tag/0.87.0) — 2026-12-23

*   Added internal listener endpoints `POST /sessions/end` and `POST /sessions/unblock`. Access requires the service's ServiceAccount mapping to set `spec.sessionEnd.allowed` (default `no`).
*   Ending a session immediately invalidates stored credentials; previously issued tokens are rejected at authn's endpoints.
*   Blocking a person prevents sign-in until the block is lifted.

[full note](notes/authn.md)

---

### [krateo-platformops/installer 0.3.986](https://github.com/krateo-platformops/installer/releases/tag/0.3.986) — 2026-12-23

- Requires portal 1.8.314 or later.
- If `otel.enabled` is true, `otel.auditLogs` is now enabled by default. Ensure your OTLP endpoint accepts logs.
- Namespaces are no longer created or labelled if a chart only looks them up.

[full note](notes/installer.md)

---

### [krateo-platformops/authn 0.86.0](https://github.com/krateo-platformops/authn/releases/tag/0.86.0) — 2026-12-23

*   **LDAP Avatar URLs:** LDAP sign-ins previously constructed an avatar URL using the user's name. This behavior has been removed. The `user.avatarURL` field is now empty for LDAP users, and the portal renders initials instead.

[full note](notes/authn.md)

---

### [krateo-platformops/core-provider 2.13.186](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.186) — 2026-12-23

Charts that only look up a Namespace no longer cause the controller to create or label it. Only observations that may create the object (verbs empty, containing "*", or "create") add a Namespace to the set the controller creates and marks for Helm. Read-only named observations yield their read rule only.
Errors on Secrets and ConfigMaps no longer include details of the object. A transport on the rest.Config replaces the body of every answer >= 400 on core/v1 secrets and configmaps with a fresh Status. This keeps code, reason, details kind/name/uid, retry delay, and the type and top-level field of each cause, and nothing else. This change is installed in composition-dynamic-controller, core-provider (hub and remote-cluster clients), and chart-inspector.
Admission webhook denial messages now keep the name of the denying webhook, though the webhook's own text stays out. Retry delays too large for the field are left out.

[full note](notes/core-provider.md)

---

### [krateo-platformops/core-provider 2.13.185](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.185) — 2026-12-23

- Audit logs are now exported by default when telemetry is enabled (`otel.auditLogs` defaults to `true`).
- Added `KindFromOneChart` condition to detect when two definitions share a Kind from different charts.
- Condition display now includes specific reasons (info, warning, error) for non-Ready states.

[full note](notes/core-provider.md)

---

### [krateo-platformops/installer 0.3.985](https://github.com/krateo-platformops/installer/releases/tag/0.3.985) — 2026-12-23

- **LLM Provider:** `llm.provider: auto` no longer defaults to Gemini. Set `componentValues.agentgateway-policies.llm.provider: gemini` or `llm.enabled: false`.
- **Voice:** `exposure.voice` requires `componentValues.agentgateway-policies.tts.host`.
- **Cloud Backends:** Google or AWS backends require explicit credentials or `ambient: true`.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.984](https://github.com/krateo-platformops/installer/releases/tag/0.3.984) — 2026-12-23

- `snowplow-crd` now validates `RESTAction` stages: `access` and `verb` cannot both be set in `spec.api[]`. Resources violating this will be refused on write. Review existing resources before upgrading.
- `componentValues.incidents-page.serviceDeskNamespace` is removed from the schema. This key was unused by published charts.
- Snowplow components updated to 1.12.97 to address a security vulnerability.

[full note](notes/installer.md)

---

### [krateo-platformops/alert-provider 0.2.107](https://github.com/krateo-platformops/alert-provider/releases/tag/0.2.107) — 2026-12-23

*   Requires `incident-provider` 0.22.0 or later.
*   Critical incidents are never automatically closed by the program, even if severity cannot be read.
*   Leftovers from earlier refused closes no longer block subsequent closes indefinitely.

[full note](notes/alert-provider.md)

---

### [krateo-platformops/snowplow 1.12.97](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.97) — 2026-12-23

- Invalid RESTActions now return 500 errors instead of 200 OK.
- CRD validation refuses HTTP verbs on `access` stages. Existing definitions must remove them to edit `spec.api`.
- Nested widgets requesting user identity no longer share cached cells between different users.

[full note](notes/snowplow.md)

---

### [krateo-platformops/identity-lifecycle 0.21.0](https://github.com/krateo-platformops/identity-lifecycle/releases/tag/0.21.0) — 2026-12-23

- Requires `keycloak-config-kog` 0.29.0 or later. `GroupMembership` now validates `spec.expectedUserId`; older providers will error.
- Keycloak 26.8.2+ requires the `kc-admin-api` client scope.
- UserLifecycle `Ready` condition now reports `GrantsChecked` status. To report "fully de-provisioned" accurately, list all namespaces in spec or label every RoleBinding.

[full note](notes/identity-lifecycle.md)

---

### [krateo-platformops/installer 0.3.982](https://github.com/krateo-platformops/installer/releases/tag/0.3.982) — 2026-12-23

- The `global.storageClassName` key has been removed. The chart now fails to render if this key is present because the subchart no longer reads it. Remove this key from your Installer CR.
- Added schema declarations for `clickstack.clickhouse.keeper.spec.dataVolumeClaimSpec` and `clickstack.mongodb.spec.statefulSet.spec.volumeClaimTemplates`. These keys allow setting the storage class and size for Keeper and MongoDB volumes. Storage class changes via these keys apply only to new installations.
- The `componentValues.krateo-observability` schema is now closed; unknown keys are pruned from the Installer CR.

[full note](notes/installer.md)

---

### [krateo-platformops/portal 1.8.314](https://github.com/krateo-platformops/portal/releases/tag/1.8.314) — 2026-12-23

*   Multiple charts now require `frontend` and `frontend-crds` 1.8.235.
*   `blueprint-onboarding-page` requires `snowplow` and `snowplow-crd` 1.12.92.
*   `clusters-page` requires `core-provider` 2.13.183.

[full note](notes/portal.md)

---

### [krateo-platformops/installer 0.3.981](https://github.com/krateo-platformops/installer/releases/tag/0.3.981) — 2026-12-22

- Updated `values.schema.json` to declare keys required by the upcoming `restore-check` component. `componentValues.restore-check` now includes definitions for `sets.audit.sealChain`, `sets.billing.sealChain`, `scratchStore`, and `networkPolicy`. This prepares the schema ahead of the chart implementation without altering defaults or existing values.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.980](https://github.com/krateo-platformops/installer/releases/tag/0.3.980) — 2026-12-22

*   New keys `closedReason.writers` and `checks.networkPolicy.apiServerEgress` (value `cilium`) are declared without defaults. Set `closedReason.writers` in the same update that brings the controller. The controller restarts once.
*   Updated `incident-provider` and `incident-provider-crd` from 0.21.0 to 0.22.0.
*   Removed stale entry from `schema-removals.yaml`.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.979](https://github.com/krateo-platformops/installer/releases/tag/0.3.979) — 2026-12-22

- Updated `frontend`, `frontend-crd`, and `builder-gate` charts to version 1.8.235.
- Corrected the description for `componentValues.krateo-sse-proxy.rbacScoping` in the values schema to accurately reflect that it is enabled by default.

[full note](notes/installer.md)

---

### [krateo-platformops/authn 0.85.0](https://github.com/krateo-platformops/authn/releases/tag/0.85.0) — 2026-12-22

This release introduces an optional `Person` custom resource definition (CRD) to track user state. One `Person` object is maintained per username with states: Reserved, Active, or Blocked.
The feature is disabled by default. When enabled via chart values:
*   Authn writes `Person` objects at sign-in, step-up, and reserve.

[full note](notes/authn.md)

---

### [krateo-platformops/observability 3.1.194](https://github.com/krateo-platformops/observability/releases/tag/3.1.194) — 2026-12-22

- **krateo-audit-worm**: Requires `krateo-observability` 0.1.108 or later. Containers now run with the default seccomp profile and group 65534. `export.alerting.failedWindow` defaults to 2d; values under one day are refused.
- **otel-collector-daemonset**: Public visitor addresses are stored as networks (/24 IPv4, /48 IPv6) by default. Audit records omit client addresses for most events. Set `config.addressMinimisation.enabled` to false to keep full addresses. If using PROXY protocol, install this version on all platforms and tenants first.
- **krateo-audit-worm** 0.2.0: Optional signed head (`checkpoint.enabled`) and signed export (`export.signing`) verify audit trail integrity. Alerts evaluate every 15 minutes and function when the release name differs from the chart name. New value `verify.silentAfterSeconds` (default 5400).

[full note](notes/observability.md)

---

### [krateo-platformops/installer 0.3.978](https://github.com/krateo-platformops/installer/releases/tag/0.3.978) — 2026-12-22

- Child control plane resource requests changed to 750m CPU and 3Gi memory (previously 2 CPU and 256Mi).
- `git-provider-token` permissions are now empty by default and must be named where no tenant store is used.
- Selfservice line components updated from 0.2.169 to 0.2.170.

[full note](notes/installer.md)

---

### [krateo-platformops/audit v0.28.0](https://github.com/krateo-platformops/audit/releases/tag/v0.28.0) — 2026-12-22

*   **Error Classification:** Events with outcome `failure` or `unknown` now support an optional `error.type` field. This field uses a closed list of classes rather than free text.
*   **Available Classes:** `delegated_refused`, `delegated_failed`, `vendor_refused`, `vendor_failed`, `rate_limited`, `transport`, `no_answer`, `validation`, and `_OTHER`. "Vendor" refers to external systems.
*   **PAM Writer Semantics:** For the PAM writer, `transport` and `no_answer` apply only to request records with outcome `failure`.

[full note](notes/audit.md)

---

### [krateo-platformops/authn 0.84.0](https://github.com/krateo-platformops/authn/releases/tag/0.84.0) — 2026-12-22

*   The generated CRD now strictly requires `networkPolicy` and `managedExternally` keys within the edge rule's managed branch. Previously, configurations omitting these blocks were accepted.
*   Failed OTLP exports (audit, metrics, traces) are now recorded as JSON lines in authn's own log, including signal, endpoint, and error class.
*   Export failures no longer block sign-ins.

[full note](notes/authn.md)

---

### [krateo-platformops/sse-proxy 1.10.0](https://github.com/krateo-platformops/sse-proxy/releases/tag/1.10.0) — 2026-12-22

*   **RBAC Scoping Refinement:** When RBAC scoping is enabled, tenants now see audit records and events only from their namespace's creation time onwards (with a 5-second tolerance for clock differences) on `/audit`, `/events`, and the `/notifications` stream. Namespaces with unreadable creation times are excluded from results. Callers allowed everywhere and usage of the `X-Krateo-Event-Scope` header remain unchanged.
*   **New Configuration `NAMESPACE_SINCE`:** Adds a setting to define a custom start time for audit records and events for specific namespaces. This is useful in scenarios such as cluster restores.
    *   Default: Empty (disabled).

[full note](notes/sse-proxy.md)

---

### [krateo-platformops/showback 0.15.1](https://github.com/krateo-platformops/showback/releases/tag/0.15.1) — 2026-12-22

*   **Portal stability:** The Costs page and admin Showback page no longer freeze the browser tab. Previously, multiple URL-bound Selects with presets on a single page caused parameter conflicts and continuous remounting. Pages now enforce one preset per page, retaining only the month's preset.
*   **Restore process:** Open ledger rows now correctly end at the feed's last observation after a restore. Documentation (`docs/restore.md`) and SQL scripts have been updated to support this logic.

[full note](notes/showback.md)

---

### [krateo-platformops/frontend 1.8.235](https://github.com/krateo-platformops/frontend/releases/tag/1.8.235) — 2026-12-22

- **Form — false "unsaved changes" prompt after a successful write.** After an accepted write the form marked itself dirty the moment the page re-seeded its fields, so navigating away immediately after creating a blueprint install asked "Leave without creating?" The form now treats the period after a write as clean until a field is touched again.
- **Form — Unicode property escapes in pattern validation.** A schema `pattern` using `\p{L}` (letters by Unicode property) was compiled without the `u` flag and rejected every real value. It is now compiled with the flag first; patterns that are not valid in Unicode mode fall back to the plain compile, as before.
- **Select — infinite re-render loop with two defaulted URL-bound Selects.** Two Selects sharing a container unmounted each other without end (12,000+ calls in a few seconds on the costs page). A URL-bound Select's default now stays, marked retained, when the widget unmounts; it is withdrawn only when another widget claims the key, the container answers without it, or the page changes.

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.977](https://github.com/krateo-platformops/installer/releases/tag/0.3.977) — 2026-12-22

- `keycloak.networkPolicy` is now published in the schema without a default. No network policy resources are rendered unless this value is explicitly set.
- Updated `keycloak` and `keycloak-operator` pins from 0.12.0 to 0.14.0.
- Sign-in and second-factor authentication pages have been updated.

[full note](notes/installer.md)

---

### [krateo-platformops/observability 3.1.193](https://github.com/krateo-platformops/observability/releases/tag/3.1.193) — 2026-12-22

*   **krateo-llm-usage-writer:** The CronJob `suspend` field is now `false`. If you manually suspended this job for a restore, it will run again after this upgrade. Pause the composition instead to keep it suspended.
*   **krateo-store-backup alerts:** After upgrading, the "no recent successful backup" alert remains red until the first successful run with the new version completes. You can trigger a run from the CronJob to clear it immediately.
*   **krateo-store-backup 0.1.0 withdrawn:** This version is retracted because backups contained a database password. Use 0.1.1 or later.

[full note](notes/observability.md)

---

### [krateo-platformops/installer 0.3.976](https://github.com/krateo-platformops/installer/releases/tag/0.3.976) — 2026-12-22

Updates the `krateo-keycloak-realm` chart to version 0.25.0: realm sign-in flow records levels (off by default), enabling `realmFlow: true` requires `keycloak-config-kog` 0.28.0+ on the cluster (otherwise renders as 0.24.0), and existing config keys remain unchanged.

[full note](notes/installer.md)

---

### [krateo-platformops/authn 0.83.0](https://github.com/krateo-platformops/authn/releases/tag/0.83.0) — 2026-12-22

*   **OIDC Group Filtering:** Added `spec.onlyAllowedGroups` to `OIDCConfig`. When enabled, the identity issued contains only groups listed in `spec.allowedGroups` that match the user's final groups. Filtering occurs before system groups, reserved groups, `requireFullPath`, or second-factor checks.
*   **Validation:** The CRD schema rejects configurations where `onlyAllowedGroups` is `true` without `allowedGroups` entries. Runtime validation returns `OIDCConfigInvalid` for objects bypassing schema checks.
*   **Logging:** Logs record the count of excluded groups without revealing specific names.

[full note](notes/authn.md)

---

### [krateo-platformops/installer 0.3.975](https://github.com/krateo-platformops/installer/releases/tag/0.3.975) — 2026-12-22

- Updates `keycloak-config-kog` to 0.28.0, introducing the `KeycloakRealmFlowBinding` kind and new optional fields for client flows, identity providers, and realms.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.974](https://github.com/krateo-platformops/installer/releases/tag/0.3.974) — 2026-12-22

The schema structure for the `global` node across 72 components has been simplified. These nodes now use a single map of strings instead of eleven closed keys. Every key remains settable with the same type, and existing values do not require changes.
Validation logic for misspelt keys under `global` and `gracefullyPaused` values other than `true` or `false` has moved. Errors are now refused by the component's chart during rendering rather than by the installer.
Redundant schema titles and `minLength` constraints where patterns already refuse empty strings have been removed. The shipped schema size is reduced from 475,850 to approximately 442,800 bytes.

[full note](notes/installer.md)

---

### [krateo-platformops/alert-provider 0.2.106](https://github.com/krateo-platformops/alert-provider/releases/tag/0.2.106) — 2026-12-22

*   Upgrade the `alert-provider-crds` chart together with this release.
*   To enable automatic incident closing, `incident-provider` must accept `alert-provider` as a writer of the reason (`closedReason.writers`). Configure both in the same step.
*   **Automatic Incident Closing:** Incidents without an analysis can close automatically after their alert recovers. This is off by default (`config.recoveredAfter: "0"`).

[full note](notes/alert-provider.md)

---

### [krateo-platformops/authn 0.82.0](https://github.com/krateo-platformops/authn/releases/tag/0.82.0) — 2026-12-22

*   **Second Factor Authentication:** OIDC configurations can now require a second factor (OTP, security key, or external) for specific groups via `secondFactor.requiredGroups` and `spec.secondFactor`. Sign-ins without the required assurance return 403 `SecondFactorRequired`.
*   **Username Reservation:** New `POST /usernames/reserve` and `POST /usernames/release` endpoints allow reserving a username for an identity before its first sign-in. Requires `spec.usernameReserve.allowed` on the ServiceAccount mapping.
*   **Delegated Credentials:** Delegated credentials now carry the `krateo:principal:delegated` group, enabling admission policies to select them explicitly. Secret names for delegated credentials now hash the groups; existing credentials retain their names until the next exchange.

[full note](notes/authn.md)

---

### [krateo-platformops/installer 0.3.973](https://github.com/krateo-platformops/installer/releases/tag/0.3.973) — 2026-12-22

*   Pin `core-provider` and `core-provider-crds` to `2.13.184`.
*   Declare the `core-provider.otel` root block as published, closed, and without defaults.
*   Update the retraction check script to read a publisher's chart list from `published-charts.yaml`.

[full note](notes/installer.md)

---

### [krateo-platformops/oasgen-provider 1.20.0](https://github.com/krateo-platformops/oasgen-provider/releases/tag/1.20.0) — 2026-12-22

- Helm install now fails if an `endpointAllowlist` entry contains userinfo (`@`). In 1.19.0, this configuration was accepted but caused the controller to refuse all requests. Existing values files with this pattern must be corrected before upgrading.
- Added `conflictNotCreatedBody`, a JQ predicate that identifies 409 responses where the error message is JSON-encoded. This prevents resources from stranding in `CreateOutcomeUnknown` when providers like OpenStack Ironic return transient lock errors inside the response body.
- Generated controller pods now include the full set of `app.kubernetes.io` labels plus `ogen.krateo.io/api-group`. Previously, pods carried only the name label, making them indistinguishable for selection or reporting. Existing controllers will roll out once to apply the new labels.

[full note](notes/oasgen-provider.md)

---

### [krateo-platformops/audit v0.27.0](https://github.com/krateo-platformops/audit/releases/tag/v0.27.0) — 2026-12-22

- The actions `authn.username.reserve` and `authn.username.release` now require the key `krateo.audit.reserved_for.claim`. In v0.26.0 these were accepted as unknown actions without this key.
- **Identity Provider Writer:** A new writer `identity_provider` records events such as signin, signout, credential changes, and admin actions. Records require a valid event time provided by the provider; `EmitChecked` returns `ErrTimeRequired` or `ErrTimeInFuture` if invalid.
- **Reserved Usernames:** The `authn` writer now supports `authn.username.reserve` and `authn.username.release` with the key `krateo.audit.reserved_for.claim`. New failure reasons `username_reserve_not_allowed` and `name_in_use` are available.

[full note](notes/audit.md)

---

### [krateo-platformops/core-provider 2.13.184](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.184) — 2026-12-22

*   Leaked controller reclaim now reads the CRD live from the apiserver. Previously, reclaim could fail to run after a served-version prune if the manager's cached CRD still listed the pruned version. Observe now drives the reclaim to completion without requiring an edit to the definition.
*   `crdcheck` reports schema defaults that are dropped or replaced and lists values.yaml values refused by the schema. Text output lists refused paths once.
*   `ParentDefaulted` is dropped at `GeneratedFromChart` for objects where the values.yaml rule removed the default `{}`.

[full note](notes/core-provider.md)

---

### [krateo-platformops/installer 0.3.972](https://github.com/krateo-platformops/installer/releases/tag/0.3.972) — 2026-12-22

- `trial-reaper` now requires `trial.defaultPlan` and `trial.durationHours` configuration keys; no defaults are provided.
- Pins selfservice components to version 0.2.169.
- `break-glass` creates a read-only ClusterRole for the view scope.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.971](https://github.com/krateo-platformops/installer/releases/tag/0.3.971) — 2026-12-22

- **Default controller pooling changed:** 27 pinned components now run in shared `crds` and `platform` CDC pools instead of dedicated controllers. This alters the default memory profile and scheduling behavior.
- Reduced default controller memory requests by approximately 2.4 GiB.
- Added `spec.controller.pool` override for pinned components. Values files can now move pinned components into shared pools to accommodate smaller clusters without pausing the installer.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.970](https://github.com/krateo-platformops/installer/releases/tag/0.3.970) — 2026-12-22

- Updates `access-review` and `access-review-crd` to 0.2.8, adding review report pages, result downloads with checksums, blocking status reasons, and a 256-character limit on review comments.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.969](https://github.com/krateo-platformops/installer/releases/tag/0.3.969) — 2026-12-22

*   Charts now preset `alerts-page` and `incidents-page` for group tenants. The installer maintains `readerGroups [admins]` for both pages by default; platforms with tenants set `readerGroups` for both pages and `portal.readerGroups`.
*   Updates portal dependency to 1.8.313.
*   Declares `alerts-page.creatorGroups` as published.

[full note](notes/installer.md)

---

### [krateo-platformops/access-review 0.2.8](https://github.com/krateo-platformops/access-review/releases/tag/0.2.8) — 2026-12-22

*   **Report Download:** Closed campaign reports are now available as a real download. The report text renders as a Markdown widget with `plain: true`, enabling Copy and Download (.json) actions. The downloaded file hashes to the checksum displayed on the page.
*   **Compatibility Fallback:** The chart now looks up the Markdown CRD during rendering. If the CRD is absent, lacks the `plain` field, or cannot be queried (offline render), the portal displays a fenced form without the Download option and indicates the limitation.
*   Helm templates now render with `--dry-run=server` to enable CRD lookup.

[full note](notes/access-review.md)

---

### [krateo-platformops/installer 0.3.968](https://github.com/krateo-platformops/installer/releases/tag/0.3.968) — 2026-12-22

- Bumps `zendesk-kog` to 0.5.1.

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.8.234](https://github.com/krateo-platformops/frontend/releases/tag/1.8.234) — 2026-12-22

The step-up flow now handles `SecondFactorRequired` from `POST /oidc/stepup` the same way sign-in does. A second-factor prompt is shown for a second round; the typed code and the waiting action are preserved across the redirect. A second consecutive refusal explains that each code works once and offers a fresh start — there is no loop.
Previously the step-up exchange treated `SecondFactorRequired` as a generic failure.
The sign-in flow gains a "One more step" page for `SecondFactorRequired` (authn#255). A `SignInMethodNotAllowed` response names the providers that can satisfy the second factor, sourced from `/strategies`. No page hints that an account is locked.

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.967](https://github.com/krateo-platformops/installer/releases/tag/0.3.967) — 2026-12-22

Pins `krateo-keycloak-realm` to version `0.24.0`, declares `groupsClient` as published, adds three optional `stepUpLadder` keys for realm sign-in flow levels, includes `krateo-store-backup` in retraction sources, and keeps management of the built-in password reset flow (`resetCredentials`) off by default.

[full note](notes/installer.md)

---

### [krateo-platformops/portal 1.8.313](https://github.com/krateo-platformops/portal/releases/tag/1.8.313) — 2026-12-22

- `alerts-page` and `incidents-page` require `frontend 1.8.233` and `snowplow`/`snowplow-crd >= 1.12.92`.
- `service-desk-page` requires `frontend 1.8.231` and `zendesk-kog 0.5.1`.
- Lists now show incidents and alerts from every namespace the caller may read, rather than only the release namespace.

[full note](notes/portal.md)

---

### [krateo-platformops/installer 0.3.966](https://github.com/krateo-platformops/installer/releases/tag/0.3.966) — 2026-12-22

- The installer no longer sets `componentValues.alert-provider.observer.apiGroups`. Existing Installer objects carrying this key will lose it upon upgrade.
- The alert-provider service reads no Secret by default.
- Pins `alert-provider` and `alert-provider-crd` to `0.2.105`.

[full note](notes/installer.md)

---

### [krateo-platformops/audit v0.26.0](https://github.com/krateo-platformops/audit/releases/tag/v0.26.0) — 2026-12-22

- To view refused sign-in records in the portal, the Audit page must read the scope `github.com/krateo-platformops/authn/audit`. Existing records remain valid, but new refused sign-in records will not appear without this scope.
- Refused sign-ins can now be written as audit records.
- Supports eight denial reasons, including `bad_credentials`, `unknown_account`, `policy_refused`, and `reserved_group`.

[full note](notes/audit.md)

---

### [krateo-platformops/installer 0.3.965](https://github.com/krateo-platformops/installer/releases/tag/0.3.965) — 2026-12-22

- The authn edge listener remains inactive until `edge.clientAddress.enabled` is set.
- Group names reserved by the installation (`authn.groups.reserved`) are refused from identity sources.
- `componentValues.authn.groups` and `componentValues.authn.edge` are published without defaults.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.964](https://github.com/krateo-platformops/installer/releases/tag/0.3.964) — 2026-12-22

*   The portal now defaults to `frame-ancestors 'none'` and `X-Frame-Options DENY`. Installations embedding the portal inside another page must set `componentValues.frontend.frameAncestors` before upgrading.
*   Fixes an issue where a page would reload its data indefinitely.
*   Pins frontend, frontend-crd, and builder-gate to 1.8.233.

[full note](notes/installer.md)

---

### [krateo-platformops/oasgen-provider 1.19.0](https://github.com/krateo-platformops/oasgen-provider/releases/tag/1.19.0) — 2026-12-22

Server URL allowlist entries containing userinfo (e.g., `https://user:pass@host`) are now rejected. In 1.18.0, these entries were accepted silently but credentials were not transmitted. In 1.19.0, such entries cause policy construction to fail, refusing all requests until corrected. Remove userinfo from allowlist entries before upgrading.
Prevented credentials in server URL userinfo from appearing in clear text within audit records, controller logs, and Kubernetes Event objects. Entries containing userinfo are now rejected during parsing to prevent leakage via error messages.
- Bumped audit dependency v0.13.0 -> v0.22.0.

[full note](notes/oasgen-provider.md)

---

### [krateo-platformops/authn 0.81.0](https://github.com/krateo-platformops/authn/releases/tag/0.81.0) — 2026-12-22

Two group names are now unconditionally reserved and will be refused from any identity source (LDAP, OAuth, OIDC, basic auth, service accounts, delegation):
- **`kubeadm:`** (prefix) — groups beginning with `kubeadm:` from an identity source are rejected with `403 GroupNameNotAllowed`. This matches the existing treatment of `system:` and `krateo:`.
- **`authn`** (exact name) — this is authn's own identity group; an LDAP group or token claim of that exact name is now refused. Note that `/authn` (with leading slash) is unaffected.

[full note](notes/authn.md)

---

### [krateo-platformops/alert-provider 0.2.105](https://github.com/krateo-platformops/alert-provider/releases/tag/0.2.105) — 2026-12-22

- **Set `config.compareModelSecretName`** if the ModelConfig named by `config.compareModelConfig` uses a key Secret (`apiKeySecret`). Without it, the comparison step produces no verdict and tells you which value to set. Leave it empty when using `apiKeyPassthrough`.
- **Review `observer.apiGroups`** if you set it yourself. It still replaces the default entirely; remove `composition.krateo.io` and `external-secrets.io` from it, or drop the override and use `observer.extraRules` to add composition kinds back in.
The Role for alert-provider previously allowed both the running pod and the key-bootstrap Job to read, create, and modify every Secret in the namespace. Both are now scoped to exactly what they need:

[full note](notes/alert-provider.md)

---

### [krateo-platformops/frontend 1.8.233](https://github.com/krateo-platformops/frontend/releases/tag/1.8.233) — 2026-12-22

- After an automatic sign-in the shell shows "You're signed in as {name}. Not you? Sign out" until the person answers it. The note clears when a different sign-in begins, so a session that the page did not start does not leave the wrong name. (#78eb7946, #1cd7298a, #92c5affd)
- A return from a provider this browser did not initiate (e.g. a password-reset email link landing on `/auth?code=…`) now starts one fresh ordinary sign-in instead of showing an error. A second mismatch still shows the error. (#8d217ca5)
- The "Request access" link on the login form is now shown only when the target public page is actually served by this portal; a 401 hides it, any other failure keeps it. (#a19eba4c)

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.963](https://github.com/krateo-platformops/installer/releases/tag/0.3.963) — 2026-12-22

- The `access-requests-page` component now only installs when access requests are explicitly enabled via the feature flag or `componentValues.identity-lifecycle.accessRequest.enabled`. Previously, the page could install while disabled, targeting a missing namespace and preventing the Installer from reaching a Ready state.
- When access requests are enabled, missing Keycloak configuration values (URL, realm, and issuer) are now automatically derived from the rendered Keycloak hostname. Explicitly set values take precedence.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.962](https://github.com/krateo-platformops/installer/releases/tag/0.3.962) — 2026-12-22

*   Declared values keys for `agentgateway-policies` version 0.8.28 under `componentValues.agentgateway-policies`. No defaults are set; functionality changes only when values are explicitly set and the matching chart is pinned.
*   Updated validation to allow `pamHop.networkPolicy.apiserverPorts` to be empty. Existing configurations remain valid.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.961](https://github.com/krateo-platformops/installer/releases/tag/0.3.961) — 2026-12-22

*   Added optional `resetCredentials.disableOtpReset` and `resetCredentials.forceLogin` fields to the `krateo-keycloak-realm` values schema. These accept `true`, `false`, or `null` and have no defaults. Only configure these when using a compatible chart version.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.960](https://github.com/krateo-platformops/installer/releases/tag/0.3.960) — 2026-12-22

*   ClickHouse restarts during this upgrade. Do not restart collectors simultaneously to prevent loss of unsent data held in memory.
*   Updates `krateo-observability` to 0.1.114 and `krateo-audit-worm` to 0.1.16; declares optional `defaultAlerts.gates.gatewayRejectsMetric`.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.959](https://github.com/krateo-platformops/installer/releases/tag/0.3.959) — 2026-12-22

*   Requires Kubernetes 1.30.
*   Stored incidents with old-style scripts are marked `ScriptsRefused` instead of running.
*   Pins `incident-provider` and `incident-provider-crd` to 0.21.0.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.958](https://github.com/krateo-platformops/installer/releases/tag/0.3.958) — 2026-12-22

- The alert provider's read access is now restricted to an explicit list of API groups instead of all groups. The default `componentValues.alert-provider.observer.apiGroups` covers 30 API groups but excludes two groups whose objects can carry credentials. Installations requiring access to these excluded groups must configure their own list, which replaces the default completely.
- Pins `alert-provider` and `alert-provider-crd` to 0.2.104.
- Updates `check-do-not-pin` to fail if alert-provider is pinned at 0.2.105 or later while the API group list remains set in this repository.

[full note](notes/installer.md)

---

### [krateo-platformops/observability 3.1.192](https://github.com/krateo-platformops/observability/releases/tag/3.1.192) — 2026-12-22

**krateo-store-backup**: Do not use 0.1.0. A backup of the showback database made with it would contain the database password in plaintext. Use 0.1.1 or later.
**krateo-store-backup**: A backup of the showback database taken at schema version ≤ 0.13.3 requires `sets[].exceptTables: [showback.price_dict]` to avoid capturing the credential that lives in that table.
**otel-collector-daemonset 0.1.57** has a known gap: a pod inside a child cluster could forge its identity by setting `vcluster.loft.sh/name`/`namespace` annotations before the syncer ran. Upgrade to 0.1.58.

[full note](notes/observability.md)

---

### [krateo-platformops/installer 0.3.957](https://github.com/krateo-platformops/installer/releases/tag/0.3.957) — 2026-12-22

*   **vCluster Image:** New tenants run on the open-source vCluster image (`loft-sh vcluster-oss`). Existing tenants restart control plane once. Vendor-specific keys cause render failures.
*   **Tenant Network:** Where tenant edges are used, new LoadBalancer Services and `externalIPs` are refused. Existing Services remain functional.
*   **Tenant Immutability:** `childKrateo.openstackSso.enabled` and `.project` cannot be changed after tenant creation.

[full note](notes/installer.md)

---

### [krateo-platformops/showback 0.15.0](https://github.com/krateo-platformops/showback/releases/tag/0.15.0) — 2026-12-22

- The Helm chart Deployment strategy is now `Recreate`. Two releases must never share a schema.
- Migration 024 drops the `price_dict` ClickHouse dictionary.
- `grants.smaller.sql` removes `CREATE DICTIONARY`, `dictGet`, and `SYSTEM RELOAD DICTIONARY` permissions.

[full note](notes/showback.md)

---

### [krateo-platformops/installer 0.3.956](https://github.com/krateo-platformops/installer/releases/tag/0.3.956) — 2026-12-22

*   Typos inside the nine `guardrails.regex` classes are now refused when the component is rendered instead of when the value is saved. Errors include the exact path.
*   The nine `guardrails.regex` classes are now open objects in the installer schema.
*   The shipped schema size is reduced by 10,521 bytes.

[full note](notes/installer.md)

---

### [krateo-platformops/authn 0.80.0](https://github.com/krateo-platformops/authn/releases/tag/0.80.0) — 2026-12-22

A third listener — **edge** (port 8092, always on, exposed via a `<fullname>-edge` Service) — now serves the public routes. When `edge.clientAddress.enabled` is true, the edge listener reads a single header to record the caller's IP as `krateo.request.client_address` in the audit log. Only an exact bare IP address is accepted; anything else is silently omitted. The public and internal listeners never read the header; `X-Forwarded-For` is never used.
**Configuration required to use client-address recording:**
- Set `edge.clientAddress.enabled: true` in values.

[full note](notes/authn.md)

---

### [krateo-platformops/frontend 1.8.232](https://github.com/krateo-platformops/frontend/releases/tag/1.8.232) — 2026-12-22

- **`app.settings.install.how-to-change` renamed to `app.settings.install.row-how-to-change`** (request 120). The old key is released with new text; update any custom translation overrides.
- **Service action free-form payload removed.** A service action's body is now `payloadToOverride` with named, typed entries — no open-ended node. The schema also rejects a service entry whose `path` is absolute. Regenerated types, CRDs, and API reference ship with this release.
New action kind on every widget that supports actions. A service action calls a configured back-end service with the signed-in user's token:

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.955](https://github.com/krateo-platformops/installer/releases/tag/0.3.955) — 2026-12-22

Updates core-provider to 2.13.183 and OpenTelemetry collectors to latest versions, fixing a registry connection leak where dead connections persisted for 15 minutes instead of 45 seconds and preventing credentials in web addresses from reaching the log store; existing log rows remain until the 7-day retention period expires. All controllers and collectors will restart once with no configuration changes required.

[full note](notes/installer.md)

---

### [krateo-platformops/audit v0.25.0](https://github.com/krateo-platformops/audit/releases/tag/v0.25.0) — 2026-12-22

*   Before enabling a service that writes group records, install the portal version that reads the action scope before switching on the group service. Older portal versions will not display these changes on the Audit page.
This release adds schema support for group management and membership actions.
*   **New Actions:** `group.create`, `group.describe`, `group.delete`, `membership.join`, and `membership.leave`.

[full note](notes/audit.md)

---

### [krateo-platformops/core-provider 2.13.183](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.183) — 2026-12-22

*   `KubernetesTarget` kubeconfigs using `exec`, `auth-provider`, or file-path credentials (e.g., `tokenFile`, `client-certificate`) are now refused with the reason `CredentialsNotExplicit`. Credentials must be carried inline within the Secret (static token or client-certificate-data).
*   Plumbing v1.146.4: Dead HTTP/2 connections are now pinged and closed if unresponsive. This prevents silent connection failures from blocking chart downloads and definition requests for up to 18 minutes.
*   Failed live and subresource lookups in Helm v3 merges are now reported.

[full note](notes/core-provider.md)

---

### [krateo-platformops/observability 3.1.191](https://github.com/krateo-platformops/observability/releases/tag/3.1.191) — 2026-12-22

All three collector charts (daemonset, deployment, tailsampling) now carry a pod annotation that fingerprints the ClickHouse login Secret. Pods roll automatically when the Secret's password or uid changes; a reconcile that changes nothing changes nothing.
**Bug fixed:** the fingerprint read the fixed key `password` instead of the key named by `CH_PASSWORD`. With a non-default key name the annotation stayed unset and pods never rolled.
URL masking is extended across all three charts:

[full note](notes/observability.md)

---

### [krateo-platformops/access-review 0.2.7](https://github.com/krateo-platformops/access-review/releases/tag/0.2.7) — 2026-12-22

The controller now prevents reviews where the evidence report would exceed Kubernetes ConfigMap size limits (1 MiB).
- Campaigns that would exceed the limit are blocked before review starts (`status.blockedReason`), with instructions to split the scope by namespace or subject.
- Running campaigns that exceed the limit during execution stop safely without losing snapshot data or decisions.

[full note](notes/access-review.md)

---

### [krateo-platformops/installer 0.3.954](https://github.com/krateo-platformops/installer/releases/tag/0.3.954) — 2026-12-22

- `childKrateo.ssoFederation.keystoneImage` default is now empty string (previously `ghcr.io/krateo-blueprints/keystone-oidc:2025.1-ubuntu_jammy`).
- `vcluster.telemetry.enabled` defaults to `false`.
- For `agents-tenants` and `openstack-sso-tenants`, an explicit empty string now means no tenant.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.953](https://github.com/krateo-platformops/installer/releases/tag/0.3.953) — 2026-12-22

- The `identity-lifecycle` schema key `accessRequest.hubspot` has been renamed to `accessRequest.crm.hubspot`. Configurations actively using the old path will now be rejected with an error message specifying the new keys.
- The legacy `accessRequest.hubspot` node remains in the schema as an open tombstone to prevent silent pruning of legacy configurations.
- Reduced shipped schema size by approximately 1 KB.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.952](https://github.com/krateo-platformops/installer/releases/tag/0.3.952) — 2026-12-22

When `features.coreAgents` is disabled, the installer no longer configures gateway routes or authentication identities for agents. This affects the following components:
- `agentgateway-policies`: `kagent.enabled` and `uiTokenHop.enabled` are set to false, preventing agent routes and dashboard token hops from rendering.
- `alert-provider`: `config.authnUrl` is empty, so its authn identity is not created or is retired on upgrade.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.951](https://github.com/krateo-platformops/installer/releases/tag/0.3.951) — 2026-12-22

- Updated `agentgateway-controller` and `agentgateway-policies` to 0.8.27 to enforce stricter identity checks on agent routes.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.950](https://github.com/krateo-platformops/installer/releases/tag/0.3.950) — 2026-12-22

- Existing installations will have ClickHouse passwords for users `otelcollector` and `app` replaced with generated values during upgrade. ClickHouse restarts once.
- The ClickHouse `default` user is now closed to network connections.
- You must restart the three collectors manually after the upgrade completes.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.949](https://github.com/krateo-platformops/installer/releases/tag/0.3.949) — 2026-12-22

- Bumps `core-provider` and `core-provider-crds` to 2.13.182 and portal components to 1.8.312.
- `core-provider` no longer requires a field previously supplied by the chart's `values.yaml`.
- Portal registry fetcher supports allowing the API server by port via `marketplace.registries.apiServerEgress` and `apiServerPorts`. Default is unchanged. Requires Kubernetes 1.36 or later.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.948](https://github.com/krateo-platformops/installer/releases/tag/0.3.948) — 2026-12-22

*   **identity-lifecycle**: `accessRequest.hubspot.*` configuration keys are replaced by `accessRequest.crm.*`. Renders using the old block are refused.
*   **krateo-keycloak-realm**: `realm.smtp.token.scope` is now required when `authType` is `token`; no default is provided.
*   **demo-pricing**: `componentValues.demo-pricing.priceSet` is required when showback is enabled.

[full note](notes/installer.md)

---

### [krateo-platformops/observability 3.1.190](https://github.com/krateo-platformops/observability/releases/tag/3.1.190) — 2026-12-22

Previously the chart shipped with well-known default passwords for the ClickHouse `app` and `otelcollector` users. Those credentials are now generated at deploy time and injected via Kubernetes Secrets (`clickhouse-app-credentials`, `otel-clickhouse-credentials`). The two formerly-published keys in `clickstack-secret` are now empty. HyperDX's ClickHouse connection is likewise moved to a Secret, and its pod rewrites any stored connection string on startup. The ClickHouse `default` user is closed (no login) unless explicitly re-opened via the new `clickhouse.defaultUser.open` switch. Any deployment that relies on the old published passwords will need to supply credentials through the new Secret mechanism after upgrade.
A new test (`tests/no-published-passwords.py`) scans every chart render for credentials published by vendored dependencies.
A dedicated ClickHouse user `backup` is provisioned via Secret `clickhouse-backup-credentials` with `BACKUP` and `SELECT` on `showback.*` and the four audit tables, plus S3 `READ`/`WRITE`. Its resource profile caps sessions at 6 h, 2 GiB, 4 threads, and 2 concurrent queries.

[full note](notes/observability.md)

---

### [krateo-platformops/installer 0.3.947](https://github.com/krateo-platformops/installer/releases/tag/0.3.947) — 2026-12-22

- `childKrateo.serviceDesk.platform.baseUrl` now defaults to `""` (previously a Zendesk URL).
- `blueprint-contract`: `podIdentity.enabled` and `resourceRequests.enabled` now default to `true`.
- `backup-copy`: `networkPolicy.apiServerEgress` now defaults to `address`.

[full note](notes/installer.md)

---

### [krateo-platformops/openbao 0.2.0](https://github.com/krateo-platformops/openbao/releases/tag/0.2.0) — 2026-12-22

- **KMIP CSR Unseal:** You can now generate the KMIP client key inside the cluster using a CertificateSigningRequest (CSR). The private key is created in a memory volume and stored in a Secret, while the public certificate is stored in a separate ConfigMap. This workflow ensures the private key is never printed or read from existing Secrets.
- **NetworkPolicy API Server Egress:** NetworkPolicy templates now support an `apiServer` mode, allowing you to configure how egress traffic reaches the Kubernetes API.
- Installation scripts no longer fail on reruns when Secrets already exist.

[full note](notes/openbao.md)

---

### [krateo-platformops/portal 1.8.312](https://github.com/krateo-platformops/portal/releases/tag/1.8.312) — 2026-12-22

**Registry fetcher blocked from reaching the API server on managed clusters** — On clusters where the network treats the API server address as the node itself (e.g. managed clusters with a per-node proxy), no `ipBlock` rule — including `0.0.0.0/0` — matched the API server, so the fetcher's NetworkPolicy cut it off and the Marketplace stayed empty.
A new option `marketplace.registries.apiServerEgress` controls how the fetcher's egress policy is written:
- `address` (default, existing behaviour) — targets the API server by IP address in an `ipBlock`.

[full note](notes/portal.md)

---

### [krateo-platformops/installer 0.3.946](https://github.com/krateo-platformops/installer/releases/tag/0.3.946) — 2026-12-22

- Updates `access-review` and `access-review-crds` to 0.2.6, fixing installation failures where Kubernetes rejected Role names containing slashes (e.g., `/admins`); installs using full-path group names should configure the new optional `access-review.portal.tenantGroups` key (default: `tenants`).

[full note](notes/installer.md)

---

### [krateo-platformops/showback 0.14.0](https://github.com/krateo-platformops/showback/releases/tag/0.14.0) — 2026-12-22

- `clickhouse.address` is now required. The chart previously defaulted this value to a host it does not install. You must now provide this address in your values configuration.
- Authentication refusals now log the specific reason for the denial.
- Added verification for application grants against usage samples.

[full note](notes/showback.md)

---

### [krateo-platformops/core-provider 2.13.182](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.182) — 2026-12-22

A new `crdcheck` subcommand lets you validate a chart's generated composition CRD without a cluster or kubeconfig:
```
manager crdcheck --chart <dir|.tgz|oci://|https://> [--version v] [--output text|json]

[full note](notes/core-provider.md)

---

### [krateo-platformops/identity-lifecycle 0.20.0](https://github.com/krateo-platformops/identity-lifecycle/releases/tag/0.20.0) — 2026-12-22

- `tenantId` is retired and will be refused.
- `host` is now required when `accessRequest.enabled` is true.
- No default SMTP host or provider remains; configuration must be explicit.

[full note](notes/identity-lifecycle.md)

---

### [krateo-platformops/installer 0.3.945](https://github.com/krateo-platformops/installer/releases/tag/0.3.945) — 2026-12-22

- Gateway API bundle upgraded from v1.3.0 to v1.7.1. The admission policy now refuses older bundles; downgrades to earlier pins are not supported.
- `agentgateway-controller` and `agentgateway-policies` pinned to 0.8.26.
- Added optional configuration keys under `agentgateway-policies.pamHop`: `parentRef`, `refusedSubresources`, `shutdownGrace`, `audit`, `metrics`, and `networkPolicy.dnsPeers`. `pamHop` remains disabled by default.

[full note](notes/installer.md)

---

### [krateo-platformops/audit v0.24.0](https://github.com/krateo-platformops/audit/releases/tag/v0.24.0) — 2026-12-22

*   Added `krateo.request.client_address` to the audit schema (#62). This field records the client's IP address only when a trusted edge in front of the writer vouches for it. Absence indicates the address was not established. The value is never populated from headers writable by the client.
*   Introduced the `canonical_ip_address` format. `NormalizeClientAddress` emits IPv4-mapped IPv6 addresses as plain IPv4 and uses netip's short form for IPv6.
*   Clarified `source_ips` documentation: the last entry represents the TCP peer (which may be a proxy), while earlier entries are claims.

[full note](notes/audit.md)

---

### [krateo-platformops/installer 0.3.944](https://github.com/krateo-platformops/installer/releases/tag/0.3.944) — 2026-12-22

Three optional keys have been added without defaults:
- `blueprint-sandbox.networkPolicy.apiServerEgress`
- `portal.marketplace` (mirrored from the chart; includes `registries.apiServerEgress` and `apiServerPorts`)

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.943](https://github.com/krateo-platformops/installer/releases/tag/0.3.943) — 2026-12-22

`krateo-secret-stores` upgraded from 0.7.11 to 0.9.0. The chart now requires a new store shape and **rejects the old one at render time** — the two shapes cannot coexist.
**Migration required.** Each entry under `componentValues.krateo-secret-stores.stores` must now have three fields:
- `name` — store name

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.942](https://github.com/krateo-platformops/installer/releases/tag/0.3.942) — 2026-12-21

Fifteen dependency pins updated for a fresh install. No value or schema key that an install must set has been added, removed, or changed.
- **alert-provider + crd** → 0.2.103
- **keycloak + keycloak-operator** → 0.12.0 (`gkeEnvironment: true` is now rejected by name)

[full note](notes/installer.md)

---

### [krateo-platformops/alert-provider 0.2.104](https://github.com/krateo-platformops/alert-provider/releases/tag/0.2.104) — 2026-12-21

The observer ClusterRole previously granted `get`, `list`, and `watch` on every resource across every API group, including Secrets and exec/attach/portforward/proxy subresources. It now grants those verbs only on the core group's named resources and on the groups listed in `observer.apiGroups`, plus any rules in the new `observer.extraRules` field.
A new admission guard rejects `extraRules` entries at Helm render time if they would grant access to Secrets, session/proxy/token subresources (including wildcard forms), wildcard API groups, non-resource URL wildcards (bare `/*` or `*`), any verb other than `get`/`list`/`watch`, `resourceNames` restrictions, or incomplete entries. The guard can be lifted by setting `observer.allowSensitiveRules: true` (default `false`).
A prefix non-resource URL such as `/healthz/*` is permitted; only bare wildcard paths (`/*`, `*`) are blocked.

[full note](notes/alert-provider.md)

---

### [krateo-platformops/installer 0.3.941](https://github.com/krateo-platformops/installer/releases/tag/0.3.941) — 2026-12-21

- Removed internal cluster names from `docs/` and `README.md`; all performance measurements are now described generically as "the measured GKE cluster". A new CI check (`check-no-internal-cluster-names-in-docs`) fails the build if any numbered internal cluster name is re-introduced.
- Removed `docs/runbooks/demo-parity-plan.md` (internal document, no longer relevant publicly).
- Marked `docs/design/audit5-admission-webhook.md` as `publish: false` — the design is still under review.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.940](https://github.com/krateo-platformops/installer/releases/tag/0.3.940) — 2026-12-21

New optional keys in `values.schema.json` — no defaults, no breaking changes:
- **`demo-pricing.priceSet`** — selects which price set the chart uses; required by the demo-pricing chart from its 0.2.0 release. Without this key, that chart version will reject the values.
- **`identity-lifecycle.accessRequest.crm`** — new location for the Hubspot access-request config (previously `identity-lifecycle.accessRequest.hubspot`, read from 0.19.0 of that chart).

[full note](notes/installer.md)

---

### [krateo-platformops/snowplow 1.12.96](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.96) — 2026-12-21

**Owned Secret with no credential is now rejected, not passed through anonymously** (#1801)
A session or step-up Secret that the caller owns but that carries no credential material (no client certificate/key, token, password, or AWS keys — e.g. a Secret left by authn after credential expiry containing only a CA or server URL) was previously treated as held. The request proceeded with no credential, effectively as the anonymous user. `credsecret.Check` now returns a `NoCredential` outcome in this case. Every code path that previously handled `NotFound` now handles `NoCredential` identically: a 401 with the same cause, challenge, and audit reason, and nothing sent upstream.
Additionally, a credential value consisting only of white space is now treated as empty (`credsecret.Blank`) for all credential types (token, password, certificate, key, AWS keys). The apiserver reads `Bearer   ` as no credential, so snowplow now agrees.

[full note](notes/snowplow.md)

---

### [krateo-platformops/identity-lifecycle 0.19.0](https://github.com/krateo-platformops/identity-lifecycle/releases/tag/0.19.0) — 2026-12-21

**`accessRequest.hubspot` is replaced by `accessRequest.crm`** (affects installs that had `accessRequest.hubspot.enabled: true`).
The HubSpot copy feature is now behind a provider interface. Rename the values block and add a `provider` field:
```yaml

[full note](notes/identity-lifecycle.md)

---

### [krateo-platformops/installer 0.3.939](https://github.com/krateo-platformops/installer/releases/tag/0.3.939) — 2026-12-21

- **krateo-capability-roles** 0.7.15 → 0.7.18 and **krateo-tag-governance** 0.7.16 → 0.7.18 (same release for both).
Both charts now accept full-path group names as page readers and add a new key: `portal.tenantGroups`. This is a deny list of groups that may never read the administration page (chart default: `["tenants"]`). The key is declared in the installer schema; no value is set by the installer itself, so the chart default applies unless you override it.

[full note](notes/installer.md)

---

### [krateo-platformops/observability 3.1.189](https://github.com/krateo-platformops/observability/releases/tag/3.1.189) — 2026-12-21

The default OTel collector image now comes from GHCR (the upstream registry) instead of the previous registry. Any deployment that does not pin `image.repository` will pull from the new location after upgrade.
The `otel-collector-daemonset` chart now deploys the collector as a true DaemonSet, placing one agent pod on every node. Previously the chart did not guarantee per-node placement.
The ClickHouse TTL for the `krateo_audit` table has been raised from its previous value to 730 days (2 years). The TTL is applied at deploy time; no manual ClickHouse migration is required, but be aware that the table will now retain data for longer, which increases disk usage over time.

[full note](notes/observability.md)

---

### [krateo-platformops/openbao 0.1.0](https://github.com/krateo-platformops/openbao/releases/tag/0.1.0) — 2026-12-21

Helm chart for deploying OpenBao as a Raft HA cluster on Kubernetes, with declarative unseal, transit key management, and consumer policy provisioning.
- **shamir** — init and unseal driven by the chart; shares are distributed to waiting followers after the leader unseals. A periodic CronJob re-reconciles a Shamir cluster after operators unseal it manually. The root token is published as PGP ciphertext.
- **kmip** — OpenBao's built-in KMIP seal; client certificate and private key supplied via Secret reference. Certificate expiry is published to a status ConfigMap (days remaining, `notAfter`); the status Job fails when fewer than `unseal.kmip.clientCertificate.warnDays` days remain.

[full note](notes/openbao.md)

---

### [krateo-platformops/installer 0.3.938](https://github.com/krateo-platformops/installer/releases/tag/0.3.938) — 2026-12-21

**`vertexAI.enabled` now defaults to `false`.**
Enabling Vertex AI now requires an explicit credential choice:
- **`vertexAI.secretName`** — a Kubernetes Secret containing a JSON credential file, or

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.937](https://github.com/krateo-platformops/installer/releases/tag/0.3.937) — 2026-12-21

**Fresh installs now carry all composition-relevant top-level keys onto the Installer CR.**
Previously, values passed via `helm install -f values.yaml` for `adminsGroups`, `authn`, `externalDns`, `groupsFullPath`, `groupsFullPathTransition`, `localModel`, and `selfservicePlatform` were accepted by Helm but silently dropped — they never appeared on the resulting CR (#1187). This is now fixed: all seven keys are written through on a fresh install. Where none are set, the CR receives only the chart's own defaults.
A new CI check (`check-self-cr-carries-keys.yaml`) fails the build whenever a top-level schema key is added without being either carried or explicitly excluded with a documented reason, preventing this class of regression going forward.

[full note](notes/installer.md)

---

### [krateo-platformops/cmp-usage-collector 0.11.4](https://github.com/krateo-platformops/cmp-usage-collector/releases/tag/0.11.4) — 2026-12-21

**Rolling showback and cmp-usage-collector together no longer causes a crash loop.**
Previously, the child-reader and sandbox-meter exited immediately when showback had not yet
announced its capabilities (`usagePieces`, `usagePieceEpoch`, `usageSamples`). This caused

[full note](notes/cmp-usage-collector.md)

---

### [krateo-platformops/portal 1.8.311](https://github.com/krateo-platformops/portal/releases/tag/1.8.311) — 2026-12-21

**Announcements slot** (`blueprints`, `compositions-page`): the slot was drawing a "Data source unavailable" error card whenever the configured source RESTAction did not exist in the portal namespace. The slot now reads through a portal-owned `announcements-slot` RESTAction that resolves the source in-process (`resolve: true`, with `continueOnError`), so a missing (404), refused (403), or failing source renders as nothing instead of an error card.
**Announcements slot** — the slot's filter was reading `.source.items` from the resolved envelope. An in-process resolve returns the full envelope (`{kind, apiVersion, metadata, spec, status}`), not the bare answer, so a source that returned data drew nothing. The filter now reads `.source.status`.
**Composition detail page**: every page view triggered a full live resolve because `composition-detail` contained the catalog steps (ConfigMap + blueprints index via an `endpointRef`). Those steps move to a new `composition-detail-catalog` RESTAction; `composition-detail` now reads only the Kubernetes apiserver and is eligible for caching (snowplow #1861). A catalog that cannot be reached leaves the rest of the page unaffected.

[full note](notes/portal.md)

---

### [krateo-platformops/oasgen-provider 1.18.0](https://github.com/krateo-platformops/oasgen-provider/releases/tag/1.18.0) — 2026-12-21

**Transport-failure URLs leaked into audit records (issue 543).** When `http.Client.Do` encountered a transport error (connection refused, TLS failure, DNS error), Go's `*url.Error` embedded the full request URL — including path and query — in the rendered error string. Because transport failures carry no HTTP status code, they bypassed the provenance split that keeps vendor response text out of internal error text. `emitAudit` wrote this string directly into `Event.Message`, which is retained for 730 days and not reduced by the existing `ServerAddress` sanitisation.
A new `restclient.StripURL` helper unwraps `*url.Error` structurally (by Op and underlying cause, not by matching text) and is applied centrally in `emitAudit`, so no individual call site has to remember. The transport cause retains host:port, which the audit contract permits.
Every `rest.write` audit event with a failure outcome and `status_code 0` between releases 0.41.0 and 1.17.0 inclusive may contain a URL in `Event.Message`. `StripURL` cannot clean already-written records because it operates on the error value, not on rendered text.

[full note](notes/oasgen-provider.md)

---

### [krateo-platformops/installer 0.3.936](https://github.com/krateo-platformops/installer/releases/tag/0.3.936) — 2026-12-21

Three optional keys are added to the `selfservicePlatform` section of `values.schema.json`. None has a default value and none is required unless OpenStack sign-in federation is enabled in the selfservice chart.
- `os-interface` — accepted values: `public`, `internal`, `admin`.
- `underlay-mtu` — MTU of the nodes' network interface; a string-encoded integer in the range 1280–9216.

[full note](notes/installer.md)

---

### [krateo-platformops/alert-provider 0.2.103](https://github.com/krateo-platformops/alert-provider/releases/tag/0.2.103) — 2026-12-21

- **Incident analysis no longer fails mid-run with 401 errors.** The service JWT used for A2A calls was cached until one minute before expiry, but long analysis runs could outlast it once it was forwarded to the agent. The JWT is now reused only if it will remain valid for the full duration of the call; otherwise a fresh one is fetched. A failed exchange falls back to the still-valid cached JWT rather than failing immediately.

[full note](notes/alert-provider.md)

---

### [krateo-platformops/observability 3.1.188](https://github.com/krateo-platformops/observability/releases/tag/3.1.188) — 2026-12-21

**Fix: kubelet metrics collection fails on clusters where node names do not resolve in DNS.**
The `kubeletstats` receiver was configured to reach the kubelet via the node's hostname, which many cloud providers do not make resolvable. The chart now uses `status.hostIP` from the downward API instead — matching upstream's approach. The kind-based CI test no longer overrides this value, so CI now exercises the same default that ships to users.
Files changed: `charts/otel-collector-daemonset/` templates and values, related render tests.

[full note](notes/observability.md)

---

### [krateo-platformops/frontend 1.8.231](https://github.com/krateo-platformops/frontend/releases/tag/1.8.231) — 2026-12-21

- Added translations (EN + IT) for service desk reply strings and the audit page's privileged-access user label (keys requests 95 and 101).
- Added translations (EN + IT) for the alerts and incidents pages' scope line covering every-namespace and no-namespace states (keys request 102).

[full note](notes/frontend.md)

---

### [krateo-platformops/authn 0.79.0](https://github.com/krateo-platformops/authn/releases/tag/0.79.0) — 2026-12-21

**Fix: renewal loop busy-looped and demanded unnecessary OTPs once the grant neared its end**
`authn /pam/exchange` returns a token whose lifetime is `min(tokenTTL, grant_end - now)`. As the grant's end approached, tokens were capped to a very short duration. The renewal logic planned the next renewal 60 seconds before each expiry, so it kept firing immediately — producing roughly 200 back-to-back exchange calls in 30 seconds in simulation, each generating an audit record. On top of that, each of those renewals prompted for an OTP even though the resulting token could not outlive the grant.
The plugin now tracks the longest `expires_in` authn has ever returned for the session. When a new token is no shorter than that, or does not extend beyond the previous token's expiry, the plugin treats it as capped at the grant's end: it logs the grant-end time once, stops scheduling further renewals, and when the token finally expires it prints `"the grant ended at HH:MMZ"` instead of an error. A hard floor of 10 seconds between consecutive exchange calls prevents any edge case from producing a busy loop.

[full note](notes/authn.md)

---

### [krateo-platformops/installer 0.3.935](https://github.com/krateo-platformops/installer/releases/tag/0.3.935) — 2026-12-21

- `tenantStore.enabled` now gates the tenant store objects (chart default: `true`, preserving existing behaviour). Three new keys are declared in `componentValues.git-provider-token` without defaults: `tenantStore.enabled`, and two new permission enums — `repository_custom_properties` and `organization_custom_properties`.
- Authorization denials now return HTTP 403 instead of 422; every admission validation carries an explicit reason. No values changes required.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.826](https://github.com/krateo-platformops/installer/releases/tag/0.3.826) — 2026-12-15

- **selfservice-status 0.2.132 → 0.2.142** — chart gains `childAccess.enabled`, which adds a `childAccess` stage to the selfservice-status RESTAction. `componentValues.selfservice-status.childAccess` is now declared in the schema; no installer default is set to avoid the CR overriding the chart's own `values.yaml`.
- **trial-reaper 0.2.116 → 0.2.142** — chart gains `creditSync.enabled` and `creditSync.rbac.aggregateToKyverno` (4 new keys, nothing removed). `componentValues.trial-reaper.creditSync` is now declared in the schema; no installer default is set for the same reason.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.825](https://github.com/krateo-platformops/installer/releases/tag/0.3.825) — 2026-12-15

- **showback 0.12.0 → 0.12.2** — chart 0.12.2 adds `compositionShowback.alert.unattributed.severity` and `compositionShowback.alert.stale.severity` (Alert `spec.severity`). Both keys are declared in the schema as a four-value enum with no default; a schema default would be materialised into every Installer CR by crdgen and would permanently override the chart's own Low/Medium defaults. The schema declares these as a closed node, so the pin alone would have been blocked by the coverage gate without the matching schema change.
- **cmp-usage-collector 0.8.0 → 0.8.1** — the 0.8.1 chart drops the root-level `required` list, which made installer-emitted CRs unsatisfiable (the installer emits only keys named in `componentValues`; a chart value becomes a CRD default only where the schema declares one). The image default tag in `values.schema.json` is updated to 0.8.1 to match; running the old default would have silently deployed the previous image.
- **frontend / frontend-crd / builder-gate 1.8.212 → 1.8.213** — adds a new-chat keyboard shortcut.

[full note](notes/installer.md)

---

### [krateo-platformops/showback 0.12.2](https://github.com/krateo-platformops/showback/releases/tag/0.12.2) — 2026-12-15

The `showback-unattributed` and `showback-feed-stale` Prometheus alerts now carry a `spec.severity` field. `unattributed` defaults to `Low`; `feed-stale` defaults to `Medium`. Both values are configurable via `compositionShowback.alert.unattributed.severity` and `.stale.severity` in `values.yaml`, constrained to the alert-provider enum. A new CI step fails the build if any rendered observability Alert is missing a severity.
The e2e "corrupted signature" token test was flaking roughly 1 run in 4. It previously corrupted a JWT by replacing the last base64url character, but the last character of a 342-character RS256 signature encodes only 2 significant bits; when those bits matched the replacement character `x`, the decoded signature was byte-identical and the token remained valid, causing the expected 401 to not appear. The test now flips a character in the middle of the signature and aborts if the resulting token is unchanged. A deterministic unit test for single-byte signature corruption was also added.

[full note](notes/showback.md)

---

### [krateo-platformops/observability 3.1.178](https://github.com/krateo-platformops/observability/releases/tag/3.1.178) — 2026-12-15

Both Alerts in `krateo-audit-worm` now carry a `severity` field, using the optional `spec.severity` added to the Alert CRD in `alert-provider-crd` 0.2.94.
- `chain-not-ok` (audit chain integrity check failed — log may have been tampered with) is **Critical**.
- `verifier-silent` (no verification for over an hour, not yet showing as broken) is **High**.

[full note](notes/observability.md)

---

### [krateo-platformops/cmp-usage-collector 0.8.1](https://github.com/krateo-platformops/cmp-usage-collector/releases/tag/0.8.1) — 2026-12-15

- **CRD admission: installer-shaped CRs are now accepted.** The root `required` constraint in `values.schema.json` caused the Helm chart to reject a valid CR that contained only the `collector`, `hostMeter`, `childReader`, and `showback.url` fields. Because Helm merges `values.yaml` before schema validation, the constraint provided no real protection at render time. It has been removed.
- **At-least-one-enabled validation moved to a Helm unittest check.** A CEL rule on the root was intended to enforce that at least one component is enabled, but the CRD generator silently drops root-level `x-kubernetes-validations` when the root also carries a conditional `allOf`. That ineffective rule has been removed; the minimal-installer admission case and the planted control remain in the test suite.
- Added a Helm unittest case covering the minimal installer CR (`installer-minimal_test.yaml`).

[full note](notes/cmp-usage-collector.md)

---

### [krateo-platformops/installer 0.3.824](https://github.com/krateo-platformops/installer/releases/tag/0.3.824) — 2026-12-15

**New pin key: `edgeInternalOnly`** (`chart/templates/_helpers.tpl`, `chart/values.schema.json`)
A new boolean pin key `edgeInternalOnly` is now read by `inst.isExposed`, the chart's single definition of "browser-exposed through the Gateway". When set to `true` on a component, the HTTPRoute, the Gateway listener, and the certificate SAN are all withheld together — preventing the drift that caused #1542 (a route with no matching listener). The key is declared in `values.schema.json` (components[] grows from 49 to 50 declared keys); `components[]` is a closed schema, so an undeclared key would be pruned silently through the CR path.
No pinned component sets `edgeInternalOnly` yet. This release ships the mechanism only so that future internal-only components can declare their intent in data rather than earning a hardcoded name exception in the chart.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.823](https://github.com/krateo-platformops/installer/releases/tag/0.3.823) — 2026-12-15

- **`cdcPool` is now a real map.** `childKrateo.coreProvider.cdcPool` was previously a closed object accepting only `pages`; any other pool name (e.g. `observability`, `agentiko`) was silently pruned by the apiserver. It is now `additionalProperties`-keyed by pool name, with `pages` required on each entry. CRs that already set only `pages` are byte-identical after the change. (#1744)
- **Alert severity enum declared in both `alerts[]` and `extraAlerts[]`.** `componentValues.krateo-observability.defaultAlerts.alerts[].severity` and `.extraAlerts[].severity` now carry `enum: [Critical, High, Medium, Low]`. Values are case-sensitive; `critical` is refused. (#1744)
- **`identity-lifecycle` gains `conflictRetry` and `foregroundDeletionWarnAfter`.** Four new keys under `componentValues['identity-lifecycle']`: `accessRequest.conflictRetry.{backoffBase, backoffMax, maxAttempts}` and `controller.foregroundDeletionWarnAfter`. All are optional; nothing needs setting on existing clusters. (#1743)

[full note](notes/installer.md)

---

### [krateo-platformops/identity-lifecycle 0.11.0](https://github.com/krateo-platformops/identity-lifecycle/releases/tag/0.11.0) — 2026-12-15

Deciders can now set an optional `spec.rejectReason` (plain text, max 500 characters) when rejecting a request. The value is visible in the portal and copied to `status.rejectReason`. The validating policy refuses it on creates, on any decision other than Rejected, from non-deciders, and as a change without a simultaneous decision change. No rejection email is sent.
`POST /request-access/api/v1/resend` lets a requester ask for another confirmation mail on a pending submission. A resend writes a second token slot (`status.nextTokenHash` / `nextExpiresAt`) rather than replacing the existing link, so a failed resend mail or a stranger's resend request cannot kill the link already in the requester's inbox. The first use of either live link promotes or clears the other. Rate limits are enforced per client, per address, and per request; the interval and budget are persisted on the resource.
`GET /request-access/api/v1/config` now includes `confirmation.ttl` so public pages can display link lifetime.

[full note](notes/identity-lifecycle.md)

---

### [krateo-platformops/frontend 1.8.214](https://github.com/krateo-platformops/frontend/releases/tag/1.8.214) — 2026-12-15

- **Row-built targets for rest actions.** A `rest` action can now declare `target {apiVersion, resource, name, namespace}` with `${field}` placeholders that are filled from the clicked row at runtime. This overrides the path of the named ref while keeping its verb and payload. Rows missing any required field silently suppress the action rather than firing with an incomplete target.
- **Typed-name confirmation.** A rest action's confirmation can require the user to type a specific value (`confirmation.typeToConfirm.value`) before the OK button is enabled. The value, alert text, and confirmation copy may also use `${field}` placeholders filled from the clicked row or submitting form.
- **Row-aware confirmation text.** `${field}` placeholders in confirmation copy are resolved from the row or form at click time. A list field formats as "a, b and c" or "a, b, c and N more" in the viewer's language.

[full note](notes/frontend.md)

---

### [krateo-platformops/authn 0.68.0](https://github.com/krateo-platformops/authn/releases/tag/0.68.0) — 2026-12-15

authn can now record each person's last and previous sign-in times in a ConfigMap they can read but not write. The feature is **off by default** and activates only when `loginTimes.namespace` is set in values.
What it does at each successful sign-in (basic, OIDC, LDAP, OAuth):
- Creates `ConfigMap login-times-<h>` (where `<h>` is the first 16 hex digits of SHA-256 of the username) in `loginTimes.namespace` with fields `lastLogin` and `previousLogin` (RFC 3339 UTC). `previousLogin` is empty on a first sign-in.

[full note](notes/authn.md)

---

### [krateo-platformops/observability 3.1.177](https://github.com/krateo-platformops/observability/releases/tag/3.1.177) — 2026-12-14

The `Alert` CRD gains an optional `spec.severity` field (accepted values: `Critical`, `High`, `Medium`, `Low`; no default). Incidents created from an alert copy its severity. The field is validated by the schema and omitted from rendered Alert CRs when not set, so existing alerts without it are unaffected.
All 48 default alerts now carry an assigned severity, documented with a one-line rationale in `values.yaml` and in `docs/alerts.md`. Final distribution: 11 Critical, 15 High, 17 Medium, 5 Low.
Notable severity assignments:

[full note](notes/observability.md)

---

### [krateo-platformops/alert-provider 0.2.94](https://github.com/krateo-platformops/alert-provider/releases/tag/0.2.94) — 2026-12-14

`Alert.spec.severity` is a new optional enum field (`Critical`, `High`, `Medium`, `Low`). The provider mirrors it on `status.severity`. When an Alert opens an incident, the severity is copied once into the incident's `status.severity` and the label `observability.krateo.io/severity`. It is written at incident creation only — reanalysis, Alert severity changes, and later firings attaching to an existing incident do not update it. Alerts without a severity yield incidents with no severity field or label. Existing incidents are not backfilled.
**The Incident CRD must add `status.severity` with the same enum before this is fully operational.**
Alert implements `resource.AnnotationsDigestObserver` (provider-runtime v1.31), adding `status.observedAnnotationsDigest` to the Alert CRD. The controller now also reconciles on annotation changes via `JudgedAnnotationsChangedPredicate`. provider-runtime is bumped to v1.32.0.

[full note](notes/alert-provider.md)

---

### [krateo-platformops/showback 0.12.1](https://github.com/krateo-platformops/showback/releases/tag/0.12.1) — 2026-12-14

- Writer sources whose names look like typos of built-in names (e.g. `ledger_reader` instead of `ledger-reader`) are now logged as warnings at startup. Previously such a misconfiguration was silent and only surfaced as a 403 at runtime. No requests are rejected; custom names that don't resemble built-in names are unaffected.

[full note](notes/showback.md)

---

### [krateo-platformops/identity-lifecycle 0.10.0](https://github.com/krateo-platformops/identity-lifecycle/releases/tag/0.10.0) — 2026-12-14

Deciders now have read access to the resources required by the redesigned Access Requests page:
- **Descriptions, Alerts, Inputs, Segmenteds** — readable by deciders regardless of whether `agentClientRequests.enabled` is set. Previously, `inputs` access was conditional on that flag.
- **Tabs** — access remains conditional on `agentClientRequests.enabled` (no change).

[full note](notes/identity-lifecycle.md)

---

### [krateo-platformops/installer 0.3.822](https://github.com/krateo-platformops/installer/releases/tag/0.3.822) — 2026-12-14

- **child-platform-profile** line pinned to **0.2.138** (crd + profile + blueprint-rollout).
  Fixes a live `ChartRenderable=False / UnservedKind (HTTP 422)`: 0.2.134 shipped a CRD and a CR of that kind in one template pass. The CRD is now its own sibling chart (`child-platform-profile-crd`) so it lands before the CR. Several intermediate pins (0.2.135–0.2.137) were needed to satisfy the `values.yaml` and `values.schema.json` gates; this commit lands at the stable 0.2.138.
- **otel-collector-deployment** moved 0.3.28 → **0.3.31**, carrying a vcluster synced-Job readiness fix (behaviour change, no new keys).

[full note](notes/installer.md)

---

### [krateo-platformops/portal 1.8.289](https://github.com/krateo-platformops/portal/releases/tag/1.8.289) — 2026-12-08

Three commits add opt-in support for contract v2 in the blueprint onboarding flow.
A new **Contract** row appears on the blueprint card and on the Approve facts panel once a blueprint is registered. Approvers can opt a blueprint in to contract v2 (sets `contract.version: "v2"` in the record) or switch it back off (a merge-patch with `null` removes the key). The toggle is disabled for non-approvers, with a visible reason. Switching off asks for confirmation first; opting in goes through the same shared-write confirmation dialog used elsewhere, naming the blueprint. Blueprints not yet opted in have no `contract.version` key.
For blueprints opted in to v2, the sandbox card now reads `<bp>.tested-contract` from the rollout ConfigMap and reports the proof state:

[full note](notes/portal.md)

---

### [krateo-platformops/observability 3.1.164](https://github.com/krateo-platformops/observability/releases/tag/3.1.164) — 2026-12-08

`defaultAlerts.alerts` is a Helm array, so any `values.yaml` override that added a single alert silently dropped all the built-in defaults. Two new keys fix this:
- **`defaultAlerts.extraAlerts`** — add alerts in the same item shape as the defaults (tier, signal, `NOT_PAUSED`, `metricRef`, checks) without touching the defaults list. The render fails if an extra alert shares a name with a default or appears twice.
- **`defaultAlerts.disabled`** — remove individual default alerts by name. The render fails if a listed name matches no default. `disabled` does not apply to extras.

[full note](notes/observability.md)

---

### [krateo-platformops/oasgen-provider 1.14.0](https://github.com/krateo-platformops/oasgen-provider/releases/tag/1.14.0) — 2026-12-08

`pageNumber.response` is now required to declare **exactly one** of `header` or `body` as an end signal (CEL rule: `has(header) != has(body)`). A response block present with neither signal is now refused at construction time; previously it was admitted. Existing `RestDefinition` resources that have a `pageNumber` block with no end signal will fail reconciliation. The CRD field is kept optional in the schema to avoid breaking updates of stored objects, but the runtime guard enforces the rule and the generator emits a `PageNumberWithoutEndSignal` warning.
**Required action:** add a `response.header` or `response.body` end-signal to any `pageNumber` verb declaration that lacks one.
**pageNumber: short-page rule removed — walk now stops only on a declared signal** (#1244)

[full note](notes/oasgen-provider.md)

---

### [krateo-platformops/portal 1.8.288](https://github.com/krateo-platformops/portal/releases/tag/1.8.288) — 2026-12-08

The onboarding flow gains step 3 (`?step=sandbox`), implementing the full sandbox run and approve gate:
- **Run** creates the `run-<blueprint>` ConfigMap in the sandbox namespace as the calling user. Phase is derived from the request, the runner Job, and `krateo-system/blueprint-rollout` (queued → running → done → expired). A failed run surfaces its recorded reason.
- Viewers who are not approvers see Run disabled with an explanation.

[full note](notes/portal.md)

---

### [krateo-platformops/authn 0.63.0](https://github.com/krateo-platformops/authn/releases/tag/0.63.0) — 2026-12-08

`OIDCConfig` gains a `spec.listed` boolean (CRD default `true`; a missing field reads as `true`). Set it to `false` to hide a config from the `GET /strategies` discovery endpoint and its step-up advertisement, while keeping `/oidc/login` and `/oidc/stepup` fully functional for that config by name. This is not a security control — it only affects discoverability.
The validator that guards `retracted-versions.yaml` now:
- rejects a `use` value that matches a retracted version

[full note](notes/authn.md)

---

### [krateo-platformops/observability 3.1.163](https://github.com/krateo-platformops/observability/releases/tag/3.1.163) — 2026-12-08

The SLO dashboard now opens with a full-width markdown tile that directs operators to the portal's **Observability > SLOs tab** (available in portal 1.8.281 and later, visible to platform admins). That tab is the primary SLO view; the HyperDX dashboard remains the operators' deep-dive tool.
The 12 existing SLI tiles are unchanged in content; their `y` positions each shift by +3 to accommodate the new tile. The dashboard's `slo` and `cmp` tags are a stable contract that the portal uses to locate it.
`docs/SLO.md` and `ops/slo-alert/README.md` are updated to reflect that the dashboard is chart-provisioned (13 tiles) and the portal tab is live, not future work. Tests that counted 12 tiles now count 13 and assert the first tile is the markdown type.

[full note](notes/observability.md)

---

### [krateo-platformops/frontend 1.8.190](https://github.com/krateo-platformops/frontend/releases/tag/1.8.190) — 2026-12-08

Fields whose options depend on another field now give clearer feedback at every stage:
- **Placeholder** tells the user what to pick in the parent field before this one is usable.
- **Inline loading state** appears inside the field itself while its options are fetched, rather than replacing the whole form area.

[full note](notes/frontend.md)

---

### [krateo-platformops/observability 3.1.162](https://github.com/krateo-platformops/observability/releases/tag/3.1.162) — 2026-12-08

**Bug fix:** `auditScoping.verb` now defaults to `list` instead of `get`. The portal's audit pages use the `list` verb to gate access, so the previous default (`get`) meant a caller needed two separate grants to use both the portal pages and the `/audit` endpoint. With this fix, one `list auditrecords.audit.krateo.io` grant covers both. No image change — Helm chart and schema update only.

[full note](notes/observability.md)

---

### [krateo-platformops/oasgen-provider 1.13.0](https://github.com/krateo-platformops/oasgen-provider/releases/tag/1.13.0) — 2026-12-08

**findby envelope resolution now considers declared identifiers (issue 1223)**
A findby whose 200 response was a single object wrapping exactly one array was always unwrapped to that array's items — even when the wrapper object itself carried every declared identifier. This caused an envelope like `{id, name, tags:[...]}` to be treated as a list of tag strings, nothing matched, and the reconciler created duplicates.
The rule is now: if the wrapper carries all declared identifiers (and at least one is declared), the wrapper is the item. If its single array holds objects but the wrapper does not carry the identifiers, the array is unwrapped as before. Two or more arrays still produce the existing `ErrAmbiguousCollection` error. The same logic applies in both the generator (`unwrapFindByItems`) and the reconcile-time runtime (`ExtractItemsFromResponse`), which now takes the declared identifier fields as a parameter.

[full note](notes/oasgen-provider.md)

---

### [krateo-platformops/observability 3.1.161](https://github.com/krateo-platformops/observability/releases/tag/3.1.161) — 2026-12-08

**`rbacScoping.enabled` now defaults to `true`.**  Previously the default left every signed-in user's notification stream carrying events from every namespace. The chart now enables RBAC event scoping by default, adds the `-event-scoping` ClusterRole and binding to the default render, and gates `/audit` on a new `auditScoping` permission (`get auditrecords.audit.krateo.io`). Cluster-wide admins continue to pass; a tenant reads a namespace's audit rows only after a RoleBinding is granted there. The permission fails closed.
To preserve the old open behaviour set `rbacScoping.enabled: false` in your values. Setting all three scoping keys to `null` falls back to sharing the events permission for `/audit` (see sse-proxy#29). No image change.
Shared workflow pins bumped from 3.10.1 to 3.10.2 (`2be040f`). Interfaces are unchanged.

[full note](notes/observability.md)

---

### [krateo-platformops/portal 1.8.287](https://github.com/krateo-platformops/portal/releases/tag/1.8.287) — 2026-12-08

The portal now surfaces alerts for three `CompositionDefinition` failure reasons added in core-provider 2.13.164:
- **`ChartDigestNotEnforceable`** — shown for both owner and follower blueprints. The alert title was corrected: for a follower, the controller keeps running and may still enforce pins, so the title now reads "This blueprint can't be offered: its chart pin can't be enforced" rather than implying the controller has stopped.
- **`ManagementPolicyInvalid`** — the reconciler keeps running but acts in observe-only mode, so the title now reads "Changes to this blueprint aren't applied: its management policy can't be read" instead of the previously over-stated "is not being reconciled".

[full note](notes/portal.md)

---

### [krateo-platformops/core-provider 2.13.166](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.166) — 2026-12-08

`krateoEval` in the composition-dynamic-controller now classifies child health by reading `conditions.IsTerminalReadyReason` (failed) and `IsDeliberateReadyReason` (healthy) from plumbing's shared reason tables (`plumbingTableClass`) instead of one switch arm per reason. Output is identical across all 156 reason/status combinations; the only arms kept explicitly are those where plumbing's table differs (`Unavailable`, `ChildrenForbidden` at False, `ZeroEviction`). `DispatchedButNotObserved` was removed from the table in plumbing v1.135.0 and is handled accordingly.
`go/composition-dynamic-controller` bumps plumbing `v1.134.0 → v1.136.0`; `core-provider` and `chart-inspector` remain on v1.134.0.
Picks up unstructured-runtime fix #184: a status write is now refused (returning `ErrStatusConflict`) when the live object's generation differs from the generation the write was based on. `core-provider` itself does not import unstructured-runtime directly.

[full note](notes/core-provider.md)

---

### [krateo-platformops/nightly-review 0.2.11](https://github.com/krateo-platformops/nightly-review/releases/tag/0.2.11) — 2026-12-08

- **Drift check: `krateo-portal-rollup` now has a destination.** The installer pinned this new component but the drift check had no mapping for it, causing failures on every run. It is now mapped to `krateo-platformops/observability` (`charts/krateo-portal-rollup`).
- **Drift check: `access-requests-page` now has a destination.** Same issue — newly pinned component with no destination mapping. Mapped to `krateo-platformops/portal` with `pathPrefix docs`, matching other page charts.
- **Drift check: `agentiko-mcp-server` now has a destination.** The installer pins this component from `oci://ghcr.io/krateo-agentiko/charts`; it is now mapped to `krateo-agentiko/agentiko-mcp-server`.

[full note](notes/nightly-review.md)

---

### [krateo-platformops/unstructured-runtime v1.50.1](https://github.com/krateo-platformops/unstructured-runtime/releases/tag/v1.50.1) — 2026-12-08

- **Status write stale-generation guard** (`pkg/tools/tools.go`): `PatchStatusConditions` could overwrite a newer reconcile pass's `Ready` condition with a stale one. When a conflict occurred, the retry re-merged conditions onto the freshly read object without checking whether the generation had advanced — so a `Ready` computed for generation N could land on an object already at generation N+1 while `observedGeneration` remained N+1. Every attempt (including the first) now aborts with `ErrStatusConflict` unless the live `metadata.generation` matches the generation the write was computed from, and the live `observedGeneration` has not moved beyond `max(el.generation, opts.ObservedGeneration)`. The next reconcile pass then judges the new spec cleanly. Closes #184.

[full note](notes/unstructured-runtime.md)

---

### [krateo-platformops/oasgen-provider 1.12.0](https://github.com/krateo-platformops/oasgen-provider/releases/tag/1.12.0) — 2026-12-08

Two generator checks are stricter in this release. Existing definitions that generated cleanly may now produce warnings.
- **`findby` as recovery route requires positive identity evidence.** Previously a `findby` that bound a spec field not carried by any update body was inferred as a recovery route. It now qualifies only when it can also recognise the object by a declared identifier (via `matchability()` + a carriage check under the `findby`'s own `identifiersMatchPolicy`). A sort or filter parameter no longer satisfies this. (#1222)
- **`dependentLookup` path validated against its own document.** The comment in `types.go` claimed this check existed; it did not. `ValidateLookupPaths` now warns (does not refuse) when a lookup's path or method is absent from the lookup's own document. A lookup that declares `oasPath` but has no registered document-set override is now a hard error rather than a silent fallback to the default document. (#1220)

[full note](notes/oasgen-provider.md)

---

### [krateo-platformops/observability 3.1.160](https://github.com/krateo-platformops/observability/releases/tag/3.1.160) — 2026-12-08

- **Paused CompositionDefinitions no longer fire definition alerts** (0.1.93). The three alerts `sre-krateo-definition-not-ready`, `-stuck-converging`, and `-converging-too-long` now exclude rows whose conditions carry a pause witness: `Synced/False/ReconcilePaused` (core-provider ≤ 2.13.163) or `Ready/Unknown/ReconcilePaused` (core-provider ≥ 2.13.164 when a spec change is pending). The witness token `%NOT_PAUSED%` is defined once in `default-alerts.yaml` and referenced in all three alert `where` clauses.
  Known edge case: `converging-too-long` reads Ready's original `lastTransitionTime`, so a definition paused while still Creating can fire on the first unpaused pull if it has exceeded the bound.
- **`values.schema.json` corrected for clickstack 3.8.0** (0.1.94). The schema previously declared `clickstack.clickhouse.image`, `.persistence`, and `.resources`; clickstack 3.8.0 rejects all three at render time, meaning a values file could pass schema validation and then fail `helm template`. Those keys are removed. The keys that 3.8.0 actually reads are now declared: `clickhouse.cluster.spec.dataVolumeClaimSpec.resources.requests.storage`, `containerTemplate.resources`, `containerTemplate.image.tag`, and `clickstack.clickstack.deployment.readinessProbe`. The deprecated `clickstack.hyperdx.deployment` key remains, as 3.8.0 still reads it.

[full note](notes/observability.md)

---

### [krateo-platformops/frontend 1.8.189](https://github.com/krateo-platformops/frontend/releases/tag/1.8.189) — 2026-12-08

Fields that previously fell back to a raw JSON box now get purpose-built controls:
- **Chip input** — string and number lists; each chip is validated against the item schema before it is added.
- **Object grid** — arrays of objects with up to four scalar fields rendered as an editable table.

[full note](notes/frontend.md)

---

### [krateo-platformops/core-provider 2.13.165](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.165) — 2026-12-08

**CDC RBAC admission policies now match the dedicated controller's real ServiceAccount** (#875)
The admission policies required a ServiceAccount named `<resource>-v<version>-controller`, but a dedicated controller's ServiceAccount is actually rendered as `<resource>-<apiVersion>` (e.g. `fireworksapps-v1-0-0`) — no `-controller` suffix. Only the Deployment carries that suffix. As a result, the policies bounded only pooled controllers, not dedicated ones.
The policy's version expression now uses `deploy.CompositionVersionExpr` (the same discriminator `danglingrbac.go` already uses), so `modelconfigs-v1alpha2` and similar resources remain correctly excluded. `deploy.ControllerServiceAccount` renders the ServiceAccount name through `createRBACResources`, matching what the chart deploys. Associated docs (`values.yaml`, `docs/configuration.md`, `rbac-grant-contract.md`) corrected. Test added.

[full note](notes/core-provider.md)

---

### [krateo-platformops/core-provider 2.13.164](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.164) — 2026-12-08

`CompositionDefinition` gains an optional `spec.chart.digest` field (OCI-only, `sha256:<64 hex chars>`, CRD-validated). When set, every chart-fetch site — `ChartFromSpec`, `chartfs.ForSpec`, the composition controller's three Helm `ActionConfigs`, and chart-inspector — fetches by that digest and refuses if it cannot honour the pin. There is no fallback to a version fetch.
**New Ready/ControllerActive conditions introduced by this feature:**
- `Ready=False/ChartDigestNotEnforceable` — the rolled-out controller for the current image has not announced `chart-digest` capability after the grace period, or a follower is pinned differently from its owner.

[full note](notes/core-provider.md)

---

### [krateo-platformops/identity-lifecycle 0.7.4](https://github.com/krateo-platformops/identity-lifecycle/releases/tag/0.7.4) — 2026-12-07

A new `Revoked` decision value is available on `spec.decision`. An `Enabled` agent client can now be revoked by a decider; the controller sets the underlying KOG CR's `enabled=false`, confirms the change, and moves the phase to `Revoked`. A CR that is manually re-enabled in Keycloak while `Revoked` is disabled again on the next reconcile.
- `decidedBy`/`decidedAt` are preserved from the original approval; `revokedBy`/`revokedAt` record who revoked and when.
- `Revoked` is a terminal phase — no further transitions are allowed.

[full note](notes/identity-lifecycle.md)

---

### [krateo-platformops/identity-lifecycle 0.7.3](https://github.com/krateo-platformops/identity-lifecycle/releases/tag/0.7.3) — 2026-12-07

- **agentclientrequest start gate is now safe to retry after a partial start.** Previously, if `startControllers` registered the `agentclientrequest` controller but then failed on a subsequent step (adding the cache or the filer to the manager), a retry attempt would try to register the same controller name again — which controller-runtime refuses. This left the filer permanently unstarted. The startup sequence is now structured so that each completed step (cache creation, controller registration, cache addition) is recorded and skipped on retry, and the cache is created before the non-repeatable registration step. (#73, fixes #72)

[full note](notes/identity-lifecycle.md)

---

### [krateo-platformops/identity-lifecycle 0.7.2](https://github.com/krateo-platformops/identity-lifecycle/releases/tag/0.7.2) — 2026-12-07

The Helm chart now verifies that the `keycloakclientenablements.keycloak.ogen.krateo.io` CRD (v1) is served before rendering. Installs that do not have the KOG CRD present will fail at render time unless `agentClientRequests.kog.crdVerified=true` is set in values. Set that flag for clusterless or test environments where the CRD is intentionally absent.
**agentclientrequests controller — KOG CRD handling reworked** (`#68`)
Previously the manager could block or become unstable while waiting for the `KeycloakClientEnablement` kind to become available. The kind is no longer registered in the manager's `ByObject` cache or `Owns()` at startup. Instead, a leader-only gate polls the RESTMapper every 30 s; on each miss it logs an `ERROR` and retries. Once the CRD is served, the gate adds the namespaced cache, the controller, and the filer to the running manager. This means the manager starts cleanly regardless of whether the KOG CRD is installed, and recovers automatically when it appears.

[full note](notes/identity-lifecycle.md)

---

### [krateo-platformops/identity-lifecycle 0.7.1](https://github.com/krateo-platformops/identity-lifecycle/releases/tag/0.7.1) — 2026-12-07

- **Deciders Role now covers Tabs and Inputs widgets**: the `deciders` ClusterRole has been extended to grant `get`/`list`/`watch` on `tabs` and `inputs` resources in the same widgets rule as other widget kinds. This is required because the access-requests page includes Tabs and Inputs widgets when agent clients are enabled, and without these permissions deciders could not read those resources.
Helm chart templates and RBAC tests updated accordingly; no manual steps required on upgrade.

[full note](notes/identity-lifecycle.md)

---

### [krateo-platformops/identity-lifecycle 0.7.0](https://github.com/krateo-platformops/identity-lifecycle/releases/tag/0.7.0) — 2026-12-07

A new `AgentClientRequest` custom resource and controller let a decider approve or reject self-registered MCP (agent) clients before they are enabled in Keycloak.
**How it works:**
- One `AgentClientRequest` is created per anonymous, never-touched client registration, identified via the `AgentRegistrationCleanup` predicate (shared as `idp.Snapshot`).

[full note](notes/identity-lifecycle.md)

---

### [krateo-platformops/identity-lifecycle 0.6.5](https://github.com/krateo-platformops/identity-lifecycle/releases/tag/0.6.5) — 2026-12-07

- **Deciders can now read the access-requests portal page.** The `identity-lifecycle-deciders` Role gains `get/list/watch` on the page's widget resources (`flexes`, `pageheaders`, `cards`, `tables`, `paragraphs`, `buttons`) and `get` on `restactions` in the requests' namespace. `accessRequest.deciders` remains the single source of truth for who decides and who sees the page — the portal page chart creates no RBAC of its own.
- E2E suite extended with audience and delegation-chain coverage: the bridge's `/delegate` calls now require an explicit audience (`krateo-agent-gateway.krateo-system`); passing `audience=agentiko` returns `400 InvalidTarget`. Chaining tests verify `SubjectAudienceNotAllowed` when a bridge re-offers a delegated token as a subject, `DelegationTooDeep` at depth 1, and correct exchange at depth 2. The tenant policy wait is now bounded and reports status on timeout. Test inputs (`BRIDGE_RENDERED`, `AUTHN_VERSION`, `TENANT_POLICY`, etc.) are documented in the script header.
- E2E retry logic tightened: `/delegate` polling now stops at the first non-`403 NoMapping` answer; prior code could overwrite a successfully issued token by retrying past a real response.

[full note](notes/identity-lifecycle.md)

---

### [krateo-platformops/oasgen-provider 1.11.0](https://github.com/krateo-platformops/oasgen-provider/releases/tag/1.11.0) — 2026-12-07

**rdc: dispatch re-invocation on status-write failure** — when a create dispatch succeeded but the subsequent `SetConditions(Creating)` call failed, the controller returned `Requested: false`, causing the runtime to treat the create as failed and retry a non-idempotent dispatch. The dispatch is now routed through `createReachedTheVendor`, matching the behaviour of the `UpdateStatus` path.
**rdc: orphaned resource detection after a lost status write** — when a create reached the vendor and the status write then failed, the log and event previously said the next observe would repopulate status. For resource kinds whose get/findby address is built from a status field, no repopulation is possible: the next observe cannot construct its request. The controller now detects when there is no recovery route and reports the external resource as **ORPHANED**, telling the operator to reconcile or delete it at the vendor manually.
**oasgen: spurious warning on status-mapped path parameters that are also spec properties** — an explicit `inPath` mapping from status is skipped at runtime when the source field is absent, after which the path parameter falls back to the ordinary spec-first fill. Because this case is recoverable, the warning is now suppressed when the mapped parameter also exists as a spec property. A mapped parameter with no spec property still warns.

[full note](notes/oasgen-provider.md)

---

### [krateo-platformops/identity-lifecycle 0.6.4](https://github.com/krateo-platformops/identity-lifecycle/releases/tag/0.6.4) — 2026-12-07

**Chart: `accessRequest.deciders` default was bound to a nonexistent group.**
Since 0.6.3 the chart renders a `Role` and `RoleBinding` from `accessRequest.deciders`. The previous default referenced `platform-admins`, which no longer exists in Krateo realm baselines (the current baseline carries `admins`, `devs`, `sre`, and `tenants`). The default is now `[admins]`. If you were relying on the old default, update your values to name a group that exists in your realm baseline.
The chart check script and README have been updated to reflect the new default. A test covering the deciders RBAC rendering was added.

[full note](notes/identity-lifecycle.md)

---

### [krateo-platformops/frontend 1.8.170](https://github.com/krateo-platformops/frontend/releases/tag/1.8.170) — 2026-12-02

Step labels in the run timeline (Agentiko) are now driven by ICU messages in the catalog (`en.json`) rather than hardcoded English strings. Each of the 49 tools has its own message entry, with object names and counts as named parameters and proper ICU plural handling. Fold labels and fallback phrases (e.g. "a pod", "a release") are catalog messages as well.
A regression fixture capturing 580 distinct label inputs across all tools was added to hold English output byte-for-byte.
**Files changed:** `stepLabels.ts`, `runSteps.ts`, `en.json`, new fixture and corpus test.

[full note](notes/frontend.md)

---

### [krateo-platformops/frontend 1.8.169](https://github.com/krateo-platformops/frontend/releases/tag/1.8.169) — 2026-12-02

Page lint problems are now expressed as `{ code, params }` data rather than English strings, and the portal resolves them through `pageLintDiagnostics.ts` into the viewer's language using the i18n catalog. The gate and the agent continue to receive the same English-rendered messages via `pageProblemEnglish`, so builder-side behaviour is unchanged. `problemDiagnostics` is attached to the page preview payload and the surface prefers it when present. A new test pins the English rendering of every code so the two paths stay in sync.
**Files changed:** `pageLint.ts`, `pageLintDiagnostics.ts` (new), `pageLintDiagnostics.test.ts` (new), `previewBus.ts`, `previewPageV2.ts`, `previewSandbox.ts`, `previewSurface.tsx`, `ui/src/i18n/en.json`.

[full note](notes/frontend.md)

---

### [krateo-platformops/portal 1.8.267](https://github.com/krateo-platformops/portal/releases/tag/1.8.267) — 2026-12-02

When core-provider detects that a CompositionDefinition's schema contains a `number|string` field and sets `NumberOrStringPolicyChecked` to `TypeCheckFailed` (False), the blueprint detail page now surfaces a warning under the blueprint header. The warning includes the condition message verbatim and the note "Writes of this kind can be refused until the chart's schema is fixed." This does not affect the blueprint's Ready status.
Conditions of `Checked`, `NotChecked`, or the absence of the condition (older core-provider) show nothing — no floor condition is required.
Requires **core-provider 2.13.157** or later for the warning to appear.

[full note](notes/portal.md)

---

### [krateo-platformops/frontend 1.8.168](https://github.com/krateo-platformops/frontend/releases/tag/1.8.168) — 2026-12-02

Blueprint lint output for the chart identity, descriptor, names, graph block, empty-image, values-schema, and size/missing-file checks is now surfaced as structured diagnostics (`blueprint.lint.*`) rather than raw strings. Lines that originate from other modules (own-definition, architecture parser, chart-name rules) are passed through verbatim.
`lintBlueprintDraft` is the English-language rendering of those diagnostics.
A test for the catch-all line and its English view was also added.

[full note](notes/frontend.md)

---

### [krateo-platformops/core-provider 2.13.157](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.157) — 2026-12-02

A `values.schema.json` field typed as `{number, string}` is now enforced at admission time rather than silently accepted as any value. For each CRD version, core-provider generates a `ValidatingAdmissionPolicy` and binding (failure policy: Fail) that rejects values that are neither a number nor a string. The policy is reported on the `CompositionDefinition` via a new `NumberOrStringPolicyChecked` condition.
**Gaps reported, not silently skipped:**
- Fields whose names require CEL escaping (`my-key`, `a__b`, `in`, etc.) cannot be addressed in a VAP rule and are skipped; the `NumberOrStringPolicyChecked` message names each one.

[full note](notes/core-provider.md)

---

### [krateo-platformops/provider-runtime v1.28.0](https://github.com/krateo-platformops/provider-runtime/releases/tag/v1.28.0) — 2026-12-02

The reconciler now writes the qualified finalizer name `managedresource.krateo.io/finalizer` as the canonical form. On a live reconcile pass it replaces the old name `finalizer.managedresource.krateo.io` in-place, in a single `Update` that leaves all other fields unchanged. A deleting object is never touched by this swap. Removal continues to strip both names, so old and new controllers remain interoperable during a rollout.
**Prerequisite:** consumers must be on v1.27.0 or later (which added recognition of the qualified name) before upgrading to v1.28.0, so the swap does not cause a reconcile loop on a mixed cluster.
- `pkg/reconciler/reconciler.go` — live pass writes `managedresource.krateo.io/finalizer`; swaps the old name for the new one when both or only the old one is present.

[full note](notes/provider-runtime.md)

---

### [krateo-platformops/portal 1.8.266](https://github.com/krateo-platformops/portal/releases/tag/1.8.266) — 2026-12-02

Each chart that declares a `core-provider >= 2.13.156` floor requirement now also carries a human-readable reason annotation (`krateo.io/requires-core-provider-reason`). The installer prints this reason verbatim when the floor is violated, so operators see a clear explanation instead of a bare version constraint.
Charts updated: `blueprints-page`, `clusters-page`, `dashboard-page`, `marketplace-page`, and the umbrella `portal` chart. The `clusters-page` reason specifically notes its dependency on `status.projectedCredentials` and `SeedOwnership`.

[full note](notes/portal.md)

---

### [krateo-platformops/observability 3.1.140](https://github.com/krateo-platformops/observability/releases/tag/3.1.140) — 2026-12-02

**`sre-rbac-denied-burst` now counts only user-driven denials.** Previously the alert fired on snowplow's own background warm-up and identity-refresh requests, which legitimately lack access and are not actionable. A `work_origin = 'customer'` filter restricts the match to customer-originated requests. Over a 7-day window, all 407 previously-matched lines were background traffic — no customer denials were being surfaced.
The attempted addition of a companion `sre-snowplow-sa-denied` alert (tracking 403s via `sa_dial = true`) was withdrawn after the snowplow owner confirmed `sa_dial` indicates endpoint provenance, not who was denied. All related tests, count pins, docs, and render-claim entries were removed.
Both alerts remain at the extended tier; the default render is unchanged from 0.1.74.

[full note](notes/observability.md)

---

### [krateo-platformops/core-provider 2.13.156](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.156) — 2026-12-01

**`spec.chart.credentials.pullSecretRef` — chart credentials from a pull secret** (#765)
A `CompositionDefinition` can now draw its chart registry credential from a `kubernetes.io/dockerconfigjson` pull secret instead of `username`/`passwordRef`, so charts and images can share one Secret. The new field (`pullSecretRef: {name, namespace}`) is mutually exclusive with `username`/`passwordRef`; a CEL rule rejects a definition carrying both.
- Only the auths entry that matches the chart's registry host is projected to the target; unrelated registries in the Secret do not travel.

[full note](notes/core-provider.md)

---

### [krateo-platformops/portal 1.8.265](https://github.com/krateo-platformops/portal/releases/tag/1.8.265) — 2026-12-01

**ProjectedCredentials support in Retire flow** (`core-provider >= 2.13.156` required)
core-provider 2.13.156 now projects chart credentials to targets for both `username+passwordRef` and `pullSecretRef` forms. As a result, the private-chart workaround (`privateChartRule`, `privateChartInstallNotice`, the cluster-detail private-chart row) has been removed. The Retire flow now reads the target's `ProjectedCredentials` condition:
- `Live` or `Unknown` — Retire is disabled; the portal lists the copied Secrets and blueprints by name (`Unknown` notes "as of the last check").

[full note](notes/portal.md)

---

### [krateo-platformops/identity-lifecycle 0.6.3](https://github.com/krateo-platformops/identity-lifecycle/releases/tag/0.6.3) — 2026-12-01

- **Chart: deciders could not approve access requests.** The `decided-by` policy restricts `spec.decision` to `accessRequest.deciders`, but no RBAC was granted to those subjects. Unless deciders held `cluster-admin`, they had no permission to patch `accessrequests` resources and could not approve. The chart now renders a `Role` (get/list/watch/patch/update on `accessrequests`) and a `RoleBinding` in the requests' namespace, bound to the subjects listed in `accessRequest.deciders`. Neither object is created when the list is empty.
- Two new optional fields in `values.yaml` drive the deciders RBAC. If `accessRequest.deciders` was previously empty or unset, no action is required.

[full note](notes/identity-lifecycle.md)

---

### [krateo-platformops/frontend 1.8.167](https://github.com/krateo-platformops/frontend/releases/tag/1.8.167) — 2026-12-01

Refusal chips and cancelled publish actions now carry their state in explicit fields (`refused`, `reason`, `cancelled: true`) rather than encoding it in prose prefixes. This affects:
- **`chartVerbs`** — previously distinguished refusals by a label prefix; now reads `chip.refused` / `chip.reason`.
- **`claimCheck`** — reads `chip.reason` directly instead of parsing the chip's text.

[full note](notes/frontend.md)

---

### [krateo-platformops/frontend 1.8.166](https://github.com/krateo-platformops/frontend/releases/tag/1.8.166) — 2026-12-01

The Controller Builder's lint problems are now represented as structured `Diagnostic[]` objects rather than plain English strings. `DraftProblemsAlert` renders them through `renderDiagnostic`, so problem messages in the Builder panel now respect the viewer's language setting.
The agent-facing path and the publish gate are unaffected: `lintHeldDraft` continues to return the English text those consumers expect. Blueprint chart-lint and gate-drift results are still carried as verbatim strings until that side of the builder is similarly structured.
The `draft-changed` broadcast gains an optional `problemDiagnostics` field alongside the existing `problems` field. No schema changes are required on the wire; receivers that do not read `problemDiagnostics` continue to work without modification.

[full note](notes/frontend.md)

---

### [krateo-platformops/oas-gitops 0.1.3](https://github.com/krateo-platformops/oas-gitops/releases/tag/0.1.3) — 2026-12-01

First public release of `krateo-oas-gitops`, an in-cluster GitOps pull reconciler that closes the Krateo API-Builder "merge PR → live kind" loop without out-of-band `kubectl apply`.
Every `INTERVAL_SECONDS` (default: 60 s) the reconciler:
1. Lists `apis/<kind>/` directories in `OAS_REPO@OAS_BRANCH` (default: `krateo-platformops/oas@main`).

[full note](notes/oas-gitops.md)

---

### [krateo-platformops/portal 1.8.81](https://github.com/krateo-platformops/portal/releases/tag/1.8.81) — 2026-10-21

**`acceptance.s6Probe` removed from `helm/portal`**
This key was read by nothing at 1.8.80 — no template, no script, no UI. The feature it once armed (a `/s6-probe` nav entry resolved via the `page:<slug>` convention) left the portal chart when every page moved to its own chart. The key, its schema entry, and its values block are all removed. No behaviour is lost; a deployer who had this set in production (it was present on krateo-057) can drop it without consequence.
**`namespace` now has `minLength: 1` in all fourteen page-chart schemas**

[full note](notes/portal.md)

---

### [krateo-platformops/installer 0.3.443](https://github.com/krateo-platformops/installer/releases/tag/0.3.443) — 2026-10-21

**`dataNamespace` removed from marketplace-page, incidents-page, and alerts-page blocks.**
All three page charts drop `dataNamespace` at 1.8.80, and their schemas now have `additionalProperties: false`. Any `values.yaml` or Installer CR that still sets `componentValues.marketplace-page.dataNamespace` (or the incidents/alerts equivalents) **will fail validation** after this upgrade rather than silently degrading. Remove the key before rolling.
The portal page-split is finished. The shell now owns 59 objects and 9 widget CRs; all 36 page roots live in 14 dedicated page charts. Ten new page components are added:

[full note](notes/installer.md)

---

### [krateo-platformops/portal 1.8.80](https://github.com/krateo-platformops/portal/releases/tag/1.8.80) — 2026-10-21

**Per-page chart split requires installer coordination.** Six more pages now live in separate Helm charts (`dashboard-page`, `compositions-page`, `blueprints-page`, `resources-page`, `search-page`, `portal-agents`). The installer must add the matching CompositionDefinition, CR, and pin for each new chart in the same roll as this portal bump; the bump prunes ~300 templates and those pages will not exist until the new components reconcile.
**`readerGroups` schema defaults removed from all 14 page charts.** Previously, a `default:` in `values.schema.json` silently re-applied the schema default over any group set through the installer's `componentValues`. The schema default is gone in every page chart; `values.yaml` still carries the chart default, which the schema lint permits. Groups set through `componentValues` will now take effect as intended.
**`dataNamespace` and `portalNamespace` removed as page chart values.** A page chart's release lives in the shell namespace, so `.Release.Namespace` already resolves to the portal namespace — no value needed. Remove these from any `componentValues` you set for page charts.

[full note](notes/portal.md)

---

### [krateo-platformops/installer 0.3.442](https://github.com/krateo-platformops/installer/releases/tag/0.3.442) — 2026-10-21

Three page components are pinned for the first time, splitting `/marketplace`, `/incidents`, and `/alerts` out of the portal chart into dedicated charts in their own namespaces:
| Component | Kind | Namespace |
|---|---|---|

[full note](notes/installer.md)

---

### [krateo-platformops/portal 1.8.79](https://github.com/krateo-platformops/portal/releases/tag/1.8.79) — 2026-10-21

Trial installs now show a countdown card at the top of the dashboard: "Trial: 5 days 2 hours left — Ends on …". The card turns orange in the final two days and red once the trial has ended. On non-trial installs the card is hidden automatically — no configuration required.
**How it works:**
- A new RESTAction (`restaction.tenant-trial`) reads a `tenant-trial` ConfigMap from the release namespace and computes remaining time on each request, so the display counts down live.

[full note](notes/portal.md)

---

### [krateo-platformops/portal 1.8.78](https://github.com/krateo-platformops/portal/releases/tag/1.8.78) — 2026-10-21

**Marketplace, incidents, and alerts pages have moved to three separate charts and namespaces.**
The pages that were previously rendered by `helm/portal` into a single namespace are now in:
| Chart | Namespace |

[full note](notes/portal.md)

---

### [krateo-platformops/installer 0.3.441](https://github.com/krateo-platformops/installer/releases/tag/0.3.441) — 2026-10-21

Bumps `frontend` and `frontend-crd` together. The CRD bump is a **roll-order dependency**, not optional: `frontend-crds` 1.8.9 adds the `ellipsis` and `footerNavigateTo` fields to the Listy CRD, which an upcoming portal tag requires. The CRD must be applied before that portal tag rolls; installing it now ensures a portal carrying those widgets does not arrive before the schema that accepts them.
Both fields are additive and optional; existing Listy CRs are unaffected. The `frontend` chart itself is a pure image bump — templates and `values.schema.json` are unchanged.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.440](https://github.com/krateo-platformops/installer/releases/tag/0.3.440) — 2026-10-21

- **snowplow + snowplow-crd pinned to 1.12.51** (was 1.12.50). This is a security fix: an access-filtered step with no stage filter was serving the raw service-account response instead of the refiltered result. 1.12.51 ensures access-filtered steps never leak unfiltered data. The chart delta is image-only (Chart.yaml version bump, no schema changes).
- **`OTEL_LOGS_ENABLED` is now settable on the Installer CR** (`componentValues.snowplow.env`). Previously the env schema was `additionalProperties: false` and did not declare this key, so any attempt to set it was rejected with a validation error. It is now declared as a `string` with enum `["true", "false"]` and no default, so the snowplow chart's own default of `"false"` remains in effect unless explicitly overridden. Setting it to `"true"` enables the server-authored audit trail (identity: `enduser.id`, `user.name`, `user.roles`) written to the dedicated `krateo_audit` pipeline added in otel-collector-daemonset 0.1.11 (shipped in 0.3.439).
- `chart/files/component-pins.yaml` — snowplow/snowplow-crd pin bumped to 1.12.51

[full note](notes/installer.md)

---

### [krateo-platformops/snowplow 1.12.51](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.51) — 2026-10-20

- **`userAccessFilter` with no stage filter served the raw service-account response** instead of the refiltered result on its fail-closed branches (missing UserInfo, unresolved `resourcesFrom`, denied single object). The refilter replaces `pig[key]` on those branches; the merge read the pre-refilter copy. Fixed by re-reading from `pig` after the refilter. (#759 / #762)
- **UAF stage errors now propagate correctly on missing SA endpoint or requester.** Both cases previously served an empty body with no stage error; since #561 that empty was persisted into the identity-bound widgets cell and `RAFullList`. (#760 / #774)
- **A null `resourcesFrom` element is now skipped silently**, matching `""`. A not-yet-dispatched or unreconciled CompositionDefinition (`[null]` resourcesFrom) was producing WARN + ERROR on every resolve (8,401 pairs over 7 days on one cluster) and, since #761, a stage error that prevented caching. The cached empty answer re-resolves automatically when the compdef gains `status.resource`. (#767 / #771)

[full note](notes/snowplow.md)

---

### [krateo-platformops/installer 0.3.439](https://github.com/krateo-platformops/installer/releases/tag/0.3.439) — 2026-10-20

`alert-provider` and `incident-controller-crd` were gated on `specialistAgents`, so on a portal-only cluster `alert-provider` never installed and Alert CRs sat with a null status — despite `alert-provider-crd` already being present. Both components are re-gated to `portal`.
`incident-agent` and `model-configs` are also removed from `alert-provider`'s dependency list. They serve the RCA/incident path only; syncing and delivering alerts needs neither. On a cluster that has the agent tier both remain installed; on a portal-only cluster the incident path degrades to "no verdict", which is the upstream maintainer's stated intended behaviour.
**Ordering side effect:** `alert-provider` no longer waits for `model-configs` to be Ready. On clusters that have the agent tier it may start before `model-configs`; a comparison that fires before `model-configs` exists returns "no verdict" and recovers once it does.

[full note](notes/installer.md)

---

### [krateo-platformops/observability 3.1.19](https://github.com/krateo-platformops/observability/releases/tag/3.1.19) — 2026-10-20

Audit records (produced by snowplow when `OTEL_LOGS_ENABLED` is set) now flow through their own OpenTelemetry pipeline and land in a separate ClickHouse table rather than sharing the main pod-log pipeline.
**What changed**
- A new `logs/audit` pipeline routes OTLP log input to a dedicated `clickhouse/audit` exporter that creates and writes the `krateo_audit` table.

[full note](notes/observability.md)

---

### [krateo-platformops/frontend 1.8.9](https://github.com/krateo-platformops/frontend/releases/tag/1.8.9) — 2026-10-20

Two new fields on the `Listy` widget, both aimed at reducing dense walls of text on composition-detail pages:
- **`footerNavigateTo`** — renders the card footer as a real navigable link to the specified route. Previously a footer that looked like a link could not receive keyboard focus or respond to Enter.
- **`itemTemplate.ellipsis`** — truncates each row's title and sub-line to one line, with the full text available in a tooltip. Incident titles (root-cause sentences) and event rows (full backend error strings) no longer overflow their cards.

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.438](https://github.com/krateo-platformops/installer/releases/tag/0.3.438) — 2026-10-20

**Portal devs group loses two ClusterRoles and two ClusterRoleBindings on upgrade.**
Helm will prune these four objects during the upgrade to portal + portal-agents 1.8.77:
- `devs-list-any-namespace-in-cluster` (ClusterRole + ClusterRoleBinding)

[full note](notes/installer.md)

---

### [krateo-platformops/portal 1.8.77](https://github.com/krateo-platformops/portal/releases/tag/1.8.77) — 2026-10-20

The `devs` persona previously carried two cluster-wide grants to satisfy portal reads:
- `devs-list-any-namespace-in-cluster` (namespace list for the project picker)
- `devs-get-list-any-customresourcedefinition-in-cluster` (CRD discovery for dashboard, events, global-search, and the blueprint create form)

[full note](notes/portal.md)

---

### [krateo-platformops/installer 0.3.437](https://github.com/krateo-platformops/installer/releases/tag/0.3.437) — 2026-10-20

Pins `frontend` and `frontend-crd` from 1.8.6 to 1.8.8 (skipping 1.8.7, which is included in the range).
The 1.8.8 image stops the Portal Builder from emitting a dead `tiers.common` field into every page set it publishes. The field appeared in install forms but nothing read it; this is the generator-side fix for portal#261 (the chart side shipped in portal 1.8.75/76). No chart templates or schema keys changed — only `appVersion` and the container image move.
Already-published page sets are unaffected and will not regenerate on this roll.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.436](https://github.com/krateo-platformops/installer/releases/tag/0.3.436) — 2026-10-20

Portal 1.8.75 introduced RBAC-discovered nav, which lists every namespace where the caller can list Flexes. For admin users, this included `previewSandbox.namespace` (`krateo-preview`), causing draft compositions from the Portal Builder's scratch space to appear as real sidebar entries. The fix (portal 1.8.76) excludes `previewSandbox.namespace` from the namespace fan-out before discovery runs.
Blast radius was admin-only. Regular users and `system:authenticated` were unaffected.
**Correction to 0.3.435 release notes:** the "byte-identical to 1.8.74 — 43 items, 37 refs" claim in the 0.3.435 pin was wrong. It was computed against a hand-built namespace list that omitted `krateo-preview`'s 12 Flexes. History is not rewritten; this note is the correction.

[full note](notes/installer.md)

---

### [krateo-platformops/portal 1.8.76](https://github.com/krateo-platformops/portal/releases/tag/1.8.76) — 2026-10-20

**Preview sandbox pages appeared in the sidebar for admins** (regression in 1.8.75, confirmed live on krateo-057). Navigation discovery lists every namespace where the caller may list `Flex` resources; for admins that included `previewSandbox.namespace`, so ten draft/orphaned page CRs from `krateo-preview` became real sidebar entries. Seven of them shared the label "Event sites", making the pollution visible. Non-admin users were not affected. The fix excludes `previewSandbox.namespace` from the namespace iterator before it fans out, so the sandbox never costs a request. A new test (`the preview sandbox is never listed` in `test-ra-input-gates`) is fixtured on the exact duplicate-label data that was live and confirmed to fail against the pre-fix template.
A comment in the 1.8.75 sidebar-nav template cited the wrong function when explaining what authorises the `pages` discovery step. The citation pointed to `bearerAppendForStage`, which lost the nil-ref case in #292. What actually carries the authorisation is `resolveStageEndpoint`: a nil ref resolves to the caller's `<user>-clientconfig` (their k8s credential), and the apiserver evaluates that user. The comment now cites and quotes the correct doc. No template output changed (590 of 592 rendered objects are byte-identical across the two commits; the 2 that differ are `randAlphaNum` secrets that re-roll on every `helm template` run).
- `helm/portal/templates/restaction.sidebar-nav.yaml` — sandbox exclusion filter + corrected authorisation comment

[full note](notes/portal.md)

---

### [krateo-platformops/installer 0.3.435](https://github.com/krateo-platformops/installer/releases/tag/0.3.435) — 2026-10-20

- Pins portal and portal-agents from 1.8.74 to 1.8.75.
  Key changes in 1.8.75:
  - **Sidebar nav now discovers namespaces from the caller's RBAC** rather than reading them from chart values. The `tiers` model is removed from both portal and portal-agents charts.

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.8.8](https://github.com/krateo-platformops/frontend/releases/tag/1.8.8) — 2026-10-20

**Page sets no longer carry a `tiers` namespace knob.**
Previously, every page set published by the Portal Builder included a `_tiers.tpl` partial, a `{{ include "page.tierNamespace" ... }}` call in each CR's `metadata.namespace`, and a `tiers.common` property in `values.schema.json`. That property propagated through core-provider into the CRD, so it appeared as a field in the page set's install form — asking deployers to supply a namespace they had already chosen via `__composition_namespace__`.
The knob was redundant: a page set is installed by a composition, so `.Release.Namespace` is already the deployer's chosen namespace. The portal sidebar now discovers the namespaces it may read page roots in (portal#261), so nothing needs to be told where a page set's pages landed.

[full note](notes/frontend.md)

---

### [krateo-platformops/portal 1.8.75](https://github.com/krateo-platformops/portal/releases/tag/1.8.75) — 2026-10-20

**`Values.tiers.{common,tenant,admin}` and the `portal.tierNamespace` helper are removed** from both the `portal` and `portal-agents` charts. If your `values.yaml` sets any of these keys, remove them before upgrading — they are no longer read and will produce no effect (and no error, so silent misconfiguration is the risk). The sidebar no longer needs them; see below.
---
`restaction.sidebar-nav` no longer depends on deployer-supplied namespace lists. It now:

[full note](notes/portal.md)

---

### [krateo-platformops/installer 0.3.434](https://github.com/krateo-platformops/installer/releases/tag/0.3.434) — 2026-10-19

- **core-provider + core-provider-crds 2.13.25 → 2.13.26** — fixes a stale RBAC binding window with no upper bound. When an umbrella dependency gate withdraws a CR (as the installer's own dependency gate does), the derived RBAC resource (`<release>-krateo-rbac`) could remain stale indefinitely because the repair path only ran from a composition's own Observe cycle. 2.13.26 re-subjects the derived RBAC in the same operation that retires the per-version controller ServiceAccount, closing the unbounded window. The chart files themselves are unchanged; all behavioural fixes are in the images.

[full note](notes/installer.md)

---

### [krateo-platformops/oasgen-provider 0.32.0](https://github.com/krateo-platformops/oasgen-provider/releases/tag/0.32.0) — 2026-10-19

**Path-item-level parameters are now read.** OAS allows a path item to declare `parameters` shared by all its operations; previously these were invisible. A required parameter declared only at path-item level never became a CRD spec field, leaving the generated kind unable to build its own URL.
The fix is correct but changes generated CRDs for any RestDefinition whose document uses path-item parameters. Keycloak declares them on 273 of 274 paths (555 parameters); PagerDuty on 7. GitHub, Jira and SonarQube declare none.
- **Optional** path-item parameters added to a spec: benign.

[full note](notes/oasgen-provider.md)

---

### [krateo-platformops/frontend 1.8.7](https://github.com/krateo-platformops/frontend/releases/tag/1.8.7) — 2026-10-19

**Chrome widgets no longer bleed page route params into their cache keys** (`fix #777`)
Widgets mounted in the Shell (header context, tenant chip, project select) sit above the router outlet. React Router made the current page's route params and query string visible to them, causing snowplow's L1 cache to treat each page navigation as a distinct cache cell — even though the request body was byte-identical. This produced 74 unnecessary `/call` declines over 7 days (33 % of all logged declines). Shell now marks its top-level `WidgetRenderer` as chrome, which scopes it to only the route inputs owned at or above the root layout (none). Page widgets are unaffected: their cache keys are byte-identical before and after.
**`useWidgetQuery` accepts caller-supplied extras**

[full note](notes/frontend.md)

---

### [krateo-platformops/core-provider 2.13.26](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.26) — 2026-10-19

**RBAC binding subjects become stale when a composition's controller identity rotates** — on every composition version bump the controller ServiceAccount is replaced, but the derived `<release>-krateo-rbac` ClusterRoleBinding still names the retired one. The binding grants nothing and logs nothing; the first symptom is "could not get information about the resource: \<kind\>", which reads as a missing CRD. The fix re-subjects every affected binding at the point where the old controller is actually retired (the deployment reconcile that replaces it), so the stale subject is corrected in the same reconcile that creates it rather than waiting for a later Observe cycle. The 2.13.24/2.13.25 path via `cdc` Observe still runs as a fallback but is no longer the primary repair.
No chart change is required — core-provider already holds the necessary RBAC verbs cluster-wide.
The end-to-end test for the `#66` JSON Patch fix (`TestE2E_PolicyDoesNotDenyQuantityStrings`) had two silent faults that prevented it from ever reproducing the defect it claims:

[full note](notes/core-provider.md)

---

### [krateo-platformops/oasgen-provider 0.31.0](https://github.com/krateo-platformops/oasgen-provider/releases/tag/0.31.0) — 2026-10-19

A `verbsDescription` entry can now carry its own `spec.oasPath`, routing that verb's lookups to a different OpenAPI document than the resource default. The feature was previously blocked by an admission guard that has been removed.
**Single-document resources are unaffected.** Generated CRDs are byte-identical; no action is required.
If you use per-verb `oasPath`, re-read the generated Configuration CRD before upgrading any Configuration CR against it. A `query.<action>.<param>` entry's default value and `required` flag now come from that action's own document. Previously, the field-level resolution (whichever document answered first) was stamped onto every action — meaning a verb could silently receive the wrong default or omit a required field.

[full note](notes/oasgen-provider.md)

---

### [krateo-platformops/installer 0.3.433](https://github.com/krateo-platformops/installer/releases/tag/0.3.433) — 2026-10-19

Pins portal and portal-agents from 1.8.73 to 1.8.74.
The functional change is in `flowchart.composition-detail-architecture.yaml`: the `widgetDataTemplate` jq gains a `names` key carrying every composition instance's full real name, and a `version` key (`apiVersion // ""`). Previously, the display name was the only form stored — with the composition prefix elided and a range compressed to `first … last` — so hover tooltips on the FlowChart card could only repeat the truncated label. Instance names are now disclosed on hover and keyboard focus.
**Prerequisite already satisfied by 0.3.432:** frontend-crd 1.8.6 must be live before this pin takes effect. The FlowChart CRD in earlier versions lacks an `x-kubernetes-preserve-unknown-fields` covering `widgetData.data.items`; against a 1.8.4 CRD the apiserver silently prunes `names` with no error or event, leaving tooltips truncated with no diagnostic signal.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.432](https://github.com/krateo-platformops/installer/releases/tag/0.3.432) — 2026-10-19

`frontend-crd 1.8.6` adds two new CRD fields (`FlowChart.widgetData.data.items.names` and `Steps.reviewCurrent`). If the CRD is not updated first, the `names` key will be silently pruned with no error or event, because no `x-kubernetes-preserve-unknown-fields` covers that path.
Fixes a silent namespace-drop on keep-warm calls. The expression `[.compdef.status.resource]` evaluated to `[null]` when compdef had not been dispatched; snowplow failed closed on the null element, dropped every namespace, and the empty-list fallback restored the pre-userAccessFilter behaviour. Changed to `[.compdef.status.resource // empty]`. This also prevents forms staying permanently COLD when any compdef is unready (snowplow 1.12.50 makes an unresolved `resourcesFrom` a never-cached stage error).
Two Topology fixes: graph cards were clipped, and node names shortened server-side showed the short form again in the tooltip. Also carries the 1.8.5 changes (list rows open with their fields, review shows YAML, wizard follows the review) which were skipped in the previous pin.

[full note](notes/installer.md)

---

### [krateo-platformops/portal 1.8.74](https://github.com/krateo-platformops/portal/releases/tag/1.8.74) — 2026-10-19

The topology FlowChart template was applying a display-only name truncation (eliding a composition's own prefix, rendering forEach ranges as `first … last`) to the **data** passed to the browser, not just to the visible card label. This meant the real Kubernetes object names behind nodes like `-000 … 008` were completely unreachable — no hover, no keyboard path, no way to look them up.
Two new fields are now populated on each FlowChart node:
- **`names`** — the full name of every instance, taken from `.instances[].name`.

[full note](notes/portal.md)

---

### [krateo-platformops/frontend 1.8.6](https://github.com/krateo-platformops/frontend/releases/tag/1.8.6) — 2026-10-19

**Node hover now shows full names and apiVersion** (portal#311)
Architecture cards display a shortened name — the composition prefix is stripped, and a forEach range is written as `first … last`. The tooltip was showing this already-shortened string, making the full object names unreachable from the UI. Hovering `…-repo` returned `…-repo`.
- A `names` field has been added to the FlowChart widget schema and CRD. It carries every object a node stands for, by full name. The field is optional; charts from backends predating portal 1.8.74 omit it and the card renders as before.

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.427](https://github.com/krateo-platformops/installer/releases/tag/0.3.427) — 2026-10-15

- **snowplow + snowplow-crd 1.12.47 → 1.12.48** — concurrent list readers now share a single cache rebuild instead of each triggering their own; heap usage during an arrival burst dropped from 1,089 MiB to 56 MiB in a 5,000-identity × 200-request test. Additional fixes in this upstream release: upstream 404 responses are now surfaced as 404 instead of a JSON-decode 500; an upstream `Status.reason` field can no longer influence internal error classification; and an expected per-identity pre-dial deny is demoted from ERROR (logged ~4,566 times/hour) to a single WARN.

[full note](notes/installer.md)

---

### [krateo-platformops/snowplow 1.12.48](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.48) — 2026-10-15

**apistage: concurrent readers of a stale content cell caused a memory storm (#717)**
Under load, every concurrent reader of a missing or known-stale content cell independently fetched and decoded the full list envelope. With 200 concurrent readers of a single 5 K-item list, this produced 200 fills and 199 duplicate envelopes in flight simultaneously (HeapInuse 25 → 1,089 MiB). Readers now join the in-flight fill for that key instead of starting their own. A joiner's epoch check ensures it is never served a body older than its own fill would have produced. The leader fills under a context detached from its own request, so a cancelled leader cannot fail its joiners. Measured result: 200 readers → 1 fill, 199 joined, HeapInuse 26 → 64 MiB.
New metrics: `snowplow_apistage_content_fill_joined_total`, `join_refused_total` (by close reason), and `join_waiting` gauge.

[full note](notes/snowplow.md)

---

### [krateo-platformops/installer 0.3.426](https://github.com/krateo-platformops/installer/releases/tag/0.3.426) — 2026-10-14

- **snowplow + snowplow-crds 1.12.46 → 1.12.47** — fixes a key-rotation race (snowplow#703): a rotated-away key could remain authorizing during the window between key publication and permission-snapshot update. Shipped ahead of schedule because of the security impact.
- Stuck-rebuild visibility gauges (#692)
- OTLP spans now sent to `/v1/traces` (#596)

[full note](notes/installer.md)

---

### [krateo-platformops/snowplow 1.12.47](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.47) — 2026-10-14

`rebuildRBACSnapshot` drained every pending sub-gen bump after building and storing the snapshot. A bump recorded between the indexer read and the drain was rotated against a snapshot built without its change, so a revocation could pair the new key with the pre-revoke grant. A cached resolve under that key served the revoked verdict until TTL. The rebuild now takes the pending set *before* the indexer read and rotates only that set after the store. A bump recorded after the take stays pending and is handled by the next rebuild, one cycle late (the safe side).
`scheduleRBACRebuild` decided "dirty is false, exit" while still holding the writer slot. An RBAC event landing in that window set dirty, failed its CAS against the held slot, and returned — the loop exited without rebuilding, and the revoked subject retained in-process access until the next RBAC event. The slot is now released first; dirty is re-checked after the release. A panicking rebuild re-marks dirty and is retried with bounded backoff rather than waiting for the next event. The initial publish now also runs under the writer slot to prevent a concurrent event-driven rebuild from storing a newer snapshot last.
**RBAC snapshot health metrics** (#691): Three new instruments surface a stuck rebuild that would previously look identical to a quiet cluster:

[full note](notes/snowplow.md)

---

### [krateo-platformops/frontend 1.8.5](https://github.com/krateo-platformops/frontend/releases/tag/1.8.5) — 2026-10-14

Three issues found while testing array-of-object fields (e.g. `ingress.hosts`, `ingress.tls`, `imagePullSecrets`) on the live portal:
- **List rows opened empty.** A newly added row (e.g. "hosts 1") rendered as a closed card when all of its fields were optional, because the "Advanced · N settings" collapsible had nothing to distinguish it from required fields. Sections with no required fields now render open by default.
- **Review step showed JSON; confirm dialog showed YAML.** The Review step rendered object values as compact JSON while the write-confirm dialog one click later used YAML. Both now share a common `YamlBlock` component. Sections where nothing was entered (`{}` or all keys left undefined) are omitted from the review summary, matching the existing behaviour for empty lists. The label column is constrained to one quarter of the width.

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.425](https://github.com/krateo-platformops/installer/releases/tag/0.3.425) — 2026-10-14

**Portal-only installs now render `krateo-observability` correctly.** When `specialistAgents` was off and `portal` was on, the `Alert` CRD (`observability.krateo.io/v1alpha1`) was never installed because it was gated on `specialistAgents` while its consumer (`krateo-observability`) is gated on `portal`. This caused `chart-inspector` to fail dry-render with `no matches for kind "Alert"`, leaving that component permanently `Ready=False/Creating`.
Two changes in `chart/files/component-pins.yaml`:
- `alert-provider-crd`: feature gate changed from `specialistAgents` → `portal`, co-gating the CRD with its consumer.

[full note](notes/installer.md)

---

### [krateo-platformops/core-provider 2.13.25](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.25) — 2026-10-14

**Policy mutation was broken on every cluster since 2.13.23 (#173, #174)**
The `#66` fix that switched the composition-version `MutatingAdmissionPolicy` from `ApplyConfiguration` to `JSON Patch` only changed `policy.objects()` in Go — both Helm chart templates (`core-provider` and `core-provider-target`) kept the old `ApplyConfiguration` mutation. Every cluster takes its policy from a chart, so no cluster received the fix.
`ApplyConfiguration` converts the entire incoming object to a typed form before merging. A `Quantity` string like `"200m"` in a field the schema types as numeric fails that conversion and the admission webhook **denies the write**. Because the installer's self-heal loop re-applies its whole manifest on every cycle, one such composition wedges the entire umbrella reconcile.

[full note](notes/core-provider.md)

---

### [krateo-platformops/installer 0.3.424](https://github.com/krateo-platformops/installer/releases/tag/0.3.424) — 2026-10-14

pins: portal + portal-agents 1.8.71 → 1.8.72
Fixes a bug where global search returned 0 blueprints and blueprint-builder-deliverables lost all `$inCatalog` matches. The root cause was a duplicate `filter:` key in the rendered YAML for the ConfigMap branch — duplicate keys decode last-wins, so the `fromjson` filter was silently dropped and `.catalog.entries` read the raw ConfigMap, producing an empty catalog (0 of 293 blueprints visible on affected clusters). The fix eliminates both duplicate keys; verified with a strict YAML loader against the published 1.8.72 artifacts. Also includes a `| floor` fix for `sp-pod-uptime` on `x-kubernetes-int-or-string` fields.

[full note](notes/installer.md)

---

### [krateo-platformops/portal 1.8.72](https://github.com/krateo-platformops/portal/releases/tag/1.8.72) — 2026-10-14

**Catalog returned zero rows in ConfigMap mode** (`portal#302`). `portal.catalogStep` emits a `filter:` key per step. Two callers — `restaction.global-search` and `restaction.blueprint-builder-deliverables` — appended a second `filter:` key to the same YAML map; YAML last-wins semantics silently dropped the `fromjson` projection, so those steps read `.entries` on the raw ConfigMap (which has no such field) and `// {}` coerced the result to an empty catalog. No error was surfaced. On `krateo-057` this meant global search found 0 of 293 blueprints and blueprint-builder deliverables lost every `$inCatalog` match. The `catalogStep` helper now accepts an optional `postFilter` and composes it inside the existing filter expression rather than emitting a separate key. The five callers that pass no `postFilter` are byte-identical to the previous output.
**`sp-pod-uptime` widget failed validation on every boot** (`portal#305`). The RESTAction SQL returns `uptime_min` with one decimal place (`round(..., 1)`), and `tonumber` produced a JSON float. The `Statistic` CRD's `widgetData.value` field is `x-kubernetes-int-or-string`, which rejects floats. This caused repeated `child_resolve_failed` validation errors on every snowplow pod start, resulting in ~8 minutes of re-walks and excess ClickHouse queries per boot before the no-progress bound gave up on the widget. Fixed by applying `floor` to `uptime_min`, matching the pattern already used by the `statistic.composition-reconcile-p95` sibling widget.

[full note](notes/portal.md)

---

### [krateo-platformops/installer 0.3.423](https://github.com/krateo-platformops/installer/releases/tag/0.3.423) — 2026-10-14

Pins `krateo-sse-proxy` to 0.1.15, which makes the unconditional 3-second background poll predicate sargable. The poll previously scanned 731 ClickHouse granules on every tick regardless of whether any client was connected; it now scans 1. This was consuming ~3.24 of ClickHouse's 4 cores and degrading all ClickHouse consumers on the cluster — including the portal's events widgets and snowplow's ClickHouse RestActions — not just sse-proxy itself.
Only `chart/files/component-pins.yaml` changes.

[full note](notes/installer.md)

---

### [krateo-platformops/sse-proxy 1.1.9](https://github.com/krateo-platformops/sse-proxy/releases/tag/1.1.9) — 2026-10-14

**Sargable poll cursor** (`main.go`): the poller previously filtered with `toUnixTimestamp(Timestamp) > N`, which wraps the indexed column in a function and forces a full table scan — 730 granules (~4.25 M rows) on every 3-second poll, consuming most of a 4-core ClickHouse instance. The cursor is now `Timestamp >= toDateTime64(N+1, 9)`, which is index-friendly and reads 1 granule while returning identical results.
**Newest-window-first `/events`** (`main.go`): the initial `/events` fetch had no time bound and always scanned the full table. It now tries a 1-hour window, then 24 hours, then falls back to unbounded, stopping at the first window that fills the requested limit. Because every row outside a window is strictly older than every row inside it, results are identical to the unbounded query. On the reference dataset this reduces the unfiltered scan from 730 granules to 4, and the filtered scan from 528 to 86.
Tests covering the new window-selection logic are added in `events_window_test.go` (212 lines).

[full note](notes/sse-proxy.md)

---

### [krateo-platformops/installer 0.3.422](https://github.com/krateo-platformops/installer/releases/tag/0.3.422) — 2026-10-14

- **frontend + frontend-crd 1.8.2 → 1.8.4** — the frontend chart now sets resource requests (cpu: 50m, memory: 64Mi) and a memory limit (256Mi) on the pod, moving it from BestEffort to Burstable QoS. Previously the zero-request pod was first to be evicted under node pressure and was not counted against the node's CPU budget during scheduling. 1.8.3 is skipped intentionally; it carried no resource changes and is a strict subset of 1.8.4. The frontend-crd chart re-registers the CRD at v1-8-4 and prunes v1-8-2, so the Frontend leaf CR will briefly disappear and return during the upgrade roll.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.421](https://github.com/krateo-platformops/installer/releases/tag/0.3.421) — 2026-10-14

Fixes a sequencing defect in the composition dynamic controller (cdc) that could wedge portal: derived RBAC is now granted **before** the Helm recovery that depends on it. Previously, when a release was stuck in an incomplete Helm operation, the recovery path returned early on failure — before the `ApplyRBAC` call that would have re-subjected the ServiceAccount. This left the RoleBinding pointing at the old SA, making both rollback and uninstall return `Forbidden`.
No manual restart required. core-provider's Observe loop dry-run-deploys and compares a digest, so every CompositionDefinition automatically re-deploys its cdc at 2.13.24.
**Still open:** the migration race introduced by composition version bumps (core-provider#168) is not included in this release. 2.13.24 ensures a stuck release can repair itself afterwards; the pause-first recipe remains the recommended remedy for version handovers.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.420](https://github.com/krateo-platformops/installer/releases/tag/0.3.420) — 2026-10-13

- **snowplow + snowplow-crd 1.12.45 → 1.12.46** — fixes the 1.12.45 roll failure where the Composition CRD was rejected by the apiserver, causing the CompositionDefinition to never reach Ready and dropping the composition from the umbrella render. The root cause was that `crdgen` compiled `not: {enum: [...]}` constraints on `rbac.impersonateGroups` and `rbac.impersonateServiceAccounts` into unbounded CEL rules; the cost estimator refused them ("exceeds budget by factor of ~1.47×"). 1.12.46 bounds both arrays (`maxItems 1024`, `items.maxLength 253`) and restates the group ban as an explicit CEL rule. No CRD schema changes in the CRDs chart; no new RBAC grants.
**Upgrade note:** expect adoption (not reinstall) on roll — 1.12.45's gate failure already removed the old leaf CR. Confirm the CompositionDefinition reaches Ready before the app upgrade proceeds. Cold start is ~11–13 min with 503s before `/readyz` reports ready; do not restart the pod during it.

[full note](notes/installer.md)

---

### [krateo-platformops/core-provider 2.13.24](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.24) — 2026-10-13

**CDC: derived RBAC now granted before the helm operations that require it**
A composition whose ServiceAccount binding had drifted (e.g. after a controller replacement) could not recover through any available code path:
- In `Observe`, the RBAC apply was sequenced after the stuck-release recovery. The recovery's `Rollback` needs `get` on the chart's own kinds, failed without it, and returned before the grant that would have fixed it.

[full note](notes/core-provider.md)

---

### [krateo-platformops/snowplow 1.12.46](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.46) — 2026-10-13

**1.12.45 chart was uninstallable.** `core-provider` 2.13.23's `crdgen` refused the generated CRD because the `rbac.impersonateGroups` and `rbac.impersonateUsers` arrays had no `maxItems`, making the CEL cost estimator treat them as unbounded. This release adds `maxItems: 1024` and `maxLength: 253` to both, bringing the CRD within budget. Operators on 1.12.45 must upgrade.
**Stage jq filter failures now fail the stage** (#638). A `filter` that failed to compile or evaluate was only logged; the raw unfiltered response was merged into the stage dict and cached at L1. The stage now returns an error, the stage-error sink is bumped, and `dict[stage]` is never written. The same applies to a `dependsOn.iterator` error, which previously let the stage run with a partial or empty plan that was then cached. jq runtime errors no longer include response body bytes — only the error class, jq function/operator name, and the Go type of the offending value are retained.
**Reserved built-in jq module names; custom module parse errors fail closed** (#639). The layered module loader allowed an operator module in `JQ_MODULES_PATH` to shadow a built-in of the same name, and silently fell through to the built-in (or gave a misleading "not found") when a custom module failed to read or parse. Built-in names are now reserved (enumerated from the embedded FS, so new built-ins like `krateo/architecture/v1` are covered automatically). A same-named operator file is refused at load with an ERROR log. A custom module that fails to read or parse now fails the importing filter rather than silently falling back.

[full note](notes/snowplow.md)

---

### [krateo-platformops/installer 0.3.419](https://github.com/krateo-platformops/installer/releases/tag/0.3.419) — 2026-10-13

**snowplow + snowplow-crd 1.12.44 → 1.12.45**
The headline fix is the refresher's new preflight check (#608/#620): before impersonating a cohort principal it now issues a `SelfSubjectAccessReview` and falls back to the re-gated service-account transport when refused, rather than firing into a 403. On a measured cluster this eliminated ~470 impersonate-on:user-info:get denials per 10 minutes that were wasting calls and blocking cache puts (the pod was Ready throughout, but the denials inflated churn).
Two env vars retired by upstream: `REFRESH_DROP_EVICT_MAX_PER_MINUTE` and `REFRESH_SUPPRESS_AFTER_DECLINES` are removed from `values.yaml` and the schema. No migration needed — the installer never set them and neither appears in live release values.

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.8.4](https://github.com/krateo-platformops/frontend/releases/tag/1.8.4) — 2026-10-13

`helm/frontend/values.yaml` previously shipped with `resources: {}` — the scaffold default — which placed the frontend pod in the BestEffort QoS class: no CPU budget on the node, first evicted under memory pressure. That is the wrong trade-off for the component that serves the entire portal UI.
Resources are now set from live measurements (1m CPU / 7Mi memory across repeated samples on krateo-057):
```yaml

[full note](notes/frontend.md)

---

### [krateo-platformops/frontend 1.8.3](https://github.com/krateo-platformops/frontend/releases/tag/1.8.3) — 2026-10-13

**`strong` renders as bold, not as a page title (C25, T3)**
`Paragraph` with `strong: true` was rendering at 30 px — the same size as the page title — so section labels such as "Audit log" and the Observability tab headings were visually indistinguishable from top-level headings. It now uses antd's standard bold weight.
**Card extra-variant pills are StatusPill (C24)**

[full note](notes/frontend.md)

---

### [krateo-platformops/snowplow 1.12.45](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.45) — 2026-10-13

- `REFRESH_DROP_EVICT_MAX_PER_MINUTE` and `REFRESH_SUPPRESS_AFTER_DECLINES` environment variables are removed. The cache no longer evicts on non-404 refresh drops; these knobs controlled that eviction path.
- Helm chart schema now rejects `system:masters` and `"*"` in the group impersonation allowlist. Deployments carrying either value must remove them before upgrading.
**RBAC lists silently returned empty results** — `roles`, `rolebindings`, `clusterroles`, and `clusterrolebindings` are stored as typed objects in the informer. The three serve paths only handled `*bytesObject` and `*unstructured.Unstructured`, so every typed slot was dropped: a RESTAction stage that listed any RBAC resource received `items: []` with `served=true`, and portal grants were created but never displayed. GET-by-name for RBAC objects missed silently. Fixed by routing all store items through a single converter; unrenderable slots now fail closed and are counted on `snowplow_informer_unrenderable_store_items_total{site,gvr}`. (#624)

[full note](notes/snowplow.md)

---

### [krateo-platformops/portal 1.8.71](https://github.com/krateo-platformops/portal/releases/tag/1.8.71) — 2026-10-13

**Ask Autopilot buttons** — all Autopilot entry points are now filled primary buttons labelled "Ask Autopilot →" with the magic-wand icon. Previously some were styled as links. Affected buttons: `controller-builder-ask`, `blueprint-builder-ask`, `portal-builder-ask`, `review-proposal-ask`, `alerts-author-autopilot` (was `fa-robot` icon), `alert-detail-investigate`, `obs-errors-diagnose`.
**Intent colours** — `incident-detail-close` now carries `intent: dismiss` (amber). This field requires the Button CRD from frontend-crds 1.7.0; on an older CRD the field is pruned and the button remains neutral.
**`PageHeader` layout** — no chart change required; frontend 1.7.0's `PageHeader` renders header items on one row centred on title and subtitle.

[full note](notes/portal.md)

---

### [krateo-platformops/installer 0.3.418](https://github.com/krateo-platformops/installer/releases/tag/0.3.418) — 2026-10-13

All changes are dependency-pin bumps in `chart/files/component-pins.yaml`.
- **authn-crd 0.27.2 → 0.27.3** — closes a split pair where `authn` had already moved to 0.27.3 while `authn-crd` was left at 0.27.2. The CRD content is byte-identical between versions; the fix prevents a future authn release that does change CRDs from shipping stale ones silently.
- **snowplow + snowplow-crd 1.12.43 → 1.12.44** — Chart.yaml-only bump; no CRD changes and no functional chart changes. Image tag moves to `ghcr.io/krateo-platformops/snowplow:1.12.44`. The pair stays in lockstep.

[full note](notes/installer.md)

---

### [krateo-platformops/snowplow 1.12.44](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.44) — 2026-10-13

- **Metric renamed:** `snowplow_ra_full_list_uaf_bypass_total` is replaced by `snowplow_ra_full_list_uaf_cached_total`. The old counter counted bypasses (always zero after the fix); the new one counts UAF-narrowed cells actually stored. Update any dashboards or alerts referencing the old name.
- **UAF-backed grids were never caching full lists** (`ra_full_list_store.go`). A bypass in `raFullListServe` refused the entire RAFullList cache layer for any RESTAction declaring a `userAccessFilter`, before key derivation even ran. The bypass predated the identity-aware key introduced in earlier releases and was never removed. On production (057): 31 RESTActions declare a UAF, producing 35,328 unnecessary bypasses per measurement period — every page fetch against a UAF-backed paginated grid was a fresh unpaginated resolve. The bypass is now removed. Cell isolation is preserved through the existing identity key (which folds the requester's binding set), and a shortened TTL is applied via `UAFTTLOverrideForEntry` when a UAF is detected.
- **LIST rebuilds were non-deterministic**, blocking no-op refresh detection (`indexer_order.go`). Both indexer read paths iterated a Go map, so rebuilding a cache cell from unchanged data produced different bytes on every pass. This made it impossible to detect whether a refresh was a genuine update or a no-op. A new shared `indexerPartition()` helper now sorts results by `(namespace, name)` — the order the apiserver itself returns — ensuring an unchanged LIST always rebuilds to identical bytes.

[full note](notes/snowplow.md)

---

### [krateo-platformops/frontend 1.8.2](https://github.com/krateo-platformops/frontend/releases/tag/1.8.2) — 2026-10-13

Blueprints published before 1.8.1 (which fixed the `readyWhen` condition form) continue running the filter they were compiled with. Two new operational tools and a provenance mechanism address this.
The composer now writes two annotations onto every emitted `<chart>-status` RESTAction at publish time:
- `krateo.io/generated-by` — `frontend-<version>`

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.417](https://github.com/krateo-platformops/installer/releases/tag/0.3.417) — 2026-10-12

- **portal + portal-agents 1.8.69 → 1.8.70** — fixes an inefficiency in composition-events handling where the RESTAction was listing the entire CRD registry (15.3 MB on the wire, 1.9 MB gzipped) to resolve event plurals, retaining only 49.3 KB. The fix resolves plurals from per-group discovery instead. No other behavioral changes; the readyWhen fix and composition-architecture from 1.8.69 are carried forward unchanged.

[full note](notes/installer.md)

---

### [krateo-platformops/portal 1.8.70](https://github.com/krateo-platformops/portal/releases/tag/1.8.70) — 2026-10-12

**composition-events: stop fetching the entire CRD list on every call**
The `composition-events` RESTAction previously fetched the cluster-wide CRD list on every invocation to build a group/kind → plural map for event deep-links. On a measured cluster this was 15.3 MB fetched per call to keep 49 KB — 99.69% discarded.
Because this RESTAction declares a `userAccessFilter`, snowplow does not cache it before deriving a cache key, so every revisit of a composition page paid the full cost (~1.2 s vs ~71 ms for other widgets).

[full note](notes/portal.md)

---

### [krateo-platformops/installer 0.3.416](https://github.com/krateo-platformops/installer/releases/tag/0.3.416) — 2026-10-12

**Fix: `readyWhen` condition form never reported satisfied in composition architecture view**
The composition architecture view uses `readyWhen` to determine whether a node is ready. Only the dotted-field form (e.g. `.status.someField`) was handled correctly; the condition form (e.g. `.status.conditions[] | select(.type == "X") | .status == "True"`) was silently broken — `pathOf` split on dots and passed the result to `getpath`, which is nonsense for a condition expression. Any resource whose `readyWhen` used the condition form would never show as satisfied, regardless of actual resource state.
This release pins both halves of the fix together:

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.412](https://github.com/krateo-platformops/installer/releases/tag/0.3.412) — 2026-10-12

- **frontend + frontend-crd 1.6.97 → 1.8.0** — skips 1.7.0 deliberately. 1.7.0 carries only the write-path hardening (#476); 1.8.0 adds the POST-body subscription (#478, #479) that removes the page-reload workaround required in earlier versions.
- **krateo-autopilot 0.6.9 → 0.7.0** — fixes three prompt bugs observed in live use: the agent declining to open a change-request drawer (incorrectly treating a zero-blast-radius form prefill as a write), reading a pull request's state from the wrong resource, and narrating actions it never emitted.
- **portal-agents 1.8.67 → 1.8.68** — corrects a missed pin: the cluster was running portal 1.8.68 with portal-agents still at 1.8.67; the mismatch would not have self-corrected on the next portal bump.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.411](https://github.com/krateo-platformops/installer/releases/tag/0.3.411) — 2026-10-12

Bumps `snowplow` and `snowplow-crd` from 1.12.38 to 1.12.41 (three versions at once). `snowplow-agent` is unchanged.
**1.12.39**
- Endpoint `ServerURL` no longer logged with credentials

[full note](notes/installer.md)

---

### [krateo-platformops/portal 1.8.68](https://github.com/krateo-platformops/portal/releases/tag/1.8.68) — 2026-10-10

**Platform Review drawer hung indefinitely with no error** (`fix(review): the change-request claim ref carries its own name`)
`builder: review` had never successfully produced a `BuilderPublish` on any cluster. The claim's `resourcesRefsTemplate` omitted `name`, which broke the flow in two places: the missing name caused an empty string to overwrite the correct `metadata.name` in the frontend's `buildPayload` merge (lodash merge does not skip `""` the way it skips `undefined`), and the `/call` path then sent a request with `name=` empty, causing snowplow to return `400 missing 'name' query parameter`. The drawer remained open with a spinner and no visible error. The fix adds `name` to the claim ref template. The test suite now also asserts the claim's own name, not only `decide-pr-open`'s.
**Incidents: switched to `lastChecks`, removed `firings` and `lastSyncedAt`, times now shown as absolute** (`fix(incidents): read lastChecks, drop firings and lastSyncedAt, show absolute times`)

[full note](notes/portal.md)

---

### [krateo-platformops/snowplow 1.12.40](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.40) — 2026-10-10

- **Credential leak via url.Error** (`fix(security)` #523): A `net/url.Error` rendered its URL verbatim in log output, so a credential-bearing `ServerURL` that failed `url.Parse` reached `slog` in clear — on the same record where the `host` field was already redacted. `redact.ErrorURL` now walks the error chain, finds each `*net/url.Error` by type, and re-renders it with the URL scrubbed. The fix applies at the error-construction boundary in `external_fetch.go`, so the same text does not also leak through the response body or the item error.
- **Secret data in AUTHN informer store** (`fix(cache)` #510): The Secrets informer for `AUTHN_NAMESPACE` was started without a transform, so every `data` key, `managedFields`, and the `kubectl.kubernetes.io/last-applied-configuration` annotation (a verbatim copy of `data`) sat resident for the process lifetime. An `informers.WithTransform` now strips all unread keys on entry; the 14 endpoint labels and `client-certificate-data` are retained.
- **Live refresh dead on dense pages** (`feat(refreshes)` #560): `GET /refreshes?sub=` grows ~361 encoded bytes per widget. A 50-widget page sends an 18 000-character URL; the ingress returns 431 before the request reaches snowplow, and nothing logged it. Two changes ship together: (1) a new metrics quartet (`snowplow_live_refresh_arming`) makes the defect a positive signal — `arm_stamped_total` climbing while `subscribe_arrived_total` and `streams_open` are both zero — instead of a silent absence; (2) `POST /refreshes` accepts the same coordinate array in the body, where no request-line limit applies. `GET` is kept byte-identical; both transports are accepted so the server can deploy ahead of the client.

[full note](notes/snowplow.md)

---

### [krateo-platformops/snowplow 1.12.41](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.41) — 2026-10-10

**New metric family: `snowplow_informer_dispatch_shape`**
Adds a counter family that exposes the serve shape of informer dispatch — specifically the ratio `list_served_raw / list_served`, which is the share of LIST serves that took the zero-decode path introduced in #578. The full family (`get_served`, `fallthrough`, `rbac_dropped`, `sync_wait_served`) publishes together so a collapsed ratio cannot be confused with an idle pivot.
The previous approach of using `memstats.TotalAlloc` rate and pod CPU to verify #578's envelope optimisation turned out to be unreliable: those instruments moved two orders of magnitude when an unrelated component (incident-controller) was fixed, which would have falsely credited snowplow with a 149x improvement. The new counter is rate-independent by design.

[full note](notes/snowplow.md)

---

### [krateo-platformops/installer 0.3.410](https://github.com/krateo-platformops/installer/releases/tag/0.3.410) — 2026-10-09

The Config Connector upgrade in 0.3.408 (1.99.0 → 1.158.0) updated CRDs, ClusterRole, and the StatefulSet, but the operator image stayed at the old `operator:cb81985` tag on any cluster whose Installer CR already had `componentValues.gcp-configconnector.operator.image` set. Because the self-bootstrap hook applies `componentValues` as an RFC-7386 deep-merge patch, a key written to the CR is never removed by a later patch that omits it — so the stale override silently won.
Fix: `chart/values.yaml` now seeds the correct 1.158.0 image under `componentValues.gcp-configconnector.operator.image`, making the chart the source of truth again.
**Required action:** `componentValues.gcp-configconnector.operator.image` must be bumped **in lockstep** with the `gcp-configconnector` / `gcp-configconnector-crd` pins going forward. If they disagree, this value wins and the pin has no effect.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.409](https://github.com/krateo-platformops/installer/releases/tag/0.3.409) — 2026-10-09

Pins `incident-controller` + `incident-controller-crd` to 0.3.0, `alert-provider` + `alert-provider-crd` to 0.2.49, and `portal` to 1.8.68.
Unchanged Incidents and Alerts resources are no longer rewritten on reconciliation.

[full note](notes/installer.md)

---

### [krateo-platformops/alert-provider 0.2.49](https://github.com/krateo-platformops/alert-provider/releases/tag/0.2.49) — 2026-10-09

- **Covered firings no longer trigger unnecessary writes.** When a firing is already covered, the alert controller was previously writing an empty `lastSyncedAt` value and could rewrite an unchanged Incident or Alert on every reconcile loop. Both the Incident writer and the Alert controller now skip the write when there is nothing to change.

[full note](notes/alert-provider.md)

---

### [krateo-platformops/installer 0.3.408](https://github.com/krateo-platformops/installer/releases/tag/0.3.408) — 2026-10-09

Bumps the GCP Config Connector operator across 59 minor releases. The CRD chart grows from 2 to 8 CRDs (six new `customize.core.cnrm.cloud.google.com` customization CRDs), the `cnrm-viewer` ClusterRole expands from 54 to 167 rules, `manager-role` from 12 to 16, and the operator StatefulSet gains `GOMEMLIMIT=900MiB`, an explicit `replicas: 1`, and moves from a commit-SHA image tag to `operator:1.158.0`.
All 206 GCP blueprints were verified against 1.158.0's 623 resource CRDs — every previously-served group/kind/version is still served; no CRDs are missing.
Chart sourced from the upstream GCS release bundle (recent Config Connector releases ship no GitHub assets).

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.7.0](https://github.com/krateo-platformops/frontend/releases/tag/1.7.0) — 2026-10-08

**Collection POST missing `name` parameter caused 400 errors and infinite spinner.**
Widget write paths (create flows) took `metadata.name` from the payload and skipped the
`COLLECTION_POST_NAME` placeholder rewrite when the field was absent or empty. An empty

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.407](https://github.com/krateo-platformops/installer/releases/tag/0.3.407) — 2026-10-08

**RBAC tightening:** the installer-driver Role drops the `patch` verb on `installers` (`[get,list,watch,patch]` → `[get,list,watch]`). The agent has held no mutating tool since 2026-09-16, so the grant was latent authority — but an audit sees a write verb on an agent whose card, prompt and docs all claim it holds none. No action required; the Role is corrected on next chart apply.
**Four new routable skills** (3 → 7 total): `upgrade-preflight`, `rollback-advisor`, `migration-assessment`, `upgrade-plan`. No autopilot change needed; installer-agent is already in krateo-autopilot's `extraAgents` and the orchestrator routes from the A2A card rendered by this chart.
**Bug fixes in component comparison:**

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.406](https://github.com/krateo-platformops/installer/releases/tag/0.3.406) — 2026-10-07

**Required status checks were unmergeable on pull requests** — four of the five required workflows (`fill-defaults`, `no-unknowns`, `pin-kinds`, `feature-keys`) had `pull_request` path filters narrow enough that a pins-only PR never triggered them. The contexts were never reported, leaving PRs permanently stuck on "Expected - waiting for status to be reported". Since every installer release is a pins-only change, no release could ever be merged via pull request. Fix: path filters removed from all four workflows so required contexts always report on every PR.
`nightly-review` + `nightly-review-crd` bumped to **0.1.31** — fixes a bug where blueprint findings could never resolve to a destination. `normalise_subject` was folding `"blueprint <name>"` to `"blueprint-<name>"`, but the registry was keyed on the bare `"<name>"`, causing an unconditional lookup miss for every blueprint finding ever produced. Both spellings are now registered, so blueprint subjects resolve correctly.

[full note](notes/installer.md)

---

### [krateo-platformops/nightly-review 0.1.31](https://github.com/krateo-platformops/nightly-review/releases/tag/0.1.31) — 2026-10-07

**Blueprint component lookup never resolved a destination** (`targets.py`). When the model writes a finding, `failures._blueprint_text` formats the subject as `blueprint <name>` and `prompt.py` instructs the model to copy that spelling exactly. `normalise_subject` then folds the space to `blueprint-<name>`, but `register_blueprints` keyed the registry on the bare `<name>`. The lookup could therefore never match — every blueprint finding was silently dropped with `TargetResolved=False/NoDestination`. Both spellings (`blueprint-<name>` and `<name>`) are now registered. The bare-name entry is kept so existing callers are unaffected. Closes #44.
**`destinations-vs-installer-pins` check broken since 2026-10-05** (`drift/unmapped-components.yaml`). The installer pins `gcp-configconnector` and `gcp-configconnector-crd` (from `oci://ghcr.io/krateo-blueprints/charts`), but neither had an entry in `config.destinations.components` or `drift/unmapped-components.yaml`. No source repository exists for these components (four candidate repo names all 404 as of 2026-10-07), so they are recorded as deliberately unmapped upstreams wrapped as charts, following the same precedent as `gateway-api-crds`.
- `tests/test_blueprint_destination.py` added (71 lines) covering both subject spellings for blueprint destination lookup.

[full note](notes/nightly-review.md)

---

### [krateo-platformops/snowplow 1.12.39](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.39) — 2026-10-06

**Endpoint credentials were written to logs in clear text** (#503). Fourteen log sites in `internal/resolvers/restactions/api` passed `Endpoint.ServerURL` directly to slog with no redaction. Three of those sites are at `Error` level and two at `Warn` — both always enabled in production — so a tenant endpoint Secret of the form `https://user:pass@host/base` wrote its password into otel_logs on every failed API step, including in 1.12.37 and 1.12.38. All fourteen sites now route through `redact.URL`, which strips userinfo, replaces query values while keeping keys, and returns `<unparseable>` for anything it cannot clean. **Known gap**: the same credential can still appear in error *text* on one log line when `url.Parse` rejects a malformed URL (filed as #523; the gap is asserted and cannot be silently claimed closed).
**A single stale aggregated APIService broke `GET /list` for every category** (#517). `discovery.ServerPreferredResources` returns healthy groups alongside a partial-failure error; the old code treated any non-nil error as fatal and discarded all results, returning a 500. A departed metrics-server or custom aggregated API is the common failure mode for aggregated APIs, so this was a routine availability issue. The fix returns the healthy resources, logs the degraded group/versions at `WARN`, and records them in the new `snowplow_discovery` expvar family on `/debug/vars`. Transport failures and total-discovery outages (every group failed) remain 500s.
**A RESTAction with a query-string template on a literal resource path was refused with a 422** (#520). `ResourceTemplated` inspected the full raw path including the query, so `"/apis/apps/v1/?labelSelector=" + (.sel // "")` was flagged as a collapsed resource and rejected. The fix strips the query before checking for template sentinels; only a template in the path segment affects the read coordinate.

[full note](notes/snowplow.md)

---

### [krateo-platformops/installer 0.3.405](https://github.com/krateo-platformops/installer/releases/tag/0.3.405) — 2026-10-06

Pins snowplow and snowplow-crd to 1.12.38.
**Fixes carried in 1.12.38:**
- **apiRef reconcile broken on 1.12.3x (#504):** Any `CompositionDefinition` with `spec.apiRef` set could not reconcile. core-provider calls `GET /rbac` before a composition instance exists; the dial guard correctly rejected the resulting malformed path, and the shared plan builder dropped the option entirely. The read-set now derives from the stage template rather than the collapsed render.

[full note](notes/installer.md)

---

### [krateo-platformops/snowplow 1.12.38](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.38) — 2026-10-06

**`spec.apiRef` CompositionDefinitions could not reconcile** (`fix(rbac)` #504, #515)
Any CompositionDefinition using `spec.apiRef` sat `Synced=False / ReconcileError` permanently and its dynamic controller Deployment was never created. The RBAC read-set enumeration was sharing the dispatch plan builder, so the dial guard (correctly) refused collapsed-namespace paths and the stage reported "produced no request path" → 422.
The fix introduces `cache.ReadSetSkeleton`, a sibling analyser that reads from the stage *template* rather than its rendered output — the same pattern the two existing skeleton analysers already use. A templated namespace in a read-set is the normal case (no instance exists yet), whereas in a dep-edge it would cause a harmful cluster-wide fan-out.

[full note](notes/snowplow.md)

---

### [krateo-platformops/alert-provider 0.2.48](https://github.com/krateo-platformops/alert-provider/releases/tag/0.2.48) — 2026-10-06

The alert-provider controller (`reconciler.py`, `report_v2.py`, and the accompanying Python test suite) has been replaced with a native Go implementation built on provider-runtime. The Python source files are removed; the Go entrypoint is `main.go` with logic split across `internal/incident`, `internal/report`, `internal/pyfmt`, and `internal/webhook`.
Behavioural parity is covered by golden-file and integration tests ported to Go.
`golang.org/x` dependencies updated to their patched releases targeting Go 1.26, addressing gosec findings in the previous dependency set.

[full note](notes/alert-provider.md)

---

### [krateo-platformops/frontend 1.6.99](https://github.com/krateo-platformops/frontend/releases/tag/1.6.99) — 2026-10-06

Two layout rules are now enforced across the app:
**P26 — status and actions on the title row.** `ComposerHost` previously built its own `<header>` per frame, placing Preview/Undo/Publish/Close below the description on the left in the Page composer and top-right in the Controller Builder. Both are replaced by the new `ScreenHeader` component (title left, status + actions trailing, subtitle below), used consistently in every frame.
**P27 — one breadcrumb per page.** Three composer frames were printing an eyebrow (e.g. `"<Builder> / Compose"`) beneath the shell breadcrumb that already contained the same path — a duplicate visible to users. Those eyebrows are removed (9 → 0).

[full note](notes/frontend.md)

---

### [krateo-platformops/frontend 1.6.98](https://github.com/krateo-platformops/frontend/releases/tag/1.6.98) — 2026-10-06

Three keyboard/screen-reader gaps are now enforced in CI and fixed:
- **C8/C9 (new CI gate):** `eslint-plugin-jsx-a11y` rules run on every build. Found and fixed four icon-only buttons with no accessible name: Card help, Markdown copy, Markdown download, YamlViewer copy.
- **Select tag-remove** was a `<span onClick>` with no keyboard access; replaced with a named `<button>`.

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.404](https://github.com/krateo-platformops/installer/releases/tag/0.3.404) — 2026-10-06

Pins snowplow and snowplow-crd to **1.12.37**, carrying two unreleased security fixes:
- **Secret data leaked into OpenTelemetry logs.** The debug-level "resolved api" log emitted every stage body, including Secret values, into `otel_logs`. Now suppressed.
- **Credentials leaked in spans and logs.** URLs with embedded credentials were not scrubbed before being recorded in outbound client spans (`url.full`) or log fields. A schemeless URL bypassed the sanitiser entirely — `url.Parse` treated the leading token as the scheme, leaving no `User` field to clear, so passwords round-tripped verbatim.

[full note](notes/installer.md)

---

### [krateo-platformops/snowplow 1.12.37](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.37) — 2026-10-06

`observability.md` previously stated that `remint_total 0` on an exercised pod was a FAIL. The warmth gate (#496) inverts this: on a pod whose working set is not customer-warm, `0` is the correct reading. A real FAIL is **both** `remint_total` and the new `remint_refused_cold_total` staying `0` past `maxAge - L`. The #448 OTLP table and the P1 acceptance SQL are updated accordingly.
---
Three credential-exposure paths are closed:

[full note](notes/snowplow.md)

---

### [krateo-platformops/installer 0.3.403](https://github.com/krateo-platformops/installer/releases/tag/0.3.403) — 2026-10-05

- **frontend 1.6.97, frontend-crd 1.6.97** — fixes a missing Krateo brand icon in charts started by the Controller Composer. Charts without an `https` icon are silently excluded from the Marketplace blueprints index, so every controller created via the Controller Composer was published to GHCR but never appeared as an installable tile in the Marketplace, and the Controller Builder hub's "Next step: Register" pointed at a tile that did not exist. `controllerStart.ts` now sets `chart.icon` to the brand logo, mirroring the fix applied to the Blueprint Composer in 1.6.96 (#454). `frontend-crd` is a lockstep version bump only — packaged content is byte-identical to 1.6.96.

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.6.97](https://github.com/krateo-platformops/frontend/releases/tag/1.6.97) — 2026-10-05

**Controller Composer charts were silently excluded from the Marketplace.** The Marketplace blueprints index requires an `https` icon URL in `Chart.yaml`. The Blueprint Composer already included this icon (added in #454), but the Controller Composer's `chartYaml()` did not, so every controller chart published to GHCR was skipped by the index job — the Controller Builder's own "Next step: Register" led to a tile that did not exist.
`controllerStart.ts` now writes the same Krateo brand icon path that `startChart.ts` does, inserted after `description` and before `type`. The icon can be overridden in the Files tab like any other `Chart.yaml` field.
A new test (`controllerStart.test.ts`) pins the generated `Chart.yaml` content, including the icon, its position, and that the rest of the file is unchanged. Snapshots for `ControllerComposer.test.tsx` were regenerated to match the one-line addition.

[full note](notes/frontend.md)

---

### [krateo-platformops/oasgen-provider 0.26.0](https://github.com/krateo-platformops/oasgen-provider/releases/tag/0.26.0) — 2026-10-01

**`render.*` values removed from the oasgen-provider chart.**
The render sub-deployment has been extracted into its own chart, `controller-render-service`. Setting `render.enabled=true` is now rejected by `values.schema.json` — it is not silently ignored.
**Migration:** uninstall the provider chart's render objects before installing the new `controller-render-service` component. The new chart produces the same object names that the old sub-deployment produced when `render.fullnameOverride` was set, so the two cannot coexist. Nothing in the controller itself changes.

[full note](notes/oasgen-provider.md)

---

### [krateo-platformops/installer 0.3.359](https://github.com/krateo-platformops/installer/releases/tag/0.3.359) — 2026-10-01

- **snowplow 1.12.31 + snowplow-crd 1.12.31** pinned in `chart/files/component-pins.yaml`.
`snowplow/values.yaml` gains `env.SHADOW_PARITY_ENABLED: "false"`. Runtime behaviour is unchanged (the toggle is explicitly off), but the key is now present so the setting survives a pod restart — previously it did not. This is the only chart-default difference from 1.12.30.
- **#218** — CRD re-list warmth amplifier, now gated on two fingerprints.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.358](https://github.com/krateo-platformops/installer/releases/tag/0.3.358) — 2026-10-01

- **krateo-autopilot 0.6.4** — the orchestrator prompt now drives the Controller Builder's six authoring verbs (`controllerStart`, `controllerRemoveKind`, and four others) instead of passing a whole `RestDefinition` inline. The prompt text lives in the `cm/krateo-prompts-eng` ConfigMap; verify the roll there by confirming the six verb names appear and inline `"restDefinition":` references are gone. This is a prompt-only change; no API or schema differences.
This bump must follow frontend 1.6.86 (shipped as installer 0.3.357); deploying it on an older frontend will leave the orchestrator referencing verbs the UI does not yet expose.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.357](https://github.com/krateo-platformops/installer/releases/tag/0.3.357) — 2026-10-01

- **frontend + frontend-crd bumped to 1.6.86.** Autopilot can now author controllers through the Controller Builder's six new verbs (`controllerStart`, `controllerPlace`, `controllerMapVerb`, `controllerSetIdentifiers`, `controllerSetStatusFields`, `controllerRemoveKind`). Each verb is gated by the Builder CR's `verbs.allowed` list, which is deny-by-default. `publishRestDef` now publishes the held, previewed draft; the legacy rail path is removed. RestDefinition writes through `applyResourceSet` are refused. An un-previewed draft is blocked before the destination form.
  This is the second of three steps. `portal 1.8.62` (shipped in 0.3.356) must be live first — it carries the `verbs.allowed` list and `summarizer.plugin` that these frontend verbs are gated on. `krateo-autopilot` moves last (remains at 0.6.3 in this release).
**Files changed:** `chart/files/component-pins.yaml`

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.356](https://github.com/krateo-platformops/installer/releases/tag/0.3.356) — 2026-10-01

- **portal + portal-agents bumped to 1.8.62.** The `controller-builder` Builder CR now has `spec.summarizer.plugin: controller-model` and `spec.verbs.allowed` expanded from 2 to 8 entries (adding `createController`, `deleteController`, `getController`, `updateController`, `previewRestDef`, `publishRestDef`). This is preparatory for the frontend 1.6.86 controller-authoring work; the extra verb entries are inert under the current frontend 1.6.85.
  Deployment order matters: portal ships before frontend to avoid a window where the frontend offers verbs the CR does not yet permit.

[full note](notes/installer.md)

---

### [krateo-platformops/nightly-review 0.1.29](https://github.com/krateo-platformops/nightly-review/releases/tag/0.1.29) — 2026-10-01

A new `sync_health.py` module detects Krateo resources that have been out of sync past a configurable threshold and writes **service-generated Proposals** for them — bypassing the model path so stalls are always reported even when the nightly LLM call fails.
The motivating incident: a GitHub token expiry left every `github.krateo.io` / `git.krateo.io` resource at `Synced=False` with HTTP 401 for hours with no notification.
**How it works:** for each group listed under `config.syncStall.groups`, the checker finds objects whose `Synced` (or `Ready`, for resources without a `Synced` condition) has been `False` longer than `thresholdMinutes` by `lastTransitionTime`. Objects are grouped by component and failure pattern, and one Documentation Proposal is written per group through the same validate/redact/aim boundary as model proposals.

[full note](notes/nightly-review.md)

---

### [krateo-platformops/snowplow 1.12.31](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.31) — 2026-10-01

Every ~9.5-minute idle reflector re-list (a `Sync`/`UpdateFunc` with no actual change) was firing three unconditional global invalidations: a cluster-wide discovery memcache wipe, an SA CachedDiscoveryClient/RESTMapper rebuild, and a compiled-schema memo reset. On clusters with many CRDs this caused continuous discovery churn at rest.
The invalidations are now gated on two per-CRD fingerprints: a schema fingerprint (gates the schema-memo reset) and a new discovery-identity fingerprint over `{spec.group, spec.names, spec.scope, per-version name/served/storage/deprecated, status/scale subresource presence}` (gates discovery wipe + RESTMapper rebuild). An idle re-list trips neither fingerprint and becomes a full no-op.
A new counter `crd_discovery_noop` is exposed on `/debug/vars` and OTLP, and documented in `docs/architecture/observability.md`. (Closes #218)

[full note](notes/snowplow.md)

---

### [krateo-platformops/portal 1.8.62](https://github.com/krateo-platformops/portal/releases/tag/1.8.62) — 2026-10-01

- **controller-builder fixture**: Updated `controller-builder.builder.yaml` to match the version shipped in `krateo-platformops/frontend` at commit `a02fe28`. The fixture now includes the `controller-model` summarizer and the controller authoring verbs (`controllerStart` through `controllerRemoveKind`), aligning the test fixture with what the frontend actually delivers.

[full note](notes/portal.md)

---

### [krateo-platformops/frontend 1.6.86](https://github.com/krateo-platformops/frontend/releases/tag/1.6.86) — 2026-10-01

Autopilot now drives the Controller Builder instead of publishing a standalone RestDefinition directly. Six new draft verbs (`controllerStart`, `controllerPlace`, `controllerMapVerb`, `controllerSetIdentifiers`, `controllerSetStatusFields`, `controllerRemoveKind`) route through the composer's own kernels and buses. Publishing a controller now requires a held, previewed draft; the old path that published directly from `oasStore` and `previewGate.lastDraft` is removed.
**Removed:** `kogPublish.ts`, `previewGate.ts`, `previewEditBus.ts`, the `restdef` publish-form kind, and the KOG narrated-publish nudge. Any code depending on those modules will need to migrate to the controller-verb path.
- Spec URLs and base URLs that contain credentials (user:pass@, or query parameters named key, token, secret, password, or signature) are refused on both the interactive and agent paths. A hand-edited URL with such a parameter is masked on the envelope and flagged by the linter.

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.355](https://github.com/krateo-platformops/installer/releases/tag/0.3.355) — 2026-10-01

- **frontend + frontend-crd bumped to 1.6.85.** The builder catalogue pages now read the three Builder CRs from the cluster at runtime (via `GET /list?category=builders&ns=krateo-system`) instead of using a hardcoded list. A new chart value `BUILDERS_NAMESPACE` (default `krateo-system`) controls which namespace is queried. The frontend-crd pin moves only to keep the pair in lockstep; no CRD content changed.
This release depends on the Builder CRs, Role, and RoleBinding shipped in portal 1.8.61 (installer 0.3.354). That release must be applied before or alongside this one, or the builder pages will return empty results.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.354](https://github.com/krateo-platformops/installer/releases/tag/0.3.354) — 2026-10-01

- **portal-agents bumped to 1.8.61** to match portal 1.8.61, restoring the portal/portal-agents same-version invariant broken in 0.3.353. 0.3.353 should be considered undeployable; 0.3.354 is the intended release. The portal-agents chart is otherwise byte-identical to 1.8.60 — no functional change beyond the version alignment.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.353](https://github.com/krateo-platformops/installer/releases/tag/0.3.353) — 2026-10-01

Bumps portal from 1.8.60 to 1.8.61 (`chart/files/component-pins.yaml`).
This release adds three `builders.templates.krateo.io/v1alpha1` CRs (`portal-builder`, `blueprint-builder`, `controller-builder`) in `krateo-system`, along with a `Role`+`RoleBinding` (`authenticated-get-list-builders`) that grants `system:authenticated` get/list on the `builders` resource. No feature flag; applied unconditionally.
**Sequencing note:** `frontend` and `frontend-crd` are intentionally held at 1.6.84. The Builder CRs must exist in the cluster before frontend 1.6.85 starts reading them; without them every Builder page reports "no Builder is installed in krateo-system". A follow-up release will advance `frontend` once this pin is live.

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.6.85](https://github.com/krateo-platformops/frontend/releases/tag/1.6.85) — 2026-10-01

Builders are now read from the cluster as the signed-in user rather than bundled as fixtures in the registry. After sign-in, the shell fetches Builder CRs via `GET /list?category=builders&ns=<BUILDERS_NAMESPACE>` using the user's bearer token.
**New required config: `BUILDERS_NAMESPACE`** — set this in `values.yaml` (defaults to `krateo-system` in the chart). Without it, no Builders will load.
Behaviour when the read fails or is in progress:

[full note](notes/frontend.md)

---

### [krateo-platformops/portal 1.8.61](https://github.com/krateo-platformops/portal/releases/tag/1.8.61) — 2026-10-01

The three builder definitions (`portal-builder`, `blueprint-builder`, `controller-builder`) are now deployed as `builders.templates.krateo.io/v1alpha1` Builder CRs in the release namespace. Their specs are carried verbatim as Helm files under `helm/portal/files/builders/` and rendered by `templates/builders.yaml`.
**Required:** the `builders.templates.krateo.io` CRD must be present on the cluster before upgrading. It ships with `frontend-crds >= 1.6.82`; this chart does not install the CRD itself.
Previously, Builder read access rode on the `devs` Role, which is only rendered when `enableCyberjokerUser: true`. Installs using OIDC/LDAP groups or with the demo user disabled left all non-admin users unable to read Builders, causing every builder page to report an access error.

[full note](notes/portal.md)

---

### [krateo-platformops/installer 0.3.352](https://github.com/krateo-platformops/installer/releases/tag/0.3.352) — 2026-10-01

Previously, setting `componentValues.oasgen-provider.render` was **rejected** by the installer schema with `additional properties 'render' not allowed`, making it impossible to enable the controller renderer via the installer at all.
This release fixes that in two coordinated parts:
- **Pin**: `oasgen-provider` and `oasgen-provider-crds` bumped from 0.25.0 to 0.25.1 (tag `dd2c6b3`).

[full note](notes/installer.md)

---

### [krateo-platformops/oasgen-provider 0.25.1](https://github.com/krateo-platformops/oasgen-provider/releases/tag/0.25.1) — 2026-10-01

The render container accepted up to 32 MiB of untrusted OpenAPI but shipped with `resources: {}`. Measurement showed that parsing and rendering holds ~29× the document size as live heap at peak (a 3 MiB input drives ~90 MiB of live heap). At the old 32 MiB cap that extrapolates to ~930 MiB for a single request — more than any reasonable container limit — so the service accepted bodies it could not render without an OOM kill.
Two coupled changes fix this:
- `DefaultMaxBodyBytes` drops from **32 MiB to 4 MiB**. This covers every real document observed (the largest known consumer sends at most ~0.6 MiB). The render service is new and default-off, so no existing deployment is broken by the lower cap.

[full note](notes/oasgen-provider.md)

---

### [krateo-platformops/installer 0.3.351](https://github.com/krateo-platformops/installer/releases/tag/0.3.351) — 2026-10-01

- Removed `krateo-helm-render-service` from `component-pins.yaml` (run 2 of the renderer rename). The CR was deleted manually before this upgrade so that its controller could release the finalizer and uninstall the leaf Helm release cleanly. Helm now has only the `CompositionDefinition` and its generated CRD left to prune. The replacement, `blueprint-render-service`, was already running from 0.3.350 and was unaffected throughout.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.350](https://github.com/krateo-platformops/installer/releases/tag/0.3.350) — 2026-10-01

This release adds `blueprint-render-service 0.5.0` and updates `portal` to `1.8.60`. It does **not** remove the old `krateo-helm-render-service` component. A follow-up release (run 2) will remove it once the rename is safe.
**Why two runs:** renaming the chart from `helm-render-service` to `blueprint-render-service` changes the CRD kind (PascalCase of the chart name), making it a delete-and-create at the API level rather than an in-place rename. On a live cluster the existing CR holds `composition.krateo.io/finalizer` and the CompositionDefinition holds `finalizer.managedresource.krateo.io`. Dropping the old entry in the same run would let helm prune the CD and CR together with no ordering guarantee — if the CD is deleted first, its per-kind controller is gone, the CR's finalizer can never be released, and the resource hangs in `Terminating` requiring manual finalizer surgery. Running in two stages avoids that entirely.
The two renderers do not conflict: `krateo-helm-render-service` continues serving `helm-render-endpoint`; `blueprint-render-service` serves the new `blueprint-render-endpoint`. No outage window.

[full note](notes/installer.md)

---

### [krateo-platformops/portal 1.8.60](https://github.com/krateo-platformops/portal/releases/tag/1.8.60) — 2026-09-30

**`secret.oasgen-render-endpoint.yaml` removed.** Portal no longer ships this Secret. Each renderer now owns its endpoint Secret: `blueprint-render-endpoint` is shipped by the blueprint renderer, `controller-render-endpoint` by oasgen-provider's render. If you reference `oasgen-render-endpoint` anywhere outside Portal, update those references.
`/controller-builder/configure/{namespace}/{name}` is a new endpoint that handles the "Configure credentials" step for a `RestDefinition` whose API declares security schemes. On submit it performs two writes into the install namespace:
1. An Opaque `Secret` with the credential in `stringData`.

[full note](notes/portal.md)

---

### [krateo-platformops/helm-render-service 0.5.0](https://github.com/krateo-platformops/helm-render-service/releases/tag/0.5.0) — 2026-09-30

- **Helm chart renamed to `blueprint-render-service`** and now publishes to `oci://ghcr.io/krateo-platformops/charts/blueprint-render-service`. Any CI pipeline or `helm install` referencing the old chart name must be updated.
- **Snowplow Endpoint Secret default renamed** from the previous name to `blueprint-render-endpoint`. Installations using the default secret name must update references accordingly.
The Go module, binary, and container image names are unchanged.

[full note](notes/helm-render-service.md)

---

### [krateo-platformops/installer 0.3.349](https://github.com/krateo-platformops/installer/releases/tag/0.3.349) — 2026-09-30

Bumps **portal + portal-agents 1.8.58 → 1.8.59**.
The `/controller-builder` page has been rebuilt on the blueprint-builder widget structure. It now shows a drafts card, a controller deliverables section (Registering / Installed / Failed / Configure credentials), and a RestDefinitions registry card. Buttons on that page link to `/controller-builder/compose`, which requires frontend ≥ 1.6.84 (shipped in 0.3.348); this release must be installed on top of 0.3.348, not before it.
A `controller-render-draft` RestAction and an endpoint Secret (`oasgen-render-endpoint`, pointing at `http://oasgen-provider-render.<ns>.svc:80`) are added unconditionally. The render service itself remains disabled (`render.enabled` is still off) and the `componentValues.oasgen-provider.render` key is not yet typed in `values.schema.json`, so attempting to enable it will cause Helm to reject the chart. Typing that key is a planned follow-up. Until it lands, controller Preview will report that oasgen-render is needed and Publish will remain unavailable; the page and drafts card work normally.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.348](https://github.com/krateo-platformops/installer/releases/tag/0.3.348) — 2026-09-30

`frontend` 1.6.84 must be deployed **before** `portal` 1.8.59. Portal 1.8.59 adds buttons that link to `/controller-builder/compose`, a route that does not exist until this version. Deploying in the wrong order ships dead links.
- **frontend + frontend-crds 1.6.84** — ships the Controller Builder front half: composer host, builder UI at `/controller-builder/compose`, controller preview via `controller-render-draft`, and generic draft records. The CRD set is byte-identical to 1.6.83; the `frontend-crds` chart version bumps only to stay in lockstep.

[full note](notes/installer.md)

---

### [krateo-platformops/portal 1.8.59](https://github.com/krateo-platformops/portal/releases/tag/1.8.59) — 2026-09-30

The `/controller-builder` landing page is now structured identically to `/blueprint-builder`, replacing the previous two-form flow (paste OpenAPI document, define RestDefinition) with the same widget layout:
- **controller-builder-page-header** — "Build a controller" primary action into `/controller-builder/compose` and "Ask Autopilot" link. Replaces `kog-builder-page-header` and the `kog-builder-ask-cta` wrapper.
- **controller-builder-drafts-card** — Your drafts, fed from the same `portal.draftBuilders` declaration that drives the blueprint card.

[full note](notes/portal.md)

---

### [krateo-platformops/installer 0.3.347](https://github.com/krateo-platformops/installer/releases/tag/0.3.347) — 2026-09-30

- **snowplow + snowplow-crds 1.12.27 → 1.12.30** — eliminates a content-staleness bug and adds a dirty-mark attribution instrument. The dirty-mark rate gauge is now directly readable in expvar; any measurement taken against 1.12.27 or earlier was an estimate, not an actual reading.

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.6.84](https://github.com/krateo-platformops/frontend/releases/tag/1.6.84) — 2026-09-30

This release delivers the Controller Builder end-to-end: composition, preview, and publish all wired together.
The Controller Builder's three plugins ship: `openapi` palette, `restdef-graph` canvas, and `restdef-mapping` inspector, served at `/controller-builder/compose`.
- **Start modal** accepts an OAS document by paste, file upload, or URL; parses it once per text+base-URL pair; enforces an 8 MiB input cap, refuses YAML aliases, and rejects output more than 10× the source size; URL fetches omit credentials, cap at `Content-Length`, and time out after 20 s.

[full note](notes/frontend.md)

---

### [krateo-platformops/snowplow 1.12.30](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.30) — 2026-09-30

**`/call` could not target subresources (e.g. `/status`)** (#282)  
The portal could not record a decision on a CR whose status lived under a `/status` subresource because `/call` only addressed the whole object. A new `subresource` query param threads through the existing `/call` plumbing and appends `/{name}/<subresource>` to the URI path. Subresource RBAC is enforced natively by the apiserver (a parent-resource grant does not cover `update` on `<subresource>`). Empty `subresource` is byte-identical to the old path — fully backward compatible. A read-side safety gate in `proxy.go` prevents a subresource GET from being mis-served the parent's cached body.
**Two lazy-eviction holes in the resolved cache** (#315, #316)  

[full note](notes/snowplow.md)

---

### [krateo-platformops/installer 0.3.346](https://github.com/krateo-platformops/installer/releases/tag/0.3.346) — 2026-09-30

**Portal 1.8.58** closes a live exposure: the password field in Settings → Users → New was rendered in plain text and its value passed through snowplow `/jq`. It is now `format: password` + `writeOnly: true`, so the value is masked in the UI and only reaches the `/call` write body. `reviewBeforeSubmit` is removed from that form.
**Requires frontend ≥ 1.6.83** to honour those keys. 1.6.83 has been live since installer 0.3.343, so the dependency is already satisfied in current deployments.
- **Portal 1.8.58** also adds a `my-drafts` RestAction that serves every builder from a single list, plus a controller drafts card widget (no page mounts it yet).

[full note](notes/installer.md)

---

### [krateo-platformops/portal 1.8.58](https://github.com/krateo-platformops/portal/releases/tag/1.8.58) — 2026-09-30

`form.settings-user-create` was writing the password secret from a plain-text input and displaying it in clear on the review page. The field is now `format: password` + `writeOnly: true`, and `reviewBeforeSubmit` is disabled for the password step. The group being granted is still confirmed before any write. The masking takes effect once the frontend honours those schema keys (krateo-platformops/frontend#424).
`restaction.my-drafts` and `list.my-drafts` previously named the supported draft kinds (page, blueprint) in three separate places: a filter, a resume-path branch, and the card range. The set of builders is now declared once in `_builder.tpl` (`portal.draftBuilders`), and all three read from it.
The controller builder is the first new kind to arrive via this path: its draft records (`draft-controller-<owner>-<slug>`) now appear in the My Drafts lists under `card.controller-builder-drafts`. Page and blueprint behaviour is unchanged.

[full note](notes/portal.md)

---

### [krateo-platformops/installer 0.3.345](https://github.com/krateo-platformops/installer/releases/tag/0.3.345) — 2026-09-30

- **core-provider 2.13.18 → 2.13.19** — the Ready rollup now names the unhealthy children it counted, up to three, in `resource/namespace/name` form. Previously the condition message reported a count ("1 of 86 managed children are not ready") with no further identification, requiring a manual sweep of all composition kinds to find the failing resource. The named set covers children that were unready or absent at read time; GET errors other than NotFound (Forbidden, transient failures) are still silent by design so a missing RBAC grant cannot break a healthy composition.
  Also in 2.13.19: a tier-2 coverage value that was recomputed and discarded every reconcile (making tier-2 status invisible), a fix for projected `ready=false` discarding failing children's names, and CI now runs PR checks regardless of base branch.
  **Note on `Ready.lastTransitionTime`:** this field records when the condition was last written, not when it last changed. Because the message now varies as the converging set changes, the timestamp will update more frequently than before.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.344](https://github.com/krateo-platformops/installer/releases/tag/0.3.344) — 2026-09-30

Fixes a permanent reconciliation deadlock: if a RestDefinition was deleted while it still owned CRDs, those CRDs retained its name in the `krateo.io/owned-by-restdefinition` annotation. Any subsequent OAS change on a different RestDefinition that touched the same CRD would raise `ErrOwnershipConflict` with no automated recovery path — manual annotation edits were the only way out.
**What was broken:** a leftover ownership annotation from a deleted RestDefinition was indistinguishable from a live second owner, so CRD regeneration was permanently blocked. On this platform a kog bump triggered exactly this: a RestDefinition entered `Ready=False`, Repository CRs lost `status.default_branch`, the builder-publish gate closed, and 35 LocalResources were pruned.
**What changed:** a CRD annotated with a *deleted* RestDefinition as its owner is now adopted by the reconciling RestDefinition instead of blocking. An unresolvable ownership lookup (RBAC or transport failure) still retries rather than adopting, so a transient API error cannot incorrectly hand a CRD to a second controller.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.343](https://github.com/krateo-platformops/installer/releases/tag/0.3.343) — 2026-09-30

**frontend + frontend-crds 1.6.83** — form fields marked `format: password` or `writeOnly: true` now render masked and are no longer sent to the snowplow `/jq` endpoint. They leave the browser only in the `/call` write body, are masked in the review and blast-radius confirm steps, are never drafted or prefilled, and `AuditRecord` retains only the status. Two adversarial security reviews were conducted upstream before this landed.
- **New CRD**: `builders.builders.templates.krateo.io` (group `builders.templates.krateo.io`, namespaced) added by frontend-crds 1.6.83, backing the Builder CR contract and plugin registry.
- **Composer engine** updated to read the Builder spec; behaviour-preserving with one routing bug fixed.

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.6.83](https://github.com/krateo-platformops/frontend/releases/tag/1.6.83) — 2026-09-30

Fields marked `format: password` or `writeOnly: true` in a Form schema are now treated as secrets end-to-end:
- **Never sent to `/jq`**: any `payloadToOverride` expression that names a secret field, reads the whole form (bare `.`, `..`, `getpath`, interpolation, etc.), or reaches a secret indirectly is refused in the browser before any network request. The refused expression is identified by name. Expressions that do not touch secrets continue to work and produce byte-identical `/jq` requests.
- **Never pre-filled**: secret fields are not populated from schema defaults, `initialValues`, refetch, saved drafts, or Autopilot drafts, and are excluded from the Autopilot field inventory.

[full note](notes/frontend.md)

---

### [krateo-platformops/oasgen-provider 0.25.0](https://github.com/krateo-platformops/oasgen-provider/releases/tag/0.25.0) — 2026-09-30

**Kubernetes 1.33 minimum.** The Helm chart now declares `kubeVersion: ">=1.33.0-0"`. The Observe path relies on CRD validation ratcheting (GA in 1.33, cannot be disabled from 1.33 onward) to skip re-validating status fields it does not modify. On an older cluster, `helm upgrade` will now refuse rather than proceed silently. Any cluster running a supported Kubernetes version is already above this floor.
**A deleted RestDefinition no longer permanently owns its CRDs.** (#137) The ownership check compared annotation strings instead of verifying that the named owner still exists. A deleted RestDefinition continued to block regeneration indefinitely; recovering required editing CRD annotations by hand. This surfaced as a 1h40m outage on a live cluster during a routine chart version bump, with the composition reporting `Ready=True` throughout. The controller now looks up the owner: a live owner still blocks, a confirmed-gone owner is displaced (an Event is raised), and a lookup failure (e.g. RBAC denial) returns `ErrOwnershipUndetermined` rather than adopting.
**findby no longer creates duplicate resources when list items need normalization.** (#145) List items were matched against the CR before `responseTransform`/field-mapping ran, so a field that differs in shape between the list response and the spec (e.g. `head` as an object in the list vs. a branch string in the spec) never matched. A no-match triggered a Create, producing a duplicate and then a 422 loop. Items are now normalized before matching.

[full note](notes/oasgen-provider.md)

---

### [krateo-platformops/frontend 1.6.82](https://github.com/krateo-platformops/frontend/releases/tag/1.6.82) — 2026-09-30

Five pure-logic modules land in `ui/src/pages/ControllerComposer/` as the data layer for the upcoming Controller Builder UI (T7):
- **oasImport** — parses OpenAPI 3.x JSON/YAML (including multi-document YAML streams), trims to selected paths with transitive `#/components` refs, enforces `BLUEPRINT_DRAFT_MAX_BYTES`, and supports the security schemes oasgen emits (basic/bearer/header apiKey; oauth2/openIdConnect skipped).
- **paletteModel** — groups parsed operations by first path segment with filtering support.

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.342](https://github.com/krateo-platformops/installer/releases/tag/0.3.342) — 2026-09-30

Bumps `model-configs` to 0.1.2.
This adds the `flashLow` ModelConfig slot (`gemini-flash-low`: Gemini 3.8 Flash at `reasoningEffort: low`). No existing agent is repointed; the slot is inert until something sets `componentValues.<agent>.modelConfig.name: gemini-flash-low`. This is a prerequisite pin — the snowplow-agent repoint follows separately once this slot is confirmed live.
**Note:** `reasoningEffort` is only effective on the agentgateway route path (provider OpenAI with `/llm/v1` baseUrl). A bare `helm template` using chart defaults renders the vertexAI branch, where `reasoningEffort` is intentionally absent; this is expected behaviour, not a broken feature.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.341](https://github.com/krateo-platformops/installer/releases/tag/0.3.341) — 2026-09-30

**TLS exposure now applies to every platform listener, not just the shared one.**
Previously, when path-mode TLS was enabled, only the shared `platform-http` listener was promoted to `platform-https:443` with `Terminate`. Component listeners pinned to their own entries were left on plaintext HTTP. Because all platform listeners share a single LoadBalancer Service (via the agentgateway controller), this produced a split outcome on the same public IP: the portal served HTTPS on :443 while HyperDX served plaintext HTTP on :3000 — the observability UI reachable from the internet over cleartext, gated only by HyperDX's own app login. Component listeners now inherit the same `protocol` and `certificateRef` as the shared listener. The certificate is issued for `exposure.tls.host`, which is valid on any port.
**`FRONTEND_URL` is no longer set by the installer for HyperDX.**

[full note](notes/installer.md)

---

### [krateo-platformops/core-provider 2.13.19](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.19) — 2026-09-30

**CDC: not-ready children are now named in the Ready condition**
The `Ready` condition previously reported "1 of 86 managed children are not ready" with no way to identify which child. Finding it required sweeping every kind under `composition.krateo.io` and checking individual CRs — ambiguous during a roll because compositions flap `Ready=False` transiently. In one incident this caused three wrong attributions in an evening.
The message now reads: "1 of 86 managed children are not ready: deployments/krateo-system/web". Up to three identifiers are shown, with "+K more" when there are additional failures, matching the existing cap on the `childFailed` branch. The resource kind in the identifier (`secrets/…`, `deployments/…`) also resolves the ambiguity between Kubernetes objects and compositions that "managed children" previously left open.

[full note](notes/core-provider.md)

---

### [krateo-platformops/snowplow 1.12.29](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.29) — 2026-09-30

`dirtyMarkTotal` was a single scalar counter, making it impossible to distinguish benign fan-out from anomalous dirty-mark storms. This release adds a structured attribution layer across two axes:
- **Emit (post-dedup, OTLP):** a `{path, cause, class}` distribution — `path` is `object_event|type_event`; `cause` covers `add_update/delete/degraded` (object events) and `crd_add/crd_delete/schema_relist/store_repair` (type events); `class` is `self/list_dep/exact_dep`. All writes go through a single `recordDirtyMarks` function so `Sum(buckets) == dirtyMarkTotal` by construction.
- **Submit (pre-dedup, per-source):** a count by submission mechanism (`watch/relist_bridge/reconcile`) — the only point where "which path submits the most events" can be answered soundly.

[full note](notes/snowplow.md)

---

### [krateo-platformops/installer 0.3.340](https://github.com/krateo-platformops/installer/releases/tag/0.3.340) — 2026-09-30

- **portal 1.8.56 → 1.8.57** — fixes a live regression introduced in 1.8.56 (shipped as 0.3.339) where every composition detail page resolved nothing for admin-level callers. Before the fix: 1 of 44 compositions resolved; after: 44 of 44.
  Root cause: portal-1.8.56 changed composition-detail, -editdef, -events, and -resources to fan out `found` as per-namespace LISTs over 46 kinds. snowplow's cluster-list collapse replaces a multi-namespace iterator with a single cluster list keyed on the **first** element's kind only, so every other kind went unread. The fix iterates unique kinds and issues one cluster-scope list per kind, plus a `userAccessFilter` so namespace-scoped tenants still see only their own compositions.
  **Known cost:** the `userAccessFilter` on these four high-traffic RestActions causes snowplow to decline their L1 cache puts (cache key does not fold UAF scope until snowplow v7/1.13.0). The composition-detail pages are now uncached until that snowplow release lands. Correctness was chosen over cache.

[full note](notes/installer.md)

---

### [krateo-platformops/portal 1.8.57](https://github.com/krateo-platformops/portal/releases/tag/1.8.57) — 2026-09-30

**Composition detail page resolved nothing on clusters with multiple composition kinds** (`restaction.composition-detail.yaml`, `restaction.composition-editdef.yaml`, `restaction.composition-events.yaml`, `restaction.composition-resources.yaml`)
1.8.56 changed these four REST-action templates to list each composition kind scoped to a namespace. snowplow's cluster-list collapse logic then replaced the per-kind iterator with a single cluster-wide list derived from the first kind only — every other kind went unread. On a real cluster with 44 compositions across many kinds, only one (whichever kind appeared first in snowplow's CRD order) resolved; all others showed header "composition", tag Unknown, empty rail, and an empty edit form.
The templates now request each kind cluster-scope (matching the approach used by the compositions-list page). snowplow's collapse path is not triggered for cluster-scope requests, so all kinds are read. A `userAccessFilter` on each step means snowplow lists as its service account and retains only items in namespaces where the calling user may list that kind, preserving namespace-scoped tenant isolation. The step's input gate (namespace + name required) is unchanged.

[full note](notes/portal.md)

---

### [krateo-platformops/snowplow 1.12.28](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.28) — 2026-09-30

**POST /call/read — body channel for large extras (#186)**
A new `POST /call/read` route accepts `{"extras":{...}}` in the request body instead of the `?extras=` query string. The query-string path was charged against gateway header budgets (Envoy 16 KiB, nginx 8 KB), causing 431 rejections for any read whose extras payload exceeded a few KiB (e.g. Autopilot `previewBlueprint`). The body channel is capped at 1 MiB and produces the same cache key as the query channel — no cold cache misses when switching. The route is read-only by construction; it cannot create or mutate even on a dispatch miss. Existing `GET /call` callers are byte-identical.
See `.release-notes/e2e/bench/...extras-body-channel-integration-2026-09-30.md` for the frontend integration guide (threshold guidance, POST-with-GET-on-404 rollout strategy).

[full note](notes/snowplow.md)

---

### [krateo-platformops/installer 0.3.339](https://github.com/krateo-platformops/installer/releases/tag/0.3.339) — 2026-09-30

Bumps snowplow (and its CRD chart) across three releases that were published while the installer sat on 1.12.24. Deploying this tag picks up everything in 1.12.25 and 1.12.26 as well; ancestry was verified via merge-base before collapsing.
The substantive change carried here is the read-independent maxEntryAge reaper for UAF-decline-FROZEN L1 cells (issue #248, shipped in 1.12.25). This does **not** reduce the UAF decline rate — the gate that declines Puts due to the restactions L1 key is unchanged until v7 in 1.13.0. What it does is bound the staleness of a widget-content cell that was cached and then frozen, by evicting it past `maxEntryAge` without waiting for a read.
To verify #248 is active after rolling:

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.338](https://github.com/krateo-platformops/installer/releases/tag/0.3.338) — 2026-09-30

**Correctness fix: proposal destinations are now driven entirely by values.**
Previously, the review job inferred destination repos by constructing `krateo-platformops/<component>` — three of those repos do not exist. The bad targets were:
- `krateo-platformops/kagent` → `krateo-agentiko/kagent`

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.6.81](https://github.com/krateo-platformops/frontend/releases/tag/1.6.81) — 2026-09-30

The "Use one that exists" picker in the Data modal now shows RESTActions that belong to the current draft, listed first under an **"In this draft"** group, before the cluster-wide list. Previously only cluster RESTActions were offered, so a second widget on the same page could not be bound to a RESTAction that had just been authored in the same draft session.
When picking a draft RESTAction, the template row pre-selects the widget's own data field (`data` for a PieChart, `dataSource` for a Table) and pre-populates the kind's widgetData paths, reducing the binding to a single field and expression.
Arrays of objects with declared sub-fields are now rendered as an `antd` Form.List — one card per row — instead of being collapsed into a raw JSON textarea. This means:

[full note](notes/frontend.md)

---

### [krateo-platformops/snowplow 1.12.27](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.27) — 2026-09-30

**Cache: stale content cells can no longer be resurrected after a DELETE eviction** (`fix(cache)` #323)
Three content-cell write paths — `cluster_list`, `PutRAFullList`, and `widget_content` — were not generation-guarded. A DELETE eviction landing during a concurrent re-resolve could let the stale pre-delete body be written back, with the window lasting up to the 86 400 s max-age TTL. Each carrier now captures the cell's generation before its resolve and refuses the tail write (`PutIfGen`) if a DELETE has moved it in the interim. The unused `PutRAFullListPinned` (zero call sites) is removed rather than left as an unguarded write path.
**Cache: store-verification forced LIST no longer emits false reflector-transition warnings** (`fix(cache)` #263)

[full note](notes/snowplow.md)

---

### [krateo-platformops/nightly-review 0.1.28](https://github.com/krateo-platformops/nightly-review/releases/tag/0.1.28) — 2026-09-30

Proposal destinations are no longer inferred by the model or hardcoded. Every component's target repository and path prefix must be declared in `config.destinations.components` in `values.yaml`. Prompt proposals land at the path declared under `prompt.path`; a component with no `prompt` block receives no prompt proposal.
When no destination is configured for a component:
- `target.repo` is cleared (not guessed)

[full note](notes/nightly-review.md)

---

### [krateo-platformops/frontend 1.6.80](https://github.com/krateo-platformops/frontend/releases/tag/1.6.80) — 2026-09-30

- **Charts no longer stay blank after data arrives late.** `PieChart` and `LineChart` show a placeholder while they have no data, which meant the measured container did not exist at mount. `useMeasuredWidth` attached its `ResizeObserver` only once at mount, so the observer never fired, the width stayed 0, and the chart remained empty even after its data loaded. This was reproducible in Portal Builder: binding a pod-sizing pie chart to a Snowplow data source yielded four resolved slices but a blank canvas. The hook now uses a callback ref and attaches the observer whenever the element appears, so late-mounting containers are handled correctly.

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.337](https://github.com/krateo-platformops/installer/releases/tag/0.3.337) — 2026-09-30

This is an ordered pair — the CRD pin must land before the controller. Rolling 0.1.26 alone is unsafe; 0.1.27 carries both changes.
**Alert proposals were silently failing.** `config.targets` maps a proposal kind to a fixed `{repo, pathPrefix}`, and for `Alert` the service now replaces whatever the model guessed. The model was emitting `krateo-observability` — wrong owner prefix and wrong repo name — so every Alert proposal failed `TargetResolved` with a format rejection that never reached GitHub. This is fixed.
**`*_TOKEN` env vars were not redacted.** The key pattern matched `access_token` but not `token`, so `TARGET_CHECK_TOKEN=<value>` passed through the denylist unredacted. `token` and `secret_key` are now included, using the same word-boundary class as the `DB_PASSWORD=` fix at 0.1.23.

[full note](notes/installer.md)

---

### [krateo-platformops/nightly-review 0.1.27](https://github.com/krateo-platformops/nightly-review/releases/tag/0.1.27) — 2026-09-30

- **Redaction now covers any key named `token` or `secret_key`, regardless of value shape.**
  0.1.26 added `TARGET_CHECK_TOKEN` to the review pod's environment. A classic GitHub PAT (`ghp_…`) was already caught by its value pattern, but a token-scoped key whose value matched no known shape was left in the clear — only `access_token` was in the key allowlist, not the bare word `token`. Both `token` and `secret_key` are now treated as sensitive key names. Token-count strings (`max_tokens=4096`, `totalTokens: 221497`) and ordinary prose are unaffected.
Files changed: `proposals.py`, `tests/test_redact_key_names.py`.

[full note](notes/nightly-review.md)

---

### [krateo-platformops/nightly-review 0.1.26](https://github.com/krateo-platformops/nightly-review/releases/tag/0.1.26) — 2026-09-30

`config.targets` maps a resource kind to a `{repo, pathPrefix}` pair. `Alert` previously
landed in the wrong repository; it now defaults to
`krateo-platformops/observability` under

[full note](notes/nightly-review.md)

---

### [krateo-platformops/installer 0.3.336](https://github.com/krateo-platformops/installer/releases/tag/0.3.336) — 2026-09-30

Fixes a false positive in the `encodingEvasion` guardrail that was blocking Krateo's own identifiers and silently dropping an agent from nightly review coverage.
Krateo uses strings like `<user>-clientconfig` in snowplow source and tool output. The previous `<\|?(system|im_start|im_end|endoftext|assistant|user)\|?>` regex matched bare `<user>` as a role-delimiter injection signal, causing the snowplow-agent's analyse call to be 403'd. The agent was unreviewable without any obvious operator alert — the failure only surfaced because the run recorded the error verbatim in `evidence[agent-analysis].agents[]`.
The rule is now split: role tokens (`system`, `assistant`, `user`) require their pipes; special tokens (`im_start`, `im_end`, `endoftext`) keep optional pipes. The `###` rule gains case-insensitive multiline matching and requires a standalone header or colon suffix.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.335](https://github.com/krateo-platformops/installer/releases/tag/0.3.335) — 2026-09-30

- **krateo-autopilot 0.6.1 → 0.6.2** — prompt fix: the page-brief rule no longer quotes the anti-pattern it prohibits. In 0.6.1 the counter-example string was present verbatim (labelled as wrong), and autopilot copied it into a generated brief. 0.6.2 states the rule without including the bad phrasing.
**Verification note from the commit:** confirm the change took effect by checking `config-hash` on `deploy/autopilot` — it must move from `13533324902980676084`. Pod readiness alone does not prove the updated prompt reached the pod; check the mounted secret, not the ConfigMap.

[full note](notes/installer.md)

---

### [krateo-platformops/snowplow 1.12.26](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.26) — 2026-09-30

**Cache: generation-guarded Put closes the resurrection race on directly-served L1 carriers** (#189, #330)
A request-path resolve that ran concurrently with a DELETE-eviction of the same key could resurrect the pre-delete body: the resolve captured the old value before eviction, then wrote it back via a plain `Put` after eviction completed. The stale body was then served.
Each resolved-cache carrier now captures a per-key generation before its resolve (`CaptureGen`) and writes through `PutIfGen` / `ReplaceIfGen`. The write is refused under a single mutex critical section if the generation moved since capture. Tombstone lifetime is derived from the server's `http.Server` `WriteTimeout` — no new environment variable. Affected carriers: restactions dispatch, the refresher (`resolve_populate`), apistage content serve, and the widget dispatcher.

[full note](notes/snowplow.md)

---

### [krateo-platformops/installer 0.3.334](https://github.com/krateo-platformops/installer/releases/tag/0.3.334) — 2026-09-30

Snowplow bumped from 1.12.22 to 1.12.24. The primary reason is a silent credential leak that was not addressed by the earlier 1.12.22 roll.
**What was broken:** When a pipeline stage had a nil `EndpointRef` and the resolved client used certificate authentication (a user `<user>-clientconfig`), snowplow's `isSA=false` path bypassed the guard introduced in #271. Because cert-auth has no bearer round-tripper to suppress existing headers, the stray `Authorization: Bearer <user-JWT>` header was sent on the wire — and the dial **succeeded silently**. This was live on cluster 057 from before 1.12.22 until this roll. It does not produce a 401, so SAR-401 counters cannot detect it by construction.
**Fix:** The bare `EndpointRef == nil` disjunct is dropped entirely. Only two callers legitimately attach a Krateo JWT: an explicit `ExportJWT` opt-in, and snowplow's own JWT-gated `/call` loopback (matched by `parsedHostEqualsSelf`).

[full note](notes/installer.md)

---

### [krateo-platformops/snowplow 1.12.25](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.25) — 2026-09-30

**Cache: UAF-decline-frozen L1 cells are now reaped** (`fix(cache)` #248)
Cells whose refresh was permanently suppressed by a UAF-decline were never evicted because both TTL and `maxEntryAge` are only enforced inside `Get`. A cell nobody reads froze indefinitely (observed: 143 widget cells at ~19 h median on krateo-057). A new read-independent reaper runs on the existing `startResolvedCacheSummary` tick, evicts entries that are both refresh-suppressed and past `maxEntryAge`, and re-validates under lock to close the walk→evict TOCTOU. After eviction the cell is served live on its next read rather than returning stale frozen data. Bound on staleness: `maxEntryAge` + one summary tick (~24 h 05 m at the 300 s / 86400 s defaults). A new `suppressed_resident` gauge appears in stats and the summary line.
**Cache: RBAC sub-gen no longer rotates on label-only role writes** (`fix(cache)` #257)

[full note](notes/snowplow.md)

---

### [krateo-platformops/snowplow 1.12.24](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.24) — 2026-09-30

- **JWT leak on nil-endpointRef dials fixed (#292).** A nil-endpointRef stage that resolves to a user's `<user>-clientconfig` was still appending the Krateo authn JWT to the outbound request. Because clientconfig uses cert-auth, the JWT was presented on the wire to the apiserver in plain sight. The bare `EndpointRef==nil` disjunct in `bearerAppendForStage` is now dropped. ExportJWT opt-in and the self-loopback path (#57) are unaffected.
- **Transient discovery errors no longer retract confirmed GVR servability (#217).** `resourceTypeServed` returned a bare bool and folded a transient error (timeout, 5xx) into "not served", causing `applyConfirmLocked` to retract a granted confirmation on a blip — stopping the informer and degrading dep events to dirty-marks. Conjunct-4 is now three-state: only a definitive absent answer (successful empty list, authoritative 404/410) retracts; a transient error fails open and leaves the confirmed state intact. New counter `snowplow_informer_confirm_retained_unknown_total{reason}` is non-zero during a blip episode.
- **AWS-auth SigV4 nil-pointer panic fixed (#232).** `httpFetchAllowingNonJSON` defaulted a nil Verb to GET for the HTTP request but did not carry that value onto `RequestInfo.Verb`. The AWS-auth client builder dereferenced `RequestInfo.Verb` unguarded, causing a nil-pointer panic. Fixed at the delegation boundary. Dormant on clusters without an AWS-auth endpoint, but one config away.

[full note](notes/snowplow.md)

---

### [krateo-platformops/installer 0.3.333](https://github.com/krateo-platformops/installer/releases/tag/0.3.333) — 2026-09-30

Pins portal and portal-agents to 1.8.56, which fixes at the source the malformed-dial class that was generating `//`-fallback API paths across 19 RestActions. The three remaining dial shapes after snowplow 1.12.22's DNS-invalid guard were:
- `review-proposal` — phase-1 prewarm resolved with `extras=nil`, producing a `//`-prefixed path
- `blueprint-detail` / `composition-architecture` — had no `dependsOn` and raced `compdef` on map order, causing a sentinel fake GVR (`none.krateo.io/v1/none`) to be dialled; this shape is DNS-valid and therefore could not be caught by the snowplow guard

[full note](notes/installer.md)

---

### [krateo-platformops/snowplow 1.12.23](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.23) — 2026-09-30

**Cache:** A templated-namespace empty-fan LIST no longer records a cluster-wide `(gvr,"","*")` dependency edge for a namespaced resource (#300, closes #299).
Previously, when `ParseAPIServerListDepSkeleton` short-circuited on an empty-fan path whose namespace segment was a template variable, it fell back to recording `ns=""` — which is the correct scope for a cluster-scoped resource but produces an over-broad cluster-wide edge for a namespaced one. Invalidation was still correct (over-marking), but the blast radius was larger than necessary and dependent on the RA corpus.
Now, if the resource is namespaced and the namespace is unknown (templated), the parser declines (`ok=false`) and defers to the existing `#285` seed re-walk fence and TTL — the same bounded residual already accepted for templated GVRs. `ns=""` is recorded only when the path genuinely has no `/namespaces/` segment (i.e. the resource is cluster-scoped). A static namespace is recorded verbatim, unchanged.

[full note](notes/snowplow.md)

---

### [krateo-platformops/portal 1.8.56](https://github.com/krateo-platformops/portal/releases/tag/1.8.56) — 2026-09-30

A step whose path depends on a page input (route param, name, namespace, etc.) was previously executing during snowplow's Phase-1 walk, when those inputs are not yet available. Missing params collapsed to `//` in the path, producing a flood of malformed requests that `continueOnError` silently swallowed. In one 20-minute window on 1.8.55, this generated 601 GETs to `.../builderpublishes/review-`, 358 to `/apis/none.krateo.io/v1/none`, and 67 to `/api/v1/namespaces//configmaps/-architecture`, all 404s.
Each affected step is now gated on its input via a `dependsOn.iterator` that yields nothing when the input is absent; snowplow skips the request entirely for an empty iterator.
Pages and steps corrected:

[full note](notes/portal.md)

---

### [krateo-platformops/installer 0.3.332](https://github.com/krateo-platformops/installer/releases/tag/0.3.332) — 2026-09-30

**snowplow 1.12.21 → 1.12.22** closes a live credential leak (#271). When a
`nil` endpoint-ref PREWARM stage carried a Krateo authn JWT and targeted the
ServiceAccount endpoint, `bearerAppendForStage` injected that JWT into the

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.6.79](https://github.com/krateo-platformops/frontend/releases/tag/1.6.79) — 2026-09-30

- **Autopilot:** The delegation label and its brief no longer run together as one word. In the live-activity row, the label now carries a right margin so there is visible space between it and the adjacent mono brief (e.g. "frontend-agent" and "Build a page…" are correctly separated).

[full note](notes/frontend.md)

---

### [krateo-platformops/snowplow 1.12.22](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.22) — 2026-09-30

**Cache: degraded-probe deletion left harvested copy resident** — when a refresher confirmed a 404 during a degraded-probe self-eviction, `notifyObjectGone` was never fired (it only triggered on `objAbsent` events). The L1 entry was evicted but the harvested copy stayed in memory; the next seed re-Put the deleted object for the pod's remaining lifetime. `EvictSelfGone` now fires `notifyObjectGone` unconditionally on a 404, sourcing the coordinate from the refresher's own held entry rather than the event path, closing the LRU/TTL pre-eviction race. (#216, #297)
**Cache: cold empty fan-out not invalidated on subsequent CR ADD** — the empty-fan short-circuit in `collapseOrFanoutPlan` returned before the edge-3 recorder ran, so no `(gvr, ns, *)` LIST edge was recorded. A later CR ADD would dirty-mark nothing, producing a stale-negative cache hit. A new `cache.ParseAPIServerListDepSkeleton` records the static-GVR LIST edge at the short-circuit point. (#279, #298)
**RESTAction: user Krateo JWT leaked onto SA-endpoint dials** — a `nil` `endpointRef` prewarm stage carrying the cohort's Krateo JWT resolved to the SA endpoint; because the JWT was appended before client-go's round-tripper, the SA token was never presented, causing apiserver 401s and leaking the user JWT. The fix gates JWT appending on `isSA`: JWT is never appended on an SA dial; all other credential paths (cert-auth, loopback) are byte-identical. (#271, #296)

[full note](notes/snowplow.md)

---

### [krateo-platformops/installer 0.3.331](https://github.com/krateo-platformops/installer/releases/tag/0.3.331) — 2026-09-29

- **frontend / frontend-crds 1.6.78** (skipping 1.6.77, which was never rolled). Both pins move together in `chart/files/component-pins.yaml`. The CRDs are byte-identical to 1.6.76 outside `Chart.yaml`, so there is no CRD surface change and no ordering constraint between the CRD chart and the app chart.
  Three changes ship in this image:
  - **Autopilot rail label** — the live-activity label in the Autopilot rail no longer collapses to a single letter beside a long request name.

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.6.78](https://github.com/krateo-platformops/frontend/releases/tag/1.6.78) — 2026-09-29

**"Not found" flash on edit.** Editing a page deleted every widget name and re-posted it, causing a brief window where widgets showed "Not found" cards. Writes now use merge-PATCH for existing names, POST for new ones, and DELETE only for names that were removed — in that order. A POST that hits an orphan (409) falls back to PATCH; a PATCH that finds the object gone (404) falls back to POST.
**RESTActions appeared as layout nodes on the canvas.** The object tree was emitting RESTActions as root nodes, so the canvas rendered them as layout boxes. They now appear attached to the widget that reads them (`dataSource` on the data tag). This also prevents a RESTAction that shares a name with a widget from shadowing that widget.
**First row of a virtual table was clipped.** When a table had 100 or more rows, the virtual list's scroll-jump correction opened the list scrolled down past the first row. The row height estimate now accounts for wrapped cells. Non-virtual tables are unaffected.

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.330](https://github.com/krateo-platformops/installer/releases/tag/0.3.330) — 2026-09-29

Two changes shipped together because the CRD must be updated before the app; 0.1.24 was never rolled and is carried inside 0.1.25.
**Agent analysis (0.1.24):** the nightly review now runs a per-agent analysis pass. For each agent with sessions in the review window it calls the tool-less reviewer with the full conversation and that agent's system prompt (read from `*-prompts-eng` ConfigMaps in the release namespace). Bounded by `config.agentAnalysis`: `maxAgents` 8, `excludeAgents ["*-bench"]`, `corpusMaxChars` 16000, `timeoutSeconds` 300 per call, `totalSeconds` 1500. New RBAC is `get` on `agents.kagent.dev` and `get` on ConfigMaps in the release namespace only; no Secrets access.
0.1.24 also fixes a redaction gap: the denylist matched on `\b`, which does not fire after an underscore, so `KAGENT_DB_PASSWORD=`, `PGPASSWORD=`, `MY_API_KEY=`, `CLICKHOUSE_PASSWORD=` and similar patterns were not redacted. This was latent before tool-call content reached the model; 0.1.24 is the first release where that content is present.

[full note](notes/installer.md)

---

### [krateo-platformops/nightly-review 0.1.25](https://github.com/krateo-platformops/nightly-review/releases/tag/0.1.25) — 2026-09-29

The analyse stage added in 0.1.24 extended run time by up to ~25 minutes, but the CronJob had no `activeDeadlineSeconds`. A call that stalled would hold the slot indefinitely; with `concurrencyPolicy: Forbid`, every later night would be silently skipped.
This release adds a deadline to the Job and graceful shutdown handling to the runner:
- **`jobDeadlineSeconds`** — new Helm value (default `3600`, minimum `600`) wired to the Job's `activeDeadlineSeconds`. Adjust it if your runs consistently need more than an hour.

[full note](notes/nightly-review.md)

---

### [krateo-platformops/installer 0.3.329](https://github.com/krateo-platformops/installer/releases/tag/0.3.329) — 2026-09-29

- **snowplow 1.12.19 → 1.12.21** (both `snowplow` and `snowplow-crd` pins move together): adds a diagnostic field `sa_dial` to the three api-call-failure log sites in `dispatchOneCall`. When `sa_dial=true` the 057 "subjectaccessreviews … Unauthorized" errors indicate a stale SA-endpoint token; when `false`, a rejected per-user clientconfig. This splits previously ambiguous error lines so each points at its own root cause. The two tags are rolled as one pin flip because 1.12.21 is a strict superset of 1.12.20 and each flip carries a brief window where dependents can sit unready. The 1.12.21 content beyond the diagnostic (a shadow-parity hook defaulting OFF, no helm values wired) is inert at deploy time.

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.6.77](https://github.com/krateo-platformops/frontend/releases/tag/1.6.77) — 2026-09-29

- **Autopilot:** In the live-activity row, a delegation's label (e.g. "asking core-provider-agent") was being squeezed to a single character wide when placed next to a long request brief. The label is now fixed-width and no longer shrinks; the request text takes the remaining space and wraps when the rail is narrow.

[full note](notes/frontend.md)

---

### [krateo-platformops/snowplow 1.12.21](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.21) — 2026-09-29

Added a shadow-parity hook on the seed/populate path (`seedOneRestaction` / `seedOneWidget`) so that a fresh-pod boot-walk now measures **cohort parity** under the v7 key scheme. The earlier hook (#266) only covered `ServeHTTP`, leaving the seed path — the primary v7-key leak vector — unobserved.
The hook ships **dark** (`rbac.ShadowParityEnabled` defaults off); no runtime behaviour changes until the flag is flipped. Four accounting buckets (`passthrough`, `allow_bearing`, `rbac_denied`, `rbac_gated_no_check`) sum to `installs_total` and three invariants are verified by tests.
**Files changed:** `phase1_pip_seed.go`, `shadow_parity_hook.go` (new), `shadow_parity_seed_test.go` (new, 404 lines of tests).

[full note](notes/snowplow.md)

---

### [krateo-platformops/nightly-review 0.1.24](https://github.com/krateo-platformops/nightly-review/releases/tag/0.1.24) — 2026-09-29

A new `analyse` stage runs between gather and ask. For each kagent agent with sessions in the review window, the reviewer reads that agent's full conversation history — questions, replies, tool calls, tool results, and delegations — along with its current prompt (resolved from the ConfigMaps named in the `promptTemplate`). It returns an assessment covering failure patterns, prompt findings, recurring needs, what was served well, and a summary. Only the bounded assessment reaches the main review, never a raw transcript.
Results are recorded under `evidence["agent-analysis"]`, `status.agentAnalysis.assessments`, and `status.usage` (per-call and totals). An `analyse` step appears in the run record. All fields are declared; the declared-fields test now also enforces `maxLength`/`maxItems` limits.
Budgets for this stage (`config.agentAnalysis`) are declared separately from `evidenceMaxChars` in `values.schema.json` and `values.yaml`.

[full note](notes/nightly-review.md)

---

### [krateo-platformops/snowplow 1.12.20](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.20) — 2026-09-29

- **Cache / REST actions:** `sa_dial` is now logged at the three `api-call-failure` sites in `dispatchOneCall`, making recurring SAR-401 errors self-identifying. `sa_dial=true` indicates a stale service-account endpoint token (the gap introduced in #267); `sa_dial=false` indicates a rejected per-user client config. No behaviour change — diagnostic only.

[full note](notes/snowplow.md)

---

### [krateo-platformops/installer 0.3.328](https://github.com/krateo-platformops/installer/releases/tag/0.3.328) — 2026-09-29

- **portal 1.8.55** — completes the Platform Review feature: `/reviews` with Proposals and Runs tabs, admin-tier detail routes, 70 review templates, and decision forms. Reject and "record as change request open" write `spec.decision` using the caller's token.
  This pin was held until the prerequisite CRD (nightly-review 0.1.23, shipped in 0.3.327) was confirmed live via a write-and-read-back probe rather than a version comparison. Against the prior CRD (0.1.22), a Reject PATCH returns HTTP 200 with the field silently pruned — the UI would report success but the cluster would never record the decision. The probe also confirmed the MutatingAdmissionPolicy is active: `decidedBy` is stamped with the real authenticated identity and cannot be spoofed by the caller.
  Phase logic: effective phase is decision-first, with Merged status as the only override. Actions are gated by phase — Proposed shows both Reject and approve, PrOpen shows Reject only, all other phases show neither. Reject reason is optional. Supersedes 1.8.53 and 1.8.54.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.327](https://github.com/krateo-platformops/installer/releases/tag/0.3.327) — 2026-09-29

Pins `nightly-review-crd` to 0.1.23 and `nightly-review` (app) to 0.1.23. This is **step 1 of an ordered pair** — portal 1.8.55 must not be deployed until the CRD component reports Ready.
**Why the order matters:** 0.1.23 adds `spec.decision` (`claim`, `decidedAt`, `decidedBy`, `phase`, `reason`) as a structural field. Portal 1.8.55 writes that field from 24 templates. Against the 0.1.22 CRD, a PATCH returns HTTP 200 and silently stores nothing — a Reject the UI reports but the cluster never records.
The installer dependency declaration (`deps: [nightly-review-crd, kagent, krateo-observability]`) ensures Pass B holds the app until the CRD component is Ready, so the ordering is enforced automatically within a single installer version.

[full note](notes/installer.md)

---

### [krateo-platformops/portal 1.8.55](https://github.com/krateo-platformops/portal/releases/tag/1.8.55) — 2026-09-29

The proposal action buttons and reject form have been updated to match the decision schema introduced in `nightly-review` 0.1.23.
**What changed:**
- **Effective phase** is now derived from `spec.decision.phase` first; `status.phase` is used only when the status is `Merged`. This corrects which actions are offered when a decision has already been recorded.

[full note](notes/portal.md)

---

### [krateo-platformops/portal 1.8.54](https://github.com/krateo-platformops/portal/releases/tag/1.8.54) — 2026-09-29

The `/reviews` section is now the complete Platform Review UI: **Proposals** (default) and **Runs** tabs, individual proposal and run detail pages, and two decision actions.
**Proposals list**
- Proposals are grouped by `spec.subject`, newest first. A superseded proposal is counted against the one that replaced it, following the chain to its end; legacy proposals without a subject stand alone.

[full note](notes/portal.md)

---

### [krateo-platformops/nightly-review 0.1.23](https://github.com/krateo-platformops/nightly-review/releases/tag/0.1.23) — 2026-09-29

**`spec.decision` — human decisions on Proposals** (#33)
A portal user can now record a decision on a Proposal without needing write access to `proposals/status`. The decision is written as `spec.decision` using the user's own token (matching the `spec.lifecycle` pattern), and the service mirrors it to `status` at the start of every run.
- New `spec.decision` fields: `phase` (`PrOpen` | `Rejected`), `reason`, `decidedBy`, `decidedAt`, `claim` (`PrOpen` requires a claim).

[full note](notes/nightly-review.md)

---

### [krateo-platformops/installer 0.3.326](https://github.com/krateo-platformops/installer/releases/tag/0.3.326) — 2026-09-29

- **snowplow 1.12.19**: fixes a live staleness bug where shared-RA widgets (including the compositions datagrid) served stale rows for up to ~1 hour after a backing mutation, because the fast-path serve recorded no invalidation edge. Also carries forward the `/debug/shadow-parity` toggle route (1.12.17) and allow/deny split (1.12.18), both still dark and inert.
- **frontend 1.6.76**: fixes incorrect "Autopilot thread" attribution on drafts composed by hand. Attribution now requires an Autopilot proposal to have actually modified the draft.
Neither component carries a CRD change (verified byte-identical outside Chart.yaml). No two-version ordering constraint applies — a single installer version covers both.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.325](https://github.com/krateo-platformops/installer/releases/tag/0.3.325) — 2026-09-29

- **nightly-review bumped to 0.1.22** (`chart/files/component-pins.yaml`). This is a CRD-before-app upgrade; one installer run is sufficient because `nightly-review` already declares `deps: [nightly-review-crd, kagent, krateo-observability]`, so Pass B holds the app until the CRD component is Ready.
**Bug fix — `evidence.*.queries` silently dropped on every write.** The field has recorded real bound SQL since 0.1.15, but the apiserver discarded it on each write because the field was never declared. This is now fixed. The companion field `evidence[].query` (which the model invented and 0.1.16 stopped writing) remains absent.
**`TargetResolved` condition added.** Proposal targets are now verified. Private or nonexistent repos are reported as `NotFoundOrPrivate` rather than invented — anonymous GitHub returns 404 for both and the condition message makes that explicit. No token added.

[full note](notes/installer.md)

---

### [krateo-platformops/nightly-review 0.1.22](https://github.com/krateo-platformops/nightly-review/releases/tag/0.1.22) — 2026-09-29

- **Private repos no longer reported as missing.** An anonymous GitHub check returns 404 for both private and non-existent repos. `TargetResolved=False` now carries reason `NotFoundOrPrivate` instead of `RepoNotFound`, so reviewers won't see "repo not found" for repos such as `krateo-agentiko/krateo-autopilot` and `incident-agent` that are intentionally private and are valid proposal targets.
- **Open PRs are no longer retired when a same-file replacement proposal arrives.** The target index now covers only `Proposed` proposals, matching the subject index. Previously a same-file replacement could retire a `PrOpen` proposal, orphaning the pull request that a person had opened from it.
- **Stale confidence-cap claim removed from PR bodies.** The PR body no longer references the confidence cap that was removed in a prior release.

[full note](notes/nightly-review.md)

---

### [krateo-platformops/nightly-review 0.1.21](https://github.com/krateo-platformops/nightly-review/releases/tag/0.1.21) — 2026-09-29

This release is a single large commit that fixes several silent failures observed on a live cluster (057, 2026-09-29). No breaking changes; one new opt-in default.
A single chart-inspector failure was producing multiple Alert proposals across several repositories with no supersession, because the only stable identity was the exact fingerprint and the model picks a different `target` each night. A new `spec.subject` field (`component/signal`, lowercase kebab, normalised in code) is added to the Proposal CRD. A new proposal whose kind and subject match an existing `Proposed` one supersedes it, with `supersededBy` now written for the first time (the field was declared since 0.1.1 but never set). Kind is part of the key so an Alert and its Documentation sibling do not retire each other. Proposals with a null subject never group, preserving existing legacy records. `PrOpen` proposals are excluded from supersession.
All thirteen Alert proposals on the test cluster were invalid: eleven referenced `PrometheusRules`, two used an invented `monitoring.krateo.io` group — neither CRD exists on the cluster. The prompt now carries the live `observability.krateo.io/v1alpha1` Alert spec read from the cluster at runtime. Anything that does not conform is dropped with a logged note.

[full note](notes/nightly-review.md)

---

### [krateo-platformops/snowplow 1.12.19](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.19) — 2026-09-29

**Shared-RA widgets (including the north-star compositions datagrid) no longer go stale.**
Edge-3 dependency edges — the resources an RA reads internally — were only recorded while the RA stages executed under the widget's L1 cache key. Any serve path that bypassed the stages produced a cell with no edge on its backing data, so informer events never invalidated it.
Two paths triggered the problem:

[full note](notes/snowplow.md)

---

### [krateo-platformops/frontend 1.6.76](https://github.com/krateo-platformops/frontend/releases/tag/1.6.76) — 2026-09-29

- **Drafts:** A draft is now attributed to an Autopilot thread only when Autopilot actually changed it. Previously, autosave latched the active rail thread on a draft's first save regardless of what triggered it, so a fully hand-composed chart was incorrectly labelled as an "Autopilot thread" and showed a misleading "Autopilot's thread is re-linked" resume banner. Now the Autopilot thread is recorded only when an agent proposal (compose, chart, `previewBlueprint`, or `previewPage`) edits the held draft; hand-composed drafts carry no thread attribution.

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.324](https://github.com/krateo-platformops/installer/releases/tag/0.3.324) — 2026-09-29

Pins portal to 1.8.53, completing the ordered upgrade pair started in 0.3.323 (frontend-crd 1.6.75).
**What changed in portal 1.8.53:**
- Adds RESTActions `my-drafts` and `unowned-drafts`.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.323](https://github.com/krateo-platformops/installer/releases/tag/0.3.323) — 2026-09-29

This tag must be applied **before** the companion portal 1.8.53 installer bump. The ordering is load-bearing: portal 1.8.53 writes Listys that use the new `spec.widgetData.itemTemplate.rowActionsDisplay` field. Under the old CRD that field is structural (not under a `x-kubernetes-preserve-unknown-fields` subtree), so Kubernetes silently prunes it on apply — no error, no event, row actions simply never render. The CRD must be live first.
- **frontend-crds 1.6.75** adds `spec.widgetData.itemTemplate.rowActionsDisplay` to the Listy CRD. The field is structural and was absent in 1.6.73.
- **Draft records kernel** (frontend 1.6.75, supersedes 1.6.73–1.6.74): every form edit is previewed and stored, restorable when a user abandons the flow. Includes autosave, resume, adopt, and discard flows.

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.6.75](https://github.com/krateo-platformops/frontend/releases/tag/1.6.75) — 2026-09-29

**Listy: keyboard activation inside navigable rows now reaches the control** — the row's Enter/Space handler was intercepting key events from any element inside the row, not just the row itself. This caused Enter on a row-actions kebab (⋮) to navigate the row instead of opening the menu, and Enter on a card action button to navigate instead of running the action. The row now checks `event.target === currentTarget` before handling, so controls inside default, tree, card, and rich row variants all receive their own key events correctly.

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.322](https://github.com/krateo-platformops/installer/releases/tag/0.3.322) — 2026-09-29

Bump `nightly-review` to 0.1.20.
Fixes a permanent false-positive in the nightly review agent: session rows outlive the agent that created them, so a deleted agent would be reported as `IDLE 21d` indefinitely and keep generating pruning proposals even after it was already removed. The fix gates stale/rare/active classification on the deployed agent set, not session rows alone. If the deployed set cannot be read, the source over-reports with an existing note rather than silently reporting nothing.

[full note](notes/installer.md)

---

### [krateo-platformops/portal 1.8.53](https://github.com/krateo-platformops/portal/releases/tag/1.8.53) — 2026-09-29

Both `/blueprint-builder` and `/portal-builder` now show a **Your drafts** card listing the current user's in-progress draft records. `/portal-builder` also shows an **Unowned drafts** card for preview roots that have no draft-owner label.
Each list is a Listy with per-row action buttons matching the approved mockup:
- **Your drafts**: Resume (primary) navigates to the composer with `?resume=<record>`; Remove from list deletes the record after a standard confirm.

[full note](notes/portal.md)

---

### [krateo-platformops/nightly-review 0.1.20](https://github.com/krateo-platformops/nightly-review/releases/tag/0.1.20) — 2026-09-29

- **Retired agents no longer produce permanent false findings.** Session rows outlive the agent that created them, so after an agent was deleted its sessions remained and it continued to be reported as idle indefinitely — generating a prune proposal every night even after the prune had been carried out. `stale`, `rare`, and `active` findings were derived from session rows alone; only `never` was gated on the deployed set. All four finding types are now intersected with the deployed set, so a session belonging to a retired agent is treated as history, not a live problem. If the deployed set cannot be read, the code falls back to reporting every seen agent and flags that the comparison was unavailable, preferring over-reporting with an explanation over silently suppressing live issues.
- The gate test for the deployed-set intersection is now AST-based rather than a source-text slice. The previous version passed even with the gate removed because a neighbouring assignment contained the same string within the slice window. The new test parses the function, locates each `stale`/`rare`/`active` assignment, and walks its own expression tree to confirm the `k in live` guard is present — verified in both passing and failing states.
**Files changed:** `evidence.py`, `tests/test_review_bookkeeping.py`

[full note](notes/nightly-review.md)

---

### [krateo-platformops/frontend 1.6.74](https://github.com/krateo-platformops/frontend/releases/tag/1.6.74) — 2026-09-29

Drafts are now autosaved to a ConfigMap in the preview sandbox while you work (debounced ~2 s). A closed or crashed tab loses at most the last ~2 s of edits. Composer headers show **Saving…**, **Saved · HH:MM**, or **Not saved — \<reason\>**.
Both the Blueprint Composer and the Page Composer accept a `?resume=<record-name>` query parameter to restore a previously saved draft. Undo history starts at the restored tree; Publish re-arms only when the rendered hash matches the restored tree.
Closing a draft no longer discards it — a pending save is flushed on close and the record is preserved. The close-confirm dialog now says the draft stays saved when a record exists; the discard warning is shown only when there is no record.

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.321](https://github.com/krateo-platformops/installer/releases/tag/0.3.321) — 2026-09-29

Bumps the `nightly-review` chart pin from 0.1.18 to 0.1.19. Two fixes ship together:
**Window bug fixed — absence is now visible.** The previous release made `kagent-sessions` return data, but the results were useless because the query filtered rows by `updated_at`, meaning any agent that had never been used (or had been idle long enough to fall outside the window) had no row and therefore could not appear in proposals. The fix retains the window only as a marker on existing rows; it no longer restricts which agents are returned. Agents with zero sessions or very old sessions are now surfaced.
**New cluster-scoped RBAC grant ships with this pin.** Seeing agents with no sessions requires `list` on `kagent.dev/agents` cluster-wide. That permission was absent before this change (`can-i list agents` returned no). The grant is now declared in the chart and arrives automatically when this pin is rolled. Without it the source degrades silently rather than failing — which matches the same quiet-403 pattern fixed in alert-troubleshooter#31.

[full note](notes/installer.md)

---

### [krateo-platformops/snowplow 1.12.18](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.18) — 2026-09-29

The single `checks_total` counter on the v7 shadow-parity hook is now split into `checks_allow_total` and `checks_deny_total`, partitioned by the live `EvaluateRBAC` verdict. The invariant `allow + deny == checks` holds unconditionally. Both new counters live on the existing cache-gated expvar map; no new registration is required.
This is a pure observability change and remains dark (both expvar keys are gated behind the existing v7 cache toggle). It makes the allow direction of live ServeHTTP calls observable without touching the populate/seed engine. Full populate-side parity coverage is deferred to Step 2E (#275).
No behaviour change, no configuration change, no action required.

[full note](notes/snowplow.md)

---

### [krateo-platformops/nightly-review 0.1.19](https://github.com/krateo-platformops/nightly-review/releases/tag/0.1.19) — 2026-09-29

**kagent-sessions: idle and never-used agents are now visible**
The previous query filtered rows by `updated_at`, which excluded agents that had been idle long enough to fall outside the window — the exact agents worth flagging. The window now only annotates in-window rows via a `FILTER` inside the aggregate instead of a `WHERE` clause, so agents with old or absent rows still appear.
Agents deployed but never used had no session row at all, so no `GROUP BY` could ever surface them. The source now reads the full deployed set from the kagent `Agents` CRD and matches on a deterministic ID (`ConvertToPythonIdentifier(namespace + "/" + name)`), then joins against session history. A test pins the identifier mapping against three real observed values.

[full note](notes/nightly-review.md)

---

### [krateo-platformops/installer 0.3.320](https://github.com/krateo-platformops/installer/releases/tag/0.3.320) — 2026-09-29

Bumps `nightly-review` to 0.1.18 and declares `secrets.kagentDb` in the installer's values schema.
**What was broken:** kagent-sessions has reported `empty` every night since it shipped. The review service read `/api/sessions` as itself, but kagent 0.10.x scopes that endpoint to the calling principal's sessions — the service owns none, so it silently reasoned on two of three sources for every run since launch.
**What 0.1.18 does:** reads kagent's Postgres directly via a role granted `SELECT` on the `session` table only (`event`, `task`, and `feedback` are revoked). The role boundary is enforced at the database level, not by convention. The source emits aggregate counts and never `user_id` values.

[full note](notes/installer.md)

---

### [krateo-platformops/nightly-review 0.1.18](https://github.com/krateo-platformops/nightly-review/releases/tag/0.1.18) — 2026-09-29

The `kagent-sessions` evidence source has reported `empty` every night since it shipped. kagent 0.10.x scopes `/api/sessions` to the calling principal and offers no way to widen it — the service saw only sessions belonging to its own identity, which owns none (its A2A traffic is filed under synthetic `A2A_USER_<contextId>` identities). The nightly review was reasoning on two of three sources from the start, and the third was silently confirming the gap in a `note` nobody could act on.
The source now reads kagent's Postgres directly with a role granted `SELECT` on `session` and nothing else (`event`, `task`, and `feedback` are explicitly revoked — verified live and covered by a test that fails CI if a query for content is added back). The query returns counts, never `user_id` values, so no real user identities flow into the corpus or into pull request bodies.
**Required manual steps for existing deployments:**

[full note](notes/nightly-review.md)

---

### [krateo-platformops/installer 0.3.319](https://github.com/krateo-platformops/installer/releases/tag/0.3.319) — 2026-09-29

**Gateway CORS origin is now derived from `exposure.tls.host` instead of defaulting to `*`.**
The agentgateway has been running with a wildcard CORS origin (`allowOrigins: ["*"]`) on any install that did not explicitly pin it via `componentValues`. This release makes `exposure.tls.host` the default CORS origin, using the same value already used for consumer URLs and voice endpoints.
`allowCredentials` remains `false`, so the wildcard posed a weak posture rather than a full session-hijack risk — cross-origin reads were possible but a user's session cookies could not be carried. This closes that gap.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.318](https://github.com/krateo-platformops/installer/releases/tag/0.3.318) — 2026-09-29

The `regex.pii` guardrail used agentgateway's `PhoneNumber` builtin (backed by libphonenumber), which treated any run of 7+ digits as a potential phone number. On the request path this caused silent data corruption: `json-schema.org/draft/2020-12/schema` became `draft/<PHONE_NUMBER>/schema`, chart names like `catalog-service-09291152` became `catalog-service-phonenumber`, and Preview renders failed. Version strings, dates, and SHAs were all affected. Because masking is the expected behaviour of the guardrail, the corruption was silent.
**What changed:** `PhoneNumber` is removed. Two explicit patterns replace it — international format (leading `+`, country code, 8–15 digits) and US format `(415) 555-2671`.
**Trade-off to be aware of:** National-format numbers without a leading `+` (e.g. `415 555 2671`) are no longer masked. This is a deliberate narrowing of PII coverage in exchange for not corrupting version strings and dates.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.317](https://github.com/krateo-platformops/installer/releases/tag/0.3.317) — 2026-09-29

- **Portal 1.8.52 + Frontend 1.6.73**: fixes Preview returning HTTP 431 on any realistic chart. The draft chart was previously sent as a `?extras` query parameter on a GET request; gateway rejects requests whose headers exceed 16 KB, and a typical chart exceeds that limit. The draft is now written to a ConfigMap in `krateo-preview`, POSTed as a body via a new `blueprint-render-draft` RESTAction, and deleted immediately after the render responds.
  The frontend 1.6.73 chart also grants the sandbox Role `ConfigMaps` (create/get/list/watch/delete) in `krateo-preview` and **removes** `preview-sandbox/resourcequota.yaml`, which **deletes `ResourceQuota/preview-widget-count` in `krateo-preview`**. This deletion is intentional.
  The values `previewSandbox.quota` and `previewSandbox.widgetPlurals` are dropped from the frontend chart schema; neither was injected by this installer, so no existing Frontend CR is affected.

[full note](notes/installer.md)

---

### [krateo-platformops/portal 1.8.52](https://github.com/krateo-platformops/portal/releases/tag/1.8.52) — 2026-09-29

- **blueprint-render-draft**: Fixed previewing large draft charts that exceeded the gateway's 16 KB header limit (HTTP 431). Previously, the chart JSON was passed in the GET URL via `?extras`, which inflated a 12 KB chart to 16–20 KB and caused the snowplow gateway to reject the request. The composer now POSTs the draft into the preview sandbox as a ConfigMap (under the user's identity, through the audited write path); this RESTAction reads it back and forwards the chart to the render service. Only the ConfigMap namespace and name travel in `?extras`. The output contract with blueprint-render is unchanged.

[full note](notes/portal.md)

---

### [krateo-platformops/installer 0.3.316](https://github.com/krateo-platformops/installer/releases/tag/0.3.316) — 2026-09-29

- **bump: snowplow 1.12.16 → 1.12.17** — adds `GET`/`POST /debug/shadow-parity` toggle route, making Step-E reachable. In 1.12.16 the v7 Step 2 dark subsystem shipped but `SetShadowParityEnabled` had no live callers (only tests), so the toggle could never be flipped. 1.12.17 fixes that. The feature remains off by default; no env variable, no boot flag, no observable change until an operator explicitly POSTs to the route.
Two preconditions must be met before flipping the toggle (neither can be verified from the chart):
1. An unauthenticated call to `/debug/shadow-parity` on the live pod must return **401**. A 503 indicates a misconfigured JWKS (the #271 failure mode); a measurement taken in that state would be void.

[full note](notes/installer.md)

---

### [krateo-platformops/snowplow 1.12.17](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.17) — 2026-09-29

**New runtime toggle endpoint for v7 shadow-parity** (`#272`, `#273`)
Two new JWT-gated routes under `/debug/`:
- `GET /debug/shadow-parity` — returns the current shadow-parity state (`{"enabled": <bool>}`); read-only, safe to call while the cache is on or off.

[full note](notes/snowplow.md)

---

### [krateo-platformops/installer 0.3.315](https://github.com/krateo-platformops/installer/releases/tag/0.3.315) — 2026-09-29

- **portal 1.8.51** — fixes a crash in the prewarm resolve path affecting the `marketplace-detail-*` widgets and `blueprint-install-page-header`. When the RESTAction's own route had no `?extras.name`, `$n` resolved to null and `.entries[$n]` failed. An absent name now returns `found:false`; nameless compdef entries are dropped defensively. No user-facing widget was broken (all occurrences carried an empty `traceId`, confirming the prewarm path only), but error volume was ~336 per 30 minutes on 1.8.50.
- **nightly-review 0.1.17** — closes confidence issue #14: the confidence cap meant to demote `high` unless backed by two evidence items or a combined `observedCount` ≥ 2 never actually fired, because it performed arithmetic on the model's own unbounded field. Confidence now keeps its name and stops misrepresenting verification status. The Proposal CRD is not byte-identical this time: three descriptions were reworded and `evidence[].query` is marked historical and retained (removing it would silently prune the value from every stored proposal on its next write).

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.314](https://github.com/krateo-platformops/installer/releases/tag/0.3.314) — 2026-09-29

**Autopilot was broken on every fresh gateway install.** `componentValues.frontend.agentgateway.enabled` carried `default: false` in `chart/values.schema.json`. Because core-provider injects schema defaults into the Installer CR spec before the platform render runs, the key was never absent when `inst.fillPath` (fill-if-absent) tried to write `true` — so the flag stayed `false`, the frontend served the bare gateway origin as `AUTOPILOT_API_BASE_URL`, and every Autopilot request failed with HTTP 405. Any install with `features.agentGateway` enabled was affected from first boot. The default is removed; existing clusters that already persisted `true` are unaffected, but the explicit override applied to env 057 remains necessary there since removing a schema default does not retract a value already written into a CR spec.
A new guard script (`check-fill-defaults.py`) and workflow (`check-fill-defaults.yaml`) are added. The check fails if any `componentValues` leaf carries a schema default that an `inst.fillPath` call also targets — the exact class of bug fixed here. It also fails if the regex matches no `fillPath` calls at all, so a stale pattern does not pass silently. `inst.forcePath` writes are correctly excluded (forcePath overwrites unconditionally, so a default beneath it is inert by design).

[full note](notes/installer.md)

---

### [krateo-platformops/nightly-review 0.1.17](https://github.com/krateo-platformops/nightly-review/releases/tag/0.1.17) — 2026-09-29

**`confidence` no longer claims to be a verified property** (`proposals.py`, `proposal.crd.yaml`)
The previous release included a cap that demoted `high` confidence to `medium` unless a proposal carried two evidence items or a summed `observedCount` of at least two. That check was arithmetic on model-authored fields — `observedCount` is unverified and unbounded — so a single fabricated item with a large count cleared it every time. Across nine real proposals it failed to demote a single one. A check that never fires is worse than none, because reviewers treat `high` as a meaningful signal when deciding how much scrutiny to give a pull request.
The cap is removed. The CRD description for `confidence` now states it is the model's own estimate, not a verified property of `evidence`. A per-proposal confidence derived from corpus-level facts would be identical for every proposal in a run — a run-level quality score wearing a per-proposal label — so no substitute check is introduced here. The path to earning this field back is citation (evidence referencing a named query, validated against a per-run enum) combined with the merge/reject prior from #21.

[full note](notes/nightly-review.md)

---

### [krateo-platformops/portal 1.8.51](https://github.com/krateo-platformops/portal/releases/tag/1.8.51) — 2026-09-29

- **marketplace-detail**: Fixed a crash where the background prewarm resolved marketplace-detail without a `?extras.name` query parameter. This caused `.entries[null]` and `$instVer[null]` to raise `"expected a string for object key but got: null"`, failing all six widgets on the detail page — roughly 670 errors per hour in production (background requests only). An absent name is now treated as `found: false`, and any compdef entry without a name is dropped rather than keyed as `null`. Named resolves are unchanged.
- `test-builder-install.py` now covers marketplace-detail resolution both with and without a name, running under both `jq` and `gojq`, and CRD-validates all six widgets in each case.

[full note](notes/portal.md)

---

### [krateo-platformops/installer 0.3.313](https://github.com/krateo-platformops/installer/releases/tag/0.3.313) — 2026-09-29

- **snowplow 1.12.15 → 1.12.16**: Adds the v7 Step 2 dark subsystem on top of the SA-serve fix from 1.12.15. The dark subsystem is default-off and process-local; enabling shadow-parity for Step-E measurement requires a separate runtime toggle. No observable change on deploy. Chart is otherwise byte-identical to 1.12.15; the pin bump is the image bump (image tag is empty, version moves via `appVersion`).
- **nightly-review 0.1.15 → 0.1.16**: Removes `evidence[].query` from the proposal contract. The model was reconstructing the query rather than recording what the service actually issued, which produced plausible but incorrect SQL in pull request output. The service now records and renders the query it actually executed.
- Both `-crd` chart halves are byte-identical to their predecessors outside `Chart.yaml` and are bumped only to keep version pairs aligned.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.312](https://github.com/krateo-platformops/installer/releases/tag/0.3.312) — 2026-09-29

- **core-provider 2.13.16 → 2.13.18** (skips 2.13.17). Version 2.13.17 had a crdgen bug that emitted `default: {}` on `configurationRef`, which has a required `name` field; the API server rejected the default, wedging builder-publish. 2.13.18 carries the fix. core-provider-crds remains at 0.36.16 (no newer release available).

[full note](notes/installer.md)

---

### [krateo-platformops/snowplow 1.12.16](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.16) — 2026-09-28

Adds the internal subsystem that will validate an `AccessDigest` against a live `EvaluateRBAC` result before the v6→v7 key migration (Step 3, #254) trusts it. **Nothing observable changes in this release**: no `ComputeKey` behaviour changes, no served bytes change, the shadow-parity hook is default-off and process-local. Merging is safe and changes no runtime behaviour for operators.
What was built (all gated behind a disabled toggle):
- **All-namespace RoleBinding reverse index** (`rbac_snapshot.go`): subjects can now be looked up across all namespaces efficiently.

[full note](notes/snowplow.md)

---

### [krateo-platformops/installer 0.3.311](https://github.com/krateo-platformops/installer/releases/tag/0.3.311) — 2026-09-28

- **portal 1.8.49 → 1.8.50** — closes three Blueprint Builder bugs:
  - A composition-detail node whose gate is open but which was never created no longer falsely reports "waiting for" an already-finished parent; it now reports that it was not created and, where available, surfaces the composition's `NotSynced` exception as the reason.
  - `blueprint-create` no longer fails with `split cannot be applied to: null` before core-provider has generated the kind. This defect was producing ~48 malformed-path 401s per 30 minutes on the snowplow prewarm path and was independently observed 8,459 times overnight by nightly-review.

[full note](notes/installer.md)

---

### [krateo-platformops/portal 1.8.50](https://github.com/krateo-platformops/portal/releases/tag/1.8.50) — 2026-09-28

**Blueprint Builder: open-gate node showed wrong status**
A node whose apply had failed, but whose every parent was already done (gate open), was displayed as "waits for ConfigMap" on the composition detail page. It now reads "not created yet" during resync, or "not created — the composition is not synced" when `Synced=False`, with the composition's `NotSynced` exception surfaced on the node. `Ready=False` alone is treated as the composition still converging, not a failure.
**Blueprint Builder: create form crashed during post-Install registration**

[full note](notes/portal.md)

---

### [krateo-platformops/installer 0.3.310](https://github.com/krateo-platformops/installer/releases/tag/0.3.310) — 2026-09-28

Composer-gated workloads could not be previewed: the same gate that prevents a composition from being applied to a real cluster also blocked the render, so Blueprint Builder previews were always incomplete for gated designs.
Preview now supplies stand-ins (lookupStubs) for the lookups a gate depends on, and reports which gates those stand-ins opened, so a draft can be rendered without being applied.
The three components are pinned together in a single installer version because partial state is safe by construction — an older render service ignores lookupStubs, an older portal never forwards them, and with no report the frontend prints nothing. The feature becomes effective once all three are live, which this single reconcile delivers.

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.6.71](https://github.com/krateo-platformops/frontend/releases/tag/1.6.71) — 2026-09-28

Chart preview now renders gated resources correctly. Previously, the preview rendered nothing behind a generated gate because the render service is client-only and every dependency lookup came back empty — a Deployment gated on a ConfigMap would preview as the ConfigMap alone, and image placeholders first appeared only after deployment to the cluster.
A new `previewStubs.ts` module builds one stand-in per resource kind that any graph edge depends on, shaped to satisfy each gate's readiness check:
- `readyWhen` field or condition gates

[full note](notes/frontend.md)

---

### [krateo-platformops/portal 1.8.49](https://github.com/krateo-platformops/portal/releases/tag/1.8.49) — 2026-09-28

The Blueprint Composer's Preview now accepts `lookupStubs` — objects that helm-render-service's lookup gates inspect — so gated resources render correctly during preview instead of being skipped.
- `lookupStubs` are forwarded to helm-render-service only when the array is non-empty, so all existing request bodies remain byte-identical.
- The render filter now passes the service's `lookups` report back alongside the rendered objects on a successful render, giving callers visibility into which lookups were exercised.

[full note](notes/portal.md)

---

### [krateo-platformops/nightly-review 0.1.16](https://github.com/krateo-platformops/nightly-review/releases/tag/0.1.16) — 2026-09-28

- **Proposals no longer carry a model-invented query.** The `query` field in each proposal's response schema has been removed. Previously, the model was asked to reproduce the query that produced a proposal; in practice it generated a plausible-looking but fabricated query that did not match any query the service had actually issued. A reviewer who re-ran that query would have got a different count and — correctly — concluded the output was unreliable. The field is now absent from the schema and `additionalProperties: false` prevents the model from reintroducing it. The actual queries the service issued are already rendered into the pull request body from `evidence.py`'s own record (added in 0.1.14); the duplicate invented field beside them would have been worse than either alternative. `observedCount` is unaffected.
- A test asserts both that the field is absent from the schema and that `additionalProperties` is set, since a schema that merely omits a field is not the same as one that rejects it.
**Files changed:** `prompt.py`, `publish.py`, `tests/test_review_bookkeeping.py`

[full note](notes/nightly-review.md)

---

### [krateo-platformops/helm-render-service 0.4.0](https://github.com/krateo-platformops/helm-render-service/releases/tag/0.4.0) — 2026-09-28

`/render` now accepts a `lookupStubs` field — a list of objects matched by `apiVersion`, `kind`, and optionally `name` and `namespace`. When stubs are provided, template lookups that would normally require a live cluster are answered from those stubs instead of returning empty. The response reports every distinct lookup the chart performed and whether a stub satisfied it.
This lets callers preview charts whose templates are gated on the existence of other objects (e.g. a Secret or ConfigMap that must already be present) without a cluster. Requests that omit `lookupStubs` are unchanged.
See `docs/api.md` for the updated request schema.

[full note](notes/helm-render-service.md)

---

### [krateo-platformops/frontend 1.6.62](https://github.com/krateo-platformops/frontend/releases/tag/1.6.62) — 2026-09-26

- **DependencyGraph**: graph canvases are no longer spurious Tab stops. G6 sets `tabIndex=1` on every canvas layer, which placed four unnamed, invisible focusable elements ahead of the page navigation in the Tab order (WCAG 2.4.3, 2.4.7, 4.1.2). `DependencyGraph` now removes all canvas layers from the Tab order and accessibility tree on creation and after every canvas reinitialisation (`aftercanvasinit`, `afterrender`, `afterrendererchange`). Keyboard focus now reaches the node cards directly.

[full note](notes/frontend.md)

---

### [krateo-platformops/portal 1.8.43](https://github.com/krateo-platformops/portal/releases/tag/1.8.43) — 2026-09-26

The Blueprint Composer's left pane now has a palette of placeable kinds backed by the new `restaction.blueprint-palette` RESTAction. It supplies two of the three classes the composer shows:
- **Custom resource kinds** — reads `customresourcedefinitions`, projects each to a small descriptor (group, kind, plural, version, scope, owner, status fields), and drops internal Krateo composition/widget/template/core kinds.
- **Installed blueprints** — reads `compositiondefinitions`, keeping only those whose CRD core-provider has already generated, and annotates each with the API version it currently serves.

[full note](notes/portal.md)

---

### [krateo-platformops/frontend 1.6.61](https://github.com/krateo-platformops/frontend/releases/tag/1.6.61) — 2026-09-26

Install `frontend` and `frontend-crds` together before merging portal S11c. Until the updated FlowChart CRD is live, snowplow rejects resolved widgets that carry the new `variant` field.
---
`FlowChart` gains a `widgetData.variant` field (`resource`, the existing default, or `architecture`). The architecture variant draws a composition's declared resources as a topology with live state from the portal's `composition-architecture` RESTAction. Each node renders one of six states: `done` (neutral), `waiting` (primary border), `withheld` (dashed, faded), and `unreadable`/`unavailable`/`unknown` (muted with a detail line). A red exception dot appears on `NotSynced` or `NotReady`, with `label: reason — message` in a tooltip. The canvas is keyboard-accessible: Tab walks all cards, each panning into view; focus opens the exception tooltip, Escape closes it. Contrast on withheld cards meets AA (≥4.5:1 in both themes).

[full note](notes/frontend.md)

---

### [krateo-platformops/frontend 1.6.60](https://github.com/krateo-platformops/frontend/releases/tag/1.6.60) — 2026-09-25

This release completes the frontend side of the blueprint publish chain. Before this change, a blueprint could be composed, previewed, published, and merged — and still never be installable: no `CompositionDefinition` was written for it, its repository was not seeded with a release workflow, and the publish form defaulted new artifacts into the previous artifact's repository.
**Registration.** Both the blueprint builder and the page-set builder now commit a `blueprintCompositionDefinition` file at publish time, alongside the existing `ociChartLocation`. The version in that file is taken from `Chart.yaml` — so merging the change request releases exactly that version. Owner values are now lower-cased to match GHCR path requirements; `ociChartLocation` also lower-cases, so the composer shows the real chart URL.
**Seeding.** A new environment variable `AUTOPILOT_BLUEPRINT_BUILDER_TEMPLATE` controls the scaffold template for blueprint publishes. Both builder types now default to `krateo-blueprints/builder-scaffold`, a chart-free and CD-free scaffold. The previous portal-builder template injected its own example chart and CD pipeline into every page-set repository; those are gone. The scaffold must exist before deploying this version — see the configuration notes below.

[full note](notes/frontend.md)

---

### [krateo-platformops/portal 1.8.42](https://github.com/krateo-platformops/portal/releases/tag/1.8.42) — 2026-09-25

The builder lists (`/blueprint-builder`, `/portal-builder`) can now guide a user from a merged publish through creating its `CompositionDefinition`. A new **Next step** column on each list shows what to do with an ended change request:
- **Install** — the change request closed and its chart's registration file is present; the row links directly to `/marketplace/<chart>/install`.
- **Tag a release, then install** — page-set publishes, whose chart is released only on a pushed semver tag.

[full note](notes/portal.md)

---

### [krateo-platformops/portal 1.8.41](https://github.com/krateo-platformops/portal/releases/tag/1.8.41) — 2026-09-25

The `/blueprint-builder` page now has a single primary action: **Compose a blueprint**, which navigates to the Blueprint Composer at `/blueprint-builder/compose` (shipped in frontend 1.6.59). The old `card.author-blueprint` / `form.author-blueprint` — a JSON textarea for path → file contents — is removed. The composer edits files as files, draws resource dependencies, previews a live render, and publishes through the same `BuilderPublish` claim.
**Required deployment order:** ship this chart only after frontend >= 1.6.59 is deployed. Before that, the "Compose a blueprint" button navigates to a route that does not exist.
"Ask Autopilot" is retained as a secondary link beside the primary button and now deep-links to `/blueprint-builder/compose?ask=…`, so the chart Autopilot drafts is previewed directly on the composer canvas — one door, not two. Both actions sit in the `PageHeader` action row (Autopilot first, primary last), matching the Portal Builder layout. The `flex.blueprint-builder-ask-cta` wrapper is retired.

[full note](notes/portal.md)

---

### [krateo-platformops/oasgen-provider 0.24.0](https://github.com/krateo-platformops/oasgen-provider/releases/tag/0.24.0) — 2026-09-25

**Provider events were silently dropped** (#136, closes #126). The provider's `ClusterRole` granted event permissions only in the legacy core API group (`""`), but modern client-go event broadcasters write to `events.k8s.io`. Every Kubernetes Event the provider emitted was being 403'd and discarded, removing the diagnostics needed to debug stalled `RestDefinition` reconciliations.
**Page-number pagination** (#142, #141). `findby` could only paginate via continuation tokens. For APIs that use `?page=N&per_page=M`-style pagination (the large majority of real collection endpoints), the walk stopped after page one and returned not-found — causing the reconciler to **create a duplicate** of any resource sitting on page two or later.
Two CRD changes ship together:

[full note](notes/oasgen-provider.md)

---

### [krateo-platformops/frontend 1.6.59](https://github.com/krateo-platformops/frontend/releases/tag/1.6.59) — 2026-09-25

The Blueprint Composer is now live at `/blueprint-builder/compose`. It mirrors the Page Composer for chart drafts: start a chart, view its architecture as a dependency graph, step through derived states, inspect each resource, preview the chart, and publish — without Autopilot in the loop. The page fetches nothing directly; all reads go through the provider over snowplow `/call`.
State coverage: no draft open (Start modal), a held page draft (parked with a link to Portal Builder), and a held chart (header, lint problems, Architecture pane, side panels, Chart files, and Source).
Any write to a held chart draft forgets its render arming; only a successful render re-arms it. Publish is off until a preview runs on the current files. Pages stay lint-gated. An unconfigured render service no longer arms a chart that was never rendered.

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.283](https://github.com/krateo-platformops/installer/releases/tag/0.3.283) — 2026-09-25

- **nightly-review + nightly-review-crd 0.1.5 → 0.1.6**: Fixes silent pruning of `ReviewRun.status.evidence` fields (`empty`, `note`, `shape`) that were being dropped by the apiserver because the CRD schema lacked `x-kubernetes-preserve-unknown-fields`. The collector wrote these fields since 0.1.5 but they never persisted, causing verification runs to report empty results with no explanation. The app image is unchanged; only the CRD pin carries the fix.

[full note](notes/installer.md)

---

### [krateo-platformops/nightly-review 0.1.6](https://github.com/krateo-platformops/nightly-review/releases/tag/0.1.6) — 2026-09-25

**Evidence diagnostics were silently dropped by the apiserver** — `empty`, `note`, and `shape` fields written by the collector to `ReviewRun.status.evidence` were absent from the per-source CRD schema and no `x-kubernetes-preserve-unknown-fields` was set, so the apiserver pruned them on write. The result: a run reporting `returned: 0` still could not explain whether the source had no data, a permission gap, or an unrecognised payload shape — exactly the question 0.1.5 added those fields to answer. The CRD schema now includes all three fields. No code change; both charts move together because the CRD changed.
The three fields and what they distinguish:
- `empty` — source was queried and returned nothing (explains why a run is degraded rather than Completed)

[full note](notes/nightly-review.md)

---

### [krateo-platformops/installer 0.3.282](https://github.com/krateo-platformops/installer/releases/tag/0.3.282) — 2026-09-25

**The CRD pin must move together with the agent pin.** `Proposal.status.phase` gained a new `Refused` enum value and `ReviewRun.status.proposals` gained a `refused` counter. Neither CRD sets `x-kubernetes-preserve-unknown-fields`, so running the new agent against the old CRDs will cause the apiserver to reject the phase write and silently prune the counter.
**What was broken (0.1.2 baseline):**
- **No Proposal objects were ever created.** An empty `proposalAllowlist` was evaluated as "refuse everything", so all proposals were dropped from the result set and the entire night's output was refused notes — the opposite of what `values.yaml` documented for `dryRun + empty allowlist`.

[full note](notes/installer.md)

---

### [krateo-platformops/nightly-review 0.1.5](https://github.com/krateo-platformops/nightly-review/releases/tag/0.1.5) — 2026-09-25

**Note on tags:** 0.1.4 was tagged at the same commit as 0.1.3 (3b81627) due to a tagging error before the CI result was confirmed. Nothing was deployed between those tags; the installer pin remains 0.1.2. 0.1.5 is the first tag that advances past 0.1.3.
**`is_publishable()` is now a named predicate (`proposals.py`)**
The rule that a refused proposal must never reach a repository previously lived inline in whatever loop happened to iterate results in `main.py`. It is now a single function in `proposals.py` that both the publisher and the tests call. This means a future change to the rule cannot silently leave one call site behind.

[full note](notes/nightly-review.md)

---

### [krateo-platformops/nightly-review 0.1.4](https://github.com/krateo-platformops/nightly-review/releases/tag/0.1.4) — 2026-09-25

**Both charts must be upgraded together.** The CRDs for `Proposal` and `ReviewRun` were extended; installing one chart without the other leaves the schemas out of sync and the apiserver will reject or silently prune the new fields at runtime.
**Empty allowlist produced no Proposal objects** (`proposals.py`, `main.py`)  
With the shipped default (`dryRun: true`, empty `proposalAllowlist`), every proposal was silently discarded and the run wrote nothing readable. Refusals are now kept: the proposal is stored as a Proposal CR in the new `Refused` phase so the night's output is visible. Refused proposals are still never published to a repository — the skip now sits in `main.py` next to the only code that can reach a repository.

[full note](notes/nightly-review.md)

---

### [krateo-platformops/nightly-review 0.1.3](https://github.com/krateo-platformops/nightly-review/releases/tag/0.1.3) — 2026-09-25

**Empty allowlist produced no Proposal objects** (`proposals.py`, `main.py`). With the shipped default (`dryRun: true`, empty `proposalAllowlist`), `validate_batch` continued every proposal out of the kept list, so zero Proposal CRs were written and the night's output was only unreadable refusal notes on the ReviewRun. Refusals are now kept, marked `refused`, and written as Proposal objects in a new `Refused` phase. They are still never published — the publish skip sits in `main.py` next to the only code that can reach a repository.
**A single bad proposal field discarded the entire batch** (`proposals.py`). Schema validation ran over the full payload, so one wrong enum value raised and silently dropped all siblings. Because the agent corpus is attacker-influenceable, triggering one schema violation was the cheapest way to suppress the review entirely. The envelope is still validated strictly; each proposal is now validated individually — a bad one is dropped with a note while its siblings survive.
**The evidence fence was forgeable** (`prompt.py`, `evidence.py`). Evidence bodies were interpolated raw between `<evidence source="x">` and `</evidence>`, so a log line or chat message containing the closing tag could escape the quoted region and speak with harness authority. The tag now carries a per-window nonce (never derived from the corpus), any literal closing tag in a body is neutralised visibly, and the data-region rule is restated in the user turn.

[full note](notes/nightly-review.md)

---

### [krateo-platformops/installer 0.3.281](https://github.com/krateo-platformops/installer/releases/tag/0.3.281) — 2026-09-25

`krateo-blueprint-agent` is fully removed from the component list. This is a coordinated two-part change in a single commit by design: removing the pin and adding the retired-name allowlist entry together. Without the allowlist entry, any live Installer CR that still carries `krateo-blueprint-agent` in `spec.components` (which is normal during a mid-reconcile cycle) would trigger the typo-guard in `_helpers.tpl` and abort the entire umbrella render — breaking both composition and bootstrap mode on every existing install until the CR was manually patched.
**What changed:**
- `krateo-blueprint-agent` pin removed from `chart/files/component-pins.yaml` (components 48 → 47).

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.280](https://github.com/krateo-platformops/installer/releases/tag/0.3.280) — 2026-09-25

**`AUTOPILOT_PUBLISH_VIA_GIT_PROVIDER` config key removed from frontend.** The frontend chart previously accepted this key to opt out of the git-provider publish path; it is gone in 1.6.58. If any cluster has a CR that set this key to `false`, that opt-out is now silently ignored and publishing will require git-provider plus the builder-publish composition. A CR that set it `true` (the former default) or never set it needs no change.
**`autopilot-bench` must be bounced by hand.** `core-provider-agent` 0.58.0 carries `mcpBackend: true`, which rotates `gateway.mcpBackendHash` and re-rolls every installer-managed agent automatically. `autopilot-bench` is not installer-managed and will not be restarted on its own.
- **`core-provider-agent` 0.57.0 → 0.58.0.** Updates the agent's description and a2aConfig prompt to reflect that it is now the sole blueprint author and no longer claims apply or publish capabilities. This is a prompt catch-up following `krateo-blueprint-agent`'s retirement in 0.3.279. Tool grants are unchanged. Because this pin sets `mcpBackend: true`, every installer-managed agent is re-rolled as a side effect.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.279](https://github.com/krateo-platformops/installer/releases/tag/0.3.279) — 2026-09-25

**core-provider-agent** moves from the `specialistAgents` feature gate to `coreAgents`. It now deploys on every coreAgents-only install. This also fixes a pre-existing bug: `krateo-autopilot` (a coreAgents component) listed `core-provider-agent` in its `deps:` while that component sat behind `specialistAgents`, meaning coreAgents-only clusters were running an orchestrator that depended on an author it never deployed.
**krateo-blueprint-agent** moves from `coreAgents` to `codegenAgents`, which defaults to `false`. On any cluster where `codegenAgents` is false (the default), the component controller will tear it down. It is also removed from `krateo-autopilot`'s deps list.
The pin block for `krateo-blueprint-agent` is **not** removed yet. Deleting it while the Composition and CompositionDefinition still exist would fail the unknown-name check on existing installs. Pin removal is phase 2, after those objects are gone everywhere.

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.6.58](https://github.com/krateo-platformops/frontend/releases/tag/1.6.58) — 2026-09-25

The `frontend` and `frontend-crds` charts from 1.6.57 were never pushed to GHCR. A `Chart.yaml` inside a test fixture (`builder-publish`) was picked up by the org release workflow, packaged as a spurious `builder-publish` chart, and rejected with a 403. The job exited at that point — before publishing the real charts.
The fixture's `Chart.yaml` has been removed (a `README.md` now explains why it is absent). A new test (`chartsOnlyUnderHelm.test.ts`) fails the build if any `Chart.yaml` is found outside `helm/`, preventing the same class of breakage in future releases.
**No action required** — the 1.6.57 image shipped correctly; only its charts were missing. Re-publishing is handled by the release pipeline for 1.6.58.

[full note](notes/frontend.md)

---

### [krateo-platformops/frontend 1.6.57](https://github.com/krateo-platformops/frontend/releases/tag/1.6.57) — 2026-09-25

- **`AUTOPILOT_PUBLISH_VIA_GIT_PROVIDER` config key removed.** The legacy GitHub publish path is gone. Any install that still sets this key in chart values is unaffected (the config block accepts unknown keys), but the feature it gated no longer exists.
- **`$fileContent` substitution removed.** An apply-set carrying the token is now refused by name, pointing callers at `publishBlueprint` / `publishPage` / `publishRestDef` instead.
- **`github.krateo.io` gitrefs / repocontents / pullrequests are permanently blocked from `applyResourceSet`.** A model-emitted or hand-written set targeting those kinds is refused with an explicit denial.

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.278](https://github.com/krateo-platformops/installer/releases/tag/0.3.278) — 2026-09-25

Fixes a broken A2A response parser that caused five consecutive nightly-review runs to fail with `ValueError: empty response` despite the underlying agent completing successfully. The old client read `result.message.parts` and `result.parts`; kagent's A2A executor sends neither. The correct paths are `result.status.message.parts[].text` and `result.artifact.parts[].text`, now verified against the live cluster.
Two diagnosability gaps are also closed:
- A crashed agent (carrying `failed to extract tools from the tool set "mcp_tool_set"` in `status.message`) was previously indistinguishable from a silently successful empty run — that error text is now surfaced.

[full note](notes/installer.md)

---

### [krateo-platformops/nightly-review 0.1.2](https://github.com/krateo-platformops/nightly-review/releases/tag/0.1.2) — 2026-09-25

**A2A response harvesting was reading the wrong field path** (`autopilot.py`). kagent's A2A executor
puts the answer in `result.status.message.parts`, not `result.message.parts` or `result.parts`. Five
consecutive nightly runs collected valid evidence (ClickHouse queries, Kubernetes resources) and then

[full note](notes/nightly-review.md)

---

### [krateo-platformops/installer 0.3.277](https://github.com/krateo-platformops/installer/releases/tag/0.3.277) — 2026-09-25

- **snowplow + snowplow-crd 1.12.12 → 1.12.13**: adds four new observability counters for RBAC sub-generation tracking (`snowplow_rbac_subgen_bumps_total`, `snowplow_rbac_subgen_subjects_tracked`, `snowplow_rbac_binding_noop_updates_total`, `snowplow_rbac_binding_semantic_noop_updates_total`). No behaviour change; existing code paths are unaffected. Two new expvar registrations run unconditionally at startup so the counters appear at `/debug/vars` even when OTLP is disabled (`OTEL_METRICS_ENABLED=false`, the default). **All-zero readings immediately after a roll are expected** — the counters need at least two distinct `rbacSubGen` values in the cache before any reading is meaningful.
- **agentgateway-policies pin comment corrected** (docs only, no component version change): the 0.2.11 pin note incorrectly stated that cited 429 timestamps could not be found in gateway logs. The correct query is `kubectl -n krateo-system logs deploy/krateo-agent-gateway --since=6h | grep "agentgateway-policies-llm" | grep "http.status=429"` — note `deploy/krateo-agent-gateway` (not the platform gateway) and field-scoped grep (`http.status=429`, not bare `429`).

[full note](notes/installer.md)

---

### [krateo-platformops/snowplow 1.12.13](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.13) — 2026-09-24

No behaviour changes. All additions are instrumentation only.
Four new expvar counters are now published to `/debug/vars` for diagnosing L1 cache key rotation driven by RBAC binding events:
- `snowplow_rbac_subgen_bumps_total` — cumulative per-subject subgen bumps (every bump rotates that subject's L1 key)

[full note](notes/snowplow.md)

---

### [krateo-platformops/installer 0.3.276](https://github.com/krateo-platformops/installer/releases/tag/0.3.276) — 2026-09-24

Two prompt-only fixes in `files/prompts-eng.yaml`; `values.yaml` and `values.schema.json` are byte-identical so there are no new installer CR keys.
**Delegation citation (third category).** The prompt previously split citation duty into two cases — platform facts (cite repo/path:line) and inline contracts (cite nothing). A specialist sub-agent's answer fits neither: it is prose with no path:line. Without an explicit rule the agent could re-derive an answer it had already been given. 0.5.13 names the third category: a specialist's answer cites the delegation itself and is carried through unchanged.
**LaTeX notation in plain Markdown.** The agent was emitting `$\le 25%$` mid-answer; the rail renders Markdown only, so those characters reached the screen literally. The fix replaces notation with prose. Confirmed from a recorded frame, not inferred.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.275](https://github.com/krateo-platformops/installer/releases/tag/0.3.275) — 2026-09-24

Bumps `agentgateway-policies` and sets `componentValues.agentgateway-policies.llm.retry` to `{attempts: 3, backoff: 15s}`.
**What was broken:** The retry backoff for LLM calls was 2 s. With attempts × backoff + call overhead totalling ~13 s, every retry landed inside the same rate-limit window that triggered the 429, so the policy never actually helped. A failed LLM call aborts the sub-agent's entire A2A task; autopilot then re-derives the work itself — presenting to users as "the agent ignored its specialists".
**What changed:** Backoff raised to 15 s, attempts to 3 (≈ 69 s total, within the 120 s request timeout). The chart default in 0.2.11 is already 15 s, but **the pin alone is a no-op** — the `componentValues` change is what takes effect on live installs, because the existing CR keys override the chart default.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.274](https://github.com/krateo-platformops/installer/releases/tag/0.3.274) — 2026-09-24

Adds four diagnostic fields (`rbacSubGen`, `perPage`, `page`, `extrasHash`) to the resolved-cache metadata surface, readable via `/debug/apistage`. No key change, no serve-path behaviour change, no Put decision change, and no repair verb. Risk profile is equivalent to 1.12.10 (lower than 1.12.11).
The sole runtime cost is a hash computed once per Put, off the lock, benchmarked at ~50 Puts/s. The read path is unaffected.
The fields are the instrument needed to verify the previously reported 40.7% cache-waste figure; that number was computed on a collapsed key tuple, so the true figure may revise downward once a production capture is taken. The capture script refuses to run if the four fields are absent from the rows, preventing a silent zero from being misread as evidence the fix is unnecessary.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.273](https://github.com/krateo-platformops/installer/releases/tag/0.3.273) — 2026-09-24

Autopilot was authoring widget CRs directly instead of delegating to frontend-agent, which is the designated owner of that work. The symptom was `spec/widgetData must NOT have additional properties` validation failures — autopilot lacks the `validate_manifest` tool that frontend-agent holds precisely because it is not the author.
The fix is a prompt correction in the compose path: the ownership rule that already existed for the `previewPage` scope is now enforced on the broader compose path as well. No image change (autopilot continues to run `kagent/golang-adk:0.10.1`); only `Chart.lock`, `Chart.yaml`, and `files/prompts-eng.yaml` differ (7 prompt diff lines).
**What to measure after roll:** delegations from autopilot moving off zero, not settle time. A zero-to-nonzero transition is an unambiguous signal; prior releases that targeted latency directly shifted corpus-read ratios (96.9% → 96.1% → 25.5 reads) without ever addressing the root cause.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.272](https://github.com/krateo-platformops/installer/releases/tag/0.3.272) — 2026-09-24

Bumps **frontend** and **frontend-crd** from 1.6.55 to 1.6.56.
A second preview of the same draft would 409 on objects the first preview had already created, then tear down the resources that first preview had successfully landed — leaving the rendered view gone and the draft apparently broken. Clicking Preview twice, or the agent's routine double-preview, reliably triggered the loss.
Root cause: the pre-apply sweep deleted conflicting objects before writing, but `handleActionSet` resolves per-operation results as `{ok:false}` rather than throwing. The sweep's helper discarded that result, making a refused DELETE indistinguishable from a successful one. The existing sweep ran and was silently ignored.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.271](https://github.com/krateo-platformops/installer/releases/tag/0.3.271) — 2026-09-24

Pins agentgateway-policies to 0.2.10 and exposes the `llm.toolHistory.truncate` setting in `values.schema.json` and `component-pins.yaml`. This allows operators to configure tool-history truncation behaviour for LLM interactions via the installer chart.

[full note](notes/installer.md)

---

### [krateo-platformops/snowplow 1.12.12](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.12) — 2026-09-24

`cache.ResolvedEntryMeta` (readable at `/debug/apistage`) gains four new fields per resident entry:
```
rbacSubGen  perPage  page  extrasHash

[full note](notes/snowplow.md)

---

### [krateo-platformops/frontend 1.6.56](https://github.com/krateo-platformops/frontend/releases/tag/1.6.56) — 2026-09-24

**Preview: previewing the same draft twice destroyed the live render** (`previewPageV2.ts`)
A second "Preview page" of an unchanged draft produced a 409 conflict on the objects the first preview had just created. The failure path then tore down those drafts, removing the "Rendered (live)" tab. This happened because the pre-apply sweep deleted the conflicting names before a POST, but `dispatchBestEffort` discarded the per-op result, so a refused DELETE was indistinguishable from a successful one — the sweep appeared to succeed, the same name was POSTed again, and the 409 triggered the teardown.
Two changes fix this:

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.270](https://github.com/krateo-platformops/installer/releases/tag/0.3.270) — 2026-09-24

Two changes bundled in this pin bump.
**Citation duty fix (#135).** The autopilot agent was issuing runaway `search_repo` calls for
terms already present verbatim in the prompt — it was hunting for a citable source for facts

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.269](https://github.com/krateo-platformops/installer/releases/tag/0.3.269) — 2026-09-23

Adds a turn-budget policy template (`templates/policy-llm-turn-budget.yaml`) gated behind `.Values.llm.turnBudget.enabled`, which **ships `false`**. Rendered output at default values is identical to 0.2.7 — no behaviour change on upgrade.
When enabled, the policy clamps `tool_choice` to `"none"` once an agent turn exceeds the configured iteration count, forcing the model to return a final answer rather than continuing to loop. A rate-limit (429) was considered and rejected: a 429 is retried by `llm.retry`, producing no output at all, which is worse than the existing behaviour.
**Do not set `llm.turnBudget.enabled: true` without running the probe first.** CEL expressions that reference a missing body field fail silently and report `Accepted=True`, making a misconfigured policy indistinguishable from a working one. The required sequence: layer `examples/turn-budget-probe/values.yaml`, run one agent turn, and read `probe_msgcount`. A rising value across the turn means the root is correct and the feature can be enabled; an empty value means the body-root field name differs from what the chart expects.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.268](https://github.com/krateo-platformops/installer/releases/tag/0.3.268) — 2026-09-23

Fixes the corpus-loop regression introduced in 0.5.9. The 0.5.9 prompt correctly diagnosed that the agent was re-deriving Krateo's own API contracts instead of using them directly, but its remedy (more worked examples) made no difference because the root cause was a prompt self-contradiction: a blanket "verify before you assert" directive appeared ~70 lines before the compose contract, causing the agent to treat the contract as a claim to be verified by grepping the corpus rather than as a normative directive to follow.
The result was a bimodal failure mode — roughly one run in three entered a corpus loop and never exited, leaving the user with no output for the entire turn (one observed instance was still issuing `search_repo` at 900 s, 56 calls in). 96.9% of tool calls (248/256) were `read_repo_file` against the repo corpus.
0.5.10 fixes this with a scope carve-out: the compose verbs, Table `dataSource` shape, `${ }` wrapper, and quantity helpers are now marked `NORMATIVE HERE` so the agent treats them as contracts rather than claims awaiting verification. The "verify before you assert" rule for platform facts is unchanged.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.267](https://github.com/krateo-platformops/installer/releases/tag/0.3.267) — 2026-09-23

- **snowplow + snowplow-crd 1.12.10 → 1.12.11** (`chart/files/component-pins.yaml`): pins the divergence-detection (deliverable B) build. On a confirmed divergence between the informer store and its authoritative snapshot, snowplow now fires a targeted relist for the affected GVR. The relist is globally serialised (one in flight across all GVRs), gated by an alarmable breaker, and exposes `store_repairs_pending` and `store_repair_queue_age_seconds` for observability.
  **Reading note**: check `store_verifications_total` and `objects_verified_total` first — if both are zero, every divergence counter below them means "did not look", not "looked and found nothing".
  **Scope constraint**: the divergence check compares the store against the most recently received snapshot, not against the apiserver directly. A stale cacher means store and snapshot agree even with the defect active; issue #237's root cause remains open. This release arms detection for other candidate loss classes, not the stale-cacher candidate.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.266](https://github.com/krateo-platformops/installer/releases/tag/0.3.266) — 2026-09-23

- **frontend + frontend-crd 1.6.53 → 1.6.55** (skips 1.6.54 deliberately): fixes a misleading caption in the live preview component. The caption previously told users to close a drawer to remove permissions; when the composer embeds the preview inline there is no drawer, making the instruction wrong. 1.6.55 adds a separate caption constant for the inline surface and lets `PreviewContent` accept a caption override. Change is presentation-only (4 files under `ui/src/components/Autopilot/` and `ui/src/pages/PageComposer/`); no CRD, schema, or widget-kind changes.
> **Note on 1.6.54**: that tag is a byte-identical re-release of 1.6.53 (same commit `d9438b7c`) caused by a `gh pr merge` i/o timeout being misread as success. It must not be deployed. 1.6.55 (`bfb8e30f`) is the correct release carrying the fix.
Only `chart/files/component-pins.yaml` is touched (version strings for `frontend` and `frontend-crd`). No other components roll; `$mcpHash` is unchanged.

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.6.55](https://github.com/krateo-platformops/frontend/releases/tag/1.6.55) — 2026-09-23

**Composer preview caption no longer refers to a drawer that doesn't exist** — when the live preview is embedded inline in the composer's split view, the caption previously ended with "Closing this drawer removes them", referring to a drawer control that isn't present in that context. The composer now shows a distinct caption that names "Close draft" rather than a drawer. The drawer's original wording is unchanged.

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.265](https://github.com/krateo-platformops/installer/releases/tag/0.3.265) — 2026-09-23

- **bump(autopilot): krateo-autopilot 0.5.8 → 0.5.9** — prompt-only update; no image change. The agent was spending ~30 extra tool calls per run re-discovering three contracts it was never told: the `composeBind` directive shape, `quantity.jq` function signatures, and the `dataSource` rows-of-typed-cells cell contract. 0.5.9 states all three explicitly in the prompt, removing that rediscovery as the measured source of run-length variance and incomplete-directive outputs.
  **Verify by the field, not the ConfigMap.** The prompt reaches the pod via the agent's config secret. Check `.spec.template.metadata.annotations."kagent.dev/config-hash"` on `deploy/autopilot` — it should move from `13541428634643632331`. If it does not move, the pod has not taken the new prompt.
  `KRATEO_ROLL_GUARD` should remain `07410cf88ec2a37e` — only the autopilot pod re-rolls, not the 16-agent fleet.

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.6.54](https://github.com/krateo-platformops/frontend/releases/tag/1.6.54) — 2026-09-23

**Autopilot:** `composeCreate` + `composeBind` in the same reply now both execute (#361).
The one-proposal-per-reply cap existed to prevent page-flash when two navigate actions fired back to back. That guard was applied to every verb, including compose verbs that edit the held draft and never navigate. The result: when the agent created a widget and then bound it to a data source in the same reply, the bind was always the second proposal and was silently dropped. The widget appeared on the page but with no data attached.
Compose proposals now run as an ordered sequence, awaited one at a time. All other verbs retain the single-action rule.

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.264](https://github.com/krateo-platformops/installer/releases/tag/0.3.264) — 2026-09-23

Pins `snowplow` and `snowplow-crd` to 1.12.10 in `chart/files/component-pins.yaml`. Observability-only changes; no serve-path behaviour change.
**What 1.12.10 adds:**
- `GET /debug/store?gvr=&namespace=&name=` (behind the existing `/debug/*` JWT gate) — reports the informer store's view of one object (resourceVersion, uid, last-seen, sha256). Intended as a layer discriminator when investigating cache staleness, not an automated detector.

[full note](notes/installer.md)

---

### [krateo-platformops/snowplow 1.12.11](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.11) — 2026-09-23

Previously, all three repair paths in the cache were keyed on object disappearance — a lost UPDATE where the object remained present in the store went undetected. The live capture of issue #237 read `divergent: 0` with the defect active because of this gap.
This release inserts a comparison at the point where truth arrives: the ListerWatcher decorator compares every incoming snapshot against the current store before forwarding it, covering the full GVR set at zero additional API server load. Four divergence classes are now detected:
- Lost UPDATE (field change not applied to store)

[full note](notes/snowplow.md)

---

### [krateo-platformops/snowplow 1.12.10](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.10) — 2026-09-23

A new debug endpoint `GET /debug/store?gvr=&namespace=&name=` reports what the informer store holds for a single object coordinate — resourceVersion, uid, generation, creationTimestamp, a SHA-256 of the stored bytes, the full stored representation, GVR servability conjuncts, indexer count, and event clocks.
This gives operators a direct way to answer "is the informer store stale, or is the L1 cache cell stale?" — previously the two states were indistinguishable through `/debug/apistage` and `/debug/reconcile`, which both sit downstream of the store. The endpoint makes no apiserver contact and returns `200` with `found: false` for unregistered GVRs (a `404` would be ambiguous with an unregistered route).
A `WrapTransport` hook installed before the first client is built now records which code path each informer's reflector took at establishment — watch-list (SendInitialEvents streamed from the apiserver watch cache) or classic paged LIST.

[full note](notes/snowplow.md)

---

### [krateo-platformops/installer 0.3.263](https://github.com/krateo-platformops/installer/releases/tag/0.3.263) — 2026-09-23

Bumps frontend + frontend-crd from 1.6.52 to 1.6.53.
**Fix:** when an AI agent authored a data-backed widget, the bind step was silently dropped. Building such a widget requires two compose proposals — first create the Table, then bind it to its RESTAction — but the host was applying at most one proposal per reply. The second directive was discarded with no chip, no error, and no signal back to the agent.
The one-proposal cap existed to prevent double-navigation (two `navigate` verbs would flash screen A then land on B, leaving the displayed chip mismatched). That constraint was correct but too broad: `compose` verbs edit the held draft and navigate nothing, so the cap did not need to apply to them. 1.6.53 runs compose proposals as an ordered sequence, awaited one at a time (necessary because a bind references the widget the preceding create just made); all other verbs keep the single-action rule, and the two-navigate case is covered by a new test.

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.6.53](https://github.com/krateo-platformops/frontend/releases/tag/1.6.53) — 2026-09-23

**Autopilot: compose `create` + `bind` pairs now both execute**
When the autopilot agent authored a widget and immediately bound it to a data source, only the `create` directive ran — the `bind` was silently discarded. The one-proposal-per-reply cap existed to prevent page-flashing when two navigation actions arrived in the same reply, but compose verbs edit the held draft and navigate nothing, so the cap should never have applied to them.
The result was that a Table could be created but left unbound even when the agent's reply explicitly described — and believed it had performed — the binding step. No error was surfaced to either side.

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.262](https://github.com/krateo-platformops/installer/releases/tag/0.3.262) — 2026-09-23

- **portal + portal-agents 1.8.39 → 1.8.40** — content-only update to the portal builder page; no structural change, no CRD change, zero objects added or removed.
  Two copy defects fixed on the rendered page: the header and the draft list section now use the same label (previously named two different things for the same set of objects), and the draft lifecycle descriptions were rewritten in terms of what the user can do rather than internal implementation vocabulary.
  **Cache note:** if `/portal-builder` still shows the old text after this lands, the resolved-body cache has not been evicted. Annotate `krateo.io/cache-poke` on `card.your-drafts` rather than re-rolling or concluding the deploy failed — this same scenario occurred with the 1.8.36 page header and was confirmed as a cache issue.

[full note](notes/installer.md)

---

### [krateo-platformops/portal 1.8.40](https://github.com/krateo-platformops/portal/releases/tag/1.8.40) — 2026-09-23

Three cosmetic defects on the Portal Builder landing page, introduced in 1.8.39:
- **Inconsistent naming for drafts.** The page header counted "drafts in progress" while the section listing them was titled "Your unfinished drafts". Both now say "drafts in progress".
- **User-facing copy leaked implementation vocabulary.** The drafts note referred to "the preview sandbox", "swept on a timer", and "not wired yet". Replaced with what the reader actually needs: closing the tab is safe, and reopening a closed draft is not yet possible.

[full note](notes/portal.md)

---

### [krateo-platformops/installer 0.3.261](https://github.com/krateo-platformops/installer/releases/tag/0.3.261) — 2026-09-23

**repo-mcp-server bumped 0.1.4 → 0.1.5** — fixes stale version pins served to agents.
The MCP server was reading the installed-versions ConfigMap once at pod startup and caching the result for the pod's entire lifetime. Any component upgrade that happened while the pod kept running was invisible to agents: they would query for a symbol that shipped in the newer version, be told it did not exist, and correctly decline to use it — producing behaviour that looked like an agent error but was caused by a confidently wrong answer from the server.
0.1.5 re-reads the pins on a 300-second TTL through the single fetch path all queries share, fail-open. The bump alone corrects the current instance (pod recreate re-reads the ConfigMap); the TTL prevents the next occurrence (a component upgraded while the same pod runs).

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.260](https://github.com/krateo-platformops/installer/releases/tag/0.3.260) — 2026-09-23

Bumps frontend to 1.6.52, frontend-crd to 1.6.52 (lockstep, byte-identical), and krateo-autopilot to 0.5.8.
**The problem:** When asked to build a new widget (e.g. "a table of pods with their CPU requests"), the agent would search the cluster for an existing widget whose name resembled the request. If a same-named leftover from a previous session existed in the preview sandbox, the agent would place that stale object and bind it to a RESTAction nobody requested. The page rendered nothing; every status signal reported success.
**frontend 1.6.52:** The widget placement check previously included the preview sandbox (a scratch space shared across all in-flight drafts) in its existence lookup. It now restricts that lookup to the authoring namespace only. Widgets belonging to the current draft remain placeable; other drafts' leftovers are refused.

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.6.52](https://github.com/krateo-platformops/frontend/releases/tag/1.6.52) — 2026-09-23

**Builder:** The agent no longer places widgets left behind by a different draft. Previously, the placement check searched both the authoring namespace and the shared preview sandbox. Because the sandbox is scratch space rather than a catalogue, it could contain residual widgets from unrelated drafts — the agent would find them, report placing them, and add a widget wired to a data source nobody requested. The sandbox is now excluded from the search; the current draft's own widgets remain placeable via the held draft directly, and another draft's leftovers are refused.
Files changed: `PageComposer.tsx`, `PageComposer.agent.test.tsx`.

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.259](https://github.com/krateo-platformops/installer/releases/tag/0.3.259) — 2026-09-23

**Regression fix: agent widget placement timed out after 0.3.258**
Every `composeAdd` call from the autopilot agent failed with "no page composer is open to apply this" — a misleading error, since the composer was open and working. The root cause: the validation introduced in frontend 1.6.50 (to prevent placing non-existent widgets) enumerated all widgets in both namespaces on every placement check. On a real cluster (~882 widget CRs) this took ~7100ms against a 4000ms deadline, causing a guaranteed timeout. The error message blamed the wrong component.
frontend 1.6.51 fixes this by fetching a single widget by name instead of listing all of them: 111ms when the widget exists, 58ms when it does not. This also improves correctness — a 404 now cleanly distinguishes "widget does not exist" from "you cannot read it" (403), which a listing cannot do.

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.6.51](https://github.com/krateo-platformops/frontend/releases/tag/1.6.51) — 2026-09-23

**Widget placement timed out on every attempt (regression from 1.6.50)**
The placement validation introduced in 1.6.50 enumerated all widgets in both
namespaces — on a real cluster this took ~7 100 ms against a 4 000 ms budget,

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.258](https://github.com/krateo-platformops/installer/releases/tag/0.3.258) — 2026-09-22

- **frontend 1.6.49 → 1.6.50** — adds two new composer operations: `addWidget` and `bindData`.
- **frontend-crd** — lockstep bump only; all 44 templates byte-identical to previous release.
- **krateo-autopilot 0.5.6 → 0.5.7** — prompt-only update; extends `portal-protocol` to expose the `composeAdd` (with `kind`) and `composeBind` verbs so the agent knows these operations exist.

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.6.50](https://github.com/krateo-platformops/frontend/releases/tag/1.6.50) — 2026-09-22

The builder agent can now **create** widgets of any kind, not only place widgets that already exist.
Previously the agent had three operations — move, addExisting, addContainer — none of which creates a widget. When asked to add a table or chart the agent reached for `addExisting`, named a widget that did not exist, and the page published cleanly with a hole in it. #353 turned that silent hole into a loud refusal; this release adds the missing capability so a refusal is not the final answer.
**New composer operations (builder):**

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.257](https://github.com/krateo-platformops/installer/releases/tag/0.3.257) — 2026-09-22

Pins `frontend` from 1.6.48 to 1.6.49. One file changed (`chart/files/component-pins.yaml`); blast radius is the frontend pod only — no RBAC, no CRD changes, no fleet re-roll.
- **Widget dropped into a container was invisible.** `defaultExpandAll` is evaluated once at mount, so any widget added after initial render landed inside a collapsed subtree that antd never drew. The widget existed in the draft and the publish set but had no reachable Data, Move, or Remove action because its row was never rendered. (#354)
- **Agent could publish a dangling widget reference.** The agent could write a `resourcesRef` pointing to a widget that did not exist on the cluster, report success, and publish cleanly with no error. The result rendered as a hole on the page. The reference is now validated at the authoring boundary. (#355)

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.6.49](https://github.com/krateo-platformops/frontend/releases/tag/1.6.49) — 2026-09-22

**Agent could place widgets that don't exist on the cluster (#355)**
When the AI agent authored a page, it could insert a `resourcesRefs` entry naming a widget that had never been created, producing a draft that rendered zero rows with no error. A human author cannot do this — the palette and PlaceWidgetModal are constrained to real, listed widgets — but the agent accepted any string. The check now consults the same catalogue the palette uses, so both paths agree on what is placeable.
Two additional corrections came with this fix:

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.256](https://github.com/krateo-platformops/installer/releases/tag/0.3.256) — 2026-09-22

**Every AI agent in the fleet was grounding on an outdated component version list.** `repo-mcp-server` reads `cm/krateo-installed-versions` at startup to override its build-time pins, but the chart never granted the app's ServiceAccount permission to do so. The 403 was swallowed silently (logged at debug), the stale build-time pins were served instead, and nothing surfaced the gap: healthy pod, correct ConfigMap, quiet logs, wrong answers.
Observed impact: `frontend-agent`, asked to build a page referencing a snowplow widget, found only unrelated widgets and produced no output. Two earlier prompt fixes had no effect because it was never a prompt problem.
0.1.4 adds `templates/rbac.yaml`:

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.6.48](https://github.com/krateo-platformops/frontend/releases/tag/1.6.48) — 2026-09-22

**Dropping fourteen widget kinds no longer fails with a missing-field error.**
Table, BarChart, LineChart, PieChart, FlowChart, Breadcrumb, ButtonGroup, Checkbox, Descriptions, Filters, Menu, Radio, Select, and Steps all have required CRD fields whose schema type is `array`. The drop form treated an untouched array field as missing and refused with "‹Kind› requires ‹field› — the CRD rejects it without them". The only workaround was adding a tag and deleting it, leaving the `[]` that the form now writes automatically.
The fix writes `[]` for required array fields that the author has not filled in, which satisfies the CRD. Required scalar fields (blank strings, etc.) are still validated and refused by name. The check is generated from the CRD table rather than a hardcoded list, so future required array fields are covered automatically.

[full note](notes/frontend.md)

---

### [krateo-platformops/frontend 1.6.47](https://github.com/krateo-platformops/frontend/releases/tag/1.6.47) — 2026-09-22

- **Builder: RESTAction picker was always empty** — The "use one that exists" list in the Data modal silently discarded every RESTAction returned by the server. `listPlaceableByCategory` resolved each row's kind through `WIDGET_KINDS`, which only covers the forty-four widget types generated from `helm/frontend-crds`. RESTAction belongs to `templates.krateo.io` and is not in that table, so every row was dropped with no error shown — indistinguishable from an empty namespace. The plural is now passed as a parameter rather than looked up through the shared table: widget rows still resolve through the generated table; action rows use the fixed plural `restactions`. Covered by four new tests against a real listing response shape.

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.255](https://github.com/krateo-platformops/installer/releases/tag/0.3.255) — 2026-09-22

Single commit: four component-pin bumps in `chart/files/component-pins.yaml`.
**frontend 1.6.46** — fixes the Data action introduced in 1.6.45. The modal never opened: clicking the button set state but showed nothing, with no error or console output. Root cause was a null-guard that checked `draftNamespace(files)`, which deliberately returns null for page drafts (their namespace is templated), so the guard blocked the modal for exactly the drafts it was built for.
**frontend-crd 1.6.46** — byte-identical to 1.6.45 across all 44 CRD templates; bumped only to keep the pair in step.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.254](https://github.com/krateo-platformops/installer/releases/tag/0.3.254) — 2026-09-22

- **agents**: removed the unbounded `k8s_get_events` tool across all agents in the fleet (`chart/files/component-pins.yaml`)

[full note](notes/installer.md)

---

### [krateo-platformops/portal 1.8.39](https://github.com/krateo-platformops/portal/releases/tag/1.8.39) — 2026-09-22

The `/portal-builder` landing page has been restructured to fix several broken or misleading elements.
**What was broken:**
- The drafts table rendered as an unlabelled, unheaded grid because the `title` and `description` fields on the Table CR were pruned by the apiserver (Table's CRD has no `preserve-unknown`). The table now lives inside a Card, which is the only widget that can render a section heading.

[full note](notes/portal.md)

---

### [krateo-platformops/alert-troubleshooter 0.2.44](https://github.com/krateo-platformops/alert-troubleshooter/releases/tag/0.2.44) — 2026-09-22

- **Prompt construction**: The incident data is now correctly passed in the user message rather than the method parameter (`handler.py`). This fixes a misplacement that would have sent the wrong content to the model.

[full note](notes/alert-troubleshooter.md)

---

### [krateo-platformops/frontend 1.6.46](https://github.com/krateo-platformops/frontend/releases/tag/1.6.46) — 2026-09-22

**Data modal never opened in the page composer** (`ObjectTreePanel`). The modal's render guard required a resolved `namespace`, but page drafts intentionally store a templated namespace (`{{ include "page.tierNamespace" ... }}`) so that the published chart does not hardcode an authoring namespace. `draftNamespace()` returns `null` for any namespace containing `{{`, so the guard always failed — the button appeared, the click registered, and nothing rendered. The fix applies the same fallback already used elsewhere in the composer (`draftNamespace(files) ?? NEW_DRAFT_NAMESPACE`) and adds a mount-level test that exercises a real `pageDraftFiles` output rather than a hand-written fixture, ensuring the modal opens with its three surfaces and both `apiRef` routes.

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.253](https://github.com/krateo-platformops/installer/releases/tag/0.3.253) — 2026-09-22

- **Bind-data now accepts expressions.** The column form previously blocked pipes, functions, and arithmetic in bind-data fields. The guard is now containment-only (an expression may not escape its interpolation parentheses); validation errors are surfaced by the server through the existing widget error UI.
- **apiRef, widgetDataTemplate, and resourcesRefsTemplate are now exposed in the composer for every widget.** All 44 widget CRDs already declared these fields; the composer was not exposing them, making multi-source joins appear impossible without the agent.
- A new `/list?category=actions` call is made by the frontend after this roll. It uses the same snowplow endpoint already called for widgets, under the caller's own RBAC — no new permissions or services required.

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.6.45](https://github.com/krateo-platformops/frontend/releases/tag/1.6.45) — 2026-09-22

The Page Composer can now author the three fields that control what a widget does with its data source — `apiRef`, `widgetDataTemplate`, and `resourcesRefsTemplate` — all of which have been declared by every widget CRD all along but were previously inaccessible through the UI.
A **Data** action now appears on every drafted widget (not only containers). It opens a modal with three tabs:
- **apiRef** — choose a RESTAction already on the cluster (listed via the same `/list?category=actions` endpoint the widget palette uses, which returned 92 RESTActions on the dev cluster) or write a new one inline that will be published with the page.

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.252](https://github.com/krateo-platformops/installer/releases/tag/0.3.252) — 2026-09-22

Fixes a factually wrong orchestrator prompt. The 0.5.4 prompt stated that `frontend-agent` *delegates* new RESTAction authorship to `snowplow-agent` — measured on a live cluster this is false: `frontend-agent` self-authors, and `snowplow-agent` never takes a turn on that path. An orchestrator reasoning from the old wording assumed the specialist's review was implicit in any RESTAction produced by `frontend-agent`; it is not.
The corrected prompt in 0.5.5 records the permission, the measurement, and the operative instruction: do not treat the delegation as a guarantee.
This is the final piece of a three-part fix. `snowplow-agent` 1.2.2 (0.3.248) and `frontend-agent` 1.5.2 (0.3.249) addressed the authoring side; this closes the orchestrator's outdated description.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.251](https://github.com/krateo-platformops/installer/releases/tag/0.3.251) — 2026-09-22

Corrects a wrong pin introduced in 0.3.250. `2.13.14` contained only docs and dependabot changes; the two fixes it was assumed to carry exist only in `2.13.15`.
**What was broken:**
- **RBAC name collision** — generated Role/RoleBinding were named after the helm release, matching `{{ include "chart.fullname" . }}` whenever the composition name contained the chart name. The chart's own RBAC overwrote the generated permissions (Role is installed before CronJob in helm's order), leaving the composition permanently `Ready=False` with a `forbidden` error on its ServiceAccount.

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.6.44](https://github.com/krateo-platformops/frontend/releases/tag/1.6.44) — 2026-09-22

**bind-data now accepts jq expressions** (pipes, `if/then/else`, arithmetic, `join`, alternatives, etc.) that were previously rejected by the form validator.
The old validator refused anything beyond a simple path on the premise that authors would be left debugging blind. That premise was wrong: the server (snowplow) already returns precise error messages — quoting the bad query, naming the unexpected token, or naming the offending value for runtime faults — and `useWidgetQuery.readErrorDetail` already surfaces those messages in the live preview panel. Authors who write a bad expression see the server's own words immediately, so the blanket rejection provided no safety, only friction.
**What is still refused:** expressions that are structurally unbalanced (e.g. `1) } ], evil: (2`). The expression is interpolated inside a generated `(try ( … ) catch null)` wrapper; a balanced expression cannot escape that wrapper regardless of content, but an unbalanced one can rewrite the generated program. `isContainedExpression` counts delimiters outside string literals, honours backslash escapes, rejects control characters, and caps length. It makes no judgement about whether the jq is semantically correct — that is the server's job.

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.250](https://github.com/krateo-platformops/installer/releases/tag/0.3.250) — 2026-09-22

Component pin bumps in `chart/files/component-pins.yaml`:
- **autopilot** 0.5.3 → 0.5.4 (+ CRDs)
- **alert-troubleshooter** 0.2.42 → 0.2.43 (+ CRDs)

[full note](notes/installer.md)

---

### [krateo-platformops/core-provider 2.13.15](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.15) — 2026-09-22

**Compositions with a CronJob (or any chart using the standard `fullname` helper) could not install** — Generated RBAC objects (Role, RoleBinding, ClusterRole, ClusterRoleBinding) were named after the composition, which is also what Helm's conventional `{{ include "chart.fullname" . }}` template produces. Because Helm's install order places Role (21) and RoleBinding (23) before CronJob (34), the chart's own resources deterministically overwrote the generated ones on every attempt: the binding's subject was rewritten from the CDC's ServiceAccount to the chart's, leaving the controller with no link to the Role. The install then failed on the first resource kind the static baseline role did not already cover — appearing as a missing `batch/cronjobs` permission, which was not the real cause. Generated RBAC objects now carry a reserved `-krateo-rbac` suffix that a `fullname` template cannot produce. Additionally, writes into RBAC owned by an existing Helm release are now rejected with an explicit error, turning a previously silent revert into an actionable diagnosis. (#130, #131, #132)
**A composition interrupted during its first create could wedge permanently** — Incomplete-create recovery checked whether the Helm release existed by calling `Observe`, which also computes drift and runs a self-heal apply. If the chart could not converge (e.g. because a missing RBAC rule blocked it), `Observe` returned an error and recovery interpreted that as "cannot determine creation result", refusing permanently. This wedged the composition and simultaneously blocked the reconcile that would have repaired the RBAC. The fix implements `ExistenceChecker` (from `unstructured-runtime` v1.5.0), which queries Helm storage directly for the narrow existence question only — no drift, no apply. A release in any status (including failed or pending) counts as existing, because the question is whether the create landed, not whether it succeeded. (#133)
**`CompositionDefinition` carried no `Ready` condition after a first-reconcile failure** — `Observe`'s error paths returned early without seeding a `Ready=False` condition, so a definition failing its first reconcile showed only `Synced=False`. It was invisible to any sweep filtering on `Ready==False` and read as "still starting" rather than "broken". The condition is now seeded before any work that can fail, and it persists across failures because `Status().Update` is called before the error is propagated. (#131)

[full note](notes/core-provider.md)

---

### [krateo-platformops/alert-troubleshooter 0.2.43](https://github.com/krateo-platformops/alert-troubleshooter/releases/tag/0.2.43) — 2026-09-22

- **CRD `where` example corrected** — the example in `crd.alert.yaml` previously filtered on a column that this pipeline does not populate, making it non-functional as written. The example now references a column that is actually present in pipeline output.
- Release notes are now generated automatically on a release tag via a trigger shim wired to the org-wide reusable workflow in `krateo-platformops/.github` (pilot repo).

[full note](notes/alert-troubleshooter.md)

---

### [krateo-platformops/installer 0.3.249](https://github.com/krateo-platformops/installer/releases/tag/0.3.249) — 2026-09-22

Bumps the `frontend-agent` pin in `chart/files/component-pins.yaml`.
The 1.5.1 prompt lacked an explicit rule against hand-writing resource thresholds, so
`frontend-agent` was authoring `RESTAction` filters with an invented threshold (`usage <

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.248](https://github.com/krateo-platformops/installer/releases/tag/0.3.248) — 2026-09-22

- **snowplow-agent 1.2.1 → 1.2.2** — fixes an overprovisioning analysis defect where the agent hand-wrote a threshold for pod verdicts instead of using the `provisioning_verdict` and `utilization_pct` helpers from the `quantity` module. The incorrect predicate ("uses less than it reserved") flagged 75 of 91 pods as overprovisioned where the module-based verdict flags 54, and the threshold was not reproducible. The fix enforces use of the full module (`utilization_pct`, `provisioning_verdict`, `health`/`normalize_health`/`usage_health`) so that policy thresholds live in one place and two prompts cannot disagree about what "overprovisioned" means. The prompt text is the only rendered change; the Agent CR is byte-identical between the two chart versions.
> **Note:** The snowplow ≥ 1.12.9 floor established in 1.2.1 still applies. Rollback of snowplow below 1.12.9 while this agent is deployed is not supported, as `sum_quantities`, `utilization_pct`, and `provisioning_verdict` all require that version.

[full note](notes/installer.md)

---

### [krateo-platformops/installer 0.3.247](https://github.com/krateo-platformops/installer/releases/tag/0.3.247) — 2026-09-22

- **nightly-review 0.1.1** — fixes a broken 0.1.0 release: charts shipped without `values.schema.json`, causing `core-provider` to fail with `error getting spec schema: open nightly-review-crds/values.schema.json: file does not exist`. Both CompositionDefinitions were wedged with no `Ready` condition at all (not `Ready=False`), making them invisible to health checks that filter on `Ready == False`.
- **frontend 1.6.43** — the portal was rejecting Cards that the cluster CRDs accepted. `allowedResources` was present in six container CRDs generated by the template but absent from the co-located ajv schemas used for portal-side validation, producing `must NOT have additional properties` errors and silently falling back to source-only preview. A CI drift gate has been added to prevent the two halves diverging again.
- **frontend-crd** pin updated alongside frontend. The CRD files changed in byte count but carry zero semantic differences (key reordering only, 38 byte-identical, 6 key-order-only, no additions or removals). The pin caveat from 1.6.37 — "move as a pair the first time templates actually change" — is now clarified: the trigger is a semantic change, not a changed file.

[full note](notes/installer.md)

---

### [krateo-platformops/nightly-review 0.1.1](https://github.com/krateo-platformops/nightly-review/releases/tag/0.1.1) — 2026-09-22

- **Both Helm charts now ship `values.schema.json`**, fixing a hard install failure introduced in 0.1.0. core-provider reads each chart's schema to derive the Composition CRD; without it, every `CompositionDefinition` stalled with `Synced=False` and *no* `Ready` condition — meaning health sweeps that filter on `Ready=False` reported a clean fleet while the fleet was broken.
  The `nightly-review-crds` chart also gains a minimal `values.yaml` that documents the chart carries no tuneable values (static CRDs only).
  The `nightly-review` app chart's schema is generated from `values.yaml`, asserts full key coverage, and carries no `default` values on schema leaves — a schema `default` is silently applied into the live composition spec by core-provider, making it a hidden override rather than documentation.

[full note](notes/nightly-review.md)

---

### [krateo-platformops/core-provider 2.13.14](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.14) — 2026-09-22

- Added internal reference doc (`docs/internals/cdc-events-and-logs.md`) describing what the CDC (change-data-capture) controller emits: events, structured logs, and the predicates that gate each. Useful for operators debugging reconciliation behaviour or building alerting on top of controller output.
- Added `.github/workflows/release-notes.yaml` — a trigger shim for the org-wide reusable workflow that auto-generates release notes on a release tag. No operator action required.
- `google.golang.org/grpc` bumped from 1.82.1–1.83.0 to **1.83.2** across `core-provider`, `chart-inspector`, and `composition-dynamic-controller`.

[full note](notes/core-provider.md)

---

### [krateo-platformops/frontend 1.6.43](https://github.com/krateo-platformops/frontend/releases/tag/1.6.43) — 2026-09-22

**Widget validation incorrectly rejected valid CRs** — The portal validated widget manifests against two separate schemas: the live cluster's CRD (via `validate_manifest`) and a co-located `<Kind>.schema.json` used by ajv with `additionalProperties: false`. The `allowedResources` property, declared in six container CRDs (Breadcrumb, Card, Descriptions, Filters, Form, Steps), was absent from all six co-located schemas. As a result, a widget the cluster accepted would be rejected by the portal with a spurious validation error, silently dropping the live preview and falling back to source-only display. The failure read as an agent authoring error when the agent was correct.
`allowedResources` has been added to all six co-located schemas, sourced from the CRD's own definition. The six CRDs and the generated `widgetKinds.generated.ts` have been regenerated to reflect the updated key ordering in the schemas (semantically identical — same 22 properties on Card, same 8 on Steps).
A new drift gate test (`schemaCrdDrift.test.ts`) now fails at build time if any closed co-located schema is missing a property its CRD declares, preventing this class of divergence from recurring.

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.246](https://github.com/krateo-platformops/installer/releases/tag/0.3.246) — 2026-09-22

Two new component pins — `nightly-review` and `nightly-review-crds` — are wired into `chart/files/component-pins.yaml`. The component reads platform telemetry and agent conversation history once a night and **proposes** changes (alerts, widgets, agent prompts, gateway policies, documentation) as pull-request-ready Proposal objects. It applies nothing: the agent it consults has no write tool, so a prompt injection in the corpus can produce a refused proposal, never a commit.
**It is inert by default.** The chart ships with `dryRun: true` and an empty `proposalAllowlist`. Installing it causes the platform to be reviewed and Proposal objects to be written, but no repository is touched until two explicit switches are thrown.
Portal gains a `/reviews` page (RESTAction, Table, PageHeader, page root) that renders nightly-review Proposal output. Both API reads carry `continueOnError`, so a cluster without the `review.krateo.io` CRDs shows an empty table rather than a broken page — portal and nightly-review can be installed in either order.

[full note](notes/installer.md)

---

### [krateo-platformops/portal 1.8.38](https://github.com/krateo-platformops/portal/releases/tag/1.8.38) — 2026-09-22

**`/reviews` page under Observability** — adds a nightly platform review page that lists open pull requests produced by the nightly review service. The page surfaces four new Helm objects: a `RESTAction`, a `Table`, a `PageHeader`, and the page root (`flex.page-reviews`). No new widget kinds, no CRD changes.
Key design decisions documented in the commit:
- Rows are sorted undecided-first, then by observation count, not by recency, so well-grounded proposals are not buried by last night's noise.

[full note](notes/portal.md)

---

### [krateo-platformops/nightly-review 0.1.0](https://github.com/krateo-platformops/nightly-review/releases/tag/0.1.0) — 2026-09-22

First release of `nightly-review`, a Kubernetes operator that reads Krateo platform telemetry and kagent conversation history nightly, proposes changes (new alerts, portal widgets, agent-prompt corrections, gateway policy tuning, missing documentation) as pull requests and `Proposal` CRDs, and applies nothing automatically.
A fresh install has `dryRun: true` and an empty target `allowlist`. The agent runs, produces `Proposal` objects you can inspect, and opens no pull requests until you opt in to both switches. The system is designed to earn trust before touching production repositories.
**Agent proposes; service writes.** The agent (Claude Opus 5, 1 M context) returns JSON. The service schema-checks, redacts, and allowlist-filters that JSON before any write reaches a repository, using a credential the model cannot access. A successful prompt injection can produce a refused proposal, not a commit.

[full note](notes/nightly-review.md)

---

### [krateo-platformops/installer 0.3.245](https://github.com/krateo-platformops/installer/releases/tag/0.3.245) — 2026-09-22

- **frontend 1.6.41 → 1.6.42** (+ frontend-crd, unchanged): fixes a race condition between concurrent preview applies introduced in 1.6.40. The apply sequence deletes existing objects then re-creates them; if two applies ran simultaneously, the second sweep could race ahead of the first re-create, producing a `409 Already Exists` conflict. The failed apply was silently rolled back, causing the "Rendered (live)" tab to disappear until a subsequent successful apply restored it. Because the tab eventually recovered on its own, the defect appeared as sluggishness rather than an error. 1.6.42 serialises applies so only one runs at a time.
Single file changed: `chart/files/component-pins.yaml`.

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.6.42](https://github.com/krateo-platformops/frontend/releases/tag/1.6.42) — 2026-09-22

**Builder: concurrent preview applies no longer produce 409 conflicts** (`useDraftFileBuses.ts`)
When editing a draft, each change triggered a full apply cycle — DELETE existing objects, then POST the new ones. If two applies overlapped, the sweep from the second could race between the delete and create of the first, causing the API server to return a 409 (`already exists`). The affected apply was rolled back and the "Rendered (live)" tab disappeared from that drawer until a later apply succeeded. The issue self-healed, which made it easy to miss in normal use.
The fix introduces a lock-and-drain gate: a new apply arriving while one is in flight sets a pending flag instead of starting immediately. When the in-flight apply finishes, exactly one more apply runs against the final state at that moment — not one per intermediate edit. The initial apply at draft start goes through the same gate.

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.244](https://github.com/krateo-platformops/installer/releases/tag/0.3.244) — 2026-09-22

- Bump `frontend` and `frontend-crd` from 1.6.40 to 1.6.41.
  This is the second half of a two-part fix for a rendered pane showing stale (zero-row) data after an apply. 1.6.40 made the preview sandbox follow the draft; 1.6.41 makes the rendered pane refetch when the sandbox content changes. The root cause: a mounted pane whose URL never changed had no trigger to refetch, so the widget query cache was never invalidated regardless of stale time. The fix reuses the existing widget-query invalidation that write actions already perform (`useHandleActions`). Neither half alone is sufficient; both are required for the pane to show correct data after apply.

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.6.41](https://github.com/krateo-platformops/frontend/releases/tag/1.6.41) — 2026-09-22

**Builder: rendered pane now refetches after an apply** (#346, follow-up to #345)
After #345 made the sandbox serve the updated draft, the preview pane still displayed stale data. Widget queries are keyed on the fetched URL, and that URL never changed when an apply updated what the sandbox served — so the pane had no trigger to refetch. A query going stale is not the same as fetching; a mounted pane whose URL is unchanged will not re-request data on its own.
The fix invalidates the entire `['widgets']` query key after a successful apply, mirroring what widget write actions already do via `useHandleActions`. The full key (not just the page root) is invalidated because a page renders its children through their own queries — invalidating only the root would refresh the frame while leaving child widgets stale.

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.243](https://github.com/krateo-platformops/installer/releases/tag/0.3.243) — 2026-09-22

- bump `frontend` and `frontend-crd` from 1.6.39 to 1.6.40 — fixes a bug where the preview sandbox was only populated once (at draft seed time) and never updated on subsequent edits, causing the "Rendered (live)" surface to silently display stale content while the canvas and publish set reflected the current state.

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.6.40](https://github.com/krateo-platformops/frontend/releases/tag/1.6.40) — 2026-09-22

**Builder sandbox now reflects all draft edits, not just the initial seed** (`#345`)
The "Rendered (live)" preview was only ever accurate at the moment a draft was created. Any subsequent edit — dragging a widget onto the canvas, binding a data source, wiring a child into a container — updated the held draft store but never reached the preview sandbox. The sandbox silently served a stale page while the UI showed it as live.
The fix: every accepted draft write now schedules a debounced re-apply of the full held draft to the sandbox via the existing `previewLive` / `previewPage` path. The debounce (700 ms) coalesces the several writes that a single gesture produces so the sandbox is torn down and rebuilt once per interaction, not once per file touched. The timer is cleared on unmount to prevent a late-firing apply from writing into an already-closed sandbox.

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.242](https://github.com/krateo-platformops/installer/releases/tag/0.3.242) — 2026-09-21

- **frontend** 1.6.38 → 1.6.39
- **frontend-crd** 1.6.38 → 1.6.39 (no schema changes)
- **portal** 1.8.36 → 1.8.37

[full note](notes/installer.md)

---

### [krateo-platformops/portal 1.8.37](https://github.com/krateo-platformops/portal/releases/tag/1.8.37) — 2026-09-21

`card.author-widget`, `card.compose-page`, `form.author-widget`, and `form.compose-page` are gone. The page builder now exposes a single path: the drag-and-drop composer.
The Forms were removed because they could only produce flat pages with static `widgetData` — no Rows, Cols, or Tabs, no `apiRef`, no `widgetDataTemplate`. That rules out 212 of 425 shipped widget templates, which compute their data server-side. The Forms looked like peer alternatives to the composer but could not reach the same results.
**Gap introduced:** the composer places and arranges widgets that already exist; it cannot author a brand-new Paragraph, Card, or Statistic from scratch. That use case is now only reachable through Autopilot until the palette gains a "new widget" pick.

[full note](notes/portal.md)

---

### [krateo-platformops/snowplow 1.12.9](https://github.com/krateo-platformops/snowplow/releases/tag/1.12.9) — 2026-09-21

A new built-in jq module (`quantity.jq`) adds quantity parsing for Kubernetes resource strings — CPU values like `"100m"`, memory like `"71192Ki"`, and nanosecond-scale metrics like `"4817987n"` — converting them to base units so they can be compared, sorted, and passed to the existing `health` functions.
Previously, RESTActions joining resource requests with metrics.k8s.io samples had no way to turn opaque quantity strings into comparable numbers. The join was correct but produced a table that could not answer any question.
Functions added:

[full note](notes/snowplow.md)

---

### [krateo-platformops/frontend 1.6.39](https://github.com/krateo-platformops/frontend/releases/tag/1.6.39) — 2026-09-21

The canvas and preview pane now share the centre column of the Page Composer, split by a draggable divider. Previously the preview rendered below the entire builder row, which meant it was off-screen whenever the draft was short enough that the row did not fill the viewport — the common case for work in progress. The two panes are now visible simultaneously without scrolling, so edits and their rendered output are always on the same screen.
The divider is keyboard-operable (arrow keys nudge, Home/End snap to bounds) and is clamped so neither pane can be collapsed entirely. Each column scrolls independently; the document no longer scrolls. Below the narrow-viewport threshold the previous wrapping behaviour is preserved.
Removed a redundant "executing" indicator from the Autopilot rail. While streaming, a yellow blinking caret appeared above the live-activity strip, which already shows its own yellow "working…" mark — two stacked indicators for the same state. The caret was removed; the live-activity mark remains. The surviving indicator is now guarded with `prefers-reduced-motion` so the indefinite blink stops for users who have requested reduced motion.

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.241](https://github.com/krateo-platformops/installer/releases/tag/0.3.241) — 2026-09-21

Bumps `frontend` and `frontend-crd` from 1.6.37 to 1.6.38. This is a UI-only update (composer drag-and-drop legibility); no CRD changes, no schema changes.
Three visual defects in the Page Composer are fixed:
- **Drag chip** was drawn at the grab offset on top of the label it was hovering, making the dragged widget's name unreadable. The chip is now opaque, elevated, and offset clear of the pointer.

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.6.38](https://github.com/krateo-platformops/frontend/releases/tag/1.6.38) — 2026-09-21

Three visual defects in the composer, all visible during normal use:
- **Drag chip was illegible.** The chip shown while dragging a widget was 27px wide, translucent, and rendered directly over the label of the widget beneath it. It is now an opaque, elevated chip offset clear of the pointer, with the drop-target accent as its border.
- **Palette labels wrapped mid-word.** Kind names such as "ButtonGroup" and "PageHeader" broke across lines ("ButtonGrou" / "p"). Kind rows no longer wrap, and the plural badge is suppressed on kind rows — it could not fit alongside the full name and caused the name to truncate. Instance rows retain the plural. Filtering still matches on plural forms.

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.240](https://github.com/krateo-platformops/installer/releases/tag/0.3.240) — 2026-09-21

- **frontend + frontend-crd: 1.6.33 → 1.6.37** (`chart/files/component-pins.yaml`). Four frontend releases were tagged and published but never pinned here; this bump closes the divergence between git and the live cluster.
**1.6.34** — fixes two composer defects: a container locked to the first widget dropped into it (silently refusing subsequent drops), and a deleted widget that persisted in the draft and was emitted in the change request despite the author having removed it.
**1.6.35** — the Files tab shows the live draft and edits are undoable. Widget kind metadata is now derived from the CRDs at build time (compiled into `widgetKinds.generated.ts`) rather than read at runtime, reducing coupling.

[full note](notes/installer.md)

---

### [krateo-platformops/frontend 1.6.37](https://github.com/krateo-platformops/frontend/releases/tag/1.6.37) — 2026-09-21

Previously, binding an API response to a widget only worked for Tables. Any other kind that accepts live data (LineChart, BarChart, etc.) had to be hand-written in YAML after creation. The binding emitter now targets the correct array property for each kind, derived from the widget's CRD:
- Kinds with `dataSource` use that field; kinds with `data` use that; structural arrays (`items`, `allowedResources`) on containers are never filled with fetched rows.
- A kind that has neither is refused by name rather than silently emitting a no-op template.

[full note](notes/frontend.md)

---

### [krateo-platformops/frontend 1.6.36](https://github.com/krateo-platformops/frontend/releases/tag/1.6.36) — 2026-09-21

**Keyboard editing in the tree now works end-to-end.** Move-up/move-down and reparent operations in the Object Tree previously produced no feedback, no announcement, and destroyed focus after every action (activeElement became `body`, costing ~100 keystrokes to recover position). A live ARIA region now announces every outcome — successes and refusals — mounted unconditionally so it exists before its first message. Focus is restored by `aria-label` after each operation.
**Widget icons now cover the full palette.** The icon map covered 11 widget kinds while the palette offered 44. The 33 unrecognised kinds all rendered the same generic block glyph, implying distinctions that were not there. Every kind now has its own icon. A test asserts coverage against the generated kind set, so a kind added to the CRDs will fail the test rather than silently joining the undifferentiated rows.
**Palette discovery no longer requires a hand-maintained list.** Previously, placeable widgets were enumerated by a RESTAction in the portal chart (`page-composable`) with seven kinds hardcoded across eight API steps in a separate repository. Any kind missing from that list was absent from the palette with no error. The palette now queries snowplow's `/list?category=widgets` endpoint, which discovers all widget GVRs server-side and returns every instance the user may see across all 44 kinds. The `page-composable` resource in the portal chart can be deleted whenever that repo next releases; nothing here reads it and leaving it deployed is harmless.

[full note](notes/frontend.md)

---

### [krateo-platformops/frontend 1.6.35](https://github.com/krateo-platformops/frontend/releases/tag/1.6.35) — 2026-09-21

The palette previously allowed creating five layout kinds (Flex, Row, Col, Card, Tabs) and could only reference widgets already present on the cluster. All other forty-four widget kinds were unreachable to the builder. This release removes that constraint.
**What changed:**
- **Palette now offers all 44 widget kinds** — eleven containers and thirty-three widgets — derived directly from the CRDs rather than maintained by hand. PageHeader, which the composer always treated as a leaf, is now correctly offered as a container.

[full note](notes/frontend.md)

---

### [krateo-platformops/frontend 1.6.34](https://github.com/krateo-platformops/frontend/releases/tag/1.6.34) — 2026-09-21

The canvas now uses [dnd-kit](https://dndkit.com/) instead of the browser's native HTML5 drag API. Four structural defects in the old implementation are fixed as a result:
- **Refusals were silent.** Native DnD requires `preventDefault` on `dragover` to allow a drop, so declining it (the correct way to block an illegal placement) meant the `drop` event never fired and the reason computed by `planAdd`/`planMove` could never surface. Every container is now a droppable; the kernel refuses, and the reason reaches the UI.
- **Touch did not work at all.** Native DnD does not fire on coarse pointers. The canvas was inert on tablets; tree controls were hidden behind `:hover`. `PointerSensor` covers mouse, trackpad, and touch.

[full note](notes/frontend.md)

---

### [krateo-platformops/installer 0.3.239](https://github.com/krateo-platformops/installer/releases/tag/0.3.239) — 2026-09-21

## 0.3.239
### Must act on: autopilot and frontend must roll together
`krateo-autopilot` 0.5.2 → 0.5.3 and `frontend` 1.6.32 → 1.6.33 are co-dependent and **must be deployed in the same installer version**. Rolling autopilot alone with a frontend older than 1.6.33 will leave the agent reading compose-bus fields that do not exist in that frontend, producing the degraded behaviour described below.

[full note](notes/installer.md)

---

