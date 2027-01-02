## 0.38.1 — 2027-01-02

### People Service

*   Reads (list or single person) now wait at most five seconds total for identity provider interactions. If unanswered, the service stops querying and returns existing record data.
*   Errors affecting a specific person mark that row as unknown but allow the reading process to continue for others.
*   Missing tokens are treated as errors.
*   Cluster reads are excluded from this timeout limit.


## 0.38.0 — 2027-01-02

### Breaking

- Update the CRDs before applying this release.

### Changes

- `UserLifecycle` resources accept a new optional `spec.deletedAccountID` field to identify an account removed from the identity provider.
- When `userLifecycle.platformUsername.retire` is enabled, the controller ends remaining access and retires the username so it is preserved but unassignable.
- This action occurs only when the account is gone, no other account holds the username, and authn provides proof linking the username to the ID.
- `userLifecycle.accountDeletion.requestPolicy` now covers the `deletedAccountID` field.
- Configurations omitting this field behave as before.


## 0.37.0 — 2027-01-02

### Changes

- **Groups service:** Group changes are now processed sequentially across all service copies, restoring behavior from version 0.34.2.
- **People service:** The OpenAPI 3.1 document is now served at `GET <people.prefix>/openapi.json`.
- **Account list tracking:** The `userLifecycle.accountList` setting (off by default) enables the controller to maintain a list of blocked and deleted accounts in object storage.
- **Admin events audit:** The `eventsReader.adminEvents` setting (off by default) enables writing realm admin events to the audit trail.
- **Dependencies:** Audit library updated to 0.39.0.

With these new settings disabled, rendered objects change only where `groups.enabled` is on. See `docs/log.md` for details, update procedures, and rollback instructions.


## 0.36.0 — 2027-01-02

### New Features

*   **Account Deletion:** Accounts can be requested for deletion and withdrawn in the people service. A specific right controls this action.
*   **Username Lifecycle:** Usernames can be blocked at authentication when access ends. Upon account deletion, usernames are retired; the name is kept but cannot be reassigned.
*   **Invitations:** Invitations can be configured to delete after a period.
*   **Group Memberships:** Memberships with a configured label are left to what they belong to.

### Changes

*   **Audit Records:** The audit library is updated to 0.38.0. Records now name the account by its ID and its realm.
*   **Configuration:** All new features are disabled by default.


## 0.34.2 — 2027-01-02

### Groups Service

Changes to a single group are now made one after the other. A change holds a Lease from the first read of its group to its end, in every copy of the service.

The Helm chart creates the Leases and the rights to get and update them.

A deletion reads the people once more right before it.


## 0.35.0 — 2027-01-01

### Breaking

*   Upgrade the CRDs chart before applying this version.

### New Features

*   Added the optional `people` service (chart: `people`), disabled by default.
*   Allows members of a configured administrators group to list identity provider accounts, view access details, end access, and restore access by writing `UserLifecycle` objects.
*   When the people service is enabled, the controller queries authentication to verify username ownership, even if `accessRequest` is off.

### Changes

*   `UserLifecycle` status includes new optional field `grantsRemovedNotBefore`.
*   Token checks, limits, and HTTP responses are now shared via `internal/serve`.
*   Audit library updated to 0.37.0.


## 0.34.1 — 2026-12-31

### Groups API

*   Group responses now explicitly carry `"description": ""` when a group has no description, enabling clients to offer editing.
*   The `description` key is omitted only when the identity provider keeps no descriptions.
*   The OpenAPI document reflects this behavior.


## 0.34.0 — 2026-12-31

## Changes

*   **UserLifecycle:** Deactivation now records `status.accountNotFound` when no account exists for the username. If an account appears later, it remains unchanged and the `NamesChecked` condition is set to `False` with reason `AccountChanged`.
*   **UserLifecycle:** Authentication is requested again immediately before an access mark is set.
*   **Dependencies:** OpenTelemetry modules updated to 1.48.0 (log exporter to 0.24.0). No change in behaviour.


## 0.33.1 — 2026-12-29

### Breaking

- Helm render fails if a list or map field cannot be written as YAML unchanged. The error message names the key.
- `userLifecycle.accessMark.namespaceSelector` keys and values must be valid label keys and values.

### Changes

- All text fields in Helm templates are now quoted.
- Rendered Kubernetes objects are unchanged.


## 0.33.0 — 2026-12-29

## New Features

Installations can now limit who may add people to chosen groups via the Helm chart. This is controlled by the new `groupMemberships.writers` configuration option. The feature is off by default. See the README section "Who may name which group" for details.


## 0.32.0 — 2026-12-29

## 0.32.0

Pod termination timeouts are increased to allow audit records to flush during shutdown. The controller pod now has 60 s to stop, and the groups service pod has 100 s.

The groups service now uses the audit library's export queue, aligning with the controller and events reader. Waiting audit records are sent before the process exits.

The last line of the log now reads `audit: stopped`, followed by the number of records that could not be sent.

The audit library dependency is updated to 0.36.0.

No new settings or CRD changes are introduced.


## 0.31.1 — 2026-12-29

### Features

*   The access-request intake and groups services now serve OpenAPI 3.1 documents describing their routes.
    *   `GET /request-access/api/v1/openapi.json` is available without sign-in.
    *   `GET <groups.prefix>/openapi.json` requires sign-in and rights to list groups.
*   The program version is now set during image build and exposed in the following locations:
    *   `info.version` field in the OpenAPI documents.
    *   `service.version` field in spans and audit records.
    *   Output of `/bin/manager version`.

No new settings or CRD changes are required.


## 0.31.0 — 2026-12-29

## 0.31.0

**Installation Requirement**
Upgrade the CRDs chart before upgrading the controller.

**Configuration Changes**
*   `userLifecycle.providerGroups`: When enabled, deactivated users are removed from Identity Provider groups where they are direct members. Removal status is noted in the status before execution.
*   `identityProvider.allowedAddresses`: Only listed Identity Provider addresses are used.
*   `identityProvider.ownNamespaceSecretOnly`: Restricts client Secrets to the object's own namespace.
*   `usernames.refusedPrefixes` and `refusedParts`: Prevents new accounts from using specified name patterns.
*   `controller.globalReconcileRate`: Limits the number of reconciliation passes per second across all controllers.

**Behavioral Updates**
*   Sign-out time is stored immediately upon session end.
*   Conflicts regarding another object are reported in the status.
*   Error messages are shorter and uniform.

All new settings default to off, empty, or previous values.


## 0.30.1 — 2026-12-27

### Breaking

*   Upgrade the CRDs chart before upgrading the controller.

### Changes

*   Accounts now receive only one set-password email for invitations and approved access requests.
*   If another email is due, the existing unsigned-in account is replaced: it is disabled, signed out, removed from groups, deleted, and recreated.
*   Added new annotation `access.krateo.io/resend-confirmed`.
*   Added new optional status fields on `AccountInvitation` and `AccessRequest` CRDs.


## 0.30.0 — 2026-12-26

## Breaking

*   Rollback is restricted: downgrading is only supported to 0.29.0.
*   Upgrade requirement: The CRDs chart must be applied before deploying this version.

## New Configuration

*   `accessRequest.retention.undecidedAfter`: Configures expiration for undecided access requests (disabled by default).
*   `userLifecycle.accountDeletion.afterAccessEnded`: Configures deletion delay for disabled accounts after access ends (disabled by default).

## Changes

*   **CRM:** Newsletter subscribers are persisted as `CRMSubscriber` objects and removed upon unsubscribe.
*   **Consent:** Records now store the consent text.
*   **Audit:** Records now include group membership changes (invitations, access requests), newsletter consent withdrawals, and export queue events. Updated to audit library v0.35.0.
*   **GroupMembership:** Supports converting between group bare names and paths.


## 0.29.0 — 2026-12-25

### CRD and API Updates

*   **Consent:** The `Consent` CRD now supports an optional `text` field (maximum 4096 characters). The service validates this field against SHA-256 but does not write it yet. Records with invalid copies do not query the CRM.
*   **AccessRequest:** New status fields are declared for CRM cleanup (`status.crm.recreatePhase`, `recreateOldContactId`, `recreateNewContactId`, `recreated`). These are understood but not written by this release. Requests carrying these fields are preserved without altering the contact.
*   **GroupMembership:** Resources missing `spec.accountId` can now recover it using `status.userId`. The `Ready` condition includes two new reasons: `AccountIDMissing` and `ExpectedUserIDMissing`.


## 0.28.0 — 2026-12-25

### UserLifecycle Status Enhancements

The `UserLifecycle` CRD and Helm chart now include `status.notedUsernames`. During deactivation, every username confirmed by authn is added to this list (up to 64) and kept until the person is active again. Access marks are removed under these noted names as well as under the confirmed ones.

`status.platformUsernames` remains what authn confirmed at the last pass that determined the names.


## 0.27.0 — 2026-12-24

### Breaking

- **CRM (HubSpot):** When `contactRemoval` is configured with `erase`, `newsletterSubscriptionTypeId` is now required. The render and controller refuse the configuration without it. This feature is off by default.

### Changes

- **Identity Provider TLS:** New optional field `identityProvider.caBundle` accepts a ConfigMap key containing a private CA. HTTPS calls to Keycloak (controllers, groups service, events reader) trust this CA alongside system roots. The CA is read at every call; renewal requires no restart. HTTP or insecure configurations work as before.
- **Consent Response:** Updated response text returns "text" instead of "consent".


## 0.26.0 — 2026-12-24

### New Features

- **Identity Provider Events Reader:** A new component reads user events stored in the Keycloak realm and writes them as audit records. This feature is off by default and configured via `eventsReader.*` values.
- **Event Coverage:** Captures sign-ins (success/failure), sign-outs, credential changes, address/profile updates, reset requests, setup links, external provider linking/unlinking, and account creation. Administrator changes in the identity provider are not included.
- **Privacy:** Audit records do not contain usernames, email addresses, tokens, session IDs, or external provider IDs. Sessions are recorded as hashes matching authentication records.
- **Infrastructure:** The reader deploys its own Deployment, ServiceAccount, Role, and metrics Service. Realm position tracking persists across restarts.

### Dependencies

- Audit library updated to v0.32.0.

### Testing

- End-to-end tests validated against Keycloak 26.8.3.
- Upgrade paths verified from versions 0.24.0 and 0.25.0.


## 0.25.0 — 2026-12-24

### Breaking

- `hubspot.pageUri` and `hubspot.pageName` are retired. Empty values are accepted; set values are refused at render.
- Upgrade the CRDs chart before deploying the controller to support new optional status fields.

### Changes

- **Consent Texts:** The intake serves texts with a version. Requests record the version, SHA-256, and time. `processing.kind` is required when this feature is enabled. A version not offered is refused with 409.
- **HubSpot Contact Removal:** New settings `contactRemoval.afterRejection` and `contactRemoval.afterApproval` control whether a contact created by a request is kept, archived, or erased (archive by default).
- **HubSpot Contact Lookup:** After a copy, the controller reports `ContactNotSeen` if the contact is not found.
- **GroupMembership:** Objects created by a request now carry the request's UID.

### Fixes

- **Namespace Marking:** Patches for namespace access marks and repeat request notices now name the UID of the object read. This prevents marking a new namespace if the original was deleted and recreated during processing.
- **Group Membership Removal:** Ending a membership now targets the specific UID listed. If the membership changes between listing and ending, the service returns `membership_changed` (409) rather than affecting the wrong object. Portals from 1.8.320 display text for this code.


## 0.24.0 — 2026-12-24

### Breaking
- `GroupMembership` providers whose CRD lacks the `spec.accountId` field are refused.
- Deleting a `GroupMembership` requires the right to patch `KeycloakUserGroupMembership` to prevent removing a person while another membership declares them.
- Memberships bound by account ID require `keycloak-config-kog` 0.32.0.

### Changes
- `GroupMembership` supports `spec.accountId` as an alternative to username. `status.username` reflects the current account name.
- `UserLifecycle` locates `GroupMemberships` by account ID.
- New `GroupMembership` status `userIdObservedAt` and condition `MembershipUndecided`.
- Audit trails record a refusal once instead of on every retry.

### Fixes
- Controllers verify UID and resourceVersion before patching or deleting to prevent acting on replaced objects.
- `AccessRequest` status updates verify UID to prevent writing to new objects created with the same name.
- Session read failures no longer block grant deletion; the pass ends with an error.


## 0.23.0 — 2026-12-24

## End of Access Management
A new opt-in feature allows marking a person's access as ended. Everything is off by default; with defaults, the chart renders as before.

*   **Namespace Labeling:** `userLifecycle.accessMark` adds a label to namespaces of a person whose access has ended. Removed when the person is Active again. Requires admission policies, a namespace selector, and the owner annotation.
*   **Admission Policies:** `userLifecycle.admissionPolicy` deploys two ValidatingAdmissionPolicies (requires Kubernetes 1.30 or later). One restricts who may write the mark; the other prevents users from deactivating themselves.
*   **Binding Reporting:** `userLifecycle.search` and `userLifecycle.sharedBindings` report every binding of the cluster matched by subject or label. Bindings naming others can be reported instead of deleted.

## Status and Audit
*   New condition: `GrantsRemoved`.
*   New status fields: `left`, `leftTotal`, `accessEndsBy`, `grantsRemovedObservedGeneration`.
*   `status.deactivatedAt` is new on a Deactivated object.
*   Audit updated to v0.30.0 with `access.mark.set` and `access.mark.remove` events.

## Dependencies
*   Go 1.26.12.
*   `golang.org/x/net` v0.64.0 and related `x/*` packages.


## 0.22.0 — 2026-12-23

### UserLifecycle

The controller now distinguishes between the identity provider's username and the platform username assigned by authn. Grants are removed only if the platform username belongs to the specific account (issuer and ID) recorded in `status.accountID`. This prevents grants from being deleted if a username is reused by a different account.

`status.deprovisionedAt` is now cleared when a user returns to Active status.

### CRM Cleanup

Cleanup results are no longer lost due to resource conflicts. The controller now updates only `status.crm.retention*` fields without a resource-version precondition. Interrupted cleanups no longer write duplicate retention intents under the same request ID. A new status field `status.crm.retentionIntentAt` tracks when the intent was accepted. The `retentionResult` status now includes a `removedearlier` state for contacts gone before cleanup.

### Mail

The SMTP server and token endpoint now refuse sign-in if the secret begins or ends with white space, providing a hint in the error message.


## 0.21.0 — 2026-12-23

### Breaking

- Requires `keycloak-config-kog` 0.29.0 or later. `GroupMembership` now validates `spec.expectedUserId`; older providers will error.
- Keycloak 26.8.2+ requires the `kc-admin-api` client scope.
- UserLifecycle `Ready` condition now reports `GrantsChecked` status. To report "fully de-provisioned" accurately, list all namespaces in spec or label every RoleBinding.
- Disabling `AccountInvitation` requires withdrawing open invitations first.

### New Features

- **AccountInvitation**: Administrators can invite users directly. Creates account, groups, and sends password mail. Off by default.
- **Groups Service**: List and change identity provider groups from the portal. Off by default.
- **NetworkPolicy**: Configurable metrics scraper access via `groups.networkPolicy.metrics` and `accessRequest.intake.networkPolicy.metrics`. Empty `podLabels` are refused. Off by default.
- **Username Reservation**: Reserve usernames at authn via `accessRequest.authn.usernameReserve`. Requires authn 0.82.0. Off by default.

### Fixes and Improvements

- Intake rate limiters now forget idle clients after 10 minutes instead of waiting for pod restart.
- Refused confirmation emails are retried with a stored, growing delay.
- GroupMembership carries the account ID; if a username is reassigned before joining, the invitation fails safely.
- AccountInvitation passes end correctly if the invitation is deleted or replaced before the account exists.
- User-facing text standardized to "account request" instead of "access request".


## 0.20.0 — 2026-12-22

### Breaking
- `tenantId` is retired and will be refused.
- `host` is now required when `accessRequest.enabled` is true.
- No default SMTP host or provider remains; configuration must be explicit.

### Changes
- The mail client now supports any SMTP provider via basic auth or OAuth2, with STARTTLS or implicit TLS.
- A private CA can be trusted for mail servers and token endpoints via `caBundle`. TLS verification cannot be disabled.
- Outgoing requests carrying secrets (Keycloak, authn, HubSpot, mail) no longer follow HTTP redirects. This prevents credentials from being sent to unintended addresses.
- README clarifies that deactivating a user does not immediately expire platform session tokens or Kubernetes client certificates.


## 0.19.0 — 2026-12-21

## 0.19.0

### Breaking

**`accessRequest.hubspot` is replaced by `accessRequest.crm`** (affects installs that had `accessRequest.hubspot.enabled: true`).

The HubSpot copy feature is now behind a provider interface. Rename the values block and add a `provider` field:

```yaml
# before
accessRequest:
  hubspot:
    enabled: true
    formsUrl: https://...
    formId: abc
    formUsernameProperty: username

# after
accessRequest:
  crm:
    enabled: true
    provider: hubspot
    hubspot:
      formsUrl: https://...
      formId: abc
      formUsernameProperty: username
```

If `accessRequest.hubspot.enabled` was `false` or absent (the default for every release before 0.18.0), no change is required.

**Status conditions and audit actions are renamed:**

| Old | New |
|-----|-----|
| `status.hubspot.formSubmittedAt` | `status.crm.copiedAt` |
| `HubSpotSynced` | `CRMSynced` |
| `HubSpotCleanupPending` | `CRMCleanupPending` |
| audit action `hubspot.*` | `crm.request_copy`, `crm.outcome_update`, `accessrequest.crm_cleanup` |

The CRM provider is now recorded in `krateo.audit.crm.provider`.

**`crm.hubspot.formsUrl` has no regional default and is required** when the HubSpot provider is enabled.

### Changes

#### CRM-neutral access-request copy (#117)

The opt-in copy of an access request to a CRM is no longer HubSpot-specific. Configuration moves to `accessRequest.crm { enabled, provider, hubspot: { … } }`. HubSpot remains the only supported provider. The feature is off by default; deployments that never enabled it are unaffected.

The new `crm.hubspot.formUsernameProperty` sends the requested username to a form property and clears it when retention cleanup retains the contact.

CI now renders the chart against values from every release back to 0.13.0 and runs end-to-end upgrade tests from 0.17.0 and 0.18.0.

#### Chart nil-safety on upgrade (#120)

An upgrade that reused a previous release's values verbatim with `accessRequest.crm.enabled: true` but no `crm` block failed to render. An absent `crm` block now correctly means the copy is disabled.

### Internal

- e2e retention test now waits (bounded, 60 s) for both deletion audit records before comparing their order, preventing a race with the collector's batched file writes (#118).
- All e2e audit-record checks use a bounded wait, eliminating a class of timing-dependent failures (#119).


## 0.11.0 — 2026-12-15

## 0.11.0

### AccessRequest: reject reason

Deciders can now set an optional `spec.rejectReason` (plain text, max 500 characters) when rejecting a request. The value is visible in the portal and copied to `status.rejectReason`. The validating policy refuses it on creates, on any decision other than Rejected, from non-deciders, and as a change without a simultaneous decision change. No rejection email is sent.

### AccessRequest: confirmation resend

`POST /request-access/api/v1/resend` lets a requester ask for another confirmation mail on a pending submission. A resend writes a second token slot (`status.nextTokenHash` / `nextExpiresAt`) rather than replacing the existing link, so a failed resend mail or a stranger's resend request cannot kill the link already in the requester's inbox. The first use of either live link promotes or clears the other. Rate limits are enforced per client, per address, and per request; the interval and budget are persisted on the resource.

`GET /request-access/api/v1/config` now includes `confirmation.ttl` so public pages can display link lifetime.

`accessRequest.intake.resendEnabled` (default `true`) retracts the resend route (404) and makes the controller drop resend tickets when set to `false`.

### AccessRequest: Conflict retry

A conflicting-username re-check now uses bounded exponential backoff with jitter (`accessRequest.conflictRetry`). Progress is visible in `status.conflict`. When retries are exhausted the Ready reason becomes `ConflictRetriesExhausted` and one Warning event is emitted; the regular poll still resolves a freed name.

### UserLifecycle: foreground binding deletion

The Deprovisioned phase now deletes RoleBindings and ClusterRoleBindings with `propagationPolicy: Foreground`, so the phase is not completed until all objects that name a binding as owner with `blockOwnerDeletion` are gone. Remaining bindings continue to appear in `status.remainingGrants`. New status field `pendingDependentDeletions` lists what is waiting; a binding that waits longer than `controller.foregroundDeletionWarnAfter` (default `10m`) gets one Warning event.

### UserLifecycle: bounded label selection

The `identity.krateo.io/user` label is now matched with `in (plain, bounded)`, where the bounded form is `usernames.Bounded(username, 56)` (requires **plumbing v1.58.0** or later). Objects carrying the hashed form are deleted only when their `identity.krateo.io/username` annotation matches the exact username; mismatches are skipped, counted in `status.skippedForeignMatches`, and warned about once. `UsernameNotLabelSafe` now fires only when neither form is a valid label value.

### Chart fix: `networkPolicy.extraFrom` schema

`intake.networkPolicy.extraFrom` items were an open object; typos (e.g. `podselector`) passed Helm validation and were refused by the API server. The schema now follows `networking.k8s.io/v1 NetworkPolicyPeer` and rejects unknown fields at every level. Valid rendered NetworkPolicies are unchanged.


## 0.10.0 — 2026-12-14

## 0.10.0

### Decider RBAC expansion for Access Requests page redesign

Deciders now have read access to the resources required by the redesigned Access Requests page:

- **Descriptions, Alerts, Inputs, Segmenteds** — readable by deciders regardless of whether `agentClientRequests.enabled` is set. Previously, `inputs` access was conditional on that flag.
- **Tabs** — access remains conditional on `agentClientRequests.enabled` (no change).

### Decider delete permission — Rejected requests only

Deciders can now delete `AccessRequest` resources, subject to a narrowed policy:

- Delete is permitted only on **Rejected** requests.
- Deleting a **Pending** request is refused — doing so would constitute a silent rejection that bypasses the decided-by audit trail.
- Deleting an **Approved** request is refused — it would erase the approval record and free the one-request-per-email guard.
- The DELETE rule is on `accessrequests` only; `agentclientrequests` are unaffected.
- ServiceAccounts remain outside the `isDecider` check.

The `NamespacedValidatingPolicy` for decided-by validation is extended to handle `DELETE` operations when deciders are configured.


## 0.7.4 — 2026-12-07

## 0.7.4

### AgentClientRequest: revocation support (Approved → Revoked)

A new `Revoked` decision value is available on `spec.decision`. An `Enabled` agent client can now be revoked by a decider; the controller sets the underlying KOG CR's `enabled=false`, confirms the change, and moves the phase to `Revoked`. A CR that is manually re-enabled in Keycloak while `Revoked` is disabled again on the next reconcile.

- `decidedBy`/`decidedAt` are preserved from the original approval; `revokedBy`/`revokedAt` record who revoked and when.
- `Revoked` is a terminal phase — no further transitions are allowed.

### Policy: full decision transition table

The admission policy previously only enforced "a decision is final", which inadvertently allowed `Pending → Revoked` (the CRD was the only guard). The policy now explicitly permits only `Pending → Approved`, `Pending → Rejected`, and `Approved → Revoked`, closing that gap.

### Files changed

`apis/agentclientrequest/v1alpha1/types.go`, `crds/`, chart templates, controller, and e2e test script.


## 0.7.3 — 2026-12-07

## 0.7.3

### Bug fixes

- **agentclientrequest start gate is now safe to retry after a partial start.** Previously, if `startControllers` registered the `agentclientrequest` controller but then failed on a subsequent step (adding the cache or the filer to the manager), a retry attempt would try to register the same controller name again — which controller-runtime refuses. This left the filer permanently unstarted. The startup sequence is now structured so that each completed step (cache creation, controller registration, cache addition) is recorded and skipped on retry, and the cache is created before the non-repeatable registration step. (#73, fixes #72)


## 0.7.2 — 2026-12-07

## 0.7.2

### Breaking

The Helm chart now verifies that the `keycloakclientenablements.keycloak.ogen.krateo.io` CRD (v1) is served before rendering. Installs that do not have the KOG CRD present will fail at render time unless `agentClientRequests.kog.crdVerified=true` is set in values. Set that flag for clusterless or test environments where the CRD is intentionally absent.

### Changes

**agentclientrequests controller — KOG CRD handling reworked** (`#68`)

Previously the manager could block or become unstable while waiting for the `KeycloakClientEnablement` kind to become available. The kind is no longer registered in the manager's `ByObject` cache or `Owns()` at startup. Instead, a leader-only gate polls the RESTMapper every 30 s; on each miss it logs an `ERROR` and retries. Once the CRD is served, the gate adds the namespaced cache, the controller, and the filer to the running manager. This means the manager starts cleanly regardless of whether the KOG CRD is installed, and recovers automatically when it appears.

**CI: release-notes workflow can be re-triggered with announce** (`#67`)

`workflow_dispatch` now accepts an `announce` input, allowing a manual re-run to publish the announcement for a release whose initial notes generation failed. No operator action required.


## 0.7.1 — 2026-12-07

## 0.7.1

### Changes

- **Deciders Role now covers Tabs and Inputs widgets**: the `deciders` ClusterRole has been extended to grant `get`/`list`/`watch` on `tabs` and `inputs` resources in the same widgets rule as other widget kinds. This is required because the access-requests page includes Tabs and Inputs widgets when agent clients are enabled, and without these permissions deciders could not read those resources.

Helm chart templates and RBAC tests updated accordingly; no manual steps required on upgrade.


## 0.7.0 — 2026-12-07

## 0.7.0

### New: AgentClientRequest

A new `AgentClientRequest` custom resource and controller let a decider approve or reject self-registered MCP (agent) clients before they are enabled in Keycloak.

**How it works:**

- One `AgentClientRequest` is created per anonymous, never-touched client registration, identified via the `AgentRegistrationCleanup` predicate (shared as `idp.Snapshot`).
- The request goes through the same approval flow as `AccessRequest` — Kyverno decided-by stamp, `accessRequest.deciders`.
- Approval enables the client via a `KeycloakClientEnablement` CR; this requires **keycloak-config-kog >= 0.17.0**.
- The controller holds `Phase: Observing` until client details are mirrored from the IDP; the policy refuses a decision before that point.
- Clients that are never enabled are tracked via `status.cleanupCandidate` on the request object itself, replacing a previously separate object for that set.
- `clientName` is capped in length and stored as plain text.

**CRD chart updated:** `identity-lifecycle-crds` now ships 7 CRDs, with `agentclientrequests` added. Upgrade the CRD chart before deploying this release.

**Helm values:** new fields under `agentClientRequest` in `values.yaml` / `values.schema.json` control the new controller; see the updated chart for details.

### Fixes

- E2E test helper `http_of` now reads kubectl's structured `-v=6` output (`verb="…" … status="NNN"`). The old `PATCH url code` format was dropped in kubectl 1.36, causing every HTTP status read to return empty and approve/reject checks to fail silently.


## 0.6.5 — 2026-12-07

## 0.6.5

### Chart

- **Deciders can now read the access-requests portal page.** The `identity-lifecycle-deciders` Role gains `get/list/watch` on the page's widget resources (`flexes`, `pageheaders`, `cards`, `tables`, `paragraphs`, `buttons`) and `get` on `restactions` in the requests' namespace. `accessRequest.deciders` remains the single source of truth for who decides and who sees the page — the portal page chart creates no RBAC of its own.

### Tests

- E2E suite extended with audience and delegation-chain coverage: the bridge's `/delegate` calls now require an explicit audience (`krateo-agent-gateway.krateo-system`); passing `audience=agentiko` returns `400 InvalidTarget`. Chaining tests verify `SubjectAudienceNotAllowed` when a bridge re-offers a delegated token as a subject, `DelegationTooDeep` at depth 1, and correct exchange at depth 2. The tenant policy wait is now bounded and reports status on timeout. Test inputs (`BRIDGE_RENDERED`, `AUTHN_VERSION`, `TENANT_POLICY`, etc.) are documented in the script header.
- E2E retry logic tightened: `/delegate` polling now stops at the first non-`403 NoMapping` answer; prior code could overwrite a successfully issued token by retrying past a real response.
- E2E aligned with the `0.6.4` chart default: `accessRequest.deciders.groups` defaults to `[admins]`, so the explicit override is dropped. The realm baseline uses `admins` (not `platform-admins`); `allowedGroups` and the `GroupNotAllowed` arm are updated to match.


## 0.6.4 — 2026-12-07

## 0.6.4

### Bug fix

**Chart: `accessRequest.deciders` default was bound to a nonexistent group.**
Since 0.6.3 the chart renders a `Role` and `RoleBinding` from `accessRequest.deciders`. The previous default referenced `platform-admins`, which no longer exists in Krateo realm baselines (the current baseline carries `admins`, `devs`, `sre`, and `tenants`). The default is now `[admins]`. If you were relying on the old default, update your values to name a group that exists in your realm baseline.

The chart check script and README have been updated to reflect the new default. A test covering the deciders RBAC rendering was added.

### Maintenance

- `CODEOWNERS` now points to the `maintainers` team rather than three individual logins.
- `CONTRIBUTING.md` documents that releases are performed by the repository owner only.


## 0.6.3 — 2026-12-01

## 0.6.3

### Bug Fixes

- **Chart: deciders could not approve access requests.** The `decided-by` policy restricts `spec.decision` to `accessRequest.deciders`, but no RBAC was granted to those subjects. Unless deciders held `cluster-admin`, they had no permission to patch `accessrequests` resources and could not approve. The chart now renders a `Role` (get/list/watch/patch/update on `accessrequests`) and a `RoleBinding` in the requests' namespace, bound to the subjects listed in `accessRequest.deciders`. Neither object is created when the list is empty.

### Configuration

- Two new optional fields in `values.yaml` drive the deciders RBAC. If `accessRequest.deciders` was previously empty or unset, no action is required.


