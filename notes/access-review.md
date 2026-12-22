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


