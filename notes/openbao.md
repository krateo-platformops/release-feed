## 0.3.1 — 2027-01-02

### Changes

*   **Store Isolation:** Deletion rules, request policies, sign-in bindings, and Roles are now named using namespace, release, and a short hash. Multiple stores with the same release name can now run in different namespaces with isolated rules. Upgrading from 0.2.1 ensures exactly one set of these objects remains.
*   **Backup Status:** The status line and status ConfigMap now report the time of the last successful backup.
*   **Alerts:** New alerts trigger if a backup is overdue or before the KMIP client certificate expires.
*   **Backup Configuration:**
    *   Backup login credentials can be copied from another namespace.
    *   Backup region can be set.
    *   An admission policy can now preserve the store's volume claims.
*   **Defaults:** All new options are disabled by default.


## 0.3.0 — 2027-01-01

### Breaking

*   With `unseal.mode shamir`, every server must be unsealed by hand before the next one restarts. Read "Before you upgrade" in CHANGELOG.md before upgrading.

### Changes

*   **Readiness:** Sealed servers are no longer `Ready`. Rolling updates stop at the first server that does not open. PodDisruptionBudget protects open servers and allows sealed eviction.
*   **Self-Initialization:** Added `selfInit` for key store self-initialisation (off by default). Pod 0 asks peers only while it could initialise.
*   **Status Job:** Outputs one JSON line at every run. Optional Alerts added.
*   **Helm Test:** Works with an audience set.


## 0.2.1 — 2026-12-23

### Breaking

*   **Consumer Network Policies:** `consumers[].podLabels` now requires at least one label. Network policies restrict access on port 8200 to matching pods only, rather than the entire namespace. Namespaces mixing labelled and unlabelled consumers are refused at render.
*   **OIDC Audience:** Audience claims now apply to consumer roles only. The chart's internal roles use the default token. Existing installations configuring OIDC audience must update their values to prevent reconciliation issues.

### Changes

*   **ECDSA Support:** `transit.keys[].type` now accepts `ecdsa-p256` and `ecdsa-p384` for sign and verify consumers.
*   **Break-Glass Access:** Added `listener.unauthedGenerateRoot` (default `false`) to enable generating a root token from recovery parts.
*   **Unseal Prefixes:** `unseal.custom.secretFiles[].prefix` now supports `file://` for seals requiring a URL (static seal).
*   **Auto-Unseal Fix:** Resolved a post-install reconcile hang affecting auto-unseal installations.
*   **Validation:** Added schema validation and mutation proofs for consumer configurations and signing keys.


## 0.2.0 — 2026-12-22

## Features

- **KMIP CSR Unseal:** You can now generate the KMIP client key inside the cluster using a CertificateSigningRequest (CSR). The private key is created in a memory volume and stored in a Secret, while the public certificate is stored in a separate ConfigMap. This workflow ensures the private key is never printed or read from existing Secrets.
- **NetworkPolicy API Server Egress:** NetworkPolicy templates now support an `apiServer` mode, allowing you to configure how egress traffic reaches the Kubernetes API.

## Fixes

- Installation scripts no longer fail on reruns when Secrets already exist.
- Certificate patching during installation now uses raw API requests to prevent permission errors with restricted ServiceAccounts.
- Admission policy names exceeding 63 characters are now correctly validated and refused.
- E2E tests now correctly handle `kubectl` output messages for existing resources.

## Dependencies

- The snapshot agent and KMS plugin images are now pinned by digest.


## 0.1.0 — 2026-12-21

## 0.1.0 — first release

Helm chart for deploying OpenBao as a Raft HA cluster on Kubernetes, with declarative unseal, transit key management, and consumer policy provisioning.

### Unseal modes

- **shamir** — init and unseal driven by the chart; shares are distributed to waiting followers after the leader unseals. A periodic CronJob re-reconciles a Shamir cluster after operators unseal it manually. The root token is published as PGP ciphertext.
- **kmip** — OpenBao's built-in KMIP seal; client certificate and private key supplied via Secret reference. Certificate expiry is published to a status ConfigMap (days remaining, `notAfter`); the status Job fails when fewer than `unseal.kmip.clientCertificate.warnDays` days remain.
- **custom** — generic seal with plain settings, Secret-sourced files or env vars, and an optional plugin. Settings that look like credentials or key material are rejected.

Provider modes (AWS, GCP, Azure) and S3 backup refuse an empty credential reference unless `ambientIdentity` is set explicitly or a workload-identity value is provided. This prevents accidental unauthenticated calls.

### Transit key management

Declarative transit keys with consumer policies. Notable defaults:

- `transit.disableUpsert` defaults to **true** — `disable_upsert` is set on `transit/config/keys` at reconcile time, so `encrypt` will not silently re-create a deleted key. Set to `false` to restore the OpenBao default.
- `consumers[].policy.listKeys` is **opt-in** — consumers do not get `list` on `transit/keys` unless explicitly enabled.

### KV v2 (opt-in)

An optional KV v2 mount (`kv`) can be enabled. Consumer KV policies (`consumers[].policy.kv`) accept exact paths only; globs and `..` are rejected by the schema. Capabilities are limited to create/read/update on `data/<path>` and read on `metadata/<path>`.

### Network policy

`networkPolicy.egress` is **off by default**. Enable it to allow egress to external endpoints; the KMIP seal endpoint port is included automatically when KMIP is active.

### Other

- A missing reconciler capability fails with an explicit message describing the fix; the chart never self-widens a policy.
- CA distribution to consumer namespaces is handled by the chart.
- kind-based e2e suite covers Shamir HA, KMIP auto-unseal, certificate rotation, KV, and consumer policies.
- Third-party images pinned by digest; CI actions bumped to current stable.


