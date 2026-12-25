## 0.18.0 — 2026-12-25

### Fixes

- When `enableUpdate` is false and a pushed commit is missing from the target branch, the status now sets `Ready=False` with reason `BlockedUntilSpecChange` instead of `Unavailable`. Waits fail immediately instead of holding until timeout.

### Dependencies

- Updated Go toolchain to 1.26.12, golang.org/x modules to 0.64.0, OpenTelemetry to 1.47.0, and testify to 1.12.1.


