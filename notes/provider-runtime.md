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


