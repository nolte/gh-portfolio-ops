# gh-portfolio-ops

[![CI](https://github.com/nolte/gh-portfolio-ops/actions/workflows/ci.yml/badge.svg)](https://github.com/nolte/gh-portfolio-ops/actions/workflows/ci.yml)
[![Merge-queue sync](https://github.com/nolte/gh-portfolio-ops/actions/workflows/merge-queue-sync.yml/badge.svg)](https://github.com/nolte/gh-portfolio-ops/actions/workflows/merge-queue-sync.yml)
[![Unreleased sync](https://github.com/nolte/gh-portfolio-ops/actions/workflows/unreleased-sync.yml/badge.svg)](https://github.com/nolte/gh-portfolio-ops/actions/workflows/unreleased-sync.yml)

Operational automations over the `nolte/*` GitHub portfolio. A sibling to
[`gh-plumbing`](https://github.com/nolte/gh-plumbing) (per-repo Probot config):
this repo hosts scheduled/dispatch **jobs** that act across the whole portfolio.

Each concern is one workflow under `.github/workflows/` plus its script under
`scripts/`. Repo-level Actions variables and secrets for these jobs are owned by
Terraform in
[`terraform-github-bootstrap`](https://github.com/nolte/terraform-github-bootstrap)
(`terraform/portfolio-ops/`), never set by hand here.

## Concerns

### PR merge-queue board (`merge-queue-sync`)

A kanban board over **all open pull requests and issues** across `nolte/*`,
plus a scheduled reconcile: drag a card into **Done** and the linked PR gets the
`automerge` label — which hands it to the `gh-plumbing` automerge workflow that
squash-merges it once every required check is green.

Each run:
1. Adds every open `nolte/*` PR and issue to the board (idempotent). Renovate's
   per-repository *Dependency Dashboard* issues are left out.
2. Reads each card's `Status`; for every card in **Done** whose PR is still
   open, applies the `automerge` label. Issue cards in **Done** are ignored.

| Knob | Where | Meaning |
|---|---|---|
| `PROJECT_NUMBER` | repo variable (Terraform) | the board's number |
| `MERGE_QUEUE_TOKEN` | repo secret (Terraform, value from gopass) | PAT with `repo` + `project` + `read:org` |
| `DONE_OPTION` | env (default `Done`) | Status option that triggers the label |
| `LABEL` | env (default `automerge`) | label applied to PRs in Done |

**Why a cron, not a webhook:** `nolte` is a personal user account. Projects-V2
webhook events (`projects_v2_item`, "card moved") are **organisation-only**, and
GitHub Actions has no `on: projects_v2_item` trigger. So board state is
reconciled by polling (`*/10 * * * *`) instead of reacting to events.

Caveats:
- Up to ~10–15 min lag between dropping a card in Done and the label appearing.
- The `automerge` label must exist in the target repo (it does in repos wired to
  `gh-plumbing`); PRs in repos without it are skipped with a log line.

### Merged-but-unreleased PRs (`unreleased-sync`)

Surfaces pull requests that are **merged but not yet part of a published
release**, in the board's `Unreleased` Status column — downstream of `Done`. A
merged PR is unreleased when its `merge_commit_sha` is reachable from the repo's
development tip (`develop`, else the default branch) but **not** from the latest
*published* release tag (the released baseline, via the GitHub compare API).
Anchoring on `merge_commit_sha` makes squash-, rebase-, and merge-commit merges
all detect. Governed by `spec/unreleased-changes/`.

Each run (hourly):
1. For every non-archived `nolte/*` repo with a published release, computes the
   `baseline...tip` compare range and keeps merged PRs whose merge commit is in it.
2. Upserts those PRs onto the board with `Status = Unreleased`.
3. Prunes board `Unreleased` items whose PR has since shipped in a release.

Caveats:
- Repos with **no published release** are skipped (the "merged since last release"
  window is undefined) and counted in the run summary.
- The board's built-in **Auto-archive items** workflow, if enabled, must exclude
  the `Unreleased` status — otherwise it would archive these (merged) items.

## Setup

One-time, manual:

1. Create the Projects V2 board and note its number:
   `gh project create --owner noltarium --title "PR Merge Queue"` (the default
   `Status` field already carries a `Done` option). The board is owned by the
   **noltarium** org; the source repositories stay under `nolte/*`.
2. Mint a **classic** PAT with `repo` + `project` + `read:org` scopes in the
   GitHub UI — neither Terraform nor any API can create it. `read:org` is what lets
   `gh project` resolve the org-owned board; without it every run fails with
   `unknown owner type`. It is provisioned onto this repo
   as the `MERGE_QUEUE_TOKEN` secret, and the board number as the
   `PROJECT_NUMBER` variable, by Terraform in `terraform-github-bootstrap`
   (`terraform/portfolio-ops/`).
3. In the board UI, enable the built-in **Auto-archive items** workflow so merged
   and closed PRs and closed issues leave the board automatically.
4. Filter the pull-request table to `is:pr is:open` and the kanban to `is:pr`,
   and add an **Open issues by repository** table view (`is:issue is:open`,
   grouped by `Repository`). There is no Terraform resource for views; set them
   in the board UI or through the API (see `docs/` → Configuration).

## Adding a concern

1. Add `.github/workflows/<concern>.yml` + `scripts/<concern>.sh` here.
2. If it needs a variable/secret, add a `<concern>.tf` in
   `terraform/portfolio-ops/` and export any secret via
   `scripts/portfolio-ops-env.sh` (from gopass).
