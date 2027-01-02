## 2.13.210 — 2027-01-02

## Fixes

The composition controller no longer remains stuck on "no names found for …" when a kind is served late by the API server. Previously, querying a kind before it was fully available resulted in an empty answer cached for 48 hours or until restart. Empty answers are no longer stored, allowing subsequent passes to retry successfully.

Chart-inspector no longer fails to delete compositions when a hook of such a kind receives no rule in the derived role.

## Dependencies

- All modules updated from plumbing v1.158.0 to v1.158.1.

## Compatibility

Upgrades and downgrades between this version and recent releases (2.13.206, 2.13.194) leave applications `Ready` without writing Helm revisions or refusing requests.


## 2.13.209 — 2027-01-02

### Chart Inspector Kind Restrictions

A new setting `chartInspector.kinds.mode` controls which Kubernetes kinds the chart-inspector can read. The default is `off`, preserving previous rendering behavior.

*   **`on`**: Reads only kinds listed in the chart, cluster CRDs, and `chartInspector.kinds.additional`.
*   **`report`**: Reads every kind but logs what `on` would restrict.

When `on`, core-provider maintains a second ClusterRole for cluster CRD kinds (get, list, watch). This role is owned by the chart's binding and removed when the mode returns to `off`.

### Behavioral Changes

*   **Ready Message**: In every mode, the `Ready` status message now says "chart-inspector could not assess it" instead of "gave no answer" when assessment is unavailable.
*   **Composition Waiting**: If a kind is not readable, chart-inspector returns HTTP 503 `KindNotReadableYet`. The composition waits as if the inspector gave no answer.
*   **Requirements**: Mode `on` requires `serviceAccount.create: true`.
*   **Limits**: Secrets remain on the allowed list. Remote target chart-inspector copies read every kind in every mode.

No CRD changes or new Ready reason/status fields were introduced.


## 2.13.208 — 2027-01-02

## 2.13.208

The `core-provider` Helm chart now explicitly lists verbs in its ClusterRole. A new test enforces this configuration to prevent broader permissions.

There are no changes to CRDs, status fields, or controller logic. Upgrade paths have been verified without Helm revision issues or API server refusals.


## 2.13.207 — 2027-01-02

### Fixes

*   **Failed upgrades and installs no longer spam revisions.** Retries now use growing pauses (30s–10m for Kubernetes refusals, 1s–30s for others) instead of ~6 attempts per minute. If you repair a failure externally, request a reconciliation (`krateo.io/reconcile-requested-at`) to avoid waiting up to 10 minutes for the next attempt.
*   **Authn tokens refresh immediately on 401.** Definitions and compositions no longer stagnate after authn key rotation or ServiceAccount mapping changes. Requires snowplow plumbing v1.36.0+.
*   **Controller Deployments preserve annotations and labels.** Writes no longer strip `deployment.kubernetes.io/revision` or manual annotations, preventing unnecessary restarts and generation bumps.
*   **RBAC cleanup retains delete rights for existing objects.** Fixes an issue where rollbacks or failed upgrades caused cleanup to lose permissions for objects still present in the cluster.
*   **Composition version labels remain stable during CRD transitions.** Writes without explicit versions no longer revert compositions to older controller versions during multi-version serving periods.
*   **Chart-inspector readiness probe uses `/readyz`.** Liveness remains a TCP check. Status messages for recoverable chart refusals (e.g., `lookup`) now indicate recovery is possible.

### Dependencies

*   OpenTelemetry 1.48.0, exporters 0.24.0, and unstructured-runtime v1.52.0.


## 2.13.206 — 2026-12-29

### Audit Logging

Audit records for Role and ClusterRole writes now include `krateo.audit.access.rules_added` and `rules_removed` fields to detail specific permission changes. Roles and bindings derived for a composition are now recorded as `rbac.apply` and `rbac.delete` events, linked to the composition as the cause. Writes that change no content, objects already gone, and conflicts are counted but not recorded.

### CRD Version Handling

Resolved an issue where adding a third served version to a CRD was refused if the definition's own applications held an older version. The system now moves the definition's applications to the currently served version (subject to `upgradePolicy`) to make room. Bindings are now written with the version that was read to ensure no-op writes are recognized correctly.

### Chart Metadata

Helm chart icons now reference specific commit hashes instead of branch names. This ensures icon stability for published chart versions even if the branch content changes later.

### Dependencies

- Updated `kubeutil` to v1.158.0.


## 2.13.205 — 2026-12-29

## RBAC Verb Derivation per Object Name

Derived roles now assign verbs per object name in `<release>-krateo-rbac`.

*   Objects the chart writes receive write verbs.
*   Objects the chart only looks up receive `get`, `list`, and `watch`.
*   Object names with identical verbs share a single rule.
*   Rule derivation follows `docs/design/rbac-derivation-parity.json`.

Existing roles receive new rules alongside earlier ones. When `COMPOSITION_CONTROLLER_RBAC_PRUNE` or `rbacGranter.prune` is set to `on`, stale rules are removed only after the objects dropped by the release are deleted.


## 2.13.204 — 2026-12-29

### Breaking

- This release requires `krateo-observability` version 0.1.130 or later.
- The default values for `terminationGracePeriodSeconds` and `cdc.terminationGracePeriodSeconds` are now 75.

### Changes

- The audit library is updated to v0.36.0 and used in core-provider and composition controllers.
- New audit queue metrics (`krateo.audit.queue.waiting`, `krateo.audit.queue.waiting.oldest_age`, `krateo.audit.queue.not_sent`) replace the program's previous messages and counters.
- Composition controllers use a unified exit path with limits on each step.
- The controller's telemetry address is set directly in its pod.
- The pod label `krateo.io/controller-version` holds the chart's app version.
- Controller logs and audit records carry `service.version`.
- The `docs/llms.txt` index no longer specifies a version and lists every file under `docs/`.


## 2.13.203 — 2026-12-29

### Fixes

*   **Composition deletion no longer blocks** when another composition holds its Helm release name. Previously, deletion was refused indefinitely. The deletion now completes without uninstalling the held release, and RBAC owned by the deleted composition is removed correctly.
*   **Compositions containing only hooks are no longer updated** on every reconciliation loop. Previously, the empty manifest digest was misinterpreted as unrecorded.
*   **Charts writing an empty `annotations` value on their own line now install** successfully.

### Dependencies

*   Updated `krateo-platformops/plumbing` to v1.156.1.


## 2.13.202 — 2026-12-28

### Fixes

*   Prevents compositions from entering the processing queue twice during resync. Fixes regression since 2.13.198 via `unstructured-runtime` v1.51.5. Improves efficiency at scale.


## 2.13.201 — 2026-12-28

### Changes

*   The `SecretReferenceRefused` reason is now recorded as released in version 2.13.201.
*   This release contains content intended for tag 2.13.200. The previous tag did not publish due to a validation check preventing unreleased reasons from shipping.
*   No runtime behavior changes.


## 2.13.199 — 2026-12-26

### Changes

*   Composition status now identifies specific fields refused by a chart's `values.schema.json`. When `ChartRenderable=False/ValuesSchemaViolation`, `status.refusedValues` lists up to 20 field paths and faults. This allows UI forms to mark specific configuration errors.
*   Generated CRDs for compositions include the new `refusedValues` status field.
*   Helm unknown field checks no longer decode the API description on every pass, improving validation performance.

### Dependencies

*   Bumped `krateo-platformops/plumbing` to v1.155.0.


## 2.13.198 — 2026-12-26

## Changes

*   New compositions now reach `Ready` status immediately after creation instead of waiting for periodic reconciliation. Previously, under load (e.g., 2,000 compositions), this delay could reach ten minutes.
*   Self-healing repairs no longer reset the `Ready` condition during ongoing Helm operations. `Ready=False/HelmOperationInProgress` persists correctly across generations.
*   Repeated repairs (5+ within an hour) now emit a `RepairedAgain` event, log `composition repaired again`, and increment the `composition_repeated_repairs_total` metric.
*   Parent compositions now explicitly identify child compositions that cannot resolve themselves due to `TemplateRefused` or `ValuesSchemaViolation` errors.
*   `ReleaseLost` event messages have been clarified.
*   Updates `unstructured-runtime` to v1.51.4.


## 2.13.197 — 2026-12-26

### Composition Teardown and Cleanup Fixes

Compositions now correctly delete managed objects even if their Helm release is missing. Previously, the controller assumed "no release" meant "nothing to uninstall," leaving objects behind.

*   **Managed Objects:** Objects recorded in `status.managed` are deleted if they carry the release's marks. Objects with `helm.sh/resource-policy`, shared with other releases, or in namespaces being deleted are preserved.
*   **RBAC Rights:** Rights move to the new controller during deletion without requiring the chart to render. This prevents deletion hangs when charts refuse values or cannot be read.
*   **Controller Leases:** Ownership Leases are now removed when a controller goes.
*   **Remote Mirrors:** The `core.krateo.io/abandon-remote-seed` annotation now releases mirrored compositions when a target is gone.
*   **CRDs:** `helm uninstall core-provider-crds` leaves CRDs and definitions in place.

**Observability**
*   New event `ReleaseLost` on CompositionDefinition warns when objects need attention.
*   New event `ObjectsShared` names objects belonging to other existing Helm releases.
*   New event `RemoteMirrorsAbandoned` names skipped targets.
*   New metric `composition_teardown_without_release_objects_total{result}`.
*   Log line `composition refused` appears when a chart cannot be rendered.

No new condition reasons, status fields, or settings were added. CRDs received one annotation; no fields changed.


## 2.13.196 — 2026-12-26

### Error Message Uniformity

Error messages displayed when a composition's chart refuses values are now shorter and uniform across conditions, events, logs, and traces. The `ChartRenderable`, `Ready`, and `Synced` conditions now specify the location and kind of fault.

*   **Chart failures:** Errors indicating a `fail` or `required` condition now include the specific file and line number (e.g., `<chart>/templates/<file>.yaml:<line>`).
*   **Schema validation:** Errors regarding `values.schema.json` indicate that values do not satisfy the schema.
*   **Connectivity:** Chart-inspector connectivity issues (timeout, refused connection, missing host) retain their specific descriptions.

### New Configuration

Chart authors can now configure custom error sentences for specific charts via the `errorTexts.checkedCharts` list.

*   Entries must specify a chart OCI URL and version range (ending with `<=`, `<`, or `=`).
*   The list is empty by default.
*   Changes to this configuration apply without a controller restart (approximately 30 seconds).

### Compatibility

During an update, if an older chart-inspector does not announce the `public-errors` capability, the controller will not pass custom error text from that inspector.


## 2.13.195 — 2026-12-26

### Fixes

*   Compositions no longer remain stuck in `Ready=False/Creating` when an object is deleted externally and subsequently omitted from chart rendering (for example, due to a `lookup`). The controller now writes a new Helm revision without the object, allowing the composition to recover automatically.
*   The controller now logs when objects are dropped because they were already gone: `Composition render dropped objects that were already gone; the release now records the change`.
*   Updated composition controller plumbing to v1.152.0. Recreated objects now carry Helm ownership marks immediately, and transient API unavailability triggers a retry instead of causing the release to forget the object.


## 2.13.194 — 2026-12-25

### Child Composition Deletion Safety

Child compositions now wait up to 2 minutes if the parent Helm release cannot be read during uninstallation. Previously, children were removed immediately even if the parent release was inaccessible, which could occur during parent upgrades.

### Status and Write Optimization

*   `status.chartImages` is written less frequently. The `apiVersionsDigest` field now persists independently, preventing unnecessary updates when cluster API versions change but chart images do not.
*   Controller digest updates now correctly set `Ready=False/Creating` immediately upon rollout start, preventing stale `Ready=True` states.

### Version Update Visibility

When a definition waits for an older version to be removed before applying a new one, the `Ready=True/Available` message now specifies the waiting version and expected removal time.

### Error Messaging and Events

*   "Too many definitions" errors now distinguish between no status available, no serving kind, or multiple versions serving other kinds.
*   `Ready=False/Creating` messages immediately after install clarify that children are being checked.
*   `SchemaGenerationNotes` events now accurately report when a cluster refuses values accepted by the chart due to CRD narrowing.


## 2.13.193 — 2026-12-24

### Breaking
*   The `Ready` condition reason for composition definitions with `spec.controller.scaleToZero` has changed. While waiting for a controller pod, the reason is now `ControllerNotRunning` instead of `ScaledToZero`.

### Features
*   Composition definitions now include `status.scaleToZero.waitingSince` when `spec.controller.scaleToZero` is enabled. This timestamp tracks how long compositions have been waiting for a controller without an available pod. The field clears when a pod becomes available, the last composition is removed, or the definition opts out.
*   Reconciliation frequency for a resting controller's kind has been adjusted. Checks occur every 15 seconds while compositions wait for a controller, and every 5 minutes when no events occur.


## 2.13.192 — 2026-12-24

### Fixes

*   **Composition Version Updates:** Server-side apply operations no longer fail after a composition moves to a new chart version. The controller now updates `managedFields` to match the composition's current version automatically.
*   **Parent Upgrade Interruptions:** Child compositions removed during a parent upgrade now wait for the upgrade to complete. If a child composition returns in a later revision (e.g., after a rollback) within 5 minutes, its existing Helm release is preserved.
*   **Deleted Composition Cleanup:** Roles and RoleBindings granting access to a composition (labeled `krateo.io/shared-composition`) are now deleted when the composition no longer exists. Previously, these permissions could persist and serve outdated API versions. Cleanup occurs after two reads spaced two minutes apart.
*   **Scale to Zero Status:** Controllers defined with `spec.controller.scaleToZero` now continue scaling correctly after a version change. During wake-up, the status reports `Creating` instead of `Unavailable`.


## 2.13.191 — 2026-12-24

### Composition Ready Status During Upgrades

Fixed an issue where a composition reported `Ready` prematurely immediately after an upgrade. Previously, the status was judged by children recorded for the revision before the upgrade, causing a brief period where the composition appeared ready before its new children were actually ready. The status now reflects the readiness of the new revision's children immediately.

The controller's request tracer no longer maintains a list of seen objects, and the upgrade exercise now waits until the state remains stable.


## 2.13.190 — 2026-12-24

### Bug Fixes

*   Fixed an issue where resources belonging to a composition lost their owner reference when the composition version changed. Owner references are now preserved during version updates.

### Documentation

*   Updated API and internals documentation to reflect owner reference handling changes.


## 2.13.189 — 2026-12-24

### Upgrade Recovery

Interrupted upgrades that remove a definition no longer require manual cleanup. Previously, if a controller restart occurred while removing a CustomResourceDefinition, recovery failed because Helm could not rollback to a revision referencing the removed kind. The controller now skips objects whose kind or version is no longer served during recovery. Child compositions now wait for parent upgrades to finish before uninstalling.

### Composition Field Validation

Compositions now report a `FieldsDeclared` condition indicating whether chart fields match the target kind's schema. This identifies fields the API server currently drops silently but will reject in Helm 4.

- Status `True` (`AllDeclared`): All fields are valid.
- Status `False` (`UndeclaredFields`): Message lists objects and invalid field paths.
- Status `Unknown` (`NotChecked`): Schemas could not be retrieved.

A new metric `composition_fields_declared{reason}` allows monitoring platform readiness for Helm 4. This change does not affect current deployment behavior.

### Audit Record Delivery

Audit records are now retained and retried if the receiver is unavailable or returns a busy status. Retries occur with exponential backoff for up to 5 minutes. Two new gauges track undelivered records: `core_provider_audit_records_undelivered` and `composition_audit_records_undelivered`.


## 2.13.188 — 2026-12-24

### Fixes

*   Chart credentials (Role or RoleBinding) are no longer lost during observation. Previously, lookup errors caused the Observe phase to end early, preventing drift reporting on every pass.
*   Compositions are no longer uninstalled incorrectly when their parent is removed during an upgrade where the definition also moved.
*   Compositions remain present when the definition taking them over has not reconciled yet.
*   Chart archives are now unpacked within the same limits as Helm (300 MiB total, 5 MiB per file, 50,000 entries).

### Dependencies

*   Updated Helm to 3.22.2, provider-runtime to v1.35.0, and Go to 1.26.12.

### Build and CI

*   Controller images are now cross-compiled instead of built under emulation.
*   Pull request checks now cancel outdated commits.


## 2.13.187 — 2026-12-23

### Bug Fixes

*   **Composition version holding:** Under `upgradePolicy: Paused` or `Manual` (without approval), non-definition versions previously treated themselves as retiring. This held back value changes while `Ready` remained `True`, and no other controller took over. Controllers now read the definition's policy and retire only when compositions actually move.
*   **Concurrent composition moves:** If an approval arrives while a held pass is writing, the old pass now stops instead of reverting the chart after the new version's controller upgrades the release.
*   **Stuck operation recovery:** Recovery logic now correctly handles drift repair and status write failures that were previously uncovered.
*   **Deletion auditing:** Deletions of children with provider finalizers are recorded when sent, including the object UID. Helm uninstall now skips children already removed.
*   **Conflict recording:** Repeated 409 conflicts are no longer recorded as failures if settled by subsequent writes. Admission webhook refusals are correctly identified as failures rather than causing indefinite waits.

### Documentation

*   Clarified RBAC policy reporting before Deny and audit record behavior regarding 409 responses.


## 2.13.186 — 2026-12-23

### Namespace Creation Behavior
Charts that only look up a Namespace no longer cause the controller to create or label it. Only observations that may create the object (verbs empty, containing "*", or "create") add a Namespace to the set the controller creates and marks for Helm. Read-only named observations yield their read rule only.

### Error Responses for Secrets and ConfigMaps
Errors on Secrets and ConfigMaps no longer include details of the object. A transport on the rest.Config replaces the body of every answer >= 400 on core/v1 secrets and configmaps with a fresh Status. This keeps code, reason, details kind/name/uid, retry delay, and the type and top-level field of each cause, and nothing else. This change is installed in composition-dynamic-controller, core-provider (hub and remote-cluster clients), and chart-inspector.

Admission webhook denial messages now keep the name of the denying webhook, though the webhook's own text stays out. Retry delays too large for the field are left out.

### Logging
The tracer request log line carries no request or response bodies. The line keeps method, path without the query string, status, duration, and content type. The recorded resource list is unchanged.

### Tests
Test features for #984 and #991 are now written where the feature report reads them. Previously 33 tests named features through a constant, causing the report for the release commit to fail.


## 2.13.185 — 2026-12-23

### Breaking

- Audit logs are now exported by default when telemetry is enabled (`otel.auditLogs` defaults to `true`).

### Features

- Added `KindFromOneChart` condition to detect when two definitions share a Kind from different charts.
- Condition display now includes specific reasons (info, warning, error) for non-Ready states.
- CRD descriptions updated to provide help text for portal forms; engineering notes moved to Go comments.

### Fixes

- Namespace schema ConfigMaps now correctly publish the owner's schema, preventing followers in the owner's namespace from appearing out of date.
- RBAC granter no longer stalls startup when definitions are deployed and reacts immediately to release name markers.
- Composition controller pods now include correct Deployment labels (instance, version, component, managed-by).
- Test infrastructure updated to read feature reports directly from source.


## 2.13.184 — 2026-12-22

### Fixed
*   Leaked controller reclaim now reads the CRD live from the apiserver. Previously, reclaim could fail to run after a served-version prune if the manager's cached CRD still listed the pruned version. Observe now drives the reclaim to completion without requiring an edit to the definition.

### Changed
*   `crdcheck` reports schema defaults that are dropped or replaced and lists values.yaml values refused by the schema. Text output lists refused paths once.
*   `ParentDefaulted` is dropped at `GeneratedFromChart` for objects where the values.yaml rule removed the default `{}`.
*   Documentation no longer includes internal cluster names.
*   CI workflows generate feature test reports, check docs bundles, and render architecture diagrams. Interrupted-install and upgrade-templates exercises are now opt-in.


## 2.13.183 — 2026-12-22

### Breaking

*   `KubernetesTarget` kubeconfigs using `exec`, `auth-provider`, or file-path credentials (e.g., `tokenFile`, `client-certificate`) are now refused with the reason `CredentialsNotExplicit`. Credentials must be carried inline within the Secret (static token or client-certificate-data).

### Fixes

*   Plumbing v1.146.4: Dead HTTP/2 connections are now pinged and closed if unresponsive. This prevents silent connection failures from blocking chart downloads and definition requests for up to 18 minutes.
*   Failed live and subresource lookups in Helm v3 merges are now reported.

### Changes

*   Added `docs/features.yaml` and `docs/architecture.yaml` documenting features, test coverage, and architecture flows.
*   E2E scripts are now provider-neutral and accept kubeconfig inputs directly rather than provisioning cloud clusters.
*   Documentation wording generalized to remove internal cluster names.


## 2.13.182 — 2026-12-22

### `manager crdcheck` — new offline CRD validation subcommand

A new `crdcheck` subcommand lets you validate a chart's generated composition CRD without a cluster or kubeconfig:

```
manager crdcheck --chart <dir|.tgz|oci://|https://> [--version v] [--output text|json]
```

The command runs the same chart-to-CRD path the `CompositionDefinition` controller uses. Exit codes: `0` valid, `1` generation/validation failed, `2` usage or input error.

Pass `--definition <file>` to inject the `CompositionDefinition`'s `statusDataTemplate` and cost-check the final CRD (including CEL rules in status schemas) against the apiserver's own CRD validation. The definition must reference the same chart name and version, or the command exits `2`. JSON output includes `coreProviderVersion` and a `definition` block reporting which status fields were applied.

Note: the chart files must be readable by UID 65532.

### Behaviour change: invalid `statusDataTemplate` is now rejected before any CRD write

Previously, a `statusDataTemplate` with a reserved `forPath` was injected unvalidated and the CRD was written. Now `Observe` validates declared status fields first (`crdutils.ApplyDeclaredStatusFields`) and returns `"invalid statusDataTemplate"` without writing anything. This aligns controller behaviour with what `crdcheck --definition` enforces offline.

### CRD generation uses chart `values.yaml` as defaults

Generated `if/then` rules and structural `required` fields are now evaluated against the CR merged with the chart's root `values.yaml`, matching how Helm itself resolves values. The generation cache key includes the values, so `Observe`, `Create`, `Update`, and the schema-contradiction check all share one cache entry.

Plumbing bumped `v1.142.0 → v1.146.2` (includes the fix that `ValuesDefaults` never adds a parent default, and strips server-owned metadata from the three-way merge).


## 2.13.166 — 2026-12-08

### CDC: child classification refactored to plumbing reason tables (plumbing v1.136.0)

`krateoEval` in the composition-dynamic-controller now classifies child health by reading `conditions.IsTerminalReadyReason` (failed) and `IsDeliberateReadyReason` (healthy) from plumbing's shared reason tables (`plumbingTableClass`) instead of one switch arm per reason. Output is identical across all 156 reason/status combinations; the only arms kept explicitly are those where plumbing's table differs (`Unavailable`, `ChildrenForbidden` at False, `ZeroEviction`). `DispatchedButNotObserved` was removed from the table in plumbing v1.135.0 and is handled accordingly.

`go/composition-dynamic-controller` bumps plumbing `v1.134.0 → v1.136.0`; `core-provider` and `chart-inspector` remain on v1.134.0.

### Dependency: unstructured-runtime v1.50.1 in CDC and chart-inspector

Picks up unstructured-runtime fix #184: a status write is now refused (returning `ErrStatusConflict`) when the live object's generation differs from the generation the write was based on. `core-provider` itself does not import unstructured-runtime directly.

### Test improvements

Improved diagnostics for the flaky 826 workload-generation control test: the harness now records every non-GET request that names a Deployment (method, path, response code, resourceVersion, generation, pass marker), printed alongside the Deployment watch history on failure. No production behaviour changed.


## 2.13.165 — 2026-12-08

## 2.13.165

### Bug fixes

**CDC RBAC admission policies now match the dedicated controller's real ServiceAccount** (#875)

The admission policies required a ServiceAccount named `<resource>-v<version>-controller`, but a dedicated controller's ServiceAccount is actually rendered as `<resource>-<apiVersion>` (e.g. `fireworksapps-v1-0-0`) — no `-controller` suffix. Only the Deployment carries that suffix. As a result, the policies bounded only pooled controllers, not dedicated ones.

The policy's version expression now uses `deploy.CompositionVersionExpr` (the same discriminator `danglingrbac.go` already uses), so `modelconfigs-v1alpha2` and similar resources remain correctly excluded. `deploy.ControllerServiceAccount` renders the ServiceAccount name through `createRBACResources`, matching what the chart deploys. Associated docs (`values.yaml`, `docs/configuration.md`, `rbac-grant-contract.md`) corrected. Test added.

**CD Observe no longer acts on a stale cached object when a live read fails** (#871)

When Observe's live read of the CompositionDefinition failed, the freshness check introduced in 2.13.163 could not run, causing Observe to fall back to the cached object. Create and Update could then act on stale data. Observe now returns the read error directly (sets `Ready: Unknown/NotObserved`, `Synced: False/ReconcileError`; no external write). A `NotFound` result is treated as a runtime Conflict and silently requeued.

**CD Observe evaluates the remote seed refusal before every pass to Update** (#872)

Previously, the first refused pass after a chart bump was not reflected as `ReadyAssessed` and did not record `observedGeneration`. Observe now checks the remote seed refusal (a cluster-local chart URL string test, no reads or writes) before every return that hands off to Update. A refused pass also now computes the full condition set from the current render rather than stored values.


## 2.13.164 — 2026-12-08

## 2.13.164

### chart digest enforcement (`spec.chart.digest`)

`CompositionDefinition` gains an optional `spec.chart.digest` field (OCI-only, `sha256:<64 hex chars>`, CRD-validated). When set, every chart-fetch site — `ChartFromSpec`, `chartfs.ForSpec`, the composition controller's three Helm `ActionConfigs`, and chart-inspector — fetches by that digest and refuses if it cannot honour the pin. There is no fallback to a version fetch.

**New Ready/ControllerActive conditions introduced by this feature:**

- `Ready=False/ChartDigestNotEnforceable` — the rolled-out controller for the current image has not announced `chart-digest` capability after the grace period, or a follower is pinned differently from its owner.
- `ControllerActive=False/ChartDigestNotEnforceable` — the controller Deployment is held at 0 replicas until the image changes or the pin is removed.

A pinned definition is always dedicated (ignores `spec.controller.pool`).

Capability announcement is via the ownership Lease; a controller image that does not write the `chart-digest` capability entry will trigger the hold. Controllers must be updated before definitions carry a digest.

### `observedAnnotationsDigest` and stale-cache contract (provider-runtime v1.34.0)

CD now tracks `observedAnnotationsDigest` and emits `GenerationNotObserved` when the spec has changed but not yet been observed.

**Behaviour change:** a paused definition whose spec changed after `Ready` was decided now writes `Ready=Unknown/ReconcilePaused` (previously it stayed behind silently). Paused with no pending edit keeps `Ready` unchanged.

**Stale-cache contract tightened:** `Observe`'s live read is now a conflict check — when the live `resourceVersion` differs from the pass-start one, the pass ends with a rate-limited requeue and no external writes (no CRD, Deployment, RBAC, or authn-mapping changes). `ObjectMeta` is never replaced from the live object; only `Spec` and `Status` are taken.

### Envtest control-plane reaping

All envtest environments in the repo are now wrapped by `internal/envtestreap`, which arms an out-of-process reaper holding a kernel-closed pipe. If the test binary dies (SIGKILL, `-timeout`), the reaper terminates the matching etcd and kube-apiserver processes. Previously, test timeouts left orphaned control-plane processes.

### `CreateWithheldByPolicy` clearsBy documented

`Ready=False/CreateWithheldByPolicy` on the composition controller is now recorded as cleared by editing `krateo.io/management-policy` (metadata) or by a release installed outside Krateo under the composition's release name.

### Registry: released `clearsBy` routes are immutable without `Rerouted`

A released condition row's route (`clearsBy`) can only change via an explicit `Doc.Rerouted` declaration. `TestReleasedRoutesAreUnchanged` enforces this.

### Other

- `unstructured-runtime` bumped to v1.50.0 in `composition-dynamic-controller` and `chart-inspector` (observe-only refusal retraction, UR#182).
- CI: release-notes reusable workflow bumped from 2.0.0 to 3.8.0; feed and Slack failures are now announced rather than silently swallowed.
- `#nosec G204` comments added to two `exec.Command` lines in `envtestreap` (code unchanged).


## 2.13.157 — 2026-12-02

## 2.13.157

### number|string union enforcement via ValidatingAdmissionPolicy (#776)

A `values.schema.json` field typed as `{number, string}` is now enforced at admission time rather than silently accepted as any value. For each CRD version, core-provider generates a `ValidatingAdmissionPolicy` and binding (failure policy: Fail) that rejects values that are neither a number nor a string. The policy is reported on the `CompositionDefinition` via a new `NumberOrStringPolicyChecked` condition.

**Gaps reported, not silently skipped:**
- Fields whose names require CEL escaping (`my-key`, `a__b`, `in`, etc.) cannot be addressed in a VAP rule and are skipped; the `NumberOrStringPolicyChecked` message names each one.
- Fields inside `oneOf`/`anyOf` that are not themselves the union, `not`, `if/then/else`, `patternProperties`, `additionalItems`, tuple items, or `dependencies` are also unpoliced and named.

**Permission handling:** If the core-provider `ClusterRole` lacks verbs on `validatingadmissionpolicies`/`validatingadmissionpolicybindings` (e.g. an older installed chart), definitions with no number|string fields continue to reconcile normally. Definitions that do have such fields get `NumberOrStringPolicyChecked=Unknown/NotChecked` naming the missing permission, and the fields accept any value until the permission is granted. The ClusterRole in `helm/core-provider` already includes the required verbs.

**Chart value:** `compositionTypePolicy.actions` controls the admission policy actions. Setting `COMPOSITION_TYPE_POLICY_ACTIONS` via the open `env` map now fails the render (use the chart value instead).

**`SchemaDefaultsMatchValues` fix:** The condition message previously named the reason incorrectly; it now names `valuesValueInvalid` correctly and prints a bounded value and generated type for each invalid entry.

### Credential grant revoke on cross-namespace opt-in removal (#769)

Revoking a chart-credential `Secret`'s cross-namespace opt-in now removes the `CompositionDefinition`'s `Role`/`RoleBinding` grant on it, provided no sibling definition on the same `KubernetesTarget` still needs it. Previously the grant was left behind indefinitely.

**Sibling scoping fixes:**
- Remote definitions share a credentials grant only with siblings that resolve to the same `KubernetesTarget` cluster, identified by `status.clusterID` (the target cluster's `kube-system` Namespace UID). Two `KubernetesTarget` objects pointing at the same cluster now correctly share one `Role`; an unknown `clusterID` on either side is treated as sharing (safe default).
- A failed sibling list skips the revoke for this reconcile cycle rather than aborting `Deploy`; the next `Observe` re-lists.

A new `status.clusterID` field is added to `KubernetesTarget` (CRDs regenerated). No reason-row changes.

### Dependency update

- `provider-runtime` v1.25.0 → v1.27.0 (qualified-finalizer step 1; `Sink.Observe(ctx)`). No `Sink` implementer and no non-test finalizer name matches in this repo.


## 2.13.156 — 2026-12-01

## 2.13.156

### Features

**`spec.chart.credentials.pullSecretRef` — chart credentials from a pull secret** (#765)

A `CompositionDefinition` can now draw its chart registry credential from a `kubernetes.io/dockerconfigjson` pull secret instead of `username`/`passwordRef`, so charts and images can share one Secret. The new field (`pullSecretRef: {name, namespace}`) is mutually exclusive with `username`/`passwordRef`; a CEL rule rejects a definition carrying both.

- Only the auths entry that matches the chart's registry host is projected to the target; unrelated registries in the Secret do not travel.
- Cross-namespace access is opt-in: the Secret must annotate the definition's namespace before the RBAC is provisioned.
- A `KubernetesTarget` that holds projected credentials (from either `pullSecretRef` or `passwordRef`) now carries a finalizer. Its deletion is refused while copies are live or cannot be listed, unless the target is annotated `core.krateo.io/abandon-projected-credentials`. The new `ProjectedCredentials` condition and `status.projectedCredentials` field report what is projected and to where.

**`SpecChangeNoUpdateVerb` / `SpecChangeOutsideCompareScope` read as failed** (#770)

oasgen-provider 1.8.1 split `SpecChangeNotApplied` into two distinct reasons before it shipped. Both now map to `childFailed`; the old literal `SpecChangeNotApplied` is removed from the arm (an unknown `Ready=False` reason falls through to converging, as before).

### Fixes

**Credential leak: a credentialed HTTPS repo was forwarding its credential to cross-origin chart URLs** (#764)

The index entry's chart URL can be on any origin. Previously, the credential was sent there too. plumbing is bumped to v1.119.1, which applies Helm `--pass-credentials` semantics: a download on a different scheme+host+port goes without credentials.

**Hub cluster refused as a remote target (`TargetIsHub`)** (#766)

A `KubernetesTarget` whose `kube-system` UID matches the hub's is now refused before any write, with `Ready=False/TargetIsHub`. Previously, seeding the hub as a remote target could overwrite or delete the hub's own `compositiondefinitions` CRD. CRD writes and teardown deletes are additionally guarded by an ownership label (`core.krateo.io/seeded-by-hub`); objects the seed did not create are never touched.

**Retryable chart-fetch errors hold `Ready` for a grace period before `Unavailable`** (#773)

Transient errors (timeout, connection refused/reset, DNS, 5xx/429) no longer immediately set `Ready=False/Unavailable`. The definition stays Ready and requeues within 15 s; after 3 failures or 2 minutes the condition degrades. The failure count persists in `status.chartFetch` across restarts.

**Stalled `Deployment` reads failed, not converging forever** (#771)

A `Deployment` that is not fully rolled out and carries `Progressing=False/ProgressDeadlineExceeded` now reports `childFailed` with detail `ProgressDeadlineExceeded`, and the parent reads `Ready=False/Unavailable`. A paused Deployment and a fully-ready one with a stale condition are unaffected.


## 2.13.26 — 2026-10-19

## 2.13.26

### Bug fixes

**RBAC binding subjects become stale when a composition's controller identity rotates** — on every composition version bump the controller ServiceAccount is replaced, but the derived `<release>-krateo-rbac` ClusterRoleBinding still names the retired one. The binding grants nothing and logs nothing; the first symptom is "could not get information about the resource: \<kind\>", which reads as a missing CRD. The fix re-subjects every affected binding at the point where the old controller is actually retired (the deployment reconcile that replaces it), so the stale subject is corrected in the same reconcile that creates it rather than waiting for a later Observe cycle. The 2.13.24/2.13.25 path via `cdc` Observe still runs as a fallback but is no longer the primary repair.

No chart change is required — core-provider already holds the necessary RBAC verbs cluster-wide.

### Test improvements

The end-to-end test for the `#66` JSON Patch fix (`TestE2E_PolicyDoesNotDenyQuantityStrings`) had two silent faults that prevented it from ever reproducing the defect it claims:

- The CRD fixture was generated through `GenerateCRD`, which rewrites `type: number` fields to `type: string`. The numeric `cpu` field was therefore a string, the offending value was valid, and the policy never fired.
- The assertion was widened to a whole error family after the exact 057 string failed, allowing a CRD-registration race to satisfy the check with a different error rather than the #66 conversion error.

The fixture is now hand-built (with a note prohibiting regeneration) and two deterministic probes replace the 3-second sleep: `waitPolicyActive` confirms the policy is bound and the apiserver can type the kind before the control arm runs; `waitConversionDenialClears` confirms the control policy has ceased to apply before the shipped arm runs. The arms now reproduce the krateo-057 messages exactly.


## 2.13.25 — 2026-10-14

## 2.13.25

### Bug Fixes

**Policy mutation was broken on every cluster since 2.13.23 (#173, #174)**

The `#66` fix that switched the composition-version `MutatingAdmissionPolicy` from `ApplyConfiguration` to `JSON Patch` only changed `policy.objects()` in Go — both Helm chart templates (`core-provider` and `core-provider-target`) kept the old `ApplyConfiguration` mutation. Every cluster takes its policy from a chart, so no cluster received the fix.

`ApplyConfiguration` converts the entire incoming object to a typed form before merging. A `Quantity` string like `"200m"` in a field the schema types as numeric fails that conversion and the admission webhook **denies the write**. Because the installer's self-heal loop re-applies its whole manifest on every cycle, one such composition wedges the entire umbrella reconcile.

This release ships three coordinated repairs:

1. Both chart templates are updated to the JSON Patch form, byte-identical to `policy.objects()`.
2. The local target now **migrates** an existing legacy policy on reconcile. Previously `upgradeLegacyPolicy` was unreachable on local (management-cluster) targets because it was guarded by `!e.remote`. The migration is non-fatal: it is a stopgap until the chart upgrade lands; the corrected chart is the real repair.
3. A new parity test (`TestChartPolicyMatchesGeneratedPolicy`) parses both chart templates and asserts structural equality against `policy.objects()`, so this class of divergence cannot recur silently.

Additionally, the e2e test was found to carry its own hand-written copy of the policy still on the pre-fix mutation. It now calls `EnsureCompositionVersionPolicy` and asserts the live object is `JSONPatch`. A new differential test (`TestE2E_PolicyDoesNotDenyQuantityStrings`) verifies that the JSON Patch form avoids the conversion failure, not merely that it has a different shape.

A silent bug in `upgradeLegacyPolicy` was also fixed: it returned `nil` on a malformed `spec.mutations`, making a broken policy indistinguishable from "nothing to migrate".

### Documentation

**`krateo.io/composition-version` semantics clarified (#172)**

The label records the served CRD version an instance was **last written through**, not the version it was created at and not evidence of controller ownership. The distinction cost real investigation time during the krateo-057 incident. Comment-only changes at five sites; no behaviour change.

### Tests

**Guard against doc-comment re-parenting (#171)**

A new repository-wide check detects when a declaration's doc comment begins with the name of a *different* declaration in the same file while that other declaration has no doc comment of its own — the exact shape of a silent re-parenting that nearly shipped in `#167`. On its first run it found two additional instances in `deploy/restactionrbac.go` and `restactionrbac/generate.go`, both fixed (comment moves only, no behaviour change).


## 2.13.24 — 2026-10-13

## 2.13.24

### Bug Fixes

**CDC: derived RBAC now granted before the helm operations that require it**

A composition whose ServiceAccount binding had drifted (e.g. after a controller replacement) could not recover through any available code path:

- In `Observe`, the RBAC apply was sequenced after the stuck-release recovery. The recovery's `Rollback` needs `get` on the chart's own kinds, failed without it, and returned before the grant that would have fixed it.
- In `Delete`, the RBAC apply was absent entirely. Because anything with a `deletionTimestamp` exits `Observe` early, `Delete` was the only handler that could repair a deleting composition — and it never tried. In one reported incident (`krateo-057`), the portal composition looped rollback → uninstall every 5 minutes for 22 hours, deleting and recreating the portal's own cluster-admin binding on each pass.

The fix (`applyDerivedRBAC` helper) moves the grant ahead of the stuck-release recovery in `Observe`, and adds the same call in `Delete` between the version-migration check and the stuck-uninstall recovery. `Delete`'s call is non-fatal: if chart-inspector is unavailable during teardown, a `RBACRefreshSkipped` warning is recorded and deletion proceeds on existing grants, avoiding a second class of wedge.

`Create` is unchanged — its ordering was already correct.

### Tests

**chartfs: characterization test pins the `Kind` derivation contract**

Adds a table-driven test that drives the real `GroupVersionKind` derivation through a real `ChartFS` built from an in-memory tarball. The expected values are observed outputs, not predicted ones, so the test catches actual drift in `gvr.go` rather than re-stating the author's mental model of it.

Motivation: three blueprint catalogues (AWS, GCP, Azure — roughly 737 charts sharing a single generator core) reproduce this derivation to produce Composition CRDs. A silent change to `Kind` derivation (e.g. via a `flect` bump transiting through `controller-gen`) would rename every Composition type across all three catalogues at once. This test names the drift at the point it occurs.


## 2.13.19 — 2026-09-30

## 2.13.19

### Bug fixes

**CDC: not-ready children are now named in the Ready condition**

The `Ready` condition previously reported "1 of 86 managed children are not ready" with no way to identify which child. Finding it required sweeping every kind under `composition.krateo.io` and checking individual CRs — ambiguous during a roll because compositions flap `Ready=False` transiently. In one incident this caused three wrong attributions in an evening.

The message now reads: "1 of 86 managed children are not ready: deployments/krateo-system/web". Up to three identifiers are shown, with "+K more" when there are additional failures, matching the existing cap on the `childFailed` branch. The resource kind in the identifier (`secrets/…`, `deployments/…`) also resolves the ambiguity between Kubernetes objects and compositions that "managed children" previously left open.

**CDC: two signals were silently discarded from the rollup**

Two separate values computed on every reconcile were thrown away before reaching the condition:

1. The tier-2 coverage caveat ("N of M managed children not health-evaluated"), introduced in 2.13.15, was unreachable — `resolveReady` never read the message field that carried it. The caveat now appends to the existing phase message rather than competing with it, so "Composition values updated (2 of 86 not health-evaluated)" is possible for the first time.

2. When a RESTAction projected `ready=false`, the rollup's failing-children names were discarded and only the author's message was returned. The fix appends the names from the rollup so both signals appear together. The existing rule (a projected `ready=true` cannot override a positively-observed sick child) is unchanged and is now covered by a test.

### CI

**Stacked PRs now run the full check suite**

Both `release-pullrequest.yaml` and `security.yml` filtered their `pull_request` trigger to `branches: [main]`. A PR targeting any other branch matched neither file and ran nothing — but GitHub rendered the result as a green tick ("All checks have passed"). The branch filter has been removed from the `pull_request` trigger while remaining on `push`. Stacked PRs now run the full matrix, including the e2e suite added in 2.13.17.

Note: already-open stacked PRs will not pick this up until their base branch is updated (GitHub evaluates the trigger from the PR's base branch, not from `main`).


## 2.13.15 — 2026-09-22

## 2.13.15

### Bug fixes

**Compositions with a CronJob (or any chart using the standard `fullname` helper) could not install** — Generated RBAC objects (Role, RoleBinding, ClusterRole, ClusterRoleBinding) were named after the composition, which is also what Helm's conventional `{{ include "chart.fullname" . }}` template produces. Because Helm's install order places Role (21) and RoleBinding (23) before CronJob (34), the chart's own resources deterministically overwrote the generated ones on every attempt: the binding's subject was rewritten from the CDC's ServiceAccount to the chart's, leaving the controller with no link to the Role. The install then failed on the first resource kind the static baseline role did not already cover — appearing as a missing `batch/cronjobs` permission, which was not the real cause. Generated RBAC objects now carry a reserved `-krateo-rbac` suffix that a `fullname` template cannot produce. Additionally, writes into RBAC owned by an existing Helm release are now rejected with an explicit error, turning a previously silent revert into an actionable diagnosis. (#130, #131, #132)

**A composition interrupted during its first create could wedge permanently** — Incomplete-create recovery checked whether the Helm release existed by calling `Observe`, which also computes drift and runs a self-heal apply. If the chart could not converge (e.g. because a missing RBAC rule blocked it), `Observe` returned an error and recovery interpreted that as "cannot determine creation result", refusing permanently. This wedged the composition and simultaneously blocked the reconcile that would have repaired the RBAC. The fix implements `ExistenceChecker` (from `unstructured-runtime` v1.5.0), which queries Helm storage directly for the narrow existence question only — no drift, no apply. A release in any status (including failed or pending) counts as existing, because the question is whether the create landed, not whether it succeeded. (#133)

**`CompositionDefinition` carried no `Ready` condition after a first-reconcile failure** — `Observe`'s error paths returned early without seeding a `Ready=False` condition, so a definition failing its first reconcile showed only `Synced=False`. It was invisible to any sweep filtering on `Ready==False` and read as "still starting" rather than "broken". The condition is now seeded before any work that can fail, and it persists across failures because `Status().Update` is called before the error is propagated. (#131)


## 2.13.14 — 2026-09-22

## 2.13.14

### Documentation

- Added internal reference doc (`docs/internals/cdc-events-and-logs.md`) describing what the CDC (change-data-capture) controller emits: events, structured logs, and the predicates that gate each. Useful for operators debugging reconciliation behaviour or building alerting on top of controller output.

### CI

- Added `.github/workflows/release-notes.yaml` — a trigger shim for the org-wide reusable workflow that auto-generates release notes on a release tag. No operator action required.

### Dependency updates

- `google.golang.org/grpc` bumped from 1.82.1–1.83.0 to **1.83.2** across `core-provider`, `chart-inspector`, and `composition-dynamic-controller`.
- `github.com/containerd/containerd` bumped from 1.7.33 to **1.7.35**.
- `go.opentelemetry.io/otel/sdk` and `otlptrace/otlptracehttp` bumped from 1.44.0 to **1.45.0**; `otlptrace/otlptracegrpc` bumped from 1.34.0 to **1.45.0**.


