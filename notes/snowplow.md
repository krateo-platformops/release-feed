## 1.12.100 — 2026-12-26

### Operational Changes

**Secrets Recovery**
Pods no longer require a restart if the initial Secrets LIST or WATCH fails. The in-memory Secrets cache now recovers automatically after the next successful list. During recovery, `/refreshes` and browser telemetry endpoints return 503 with `Retry-After`. `/health`, `/readyz`, and `/call` are unaffected. New metrics `snowplow_sign_in_unknown_total` and state `secrets_watch_broken` are available.

**Logging Redaction**
API server text and request bodies are removed from all log outputs to reduce sensitivity. This affects debug lines, error messages, and client-go logs which now route through slog. Log parsers expecting raw API server responses or bodies may need adjustment.

### Fixes

**CSV Export**
Plain negative numbers (e.g., `-1.5000`) in CSV exports no longer include a leading apostrophe. Spreadsheet applications now include these values in sums correctly.

**Audit Records**
Audit records for create operations now correctly read the object name from the YAML body within a bound. The code for `POST /convert`, which had no route, is removed.

### Documentation and Dependencies

- Audit trail documentation corrected to reflect actual record capacity.
- Default resource claims regarding composition and user counts corrected.
- plumbing v1.148.0


## 1.12.99 — 2026-12-24

### Breaking

- Audit records now truncate text values exceeding 4096 bytes and total records exceeding 120,000 bytes.
- RESTAction stages fail with 422 if the body contains data after the first YAML or JSON document.
- Page budget timeouts during body reads now return 504 instead of 500.
- The OpenAPI spec no longer lists `POST /convert`.

### Fixes and Features

- The `OTEL_EXPORTER_OTLP_LOGS_ENDPOINT` environment variable is now respected for log exporters.
- Cache stale marks are handled correctly during refreshes to prevent serving outdated answers.
- Discovery documents (`/apis`, `/apis/<group>`) refresh when watched CRDs or APIServices change.
- `GET /refreshes` verifies token validity without requiring a subscription.
- Extension API server tests support Kubernetes 1.34 EndpointSlices.
- New metrics track refresh cycles by reason and type.

### Dependencies

- Updated to Go 1.27.5 and golang.org/x/net 0.64.0.


## 1.12.98 — 2026-12-23

### Features

*   Live-update streams now close automatically when the authentication token expires.
*   Tokens issued before a sign-in session ended are now refused with `401 SessionEnded`.
*   Pages for types not installed in the cluster now store a "not installed" answer instead of logging errors on every visit.

### Fixes

*   Cache no longer serves stale copies of types that have been removed or changed during refresh.
*   Race conditions during the first LIST of a type were resolved, preventing missed updates and refresh marks.
*   Panics during type watched events are now caught and logged without stopping the process.
*   RBAC snapshot rebuilds now correctly pick up Secret changes arriving during the rebuild.
*   Delegated token reads now correctly verify sign-in status against the Secrets cache.
*   Preflight checks now use a shared workflow for reference validation.

### Dependencies

*   plumbing dependency updated from v1.111.0 to v1.147.0.


## 1.12.97 — 2026-12-23

### Breaking

- Invalid RESTActions now return 500 errors instead of 200 OK.
- CRD validation refuses HTTP verbs on `access` stages. Existing definitions must remove them to edit `spec.api`.
- Nested widgets requesting user identity no longer share cached cells between different users.
- Verb ordering in widget references is now fixed (get, create, update, patch, delete), invalidating previous cache keys.

### Fixes and Improvements

- Fixed cache eviction logic to prevent dropping cells actively watched by open pages.
- Fixed dependency tracking for resolved lists and widgets to ensure proper refreshes.
- Reduced log noise for missing endpointRef Secrets (repeated failures logged at DEBUG).
- Improved performance by compiling stage filters once per stage instead of per item.
- Fixed first-login lane concurrency to build landing units in parallel.
- Fixed resolution of paginated RESTAction children to hold correct window bodies.
- Fixed stage accumulation to avoid modifying shared memory arrays.
- `status.traceId` is no longer included in stored widget bodies.

### Dependencies

- Bumped `github.com/klauspost/compress` to 1.20.2.


## 1.12.96 — 2026-12-21

## 1.12.96

### Bug fixes

**Owned Secret with no credential is now rejected, not passed through anonymously** (#1801)

A session or step-up Secret that the caller owns but that carries no credential material (no client certificate/key, token, password, or AWS keys — e.g. a Secret left by authn after credential expiry containing only a CA or server URL) was previously treated as held. The request proceeded with no credential, effectively as the anonymous user. `credsecret.Check` now returns a `NoCredential` outcome in this case. Every code path that previously handled `NotFound` now handles `NoCredential` identically: a 401 with the same cause, challenge, and audit reason, and nothing sent upstream.

Additionally, a credential value consisting only of white space is now treated as empty (`credsecret.Blank`) for all credential types (token, password, certificate, key, AWS keys). The apiserver reads `Bearer   ` as no credential, so snowplow now agrees.

The `snowplow_learned_classes_secrets_stripped` gauge is added to count session Secrets marked with `authn.krateo.io/credential-stripped-at` that carry no certificate, distinguishing them from format-drift (`unparseable`) Secrets.

**`objects.Get` error details now name the requested object, not the upstream body's object** (#1811)

On a 403 or 404 from `objects.Get`, the error details (name, group, kind) were taken from the upstream apiserver's decoded `Status` body, allowing an upstream to control these coordinates. Under the existing rule that upstream body coordinates are dropped (#1681), `objects.Get` now builds details from the request itself — using the GVR's group, its resource as kind, and the requested name — consistent with how `regateForbidden` and the apiref wrapper already behave. The 500 path carries no details.

**`errorKey` entries now include the object's details** (#1811)

A `RESTAction` stage item that fails with a `Status` snowplow constructs from a typed apiserver error now records, under its `errorKey`, the object the `Status` is about (name, group, kind, and uid where available). Identity coordinates (per-user credential Secret names, users, groups, service accounts, UIDs, userextras) are never included. Upstream bodies continue to follow the existing #1681 rule.

The identity exclusion in `per_identity_forbidden` now also matches subject kinds (`User`, `Group`, `ServiceAccount`, `UserExtra`, `UID`), case-insensitively, in any group.


## 1.12.51 — 2026-10-20

### Security

- **`userAccessFilter` with no stage filter served the raw service-account response** instead of the refiltered result on its fail-closed branches (missing UserInfo, unresolved `resourcesFrom`, denied single object). The refilter replaces `pig[key]` on those branches; the merge read the pre-refilter copy. Fixed by re-reading from `pig` after the refilter. (#759 / #762)

### Bug fixes

- **UAF stage errors now propagate correctly on missing SA endpoint or requester.** Both cases previously served an empty body with no stage error; since #561 that empty was persisted into the identity-bound widgets cell and `RAFullList`. (#760 / #774)
- **A null `resourcesFrom` element is now skipped silently**, matching `""`. A not-yet-dispatched or unreconciled CompositionDefinition (`[null]` resourcesFrom) was producing WARN + ERROR on every resolve (8,401 pairs over 7 days on one cluster) and, since #761, a stage error that prevented caching. The cached empty answer re-resolves automatically when the compdef gains `status.resource`. (#767 / #771)
- **A failing `resourcesRefsTemplate` field expression now fails the template** rather than storing the widget resolve with error text in a ref. An unresolved UAF resource set is now a stage error. (#651 / #761)
- **A parked D2 debt whose content cell is evicted no longer re-resolves its dependents.** It now compare-and-evicts each stale-derived dependent instead. Owed-push marks are kept so a later tab arm still gets its refresh. (#755 / #757)
- **Two priority-tier scheduler bugs fixed** in the viewed-refresh path (#799): a race between the probe and the blocking `Get` could strand a worker (B1); a key could be re-resolved concurrently across tiers (B2), violating the one-in-flight invariant assumed by trigger sets, dirty windows, and the rate floor. A cross-tier in-flight set (`claimInFlight` / `releaseInFlight`) serialises them.
- **Busy-spin under a full viewed reservation eliminated** (B3: ~93% of a core, ~230,000 wake dequeues/s on an idle refresher). The cluster_list tier was also starved at `p=1` when the viewed tier was saturated (N4). (#799)
- **Race condition in test default-slog capture** (DATA RACE under `-race` in full-package runs) fixed by a goroutine-safe `syncBuffer` and joining the RBAC initial-publish goroutine before capture. (#392 / #756)
- **RBAC harness watchers wait for their own watcher's initial publish** before issuing a GET. Under load the GET ran against a nil or a previous test's snapshot, producing a 401. (#775 / #779)

### Performance

- **Refresher content-fill coalescing.** When N widgets refresh after one change, each previously discarded and re-filled the shared content cell (up to N × ~3.4 s at 50K resources, ~2.3 of 3.2 busy cores). A content stamp records the fill's data-read epoch; a re-resolve reuses the existing cell when it already covers the triggering event, and joins a single pending fill otherwise. (#765 / #772)
- **Viewed refreshes share a pending content fill and reserve one worker for the normal tier.** Before this fix the viewed tier starved all other cells under constant churn (0 normal completions observed in a 50K bench); viewed-cell body age p50 dropped to 0.10× while unviewed cells aged 2.5×. (#799)

### Features

- **Dirty cells on open pages refresh before the admission cap, at a dedicated viewed tier.** A widget a user is actively reading no longer waits behind every unviewed dirty cell in the FIFO. New counters: `viewed_enqueue`, `_promoted`, `_dequeued`, `_skipped_consumed`, `_customer_triggered`, `_unsubscribed`, `viewed_queue_depth` (expvar + OTLP). (#765 / #799)
- **Widgets with no extras-reading spec surface (`apiRef`, `widgetDataTemplate`, `resourcesRefsTemplate`) are exempt from the F6 undeclared-extras quarantine.** Counts exemptions on `snowplow_widget_undeclared_extras_exempt_total`. (#777 / #781)
- **UAF null-skip counter.** `snowplow_uaf_resources_null_skipped_total` (OTLP) and `snowplow_uaf_resources_null_skipping_stages` gauge make a cached deny-all from all-null `resourcesFrom` visible at `LOG_LEVEL=warn`. (#778 / #783)
- **Content-fill gate decode expansion exported on OTLP.** Per-GVR capped summary (min/max/weighted) with calibration samples by outcome. Previously visible only on `/debug/vars`. (#787 / #801)
- **List-edge replay from memo siblings and full-list slices now carries the producer's interest state**, making sibling widgets decidable by the #603 shadow narrowing gate. (#765 / #788)

### Docs

- Bearer-append call-site comment corrected: the pre-#292 rule (`no named endpoint, or exportJWT`) was still documented; the real rule is `exportJwt:true` or `hostsMatch` (short/FQDN of `URL_SELF`). (#794 / #795)


## 1.12.48 — 2026-10-15

## 1.12.48

### Fixes

**apistage: concurrent readers of a stale content cell caused a memory storm (#717)**

Under load, every concurrent reader of a missing or known-stale content cell independently fetched and decoded the full list envelope. With 200 concurrent readers of a single 5 K-item list, this produced 200 fills and 199 duplicate envelopes in flight simultaneously (HeapInuse 25 → 1,089 MiB). Readers now join the in-flight fill for that key instead of starting their own. A joiner's epoch check ensures it is never served a body older than its own fill would have produced. The leader fills under a context detached from its own request, so a cancelled leader cannot fail its joiners. Measured result: 200 readers → 1 fill, 199 joined, HeapInuse 26 → 64 MiB.

New metrics: `snowplow_apistage_content_fill_joined_total`, `join_refused_total` (by close reason), and `join_waiting` gauge.

**resolver: an upstream's Status body could misclassify snowplow's error handling (#716)**

A non-2xx upstream response whose body was Status-shaped JSON was trusted verbatim: its `code` and `reason` became the recorded Status. An endpoint replying 409 with `reason=Forbidden` (or 404 with a body claiming code 403) was therefore treated as FORBIDDEN inside snowplow — the refresher dropped it as non-retryable on the first attempt, the seed never re-enqueued it, and stage-outcomes headers reported "Forbidden". The fix: the HTTP status-line code is always authoritative; a claimed reason survives only if it is a Kubernetes `StatusReason` whose documented code matches that HTTP code.

**resolver: per-identity RBAC deny logged at ERROR on every refresh instead of once (#715)**

Since #685 a denial-only result is cached and kept warm by the refresher. Each refresh re-ran the branch-C re-gate check, logging `api call response failure` at ERROR every time — approximately 4,650 lines/hour with 38 resident denial-holding cells, burying real failures. The deny is now logged at WARN once per (cell, stage path) per cell generation, and at DEBUG thereafter. All other failures continue to log at ERROR on every occurrence. Every `api call response failure` line now also carries `restaction_namespace` and `restaction_name`. The `snowplow_internal_dispatch_predial_total{denied}` counter is unchanged.

**resolver: a failing upstream stage surfaced as a JSON-decode 500 instead of the upstream status (#713)**

A RESTAction stage without `continueOnError` whose upstream returned 404 was reported to the caller as `500 "resolve apiRef …: unexpected end of JSON input"`. The stage's item error was dropped after `g.Wait`, the filter yielded no value, and decoding the empty string as JSON failed. The stage now returns the upstream's own status as a typed `StatusError` (404 stays 404, naming the RESTAction, stage, and missing resource). A zero-yield filter with no failed stage returns status null.

### Observability (instrumentation only — no behaviour change)

`#712` added expvar and OTLP metrics for the apistage content fill — fill/duplicate/bytes counts by reason (`absent`, `known_stale`, `refresh_forced`), in-flight count/bytes gauges with high-water marks, a per-GVR table, per-RESTAction table, and a fill-duration histogram (`snowplow_apistage_content_fill_duration_ms`). pprof labels `apistage_fill_{gvr,reason,ra}` are attached on the dispatch and parse paths. See `docs/architecture/observability.md` for the full surface.


## 1.12.47 — 2026-10-14

## Security

### RBAC revokes could remain in-process after publish (#703, #706)

`rebuildRBACSnapshot` drained every pending sub-gen bump after building and storing the snapshot. A bump recorded between the indexer read and the drain was rotated against a snapshot built without its change, so a revocation could pair the new key with the pre-revoke grant. A cached resolve under that key served the revoked verdict until TTL. The rebuild now takes the pending set *before* the indexer read and rotates only that set after the store. A bump recorded after the take stays pending and is handled by the next rebuild, one cycle late (the safe side).

### Wakeup loss in the RBAC rebuild loop could leave a revoke unpublished (#687, #690)

`scheduleRBACRebuild` decided "dirty is false, exit" while still holding the writer slot. An RBAC event landing in that window set dirty, failed its CAS against the held slot, and returned — the loop exited without rebuilding, and the revoked subject retained in-process access until the next RBAC event. The slot is now released first; dirty is re-checked after the release. A panicking rebuild re-marks dirty and is retried with bounded backoff rather than waiting for the next event. The initial publish now also runs under the writer slot to prevent a concurrent event-driven rebuild from storing a newer snapshot last.

## New observability

**RBAC snapshot health metrics** (#691): Three new instruments surface a stuck rebuild that would previously look identical to a quiet cluster:
- `snowplow_rbac_rebuild_panics_total` — incremented on each recovered panic.
- `snowplow_rbac_unpublished_event_age_seconds` — age of the oldest RBAC event not yet reflected in a published snapshot; 0 when fully rebuilt.
- `snowplow_rbac_last_successful_publish_age_seconds` — context gauge.

Alert thresholds are documented in `docs/architecture/observability.md`: PAGE when unpublished age exceeds 60 s for 5 min, WARN on any panic increase in 10 min.

**External fetch driver label** (#680): `snowplow_external_fetch_total` and `_abandoned_total` gain a `driver` label from the closed set `cache.RefDenialOrigins`.

## Fixes

- **OTLP traces never reached the collector** (#596): Since `otlptracehttp` v1.45.0, `WithEndpointURL` requires an explicit path. The chart's bare `http://$(HOST_IP):4318` sent every span batch to `/` (404). `SignalEndpointURL` now appends the signal path when the path is empty or `/`. Export errors are now routed to WARN instead of being silently dropped as INFO.
- **labelSelector label keys absent from cache read set** (#683): Since #628, LIST `labelSelector` filters are applied in-process, but the matching label keys were not added to the dependency read set. An update that moved an object in or out of the served list did not mark the cell stale.
- **raFullList denial-only results never cached** (#684): The paginated full-list cell had no stage-error gate and evaluated the enclosing `/call`'s raw external-touch count directly, so a requester's own-credential 403 always prevented a put. `cache.WithChildPutGateSinks` now installs child sinks that forward to the parent, and both resolve paths gate on `DenialOnly` and `GenuineExternal`.
- **Informer ADDs misclassified at the syncCh boundary** (#688): Initial-LIST ADDs delivered after `syncCh` closed were treated as live events, stamping the freshness clock and dirty-marking unchanged objects. Live ADDs arriving before the poll closed `syncCh` were dropped. The handler now gates on client-go's per-notification `isInInitialList` flag.
- **Denial-only resolves are now cached** (#681): A resolve whose only stage errors are per-identity forbidden results (branch-C re-gate deny or own-credential 403) is now stored with an identity-free canonical body, preventing repeated dials for correctly-denied resources.
- **RBAC edits before the bindings-by-GVR index is built now rotate keys** (#682): A role-rule change between the first RBAC publish and the index build previously rotated no keys. A one-shot process-wide epoch bump on the first real build covers those edits.

## CI

- The `jqinterest-exhaustive` sweep now runs on every pull request (passes in seconds when no watched path changed) with a nightly random-seed run; failures open a tracking issue (#663, #668).


## 1.12.46 — 2026-10-13

## 1.12.46

### Breaking

**1.12.45 chart was uninstallable.** `core-provider` 2.13.23's `crdgen` refused the generated CRD because the `rbac.impersonateGroups` and `rbac.impersonateUsers` arrays had no `maxItems`, making the CEL cost estimator treat them as unbounded. This release adds `maxItems: 1024` and `maxLength: 253` to both, bringing the CRD within budget. Operators on 1.12.45 must upgrade.

### Fixes

**Stage jq filter failures now fail the stage** (#638). A `filter` that failed to compile or evaluate was only logged; the raw unfiltered response was merged into the stage dict and cached at L1. The stage now returns an error, the stage-error sink is bumped, and `dict[stage]` is never written. The same applies to a `dependsOn.iterator` error, which previously let the stage run with a partial or empty plan that was then cached. jq runtime errors no longer include response body bytes — only the error class, jq function/operator name, and the Go type of the offending value are retained.

**Reserved built-in jq module names; custom module parse errors fail closed** (#639). The layered module loader allowed an operator module in `JQ_MODULES_PATH` to shadow a built-in of the same name, and silently fell through to the built-in (or gave a misleading "not found") when a custom module failed to read or parse. Built-in names are now reserved (enumerated from the embedded FS, so new built-ins like `krateo/architecture/v1` are covered automatically). A same-named operator file is refused at load with an ERROR log. A custom module that fails to read or parse now fails the importing filter rather than silently falling back.

**`rbac.impersonateGroups` now rejects the full `system:` prefix** (#631). The previous schema rejected `system:masters` and `"*"` but accepted other built-in groups (`system:authenticated`, `system:unauthenticated`, `system:serviceaccounts`, `system:nodes`). All `system:` prefixed values are now rejected. A lookahead regex was not viable (Helm 3.19 compiles schemas with Go RE2); the rule is expressed as `not/anyOf/pattern "^system:"` plus an explicit `x-kubernetes-validations` CEL rule so `crdgen` does not silently drop it.

**Prewarm resident reseeds now look up RESTAction targets under the SA identity** (#647). `enumerateResident` (used by the RBAC-shift reseed, learned-class seed, and rotated-target filter) called `restActionTargetGVR` with the raw engine context, which carries no `UserInfo` or `UserConfig`. `filterGetByRBAC`'s fail-closed logic refused every RESTAction, so after a binding rotation or a new learned class only widgets were reseeded and all affected RESTAction cells went cold. The target-GVR lookup now runs under the SA identity context. Dropped RA units are counted in `snowplow_prewarm_resident_units_dropped_total{reason}`.

### Features

**Built-in `krateo/architecture/v1` jq module** (#623). The ~11.5 KB of jq that Blueprint Composer inlines into every `<chart>-status` RESTAction is now available as a built-in snowplow module: `include "krateo/architecture/v1";`. Exports `arch_step`, `list_step`, `fold_steps`, and `architecture_state`. An interface change is a new module name, never an edit to `v1`.

**Prewarm: engine-wide declined-external skip with self-retiring marks** (#643 PR-B). A single process-lived set (`EngineDeclinedExternalSet`) is consulted before the mode switch for every scope kind. A mark is set only on an observed external touch in either decline branch and retires automatically on a non-ExternalTTL L1 Put, a UID/RV change, GONE, a captured dep moving, or a served input cell being re-Put. Gauge: `snowplow_prewarm_declined_external_marks`.

**Prewarm: GVR-discovered events coalesce into one pending pass; cut passes resume** (#643 PR-C). N GVR discoveries now fold into a single payload-free pending pass instead of N separate passes. A pass that was cut mid-way resumes from where it stopped rather than redoing its already-visited prefix. Backoff resets on progress (new resume records); only a zero-progress attempt grows it. New gauge: `snowplow_gvr_discovery_epoch`.

### Internal

- `jqinterest` test suite stratified: the default CI path runs a deterministic 270-chain subset (was timing out at 600 s under `-race`); the exhaustive 1363-chain sweep runs nightly and on PRs touching the package (`-tags jqinterest_exhaustive`, `-timeout 60m`). (#663)
- `jqinterest` extras guards are now `Decidable` only when the source is a single structured navigation chain from an extras root; stream sources with a `//` default are refused. (#633)
- Two integration test flakes fixed: `TestIssue618` namespace-termination races at `-count > 1` (#634), and `TestIssue624` OTLP arm cell-exists failures at `-count > 1` (#636).


## 1.12.45 — 2026-10-13

## 1.12.45

### Breaking

- `REFRESH_DROP_EVICT_MAX_PER_MINUTE` and `REFRESH_SUPPRESS_AFTER_DECLINES` environment variables are removed. The cache no longer evicts on non-404 refresh drops; these knobs controlled that eviction path.
- Helm chart schema now rejects `system:masters` and `"*"` in the group impersonation allowlist. Deployments carrying either value must remove them before upgrading.

### Bug fixes

**RBAC lists silently returned empty results** — `roles`, `rolebindings`, `clusterroles`, and `clusterrolebindings` are stored as typed objects in the informer. The three serve paths only handled `*bytesObject` and `*unstructured.Unstructured`, so every typed slot was dropped: a RESTAction stage that listed any RBAC resource received `items: []` with `served=true`, and portal grants were created but never displayed. GET-by-name for RBAC objects missed silently. Fixed by routing all store items through a single converter; unrenderable slots now fail closed and are counted on `snowplow_informer_unrenderable_store_items_total{site,gvr}`. (#624)

**RESTAction stages with label or field selectors received unfiltered results** — `?labelSelector=`, `?fieldSelector=` on `metadata.name`/`metadata.namespace`, were stripped when keying the informer cell, so a selector stage shared one content cell with the unselected stage and received the full list. The query is now parsed, applied in-process by the informer dispatch, and folded into the content cell key. (#618, #602)

**CRD schema validation caused ~50 K refused `/api` calls on clusters with a non-empty group allowlist** — the refresher passed the cohort's impersonated `rest.Config` to `crdschema.ValidateObjectStatus`, which rebuilt the shared SA discovery client keyed by pointer. On clusters granting impersonation for users only, every group cohort and identity-free cell received a 403, reported as `unknown` and relabelled a 400. The schema read and its discovery hops now always use the process SA transport. (#608)

**Grouped cohorts produced 26 K+ refused stage reads when the group allowlist was empty** — the startup probe only checked `impersonate users`; grouped cohorts were dialled with headers the apiserver refused on every read. The refresher now issues a `SelfSubjectAccessReview` per principal before impersonating. A refused or failed check falls back to the SA transport. (#608)

**A 403 on the cell's own CR re-fetch burned the full retry budget and evicted the cell** — the `objects.Get` response was flattened to a string, so the error was classified `unclassified/none`, exhausted 6 requeue attempts, and evicted the cell. The error is now preserved as `*apierrors.StatusError` and classified `forbidden/refetch`: non-retryable, never evicted. (#630)

### Behavior changes

- Failed refreshes now leave the cell **KNOWN-STALE** instead of evicting it. A reader hitting a known-stale cell is served the cached body immediately; one background revalidation starts per cell under the requester's identity. Permanent suppressions (`external`, `uaf`, `unsupported`, `sensitive`) skip revalidation and keep serving until the next accepted write, eviction, or TTL. (#547)
- A 403 refresh drop no longer evicts the cell. The entry stays resident and served; the next dirty mark retries it clean. (#608, #619)

### Observability

New counters: `snowplow_resolved_cache_known_stale_served_total{reason}`, `snowplow_deps_dirty_mark_by_entry_class_total{class}`, `snowplow_list_query_total{outcome,reason}`, `snowplow_refresh_failed{err_class,stage}`. SA re-gate refusal log lines now carry `sa_regate_origin`, `sa_regate_trigger`, `sa_regate_scope`, and `key_hash`. (#547, #603, #618, #608, #574)

### Internal

`internal/cache/jqinterest` — a read-set and membership analyzer for JQ expressions — is added but not yet wired into any production path. (#603 PR-1)


## 1.12.44 — 2026-10-13

## 1.12.44

### Breaking

- **Metric renamed:** `snowplow_ra_full_list_uaf_bypass_total` is replaced by `snowplow_ra_full_list_uaf_cached_total`. The old counter counted bypasses (always zero after the fix); the new one counts UAF-narrowed cells actually stored. Update any dashboards or alerts referencing the old name.

### Fixes

- **UAF-backed grids were never caching full lists** (`ra_full_list_store.go`). A bypass in `raFullListServe` refused the entire RAFullList cache layer for any RESTAction declaring a `userAccessFilter`, before key derivation even ran. The bypass predated the identity-aware key introduced in earlier releases and was never removed. On production (057): 31 RESTActions declare a UAF, producing 35,328 unnecessary bypasses per measurement period — every page fetch against a UAF-backed paginated grid was a fresh unpaginated resolve. The bypass is now removed. Cell isolation is preserved through the existing identity key (which folds the requester's binding set), and a shortened TTL is applied via `UAFTTLOverrideForEntry` when a UAF is detected.

- **LIST rebuilds were non-deterministic**, blocking no-op refresh detection (`indexer_order.go`). Both indexer read paths iterated a Go map, so rebuilding a cache cell from unchanged data produced different bytes on every pass. This made it impossible to detect whether a refresh was a genuine update or a no-op. A new shared `indexerPartition()` helper now sorts results by `(namespace, name)` — the order the apiserver itself returns — ensuring an unchanged LIST always rebuilds to identical bytes.

### Performance

- **Refresher now parses each RESTAction once per dirty-mark burst, not once per widget** (`refresh_resolve_memo.go`). When an object event fans out across many widgets sharing the same RESTAction, each widget previously resolved it independently. The boot seed path already installed a resolve memo to collapse this; the refresher did not. Three lines now install the same memo on the refresher's resolve context. Measured on 057/1.12.43: 368 widgets backed by 101 distinct (RA, keyExtras) pairs = 3.64× duplication; the worst coordinate (incident-detail) backed 44 widgets on the hottest GVR. Per-identity isolation is unchanged — only the widget fan-out collapses.

### Observability

- **New instrument measures the share of refreshes that rebuild byte-identical output** (`refresh_rebuild_identity.go`). The comparison runs before each terminal store via a non-touching read. No store is skipped; this is diagnostic only and establishes the baseline needed to decide between narrowing list-dependency matching and reducing refresh frequency. The result is a lower bound on no-op share — residual non-determinism renders as "changed".


## 1.12.40 — 2026-10-10

<!-- krateo-release-notes -->

## 1.12.40

### Security

- **Credential leak via url.Error** (`fix(security)` #523): A `net/url.Error` rendered its URL verbatim in log output, so a credential-bearing `ServerURL` that failed `url.Parse` reached `slog` in clear — on the same record where the `host` field was already redacted. `redact.ErrorURL` now walks the error chain, finds each `*net/url.Error` by type, and re-renders it with the URL scrubbed. The fix applies at the error-construction boundary in `external_fetch.go`, so the same text does not also leak through the response body or the item error.

- **Secret data in AUTHN informer store** (`fix(cache)` #510): The Secrets informer for `AUTHN_NAMESPACE` was started without a transform, so every `data` key, `managedFields`, and the `kubectl.kubernetes.io/last-applied-configuration` annotation (a verbatim copy of `data`) sat resident for the process lifetime. An `informers.WithTransform` now strips all unread keys on entry; the 14 endpoint labels and `client-certificate-data` are retained.

### Bug Fixes

- **Live refresh dead on dense pages** (`feat(refreshes)` #560): `GET /refreshes?sub=` grows ~361 encoded bytes per widget. A 50-widget page sends an 18 000-character URL; the ingress returns 431 before the request reaches snowplow, and nothing logged it. Two changes ship together: (1) a new metrics quartet (`snowplow_live_refresh_arming`) makes the defect a positive signal — `arm_stamped_total` climbing while `subscribe_arrived_total` and `streams_open` are both zero — instead of a silent absence; (2) `POST /refreshes` accepts the same coordinate array in the body, where no request-line limit applies. `GET` is kept byte-identical; both transports are accepted so the server can deploy ahead of the client.

- **Live refresh armed on Put-decline paths** (`fix(sse)` #548): Both dispatcher cold tails stamped `X-Snowplow-Refresh-Key` unconditionally, telling the browser to subscribe to a key with no cell and no publisher. On the live cluster, zero of 70 table/chart widgets declared a polling key, so every such page was frozen at load. The header is now derived from the same `refreshArmable` bool that gates `publishIfSubscribed`.

- **Servability verdict shared across sibling resources** (`fix(cache)` #483 partial): `RefreshDiscovery` and `ConfirmResourceTypes` deduped the discovery call per group/version but applied the per-resource verdict of whichever GVR the Go map yielded first to every sibling. One absent resource retracted its healthy siblings. Measured: `informer_confirm_retracted_by_reason.discovery_refresh = 5182` on a cluster with no CRD churn; 19 apiserver fallthrough cells for a resource with 9 605 dirty marks against that exact GVR. The fix projects the servability result per resource; error and nil-list verdicts remain group/version-wide by construction. Also removes the hardcoded `routesloaders` and `navmenus` boot seeds, neither of which exists on the cluster.

- **Retried refresh reads stale inputs** (`fix(cache)` #544): `processNext` consumed the trigger-GVR set with `LoadAndDelete` before `processOne` ran, and the error branch re-queued the key without restoring it. On retry, `forceContentMiss` was false and the re-resolve read every stage input from the content cache — including the stage whose change triggered the refresh — then wrote the stale result through `ReplaceIfGenRefresh`, advancing counters and resetting `CreatedAt` while silently not picking up the dependency change.

- **Keepwarm sweep minting warmth** (`fix(cache)` #507): Both seed-cell literals hardcoded `SeededAtBoot: true` regardless of mode, so each keepwarm sweep pass handed warmth to cells no customer had ever read, bypassing the #496 re-mint gate and the 24 h bound. The flag is now carried from the resident entry rather than hardcoded.

- **Background traffic scored as customer traffic** (`fix(cache)` #552, #563): Three read paths keyed on `refresherDriven` alone; cohort-seed and prewarm-engine-boot were scored as customer reads and their ref denials had no named driver. Each denial now carries one of six origin constants.

- **Birth-clock deadline trigger follow-up** (`fix(cache)` #573 follow-up): Post-merge review of the #573 deadline trigger found that #538 is not fixed by that change — a dep-quiet keepwarm cell cleared of `SeededAtBoot` by any refresher re-Put is skipped by the warm-gated trigger forever. The commit also adds `warm_in_lead_window` as the denominator for `remint_deadline_enqueued_total` (a zero was previously uninterpretable), disperses the boot cohort with a deterministic per-key jitter to avoid a burst onto the dirty-mark FIFO, and corrects three comments the tree did not support.

### Performance

- **LIST envelope assembly** (`perf(cache)` #578): The refresher rebuilt every apistage LIST cell with three full passes — decode stored per-item JSON into map trees, marshal back to bytes for `RawJSON`, then unmarshal again to populate `Items`. Passes 2 and 3 were an identity. Measured at 98.75 % CPU with 568 MB/s allocation and 846 ms GC pause per wall second on an idle portal. `ListRawServable` now returns the per-item bytes the indexer already holds; `ResolvedEntry.EnsureItems` parses once per entry via atomic CAS. Also includes a CodeQL `go/allocation-size-overflow` fix for the `make()` capacity arithmetic in `marshalAsListRaw`, with a ceiling of 1 GiB (1 << 30; ~110× the largest observed LIST).

- **Dirty-mark mutex contention** (`perf(cache)` #564): The dirty-mark fan-out called `getCore` (acquiring the customer-facing store mutex with full TTL/maxAge evaluation) for every matched key before checking `dirtyMarkClass`. `dmClassListDep` is 99.1 % of marks (4 256 876 of 4 296 025 measured), so ~2 200 such acquisitions per second computed a value nothing read. The class check now short-circuits before the `getCore` call.

### Features

- **Birth-clock deadline trigger** (`feat(cache)` #538, closes): A new reaper pass enqueues warm cells within one `remintLead()` of `maxEntryAge`, so cells are rebuilt before their daily hard cap rather than expiring under a customer. Previously only the body clock (TTL) was watched; dep-quiet keepwarm cells could never get a dirty mark, so nothing triggered their re-mint regardless of birth age.

### Test Infrastructure

- **Kind cluster isolation** (`test(kind)` #522): Seven test packages hardcoded the cluster name `"krateo"`; any `-list` or zero-match invocation created and then unconditionally destroyed a machine-global singleton another process was using. Cluster names are now `krateo-<pid>`.

- **`-count` correctness for cache tests** (`test(cache)` #471): The sliceability memo survived `ResetResolvedCacheForTest`, causing `go test -count=10` to report one resolve where arms expected two. The reset now covers all 14 process-global hooks, and a new AST guard (`process_reset_guard_test.go`) fails when any `reset*ForTest` function is neither composed into the entry point nor on a commented exemption list.

- **Endpoint-URL taint guard extended to call arguments** (`test(security)` #533): The #526 guard did not follow a URL through a call argument into a callee's parameter. `bindArgs` now maps each argument's taint onto the corresponding parameter's `*types.Var`; convergence failure at the fixed-point iteration now hard-fails the guard instead of silently under-reporting.



## 1.12.41 — 2026-10-10

## 1.12.41

### Observability

**New metric family: `snowplow_informer_dispatch_shape`**

Adds a counter family that exposes the serve shape of informer dispatch — specifically the ratio `list_served_raw / list_served`, which is the share of LIST serves that took the zero-decode path introduced in #578. The full family (`get_served`, `fallthrough`, `rbac_dropped`, `sync_wait_served`) publishes together so a collapsed ratio cannot be confused with an idle pivot.

The previous approach of using `memstats.TotalAlloc` rate and pod CPU to verify #578's envelope optimisation turned out to be unreliable: those instruments moved two orders of magnitude when an unrelated component (incident-controller) was fixed, which would have falsely credited snowplow with a 149x improvement. The new counter is rate-independent by design.

Published only when the cache is enabled (`cache.Disabled() == false`); the family is structurally zero with the cache off, so gating prevents a meaningless metric from appearing.

### Cache — RBAC wildcard identity projection (Phase A, shadow path only)

**Fixes a key collision between users who share a wildcard access binding.**

Previously, `projectClass` returned the constant `AnswerWildcardGated` for wildcard access classes. Because the value was constant it was identity-independent: two requesters with different effective grants projected to the same value, produced the same cache digest, and could false-share cached rows with no TTL bound. The 1.12.3 mitigation (PUT-DECLINE for anything UAF-narrowed) blocked the leak but kept ~95% of portal widgets out of L1 and prevented live-refresh for UAF-backed widgets (#561).

`projectClass` now calls `rbac.GrantedAtoms` to enumerate the `(group, resource)` coordinates the requester's RBAC profile actually grants for the class's verb, and emits them as `AnswerWildcardAtoms`. The resulting digest is requester-specific, which unblocks identity-aware sharing in a future phase.

This commit is **shadow path only** — it computes and compares but does not change the cache key. Folding the digest into the key is Phase B, pending an owner decision on the `#449` identity-key contract.

Encoding decisions settled:
- Class-side `"*"` collects every concrete token the rules name (under-counting is the unsafe direction).
- Class-side concrete fields normalise to the class value, so identities with equivalent but differently-written grants share one cell.
- Rule-side `"*"` is preserved as a literal atom; grant-all never collapses into today's concrete list.


## 1.12.39 — 2026-10-06

## 1.12.39

### Security

**Endpoint credentials were written to logs in clear text** (#503). Fourteen log sites in `internal/resolvers/restactions/api` passed `Endpoint.ServerURL` directly to slog with no redaction. Three of those sites are at `Error` level and two at `Warn` — both always enabled in production — so a tenant endpoint Secret of the form `https://user:pass@host/base` wrote its password into otel_logs on every failed API step, including in 1.12.37 and 1.12.38. All fourteen sites now route through `redact.URL`, which strips userinfo, replaces query values while keeping keys, and returns `<unparseable>` for anything it cannot clean. **Known gap**: the same credential can still appear in error *text* on one log line when `url.Parse` rejects a malformed URL (filed as #523; the gap is asserted and cannot be silently claimed closed).

### Bug fixes

**A single stale aggregated APIService broke `GET /list` for every category** (#517). `discovery.ServerPreferredResources` returns healthy groups alongside a partial-failure error; the old code treated any non-nil error as fatal and discarded all results, returning a 500. A departed metrics-server or custom aggregated API is the common failure mode for aggregated APIs, so this was a routine availability issue. The fix returns the healthy resources, logs the degraded group/versions at `WARN`, and records them in the new `snowplow_discovery` expvar family on `/debug/vars`. Transport failures and total-discovery outages (every group failed) remain 500s.

**A RESTAction with a query-string template on a literal resource path was refused with a 422** (#520). `ResourceTemplated` inspected the full raw path including the query, so `"/apis/apps/v1/?labelSelector=" + (.sel // "")` was flagged as a collapsed resource and rejected. The fix strips the query before checking for template sentinels; only a template in the path segment affects the read coordinate.

**Deployments with `matchExpressions`-only selectors produced incorrect controller-health restart counts** (#509). `controller_health.go` built the Pod LIST selector from `MatchLabels` alone; `MatchExpressions` was silently dropped. `labels.SelectorFromSet` of an empty set returns `Everything()`, which serialises to `""` and means every pod in the namespace. A `matchExpressions`-only Deployment therefore counted restarts for all namespace pods, producing false alarms on `snowplow_upstream_controller_health`. The fix uses `metav1.LabelSelectorAsSelector`, which folds both clauses. A selector that serialises to `""` (nil or empty) is now refused rather than sent, and a truncated pod page is logged at `WARN` so a partial restart total cannot read as complete.

### Tests

**A flaky CI test (TestRefreshes484_FDrop_Wire) falsely failed on three unrelated PRs** (#501). The test asserted delivery within one second; the #484 fix only promises eventual delivery. The arms now pass if delivery is late (logging the observed latency) and fail only if the cell never arrives within 30 seconds. The falsifier — restoring the pre-#484 drop-on-full behaviour — still produces 31 522 drops and a hard failure, confirming the fix remains testable.


## 1.12.38 — 2026-10-06

## 1.12.38

### Bug fixes

**`spec.apiRef` CompositionDefinitions could not reconcile** (`fix(rbac)` #504, #515)

Any CompositionDefinition using `spec.apiRef` sat `Synced=False / ReconcileError` permanently and its dynamic controller Deployment was never created. The RBAC read-set enumeration was sharing the dispatch plan builder, so the dial guard (correctly) refused collapsed-namespace paths and the stage reported "produced no request path" → 422.

The fix introduces `cache.ReadSetSkeleton`, a sibling analyser that reads from the stage *template* rather than its rendered output — the same pattern the two existing skeleton analysers already use. A templated namespace in a read-set is the normal case (no instance exists yet), whereas in a dep-edge it would cause a harmful cluster-wide fan-out.

Two regressions introduced during that fix were caught by the gate and corrected before shipping:

- A literal discovery path ending in `/` (e.g. `/apis/apps/v1/`) was misclassified as a collapsed resource and would have returned 422 for paths that work today.
- A partially-failed iterator stage was discarding all rows instead of keeping the rows that had already enumerated successfully.

Both regressions now have dedicated mutation-proven arms.

**`/rbac` extras were nested one level too deep** (`fix(rbac)` #512, #513)

`InspectReadSet` seeded extras under `dict["extras"]` while the dispatcher seeds them at the top level — the shape every author-written template actually reads. As a result, no templated path had ever rendered a real value through the dispatch-free pass, even for callers that supplied extras. Two existing test arms baked in the wrong nested shape; they are re-pointed at the correct production contract.

**`GET /list` could return the wrong kind when two CRDs share a plural** (`fix(dynamic)` #508, #516)

`Discover` built every `GroupVersionResource` from `APIResource.Group` and `.Version`, which the apimachinery documentation states are empty for any ordinary resource (populated only when a subresource differs from its list). This caused `/list` to resolve by plural alone across the whole cluster. When two CRDs in different groups share a plural — increasingly likely as more CRDs accumulate — the mapper could answer with the wrong kind or silently omit it, with no error or log. The fix reads `schema.ParseGroupVersion(list.GroupVersion)` as the authoritative source, with per-resource fields winning only when set.


## 1.12.37 — 2026-10-06

## Breaking

### `remint_total 0` is no longer a FAIL signal

`observability.md` previously stated that `remint_total 0` on an exercised pod was a FAIL. The warmth gate (#496) inverts this: on a pod whose working set is not customer-warm, `0` is the correct reading. A real FAIL is **both** `remint_total` and the new `remint_refused_cold_total` staying `0` past `maxAge - L`. The #448 OTLP table and the P1 acceptance SQL are updated accordingly.

---

### Security: credentials leaked into logs and OTLP traces

Three credential-exposure paths are closed:

- **Schemeless URL passwords in `otel_logs`**: `logServerURL` called `url.Parse` then `u.User = nil`. For a schemeless URL (`u:p@host/x`), `url.Parse` treats `u:` as the scheme and `User` is nil already, so the password reached logs verbatim. Closed by re-parsing authority-relative URLs before stripping.
- **Query-param credentials in OTLP trace spans**: `otelhttp` sets `url.full` including the query string after `trace.Start` returns, so a first-cut `SpanProcessor.OnStart` rewrite was overwritten. Spans are now redacted at the exporter, the only hook that sees a span in final state.
- **Secret data in debug logs**: at `LOG_LEVEL=debug`, resolved API dicts (potentially containing Secrets), widget JQ eval results, and base-dict extras were logged in full. Each site now logs metadata only (type, byte count, keyed SHA-256). The fix uses lazy `slog.LogValuer` wrappers; the eager first implementation cost ~198 ms/op on a WARN logger — that regression is not present here.

A new `internal/redact` package provides `redact.URL` (corpus-tested: no `@` or `%40` can appear in output) and identity labels (`user:`, `group:`, `id:` — HMAC-SHA256, stable within a pod, non-reversible). Forty-four log sites that emitted plain usernames or group names now emit labels. AST-based structural guards fail the build if an unprotected exporter registration or direct identity log appears.

**Exposure check (057 otel_logs, 2026-09-28..2026-10-05):** 0 matching rows; the pod ran at WARN throughout.

---

### Cache: cold cells were permanently unrecoverable after a re-mint (#496)

The refresher terminal re-minted COLD cells. Re-minting resets both `BornAt` and `CreatedAt`, so the reaper's cold-evict path (`pastMaxAge && !warm`) could never catch the cell, and TTL expiry was also blocked. In production shape (TTL=3 600 s, maxAge=86 400 s) any cell unread for an hour was cold — the common case. The re-mint is now gated on `warmLocked`, the same predicate the reaper uses. New counter: `remint_refused_cold_total`.

### Cache: warm cells at the 24 h cap are now re-minted (#378 P1)

`ReplaceIfGenRefresh` is the sole `freshMint=true` write path. Inside `[maxAge - L, maxAge)` (where `L = min(TTL, maxAge/2)`) the refresher terminal resets `BornAt` for warm cells. The old seed-path re-mint (`ReplaceIfGenReMint`, `reseedFromInputs`, `reseedRequestFromInputs`, `seedModeReMint`) is retired.

New detectors: `evict_max_age_warm_customer_total` (P5 trigger), `evict_max_age_warm_internal_total`, `evict_ttl_warm_customer_total`, `oldest_warm_born_age_seconds`, `remint_total`.

### Refresh: last change signal could be silently lost for quiet keys (#484)

The SSE broadcaster used leading-edge-only coalescing, so a commit inside the 250 ms window was suppressed with no re-emission. A full 64-slot sink also dropped refresher-path signals. The SPA has no polling or focus-refetch, so losses were permanent until reconnect.

Fixed with trailing-edge coalesce and a per-subscriber dedup'd pending set. A subscriber that accepts no frame for one liveness interval (20 s) is force-resynced (`event: resync`). `dropped` is now structurally 0. New counters: `deferred`, `trailing_emitted`, `pending_coalesced`, `pending_overflow_resync`.

### Refresher: dirty-to-fresh window is now measured (#354 P3)

New OTLP histogram `snowplow_refresher_dirty_to_fresh_ms` (bounds 50–60 000 ms). Supporting stats: `dirty_to_fresh_samples`, `dirty_ended_unfresh_{remarked,evicted,declined,dropped}`, `stale_served_total`, `stale_served_age_ms_max`, and six B3 warm-keyed gauges.

### Boot: UAF-gated widget resolves are now skipped before execution (#403)

Widget boot seed resolved every (widget × cohort) unit before discarding it through the UAF gate. On 057 this was 908 resolve-then-discard units per boot. `seedOneWidget` now checks the UAF declaration before resolving, matching the existing pre-resolve skip in the RESTAction path. New counter: `snowplow_phase1_seed_widget_uaf_preresolve_skip_total`.


## 1.12.31 — 2026-10-01

## 1.12.31

### Fix: CRD idle re-list no longer triggers cluster-wide cache invalidation

Every ~9.5-minute idle reflector re-list (a `Sync`/`UpdateFunc` with no actual change) was firing three unconditional global invalidations: a cluster-wide discovery memcache wipe, an SA CachedDiscoveryClient/RESTMapper rebuild, and a compiled-schema memo reset. On clusters with many CRDs this caused continuous discovery churn at rest.

The invalidations are now gated on two per-CRD fingerprints: a schema fingerprint (gates the schema-memo reset) and a new discovery-identity fingerprint over `{spec.group, spec.names, spec.scope, per-version name/served/storage/deprecated, status/scale subresource presence}` (gates discovery wipe + RESTMapper rebuild). An idle re-list trips neither fingerprint and becomes a full no-op.

A new counter `crd_discovery_noop` is exposed on `/debug/vars` and OTLP, and documented in `docs/architecture/observability.md`. (Closes #218)

### Feature: `SHADOW_PARITY_ENABLED` environment variable for v7 shadow-parity toggle

The shadow-parity toggle was POST-only and reset to off on restart, making the boot-walk populate arm unreachable on real clusters (the boot seed walk runs during readyz, before any POST can flip the toggle).

`rbac.InitShadowParityFromEnv()` now reads `SHADOW_PARITY_ENABLED` once at startup, before the Phase-1 boot seed walk. Default is off; only `strconv.ParseBool == true` enables it. An unreadable non-empty value fails safe to off with a WARN log naming the raw value. The existing `POST /debug/shadow-parity` override is unchanged and takes precedence.

The effective state and its source (`default|env|runtime-post`) are published on `/debug/vars` as `snowplow_v7_shadow_parity_toggle{enabled,source}`. This metric is not behind the `CFG-1` cache gate. The Helm chart adds `SHADOW_PARITY_ENABLED: "false"` to `values.yaml`. (Refs #367)

### Test fixes (no production behaviour change)

- **#385**: De-flaked `TestC4_RealCycleStop_NoEdgelessResidentCell` and `TestDispatchViaInformer_RBACNarrowing_*` under `-race -count`. Harnesses now wait for each watcher's own initial RBAC-snapshot publish before asserting, preventing a neighbour test's snapshot from being visible at evaluation time.

- **#368**: De-flaked `TestQuiesceDefaultSummary_JoinsObjectsGetEmitter` under `-race -count`. Replaced process-global `runtime.NumGoroutine()` delta assertions with per-emitter lifecycle-state accessors, eliminating false failures caused by unrelated background-goroutine churn.

- **#315/#316**: Added a build-tagged (`c1amplification`) in-process gate harness that verifies the proactive-refresh pass does not amplify refresher load at 50K-entry scale. Skipped by default in `go test ./...`.


## 1.12.30 — 2026-09-30

## 1.12.30

### Fixes

**`/call` could not target subresources (e.g. `/status`)** (#282)  
The portal could not record a decision on a CR whose status lived under a `/status` subresource because `/call` only addressed the whole object. A new `subresource` query param threads through the existing `/call` plumbing and appends `/{name}/<subresource>` to the URI path. Subresource RBAC is enforced natively by the apiserver (a parent-resource grant does not cover `update` on `<subresource>`). Empty `subresource` is byte-identical to the old path — fully backward compatible. A read-side safety gate in `proxy.go` prevents a subresource GET from being mis-served the parent's cached body.

**Two lazy-eviction holes in the resolved cache** (#315, #316)  
TTL and `maxEntryAge` were enforced only inside `Get`, so cells that were never read bypassed both lazy paths:
- *Cold eviction (#315):* A non-suppressed cell that was Put once but never Get-read lived past `maxEntryAge` indefinitely. The reaper now distinguishes cold (never read) from warm (read within TTL or seeded-at-boot) via a per-residency `lastRead` timestamp and evicts cold past-`maxEntryAge` cells on the summary tick.
- *Proactive refresh (#316):* A warm cell whose dirty-mark was missed went stale until TTL elapsed. The summary pass now enqueues a proactive refresh for warm cells approaching TTL (remaining < TTL/4), using the existing refresher (gen-guarded, backoff, dedup). Cells with a `TTLOverride` are excluded — their short bounded-staleness window is intentional and must not be extended by a refresh.

A cold-fill (Get-MISS → populate → serve) now stamps `lastRead` immediately so the cell is treated as warm from its first use.

**jq errors silently swallowed at two non-dial sites** (#341)  
Errors from `evalJQ` in `deriveTargetGVRForClusterList` and `evalEndpointRef` were silently dropped. Both sites now route through `evalJQE`, emit a DEBUG log, and increment `snowplow_nondial_jq_error_total{site}`. Runtime behaviour is byte-identical.

### Observability

- **`suppressed_resident` gauge** exposed on `snowplow_resolved_cache` via `/debug/vars` and OTLP (#345). Previously the count of permanently refresh-suppressed resident cells was computed but discarded into a log line.
- **Per-RBAC-GVR counters** for reflector watch errors and re-establishment events, and OTLP promotion of the `#260` sub-gen churn detectors (subgen bumps by source, role-noop, binding-uid-changed) (#260 change-4).
- **`sliceability_reverify` drop:process ratio** (~2.7:1 at bench scale) documented as healthy bounded-amplification backpressure, not an alarm (#344). The real trouble signals remain: `processedTotal` frozen at 0 while `enqueuedTotal` climbs, or `queueLen` pinned at capacity.

### Tests

- FU4/FU4b batch-bounded-hold assertions converted from a wall-clock ratio (flaky on loaded runners) to deterministic batch-count + TryLock probes (#326).
- `TestEngineWorker_PendingDepthDrainsToZero` converted from a 2 s wall-clock deadline to a `scopeDone` hook, eliminating the false-failure on loaded CI (#328).
- Bench suite no longer hangs ~6 min on a live cache-list HTTP call; an autouse fixture stubs `list_composition_names_from_cache` for all unit tests (#178).


## 1.12.29 — 2026-09-30

## 1.12.29

### Cache: dirty-mark attribution instrument (#239, #350)

`dirtyMarkTotal` was a single scalar counter, making it impossible to distinguish benign fan-out from anomalous dirty-mark storms. This release adds a structured attribution layer across two axes:

- **Emit (post-dedup, OTLP):** a `{path, cause, class}` distribution — `path` is `object_event|type_event`; `cause` covers `add_update/delete/degraded` (object events) and `crd_add/crd_delete/schema_relist/store_repair` (type events); `class` is `self/list_dep/exact_dep`. All writes go through a single `recordDirtyMarks` function so `Sum(buckets) == dirtyMarkTotal` by construction.
- **Submit (pre-dedup, per-source):** a count by submission mechanism (`watch/relist_bridge/reconcile`) — the only point where "which path submits the most events" can be answered soundly.

A fan-out denominator (events that dirty-marked ≥1 entries) is also emitted; mean fan-out = `dirty_mark_total / denominator`. A per-GVR drill-down exists under `/debug/vars` only — it is deliberately kept off OTLP to avoid cardinality explosion across hundreds of GVRs.

`cause` and `source` are added to the closed OTLP attribute-key allowlist (both are bounded enumerations).

### Test: fix intermittent data race in TestF4bLeverA_R4 (#348, #349)

`startObjectsGetSummary` was the last process-lifetime summary goroutine with no reachable stop path. The leaked 60-second ticker raced the slog-capture buffer in tests using `-race`, producing an intermittent `DATA RACE` on `TestF4bLeverA_R4`.

The fix mirrors the approach applied to `startDispatchSummary` (#221) and `startResolvedCacheSummary` (#206): a stop channel + WaitGroup is added so the goroutine can be joined. `quiesceDefaultSummaryForTest` now enumerates both default-slog summary emitters (dispatch + objects-get), closing the coverage gap by construction. No behaviour change in production (the process never stops the goroutine).


## 1.12.28 — 2026-09-30

## 1.12.28

### New features

**POST /call/read — body channel for large extras (#186)**

A new `POST /call/read` route accepts `{"extras":{...}}` in the request body instead of the `?extras=` query string. The query-string path was charged against gateway header budgets (Envoy 16 KiB, nginx 8 KB), causing 431 rejections for any read whose extras payload exceeded a few KiB (e.g. Autopilot `previewBlueprint`). The body channel is capped at 1 MiB and produces the same cache key as the query channel — no cold cache misses when switching. The route is read-only by construction; it cannot create or mutate even on a dispatch miss. Existing `GET /call` callers are byte-identical.

See `.release-notes/e2e/bench/...extras-body-channel-integration-2026-09-30.md` for the frontend integration guide (threshold guidance, POST-with-GET-on-404 rollout strategy).

**Unparseable-CA delegation now surfaced (#233)**

When an endpoint matches the owned-CA shape but its `CertificateAuthorityData` cannot be parsed, Snowplow previously delegated silently to system roots, leaving operators chasing x509 `unknown authority` errors with no hint the CA bundle was unreadable. A one-shot bounded WARN (keyed by server URL + CA fingerprint, re-warns on a changed-but-still-bad bundle) and a new OTLP counter `snowplow_unparseable_ca_delegations_total` now make this visible. Non-zero counter = broken CA bundle = alertable. Policy-site delegations (cert-auth, insecure, AWS, no CA, etc.) remain silent.

### Bug fixes

**Factory-built GVR store divergences are now observable (#244)**

The store-verify loop already repaired owned-informer divergences by relisting. For factory-built (shared dynamic factory) GVRs, teardown returns the same stopped informer, so repair is correctly refused. The divergence is bounded by the apiserver `--min-request-timeout` (self-heals on the next reflector reconnect), but there was no way to tell how long a divergence had been open. A new OTLP gauge `snowplow_store_factory_divergence_age_seconds` now exposes the max age, making the self-heal window observable and discriminating an expected transient from a stuck divergence.

**jq payload/header errors no longer reach the apiserver (#302)**

`evalJQ` swallows jq errors into its return string. A previous fix (#293) applied `evalJQE` only to the path render; payload and header renders still used `evalJQ`, so a failed jq expression could produce a garbage request body or a corrupted `Authorization` header that was then dialed. Both renders now go through `evalJQE` and skip the dial on error, mirroring the path limb. Two new per-reason counters (`jq_payload_error`, `jq_header_error`) are added; the published expvar key structure is unchanged.

**Coordinates gauge over-count on cap rollback fixed (#242)**

`recordInternal` left a phantom empty forward bucket when a cap rollback deleted the key but not the bucket, causing the `coordinates` gauge (introduced in #237) to over-read by one per cap-hit rollback. The bucket is now pruned atomically on the rollback path. Currently cold (no live cap hits), but the gauge is now exact.

**Prewarm RBAC denial log noise reduced (#214)**

`resolveOne` WARN-logged every RBAC denial on the prewarm widget-seed walk — expected `allowed=false` outcomes for write-verb refs a user cannot perform, generating ~546 log lines per 12 hours in observed deployments. These are now Debug-level on the prewarm path only, via a new `cache.WithPrewarmPath` context marker. A diagnostic counter `snowplow_prewarm_ref_denied_total` (CFG-1-gated, expvar) replaces the noise. Serve-path denials continue to WARN. The `allowed` result and `[]ResourceRefResult` are untouched; prewarm and serve paths produce byte-identical output.


## 1.12.27 — 2026-09-30

## 1.12.27

### Bug fixes

**Cache: stale content cells can no longer be resurrected after a DELETE eviction** (`fix(cache)` #323)

Three content-cell write paths — `cluster_list`, `PutRAFullList`, and `widget_content` — were not generation-guarded. A DELETE eviction landing during a concurrent re-resolve could let the stale pre-delete body be written back, with the window lasting up to the 86 400 s max-age TTL. Each carrier now captures the cell's generation before its resolve and refuses the tail write (`PutIfGen`) if a DELETE has moved it in the interim. The unused `PutRAFullListPinned` (zero call sites) is removed rather than left as an unguarded write path.

**Cache: store-verification forced LIST no longer emits false reflector-transition warnings** (`fix(cache)` #263)

The hourly store-verification LIST carried the same wire shape as a genuine reflector re-list, causing `classifyReflectorRequest` to count it as a per-GVR establishment event and log a spurious `WARN` transition for the four RBAC GVRs on every verification cycle. The forced LIST now tags its own context; the classifier skips tagged requests for establishment attribution while keeping them visible in wire-shape bucket counters and `storeVerifyForcedListsTotal`. Genuine untagged re-lists are still attributed normally.

**Dispatchers: phantom dep-edge anchor removed from content prewarm** (`fix(dispatchers)` #250)

`prewarmOneRESTAction` injected a `:433` `WithL1KeyContext` dep-edge key into the resolver context. That key was never `Put`, so it silently anchored top-level dep edges under a non-existent cache cell, bloating the dep index and triggering a no-op dirty-mark on every backing change. The key install is dropped; the resolver runs under the bare request context with no behaviour change to content cells (each still carries its own `contentKey` edge).

### New observability

**Cache: serve-time counters for BindingUID identity-key-rotation risk** (`feat(cache)` #261)

Two new `ResolvedCacheStats` counters — `serve_missed_rotation_atrisk_implicit_group` and `serve_missed_rotation_atrisk_roleref_unresolved` — are incremented on L1 hits of cells whose BindingUID identity key could silently rotate without a sub-generation bump (implicit-group wins and unresolved-roleRef bindings). Counters are exposed via `snowplow_resolved_cache` expvar and the OTLP `RegisterCallback`. A non-zero value signals that the at-risk serve population warrants urgency reassessment; it is a structural proxy, not a count of actual leaks. No keying change is made in this release.

### Maintenance

- `.gitleaks.toml`: allowlisted the placeholder `Authorization: Bearer ACCESS_TOKEN_HERE` line in `testdata/curl-samples.txt` to stop false-positive hits in local `gitleaks dir` pre-push runs. CI was unaffected.


## 1.12.26 — 2026-09-30

## 1.12.26

### Bug fixes

**Cache: generation-guarded Put closes the resurrection race on directly-served L1 carriers** (#189, #330)

A request-path resolve that ran concurrently with a DELETE-eviction of the same key could resurrect the pre-delete body: the resolve captured the old value before eviction, then wrote it back via a plain `Put` after eviction completed. The stale body was then served.

Each resolved-cache carrier now captures a per-key generation before its resolve (`CaptureGen`) and writes through `PutIfGen` / `ReplaceIfGen`. The write is refused under a single mutex critical section if the generation moved since capture. Tombstone lifetime is derived from the server's `http.Server` `WriteTimeout` — no new environment variable. Affected carriers: restactions dispatch, the refresher (`resolve_populate`), apistage content serve, and the widget dispatcher.

A new OTLP counter `put_refused_generation_moved_total` (on the resolved-cache stat family) increments whenever the guard closes a race; a non-zero value in production indicates the race was active and is now being suppressed.

### Test reliability

- **Dispatchers: data race on slog capture fixed** (#221, #329, #331). The `startDispatchSummary` background goroutine wrote to the default slog logger on a 60-second ticker. Tests that swapped `slog.Default` to an unsynchronised `bytes.Buffer` raced that goroutine under `-race`. All bare-buffer slog-capture sites now route through a single `captureDefaultSlogForTest` helper that stops and joins the summary goroutine before installing its buffer.

- **RBAC: sub-generation counter leaks and memo-cap flake eliminated** (#224, #327, #332). Per-subject RBAC sub-generation counters are process-lived; tests sharing usernames (alice/bob/admin) could leak sub-gen state across runs, causing `TestA1_UAFSharedCellShape_DivergentVerdictsSameKeyInputs` to fail ~2 in 3 under `-count>1`. Sub-gen is now reset at shared test-setup chokepoints. The `TestL2_M8` memo-cap invariant test was refactored onto a pinned shard, making it immune to the background shard swap that caused a 1-in-3 flake.


## 1.12.25 — 2026-09-30

## 1.12.25

### Bug fixes

**Cache: UAF-decline-frozen L1 cells are now reaped** (`fix(cache)` #248)

Cells whose refresh was permanently suppressed by a UAF-decline were never evicted because both TTL and `maxEntryAge` are only enforced inside `Get`. A cell nobody reads froze indefinitely (observed: 143 widget cells at ~19 h median on krateo-057). A new read-independent reaper runs on the existing `startResolvedCacheSummary` tick, evicts entries that are both refresh-suppressed and past `maxEntryAge`, and re-validates under lock to close the walk→evict TOCTOU. After eviction the cell is served live on its next read rather than returning stale frozen data. Bound on staleness: `maxEntryAge` + one summary tick (~24 h 05 m at the 300 s / 86400 s defaults). A new `suppressed_resident` gauge appears in stats and the summary line.

**Cache: RBAC sub-gen no longer rotates on label-only role writes** (`fix(cache)` #257)

`onRoleRulesChanged` previously bumped the sub-generation of every subject bound to a role on any Role/ClusterRole ADD/UPDATE/DELETE, with no rules comparison. A label-only write (the CDC post-renderer rewrites a composition's roles on every upgrade) or an informer relist rotated the L1 key of every bound subject unnecessarily — the dominant role-path rotation cost. The fix threads `oldObj` into the UPDATE path and skips the bump when old and new `Rules` are semantically equal across all five `PolicyRule` dimensions, order-insensitive. ADD and DELETE continue to bump unconditionally. The canonicalization join uses control characters (`\x1e`/`\x1f`) rather than commas, preventing a comma-separated nonResourceURL from being misread as a no-op revoke.

### Instrumentation

**Cache: source-attributed RBAC sub-gen bump counters** (`feat(cache)` #260 changes 1+3)

A new `snowplow_rbac_subgen_bumps_by_source_total` expvar (6 fixed keys: `binding_add`, `binding_update`, `binding_delete`, `role_add`, `role_update`, `role_delete`) makes CDC ServiceAccount churn and role-path label churn attributable instead of collapsed into a single total. A separate `binding_uid_changed_updates_total` counter tracks binding delete+recreate-under-same-name events, which are explicitly excluded from `semantic_noop` credits since they produce a real key rotation through `BindingUID`. Both counters publish on the `/debug/vars` surface at startup.

### Test reliability

- **handlers** (#223): `TestCall156ClusterScopedWriteWithClusterRBAC` now tears down its cluster-scoped `ClusterRoleBinding` and `ClusterRole`, fixing `AlreadyExists` failures when the package runs under `-count>1`.
- **cache/TestF3** (#204): moved `SetDiscoveryClient` to after `EnsureResourceType` so the auto-prime short-circuits and the fall-through assertion no longer races with informer sync (~2% failure rate under `-race -count=200`).
- **dispatchers/TestF3KeyParity** (#205): resets RBAC sub-gen counters at setup and cleanup, isolating the parity check from sub-gen churn leaked by other tests (~2/3 failure rate).
- **cache/FU4b** (#243): picks the walk-eviction victim dynamically (first key not yet collected in batch 1) instead of hardcoding `L1_button-19999`, eliminating a map-iteration-order flake (~5% failure rate).


## 1.12.24 — 2026-09-30

## 1.12.24

### Security

- **JWT leak on nil-endpointRef dials fixed (#292).** A nil-endpointRef stage that resolves to a user's `<user>-clientconfig` was still appending the Krateo authn JWT to the outbound request. Because clientconfig uses cert-auth, the JWT was presented on the wire to the apiserver in plain sight. The bare `EndpointRef==nil` disjunct in `bearerAppendForStage` is now dropped. ExportJWT opt-in and the self-loopback path (#57) are unaffected.

### Bug Fixes

- **Transient discovery errors no longer retract confirmed GVR servability (#217).** `resourceTypeServed` returned a bare bool and folded a transient error (timeout, 5xx) into "not served", causing `applyConfirmLocked` to retract a granted confirmation on a blip — stopping the informer and degrading dep events to dirty-marks. Conjunct-4 is now three-state: only a definitive absent answer (successful empty list, authoritative 404/410) retracts; a transient error fails open and leaves the confirmed state intact. New counter `snowplow_informer_confirm_retained_unknown_total{reason}` is non-zero during a blip episode.

- **AWS-auth SigV4 nil-pointer panic fixed (#232).** `httpFetchAllowingNonJSON` defaulted a nil Verb to GET for the HTTP request but did not carry that value onto `RequestInfo.Verb`. The AWS-auth client builder dereferenced `RequestInfo.Verb` unguarded, causing a nil-pointer panic. Fixed at the delegation boundary. Dormant on clusters without an AWS-auth endpoint, but one config away.

- **Two additional garbage RESTAction dial classes now skipped (#293).** Unrendered `${...}` template literals (from unbalanced braces) and failed jq path expressions (which previously produced their `err.Error()` string as the request path) are now rejected before the dial. `snowplow_malformed_dial_skipped_total` becomes a per-reason map `{empty_interp, unrendered_template, jq_path_error}` on the same expvar key; sub-reason detail is on the DEBUG line.

- **InspectReadSet non-read UAF verbs now flagged, not silently bounded (#179).** A non-read UAF verb (e.g. `create`) was being bounded down to `get` in the Role suggestion, while the refilter still checked `create` — silently under-granting for the three live portal `verb: create` form-pickers. A new `nonReadVerb bool` field (omitempty; all existing read rows are byte-identical) is now set to `true` at the anomalous emit site so the core-provider can refuse to mint a write-granting Role.

### Features

- **`/debug/reconcile?dryRun=1`** reports divergent L1 entries without evicting them. Absent `?dryRun` the endpoint behaves as before; an unparseable value returns 400 rather than silently falling through to the destructive default. The response echoes `"dryRun"` so captured payloads are self-describing.

- **`lazy_register_skipped_unserved_group_total` expvar counter (#215).** Promotes the unserved-group lazy-register skip from a dark INFO breadcrumb to an always-on metric. A `skip_unserved_group_informers_enabled` companion flag makes a zero total interpretable.

### Performance

- RBAC evaluation inside `emitDispatchCacheKeyDiag` is now gated on whether the result is actually consumed (Info logging enabled or `DISPATCH_KEY_DIAG_ENABLED` set). At the shipped `LOG_LEVEL=warn` the full RBAC evaluation was paid to build a never-emitted line on the seed path that gates `/readyz`.

### Internal

- `startDispatchSummary` and `startResolvedCacheSummary` goroutines now have stop channels and are joined before dep-subsystem teardown in test resets, eliminating a class of data-race failures under `-race` that were mis-attributed to unrelated tests (#206, #221).
- Corrected documentation for `lastEventAgeSeconds=-1` in the watcher stats: the value is ambiguous on its own and must be read alongside `IndexerCount` (#249).


## 1.12.23 — 2026-09-30

## 1.12.23

### Bug Fixes

**Cache:** A templated-namespace empty-fan LIST no longer records a cluster-wide `(gvr,"","*")` dependency edge for a namespaced resource (#300, closes #299).

Previously, when `ParseAPIServerListDepSkeleton` short-circuited on an empty-fan path whose namespace segment was a template variable, it fell back to recording `ns=""` — which is the correct scope for a cluster-scoped resource but produces an over-broad cluster-wide edge for a namespaced one. Invalidation was still correct (over-marking), but the blast radius was larger than necessary and dependent on the RA corpus.

Now, if the resource is namespaced and the namespace is unknown (templated), the parser declines (`ok=false`) and defers to the existing `#285` seed re-walk fence and TTL — the same bounded residual already accepted for templated GVRs. `ns=""` is recorded only when the path genuinely has no `/namespaces/` segment (i.e. the resource is cluster-scoped). A static namespace is recorded verbatim, unchanged.

Every recorded edge now has an exact, known scope matching what a non-empty resolve of the same path would record. No cluster-wide edge is ever recorded for a namespaced resource regardless of the RA corpus.

**Files changed:** `internal/cache/path_parse.go`, `internal/cache/fc3_iterator_empty_records_listedge_test.go`


## 1.12.22 — 2026-09-30

## 1.12.22

### Bug Fixes

**Cache: degraded-probe deletion left harvested copy resident** — when a refresher confirmed a 404 during a degraded-probe self-eviction, `notifyObjectGone` was never fired (it only triggered on `objAbsent` events). The L1 entry was evicted but the harvested copy stayed in memory; the next seed re-Put the deleted object for the pod's remaining lifetime. `EvictSelfGone` now fires `notifyObjectGone` unconditionally on a 404, sourcing the coordinate from the refresher's own held entry rather than the event path, closing the LRU/TTL pre-eviction race. (#216, #297)

**Cache: cold empty fan-out not invalidated on subsequent CR ADD** — the empty-fan short-circuit in `collapseOrFanoutPlan` returned before the edge-3 recorder ran, so no `(gvr, ns, *)` LIST edge was recorded. A later CR ADD would dirty-mark nothing, producing a stale-negative cache hit. A new `cache.ParseAPIServerListDepSkeleton` records the static-GVR LIST edge at the short-circuit point. (#279, #298)

**RESTAction: user Krateo JWT leaked onto SA-endpoint dials** — a `nil` `endpointRef` prewarm stage carrying the cohort's Krateo JWT resolved to the SA endpoint; because the JWT was appended before client-go's round-tripper, the SA token was never presented, causing apiserver 401s and leaking the user JWT. The fix gates JWT appending on `isSA`: JWT is never appended on an SA dial; all other credential paths (cert-auth, loopback) are byte-identical. (#271, #296)

**RESTAction: DNS-invalid interpolated paths and empty-name collection mutations now skipped** — a rendered api-call path whose segments are DNS-invalid (e.g. empty namespace from `/namespaces//`, or names containing `/`) was previously dialed and returned noisy 404s (~600 per 20 min on the reference cluster). Such paths are now skipped and counted via the new `snowplow_malformed_dial_skipped_total` expvar. Additionally, a mutating verb (DELETE/PUT/PATCH) with a collapsed-empty name is skipped to prevent accidental collection-mutation blast radius; genuine collection operations are unaffected. (#288, #295)

### Tests

- Added discriminating falsifier for the JWT suppression fix, proving exact-equality leak-absence on SA dials. (#271)
- Added iterator-empty LIST-edge recording falsifier (content-level + discriminating matrix + GVR-parity golden). (#279)
- `TestC4_RealCycleStop_NoEdgelessResidentCell`: drives real self-referential recursion and confirms the cycle-stop leaves no edge-less resident cell. (#280, #285)
- `TestFC3`: fences the seed re-walk never-skip invariant. (#279, #285)
- Edge-3 dep-graph identity under seed shadow-parity: proves shadow-ON does not perturb edge-3 dep capture/replay. (#286, #289)


## 1.12.21 — 2026-09-29

## 1.12.21

### Cache (v7 shadow-parity — dark)

Added a shadow-parity hook on the seed/populate path (`seedOneRestaction` / `seedOneWidget`) so that a fresh-pod boot-walk now measures **cohort parity** under the v7 key scheme. The earlier hook (#266) only covered `ServeHTTP`, leaving the seed path — the primary v7-key leak vector — unobserved.

The hook ships **dark** (`rbac.ShadowParityEnabled` defaults off); no runtime behaviour changes until the flag is flipped. Four accounting buckets (`passthrough`, `allow_bearing`, `rbac_denied`, `rbac_gated_no_check`) sum to `installs_total` and three invariants are verified by tests.

**Files changed:** `phase1_pip_seed.go`, `shadow_parity_hook.go` (new), `shadow_parity_seed_test.go` (new, 404 lines of tests).

A deployed boot-walk window, PR #286, and the forthcoming Step-3 gate are required before live validation can proceed.


## 1.12.20 — 2026-09-29

### 1.12.20

#### Diagnostics

- **Cache / REST actions:** `sa_dial` is now logged at the three `api-call-failure` sites in `dispatchOneCall`, making recurring SAR-401 errors self-identifying. `sa_dial=true` indicates a stale service-account endpoint token (the gap introduced in #267); `sa_dial=false` indicates a rejected per-user client config. No behaviour change — diagnostic only.


## 1.12.19 — 2026-09-29

## 1.12.19

### Bug fixes

**Shared-RA widgets (including the north-star compositions datagrid) no longer go stale.**

Edge-3 dependency edges — the resources an RA reads internally — were only recorded while the RA stages executed under the widget's L1 cache key. Any serve path that bypassed the stages produced a cell with no edge on its backing data, so informer events never invalidated it.

Two paths triggered the problem:

- **C1** (`seed_resolve_memo`): a memo hit returned a cached body without running the stages, so no edge was recorded.
- **C2** (`ra_full_list` "4a" fast-path): the full-list slice-serve ran without a page-keyed resolve under the widget context, again producing an edge-free cell.

The fix introduces a `ReplayEdges` primitive that re-records a body's edge-3 deps under its L1 key regardless of how the body was served: a scoped capture for the memo path (C1) and a reverse-index replay on every slice-serve (C2, with a TOCTOU guard). A `/debug/deps` diagnostic endpoint is also added (class detector + invisible-24 h-stale detector).

Two related cases remain deferred: #279 (C3 iterator-empty) and #280 (C4 nested cycle-stop, inferred).


## 1.12.18 — 2026-09-29

## 1.12.18

### Cache / v7 shadow-parity instrumentation

The single `checks_total` counter on the v7 shadow-parity hook is now split into `checks_allow_total` and `checks_deny_total`, partitioned by the live `EvaluateRBAC` verdict. The invariant `allow + deny == checks` holds unconditionally. Both new counters live on the existing cache-gated expvar map; no new registration is required.

This is a pure observability change and remains dark (both expvar keys are gated behind the existing v7 cache toggle). It makes the allow direction of live ServeHTTP calls observable without touching the populate/seed engine. Full populate-side parity coverage is deferred to Step 2E (#275).

No behaviour change, no configuration change, no action required.


## 1.12.17 — 2026-09-29

## 1.12.17

### Cache / Debug

**New runtime toggle endpoint for v7 shadow-parity** (`#272`, `#273`)

Two new JWT-gated routes under `/debug/`:

- `GET /debug/shadow-parity` — returns the current shadow-parity state (`{"enabled": <bool>}`); read-only, safe to call while the cache is on or off.
- `POST /debug/shadow-parity?enabled=<bool>` — idempotently flips the toggle and returns the committed live state. An absent or unparseable query value returns `400`.

The toggle remains **DARK by default** (off at boot, no environment-variable backing, no automatic flip). It is per-pod and requires authentication only, so the blast radius of a mistaken flip is limited to a single pod.

This unblocks the v7 Step-2 correctness measurement: the shadow-parity drift-guard can now probe each route under its declared method with a well-formed wrong-key token and distinguish a `401` signature rejection from a `503` JWKS-down failure.

**Files changed:** `debug_routes.go`, `handlers/debug_shadow_parity.go` (new), `handlers/debug_shadow_parity_test.go` (new), `main_debug_auth_test.go` (extended).


## 1.12.16 — 2026-09-28

## 1.12.16

### Cache v7 Step 2 (dark): requester-profile, projection/digest, shadow-parity

Adds the internal subsystem that will validate an `AccessDigest` against a live `EvaluateRBAC` result before the v6→v7 key migration (Step 3, #254) trusts it. **Nothing observable changes in this release**: no `ComputeKey` behaviour changes, no served bytes change, the shadow-parity hook is default-off and process-local. Merging is safe and changes no runtime behaviour for operators.

What was built (all gated behind a disabled toggle):

- **All-namespace RoleBinding reverse index** (`rbac_snapshot.go`): subjects can now be looked up across all namespaces efficiently.
- **Requester-profile R** (`rbac/profile.go`, `rbac/evaluate.go`): a pure derivation of the RBAC rules applicable to a requester, provably equivalent to `EvaluateRBAC` by construction and verified exhaustively in tests.
- **Projection P + AccessDigest** (`access_domain.go`): maps a requester profile to the access-domain digest used for cache-key purposes; non-shareable digests are structurally excluded rather than detected after the fact, closing a name-fidelity leak.
- **Shadow-parity hook** (`shadow_parity_hook.go`): on the `EvaluateRBAC` path, computes the shadow digest and records parity with the live result for measurement; panic-isolated and gated on `CFG-1 Disabled()`.

Known residuals carried forward to the Step-3 gate (all fail-closed until resolved): `ClassWildcard` projection encoding, fully-templated `${ ._getpath }` blind spot, `BindingUID` not yet derived from the requester profile.

**No operator action required.**


## 1.12.13 — 2026-09-24

## 1.12.13

No behaviour changes. All additions are instrumentation only.

### New metrics: RBAC subgen and binding no-op counters

Four new expvar counters are now published to `/debug/vars` for diagnosing L1 cache key rotation driven by RBAC binding events:

- `snowplow_rbac_subgen_bumps_total` — cumulative per-subject subgen bumps (every bump rotates that subject's L1 key)
- `snowplow_rbac_subgen_subjects_tracked` — distinct subjects ever bumped (saturating high-water mark, not a rate)
- `snowplow_rbac_binding_noop_updates_total` — binding UPDATE events that redelivered the same resource version (watch re-establishment fan-out)
- `snowplow_rbac_binding_semantic_noop_updates_total` — UPDATE events with unchanged subjects and roleRef (superset of the above; difference isolates RV-only rewrites)

These counters clarify the chain `snapshot publish → per-subject bump → key minted → resident excess`, which the previously available `snowplow_rbac_publish_seq` could not represent because it sits one link too early. No counter reports whether a rotated key was ever minted for an idle subject; that cost appears only as a cold miss.

The no-op counters are UPDATE-only and structurally blind to creates and deletes, which matters in environments where binding CREATION dominates.

### Extended `/debug/apistage` metadata

`cache.ResolvedEntryMeta` now carries four additional fields per resident L1 entry:

| Field | Meaning |
|---|---|
| `rbacSubGen` | per-subject RBAC generation folded into the key (0 means either "never moved" or "class never stamps"; `CacheEntryClass` on the same row distinguishes them) |
| `perPage` | pagination input folded into the key |
| `page` | pagination input folded into the key |
| `extrasHash` | `HashExtras(Inputs.Extras)` — two entries are extras-equal iff their hashes match |

With class, GVR, stage, and bindingUID already present, a row now carries every `ComputeKey` input except the class-constant `resolvedKeyVersion`. Two resident keys for the same (object, identity) diff to a named component instead of "something else".

`extrasHash` is computed once per `Put` off the lock and stashed on the internal `lruItem`; the metadata walk remains O(1).


## 1.12.12 — 2026-09-24

## 1.12.12

### Cache diagnostics: L1 key multiplicity fields on `/debug/apistage`

`cache.ResolvedEntryMeta` (readable at `/debug/apistage`) gains four new fields per resident entry:

```
rbacSubGen  perPage  page  extrasHash
```

Together with the existing `CacheEntryClass`, `GVR`, `Stage`, and `BindingUID`, a row now carries every `ComputeKey` input except the class-constant `resolvedKeyVersion`. Two resident entries for the same logical object can now diff to a **named** component rather than to "something else".

**`extrasHash`** is `HashExtras(Inputs.Extras)` — the same canonicalisation `ComputeKey` uses — so extras-equal implies hash-equal with no second derivation. This is strictly more precise than an `extras_len` field, which is blind to same-cardinality value changes.

**`rbacSubGen`** is stamped at exactly one construction site (`helpers.go`); every other class leaves it zero. A `0` therefore means either "this subject's RBAC generation never advanced" or "this class never stamps" — `CacheEntryClass` on the same row distinguishes them. Field is not `omitempty` because zero rows are half of any meaningful comparison under the multiplicity hypothesis.

The dispatch log line also gains `rbac_subgen` (the value is already computed; this is a copy). `extras_hash` is deliberately absent from the log line: `slog` evaluates arguments before the level check, so a `HashExtras` call there would marshal-and-hash on every emit at `warn` and produce nothing.

No key derivation changed. No behaviour changed. No action required on upgrade.

### Docs: corrected cost commentary on `extras_hash` and `lruItem.extrasHash`

Comment-only change (`helpers.go`, `resolved.go`). Two capacity figures stated correct arithmetic for the wrong regime; both are rewritten to name steady-state vs. boot-seed separately and to rest on arguments that hold regardless of traffic level.


## 1.12.11 — 2026-09-23

## 1.12.11

### Cache: informer-store divergence detection (deliverable B)

Previously, all three repair paths in the cache were keyed on object disappearance — a lost UPDATE where the object remained present in the store went undetected. The live capture of issue #237 read `divergent: 0` with the defect active because of this gap.

This release inserts a comparison at the point where truth arrives: the ListerWatcher decorator compares every incoming snapshot against the current store before forwarding it, covering the full GVR set at zero additional API server load. Four divergence classes are now detected:

- Lost UPDATE (field change not applied to store)
- Lost DELETE
- Lost ADD
- UID phantom — delete-recreate where the store holds the old object under the same name

On the snapshot path, client-go has already repaired the divergence by the time the comparison runs; the decorator counts and logs only. On the deadline path (no Replace in flight), a real repair is triggered via `relistGVRForRepair`. Repair is globally serialised — one relist in flight across all GVRs at a time — so a correlated divergence cannot take the entire cache non-servable simultaneously.

An alarmable circuit breaker, FIFO-by-detection queue with per-GVR dedupe, and refusal for shared-factory-owned GVRs are all included. New counters distinguish divergences repaired by client-go from those triggering an explicit relist, so the "divergence climbing while repairs flat" alarm does not fire on correctly handled snapshot divergences.

**Scope limit:** the oracle is the incoming snapshot, not the API server. If the snapshot itself is a stale watch-cache read — the open candidate for issue #237 — the comparison finds equality and all divergence counters read 0 with the defect active.

Also adds a `coordinates` metric (distinct dependency coordinate count) alongside the existing `records` metric.

### Cache: repair-refusal now tests informer ownership, not GVR group

The predicate guarding store repair previously used `IsNavigationDiscoveredGroup(gvr.Group)` as a proxy for "does this GVR own its informer." This was coincidentally correct under current routing but would silently break if a factory-built GVR appeared in a navigation-discovered group: the repair would tear down the shared factory's cached informer and hand back the stopped one, while `store_repairs_fired_total` counted a success.

Ownership is now recorded as `ownsInformer` on the per-GVR verification entry at construction time — the only point where the answer is known. `enqueueStoreRepair` tests that field exclusively.

Documentation updated to state explicitly which GVR classes have bounded staleness and which do not.

### Cache: forced pass skips rather than falling back to RV=0

When `lastSyncRV` was empty, the forced verification pass was silently falling back to `ResourceVersion: "0"`. Under RV=0 the cacher serves whatever it has, which may be older than the store, making the `rv != up.rv` divergence comparison meaningless — it could manufacture false divergences, trigger unnecessary repairs, latch the circuit breaker, and fire `store_repair_ineffective_total`. This was reachable: a confirm pass landing before the informer syncs leaves `HasSynced && servable && rv == ""` until the next pass.

The forced pass now skips under reason `no_sync_position` rather than degrading. Additional hardening in this commit: `enqueueStoreRepair` re-checks `repairPending` under the second lock; load-bearing ordering in `forcedVerify` is now documented inline.


## 1.12.10 — 2026-09-23

## 1.12.10

### Observability

#### New: `/debug/store` endpoint

A new debug endpoint `GET /debug/store?gvr=&namespace=&name=` reports what the informer store holds for a single object coordinate — resourceVersion, uid, generation, creationTimestamp, a SHA-256 of the stored bytes, the full stored representation, GVR servability conjuncts, indexer count, and event clocks.

This gives operators a direct way to answer "is the informer store stale, or is the L1 cache cell stale?" — previously the two states were indistinguishable through `/debug/apistage` and `/debug/reconcile`, which both sit downstream of the store. The endpoint makes no apiserver contact and returns `200` with `found: false` for unregistered GVRs (a `404` would be ambiguous with an unregistered route).

#### New: reflector LIST/WATCH path attribution per GVR

A `WrapTransport` hook installed before the first client is built now records which code path each informer's reflector took at establishment — watch-list (SendInitialEvents streamed from the apiserver watch cache) or classic paged LIST.

Two new expvar instruments are exposed:

- `snowplow_reflector_path` — aggregate counter
- `snowplow_reflector_path_by_gvr` — per-GVR map, answering whether a specific GVR has relisted and via which path

A `WARN` log fires only when a GVR's recorded path changes. The per-GVR map is gated to GVRs with a registered informer and to requests shaped like reflector establishment (non-zero resourceVersion), preventing false alarms from passthrough LISTs and from in-flight teardown races. State is pruned in `deletePerGVRStateLocked` to avoid accumulating permanent rows for retired CRD versions.

The URL classifier (`parseResourcePath`) uses `IndexByte` with no per-call allocations; a zero-allocation property is asserted by `TestParseResourcePath_DoesNotAllocate`.


## 1.12.9 — 2026-09-21

## 1.12.9

### New: jq module for Kubernetes resource quantities

A new built-in jq module (`quantity.jq`) adds quantity parsing for Kubernetes resource strings — CPU values like `"100m"`, memory like `"71192Ki"`, and nanosecond-scale metrics like `"4817987n"` — converting them to base units so they can be compared, sorted, and passed to the existing `health` functions.

Previously, RESTActions joining resource requests with metrics.k8s.io samples had no way to turn opaque quantity strings into comparable numbers. The join was correct but produced a table that could not answer any question.

Functions added:

- `quantity` / `millicores` / `bytes` — parse a quantity string to a base-unit number; returns `null` (not zero) when the input is unparseable, so a single bad row does not corrupt a ratio across the whole table
- `sum_quantities` — sum quantities across multiple containers in a pod
- `utilization_pct(used; cap)` — same shape and rounding as the existing `usage_pct`
- `provisioning_verdict` — classifies a workload as `Overprovisioned`, `Right-sized`, `Underprovisioned`, or `Unknown` using 25/80 thresholds
- `provisioning_severity` — numeric rank for sorting; `Underprovisioned` outranks `Overprovisioned` because throttling is an immediate risk, not just waste

**Case is intentionally not folded:** `"100m"` (millicores) and `"100M"` (100 million) are different; a case-insensitive parser would silently misreport one as the other.

**Caller note:** `metrics.k8s.io` reports a ~17 s window, not a sustained average. A `provisioning_verdict` built on it is instantaneous; callers presenting these verdicts should communicate that.

### Dependencies

- `go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracehttp` bumped from 1.44.0 to 1.45.0.

### CI

- Release-notes generation workflow added (fleet-wide rollout, trigger-only shim).


