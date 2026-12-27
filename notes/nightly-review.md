## 0.2.16 — 2026-12-27

### Breaking

*   Rendering now fails if a Certificate Authority is specified while database TLS is disabled.

### Changes

*   Assistants can be configured to run in a dedicated namespace.
*   Database TLS is now an explicit setting.
*   Database login credentials can be provided later.


## 0.2.15 — 2026-12-27

## 0.2.15
- The installer's component pins now include `github-property-definitions`, adding one new entry in `config.destinations.components`.


## 0.2.14 — 2026-12-27

## Breaking

- Uninstalling the release no longer removes the `Proposal` and `ReviewRun` CRDs or their instances. They persist in the cluster and must be removed manually if desired.

## Changes

- Cluster-wide resources (ClusterRoles, ClusterRoleBindings, Admission Policies) now include the release namespace in their names (e.g., `nightly-review-<namespace>-...`). Each installation has cluster-wide objects of its own.
- On upgrade, cluster-wide objects are replaced to match the new naming convention.
- Admission policies now scope proposals to the release's own namespace.
- Review pods are labeled with `app.kubernetes.io/name: nightly-review` to support network policies.


## 0.2.13 — 2026-12-25

### Changes

- `values.yaml` now includes destinations for `groups-page` and `keycloak-upstream-realm`.
- Drift findings caused by installer updates are warnings on pull requests instead of failures. Checks still fail on pushes to main, daily runs, and manual runs.
- Updated Go toolchain to 1.26.12 and `golang.org/x/net` to 0.64.0.


## 0.2.12 — 2026-12-23

### Breaking

- `secrets.clickhouse.name` now defaults to `clickhouse-nightly-reader-credentials` instead of empty. The review job no longer relies on another chart's Secret by default. Missing Secrets cause graceful query failures rather than preventing job startup.

### Fixes

- The scheduled drift check passes again. Destinations were mapped for components pinned by the installer since mid-December, including `backup-copy`, `restore-check`, `break-glass`, `announcements`, `otel-collector-export`, `child-platform-profile`, `git-provider-token`, `blueprint-onboarding-page`, and `web-search-mcp-server`. `plugin-barman-cloud` and `demo-pricing` are recorded as deliberately unmapped. Destinations for `krateo-certificate-probe`, `krateo-store-backup`, and `krateo-page-monitor` were also added.

### CI

- Pushes to pull requests now cancel superseded workflow runs. Groups are defined per file to prevent unrelated workflows from cancelling each other.
- Release notes generation pipeline updated to use OVHcloud AI Endpoints.

### Documentation

- Production cluster references in comments and CRD descriptions are now generic.


## 0.2.11 — 2026-12-08

## 0.2.11

### Bug fixes

- **Drift check: `krateo-portal-rollup` now has a destination.** The installer pinned this new component but the drift check had no mapping for it, causing failures on every run. It is now mapped to `krateo-platformops/observability` (`charts/krateo-portal-rollup`).
- **Drift check: `access-requests-page` now has a destination.** Same issue — newly pinned component with no destination mapping. Mapped to `krateo-platformops/portal` with `pathPrefix docs`, matching other page charts.
- **Drift check: `agentiko-mcp-server` now has a destination.** The installer pins this component from `oci://ghcr.io/krateo-agentiko/charts`; it is now mapped to `krateo-agentiko/agentiko-mcp-server`.

### CI

- All four org reusable-workflow calls (`release-oci`, `release-notes`, `component-image-build`, `security`) pinned to `krateo-platformops/.github` tag 3.10.2 (commit `2be040f`).
- `CODEOWNERS` now names the maintainers team instead of individual logins.

### Dependency updates

- `actions/checkout` bumped from v4 to v7.
- `azure/setup-helm` bumped from v4 to v5.
- `krateo-platformops/.github` reusable workflows (`release-notes`, `component-image-build`, `security`) bumped from 2.2.0 to 2.3.2.


## 0.1.31 — 2026-10-07

## 0.1.31

### Bug fixes

**Blueprint component lookup never resolved a destination** (`targets.py`). When the model writes a finding, `failures._blueprint_text` formats the subject as `blueprint <name>` and `prompt.py` instructs the model to copy that spelling exactly. `normalise_subject` then folds the space to `blueprint-<name>`, but `register_blueprints` keyed the registry on the bare `<name>`. The lookup could therefore never match — every blueprint finding was silently dropped with `TargetResolved=False/NoDestination`. Both spellings (`blueprint-<name>` and `<name>`) are now registered. The bare-name entry is kept so existing callers are unaffected. Closes #44.

**`destinations-vs-installer-pins` check broken since 2026-10-05** (`drift/unmapped-components.yaml`). The installer pins `gcp-configconnector` and `gcp-configconnector-crd` (from `oci://ghcr.io/krateo-blueprints/charts`), but neither had an entry in `config.destinations.components` or `drift/unmapped-components.yaml`. No source repository exists for these components (four candidate repo names all 404 as of 2026-10-07), so they are recorded as deliberately unmapped upstreams wrapped as charts, following the same precedent as `gateway-api-crds`.

### Tests

- `tests/test_blueprint_destination.py` added (71 lines) covering both subject spellings for blueprint destination lookup.
- `tests/test_failures.py` extended to cover the `blueprint-<name>` subject spelling that the prompt and evidence actually produce.


## 0.1.29 — 2026-10-01

## 0.1.29

### Sync-stall detection

A new `sync_health.py` module detects Krateo resources that have been out of sync past a configurable threshold and writes **service-generated Proposals** for them — bypassing the model path so stalls are always reported even when the nightly LLM call fails.

The motivating incident: a GitHub token expiry left every `github.krateo.io` / `git.krateo.io` resource at `Synced=False` with HTTP 401 for hours with no notification.

**How it works:** for each group listed under `config.syncStall.groups`, the checker finds objects whose `Synced` (or `Ready`, for resources without a `Synced` condition) has been `False` longer than `thresholdMinutes` by `lastTransitionTime`. Objects are grouped by component and failure pattern, and one Documentation Proposal is written per group through the same validate/redact/aim boundary as model proposals.

**Configuration is in `values.yaml` only** — no schema defaults. The chart adds a read-only `ClusterRole` covering the configured groups (the core API group is always refused). `ReviewRun` and `Proposal` CRDs declare the new fields.

### Failure-pattern improvements (sync-stall)

Eight fixes shipped with the feature:

- GitHub 403 rate-limit responses (primary and secondary) are now classified as `rate-limited` before `permission-denied`.
- HTTP status codes are only matched in HTTP context; `secrets "x" not found` is its own `local-secret-missing` pattern with specific advice.
- The fallback classifier strips URLs before extracting the first clause (eliminates `get-https` artifacts).
- A `lastTransitionTime` without a timezone is treated as UTC instead of raising a `TypeError` that previously silently dropped all findings.
- A configured group the cluster does not serve (discovery 404) is logged as a note rather than marking the source degraded.
- A failed `Configuration` lookup leaves the secret unnamed rather than failing the entire source.
- If the service already proposed on a subject this run, a duplicate model proposal is dropped with a note.
- Service findings carry no placeholder repo; `aim()` notes only a missing destination.

### Destination mapping

The installer renamed `krateo-helm-render-service` to `blueprint-render-service` (same image, new chart name). The drift destination map now covers both names; old subjects and `ServiceName` references continue to resolve.

### CI: unpinned exceptions documented

`tk-swarm-ro`, `*-bench` workloads, and kog controllers cannot be pinned by component name. They are now recorded under `notPinned` in the reviewed drift file with explicit reasons. The drift CI job verifies each exception has a reason and that no glob overlaps a mapped key.


## 0.1.28 — 2026-09-30

## 0.1.28

### Proposal destinations now come from chart values only

Proposal destinations are no longer inferred by the model or hardcoded. Every component's target repository and path prefix must be declared in `config.destinations.components` in `values.yaml`. Prompt proposals land at the path declared under `prompt.path`; a component with no `prompt` block receives no prompt proposal.

When no destination is configured for a component:
- `target.repo` is cleared (not guessed)
- `TargetResolved` is set to `False/NoDestination`, naming the component
- The proposal is still written but no claim is created

`values.yaml` now seeds 52 components, each with repo, docs directory, and prompt file verified against the live GitHub API. No schema defaults are set at any depth (enforced by tests). The per-annotation destination retarget introduced in #34 is removed; annotations are recorded only.

### New CI drift check

A new `drift` workflow (`.github/workflows/drift.yaml`) runs on every PR, push to main, and daily. It reads `component-pins.yaml` from `krateo-platformops/installer` and fails when:

- a pinned component has no entry in the destination map and no allowlist reason in `drift/unmapped-components.yaml`
- an entry's org differs from the org the installer publishes the chart from
- the allowlist names a mapped or no-longer-pinned component, or gives no reason

This catches stale destination entries that previously resolved silently to the wrong repository. 11 previously unmapped pinned components (CRD charts, `otel-collector-*`, `agentgateway-controller`, `kagent-crds`) are now mapped; five upstream wrapper charts are allowlisted with documented reasons.


## 0.1.27 — 2026-09-30

### 0.1.27

#### Bug fixes

- **Redaction now covers any key named `token` or `secret_key`, regardless of value shape.**
  0.1.26 added `TARGET_CHECK_TOKEN` to the review pod's environment. A classic GitHub PAT (`ghp_…`) was already caught by its value pattern, but a token-scoped key whose value matched no known shape was left in the clear — only `access_token` was in the key allowlist, not the bare word `token`. Both `token` and `secret_key` are now treated as sensitive key names. Token-count strings (`max_tokens=4096`, `totalTokens: 221497`) and ordinary prose are unaffected.

Files changed: `proposals.py`, `tests/test_redact_key_names.py`.


## 0.1.26 — 2026-09-30

## 0.1.26

### Alert destination is now configurable

`config.targets` maps a resource kind to a `{repo, pathPrefix}` pair. `Alert` previously
landed in the wrong repository; it now defaults to
`krateo-platformops/observability` under
`charts/krateo-observability/templates`. When a retarget applies, the
proposal's fingerprint is recomputed and `ValidationNotes` records the move.
The fix also covers the `Prompt` retarget introduced in 0.1.24, which had been
leaving proposals named by a target they no longer carried.

No schema defaults are set for `config.targets` or `config.targetCheck`; their
values live in `values.yaml` only, so core-provider cannot silently override
them at install time.

### Coverage reporting

A new `status.coverage` field records how much of the available conversation
corpus was actually read: conversation count, total characters ingested, agents
skipped with reasons, and characters dropped by the assessment step. The
`status.summary` sentence is prefixed with this information whenever anything
was cut. Each per-agent result now reports `N of M chars` rather than "analysed
in full". A new `coverage.py` module owns the accounting; `tests/test_coverage.py`
covers it.

### Authenticated target-existence check

`config.targetCheck.tokenSecret` (default: `gh-token/token`, injected via
`secretKeyRef`, optional) lets the pre-flight repository check use a GitHub
token. Responses with a token: `200 RepoFound`, `404 RepoNotFound`,
`401 Unknown/CheckFailed`. Without a token the result remains
`NotFoundOrPrivate` as before. The ServiceAccount gains no Secret read
permission — the kubelet injects the value directly.


## 0.1.25 — 2026-09-29

## 0.1.25

### Fix: hung runs no longer block subsequent nightly slots

The analyse stage added in 0.1.24 extended run time by up to ~25 minutes, but the CronJob had no `activeDeadlineSeconds`. A call that stalled would hold the slot indefinitely; with `concurrencyPolicy: Forbid`, every later night would be silently skipped.

This release adds a deadline to the Job and graceful shutdown handling to the runner:

- **`jobDeadlineSeconds`** — new Helm value (default `3600`, minimum `600`) wired to the Job's `activeDeadlineSeconds`. Adjust it if your runs consistently need more than an hour.
- `terminationGracePeriodSeconds` is set to 60 seconds on the pod.
- `main.py` now handles `SIGTERM`: the in-progress step and the run record are both marked `Failed` with the reason before the process exits 143. A killed run is never left in `Running` state.

**No action required for existing installs** unless you want to tune `jobDeadlineSeconds` away from the 3600 s default.


## 0.1.24 — 2026-09-29

## 0.1.24

### Per-agent conversation analysis

A new `analyse` stage runs between gather and ask. For each kagent agent with sessions in the review window, the reviewer reads that agent's full conversation history — questions, replies, tool calls, tool results, and delegations — along with its current prompt (resolved from the ConfigMaps named in the `promptTemplate`). It returns an assessment covering failure patterns, prompt findings, recurring needs, what was served well, and a summary. Only the bounded assessment reaches the main review, never a raw transcript.

Results are recorded under `evidence["agent-analysis"]`, `status.agentAnalysis.assessments`, and `status.usage` (per-call and totals). An `analyse` step appears in the run record. All fields are declared; the declared-fields test now also enforces `maxLength`/`maxItems` limits.

Budgets for this stage (`config.agentAnalysis`) are declared separately from `evidenceMaxChars` in `values.schema.json` and `values.yaml`.

RBAC additions: `get` on Agents (`agents.kagent.dev`) in the release namespace, and `get` on ConfigMaps in the release namespace (narrowable by name). Secrets are never read.

**Fix:** kagent 0.10.1 ignores `params.metadata.systemPrompt`, so the main review was never seeing the system prompt. The instructions now travel as the first message part.

### Security: redaction improvements

**Fix:** The secret-key regex anchored on `\b`, which does not fire between `_` and a letter. As a result, `DB_PASSWORD=`, `PGPASSWORD=`, `MY_API_KEY=`, and `CLICKHOUSE_PASSWORD=` all passed through unredacted. The pattern now matches any identifier that *contains* a key word (prefix or suffix). Values are now consumed up to whitespace, a quote, a comma, or a semicolon, so punctuation in a password no longer causes a partial redact. Prose references to passwords are unaffected.

The per-agent call is a new egress point — whole conversations leave the process there. A dedicated test stands a fake reviewer at `ask()` and asserts no raw credential value reaches it while key names remain readable.

### Fix: bench agent questions excluded from review

The `*-bench` agents are excluded from the analyse stage, but the question-read in #32 excluded only the reviewer. A bench agent's questions were reaching the main review through the `kagent-sessions` block. Scripted bench traffic may not become product content; the question read now applies the same exclusion patterns. A test covers the filter and fails if it is disabled.


## 0.1.23 — 2026-09-29

## 0.1.23

### New features

**`spec.decision` — human decisions on Proposals** (#33)

A portal user can now record a decision on a Proposal without needing write access to `proposals/status`. The decision is written as `spec.decision` using the user's own token (matching the `spec.lifecycle` pattern), and the service mirrors it to `status` at the start of every run.

- New `spec.decision` fields: `phase` (`PrOpen` | `Rejected`), `reason`, `decidedBy`, `decidedAt`, `claim` (`PrOpen` requires a claim).
- A decided proposal is excluded from all open indexes and will not be superseded or deduplicated into. Re-submitting an identical decision is a no-op.
- **Admission control** (enabled by default via `decisionPolicy.enabled`): a ValidatingAdmissionPolicy enforces that only the authenticated requester can set `decidedBy`, prevents removing or rolling back a decision (only `PrOpen → Rejected` is permitted), and blocks the service's own ServiceAccount from writing `spec.decision`. A MutatingAdmissionPolicy stamps `decidedBy` and `decidedAt` from `request.userInfo` and `managedFields`.
- RBAC: `portal-admin` gains `get`/`patch` on `proposals`.
- Fixes a pre-existing YAML comma in `producedBy.runRef`'s CRD description that caused strict `kubectl apply` to reject the CRD.

**Richer reviewer evidence** (#32)

Three evidence sources added to the nightly reviewer:

1. **User-authored session messages.** The reviewer now reads the text of user-authored messages from kagent sessions within the review window, via the existing Postgres connection (not the kagent HTTP API). Agent replies and tool output are excluded. Bounded per-session and in total; tokens are redacted before truncation. An unreadable corpus fails the source with a visible note rather than silently reading as quiet.
2. **Default queries that can return rows.** The example query previously filtered on `SeverityText`, which is always empty in this environment. Three aggregating defaults replace it in `values.yaml` and as the schema default the installer applies.
3. **Portal page roots.** `kubernetes()` now lists Flex widgets named `page-*` (there is no `Page` kind), bounded, with each read failing independently. The `Role` was missing the `list` grant needed for this; it is now included.

The `event` table role requires `SELECT` on `event` (no new access to `task`). All new evidence keys are declared in `reviewrun.crd.yaml`.


## 0.1.22 — 2026-09-29

## 0.1.22

### Bug fixes

- **Private repos no longer reported as missing.** An anonymous GitHub check returns 404 for both private and non-existent repos. `TargetResolved=False` now carries reason `NotFoundOrPrivate` instead of `RepoNotFound`, so reviewers won't see "repo not found" for repos such as `krateo-agentiko/krateo-autopilot` and `incident-agent` that are intentionally private and are valid proposal targets.

- **Open PRs are no longer retired when a same-file replacement proposal arrives.** The target index now covers only `Proposed` proposals, matching the subject index. Previously a same-file replacement could retire a `PrOpen` proposal, orphaning the pull request that a person had opened from it.

- **Stale confidence-cap claim removed from PR bodies.** The PR body no longer references the confidence cap that was removed in a prior release.


## 0.1.21 — 2026-09-29

## 0.1.21

### Platform Review service: correctness fixes across proposals, alerts, and run records

This release is a single large commit that fixes several silent failures observed on a live cluster (057, 2026-09-29). No breaking changes; one new opt-in default.

### Proposal deduplication (subject field)

A single chart-inspector failure was producing multiple Alert proposals across several repositories with no supersession, because the only stable identity was the exact fingerprint and the model picks a different `target` each night. A new `spec.subject` field (`component/signal`, lowercase kebab, normalised in code) is added to the Proposal CRD. A new proposal whose kind and subject match an existing `Proposed` one supersedes it, with `supersededBy` now written for the first time (the field was declared since 0.1.1 but never set). Kind is part of the key so an Alert and its Documentation sibling do not retire each other. Proposals with a null subject never group, preserving existing legacy records. `PrOpen` proposals are excluded from supersession.

### Alert kind validation (closes #24)

All thirteen Alert proposals on the test cluster were invalid: eleven referenced `PrometheusRules`, two used an invented `monitoring.krateo.io` group — neither CRD exists on the cluster. The prompt now carries the live `observability.krateo.io/v1alpha1` Alert spec read from the cluster at runtime. Anything that does not conform is dropped with a logged note.

### Repository target resolution

Proposals can now record a `RepoNotFound` condition when the model-chosen repository does not exist (verified via anonymous GitHub API HEAD). Invalid URL shapes are rejected before the check. Private repositories are indistinguishable from missing ones under anonymous access; this limitation is stated in the condition.

### ReviewRun record fields

`evidence.*.queries` has been written since 0.1.14 but was never declared in the CRD, causing it to be silently pruned. It is now declared, along with `status.steps[]` (gather/ask/validate/publish/record) and `status.summary`. A new test drives `main.main()` against a fake API server and fails on any written field the CRDs would prune.

### Token usage

Token counts were always zero: the code read from `result.usage`, a key kagent never sends. kagent 0.10.1 puts usage in `metadata.kagent_usage_metadata`; counts are now real, and absent rather than zero when not reported. The model name is dropped from the record — the A2A response does not carry one.

### RBAC: portal admin access

A `<release>-portal-admin` ClusterRole (read both Proposal kinds; get/patch/update proposals/status) is added, bound to the `admins` group via ClusterRoleBinding. Enabled by default via `portalAdminAccess` (declared in `values.schema.json`). Not aggregated — the portal chart on 057 binds admins to `cluster-admin`, and aggregate-to-admin only feeds the built-in `admin` role.


## 0.1.20 — 2026-09-29

### 0.1.20

#### Bug fixes

- **Retired agents no longer produce permanent false findings.** Session rows outlive the agent that created them, so after an agent was deleted its sessions remained and it continued to be reported as idle indefinitely — generating a prune proposal every night even after the prune had been carried out. `stale`, `rare`, and `active` findings were derived from session rows alone; only `never` was gated on the deployed set. All four finding types are now intersected with the deployed set, so a session belonging to a retired agent is treated as history, not a live problem. If the deployed set cannot be read, the code falls back to reporting every seen agent and flags that the comparison was unavailable, preferring over-reporting with an explanation over silently suppressing live issues.

#### Tests

- The gate test for the deployed-set intersection is now AST-based rather than a source-text slice. The previous version passed even with the gate removed because a neighbouring assignment contained the same string within the slice window. The new test parses the function, locates each `stale`/`rare`/`active` assignment, and walks its own expression tree to confirm the `k in live` guard is present — verified in both passing and failing states.

**Files changed:** `evidence.py`, `tests/test_review_bookkeeping.py`


## 0.1.19 — 2026-09-29

## 0.1.19

### Bug fixes

**kagent-sessions: idle and never-used agents are now visible**

The previous query filtered rows by `updated_at`, which excluded agents that had been idle long enough to fall outside the window — the exact agents worth flagging. The window now only annotates in-window rows via a `FILTER` inside the aggregate instead of a `WHERE` clause, so agents with old or absent rows still appear.

Agents deployed but never used had no session row at all, so no `GROUP BY` could ever surface them. The source now reads the full deployed set from the kagent `Agents` CRD and matches on a deterministic ID (`ConvertToPythonIdentifier(namespace + "/" + name)`), then joins against session history. A test pins the identifier mapping against three real observed values.

**New RBAC grant required**

A cluster-scoped `ClusterRole` granting `list` on `kagent.dev/agents` is now required for the deployed-set read. Without it the read degrades with a logged note but does not fail the whole source. The grant is in `helm/nightly-review/templates/rbac.yaml`; clusters upgrading from 0.1.18 need to apply it (a Helm upgrade is sufficient).

**CRD schema updated**

`reviewrun.crd.yaml` now declares `agentsDeployed`, `agentsNeverUsed`, `agentsIdle7d`, and `agentsActiveInWindow`. Without the declaration, the Kubernetes structural schema pruned those fields on write, so the run reported zero counts it had actually recorded.

### Notes

The staleness signal from this source is inherently low-precision: bench and specialist agents are expected to be idle for days. Proposals from this source will require human "expected" dismissals more often than ClickHouse-sourced ones.


## 0.1.18 — 2026-09-29

## 0.1.18

### kagent sessions source now reads all users via Postgres

The `kagent-sessions` evidence source has reported `empty` every night since it shipped. kagent 0.10.x scopes `/api/sessions` to the calling principal and offers no way to widen it — the service saw only sessions belonging to its own identity, which owns none (its A2A traffic is filed under synthetic `A2A_USER_<contextId>` identities). The nightly review was reasoning on two of three sources from the start, and the third was silently confirming the gap in a `note` nobody could act on.

The source now reads kagent's Postgres directly with a role granted `SELECT` on `session` and nothing else (`event`, `task`, and `feedback` are explicitly revoked — verified live and covered by a test that fails CI if a query for content is added back). The query returns counts, never `user_id` values, so no real user identities flow into the corpus or into pull request bodies.

**Required manual steps for existing deployments:**

1. Create a Postgres role with `SELECT` on the `session` table only and revoke access to `event`, `task`, `feedback`.
2. Provision a secret with the connection credentials and set the new `kagentPostgres` keys in `values.yaml` (see `helm/nightly-review/values.yaml` for the new fields).
3. The chart schema declares these keys with **no defaults** — a missing or empty secret name is now an error, not a silent skip, and will surface as degradation on the run rather than an empty result.

**Other changes in this release:**

- `scope`, `sessions`, and `createdInWindow` are now declared in the `ReviewRun` CRD. Without this, structural pruning on write would silently drop them — the same bug that hid truncation fields in 0.1.14.
- An empty result from this source now means something: because the source sees every user, zero sessions returned is real information about the window, not a scoping artefact. The `"empty with a note is not degradation"` rule in `main.py` retains its logic but its comment is corrected.
- `pg8000` (pure Python, no `libpq`) is used instead of `psycopg` — no build-stage dependency, smaller surface area for a read-only query.


## 0.1.17 — 2026-09-29

## 0.1.17

### Fixes

**`confidence` no longer claims to be a verified property** (`proposals.py`, `proposal.crd.yaml`)

The previous release included a cap that demoted `high` confidence to `medium` unless a proposal carried two evidence items or a summed `observedCount` of at least two. That check was arithmetic on model-authored fields — `observedCount` is unverified and unbounded — so a single fabricated item with a large count cleared it every time. Across nine real proposals it failed to demote a single one. A check that never fires is worse than none, because reviewers treat `high` as a meaningful signal when deciding how much scrutiny to give a pull request.

The cap is removed. The CRD description for `confidence` now states it is the model's own estimate, not a verified property of `evidence`. A per-proposal confidence derived from corpus-level facts would be identical for every proposal in a run — a run-level quality score wearing a per-proposal label — so no substitute check is introduced here. The path to earning this field back is citation (evidence referencing a named query, validated against a per-run enum) combined with the merge/reject prior from #21.

Two schema documentation defects fixed in the same edit:

- `evidence[].query` was still declared as "the exact query, so the claim is reproducible" five releases after 0.1.16 removed it for being invented. It is now marked historical and **kept** (not deleted): removing it would silently prune the field from every stored proposal on its next write, and 17 entries on the current dataset still carry the fabricated queries that explain why the field was removed.
- `observedCount` had no description despite being the load-bearing input to the now-removed cap. It now documents that it is model-authored and unverified.

Tests in `tests/test_trust_boundary.py` assert the new invariant: `confidence` passes through untouched, and the specific shape that defeated the cap — one evidence item with a large `observedCount` — is asserted to keep `high`, preventing the check from being silently restored.


## 0.1.16 — 2026-09-28

## 0.1.16

### Fixes

- **Proposals no longer carry a model-invented query.** The `query` field in each proposal's response schema has been removed. Previously, the model was asked to reproduce the query that produced a proposal; in practice it generated a plausible-looking but fabricated query that did not match any query the service had actually issued. A reviewer who re-ran that query would have got a different count and — correctly — concluded the output was unreliable. The field is now absent from the schema and `additionalProperties: false` prevents the model from reintroducing it. The actual queries the service issued are already rendered into the pull request body from `evidence.py`'s own record (added in 0.1.14); the duplicate invented field beside them would have been worse than either alternative. `observedCount` is unaffected.
- A test asserts both that the field is absent from the schema and that `additionalProperties` is set, since a schema that merely omits a field is not the same as one that rejects it.

**Files changed:** `prompt.py`, `publish.py`, `tests/test_review_bookkeeping.py`


## 0.1.6 — 2026-09-25

## 0.1.6

### Bug fixes

**Evidence diagnostics were silently dropped by the apiserver** — `empty`, `note`, and `shape` fields written by the collector to `ReviewRun.status.evidence` were absent from the per-source CRD schema and no `x-kubernetes-preserve-unknown-fields` was set, so the apiserver pruned them on write. The result: a run reporting `returned: 0` still could not explain whether the source had no data, a permission gap, or an unrecognised payload shape — exactly the question 0.1.5 added those fields to answer. The CRD schema now includes all three fields. No code change; both charts move together because the CRD changed.

The three fields and what they distinguish:
- `empty` — source was queried and returned nothing (explains why a run is degraded rather than Completed)
- `note` — human-readable reason
- `shape` — top-level structure of the raw payload (e.g. kagent's `/api/sessions` omits `data` entirely on an empty list, which a naive parser reads as success)

### Tests

`is_publishable()` is now a named predicate in `main.py`, replacing an inline `if prop.get("refused")` check. Tests and the publisher now call the same function instead of each reimplementing the rule.

Two additional tests cover gaps from 0.1.3:
- The shipped default (`dryRun` + empty allowlist) produces readable, fingerprinted, unpublishable Proposals instead of zero objects.
- A malformed item is dropped while its siblings are kept, so one bad enum value no longer discards the entire night's output.

Test assertions were updated to check invariants directly rather than the mechanism that enforces them (which 0.1.3 intentionally changed).

### Notes

Tags 0.1.3 and 0.1.4 both point at commit `3b81627` — 0.1.4 was tagged before a pending merge was confirmed. The installer pin remains at 0.1.2; nothing was deployed from those tags.


## 0.1.5 — 2026-09-25

## 0.1.5

**Note on tags:** 0.1.4 was tagged at the same commit as 0.1.3 (3b81627) due to a tagging error before the CI result was confirmed. Nothing was deployed between those tags; the installer pin remains 0.1.2. 0.1.5 is the first tag that advances past 0.1.3.

### Changes

**`is_publishable()` is now a named predicate (`proposals.py`)**
The rule that a refused proposal must never reach a repository previously lived inline in whatever loop happened to iterate results in `main.py`. It is now a single function in `proposals.py` that both the publisher and the tests call. This means a future change to the rule cannot silently leave one call site behind.

**Trust-boundary tests assert invariants, not the old mechanism**
The three tests in `test_trust_boundary.py` were failing against 0.1.3 because 0.1.3 deliberately changed the mechanism (a refusal is now recorded rather than dropped). The test *names* describe invariants that still hold; the tests now verify those invariants directly:
- A target outside the allowlist is stored exactly as the model requested and is not publishable.
- A proposal for the wrong kind is recorded, marked, and not publishable.
- One bad proposal among good ones leaves its siblings intact and publishable.

**Two new tests cover what 0.1.3 fixed but left uncovered**
- The shipped default (`dryRun` + empty allowlist) produces readable, fingerprinted, unpublishable Proposals rather than zero objects — matching what `values.yaml` promises.
- A single malformed item is dropped while its siblings survive, rather than one bad enum discarding the entire night's output.


## 0.1.4 — 2026-09-25

## 0.1.4

### Breaking

**Both charts must be upgraded together.** The CRDs for `Proposal` and `ReviewRun` were extended; installing one chart without the other leaves the schemas out of sync and the apiserver will reject or silently prune the new fields at runtime.

### Bug Fixes

**Empty allowlist produced no Proposal objects** (`proposals.py`, `main.py`)  
With the shipped default (`dryRun: true`, empty `proposalAllowlist`), every proposal was silently discarded and the run wrote nothing readable. Refusals are now kept: the proposal is stored as a Proposal CR in the new `Refused` phase so the night's output is visible. Refused proposals are still never published to a repository — the skip now sits in `main.py` next to the only code that can reach a repository.

**One schema-invalid proposal discarded the entire batch** (`proposals.py`)  
Schema validation ran on the whole payload, so a single bad enum value caused all proposals to be dropped and the run to fail. Because the corpus is attacker-influenceable, inducing one violation was the cheapest way to suppress the review entirely. Validation now runs per-proposal; a bad one is noted and dropped while its siblings survive.

**Evidence fence was forgeable** (`prompt.py`, `evidence.py`)  
Evidence bodies were interpolated raw between `<evidence>` tags. A body containing the closing tag literal could escape the quoted region and speak with the harness's authority. The tag now carries a run-scoped nonce (not derivable from corpus content), literal closing tags inside bodies are neutralised, and the data-region boundary is re-stated in the user turn.

**Recurring refused proposal 409'd on the second night** (`publish.py`)  
A refused proposal recurs every night with the same fingerprint because dedup only suppresses `open` proposals. The create call now patches on AlreadyExists instead of failing — tonight would have worked and tomorrow would not.

**CRD schemas extended** (both charts)  
`Proposal.status.phase` did not include `Refused` as a valid enum value, and `ReviewRun.status.proposals` had no `refused` counter. Both would have been rejected or silently pruned by the apiserver.

**kagent empty-session response mis-classified as malformed** (`evidence.py`)  
0.1.2 treated `/api/sessions` returning no `data` key as an error. The API returns that shape for an empty list; it is now recognised as empty rather than malformed. The run still reports `PartiallyCompleted` when sessions are empty, since an evidence source that returned nothing has not been read.


## 0.1.3 — 2026-09-25

## 0.1.3

### Bug fixes

**Empty allowlist produced no Proposal objects** (`proposals.py`, `main.py`). With the shipped default (`dryRun: true`, empty `proposalAllowlist`), `validate_batch` continued every proposal out of the kept list, so zero Proposal CRs were written and the night's output was only unreadable refusal notes on the ReviewRun. Refusals are now kept, marked `refused`, and written as Proposal objects in a new `Refused` phase. They are still never published — the publish skip sits in `main.py` next to the only code that can reach a repository.

**A single bad proposal field discarded the entire batch** (`proposals.py`). Schema validation ran over the full payload, so one wrong enum value raised and silently dropped all siblings. Because the agent corpus is attacker-influenceable, triggering one schema violation was the cheapest way to suppress the review entirely. The envelope is still validated strictly; each proposal is now validated individually — a bad one is dropped with a note while its siblings survive.

**The evidence fence was forgeable** (`prompt.py`, `evidence.py`). Evidence bodies were interpolated raw between `<evidence source="x">` and `</evidence>`, so a log line or chat message containing the closing tag could escape the quoted region and speak with harness authority. The tag now carries a per-window nonce (never derived from the corpus), any literal closing tag in a body is neutralised visibly, and the data-region rule is restated in the user turn.

**CRD schemas rejected or silently pruned the new fields** (chart CRDs). `Proposal.status.phase` did not include `Refused` as a valid enum value — writing it would have been rejected by the apiserver. `ReviewRun.status.proposals` had no `refused` counter field — without `preserve-unknown-fields`, the value would have been silently pruned. Both schemas are extended; the two charts must be deployed together.

**Repeated refused proposals would 409 on the second night** (`publish.py`). A refused proposal recurs nightly with the same fingerprint-derived name because it is never marked `open`. `create` now tolerates `AlreadyExists` and patches the spec instead of failing.

**Empty kagent session list misread as malformed** (`proposals.py`). `kagent`'s `/api/sessions` returns `{"error":false,"message":"…"}` with no `data` key when empty (unlike `/api/agents` which always includes `data`). 0.1.2 treated this as a parse failure. It is now handled as an empty result — the evidence source is counted as degraded (nothing returned), giving `PartiallyCompleted` rather than a crash.

### Schema changes

The CRD pin is not byte-identical to 0.1.2. `core-provider` and `nightly-review` charts must be updated together.


## 0.1.2 — 2026-09-25

## 0.1.2

### Bug fixes

**A2A response harvesting was reading the wrong field path** (`autopilot.py`). kagent's A2A executor
puts the answer in `result.status.message.parts`, not `result.message.parts` or `result.parts`. Five
consecutive nightly runs collected valid evidence (ClickHouse queries, Kubernetes resources) and then
died with `ValueError: empty response` because no text was ever extracted. The fix harvests text from
`result.status.message`, `result.artifact`, `result.history`, and the two original paths, trying each
candidate text newest-first rather than concatenating.

**Terminal task failures were silently discarded** (`autopilot.py`). A `status.state` of `failed`,
`canceled`, or `rejected` now raises with the state name and the agent's own error message instead of
falling through to "empty response". A crashed agent and a silent agent were previously
indistinguishable.

**Fragmented A2A replies now have a recovery path** (`autopilot.py`). When an answer spans multiple
events (observed in the live environment with `metadata.adk_partial`), no single candidate text holds
the complete JSON object. As a last resort the harvester joins fragments in arrival order, which is
the only way to recover a split reply.

**kagent session list returned zero results for three distinct reasons** (`evidence.py`). An empty
window, a scoping issue, and a response body with sessions nested under a key (`sessions`, `data`,
`items`, or `results`) all produced `returned: 0` with no distinction. The collector now records the
payload shape, accepts one level of list nesting, and marks an empty result `empty` with the reason.

**An `empty` evidence result no longer lets the review claim full completion** (`main.py`). A review
that saw no agent conversations is now reported as degraded rather than complete.


## 0.1.1 — 2026-09-22

## 0.1.1

### Bug fixes

- **Both Helm charts now ship `values.schema.json`**, fixing a hard install failure introduced in 0.1.0. core-provider reads each chart's schema to derive the Composition CRD; without it, every `CompositionDefinition` stalled with `Synced=False` and *no* `Ready` condition — meaning health sweeps that filter on `Ready=False` reported a clean fleet while the fleet was broken.

  The `nightly-review-crds` chart also gains a minimal `values.yaml` that documents the chart carries no tuneable values (static CRDs only).

  The `nightly-review` app chart's schema is generated from `values.yaml`, asserts full key coverage, and carries no `default` values on schema leaves — a schema `default` is silently applied into the live composition spec by core-provider, making it a hidden override rather than documentation.

### Diagnostic note

If you saw `CompositionDefinition` objects from 0.1.0 with no `Ready` condition at all, upgrade to 0.1.1 and re-apply. A missing `Ready` condition (rather than `Ready=False`) is the signature of a failed schema observe; standard health checks that test `Ready != True` will catch it, but those testing only `Ready=False` will not.


## 0.1.0 — 2026-09-22

## 0.1.0 — 2026-09-22

First release of `nightly-review`, a Kubernetes operator that reads Krateo platform telemetry and kagent conversation history nightly, proposes changes (new alerts, portal widgets, agent-prompt corrections, gateway policy tuning, missing documentation) as pull requests and `Proposal` CRDs, and applies nothing automatically.

### Ships inert by default

A fresh install has `dryRun: true` and an empty target `allowlist`. The agent runs, produces `Proposal` objects you can inspect, and opens no pull requests until you opt in to both switches. The system is designed to earn trust before touching production repositories.

### Architecture

**Agent proposes; service writes.** The agent (Claude Opus 5, 1 M context) returns JSON. The service schema-checks, redacts, and allowlist-filters that JSON before any write reaches a repository, using a credential the model cannot access. A successful prompt injection can produce a refused proposal, not a commit.

**Target allowlist is a hard gate.** The model selects `target.repo`; without a bounded allowlist, attacker-controlled text in any agent conversation could aim the service's write credential at an arbitrary repository. A proposal naming a repo outside the allowlist is refused and the refusal is logged as a possible injection signal. Silently rewriting the target was rejected — a refusal is easier to notice.

**Two CRD kinds with distinct lifecycles.** `ReviewRun` is an event record and is pruned on a schedule. `Proposal` carries no `ownerReference` to its run, so a run expiring never garbage-collects an open decision. An open proposal is an undecided question.

**Evidence is required and carries the query.** A proposal with no supporting evidence is rejected. Each evidence item records the query used, so a reviewer can re-run it and disagree.

**Confidence is capped, not trusted.** High confidence from a single observation is treated as a defect in the proposal and downgraded before a human sees it.

**Fingerprinting deduplicates across nights.** A fingerprint over (kind + target + normalised content) means night two supersedes night one rather than re-proposing the same thing. The rationale is excluded from the fingerprint so rewording cannot defeat it.

**Blank nights are valid.** Producing no proposals is an expected outcome. A loop that must produce something will produce noise.

**Failed runs are distinguished from quiet ones.** `PartiallyCompleted` is its own phase. A run that collected no evidence at all is marked `Failed`, not silent — "no proposals" from a healthy night and from a blind one look identical on a dashboard.

**kagent sessions are read through the API, not the database.** `/api/sessions` inherits the platform's per-user RBAC. A direct Postgres read would have bypassed authorization and seen every user's conversations.

**No Secrets RBAC on the service.** A component that can read Secrets could place one in a prompt. The projected token is audience-scoped to `authn`; a leak cannot be replayed against the API server. The review window is bounded as a safety control: spans older than the collector's JWT-redaction window may still carry live credentials.

### Tests

25 tests cover the trust boundary controls: target allowlist, redaction, confidence cap, fingerprint stability, and refusal of unparseable responses. The suite is gated in CI and was mutation-checked (disabling each control causes failures; restoring them restores a green suite).


