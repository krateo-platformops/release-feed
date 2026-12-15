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


