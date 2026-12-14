## 0.12.1 — 2026-12-14

## 0.12.1

### Improvements

- Writer sources whose names look like typos of built-in names (e.g. `ledger_reader` instead of `ledger-reader`) are now logged as warnings at startup. Previously such a misconfiguration was silent and only surfaced as a 403 at runtime. No requests are rejected; custom names that don't resemble built-in names are unaffected.


