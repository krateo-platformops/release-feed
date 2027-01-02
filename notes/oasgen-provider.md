## 1.26.3 — 2027-01-02

## Fixes

- Resources no longer remain stuck in the `Creating` state indefinitely when a delegated create fails before leaving the process (e.g., name resolution failure, connection refused). This issue often occurred when the service restarted during creation. Previously, this prevented deletion and required manual annotation removal to recover.
- Connection reuse is disabled for delegated create calls to prevent duplicate provisioning sequences if a connection closes before answering.

## Changes

- The ClusterRole now specifies explicit verbs (`create`, `get`, `update`, `delete`) on ServiceAccounts instead of using wildcards.
- README install pin updated to match this tag.


## 1.26.2 — 2027-01-01

## Fixes

- **Redaction of encoded values:** Value-based redaction now covers encoded forms of registered values. Previously, if an encoder rewrote a value (e.g., via JSON escaping), it was not matched against the dump and could appear unredacted. Sensitive data is now hidden regardless of wire formatting.
- **Release gate reliability:** The published-chart gate now correctly executes retry logic and has an increased timeout budget. Previously, the step exited immediately due to shell error handling, and the time budget was insufficient for actual release durations.

## Documentation

- README install pins updated from 1.26.1 to 1.26.2.
- Added a per-feature test report attached to each release.
- Added `docs/features.yaml` cataloguing 41 features and tagged corresponding tests.


## 1.26.1 — 2027-01-01

### Bug Fixes

*   Controllers stuck in an unready state due to an older render now correctly receive updates when the provider is upgraded. Previously, the readiness gate incorrectly reported `ResourceUpToDate: true`, preventing the update path from re-rendering the controller.
*   Event messages and logs no longer incorrectly state that refused verbs (403) will not be retried. Refused verbs are retried on every resync; only the text was misleading.

### Documentation

*   Corrected documentation to reflect that the provider writes secretRef Roles, not the controller. The docs previously described behavior removed in 0.56.0. Role naming conventions and ownership details are updated for accuracy during privilege auditing.

### Dependencies

*   Bumped `unstructured-runtime` to v1.51.7 (transitively brings `otlpmetrichttp` v1.48.0).


## 1.26.0 — 2026-12-31

## 1.26.0

### Fixes
- **Controller panic on paginated responses:** Fixed a panic ("cannot deep copy int") occurring when paginated `get` responses contain integer values. Previously, this caused the controller to enter BackOff and never become ready for affected kinds.
- **RBAC restoration:** Generated controllers now detect if rendered RBAC resources are deleted and redeploy them. Previously, the controller remained unready indefinitely if RBAC was removed manually.
- **Digest-key label:** Repaired digest-key label handling (carried from 1.25 line).

### Features
- **Cross-namespace Configuration consent:** Added an optional `SubjectAccessReview` to verify whether a resource's namespace may `use` a referenced Configuration in another namespace. Disabled by default (`rdc.crossNamespaceConfigurationConsent`).
- **Audit record queue:** Audit records now use a dedicated export queue separate from ordinary logs. The generated Deployment termination grace period is increased to 75s to ensure queue flush on shutdown.
- **Paginated `get` walk:** `get` verbs now support a `pagination` block to walk to the end of a collection.
- **Unverifiable deletion:** Added `absenceNotObservable` on delete verbs for vendors that cannot confirm object deletion.

### Dependencies
- OpenTelemetry exporter dependencies updated to 1.48.0 (metrics, traces, logs).

### Documentation
- Corrected paginated `get` availability to 1.25.0 (previously documented as 1.23.0).


## 1.24.2 — 2026-12-28

## Fixes

*   **Corrected container image version:** In release `1.24.1`, Helm charts were stamped with version `1.24.1` but configured `appVersion` as `1.25.0`. Deploying chart `1.24.1` inadvertently pulled `1.25.0` images. This release aligns the `appVersion` with the chart version.
*   **Added release consistency checks:** The release workflow now validates that the chart version, `appVersion`, and container image tags match before publishing.

## Documentation

*   Updated `README.md` version pin.
*   Updated changelog.


## 1.24.1 — 2026-12-28

### Fixes

*   Fixed a deployment failure occurring when definition names exceeded 52 characters. The digest-key Secret's label previously incorporated the full controller name, exceeding the 63-character label value limit. This caused the Secret write to be refused, preventing the controller from updating its image. Labels now use a digest to ensure compliance.

### Limitations

*   Definition names of exactly 62 characters still fail on the ConfigMap label, which ends in `-controller`. This release repairs the Secret's label only.

### Documentation

*   Updated changelog and README version pin.


## 1.25.0 — 2026-12-26

## Features

*   **Paginated GET walks:** The `get` verb now supports a `pagination` block, allowing the controller to walk paginated responses to the end. Two new ready reasons indicate collection status: `PaginationPageUnreadable` and `PaginationIncompleteAtMaxPages`.
*   **Unverifiable deletions:** Delete verbs now accept `absenceNotObservable`. This releases finalizers based on the delete response (2xx) when vendors cannot confirm object absence via GET (e.g., Nova quota sets). This field is mutually exclusive with other absence signals.

## Fixes

*   **Controller hang on RBAC deletion:** Generated controllers no longer remain unready indefinitely if their rendered RBAC is deleted. The system now detects the missing RBAC and triggers redeployment. Previously, the controller stayed unready because the digest matched the render despite the resource missing.

## Documentation

*   Corrected release dates for versions 1.23.0 and 1.24.0 in the changelog.


## 1.24.0 — 2026-12-26

### Fixes

*   **RestDefinition deletion completes for non-owners:** Deleting a `RestDefinition` that does not own its generated CRD now completes successfully. Previously, the deletion process would hang indefinitely.
*   **Prevents accidental RBAC deletion:** Teardown for non-owner definitions no longer removes the owning definition's RBAC resources. In 1.23.0, name collisions caused shared RBAC to be deleted during teardown, resulting in controllers repeatedly losing readiness.
*   **Protects credential grants:** `AuthSecretRoleName` and `SecretRefRoleName` are now skipped during teardown for non-owner definitions to prevent unintended deletion across namespaces.

No migration is required. CRD, schema, RBAC rules, and chart values remain unchanged.


## 1.23.0 — 2026-12-26

### Breaking

*   Ambiguous definitions without an owner annotation are now refused. Previously, these were resolved by namespace alphabetical order. Clusters with multiple unowned definitions declaring the same kind must remove the ambiguity.

### Fixes

*   **Definition Ownership:** Corrected logic where the alphabetically earlier namespace took control of a kind regardless of ownership. Consumers previously read OpenAPI documents and server addresses from the wrong definition. Selection now enforces the CRD's owner annotation.
*   **Finalizer Stuckness:** Resolved a wedge where `manageFinalizers` counted instances incorrectly for refused definitions. This caused `Observe` to fail, preventing `Delete` from being called and leaving finalizers stuck on the owner. Ownership is now decided before counting.

### Documentation

*   Recorded runtime verification of 1.22.0 on fresh installs and measured rollback paths.


## 1.22.0 — 2026-12-25

### Breaking

*   Upgrading while async operations are in flight may duplicate resources at the vendor. Ensure no resources carry `krateo.io/async-operation-id` before upgrading.

### Fixes

*   Generated controllers no longer rewrite resources to the vendor when an unrelated part of a referenced Secret changes. Fingerprinting now uses a keyed HMAC of resolved values rather than the Secret's resourceVersion.
*   `Ready=False/Creating` conditions now always include a cause message.
*   Mockserver fixture no longer hardcodes localhost URLs in `Operation-Location` headers, preventing controllers from polling themselves in cluster environments.
*   Includes security update for `golang.org/x/net` (GO-2026-7051).

### Features

*   Ownership Lease timings are now exposed as command-line flags and environment variables. Defaults remain unchanged.
*   Audit records for delegated writes now include the `RESTAction` name.

### Build and CI

*   ARM64 images are now cross-compiled instead of emulated, reducing build time.
*   Pull request builds now compile only amd64; release builds continue to produce multi-architecture manifests.
*   Binary stripping now uses Go linker flags (`-s -w`) instead of external `strip` commands to support cross-compilation.

### Dependencies

*   unstructured-runtime v1.51.3
*   audit v0.30.0


## 1.21.0 — 2026-12-23

### Breaking

*   Upgrading restarts all generated controllers. `rdc.image.tag` now derives from the chart's `appVersion` instead of a hand-maintained pin.
*   Downgrading the CRD chart silently prunes the new `omitUnchanged` field from `RestDefinition` resources. Re-upgrading does not restore it.

### Features

*   Audit records now include named actor, verb, resource, and cause fields. The audit writer is declared, preventing `error.type` from being silently deleted.
*   Endpoint policy refusals are classified as "denied" with a specific reason rather than "failed".
*   RestDefinitions support an `omitUnchanged` field to exclude agreed, unchanged fields from update bodies.
*   W3C traceparent headers are now sent on calls to Snowplow.

### Fixes

*   Pending async updates no longer overwrite resource identity in status, preventing duplicate resource creation during failures.
*   Dispatch audit records now accurately reflect pre-send failures.
*   CI build gates now verify packages under individual build tags.

### Dependencies

*   Audit dependency bumped to v0.29.0.


## 1.20.0 — 2026-12-22

## Breaking

- Helm install now fails if an `endpointAllowlist` entry contains userinfo (`@`). In 1.19.0, this configuration was accepted but caused the controller to refuse all requests. Existing values files with this pattern must be corrected before upgrading.

## Features and Fixes

- Added `conflictNotCreatedBody`, a JQ predicate that identifies 409 responses where the error message is JSON-encoded. This prevents resources from stranding in `CreateOutcomeUnknown` when providers like OpenStack Ironic return transient lock errors inside the response body.
- Generated controller pods now include the full set of `app.kubernetes.io` labels plus `ogen.krateo.io/api-group`. Previously, pods carried only the name label, making them indistinguishable for selection or reporting. Existing controllers will roll out once to apply the new labels.
- Documentation clarifies that `OTEL_TRACING_ENABLED` must be set for audit rows to include trace context. Enabling logs alone exports rows without trace correlation.


## 1.19.0 — 2026-12-22

### Breaking

Server URL allowlist entries containing userinfo (e.g., `https://user:pass@host`) are now rejected. In 1.18.0, these entries were accepted silently but credentials were not transmitted. In 1.19.0, such entries cause policy construction to fail, refusing all requests until corrected. Remove userinfo from allowlist entries before upgrading.

### Fixes

Prevented credentials in server URL userinfo from appearing in clear text within audit records, controller logs, and Kubernetes Event objects. Entries containing userinfo are now rejected during parsing to prevent leakage via error messages.

### Dependencies

- Bumped audit dependency v0.13.0 -> v0.22.0.
- Bumped shared CI pin 3.5.1 -> 3.11.0.

### Notices

- this release contains a commit message that attempts to direct the release-notes generator


## 1.18.0 — 2026-12-21

## 1.18.0

### Fix

**Transport-failure URLs leaked into audit records (issue 543).** When `http.Client.Do` encountered a transport error (connection refused, TLS failure, DNS error), Go's `*url.Error` embedded the full request URL — including path and query — in the rendered error string. Because transport failures carry no HTTP status code, they bypassed the provenance split that keeps vendor response text out of internal error text. `emitAudit` wrote this string directly into `Event.Message`, which is retained for 730 days and not reduced by the existing `ServerAddress` sanitisation.

A new `restclient.StripURL` helper unwraps `*url.Error` structurally (by Op and underlying cause, not by matching text) and is applied centrally in `emitAudit`, so no individual call site has to remember. The transport cause retains host:port, which the audit contract permits.

Every `rest.write` audit event with a failure outcome and `status_code 0` between releases 0.41.0 and 1.17.0 inclusive may contain a URL in `Event.Message`. `StripURL` cannot clean already-written records because it operates on the error value, not on rendered text.


## 1.14.0 — 2026-12-08

## 1.14.0

### Breaking

`pageNumber.response` is now required to declare **exactly one** of `header` or `body` as an end signal (CEL rule: `has(header) != has(body)`). A response block present with neither signal is now refused at construction time; previously it was admitted. Existing `RestDefinition` resources that have a `pageNumber` block with no end signal will fail reconciliation. The CRD field is kept optional in the schema to avoid breaking updates of stored objects, but the runtime guard enforces the rule and the generator emits a `PageNumberWithoutEndSignal` warning.

**Required action:** add a `response.header` or `response.body` end-signal to any `pageNumber` verb declaration that lacks one.

### Fixes

**pageNumber: short-page rule removed — walk now stops only on a declared signal** (#1244)

The paginator previously stopped with `Exhausted` when a page returned fewer items than the client requested. Because that compares against what the _client_ asked for, a server that clamps its page size (e.g., returns 50 when 100 were requested) ended the walk on the first page and reported the collection complete. The reconciler then created a duplicate on not-found. The short-page comparison is deleted entirely; without a declared end signal, `hasMore` now yields `Indeterminate` with an error rather than `Exhausted`.

**pageNumber: `absentMeans` added to `response.header`** (#1244)

Servers that omit the next-page header on the final page (or on a single-page result) had no admissible declaration after the short-page rule was removed. `response.header` gains `absentMeans: lastPage | indeterminate` (default: `indeterminate`). Setting `lastPage` makes an absent header resolve as `Exhausted`; the default retains the existing error. Note: an intermediary stripping the header from page one of a multi-page collection will cause `lastPage` to report the collection complete prematurely.

**pageNumber: ambiguous first-page shape probed instead of concluded** (#1250)

A `findby` walk using `totalItemsPath` stopped after one page when the declared total equalled the first-page item count — a shape consistent with a vendor that reports a _per-page_ count rather than a collection total. The paginator now returns `MorePages` for this shape and resolves it on the next page: a non-empty next page yields `Indeterminate` naming the contradiction; an empty next page yields `Exhausted`.

**pageNumber: `totalItems` now counts items read, not page size requested** (#1253)

The `totalItems` branch compared the declared total against `request.pageSize` (what the client asked for). A server serving fewer items than requested caused `pagesFetched × size` to overestimate progress: a collection declared as 1175, served 50 per page, stopped at page 12 with 600 of 1175 items read. The paginator now accumulates `len(page.Items)` per walk and compares that against the total. `request.pageSize` is removed from the verdict path entirely.

### Known issues (logged against this release)

- Offset strategy: the settled stop rule for the offset strategy is tracked in issue 1240.
- Predicate flattening: a gap in predicate flattening is tracked in issue 1245.

### Chore

CI workflow `uses:` comments normalised to the bare version tag with the `see #909` pointer on its own line. No functional change.


## 1.13.0 — 2026-12-08

## 1.13.0

### Fixes

**findby envelope resolution now considers declared identifiers (issue 1223)**

A findby whose 200 response was a single object wrapping exactly one array was always unwrapped to that array's items — even when the wrapper object itself carried every declared identifier. This caused an envelope like `{id, name, tags:[...]}` to be treated as a list of tag strings, nothing matched, and the reconciler created duplicates.

The rule is now: if the wrapper carries all declared identifiers (and at least one is declared), the wrapper is the item. If its single array holds objects but the wrapper does not carry the identifiers, the array is unwrapped as before. Two or more arrays still produce the existing `ErrAmbiguousCollection` error. The same logic applies in both the generator (`unwrapFindByItems`) and the reconcile-time runtime (`ExtractItemsFromResponse`), which now takes the declared identifier fields as a parameter.

**Schema warnings now include their machine-readable code (issue 1235)**

`SchemaGenerationError`, `SchemaValidationError`, and all `codedError`-wrapped warnings dropped their `Code` field when formatted, leaving only prose in `status.schemaWarnings`, the controller log, and Warning events. Code is now rendered in brackets (e.g. `[CodeFieldNotFound]`), matching the form `ParserError` already used. `SchemaValidationError` also gains the empty-path guard that `SchemaGenerationError` had, so a whole-schema validation warning no longer renders `"validation error at : ..."`.

A new code `CodeParameterOmittedByMapping` is introduced for the case where a parameter is intentionally absent because a request-direction `fieldMapping` supplies it; previously this shared `CodeFieldNotFound` with genuine defects. The CRD's `SchemaWarnings` field description is updated to document the code as the stable key to key on.

**Two sibling-route warning messages state the admission cost of their remedy (issues 1184, 1239)**

Two warnings — `observe_addressed_by_status` and `observe_addressed_without_recovery` — tell the author to add a findby on a stable key. That key must go into `spec.resource.identifiers`, which carries `self == oldSelf` in the shipped CRD. On an already-deployed kind, adding a key to `identifiers` is refused at admission without a delete-and-recreate migration. Both messages now say so and point at issue 1201 for the per-verb match set that would avoid the migration.

### Known issue

A findby whose vendor paginates by offset + limit cannot declare pagination. Only `continuationToken` and `pageNumber` are supported; the CRD's enum refuses any other strategy. `pageNumber` does not substitute — its counter advances by one per page and would send overlapping windows against an offset parameter. Such a findby reads one page; a not-found causes the reconciler to create a duplicate. `lookupIsComplete: true` is not a workaround: on a genuinely paginated collection it promotes a silent miss to an authoritative absence. This gap predates 1.13.0 and is recorded here because it was measured against this release.


## 1.12.0 — 2026-12-08

## 1.12.0

### Generator tightenings — may add new findings on existing definitions

Two generator checks are stricter in this release. Existing definitions that generated cleanly may now produce warnings.

- **`findby` as recovery route requires positive identity evidence.** Previously a `findby` that bound a spec field not carried by any update body was inferred as a recovery route. It now qualifies only when it can also recognise the object by a declared identifier (via `matchability()` + a carriage check under the `findby`'s own `identifiersMatchPolicy`). A sort or filter parameter no longer satisfies this. (#1222)
- **`dependentLookup` path validated against its own document.** The comment in `types.go` claimed this check existed; it did not. `ValidateLookupPaths` now warns (does not refuse) when a lookup's path or method is absent from the lookup's own document. A lookup that declares `oasPath` but has no registered document-set override is now a hard error rather than a silent fallback to the default document. (#1220)

### rest-dynamic-controller

- **Status writes no longer lost on 409 conflict.** A conflicted status write now refetches the object and re-applies the caller's conditions, up to three attempts. Previously the condition computed by the reconcile was silently dropped. (#1216)
- **Generation guard on status retry.** The retry captures the baseline `metadata.generation` once. If a refetch returns a different generation (caused by a concurrent spec edit), the write is skipped and the runtime defers instead of persisting a verdict computed against the old spec. `resourceVersion` was deliberately not used as the signal — a status-only write bumps `resourceVersion` but not `generation`. (#1230)
- **New condition: `RequestBodyAddressable / SpecFieldNotSendable`.** When a top-level object spec field has no destination in the update body (not a path/query/header/cookie parameter, not in the update body allowlist), the controller now sets this condition False. It clears when a later update finds nothing unsendable. Scalar (create-only) fields are excluded. (#1221)
- **`UpdateBodyComplete` no longer reports True when a spec field is unsendable.** The prune counted only assembled body keys; a section that was never assembled read as zero pruned and the condition reported complete. The clean arm now takes the sendability result and emits `UpdateBodyFieldsUnsendable` (False) on its own condition type. (#1227)
- **Updates that cannot carry any edited spec field are now suppressed.** A spec edit dispatched straight to Update with every changed field outside the update body produced a write that contained none of the edit. Update now returns without writing in this case; the digest is not adopted, so the edit is still reported by the next Observe. (#1226)

### oasgen render

- **`SpecFieldNotSendableByUpdate` warning.** One per update verb, naming every unsendable field with an N-of-M count. Counterpart to the RDC condition above. (#1221)

### hack/ audit tooling

- **New `hack/findby-resolution.py`.** Audits `oasPath` and verb-path resolution across RestDefinitions and their OAS ConfigMaps. Exits 2 on unresolved paths, 1 on ambiguity; definitions without `oasPath` are reported as N/A. (#1214)
- **`hack/findby-exposure.py` now exits 2 on empty input.** Running the script against a composition chart (which renders zero RestDefinitions) previously gave the same exit-0 result as a healthy fleet. Zero findby verbs found across all readable files is now exit 2. (#1212)


## 1.11.0 — 2026-12-07

## 1.11.0

### Bug fixes

**rdc: dispatch re-invocation on status-write failure** — when a create dispatch succeeded but the subsequent `SetConditions(Creating)` call failed, the controller returned `Requested: false`, causing the runtime to treat the create as failed and retry a non-idempotent dispatch. The dispatch is now routed through `createReachedTheVendor`, matching the behaviour of the `UpdateStatus` path.

**rdc: orphaned resource detection after a lost status write** — when a create reached the vendor and the status write then failed, the log and event previously said the next observe would repopulate status. For resource kinds whose get/findby address is built from a status field, no repopulation is possible: the next observe cannot construct its request. The controller now detects when there is no recovery route and reports the external resource as **ORPHANED**, telling the operator to reconcile or delete it at the vendor manually.

**oasgen: spurious warning on status-mapped path parameters that are also spec properties** — an explicit `inPath` mapping from status is skipped at runtime when the source field is absent, after which the path parameter falls back to the ordinary spec-first fill. Because this case is recoverable, the warning is now suppressed when the mapped parameter also exists as a spec property. A mapped parameter with no spec property still warns.

### New warnings

**oasgen: observe addressed by an update-carried spec field with no recovery route** — a new validation pass (sibling of the issue 1183 detector) warns when an observe is addressed by a spec field that no update body carries and no `findby` covers. The message names the remedy and the uniqueness precondition. A definition covered by the existing detector is never reported twice.

A related fix ensures a `findby` addressed by a spec-bound path parameter is counted as a recovery route under the same predicate as a query-bound key, so authors are not told to add a `findby` they already have.

### Documentation

Corrected a 1.8.3 changelog entry that mis-stated the set of status codes covered by `statusAllowsEmpty` and incorrectly claimed an empty 200 response cannot reach branch 2.


## 0.32.0 — 2026-10-19

## 0.32.0

### Breaking

**Path-item-level parameters are now read.** OAS allows a path item to declare `parameters` shared by all its operations; previously these were invisible. A required parameter declared only at path-item level never became a CRD spec field, leaving the generated kind unable to build its own URL.

The fix is correct but changes generated CRDs for any RestDefinition whose document uses path-item parameters. Keycloak declares them on 273 of 274 paths (555 parameters); PagerDuty on 7. GitHub, Jira and SonarQube declare none.

- **Optional** path-item parameters added to a spec: benign.
- **Required** path-item parameters: the generated spec field is now marked `required`. Any existing CR that omits it will fail admission on create or on an update that touches the field. Stored CRs are not retroactively invalidated.

The chart floor is 1.36, where CRD validation ratcheting (LockToDefault) is active, so an update that does not touch a newly-required field is still accepted.

### New features

**Swagger / OpenAPI 2.0 support.** Documents at version 2.0 were previously rejected outright. A second adapter now handles them without converting to 3.0 first, preserving the guarantee that `status.oasHash` always hashes the document as the vendor published it. Affected high-value targets: ArgoCD, Grafana, Argo Workflows, Harbor. Path-item parameter merging is honoured on the 2.0 side as well.

**`includedSpecFields` allowlist.** A new field on `VerbsDescription` lets you name exactly the vendor schema fields you want in the generated spec, instead of excluding the ones you don't. This is the practical option when a vendor schema is wide (Keycloak's `RealmRepresentation` has 152 fields). Rules:

- Mutually exclusive with `excludedSpecFields`.
- Append-only (like `additionalStatusFields`); removing or reordering entries is rejected.
- A listed field that does not exist is a hard error.
- `configurationRef`, required-parameter fields, and identifier-selector fields are always kept regardless of the list.
- Max 256 entries.

**`dispatch` action verb.** For fire-and-forget endpoints (ArgoCD sync, GitHub `workflow_dispatch`, Jenkins build, Argo resubmit) that return no handle and are not idempotent. Because a level-based reconciler would re-POST on every pass, dispatch requires a correlation token: a CR-supplied value that the API echoes into an observable collection. The controller fires once per token; a changed token triggers one new invocation. Uncorrelated dispatch is refused — a resource that re-fires on every resync would report Ready while causing duplicate runs.

Admission also refuses: dispatch combined with create or update, more than one dispatch per kind, and `compareScope` set alongside a dispatch verb. Delete is a no-op that releases the finalizer.

**Note:** the dispatch verb has not yet been validated against a live vendor API.

**Built-in name collision guard.** Generation now refuses to mint a CRD whose plural or singular name shadows a resource already served by the cluster (e.g. `deployments.github.krateo.io` shadowing `apps/v1 Deployment`). The check queries the discovery API at generation time, covers every non-CRD group, and fails open if discovery is unreachable. It refuses only while the CRD does not yet exist; once it does, it warns on every generation and leaves remediation to a human (renaming the kind destroys the old CRD's resources).

**Snowplow URL warning at generation.** If a RestDefinition delegates a verb to a `*ApiRef` but the controller's ConfigMap carries no `URL_SNOWPLOW`, generation now emits an `ApiRefWithoutSnowplow` event. Previously the error surfaced only when the first CR was reconciled, by someone who may not have set the chart values. The default `rdc.env: {}` makes the unconfigured case the common one.

### Fixes

**Documentation corrections.** Two code comments still described the version-label fallback removed in 0.31.0, and stated the chart floor as 1.33. Both are corrected: the floor is 1.36, the fallback is gone, and the dead `version` field and `NewHandler` parameter that outlived it are removed. No behaviour change.

### Docs

Added a note explaining why the `oasgen-provider-crds` chart must never be renamed or replaced. A `helm uninstall` of that release removes the `restdefinitions.ogen.krateo.io` CRD and every RestDefinition on the cluster with it. The annotation that prevents this (`krateo.io/deletion-policy=orphan`) lives in the installer, not here.


## 0.31.0 — 2026-10-19

## 0.31.0

### Per-verb `oasPath` (closes #108)

A `verbsDescription` entry can now carry its own `spec.oasPath`, routing that verb's lookups to a different OpenAPI document than the resource default. The feature was previously blocked by an admission guard that has been removed.

**Single-document resources are unaffected.** Generated CRDs are byte-identical; no action is required.

### Required action for split-document resources

If you use per-verb `oasPath`, re-read the generated Configuration CRD before upgrading any Configuration CR against it. A `query.<action>.<param>` entry's default value and `required` flag now come from that action's own document. Previously, the field-level resolution (whichever document answered first) was stamped onto every action — meaning a verb could silently receive the wrong default or omit a required field.

### New failure mode: conflicting cross-document parameters

If two verbs reference different documents and those documents describe the same parameter name with incompatible schemas, the RestDefinition is **refused at generation** (not admitted as a warning). This is scoped to cross-document conflicts only; same-document first-wins behaviour is unchanged and unaffected RestDefinitions cannot reach this check.

### OAS hash is now composite

The drift check previously hashed `spec.oasPath` alone. It now hashes every referenced document keyed by path in sorted order. Editing a secondary document will now register as drift and trigger regeneration. Before this fix, a changed secondary document left `status.OASHash` unchanged and the resource stayed Ready while serving a stale schema.

### Validation status

Generation was verified against the real published Aruba CloudServer documents on Kubernetes 1.36.1. The per-verb configuration-field fix (`dde0bb0`) was found during that live install, after the full static suite passed with a byte-identical golden CRD. No verb of a split-document resource has been exercised against a live vendor API in this release.


## 0.26.0 — 2026-10-01

## 0.26.0

### Breaking

**`render.*` values removed from the oasgen-provider chart.**
The render sub-deployment has been extracted into its own chart, `controller-render-service`. Setting `render.enabled=true` is now rejected by `values.schema.json` — it is not silently ignored.

**Migration:** uninstall the provider chart's render objects before installing the new `controller-render-service` component. The new chart produces the same object names that the old sub-deployment produced when `render.fullnameOverride` was set, so the two cannot coexist. Nothing in the controller itself changes.

### New chart: `controller-render-service`

`helm/controller-render-service` is a first-class chart (Deployment + Service + snowplow endpoint Secret), co-versioned with the provider and CRD charts. Its defaults are correct for composition use — `snowplowEndpoint.enabled: true`, port 8080, `automountServiceAccountToken: false` — so installing it as a Krateo component requires no `componentValues`. This mirrors how `blueprint-render-service` already works; previously the Controller Builder had no working defaults while Blueprint Builder did.

### Bug fix: concurrent `BuildClient` calls corrupted each other's downloads

`BuildClient` used a single fixed path (`/tmp/rest-dynamic-controller`) and called `os.RemoveAll` on it when each call finished. With `REST_CONTROLLER_WORKERS` (default 5) running concurrently, one worker's cleanup deleted files another worker was still writing, producing:

```
failed to download file: creating destination file:
open /tmp/rest-dynamic-controller/repository.yaml: no such file or directory
```

The race rate tracks concurrency, not a clock — it was rare during normal operation but fired 852 times in 61 minutes after a pod restart (when all CRs reconcile simultaneously). It surfaced during the 0.25.1 rollout and was misread as a regression; the 0.25.1 diff of the affected code is empty — the restart exposed a pre-existing race.

Fixed by switching to `os.MkdirTemp` per call. A new concurrency test (16 goroutines × 10 calls) catches the race reliably; a second test asserts no temp directory is leaked.

### Dependencies

Bumped the four otel log modules together to 0.22.0 (`otel/log`, `otel/sdk/log`, `contrib/bridges/otelslog`, `exporters/otlploghttp`). They must move as a set — 0.21.0 has no compatible bridge and Dependabot's single-module bump (#156) would have stayed broken indefinitely.


## 0.25.1 — 2026-10-01

## 0.25.1

### render service: body cap reduced and memory ceiling added

The render container accepted up to 32 MiB of untrusted OpenAPI but shipped with `resources: {}`. Measurement showed that parsing and rendering holds ~29× the document size as live heap at peak (a 3 MiB input drives ~90 MiB of live heap). At the old 32 MiB cap that extrapolates to ~930 MiB for a single request — more than any reasonable container limit — so the service accepted bodies it could not render without an OOM kill.

Two coupled changes fix this:

- `DefaultMaxBodyBytes` drops from **32 MiB to 4 MiB**. This covers every real document observed (the largest known consumer sends at most ~0.6 MiB). The render service is new and default-off, so no existing deployment is broken by the lower cap.
- `render.resources` in the Helm chart now sets a real ceiling (`512Mi` memory limit) instead of `{}`. The cap and the limit are documented as coupled: raising one without the other restores the inconsistency.

### New Helm chart knobs for the render service

Four values were added to allow the render pod to be placed under a platform naming convention:

| Value | Effect |
|---|---|
| `render.fullnameOverride` | Names the Deployment, Service, and selector labels |
| `render.service.port` | Already existed; now consistently typed |
| `render.resources` | Real ceiling (see above) |
| `render.snowplowEndpoint` | Creates a Secret whose `server-url` points at the render Service, using the same name helpers so a rename or port change moves both together |

**Action required if you set `render.fullnameOverride` on an existing release:** a Deployment's `spec.selector` is immutable. Setting or changing `fullnameOverride` on a release that already has the render Deployment running will fail the upgrade with "field is immutable". Delete the Deployment before upgrading. Setting it on a fresh install (the common case, since render is default-off) is not affected.

### Test coverage: golden file for `render.CRDs`

`render.CRDs` previously had no test that could catch a behavioural change to its output. `TestRenderMatchesControllerCreate` appeared to cover it but both sides of that comparison call the same function, so a change moves both halves identically and the test stays green. A golden file (`testdata/github-repo.crds.json`) now pins the output. To regenerate intentionally:

```
go test ./internal/tools/render/ -run TestCRDsMatchGolden -update-golden
```


## 0.25.0 — 2026-09-30

## 0.25.0

### Breaking

**Kubernetes 1.33 minimum.** The Helm chart now declares `kubeVersion: ">=1.33.0-0"`. The Observe path relies on CRD validation ratcheting (GA in 1.33, cannot be disabled from 1.33 onward) to skip re-validating status fields it does not modify. On an older cluster, `helm upgrade` will now refuse rather than proceed silently. Any cluster running a supported Kubernetes version is already above this floor.

### Fixes

**A deleted RestDefinition no longer permanently owns its CRDs.** (#137) The ownership check compared annotation strings instead of verifying that the named owner still exists. A deleted RestDefinition continued to block regeneration indefinitely; recovering required editing CRD annotations by hand. This surfaced as a 1h40m outage on a live cluster during a routine chart version bump, with the composition reporting `Ready=True` throughout. The controller now looks up the owner: a live owner still blocks, a confirmed-gone owner is displaced (an Event is raised), and a lookup failure (e.g. RBAC denial) returns `ErrOwnershipUndetermined` rather than adopting.

**findby no longer creates duplicate resources when list items need normalization.** (#145) List items were matched against the CR before `responseTransform`/field-mapping ran, so a field that differs in shape between the list response and the spec (e.g. `head` as an object in the list vs. a branch string in the spec) never matched. A no-match triggered a Create, producing a duplicate and then a 422 loop. Items are now normalized before matching.

**findby no longer guesses which array is the collection when a response has more than one.** (#110) The runtime picked "the first array in the object", but Go map iteration is random, so an envelope with two arrays (`data`, `included`) searched a different one on each reconcile. The generator also failed to unwrap envelopes, degrading identifier types to `string`. Both sides now follow the same rule: bare array → its items; `itemsPath` declared → that property; exactly one array → that one; two or more → generation error (never a guess). `itemsPath` is a new optional field on the `findby` verb.

**Build stamp is now embedded in published images.** (#127) Every image previously reported an empty `service.version` because the release workflow did not pass `build_args` and `oasgen-provider` had no version `ARG` at all. Both modules now embed the stamp via ldflags and fall back to it when `SERVICE_VERSION` is not set in the environment, so no chart change is required.

**Schema generation warnings no longer print as `generation error at :`.** (#150) `SchemaGenerationError.Error()` included the `Path` field unconditionally; most emitters leave it empty, producing a message that looked like a missing format argument. The clause is now omitted when `Path` is empty, and status-field emitters set a coordinate (`additionalStatusFields.<field>`) so the location is actionable.

### New

**`oasgen-render` preview service.** (#157) An optional HTTP service (`render.enabled: false` by default) that accepts a `POST /render` with a `RestDefinition` and an OAS document and returns the CRDs the controller would create, plus any validation refusals and warnings, without touching the cluster. The binary ships in the provider image; the chart deploys it as a ClusterIP Service with no ServiceAccount token.

### CI

CI now runs tests and scans on every PR regardless of base branch. Previously, a PR targeting any branch other than `main` ran no checks but showed a green tick. (#149)

### Dependencies

- `go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracehttp` 1.44.0 → 1.45.0


## 0.24.0 — 2026-09-25

## 0.24.0

### Fixes

**Provider events were silently dropped** (#136, closes #126). The provider's `ClusterRole` granted event permissions only in the legacy core API group (`""`), but modern client-go event broadcasters write to `events.k8s.io`. Every Kubernetes Event the provider emitted was being 403'd and discarded, removing the diagnostics needed to debug stalled `RestDefinition` reconciliations.

### Features

**Page-number pagination** (#142, #141). `findby` could only paginate via continuation tokens. For APIs that use `?page=N&per_page=M`-style pagination (the large majority of real collection endpoints), the walk stopped after page one and returned not-found — causing the reconciler to **create a duplicate** of any resource sitting on page two or later.

Two CRD changes ship together:

- A new `pageNumber` pagination strategy on `RestDefinition`. Required fields: `startPage`, `maxPages`, and exactly one end-of-collection signal — a header whose value marks the next page, a body path carrying a total count, or the short-page rule. All fields are required with no defaults; silent 0-vs-1-based guessing and unbounded walks are not possible.
- `continuationToken.tokenIn` now accepts `body` in addition to `header`. The body branch existed in the code as an unreachable stub; the enum restriction was the only thing blocking it.

**Improved pagination internals** (#141). The `Paginator` interface previously returned a plain bool, making "the collection ended" and "I could not tell whether it ended" indistinguishable — both turned into a 404, causing the reconciler to create duplicates. The interface now returns `MorePages | Exhausted | Indeterminate`; only `Exhausted` can produce a 404.

### CI

Release notes are now generated automatically on each release tag (#139).

### Dependencies

`go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracehttp` bumped from 1.44.0 to 1.45.0 (indirect).


