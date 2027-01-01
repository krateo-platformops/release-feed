## v0.40.0 — 2027-01-01

### New Fields and Functions

Events now support an optional `krateo.request.claimed_addresses` field. It records addresses named by `X-Forwarded-For` and `X-Real-Ip` headers in canonical form.

Limits for `claimed_addresses`:
- Last 32 entries.
- Maximum 2,048 bytes.
- Longer lists are marked `claimed_addresses_cut`.

The new function `audit.RequestAddresses` returns the connection address and addresses named by headers. It uses the last 1,024 entries of `X-Forwarded-For` at most. Entries above 64 bytes are left out.

The schema generator now takes a format on a list of strings. SQL and check judgments validate sizes for records carrying the new key. The description for `krateo.request.source_ips` has changed.

### Deployment Coordination

Writers should send the new key only once the log collector treats it like `krateo.request.source_ips`. Readers must update before writers.


## v0.39.0 — 2027-01-01

### Audit Schema and Validation Updates

This release expands audit record fields for identity provider administration, impersonation, and access requests. Existing records without these fields are processed as in v0.38.0.

**Identity Provider Administration**
- `idp.admin.*` records now include the identity provider writer's person, group ID, group path, and groups associated with a created account.
- Records lacking a resource path are marked `resource_path`; refused paths are marked accordingly.
- Check flags groups belonging to another writer on `idp.admin.*` as `not-for-writer`.

**Impersonation**
- For `idp.account.impersonated`, the administrator is the actor and the impersonated account is the affected user.
- `client_id` is optional if the actor class is unknown.
- New fields `krateo.audit.identity_provider.impersonator.{id,name,realm}` are recorded on sign-in, sign-out, and account actions.

**Access Requests**
- `accessrequest.decision` now captures the decision, rejection reason (from a closed list), and whether text was written (text content is not stored).

**Validation**
- Check flags group lists shorter than their count without a mark, or exceeding limits.
- Maximum record size remains 120,000 bytes.

Schema definitions in `schema/v1.yaml` have been updated. Generated files `schema_gen.go` and `docs/schema.md` reflect these changes.


## v0.38.0 — 2027-01-01

### New Features
- **Username Management:** Added `authn.username.move` to transfer usernames to a new account (3 keys, 9 denial reasons) and `authn.username.retire` to permanently retire usernames (1 key, 6 denial reasons).
- **Deletion Records:** Introduced `user.deletion_request`, `user.deletion_withdraw`, `accountinvitation.retention_delete`, and `userlifecycle.retention_delete` to schedule record deletion after a period.
- **Schema Updates:** Person ID (UUID) is now optional on four controller actions. Account realm is optional on nine controller and action writer actions.
- **Error Handling:** Added `signer_timeout` error type for the request writer.
- **Validation:** Intents with outcomes or reasons not on their list are marked `refused_value` only; Check accepts them. The `audit.test` scope is reserved exclusively for test records.
- **Limits:** `MaxProtectedBytes` is defined as 106,000.

### Dependencies
- Updated `otlploghttp` to 0.24.0 and OpenTelemetry Go modules to 1.48.0. The export queue now reads errors from the exporter.


## v0.37.0 — 2026-12-29

### Breaking
- Update the reader's library before a writer uses the new actions. Older `auditschema` or Check versions report the new actions, reasons, and markers as findings.

### New Actions
- Added `user.deactivate` and `user.reactivate` to audit ending and restoring a person's access.
- Added `user.read` to audit refused reads of a person or the list of people. Successful reads are not recorded. This action names only the person who asks, never the subject.

### Schema and Records
- New denial reasons include `own_access`, `last_administrator`, `account_protected`, `protection_unknown`, and `state_conflict`.
- `krateo.audit.affected_user.uid` and `krateo.audit.affected_user.name` are required in the full form, with markers for absent values.
- Introduced `markable_when` condition for markers; markers elsewhere cause `bad-format`.
- Records may use a short form for early refusals, omitting values marked as `refused_value`.

### Queries and Queue
- Live queries now include records from `rest-dynamic-controller` scope.
- Added `krateo.audit.queue.not_sent` counter to the export queue.


## v0.32.0 — 2026-12-24

### Recordings and Replays
Recordings can now be stored in pieces. New fields track the number of pieces, the hash of the last piece, partial recording details, and the reason for partiality. Replay lists are now recorded as a distinct action.

### Grant Lifecycle
Grant steps are now individually tracked. Events are emitted for the following steps:
- Request
- Approve
- Deny
- Revoke
- Expire

### Identity Provider Linking
A new key, `krateo.audit.identity_provider.session_sha256`, ties the identity provider's record to the platform's record. This value is the hash of the provider's session ID, never the ID itself. Events now track accounts created by a sign-in, accounts linked to an outside provider, and accounts unlinked.

All new keys are optional or bound to the new actions. Schema definitions in `schema/v1.yaml` have been updated to reflect these changes.


## v0.31.0 — 2026-12-24

## v0.31.0

### Schema and Event Updates

The audit schema now accepts two new authentication event keys:
*   `authn.logout`: Indicates a person ending their own access.
*   `authn.username.lookup`: Indicates which platform names belong to an identity.

The `session_ended` denial reason is now valid on calls, exports, and restactions.

These changes are additive. Records valid in v0.30.0 remain valid in v0.31.0 with the same validation result.


## v0.30.0 — 2026-12-24

## New Audit Records

This release adds support for the following audit record types and fields:

*   Nightly comparison records.
*   Access review decisions including a single subject.
*   Marks on a namespace.
*   Refused group read events.
*   Delegated write events that require no verb.

## Schema Changes

The audit schema (`schema/v1.yaml`) has been expanded to accommodate the new record types. Schema generation logic has been updated.

## Compatibility

Existing audit records generated with v0.29.0 remain byte-for-byte compatible.


## v0.28.0 — 2026-12-22

### New Features

*   **Error Classification:** Events with outcome `failure` or `unknown` now support an optional `error.type` field. This field uses a closed list of classes rather than free text.
*   **Available Classes:** `delegated_refused`, `delegated_failed`, `vendor_refused`, `vendor_failed`, `rate_limited`, `transport`, `no_answer`, `validation`, and `_OTHER`. "Vendor" refers to external systems.
*   **PAM Writer Semantics:** For the PAM writer, `transport` and `no_answer` apply only to request records with outcome `failure`.
    *   `transport`: No connection was made; nothing happened.
    *   `no_answer`: Request sent but no complete answer received; the change may have occurred.
*   **Validation:** Invalid values are omitted during emit and reported during check.
*   **Documentation:** The `idp.account.setup_link_used` event documentation now states it is written only as a failure in practice.

Existing audit records valid in v0.27.0 remain valid with the same result.


## v0.27.0 — 2026-12-22

### Breaking

- The actions `authn.username.reserve` and `authn.username.release` now require the key `krateo.audit.reserved_for.claim`. In v0.26.0 these were accepted as unknown actions without this key.

### New Features

- **Identity Provider Writer:** A new writer `identity_provider` records events such as signin, signout, credential changes, and admin actions. Records require a valid event time provided by the provider; `EmitChecked` returns `ErrTimeRequired` or `ErrTimeInFuture` if invalid.
- **Reserved Usernames:** The `authn` writer now supports `authn.username.reserve` and `authn.username.release` with the key `krateo.audit.reserved_for.claim`. New failure reasons `username_reserve_not_allowed` and `name_in_use` are available.
- **Source Addresses:** A new format `ip_address_or_network` supports CIDR notation (e.g., `192.0.2.0/24`). No keys currently use this format.

### Bug Fixes

- `audittest.AssertRequiredKeysDetected` no longer reports a false failure on a correct refused exchange without a caller.

### Known Limits

- Live queries for the new `identity_provider` writer count only the scope `github.com/krateo-platformops/identity-lifecycle/audit/idp`.


## v0.26.0 — 2026-12-22

## Breaking

- To view refused sign-in records in the portal, the Audit page must read the scope `github.com/krateo-platformops/authn/audit`. Existing records remain valid, but new refused sign-in records will not appear without this scope.

## Features

- Refused sign-ins can now be written as audit records.
- Supports eight denial reasons, including `bad_credentials`, `unknown_account`, `policy_refused`, and `reserved_group`.
- Sign-in methods (password, OTP, security key, external IDP, etc.) are recorded in `krateo.audit.authentication.methods`.
- Repeated failed attempts may be summarized in a single record with counts and timestamps.
- Policy refusals include the `krateo.audit.policy_code` field.
- Exchange refusals due to invalid or expired subject tokens may optionally name the caller.

## Known Issues

- `audittest.AssertRequiredKeysDetected` reports a false failure on a correct refused exchange without a caller. Use `AssertConformant` for accurate validation in this scenario.


## v0.25.0 — 2026-12-22

## Breaking

*   Before enabling a service that writes group records, install the portal version that reads the action scope before switching on the group service. Older portal versions will not display these changes on the Audit page.

## New Group Audit Actions

This release adds schema support for group management and membership actions.

*   **New Actions:** `group.create`, `group.describe`, `group.delete`, `membership.join`, and `membership.leave`.
*   **Action Phases:** Actions support `intent` (written before change) and `result` (written after change) phases. Both carry a `krateo.audit.request_id`.
*   **Outcome Tracking:** Results may indicate an unknown outcome if the call was sent without a response.
*   **User Identity:** `krateo.audit.affected_user.uid` records the identity provider's unchanging ID. This is required for join/leave actions except on refusals before the person is known or on `group_protected`.
*   **Group Metadata:** `krateo.audit.group.member_count` is recorded on `group.delete`.
*   **Record Key:** A new key structure (request id, phase, action, person) allows exporters to match acknowledgements and recognize repeated deliveries.
*   **Denial Reasons:** Ten new denial reasons are available, including `group_protected`, `not_administrator`, and `human_required`.
*   **Self-Management:** Administrators adding or removing themselves generates valid `membership.join` or `membership.leave` records.

## Controller Changes

*   For controller writers, `intent` and `result` fields are optional.
*   A `membership.leave` action without a person's ID is marked `affected_user_uid`.

## Compatibility

*   Records valid in v0.24.0 remain valid.
*   Six complete examples are available in `examples/group-records`.


## v0.24.0 — 2026-12-22

## v0.24.0

### Schema Changes
*   Added `krateo.request.client_address` to the audit schema (#62). This field records the client's IP address only when a trusted edge in front of the writer vouches for it. Absence indicates the address was not established. The value is never populated from headers writable by the client.
*   Introduced the `canonical_ip_address` format. `NormalizeClientAddress` emits IPv4-mapped IPv6 addresses as plain IPv4 and uses netip's short form for IPv6.
*   Clarified `source_ips` documentation: the last entry represents the TCP peer (which may be a proxy), while earlier entries are claims.

### Documentation and Tests
*   Updated API, log, usage, and schema documentation.
*   Added differential tests to verify backward compatibility with v0.23.0 records lacking the new key.


