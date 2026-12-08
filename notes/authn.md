## 0.63.0 — 2026-12-08

## 0.63.0

### OIDC: new `spec.listed` field on OIDCConfig

`OIDCConfig` gains a `spec.listed` boolean (CRD default `true`; a missing field reads as `true`). Set it to `false` to hide a config from the `GET /strategies` discovery endpoint and its step-up advertisement, while keeping `/oidc/login` and `/oidc/stepup` fully functional for that config by name. This is not a security control — it only affects discoverability.

### CI: hardened retracted-versions validator

The validator that guards `retracted-versions.yaml` now:

- rejects a `use` value that matches a retracted version
- rejects duplicate entries in `versions`
- rejects blank or non-bare version strings (`v0.1.0` and `1.2.3-rc1` are invalid; `0.1.0` is correct)
- reads chart names from `Chart.yaml` rather than assuming them
- emits targeted error messages: a value YAML parsed as a number or bool is told to quote it; a tag in the wrong format is shown the expected bare `X.Y.Z` shape

File format is unchanged.


