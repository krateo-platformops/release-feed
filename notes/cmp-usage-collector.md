## 0.16.0 — 2027-01-02

### Features

**Order Labels as Cost Tags**
The collector can now propagate order labels as tags on compute and storage records and ledger entries. Enable via `childReader.orderTags.enabled` (off by default).
*   Only keys on a published list are taken, limited to 16 per order.
*   Record IDs and quantities remain unchanged.
*   Ledger entries require showback 0.17.0 or later to display tags; older versions receive entries without tags.
*   **Operational Note:** Before rolling back with this enabled, switch it off and wait for the next reading.

**OpenStack Condition Events**
Events ending a condition on the OpenStack object now specify which condition is over.

### Configuration

*   Added `childReader.orderTags.enabled` to control order label propagation.


## 0.15.0 — 2027-01-01

### OpenStack Usage Records

OpenStack usage records now include the name of the blueprint instance they belong to.

Servers, volumes, snapshots, and floating IPs can optionally generate individual records with their own tags. The project's sum remains unchanged. This feature is off by default.


## 0.14.2 — 2026-12-29

## Changes

*   **Usage Figure Transparency:** Compute rows billed by use now indicate when figures were missing. The `basis` field reports `max`, `some`, or `none`. Quantities, amounts, and record IDs remain unchanged. `off` and `report` modes produce the same records as previous versions.
*   **Platform Program Permissions:** Read access for the platform's own programs is now managed by a single fixed ClusterRole. A RoleBinding is created in every namespace labelled `krateo.io/tenant=true`. The binding is removed when the label is removed. The policy creating the binding reads Namespaces only. Default behavior remains unchanged if no selectors are set.

## Testing

*   Verified on Kind with Kyverno 1.19.2 and 1.20.0, including upgrades from 0.14.0 and downgrades.


## 0.14.0 — 2026-12-29

## Breaking

- Billing by use is now off by default. Set `childReader.useFigures` to `on` to report or bill based on usage.

## New Features

- Platform programs on the cluster can be counted using label selectors via `childReader.platformPrograms.selectors`.
- Children that refuse the reader are reported, and pod metrics are requested again.
- Reading blueprint records can be switched off.

## Fixes

- Alerts now carry their text in the field that is shown.

## Documentation

- Clarified what compute and storage are billed on.


## 0.13.1 — 2026-12-26

## 0.13.1

### Changes

- The health loop now accepts configuration.
- Added unit tests for the health collector and main entry points.
- Updated end-to-end testing infrastructure including new workflows and Kind scripts.


## 0.13.0 — 2026-12-25

### Changes

*   Added configuration for request defaults; disabled by default.
*   Updated Helm chart values and schema to support child reader defaults.
*   Improved handling for Kubernetes kinds where a specific version is no longer served.
*   Added documentation for child reader configuration.

### Tests

*   E2E tests now wait for Kyverno to be ready before applying policies.


## 0.12.0 — 2026-12-25

## Features

*   **ClickHouse TLS:** Optional TLS support for ClickHouse connections is now available. Configuration includes CA bundle and server name via Helm values. TLS is disabled by default.
*   **Recording Logic:** The collector now emits one record per window and composition. Known state is preserved when processing partial answers.

## Documentation

*   Updated configuration and child-reader documentation.


## 0.11.5 — 2026-12-23

### Fixes

- **Ledger:** Corrected an issue where changed rows incorrectly reused the start timestamp of an open revision.

### Maintenance

- Bumped `krateo-platformops/.github` workflows and actions (`security.yml`, `lint-docs.yaml`, `chart-push`) from 3.10.2 to 3.10.8.
- Updated release notes generation workflow to use OVHcloud AI Endpoints.


## 0.11.4 — 2026-12-21

## 0.11.4

### Bug fixes

**Rolling showback and cmp-usage-collector together no longer causes a crash loop.**
Previously, the child-reader and sandbox-meter exited immediately when showback had not yet
announced its capabilities (`usagePieces`, `usagePieceEpoch`, `usageSamples`). This caused
the pod to restart repeatedly until showback was fully ready. Both components now remain up
(but not ready), post nothing, and retry with a bounded jittered backoff. A single log line
is emitted when waiting begins and another when the wait ends. The capability check runs
before the sampling Lease is requested. For the OpenStack collector only the sample loop and
readiness probe wait. A showback that cannot be queried at all is still abandoned after 30 s
and logged as an error.

**`showback.url` left unset in `values.yaml` now fails at install time with a clear error.**
The chart previously shipped `showback.url: ""`, which passed schema validation (the field
was `required` but an empty string satisfies that) and failed later during template
rendering. The default has been removed so the JSON schema rejects an empty or absent value
immediately, naming the key. An explicit empty value is still rejected by the template.

### What changed

- New `internal/capwait` package implements the capability-wait loop with tests.
- `internal/collector/samples.go` gates sample collection behind capability availability.
- Helm templates for `child-reader` and `host-meter` updated; new Helm unit tests cover the
  `showback.url` schema rejection.
- `cmd/host-meter/main.go` refactored alongside the wait-loop changes; test coverage
  expanded.


## 0.8.1 — 2026-12-15

## 0.8.1

### Bug fixes

- **CRD admission: installer-shaped CRs are now accepted.** The root `required` constraint in `values.schema.json` caused the Helm chart to reject a valid CR that contained only the `collector`, `hostMeter`, `childReader`, and `showback.url` fields. Because Helm merges `values.yaml` before schema validation, the constraint provided no real protection at render time. It has been removed.

- **At-least-one-enabled validation moved to a Helm unittest check.** A CEL rule on the root was intended to enforce that at least one component is enabled, but the CRD generator silently drops root-level `x-kubernetes-validations` when the root also carries a conditional `allOf`. That ineffective rule has been removed; the minimal-installer admission case and the planted control remain in the test suite.

### Testing

- Added a Helm unittest case covering the minimal installer CR (`installer-minimal_test.yaml`).
- Extended `hack/crdgen-live.sh` with admission smoke-test cases for the patched schema.
- Added planted controls to `hack/crdgen/cases.py` to catch regressions in root-required behaviour.
- CI (`test.yaml`) now runs the `crdgen-live` admission checks.


