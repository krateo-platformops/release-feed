# release-feed

Aggregated release notes for **this organisation's** repositories.

There is one of these per org — `krateo-platformops`, `krateo-agentiko` and `krateo-blueprints` each
have their own. Nothing here is written by hand: each repo's `release-notes` workflow generates its
notes on a release tag and dispatches them here, where `.github/workflows/receive.yaml` files them.

| path | what it is |
|---|---|
| `FEED.md` | every release in this org, newest first, a few lines each and a link out |
| `notes/<repo>.md` | one repo's full accumulated changelog, newest first |

## Why the changelogs live here and not in each repo

The original design committed a `CHANGELOG.md` to each repo's default branch. That is blocked, and
correctly so — those branches carry rulesets requiring a pull request and passing status checks, and a
bot pushing straight to `main` is precisely what such a rule exists to prevent:

```
GH013: Repository rule violations found for refs/heads/main
- Changes must be made through a pull request.
```

The alternatives were worse than the problem. Routing each note through a pull request would need
`allow_auto_merge` enabled across ~91 repositories — it is off on every one checked — or would leave a
stale open PR per tag forever. Granting the bot a rule bypass would defeat the protection outright.

So the changelog moved rather than being dropped, and the result answers a question no per-repo
`CHANGELOG.md` could: **what shipped in this org recently.** Per-repo history is still here, one file
per repo under `notes/`.

### This repo needed a ruleset exclusion too, and an earlier version of this file said otherwise

The first version of this README claimed the move worked because "this repo carries no ruleset". That
was an assumption, not a check, and it was wrong. The org ruleset `require-security-pipeline` targets
`~DEFAULT_BRANCH` of `~ALL` repositories, so a brand-new repo inherits it on creation. The receiver's
first real run failed with the very same `GH013` that drove the changelog out of the per-repo model.

The fix was to add `release-feed` to the ruleset's `repository_name.exclude`, next to `.github` — which
had been excluded for exactly this reason all along, and is why pushes to that repo worked while these
did not. A repo holding generated markdown has no security pipeline to run, so requiring its checks
gates nothing and blocks everything.

`krateo-blueprints` needed no change: that org has no rulesets, which is how the diagnosis was
confirmed rather than guessed — the same receiver code filed correctly there while the other two
failed.

## Why one feed per org rather than one for all three

A single shared feed would have needed a credential that spans organisations — the one genuinely
cross-org secret in the whole design. Splitting the feed per org removes it: each org's token grants
write to a repository **in its own org**, and nothing reaches across. Reading across all three is a
question for whoever asks it, not a reason to hand a token wider access.

## Setup

One secret in this org:

- `RELEASE_FEED_TOKEN` — a **fine-grained** PAT, resource owner this org, repository access limited to
  **this repository only**, permission **Contents: Read and write**. That single permission is what
  `POST /repos/{owner}/{repo}/dispatches` requires. It never needs access to the repository being
  released. Do not use a classic PAT: its `repo` scope would grant read/write to every repository the
  account can reach, for a credential whose entire job is appending markdown to one repo.

Without it the feed step in each repo's workflow skips silently, and every other sink still works.

## Related

- The generator: [`krateo-platformops/.github` → `release-notes.yaml`](https://github.com/krateo-platformops/.github/blob/main/.github/workflows/release-notes.yaml)
- The per-repo trigger shim: the same repo's `workflow-templates/release-notes.yml`
