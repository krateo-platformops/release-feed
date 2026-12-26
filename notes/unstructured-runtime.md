## v1.51.4 — 2026-12-26

### Fixes

- `Ready` status now updates immediately after create or update operations. Previously, the follow-up check had `LowPriority` and could be delayed by minutes when thousands of objects waited for periodic resync. It now runs with `NormalPriority` before periodic looks.


## v1.51.3 — 2026-12-24

When a reconcile cannot determine whether an external resource exists, the `Ready` condition now carries the same error message as the `Synced` condition. Previously, `Ready` remained `False/Creating` with an empty message, leaving users without a hint that something was in the way when observing only the `Ready` status.


## v1.50.1 — 2026-12-08

## v1.50.1

### Bug Fixes

- **Status write stale-generation guard** (`pkg/tools/tools.go`): `PatchStatusConditions` could overwrite a newer reconcile pass's `Ready` condition with a stale one. When a conflict occurred, the retry re-merged conditions onto the freshly read object without checking whether the generation had advanced — so a `Ready` computed for generation N could land on an object already at generation N+1 while `observedGeneration` remained N+1. Every attempt (including the first) now aborts with `ErrStatusConflict` unless the live `metadata.generation` matches the generation the write was computed from, and the live `observedGeneration` has not moved beyond `max(el.generation, opts.ObservedGeneration)`. The next reconcile pass then judges the new spec cleanly. Closes #184.


