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


