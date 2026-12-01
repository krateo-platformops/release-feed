## 0.6.3 — 2026-12-01

## 0.6.3

### Bug Fixes

- **Chart: deciders could not approve access requests.** The `decided-by` policy restricts `spec.decision` to `accessRequest.deciders`, but no RBAC was granted to those subjects. Unless deciders held `cluster-admin`, they had no permission to patch `accessrequests` resources and could not approve. The chart now renders a `Role` (get/list/watch/patch/update on `accessrequests`) and a `RoleBinding` in the requests' namespace, bound to the subjects listed in `accessRequest.deciders`. Neither object is created when the list is empty.

### Configuration

- Two new optional fields in `values.yaml` drive the deciders RBAC. If `accessRequest.deciders` was previously empty or unset, no action is required.


