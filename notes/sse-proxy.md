## 1.10.0 — 2026-12-22

## Features

*   **RBAC Scoping Refinement:** When RBAC scoping is enabled, tenants now see audit records and events only from their namespace's creation time onwards (with a 5-second tolerance for clock differences) on `/audit`, `/events`, and the `/notifications` stream. Namespaces with unreadable creation times are excluded from results. Callers allowed everywhere and usage of the `X-Krateo-Event-Scope` header remain unchanged.
*   **New Configuration `NAMESPACE_SINCE`:** Adds a setting to define a custom start time for audit records and events for specific namespaces. This is useful in scenarios such as cluster restores.
    *   Default: Empty (disabled).
    *   Format: JSON object mapping namespace name to UTC time (e.g., `{"tenant-a":"2026-12-01T00:00:00Z"}`).
    *   Validation: The proxy will fail to start if an entry is malformed or specifies a time in the future.
    *   Maintenance: Entries should be removed when the corresponding namespace is deleted.


## 1.1.9 — 2026-10-14

## 1.1.9

### Performance

**Sargable poll cursor** (`main.go`): the poller previously filtered with `toUnixTimestamp(Timestamp) > N`, which wraps the indexed column in a function and forces a full table scan — 730 granules (~4.25 M rows) on every 3-second poll, consuming most of a 4-core ClickHouse instance. The cursor is now `Timestamp >= toDateTime64(N+1, 9)`, which is index-friendly and reads 1 granule while returning identical results.

**Newest-window-first `/events`** (`main.go`): the initial `/events` fetch had no time bound and always scanned the full table. It now tries a 1-hour window, then 24 hours, then falls back to unbounded, stopping at the first window that fills the requested limit. Because every row outside a window is strictly older than every row inside it, results are identical to the unbounded query. On the reference dataset this reduces the unfiltered scan from 730 granules to 4, and the filtered scan from 528 to 86.

Tests covering the new window-selection logic are added in `events_window_test.go` (212 lines).

Fixes #25.


