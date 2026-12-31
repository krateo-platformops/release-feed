## v1.38.2 — 2026-12-31

Updates OpenTelemetry modules and OTLP exporters from 1.47.0 to 1.48.0.


## v1.38.1 — 2026-12-31

### Bug Fixes

*   Fixed an issue where `RemoveFinalizer` was not called during cleanup of deleted objects carrying credential records if the runtime's finalizer was missing. Provider cleanup logic now executes correctly in this scenario.


## v1.38.0 — 2026-12-26

### Features

*   `controller.Options` now includes `MinErrorRetryInterval` and `MaxErrorRetryInterval`. These options configure the wait time after an error. If unset, the wait remains between 1s and 60s.

### Dependencies

*   Updated `plumbing` to v1.153.0.


## v1.37.0 — 2026-12-25

### Error Handling and Observability

Error messages are now uniform across conditions, events, logs, spans, error hooks, and returned errors. Kubernetes API errors display their code and reason; other errors show the Go type of the innermost error. Programmatic error handling using `errors.Is`, `errors.As`, and Kubernetes predicates works as before.

*   Added `reconciler.WithErrorTexts` configuration option.
*   Added a log line and metric for unrecognized errors.
*   `resource.IsAPIError` and `resource.IsMissingReference` now see through error wrappers.
*   `plumbing` dependency updated to `v1.150.0`.


## v1.36.0 — 2026-12-24

### Breaking

- RBAC roles must now grant `get`, `list`, `watch`, and `update` permissions on every kind. The reconciler now reads the stored object before writing to ensure fields unknown to the controller's Go type are preserved.

### Bug Fixes

- Prevented accidental deletion of fields unknown to the controller's Go type during writes. Previously, updating metadata could send the entire typed object, causing unknown fields to be deleted or the API server to refuse the write. Reconciler, finalizer, and status writes now send only changed fields merged with the stored object.

### Dependencies

- Updated Go toolchain to 1.26.12 and `golang.org/x/net` to v0.64.0 (fixes GO-2026-7051 and GO-2026-7052). The `go` line remains at 1.26.0.
- Updated `plumbing` to v1.149.0 (no runtime change).


## v1.35.0 — 2026-12-23

### Bug Fixes

*   Fixed a defect where `UpdateCriticalAnnotations` could write onto a different object sharing the same name during credential-use re-reads. The reconciliation pass now terminates when another object matches the name.

### Improvements

*   API descriptions for `SecretKeySelector` and `ConfigMapKeySelector` now specify the name and namespace of the referenced Secret or ConfigMap to clarify configuration requirements.


## v1.28.0 — 2026-12-02

## v1.28.0 — 2026-12-02

### Finalizer name migration

The reconciler now writes the qualified finalizer name `managedresource.krateo.io/finalizer` as the canonical form. On a live reconcile pass it replaces the old name `finalizer.managedresource.krateo.io` in-place, in a single `Update` that leaves all other fields unchanged. A deleting object is never touched by this swap. Removal continues to strip both names, so old and new controllers remain interoperable during a rollout.

**Prerequisite:** consumers must be on v1.27.0 or later (which added recognition of the qualified name) before upgrading to v1.28.0, so the swap does not cause a reconcile loop on a mixed cluster.

### What changed

- `pkg/reconciler/reconciler.go` — live pass writes `managedresource.krateo.io/finalizer`; swaps the old name for the new one when both or only the old one is present.
- `pkg/resource/api.go` — migration helper that performs the in-place swap as a single `Update`.
- Tests extended to cover the swap's status-write conflict path and the management-policy lookup table under the old finalizer name.
- `docs/design-qualified-finalizer.md` added with design rationale; `docs/log.md` updated.


