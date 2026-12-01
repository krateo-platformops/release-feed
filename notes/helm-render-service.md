## 0.5.0 — 2026-09-30

## 0.5.0

### Breaking

- **Helm chart renamed to `blueprint-render-service`** and now publishes to `oci://ghcr.io/krateo-platformops/charts/blueprint-render-service`. Any CI pipeline or `helm install` referencing the old chart name must be updated.
- **Snowplow Endpoint Secret default renamed** from the previous name to `blueprint-render-endpoint`. Installations using the default secret name must update references accordingly.

The Go module, binary, and container image names are unchanged.

### Changed

- Updated chart templates, values schema, README, and all documentation to reflect the new `blueprint-render-service` chart name.
- Example manifests updated to reference the renamed chart and secret.


## 0.4.0 — 2026-09-28

## 0.4.0

### Lookup stubs for preview rendering

`/render` now accepts a `lookupStubs` field — a list of objects matched by `apiVersion`, `kind`, and optionally `name` and `namespace`. When stubs are provided, template lookups that would normally require a live cluster are answered from those stubs instead of returning empty. The response reports every distinct lookup the chart performed and whether a stub satisfied it.

This lets callers preview charts whose templates are gated on the existence of other objects (e.g. a Secret or ConfigMap that must already be present) without a cluster. Requests that omit `lookupStubs` are unchanged.

See `docs/api.md` for the updated request schema.

### CI: preflight reference checks

A new workflow (`preflight-refs.yaml`) resolves every chart and image reference in a PR against the configured registry, failing the build if any reference cannot be resolved. The check runs on pull requests via `hack/preflight-refs.py`.

### CI: release notes generation

Added the org-wide reusable release-notes workflow trigger (`release-notes.yaml`), consistent with the fleet-wide rollout.


