## 0.1.3 — 2026-12-01

### 0.1.3 — Initial public release

First public release of `krateo-oas-gitops`, an in-cluster GitOps pull reconciler that closes the Krateo API-Builder "merge PR → live kind" loop without out-of-band `kubectl apply`.

#### What it does

Every `INTERVAL_SECONDS` (default: 60 s) the reconciler:

1. Lists `apis/<kind>/` directories in `OAS_REPO@OAS_BRANCH` (default: `krateo-platformops/oas@main`).
2. Fetches each kind's `restdefinition.yaml` and, for paste-case kinds, the matching `configmaps/<kind>-oas.yaml`.
3. **Server-side applies** (field manager `krateo-oas-gitops`, force) the ConfigMap first, then the RestDefinition, both stamped with management labels and pinned to `TARGET_NAMESPACE`.
4. **Prunes** (when `PRUNE=true`, the default) any managed RestDefinition or ConfigMap whose kind no longer appears in the repo — effectively retracting a kind when its `apis/<kind>/` directory is removed by a merged PR.

One bad kind (bad YAML, RBAC denied, unreachable repo) never stops the others or kills the reconcile loop. All output is structured JSON on stdout.

#### Prune safety guard

A transient GitHub 404 and a legitimately empty repo both return an empty kind list; they are indistinguishable. To prevent a network blip from deleting every managed object, **prune is skipped whenever `list_kinds()` returns zero results**. A real "last kind removed" lingers one cycle (harmless); a transient failure cannot nuke the estate.

#### Required cluster-side setup

Create a Secret named `github-api-oas` (key: `token`) in the release namespace containing a read-only GitHub PAT scoped to `OAS_REPO` before deploying:

```
kubectl create secret generic github-api-oas --from-literal=token=<pat>
```

Without this Secret the reconciler starts but all repo fetches will 404 (logged as `warn.no_token`).

#### Deployment

Shipped as a Krateo installer component; **do not install via `helm install`**. The installer CDC generates a `KrateoOasGitops` CRD from `chart/values.schema.json` and wires deployment through `component-pins.yaml`.

#### Configuration

| Variable | Default | Purpose |
|---|---|---|
| `OAS_REPO` | `krateo-platformops/oas` | Repo holding merged RestDefinitions |
| `OAS_BRANCH` | `main` | Branch to read from |
| `TARGET_NAMESPACE` | `krateo-system` | Namespace resources are applied to |
| `INTERVAL_SECONDS` | `60` | Poll interval |
| `PRUNE` | `true` | Delete retracted kinds |
| `GITHUB_API` | `https://api.github.com` | Override for GitHub Enterprise |


