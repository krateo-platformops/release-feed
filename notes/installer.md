## 0.3.1119 — 2027-01-02

### Breaking Changes and Manual Steps
*   **Custom Policy Roles:** If you have policies targeting kinds other than Pods, Services, Deployments, StatefulSets, DaemonSets, ReplicaSets, Jobs, or CronJobs, apply the necessary read role before upgrading.
*   **Downgrade Path:** To downgrade below version 0.3.1104, you must stop at 0.3.1103 first. When downgrading to 0.3.1118, remove `componentValues.kyverno.kyverno.secretTriggers.enabled` from your values.

### Changes
*   Updated Kyverno chart from 3.9.6 to 3.9.7.

### Configuration
*   New setting `componentValues.kyverno.kyverno.secretTriggers.enabled` (default `true`). Set to `false` if no policies are triggered by Secrets.
*   Kyverno pods restart once during upgrade; admission controller waits 10 seconds before stopping.


## 0.3.1118 — 2027-01-02

### Breaking
- Keycloak restarts once during upgrade; sign-in is unavailable until pods are ready.
- `KeycloakUser` resources with inline password `value` must be updated to use `valueSecretRef` or `secretDataSecretRef` before upgrading. Inline values are now refused.
- Set `db.cloudnativepg.serviceAccount` to `existing` and define `db.cloudnativepg.imageName` for existing databases before applying. Once set, `imageName` must not be removed.
- The Keycloak Operator RoleBinding to the built-in `view` role has been removed.
- To downgrade below 0.3.1104, you must stop at 0.3.1103 first.

### Changes
- Updated Keycloak and Keycloak Operator to 0.24.0 (Keycloak 26.8.3).
- Updated Keycloak Config Kog to 0.39.0.
- Added `componentValues` for Keycloak shutdown, outgoing HTTP timeouts, CloudNativePG affinity, and External Secrets controller service accounts.

### Fixes
- Deleted Keycloak groups were incorrectly recreated with new IDs; this is now prevented.
- Restored databases with recovery enabled now receive a full backup schedule.
- Keycloak pods now answer for 5 seconds during stop to allow graceful connection termination.


## 0.3.1117 — 2027-01-02

### Breaking

- **git-provider 0.19.0:** `secretRef`, `usernameRef`, and `configMapKeyRef` must reference objects in the resource's own namespace. Cross-namespace references are refused.
- **Kubernetes version:** Kubernetes 1.30 or later is required.
- **Upgrade:** Count resources requiring changes before updating. If `git-provider` and `git-provider-crd` are in `components`, update both to 0.19.0 or remove both.
- **Downgrade:** To downgrade below 0.3.1104, stop at 0.3.1103 first. When reverting to 0.3.1116, keep `git-provider` components at 0.19.0.

### Changes

- Updated `git-provider` and `git-provider-crd` from 0.17.0 to 0.19.0.
- `LocalResource` `fromRef` copies objects only from its own namespace.
- Credential redirects follow only the same server; moved repositories require a URL update.
- Sources with a `.git` folder or file below the root now error.
- Deleting a resource no longer waits for its Secret.
- `LocalResource` detects commit drift and rewrites files if syncing is enabled.
- `toRepo.credentials` of a `LocalResource` can be changed in place.


## 0.3.1116 — 2027-01-02

### Breaking

*   **Downgrade Steps:** To downgrade below this version, remove new settings from your values first. Older versions drop them without warning.
    *   To downgrade below `0.3.1113`, stop at `0.3.1113` first (older versions do not recognize `zendesk-organisations-crd`).
    *   To downgrade below `0.3.1104`, stop at `0.3.1103` first (older versions do not recognize `gate-writer`).

### Changes

*   **Zendesk Components:** Updated `zendesk-kog` (0.5.1 → 0.8.0) and `zendesk-organisations` (0.5.0 → 0.8.0).
    *   Introduces `zendesk-organisations-crd` (`SupportRules`, `SupportQueues`). Installed only with `features.serviceDesk` (off by default).
    *   New configuration options available for request categories, subcategories, organization lists, support queues, and routing rules. Features remain off until configured.
    *   `zendesk-kog` field definitions (`referenceFieldId`, `ticketFormId`, `requestKind.fieldId`) are now set via `componentValues.zendesk-kog.restDefinitions.request`.
*   **Affinity Settings:** `componentValues.snowplow.affinity` and `componentValues.krateo-sse-proxy.affinity` are now accepted. Previously, these values were refused.


## 0.3.1115 — 2027-01-02

### Breaking
- If `customRoles.namePrefix` was changed in `krateo-capability-roles`, set `componentValues.portal.adminReadCustomRolePrefix` to the same value.
- To downgrade to 0.3.1114, remove `componentValues.portal.adminReadCustomRolePrefix`, `componentValues.resources-page.logsNamespace`, and `componentValues.clusters-page.serviceDeskNamespace` from values first.
- To downgrade below 0.3.1104, stop at 0.3.1103 first.

### Changes
- Updated portal and pages to 1.8.334.
- Unavailable actions are greyed out with reasons instead of hidden.
- Sidebar numbers are visible again; pages with identical names in different namespaces have separate entries.
- Service desk queue lists requests from all organizations to authorized readers.
- Blueprint status page opens after submitting a new version; deleting blueprints indicate status.
- Failed reads name HTTP status and content; compositions with unknown state explain why.
- Audit page labels more records, shows emergency access, and counts each record once in activity charts.


## 0.3.1114 — 2027-01-02

### Breaking

Downgrading to 0.3.1113 or earlier requires manual cleanup. You must remove declared settings from your values and the Installer object before reverting. Specifically, remove all keys under `selfservicePlatform`. If present, even as empty text, the older Installer cannot render charts (conditions `ChartRenderable` and `Ready` become `False`).

*   If `child-tenancy-tenants` was used, end tenancy according to `selfservice-krateo` documentation before removing settings.
*   To downgrade below 0.3.1104, stop at 0.3.1103 first due to the `gate-writer` component.

This release declares new settings in `selfservicePlatform` and `componentValues` for use with later chart versions. No component versions are bumped, and no defaults change. Settings have no effect until explicitly set.

New settings include:
*   `selfservicePlatform`: `child-tenancy-tenants`, `child-tenancy-compositions`, `child-tenancy-own-namespaces`, `child-tenancy-ended`, `openstack-console-requires-acr`.
*   `componentValues`: Keys for `selfservice-status`, `child-platform-profile`, `tenant-onboarding`, `krateo-capability-roles`, `cmp-usage-collector`, and `external-secrets` (specifically `rbac.serviceAccountTokenCreate`).

Unknown settings set in these paths are dropped by the Installer; the component remains Ready using chart defaults. The Installer object condition `FieldsDeclared` becomes `False` if unknown fields are present.

When patching settings immediately after update, specify the version in the resource (`installers.<version>.composition.krateo.io`) to prevent older versions from dropping the fields.


## 0.3.1113 — 2027-01-02

## Breaking

*   **Database Backup:** Back up the showback database before updating. The schema changes on first start.
*   **Billing Calculation:** Compute amounts may decrease. Billing now uses request alone unless `childReader.useFigures: "bill"` is configured.
*   **Service Interruption:** Showback restarts during update; cost pages may be unavailable for up to one minute.
*   **Rollback:** Reverting to 0.3.1112 requires removing new configuration keys and running a migration job before downgrading.

## Changes

*   Updated showback to 0.18.3 and cmp-usage-collector to 0.15.0. Features include Costs tab, budget limits (off by default), corrected hour counting, and OpenStack blueprint instance tracking. New configuration keys available for TLS, OTel, and metrics.


## 0.3.1112 — 2027-01-02

### Breaking
*   Remove the temporary `authn-crd` component entry from your values file if it was added for the 0.3.1111 upgrade.

### Changes
*   Updated `authn` and `authn-crds` to 0.126.0.
*   Enables username moving and retirement, account hashing in tokens, and new audit counters.
*   Requires `otel-collector-daemonset` 0.1.75+ for username moves and audit library 0.38.0+ for custom audit tools.
*   Defaults differ from Installer 0.3.1105 and older: kubeconfig not returned in sign-in responses; username names omitted from audit records.


## 0.3.1111 — 2027-01-01

### Breaking

- `otel-collector-tailsampling` 0.1.34 requires Kubernetes 1.30 or later.
- Custom `otel-collector-daemonset` configurations for `addressMinimisation.audit.exactAddress.actions` or `processors.transform.log_statements` now override chart defaults which have changed. Compare your values with the new defaults.
- Rollback below 0.3.1104 requires stopping at 0.3.1103 first due to the `gate-writer` component.
- Leave `auth.sessionCheckUrl` empty unless running snowplow 1.12.106 or later; older versions return 503 errors on all routes.
- `terminationGracePeriodSeconds` must be at least 30 seconds higher than `lifecycleHooks.preStop.sleep.seconds` (defaults: 75s and 40s).
- ClickHouse and collectors restart once during update.

### Changes

- Updated observability charts to 3.1.225 and alert-provider to 0.2.124.
- Platform components without available pods for 10 minutes now open Critical incidents (sign-in, portal, API, gateways). Some metric-based alerts now open incidents that require manual closure upon recovery.
- Security logs table added (off by default). Enable via `componentValues.krateo-observability.securityLogs.enabled` and related otel-collector settings.
- `krateo-sse-proxy` can verify sign-in status via `componentValues.krateo-sse-proxy.auth.sessionCheckUrl` (off by default).
- `alert-provider` now requests corrections only for incorrect report parts by default. Set `config.correctionPatch: false` to request the whole report.
- Incident analysis now includes reasons for missing verdicts (e.g., API server unresponsive).
- Audit record addresses named by request headers are shortened like client addresses, except during administrator session takeover.
- When rolling back, remove new settings from `componentValues` and empty `auth.sessionCheckUrl` before reverting. Open incidents remain open and must be closed manually.


## 0.3.1110 — 2027-01-01

## Breaking

*   **Downgrading below 0.3.1104:** You must stop at version 0.3.1103 first. Older versions refuse the step because they do not recognize the component gate-writer.
*   **Existing `expose: false` settings:** If your values already specify `expose: false` for a component with a public address, that address is now removed. Previously, this setting was ignored. The component's Service becomes `ClusterIP`, and its route, listener, and certificate name are removed. Consult `docs/api.md` before applying this to authn, snowplow, keycloak, or frontend.

## New Settings

*   `exposure.signInMaintenance`: Takes public sign-in routes offline for maintenance.
*   `components: [{name: <component>, expose: false}]`: Removes a component's public address while keeping it accessible inside the cluster.

## Upgrade Path

*   **Reverting to 0.3.1109:** Both settings are dropped. Closed addresses open again, and sign-in routes become public.


## 0.3.1109 — 2027-01-01

## 0.3.1109

### Breaking

*   Downgrading to 0.3.1108 requires the `kyverno` and `cert-manager` namespaces to exist if their definitions are served.
*   Downgrading below 0.3.1104 requires stopping at 0.3.1103 first.

### Fixes

*   The Installer no longer blocks when a component with its own namespace (e.g., kyverno, cert-manager) is disabled but its definition remains served. Previously, the Installer stayed not Ready with `namespaces "kyverno" not found`.
*   No action is required for upgrades. Manually created namespaces from previous workarounds can remain.


## 0.3.1108 — 2027-01-01

## Updates

- Updated `frontend` to 1.8.255, `alert-provider` to 0.2.122, and `krateo-tag-governance` to 0.13.0.
- `frontend-crds`, `builder-gate`, and `alert-provider-crd` were updated to match their respective components.
- The `alert-provider` now supports the `config.alertNotEvaluatingAfter` key (no default set).


## 0.3.1107 — 2027-01-01

### Breaking

*   **authn configuration:** If you set `componentValues.authn.env.AUTHN_PEOPLE_INCLUDE_ACCOUNT`, remove it. Use `componentValues.authn.people.includeAccount` instead. The chart refuses the old environment variable.
*   **alert-provider namespaces:** Alerts outside the platform's namespace now see only their own namespace rows. If you have existing Alerts outside the platform namespace, add their namespace to `componentValues.alert-provider.config.platformNamespaces`.
*   **Request form routing:** If your request form has its own route (`componentValues.identity-lifecycle.accessRequest.intake.route.enabled`), it no longer publishes on a second host. Use the address on the portal's host.

### Updates

*   Updates `authn` to 0.122.0 and `alert-provider` to 0.2.121.

### Changes

*   **authn:** New `status.signInEnded` field on `Person` objects. `status.account` is written when `people.includeAccount` is enabled.
*   **alert-provider:** Alerts refused by HyperDX now report status and reason. Deleted Alerts are retained until HyperDX removal completes (default 1h). Incident workload lists are bounded.
*   **Installer:** New option `exposure.strangerRoutes.enabled` allows policies to treat unsigned requests separately via `snowplow-strangers` and `snowplow-preflight` routes.


## 0.3.1106 — 2027-01-01

## Breaking

*   `blueprint-render-service` limits outgoing connections by default. For chart sources on a private address, configure `config.privateChartHosts` and `networkPolicy` under `componentValues.blueprint-render-service`.
*   The installer no longer passes `vertexAI` to `model-configs`. Gemini is selected for three slots only when models do not go through the agent gateway and no local model is used.
*   Assistant conversations are retained for 90 days by default (`componentValues.kagent.postgres.retention.sessionDays`).

## Updates

*   Updated `authn` to 0.121.0, `snowplow` to 1.12.107, `model-configs` to 0.5.0, and `blueprint-render-service` to 0.11.0. New optional keys are declared but unset.

## Changes

*   Components residing in their own namespace remain installed during version changes.
*   Package templates no longer include comment text.
*   `trial-reaper` reports only unless overridden by the operator.
*   `check-rendered-names` prints refusal messages in full.


## 0.3.1105 — 2027-01-01

Helm template comments are now stripped before packaging. This reduces the size of the Helm release Secret, as comments previously accounted for over half of the template content. The rendered chart output remains unchanged.

New validation scripts verify consistency between source and packaged templates using Go's template parser. The shared release workflow was updated from 3.8.0 to 3.24.0 to support the `template_comments_strip` option.


## 0.3.1104 — 2026-12-31

### Breaking Changes and Required Actions

*   **Selfservice Line Update:** Updates from 0.2.173 to 0.2.177.
*   **Pre-Update Configuration:** If `features.selfservice` is enabled, set `componentValues.child-platform-profile.childKrateo.ssoFederation.chart.version: "0.4.1"` before updating. Remove this setting once `selfservicePlatform.postgres-image` is set and selfservice-krateo reaches 0.2.177.
*   **Git Provider Tokens:** If the platform provides Git login, define customers in `selfservicePlatform.git-provider-token-tenants` before raising selfservice-krateo. If unset, no customers receive tokens.
*   **Tenant Admission:** If `features.tenantAdmission` is on and the installer release name is not `installer` in `krateo-system`, set `componentValues.tenant-admission.platformWriters` during the update.
*   **Etcd Snapshots:** New platforms snapshot every 6 hours (keep 28, alert after 8 hours). Existing platforms retain current settings unless manually updated. To revert settings, remove `maxAgeHours`, `keep`, and `alertAfterHours` together with `componentValuesUnset`.
*   **Rollback:** To revert to 0.3.1103, remove `features.gateWriter` and `componentValues.gate-writer` from values first.

### New Features

*   **Gate-Writer Component:** `gate-writer` can now be installed via `features.gateWriter`. It is off by default and requires `features.blueprintRollout`. Configuration keys are under `componentValues.gate-writer`.

### Component Updates

*   **child-sso-federation:** Updated to 0.5.2. Requires PostgreSQL image configuration for customer platforms with Keycloak.
*   **tenant-admission:** Namespaces containing `-x-` or starting with `x-` are rejected. Pod labels reserved for the platform cannot be set by customer pods.
*   **tenant-onboarding:** Renders refuse tenant roles writing `vclusters`, `openstacks`, `novas`, or `krateoauthbasics`. Quotas now include room for one control plane.
*   **git-provider:** Updated to 0.19.0 in customer platforms (requires selfservice-krateo ≥ 0.2.175).
*   **blueprint-rollout:** Approved blueprint versions with `chart.gate` entries require later versions to also carry `chart.gate`.
*   **break-glass:** Grants with audit records can only be deleted after ending and record acceptance. Revocation works at any time.
*   **Definitions:** `ChildPlatformProfile` and `Announcement` definitions persist even if their component is removed.


## 0.3.1103 — 2026-12-31

- Updated snowplow and snowplow-crd from 1.12.103 to 1.12.104; the snowplow component will restart once during upgrade and may use increased memory with many cached answers.


## 0.3.1102 — 2026-12-31

### Breaking Changes and Upgrade Notes

*   **Helm Values Required:** New `otel-collector-export` keys must be set via Helm values files. `kubectl patch` or `kubectl edit` will drop them with only a warning.
*   **Upgrade Continuity:** Keep your `componentValues.otel-collector-export` block and its entry in `components` in every values file during upgrade. Omitting them reverts configuration to installer defaults.
*   **Chart Compatibility:** Keys for `child-platform-profile` and `showback` require chart versions newer than those pinned in this installer (e.g., `componentVersions` 0.2.175+). Older charts will refuse these keys.
*   **ClickHouse TLS:** TLS configuration keys require a `krateo-observability` version that supports them.
*   **Queue Storage:** Enabling `queueStorage` replaces the Deployment with a StatefulSet, causing approximately 11 seconds of downtime while pods restart.
*   **Resource Cleanup:** Disabling the export leaves queue volume claims, leases, and the CA Secret until manually deleted.
*   **Rollback:** To revert to 0.3.1101, remove the new keys from your values first.

### Changes

*   Added optional keys under `componentValues` for `child-platform-profile` (installer versions, read resources), `showback` (budgets, rating repair), and ClickHouse TLS settings.
*   Updated `otel-collector-export` from 0.1.8 to 0.1.10. Export remains off by default.
*   `otel-collector-export` now refuses data when memory usage exceeds 45% of its limit (previously 80%).
*   `selfTelemetry` for the exporter sends no data until an endpoint is configured.
*   Updated `allowed-component-removals.yaml` to allow `gate-writer` removal.


## 0.3.1101 — 2026-12-31

### Breaking

- Upgrade CRDs before their corresponding charts: `frontend-crd` before `frontend`, `authn-crd` before `authn`, and `access-review-crd` before `access-review`.
- The `authn` chart now rejects malformed names, hosts, Secret keys, and image references. Verify `componentValues.authn`.
- The `access-review` telemetry endpoint must be reachable, or set `otel.auditLogs` to `off`.
- On Cilium clusters, Portal adds a network rule allowing Marketplace jobs to reach the API server. Disable this by setting `portal.marketplace.registries.apiServerEgress` to `port` or configuring `apiServerCidrs`.
- To revert to 0.3.1100, remove new configuration keys from values before downgrading.

### Updates

- Updated portal to 1.8.331, frontend to 1.8.250, authn to 0.117.0, and access-review to 0.2.14; added optional keys under `componentValues` for navigation access checks, garbage collectors, and group membership writer restrictions.


## 0.3.1100 — 2026-12-31

### Breaking

*   **Prerequisite Updates:** Before upgrading, ensure `krateo-observability` is at least `0.1.130` and `otel-collector-daemonset` is at least `0.1.60`.
*   **Environment Variables:** If `SECRET_REFERENCES_NAMESPACE` or `SECRET_REFERENCES_SERVER` are set manually in `env`, `cdc.env`, or `chartInspector.env`, remove them. Use `secretReferences` instead, or the core-provider chart will fail.
*   **CRD Persistence:** `core-provider-crds` now remain in the cluster after `helm uninstall`. **Warning:** Do not uninstall or switch off `core-provider-crds` on version `0.3.1099` before upgrading. Those CRDs are deleted during uninstall, which removes every definition.
*   **Pod Termination:** `terminationGracePeriodSeconds` increased from 45 to 75 for core-provider and composition controllers. Drains or uninstalls may take up to 30 seconds longer per pod.

### Changes

*   Updated `core-provider` and `core-provider-crds` to `2.13.206`.
*   Updated `snowplow` and `snowplow-crd` to `1.12.103`.
*   `core-provider` secret reference validation runs in `report` mode: cross-namespace Secret usage triggers Warning events but is not refused.
*   `COMPOSITION_CONTROLLER_RBAC_PRUNE` runs in `report` mode.
*   `componentValues.snowplow.terminationGracePeriodSeconds` is now configurable.
*   Composition error messages now show chart-specific text if listed in `core-provider.errorTexts`; otherwise, file and line details are shown.
*   Core-provider, snowplow, and every composition controller will restart during upgrade.


## 0.3.1099 — 2026-12-31

### Breaking

- `clickstack-agent` is no longer installed unless the ClickHouse server is also installed. Existing ClickHouse servers are retained and reported.

### Changes

- Assistants no longer reference tool servers that are not installed. This prevents configuration errors where assistants name missing servers due to mismatched feature flags (e.g., `features.coreAgents` enabled while `features.specialistAgents` is disabled).
- The installer now disables references to tool servers if the server is disabled or set to `registerOnly`.
- Assistants already installed are not reinstalled when a dependent server is set to `registerOnly`.
- Values explicitly set in `componentValues` are preserved.


## 0.3.1098 — 2026-12-29

## Breaking

- The chart root-schema gate now validates `service.type` configuration for exposed components. Pins targeting charts without `service.type` must set `serviceType: false`. Additionally, if a pinned chart cannot be pulled during verification, the run fails as NOT VERIFIED.

## Fixes

- Resolves an issue where initiating an upgrade immediately after a previous one caused the installer to wait indefinitely. The upgrade Job now explicitly records the version in every write to the `Installer` object. Existing stuck upgrades will resolve after upgrading to this version.
- Documentation and example commands now explicitly specify versions when writing to compositions.

## Changes

- Chart icon URLs now reference specific commits instead of branches to ensure stability across published versions.


## 0.3.1097 — 2026-12-29

### Breaking

*   Downgrading is not supported if `namespaces.assistants` is configured. Reverting to a previous version removes `kagent` and stored conversations.
*   Component version updates introduce new rights for existing platforms even if the new setting is not used.

### Features

*   Added `namespaces.assistants` setting (empty by default). When configured, `kagent` and assistants run in a dedicated namespace; the platform and tool servers remain in the platform namespace.
*   Setting is available for new installations only. It is refused if `kagent` is already installed or active in the platform's namespace.

### Updates

*   agent gateway: 0.8.46
*   kagent: 0.1.43
*   frontend, frontend-crd, builder-gate: 1.8.249
*   assistants and tool servers updated


## 0.3.1096 — 2026-12-29

## Changes
*   The installer now automatically fills the ClickHouse address for `krateo-observability` when login credentials are present.
*   `krateo-installed-versions` now includes `core-provider`.
*   Added optional values keys for `identity-lifecycle`. None are set by default; enabling them may alter data or permissions.
*   Updated `nightly-review` and `nightly-review-crd` components from 0.2.10 to 0.2.16.

## Upgrade Notes
*   No values changes are required for existing installations.
*   Only platforms with `nightly-review` enabled are affected by the component version update.
*   Rollback to the previous version requires removing any newly set `identity-lifecycle` keys.


## 0.3.1095 — 2026-12-29

## Breaking

*   When upgrading a running platform, apply `authn-crd` before `authn`.
*   Secrets referenced by sign-in configurations and users must reside in the `authn` namespace.

## Changes

*   Updated `authn` and `authn-crd` dependencies from `0.100.0` to `0.114.0`.
*   Added optional values keys: `usernames.refusedPrefixes`, `usernames.refusedParts`, `signInLimit.people`, `signInLimit.services`, `terminationGracePeriodSeconds`.
*   `authn` can now update the status of the three sign-in configuration kinds.
*   Rollback: `authn` alone may be reverted; `authn-crd` may stay. This path is untested.


## 0.3.1094 — 2026-12-29

### Breaking

*   Links under `/_krateo/` are no longer accepted.

### Changes

*   Portal and pages updated to 1.8.326; frontend updated to 1.8.248. No values key or permission changes. The frontend pod restarts once.


## 0.3.1093 — 2026-12-29

### Breaking

- The default API rate limit for HyperDX increased from 100 to 600 requests per minute per key to allow all alerts to be read every minute.
- The HyperDX pod will be replaced during the update.
- To maintain the previous limit of 100 requests per minute, set `componentValues.krateo-observability.clickstack.hyperdx.config.EXTERNAL_API_RATE_LIMIT_MAX` explicitly. Values set by the platform are preserved.


## 0.3.1092 — 2026-12-28

### New Configuration

The audit collector's disk queue is now configurable. Settings are accepted under `componentValues.otel-collector-daemonset.auditCollector.queue`.

Available keys match the pinned chart 0.1.69:
- `disk`: `enabled`, `size`, `storageClassName`, `queueBytes`, `fsync`
- `disk.memory`: `limit`, `goMemLimit`, `limiterCheckInterval`

No default is written; the queue remains disabled until values are set. Existing deployments are unaffected.


## 0.3.1091 — 2026-12-27

### Breaking
*   Single-instance serving certificates now require `http.certificate.allowSingleInstance`.
*   `additionalOptions` entries must specify exactly one of `value` or `secret`.
*   The operator chart refuses a second installation in a cluster.
*   **Manual Step:** After updating, verify Keycloak pods run the pinned server image (`kubectl get pod`, check `status.containerStatuses[].image`).
*   **Rollback:** Revert to 0.3.1090 and remove new `componentValues.keycloak` keys from values first.

### Changes
*   Updated Keycloak and keycloak-operator to 0.19.0.
*   Sign-in is unavailable during the update while Keycloak replaces pods.
*   Added new optional keys under `componentValues.keycloak`: `resources`, `scheduling`, `update`, `podDisruptionBudget`, `truststores`, `http.certificate`, `additionalOptions[].secret`, `db.cloudnativepg.resources`, and `bootstrapAdmin`.


## 0.3.1090 — 2026-12-27

### Breaking
*   Downgrades to earlier chart versions are refused if the live Installer carries a component that the target version neither pins nor names.

### Updates
*   `cmp-usage-collector` is pinned to 0.13.1 (previously 0.12.0); collector pods restart once during upgrade.

### Notes
*   `childReader.requestDefaults.enabled` is declared in `componentValues['cmp-usage-collector']` without a default. Enable this only with a showback release that supports the `request-defaults` tag.
*   Children that lose a served version no longer stop the reading of that child.


## 0.3.1088 — 2026-12-27

## 0.3.1088

### Configuration

*   The installer now declares `componentValues.krateo-audit-worm.alerts.enabled`. Users can set this value to control audit worm alerts.
*   There is no installer default. If unset, the underlying chart's default (enabled) applies.


## 0.3.1087 — 2026-12-27

- Updates `incident-provider` to 0.22.1, applying a ResourceQuota to the records namespace that prevents pod scheduling and exposing new optional pod security configuration keys.


## 0.3.1086 — 2026-12-26

- Updated snowplow and snowplow-crd from 1.12.99 to 1.12.100.


## 0.3.1085 — 2026-12-26

### Breaking
- Updates `krateo-keycloak-realm` to 0.33.2. Requires `keycloak-config-kog` 0.31.0 or later. If `stepUpLadder.realmFlow` is enabled, sign-in flows include eight additional steps and both flow bindings have changed.


## 0.3.1084 — 2026-12-26

## Keycloak Config KOG Controllers

- Updated from 0.32.1 to 0.34.0, adding optional settings `keycloak.caSecretRef` and `auth.externalSecret.caProvider` (requires `oasgen-provider` 1.11.0 or later).


## 0.3.1083 — 2026-12-26

### Configuration
*   Added optional `auditNamespaceSince` to `componentValues` for `audit-page`, `compositions-page`, `dashboard-page`, and `settings-page`. This field accepts a map from namespace to a UTC time and is used by later versions of the page charts.

### Internal
*   Updated `values.schema.json` to validate the new field.
*   Added tests for `audit_namespace_since` declaration.


## 0.3.1082 — 2026-12-26

### Updates
*   Updated `portal-agents` and 19 page charts to version `1.8.322`. New optional settings: `tenancy.word`, `onboarding.recordsNamespace`, and `sandboxValuesNamespace`.


## 0.3.1081 — 2026-12-26

### Changes

- Updated the portal chart to version 1.8.322.
- The marketplace list is now maintained as a platform copy, populated by a Job and refreshed by a CronJob.
- Added the `marketplace.blueprintsServerUrl` setting to configure the marketplace mirror endpoint.


## 0.3.1080 — 2026-12-26

### Breaking

- Installations with the Audit page now record changes made in the portal by default. To disable this, set `componentValues.snowplow.env.OTEL_LOGS_ENABLED: "false"`. Existing configurations are preserved.


## 0.3.1079 — 2026-12-26

### 0.3.1079

#### Additional Realm Host Certificates

Each host listed in `exposure.additionalRealmHosts` now receives a dedicated certificate (`realm-tls-<host>`) rather than being added as a name on the shared certificate.

*   Hosts already named on the shared certificate continue to be served by it until their individual certificate is ready.
*   No changes occur if no additional realm host entries are configured.

This update affects TLS configuration for deployments utilizing additional realm hosts.


## 0.3.1078 — 2026-12-26

- Update frontend, frontend-crd, and builder-gate to version 1.8.246.


## 0.3.1077 — 2026-12-26

### Breaking

*   The Service Desk Zendesk address no longer has a preset value. Enabling the Service Desk now requires setting the address explicitly. Existing installations retain the address on their Installer object.

### Changes

*   Updated `krateo-withheld-report` to name the missing key when the Service Desk address is not configured.
*   Updated `docs/configuration.md` to remove references to the portal passing values to builder-publish.


## 0.3.1076 — 2026-12-26

## 0.3.1076

- Updated `krateo-audit-worm` to version 0.2.8.


## 0.3.1075 — 2026-12-26

- Updated `krateo-observability` dependency to version `0.1.130`.


## 0.3.1074 — 2026-12-26

- Updated `krateo-sse-proxy` to version `0.1.43`.


## 0.3.1073 — 2026-12-26

### OpenStack Capabilities

The namespace for the portal's read role can now be set. The configuration path `componentValues.openstack-capabilities.portalVisibility` is declared with support for `enabled`, `namespace`, and `groups`. These fields are available without defaults.

Component pins and schema validation have been updated to reflect this configuration.


## 0.3.1072 — 2026-12-26

### Upgrade Reliability

Updates no longer stop halfway through the post-upgrade hook process. Registering the definition, waiting for the CRD, and writing the Installer object now run as a single Kubernetes Job to completion without the helm client.

If the upgrade job fails while running, the Installer object will carry the annotation `krateo.io/update-unfinished`.

Documentation regarding upgrade rollback and usage has been updated to reflect these changes.


## 0.3.1071 — 2026-12-26

### Release Workflow
The release workflow now requires tag messages to include specific paragraphs ("For whoever updates" and "Way back"). These sections appear at the top of the release text. The release job fails if these sections are missing from the tag. Existing releases are not changed.


## 0.3.1070 — 2026-12-26

- Updated `krateo-capability-roles` to 0.13.0.


## 0.3.1069 — 2026-12-26

### Breaking

- Updated selfservice line to 0.2.173; the default OpenStack version for customer platforms moves from 0.3.77 to 0.3.82. Set `componentValues.child-platform-profile.childKrateo.openstack.version` to remain on 0.3.77.


## 0.3.1068 — 2026-12-26

- Updated `krateo-postgres-backup-check` to 0.1.3, which now allows `apiServerEgress` port or cilium traffic without requiring CIDRs.


## 0.3.1067 — 2026-12-26

Updates OpenTelemetry collectors to retain data longer during ClickHouse unavailability. ClickHouse table creation is now handled by `krateo-observability` v0.1.122 or later; no configuration changes are required.

*   Bumps `otel-collector-deployment` (0.3.34 → 0.3.38), `otel-collector-daemonset` (0.1.62 → 0.1.69), `otel-collector-gateway` (0.1.6 → 0.1.10), and `otel-collector-tailsampling` (0.1.27 → 0.1.31).


## 0.3.1066 — 2026-12-26

### Fixed

*   Fresh installations no longer stall in a non-`Ready` state when `features.showback` is enabled. Previously, the `demo-pricing` component was installed automatically but failed to render without `priceSet` or `priceList` configuration.
*   The `demo-pricing` component is now installed only when `componentValues.demo-pricing` includes a `priceSet` or `priceList` and `componentValues.showback.compositionShowback.enabled` is true.
*   If installation is withheld due to missing configuration, `krateo-withheld-report` identifies the missing setting.
*   Existing `demo-pricing` installations are not removed by this logic change.

### Documentation

*   Clarified `demo-pricing` configuration requirements in `docs/configuration.md`.


## 0.3.1065 — 2026-12-26

### Breaking

- Access to the ClickHouse tool now requires explicit named groups. If `clickhouse-mcp-server` is installed without configuration, the installer defaults to `adminsGroups` and `krateo:alert-provider` (if installed).
- Custom configurations for `componentValues.agentgateway-policies.mcpServerSubjects.clickhouse-mcp-server.groups` are no longer merged. If you define this entry, you must list all desired groups explicitly.
- Users requiring telemetry access for roles outside the defaults must update their configuration to include those groups.

### Changes

- The installer renders `krateo-withheld-report` instead of failing if no groups can be named for ClickHouse access.


## 0.3.1064 — 2026-12-26

Updates `krateo-observability` to 0.1.128 and `krateo-certificate-probe` to 0.1.3.

*   **Requirement:** The new CompositionDefinition alert requires `core-provider` 2.13.193 or later.
*   **Upgrade Impact:** The HyperDX pod is replaced once. The ClickHouse schema Job runs anew. ClickHouse, Keeper, and MongoDB do not restart.
*   **Configuration:** New keys are added to `componentValues`. All new keys are off by default or have defaults; no existing values are renamed or removed.
*   **Rollback:** When reverting to the previous installer release, remove any new settings first.


## 0.3.1063 — 2026-12-26

- Updated `alert-provider` and `alert-provider-crds` from 0.2.114 to 0.2.115; alerts now join open incidents only if the same program is affected or a common cause is named.


## 0.3.1062 — 2026-12-26

### Keycloak Route Naming

The Keycloak OpenShift Route name now aligns with the hostname Keycloak uses when `exposure.hosts.keycloak` is not explicitly set. This applies to `exposure.type: Gateway` in host mode.

Previously, the Route was named after the Service while Keycloak answered on `componentValues.keycloak.keycloak.hostname`, creating an unreported mismatch.

*   **Precedence:** `exposure.hosts.keycloak` still takes precedence if defined.
*   **Reporting:** If the explicit exposure host differs from the component hostname, `krateo-withheld-report` now flags this as `not-derived/keycloak-route`. The installation render does not fail.

### Dependencies

*   Updated component pins.


## 0.3.1061 — 2026-12-26

- Updated `blueprint-render-service` to 0.9.1 and `openstack-capabilities` to 0.3.84; `blueprint-render-service` will restart once during upgrade.


## 0.3.1060 — 2026-12-26

## Fixed

*   The weekly `restore-check` test no longer times out when the installer manages `cloudnative-pg`. Previously, the network policy restricted the database operator to the `cnpg-system` namespace, but the installer runs `cloudnative-pg` in the `platform` namespace. The `componentValues.restore-check.networkPolicy.keycloak.operator.namespace` value is now automatically populated with the correct namespace when unset and the installer's `cloudnative-pg` is enabled. Explicitly set values take precedence.


## 0.3.1059 — 2026-12-26

### Showback ClickHouse Authentication

Fixed a crash-loop affecting new installations when `features.showback` is enabled without explicit ClickHouse login credentials.

Previously, showback attempted to connect as the default ClickHouse user without a password. Recent changes in `krateo-observability` require authentication and restrict the default user to localhost, causing showback to fail. The installer now automatically configures the login created by `krateo-observability` for showback, provided the address points to the platform's own ClickHouse and no `username`, `existingSecret`, or `existingSecretKey` are set in `componentValues`.

Documentation updated in `docs/configuration.md`.


## 0.3.1058 — 2026-12-26

## 0.3.1058

### Access Request Email Redirects

When access requests are enabled, the installer now automatically configures `identity-lifecycle` access request emails to redirect users to the portal's sign-in page after setting a password. This occurs without extra settings if both `accessRequest.email.clientId` and `.redirectUri` are unset.

This behavior requires:
*   `krateo-keycloak-realm` version 0.10.0 or later.
*   The portal's HTTPS address listed as an origin in `parentClient.redirectUris`.

If these conditions are not met, the installer skips configuration and `krateo-withheld-report` provides the reason.


## 0.3.1057 — 2026-12-26

### Breaking

*   `github-provider-kog` and `github-provider-kog-config` 0.27.0 refuse property names or values that GitHub cannot store immediately. Configurations using invalid properties will now fail validation.

### Features

*   Components with `multiInstance: true` support extra named instances via `componentInstances.<component>[]`. Each instance creates a separate composition and Helm release (`<component>-<name>`) isolated to its own values.
*   `git-provider-token` and `github-provider-kog-config` support named instances.
*   Documentation examples setting features must now list them in `valuesOwnedFeatures`, enforced by a new check.

### Dependencies

*   `github-provider-kog` and `github-provider-kog-config` 0.26.0 -> 0.27.0.


## 0.3.1056 — 2026-12-26

## OpenStack Capabilities and Namespace Management

*   Updated `openstack-capabilities` dependency from 0.3.76 to 0.3.83. The values schema is unchanged; no component value updates are required.
*   When `features.openstack` is enabled, the installer now automatically creates the `openstack-system` namespace. This namespace is labeled with `helm.sh/resource-policy: keep`. Existing namespaces not managed by this release are left unchanged.
*   The `approve-compute-tier` capability and associated ClusterRole have been added. Setting or changing the compute-tier approval annotation now requires this permission.


## 0.3.1055 — 2026-12-25

### Breaking

- Rendering now fails if `features.tenantOnboarding` is enabled while `authn.exactUsernames.enabled` is explicitly set to `false`.

### Changes

- Enabling `features.tenantOnboarding` now automatically enables `authn.exactUsernames.enabled`. The `authn` chart default (`false`) previously prevented the writing of labels required by tenant onboarding rules.
- Upgrades with `tenantOnboarding` enabled will trigger a single `authn` restart to apply the configuration.
- Disabling `tenantOnboarding` restores manual control over `exactUsernames.enabled`.


## 0.3.1054 — 2026-12-25

## Changes

- Updated 18 selfservice line components from 0.2.171 to 0.2.172.
- Added `github-property-definitions` (0.2.172) as an opt-in component controlled by `features.githubPropertyDefinitions` (disabled by default).
- New chart keys are declared in the values schema without defaults.

## Compatibility

Ensure the following versions are in use before upgrading:
- `keycloak-config-kog`: 0.32.0 or later
- `identity-lifecycle`: 0.22.0 or later
- `core-provider`: 2.13.192 or later
- Customer platforms on installer: 0.3.973 or later


## 0.3.1053 — 2026-12-25

### Identity Lifecycle Configuration

- `componentValues.identity-lifecycle` now declares `userLifecycle` keys in the values schema.
- Types and limits are enforced via `chart/values.schema.json`.
- No default values are introduced; existing configurations without explicit `userLifecycle` settings will render unchanged.
- Added test coverage for `userLifecycle` keys.


## 0.3.1052 — 2026-12-25

- Updated `access-review` and `access-review-crds` to 0.2.11; campaign closures now generate an additional audit record per decided grant, and the `access-review` pod will restart once during the update.


## 0.3.1051 — 2026-12-25

* Updated `agentgateway-controller` and `agentgateway-policies` to 0.8.34; access-log field length is now limited.


## 0.3.1050 — 2026-12-25

### Fixed Component Status Reporting

The `keycloak` and `identity-lifecycle` components no longer report `FieldsDeclared=False` for the service type field. The installer now supports setting `serviceType: false` in component pins, preventing it from writing `spec.service` for components whose charts do not define a service type.

All other exposed components are written as before. No restarts or value changes are required when updating to this version.


## 0.3.1049 — 2026-12-25

- Updated `cmp-usage-collector` to 0.12.0. The collector pod restarts once during upgrade. Optional ClickHouse TLS configuration is available via `componentValues.cmp-usage-collector.health.clickhouse.tls` (serverName, caBundle). Usage windows are now written only from complete snapshots, merging rows that differ only in blueprint version. Downgrading to 0.3.1048 requires removing new keys from values first.


## 0.3.1048 — 2026-12-25

### Fixes

*   Cert-manager now automatically disables Gateway API support when Gateway API types are not present in the cluster. Previously, cert-manager would crash on startup in installations using `features.cnpgBackups` or `features.internalTls` without a gateway configured. This failure prevented users from signing in when `features.keycloak` was enabled.
*   A new configuration option `componentValues.cert-manager.cert-manager.config.gatewayAPI.enabled` is available. If set explicitly, this value overrides the automatic detection logic.
*   When enabling gateway features after installation, cert-manager pods may restart several times while waiting for Gateway API types to become available. This process typically takes about 45 seconds.


## 0.3.1047 — 2026-12-25

- Updates `core-provider` and `core-provider-crds` from 2.13.192 to 2.13.194; expect a single restart of the core-provider and every composition controller during upgrade.


## 0.3.1046 — 2026-12-25

Updates keycloak-config-kog to 0.32.1; controllers restart once during update and downgrades below this version are refused.


## 0.3.1045 — 2026-12-25

Updates `keycloak` and `keycloak-operator` charts from `0.16.0` to `0.17.0` (default server image `26.8.3-0.3.0`); the Keycloak pod will restart during upgrade, causing a brief sign-in interruption.


## 0.3.1044 — 2026-12-25

## Component Controller Scaling

The `components[]` array now supports an optional boolean `scaleToZero`. When set, this writes `spec.controller.scaleToZero` to the component's CompositionDefinition. This setting acts as an override on pinned components, similar to `pool`, `resources`, and `workers`.

The field is written whenever explicitly set, including `false`. If unset, the render remains byte-identical to previous versions.

### Validation Constraints

Setting `scaleToZero: true` is refused during rendering if combined with:
*   `pool`
*   A remote `targetRef`

The error message will identify the conflicting component.

### Downgrade Procedure

Reverting to installer 0.3.1043 requires manual intervention if this feature is used. Before downgrading, set `scaleToZero: false` and update the installation at this version to remove the new keys from the values.


## 0.3.1043 — 2026-12-24

### Breaking

- The default CPU request for the authn component has increased from `50m` to `100m`. Values explicitly set in `componentValues` remain unchanged.
- The namespace used for sign-in times is no longer retained. It is removed when `loginTimes.namespace` is emptied or authn is uninstalled, deleting any stored times.

### Changes

- Updated `authn` and `authn-crds` dependencies from `0.97.0` to `0.100.0`.
- The authn pod is replaced once during the upgrade.


## 0.3.1042 — 2026-12-24

### Breaking
- The default value for `config.maxCompareCandidates` is now 10 (previously 50). Existing values set in `componentValues` remain unchanged.
- `config.compareTimeoutSeconds` is declared without a default value (chart uses 60).

### Changes
- Bumps `alert-provider` and `alert-provider-crds` to 0.2.114. The alert-provider pod restarts once and the bootstrap Job runs once.


## 0.3.1041 — 2026-12-24

Updates `identity-lifecycle` and `identity-lifecycle-crds` components from 0.22.0 to 0.26.0 (versions 0.23.0–0.25.0 are skipped).

*   Requires `keycloak-config-kog` version 0.32.0 or later.
*   Introduces optional `eventsReader` configuration (`enabled` and `realms`). Keys are unset by default; existing installations remain unaffected unless explicitly configured.
*   Controller deployment receives a new label and `patch` permissions on the `keycloak-config-kog` membership kind.


## 0.3.1040 — 2026-12-24

Updates `krateo-keycloak-realm` to 0.33.1 and declares eight new schema keys, all unset by default. Using `clients[].stepUp` requires `keycloak-config-kog` 0.19.0+ and `providerSignOut` requires `authn-crds` 0.94.0+.


## 0.3.1039 — 2026-12-24

### Breaking
Users with `features.certificateProbe` enabled must update their values files. The schema refuses previous network policy keys.
- Rename `networkPolicy.apiServerCidrs` to `networkPolicy.apiServerCIDRs`.
- Rename `networkPolicy.apiServerPort` to `networkPolicy.apiServerPorts`. This field is now a required list.
- If configuring `apiServerEgress` address, `apiServerCIDRs` is required.

### Changes
- Updated `krateo-certificate-probe` to 0.1.1.
- Added `networkPolicy.apiServerEgress` configuration (port, address, or cilium).
- Installer validation now enforces `apiServerPorts` when the probe is enabled.


## 0.3.1038 — 2026-12-24

Updates `krateo-observability` to 0.1.122, moving database table creation (`krateo_audit`, trace-id lookup) to the database job and adding new alerts (`sre-collector-queue-filling`, `sre-maintenance-window-open-too-long`) and maintenance policy options; note that database job pods may fail transiently (up to 3 pods in the first 2 minutes) during upgrade before completing successfully.


## 0.3.1037 — 2026-12-24

### Fixes

*   **Alert Provider:** In default installations where agents are not installed, `config.autopilotA2aUrl` is now set to an empty string. Previously, this address was populated even when agents were absent, causing the alert-provider to restart once during installation. Existing incidents remain open for manual resolution.
*   **Schema Budget:** Updated schema size budget enforcement. The budget is now 600,000 bytes for two served versions on core-provider 2.13.192 and above (495,000 bytes for older versions). The validation gate warns when schema sizes approach 90% of limits, including the ConfigMap, the pair limit of 1,400,000 bytes, and the archive limit.


## 0.3.1036 — 2026-12-24

Updates `portal`, `portal-agents`, and page charts to version 1.8.321 (skipping 1.8.320), enabling six previously non-functional navigation buttons and granting dashboard reader groups in `krateo-system` `get` access to the `tenant-credit` ConfigMap.


## 0.3.1035 — 2026-12-24

## 0.3.1035

- Updated `authn` and `authn-crds` from 0.92.0 to 0.97.0; `authn`'s pod restarts once and its Role may now update users' status in its own namespace.


## 0.3.1034 — 2026-12-24

### Breaking
*   The configuration key `accessRequest.smtp.tenantId` has been removed. Set `accessRequest.smtp.token.url` and `accessRequest.smtp.token.scope` instead.

### Components
*   `identity-lifecycle` and `identity-lifecycle-crds` updated from 0.19.0 to 0.22.0. New configuration keys are declared without defaults.
*   `groups-page` 1.8.319 added as a new component, disabled by default behind `features.groupsPage`.


## 0.3.1033 — 2026-12-24

### Breaking
- The default for `realm.events.types` includes ten additional event types.

### Changes
- Updated `krateo-keycloak-realm` from 0.30.0 to 0.32.0, declaring new configuration keys including `identityProviders[].existingAccounts` and `realm.internationalization`.


## 0.3.1032 — 2026-12-24

- Updates `keycloak-config-kog` from 0.28.1 to 0.32.0.


## 0.3.1030 — 2026-12-24

### Breaking
*   `keycloak-config-kog` is upgraded to 0.28.1; downgrading the installer below this version is not supported for this component as it will remain at 0.28.1 and report as not ready due to appended status fields.


## 0.3.1029 — 2026-12-24

## 0.3.1029

*   Updates snowplow and snowplow-crd to 1.12.99; triggers a one-time restart with slower initial visits and adds optional `componentValues.snowplow.env.OTEL_EXPORTER_OTLP_LOGS_ENDPOINT` configuration (unset by default).


## 0.3.1028 — 2026-12-24

## Changes
*   Updated `core-provider` and `core-provider-crds` to 2.13.190 and added the `FieldsDeclared` condition to `hack/ready-reasons.yaml`.


## 0.3.1027 — 2026-12-24

## 0.3.1027

*   Updates `frontend`, `frontend-crds`, and `builder-gate` to `1.8.241`; fixes an issue where create forms did not start again after a write was accepted.


## 0.3.1026 — 2026-12-24

Updates `otel-collector-export` from 0.1.2 to 0.1.8 and declares new keys in the Installer schema to prevent values from being dropped silently. Affected keys include `scope.include`, `fields`, `separateUnverifiedFilter`, `externalSecrets`, `global`, and network policy peers. When `features.otelExport` is enabled, the export collector pod restarts once and signals indicating no destination lists are accepted and discarded.


## 0.3.1025 — 2026-12-24

## New Features

- Added `keycloak-upstream-realm` 0.3.0 as an opt-in component controlled by `features.keycloakUpstreamRealm` (default `false`). This realm supports demonstrations and tests by providing groups, users, and OIDC/SAML broker clients per downstream realm. Client secrets are generated by External Secrets. Routing is controlled by `exposure.keycloakPlatformRealmOnly` or `exposure.additionalRealmHosts`.

## Fixes

- Fixed CI validation to ignore failures from GitHub's native "Dependabot Updates" job when verifying pinned versions. Previously, these non-build jobs incorrectly blocked version pins.


## 0.3.1024 — 2026-12-24

Updates `alert-provider` and `alert-provider-crds` to 0.2.113.

- Adds `config.notEvaluatingAfter` and `config.notEvaluatingMinAlerts` keys to the schema (no defaults set).
- All Alerts now include the `Evaluating` condition.
- Introduces the `hyperdx-not-evaluating` platform incident. This opens when more than half of observed Alerts (minimum three) fail evaluation for 15 minutes and closes automatically after two successful passes.
- During upgrade, the CRD chart deploys first; only the `alert-provider` pod restarts.


## 0.3.1023 — 2026-12-24

### Fixes

*   Fixed an issue where customer orders could not reach the Ready state on fresh platform installations. The installer now automatically sets the `parent-sso-step-up-flow-alias` in the `selfservice-platform` ConfigMap when the realm component is installed and its step-up ladder is enabled. Explicitly configured values take precedence.
*   Added a new CI check (`check-realm-stepup-alias`) to validate consistency between the realm chart and installer helper configurations.


## 0.3.1022 — 2026-12-24

### Changes

- `features.cnpgBackups` now automatically installs the `cert-manager` operator and CRDs. Previously, `cert-manager` was only available when enabling `features.ingress` or `features.internalTls`, even if only backup functionality was required.
- The component includes the operator and CRDs only; `cert-manager-issuers` and `trust-manager` are not included.
- The `barman-cloud` plugin now renders an Issuer and two Certificates.
- If `cert-manager.io` is already managed externally, the installer skips installation to avoid conflicts. This fallback is reported in `krateo-withheld-report`.
- `features.ingress` and `features.internalTls` behavior remains unchanged.


## 0.3.1021 — 2026-12-24

### Breaking
- Ensure no access review campaigns are open before upgrading.

- Updated `access-review` and `access-review-crds` to 0.2.10. The access-review pod restarts once, and the controller writes an additional audit record per decided grant when a campaign closes.


## 0.3.1020 — 2026-12-24

## 0.3.1020

### Fixes

*   Fixed an issue where deploying multiple blueprints to the same namespace caused groups to lose read access. Previously, conflicting Role and RoleBinding names meant the second blueprint overwrote the first.
*   Resolved Helm deployment failures occurring when multiple blueprints targeted the same namespace. Duplicate Namespace resources are now rendered only once per distinct name.
*   Reader roles and bindings are now named per component (e.g., `<component>-blueprint-readers`) to prevent collisions when blueprints share a namespace.
*   The `krateo.io/blueprint` label is now applied to a Namespace only when exactly one blueprint uses it.


## 0.3.1019 — 2026-12-24

## 0.3.1019

- Updated `alert-provider` and `alert-provider-crds` to 0.2.112; Alert status objects now include five optional fields and the provider service will restart.


## 0.3.1018 — 2026-12-24

## 0.3.1018

Updates `krateo-observability` to 0.1.120, declaring two optional ClickHouse profile settings (`http_wait_end_of_query`, `http_response_buffer_size`) and updating queries or annotations on nine alerts.


## 0.3.1017 — 2026-12-24

- Updates `krateo-audit-worm` to 0.2.3, enabling dual-speed audit verification (hourly recent seals, daily full chain via `verify-full` CronJob), five new alerts including `chain-shorter` (Critical), and ten optional configuration keys in the schema. If any of the new keys were manually set in values prior to this release, remove them from values and list them in `componentValuesUnset` to ensure compatibility with older versions during rollback.


## 0.3.1016 — 2026-12-24

### Breaking

*   **Downgrade requirements:** Reverting to portal 1.8.316 requires removing new value keys and listing them in `componentValuesUnset`. Older versions refuse these keys.
*   **Composition shares:** Downgrading hides composition shares by name in the portal. Remove shares labeled `krateo.io/shared-composition=true` before reverting.
*   **Permissions:** Administrators gain read access to `composition.krateo.io` only in this version if `krateo-capability-roles` policy was installed before the portal. Reverting removes this access.

### Changes

*   Updates portal components from 1.8.316 to 1.8.319.
*   Adds new typed value keys for blueprints, marketplace, incidents, compositions, dashboard, and portal pages. Unset keys use chart defaults.
*   Marketplace namespace creation is off by default. Set `componentValues.portal.adminCreateNamespaces: true` to enable for administrators.
*   Adds `edit-brand` Role/RoleBinding for settings-page and fixed read role for administrators.
*   Raises component floors: `krateo-capability-roles` >= 0.11.0, `snowplow` >= 1.12.92, `frontend` >= 1.8.239.
*   `creatorStamp.enabled` must remain false (default) in all charts.


## 0.3.1015 — 2026-12-24

### Fixes

*   Fresh installations enabling `features.breakGlass` no longer fail. Previously, required values existed only in the schema and were not propagated to the Installer object unless explicitly defined in `values.yaml`.
*   `values.yaml` now includes defaults for break-glass features and the ClickHouse address used by showback.
*   The schema no longer enforces that `agentiko` knowledge files are off; the chart's default now applies.

### Maintenance

*   Added CI checks to validate that schema defaults match the pinned chart and successfully reach the Custom Resource.


## 0.3.1014 — 2026-12-24

### New Features

- Added `krateo-postgres-backup-check` v0.1.0 as an opt-in component (`features.postgresBackupCheck`). It reads each CloudNativePG database hourly and logs the age of the newest good backup without modifying the cluster. Enabling this feature requires `networkPolicy.apiServerCidrs` to be set.
- Updated `krateo-observability` to v0.1.119.


## 0.3.1013 — 2026-12-24

## 0.3.1013

Updates `alert-provider` and `alert-provider-crds` to 0.2.111. Alerts targeting metrics that do not exist yet now wait up to five minutes instead of failing immediately and support a new `spec.opensIncident` field (unset defaults to off). `krateo-postgres-backup-check` is added to allowed component removals to permit rollback across future releases.


## 0.3.1012 — 2026-12-24

### Breaking

- The installer now refuses configurations where `features.coreAgents` is enabled but `features.agentGateway` is disabled. This validation applies to the Installer schema and Helm render logic. Existing Installer objects with this combination are not refused during unrelated updates.

### Changes

- Example profiles and runbooks updated to ensure `agentGateway` is set alongside agents.
- Added validation scripts and workflow checks for agent gateway requirements.
- Updated schema and tests to enforce agent gateway dependency.


## 0.3.1011 — 2026-12-24

### Breaking

- **Changed Defaults:** Pinned `kagent` to 0.1.34. The tool server now offers only reading tools by default, and Secret values are masked in tool results (keys shown only). Enabling agents triggers a one-time restart of the tool server, agent gateway proxy, and all agents.


## 0.3.1010 — 2026-12-24

## Breaking

- The `error_full` log field is no longer stored.
- Nine additional audit actions now retain their exact address by default.
- Node agents, audit collectors, tenant shippers, and child collectors will restart once per node during upgrade.

## Changes

- Updated `otel-collector-daemonset` from 0.1.60 to 0.1.62. Collector configuration size is reduced (node agent ~915KB to ~387KB) while maintaining output equivalence.
- Added optional key `conditions` to entries of the collector's `transform.log_statements`.
- New audit table TTL set to 732 days; existing table TTL remains unchanged.

## CI and Schema

- Added `check-compile-installer-crd` workflow to compile installer schema into its CRD and fail on generation errors.
- Adjusted schema size budget check from 480,000 to 495,000 bytes, accounting for status schema separation.


## 0.3.1009 — 2026-12-24

## Changes

- Updated `agentgateway-policies` and `agentgateway-controller` from version `0.8.30` to `0.8.33` and declared associated optional values in `values.schema.json`.
- Added `openbao` to `allowed-component-removals.yaml`.


## 0.3.1008 — 2026-12-24

### Security
*   Update `snowplow` and `snowplow-crd` from 1.12.97 to 1.12.98 to address a security fix.


## 0.3.1007 — 2026-12-24

### Changes

*   Updated `frontend`, `frontend-crds`, and `builder-gate` components to version 1.8.239.
*   Added `agentikoNotice` configuration option to display optional text (English and Italian, 1-240 characters) above the assistant's chat input.
*   Fixed an issue where the chat interface did not show the trial credit's state. The default configuration now sets the trial credit namespace to `krateo-dashboard`.


## 0.3.1006 — 2026-12-24

### Changes

*   Updated `authn` and `authn-crds` components from `0.89.0` to `0.92.0`.
*   Added `pam.createRole` boolean value (default: `true`). Setting this to `false` prevents creation of a Role and RoleBinding in `pam.credentialsNamespace`, removing the requirement for that namespace to exist at install time.
*   The authn pod restarts once during upgrade.


## 0.3.1005 — 2026-12-24

### Breaking

*   Do not combine this upgrade with a collector rollout.
*   ClickHouse and HyperDX will restart once each on existing installations.

### Changes

*   Updated `krateo-observability` from `0.1.114` to `0.1.118` and declared associated configuration keys.


## 0.3.1004 — 2026-12-24

## Changes
- Updated `demo-pricing` component pin from 0.2.0 to 0.2.1.


## 0.3.1003 — 2026-12-24

### Updates
- Bumps `krateo-keycloak-realm` from 0.25.0 to 0.30.0 and declares the keys it adds: `secondFactor`, `realm.editUsernameAllowed`, `realm.accountTheme`, `realm.bruteForce.preset`, `parentClient.baseUrl`, and `users[].generatedPassword`. Keys are closed with the chart's bounds; no defaults are set or removed. Updating requires no action.

### Fixes
- The component values coverage check now treats schema nodes with `properties` but no `additionalProperties` as closed. Previously, the check validated undeclared keys under these nodes as successful, though the compiled CRD dropped them. The check now closes these nodes before validation and reports an error with instructions if undeclared keys are found.


## 0.3.1002 — 2026-12-24

- Update selfservice line components from 0.2.170 to 0.2.171.


## 0.3.1001 — 2026-12-24

- Updated Portal to 1.8.316 and Frontend, Frontend-CRD, Builder-Gate to 1.8.237.
- Declared new values keys: `settingsName` on `blueprint-onboarding-page` and `brandConfigMapName` on `frontend`.


## 0.3.1000 — 2026-12-24

### Breaking

- The values schema no longer accepts 15 keys that were unread by pinned charts.
- The container claims key for 11 resources blocks has been removed; this configuration could not work previously.

### Changes

- The shipped `values.schema.json` is approximately 11,000 bytes smaller.
- All other validation behavior remains unchanged.


## 0.3.999 — 2026-12-24

### Breaking

*   `governance.remediation.targets[]` configuration now uses `group`, `kind`, and `resource` fields instead of `apiVersion`.

### Updates

*   `krateo-tag-governance` component updated from 0.7.18 to 0.11.0.
*   New schema keys for `krateo-tag-governance` are declared; all are optional and disabled by default.


## 0.3.998 — 2026-12-24

## Changes

*   Updated `krateo-capability-roles` from 0.7.18 to 0.11.0 and declared the new `customRoles.portalAdminsRead.release` key in the values schema.


## 0.3.997 — 2026-12-23

## Breaking
- `alert-provider` 0.2.107 and later requires `incident-provider` 0.22.0.

## Changes
- Updated `alert-provider` and `alert-provider-crd` from 0.2.105 to 0.2.109; added optional `config.recoveredAfter` value without a default.


## 0.3.996 — 2026-12-23

## Breaking
- **kagent bundled database:** The installer schema declares `componentValues.kagent.kagentapp.database.postgres.bundled.storageClassName`. This optional key has no default. Set it before the first installation: the class of an existing volume cannot be changed.

## Changes
- Updated `clickhouse-operator` from 0.1.2 to 0.1.6.
- Configured `clickhouse-operator` manager arguments to disable version update checks (`--disable-version-update-checks`), preventing external requests to clickhouse.com.


## 0.3.995 — 2026-12-23

- Bumped `cmp-usage-collector` from 0.11.4 to 0.11.5.


## 0.3.994 — 2026-12-23

### Changes

*   Updated `access-review` and `access-review-crds` component pins from 0.2.8 to 0.2.9. The CRDs are identical.
*   Declared `otel.auditLogs`, `otel.tracing`, and `otel.endpoint` in the chart values. These fields are declared without defaults; the chart's own defaults apply when they are not set.
*   Consolidated 65 short CI workflows into six shared jobs in `checks.yaml`. Pull requests now start approximately 37 checks instead of 94. Failed steps mark the job as failed but other steps still run.
*   Added `KindFromOneChart` condition to `hack/ready-reasons.yaml`, reported by core-provider 2.13.187.


## 0.3.993 — 2026-12-23

- Updated `krateo-secret-stores` component from 0.9.0 to 0.11.0 and declared new optional keys: `stores[].providerAccess`, `secretReaders[]`, and `externalSecrets[]`.


## 0.3.992 — 2026-12-23

### New Features

*   Introduced `krateo-certificate-probe` v0.1.0 as an opt-in component via `features.certificateProbe`. The component is disabled by default.
*   When enabled, the probe verifies the certificate served by each public HTTPS address behind the Gateways every 6 hours.

### Configuration

*   Enabling `features.certificateProbe` requires `componentValues.krateo-certificate-probe.networkPolicy.apiServerCidrs`. Rendering fails if this value is empty.

### Maintenance

*   Removed `krateo-certificate-probe` from `allowed-component-removals.yaml`.


## 0.3.991 — 2026-12-23

Updates `core-provider` and `core-provider-crds` to version `2.13.187` ([release notes](https://github.com/krateo-platformops/core-provider/releases/tag/2.13.187)).

Configures rollback compatibility for future releases. Four component names have been added to the allowed removals list, ensuring that downgrading from subsequent releases back to `0.3.991` will not be blocked by the appended-entry guard. Documentation and tests regarding upgrade and rollback procedures have been updated.


## 0.3.990 — 2026-12-23

### Breaking
*   **otel-collector-gateway**: Default `networkPolicy.peers` for vcluster peers now require the label `vcluster.loft.sh/namespace=krateo-system`. Child platform collectors must run in the child's namespace.
*   **otel-collector-daemonset**: Visitor public addresses are stored as networks. Ordinary audit records lose the client address unless specific resources are named in installer values.

### Updates
*   Bumped collector charts (daemonset 0.1.60, gateway 0.1.6, tailsampling 0.1.27, deployment 0.3.34), declared new `componentValues`, and added CI checks for ConfigMap size limits.


## 0.3.989 — 2026-12-23

- Updates `krateo-audit-worm` to 0.2.1, exposing new component values (`checkpoint`, `status`, `timeZone`, `verify.silentAfterSeconds`) without requiring restarts.


## 0.3.988 — 2026-12-23

### Breaking
*   LDAP sign-ins no longer produce a picture address at an outside service.
*   `componentValues` schema is now closed for `people.namespace` and `people.includeGroups`; previously undocumented values may be rejected.

### Changes
*   Updated `authn` and `authn-crds` components from 0.83.0 to 0.89.0.
*   The `authn` pod will restart once during upgrade due to an image move.
*   Added CRD for Person objects.
*   Added optional fields `spec.sessionEnd` (ServiceAccount) and `spec.secondFactor.stepUp` (OIDCConfig).


## 0.3.987 — 2026-12-23

## Keycloak and keycloak-operator 0.16.0

- Updates Keycloak and keycloak-operator from 0.14.0 to 0.16.0 (skipping 0.15.0). Sign-in is unavailable during pod restart. Adds optional `componentValues.keycloak.db.cloudnativepg.walStorage` configuration; once set, it cannot be removed.


## 0.3.986 — 2026-12-23

### Breaking

- Requires portal 1.8.314 or later.
- If `otel.enabled` is true, `otel.auditLogs` is now enabled by default. Ensure your OTLP endpoint accepts logs.
- Namespaces are no longer created or labelled if a chart only looks them up.

### Changes

- Updated `core-provider` and `core-provider-crds` to 2.13.186.
- Secret error messages no longer include details.
- Controller Deployments now include `app.kubernetes.io` labels.
- Fixed a startup issue when the RBAC granter is enabled.
- CRDs include optional `status.chart.contentDigest` and `status.chart.sourceDigest` fields.

### Upgrade

- Composition controllers and pools will restart once.


## 0.3.985 — 2026-12-23

### Breaking

- **LLM Provider:** `llm.provider: auto` no longer defaults to Gemini. Set `componentValues.agentgateway-policies.llm.provider: gemini` or `llm.enabled: false`.
- **Voice:** `exposure.voice` requires `componentValues.agentgateway-policies.tts.host`.
- **Cloud Backends:** Google or AWS backends require explicit credentials or `ambient: true`.
- **PII Filtering:** `guardrails.regex.pii.builtins` defaults to `[Email]`. Restore `[CreditCard, Ssn, Email, CaSin]` for previous behavior.
- **Defaults:** Several region, host, and secret reference keys are now empty by default.

### Changes

- Updated `agentgateway-policies` and `agentgateway-controller` to 0.8.30.
- Updated `authn` and `authn-crds` to 0.83.0.
- Refused sign-ins now write audit records.
- Delegated tokens include the reserved group `krateo:principal:delegated`.
- Installer refuses renders missing model providers, voice hosts, or required cloud credentials.
- `authn` pod restarts once during upgrade; existing sign-ins remain valid.

### CRD Updates

- `OIDCConfig` supports `spec.onlyAllowedGroups` and `spec.secondFactor`.
- `ServiceAccount` supports `usernameReserve`.


## 0.3.984 — 2026-12-23

### Breaking

- `snowplow-crd` now validates `RESTAction` stages: `access` and `verb` cannot both be set in `spec.api[]`. Resources violating this will be refused on write. Review existing resources before upgrading.
- `componentValues.incidents-page.serviceDeskNamespace` is removed from the schema. This key was unused by published charts.

### Security

- Snowplow components updated to 1.12.97 to address a security vulnerability.


## 0.3.982 — 2026-12-23

### Breaking

- The `global.storageClassName` key has been removed. The chart now fails to render if this key is present because the subchart no longer reads it. Remove this key from your Installer CR.

### Changes

- Added schema declarations for `clickstack.clickhouse.keeper.spec.dataVolumeClaimSpec` and `clickstack.mongodb.spec.statefulSet.spec.volumeClaimTemplates`. These keys allow setting the storage class and size for Keeper and MongoDB volumes. Storage class changes via these keys apply only to new installations.
- The `componentValues.krateo-observability` schema is now closed; unknown keys are pruned from the Installer CR.
- Schema validation now enforces allowed access modes and volume claim template names.


## 0.3.981 — 2026-12-22

- Updated `values.schema.json` to declare keys required by the upcoming `restore-check` component. `componentValues.restore-check` now includes definitions for `sets.audit.sealChain`, `sets.billing.sealChain`, `scratchStore`, and `networkPolicy`. This prepares the schema ahead of the chart implementation without altering defaults or existing values.


## 0.3.980 — 2026-12-22

### Breaking
*   New keys `closedReason.writers` and `checks.networkPolicy.apiServerEgress` (value `cilium`) are declared without defaults. Set `closedReason.writers` in the same update that brings the controller. The controller restarts once.

### Changes
*   Updated `incident-provider` and `incident-provider-crd` from 0.21.0 to 0.22.0.
*   Removed stale entry from `schema-removals.yaml`.


## 0.3.979 — 2026-12-22

- Updated `frontend`, `frontend-crd`, and `builder-gate` charts to version 1.8.235.
- Corrected the description for `componentValues.krateo-sse-proxy.rbacScoping` in the values schema to accurately reflect that it is enabled by default.


## 0.3.978 — 2026-12-22

### Breaking

- Child control plane resource requests changed to 750m CPU and 3Gi memory (previously 2 CPU and 256Mi).
- `git-provider-token` permissions are now empty by default and must be named where no tenant store is used.

### Changes

- Selfservice line components updated from 0.2.169 to 0.2.170.
- Declared new keys without defaults: `childKrateo.auditRecords`, `gatedActions`, `tenancy`, `deletePolicy`.
- `trial-reaper` includes an admission policy that only denies.


## 0.3.977 — 2026-12-22

### Breaking
- `keycloak.networkPolicy` is now published in the schema without a default. No network policy resources are rendered unless this value is explicitly set.

### Changes
- Updated `keycloak` and `keycloak-operator` pins from 0.12.0 to 0.14.0.
- Sign-in and second-factor authentication pages have been updated.
- Keycloak restarts once during rollout.


## 0.3.976 — 2026-12-22

Updates the `krateo-keycloak-realm` chart to version 0.25.0: realm sign-in flow records levels (off by default), enabling `realmFlow: true` requires `keycloak-config-kog` 0.28.0+ on the cluster (otherwise renders as 0.24.0), and existing config keys remain unchanged.


## 0.3.975 — 2026-12-22

### Features

- Updates `keycloak-config-kog` to 0.28.0, introducing the `KeycloakRealmFlowBinding` kind and new optional fields for client flows, identity providers, and realms.


## 0.3.974 — 2026-12-22

## Schema Validation and Structure Updates

The schema structure for the `global` node across 72 components has been simplified. These nodes now use a single map of strings instead of eleven closed keys. Every key remains settable with the same type, and existing values do not require changes.

Validation logic for misspelt keys under `global` and `gracefullyPaused` values other than `true` or `false` has moved. Errors are now refused by the component's chart during rendering rather than by the installer.

Redundant schema titles and `minLength` constraints where patterns already refuse empty strings have been removed. The shipped schema size is reduced from 475,850 to approximately 442,800 bytes.


## 0.3.973 — 2026-12-22

*   Pin `core-provider` and `core-provider-crds` to `2.13.184`.
*   Declare the `core-provider.otel` root block as published, closed, and without defaults.
*   Update the retraction check script to read a publisher's chart list from `published-charts.yaml`.


## 0.3.972 — 2026-12-22

### Breaking

- `trial-reaper` now requires `trial.defaultPlan` and `trial.durationHours` configuration keys; no defaults are provided.

### Changes

- Pins selfservice components to version 0.2.169.
- `break-glass` creates a read-only ClusterRole for the view scope.
- Tenant `snowplow` and `authn` components now send telemetry to the tenant's own collector.


## 0.3.971 — 2026-12-22

## Breaking

- **Default controller pooling changed:** 27 pinned components now run in shared `crds` and `platform` CDC pools instead of dedicated controllers. This alters the default memory profile and scheduling behavior.

## Changes

- Reduced default controller memory requests by approximately 2.4 GiB.
- Added `spec.controller.pool` override for pinned components. Values files can now move pinned components into shared pools to accommodate smaller clusters without pausing the installer.


## 0.3.970 — 2026-12-22

## 0.3.970

- Updates `access-review` and `access-review-crd` to 0.2.8, adding review report pages, result downloads with checksums, blocking status reasons, and a 256-character limit on review comments.


## 0.3.969 — 2026-12-22

### Breaking
*   Charts now preset `alerts-page` and `incidents-page` for group tenants. The installer maintains `readerGroups [admins]` for both pages by default; platforms with tenants set `readerGroups` for both pages and `portal.readerGroups`.

### Changes
*   Updates portal dependency to 1.8.313.
*   Declares `alerts-page.creatorGroups` as published.
*   Adds `krateo-page-monitor` to retraction sources.


## 0.3.968 — 2026-12-22

- Bumps `zendesk-kog` to 0.5.1.


## 0.3.967 — 2026-12-22

Pins `krateo-keycloak-realm` to version `0.24.0`, declares `groupsClient` as published, adds three optional `stepUpLadder` keys for realm sign-in flow levels, includes `krateo-store-backup` in retraction sources, and keeps management of the built-in password reset flow (`resetCredentials`) off by default.


## 0.3.966 — 2026-12-22

### Breaking
- The installer no longer sets `componentValues.alert-provider.observer.apiGroups`. Existing Installer objects carrying this key will lose it upon upgrade.
- The alert-provider service reads no Secret by default.

### Changes
- Pins `alert-provider` and `alert-provider-crd` to `0.2.105`.
- `config.compareModelSecretName` may name exactly one Secret.
- The HyperDX token job uses a dedicated ServiceAccount restricted to patching that Secret.


## 0.3.965 — 2026-12-22

### Breaking
- The authn edge listener remains inactive until `edge.clientAddress.enabled` is set.
- Group names reserved by the installation (`authn.groups.reserved`) are refused from identity sources.
- `componentValues.authn.groups` and `componentValues.authn.edge` are published without defaults.
- The authn service restarts once during this upgrade.

### Dependencies
- Pins `authn` and `authn-crd` to 0.81.0.


## 0.3.964 — 2026-12-22

### Breaking

*   The portal now defaults to `frame-ancestors 'none'` and `X-Frame-Options DENY`. Installations embedding the portal inside another page must set `componentValues.frontend.frameAncestors` before upgrading.

### Changes

*   Fixes an issue where a page would reload its data indefinitely.
*   Pins frontend, frontend-crd, and builder-gate to 1.8.233.
*   Declares `componentValues.frontend.frameAncestors` and `config.SERVICE_ACTIONS` in the values schema without defaults.


## 0.3.963 — 2026-12-22

### Fixes

- The `access-requests-page` component now only installs when access requests are explicitly enabled via the feature flag or `componentValues.identity-lifecycle.accessRequest.enabled`. Previously, the page could install while disabled, targeting a missing namespace and preventing the Installer from reaching a Ready state.
- When access requests are enabled, missing Keycloak configuration values (URL, realm, and issuer) are now automatically derived from the rendered Keycloak hostname. Explicitly set values take precedence.


## 0.3.962 — 2026-12-22

## 0.3.962

### Schema Updates
*   Declared values keys for `agentgateway-policies` version 0.8.28 under `componentValues.agentgateway-policies`. No defaults are set; functionality changes only when values are explicitly set and the matching chart is pinned.
*   Updated validation to allow `pamHop.networkPolicy.apiserverPorts` to be empty. Existing configurations remain valid.


## 0.3.961 — 2026-12-22

*   Added optional `resetCredentials.disableOtpReset` and `resetCredentials.forceLogin` fields to the `krateo-keycloak-realm` values schema. These accept `true`, `false`, or `null` and have no defaults. Only configure these when using a compatible chart version.


## 0.3.960 — 2026-12-22

### Breaking
*   ClickHouse restarts during this upgrade. Do not restart collectors simultaneously to prevent loss of unsent data held in memory.

*   Updates `krateo-observability` to 0.1.114 and `krateo-audit-worm` to 0.1.16; declares optional `defaultAlerts.gates.gatewayRejectsMetric`.


## 0.3.959 — 2026-12-22

### Breaking
*   Requires Kubernetes 1.30.
*   Stored incidents with old-style scripts are marked `ScriptsRefused` instead of running.

*   Pins `incident-provider` and `incident-provider-crd` to 0.21.0.
*   Declares nine new optional values under `componentValues.incident-provider`.
*   Incident checks outside the release namespace now run under a namespace-limited identity.


## 0.3.958 — 2026-12-22

## Breaking

- The alert provider's read access is now restricted to an explicit list of API groups instead of all groups. The default `componentValues.alert-provider.observer.apiGroups` covers 30 API groups but excludes two groups whose objects can carry credentials. Installations requiring access to these excluded groups must configure their own list, which replaces the default completely.

## Changes

- Pins `alert-provider` and `alert-provider-crd` to 0.2.104.
- Updates `check-do-not-pin` to fail if alert-provider is pinned at 0.2.105 or later while the API group list remains set in this repository.


## 0.3.957 — 2026-12-22

### Breaking

*   **vCluster Image:** New tenants run on the open-source vCluster image (`loft-sh vcluster-oss`). Existing tenants restart control plane once. Vendor-specific keys cause render failures.
*   **Tenant Network:** Where tenant edges are used, new LoadBalancer Services and `externalIPs` are refused. Existing Services remain functional.
*   **Tenant Immutability:** `childKrateo.openstackSso.enabled` and `.project` cannot be changed after tenant creation.

### Changes

*   Updated 18 selfservice components from `0.2.166` to `0.2.168`; added schema keys for `tenant-admission` and `restore-check`. `restore-check` remains disabled until `features.restoreCheck` is true.


## 0.3.956 — 2026-12-22

### Schema and Validation

*   Typos inside the nine `guardrails.regex` classes are now refused when the component is rendered instead of when the value is saved. Errors include the exact path.
*   The nine `guardrails.regex` classes are now open objects in the installer schema.
*   The shipped schema size is reduced by 10,521 bytes.
*   The `check-open-verified-against-chart` verification now confirms against the published chart on every run that such nodes are closed there.


## 0.3.955 — 2026-12-22

Updates core-provider to 2.13.183 and OpenTelemetry collectors to latest versions, fixing a registry connection leak where dead connections persisted for 15 minutes instead of 45 seconds and preventing credentials in web addresses from reaching the log store; existing log rows remain until the 7-day retention period expires. All controllers and collectors will restart once with no configuration changes required.


## 0.3.954 — 2026-12-22

### Breaking

- `childKrateo.ssoFederation.keystoneImage` default is now empty string (previously `ghcr.io/krateo-blueprints/keystone-oidc:2025.1-ubuntu_jammy`).
- `vcluster.telemetry.enabled` defaults to `false`.
- For `agents-tenants` and `openstack-sso-tenants`, an explicit empty string now means no tenant.

### Changes

- Updates 17 selfservice components from 0.2.165 to 0.2.166, including `restore-check` (0.2.164 to 0.2.166).
- Adds schema keys for `backup-copy` egress, `restore-check` sets, and `selfservicePlatform` tenant lists.
- Existing installs will see each tenant's control plane restart once; automatic upgrades are not enabled.
- `restore-check` remains opt-in via `features.restoreCheck`.


## 0.3.953 — 2026-12-22

### Breaking

- The `identity-lifecycle` schema key `accessRequest.hubspot` has been renamed to `accessRequest.crm.hubspot`. Configurations actively using the old path will now be rejected with an error message specifying the new keys.

### Changes

- The legacy `accessRequest.hubspot` node remains in the schema as an open tombstone to prevent silent pruning of legacy configurations.
- Reduced shipped schema size by approximately 1 KB.
- Added tests covering the tombstone behavior and key renaming enforcement.


## 0.3.952 — 2026-12-22

### Breaking

When `features.coreAgents` is disabled, the installer no longer configures gateway routes or authentication identities for agents. This affects the following components:

- `agentgateway-policies`: `kagent.enabled` and `uiTokenHop.enabled` are set to false, preventing agent routes and dashboard token hops from rendering.
- `alert-provider`: `config.authnUrl` is empty, so its authn identity is not created or is retired on upgrade.

Installs with `coreAgents` off that register an agent separately will lose that agent's gateway route. To preserve the route, set `componentValues.agentgateway-policies.kagent.enabled: true`. Explicit values override the default behavior in both directions. No namespaces or components are removed.


## 0.3.951 — 2026-12-22

- Updated `agentgateway-controller` and `agentgateway-policies` to 0.8.27 to enforce stricter identity checks on agent routes.


## 0.3.950 — 2026-12-22

## Breaking

- Existing installations will have ClickHouse passwords for users `otelcollector` and `app` replaced with generated values during upgrade. ClickHouse restarts once.
- The ClickHouse `default` user is now closed to network connections.
- You must restart the three collectors manually after the upgrade completes.
- Do not set `otelCredentials.password` or the specific user passwords in configuration.

## Changes

- Pins `krateo-observability` to 0.1.112.
- Adds optional configuration key `clickstack.hyperdx.dashboards.sidecarImage`.


## 0.3.949 — 2026-12-22

## Updates
- Bumps `core-provider` and `core-provider-crds` to 2.13.182 and portal components to 1.8.312.

## Changes
- `core-provider` no longer requires a field previously supplied by the chart's `values.yaml`.
- Portal registry fetcher supports allowing the API server by port via `marketplace.registries.apiServerEgress` and `apiServerPorts`. Default is unchanged. Requires Kubernetes 1.36 or later.


## 0.3.948 — 2026-12-22

### Breaking

*   **identity-lifecycle**: `accessRequest.hubspot.*` configuration keys are replaced by `accessRequest.crm.*`. Renders using the old block are refused.
*   **krateo-keycloak-realm**: `realm.smtp.token.scope` is now required when `authType` is `token`; no default is provided.
*   **demo-pricing**: `componentValues.demo-pricing.priceSet` is required when showback is enabled.

Updates component pins: identity-lifecycle 0.19.0, realm 0.22.0, demo-pricing 0.2.0, usage collector 0.11.4, and otel collectors. otel-collector images now source from `ghcr.io`.


## 0.3.947 — 2026-12-22

### Breaking
- `childKrateo.serviceDesk.platform.baseUrl` now defaults to `""` (previously a Zendesk URL).
- `blueprint-contract`: `podIdentity.enabled` and `resourceRequests.enabled` now default to `true`.
- `backup-copy`: `networkPolicy.apiServerEgress` now defaults to `address`.
- Tenant load balancers no longer receive visitors when a tenant gateway is in use.

### Updates
- Selfservice charts pinned to 0.2.165 (17 components) with updated images and schema keys for `child-platform-profile`, `backup-copy`, and `blueprint-contract`.


## 0.3.946 — 2026-12-22

- Updates `access-review` and `access-review-crds` to 0.2.6, fixing installation failures where Kubernetes rejected Role names containing slashes (e.g., `/admins`); installs using full-path group names should configure the new optional `access-review.portal.tenantGroups` key (default: `tenants`).


## 0.3.945 — 2026-12-22

# Breaking

- Gateway API bundle upgraded from v1.3.0 to v1.7.1. The admission policy now refuses older bundles; downgrades to earlier pins are not supported.

## Changes

- `agentgateway-controller` and `agentgateway-policies` pinned to 0.8.26.
- Added optional configuration keys under `agentgateway-policies.pamHop`: `parentRef`, `refusedSubresources`, `shutdownGrace`, `audit`, `metrics`, and `networkPolicy.dnsPeers`. `pamHop` remains disabled by default.


## 0.3.944 — 2026-12-22

### New Schema Keys

Three optional keys have been added without defaults:

- `blueprint-sandbox.networkPolicy.apiServerEgress`
- `portal.marketplace` (mirrored from the chart; includes `registries.apiServerEgress` and `apiServerPorts`)
- `blueprints-page.announcements.apiRef`

### Schema Cleanup

617 titles that duplicated their property names have been removed from the schema, reducing the shipped file size by approximately 14 KB. Forms that label fields using titles will now display the key name instead.

### Workflows

- The release-notes workflow now uses shared workflow version 3.11.0.


## 0.3.943 — 2026-12-22

### Breaking

`krateo-secret-stores` upgraded from 0.7.11 to 0.9.0. The chart now requires a new store shape and **rejects the old one at render time** — the two shapes cannot coexist.

**Migration required.** Each entry under `componentValues.krateo-secret-stores.stores` must now have three fields:

- `name` — store name
- `provider` — an object containing exactly one External Secrets provider, passed through unchanged
- `conditions`

The previous shape (`provider: gcpsm` as a scalar plus a sibling `gcpsm:` block) is refused with a migration message. There is no default provider.

The JSON schema (`chart/values.schema.json`) has been updated to match and will reject the old shape during `helm install`/`helm upgrade`. Schema tests cover the new shape and the passthrough behaviour.


## 0.3.942 — 2026-12-21

## 0.3.942

### Component pin updates

Fifteen dependency pins updated for a fresh install. No value or schema key that an install must set has been added, removed, or changed.

- **alert-provider + crd** → 0.2.103
- **keycloak + keycloak-operator** → 0.12.0 (`gkeEnvironment: true` is now rejected by name)
- **frontend, frontend-crd, builder-gate** → 1.8.231 (one optional Form field added)
- **agentiko-mcp-server** → 0.3.4 (accepts full-path group names)
- **authn + crd** → 0.79.0
- **oasgen-provider + crd, controller-render-service** → 1.18.0 (failed calls no longer write their URL into the audit record)
- **snowplow + crd** → 1.12.96


## 0.3.941 — 2026-12-21

## 0.3.941

### Docs

- Removed internal cluster names from `docs/` and `README.md`; all performance measurements are now described generically as "the measured GKE cluster". A new CI check (`check-no-internal-cluster-names-in-docs`) fails the build if any numbered internal cluster name is re-introduced.
- Removed `docs/runbooks/demo-parity-plan.md` (internal document, no longer relevant publicly).
- Marked `docs/design/audit5-admission-webhook.md` as `publish: false` — the design is still under review.


## 0.3.940 — 2026-12-21

## 0.3.940

### Schema additions

New optional keys in `values.schema.json` — no defaults, no breaking changes:

- **`demo-pricing.priceSet`** — selects which price set the chart uses; required by the demo-pricing chart from its 0.2.0 release. Without this key, that chart version will reject the values.
- **`identity-lifecycle.accessRequest.crm`** — new location for the Hubspot access-request config (previously `identity-lifecycle.accessRequest.hubspot`, read from 0.19.0 of that chart).
- **`krateo-keycloak-realm.realm.smtp.credentialsSecret.externalSecret`** — allows the realm chart to provision the SMTP mail Secret from an external secret store (supported in the chart's next release).
- **`backup-copy jobs[].source.externalSecret.accessKeyIdRemoteProperty`**, **`secretAccessKeyRemoteProperty`**, and **`git-provider-token.privateKeyStore.remoteProperty`** — specify which field to read when an external store returns a JSON blob.

### Tests

Five new Helm unit tests covering the above additions, plus a test pinning that an empty `otel-collector-daemonset` tolerations list is passed through correctly to the component.


## 0.3.939 — 2026-12-21

### Dependency pins

- **krateo-capability-roles** 0.7.15 → 0.7.18 and **krateo-tag-governance** 0.7.16 → 0.7.18 (same release for both).

Both charts now accept full-path group names as page readers and add a new key: `portal.tenantGroups`. This is a deny list of groups that may never read the administration page (chart default: `["tenants"]`). The key is declared in the installer schema; no value is set by the installer itself, so the chart default applies unless you override it.


## 0.3.938 — 2026-12-21

### Breaking

**`vertexAI.enabled` now defaults to `false`.**

Enabling Vertex AI now requires an explicit credential choice:

- **`vertexAI.secretName`** — a Kubernetes Secret containing a JSON credential file, or
- **`vertexAI.ambient: true`** — opt in to using the pod's workload identity.

Installs that previously relied on node identity (i.e. `enabled: true` with no `secretName`) must add `vertexAI.ambient: true` before upgrading. Without one of these two settings, the chart render is refused.

### Changes

- Added a credential guard in `feature-dependencies.yaml` that blocks rendering when Vertex AI is enabled but no credential source is provided.
- Added helm tests covering the new default-off behaviour and credential guard (`vertexai_default_off_test.yaml`, `vertexai_credential_guard_test.yaml`).
- Updated `values.yaml`, `values-agent-only.yaml`, and example values files to reflect the new defaults.
- Schema (`values.schema.json`) updated to describe `vertexAI.ambient` and `vertexAI.secretName`.
- Documentation in `docs/configuration.md` and `docs/usage.md` updated to explain the new credential options.


## 0.3.937 — 2026-12-21

## 0.3.937

### Bug fixes

**Fresh installs now carry all composition-relevant top-level keys onto the Installer CR.**
Previously, values passed via `helm install -f values.yaml` for `adminsGroups`, `authn`, `externalDns`, `groupsFullPath`, `groupsFullPathTransition`, `localModel`, and `selfservicePlatform` were accepted by Helm but silently dropped — they never appeared on the resulting CR (#1187). This is now fixed: all seven keys are written through on a fresh install. Where none are set, the CR receives only the chart's own defaults.

A new CI check (`check-self-cr-carries-keys.yaml`) fails the build whenever a top-level schema key is added without being either carried or explicitly excluded with a documented reason, preventing this class of regression going forward.

**Note:** the upgrade path is handled separately (#1945) and is not part of this release.


## 0.3.936 — 2026-12-21

### Schema: new optional `selfservicePlatform` keys

Three optional keys are added to the `selfservicePlatform` section of `values.schema.json`. None has a default value and none is required unless OpenStack sign-in federation is enabled in the selfservice chart.

- `os-interface` — accepted values: `public`, `internal`, `admin`.
- `underlay-mtu` — MTU of the nodes' network interface; a string-encoded integer in the range 1280–9216.
- `admin-groups` — comma-separated list of groups the child portal treats as administrators; empty string is rejected.

No pin changes, no runtime behaviour changes.


## 0.3.935 — 2026-12-21

## 0.3.935

### git-provider-token 0.2.144 → 0.2.163

- `tenantStore.enabled` now gates the tenant store objects (chart default: `true`, preserving existing behaviour). Three new keys are declared in `componentValues.git-provider-token` without defaults: `tenantStore.enabled`, and two new permission enums — `repository_custom_properties` and `organization_custom_properties`.

### break-glass 0.2.161 → 0.2.163

- Authorization denials now return HTTP 403 instead of 422; every admission validation carries an explicit reason. No values changes required.


## 0.3.826 — 2026-12-15

## 0.3.826

### Component pins

- **selfservice-status 0.2.132 → 0.2.142** — chart gains `childAccess.enabled`, which adds a `childAccess` stage to the selfservice-status RESTAction. `componentValues.selfservice-status.childAccess` is now declared in the schema; no installer default is set to avoid the CR overriding the chart's own `values.yaml`.

- **trial-reaper 0.2.116 → 0.2.142** — chart gains `creditSync.enabled` and `creditSync.rbac.aggregateToKyverno` (4 new keys, nothing removed). `componentValues.trial-reaper.creditSync` is now declared in the schema; no installer default is set for the same reason.


## 0.3.825 — 2026-12-15

### 0.3.825

#### Component pin bumps

- **showback 0.12.0 → 0.12.2** — chart 0.12.2 adds `compositionShowback.alert.unattributed.severity` and `compositionShowback.alert.stale.severity` (Alert `spec.severity`). Both keys are declared in the schema as a four-value enum with no default; a schema default would be materialised into every Installer CR by crdgen and would permanently override the chart's own Low/Medium defaults. The schema declares these as a closed node, so the pin alone would have been blocked by the coverage gate without the matching schema change.

- **cmp-usage-collector 0.8.0 → 0.8.1** — the 0.8.1 chart drops the root-level `required` list, which made installer-emitted CRs unsatisfiable (the installer emits only keys named in `componentValues`; a chart value becomes a CRD default only where the schema declares one). The image default tag in `values.schema.json` is updated to 0.8.1 to match; running the old default would have silently deployed the previous image.

- **frontend / frontend-crd / builder-gate 1.8.212 → 1.8.213** — adds a new-chat keyboard shortcut.


## 0.3.824 — 2026-12-15

## 0.3.824

### Chart

**New pin key: `edgeInternalOnly`** (`chart/templates/_helpers.tpl`, `chart/values.schema.json`)

A new boolean pin key `edgeInternalOnly` is now read by `inst.isExposed`, the chart's single definition of "browser-exposed through the Gateway". When set to `true` on a component, the HTTPRoute, the Gateway listener, and the certificate SAN are all withheld together — preventing the drift that caused #1542 (a route with no matching listener). The key is declared in `values.schema.json` (components[] grows from 49 to 50 declared keys); `components[]` is a closed schema, so an undeclared key would be pruned silently through the CR path.

No pinned component sets `edgeInternalOnly` yet. This release ships the mechanism only so that future internal-only components can declare their intent in data rather than earning a hardcoded name exception in the chart.

### Schema

**keycloak-config-kog: declare `restDefinitions.userrealmrolemapping`**

`restDefinitions` is `additionalProperties: false`. The upcoming `keycloak-config-kog` 0.21.1 adds `restDefinitions.userrealmrolemapping` and defaults it `enabled: true`. The key is now declared in `values.schema.json` ahead of the pin so the componentvalues coverage check passes and so that `enabled: false` can be set through the Installer CR without being pruned silently. No default is added; no pin is changed.

### Dependency pins

- **alert-provider / alert-provider-crd 0.2.92 → 0.2.94**: adds `spec.severity` and `status.severity` (enum: Critical, High, Medium, Low) to the Alert CRD. No chart values changed; no componentValues schema update required. The enum aligns with `incidents.status.severity` from incident-provider-crd 0.19.0.

- **krateo-observability 0.1.104 → 0.1.107**: adds `defaultAlerts.sessionRelay.{enabled,serviceName}`. Both keys were already declared in the installer schema. `sessionRelay.enabled` is absent from the chart's `values.yaml`, so the heartbeat-silence alert ships disabled. No new defaults added.


## 0.3.823 — 2026-12-15

## 0.3.823

### Schema changes

- **`cdcPool` is now a real map.** `childKrateo.coreProvider.cdcPool` was previously a closed object accepting only `pages`; any other pool name (e.g. `observability`, `agentiko`) was silently pruned by the apiserver. It is now `additionalProperties`-keyed by pool name, with `pages` required on each entry. CRs that already set only `pages` are byte-identical after the change. (#1744)

- **Alert severity enum declared in both `alerts[]` and `extraAlerts[]`.** `componentValues.krateo-observability.defaultAlerts.alerts[].severity` and `.extraAlerts[].severity` now carry `enum: [Critical, High, Medium, Low]`. Values are case-sensitive; `critical` is refused. (#1744)

- **`identity-lifecycle` gains `conflictRetry` and `foregroundDeletionWarnAfter`.** Four new keys under `componentValues['identity-lifecycle']`: `accessRequest.conflictRetry.{backoffBase, backoffMax, maxAttempts}` and `controller.foregroundDeletionWarnAfter`. All are optional; nothing needs setting on existing clusters. (#1743)

- **`gatedActions.validationActions` declared** (node-level and per-entry) for `child-platform-profile`. `entryValidationActions`, which does not exist in the upstream chart, is removed. (#1741)

- **`identity-lifecycle` `accessRequest` gains `repeatNotice` and resend keys.** Nine new keys declared so closed objects do not prune them silently. Duration fields carry the `^([0-9]+(\.[0-9]+)?(h|m|s))+$` pattern. (#1739)

- **Per-component `workers` key added.** `spec.controller.workers` (integer ≥ 1) is now a valid pin key on each component. No rendered output changes until a component sets it. (#1738)

### Pins

- **`child-platform-profile-crd`, `child-platform-profile`, `blueprint-rollout` → 0.2.140.** Key changes in this chart version: step-up gating defaults to on (13 Deny / 2 Audit); `cdcPool` becomes a map in the CRD; the child installer moves 0.3.806 → 0.3.822. The `access-requests-page` component requires `identityLifecycle`; children without that feature will have its `CompositionDefinition` pruned and instances uninstalled — this is deliberate, as tenant platforms do not expose access requests and no data or PVC was involved. (#1745)

- **`incident-provider` and `incident-provider-crd` → 0.19.0.** The Incident CRD gains `status.severity` (optional enum Critical|High|Medium|Low). This is tag 1 of the severity chain; `alert-provider` 0.2.94 waits behind a gate that must confirm the new CRD field is served before that pin lands. (#1742)

- **`showback` 0.9.0 → 0.12.0 and `krateo-llm-usage-writer` 0.1.6 → 0.3.1.** Schema already covered both; version-only change. `clickhouse.password` is intentionally left undeclared — use `clickhouse.existingSecret` instead. (#1736)

- **`identity-lifecycle` and `identity-lifecycle-crd` → 0.10.0.** Crosses 0.9.0 (adds `accessRequest.repeatNotice`) and 0.10.0 (decider Role reads more widgets, `DELETE` added to decided-by policy). `repeatNotice` ships disabled on demo to avoid sending mail with an empty `signInUrl`. (#1740)

### Tooling / gates

- **`check-cdc-resources-contract.py`** now allows `spec.chart.digest` and `spec.chart.archiveDigest`, which core-provider has supported since #846/#867. The RULE 1b falsifier now plants `zzzNeverAField` instead of a real field, making the control unrottable. (#1737)


## 0.3.822 — 2026-12-14

## 0.3.822

### Pins

- **child-platform-profile** line pinned to **0.2.138** (crd + profile + blueprint-rollout).
  Fixes a live `ChartRenderable=False / UnservedKind (HTTP 422)`: 0.2.134 shipped a CRD and a CR of that kind in one template pass. The CRD is now its own sibling chart (`child-platform-profile-crd`) so it lands before the CR. Several intermediate pins (0.2.135–0.2.137) were needed to satisfy the `values.yaml` and `values.schema.json` gates; this commit lands at the stable 0.2.138.
- **otel-collector-deployment** moved 0.3.28 → **0.3.31**, carrying a vcluster synced-Job readiness fix (behaviour change, no new keys).
- **frontend / frontend-crd / builder-gate** pinned to **1.8.212**, **agentiko** to **0.8.18** (screen-sharing switch).

### Schema declarations (declare-early, no pins moved)

- `childKrateo.voiceUi` declared in the installer schema ahead of the child-platform-profile 0.2.138 pin. The node is closed (`additionalProperties: false`); without this declaration the apiserver silently prunes the key on apply. Fields: `enabled`, `chartVersion`, `provider`, `routePath`, `maxSessionSeconds`, `voice`.
- `componentValues.showback` extended with keys added in showback 0.12.0: `compositionShowback`, `auth.adminGroups`, `auth.jwt`, `portal.composition` (credit, enabled, nav, platformBlueprints). `portal.composition.aiCredit` removed (dropped by the chart in 0.12.0).
- `componentValues.portal.docs` declared with optional string keys `installSettingsUrl`, `platformReviewUrl`, `builderGuideUrl`.
- `krateo-observability.defaultAlerts`: `sessionRelay.enabled`, `sessionRelay.serviceName`, and `gate` added to alert/extraAlert item shapes.
- `krateo-llm-usage-writer`: `observed.enabled`, `tenants.namespaceSelector`, `tenants.userLabel` (chart 0.2.0) and `costSources` (chart 0.3.0).
- `otel-collector-daemonset.opentelemetry-collector.config.extraOtlpLogSources` (chart 0.1.51).
- `selfservicePlatform`: `llm-budget-daily-usd-standard` and `llm-budget-daily-usd-trial` declared as named string properties.

### Retraction coverage

- `cmp-usage-collector` and `zendesk-provider-kog` added as retraction publishers; moves 3 pinned charts (cmp-usage-collector 0.8.0, zendesk-kog and zendesk-organisations 0.3.5) from unchecked to checked. Publishers 24 → 26.
- `krateo-agentiko` repos added: `authn-agent`, `core-provider-agent`, `config-refs-mcp-server` (preparation; no released chart carries an annotation yet).
- `team-environment` blueprint added (preparation; no release yet).
- `gcp-virtual-machine-stack` added to the GCP blueprint publisher chart list.


## 0.3.443 — 2026-10-21

## 0.3.443

### Breaking

**`dataNamespace` removed from marketplace-page, incidents-page, and alerts-page blocks.**
All three page charts drop `dataNamespace` at 1.8.80, and their schemas now have `additionalProperties: false`. Any `values.yaml` or Installer CR that still sets `componentValues.marketplace-page.dataNamespace` (or the incidents/alerts equivalents) **will fail validation** after this upgrade rather than silently degrading. Remove the key before rolling.

### Portal page split complete (55 → 65 components)

The portal page-split is finished. The shell now owns 59 objects and 9 widget CRs; all 36 page roots live in 14 dedicated page charts. Ten new page components are added:

- `dashboard-page`, `compositions-page`, `blueprints-page`, `resources-page`, `search-page`, `builders-page`, `clusters-page`, `reviews-page`, `settings-page`, `observability-page`

Each runs its own controller (50 m CPU / 128 Mi memory). Measured cluster impact on krateo-057: CPU requested 58.4 % → 60.0 %, memory 29.2 % → 30.3 %, pod count 205 → 215.

During a portal upgrade a ~2-minute window of incomplete sidebar is expected while new page pods reach Ready; it grows with the slowest page, not with the page count.

### Default reader-group grants ship with the charts

`readerGroups` defaults are now owned by the chart schemas, not by `componentValues`. Setting them in the Installer CR would fight a CRD-materialised default. The new split narrows the `devs` group compared to the pre-split state: `devs` retains access to dashboard, compositions, blueprints, resources, and search, but loses settings, builders, clusters, reviews, observability, and agents.

### New or corrected `componentValues` blocks

Three blocks that were previously unreachable are now declared:

- **`portal.readerGroups`** — required to grant a group access to the shell/chrome.
- **`portal-agents`** — had no block at all; gains `namespace` (default `krateo-agents`) and `readerGroups`. Its 121 objects migrate out of the shell namespace in a prune-and-recreate; this is the only live namespace migration in this release.
- **`observability-page.observability.snowplowSli`** — the SLI sub-page moved off the portal chart. The existing `componentValues.portal.observability.snowplowSli` key is left in place but is now inert at 1.8.80.

### Files changed

`chart/files/component-pins.yaml`, `chart/values.schema.json`, `chart/values.yaml`


## 0.3.442 — 2026-10-21

## 0.3.442

### New components: marketplace-page, incidents-page, alerts-page

Three page components are pinned for the first time, splitting `/marketplace`, `/incidents`, and `/alerts` out of the portal chart into dedicated charts in their own namespaces:

| Component | Kind | Namespace |
|---|---|---|
| `marketplace-page` | `MarketplacePage` | `krateo-marketplace` |
| `incidents-page` | `IncidentsPage` | `krateo-incidents` |
| `alerts-page` | `AlertsPage` | `krateo-alerts` |

All three are at version 1.8.78, tier `platform`, feature `portal`.

### portal bumped 1.8.77 → 1.8.78

**This bump alone is a regression** — 1.8.78 prunes 131 objects that 1.8.77 rendered, dropping from 658 to 527. The three new page charts supply 136 objects across their namespaces to fill the gap. The four changes (portal bump + three new pins) must land together; partial application leaves the pages missing for all users including admins.

### Required manual step

After upgrade, verify the page objects and RBAC with:

```sh
for ns in krateo-marketplace krateo-incidents krateo-alerts; do
  kubectl get flexes -n $ns -o name | wc -l
  kubectl auth can-i list flexes -n $ns --as=cyberjoker --as-group=devs   # expect: no
  kubectl auth can-i list flexes -n $ns --as=admin --as-group=admins      # expect: yes
done
```

The `devs` group has no binding in these namespaces by design (see #261).

### Notes

- The three new components depend on `portal` (not each other) so they reconcile after the portal is ready. Ordered teardown walks the pin list in reverse, so consumers drain before providers.
- `sre-list-namespaces-get-list-crds-in-cluster` is removed in 1.8.78; `sre-incident-responder` replaces it. The `sre` RBAC control for that row flips yes → no by design.
- `componentValues` for all three pages are set explicitly in `values.yaml`; do not rely on chart defaults for `dataNamespace` or `readerGroups` as wrong values render pages empty without errors.
- Component count: 52 → 55.


## 0.3.441 — 2026-10-21

### frontend + frontend-crd 1.8.8 → 1.8.9

Bumps `frontend` and `frontend-crd` together. The CRD bump is a **roll-order dependency**, not optional: `frontend-crds` 1.8.9 adds the `ellipsis` and `footerNavigateTo` fields to the Listy CRD, which an upcoming portal tag requires. The CRD must be applied before that portal tag rolls; installing it now ensures a portal carrying those widgets does not arrive before the schema that accepts them.

Both fields are additive and optional; existing Listy CRs are unaffected. The `frontend` chart itself is a pure image bump — templates and `values.schema.json` are unchanged.


## 0.3.440 — 2026-10-21

## 0.3.440

### Security

- **snowplow + snowplow-crd pinned to 1.12.51** (was 1.12.50). This is a security fix: an access-filtered step with no stage filter was serving the raw service-account response instead of the refiltered result. 1.12.51 ensures access-filtered steps never leak unfiltered data. The chart delta is image-only (Chart.yaml version bump, no schema changes).

### Changes

- **`OTEL_LOGS_ENABLED` is now settable on the Installer CR** (`componentValues.snowplow.env`). Previously the env schema was `additionalProperties: false` and did not declare this key, so any attempt to set it was rejected with a validation error. It is now declared as a `string` with enum `["true", "false"]` and no default, so the snowplow chart's own default of `"false"` remains in effect unless explicitly overridden. Setting it to `"true"` enables the server-authored audit trail (identity: `enduser.id`, `user.name`, `user.roles`) written to the dedicated `krateo_audit` pipeline added in otel-collector-daemonset 0.1.11 (shipped in 0.3.439).

### Files changed

- `chart/files/component-pins.yaml` — snowplow/snowplow-crd pin bumped to 1.12.51
- `chart/values.schema.json` — `OTEL_LOGS_ENABLED` added to snowplow env schema


## 0.3.439 — 2026-10-20

### alert-provider now installs on portal-only clusters

`alert-provider` and `incident-controller-crd` were gated on `specialistAgents`, so on a portal-only cluster `alert-provider` never installed and Alert CRs sat with a null status — despite `alert-provider-crd` already being present. Both components are re-gated to `portal`.

`incident-agent` and `model-configs` are also removed from `alert-provider`'s dependency list. They serve the RCA/incident path only; syncing and delivering alerts needs neither. On a cluster that has the agent tier both remain installed; on a portal-only cluster the incident path degrades to "no verdict", which is the upstream maintainer's stated intended behaviour.

**Ordering side effect:** `alert-provider` no longer waits for `model-configs` to be Ready. On clusters that have the agent tier it may start before `model-configs`; a comparison that fires before `model-configs` exists returns "no verdict" and recovers once it does.

### otel-collector-daemonset pinned to 0.1.11

Adds a dedicated `logs/audit` pipeline (`otlp` receiver → `clickhouse/audit` exporter) and creates a `krateo_audit` ClickHouse table with a 365-day TTL. The audit and pod-log streams are kept in separate pipelines so they never need to be un-mixed downstream.

The `krateo_audit` table is created empty and stays empty until the snowplow `OTEL_LOGS_ENABLED` flag lands in a future snowplow-chart release.

**Note:** `CREATE TABLE IF NOT EXISTS` means the 365-day TTL can only be set at table creation. Once the table exists, changing retention requires `ALTER TABLE krateo_audit MODIFY TTL`. This window is open on all current clusters.

**Operational note:** this is a DaemonSet config change — every node's collector pod will restart. The pod-log pipeline content is unaffected, but there will be a brief per-node gap during the roll.

JWT redaction (`replace_pattern` for `eyJ…` tokens) is retained on the audit pipeline.

### Named ClickHouse exporter instances allowed in componentValues

`componentValues.<collector>.opentelemetry-collector.config.exporters` previously only accepted the bare `clickhouse` key (`additionalProperties: false`). A named instance such as `clickhouse/audit` was rejected at Helm time, blocking per-signal retention.

A `patternProperties` entry (`^clickhouse/[a-z0-9][a-z0-9_-]*$`) is added to both collector blocks, referencing each block's own `clickhouse` subschema. `additionalProperties` remains false; the only declared property is still `clickhouse`.

`examples/telemetry-retention/README.md` is updated to reflect that the schema obstacle is removed.


## 0.3.438 — 2026-10-20

## 0.3.438

### Breaking

**Portal devs group loses two ClusterRoles and two ClusterRoleBindings on upgrade.**
Helm will prune these four objects during the upgrade to portal + portal-agents 1.8.77:

- `devs-list-any-namespace-in-cluster` (ClusterRole + ClusterRoleBinding)
- `devs-get-list-any-customresourcedefinition-in-cluster` (ClusterRole + ClusterRoleBinding)

The portal pages that relied on these grants (Dashboard, Blueprints, project picker) were rewritten to use narrower, scoped queries instead. The sre group's equivalent cluster-wide namespace and CRD read grants are unchanged.

**Verify three surfaces load correctly as a devs-group user after upgrade:** Dashboard, Blueprints, and the header project picker. These pages now use `continueOnError`, so a misconfiguration will render as an empty panel rather than an error.

### Changes

- pins: portal + portal-agents 1.8.76 → 1.8.77 — narrows the devs group's RBAC; removes 4 cluster-scoped RBAC objects, total portal RBAC object count drops from 33 to 29 (cluster-scoped from 8 to 4)


## 0.3.437 — 2026-10-20

### 0.3.437

Pins `frontend` and `frontend-crd` from 1.8.6 to 1.8.8 (skipping 1.8.7, which is included in the range).

The 1.8.8 image stops the Portal Builder from emitting a dead `tiers.common` field into every page set it publishes. The field appeared in install forms but nothing read it; this is the generator-side fix for portal#261 (the chart side shipped in portal 1.8.75/76). No chart templates or schema keys changed — only `appVersion` and the container image move.

Already-published page sets are unaffected and will not regenerate on this roll.


## 0.3.436 — 2026-10-20

## 0.3.436

### Bug fix: preview-sandbox drafts appearing in the Portal sidebar

Portal 1.8.75 introduced RBAC-discovered nav, which lists every namespace where the caller can list Flexes. For admin users, this included `previewSandbox.namespace` (`krateo-preview`), causing draft compositions from the Portal Builder's scratch space to appear as real sidebar entries. The fix (portal 1.8.76) excludes `previewSandbox.namespace` from the namespace fan-out before discovery runs.

Blast radius was admin-only. Regular users and `system:authenticated` were unaffected.

**Correction to 0.3.435 release notes:** the "byte-identical to 1.8.74 — 43 items, 37 refs" claim in the 0.3.435 pin was wrong. It was computed against a hand-built namespace list that omitted `krateo-preview`'s 12 Flexes. History is not rewritten; this note is the correction.

### New: ClickHouse retention TTL now settable from the Installer CR

`componentValues.<collector>.opentelemetry-collector.config.exporters.clickhouse.ttl` was missing from both collector blocks' schemas (`additionalProperties: false`), so Helm rejected any attempt to set retention at CR level. The `ttl` key is now present in both `otel-collector-deployment` and `otel-collector-daemonset` blocks, accepting Go duration strings (`^[0-9]+(ns|us|ms|s|m|h)$`). There is no schema default; retention remains an explicit opt-in.

**Important caveat:** `create_schema` issues `CREATE TABLE IF NOT EXISTS`. On any cluster that has already ingested data the `CREATE` is skipped, the live table TTL does not change, and `helm get values` will show the new value while the table ignores it. Changing retention on an existing install requires `ALTER TABLE ... MODIFY TTL` — no chart does this automatically.

`90d` is rejected at Helm time (Go durations have no `d` unit); use `2160h` for 90 days.

A new `examples/telemetry-retention/` directory is included with a working values example, a `SHOW CREATE TABLE` verification Job, the `ALTER TABLE` path for existing installs, and a note on the `ttl: 0s` footgun (which silently reverts to unbounded retention).

Per-signal TTL (`clickhouse/traces`, etc.) is not yet CR-settable; that requires a `patternProperties` change deferred to the audit-retention work tracked in #393 and #407.


## 0.3.435 — 2026-10-20

## 0.3.435

### Changes

- Pins portal and portal-agents from 1.8.74 to 1.8.75.

  Key changes in 1.8.75:
  - **Sidebar nav now discovers namespaces from the caller's RBAC** rather than reading them from chart values. The `tiers` model is removed from both portal and portal-agents charts.
  - **New RBAC grant**: a namespaced Role + RoleBinding (`authenticated-get-catalog-index`) gives any authenticated portal user `get` access to the `blueprints-catalog-index` ConfigMap by resource name. This makes the marketplace catalog index readable without broader list/watch permissions.
  - `values.schema.json` drops the `tiers` key (the only removal); no new required keys are added. Existing Portal CRs that still carry `tiers` will render without error because the schema root permits additional properties.


## 0.3.434 — 2026-10-19

### Dependencies

- **core-provider + core-provider-crds 2.13.25 → 2.13.26** — fixes a stale RBAC binding window with no upper bound. When an umbrella dependency gate withdraws a CR (as the installer's own dependency gate does), the derived RBAC resource (`<release>-krateo-rbac`) could remain stale indefinitely because the repair path only ran from a composition's own Observe cycle. 2.13.26 re-subjects the derived RBAC in the same operation that retires the per-version controller ServiceAccount, closing the unbounded window. The chart files themselves are unchanged; all behavioural fixes are in the images.


## 0.3.433 — 2026-10-19

### 0.3.433

Pins portal and portal-agents from 1.8.73 to 1.8.74.

The functional change is in `flowchart.composition-detail-architecture.yaml`: the `widgetDataTemplate` jq gains a `names` key carrying every composition instance's full real name, and a `version` key (`apiVersion // ""`). Previously, the display name was the only form stored — with the composition prefix elided and a range compressed to `first … last` — so hover tooltips on the FlowChart card could only repeat the truncated label. Instance names are now disclosed on hover and keyboard focus.

**Prerequisite already satisfied by 0.3.432:** frontend-crd 1.8.6 must be live before this pin takes effect. The FlowChart CRD in earlier versions lacks an `x-kubernetes-preserve-unknown-fields` covering `widgetData.data.items`; against a 1.8.4 CRD the apiserver silently prunes `names` with no error or event, leaving tooltips truncated with no diagnostic signal.

portal-agents 1.8.74 is a pure version move (no file content change).


## 0.3.432 — 2026-10-19

### Pins: portal + portal-agents 1.8.73, frontend + frontend-crd 1.8.6

#### Action required: deploy frontend-crd 1.8.6 before portal 1.8.74

`frontend-crd 1.8.6` adds two new CRD fields (`FlowChart.widgetData.data.items.names` and `Steps.reviewCurrent`). If the CRD is not updated first, the `names` key will be silently pruned with no error or event, because no `x-kubernetes-preserve-unknown-fields` covers that path.

#### Portal 1.8.73

Fixes a silent namespace-drop on keep-warm calls. The expression `[.compdef.status.resource]` evaluated to `[null]` when compdef had not been dispatched; snowplow failed closed on the null element, dropped every namespace, and the empty-list fallback restored the pre-userAccessFilter behaviour. Changed to `[.compdef.status.resource // empty]`. This also prevents forms staying permanently COLD when any compdef is unready (snowplow 1.12.50 makes an unresolved `resourcesFrom` a never-cached stage error).

#### Frontend 1.8.6

Two Topology fixes: graph cards were clipped, and node names shortened server-side showed the short form again in the tooltip. Also carries the 1.8.5 changes (list rows open with their fields, review shows YAML, wizard follows the review) which were skipped in the previous pin.

#### Bootstrap split-brain healed

0.3.431 updated the CompositionDefinition and the live Installer CR but not the bootstrap `installer` Helm release, which remained at 0.3.430 and still held observability 0.1.22 and alert-provider 0.2.49. A preserved-values upgrade from that state would have downgraded both components. This tag is cut from a main that already carries 0.1.23/0.2.50, so rolling forward resolves the mismatch without any downgrade.


## 0.3.427 — 2026-10-15

## 0.3.427

### Dependency pins

- **snowplow + snowplow-crd 1.12.47 → 1.12.48** — concurrent list readers now share a single cache rebuild instead of each triggering their own; heap usage during an arrival burst dropped from 1,089 MiB to 56 MiB in a 5,000-identity × 200-request test. Additional fixes in this upstream release: upstream 404 responses are now surfaced as 404 instead of a JSON-decode 500; an upstream `Status.reason` field can no longer influence internal error classification; and an expected per-identity pre-dial deny is demoted from ERROR (logged ~4,566 times/hour) to a single WARN.


## 0.3.426 — 2026-10-14

## 0.3.426

### Security

- **snowplow + snowplow-crds 1.12.46 → 1.12.47** — fixes a key-rotation race (snowplow#703): a rotated-away key could remain authorizing during the window between key publication and permission-snapshot update. Shipped ahead of schedule because of the security impact.

### Also in this snowplow bump

- Stuck-rebuild visibility gauges (#692)
- OTLP spans now sent to `/v1/traces` (#596)
- Several minor fixes and flake resolutions (#684, #687, #688, #683, #681/#682, #677, #674)

### Notes

- Pure image bump; Chart templates and `values.schema.json` are byte-identical to 1.12.46 — no Composition CRD schema change.
- Expect ~11–15 min cold-start period serving 503 before Ready; do not restart during this window.


## 0.3.425 — 2026-10-14

## 0.3.425

### Bug fixes

**Portal-only installs now render `krateo-observability` correctly.** When `specialistAgents` was off and `portal` was on, the `Alert` CRD (`observability.krateo.io/v1alpha1`) was never installed because it was gated on `specialistAgents` while its consumer (`krateo-observability`) is gated on `portal`. This caused `chart-inspector` to fail dry-render with `no matches for kind "Alert"`, leaving that component permanently `Ready=False/Creating`.

Two changes in `chart/files/component-pins.yaml`:
- `alert-provider-crd`: feature gate changed from `specialistAgents` → `portal`, co-gating the CRD with its consumer.
- `krateo-observability`: `alert-provider-crd` added as an explicit dependency for ordering.

Clusters with both `portal` and `specialistAgents` enabled are unaffected. With `portal` on and `specialistAgents` off, the CRD and default Alerts will now install but `alert-provider` will not, so those Alert resources will carry no status — this is intentional.


## 0.3.424 — 2026-10-14

### 0.3.424

pins: portal + portal-agents 1.8.71 → 1.8.72

Fixes a bug where global search returned 0 blueprints and blueprint-builder-deliverables lost all `$inCatalog` matches. The root cause was a duplicate `filter:` key in the rendered YAML for the ConfigMap branch — duplicate keys decode last-wins, so the `fromjson` filter was silently dropped and `.catalog.entries` read the raw ConfigMap, producing an empty catalog (0 of 293 blueprints visible on affected clusters). The fix eliminates both duplicate keys; verified with a strict YAML loader against the published 1.8.72 artifacts. Also includes a `| floor` fix for `sp-pod-uptime` on `x-kubernetes-int-or-string` fields.


## 0.3.423 — 2026-10-14

### krateo-sse-proxy 0.1.14 → 0.1.15

Pins `krateo-sse-proxy` to 0.1.15, which makes the unconditional 3-second background poll predicate sargable. The poll previously scanned 731 ClickHouse granules on every tick regardless of whether any client was connected; it now scans 1. This was consuming ~3.24 of ClickHouse's 4 cores and degrading all ClickHouse consumers on the cluster — including the portal's events widgets and snowplow's ClickHouse RestActions — not just sse-proxy itself.

Only `chart/files/component-pins.yaml` changes.


## 0.3.422 — 2026-10-14

### Dependency pins

- **frontend + frontend-crd 1.8.2 → 1.8.4** — the frontend chart now sets resource requests (cpu: 50m, memory: 64Mi) and a memory limit (256Mi) on the pod, moving it from BestEffort to Burstable QoS. Previously the zero-request pod was first to be evicted under node pressure and was not counted against the node's CPU budget during scheduling. 1.8.3 is skipped intentionally; it carried no resource changes and is a strict subset of 1.8.4. The frontend-crd chart re-registers the CRD at v1-8-4 and prunes v1-8-2, so the Frontend leaf CR will briefly disappear and return during the upgrade roll.


## 0.3.421 — 2026-10-14

### core-provider + core-provider-crds 2.13.23 → 2.13.24

Fixes a sequencing defect in the composition dynamic controller (cdc) that could wedge portal: derived RBAC is now granted **before** the Helm recovery that depends on it. Previously, when a release was stuck in an incomplete Helm operation, the recovery path returned early on failure — before the `ApplyRBAC` call that would have re-subjected the ServiceAccount. This left the RoleBinding pointing at the old SA, making both rollback and uninstall return `Forbidden`.

No manual restart required. core-provider's Observe loop dry-run-deploys and compares a digest, so every CompositionDefinition automatically re-deploys its cdc at 2.13.24.

**Still open:** the migration race introduced by composition version bumps (core-provider#168) is not included in this release. 2.13.24 ensures a stuck release can repair itself afterwards; the pause-first recipe remains the recommended remedy for version handovers.


## 0.3.420 — 2026-10-13

## 0.3.420

### Dependency updates

- **snowplow + snowplow-crd 1.12.45 → 1.12.46** — fixes the 1.12.45 roll failure where the Composition CRD was rejected by the apiserver, causing the CompositionDefinition to never reach Ready and dropping the composition from the umbrella render. The root cause was that `crdgen` compiled `not: {enum: [...]}` constraints on `rbac.impersonateGroups` and `rbac.impersonateServiceAccounts` into unbounded CEL rules; the cost estimator refused them ("exceeds budget by factor of ~1.47×"). 1.12.46 bounds both arrays (`maxItems 1024`, `items.maxLength 253`) and restates the group ban as an explicit CEL rule. No CRD schema changes in the CRDs chart; no new RBAC grants.

**Upgrade note:** expect adoption (not reinstall) on roll — 1.12.45's gate failure already removed the old leaf CR. Confirm the CompositionDefinition reaches Ready before the app upgrade proceeds. Cold start is ~11–13 min with 503s before `/readyz` reports ready; do not restart the pod during it.


## 0.3.419 — 2026-10-13

## 0.3.419

### Dependency pins

**snowplow + snowplow-crd 1.12.44 → 1.12.45**

The headline fix is the refresher's new preflight check (#608/#620): before impersonating a cohort principal it now issues a `SelfSubjectAccessReview` and falls back to the re-gated service-account transport when refused, rather than firing into a 403. On a measured cluster this eliminated ~470 impersonate-on:user-info:get denials per 10 minutes that were wasting calls and blocking cache puts (the pod was Ready throughout, but the denials inflated churn).

Two env vars retired by upstream: `REFRESH_DROP_EVICT_MAX_PER_MINUTE` and `REFRESH_SUPPRESS_AFTER_DECLINES` are removed from `values.yaml` and the schema. No migration needed — the installer never set them and neither appears in live release values.

`values.schema.json` tightens the `rbac` block: `impersonateGroups` and `impersonateServiceAccounts` now enforce `uniqueItems` and `minLength: 1`, and reject `"system:masters"` and `"*"`. Both lists default to `[]`, so the new constraints are inert unless those fields are actively populated.

ClusterRole rules are unchanged; every diff hunk in that template is comment prose.

**portal + portal-agents 1.8.70 → 1.8.71**

Eight button templates switch from `type: <role>` to `intent: <role>`, adopting the frontend 1.7.0 button contract. Clusters running frontend below 1.7.0 must take the frontend bump first, or those eight buttons will silently lose their role styling. Clusters on 1.8.2 (the current pin) are unaffected.

`portal-agents` is a Chart.yaml-only lockstep bump.


## 0.3.418 — 2026-10-13

## 0.3.418

All changes are dependency-pin bumps in `chart/files/component-pins.yaml`.

### Component updates

- **authn-crd 0.27.2 → 0.27.3** — closes a split pair where `authn` had already moved to 0.27.3 while `authn-crd` was left at 0.27.2. The CRD content is byte-identical between versions; the fix prevents a future authn release that does change CRDs from shipping stale ones silently.

- **snowplow + snowplow-crd 1.12.43 → 1.12.44** — Chart.yaml-only bump; no CRD changes and no functional chart changes. Image tag moves to `ghcr.io/krateo-platformops/snowplow:1.12.44`. The pair stays in lockstep.

- **krateo-autopilot 0.7.0 → 0.7.1** — prompt-only fix. Four installer-agent skills (`upgrade-preflight`, `rollback-advisor`, `migration-assessment`, `upgrade-plan`) were unreachable because the orchestrator's specialist roster did not name them. Practically: asking the autopilot to roll back a Krateo release would route to a generic Helm agent that reported success, while the actual rollback had no effect — `self-bootstrap.yaml` carries post-install/post-upgrade hooks but zero post-rollback hooks, so the correct recovery path is a downgrade via `helm upgrade`, not `helm rollback`.

- **frontend + frontend-crd 1.8.1 → 1.8.2** — stamps provenance annotations (`krateo.io/generated-by`, `krateo.io/filter-digest`, `krateo.io/generated-from`) on Blueprint Composer-emitted status RESTActions, enabling future regeneration from the live CR alone. No CRD changes; `frontend-crd` moves in lockstep to keep the pair level (mismatched versions blank pages). Already-published blueprints retain their existing jq and require a manual regeneration pass with `scripts/status-projection-regenerate.mts` if the new provenance metadata is needed.


## 0.3.417 — 2026-10-12

## 0.3.417

### Changes

- **portal + portal-agents 1.8.69 → 1.8.70** — fixes an inefficiency in composition-events handling where the RESTAction was listing the entire CRD registry (15.3 MB on the wire, 1.9 MB gzipped) to resolve event plurals, retaining only 49.3 KB. The fix resolves plurals from per-group discovery instead. No other behavioral changes; the readyWhen fix and composition-architecture from 1.8.69 are carried forward unchanged.


## 0.3.416 — 2026-10-12

### 0.3.416

**Fix: `readyWhen` condition form never reported satisfied in composition architecture view**

The composition architecture view uses `readyWhen` to determine whether a node is ready. Only the dotted-field form (e.g. `.status.someField`) was handled correctly; the condition form (e.g. `.status.conditions[] | select(.type == "X") | .status == "True"`) was silently broken — `pathOf` split on dots and passed the result to `getpath`, which is nonsense for a condition expression. Any resource whose `readyWhen` used the condition form would never show as satisfied, regardless of actual resource state.

This release pins both halves of the fix together:

- **portal 1.8.68 → 1.8.69** — fixes the server-side composition-architecture RESTAction (`pathOf` replaced with `condType`/`readyBy`/`readyValue` handling)
- **frontend 1.8.0 → 1.8.1** — fixes the browser-side readinessGuard in the composer
- **portal-agents 1.8.68 → 1.8.69** — co-versioned with portal (Chart.yaml only)
- **frontend-crd 1.8.0 → 1.8.1** — co-versioned with frontend (byte-identical CRD content)

Both portal and frontend fixes are required; either alone leaves the bug partially in place. They are intentionally rolled in a single installer version to avoid the blank-page failure that occurs when the frontend chart is updated without its CRD chart.

**Post-upgrade verification:** run `kubectl get restaction composition-architecture -n krateo-system -o yaml | grep -c pathOf` — the count must drop from 3 to 0 after the roll.


## 0.3.412 — 2026-10-12

## 0.3.412

### Dependency pins

- **frontend + frontend-crd 1.6.97 → 1.8.0** — skips 1.7.0 deliberately. 1.7.0 carries only the write-path hardening (#476); 1.8.0 adds the POST-body subscription (#478, #479) that removes the page-reload workaround required in earlier versions.
- **krateo-autopilot 0.6.9 → 0.7.0** — fixes three prompt bugs observed in live use: the agent declining to open a change-request drawer (incorrectly treating a zero-blast-radius form prefill as a write), reading a pull request's state from the wrong resource, and narrating actions it never emitted.
- **portal-agents 1.8.67 → 1.8.68** — corrects a missed pin: the cluster was running portal 1.8.68 with portal-agents still at 1.8.67; the mismatch would not have self-corrected on the next portal bump.

Single file changed: `chart/files/component-pins.yaml`.


## 0.3.411 — 2026-10-12

### 0.3.411

Bumps `snowplow` and `snowplow-crd` from 1.12.38 to 1.12.41 (three versions at once). `snowplow-agent` is unchanged.

#### What the three versions carry

**1.12.39**
- Endpoint `ServerURL` no longer logged with credentials
- A partial API discovery is now honoured, so one stale `APIService` no longer breaks `GET /list`
- RBAC template-in-query fix
- Controller-health Pod LIST selector fold

**1.12.40**
- Live-refresh arming detector and `POST /refreshes` endpoint
- LIST envelope assembly fix
- Dirty-mark mutex contention fix
- Birth-clock deadline trigger

**1.12.41**
- Publishes `snowplow_informer_dispatch_shape` metric (the only instrument that can measure the LIST envelope half from 1.12.40)
- Projects wildcard access class as granted atoms (dark shadow path fix)

No schema changes, no CRD migrations, and no manual steps required. The resolved key cache is in-process and starts empty on pod restart, so skipping intermediate versions is safe.


## 0.3.410 — 2026-10-09

### Fix: Config Connector operator image now pinned in `componentValues`

The Config Connector upgrade in 0.3.408 (1.99.0 → 1.158.0) updated CRDs, ClusterRole, and the StatefulSet, but the operator image stayed at the old `operator:cb81985` tag on any cluster whose Installer CR already had `componentValues.gcp-configconnector.operator.image` set. Because the self-bootstrap hook applies `componentValues` as an RFC-7386 deep-merge patch, a key written to the CR is never removed by a later patch that omits it — so the stale override silently won.

Fix: `chart/values.yaml` now seeds the correct 1.158.0 image under `componentValues.gcp-configconnector.operator.image`, making the chart the source of truth again.

**Required action:** `componentValues.gcp-configconnector.operator.image` must be bumped **in lockstep** with the `gcp-configconnector` / `gcp-configconnector-crd` pins going forward. If they disagree, this value wins and the pin has no effect.


## 0.3.409 — 2026-10-09

### 0.3.409

Pins `incident-controller` + `incident-controller-crd` to 0.3.0, `alert-provider` + `alert-provider-crd` to 0.2.49, and `portal` to 1.8.68.

Unchanged Incidents and Alerts resources are no longer rewritten on reconciliation.


## 0.3.408 — 2026-10-09

### pins: gcp-configconnector + gcp-configconnector-crd 0.1.5 — Config Connector 1.99.0 → 1.158.0

Bumps the GCP Config Connector operator across 59 minor releases. The CRD chart grows from 2 to 8 CRDs (six new `customize.core.cnrm.cloud.google.com` customization CRDs), the `cnrm-viewer` ClusterRole expands from 54 to 167 rules, `manager-role` from 12 to 16, and the operator StatefulSet gains `GOMEMLIMIT=900MiB`, an explicit `replicas: 1`, and moves from a commit-SHA image tag to `operator:1.158.0`.

All 206 GCP blueprints were verified against 1.158.0's 623 resource CRDs — every previously-served group/kind/version is still served; no CRDs are missing.

Chart sourced from the upstream GCS release bundle (recent Config Connector releases ship no GitHub assets).


## 0.3.407 — 2026-10-08

## 0.3.407

### installer-agent 0.3.3

**RBAC tightening:** the installer-driver Role drops the `patch` verb on `installers` (`[get,list,watch,patch]` → `[get,list,watch]`). The agent has held no mutating tool since 2026-09-16, so the grant was latent authority — but an audit sees a write verb on an agent whose card, prompt and docs all claim it holds none. No action required; the Role is corrected on next chart apply.

**Four new routable skills** (3 → 7 total): `upgrade-preflight`, `rollback-advisor`, `migration-assessment`, `upgrade-plan`. No autopilot change needed; installer-agent is already in krateo-autopilot's `extraAgents` and the orchestrator routes from the A2A card rendered by this chart.

**Bug fixes in component comparison:**
- Helm releases are now matched by release **name**, not chart name — the previous key reported four healthy components as drifted.
- Platform ownership is established before comparing versions; five feature-disabled components and an out-of-band cert-manager release no longer produce false drift signals.
- The agent detects which of the three Krateo lines (2.7, 3.0, 4.0) a cluster is on and generates an ordered upgrade plan rather than only assessing. The 2.7 and 3.0 detection branches are unverified (no cluster on those lines was reachable); 4.0 is confirmed.

**Verification gate:** 55/55 CompositionDefinitions Ready, installer Ready=True / Synced=True.


## 0.3.406 — 2026-10-07

## 0.3.406

### CI

**Required status checks were unmergeable on pull requests** — four of the five required workflows (`fill-defaults`, `no-unknowns`, `pin-kinds`, `feature-keys`) had `pull_request` path filters narrow enough that a pins-only PR never triggered them. The contexts were never reported, leaving PRs permanently stuck on "Expected - waiting for status to be reported". Since every installer release is a pins-only change, no release could ever be merged via pull request. Fix: path filters removed from all four workflows so required contexts always report on every PR.

### Pins

`nightly-review` + `nightly-review-crd` bumped to **0.1.31** — fixes a bug where blueprint findings could never resolve to a destination. `normalise_subject` was folding `"blueprint <name>"` to `"blueprint-<name>"`, but the registry was keyed on the bare `"<name>"`, causing an unconditional lookup miss for every blueprint finding ever produced. Both spellings are now registered, so blueprint subjects resolve correctly.


## 0.3.405 — 2026-10-06

### 0.3.405

Pins snowplow and snowplow-crd to 1.12.38.

**Fixes carried in 1.12.38:**

- **apiRef reconcile broken on 1.12.3x (#504):** Any `CompositionDefinition` with `spec.apiRef` set could not reconcile. core-provider calls `GET /rbac` before a composition instance exists; the dial guard correctly rejected the resulting malformed path, and the shared plan builder dropped the option entirely. The read-set now derives from the stage template rather than the collapsed render.

- **`/list?category=` returning wrong kinds silently (#508):** Every discovered GVR was built with no group and no version, so `KindFor` resolved by plural alone. When two CRDs shared a plural, the response carried the winner duplicated and the loser absent — at HTTP 200 with no error or log.

snowplow-crd moves in lockstep only; its packaged trees are byte-identical to 1.12.37 apart from `Chart.yaml`'s version.

One file changed: `chart/files/component-pins.yaml`.


## 0.3.404 — 2026-10-06

### 0.3.404

Pins snowplow and snowplow-crd to **1.12.37**, carrying two unreleased security fixes:

- **Secret data leaked into OpenTelemetry logs.** The debug-level "resolved api" log emitted every stage body, including Secret values, into `otel_logs`. Now suppressed.
- **Credentials leaked in spans and logs.** URLs with embedded credentials were not scrubbed before being recorded in outbound client spans (`url.full`) or log fields. A schemeless URL bypassed the sanitiser entirely — `url.Parse` treated the leading token as the scheme, leaving no `User` field to clear, so passwords round-tripped verbatim.

Also included in 1.12.37 (no installer action required): re-mint warmth gating fix, live-refresh no longer dropping a quiet key's last change, and invalidation-to-fresh measurement.

**One file changed:** `chart/files/component-pins.yaml`.


## 0.3.403 — 2026-10-05

## 0.3.403

### Pins

- **frontend 1.6.97, frontend-crd 1.6.97** — fixes a missing Krateo brand icon in charts started by the Controller Composer. Charts without an `https` icon are silently excluded from the Marketplace blueprints index, so every controller created via the Controller Composer was published to GHCR but never appeared as an installable tile in the Marketplace, and the Controller Builder hub's "Next step: Register" pointed at a tile that did not exist. `controllerStart.ts` now sets `chart.icon` to the brand logo, mirroring the fix applied to the Blueprint Composer in 1.6.96 (#454). `frontend-crd` is a lockstep version bump only — packaged content is byte-identical to 1.6.96.


## 0.3.359 — 2026-10-01

## 0.3.359

### Dependencies

- **snowplow 1.12.31 + snowplow-crd 1.12.31** pinned in `chart/files/component-pins.yaml`.

### Chart-default change

`snowplow/values.yaml` gains `env.SHADOW_PARITY_ENABLED: "false"`. Runtime behaviour is unchanged (the toggle is explicitly off), but the key is now present so the setting survives a pod restart — previously it did not. This is the only chart-default difference from 1.12.30.

### What is in 1.12.31

- **#218** — CRD re-list warmth amplifier, now gated on two fingerprints.
- **#367** — Boot-time env backing for the shadow-parity toggle (the new chart default above).
- **#382 / #385** — Test-only de-flakes; no production behaviour change.

snowplow-crd 1.12.31 is byte-identical to 1.12.30 outside `Chart.yaml`; it bumps only to keep the pair in lockstep.

### Do not flip `SHADOW_PARITY_ENABLED` on this version

The cross-identity wildcard-collision probe (#368 / PR #373) lands in 1.12.32, not here. Enabling parity on 1.12.31 opens a parity window with no collision detector. Hold until 1.12.32 is available and the probe confirms "collision 0, observed > 0, evicted 0".


## 0.3.358 — 2026-10-01

## 0.3.358

### Changes

- **krateo-autopilot 0.6.4** — the orchestrator prompt now drives the Controller Builder's six authoring verbs (`controllerStart`, `controllerRemoveKind`, and four others) instead of passing a whole `RestDefinition` inline. The prompt text lives in the `cm/krateo-prompts-eng` ConfigMap; verify the roll there by confirming the six verb names appear and inline `"restDefinition":` references are gone. This is a prompt-only change; no API or schema differences.

This bump must follow frontend 1.6.86 (shipped as installer 0.3.357); deploying it on an older frontend will leave the orchestrator referencing verbs the UI does not yet expose.


## 0.3.357 — 2026-10-01

## 0.3.357

### Changes

- **frontend + frontend-crd bumped to 1.6.86.** Autopilot can now author controllers through the Controller Builder's six new verbs (`controllerStart`, `controllerPlace`, `controllerMapVerb`, `controllerSetIdentifiers`, `controllerSetStatusFields`, `controllerRemoveKind`). Each verb is gated by the Builder CR's `verbs.allowed` list, which is deny-by-default. `publishRestDef` now publishes the held, previewed draft; the legacy rail path is removed. RestDefinition writes through `applyResourceSet` are refused. An un-previewed draft is blocked before the destination form.

  This is the second of three steps. `portal 1.8.62` (shipped in 0.3.356) must be live first — it carries the `verbs.allowed` list and `summarizer.plugin` that these frontend verbs are gated on. `krateo-autopilot` moves last (remains at 0.6.3 in this release).

**Files changed:** `chart/files/component-pins.yaml`


## 0.3.356 — 2026-10-01

## 0.3.356

### Changes

- **portal + portal-agents bumped to 1.8.62.** The `controller-builder` Builder CR now has `spec.summarizer.plugin: controller-model` and `spec.verbs.allowed` expanded from 2 to 8 entries (adding `createController`, `deleteController`, `getController`, `updateController`, `previewRestDef`, `publishRestDef`). This is preparatory for the frontend 1.6.86 controller-authoring work; the extra verb entries are inert under the current frontend 1.6.85.

  Deployment order matters: portal ships before frontend to avoid a window where the frontend offers verbs the CR does not yet permit.


## 0.3.355 — 2026-10-01

## 0.3.355

### Changes

- **frontend + frontend-crd bumped to 1.6.85.** The builder catalogue pages now read the three Builder CRs from the cluster at runtime (via `GET /list?category=builders&ns=krateo-system`) instead of using a hardcoded list. A new chart value `BUILDERS_NAMESPACE` (default `krateo-system`) controls which namespace is queried. The frontend-crd pin moves only to keep the pair in lockstep; no CRD content changed.

### Upgrade notes

This release depends on the Builder CRs, Role, and RoleBinding shipped in portal 1.8.61 (installer 0.3.354). That release must be applied before or alongside this one, or the builder pages will return empty results.


## 0.3.354 — 2026-10-01

## 0.3.354

### Fix

- **portal-agents bumped to 1.8.61** to match portal 1.8.61, restoring the portal/portal-agents same-version invariant broken in 0.3.353. 0.3.353 should be considered undeployable; 0.3.354 is the intended release. The portal-agents chart is otherwise byte-identical to 1.8.60 — no functional change beyond the version alignment.


## 0.3.353 — 2026-10-01

### Portal 1.8.61 — Builder CRs shipped as cluster state

Bumps portal from 1.8.60 to 1.8.61 (`chart/files/component-pins.yaml`).

This release adds three `builders.templates.krateo.io/v1alpha1` CRs (`portal-builder`, `blueprint-builder`, `controller-builder`) in `krateo-system`, along with a `Role`+`RoleBinding` (`authenticated-get-list-builders`) that grants `system:authenticated` get/list on the `builders` resource. No feature flag; applied unconditionally.

**Sequencing note:** `frontend` and `frontend-crd` are intentionally held at 1.6.84. The Builder CRs must exist in the cluster before frontend 1.6.85 starts reading them; without them every Builder page reports "no Builder is installed in krateo-system". A follow-up release will advance `frontend` once this pin is live.


## 0.3.352 — 2026-10-01

## 0.3.352

### oasgen-provider: render block now configurable from the installer

Previously, setting `componentValues.oasgen-provider.render` was **rejected** by the installer schema with `additional properties 'render' not allowed`, making it impossible to enable the controller renderer via the installer at all.

This release fixes that in two coordinated parts:

- **Pin**: `oasgen-provider` and `oasgen-provider-crds` bumped from 0.25.0 to 0.25.1 (tag `dd2c6b3`).
- **Schema**: eight keys added under `componentValues.oasgen-provider.render` — `enabled`, `fullnameOverride`, `service.port`, `resources`, `replicaCount`, `env`, `podAnnotations`, `snowplowEndpoint.enabled`, `snowplowEndpoint.name` — with no defaults on any of them (a default on a passthrough leaf would be injected into the composition CR spec, silently forcing that setting for every install).

The 0.25.1 chart also lowers the request body cap to 4 MiB and sets a 512 Mi memory limit on the render service, matching the cap to the limit. 0.25.0 shipped with no memory ceiling on a service that accepts untrusted user-supplied OpenAPI bodies, which is the same unbounded-pod pattern that previously caused OOMKill eviction on this platform.

With these changes, `portal` 1.8.60's Controller Builder preview (which already references `controller-render-endpoint`) works without any further portal change.

**Files changed:** `chart/files/component-pins.yaml`, `chart/values.schema.json`


## 0.3.351 — 2026-10-01

## 0.3.351

### Changes

- Removed `krateo-helm-render-service` from `component-pins.yaml` (run 2 of the renderer rename). The CR was deleted manually before this upgrade so that its controller could release the finalizer and uninstall the leaf Helm release cleanly. Helm now has only the `CompositionDefinition` and its generated CRD left to prune. The replacement, `blueprint-render-service`, was already running from 0.3.350 and was unaffected throughout.


## 0.3.350 — 2026-10-01

## 0.3.350

### Run 1 of 2: blueprint-render-service rename (add only)

This release adds `blueprint-render-service 0.5.0` and updates `portal` to `1.8.60`. It does **not** remove the old `krateo-helm-render-service` component. A follow-up release (run 2) will remove it once the rename is safe.

**Why two runs:** renaming the chart from `helm-render-service` to `blueprint-render-service` changes the CRD kind (PascalCase of the chart name), making it a delete-and-create at the API level rather than an in-place rename. On a live cluster the existing CR holds `composition.krateo.io/finalizer` and the CompositionDefinition holds `finalizer.managedresource.krateo.io`. Dropping the old entry in the same run would let helm prune the CD and CR together with no ordering guarantee — if the CD is deleted first, its per-kind controller is gone, the CR's finalizer can never be released, and the resource hangs in `Terminating` requiring manual finalizer surgery. Running in two stages avoids that entirely.

The two renderers do not conflict: `krateo-helm-render-service` continues serving `helm-render-endpoint`; `blueprint-render-service` serves the new `blueprint-render-endpoint`. No outage window.

**What changed in `portal 1.8.60`:**
- Blueprint render, blueprint-render-draft, and upgrade-impact now point at `blueprint-render-endpoint`.
- `secret.oasgen-render-endpoint` is dropped from portal config.
- `controller-render-endpoint` is named in preparation for the controller renderer (still absent until `oasgen 0.25.1`; controller Preview remains unavailable).
- Includes the Controller Builder credentials page (#278).

**Run 2 (required, separate release):** delete the old `krateo-helm-render-service` CR first while its per-kind controller is still running so the finalizer is released cleanly, confirm it is gone, then drop the entry from `component-pins.yaml`.

**Files changed:** `chart/files/component-pins.yaml` (+28 / -2)


## 0.3.349 — 2026-09-30

## 0.3.349

### Controller Builder page and controller-render-draft

Bumps **portal + portal-agents 1.8.58 → 1.8.59**.

The `/controller-builder` page has been rebuilt on the blueprint-builder widget structure. It now shows a drafts card, a controller deliverables section (Registering / Installed / Failed / Configure credentials), and a RestDefinitions registry card. Buttons on that page link to `/controller-builder/compose`, which requires frontend ≥ 1.6.84 (shipped in 0.3.348); this release must be installed on top of 0.3.348, not before it.

A `controller-render-draft` RestAction and an endpoint Secret (`oasgen-render-endpoint`, pointing at `http://oasgen-provider-render.<ns>.svc:80`) are added unconditionally. The render service itself remains disabled (`render.enabled` is still off) and the `componentValues.oasgen-provider.render` key is not yet typed in `values.schema.json`, so attempting to enable it will cause Helm to reject the chart. Typing that key is a planned follow-up. Until it lands, controller Preview will report that oasgen-render is needed and Publish will remain unavailable; the page and drafts card work normally.

**File changed:** `chart/files/component-pins.yaml` (+14 / -2).


## 0.3.348 — 2026-09-30

### Deployment order requirement

`frontend` 1.6.84 must be deployed **before** `portal` 1.8.59. Portal 1.8.59 adds buttons that link to `/controller-builder/compose`, a route that does not exist until this version. Deploying in the wrong order ships dead links.

### Changes

- **frontend + frontend-crds 1.6.84** — ships the Controller Builder front half: composer host, builder UI at `/controller-builder/compose`, controller preview via `controller-render-draft`, and generic draft records. The CRD set is byte-identical to 1.6.83; the `frontend-crds` chart version bumps only to stay in lockstep.


## 0.3.347 — 2026-09-30

## 0.3.347

### Changes

- **snowplow + snowplow-crds 1.12.27 → 1.12.30** — eliminates a content-staleness bug and adds a dirty-mark attribution instrument. The dirty-mark rate gauge is now directly readable in expvar; any measurement taken against 1.12.27 or earlier was an estimate, not an actual reading.


## 0.3.346 — 2026-09-30

## 0.3.346

### Security fix — password field exposed in portal Settings → Users → New

**Portal 1.8.58** closes a live exposure: the password field in Settings → Users → New was rendered in plain text and its value passed through snowplow `/jq`. It is now `format: password` + `writeOnly: true`, so the value is masked in the UI and only reaches the `/call` write body. `reviewBeforeSubmit` is removed from that form.

**Requires frontend ≥ 1.6.83** to honour those keys. 1.6.83 has been live since installer 0.3.343, so the dependency is already satisfied in current deployments.

### Other changes

- **Portal 1.8.58** also adds a `my-drafts` RestAction that serves every builder from a single list, plus a controller drafts card widget (no page mounts it yet).
- **krateo-autopilot 0.6.3** is a prompt-only update: the orchestrator now publishes a controller as its own chart in a repo named for the kind; the retired `krateo-oas` target is dropped. No image or chart structure change.

### Files changed

`chart/files/component-pins.yaml` — three version strings updated.


## 0.3.345 — 2026-09-30

## 0.3.345

### Changes

- **core-provider 2.13.18 → 2.13.19** — the Ready rollup now names the unhealthy children it counted, up to three, in `resource/namespace/name` form. Previously the condition message reported a count ("1 of 86 managed children are not ready") with no further identification, requiring a manual sweep of all composition kinds to find the failing resource. The named set covers children that were unready or absent at read time; GET errors other than NotFound (Forbidden, transient failures) are still silent by design so a missing RBAC grant cannot break a healthy composition.

  Also in 2.13.19: a tier-2 coverage value that was recomputed and discarded every reconcile (making tier-2 status invisible), a fix for projected `ready=false` discarding failing children's names, and CI now runs PR checks regardless of base branch.

  **Note on `Ready.lastTransitionTime`:** this field records when the condition was last written, not when it last changed. Because the message now varies as the converging set changes, the timestamp will update more frequently than before.


## 0.3.344 — 2026-09-30

## 0.3.344

### oasgen-provider + oasgen-provider-crds bumped to 0.25.0

Fixes a permanent reconciliation deadlock: if a RestDefinition was deleted while it still owned CRDs, those CRDs retained its name in the `krateo.io/owned-by-restdefinition` annotation. Any subsequent OAS change on a different RestDefinition that touched the same CRD would raise `ErrOwnershipConflict` with no automated recovery path — manual annotation edits were the only way out.

**What was broken:** a leftover ownership annotation from a deleted RestDefinition was indistinguishable from a live second owner, so CRD regeneration was permanently blocked. On this platform a kog bump triggered exactly this: a RestDefinition entered `Ready=False`, Repository CRs lost `status.default_branch`, the builder-publish gate closed, and 35 LocalResources were pruned.

**What changed:** a CRD annotated with a *deleted* RestDefinition as its owner is now adopted by the reconciling RestDefinition instead of blocking. An unresolvable ownership lookup (RBAC or transport failure) still retries rather than adopting, so a transient API error cannot incorrectly hand a CRD to a second controller.

No action required. The fix is in controller logic only; no CRD schema changes, no annotation migrations needed.

**File changed:** `chart/files/component-pins.yaml` — version pins for `oasgen-provider` and `oasgen-provider-crds` updated from 0.23.0 to 0.25.0.


## 0.3.343 — 2026-09-30

## 0.3.343

### Security

**frontend + frontend-crds 1.6.83** — form fields marked `format: password` or `writeOnly: true` now render masked and are no longer sent to the snowplow `/jq` endpoint. They leave the browser only in the `/call` write body, are masked in the review and blast-radius confirm steps, are never drafted or prefilled, and `AuditRecord` retains only the status. Two adversarial security reviews were conducted upstream before this landed.

### Changes

- **New CRD**: `builders.builders.templates.krateo.io` (group `builders.templates.krateo.io`, namespaced) added by frontend-crds 1.6.83, backing the Builder CR contract and plugin registry.
- **Composer engine** updated to read the Builder spec; behaviour-preserving with one routing bug fixed.
- **KOG RestDefinition validator** now checks oasgen 0.23 fields.
- Controller kernels updated.

Only `chart/files/component-pins.yaml` is touched: two version strings moved from `1.6.81` → `1.6.83`.


## 0.3.342 — 2026-09-30

### 0.3.342

Bumps `model-configs` to 0.1.2.

This adds the `flashLow` ModelConfig slot (`gemini-flash-low`: Gemini 3.8 Flash at `reasoningEffort: low`). No existing agent is repointed; the slot is inert until something sets `componentValues.<agent>.modelConfig.name: gemini-flash-low`. This is a prerequisite pin — the snowplow-agent repoint follows separately once this slot is confirmed live.

**Note:** `reasoningEffort` is only effective on the agentgateway route path (provider OpenAI with `/llm/v1` baseUrl). A bare `helm template` using chart defaults renders the vertexAI branch, where `reasoningEffort` is intentionally absent; this is expected behaviour, not a broken feature.


## 0.3.341 — 2026-09-30

## 0.3.341

### Fixed

**TLS exposure now applies to every platform listener, not just the shared one.**
Previously, when path-mode TLS was enabled, only the shared `platform-http` listener was promoted to `platform-https:443` with `Terminate`. Component listeners pinned to their own entries were left on plaintext HTTP. Because all platform listeners share a single LoadBalancer Service (via the agentgateway controller), this produced a split outcome on the same public IP: the portal served HTTPS on :443 while HyperDX served plaintext HTTP on :3000 — the observability UI reachable from the internet over cleartext, gated only by HyperDX's own app login. Component listeners now inherit the same `protocol` and `certificateRef` as the shared listener. The certificate is issued for `exposure.tls.host`, which is valid on any port.

**`FRONTEND_URL` is no longer set by the installer for HyperDX.**
HyperDX is an operator console (full trace search over ClickHouse) and does not belong on the public platform LoadBalancer. The portal accesses the same ClickHouse data through snowplow's RestActions, which is the intended user-facing surface. Operators can reach HyperDX in-cluster via `kubectl port-forward svc/krateo-clickstack 3000`. A bug in the gateway port gate (`$gwComp.svcMatch` is the gateway's service name, not the component's) was also fixed; without `$c.gatewayPort` the block still fired and built an origin on port 0.

**Pin: agentgateway-policies bumped to 0.2.16.**
This version adds the `authenticated` auth mode and **refuses a mixed TLS posture outright** — it will reject exactly the shape the previous template produced. Both changes (listener TLS parity and the pin) must be deployed together; they flip in the same reconcile. If you later want to restore a public HyperDX route, you must add both a listener and its TLS block; a plaintext re-add will fail the render at the policy level.


## 0.3.340 — 2026-09-30

## 0.3.340

### Bug Fixes

- **portal 1.8.56 → 1.8.57** — fixes a live regression introduced in 1.8.56 (shipped as 0.3.339) where every composition detail page resolved nothing for admin-level callers. Before the fix: 1 of 44 compositions resolved; after: 44 of 44.

  Root cause: portal-1.8.56 changed composition-detail, -editdef, -events, and -resources to fan out `found` as per-namespace LISTs over 46 kinds. snowplow's cluster-list collapse replaces a multi-namespace iterator with a single cluster list keyed on the **first** element's kind only, so every other kind went unread. The fix iterates unique kinds and issues one cluster-scope list per kind, plus a `userAccessFilter` so namespace-scoped tenants still see only their own compositions.

  **Known cost:** the `userAccessFilter` on these four high-traffic RestActions causes snowplow to decline their L1 cache puts (cache key does not fold UAF scope until snowplow v7/1.13.0). The composition-detail pages are now uncached until that snowplow release lands. Correctness was chosen over cache.

  portal-agents moves from 1.8.56 → 1.8.57 in lockstep (Chart.yaml only; no functional change).

**Files changed:** `chart/files/component-pins.yaml` (portal and portal-agents pin update).


## 0.3.339 — 2026-09-30

### snowplow 1.12.24 → 1.12.27

Bumps snowplow (and its CRD chart) across three releases that were published while the installer sat on 1.12.24. Deploying this tag picks up everything in 1.12.25 and 1.12.26 as well; ancestry was verified via merge-base before collapsing.

The substantive change carried here is the read-independent maxEntryAge reaper for UAF-decline-FROZEN L1 cells (issue #248, shipped in 1.12.25). This does **not** reduce the UAF decline rate — the gate that declines Puts due to the restactions L1 key is unchanged until v7 in 1.13.0. What it does is bound the staleness of a widget-content cell that was cached and then frozen, by evicting it past `maxEntryAge` without waiting for a read.

To verify #248 is active after rolling:
- `evict_max_age_total` should move from 0 to non-zero (shared with the Get-lazy eviction path).
- `widget_content_evict_total` is the better proxy — watch both together; if `evict_max_age_total` climbs while `widget_content_evict_total` stays 0, the reaper is running but not reaching the frozen widget-content set.
- `suppressed_resident` exists as a struct field but was never added to the expvar map and is not visible at `/debug/vars` in any released version through 1.12.27. Do not rely on it; fix lands in 1.12.28+.

All other chart bytes are identical to 1.12.24; the entire change rides the image pin. No schema migration, no key-version bump.


## 0.3.338 — 2026-09-30

## 0.3.338

### nightly-review 0.1.27 → 0.1.28

**Correctness fix: proposal destinations are now driven entirely by values.**
Previously, the review job inferred destination repos by constructing `krateo-platformops/<component>` — three of those repos do not exist. The bad targets were:

- `krateo-platformops/kagent` → `krateo-agentiko/kagent`
- `krateo-platformops/installer-chart-inspector` → `krateo-platformops/core-provider`
- `krateo-platformops/github-provider` → `krateo-blueprints/github-provider-kog`

Destinations now come only from `config.destinations.components` in values (63 entries). A component with no resolved destination sets `TargetResolved=False/NoDestination` and is never published. Existing `NotFoundOrPrivate` proposals in the list are **not** retroactively corrected — they stay wrong until superseded by a new run.

**New daily drift job.** In addition to running on PRs and pushes to main, the destination-accuracy check now runs daily at 05:17 UTC. The installer's pins can drift without a nightly-review PR being opened, so PR-time checks alone would go stale silently. The job fails on: a pin with no map entry and no allowlist reason; an org mismatch; a stale allowlist line; or a failed fetch (never silently skipped). This forced 11 new map entries; 5 upstream wrappers are allowlisted with documented reasons.

### frontend 1.6.79 → 1.6.81

(1.6.80 was never rolled; this replaces both flips with one.)

- **Blank chart fix (user-visible).** `useMeasuredWidth` attached its `ResizeObserver` only at mount. A `PieChart` or `LineChart` that first rendered its empty state never measured and stayed blank after data arrived. Switched to a callback ref.
- **Composer improvements.** The Data modal surfaces the draft's own RESTActions before cluster ones; the template row starts on the kind's data field; `PieChart` colorMap is editable as key → palette rows.
- **Schema-driven forms.** `SchemaFields` now renders any array-of-objects field as add/remove rows and typed maps as key → value rows, replacing the previous JSON textarea. This affects every schema-driven form — blueprint install and create forms included.

### Files changed

`chart/files/component-pins.yaml` — 71 insertions, 4 deletions (destination map updates).


## 0.3.337 — 2026-09-30

## 0.3.337

### nightly-review 0.1.25 → 0.1.27

This is an ordered pair — the CRD pin must land before the controller. Rolling 0.1.26 alone is unsafe; 0.1.27 carries both changes.

**Alert proposals were silently failing.** `config.targets` maps a proposal kind to a fixed `{repo, pathPrefix}`, and for `Alert` the service now replaces whatever the model guessed. The model was emitting `krateo-observability` — wrong owner prefix and wrong repo name — so every Alert proposal failed `TargetResolved` with a format rejection that never reached GitHub. This is fixed.

**`*_TOKEN` env vars were not redacted.** The key pattern matched `access_token` but not `token`, so `TARGET_CHECK_TOKEN=<value>` passed through the denylist unredacted. `token` and `secret_key` are now included, using the same word-boundary class as the `DB_PASSWORD=` fix at 0.1.23.

**Coverage fields added to `ReviewRun` status.** The CRD gains ten new fields (`agentsSkipped`, `charsRead`, `charsTotal`, `charsTotalIsLowerBound`, `complete`, `conversationsRead`, `conversationsTotal`, `sentence`, `sourcesCut`, `sourcesFailed`). Against the old 0.1.25 CRD these fields are pruned on write with a 200 response, so a run would report coverage it never recorded — the same silent-loss pattern that affected `evidence[*].queries` for seven releases. The CRD pin must go first.

**Credential change (stated precisely).** The repo-existence check now uses `gh-token/token` via `env valueFrom.secretKeyRef, optional: true`. The token is now present in the pod's process environment. The service account still has no Secret RBAC. The authenticated check gives definitive `RepoFound`/`RepoNotFound` instead of an anonymous result that cannot distinguish absent from private.

**One-time proposal churn expected.** The Alert destination fix also clears a stale fingerprint from the prior retarget, so existing Alert proposals will be superseded by subject rather than deduped on the first run. This is expected and not a sign of the retarget failing.

**Files changed:** `chart/files/component-pins.yaml` (+55 / -2) — both `nightly-review` and `nightly-review-crds` pins move from 0.1.25 to 0.1.27.


## 0.3.336 — 2026-09-30

### agentgateway-policies 0.2.13 → 0.2.14

Fixes a false positive in the `encodingEvasion` guardrail that was blocking Krateo's own identifiers and silently dropping an agent from nightly review coverage.

Krateo uses strings like `<user>-clientconfig` in snowplow source and tool output. The previous `<\|?(system|im_start|im_end|endoftext|assistant|user)\|?>` regex matched bare `<user>` as a role-delimiter injection signal, causing the snowplow-agent's analyse call to be 403'd. The agent was unreviewable without any obvious operator alert — the failure only surfaced because the run recorded the error verbatim in `evidence[agent-analysis].agents[]`.

The rule is now split: role tokens (`system`, `assistant`, `user`) require their pipes; special tokens (`im_start`, `im_end`, `endoftext`) keep optional pipes. The `###` rule gains case-insensitive multiline matching and requires a standalone header or colon suffix.

**Trade-off:** a genuine bare `<user>` delimiter now passes the encoding-evasion check. Judged acceptable given that bare `<user>` is far more likely to be a Krateo identifier than an attack vector.

**Additional hardening:** `guardrail-regex-check.py` now requires every enabled Reject rule to supply both must-reject and must-pass samples. Seven existing rules previously had only must-reject cases; this class of bug cannot be caught without must-pass coverage.

Two rules remain over-blocking and are shipped as WARN pending a policy decision: "decode the base64 value of the Secret…" and "Enable debug mode…".

**After the roll:** the next nightly run should analyse snowplow-agent. The 7 alert-troubleshooter LLM 403s from 2026-09-29 may also stop recurring if they share the same root cause.

Only `chart/files/component-pins.yaml` changes (the pin move). No template changes; per the 0.2.5 precedent this should hot-load without a fleet bounce — verify before assuming.


## 0.3.335 — 2026-09-30

## 0.3.335

### Changes

- **krateo-autopilot 0.6.1 → 0.6.2** — prompt fix: the page-brief rule no longer quotes the anti-pattern it prohibits. In 0.6.1 the counter-example string was present verbatim (labelled as wrong), and autopilot copied it into a generated brief. 0.6.2 states the rule without including the bad phrasing.

**Verification note from the commit:** confirm the change took effect by checking `config-hash` on `deploy/autopilot` — it must move from `13533324902980676084`. Pod readiness alone does not prove the updated prompt reached the pod; check the mounted secret, not the ConfigMap.


## 0.3.334 — 2026-09-30

## 0.3.334

### Security fix: silent JWT credential leak in cert-auth dials (snowplow #292)

Snowplow bumped from 1.12.22 to 1.12.24. The primary reason is a silent credential leak that was not addressed by the earlier 1.12.22 roll.

**What was broken:** When a pipeline stage had a nil `EndpointRef` and the resolved client used certificate authentication (a user `<user>-clientconfig`), snowplow's `isSA=false` path bypassed the guard introduced in #271. Because cert-auth has no bearer round-tripper to suppress existing headers, the stray `Authorization: Bearer <user-JWT>` header was sent on the wire — and the dial **succeeded silently**. This was live on cluster 057 from before 1.12.22 until this roll. It does not produce a 401, so SAR-401 counters cannot detect it by construction.

**Fix:** The bare `EndpointRef == nil` disjunct is dropped entirely. Only two callers legitimately attach a Krateo JWT: an explicit `ExportJWT` opt-in, and snowplow's own JWT-gated `/call` loopback (matched by `parsedHostEqualsSelf`).

Note: 1.12.23 is intentionally skipped — its tag does not contain #292 by ancestry check.

### Additional fixes in snowplow 1.12.24

- **#217** Three-state servable confirmation: a transient discovery blip no longer retracts confirmation and degrades eviction. Confirmation is now retained on transient failure; only an authoritative 404 retracts it.
- **#206** Resolved-cache summary goroutine leak fixed — was the root cause of `-count=3` test flakes.
- **#293** Garbage RESTAction dials (unrendered `${...}` templates, failed-jq paths) are now skipped with per-reason attribution. Counters will read ~0 on clusters already running portal ≥ 1.8.56, which gated these at source.
- **#279** Empty templated-namespace fan declined to the `#285` fence instead of recording a guessed cluster-wide edge.
- Plus #238, #246, #215, #249, #221, #232, #251, #179.

### Files changed

`chart/files/component-pins.yaml` — snowplow and snowplow-crds pins updated from 1.12.22 to 1.12.24.


## 0.3.333 — 2026-09-30

## 0.3.333

### Portal and portal-agents 1.8.55 → 1.8.56

Pins portal and portal-agents to 1.8.56, which fixes at the source the malformed-dial class that was generating `//`-fallback API paths across 19 RestActions. The three remaining dial shapes after snowplow 1.12.22's DNS-invalid guard were:

- `review-proposal` — phase-1 prewarm resolved with `extras=nil`, producing a `//`-prefixed path
- `blueprint-detail` / `composition-architecture` — had no `dependsOn` and raced `compdef` on map order, causing a sentinel fake GVR (`none.krateo.io/v1/none`) to be dialled; this shape is DNS-valid and therefore could not be caught by the snowplow guard
- `composition-detail` / related — concatenated an empty namespace into `/namespaces//<plural>`, performing an unintended all-namespaces list

The fix is a `dependsOn.iterator` that returns `[]` when its input is missing, so the step does not run rather than running against a placeholder or fallback string.

**Two behaviour changes to be aware of:**

- `composition-detail`, `-editdef`, `-events`, `-resources` `found` reads now correctly scope to the target namespace. Previously they performed an all-namespaces list because the path contained `//`. On clusters where users are not cluster-admin, this step was silently 403-ing (hidden by `continueOnError`); it now works correctly.
- `resource-detail` `object` now runs after `disco`. `alert-editdef` degrades gracefully with "The Alert schema could not be read" instead of failing the resolve.

portal-agents 1.8.56 is not byte-identical to 1.8.55 — `templates/restaction.agent-detail.yaml` gains an input gate of the same class.

1.8.56 also ships `scripts/lint-ra-paths.py` so this dial-path class now has a lint target.

Only `chart/files/component-pins.yaml` is touched (portal and portal-agents pins, +37/-2 lines).


## 0.3.332 — 2026-09-30

## 0.3.332

### Security fix — JWT credential leak in snowplow (upgrade recommended)

**snowplow 1.12.21 → 1.12.22** closes a live credential leak (#271). When a
`nil` endpoint-ref PREWARM stage carried a Krateo authn JWT and targeted the
ServiceAccount endpoint, `bearerAppendForStage` injected that JWT into the
`Authorization` header before the SA token round-tripper ran. Because
client-go's bearer transport will not overwrite an existing `Authorization`
header, the k8s BearerTokenFile token was never sent — the apiserver received
a user's RS256 JWT instead, logged it in the audit log, and returned 401.
Measured at ~720 SAR-401s per 20 minutes from a single pod. The fix gates the
JWT append on `isSA=false`; SA paths are unaffected in behaviour.

Three additional snowplow fixes in the same release:

- **#216** — fires the gone-forget hook on a confirmed-404 self-eviction, so a
  deleted resource no longer continues to be served from the harvested copy.
- **#279** — records the LIST fanout edge on an iterator-empty resolve; the
  ns="" scope over-marks but is never incorrect (a design hardening is planned
  separately).
- **#288** — guards empty-interpolated and DNS-invalid dial targets, closing
  two of three shapes of a `//`-fallback bug whose source is portal content
  (~1 026 futile apiserver round trips per 20 minutes, all
  `continueOnError`-swallowed). The sentinel shape (`none.krateo.io/v1`)
  cannot be closed in snowplow.

### Other component bumps

- **frontend 1.6.78 → 1.6.79** — one CSS change: 8 px spacing before the rail
  brief.
- **krateo-autopilot 0.6.0 → 0.6.1** — one prompt paragraph: the orchestrator
  now briefs a page to frontend-agent in the user's words rather than widget
  kind names. Pairs with frontend-agent 1.5.3 (already live).

All five pins are in `chart/files/component-pins.yaml`.


## 0.3.331 — 2026-09-29

## 0.3.331

### Changes

- **frontend / frontend-crds 1.6.78** (skipping 1.6.77, which was never rolled). Both pins move together in `chart/files/component-pins.yaml`. The CRDs are byte-identical to 1.6.76 outside `Chart.yaml`, so there is no CRD surface change and no ordering constraint between the CRD chart and the app chart.

  Three changes ship in this image:

  - **Autopilot rail label** — the live-activity label in the Autopilot rail no longer collapses to a single letter beside a long request name.
  - **Composer canvas tag** — the canvas tag is now truthful; the Publish form copy fits both origins and names the slug repo in both the page strip and the form. Side effect: dark-mode blue/geekblue tag tokens are raised to meet AA contrast, so every blue tag in dark mode becomes brighter, not only the composer's.
  - **Live-preview patch-in-place** — an edit now PATCHes unchanged widgets rather than deleting and recreating them, removing the transient "Not found" flash. Only removed widget names are deleted, and they are deleted last. The existing Author Role already grants `patch`, so no chart RBAC change is required. RESTActions are removed from the canvas. The Files tab no longer compresses the preview. Side effect: virtual tables at ≥ 100 rows now truncate cells with full text on hover; this affects the Compositions list as well as the live preview.


## 0.3.330 — 2026-09-29

## 0.3.330

### nightly-review 0.1.23 → 0.1.25

Two changes shipped together because the CRD must be updated before the app; 0.1.24 was never rolled and is carried inside 0.1.25.

**Agent analysis (0.1.24):** the nightly review now runs a per-agent analysis pass. For each agent with sessions in the review window it calls the tool-less reviewer with the full conversation and that agent's system prompt (read from `*-prompts-eng` ConfigMaps in the release namespace). Bounded by `config.agentAnalysis`: `maxAgents` 8, `excludeAgents ["*-bench"]`, `corpusMaxChars` 16000, `timeoutSeconds` 300 per call, `totalSeconds` 1500. New RBAC is `get` on `agents.kagent.dev` and `get` on ConfigMaps in the release namespace only; no Secrets access.

0.1.24 also fixes a redaction gap: the denylist matched on `\b`, which does not fire after an underscore, so `KAGENT_DB_PASSWORD=`, `PGPASSWORD=`, `MY_API_KEY=`, `CLICKHOUSE_PASSWORD=` and similar patterns were not redacted. This was latent before tool-call content reached the model; 0.1.24 is the first release where that content is present.

**Job deadline (0.1.25):** `jobDeadlineSeconds` (default 3600, minimum 600) is now wired as the CronJob's `activeDeadlineSeconds`. A `SIGTERM` handler marks the running step and the run as `Failed` with a reason. Without this, one hanging analyse call would hold the night's slot indefinitely; `concurrencyPolicy: Forbid` would then silently skip every subsequent night.

The `ReviewRun` status schema gains `agentAnalysis` and `usage`; `evidence[*]` gains `questionsFolded`, `droppedAgents`, `skipped`, and `agents`. These fields require the updated CRD — the installer applies CRDs before the app, so there is no ordering concern within a single upgrade.

**Expect the nightly proposals to look different on the first run after this upgrade.** kagent 0.1.1 was ignoring `params.metadata.systemPrompt`, so the main review had never received `prompt.SYSTEM` (alert-kind and subject rules). It now travels as the first message part. This is a correction, not a regression.

### frontend-agent 1.5.2 → 1.5.3

Prompt fix (ships in the `krateo-agentiko/frontend-agent` chart, not in `krateo-platformops/frontend`): a page heading must be a `PageHeader` as the first child of the root `Flex`, not a `Paragraph` or `Card` title. Pages rendered with the wrong heading type would display but produce incorrect layouts silently.

### Files changed

`chart/files/component-pins.yaml` — three pin updates (nightly-review-crd, nightly-review, frontend-agent).


## 0.3.329 — 2026-09-29

## 0.3.329

### Changes

- **snowplow 1.12.19 → 1.12.21** (both `snowplow` and `snowplow-crd` pins move together): adds a diagnostic field `sa_dial` to the three api-call-failure log sites in `dispatchOneCall`. When `sa_dial=true` the 057 "subjectaccessreviews … Unauthorized" errors indicate a stale SA-endpoint token; when `false`, a rejected per-user clientconfig. This splits previously ambiguous error lines so each points at its own root cause. The two tags are rolled as one pin flip because 1.12.21 is a strict superset of 1.12.20 and each flip carries a brief window where dependents can sit unready. The 1.12.21 content beyond the diagnostic (a shadow-parity hook defaulting OFF, no helm values wired) is inert at deploy time.


## 0.3.328 — 2026-09-29

## 0.3.328

### Changes

- **portal 1.8.55** — completes the Platform Review feature: `/reviews` with Proposals and Runs tabs, admin-tier detail routes, 70 review templates, and decision forms. Reject and "record as change request open" write `spec.decision` using the caller's token.

  This pin was held until the prerequisite CRD (nightly-review 0.1.23, shipped in 0.3.327) was confirmed live via a write-and-read-back probe rather than a version comparison. Against the prior CRD (0.1.22), a Reject PATCH returns HTTP 200 with the field silently pruned — the UI would report success but the cluster would never record the decision. The probe also confirmed the MutatingAdmissionPolicy is active: `decidedBy` is stamped with the real authenticated identity and cannot be spoofed by the caller.

  Phase logic: effective phase is decision-first, with Merged status as the only override. Actions are gated by phase — Proposed shows both Reject and approve, PrOpen shows Reject only, all other phases show neither. Reject reason is optional. Supersedes 1.8.53 and 1.8.54.

**File changed:** `chart/files/component-pins.yaml`


## 0.3.327 — 2026-09-29

### nightly-review 0.1.23

Pins `nightly-review-crd` to 0.1.23 and `nightly-review` (app) to 0.1.23. This is **step 1 of an ordered pair** — portal 1.8.55 must not be deployed until the CRD component reports Ready.

**Why the order matters:** 0.1.23 adds `spec.decision` (`claim`, `decidedAt`, `decidedBy`, `phase`, `reason`) as a structural field. Portal 1.8.55 writes that field from 24 templates. Against the 0.1.22 CRD, a PATCH returns HTTP 200 and silently stores nothing — a Reject the UI reports but the cluster never records.

The installer dependency declaration (`deps: [nightly-review-crd, kagent, krateo-observability]`) ensures Pass B holds the app until the CRD component is Ready, so the ordering is enforced automatically within a single installer version.

**Admission policies (k8s ≥ 1.26):** a `ValidatingAdmissionPolicy` now restricts `spec.decision` mutations (PrOpen→Rejected only; `decidedBy` must equal the requester; only the service SA may write the field). A `MutatingAdmissionPolicy` stamps `decidedBy`/`decidedAt` automatically. Both are gated on `.Capabilities`; without the MAP the portal's Reject is refused because the portal does not send `decidedBy` itself.

**Security note — deliberate RBAC widening:** the nightly-review role previously held `SELECT` on `session` only and was structurally unable to read conversation content. It now also holds `SELECT` on `event`, granting access to the text of user-authored kagent messages (window-bounded, secret strings redacted). Real prompts consequently enter the corpus and pull-request bodies. The scope field of each run reflects this access honestly; runs recorded before the grant show `ok:false` and a permission-denied error.

**Also in this release:**
- Fixes a latent CRD bug: a null-valued key in `runRef.description` that strict decoding refused.
- Adds `list` flex on page-`*` roots for census queries; adds `get`/`patch` on proposals for `portal-admin`.

**File changed:** `chart/files/component-pins.yaml` (+28 / -2)


## 0.3.326 — 2026-09-29

## 0.3.326

### Changes

- **snowplow 1.12.19**: fixes a live staleness bug where shared-RA widgets (including the compositions datagrid) served stale rows for up to ~1 hour after a backing mutation, because the fast-path serve recorded no invalidation edge. Also carries forward the `/debug/shadow-parity` toggle route (1.12.17) and allow/deny split (1.12.18), both still dark and inert.

- **frontend 1.6.76**: fixes incorrect "Autopilot thread" attribution on drafts composed by hand. Attribution now requires an Autopilot proposal to have actually modified the draft.

Neither component carries a CRD change (verified byte-identical outside Chart.yaml). No two-version ordering constraint applies — a single installer version covers both.


## 0.3.325 — 2026-09-29

## 0.3.325

### Changes

- **nightly-review bumped to 0.1.22** (`chart/files/component-pins.yaml`). This is a CRD-before-app upgrade; one installer run is sufficient because `nightly-review` already declares `deps: [nightly-review-crd, kagent, krateo-observability]`, so Pass B holds the app until the CRD component is Ready.

#### What changed in nightly-review 0.1.22

**Bug fix — `evidence.*.queries` silently dropped on every write.** The field has recorded real bound SQL since 0.1.15, but the apiserver discarded it on each write because the field was never declared. This is now fixed. The companion field `evidence[].query` (which the model invented and 0.1.16 stopped writing) remains absent.

**`TargetResolved` condition added.** Proposal targets are now verified. Private or nonexistent repos are reported as `NotFoundOrPrivate` rather than invented — anonymous GitHub returns 404 for both and the condition message makes that explicit. No token added.

**Stable `spec.subject` for deduplication.** Prevents duplicate findings across runs.

**Alert proposals forced to `observability.krateo.io/v1alpha1`**; proposals targeting other API versions are dropped with a note (closes #24).

**`status.steps`, `status.summary`, and `status.model`** now carried with real token counts; the permanently-empty `name` field on `status.model` is removed.

**`ClusterRole` + `ClusterRoleBinding` `nightly-review-portal-admin` shipped** (`proposals/status` get/patch/update for Group admins) so Reject works via `/call` with the caller's token. This is redundant on installs that already grant `cluster-admin` to the admins group, but required for installs that do not.

**Target index is now Proposed-only**, preventing a same-file replacement from superseding a `PrOpen` proposal and orphaning its open pull request.


## 0.3.324 — 2026-09-29

## 0.3.324

### portal 1.8.53

Pins portal to 1.8.53, completing the ordered upgrade pair started in 0.3.323 (frontend-crd 1.6.75).

**What changed in portal 1.8.53:**

- Adds RESTActions `my-drafts` and `unowned-drafts`.
- Adds Listy lists on `/blueprint-builder` and `/portal-builder`.
- Removes `restaction.preview-drafts`, `table.preview-drafts`, `card.your-drafts`, and `paragraph.your-drafts`; Helm prunes these on upgrade.

The 229 legacy sandbox objects are untouched — they surface as "Unowned drafts" with Adopt and Discard actions. Nothing is deleted by this roll.

**Why the ordering matters:** `itemTemplate.rowActionsDisplay` is a structural field. Under the old CRD, applying a manifest that uses it succeeds silently with the field pruned — no error, no event. frontend-crd 1.6.75 (0.3.323) had to be confirmed serving before portal 1.8.53 could safely write that field.


## 0.3.323 — 2026-09-29

## 0.3.323

### frontend 1.6.75 — draft records (ordered deploy: this tag first, portal 1.8.53 second)

This tag must be applied **before** the companion portal 1.8.53 installer bump. The ordering is load-bearing: portal 1.8.53 writes Listys that use the new `spec.widgetData.itemTemplate.rowActionsDisplay` field. Under the old CRD that field is structural (not under a `x-kubernetes-preserve-unknown-fields` subtree), so Kubernetes silently prunes it on apply — no error, no event, row actions simply never render. The CRD must be live first.

### What changed

- **frontend-crds 1.6.75** adds `spec.widgetData.itemTemplate.rowActionsDisplay` to the Listy CRD. The field is structural and was absent in 1.6.73.
- **Draft records kernel** (frontend 1.6.75, supersedes 1.6.73–1.6.74): every form edit is previewed and stored, restorable when a user abandons the flow. Includes autosave, resume, adopt, and discard flows.
- **Sandbox author Role** gains `update` and `patch` verbs on `configmaps` — required for draft records to rewrite in place. This is a chart change, not just an image bump.
- **229 orphaned sandbox drafts** are not deleted; they surface as "Unowned drafts" with Adopt and Discard actions.
- Pressing Enter on a row control now acts on that control rather than opening the row.
- nightly-review carries forward at 0.1.20 from 0.3.322; portal remains at 1.8.52 deliberately.

### Files changed

`chart/files/component-pins.yaml` — 18 insertions, 2 deletions (frontend pin updated).


## 0.3.322 — 2026-09-29

### 0.3.322

Bump `nightly-review` to 0.1.20.

Fixes a permanent false-positive in the nightly review agent: session rows outlive the agent that created them, so a deleted agent would be reported as `IDLE 21d` indefinitely and keep generating pruning proposals even after it was already removed. The fix gates stale/rare/active classification on the deployed agent set, not session rows alone. If the deployed set cannot be read, the source over-reports with an existing note rather than silently reporting nothing.


## 0.3.321 — 2026-09-29

## 0.3.321

### nightly-review 0.1.19

Bumps the `nightly-review` chart pin from 0.1.18 to 0.1.19. Two fixes ship together:

**Window bug fixed — absence is now visible.** The previous release made `kagent-sessions` return data, but the results were useless because the query filtered rows by `updated_at`, meaning any agent that had never been used (or had been idle long enough to fall outside the window) had no row and therefore could not appear in proposals. The fix retains the window only as a marker on existing rows; it no longer restricts which agents are returned. Agents with zero sessions or very old sessions are now surfaced.

**New cluster-scoped RBAC grant ships with this pin.** Seeing agents with no sessions requires `list` on `kagent.dev/agents` cluster-wide. That permission was absent before this change (`can-i list agents` returned no). The grant is now declared in the chart and arrives automatically when this pin is rolled. Without it the source degrades silently rather than failing — which matches the same quiet-403 pattern fixed in alert-troubleshooter#31.

**Schema update for new counters.** The `-crd` side declares four new counters added in this release. Undeclared fields are pruned on write, so the previous schema would have silently dropped them.

One file changed: `chart/files/component-pins.yaml`.


## 0.3.320 — 2026-09-29

## 0.3.320

### nightly-review 0.1.18 + kagentDb secret declaration

Bumps `nightly-review` to 0.1.18 and declares `secrets.kagentDb` in the installer's values schema.

**What was broken:** kagent-sessions has reported `empty` every night since it shipped. The review service read `/api/sessions` as itself, but kagent 0.10.x scopes that endpoint to the calling principal's sessions — the service owns none, so it silently reasoned on two of three sources for every run since launch.

**What 0.1.18 does:** reads kagent's Postgres directly via a role granted `SELECT` on the `session` table only (`event`, `task`, and `feedback` are revoked). The role boundary is enforced at the database level, not by convention. The source emits aggregate counts and never `user_id` values.

**Why the CRD half matters:** `ReviewRun.status.evidence` now declares `scope`, `sessions`, and `createdInWindow`. Without this schema change those fields are pruned on write, and the run would claim a scope it never actually recorded — the same silent-pruning bug that hid truncation fields in 0.1.14.

**Why `secrets.kagentDb` is declared here:** `componentValues.nightly-review.secrets` is `additionalProperties: false` and previously listed only `clickhouse` and `github`. The credential could not be pointed at the new source without this addition.

**No defaults are set on any `kagentDb` leaf.** If a default name were set, `core-provider` would apply it to every install; any cluster where that Secret does not exist would fail with `CreateContainerConfigError`. Leaving it unset means the source reports `not-configured` and the run completes as `PartiallyCompleted` — visible and harmless.

**Required action:** this release alone changes nothing on any cluster. The new source stays not-configured until an operator explicitly sets `componentValues.nightly-review.secrets.kagentDb.name`.


## 0.3.319 — 2026-09-29

## 0.3.319

### Security

**Gateway CORS origin is now derived from `exposure.tls.host` instead of defaulting to `*`.**

The agentgateway has been running with a wildcard CORS origin (`allowOrigins: ["*"]`) on any install that did not explicitly pin it via `componentValues`. This release makes `exposure.tls.host` the default CORS origin, using the same value already used for consumer URLs and voice endpoints.

`allowCredentials` remains `false`, so the wildcard posed a weak posture rather than a full session-hijack risk — cross-origin reads were possible but a user's session cookies could not be carried. This closes that gap.

**What changes for you:**

- Installs that set `exposure.tls.host` (the normal case) will have `allowOrigins` narrowed to that host automatically after this update.
- Installs without a TLS host (plain-HTTP) are unaffected — the chart default is preserved and the template renders byte-identically.
- Installs that already pin `allowOrigins` via `componentValues` are unaffected — `componentValues` still wins.

No schema changes. `exposure.tls.host` is an existing field; no CR edits are required.

**File changed:** `chart/templates/compositions.yaml`


## 0.3.318 — 2026-09-29

## 0.3.318

### Fix: PII guardrail was corrupting version strings, dates, and chart names

The `regex.pii` guardrail used agentgateway's `PhoneNumber` builtin (backed by libphonenumber), which treated any run of 7+ digits as a potential phone number. On the request path this caused silent data corruption: `json-schema.org/draft/2020-12/schema` became `draft/<PHONE_NUMBER>/schema`, chart names like `catalog-service-09291152` became `catalog-service-phonenumber`, and Preview renders failed. Version strings, dates, and SHAs were all affected. Because masking is the expected behaviour of the guardrail, the corruption was silent.

**What changed:** `PhoneNumber` is removed. Two explicit patterns replace it — international format (leading `+`, country code, 8–15 digits) and US format `(415) 555-2671`.

**Trade-off to be aware of:** National-format numbers without a leading `+` (e.g. `415 555 2671`) are no longer masked. This is a deliberate narrowing of PII coverage in exchange for not corrupting version strings and dates.

Bumps `agentgateway-policies` 0.2.12 → 0.2.13.


## 0.3.317 — 2026-09-29

## 0.3.317

### Changed

- **Portal 1.8.52 + Frontend 1.6.73**: fixes Preview returning HTTP 431 on any realistic chart. The draft chart was previously sent as a `?extras` query parameter on a GET request; gateway rejects requests whose headers exceed 16 KB, and a typical chart exceeds that limit. The draft is now written to a ConfigMap in `krateo-preview`, POSTed as a body via a new `blueprint-render-draft` RESTAction, and deleted immediately after the render responds.

  The frontend 1.6.73 chart also grants the sandbox Role `ConfigMaps` (create/get/list/watch/delete) in `krateo-preview` and **removes** `preview-sandbox/resourcequota.yaml`, which **deletes `ResourceQuota/preview-widget-count` in `krateo-preview`**. This deletion is intentional.

  The values `previewSandbox.quota` and `previewSandbox.widgetPlurals` are dropped from the frontend chart schema; neither was injected by this installer, so no existing Frontend CR is affected.

  The marketplace-detail filter fix from portal 1.8.51 is included unchanged.

  No ordering constraint: Preview degrades gracefully to the old path until both the new RESTAction and the ConfigMap grant are live.


## 0.3.316 — 2026-09-29

## 0.3.316

### Changes

- **bump: snowplow 1.12.16 → 1.12.17** — adds `GET`/`POST /debug/shadow-parity` toggle route, making Step-E reachable. In 1.12.16 the v7 Step 2 dark subsystem shipped but `SetShadowParityEnabled` had no live callers (only tests), so the toggle could never be flipped. 1.12.17 fixes that. The feature remains off by default; no env variable, no boot flag, no observable change until an operator explicitly POSTs to the route.

### Operator notes for enabling shadow parity

Two preconditions must be met before flipping the toggle (neither can be verified from the chart):

1. An unauthenticated call to `/debug/shadow-parity` on the live pod must return **401**. A 503 indicates a misconfigured JWKS (the #271 failure mode); a measurement taken in that state would be void.
2. Parity counters are per-pod, process-local expvars. Read them from a **single pod**, never through the ingress when replicas > 1.

**Files changed:** `chart/files/component-pins.yaml` (+14 / -2)


## 0.3.315 — 2026-09-29

## 0.3.315

### Changes

- **portal 1.8.51** — fixes a crash in the prewarm resolve path affecting the `marketplace-detail-*` widgets and `blueprint-install-page-header`. When the RESTAction's own route had no `?extras.name`, `$n` resolved to null and `.entries[$n]` failed. An absent name now returns `found:false`; nameless compdef entries are dropped defensively. No user-facing widget was broken (all occurrences carried an empty `traceId`, confirming the prewarm path only), but error volume was ~336 per 30 minutes on 1.8.50.

- **nightly-review 0.1.17** — closes confidence issue #14: the confidence cap meant to demote `high` unless backed by two evidence items or a combined `observedCount` ≥ 2 never actually fired, because it performed arithmetic on the model's own unbounded field. Confidence now keeps its name and stops misrepresenting verification status. The Proposal CRD is not byte-identical this time: three descriptions were reworded and `evidence[].query` is marked historical and retained (removing it would silently prune the value from every stored proposal on its next write).


## 0.3.314 — 2026-09-29

## 0.3.314

### Bug fixes

**Autopilot was broken on every fresh gateway install.** `componentValues.frontend.agentgateway.enabled` carried `default: false` in `chart/values.schema.json`. Because core-provider injects schema defaults into the Installer CR spec before the platform render runs, the key was never absent when `inst.fillPath` (fill-if-absent) tried to write `true` — so the flag stayed `false`, the frontend served the bare gateway origin as `AUTOPILOT_API_BASE_URL`, and every Autopilot request failed with HTTP 405. Any install with `features.agentGateway` enabled was affected from first boot. The default is removed; existing clusters that already persisted `true` are unaffected, but the explicit override applied to env 057 remains necessary there since removing a schema default does not retract a value already written into a CR spec.

### CI

A new guard script (`check-fill-defaults.py`) and workflow (`check-fill-defaults.yaml`) are added. The check fails if any `componentValues` leaf carries a schema default that an `inst.fillPath` call also targets — the exact class of bug fixed here. It also fails if the regex matches no `fillPath` calls at all, so a stale pattern does not pass silently. `inst.forcePath` writes are correctly excluded (forcePath overwrites unconditionally, so a default beneath it is inert by design).


## 0.3.313 — 2026-09-29

## 0.3.313

### Changes

- **snowplow 1.12.15 → 1.12.16**: Adds the v7 Step 2 dark subsystem on top of the SA-serve fix from 1.12.15. The dark subsystem is default-off and process-local; enabling shadow-parity for Step-E measurement requires a separate runtime toggle. No observable change on deploy. Chart is otherwise byte-identical to 1.12.15; the pin bump is the image bump (image tag is empty, version moves via `appVersion`).

- **nightly-review 0.1.15 → 0.1.16**: Removes `evidence[].query` from the proposal contract. The model was reconstructing the query rather than recording what the service actually issued, which produced plausible but incorrect SQL in pull request output. The service now records and renders the query it actually executed.

- Both `-crd` chart halves are byte-identical to their predecessors outside `Chart.yaml` and are bumped only to keep version pairs aligned.


## 0.3.312 — 2026-09-29

## 0.3.312

### Dependencies

- **core-provider 2.13.16 → 2.13.18** (skips 2.13.17). Version 2.13.17 had a crdgen bug that emitted `default: {}` on `configurationRef`, which has a required `name` field; the API server rejected the default, wedging builder-publish. 2.13.18 carries the fix. core-provider-crds remains at 0.36.16 (no newer release available).


## 0.3.311 — 2026-09-28

## 0.3.311

### Bug fixes

- **portal 1.8.49 → 1.8.50** — closes three Blueprint Builder bugs:
  - A composition-detail node whose gate is open but which was never created no longer falsely reports "waiting for" an already-finished parent; it now reports that it was not created and, where available, surfaces the composition's `NotSynced` exception as the reason.
  - `blueprint-create` no longer fails with `split cannot be applied to: null` before core-provider has generated the kind. This defect was producing ~48 malformed-path 401s per 30 minutes on the snowplow prewarm path and was independently observed 8,459 times overnight by nightly-review.
  - CI now validates every resolved Form in test-builder-install against the released Form CRD; a null `stringSchema` caught by that check is fixed in this release.

- **frontend 1.6.71 → 1.6.72** — a Form schema with no fields and no title or description now renders as an informational message instead of "Error while rendering widget".

- **frontend-crd 1.6.72** and **portal-agents 1.8.50** are byte-identical to their predecessors outside `Chart.yaml`; they move only to keep lockstep pairs equal.

### Unchanged

core-provider 2.13.16 / core-provider-crds 0.36.16 are not touched in this release.


## 0.3.310 — 2026-09-28

## 0.3.310

### Preview gate stubs — helm-render-service 0.4.0, portal 1.8.49, frontend 1.6.71

Composer-gated workloads could not be previewed: the same gate that prevents a composition from being applied to a real cluster also blocked the render, so Blueprint Builder previews were always incomplete for gated designs.

Preview now supplies stand-ins (lookupStubs) for the lookups a gate depends on, and reports which gates those stand-ins opened, so a draft can be rendered without being applied.

The three components are pinned together in a single installer version because partial state is safe by construction — an older render service ignores lookupStubs, an older portal never forwards them, and with no report the frontend prints nothing. The feature becomes effective once all three are live, which this single reconcile delivers.

**Component pins updated in `chart/files/component-pins.yaml`:**

| Component | From | To |
|---|---|---|
| krateo-helm-render-service | 0.3.2 | 0.4.0 |
| portal / portal-agents | 1.8.48 | 1.8.49 |
| frontend / frontend-crd | 1.6.70 | 1.6.71 |

Component count unchanged at 47. core-provider remains at 2.13.16; 2.13.18 is available but held to keep this content-only bump separate from the engine bump.


## 0.3.283 — 2026-09-25

## 0.3.283

### Changes

- **nightly-review + nightly-review-crd 0.1.5 → 0.1.6**: Fixes silent pruning of `ReviewRun.status.evidence` fields (`empty`, `note`, `shape`) that were being dropped by the apiserver because the CRD schema lacked `x-kubernetes-preserve-unknown-fields`. The collector wrote these fields since 0.1.5 but they never persisted, causing verification runs to report empty results with no explanation. The app image is unchanged; only the CRD pin carries the fix.


## 0.3.282 — 2026-09-25

### nightly-review + nightly-review-crd 0.1.2 → 0.1.5

**The CRD pin must move together with the agent pin.** `Proposal.status.phase` gained a new `Refused` enum value and `ReviewRun.status.proposals` gained a `refused` counter. Neither CRD sets `x-kubernetes-preserve-unknown-fields`, so running the new agent against the old CRDs will cause the apiserver to reject the phase write and silently prune the counter.

**What was broken (0.1.2 baseline):**

- **No Proposal objects were ever created.** An empty `proposalAllowlist` was evaluated as "refuse everything", so all proposals were dropped from the result set and the entire night's output was refused notes — the opposite of what `values.yaml` documented for `dryRun + empty allowlist`.
- **One bad field discarded the whole night.** Schema validation ran over the full payload; a single invalid enum value raised and discarded every sibling proposal, making it trivial to suppress an entire review run.
- **The evidence fence was forgeable.** Evidence bodies were interpolated raw inside `<evidence>` tags, so a log line or chat message containing the closing tag could escape the quoted region and speak with the harness's authority. The tag now carries a per-run nonce derived from the review window, never from the corpus.

**What 0.1.5 delivers:**

- Refused proposals are stored in a new `Refused` phase and never published; the publishability gate moved next to the credential check (`is_publishable()`).
- Items are validated individually; only the malformed item is dropped, siblings survive.
- Evidence tags carry a per-run nonce, closing the injection path.

**Expected runtime behaviour after this bump (tonight's 02:00 run):** `PartiallyCompleted` (not `Completed`) — `kagent-sessions` returns an empty list for this service identity, which is an identity-scope design question unrelated to this release. ClickHouse and Kubernetes evidence will be present. Proposals will appear as Proposal CRs in phase `Refused` while the allowlist remains empty. Zero pull requests opened: `dryRun` is true.

Note: versions 0.1.3 and 0.1.4 are non-functional (0.1.3 was merged with a failing test suite; 0.1.4 was tagged at the same commit as 0.1.3). 0.1.5 is the first correct, green release (27 tests passing).


## 0.3.281 — 2026-09-25

## 0.3.281

### Retirement of krateo-blueprint-agent (phase 2)

`krateo-blueprint-agent` is fully removed from the component list. This is a coordinated two-part change in a single commit by design: removing the pin and adding the retired-name allowlist entry together. Without the allowlist entry, any live Installer CR that still carries `krateo-blueprint-agent` in `spec.components` (which is normal during a mid-reconcile cycle) would trigger the typo-guard in `_helpers.tpl` and abort the entire umbrella render — breaking both composition and bootstrap mode on every existing install until the CR was manually patched.

**What changed:**

- `krateo-blueprint-agent` pin removed from `chart/files/component-pins.yaml` (components 48 → 47).
- `krateo-blueprint-agent` added to `chart/files/retired-components.yaml` (retired list 4 → 5), allowing the typo-guard to pass rather than `fail` when the name appears in a live CR.
- Private-image wiring for `krateo-blueprint-agent` (`chartGate.imagePullSecrets`) removed from `_helpers.tpl`; `core-provider-agent`'s entry is kept.
- `agentgateway-policies` bumped 0.2.11 → 0.2.12: drops the `krateo-chart-gate-mcp-server` MCP route and the blueprint-agent sub-agent delegation entry. This bump was held back one release to avoid cutting the gateway path while the agent was still deployed. Against clusters already past 0.3.279 it is a no-op; policies hot-load, so no fleet bounce is required.

**After this release:** `krateo-agentiko/blueprint-agent` can be archived. Its GHCR chart and image should remain in place until every cluster has moved past this release, since older installers still resolve them.


## 0.3.280 — 2026-09-25

## 0.3.280

### Watch out

**`AUTOPILOT_PUBLISH_VIA_GIT_PROVIDER` config key removed from frontend.** The frontend chart previously accepted this key to opt out of the git-provider publish path; it is gone in 1.6.58. If any cluster has a CR that set this key to `false`, that opt-out is now silently ignored and publishing will require git-provider plus the builder-publish composition. A CR that set it `true` (the former default) or never set it needs no change.

**`autopilot-bench` must be bounced by hand.** `core-provider-agent` 0.58.0 carries `mcpBackend: true`, which rotates `gateway.mcpBackendHash` and re-rolls every installer-managed agent automatically. `autopilot-bench` is not installer-managed and will not be restarted on its own.

### Changes

- **`core-provider-agent` 0.57.0 → 0.58.0.** Updates the agent's description and a2aConfig prompt to reflect that it is now the sole blueprint author and no longer claims apply or publish capabilities. This is a prompt catch-up following `krateo-blueprint-agent`'s retirement in 0.3.279. Tool grants are unchanged. Because this pin sets `mcpBackend: true`, every installer-managed agent is re-rolled as a side effect.

- **`frontend` + `frontend-crd` 1.6.56 → 1.6.58** (1.6.57 skipped — its charts were never published due to a broken Chart.yaml in the release pipeline; pinning it would have left the component unable to reconcile). Changes across the 1.6.57–1.6.58 range:
  - Draft fixes: preview routes to the correct surface, closing a draft now discards the sandbox.
  - Every draft is linted on save.
  - Single publish path — `AUTOPILOT_PUBLISH_VIA_GIT_PROVIDER` removed (see above).
  - New `BlueprintComposer` architecture module added to the UI.
  - `frontend-crd` pin is byte-identical to 1.6.56; bumped in lockstep only.

Only `chart/files/component-pins.yaml` is modified in this release.


## 0.3.279 — 2026-09-25

## 0.3.279

### Agent fleet restructuring: core-provider-agent promoted, krateo-blueprint-agent drained

**core-provider-agent** moves from the `specialistAgents` feature gate to `coreAgents`. It now deploys on every coreAgents-only install. This also fixes a pre-existing bug: `krateo-autopilot` (a coreAgents component) listed `core-provider-agent` in its `deps:` while that component sat behind `specialistAgents`, meaning coreAgents-only clusters were running an orchestrator that depended on an author it never deployed.

**krateo-blueprint-agent** moves from `coreAgents` to `codegenAgents`, which defaults to `false`. On any cluster where `codegenAgents` is false (the default), the component controller will tear it down. It is also removed from `krateo-autopilot`'s deps list.

The pin block for `krateo-blueprint-agent` is **not** removed yet. Deleting it while the Composition and CompositionDefinition still exist would fail the unknown-name check on existing installs. Pin removal is phase 2, after those objects are gone everywhere.

**agentgateway-policies stays at 0.2.11.** Its 0.2.12 drops the blueprint-agent routes and must not land until after this drain has rolled out.

### Documentation corrections

- The auto-orchestration comments in `values.yaml` and `compositions.yaml` incorrectly stated that agent-only wiring deploys only `installer-agent`. The correct set is `installer-agent + incident-agent + core-provider-agent`. Both files are corrected.
- `specialistAgents` component count updated from 5 to 4 in `docs/configuration.md`, `values.yaml`, `values.schema.json`, `values-agent-only.yaml`, and both kind runbooks.
- `codegenAgents` is now described as LEGACY / keep false in `values.yaml` and the schema, with the draining agent named explicitly.

### Files changed

`chart/files/component-pins.yaml`, `chart/templates/compositions.yaml`, `chart/values-agent-only.yaml`, `chart/values.schema.json`, `chart/values.yaml`, `docs/configuration.md`, `docs/runbooks/kind-agent-only-profile.md`, `docs/runbooks/kind-full-profile.md`


## 0.3.278 — 2026-09-25

## 0.3.278

### nightly-review + nightly-review-crd 0.1.1 → 0.1.2

Fixes a broken A2A response parser that caused five consecutive nightly-review runs to fail with `ValueError: empty response` despite the underlying agent completing successfully. The old client read `result.message.parts` and `result.parts`; kagent's A2A executor sends neither. The correct paths are `result.status.message.parts[].text` and `result.artifact.parts[].text`, now verified against the live cluster.

Two diagnosability gaps are also closed:

- A crashed agent (carrying `failed to extract tools from the tool set "mcp_tool_set"` in `status.message`) was previously indistinguishable from a silently successful empty run — that error text is now surfaced.
- `kagent-sessions: returned 0` previously masked three distinct situations (no sessions in the window, identity isolation, or a list nested under an unchecked key); the run now records which case occurred, and an empty source is counted as degraded rather than passing.

**What to expect after this roll:** the best achievable phase tonight is `PartiallyCompleted`, not `Completed`, because kagent still returns an empty session list — this release instruments that cause but does not fix it. All proposals will be refused while `proposalAllowlist` is empty; that is intentional (the chart ships inert by design).

**Before bumping the -crd pin in future:** once DECIDED proposals are accumulating as 180-day audit records, a `-crd` bump needs to be checked against that retention promise first, as it prunes and recreates the leaf CRDs.

The `-crd` pin is byte-identical at 0.1.2; its chart was verified to be unchanged by this commit.


## 0.3.277 — 2026-09-25

## 0.3.277

### Changes

- **snowplow + snowplow-crd 1.12.12 → 1.12.13**: adds four new observability counters for RBAC sub-generation tracking (`snowplow_rbac_subgen_bumps_total`, `snowplow_rbac_subgen_subjects_tracked`, `snowplow_rbac_binding_noop_updates_total`, `snowplow_rbac_binding_semantic_noop_updates_total`). No behaviour change; existing code paths are unaffected. Two new expvar registrations run unconditionally at startup so the counters appear at `/debug/vars` even when OTLP is disabled (`OTEL_METRICS_ENABLED=false`, the default). **All-zero readings immediately after a roll are expected** — the counters need at least two distinct `rbacSubGen` values in the cache before any reading is meaningful.

- **agentgateway-policies pin comment corrected** (docs only, no component version change): the 0.2.11 pin note incorrectly stated that cited 429 timestamps could not be found in gateway logs. The correct query is `kubectl -n krateo-system logs deploy/krateo-agent-gateway --since=6h | grep "agentgateway-policies-llm" | grep "http.status=429"` — note `deploy/krateo-agent-gateway` (not the platform gateway) and field-scoped grep (`http.status=429`, not bare `429`).


## 0.3.276 — 2026-09-24

### krateo-autopilot 0.5.12 → 0.5.13

Two prompt-only fixes in `files/prompts-eng.yaml`; `values.yaml` and `values.schema.json` are byte-identical so there are no new installer CR keys.

**Delegation citation (third category).** The prompt previously split citation duty into two cases — platform facts (cite repo/path:line) and inline contracts (cite nothing). A specialist sub-agent's answer fits neither: it is prose with no path:line. Without an explicit rule the agent could re-derive an answer it had already been given. 0.5.13 names the third category: a specialist's answer cites the delegation itself and is carried through unchanged.

**LaTeX notation in plain Markdown.** The agent was emitting `$\le 25%$` mid-answer; the rail renders Markdown only, so those characters reached the screen literally. The fix replaces notation with prose. Confirmed from a recorded frame, not inferred.

Note: the commit body records that the measurement originally offered to justify the delegation-citation fix was retracted by its own author before this shipped. The underlying rule is retained on its own merits. The provider 429 that surfaced this sequence was fixed in agentgateway-policies 0.2.11 (installer 0.3.275).


## 0.3.275 — 2026-09-24

### agentgateway-policies 0.2.10 → 0.2.11 — retry backoff fix for LLM 429s

Bumps `agentgateway-policies` and sets `componentValues.agentgateway-policies.llm.retry` to `{attempts: 3, backoff: 15s}`.

**What was broken:** The retry backoff for LLM calls was 2 s. With attempts × backoff + call overhead totalling ~13 s, every retry landed inside the same rate-limit window that triggered the 429, so the policy never actually helped. A failed LLM call aborts the sub-agent's entire A2A task; autopilot then re-derives the work itself — presenting to users as "the agent ignored its specialists".

**What changed:** Backoff raised to 15 s, attempts to 3 (≈ 69 s total, within the 120 s request timeout). The chart default in 0.2.11 is already 15 s, but **the pin alone is a no-op** — the `componentValues` change is what takes effect on live installs, because the existing CR keys override the chart default.

Only `chart/files/component-pins.yaml` is modified; component count is unchanged at 48.


## 0.3.274 — 2026-09-24

### snowplow + snowplow-crd 1.12.11 → 1.12.12

Adds four diagnostic fields (`rbacSubGen`, `perPage`, `page`, `extrasHash`) to the resolved-cache metadata surface, readable via `/debug/apistage`. No key change, no serve-path behaviour change, no Put decision change, and no repair verb. Risk profile is equivalent to 1.12.10 (lower than 1.12.11).

The sole runtime cost is a hash computed once per Put, off the lock, benchmarked at ~50 Puts/s. The read path is unaffected.

The fields are the instrument needed to verify the previously reported 40.7% cache-waste figure; that number was computed on a collapsed key tuple, so the true figure may revise downward once a production capture is taken. The capture script refuses to run if the four fields are absent from the rows, preventing a silent zero from being misread as evidence the fix is unnecessary.

The `-crd` pin is byte-identical to 1.12.11 (CRD template md5 `370adc5f5ec20ada604e4f1dd3931382` unchanged); only `Chart.yaml`'s own version line differs.

Component count unchanged: 48 → 48, exactly two version-only changes.


## 0.3.273 — 2026-09-24

### krateo-autopilot 0.5.11 → 0.5.12

Autopilot was authoring widget CRs directly instead of delegating to frontend-agent, which is the designated owner of that work. The symptom was `spec/widgetData must NOT have additional properties` validation failures — autopilot lacks the `validate_manifest` tool that frontend-agent holds precisely because it is not the author.

The fix is a prompt correction in the compose path: the ownership rule that already existed for the `previewPage` scope is now enforced on the broader compose path as well. No image change (autopilot continues to run `kagent/golang-adk:0.10.1`); only `Chart.lock`, `Chart.yaml`, and `files/prompts-eng.yaml` differ (7 prompt diff lines).

**What to measure after roll:** delegations from autopilot moving off zero, not settle time. A zero-to-nonzero transition is an unambiguous signal; prior releases that targeted latency directly shifted corpus-read ratios (96.9% → 96.1% → 25.5 reads) without ever addressing the root cause.

**Baseline note:** agentgateway-policies 0.2.10 (installer 0.3.271) introduced `llm.toolHistory.truncate` enabled at 8 000 chars on all LLM routes. Any timing measurement taken before that roll is not comparable with one taken after it.

Only `chart/files/component-pins.yaml` changed (28 insertions, 1 deletion).


## 0.3.272 — 2026-09-24

### 0.3.272

Bumps **frontend** and **frontend-crd** from 1.6.55 to 1.6.56.

#### What changed in frontend 1.6.56

A second preview of the same draft would 409 on objects the first preview had already created, then tear down the resources that first preview had successfully landed — leaving the rendered view gone and the draft apparently broken. Clicking Preview twice, or the agent's routine double-preview, reliably triggered the loss.

Root cause: the pre-apply sweep deleted conflicting objects before writing, but `handleActionSet` resolves per-operation results as `{ok:false}` rather than throwing. The sweep's helper discarded that result, making a refused DELETE indistinguishable from a successful one. The existing sweep ran and was silently ignored.

1.6.56 returns the sweep's results and, on a detected 409, deletes the blocking object, confirms the delete, then retries once. A new test pins the case where the DELETE itself is refused — to ensure the fix does not introduce a second silent failure one layer down.

Scope: 2 files under `ui/src/components/Autopilot/` (`previewPageV2.ts` +93/−6, `previewPageV2.test.ts` +66/−0). No CRD, schema, or widget-kind changes. The frontend-crd pin is byte-identical to 1.6.55.

**Installer change:** `chart/files/component-pins.yaml` updated (26 insertions, 2 deletions) to reflect the new version pins.


## 0.3.271 — 2026-09-24

### agentgateway-policies 0.2.10

Pins agentgateway-policies to 0.2.10 and exposes the `llm.toolHistory.truncate` setting in `values.schema.json` and `component-pins.yaml`. This allows operators to configure tool-history truncation behaviour for LLM interactions via the installer chart.


## 0.3.270 — 2026-09-24

### krateo-autopilot 0.5.10 → 0.5.11

Two changes bundled in this pin bump.

**Citation duty fix (#135).** The autopilot agent was issuing runaway `search_repo` calls for
terms already present verbatim in the prompt — it was hunting for a citable source for facts
the prompt itself supplies. 0.5.11 adds an explicit rule: a contract stated in the prompt is
cited as nothing, because the prompt *is* the source. `repo/path:line` citations are reserved
for facts retrieved by reading a file. This is the first attempt with a measured mechanism
behind it (prior bumps 0.5.9 and 0.5.10 restated the contract more emphatically; neither
moved the corpus-call ratio).

**Dead compaction setting removed (#134).** The autopilot chart was emitting
`spec.declarative.context.compaction`, a field the `runtime: go` backend does not implement.
This caused the `agents.kagent.dev/autopilot` Agent CR to carry `UnsupportedFeatures=True`
since 2026-08-24. The field is now removed (368 → 362 lines in the rendered chart). The
`UnsupportedFeatures` condition on `agents.kagent.dev/autopilot` should clear after the roll;
it will **not** clear on `incident-agent`, `autopilot-bench`, or `incident-agent-bench` — all
three carry the same dead setting in their own charts and are not touched here.

**Correction of record.** The "roughly one turn in three never terminates" figure cited in
agentgateway-policies 0.2.8 and carried into the 0.3.269 pin comment was inflated by a
harness bug (a shared Chromium profile produced unauthenticated-browser failures that were
counted as agent failures). The clean serial baseline is 12/12 runs completing with zero
errors. The corpus grind is real; the rate was not.

**Verification marker.** The string `AND THEY NEED NO CITATION` appears exactly once in the
pulled 0.5.11 chart and zero times in 0.5.10. The chart carries no image tag change
(autopilot continues to run `kagent/golang-adk:0.10.1`).


## 0.3.269 — 2026-09-23

### agentgateway-policies 0.2.7 → 0.2.8

Adds a turn-budget policy template (`templates/policy-llm-turn-budget.yaml`) gated behind `.Values.llm.turnBudget.enabled`, which **ships `false`**. Rendered output at default values is identical to 0.2.7 — no behaviour change on upgrade.

When enabled, the policy clamps `tool_choice` to `"none"` once an agent turn exceeds the configured iteration count, forcing the model to return a final answer rather than continuing to loop. A rate-limit (429) was considered and rejected: a 429 is retried by `llm.retry`, producing no output at all, which is worse than the existing behaviour.

**Do not set `llm.turnBudget.enabled: true` without running the probe first.** CEL expressions that reference a missing body field fail silently and report `Accepted=True`, making a misconfigured policy indistinguishable from a working one. The required sequence: layer `examples/turn-budget-probe/values.yaml`, run one agent turn, and read `probe_msgcount`. A rising value across the turn means the root is correct and the feature can be enabled; an empty value means the body-root field name differs from what the chart expects.


## 0.3.268 — 2026-09-23

### krateo-autopilot 0.5.9 → 0.5.10

Fixes the corpus-loop regression introduced in 0.5.9. The 0.5.9 prompt correctly diagnosed that the agent was re-deriving Krateo's own API contracts instead of using them directly, but its remedy (more worked examples) made no difference because the root cause was a prompt self-contradiction: a blanket "verify before you assert" directive appeared ~70 lines before the compose contract, causing the agent to treat the contract as a claim to be verified by grepping the corpus rather than as a normative directive to follow.

The result was a bimodal failure mode — roughly one run in three entered a corpus loop and never exited, leaving the user with no output for the entire turn (one observed instance was still issuing `search_repo` at 900 s, 56 calls in). 96.9% of tool calls (248/256) were `read_repo_file` against the repo corpus.

0.5.10 fixes this with a scope carve-out: the compose verbs, Table `dataSource` shape, `${ }` wrapper, and quantity helpers are now marked `NORMATIVE HERE` so the agent treats them as contracts rather than claims awaiting verification. The "verify before you assert" rule for platform facts is unchanged.

This is a prompt-only change. Only `Chart.yaml`, `Chart.lock` (timestamp), and `files/prompts-eng.yaml` differ; no image tag moves (`ghcr.io/kagent-dev/kagent/golang-adk:0.10.1` is unchanged). krateo-autopilot is not in the `mcpBackend` set, so `$mcpHash` does not move and no fleet re-roll is triggered.


## 0.3.267 — 2026-09-23

## 0.3.267

### Changes

- **snowplow + snowplow-crd 1.12.10 → 1.12.11** (`chart/files/component-pins.yaml`): pins the divergence-detection (deliverable B) build. On a confirmed divergence between the informer store and its authoritative snapshot, snowplow now fires a targeted relist for the affected GVR. The relist is globally serialised (one in flight across all GVRs), gated by an alarmable breaker, and exposes `store_repairs_pending` and `store_repair_queue_age_seconds` for observability.

  **Reading note**: check `store_verifications_total` and `objects_verified_total` first — if both are zero, every divergence counter below them means "did not look", not "looked and found nothing".

  **Scope constraint**: the divergence check compares the store against the most recently received snapshot, not against the apiserver directly. A stale cacher means store and snapshot agree even with the defect active; issue #237's root cause remains open. This release arms detection for other candidate loss classes, not the stale-cacher candidate.

  During a relist the affected GVR becomes non-servable for a short period; calls fall through to the apiserver rather than being served from the cache. This is a latency excursion, not an outage.

  The `-crd` pin is byte-identical at 1.12.11 (CRD templates md5 `370adc5f5ec20ada604e4f1dd3931382`). Component count unchanged: 48.


## 0.3.266 — 2026-09-23

## 0.3.266

### Changes

- **frontend + frontend-crd 1.6.53 → 1.6.55** (skips 1.6.54 deliberately): fixes a misleading caption in the live preview component. The caption previously told users to close a drawer to remove permissions; when the composer embeds the preview inline there is no drawer, making the instruction wrong. 1.6.55 adds a separate caption constant for the inline surface and lets `PreviewContent` accept a caption override. Change is presentation-only (4 files under `ui/src/components/Autopilot/` and `ui/src/pages/PageComposer/`); no CRD, schema, or widget-kind changes.

> **Note on 1.6.54**: that tag is a byte-identical re-release of 1.6.53 (same commit `d9438b7c`) caused by a `gh pr merge` i/o timeout being misread as success. It must not be deployed. 1.6.55 (`bfb8e30f`) is the correct release carrying the fix.

Only `chart/files/component-pins.yaml` is touched (version strings for `frontend` and `frontend-crd`). No other components roll; `$mcpHash` is unchanged.


## 0.3.265 — 2026-09-23

## 0.3.265

### Changes

- **bump(autopilot): krateo-autopilot 0.5.8 → 0.5.9** — prompt-only update; no image change. The agent was spending ~30 extra tool calls per run re-discovering three contracts it was never told: the `composeBind` directive shape, `quantity.jq` function signatures, and the `dataSource` rows-of-typed-cells cell contract. 0.5.9 states all three explicitly in the prompt, removing that rediscovery as the measured source of run-length variance and incomplete-directive outputs.

  **Verify by the field, not the ConfigMap.** The prompt reaches the pod via the agent's config secret. Check `.spec.template.metadata.annotations."kagent.dev/config-hash"` on `deploy/autopilot` — it should move from `13541428634643632331`. If it does not move, the pod has not taken the new prompt.

  `KRATEO_ROLL_GUARD` should remain `07410cf88ec2a37e` — only the autopilot pod re-rolls, not the 16-agent fleet.


## 0.3.264 — 2026-09-23

### snowplow + snowplow-crd 1.12.9 → 1.12.10

Pins `snowplow` and `snowplow-crd` to 1.12.10 in `chart/files/component-pins.yaml`. Observability-only changes; no serve-path behaviour change.

**What 1.12.10 adds:**
- `GET /debug/store?gvr=&namespace=&name=` (behind the existing `/debug/*` JWT gate) — reports the informer store's view of one object (resourceVersion, uid, last-seen, sha256). Intended as a layer discriminator when investigating cache staleness, not an automated detector.
- Per-GVR reflector-path attribution at warn level on transition only (~204 lines at boot, then silent).

The `snowplow-crd` bump is a lockstep version-line-only change; CRD templates are byte-identical to 1.12.9.

Divergence detection and repair (deliverable B, tagged 1.12.11) is deliberately excluded from this release; it will ship separately once the live environment is quiet.


## 0.3.263 — 2026-09-23

### 0.3.263

Bumps frontend + frontend-crd from 1.6.52 to 1.6.53.

**Fix:** when an AI agent authored a data-backed widget, the bind step was silently dropped. Building such a widget requires two compose proposals — first create the Table, then bind it to its RESTAction — but the host was applying at most one proposal per reply. The second directive was discarded with no chip, no error, and no signal back to the agent.

The one-proposal cap existed to prevent double-navigation (two `navigate` verbs would flash screen A then land on B, leaving the displayed chip mismatched). That constraint was correct but too broad: `compose` verbs edit the held draft and navigate nothing, so the cap did not need to apply to them. 1.6.53 runs compose proposals as an ordered sequence, awaited one at a time (necessary because a bind references the widget the preceding create just made); all other verbs keep the single-action rule, and the two-navigate case is covered by a new test.

frontend-crd is byte-identical; the chart diff is `Chart.yaml` only (appVersion). One pod bounces on upgrade; the roll-guard does not move.


## 0.3.262 — 2026-09-23

## 0.3.262

### Changes

- **portal + portal-agents 1.8.39 → 1.8.40** — content-only update to the portal builder page; no structural change, no CRD change, zero objects added or removed.

  Two copy defects fixed on the rendered page: the header and the draft list section now use the same label (previously named two different things for the same set of objects), and the draft lifecycle descriptions were rewritten in terms of what the user can do rather than internal implementation vocabulary.

  **Cache note:** if `/portal-builder` still shows the old text after this lands, the resolved-body cache has not been evicted. Annotate `krateo.io/cache-poke` on `card.your-drafts` rather than re-rolling or concluding the deploy failed — this same scenario occurred with the 1.8.36 page header and was confirmed as a cache issue.


## 0.3.261 — 2026-09-23

## 0.3.261

### Changes

**repo-mcp-server bumped 0.1.4 → 0.1.5** — fixes stale version pins served to agents.

The MCP server was reading the installed-versions ConfigMap once at pod startup and caching the result for the pod's entire lifetime. Any component upgrade that happened while the pod kept running was invisible to agents: they would query for a symbol that shipped in the newer version, be told it did not exist, and correctly decline to use it — producing behaviour that looked like an agent error but was caused by a confidently wrong answer from the server.

0.1.5 re-reads the pins on a 300-second TTL through the single fetch path all queries share, fail-open. The bump alone corrects the current instance (pod recreate re-reads the ConfigMap); the TTL prevents the next occurrence (a component upgraded while the same pod runs).

**Note:** `KRATEO_PIN_REFRESH_SECONDS` is mentioned in documentation as a tuning knob but is not present in the chart's Deployment template or `values.yaml`. The 300 s interval is an in-image default; changing it requires a new image, not a Helm value.

**Roll scope:** `repo-mcp-server` is `mcpBackend: true`, so the roll-guard hash changes and all 16 agents re-roll — the same blast radius as 0.3.256, not the quieter single-pod rolls of the releases in between. Plan accordingly if a demo or recording session is active.

**Verification step:** after the pod restarts, confirm it is reading current pins:
```
kubectl logs -n krateo-system deploy/repo-mcp-server | grep "runtime pin"
```
Output must show the current frontend version, not a stale one.

**Files changed:** `chart/files/component-pins.yaml` (33 lines added, 1 deleted).


## 0.3.260 — 2026-09-23

## 0.3.260

### Bug Fix: Agent places stale widgets instead of creating new ones

Bumps frontend to 1.6.52, frontend-crd to 1.6.52 (lockstep, byte-identical), and krateo-autopilot to 0.5.8.

**The problem:** When asked to build a new widget (e.g. "a table of pods with their CPU requests"), the agent would search the cluster for an existing widget whose name resembled the request. If a same-named leftover from a previous session existed in the preview sandbox, the agent would place that stale object and bind it to a RESTAction nobody requested. The page rendered nothing; every status signal reported success.

**frontend 1.6.52:** The widget placement check previously included the preview sandbox (a scratch space shared across all in-flight drafts) in its existence lookup. It now restricts that lookup to the authoring namespace only. Widgets belonging to the current draft remain placeable; other drafts' leftovers are refused.

**krateo-autopilot 0.5.8:** Replaces an existence test with an intent test. A *described* widget ("a table of pods with their CPU requests") is always created; only an explicitly *named* widget ("add the fleet-card") is placed. The prompt instruction to go looking for a widget by name is removed. Existence is a property of accumulated cluster debris; intent is a property of the request.

### Blast radius

Two pods restart: the frontend deployment and the autopilot deployment. The krateo-autopilot chart is not in the `mcpBackend` set, so the roll-guard hash does not change and no fleet-wide re-roll occurs.

### Verification

- Check `deploy/autopilot` — `kagent.dev/config-hash` must advance from its 0.3.259 value.
- Portal footer should read `build 1.6.52 · <sha>`.
- Confirm the agent creates rather than places a look-alike by issuing a describe-style widget request in a namespace that contains an identically named leftover.


## 0.3.259 — 2026-09-23

## 0.3.259

### Fixes

**Regression fix: agent widget placement timed out after 0.3.258**

Every `composeAdd` call from the autopilot agent failed with "no page composer is open to apply this" — a misleading error, since the composer was open and working. The root cause: the validation introduced in frontend 1.6.50 (to prevent placing non-existent widgets) enumerated all widgets in both namespaces on every placement check. On a real cluster (~882 widget CRs) this took ~7100ms against a 4000ms deadline, causing a guaranteed timeout. The error message blamed the wrong component.

frontend 1.6.51 fixes this by fetching a single widget by name instead of listing all of them: 111ms when the widget exists, 58ms when it does not. This also improves correctness — a 404 now cleanly distinguishes "widget does not exist" from "you cannot read it" (403), which a listing cannot do.

**Card header action no longer overprints the card body**

The "Ask Autopilot" / "Investigate with Autopilot" button on Cards was rendering over the card body content (caught by extracting a frame from a screen recording). Layout is now title-aligned rather than panel-centred. The `alert-detail` card's action button moves position as a result.

### Details

- Only the frontend pod rolls; no RBAC changes, no CRD changes, no `mcpBackend` changes.
- `frontend-crd` is byte-identical to 1.6.50 (all 44 templates verified); the version pin moves in lockstep only.
- Verify by checking the portal footer: it should read `build 1.6.51 · <sha>`.


## 0.3.258 — 2026-09-22

## 0.3.258

### Dependency bumps

- **frontend 1.6.49 → 1.6.50** — adds two new composer operations: `addWidget` and `bindData`.
- **frontend-crd** — lockstep bump only; all 44 templates byte-identical to previous release.
- **krateo-autopilot 0.5.6 → 0.5.7** — prompt-only update; extends `portal-protocol` to expose the `composeAdd` (with `kind`) and `composeBind` verbs so the agent knows these operations exist.

### What changed and why

These two pins are one logical change. The agent previously had no verb for "create a Table widget" — `composeAdd` offered only "create a CONTAINER" or "place an EXISTING widget". Lacking the right verb, the agent improvised (e.g. placing `tables/pod-sizing`, a widget that did not exist) and reported success. Frontend 1.6.50 adds the missing operations; autopilot 0.5.7 adds them to the agent's prompt so it can reach them.

Deploy both or neither. Deploying only the frontend leaves the agent unaware of the new ops. Deploying only the agent gives the prompt verbs that the portal will refuse.

This is the root cause addressed by the validation fix shipped in 1.6.49 (#355). That fix made invalid input explicit; this pair removes the reason the invalid input was generated.

### Blast radius

Only two pods roll: **frontend** and **krateo-autopilot**. The `$mcpHash` roll-guard does not move (autopilot is not in the `mcpBackend` set), so kagent, repo-mcp-server, config-refs-mcp-server, clickhouse-mcp-server, core-provider-agent, k8s-agent, and helm sub-agents are unaffected.

### Verification

```
# Portal footer must read "build 1.6.50 · <sha>"
# deploy/autopilot annotation kagent.dev/config-hash must change value
# grep -c composeBind cm/krateo-prompts-eng | expect >= 1
```

The behavioural check (agent now creates a Table rather than inventing one) requires a browser session.


## 0.3.257 — 2026-09-22

### 0.3.257

Pins `frontend` from 1.6.48 to 1.6.49. One file changed (`chart/files/component-pins.yaml`); blast radius is the frontend pod only — no RBAC, no CRD changes, no fleet re-roll.

#### Bug fixes (frontend 1.6.49)

- **Widget dropped into a container was invisible.** `defaultExpandAll` is evaluated once at mount, so any widget added after initial render landed inside a collapsed subtree that antd never drew. The widget existed in the draft and the publish set but had no reachable Data, Move, or Remove action because its row was never rendered. (#354)

- **Agent could publish a dangling widget reference.** The agent could write a `resourcesRef` pointing to a widget that did not exist on the cluster, report success, and publish cleanly with no error. The result rendered as a hole on the page. The reference is now validated at the authoring boundary. (#355)

`frontend-crd` is byte-identical to 1.6.48 (all 44 templates verified); it is pinned in lockstep only.

**Verify:** the portal footer should read "build 1.6.49 · \<sha\>", and a widget dropped into a container should appear in the object tree immediately rather than hidden.


## 0.3.256 — 2026-09-22

## 0.3.256

### repo-mcp-server 0.1.3 → 0.1.4 (silent stale corpus, now fixed)

**Every AI agent in the fleet was grounding on an outdated component version list.** `repo-mcp-server` reads `cm/krateo-installed-versions` at startup to override its build-time pins, but the chart never granted the app's ServiceAccount permission to do so. The 403 was swallowed silently (logged at debug), the stale build-time pins were served instead, and nothing surfaced the gap: healthy pod, correct ConfigMap, quiet logs, wrong answers.

Observed impact: `frontend-agent`, asked to build a page referencing a snowplow widget, found only unrelated widgets and produced no output. Two earlier prompt fixes had no effect because it was never a prompt problem.

0.1.4 adds `templates/rbac.yaml`:
- `Role/repo-mcp-server-installed-versions` — `configmaps`, verb `get`, scoped to `resourceNames: [krateo-installed-versions]` only
- `RoleBinding` → `ServiceAccount/repo-mcp-server`

It also promotes the access denial from `debug` to a named `WARNING` and makes the startup banner report the actual versions being served, so a recurrence is visible rather than silent.

**After rolling this release, verify both:**
```
kubectl auth can-i get configmaps -n krateo-system \
  --as=system:serviceaccount:krateo-system:repo-mcp-server   # expect: yes
kubectl exec deploy/repo-mcp-server -- ls -d /tmp/krateo-repos/*/*/  # expect: frontend-1.6.48
```
The corpus re-fetches on a new pod; the version bump recreates it automatically. If paths still show the old version, bounce the deployment manually.

**Blast radius: all 16 agents re-roll** (`repo-mcp-server` is `mcpBackend: true`, so the roll-guard hash moves fleet-wide). Clear bench/recordings before applying.

### frontend 1.6.46 → 1.6.48

Two composer bugs found by driving the UI:

- **RESTAction picker populated but displayed nothing** — rows resolved their plural through the generated widget table; RESTAction belongs to snowplow, so every row was silently dropped. Fixed in #352.
- **14 of 44 widget kinds could not be dropped** — a required field of array type was counted as missing even when untouched, causing drop refusal with an unresolvable validation message. Table and all four chart kinds were among the blocked kinds, preventing any Table-based page. Fixed in #353.

`frontend-crd` chart is byte-identical to the previous release (all 44 templates verified); version bump is lockstep only.


## 0.3.255 — 2026-09-22

## 0.3.255

Single commit: four component-pin bumps in `chart/files/component-pins.yaml`.

### Component updates

**frontend 1.6.46** — fixes the Data action introduced in 1.6.45. The modal never opened: clicking the button set state but showed nothing, with no error or console output. Root cause was a null-guard that checked `draftNamespace(files)`, which deliberately returns null for page drafts (their namespace is templated), so the guard blocked the modal for exactly the drafts it was built for.

**frontend-crd 1.6.46** — byte-identical to 1.6.45 across all 44 CRD templates; bumped only to keep the pair in step.

**portal 1.8.39** — fixes three defects in `/portal-builder`, none of which had ever worked:
- `title` and `description` fields were declared on widgets but the CRD schema (`tables.widgets.templates.krateo.io`) does not include them and has `x-kubernetes-preserve-unknown-fields: false`, so the apiserver silently pruned both — causing the drafts section to render as a bare grid.
- `rowNavigateTo` pointed at `?resume={slug}`, which nothing consumes.
- The primary action was "Ask Autopilot", which fails closed when Autopilot is disabled.

Net object count: 472 → 476 (3 deleted, 7 added). None of the 7 added names reuse any of the 3 deleted names, so the Snowplow resolved-body cache evicts correctly on roll-forward.

> **Rollback note:** going back to portal 1.8.38 re-creates three objects under their old names — the case the cache does not evict. If you roll back, manually annotate `flex.page-portal-builder` with `krateo.io/cache-poke` to force eviction.

**Agent pins** (riding from #301): krateo-autopilot 0.5.5 → 0.5.6, alert-troubleshooter 0.2.44, clickstack-agent 3.1.6, incident-agent 0.2.1, installer-agent 0.3.2 — all drop the unbounded `k8s_get_events` tool. None are `mcpBackend`, so the roll-guard hash does not move; only the five agent pods bounce, not the full fleet of sixteen.

### Operational notes

- Expect a brief partial render of `/portal-builder` while the controller prunes before re-rendering. Self-heals.
- This closes a two-version gap (cluster was on 0.3.253 at time of merge).


## 0.3.254 — 2026-09-22

### 0.3.254

#### Changes

- **agents**: removed the unbounded `k8s_get_events` tool across all agents in the fleet (`chart/files/component-pins.yaml`)


## 0.3.253 — 2026-09-22

### frontend 1.6.43 → 1.6.45 (two releases)

- **Bind-data now accepts expressions.** The column form previously blocked pipes, functions, and arithmetic in bind-data fields. The guard is now containment-only (an expression may not escape its interpolation parentheses); validation errors are surfaced by the server through the existing widget error UI.
- **apiRef, widgetDataTemplate, and resourcesRefsTemplate are now exposed in the composer for every widget.** All 44 widget CRDs already declared these fields; the composer was not exposing them, making multi-source joins appear impossible without the agent.
- A new `/list?category=actions` call is made by the frontend after this roll. It uses the same snowplow endpoint already called for widgets, under the caller's own RBAC — no new permissions or services required.
- The `frontend-crd` pin advances to 1.6.45 (ninth consecutive byte-identical CRD bump); no template changes, Chart.yaml only.

**Verify:** expect `ghcr.io/krateo-platformops/frontend:1.6.45` on `deploy/frontend`, pod Ready, 0 restarts.


## 0.3.252 — 2026-09-22

### krateo-autopilot 0.5.4 → 0.5.5

Fixes a factually wrong orchestrator prompt. The 0.5.4 prompt stated that `frontend-agent` *delegates* new RESTAction authorship to `snowplow-agent` — measured on a live cluster this is false: `frontend-agent` self-authors, and `snowplow-agent` never takes a turn on that path. An orchestrator reasoning from the old wording assumed the specialist's review was implicit in any RESTAction produced by `frontend-agent`; it is not.

The corrected prompt in 0.5.5 records the permission, the measurement, and the operative instruction: do not treat the delegation as a guarantee.

This is the final piece of a three-part fix. `snowplow-agent` 1.2.2 (0.3.248) and `frontend-agent` 1.5.2 (0.3.249) addressed the authoring side; this closes the orchestrator's outdated description.

**Blast radius:** one pod. `krateo-autopilot` is not an `mcpBackend`, so the roll-guard hash does not move and the agent fleet does not re-roll.

**Verify after roll:** the annotation `kagent.dev/config-hash` on `deploy/autopilot` must advance, and the string "it often does not" must appear in the mounted config secret — the prompts ConfigMap alone is not sufficient proof.


## 0.3.251 — 2026-09-22

## 0.3.251

### core-provider engine 2.13.14 → 2.13.15

Corrects a wrong pin introduced in 0.3.250. `2.13.14` contained only docs and dependabot changes; the two fixes it was assumed to carry exist only in `2.13.15`.

**What was broken:**

- **RBAC name collision** — generated Role/RoleBinding were named after the helm release, matching `{{ include "chart.fullname" . }}` whenever the composition name contained the chart name. The chart's own RBAC overwrote the generated permissions (Role is installed before CronJob in helm's order), leaving the composition permanently `Ready=False` with a `forbidden` error on its ServiceAccount.

- **Missing Ready condition on first-reconcile failure** — a CompositionDefinition that fails its first reconcile emitted no `Ready` condition at all, making it invisible to anything filtering `Ready == False` and indistinguishable from a component still starting up.

The two fixes interact: the RBAC collision prevented chart convergence, and the old incomplete-create recovery path used `Observe` to check whether the helm release existed — but `Observe` also runs drift detection and errors when the chart cannot converge, so recovery read that as an indeterminate result and refused permanently. A chart that could not converge was exactly the chart recovery could not rescue. `2.13.15` fixes both.

`core-provider-crds` stays at `0.36.16`; `charts/core-provider-crds:2.13.15` is absent from the registry by design (the CRD chart publishes on its own version line).

One file changed: `chart/Chart.yaml`.


## 0.3.250 — 2026-09-22

### 0.3.250

Component pin bumps in `chart/files/component-pins.yaml`:

- **autopilot** 0.5.3 → 0.5.4 (+ CRDs)
- **alert-troubleshooter** 0.2.42 → 0.2.43 (+ CRDs)
- **repo-mcp-server** 0.1.2 → 0.1.3
- **core-provider engine** subchart 2.13.13 → 2.13.14


## 0.3.249 — 2026-09-22

### frontend-agent 1.5.1 → 1.5.2

Bumps the `frontend-agent` pin in `chart/files/component-pins.yaml`.

The 1.5.1 prompt lacked an explicit rule against hand-writing resource thresholds, so
`frontend-agent` was authoring `RESTAction` filters with an invented threshold (`usage <
request`) instead of delegating to the module. Despite the delegation contract being
documented in three places (the frontend-agent prompt, the portal protocol, and the
orchestrator message), nothing in the execution path *required* the hop — snowplow-agent
never took a turn. 1.5.2 adds the rule directly to the agent that actually runs the
RESTAction authoring path, making it effective whether or not delegation fires.

**Operator note — verify by the config hash, not the ConfigMap.** The prompt reaches the
running pod through the agent's config Secret, not the prompts ConfigMap. After the roll,
confirm both of these move:
- `.spec.template.metadata.annotations.kagent.dev/config-hash` on `deploy/frontend-agent`
  (was `3492187988851374085` before this roll)
- The marker count for `USE THE WHOLE MODULE` in `secret/frontend-agent config.json`
  (was `0`)

**Expect a ~90 s prune window** where `kubectl get frontendagents` returns nothing. The
platform re-renders before the new CRD version is served; core-provider then prunes the
old version. It recovers automatically on the next cdc pass once deps are Ready.

**Pre-existing condition (not introduced here):** the umbrella installer CR is
`Ready=False:Unavailable` because `nightlyreviews/nightly-review` lacks RBAC to get
`cronjobs` or `serviceaccounts` (core-provider#130). Five `builderpublishes` and one
orphan `compositiondefinition` are also not Ready. None of this is caused or changed by
this bump.


## 0.3.248 — 2026-09-22

## 0.3.248

### Changes

- **snowplow-agent 1.2.1 → 1.2.2** — fixes an overprovisioning analysis defect where the agent hand-wrote a threshold for pod verdicts instead of using the `provisioning_verdict` and `utilization_pct` helpers from the `quantity` module. The incorrect predicate ("uses less than it reserved") flagged 75 of 91 pods as overprovisioned where the module-based verdict flags 54, and the threshold was not reproducible. The fix enforces use of the full module (`utilization_pct`, `provisioning_verdict`, `health`/`normalize_health`/`usage_health`) so that policy thresholds live in one place and two prompts cannot disagree about what "overprovisioned" means. The prompt text is the only rendered change; the Agent CR is byte-identical between the two chart versions.

> **Note:** The snowplow ≥ 1.12.9 floor established in 1.2.1 still applies. Rollback of snowplow below 1.12.9 while this agent is deployed is not supported, as `sum_quantities`, `utilization_pct`, and `provisioning_verdict` all require that version.


## 0.3.247 — 2026-09-22

## 0.3.247

### Component bumps

- **nightly-review 0.1.1** — fixes a broken 0.1.0 release: charts shipped without `values.schema.json`, causing `core-provider` to fail with `error getting spec schema: open nightly-review-crds/values.schema.json: file does not exist`. Both CompositionDefinitions were wedged with no `Ready` condition at all (not `Ready=False`), making them invisible to health checks that filter on `Ready == False`.
- **frontend 1.6.43** — the portal was rejecting Cards that the cluster CRDs accepted. `allowedResources` was present in six container CRDs generated by the template but absent from the co-located ajv schemas used for portal-side validation, producing `must NOT have additional properties` errors and silently falling back to source-only preview. A CI drift gate has been added to prevent the two halves diverging again.
- **frontend-crd** pin updated alongside frontend. The CRD files changed in byte count but carry zero semantic differences (key reordering only, 38 byte-identical, 6 key-order-only, no additions or removals). The pin caveat from 1.6.37 — "move as a pair the first time templates actually change" — is now clarified: the trigger is a semantic change, not a changed file.

One file changed: `chart/files/component-pins.yaml` (27 insertions, 4 deletions).


## 0.3.246 — 2026-09-22

## 0.3.246

### nightly-review component pins added (ships inert)

Two new component pins — `nightly-review` and `nightly-review-crds` — are wired into `chart/files/component-pins.yaml`. The component reads platform telemetry and agent conversation history once a night and **proposes** changes (alerts, widgets, agent prompts, gateway policies, documentation) as pull-request-ready Proposal objects. It applies nothing: the agent it consults has no write tool, so a prompt injection in the corpus can produce a refused proposal, never a commit.

**It is inert by default.** The chart ships with `dryRun: true` and an empty `proposalAllowlist`. Installing it causes the platform to be reviewed and Proposal objects to be written, but no repository is touched until two explicit switches are thrown.

### portal bumped to 1.8.38

Portal gains a `/reviews` page (RESTAction, Table, PageHeader, page root) that renders nightly-review Proposal output. Both API reads carry `continueOnError`, so a cluster without the `review.krateo.io` CRDs shows an empty table rather than a broken page — portal and nightly-review can be installed in either order.

### componentValues schema extended

`chart/values.schema.json` gains 180 lines of typed schema for `nightly-review` configuration. The schema is `additionalProperties: false` (consistent with all 38 other typed component blocks), and **no leaf carries a `default`** — defaults in this position are applied into the live composition spec as silent overrides by core-provider.


## 0.3.245 — 2026-09-22

## 0.3.245

### Component bumps

- **frontend 1.6.41 → 1.6.42** (+ frontend-crd, unchanged): fixes a race condition between concurrent preview applies introduced in 1.6.40. The apply sequence deletes existing objects then re-creates them; if two applies ran simultaneously, the second sweep could race ahead of the first re-create, producing a `409 Already Exists` conflict. The failed apply was silently rolled back, causing the "Rendered (live)" tab to disappear until a subsequent successful apply restored it. Because the tab eventually recovered on its own, the defect appeared as sluggishness rather than an error. 1.6.42 serialises applies so only one runs at a time.

Single file changed: `chart/files/component-pins.yaml`.


## 0.3.244 — 2026-09-22

## 0.3.244

### Changes

- Bump `frontend` and `frontend-crd` from 1.6.40 to 1.6.41.

  This is the second half of a two-part fix for a rendered pane showing stale (zero-row) data after an apply. 1.6.40 made the preview sandbox follow the draft; 1.6.41 makes the rendered pane refetch when the sandbox content changes. The root cause: a mounted pane whose URL never changed had no trigger to refetch, so the widget query cache was never invalidated regardless of stale time. The fix reuses the existing widget-query invalidation that write actions already perform (`useHandleActions`). Neither half alone is sufficient; both are required for the pane to show correct data after apply.


## 0.3.243 — 2026-09-22

## 0.3.243

### Changes

- bump `frontend` and `frontend-crd` from 1.6.39 to 1.6.40 — fixes a bug where the preview sandbox was only populated once (at draft seed time) and never updated on subsequent edits, causing the "Rendered (live)" surface to silently display stale content while the canvas and publish set reflected the current state.


## 0.3.242 — 2026-09-21

## 0.3.242

### Dependency bumps

- **frontend** 1.6.38 → 1.6.39
- **frontend-crd** 1.6.38 → 1.6.39 (no schema changes)
- **portal** 1.8.36 → 1.8.37
- **portal-agents** 1.8.36 → 1.8.37
- **snowplow** 1.12.7 → 1.12.9 (skips 1.12.8, which is fully included in 1.12.9)
- **snowplow-crd** 1.12.7 → 1.12.9 (no schema changes)
- **snowplow-agent** 1.2.0 → 1.2.1

All seven pins move together; the set is not decomposable — see notes below before rolling back.

### What changed in each component

**snowplow 1.12.9** (includes 1.12.8 fixes):
- Informer gate: stops registering cache reflectors for resources whose discovery verbs lack `list+watch` (e.g. `metrics.k8s.io` pods/nodes). Previously the reflector would LIST successfully then fail WATCH forever, accumulating dirty-marks with zero evictions. Verify via eviction and fallthrough counters after the roll — the log line for this fix sits below the default warn floor.
- CA-bundle install for token-auth endpoints: fixes `x509: certificate signed by unknown authority` on non-GET API steps against snowplow's own ServiceAccount endpoint.

**snowplow-agent 1.2.1** (prompt-only change, no image change):
- Teaches the agent to use `include "quantity"` from the snowplow jq library instead of hand-rolling Kubernetes quantity parsing. This module only exists from snowplow ≥ 1.12.9; the agent cannot be used against an older snowplow.

**portal 1.8.37**:
- Removes four CRs (`author-widget-card`, `compose-page-card`, `author-widget`, `compose-page`) and updates `flex.page-portal-builder` in place.
- Requires frontend ≥ 1.6.36 (the `/list` switch for the composer palette lands there). Rolling portal back to 1.8.36 without also rolling frontend below 1.6.36 will silently empty the composer palette.

**frontend 1.6.39**: chart and image bump only; no upstream detail in this log range.

### After the roll

Verify the running snowplow-agent picked up the prompt change by checking `.spec.template.metadata.annotations.kagent.dev/config-hash` on `deploy/snowplow-agent`. The hash before this roll is `12276131171719429138`. If it has not moved, bounce the pod — a ConfigMap update alone is not sufficient evidence the agent reloaded its config.

### Rollback warning

**Treat frontend + portal as one rollback unit.** Rolling portal back to 1.8.36 recreates the four deleted CRs under identical names — a delete-then-recreate-same-name pattern that snowplow's resolved-widget-body cache does not evict automatically. If you roll back, annotate `krateo.io/cache-poke` on `flex/page-portal-builder` to force eviction.

Snowplow can be rolled back independently of frontend and portal.


## 0.3.241 — 2026-09-21

## 0.3.241

### Frontend

Bumps `frontend` and `frontend-crd` from 1.6.37 to 1.6.38. This is a UI-only update (composer drag-and-drop legibility); no CRD changes, no schema changes.

Three visual defects in the Page Composer are fixed:

- **Drag chip** was drawn at the grab offset on top of the label it was hovering, making the dragged widget's name unreadable. The chip is now opaque, elevated, and offset clear of the pointer.
- **Palette labels** truncated mid-word (e.g. `"ButtonGrou"/"p"`) because the plural count badge took priority at the measured column width. Plural counts now appear only on instance rows; kind rows show the full kind name with the count moved to the tooltip.
- **Object count badge** rendered red on every open because `antd`'s `isPresetColor` does not recognise `color='default'` as a preset, causing it to fall through to the error tone. Fixed to use a recognised preset.


## 0.3.240 — 2026-09-21

## 0.3.240

### Changes

- **frontend + frontend-crd: 1.6.33 → 1.6.37** (`chart/files/component-pins.yaml`). Four frontend releases were tagged and published but never pinned here; this bump closes the divergence between git and the live cluster.

### What the four frontend releases ship

**1.6.34** — fixes two composer defects: a container locked to the first widget dropped into it (silently refusing subsequent drops), and a deleted widget that persisted in the draft and was emitted in the change request despite the author having removed it.

**1.6.35** — the Files tab shows the live draft and edits are undoable. Widget kind metadata is now derived from the CRDs at build time (compiled into `widgetKinds.generated.ts`) rather than read at runtime, reducing coupling.

**1.6.36** — closes the composer review and replaces the portal chart's hardcoded seven-kind page-composable RESTAction with a dynamic `GET /list?category=widgets&ns=` call to snowplow. Per-user RBAC governs what appears in the widget palette.

**1.6.37** — bind live data to any kind that accepts a list.

### Notes

Do not deploy 1.6.34 in isolation. Remove is a confirmed irreversible delete at that tag; undo does not arrive until 1.6.35. Stopping there is worse than either end of the range.

The frontend image now carries a frozen copy of the CRDs it was built against. This is currently free because `helm/frontend-crds/templates/` is byte-identical across all five tags. When those CRD templates change, `frontend` and `frontend-crd` **must** roll as a pair: a kind present on the cluster but absent from the baked table disappears from the palette silently, with no error.

The unit test suite (1891 tests) now runs on every PR but is not yet a required check — it is advisory.


## 0.3.239 — 2026-09-21

## 0.3.239

### Must act on: autopilot and frontend must roll together

`krateo-autopilot` 0.5.2 → 0.5.3 and `frontend` 1.6.32 → 1.6.33 are co-dependent and **must be deployed in the same installer version**. Rolling autopilot alone with a frontend older than 1.6.33 will leave the agent reading compose-bus fields that do not exist in that frontend, producing the degraded behaviour described below.

### What was broken

The autopilot portal-protocol prompt described a refusal mechanism that did not work: the compose bus was fire-and-forget and reported success unconditionally, so refusals never reached the model. This caused the agent to narrate actions (e.g. "Added a Card inside page-x") against a canvas where nothing had actually changed.

### What changed

**`krateo-autopilot` 0.5.3** — prompt-only change (one file: `files/prompts-eng.yaml`). No Helm templates, values, secrets, env vars or MCP bindings changed. The updated prompt aligns the agent's expectations with the actual compose-bus protocol introduced in frontend 1.6.33.

**`frontend` 1.6.33** — four fixes that close the gap the prompt change now depends on:
- Compose bus now returns a reply (correlation id, all five code paths covered; 4 s timeout refusal when no composer is mounted).
- Envelope carries the draft state rather than the live widget cache, so the agent is shown what it was actually given.
- A refusal retains the already-computed `legalTargets` set, enabling the agent to suggest valid placement alternatives.
- Refusals now leave the browser — previously they were local UI state and never reached the agent.

**`frontend-crd`** pin bumped for lockstep only; the CRD chart carries no workload and the bump delivers nothing functionally.

### Operational note after rolling

The autopilot change rewrites only the `krateo-prompts-eng` ConfigMap; the Agent CR is byte-identical and no pod restart is forced automatically. If the agent still behaves per the old protocol after the roll, **bounce the autopilot pod** to pick up the recompiled system prompt. This is the same class of staleness known from kagent ConfigMap watch behaviour.

### CI

Added `.github/workflows/release-notes.yaml` — a trigger shim for the org-wide reusable release-notes workflow. Pilot repo for that automation.


