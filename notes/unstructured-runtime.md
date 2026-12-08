## v1.50.1 — 2026-12-08

## v1.50.1

### Bug Fixes

- **Status write stale-generation guard** (`pkg/tools/tools.go`): `PatchStatusConditions` could overwrite a newer reconcile pass's `Ready` condition with a stale one. When a conflict occurred, the retry re-merged conditions onto the freshly read object without checking whether the generation had advanced — so a `Ready` computed for generation N could land on an object already at generation N+1 while `observedGeneration` remained N+1. Every attempt (including the first) now aborts with `ErrStatusConflict` unless the live `metadata.generation` matches the generation the write was computed from, and the live `observedGeneration` has not moved beyond `max(el.generation, opts.ObservedGeneration)`. The next reconcile pass then judges the new spec cleanly. Closes #184.


