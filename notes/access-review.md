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


