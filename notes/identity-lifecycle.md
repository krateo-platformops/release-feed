## 0.6.4 — 2026-12-07

## 0.6.4

### Bug fix

**Chart: `accessRequest.deciders` default was bound to a nonexistent group.**
Since 0.6.3 the chart renders a `Role` and `RoleBinding` from `accessRequest.deciders`. The previous default referenced `platform-admins`, which no longer exists in Krateo realm baselines (the current baseline carries `admins`, `devs`, `sre`, and `tenants`). The default is now `[admins]`. If you were relying on the old default, update your values to name a group that exists in your realm baseline.

The chart check script and README have been updated to reflect the new default. A test covering the deciders RBAC rendering was added.

### Maintenance

- `CODEOWNERS` now points to the `maintainers` team rather than three individual logins.
- `CONTRIBUTING.md` documents that releases are performed by the repository owner only.


## 0.6.3 — 2026-12-01

## 0.6.3

### Bug Fixes

- **Chart: deciders could not approve access requests.** The `decided-by` policy restricts `spec.decision` to `accessRequest.deciders`, but no RBAC was granted to those subjects. Unless deciders held `cluster-admin`, they had no permission to patch `accessrequests` resources and could not approve. The chart now renders a `Role` (get/list/watch/patch/update on `accessrequests`) and a `RoleBinding` in the requests' namespace, bound to the subjects listed in `accessRequest.deciders`. Neither object is created when the list is empty.

### Configuration

- Two new optional fields in `values.yaml` drive the deciders RBAC. If `accessRequest.deciders` was previously empty or unset, no action is required.


