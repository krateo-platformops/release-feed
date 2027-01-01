## 0.2.15 — 2027-01-01

## Breaking

- Upgrade `access-review-crds` before applying this release.

## Changes

- **Revoked Grant Verification:** The controller now verifies revoked subjects against the apiserver before writing the report. Grants still present are reported as `StillGranted`; those unreadable within an hour are `NotConfirmed`. Revoked rights that are re-granted are listed in the status for 30 days after the campaign closes.
- **Deletion Performance:** Access review deletion completes faster when the receiver is temporarily unavailable. In tested scenarios, deletion took 30 to 33 seconds instead of 171 to 179 seconds.
- **Reconciliation Rate:** `maxReconcileRate` now bounds the passes started per second across all campaigns.

## Dependencies

- OpenTelemetry modules updated to 1.48.0.
- grpc-gateway updated to 2.34.0.
- Shared workflows updated to 3.20.0.


## 0.2.14 — 2026-12-30

### Breaking

*   Upgrade the `access-review-crds` Helm chart before upgrading the controller. This release introduces the new `AccessReviewAudit` CRD required for operation.

### Changes

*   **Audit Persistence:** The controller now stores each audit record in an `AccessReviewAudit` object before sending it. Records persist across controller restarts, and external endpoint availability no longer blocks review progress.
*   **Campaign Deletion:** Deleting a campaign now waits until its audit records are accepted.
*   **Access Removal:** If an audit step cannot be stored, access removal proceeds after a fixed timeout.
*   **Observability:** Added `status.audit` to the campaign resource and new metrics tracking audit counts.
*   **Duplicate Records:** Receivers may receive audit records twice with the same `krateo.audit.request_id`.

### Verification

*   New end-to-end scripts added (`hack/e2e-audit-object.sh`, `hack/e2e-stop.sh`, `hack/e2e-kind.sh`) verify audit object handling, controller shutdown behaviors, and kind cluster integration.


## 0.2.13 — 2026-12-29

## Campaign Isolation and Decision Handling

Reviews now strictly associate snapshots and reports with their specific campaign using the `accessreview.krateo.io/campaign-uid` annotation. ConfigMaps written by earlier versions without this annotation belong to the campaign unless they are older than it.

### Behavior Changes

*   **Review Start Conditions:** A review will not start if its name belongs to a kept snapshot or report of another campaign. It also will not start while older decisions under its name exist.
*   **Status Feedback:** If a review is blocked due to name conflicts, `status.blockedReason` indicates that a new review should be started with another name.
*   **Decision Counting:** Decisions are counted only if created after their campaign (the same second counts). Reviews list older decisions in `status.ignoredDecisions`.
*   **Portal Updates:** The portal page and list views now filter older decisions and display blocked reviews accordingly.

No changes were made to custom resource definitions, permissions, or values.


## 0.2.12 — 2026-12-29

## Controller Reliability and Audit Logging
*   Audit records buffered during operation are now sent when the controller stops, preventing data loss during restarts or lease loss (#44).
*   The Helm chart sets the pod termination grace period to 30 seconds to allow the shutdown sequence to complete (#44).
*   Audit records now include the controller version in the `service.version` field (#44).
*   Running the controller with `--version` prints the current version (#44).
*   Documentation updated to describe record delivery batching, retries, and shutdown limits (#44).

## Portal and Status Corrections
*   `status.revoked` now accurately counts only revocations currently in effect (#43).
*   The portal interface highlights reviews requiring human action (#43).
*   Review phase labels in the portal display "In review" instead of previous internal states (#42).

## Testing
*   New end-to-end tests verify audit record delivery during pod deletion and lease takeover scenarios (#44).
*   End-to-end scripts now write decisions as the reviewer to improve test coverage (#41).


## 0.2.11 — 2026-12-25

## Changes

- Every text element on the Access reviews page now has a translation key.
- Documentation describes the campaign report plainly.
- Internal auditing logic now uses `audit.ControllerActor` instead of a local copy.
- Updated dependencies.


## 0.2.10 — 2026-12-24

## 0.2.10

*   Review decisions are now recorded individually during audit campaigns.
*   Updated `audit` dependency to `v0.30.0`.
*   Added tests for audit decision logic and campaign environment interactions.


## 0.2.9 — 2026-12-23

### Breaking

- Audit records are now enabled by default via typed Helm values (`otel.auditLogs`, `otel.endpoint`, `otel.tracing`).

### Changes

- Reviews close immediately after their deadline passes instead of waiting for the next poll interval.
- Approval dialog titles now match the action button ("Approve" instead of "Keep").
- Revocation records reference the specific `AccessReviewDecision` causing them.
- Decision dialogs display the person, role, and scope (namespace or cluster-wide) being reviewed.
- Admission refusal messages describe the invalid field and reason instead of echoing user-provided values.
- OpenTelemetry export errors are logged at most once every ten minutes to reduce noise.
- CI preflight checks use the shared reference check workflow (3.13.0).
- Bump `krateo-platformops/.github` actions and workflows to 3.10.8.


## 0.2.8 — 2026-12-22

### Features

*   **Report Download:** Closed campaign reports are now available as a real download. The report text renders as a Markdown widget with `plain: true`, enabling Copy and Download (.json) actions. The downloaded file hashes to the checksum displayed on the page.
*   **Compatibility Fallback:** The chart now looks up the Markdown CRD during rendering. If the CRD is absent, lacks the `plain` field, or cannot be queried (offline render), the portal displays a fenced form without the Download option and indicates the limitation.

### Tests and Documentation

*   Helm templates now render with `--dry-run=server` to enable CRD lookup.
*   Added end-to-end scripts for validating the report form under core-provider.
*   README updated to clarify that the form aligns with the portal's CRD automatically, effective at the next Helm upgrade.


## 0.2.7 — 2026-12-22

## Campaign Report Size Limits

The controller now prevents reviews where the evidence report would exceed Kubernetes ConfigMap size limits (1 MiB).

- Campaigns that would exceed the limit are blocked before review starts (`status.blockedReason`), with instructions to split the scope by namespace or subject.
- Running campaigns that exceed the limit during execution stop safely without losing snapshot data or decisions.
- Revocations are applied before report generation, ensuring access is removed even if the report cannot be written.
- Comments on grants are limited to 256 characters.

Previously, campaigns that could not write their report due to size limits would retry indefinitely without explanation.

## Closed Campaign Reports

The detail page for closed campaigns now displays the final evidence report and a comprehensive outcome table. Pending lists are replaced by final decisions (approved, revoked, or undecided).

- A warning appears if revocations could not be applied automatically.
- Reports include a SHA256 checksum and a `kubectl` command to verify integrity against the stored ConfigMap.
- Reports are displayed in code blocks to preserve formatting and checksum validity; direct downloads are disabled.
- The reader Role includes permissions for the new alert, collapse, and markdown widgets used in the report view.

## Maintenance

- Third-party images bumped to latest stable versions pinned by digest.


