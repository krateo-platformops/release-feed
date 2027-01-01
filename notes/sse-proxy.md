## 1.13.1 — 2027-01-01

### Fixes

- Corrected `GET /events` to compare time bounds on both `Timestamp` and `TimestampTime` columns. This prevents log entries from being skipped when `otel_logs` is partitioned or ordered by either column.


## 1.13.0 — 2027-01-01

## 1.13.0

## Features

- Added optional sign-in validation for `/events`, `/audit`, `/openapi.json`, and notification streams via `SIGN_IN_CHECK_URL`. Disabled by default.
- Validation requires Snowplow 1.12.106 or later to set the check address correctly.
- Returns 401 for session end or missing credentials; 503 for blocked users or unavailable keys.
- Check results cached for 5 seconds (up to 30 seconds during upstream unavailability); 20,000 token limit.
- Streams close if sign-in ends, user is blocked, or one minute after last valid check.
- New config: `SIGN_IN_CHECK_CLEAR_HEADER`, `SIGN_IN_CHECK_ENDING_CAUSES`.
- `Retry-After` header exposed cross-origin on all routes.


## 1.12.1 — 2026-12-28

### Breaking

- Tokens containing an audience (`aud`) claim are now validated. The audience must name this proxy. Tokens without an audience claim are accepted as before.

### Features

- The `GET /audit` endpoint response now includes the current names of the outcome and the object.


## 1.12.0 — 2026-12-26

## New Features

The `GET /events` endpoint now accepts two optional query parameters:

*   `reason`: Filters for events with exactly this reason. Must be at most 128 bytes of UTF-8 without control characters; invalid values return `400`.
*   `involved_object_uid`: Filters for events about the object with this UUID. Invalid UUIDs return `400`.

Filters apply before the 200-row limit and combine with `composition_id`, `window`, and `limit`. Namespace access rules remain unchanged.

**Note:** Events about a Node often carry the Node's name instead of a UID. These cannot be queried using `involved_object_uid`.

Documentation updated in `README.md`, `docs/api.md`, and `docs/log.md`.


## 1.11.2 — 2026-12-26

## 1.11.2

### Fixed
*   Events stored late now reach the live stream via `GET /notifications`. Previously, rows stored seconds after newer ones due to batching were not always sent in order.

### Client Behavior
*   **Ordering:** An event can be up to 30 seconds older than the one before it. Clients displaying lists by time should sort them.
*   **Duplicates:** No event is sent twice while the same pod runs. After a restart, the new pod starts at most 30 seconds back.
*   **Deduplication:** The same notification stored twice is sent once. Repetitions of an event (different uid, resource version, or count) remain separate events.
*   **Polling:** Polls read the 30 seconds before the newest sent event again and send what has not been sent yet. One poll sends at most 500 events; excess events in the window follow in subsequent polls.

No setting, route, or permission changes.


## 1.11.1 — 2026-12-24

## 1.11.1

### Features

*   Sign-in checks now end notification streams only for causes listed in `SIGN_IN_CHECK_ENDING_CAUSES`. Other causes are logged as warnings.
*   Added `SIGN_IN_CHECK_CLEAR_HEADER` response header to determine token validity.
*   The first ending answer for a token is final for all streams holding it.
*   This feature is disabled by default.


## 1.11.0 — 2026-12-24

### Features

Notification streams can now end automatically when a user's sign-in session expires. This feature is opt-in and disabled by default.

To enable it, set the `SIGN_IN_CHECK_URL` environment variable. When active, the proxy checks this address with the user's token when a stream opens and at intervals while it remains open.

*   If the check returns a 401 indicating the token is invalid, the stream ends and the 401 is passed through byte-for-byte.
*   If the check fails to return a clear answer, new streams receive a 503. Open streams end after the duration specified in `SIGN_IN_CHECK_GIVE_UP_AFTER`.
*   Concurrency is limited to one question loop per token, with at most 8 questions processed at once.

### Maintenance

*   Updated dependencies and Go toolchain version.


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


