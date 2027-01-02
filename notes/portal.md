## 1.8.335 — 2027-01-02

### RBAC and RESTAction Alignment

Reader roles for developers, SREs, and reader groups now explicitly reference the RESTActions shipped in the release namespace. All three role types derive permissions from a single source list.

A new lint script ensures the permission list, shipped RESTActions, and RBAC roles remain synchronized. Updates to `docs/configuration.md` reflect the current role definitions.


## 1.8.334 — 2027-01-01

### Portal Improvements

The audit page now displays labels for more records, shows emergency access details, and indicates who received what. The activity chart counts each record once at the time of first delivery.

Blueprints currently being deleted now display their status, and no new versions are submitted for them. Compositions with unknown health status now explain why.

Grant names and labels are valid for every group name. Roles written by the admins policy are checked by the API server. The list of recurring errors reads the log once.

### Fixes

Fixed an issue on the audit page where a name without an object was not preserved across every jq version.

CI now names the published chart by its whole address. The reference check looks the chart up where it is published.


## 1.8.333 — 2027-01-01

### Features and Improvements

*   **Action Visibility:** Actions that cannot be used are now visible but greyed out, displaying the reason why they are unavailable instead of being hidden.
*   **Service Desk Queue:** The queue now lists all organization requests for users with read permissions.
*   **Blueprint Navigation:** Submitting a new blueprint version now redirects to the version's status page. Versions without critical actions explicitly indicate this status.
*   **Error Reporting:** Failed read operations now report the specific HTTP status code and the content that was read.
*   **Version Cards:** Tested versions retain their name on cards even when they are no longer the newest version. Widgets for failed reads maintain a valid status when the read operation succeeds.


## 1.8.332 — 2026-12-30

### Fixes

*   Sidebar navigation badges now display their counts. Previously, badges were not drawn because the RESTAction status was not resolved.
*   Sidebar navigation entries for pages with the same name in different namespaces now maintain separate references. Previously, these entries shared an ID, causing conflicts.


## 1.8.331 — 2026-12-30

## 1.8.331

*   **Missing Chart Workflow:** The Blueprint page and Marketplace entry now provide an "Add new registry" button when a chart is not found in the catalog. Previously, these pages displayed a message indicating the chart was unknown without offering a next step.
*   **Permission Indicators:** The "Add new registry" button is disabled with an explanatory reason for users who lack permission to add a registry.


## 1.8.330 — 2026-12-30

## 1.8.330

### Fixes

*   Corrected the approval badge display for blueprints installed from OCI registries. Previously, the blueprint detail page incorrectly showed "Community" instead of "Approved here", and compositions based on these blueprints failed to display the approval name. The logic now consistently determines the installed version digest across onboarding records, catalog entries, and platform records to ensure the badge reflects the correct approval status on blueprint and composition pages.


## 1.8.329 — 2026-12-30

## 1.8.329

### Fixes

- Blueprint tiles on `/blueprints` now correctly display "Approved here" for charts from HTTPS repositories. Previously, these were mislabeled as "Community" and excluded from the "Approved here" filter because the tile logic only checked `chart.digest` instead of `chart.archiveDigest`.
- Tile approval status logic now matches the blueprint detail page for the installed version.


## 1.8.328 — 2026-12-30

### Breaking

- Requires `frontend` and `frontend-crds` 1.8.250 or later.
- Dashboard counts since previous sign-in require `authn` 0.100.0 or later.
- The `loginTimes.namespace` configuration for the dashboard page is no longer read.

### Features

- **Dashboard:** Counts since the previous sign-in are now calculated in the browser.
- **Blueprints:** A card on the blueprint page displays how the controller runs and who set each value; settings can be changed directly there.
- **Controller Pools:** A new page lists blueprints per shared pool, allowing moves and settings changes. Warnings appear if the server accepts but drops a change.
- **Translations:** Additional page texts are translated into Italian. Missing catalog keys now fail checks.
- **Charts:** Icon URLs now point to specific commits instead of branches to prevent future breakage.

### Fixes

- **Write Verification:** Incidents, reviews, access requests, and agents now verify that writes took effect. Previously, success messages appeared even when older CRDs pruned new fields (such as `spec.rejectReason` or `spec.closed`) and stored nothing. Users now receive a warning if the returned data does not match the request.
- **Sharing:** The Access page Share form re-reads each picked composition before writing.
- **Registries:** Tests now identify clashing charts by name.
- **Resources:** Warnings for unfinished external creates only appear when none of the resource's ends were recorded.


## 1.8.327 — 2026-12-29

### New Features

*   **Update Confirmations:** Updating blueprints or marketplace items now requires confirmation detailing impacts on compositions. Platform-owned blueprints do not show the Update option.
*   **Builder Publish Status:** Publish operations now display progress and indicate when waiting. Waiting states can be filtered and viewed separately.
*   **Approvals Page:** A new page lists blueprints requiring onboarding completion for users with approval rights.
*   **Blueprints Page:** Now displays only blueprints the user can create.
*   **Onboarding Locks:** Unavailable actions during onboarding are locked with an explanation.
*   **Sharing and Access:** Sharing confirmations detail who receives access. Refused write operations explain the reason. Access rights are validated against the composition object directly.
*   **Audit Logs:** Users involved in a change are now fully visible, removing the previous 50-user limit.
*   **Marketplace:** Added support for clusters using the Cilium network.


## 1.8.326 — 2026-12-29

## 1.8.326

*   **List Status Clarity:** Pages now explicitly distinguish between lists that are empty and lists that could not be read.
*   **Blueprints:** Added a title for users who cannot install blueprints.
*   **Composition:** Failing conditions display first. Navigation to the graph requires two fewer reads. Addresses without a kind open the composition.
*   **Groups:** Confirmations now specify who and what is affected.
*   **Namespace Menu:** The top row counts tenants.
*   **Builders Overview:** The three builders share a unified layout.
*   **Widgets:** Valid when prepared without the page's parameters.


## 1.8.325 — 2026-12-28

## 1.8.325

### Fixes

- **Marketplace:** Fixed an issue where manually typing a chart address and version prevented installation. Users can now enter these details by hand to install charts.


## 1.8.324 — 2026-12-26

## Changes

*   Added RBAC templates for group managers and updated page reader permissions in the groups-page helm chart.
*   Updated onboarding gate and state templates.
*   Modified blueprint new version failure alert configuration.
*   Added test scripts for group managers and composition definition review.
*   Updated blueprint gating, onboarding, and composition status test scripts.
*   Updated CI linting workflow and blueprint key fixtures.


## 1.8.323 — 2026-12-26

### Breaking Changes

- The `audit-page` chart requires `frontend` version 1.8.246 or later.

### Audit Data Freshness

Audit pages now display how recently the displayed records were read. This applies even when no records are found for the selected period. A descriptive sentence has been added under the page title to clarify the list contents.

### Configuration

The following charts now support an optional `auditNamespaceSince` value to filter audit records by namespace age. The default value is empty.
- audit-page
- compositions-page
- dashboard-page
- settings-page


## 1.8.322 — 2026-12-26

### Breaking

*   Compositions page requires `frontend` and `frontend-crds` 1.8.243, and `snowplow` 1.12.99.
*   Password reset in Settings requires `frontend` 1.8.246.

### Changes

*   Pages now explicitly indicate when a read failed or was refused, replacing previous ambiguous states such as "0", "none", or a calm appearance.
*   Marketplace catalog data is now stored in eight parts by a cluster job and read by name by the pages.
*   Tabs with translated labels use stable keys, ensuring `?tab=` URL parameters open the correct tab regardless of the selected language.


## 1.8.321 — 2026-12-24

### Fixes

Fixed an issue where clicking certain per-row buttons resulted in a 500 error ("This page couldn't be opened") instead of navigating to the intended page. The navigation paths were previously configured as unresolved placeholders, which the portal incorrectly interpreted as jq programs.

The following buttons now correctly resolve the row's address and open the target page:
- **Compositions:** Create button in the composition drawer.
- **Dashboard:** "Ask Agentiko why" and "Open" buttons.
- **Incidents:** "Open alert" and "Investigate" buttons.
- **Observability:** "Open" button on the reconciliation table.

Validation scripts were updated to flag navigation paths that rely entirely on unresolved placeholders.


## 1.8.320 — 2026-12-24

### Breaking
*   The creator stamp policy is now a Kyverno `MutatingPolicy` replacing the `ClusterPolicy`. It applies only when `creatorStamp.enabled` is `true`. Install this version before moving to Kyverno 1.20.

### Features
*   **Failed Reads:** Interfaces now display errors when a read fails instead of showing 0, "none", or a calm state. Edit forms prevent saving until values load.
*   **Composition Sharing:** Share settings are accessible from a composition's page menu.
*   **Audit Logs:** Identity provider events (sign-ins, sign-outs, account changes) appear on the audit page.
*   **AI Spend:** Budget notices trigger at 80% and 100% usage. Data respects the user's language.
*   **Blueprints:** Rejected versions show status and timestamp. The Versions card indicates available updates.
*   **Service Desk:** Requests raised from a composition carry the blueprint's named queue.
*   **Mobile:** Access grants table columns fold under capabilities on phone screens.

### Fixes
*   Registry response times under 0.5ms are now recorded as 1ms instead of being dropped.

### Dependencies
*   Requires `frontend` 1.8.240 and `frontend-crds` 1.8.237.


## 1.8.319 — 2026-12-24

### Breaking

- The **Create namespace** button in the Marketplace is now controlled by a separate switch `adminCreateNamespaces`, which is off by default. Administrators must enable it alongside `adminGroupWriteAccess` to allow users to create namespaces.
- An empty `tenancy.label` value now consistently means `krateo.io/tenant=true` across all pages. Previously it meant "any value" in some contexts.

### Features

- **Marketplace:** Operators and required blueprints are now shown together with an Operators tab. Certification evidence is grouped into a single panel. Deprecated charts show deprecation notices.
- **Service Desk:** Users can raise a support request directly from a composition's header menu. The request form is pre-filled with composition details.
- **Settings:** Administrators can upload a platform logo and symbol via Settings > Platform. These appear in the menu, sign-in page, and tab icon.
- **Tenants:** Tenant display names are consistent across the sidebar and cards. Optional tenant renaming is available via `tenancy.rename.enabled`.
- **Compositions:** Compositions shared by name are now always readable by holders. Users can share compositions by name from the Access page.

### Fixes

- **Mobile:** Tables in Users, Full list, and Composition values now stack columns under the name on narrow screens to prevent cutting off content.
- **Incidents:** Incident pages and lists now display the affected object (e.g., Pod, Namespace). Alerts not about their composition no longer draw incorrect links.
- **Compositions:** Fixed duplicate listing of compositions with multiple definition versions. State labels are now consistent across pills, cards, and lists.
- **Observability:** Failed tabs offer "Ask Agentiko" beside Retry. Scale confirmations list the specific change (e.g., "Replicas: 3 -> 5").
- **Dashboard:** The recent changes step now waits for platform namespaces to be found, ensuring shared compositions are included.


## 1.8.318 — 2026-12-23

Manifest values marked as secret in the schema are now masked on the server. Values previously visible in the Manifest card appear as dots. This requires frontend 1.8.237.

Audit page visibility rules for privileged-access proxy requests have changed. Namespace members see limited information (who, what, when, result) for requests within their namespace. Administrators see full details. Records without a namespace are visible only to users who may list every namespace.

### Audit Page Enhancements

The Audit page now displays group changes, privileged-access proxy requests, and `grant.exchange` events. Group changes show intent and outcome. Performance improvements reduce data transfer for record lookups from 261 MB to 38 MB on large datasets.

### Infrastructure

The `server-dry-run` CI job retains unchanged CRDs between test groups instead of recreating them, reducing execution time.

### Dependencies

*   frontend: 1.8.237
*   frontend-crds: 1.8.236
*   identity-lifecycle: 0.21.0
*   agentgateway-policies: 0.8.23


## 1.8.317 — 2026-12-23

## Breaking

*   Requires frontend version >= 1.8.237.

## New Groups Management

Two new pages, `/groups` and `/groups/{id}`, enable listing, reading, and changing identity provider groups based on the signed-in user's permissions.

*   **List:** View groups nested within groups.
*   **Details:** Inspect people, rules, usage, and nested groups for any group.
*   **Management:** Create, describe, add or remove people, and delete groups.
*   **Access:** Assign a Role and RoleBinding at one of three levels via a drawer on every list row.

### Interface Updates

*   Names wrap; people and counts fold under the name on mobile.
*   Forms are flat.
*   Page titles and sentences use translation keys.


## 1.8.316 — 2026-12-23

### Blueprint Onboarding

*   A **Reject** button now appears beside **Approve** when platform settings enable `decide.reject`. Administrators must provide a reason (10–500 characters). Rejection details are recorded and visible to the owner.
*   Approved blueprints can now receive a **new version**. The page compares the new version against the approved one, displays the workflow steps, and allows cancellation. Widgets declare extra state reads to prevent cache sharing between users.

### Compositions

*   **Write operations** (Pause, Resume, Sync, Delete, Edit) no longer shift a composition to an unintended version. Writes now target the composition's label version, definition version, or highest numeric version available.
*   The edit form reads the schema at the write version. If the version is unavailable, the form displays a message and disables Save to prevent missing or wrong values.

### Infrastructure and Tests

*   **Linting and tests** no longer fail with "Argument list too long" when processing large `jq` programs. Programs are passed as files via `scripts/_jqprog.py`.
*   **CI rendering** is optimized. Helm charts are rendered once per flag state per lint process rather than per state iteration, reducing redundant renders.
*   The greyed-out **Reject button** on onboarding now includes a click action ID to satisfy Button CRD validation requirements.
*   The onboarding page header logic is consolidated, and the Cancel button now functions as a dismiss action.


## 1.8.315 — 2026-12-23

### Breaking
*   Kyverno ClusterRoles for the `admins-read` policy are renamed. Platforms with `cdcRBACPolicy: Deny` exceptions listing the old names (`*-admins-read-kyverno`) must update to the new names (`*-kyverno-background-role-writer`, `*-kyverno-apiservice-reader`).
*   Service Desk request forms no longer accept `?subject=` or `?body=` URL parameters to prefill text.

### Changes
*   **Service Desk:** Zendesk references no longer include the user name (`zr-<unix seconds>`). User identity remains in platform labels. "Need attention" counts now include requests marked "Not filed" due to missing Zendesk configuration.
*   **Widgets:** Double-clicking action buttons (restart, apply, request) now correctly triggers separate actions instead of reusing the previous timestamp. Requires frontend 1.8.235.
*   **Compositions:** The Values card masks secret settings (passwords, `writeOnly`) and omits values if the blueprint schema cannot be read.
*   **Users:** Deleting a user now removes their exclusive access grants before deleting the account.
*   **Agents:** Platforms not serving agent kinds no longer show "failed read" errors; pages indicate the kind is not installed.
*   **Tenancy:** Empty `tenancy.label` values now consistently resolve to `krateo.io/tenant=true` across all lists and dashboards.
*   **Security:** Built-in and new users default to empty picture addresses to prevent fetching assets from outside services.

### CI and Linting
*   Rendering lints and blueprint checks now run in parallel.
*   New lints verify jq syntax, access stage shapes, template catalog keys, and absence of outside asset URLs.
*   Download scripts retry on network errors (429, 5xx, connection reset).


## 1.8.314 — 2026-12-23

### Breaking
*   Multiple charts now require `frontend` and `frontend-crds` 1.8.235.
*   `blueprint-onboarding-page` requires `snowplow` and `snowplow-crd` 1.12.92.
*   `clusters-page` requires `core-provider` 2.13.183.
*   `compositions-page` requires `core-provider` 2.13.180.
*   `observability-page` requires `krateo-observability` 0.1.110.

### Access Control
Detail pages for Compositions, Blueprints, Alerts, Incidents, Clusters, and Agents now distinguish between access denied and missing resources. Users without read rights see a refusal message rather than a "not found" error.

### Dashboard
New users see a first-steps guide upon login. Composition cards display two per row on large screens. The "Recent changes" card filters by the selected tenant and excludes internal page actions.

### Compositions
A "Sync now" button allows manual reconciliation requests. Resources lacking health signals explicitly display "No health signal" with the reason in the tooltip. Version drift detection differentiates between older running versions and newer ones.

### Observability
SLO calculations now exclude maintenance windows. The Scale button displays as disabled with a reason when users lack patch permissions.

### Settings
User invitations can be managed via an identity provider. The theme customization form layout has been optimized to reduce vertical space.

### Fixes
*   Maintenance notes now appear under the Availability card title.
*   Incident fix steps without scripts no longer show a "Last run" line.
*   Alert pages no longer mislabel state observation times as "last checked".
*   Invitation widgets validate correctly against frontend CRDs.
*   The `portal-agents` namespace is preserved when the release is removed.


## 1.8.313 — 2026-12-22

### Breaking
- `alerts-page` and `incidents-page` require `frontend 1.8.233` and `snowplow`/`snowplow-crd >= 1.12.92`.
- `service-desk-page` requires `frontend 1.8.231` and `zendesk-kog 0.5.1`.

### Alerts and Incidents
- Lists now show incidents and alerts from every namespace the caller may read, rather than only the release namespace.
- The tenant filter (`?projects=`) now correctly narrows counts, lists, and dashboard figures.
- Composition links appear on alert and incident pages only if the caller may read the composition.
- Actions such as Close, Discard, and Re-analyse are hidden or disabled based on access reviews.
- Empty states indicate visible namespaces and disable "New alert" if creation is not permitted.
- Incident analysis states display specific messages for known reasons.

### Service Desk
- Reply threads load correctly using `ZendeskRequestConversation` kinds; tenants can now reply.
- Reply forms include confirmation dialogs and localized refusal messages.
- Status, priority, and kind labels are localized via the catalog.
- 404 errors distinguish between unsupported kinds and missing objects.

### Audit
- Pages display only people's sign-ins and step-ups, excluding service sign-ins and token exchanges.
- Fixed evaluation errors in the audit record drawer.

### CI
- New translatable fields in the frontend no longer block portal changes during linting.
- Release notes are now generated using OVHcloud AI Endpoints.


## 1.8.312 — 2026-12-22

## 1.8.312

### Fixes

**Registry fetcher blocked from reaching the API server on managed clusters** — On clusters where the network treats the API server address as the node itself (e.g. managed clusters with a per-node proxy), no `ipBlock` rule — including `0.0.0.0/0` — matched the API server, so the fetcher's NetworkPolicy cut it off and the Marketplace stayed empty.

A new option `marketplace.registries.apiServerEgress` controls how the fetcher's egress policy is written:

- `address` (default, existing behaviour) — targets the API server by IP address in an `ipBlock`.
- `port` — opens the configured `apiServerPorts` with no `to` block, allowing egress to any address. Use this on clusters where `address` mode fails. Note: a port-based rule reaches all addresses, so ports below 1024 are refused by this policy.

Setting an unrecognised value fails the Helm render with an explanatory message.

**Files changed:** `helm/portal/templates/_registries.tpl`, `helm/portal/templates/marketplace-registries.fetcher.yaml`, `helm/portal/values.schema.json`, `helm/portal/values.yaml`, `scripts/test-registry-kyverno.py`.


## 1.8.311 — 2026-12-21

## 1.8.311

### Bug fixes

**Announcements slot** (`blueprints`, `compositions-page`): the slot was drawing a "Data source unavailable" error card whenever the configured source RESTAction did not exist in the portal namespace. The slot now reads through a portal-owned `announcements-slot` RESTAction that resolves the source in-process (`resolve: true`, with `continueOnError`), so a missing (404), refused (403), or failing source renders as nothing instead of an error card.

**Announcements slot** — the slot's filter was reading `.source.items` from the resolved envelope. An in-process resolve returns the full envelope (`{kind, apiVersion, metadata, spec, status}`), not the bare answer, so a source that returned data drew nothing. The filter now reads `.source.status`.

**Composition detail page**: every page view triggered a full live resolve because `composition-detail` contained the catalog steps (ConfigMap + blueprints index via an `endpointRef`). Those steps move to a new `composition-detail-catalog` RESTAction; `composition-detail` now reads only the Kubernetes apiserver and is eligible for caching (snowplow #1861). A catalog that cannot be reached leaves the rest of the page unaffected.

**builder-publish**: `values.yaml` held example values for `name`, `builder`, `branch`, `target.namespace`, `target.repo`, and `files`. Because core-provider does not mark a field required when `values.yaml` supplies it, a claim missing any of these was rendered against the placeholder values. Those defaults are removed; the examples move to `ci/ci-values.yaml` (excluded from the package via `.helmignore`). A claim with neither `files` nor `filesBundle` now fails the render instead of committing a placeholder README.

**compositions-page**: the verdict lead no longer includes a Kubernetes reason code (a code is never shown to the reader; the next-step line already explains it).

### Features

**Blueprints detail page**: the announcements slot (the compact alert strip already on the dashboard and compositions pages) is now available on the blueprint detail page. Configure it with `announcements.apiRef` (`{name, namespace}` of the serving RESTAction). Off by default; unset leaves the page unchanged. The strip's cache is partitioned by blueprint name and namespace.

**compositions-page**: the Status card's verdict sentence is now a catalog i18n key (`app.compositions.status.*`) with figures and dates as parameters, so the sentence renders in the user's language. `pausedAt` is added alongside `pausedSince` in the shared helper. Keys: keys-requests/76.

**Filters — active-filter chips**: chip labels are now catalog messages (`fx_chips` / `fx_facet` wired to `labelKey` / `labelParams`), enabling translation. Applies across dashboard, portal, portal-agents, and reviews-page. Keys: keys-requests/66.

**Filters — agents status chip**: the status chip reads human-readable labels ("Not registered" / "Not accepted") instead of raw status codes. Keys: keys-requests/67.

### CI / scripts

`scripts/_chart_values.py` centralises the logic for picking a chart's values file (preferring `ci/ci-values.yaml` when present), matching what `lint.yaml` already does. All render/lint scripts now use it. `lint-search-chips` now errors (instead of skipping) when a chart render fails.


## 1.8.289 — 2026-12-08

## 1.8.289

### Blueprint contract v2 support

Three commits add opt-in support for contract v2 in the blueprint onboarding flow.

#### Opt-in toggle

A new **Contract** row appears on the blueprint card and on the Approve facts panel once a blueprint is registered. Approvers can opt a blueprint in to contract v2 (sets `contract.version: "v2"` in the record) or switch it back off (a merge-patch with `null` removes the key). The toggle is disabled for non-approvers, with a visible reason. Switching off asks for confirmation first; opting in goes through the same shared-write confirmation dialog used elsewhere, naming the blueprint. Blueprints not yet opted in have no `contract.version` key.

#### Contract proof read and displayed

For blueprints opted in to v2, the sandbox card now reads `<bp>.tested-contract` from the rollout ConfigMap and reports the proof state:

- **Absent** — blueprint has never been tested against the contract.
- **Empty** — the last contract test failed.
- **`v2`** — contract proved for the tested digest.

`install:contract:*` failures surface in the sandbox card with the platform's own sentence.

#### Approve gated on proof

For opted-in blueprints, **Approve is blocked until a passing contract proof exists** for the current digest. After Approve, the Contract row reflects the proven state and Re-run test reruns the sandbox on the same digest.

### Files changed

New widget templates: `button.blueprint-contract-{optin,off,disabled,rerun,rerun-off}`, `flex.blueprint-contract-{box,rerun-box}`, `paragraph.blueprint-{contract-note,approve-explain}`, `alert.blueprint-approve-contract-{failed,info}`. The register form gains the opt-in checkbox (off by default). `restaction.blueprint-onboard-state` extended significantly. Two new test scripts: `test-blueprint-contract.py`, `test-blueprint-contract-proof.py`.


## 1.8.288 — 2026-12-08

## 1.8.288

### Blueprint onboarding: sandbox test step

The onboarding flow gains step 3 (`?step=sandbox`), implementing the full sandbox run and approve gate:

- **Run** creates the `run-<blueprint>` ConfigMap in the sandbox namespace as the calling user. Phase is derived from the request, the runner Job, and `krateo-system/blueprint-rollout` (queued → running → done → expired). A failed run surfaces its recorded reason.
- Viewers who are not approvers see Run disabled with an explanation.
- **Approve** (step 4) is gated: the button is enabled only when `last-test` starts with `Passed` and `tested-digest` matches the digest being approved. Refusal messages are shown from their `blueprint-rollout:` / `blueprint-sandbox:` prefix. The gate alert now replaces the separate "tested check" row and "Why it failed" box on the Approve form.
- An absent `blueprint-rollout` ConfigMap is treated as _unavailable_; an empty one is _not tested yet_.

**Security fix:** The sandbox Job read was previously eligible to be included in the `admins-read` ClusterRole (which has no namespace). It is now explicitly excluded from that role; the read runs only in `krateo-sandbox` under the `krateo-sandbox-requester` Role.

### Observability SLOs

The SLO tab gains a link to the HyperDX deep-dive for each SLO series, and the UI availability objective is now rendered.

### Dashboard page: i18n catalog keys

35 static on-screen text literals in `dashboard-page` now carry a `<field>Key` sibling populated from the `app.dashboard.*` frontend catalog (frontend PR #964). The literals are kept as fallbacks. Requires **frontend >= 1.8.190** (shipped).

### Lint tooling

`lint-dashboard-keys.py` is replaced by `lint-chart-keys.py`, which is fixture-driven and covers every chart under `helm/`. Each chart opts in by adding a fixture under `scripts/fixtures/chart-keys/<chart>.json`. Fixtures can now declare multiple named renders (with their own Helm values) to cover flag-gated widgets; failures name the chart and the render. `lint.yaml` runs the lint once per fixture.


## 1.8.287 — 2026-12-08

## 1.8.287

### Blueprint alerts — three new failed reasons from core-provider 2.13.164/2.13.165

The portal now surfaces alerts for three `CompositionDefinition` failure reasons added in core-provider 2.13.164:

- **`ChartDigestNotEnforceable`** — shown for both owner and follower blueprints. The alert title was corrected: for a follower, the controller keeps running and may still enforce pins, so the title now reads "This blueprint can't be offered: its chart pin can't be enforced" rather than implying the controller has stopped.
- **`ManagementPolicyInvalid`** — the reconciler keeps running but acts in observe-only mode, so the title now reads "Changes to this blueprint aren't applied: its management policy can't be read" instead of the previously over-stated "is not being reconciled".
- **`DeletionPolicyInvalid`** — new alert with title and action sourced from core-provider's reason table.

### `ReconcilePaused` treated as Paused, not Unobserved

A blueprint with `Ready=Unknown/ReconcilePaused` and no `Synced` condition was previously shown as an orange "unobserved" pill. It is now shown as Paused.

### Reason-definition pin moved to core-provider 2.13.165

`CORE_PROVIDER_REF` advances from 2.13.162 → 2.13.165. The 2.13.164 and 2.13.165 reason JSON files are byte-identical; the generated reason tables are unchanged from 2.13.162 except for the three new rows above.

### CI: release-notes workflow pinned to 3.8.0

The reusable release-notes workflow was re-pinned. Previously, a failed feed push or Slack post could leave the release run green; 3.8.0 fixes that.


## 1.8.267 — 2026-12-02

### Blueprints: warning when number|string type check fails

When core-provider detects that a CompositionDefinition's schema contains a `number|string` field and sets `NumberOrStringPolicyChecked` to `TypeCheckFailed` (False), the blueprint detail page now surfaces a warning under the blueprint header. The warning includes the condition message verbatim and the note "Writes of this kind can be refused until the chart's schema is fixed." This does not affect the blueprint's Ready status.

Conditions of `Checked`, `NotChecked`, or the absence of the condition (older core-provider) show nothing — no floor condition is required.

Requires **core-provider 2.13.157** or later for the warning to appear.

**Dependency:** core-provider pinned to 2.13.157.


## 1.8.266 — 2026-12-02

### 1.8.266

Each chart that declares a `core-provider >= 2.13.156` floor requirement now also carries a human-readable reason annotation (`krateo.io/requires-core-provider-reason`). The installer prints this reason verbatim when the floor is violated, so operators see a clear explanation instead of a bare version constraint.

Charts updated: `blueprints-page`, `clusters-page`, `dashboard-page`, `marketplace-page`, and the umbrella `portal` chart. The `clusters-page` reason specifically notes its dependency on `status.projectedCredentials` and `SeedOwnership`.


## 1.8.265 — 2026-12-01

## 1.8.265

### New features

**ProjectedCredentials support in Retire flow** (`core-provider >= 2.13.156` required)

core-provider 2.13.156 now projects chart credentials to targets for both `username+passwordRef` and `pullSecretRef` forms. As a result, the private-chart workaround (`privateChartRule`, `privateChartInstallNotice`, the cluster-detail private-chart row) has been removed. The Retire flow now reads the target's `ProjectedCredentials` condition:

- `Live` or `Unknown` — Retire is disabled; the portal lists the copied Secrets and blueprints by name (`Unknown` notes "as of the last check").
- `Abandoned` — stated plainly.
- Absent condition — existing behaviour is preserved.
- Target being deleted — shows "Retiring: waiting for credential copies to be removed" with no Edit or Retire button.

The portal surfaces information only and never offers the abandon annotation.

**TargetIsHub diagnosis**

When a connection is Healthy but `Ready=False` with reason `TargetIsHub` (the target's server is the platform's own cluster), the cluster detail and register wizard Verify step now explain who fixes it. The cluster list tags such targets; both pickers omit them. Older core-providers write no such reason — no change in that case.

**SeedOwnership diagnosis row**

The `SeedOwnership` condition is now shown in cluster detail as a non-blocking diagnosis row:

- `SeedObjectsNotOwned` — warns and lists the objects from the condition message.
- `SeedOwnershipUnknown` — informational row.
- `Owned` or absent (older core-provider) — nothing shown.

This row may appear alongside other diagnoses and does not block Retire or deploy.

### Dependency updates

- `core-provider` floor pinned to `2.13.156` across `blueprints-page`, `marketplace-page`, `clusters-page`, and `portal` charts.
- Dashboard page updated to follow the shared `_target-health.tpl` helper (picks up `TargetIsHub`, removes the now-redundant private-chart rule).

### Required action

Charts that declare `krateo.io/requires-core-provider` now require `>= 2.13.156`. Upgrade core-provider before deploying this release.


## 1.8.81 — 2026-10-21

## 1.8.81

### What changed

**`acceptance.s6Probe` removed from `helm/portal`**

This key was read by nothing at 1.8.80 — no template, no script, no UI. The feature it once armed (a `/s6-probe` nav entry resolved via the `page:<slug>` convention) left the portal chart when every page moved to its own chart. The key, its schema entry, and its values block are all removed. No behaviour is lost; a deployer who had this set in production (it was present on krateo-057) can drop it without consequence.

**`namespace` now has `minLength: 1` in all fourteen page-chart schemas**

An empty namespace is never valid. All fourteen page charts now reject it at the CR level, matching the constraint the installer already applies. This catches the error earlier and more clearly than a leaf-release failure would.

**`lint-values-schema` CI gate now covers all fifteen charts (was: only `helm/portal`)**

The gate has checked only the root portal chart for its entire life. After the page-split in #261 introduced fourteen new schemas, those schemas were tested by nothing — the `readerGroups` default strips were landing on green CI runs that never looked at them. Coverage is now 1 chart → 15. A run that discovers zero charts now fails rather than reporting clean.

**New CI rule: authorization keys may not declare a schema `default:`**

`crdgen` copies a chart schema default into the generated composition CRD, which the API server then materialises into every CR spec. A `readerGroups` default of `["admins"]` was being injected server-side and silently overwriting any tenant grant set through `componentValues` — the page would simply disappear for that tenant. The rule is enforced by `scripts/lint-values-schema.py`; mutation-testing confirmed it catches a reintroduced default with `exit 1`. `namespace` is explicitly exempt (defaulting it saves the installer transcribing it once per component).

`builder-publish` remains excluded from this gate because it is a blueprint chart whose schema defaults are never applied by the installer.

### Not in this release

Closing the fifteen schemas (`additionalProperties: false`) is explicitly deferred. The live installer CR still carries stale keys (`portal.acceptance`, `portal.observability`, leftover `namespace`/`readerGroups` on three page blocks). A strict CRD against a CR with stale keys rejects on write; this change lands once those CRs are clean.


## 1.8.80 — 2026-10-21

## 1.8.80

### Breaking

**Per-page chart split requires installer coordination.** Six more pages now live in separate Helm charts (`dashboard-page`, `compositions-page`, `blueprints-page`, `resources-page`, `search-page`, `portal-agents`). The installer must add the matching CompositionDefinition, CR, and pin for each new chart in the same roll as this portal bump; the bump prunes ~300 templates and those pages will not exist until the new components reconcile.

**`readerGroups` schema defaults removed from all 14 page charts.** Previously, a `default:` in `values.schema.json` silently re-applied the schema default over any group set through the installer's `componentValues`. The schema default is gone in every page chart; `values.yaml` still carries the chart default, which the schema lint permits. Groups set through `componentValues` will now take effect as intended.

**`dataNamespace` and `portalNamespace` removed as page chart values.** A page chart's release lives in the shell namespace, so `.Release.Namespace` already resolves to the portal namespace — no value needed. Remove these from any `componentValues` you set for page charts.

**`devs` role now reaches five pages only.** `devs` is granted `dashboard-page`, `compositions-page`, `blueprints-page`, `resources-page`, and `search-page`. It loses settings, builders, clusters, reviews, observability, and agents compared to prior behaviour. This is a deliberate personas decision, not status-quo preservation.

---

### Per-page chart split completed

`helm/portal` is now the shell only; every page lives in its own chart and namespace. The shell renders layout, theme, header, sidebar, and shared RESTActions — a group needs a shell grant to get any layout at all, whatever page grants it holds.

Completed in this tag: `dashboard-page`, `compositions-page`, `blueprints-page`, `resources-page`, `search-page`, `portal-agents` (converted). Combined with the earlier five charts (`observability-page`, `reviews-page`, `builders-page`, `settings-page`, `clusters-page`) and the three from `#319`, all 14 pages are now independent charts. Equivalence verified: 782 → 815 objects, 0 lost, all 33 gained are Namespace/Role/RoleBinding.

### Shell `readerGroups` value added

`helm/portal` now accepts a `readerGroups` list that renders a Role + RoleBinding in the release namespace, matching what every page chart does. Empty by default; intended for CMP tenants set through `componentValues` rather than a chart default.

### Eleven `resourcesRefs` namespace defects fixed

Page chart templates had been pointing refs at the page namespace when they name data locations (the shell namespace). All eleven are corrected: `marketplace` (POST for CompositionDefinition — was live and rolled), `clusters`, `settings`, `reviews`, `observability`.

### New CI gate: pinned CRD validation

`scripts/lint-pinned-crds.py` validates rendered widgets against the `frontend-crds` version the installer actually pins, not whatever is latest at CI time. A mismatch (e.g. a field present in 1.8.9 but absent in a pinned 1.8.8) now fails CI before the tag ships. A failure to read the pin also fails rather than skips.

### CI: composition-rules lint extended to all page charts

The lint now loads the union of the shell and all 14 page charts, because cross-chart rules (dangling refs, missing targets, containment) only make sense across that boundary. Charts are discovered by glob; hardcoded lists had gone stale three times.


## 1.8.79 — 2026-10-21

## 1.8.79

### Dashboard trial countdown

Trial installs now show a countdown card at the top of the dashboard: "Trial: 5 days 2 hours left — Ends on …". The card turns orange in the final two days and red once the trial has ended. On non-trial installs the card is hidden automatically — no configuration required.

**How it works:**

- A new RESTAction (`restaction.tenant-trial`) reads a `tenant-trial` ConfigMap from the release namespace and computes remaining time on each request, so the display counts down live.
- A new list widget (`list.dashboard-trial`) renders the card using the existing `hideWhenEmpty` mechanism: if the ConfigMap is absent (any non-trial install) the widget produces no output and nothing is shown.
- `page-dashboard` places the strip below the range chips.

**Required setup for trial provisioning:** the party that provisions a trial child namespace must create a `tenant-trial` ConfigMap containing at least an `expiresAt` field (and optionally `plan`). The selfservice blueprint will seed this automatically for new trial children.

Three new Helm templates added (`flex.dashboard-flex.yaml`, `list.dashboard-trial.yaml`, `restaction.tenant-trial.yaml`); no existing templates were modified.


## 1.8.78 — 2026-10-21

## 1.8.78

### Breaking

**Marketplace, incidents, and alerts pages have moved to three separate charts and namespaces.**
The pages that were previously rendered by `helm/portal` into a single namespace are now in:

| Chart | Namespace |
|---|---|
| `helm/marketplace-page` | `krateo-marketplace` |
| `helm/incidents-page` | `krateo-incidents` |
| `helm/alerts-page` | `krateo-alerts` |

Page visibility is now namespace-scoped rather than role-scoped (because `resourceNames` does not apply to `list`, making fine-grained page access impossible within a single namespace). Groups listed in `readerGroups` (default: `[admins]`) receive a Role+RoleBinding in each page namespace; groups not listed cannot discover or reach those pages.

**Three new installer components are required** — a CompositionDefinition, a CR, and a version pin for each new chart. This is an installer-side change outside this chart.

Data reads (Incident/Alert CRs, catalog ConfigMap) remain in `krateo-system` via `.Values.dataNamespace`; only page objects moved.

### Changes

**Composition-detail page slimmed down** (`feat(composition-detail)`). A failing composition previously rendered ~8,200 px of content. The page now shows:
- Only active incidents (Analyzing, Open, Verifying) — one line each; resolved incidents are counted in a footer link to `/incidents`
- Events deduplicated to one row per `(reason, object)` with a count, newest first, capped at five
- Conditions as one line each; True/False state is preserved alongside the colour dot
- Specification and Reconcile-activity cards are hidden when empty
- Metadata trimmed to UID, blueprint, installed version, and manager; namespace and age are in the subtitle

Requires `krateo-platformops/frontend#490` (Listy `footerNavigateTo`, `itemTemplate.ellipsis`) to be released in frontend-crds before `test-ra-input-gates` will pass.

**Wizard header tracks the review step** (`fix(create-wizard)`). While the create form displayed its Review step, the header still read "Step 2 · Configure". The Steps component's new `reviewCurrent` field is now set to the Review step index, so the header advances with the form.

**Design-system pass** (`design-system`):
- Diagnose buttons on composition-detail and incident-detail are now "Ask Autopilot →" (filled, with wand icon) to match the A4 pattern
- "I applied it" on composition-detail is secondary when the controller can run the script, primary when it is the only action (one primary per container, P6)
- Settings: "Add user" moves to the page header action; Users and Audit log become two outlined panels
- Observability tabs: redundant section labels that repeated the tab name are removed
- Marketplace: the category row is hidden when no popular keyword produces categories
- Portal Builder: "Ask Autopilot →" moves to the header, consistent with the other builders

**Documentation** (`docs(pages)`): `docs/snowplow-yaml-api-step-enabler.md` linked the RESTAction at its old path in `helm/portal/templates/`; the link now points to `helm/marketplace-page/templates/`. `docs/overview.md` updated to describe the three page charts, the namespace-as-boundary rationale, `readerGroups` as the visibility dial, and `dataNamespace` as a separate axis from page visibility.


## 1.8.77 — 2026-10-20

## 1.8.77

### RBAC: `devs` persona no longer holds any ClusterRole

The `devs` persona previously carried two cluster-wide grants to satisfy portal reads:

- `devs-list-any-namespace-in-cluster` (namespace list for the project picker)
- `devs-get-list-any-customresourcedefinition-in-cluster` (CRD discovery for dashboard, events, global-search, and the blueprint create form)

Both ClusterRoles are removed. The four page definitions that needed them were changed to ask narrower questions instead:

- **dashboard-data, events, global-search** — CRD discovery (used to identify composition kinds) is replaced by listing CompositionDefinitions through a `userAccessFilter`, dialled by the snowplow service account. This matches how the Compositions page has always worked.
- **projects** — the namespace-list query (used to populate the project picker) is replaced by listing Compositions where the caller has access. The `?projects=` filter scopes compositions anyway, so the picker and the filter now agree by construction.
- **blueprint-formdef** — the CRD fetch on `/blueprints/{namespace}/{name}/new` is no longer required. The not-ready gate now accepts the namespaced jsonschema ConfigMap on its own; the CRD read remains but continues through `continueOnError`. A fix to `$spec` binding (`[ … ] | first`) ensures the stage produces exactly one output whether or not the CRD is present.

Admin pages (alert, agent, agents-policy, controller-configure, marketplace install) and the Blueprint Builder palette retain their CRD reads — those pages are only reachable by `admins` (cluster-admin).

### Lint guard

`scripts/lint-caller-cluster-reads.py` is added and wired into `lint.yaml`. It fails CI on any chart template that binds `devs` cluster-wide, or that adds a caller-dialled cluster-scoped read of `namespaces` or `customresourcedefinitions` outside an approved admin page.


## 1.8.76 — 2026-10-20

## 1.8.76

### Bug fixes

**Preview sandbox pages appeared in the sidebar for admins** (regression in 1.8.75, confirmed live on krateo-057). Navigation discovery lists every namespace where the caller may list `Flex` resources; for admins that included `previewSandbox.namespace`, so ten draft/orphaned page CRs from `krateo-preview` became real sidebar entries. Seven of them shared the label "Event sites", making the pollution visible. Non-admin users were not affected. The fix excludes `previewSandbox.namespace` from the namespace iterator before it fans out, so the sandbox never costs a request. A new test (`the preview sandbox is never listed` in `test-ra-input-gates`) is fixtured on the exact duplicate-label data that was live and confirmed to fail against the pre-fix template.

### Documentation / comment-only

A comment in the 1.8.75 sidebar-nav template cited the wrong function when explaining what authorises the `pages` discovery step. The citation pointed to `bearerAppendForStage`, which lost the nil-ref case in #292. What actually carries the authorisation is `resolveStageEndpoint`: a nil ref resolves to the caller's `<user>-clientconfig` (their k8s credential), and the apiserver evaluates that user. The comment now cites and quotes the correct doc. No template output changed (590 of 592 rendered objects are byte-identical across the two commits; the 2 that differ are `randAlphaNum` secrets that re-roll on every `helm template` run).

### Files changed

- `helm/portal/templates/restaction.sidebar-nav.yaml` — sandbox exclusion filter + corrected authorisation comment
- `scripts/test-ra-input-gates.py` — new test case covering sandbox exclusion


## 1.8.75 — 2026-10-20

## 1.8.75

### Breaking

**`Values.tiers.{common,tenant,admin}` and the `portal.tierNamespace` helper are removed** from both the `portal` and `portal-agents` charts. If your `values.yaml` sets any of these keys, remove them before upgrading — they are no longer read and will produce no effect (and no error, so silent misconfiguration is the risk). The sidebar no longer needs them; see below.

---

### Sidebar navigation discovers namespaces from RBAC (#261)

`restaction.sidebar-nav` no longer depends on deployer-supplied namespace lists. It now:

1. Uses snowplow's `userAccessFilter` under its own ServiceAccount to discover the namespaces where the caller may list Flexes.
2. Issues one namespaced LIST per discovered namespace dialled **as the caller**, so the API server remains the authority on which page roots the user may see.

A snowplow failure in the discovery step is treated as `continueOnError` and falls back to the release namespace, so a partial outage costs pages in other namespaces but never breaks the whole sidebar.

For a single-namespace install the output is byte-identical to the previous behaviour. The previous tier model conveyed no RBAC enforcement — no Role or RoleBinding ever referenced those namespace strings — so this is a correctness fix, not just a refactor.

**Note:** A page root addressed by the `page: <slug>` convention is still resolved in `config.params.FRONTEND_NAMESPACE`, not in the nav entry's namespace. Only a root addressed by `resourceRefId` can live in a different namespace.

### RBAC: signed-in users can now read the marketplace catalogue index (#307)

Seven RESTActions (`blueprints-catalog`, `marketplace-detail`, `blueprint-detail`, `blueprint-install-formdef`, `blueprint-install-origin`, `blueprint-builder-deliverables`, `global-search`) GET the `blueprints-catalog-index` ConfigMap as the signed-in user. No RBAC granted this; the result was an empty Marketplace, Blueprints list, and global search for every user including admins.

A new `rbac.catalog-index-read.yaml` ClusterRole/binding adds a narrow `get`-only grant on that single ConfigMap (`resourceNames` pinned) bound to `system:authenticated`. The grant is omitted when `marketplace.source=external` (the catalog step uses an `endpointRef` in that mode and reads no ConfigMap).


## 1.8.74 — 2026-10-19

## 1.8.74

### Topology: full node names and apiVersion now exposed (#311)

The topology FlowChart template was applying a display-only name truncation (eliding a composition's own prefix, rendering forEach ranges as `first … last`) to the **data** passed to the browser, not just to the visible card label. This meant the real Kubernetes object names behind nodes like `-000 … 008` were completely unreachable — no hover, no keyboard path, no way to look them up.

Two new fields are now populated on each FlowChart node:

- **`names`** — the full name of every instance, taken from `.instances[].name`.
- **`version`** — the `apiVersion` that the node data already carried but the template was discarding; the card eyebrow can now show `kind · apiVersion` alongside the composer card.

The short `name` field is unchanged, so cards render exactly as before.

### Upgrade note

`names` requires **frontend-crds ≥ 1.6.x** (krateo-platformops/frontend#490). Until that CRD version is served, the apiserver silently prunes `names` from FlowChart CRs — no error, no event — and tooltips continue to show the short form.

**Pin frontend-crds before upgrading portal.**

Both new keys are optional in the FlowChart widget schema; an older frontend that does not know them will prune them harmlessly.


## 1.8.72 — 2026-10-14

## 1.8.72

### Bug Fixes

**Catalog returned zero rows in ConfigMap mode** (`portal#302`). `portal.catalogStep` emits a `filter:` key per step. Two callers — `restaction.global-search` and `restaction.blueprint-builder-deliverables` — appended a second `filter:` key to the same YAML map; YAML last-wins semantics silently dropped the `fromjson` projection, so those steps read `.entries` on the raw ConfigMap (which has no such field) and `// {}` coerced the result to an empty catalog. No error was surfaced. On `krateo-057` this meant global search found 0 of 293 blueprints and blueprint-builder deliverables lost every `$inCatalog` match. The `catalogStep` helper now accepts an optional `postFilter` and composes it inside the existing filter expression rather than emitting a separate key. The five callers that pass no `postFilter` are byte-identical to the previous output.

**`sp-pod-uptime` widget failed validation on every boot** (`portal#305`). The RESTAction SQL returns `uptime_min` with one decimal place (`round(..., 1)`), and `tonumber` produced a JSON float. The `Statistic` CRD's `widgetData.value` field is `x-kubernetes-int-or-string`, which rejects floats. This caused repeated `child_resolve_failed` validation errors on every snowplow pod start, resulting in ~8 minutes of re-walks and excess ClickHouse queries per boot before the no-progress bound gave up on the widget. Fixed by applying `floor` to `uptime_min`, matching the pattern already used by the `statistic.composition-reconcile-p95` sibling widget.


## 1.8.71 — 2026-10-13

## 1.8.71

### Design system: frontend 1.7.0 (A4, C26)

**Ask Autopilot buttons** — all Autopilot entry points are now filled primary buttons labelled "Ask Autopilot →" with the magic-wand icon. Previously some were styled as links. Affected buttons: `controller-builder-ask`, `blueprint-builder-ask`, `portal-builder-ask`, `review-proposal-ask`, `alerts-author-autopilot` (was `fa-robot` icon), `alert-detail-investigate`, `obs-errors-diagnose`.

**Intent colours** — `incident-detail-close` now carries `intent: dismiss` (amber). This field requires the Button CRD from frontend-crds 1.7.0; on an older CRD the field is pruned and the button remains neutral.

**`PageHeader` layout** — no chart change required; frontend 1.7.0's `PageHeader` renders header items on one row centred on title and subtitle.

The `hack/design-lint` tooling is re-vendored from frontend 1.7.0, adding fixture files and expanded rule coverage for the checks above.


## 1.8.70 — 2026-10-12

## 1.8.70

### Performance

**composition-events: stop fetching the entire CRD list on every call**

The `composition-events` RESTAction previously fetched the cluster-wide CRD list on every invocation to build a group/kind → plural map for event deep-links. On a measured cluster this was 15.3 MB fetched per call to keep 49 KB — 99.69% discarded.

Because this RESTAction declares a `userAccessFilter`, snowplow does not cache it before deriving a cache key, so every revisit of a composition page paid the full cost (~1.2 s vs ~71 ms for other widgets).

The fix replaces the single `allcrds` call with targeted discovery: one `/apis/<group>/<version>` call per API group actually referenced by the returned events (1–3 in practice, ~1–2 KB each), gated on `getEvents` so no events means no resolution work. Core kinds (no `/` in `apiVersion`) continue to be handled by `$builtin` as before.

Equivalence was verified against a live cluster: across 216 groupVersions backing 526 CRD kinds, the new discovery map had 0 missing keys and 0 plural disagreements.

### Tests

Added `scripts/test-composition-events-routes.py`: covers the jq route-building filter across flat, nested, deep-nested, empty, null, and garbage event shapes. Errors in this filter are swallowed by `continueOnError` and silently empty the feed; the test surfaces them. Three of six cases failed on main before this fix.


## 1.8.68 — 2026-10-10

<!-- krateo-release-notes -->

## 1.8.68

### Bug fixes

**Platform Review drawer hung indefinitely with no error** (`fix(review): the change-request claim ref carries its own name`)

`builder: review` had never successfully produced a `BuilderPublish` on any cluster. The claim's `resourcesRefsTemplate` omitted `name`, which broke the flow in two places: the missing name caused an empty string to overwrite the correct `metadata.name` in the frontend's `buildPayload` merge (lodash merge does not skip `""` the way it skips `undefined`), and the `/call` path then sent a request with `name=` empty, causing snowplow to return `400 missing 'name' query parameter`. The drawer remained open with a spinner and no visible error. The fix adds `name` to the claim ref template. The test suite now also asserts the claim's own name, not only `decide-pr-open`'s.

**Incidents: switched to `lastChecks`, removed `firings` and `lastSyncedAt`, times now shown as absolute** (`fix(incidents): read lastChecks, drop firings and lastSyncedAt, show absolute times`)

The incidents templates now read `lastChecks` instead of the former `firings`/`lastSyncedAt` fields, and alert/incident timestamps are displayed as absolute times rather than relative ones. `table.incident-checks.yaml` was removed entirely (37 lines dropped) and several RestAction manifests were simplified.



## 1.8.62 — 2026-10-01

## 1.8.62

### Fixes

- **controller-builder fixture**: Updated `controller-builder.builder.yaml` to match the version shipped in `krateo-platformops/frontend` at commit `a02fe28`. The fixture now includes the `controller-model` summarizer and the controller authoring verbs (`controllerStart` through `controllerRemoveKind`), aligning the test fixture with what the frontend actually delivers.


## 1.8.61 — 2026-10-01

## 1.8.61

### Builder CRs now ship with the chart

The three builder definitions (`portal-builder`, `blueprint-builder`, `controller-builder`) are now deployed as `builders.templates.krateo.io/v1alpha1` Builder CRs in the release namespace. Their specs are carried verbatim as Helm files under `helm/portal/files/builders/` and rendered by `templates/builders.yaml`.

**Required:** the `builders.templates.krateo.io` CRD must be present on the cluster before upgrading. It ships with `frontend-crds >= 1.6.82`; this chart does not install the CRD itself.

### Every authenticated user can read Builders

Previously, Builder read access rode on the `devs` Role, which is only rendered when `enableCyberjokerUser: true`. Installs using OIDC/LDAP groups or with the demo user disabled left all non-admin users unable to read Builders, causing every builder page to report an access error.

A new unconditional `rbac.builders-read.yaml` Role and binding grants `get`/`list` on Builders to `system:authenticated`. The redundant rule in the `devs` Role has been removed.

### Builder UI fixes

- A published draft's status tag now reads "Published" instead of "Published · awaiting merge" (the portal has no way to detect whether the downstream change request merged).
- The open-drafts list hides itself when empty and the published-drafts list has rows, removing a spurious "No data" placeholder above the published list.
- Installing a chart that was published by the Controller Builder (`krateo.io/builder: controller` on its registration file) now shows controller-specific copy: header "Register \<name\>", button "Register controller", confirmation "Controller registered", and appropriate field help. Previously it showed the generic blueprint install copy.


## 1.8.60 — 2026-09-30

## 1.8.60

### Breaking

**`secret.oasgen-render-endpoint.yaml` removed.** Portal no longer ships this Secret. Each renderer now owns its endpoint Secret: `blueprint-render-endpoint` is shipped by the blueprint renderer, `controller-render-endpoint` by oasgen-provider's render. If you reference `oasgen-render-endpoint` anywhere outside Portal, update those references.

### What's new

#### Configure credentials for controller-builder deliverables

`/controller-builder/configure/{namespace}/{name}` is a new endpoint that handles the "Configure credentials" step for a `RestDefinition` whose API declares security schemes. On submit it performs two writes into the install namespace:

1. An Opaque `Secret` with the credential in `stringData`.
2. A `<Kind>Configuration` resource (from the RestDefinition's generated CRD) with every Secret reference pointed at that Secret.

The credential field is declared `format: password` / `writeOnly: true`, never appears in review, and is written only into the Secret's `stringData`. The Configuration's spec override names each CRD spec field explicitly — no bare `.` expressions are sent to `/jq`, satisfying the frontend's secret-field rules.

If a submit fails partway through, a note under the form names the partially-written Secret (`<ns>/<rd>-credentials` unless renamed) and instructs users to delete it before retrying.

The deliverables row now links its Configure step to this endpoint.

#### Renderer endpoints owned by each renderer

`blueprint-render`, `blueprint-render-draft`, and `upgrade-impact` now reference `blueprint-render-endpoint`; `controller-render-draft` references `controller-render-endpoint`. This aligns with the pattern the helm renderer already used.

### Tests

`test-controller-builder` covers the new formdef (request order, required fields, pre-fill, not-ready cases), the Form contract, and both write bodies as the frontend builds them. A vendored copy of the frontend's `secretJq.ts` / `secretFields.ts` (from frontend 1.6.83) asserts that no overrides are refused and the credential appears only in the Secret's `stringData`.


## 1.8.59 — 2026-09-30

## 1.8.59

### Controller Builder: redesigned landing page and deliverables tracking

The `/controller-builder` landing page is now structured identically to `/blueprint-builder`, replacing the previous two-form flow (paste OpenAPI document, define RestDefinition) with the same widget layout:

- **controller-builder-page-header** — "Build a controller" primary action into `/controller-builder/compose` and "Ask Autopilot" link. Replaces `kog-builder-page-header` and the `kog-builder-ask-cta` wrapper.
- **controller-builder-drafts-card** — Your drafts, fed from the same `portal.draftBuilders` declaration that drives the blueprint card.
- **controller-builder-deliverables-card** — A deliverables table that walks every rung: Publishing → Publish failed → Pushed → Change request open → Merged → Closed → Reconciling → Registered → Installed → Ready / Failed.
- **controller-builder-registry-card** — The existing RestDefinitions table, now under a heading and ordered by API group.

The old `restaction.kog-deliverables`, `table.kog-deliverables`, `form.kog-oas-paste`, `form.kog-restdef`, `card.kog-author`, and related templates are removed.

### Controller Builder: draft CRD preview via oasgen-render

A new `restaction.controller-render-draft` reads the draft written into the preview sandbox (RestDefinitions + OAS documents as a ConfigMap) and POSTs it to `oasgen-render` (requires oasgen-provider ≥ 0.25.0 with `render.enabled`). The response mirrors `blueprint-render-draft`'s contract and adds `problems`, `warnings`, `crds`, `configurationCrds`, `errors`, and `skipped`. A missing or disabled render service returns a message rather than crashing. Requires a new `secret.oasgen-render-endpoint` to be configured.

### Bug fixes

- **Progress no longer shows as failure.** core-provider and oasgen write `Ready=False reason=Creating` while reconciling; this previously rendered as a red "Failed". The CDS, installs, and RestDef steps now carry `Synced` status — only `Synced=False ReconcileError` is a failure. Other non-Ready definitions show as orange "Registering"; an install with kinds still coming up shows as orange "Installed".
- **Install step is gated on readable claim list.** The Install next-step is shown only when the install claims could be read (`installsError` absent), consistent with how `$cdsRead` gates Register.
- **A definition not yet Ready says "Registering"**, not nothing.
- **Configuration list attribution** uses the LIST envelope (`apiVersion` + `<Kind>List`) rather than item kind, which informer-served objects may omit.

### Your Drafts

Draft builders are now declared once in `portal.draftBuilders` (`_builder.tpl`), mapping kind to composer route. `restaction.my-drafts` and `list.my-drafts` read from that single declaration instead of repeating the kind list three times. Controller draft records (`draft-controller-<owner>-<slug>`) now appear in My Drafts under the controller builder card.


## 1.8.58 — 2026-09-30

## 1.8.58

### Fix: new-user password no longer exposed in plain text

`form.settings-user-create` was writing the password secret from a plain-text input and displaying it in clear on the review page. The field is now `format: password` + `writeOnly: true`, and `reviewBeforeSubmit` is disabled for the password step. The group being granted is still confirmed before any write. The masking takes effect once the frontend honours those schema keys (krateo-platformops/frontend#424).

### Feat: draft builders declared once; controller builder gains its card

`restaction.my-drafts` and `list.my-drafts` previously named the supported draft kinds (page, blueprint) in three separate places: a filter, a resume-path branch, and the card range. The set of builders is now declared once in `_builder.tpl` (`portal.draftBuilders`), and all three read from it.

The controller builder is the first new kind to arrive via this path: its draft records (`draft-controller-<owner>-<slug>`) now appear in the My Drafts lists under `card.controller-builder-drafts`. Page and blueprint behaviour is unchanged.


## 1.8.57 — 2026-09-30

## 1.8.57

### Bug fixes

**Composition detail page resolved nothing on clusters with multiple composition kinds** (`restaction.composition-detail.yaml`, `restaction.composition-editdef.yaml`, `restaction.composition-events.yaml`, `restaction.composition-resources.yaml`)

1.8.56 changed these four REST-action templates to list each composition kind scoped to a namespace. snowplow's cluster-list collapse logic then replaced the per-kind iterator with a single cluster-wide list derived from the first kind only — every other kind went unread. On a real cluster with 44 compositions across many kinds, only one (whichever kind appeared first in snowplow's CRD order) resolved; all others showed header "composition", tag Unknown, empty rail, and an empty edit form.

The templates now request each kind cluster-scope (matching the approach used by the compositions-list page). snowplow's collapse path is not triggered for cluster-scope requests, so all kinds are read. A `userAccessFilter` on each step means snowplow lists as its service account and retains only items in namespaces where the calling user may list that kind, preserving namespace-scoped tenant isolation. The step's input gate (namespace + name required) is unchanged.

The `test-ra-input-gates.py` test that passed while the page was broken has been extended: it now models the cluster-list collapse and the `userAccessFilter`, serves two composition kinds with the target composition in the second kind, and asserts that the detail page resolves the correct composition for both an admin and a tenant, and that a tenant cannot read a same-named composition in another namespace. The updated test fails against 1.8.56 templates.


## 1.8.56 — 2026-09-30

## 1.8.56

### Fix: RESTAction steps no longer fire without their required route inputs

A step whose path depends on a page input (route param, name, namespace, etc.) was previously executing during snowplow's Phase-1 walk, when those inputs are not yet available. Missing params collapsed to `//` in the path, producing a flood of malformed requests that `continueOnError` silently swallowed. In one 20-minute window on 1.8.55, this generated 601 GETs to `.../builderpublishes/review-`, 358 to `/apis/none.krateo.io/v1/none`, and 67 to `/api/v1/namespaces//configmaps/-architecture`, all 404s.

Each affected step is now gated on its input via a `dependsOn.iterator` that yields nothing when the input is absent; snowplow skips the request entirely for an empty iterator.

Pages and steps corrected:

- **review-proposal** — proposal and claim steps gated on route params
- **review-run** — run step gated on run name
- **blueprint-detail** — compdef gated; comps now runs after compdef (it previously raced it) and only for a reconciled CD
- **blueprint-formdef, fleet-rollout-formdef, upgrade-impact** — compdef gated; formdef's jsonschema/crd and upgrade-impact's `/diff` POST gated on the CD they need
- **blueprint-render-draft** — draft gated; `/render` POST only fires for a chart
- **alert-detail, alert-editdef, component-detail, kog-oas-operations, composition-reconcile-perf, agent-detail** — by-name reads gated on name
- **composition-architecture** — arch gated on name
- **resource-detail** — disco and object gated; object now runs after disco (it raced disco and read cluster-scoped kinds under `/namespaces/<ns>/` when it won)
- **composition-detail / -editdef / -events / -resources** — `found` carries the route's namespace into its elements (previously read `/namespaces//<plural>` for every namespace); gated on namespace; `getEvents` gated on the composition

### Fix: alert-editdef degrades gracefully when the Alert CRD is unreadable

When the CRD read failed or returned no `v1alpha1` version, a filter over an empty value failed the entire resolve, leaving the edit form in an error state. The step now falls back to a fieldless schema whose title and description indicate the schema could not be read (matching the `blueprint-formdef` pattern).

### CI

Two new scripts run in CI under `lint.yaml` (`ra-paths` job):

- `scripts/lint-ra-paths.py` — fails on any `//` in a path expression and on any malformed path a step would dial with no extras
- `scripts/test-ra-input-gates.py` — resolves the 19 gated RESTActions with and without their input and validates the widgets they feed against the frontend CRDs


## 1.8.55 — 2026-09-29

## 1.8.55

### Reviews: align decision writes with nightly-review 0.1.23

The proposal action buttons and reject form have been updated to match the decision schema introduced in `nightly-review` 0.1.23.

**What changed:**

- **Effective phase** is now derived from `spec.decision.phase` first; `status.phase` is used only when the status is `Merged`. This corrects which actions are offered when a decision has already been recorded.
- **Actions by phase:**
  - `Proposed` — shows both "Open change request" and "Reject".
  - `PrOpen` — shows "Reject" only (0.1.23 permits only `PrOpen → Rejected`).
  - `Rejected`, `Merged`, `Superseded` — no actions offered.
- **New "Record as change request open" button** (`button.review-proposal-record.yaml`): handles proposals opened before 0.1.23, or those whose `PrOpen` write previously failed. Fires a merge-PATCH of `{"spec":{"decision":{"phase":"PrOpen","claim":"<claim>"}}}`. Resending is a no-op.
- **Reject reason is now optional.** An empty reason field is omitted from the PATCH body rather than sent as `""`, keeping the payload within the CRD's 1 000-character bound.

**Test coverage:** `test-platform-review.py` is substantially expanded to cover effective-phase logic for pre-0.1.23 proposals, `PrOpen`, `Rejected`, `Merged-over-PrOpen`, `Superseded`, and claim-without-decision; reject bodies (with and without reason), `PrOpen-after-claim`, and the record body are all validated against the 0.1.23 `spec.decision` schema and its `PrOpen`-needs-claim CEL rule (vendored in `scripts/fixtures/`).


## 1.8.54 — 2026-09-29

## 1.8.54

### Platform Review — full proposal workflow

The `/reviews` section is now the complete Platform Review UI: **Proposals** (default) and **Runs** tabs, individual proposal and run detail pages, and two decision actions.

**Proposals list**
- Proposals are grouped by `spec.subject`, newest first. A superseded proposal is counted against the one that replaced it, following the chain to its end; legacy proposals without a subject stand alone.
- Open and Decided sub-tabs. The Decided tab has an explicit empty state explaining how a decision is reached. The two historical Refused records are excluded, and the caption notes this.

**Proposal detail page**
- Kind checks run only for YAML changes; `apiVersion`/`kind` are parsed and checked against discovery (`/apis`, then the group-version). `TargetResolved False/NotFoundOrPrivate` renders as "Target unverified"; an unanswered discovery read renders nothing.
- A Decision row shows who decided and when once those fields are stamped by the admission policy.

**Run detail page**
- Shows steps, the model's summary, evidence per source, SQL issued (`evidence.*.queries`), validation notes, and token counts.
- A failed run's Result is taken from `status.error`.

**Open change request**
- Submits a `BuilderPublish` claim (builder: review) via a drawer. A successful write closes the drawer and then patches the proposal with `spec.decision.phase = PrOpen` and the claim name. The proposal page reads the claim and its PullRequest back by name and retires the action once the claim exists.

**Reject**
- A drawer with a required reason field. On confirm, PATCHes the proposal with `spec.decision.phase = Rejected` and the supplied reason.
- Offered while a proposal is in Proposed or PrOpen state.

**Decision precedence**
- Pages read `spec.decision` first, then `status` (`rv_phase` / `rv_decision`), so the UI updates immediately on the writer's side. Phases written only by the service (Merged, Failed, Superseded) still win.
- `decidedBy` and `decidedAt` are never sent by the portal; the admission policy stamps them from request identity. A 403 or a CRD that does not yet serve `spec.decision` surfaces the apiserver's message directly.

**CI**
- `scripts/test-platform-review.py` resolves all three RESTActions and every widget over fixtures, validates against `frontend-crds 1.6.76`, and checks the exact PATCH bodies for both decision actions. Wired into `lint.yaml`.


## 1.8.53 — 2026-09-29

## 1.8.53

### Drafts management on builder pages

Both `/blueprint-builder` and `/portal-builder` now show a **Your drafts** card listing the current user's in-progress draft records. `/portal-builder` also shows an **Unowned drafts** card for preview roots that have no draft-owner label.

Each list is a Listy with per-row action buttons matching the approved mockup:

- **Your drafts**: Resume (primary) navigates to the composer with `?resume=<record>`; Remove from list deletes the record after a standard confirm.
- **Unowned drafts**: Adopt (primary) navigates to `/portal-builder/compose?adopt=<root>`; Discard navigates to `/portal-builder/compose?discard-legacy=<root>`, where the frontend reads and deletes the root and all named children behind a confirm.

Draft ownership is resolved server-side from the injected username (sanitized with the same `jq` logic the frontend kernel uses). Records owned by `"unknown"` are excluded from Your drafts. The prewarm path (no username) returns no rows.

### Removed

The following resources are retired and replaced by the new lists:

- `table.preview-drafts`
- `card.your-drafts`
- `paragraph.your-drafts`
- `restaction.preview-drafts`
- The draft counter in the portal-builder page header

### New resources

- `restaction.my-drafts` — caller-scoped draft lookup
- `restaction.unowned-drafts` — page-`*` preview roots with no draft-owner label (children excluded)
- `list.my-drafts`, `list.unowned-drafts`
- `card.blueprint-builder-drafts`, `card.portal-builder-drafts`, `card.unowned-drafts`
- `paragraph.drafts-no-timer`

### Tests

`test-builder-install.py` covers both REST actions (named user, another user's records, prewarm, and the unowned-excludes-owned invariant) and every resolved widget, with CRD validation.


## 1.8.52 — 2026-09-29

## 1.8.52

### Changes

- **blueprint-render-draft**: Fixed previewing large draft charts that exceeded the gateway's 16 KB header limit (HTTP 431). Previously, the chart JSON was passed in the GET URL via `?extras`, which inflated a 12 KB chart to 16–20 KB and caused the snowplow gateway to reject the request. The composer now POSTs the draft into the preview sandbox as a ConfigMap (under the user's identity, through the audited write path); this RESTAction reads it back and forwards the chart to the render service. Only the ConfigMap namespace and name travel in `?extras`. The output contract with blueprint-render is unchanged.


## 1.8.51 — 2026-09-29

## 1.8.51

### Bug Fixes

- **marketplace-detail**: Fixed a crash where the background prewarm resolved marketplace-detail without a `?extras.name` query parameter. This caused `.entries[null]` and `$instVer[null]` to raise `"expected a string for object key but got: null"`, failing all six widgets on the detail page — roughly 670 errors per hour in production (background requests only). An absent name is now treated as `found: false`, and any compdef entry without a name is dropped rather than keyed as `null`. Named resolves are unchanged.

### Tests

- `test-builder-install.py` now covers marketplace-detail resolution both with and without a name, running under both `jq` and `gojq`, and CRD-validates all six widgets in each case.


## 1.8.50 — 2026-09-28

## 1.8.50

### Bug fixes

**Blueprint Builder: open-gate node showed wrong status**
A node whose apply had failed, but whose every parent was already done (gate open), was displayed as "waits for ConfigMap" on the composition detail page. It now reads "not created yet" during resync, or "not created — the composition is not synced" when `Synced=False`, with the composition's `NotSynced` exception surfaced on the node. `Ready=False` alone is treated as the composition still converging, not a failure.

**Blueprint Builder: create form crashed during post-Install registration**
In the seconds after an Install, before core-provider had generated the kind, the create form failed to resolve with `split cannot be applied to: null`. The background prewarm was logging roughly 1,500 of these errors per hour. All code paths are now null-safe, the CRD step continues on error, and the form shows "This blueprint is still being registered" (with core-provider's own `Ready=False` message when present). `stringSchema` is typed as a string in the Form CRD and is now always `""` rather than `null`.

### Testing

`test-builder-install.py --crds` now validates every resolved Form against the released Form CRD, mirroring what snowplow does. CI runs in this mode. The first run caught the null `stringSchema` regression described above. Two new composition-architecture test cases (`v1b-gate-open`, `v1b-create-failed`) cover the status-label fixes.


## 1.8.49 — 2026-09-28

## 1.8.49

### Blueprint Render

The Blueprint Composer's Preview now accepts `lookupStubs` — objects that helm-render-service's lookup gates inspect — so gated resources render correctly during preview instead of being skipped.

- `lookupStubs` are forwarded to helm-render-service only when the array is non-empty, so all existing request bodies remain byte-identical.
- The render filter now passes the service's `lookups` report back alongside the rendered objects on a successful render, giving callers visibility into which lookups were exercised.
- New fixtures cover both the payload and filter jq programs for the stubs and stubs-success cases.


## 1.8.43 — 2026-09-26

## 1.8.43

### Blueprint palette for the Blueprint Composer

The Blueprint Composer's left pane now has a palette of placeable kinds backed by the new `restaction.blueprint-palette` RESTAction. It supplies two of the three classes the composer shows:

- **Custom resource kinds** — reads `customresourcedefinitions`, projects each to a small descriptor (group, kind, plural, version, scope, owner, status fields), and drops internal Krateo composition/widget/template/core kinds.
- **Installed blueprints** — reads `compositiondefinitions`, keeping only those whose CRD core-provider has already generated, and annotates each with the API version it currently serves.
- **Running counts** — lists instances of each installed kind by label, not by `.kind`; a kind whose count could not be fetched shows no count rather than a false zero.

Every step runs under the caller's Bearer token (no service-account substitution, no `userAccessFilter`). If the caller cannot list CRDs or CompositionDefinitions, the palette class shows a 403 rather than an empty list, so a permission gap is visible instead of hidden. Permission probing uses `SelfSubjectAccessReview`, which any authenticated user may create; no new RBAC is required.

A portal without this RESTAction answers 404; the composer shows that as a sentence, so either side can ship first.

### Bug fixes

**Empty list from a failed permission probe is now an error.** On snowplow ≤ 1.12.13, `SelfSubjectAccessReview` POSTs sent in-cluster resolve to the snowplow ServiceAccount's transport, and the apiserver returns 401. A failed probe followed by an empty kind list was previously surfaced as `{items: []}` — the hidden-denial shape the probes were added to prevent. Now a failed probe on an empty class surfaces the probe's own error code and reason instead.

**CRD shared by two CompositionDefinitions counted once.** When two composition definitions share one CRD at two served versions, the running-count iterator previously emitted one entry per definition, causing double-counting. The iterator now deduplicates by `[group, plural]`.

### Test fixtures

`helm/portal/tests/blueprint-palette` adds 50 files covering the full §3.1 output contract: admin, crds-403, compdefs-403, compdefs-refused (cache-on cyberjoker shape), running-partial, empty, probe-failed, probe-unauthorized, probe-unauthorized-empty, crds-string-error, and shared-CRD iterator. Every jq program in the fixtures is verbatim from the rendered RESTAction.


## 1.8.42 — 2026-09-25

## 1.8.42

### Builders: install step for published charts

The builder lists (`/blueprint-builder`, `/portal-builder`) can now guide a user from a merged publish through creating its `CompositionDefinition`. A new **Next step** column on each list shows what to do with an ended change request:

- **Install** — the change request closed and its chart's registration file is present; the row links directly to `/marketplace/<chart>/install`.
- **Tag a release, then install** — page-set publishes, whose chart is released only on a pushed semver tag.
- **Closed** — the PR closed without merging (or without the provider reporting a merge); no install step is offered.

The install form for builder charts is pre-filled with the chart URL and version read from the publish's own `compositiondefinition.yaml`, rather than falling back to the helm index. A builder chart whose name collides with an index entry leaves the marketplace card's install form unchanged; the pre-fill applies only to names the index does not carry.

A new **Published by** note appears between the install page header and the form, linking the originating pull request and stating what the provider knows about its merge status. The note is absent for ordinary marketplace installs.

The install step is gated on the registration file being present in the publish. Legacy PR rows and publishes without that file link back to their PR instead.

### Fixes included

- The subtitle on the install page no longer renders a bare `v` when the chart has no version (builder charts before a tag is pushed).
- "Merged" status on deliverables rows is now green on both builder lists, consistent with `/portal-builder`'s colour for the same state.
- A `LocalResource` failure reported after a PR closes no longer outranks the PR's ended status; the failure still appears in the Reason column.
- An install step was previously offered to every ended blueprint or page claim regardless of whether the registration file existed, which could open the wrong marketplace card.

### Test coverage

`scripts/test-builder-install.py` is a new regression suite for the builder install pre-fill logic, run as the `builder-install` job in `lint.yaml`. It covers all fixes in this release; reverting any single fix fails its corresponding check.

### Notes on `merged` field

`github-provider-kog` 0.3.1 does not yet report a `merged` field on `PullRequest` status. Rows whose PR closed without that field say "Closed?" and offer "Install if merged" rather than a definitive "Install". Once the provider reports the field, the same rows will show "Merged" / "Install" or a plain "Closed" with no change to this chart required.


## 1.8.41 — 2026-09-25

## 1.8.41

### Blueprint Builder — composer replaces the JSON author form

The `/blueprint-builder` page now has a single primary action: **Compose a blueprint**, which navigates to the Blueprint Composer at `/blueprint-builder/compose` (shipped in frontend 1.6.59). The old `card.author-blueprint` / `form.author-blueprint` — a JSON textarea for path → file contents — is removed. The composer edits files as files, draws resource dependencies, previews a live render, and publishes through the same `BuilderPublish` claim.

**Required deployment order:** ship this chart only after frontend >= 1.6.59 is deployed. Before that, the "Compose a blueprint" button navigates to a route that does not exist.

"Ask Autopilot" is retained as a secondary link beside the primary button and now deep-links to `/blueprint-builder/compose?ask=…`, so the chart Autopilot drafts is previewed directly on the composer canvas — one door, not two. Both actions sit in the `PageHeader` action row (Autopilot first, primary last), matching the Portal Builder layout. The `flex.blueprint-builder-ask-cta` wrapper is retired.

`restaction.page-composable` is deleted. Its last consumer was `form.author-blueprint`; no other template referenced it, and the frontend has had no code path fetching it since 1.6.35.

The page's `allowedResources` drops `flexes` and `cards` (both left with their last children) and becomes `pageheaders + cards`.

### Blueprint Builder — deliverables table now explained

The deliverables table was left with no prose context after the subtitle was rewritten. A new `card.blueprint-builder-deliverables` wraps the table with the heading "Blueprints from this builder" and a paragraph that describes what rows represent: blueprints published from this builder, newest first, linking to the change request while in review and to the blueprint once its `CompositionDefinition` exists.

The `?ask=` deep-link prompt no longer names an internal agent verb (`previewBlueprint`), which would have appeared verbatim as the user's first message in the Autopilot rail. It now says "preview it live in the composer".

Stale comments in `restaction.blueprint-builder-deliverables` and `flex.page-portal-builder` that described the old single-CTA entry shape are corrected to match the current state.


## 1.8.40 — 2026-09-23

## 1.8.40

### Portal Builder landing page fixes

Three cosmetic defects on the Portal Builder landing page, introduced in 1.8.39:

- **Inconsistent naming for drafts.** The page header counted "drafts in progress" while the section listing them was titled "Your unfinished drafts". Both now say "drafts in progress".
- **User-facing copy leaked implementation vocabulary.** The drafts note referred to "the preview sandbox", "swept on a timer", and "not wired yet". Replaced with what the reader actually needs: closing the tab is safe, and reopening a closed draft is not yet possible.
- The Steps orientation was briefly changed to vertical on a mistaken theory about an overlap with the Ask Autopilot button; that change is reverted. The actual cause is a CSS positioning issue in the Card widget (`krateo-platformops/frontend#358`) where the `extraRefId` action is pinned against the panel and centred on the card's full height — a taller card body pushes it further down. No fix here; tracked upstream.

Files changed: `helm/portal/templates/card.your-drafts.yaml`, `helm/portal/templates/paragraph.your-drafts.yaml`.


## 1.8.39 — 2026-09-22

## 1.8.39

### Portal builder landing page overhaul

The `/portal-builder` landing page has been restructured to fix several broken or misleading elements.

**What was broken:**

- The drafts table rendered as an unlabelled, unheaded grid because the `title` and `description` fields on the Table CR were pruned by the apiserver (Table's CRD has no `preserve-unknown`). The table now lives inside a Card, which is the only widget that can render a section heading.
- The row-click on the drafts table navigated to `?resume={slug}`, but `resumePreviewDraft.ts` is imported by nothing. Clicking a row navigated the page to itself. The page now says plainly that reopening a draft is not wired yet, rather than implying it works.
- The primary action was "Ask Autopilot", which produces a warning and strips the param when Autopilot is not enabled. The page's headline, subtitle, and top-ranked button all described a capability that might not be present.
- The `flex.portal-builder-ask-cta` widget rebuilt, one level down, the affordance that `PageHeader` already provides. It has been retired.

**What changed:**

- The primary action in the `PageHeader` is now "Open the composer" — a static route behind no feature flag.
- "Ask Autopilot" remains as a `type: link` in a Card's extra slot, now pointing at `/portal-builder/compose?ask=` so the agent's output lands in a canvas the author is already viewing.
- A four-step "How a page gets built" section replaces the stale one-liner that described binding "without writing jq" — the opposite of what the shipped form does.
- Both tables now live inside Cards.
- `flex.portal-builder-ask-cta` and `paragraph.compose-in-ui` / `card.compose-in-ui` are removed; new Cards for drafts, change requests, and the how-it-works steps are added.

All 14 changed objects were validated with `--dry-run=server` against a real apiserver; no fields were pruned.


## 1.8.38 — 2026-09-22

## 1.8.38

### New features

**`/reviews` page under Observability** — adds a nightly platform review page that lists open pull requests produced by the nightly review service. The page surfaces four new Helm objects: a `RESTAction`, a `Table`, a `PageHeader`, and the page root (`flex.page-reviews`). No new widget kinds, no CRD changes.

Key design decisions documented in the commit:

- Rows are sorted undecided-first, then by observation count, not by recency, so well-grounded proposals are not buried by last night's noise.
- The observation count and confidence word appear side by side; rows with fewer than two observations are highlighted red, making the weakest evidence visible without reading individual rows.
- A subtitle explicitly states these are suggestions — nothing has been applied.
- There is no approve/merge button; merge authority was deliberately kept outside the portal.
- The page degrades gracefully on clusters without the `review.krateo.io` CRDs installed: both API calls return 404, `continueOnError` converts that to an empty table rather than a broken page.

The portal now renders 473 objects (up from 469).


## 1.8.37 — 2026-09-21

## 1.8.37

### Portal builder: two Forms removed

`card.author-widget`, `card.compose-page`, `form.author-widget`, and `form.compose-page` are gone. The page builder now exposes a single path: the drag-and-drop composer.

The Forms were removed because they could only produce flat pages with static `widgetData` — no Rows, Cols, or Tabs, no `apiRef`, no `widgetDataTemplate`. That rules out 212 of 425 shipped widget templates, which compute their data server-side. The Forms looked like peer alternatives to the composer but could not reach the same results.

**Gap introduced:** the composer places and arranges widgets that already exist; it cannot author a brand-new Paragraph, Card, or Statistic from scratch. That use case is now only reachable through Autopilot until the palette gains a "new widget" pick.

`restaction.page-composable` is kept — it is still used by `form.author-blueprint` to resolve the BuilderPublish GVR at serve time.

### Fix: page composer palette now discovers all widget kinds

The palette used to issue seven hardcoded collection GETs — covering seven of the forty-four widget kinds — so any widget kind not in that list simply did not appear in the palette, with no error shown anywhere. The fix switches to snowplow's `/list?category=widgets&ns=` endpoint (available from frontend 1.6.35), which discovers GVRs server-side. Every widget CRD already declares `categories: [widgets, krateo]`, so one request returns the full set with no hand-maintained list on either side.

### CI

Added `.github/workflows/release-notes.yaml` — a trigger shim for the org-wide reusable workflow. No user-facing effect.


