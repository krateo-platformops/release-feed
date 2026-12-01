## 0.2.44 — 2026-09-22

## 0.2.44

### Bug Fixes

- **Prompt construction**: The incident data is now correctly passed in the user message rather than the method parameter (`handler.py`). This fixes a misplacement that would have sent the wrong content to the model.


## 0.2.43 — 2026-09-22

## 0.2.43

### Docs

- **CRD `where` example corrected** — the example in `crd.alert.yaml` previously filtered on a column that this pipeline does not populate, making it non-functional as written. The example now references a column that is actually present in pipeline output.

### CI

- Release notes are now generated automatically on a release tag via a trigger shim wired to the org-wide reusable workflow in `krateo-platformops/.github` (pilot repo).


