## 0.2.125 — 2027-01-02

## 0.2.125

### Changes
- The `key-bootstrap` Job now deploys within the release's namespace.
- The analysis role now names the four role kinds.


## 0.2.124 — 2027-01-01

## Breaking

*   `CheckNoVerdict` requests now restrict reason codes. Only five specific codes are retained, each mapped to a fixed provider sentence in the prompt. Any other code or form is dropped, though the exit code remains.
*   Additional text in the request does not reach the prompt, status, or logs.


## 0.2.123 — 2027-01-01

### Correction Flow and Configuration

The agent now answers correction requests with only the `howToFix` fields it changes, merging them into the first report instead of requesting a full report refresh.

*   **Configuration:** New option `config.correctionPatch` (default `true`). Set to `false` to always request the whole report during correction.
*   **Patch Consistency:** `apply`, `applyAction`, and `rollback` must be included together in a patch if changed. Removing `applyAction` requires setting it to `null`.
*   **Error Handling:** HTTP errors on patch calls trigger one subsequent request for the full report. Maximum correction calls limited to `1 + analysisRetries + 2`.
*   **Logging:** New fields `status.error`, `incident.analysis.corrections`, and `missingContext` are available.


## 0.2.122 — 2027-01-01

Alerts whose queries fail continuously now trigger incidents in the Alert's namespace. This occurs when a query fails for the duration configured in `alertNotEvaluatingAfter` (default 30m, minimum 5m). Set this value to `0` to disable the feature.

*   Incidents name the Alert, severity, and failure type (`QUERY_ERROR` or `QUERY_TIMEOUT`).
*   Incidents carry the label `observability.krateo.io/not-evaluated` and close automatically after two successful evaluation passes.
*   At most 3 Alerts per namespace receive individual incidents. Additional failures are grouped into a single `alerts-not-evaluated` incident.
*   No incidents open while `hyperdx-not-evaluating` is open or counting majority.
*   The `Evaluating` status remains False until an evaluation finishes.

A new configuration value `alertNotEvaluatingAfter` has been added to the values schema. No CRD or permission changes were made.


## 0.2.121 — 2027-01-01

### Breaking
Alerts monitoring the provider's logs for error text must match the beginning of the line (e.g., `refused: HyperDX answered`) instead of searching for words within the error text.

### Changes
- **Reanalysis:** `status.reanalysis.feedback` for `CheckNoVerdict` requests now provides the check and its exit code rather than printed output. This enables the assistant to run script reads directly to determine why a check gave no verdict.
- **Error Logging:** Log lines and incidents now identify the specific field and rule for failures, including scripts unable to run, values outside limits, failed calls by HTTP status, or timeouts.
- **HyperDX Refusals:** Errors from HyperDX now specify the field and rule (e.g., `HyperDX answered 400: thresholdType: Invalid enum value`).
- **HyperDX Rate Limits:** Reads of firing records wait with other requests for up to 3 minutes. New incidents include workloads immediately if HyperDX answers within 5 seconds; otherwise, workloads are added when the limit allows. Firings prevented from comparison by the limit open one incident referencing the newest open incident in `observability.krateo.io/related-to`.
- **Dependencies:** OpenTelemetry updated to 1.48.0.

No chart values, CRDs, or rights were changed.


## 0.2.120 — 2027-01-01

## 0.2.120

## Breaking

Alerts outside the release namespace now see only rows of their own namespace. To restore cross-namespace access, you must add the Alert's namespace to `config.platformNamespaces`.

Before upgrading, identify affected Alerts:
```
kubectl get alerts.observability.krateo.io -A --field-selector metadata.namespace!=krateo-system
```
If any must read rows of other namespaces, add their namespace to `config.platformNamespaces` during the upgrade.

## Changes

*   **Validation:** `where`, `value`, and `evidenceWhere` must be plain row expressions. `groupBy` keys must be lower-case with a dot. Invalid text prevents evaluation.
*   **HyperDX Refusals:** Errors (400 or 422) appear in Status, Ready condition, and a log line repeated every 23 hours.
*   **Deletion:** Deleted Alerts are retained until HyperDX deletes the alert and dashboard (max `config.deleteWait`, default 1h).
*   **Incidents:** Workload lists are bounded (20 names, 2,000 characters). The list indicates how many are omitted.
*   **Annotations:** Alerts with `observability.krateo.io/records: context` are not compared by rows; open incidents take the firing state.
*   **Prompts:** Condition quotes are limited to 6,000 characters.
*   **Configuration:** `config.compareModelNamespace` sets the namespace for the comparison ModelConfig and key Secret (default: release namespace).


## 0.2.115 — 2026-12-26

### Breaking

*   Incident grouping now isolates workloads. A firing creates a new incident if the workload differs from open incidents, unless a shared cause is explicitly quoted in the root cause.

### Changes

*   Incidents opened by firings carry the `observability.krateo.io/workloads` annotation listing affected workloads (max 20).
*   Workloads are identified by record labels (e.g., `service cart in namespace mobile` for spans/logs, `Pod cart-x in namespace mobile` for events).
*   When a match is overruled due to workload differences, the new incident references the previous one via `observability.krateo.io/related-to`.
*   Alerts report `Ready=False` and `Creating` from the first reconcile until HyperDX registers them.
*   Comparison log lines now report a fixed verdict reason instead of model-generated text.
*   Incidents lacking the workload annotation continue to be compared using the previous logic.


## 0.2.114 — 2026-12-24

### Breaking

- The default for `config.maxCompareCandidates` is now 10 (was 50).
- Changing an Alert's `where`, threshold, comparator, or source now opens a new incident. Existing incidents without a digest are not affected and do not receive one. Modifications to description, display name, severity, or interval do not trigger a new incident.

### Changes

- Comparison of firings with open incidents is significantly faster.
- Added `config.compareTimeoutSeconds` (default 60), configurable via `COMPARE_TIMEOUT`.
- Incidents now include the `observability.krateo.io/covered-firings` annotation, listing the total covered firings and the last ten with Alert name and time.
- Incidents carry an `observability.krateo.io/alert-rule` digest.
- Incidents from different rules no longer cover each other.


## 0.2.113 — 2026-12-24

### Alert Evaluation and Incident Handling

Alerts now expose an `Evaluating` condition to reflect query health:
*   `False (QueryFailing)`: Set when a HyperDX database query fails recently.
*   `Unknown`: Set when HyperDX does not answer or report status.

Recovery timing (`recoveredAfter`) now requires the `Evaluating` condition to not be `False`.

A new platform incident, `hyperdx-not-evaluating`, triggers when more than half of all Alerts remain unevaluated for 15 minutes. This threshold is configurable via `config.notEvaluatingAfter`. The incident resolves automatically after two successful evaluation passes.

Documentation clarifies that gauges represent the last sample per interval and that HyperDX sends to private addresses only when the host is on `WEBHOOK_HOSTNAME_ALLOWLIST`.


## 0.2.112 — 2026-12-24

Grouped metric Alert incidents now close only when every series that breached has data again and the Alert has been OK for the `recoveredAfter` duration. The provider records series in the Alert's status (`alertedSeries`, `seriesTrackedSince`, `seriesSpecDigest`).

Incidents remain open if the Alert meaning changes, the CRD is old, the list is full, an incident is unrecorded or older, a series is silent, or a series breaches again. Close messages include a summary of times and counts.

Ungrouped aggregated Alerts now write `status.value` for prompts, while group text remains plain.

*   Updated project dependencies.


## 0.2.111 — 2026-12-24

### Alert Lifecycle Updates

Alerts now wait for their associated Metrics before being refused. Previously, if a Helm chart created an Alert resource before its corresponding Metric resource, the provider would immediately refuse the Alert and log the refusal, even if the Metric synced seconds later.

In this release:
*   An Alert missing its Metric enters a `Pending` phase with `Ready False` and `Unavailable` status.
*   The provider waits up to 5 minutes for the Metric to sync.
*   Once the Metric event syncs, the Alert is processed normally.
*   If the Metric does not appear within the wait period, the Alert is refused as before.

This change prevents transient refusal errors during simultaneous resource creation.


## 0.2.110 — 2026-12-24

### Breaking Changes

*   **Incident Recovery:** The `config.recoveredAfter` setting now requires the Alert to carry the label `observability.krateo.io/ok-means-recovered: "true"` to close an incident. Recovery also requires a complete evidence piece beginning after the recovery time. Alerts without this label will no longer auto-close incidents based on this configuration.

### Features

*   **Aggregated Alert Incidents:** Alerts comparing aggregated values can now open incidents via the new `spec.opensIncident` field.
*   **Group-Based Incidents:** Incidents for aggregated alerts are opened one per group, containing the rule, group, and value as evidence.

### Documentation

*   Updated configuration, usage, and overview guides.


## 0.2.109 — 2026-12-23

## 0.2.109

### Fixes

*   Alerts deleted during warm-up now terminate immediately. Previously, the deletion finalizer remained until the warm-up period expired.
*   Alert recovery history is now persisted and read back on restart (up to 32 closes). Previously, only the first close was recorded after a restart, causing verified closes to be lost.
*   Alerts that recover simultaneously now close in the next pass instead of waiting up to ten minutes.
*   A wrong-value line in the recovery logic now triggers an error immediately.

### CI

*   Preflight workflow updated to use the shared reference check (3.16.0).


## 0.2.107 — 2026-12-23

### Breaking

*   Requires `incident-provider` 0.22.0 or later.

### Fixes and Changes

*   Critical incidents are never automatically closed by the program, even if severity cannot be read.
*   Leftovers from earlier refused closes no longer block subsequent closes indefinitely.
*   The first close attempt is read back before a second is made.
*   Empty resolutions wait and log once daily; closed incidents without resolutions are not adopted.
*   Errors from failed calls no longer include raw text.
*   `config.recoveredAfter` remains disabled by default.


## 0.2.106 — 2026-12-22

## Breaking

*   Upgrade the `alert-provider-crds` chart together with this release.
*   To enable automatic incident closing, `incident-provider` must accept `alert-provider` as a writer of the reason (`closedReason.writers`). Configure both in the same step.

## Features

*   **Automatic Incident Closing:** Incidents without an analysis can close automatically after their alert recovers. This is off by default (`config.recoveredAfter: "0"`).
    *   Critical incidents, human-touched incidents, and incidents with an analysis never close this way.
    *   Requires evidence that data arrived during the recovery period (via HyperDX).
    *   If enabled incorrectly, `alert-provider` logs an error and stops closing incidents until settings are corrected and the service restarted.
*   **Alert Evidence:** New optional field `spec.evidenceWhere` on Alerts specifies which rows of the source prove collection works (log and span alerts).
*   **Status Tracking:** New status field `status.lastPushedAt`.

## Fixes

*   **False Incidents on Install:** Alerts firing when nothing arrives (e.g., "below") now wait one interval longer after their first sync before opening an incident.
*   **CI Registry Checks:** Registry errors (429, 5xx, timeout) are retried up to four times instead of failing as missing references. Unavailable registries are reported as SKIP (exit 2).
*   **CI Concurrency:** New pushes to pull requests cancel superseded workflow runs.


## 0.2.105 — 2026-12-22

## 0.2.105

### Before you upgrade

- **Set `config.compareModelSecretName`** if the ModelConfig named by `config.compareModelConfig` uses a key Secret (`apiKeySecret`). Without it, the comparison step produces no verdict and tells you which value to set. Leave it empty when using `apiKeyPassthrough`.
- **Review `observer.apiGroups`** if you set it yourself. It still replaces the default entirely; remove `composition.krateo.io` and `external-secrets.io` from it, or drop the override and use `observer.extraRules` to add composition kinds back in.

### RBAC tightened: pod and bootstrap Job now hold only named Secrets

The Role for alert-provider previously allowed both the running pod and the key-bootstrap Job to read, create, and modify every Secret in the namespace. Both are now scoped to exactly what they need:

- The pod reads no Secret by default, or the single Secret named by the new `config.compareModelSecretName` value.
- The bootstrap Job runs under its own ServiceAccount (`krateo-alert-provider-bootstrap`) with permission only to patch `hyperdx-api-token`. The chart creates that Secret empty on install; an existing Secret is left untouched and is not removed on uninstall.

### Analysis reads less by default

The root-cause analysis scope was narrowed to reduce what is sent to the language model:

- `composition.krateo.io` is removed from `observer.apiGroups` (older compositions can carry credentials in their spec).
- For `external-secrets.io`, only `ExternalSecrets`, `ClusterExternalSecrets`, and `PushSecrets` are watched — not the store types.

To allow the analysis to read a composition kind, add it to `observer.extraRules`.


## 0.2.104 — 2026-12-21

## 0.2.104

### Chart / RBAC

The observer ClusterRole previously granted `get`, `list`, and `watch` on every resource across every API group, including Secrets and exec/attach/portforward/proxy subresources. It now grants those verbs only on the core group's named resources and on the groups listed in `observer.apiGroups`, plus any rules in the new `observer.extraRules` field.

A new admission guard rejects `extraRules` entries at Helm render time if they would grant access to Secrets, session/proxy/token subresources (including wildcard forms), wildcard API groups, non-resource URL wildcards (bare `/*` or `*`), any verb other than `get`/`list`/`watch`, `resourceNames` restrictions, or incomplete entries. The guard can be lifted by setting `observer.allowSensitiveRules: true` (default `false`).

A prefix non-resource URL such as `/healthz/*` is permitted; only bare wildcard paths (`/*`, `*`) are blocked.

Refused reads are recorded in `missingContext` and reduce confidence as before.

**Required action:** review your `values.yaml` and populate `observer.apiGroups` with the API groups the analysis actually needs to read. Any previously implicit access to Secrets or sensitive subresources will no longer be granted.


## 0.2.103 — 2026-12-21

## 0.2.103

### Bug fixes

- **Incident analysis no longer fails mid-run with 401 errors.** The service JWT used for A2A calls was cached until one minute before expiry, but long analysis runs could outlast it once it was forwarded to the agent. The JWT is now reused only if it will remain valid for the full duration of the call; otherwise a fresh one is fetched. A failed exchange falls back to the still-valid cached JWT rather than failing immediately.


## 0.2.94 — 2026-12-14

## 0.2.94

### Alert and incident severity

`Alert.spec.severity` is a new optional enum field (`Critical`, `High`, `Medium`, `Low`). The provider mirrors it on `status.severity`. When an Alert opens an incident, the severity is copied once into the incident's `status.severity` and the label `observability.krateo.io/severity`. It is written at incident creation only — reanalysis, Alert severity changes, and later firings attaching to an existing incident do not update it. Alerts without a severity yield incidents with no severity field or label. Existing incidents are not backfilled.

**The Incident CRD must add `status.severity` with the same enum before this is fully operational.**

### Alert `status.observedAnnotationsDigest`

Alert implements `resource.AnnotationsDigestObserver` (provider-runtime v1.31), adding `status.observedAnnotationsDigest` to the Alert CRD. The controller now also reconciles on annotation changes via `JudgedAnnotationsChangedPredicate`. provider-runtime is bumped to v1.32.0.

### Alert `status.observedGeneration`

Alert now reports `status.observedGeneration` (provider-runtime v1.30). A refused Alert (`Ready=False, BlockedUntilSpecChange`) is no longer seen as stale by a parent composition rollup.

### RCA answer schema and parser alignment

`docs/rca-answer.schema.json` (JSON Schema draft 2020-12) documents the contract for the RCA agent's structured answer. A new lockstep test suite (`internal/report/schema_test.go`) holds the schema in sync with the sanitizers, covering every enum, limit, and boundary case.

Parser alignment fixes shipped across three commits:
- Non-finite `rootCause.confidence` values (NaN, infinity — as a number or string) are now dropped.
- Enum nodes carry explicit types so null/boolean/list/object values are classified as wrong-type rather than out-of-range.
- A number appearing in a string field is coerced rather than rejected.
- `rootCause.confidence` strings that are not finite numbers are dropped; finite strings outside [0,1] are coerced.
- `x-on-wrong-type` and `x-on-invalid` markers are now present on all nodes the parser reads, including inside `applyAction`'s conditional constraints.

### Retraction of 0.2.93

0.2.93 is retracted. It reported a refused Alert as `Ready=False / BlockedUntilSpecChange`, which `core-provider` compositions below 2.13.162 had no handling for. `retracted-versions.yaml` now pins 0.2.92 as the fallback, and `make check` enforces this.

### CI workflow bump

Shared reusable-workflow calls (`release-oci`, `release-notes`, `component-image-build`, `security`) move from `.github` 3.5.1 to 3.10.2 (pinned at commit `2be040f`).

### Documentation

- LLM spend usage example updated to read the agentgateway OTLP access log (ScopeName, ServiceName, tenant and cost_usd attributes) rather than parsing gateway stdout. `cost_usd` uses `toFloat64OrNull`; an absent value means the model is unpriced, not free.
- Production cluster references in comments and docs renamed to a generic name.


## 0.2.49 — 2026-10-09

### 0.2.49

#### Bug fixes

- **Covered firings no longer trigger unnecessary writes.** When a firing is already covered, the alert controller was previously writing an empty `lastSyncedAt` value and could rewrite an unchanged Incident or Alert on every reconcile loop. Both the Incident writer and the Alert controller now skip the write when there is nothing to change.


## 0.2.48 — 2026-10-06

## 0.2.48

### Controller rewritten in Go

The alert-provider controller (`reconciler.py`, `report_v2.py`, and the accompanying Python test suite) has been replaced with a native Go implementation built on provider-runtime. The Python source files are removed; the Go entrypoint is `main.go` with logic split across `internal/incident`, `internal/report`, `internal/pyfmt`, and `internal/webhook`.

Behavioural parity is covered by golden-file and integration tests ported to Go.

### Security

`golang.org/x` dependencies updated to their patched releases targeting Go 1.26, addressing gosec findings in the previous dependency set.

### Housekeeping

- Module path and Helm chart sources updated to follow the repository rename to `alert-provider`.
- CI preflight configured to skip `testdata/` directories, which hold recorded fixtures rather than source to lint.


