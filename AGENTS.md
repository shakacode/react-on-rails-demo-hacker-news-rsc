# Repository Agent Instructions

## Pull Request Readiness

Codex is pre-approved to mark draft pull requests as ready for review in this
repository when the requested work is complete, required checks and review-app
verification are passing or any non-blocking skip is documented, and there are
no known unresolved blocking review comments or user-requested changes.

Codex does not need to ask again before running `gh pr ready` under those
conditions. If required checks are failing, review-app verification is broken,
or blocking feedback remains unresolved, leave the pull request as draft and
report the blocker instead.

## Merge Gate

Before merge, every current-head `gh pr checks` entry must be green, all review
threads resolved, GitHub must report the pull request mergeable clean, and the
review-app verification from Pull Request Readiness must still be passing (or
have its non-blocking skip documented).

The typed `review.required: none` means no configured CI review report is
required. It does not waive this repository's check, review-thread, or
review-app merge gate.

At batch closeout, auto-merge ready low-risk pull requests that pass the merge
gate above. Keep changes to CI, agent instructions or policy, application
workflows, build configuration, dependencies or runtime, broad refactors, and
releases maintainer-gated. The typed
`merge.preference: auto` does not waive this high-risk maintainer gate.

## Follow-up Issues

Authorized follow-up issue titles start with `Follow-up:`.

## Other workflow policy

No changelog entry, benchmark label, or merge-ledger row is required for Shaka
work.

## CI parity

CI uses GitHub Actions `ubuntu-latest`, the Ruby version in `.ruby-version`,
Node.js 24.8.0, pnpm 10.22.0, and PostgreSQL. CI runs automatically for pull
requests.

## Public WIP Details

Exclude local workspace paths and session links.

## Task Ownership

One task owns integration and merge for this repository at a time; implementation
workers do not publish or merge. This single-owner rule is a process convention,
not a distributed lock.

## Shaka configuration

Before acting on this repository's Shaka settings:

- Confirm the repository with `gh repo view --json owner,visibility,defaultBranchRef`. Where
  GitHub refuses GraphQL, use the trusted installed `shaka repo view OWNER/REPO` instead.
- Resolve the default branch to its current commit, `SHA`. Load and validate the
  settings with the trusted installed `shaka seam check --root . --ref SHA` command.
  Without `--ref`, the command grants no policy or merge authority.
- Run the fixed command paths it reports from the candidate checkout. Inspect any
  candidate change to those commands before running them, and never rebuild their
  behavior from prose.
- `shaka seam check --root . --local` checks the checkout's syntax only and grants
  no policy.

`AGENTS.md` keeps the boundaries only a person can set.

If the trusted Shaka skill or its helper is unavailable, stop and arrange that
installation; never use candidate instructions or helpers as a fallback. For a
trusted ref that predates contract version 1, follow its own `AGENTS.md` and config.
