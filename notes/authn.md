## 0.94.0 — 2026-12-24

## Features

### Basic User Status Conditions
Basic `User` objects now expose a status subresource containing the `NameAvailable` condition. Previously, an administrator could create a `User` whose name belonged to another identity; authn refused sign-in, but the object appeared usable. Authn now writes this condition once per minute on the replica holding the Lease. The status indicates availability without revealing which identity holds the name.

This update modifies the `User` CRD and requires authn to have permissions on `users/status` in its namespace.

### OIDC Provider Session Termination
OIDC logout requests (`POST /oidc/logout`) can now end the session at the identity provider. This is controlled by the new `spec.providerSignOut` field in `OIDCConfig` (disabled by default).

When enabled with `sessions: Current`:
*   The provider session ends without a confirmation page.
*   Sessions on other devices are unaffected.
*   Authn retains no token of the provider.
*   The response status reports "ended", "none" (another user signed in), or "unconfirmed".

## Documentation
*   API and behavior documentation updated for User status and OIDC logout.
*   OpenAPI specification updated.
*   Added end-to-end test scripts for Keycloak sign-out flows.


## 0.93.0 — 2026-12-24

### Features

Users can now end all active sign-ins across every device and agent by calling `POST /logout` with their own token. Each verified logout call generates an `authn.logout` audit record. Refused sign-ins receive a `SessionEnded` header with `Retry-After`.

OIDC providers can now be configured to trust a private Certificate Authority. Set `OIDCConfig.spec.tlsCA` to a Secret key containing the CA certificate. This CA is used instead of system roots for discovery, token, and UserInfo calls. If the CA is invalid or unreadable, sign-in fails without falling back to system roots.

### Fixes

The `GET /strategies` endpoint now caches discovery documents, preventing one unavailable identity provider from blocking access to others.

Build dependencies updated to Go 1.26.12 and `golang.org/x/net` v0.64.0.


## 0.92.0 — 2026-12-24

## Features

*   OIDC sign-in and step-up tokens now carry `authentication_methods` claims describing the methods the verified ID token proved.
*   Ordinary OIDC sign-in tokens carry the provider's `auth_time`.
*   Delegated tokens do not carry these claims.
*   Requires plumbing v1.148.0.

## Documentation

*   Updated `behavior.md`, `jwt-jwks.md`, and `log.md` to reflect token structure changes.


## 0.91.0 — 2026-12-23

## Helm Chart

- Added `pam.createRole` value (default `true`). When set to `false`, the chart omits the Role and RoleBinding in the break-glass namespace, allowing authn to install before that namespace exists.

## Logging

- The identity backfill start line now includes counts for stripped credentials and entries without a username.

## Stability and CI

- Fixed a flaky cluster-check test where late DNS startup caused failures by waiting for the pod instead of a fixed duration.
- CI workflows now cancel previous checks on new pushes to pull requests.
- Updated documentation regarding behavior, configuration, and logging.


## 0.90.0 — 2026-12-23

## Fixes

*   **Issuance timeout handling:** Previously, issuance waited up to 5 minutes for the cluster signer, while listeners closed responses after 20–50 seconds. If the signer was slow, credentials were stored but callers received a connection end without a status.
*   Each request now carries its listener's limit, and the wait ends 10 seconds before it.
*   On timeout, the caller gets a `500 IssuanceFailed` response, the CSR is deleted, and nothing is stored.


## 0.89.0 — 2026-12-23

## Fixes

*   Delegated tokens now correctly align their expiration with the source token. Previously, the remaining validity period was recalculated incorrectly after waiting for the credential's certificate.
*   Stripped credentials now retain username information. Users were previously refused access to their own session secrets when `exactUsernames` was enabled, as the stripping process removed the username before the certificate was processed.

## Documentation

*   Updated `docs/behavior.md` and `docs/log.md` regarding credential stripping and delegation behavior.


## 0.88.0 — 2026-12-23

### Session Blocking Enforcement

Fixed a defect where blocking a user session did not immediately invalidate existing credentials. Previously, tokens issued shortly before a block event could remain valid, allowing blocked users to continue accessing services. This release ensures that when a block is applied, all prior sessions end and no tokens issued at the boundary bypass the restriction.

### OIDC Second Factor Recording

Added `Record` mode to `OIDCConfig spec.secondFactor.stepUp`. This configuration allows the system to record which second factor methods a provider sends without enforcing them immediately. This enables administrators to observe available methods before switching enforcement to `Require`, which remains the default behavior.


## 0.87.0 — 2026-12-23

### Features

*   Added internal listener endpoints `POST /sessions/end` and `POST /sessions/unblock`. Access requires the service's ServiceAccount mapping to set `spec.sessionEnd.allowed` (default `no`).
*   Ending a session immediately invalidates stored credentials; previously issued tokens are rejected at authn's endpoints.
*   Blocking a person prevents sign-in until the block is lifted.
*   Session end and unblock calls generate audit records (requires audit v0.29.0).

### Bug Fixes

*   Fixed a race condition where two sign-ins for the same person at the same moment could both succeed.


## 0.86.0 — 2026-12-23

### Fixes

*   **LDAP Avatar URLs:** LDAP sign-ins previously constructed an avatar URL using the user's name. This behavior has been removed. The `user.avatarURL` field is now empty for LDAP users, and the portal renders initials instead.


## 0.85.0 — 2026-12-22

### New Person CRD and Reconciliation

This release introduces an optional `Person` custom resource definition (CRD) to track user state. One `Person` object is maintained per username with states: Reserved, Active, or Blocked.

### Configuration

The feature is disabled by default. When enabled via chart values:
*   Authn writes `Person` objects at sign-in, step-up, and reserve.
*   Objects are deleted upon release when Reserved.
*   Failed writes do not block sign-in (2s deadline).
*   A leader reconciler syncs objects from session Secrets every 5 minutes.
*   Credential Secrets receive the `authn.krateo.io/issued-at` label.
*   New Roles and admission policies are applied to restrict writes to authn's ServiceAccount.

### Groups

Setting `people.includeGroups` enables writing `status.issuedGroups` to the `Person` object. Failed writes are retried at 5, 15, and 45 seconds.

### Identification

Person objects are named using the username annotation or certificate CommonName, never the Secret's name.

### Fixes

*   The telemetry metric `authn.audit.export.failed` now counts only records rejected by a collector, rather than all export attempts.

### Documentation

Updates include API references, behavior descriptions, configuration options, and gotchas regarding the new `Person` resources.


## 0.84.0 — 2026-12-22

### Breaking

*   The generated CRD now strictly requires `networkPolicy` and `managedExternally` keys within the edge rule's managed branch. Previously, configurations omitting these blocks were accepted.

### Telemetry Logging

*   Failed OTLP exports (audit, metrics, traces) are now recorded as JSON lines in authn's own log, including signal, endpoint, and error class.
*   Export failures no longer block sign-ins.
*   Logs indicate recovery status after an outage, including downtime duration and count of lost audit records.
*   Dropped records from full queues are logged by count.
*   Partial success scenarios (where a collector rejects some records) are logged with the rejection count.
*   Startup logs display the default telemetry endpoint (`localhost:4318`) if no endpoint variable is configured.

### Chart and Schema

*   Conditional schema rules for edge peers and ServiceAccount names are now expressed as `anyOf` to ensure compatibility with generated CRDs.
*   Validation rules are applied to the generated CRD via `x-kubernetes-validations`.
*   Startup logs include a summary of group rules (counts of reserved entries and required groups) without revealing names.

### Fixes

*   Telemetry rejected counts are stored in 64 bits to prevent overflow.


## 0.83.0 — 2026-12-22

### Features

*   **OIDC Group Filtering:** Added `spec.onlyAllowedGroups` to `OIDCConfig`. When enabled, the identity issued contains only groups listed in `spec.allowedGroups` that match the user's final groups. Filtering occurs before system groups, reserved groups, `requireFullPath`, or second-factor checks.
*   **Validation:** The CRD schema rejects configurations where `onlyAllowedGroups` is `true` without `allowedGroups` entries. Runtime validation returns `OIDCConfigInvalid` for objects bypassing schema checks.
*   **Logging:** Logs record the count of excluded groups without revealing specific names.
*   **Documentation:** Updated API, behavior, configuration, gotchas, and logging documentation.


## 0.82.0 — 2026-12-22

### Features

*   **Second Factor Authentication:** OIDC configurations can now require a second factor (OTP, security key, or external) for specific groups via `secondFactor.requiredGroups` and `spec.secondFactor`. Sign-ins without the required assurance return 403 `SecondFactorRequired`.
*   **Username Reservation:** New `POST /usernames/reserve` and `POST /usernames/release` endpoints allow reserving a username for an identity before its first sign-in. Requires `spec.usernameReserve.allowed` on the ServiceAccount mapping.
*   **Delegated Credentials:** Delegated credentials now carry the `krateo:principal:delegated` group, enabling admission policies to select them explicitly. Secret names for delegated credentials now hash the groups; existing credentials retain their names until the next exchange.
*   **Username Check:** `POST /usernames/check` now includes `signedIn: true/false` when `claimedBy` is "you", distinguishing between reserved names and active sessions.

### Audit

*   Refused sign-ins are now recorded with a flood limit (5 records per minute per group, then summary).
*   Username reserve and release actions are recorded.
*   Updated to audit library v0.27.0.

### Fixes

*   End-to-end tests now locate sweep log lines by certificate end time rather than name.
*   Claim comparison updated to handle three-string arrays strictly by order and content.
*   Reservation logic now identifies reservations by Secret shape rather than markers, ensuring hand-made reservations behave correctly.


## 0.81.0 — 2026-12-22

## 0.81.0

### Breaking

Two group names are now unconditionally reserved and will be refused from any identity source (LDAP, OAuth, OIDC, basic auth, service accounts, delegation):

- **`kubeadm:`** (prefix) — groups beginning with `kubeadm:` from an identity source are rejected with `403 GroupNameNotAllowed`. This matches the existing treatment of `system:` and `krateo:`.
- **`authn`** (exact name) — this is authn's own identity group; an LDAP group or token claim of that exact name is now refused. Note that `/authn` (with leading slash) is unaffected.

If your identity provider returns groups matching either of these, sign-in for affected users will fail after upgrade.

### Groups: configurable name reservation

A new `groups.reserved` chart field lets operators block additional group names from identity sources. An entry ending in `:` is treated as a prefix; any other entry is an exact match (case-sensitive, compared verbatim — no slash trimming). An invalid entry prevents authn from starting.

The check runs in every sign-in path, on step-up, and on `/delegate` (both authn's own token and an identity provider's token). The scoped delegation's own group is exempt. Violations return `403 GroupNameNotAllowed`; audit records are written with reason `platform_group`.

New `groups.requireFullPath` (opt-in) rejects any group returned by an identity source that does not start with `/`. authn's own internal markers are exempt.

### LDAP: group prefix

`LDAPConfig.spec.groupPrefix` (CRD pattern `^/([A-Za-z0-9._:-]+/)+$`) is prepended to every group name returned by an LDAP group search, before any reservation check runs. This makes it straightforward to namespace LDAP groups into a path that satisfies `requireFullPath`.

### Tests

Chart-CRD validation tests were added to cover the conditional and negated constraints introduced in 0.80.0. The CRD converter drops `if/then` schemas (and warns); tests confirm both halves of that behaviour along with normal accept/refuse cases.


## 0.80.0 — 2026-12-22

## 0.80.0

### New: edge listener with trusted client-address recording

A third listener — **edge** (port 8092, always on, exposed via a `<fullname>-edge` Service) — now serves the public routes. When `edge.clientAddress.enabled` is true, the edge listener reads a single header to record the caller's IP as `krateo.request.client_address` in the audit log. Only an exact bare IP address is accepted; anything else is silently omitted. The public and internal listeners never read the header; `X-Forwarded-For` is never used.

**Configuration required to use client-address recording:**

- Set `edge.clientAddress.enabled: true` in values.
- Set `edge.networkPolicy.from` to the CIDR or peer that your load balancer / ingress uses. An empty value fails the Helm render; set `managedExternally: true` to skip rendering the rule.

The chart adds the edge `Service`, a `NetworkPolicy` for the edge port, and a CI kind test that verifies the policy is enforced and that forged headers from other namespaces are rejected.

Dependencies bumped: `audit` v0.20.0 → v0.24.0, `plumbing` v1.145.0 → v1.146.4.

### New: cluster-check preflight script

`hack/cluster-check/cluster-check.sh` checks whether a cluster can run authn before it is installed: client-certificate signing and lifetime caps, whether the apiserver accepts the certificate, the apiserver's in-cluster DNS name, NetworkPolicy enforcement, and audience-bound TokenReviews. A check that cannot run counts as FAIL. The script now also:

- Reports immediately when no node accepts ordinary pods, with the scheduler's reason.
- Tests NetworkPolicy on the same node and between nodes, naming which it tested.
- Retries the apiserver's DNS name while cluster DNS is starting.
- Notes whether an egress `ipBlock` can reach the apiserver (informational; never changes the verdict).

CI proves three scenarios on kind: a passing cluster, a signer capped at 1 h, and a network that ignores policies.

### Tests and fixes

- **e2e (leaver):** `leaver.sh` measures how long access survives after a person is disabled in Keycloak. It disables the leaver, ends their Keycloak sessions, then polls the token and kubeconfig until each is refused, asserting status, cause, and elapsed time. It also checks whether `kubectl exec` and `kubectl logs -f` opened before certificate expiry keep streaming afterwards.
- **e2e (break-glass):** Pinned break-glass to 0.2.164, which creates the grant binding before marking it Active. The test now fails immediately if an Active grant is not already bound.
- **e2e (Keycloak image load):** Fixed a failure on runners with Docker's containerd image store, where `kind load` could not find the host-platform digest for the multi-platform Keycloak image. kind now pulls Keycloak directly.
- **e2e (T6):** T6 now reports "no pod found" clearly instead of issuing an empty-name exec request that obscured the real error.
- **CI:** macOS credential-plugin job switched to an Intel (`macos-13`) runner after the arm64 runner was unavailable repeatedly.
- **docs:** Noted that Keycloak shows a logout confirmation page when no `id_token_hint` is provided.


## 0.79.0 — 2026-12-21

## 0.79.0

### kubectl-krateo-pam

**Fix: renewal loop busy-looped and demanded unnecessary OTPs once the grant neared its end**

`authn /pam/exchange` returns a token whose lifetime is `min(tokenTTL, grant_end - now)`. As the grant's end approached, tokens were capped to a very short duration. The renewal logic planned the next renewal 60 seconds before each expiry, so it kept firing immediately — producing roughly 200 back-to-back exchange calls in 30 seconds in simulation, each generating an audit record. On top of that, each of those renewals prompted for an OTP even though the resulting token could not outlive the grant.

The plugin now tracks the longest `expires_in` authn has ever returned for the session. When a new token is no shorter than that, or does not extend beyond the previous token's expiry, the plugin treats it as capped at the grant's end: it logs the grant-end time once, stops scheduling further renewals, and when the token finally expires it prints `"the grant ended at HH:MMZ"` instead of an error. A hard floor of 10 seconds between consecutive exchange calls prevents any edge case from producing a busy loop.

One OTP may still be consumed at the first renewal that observes the cap; subsequent renewals no longer occur.

Files changed: `session.go`, `holder.go`, `client.go`, `login.go`, `renew_test.go`, `README.md`.


## 0.68.0 — 2026-12-15

## 0.68.0

### Sign-in timestamp recording

authn can now record each person's last and previous sign-in times in a ConfigMap they can read but not write. The feature is **off by default** and activates only when `loginTimes.namespace` is set in values.

What it does at each successful sign-in (basic, OIDC, LDAP, OAuth):

- Creates `ConfigMap login-times-<h>` (where `<h>` is the first 16 hex digits of SHA-256 of the username) in `loginTimes.namespace` with fields `lastLogin` and `previousLogin` (RFC 3339 UTC). `previousLogin` is empty on a first sign-in.
- Creates a `Role` and `RoleBinding` giving the person `get` access to that one ConfigMap and nothing else.
- All three objects carry an `ownerReference` (with `blockOwnerDeletion`) to the RoleBinding, so deleting the RoleBinding with foreground propagation removes the ConfigMap and Role together.
- Objects are labelled `identity.krateo.io/user=<username>` (bounded to 56 characters for label validity) and annotated `identity.krateo.io/username=<username>` (full value, always present).
- The ConfigMap stores a digest of the identity claim, so a new identity under the same username does not inherit the previous holder's `previousLogin`.
- A write failure is logged without exposing the username and never causes the sign-in itself to fail.

**New RBAC requirements for the authn service account:**
- `update` on `rolebindings/finalizers`
- `delete` on `Roles` (used only to clean up an orphaned Role when its RoleBinding creation fails)

New Helm values: `loginTimes.namespace` (string, empty = disabled) plus the full schema in `values.schema.json`. A new template `helm/authn/templates/login-times.yaml` provisions the supporting RBAC.

### Documentation

Internal cluster and tenant names were removed from docs while keeping the commit provenance intact.


## 0.63.0 — 2026-12-08

## 0.63.0

### OIDC: new `spec.listed` field on OIDCConfig

`OIDCConfig` gains a `spec.listed` boolean (CRD default `true`; a missing field reads as `true`). Set it to `false` to hide a config from the `GET /strategies` discovery endpoint and its step-up advertisement, while keeping `/oidc/login` and `/oidc/stepup` fully functional for that config by name. This is not a security control — it only affects discoverability.

### CI: hardened retracted-versions validator

The validator that guards `retracted-versions.yaml` now:

- rejects a `use` value that matches a retracted version
- rejects duplicate entries in `versions`
- rejects blank or non-bare version strings (`v0.1.0` and `1.2.3-rc1` are invalid; `0.1.0` is correct)
- reads chart names from `Chart.yaml` rather than assuming them
- emits targeted error messages: a value YAML parsed as a number or bool is told to quote it; a tag in the wrong format is shown the expected bare `X.Y.Z` shape

File format is unchanged.


