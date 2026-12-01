## 0.2.49 — 2026-10-09

### 0.2.49

#### Bug fixes

- **Covered firings no longer trigger unnecessary writes.** When a firing is already covered, the alert controller was previously writing an empty `lastSyncedAt` value and could rewrite an unchanged Incident or Alert on every reconcile loop. Both the Incident writer and the Alert controller now skip the write when there is nothing to change.


## 0.2.48 — 2026-10-06

## 0.2.48

### Controller rewritten in Go

The alert-provider controller (`reconciler.py`, `report_v2.py`, and the accompanying Python test suite) has been replaced with a native Go implementation built on provider-runtime. The Python source files are removed; the Go entrypoint is `main.go` with logic split across `internal/incident`, `internal/report`, `internal/pyfmt`, and `internal/webhook`.

Behavioural parity is covered by golden-file and integration tests ported to Go.

### Security

`golang.org/x` dependencies updated to their patched releases targeting Go 1.26, addressing gosec findings in the previous dependency set.

### Housekeeping

- Module path and Helm chart sources updated to follow the repository rename to `alert-provider`.
- CI preflight configured to skip `testdata/` directories, which hold recorded fixtures rather than source to lint.


