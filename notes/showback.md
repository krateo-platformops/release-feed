## 0.14.0 — 2026-12-22

## Breaking

- `clickhouse.address` is now required. The chart previously defaulted this value to a host it does not install. You must now provide this address in your values configuration.

## Features

- Authentication refusals now log the specific reason for the denial.

## Tests

- Added verification for application grants against usage samples.
- Guard tests now enforce that `clickhouse.address` has no default during render.
- CI workflows updated for release note generation.


## 0.12.2 — 2026-12-15

## 0.12.2

### Alerts

The `showback-unattributed` and `showback-feed-stale` Prometheus alerts now carry a `spec.severity` field. `unattributed` defaults to `Low`; `feed-stale` defaults to `Medium`. Both values are configurable via `compositionShowback.alert.unattributed.severity` and `.stale.severity` in `values.yaml`, constrained to the alert-provider enum. A new CI step fails the build if any rendered observability Alert is missing a severity.

### Test fixes

The e2e "corrupted signature" token test was flaking roughly 1 run in 4. It previously corrupted a JWT by replacing the last base64url character, but the last character of a 342-character RS256 signature encodes only 2 significant bits; when those bits matched the replacement character `x`, the decoded signature was byte-identical and the token remained valid, causing the expected 401 to not appear. The test now flips a character in the middle of the signature and aborts if the resulting token is unchanged. A deterministic unit test for single-byte signature corruption was also added.


## 0.12.1 — 2026-12-14

## 0.12.1

### Improvements

- Writer sources whose names look like typos of built-in names (e.g. `ledger_reader` instead of `ledger-reader`) are now logged as warnings at startup. Previously such a misconfiguration was silent and only surfaced as a 403 at runtime. No requests are rejected; custom names that don't resemble built-in names are unaffected.


