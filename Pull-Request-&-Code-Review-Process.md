How a change gets into `main`. The team's agreements on who reviews and how issues move on the board are on [[Rules]]. The checks themselves are on [[Continuous Integration]].

Reviewed: November 17, 2026, against `main` at `c13fc04`.

## Branches

- Name a branch after its issue ID: `<ID>-short-description`, for example `FIX-25-dependabot-and-tools-audits` or `US-44-confirm-pickup`. Some branches add a type prefix (`feat/US-41-reserve-a-unit`, `fix/FIX-08-household-eligibility-audit`); the [/create-pr skill](https://github.com/B-A-D-R-SL/iris/blob/main/docs/guides/create-pr.md) reads the ID from either form. No check enforces branch names.
- Most pull requests go straight from the story, task or fix branch into `main`. A task branch can target its story branch first; CI runs on pull requests at every level.

## Commits

Every commit subject follows `<ID> <type>(<scope>): <summary>`, for example `FIX-25 fix(deps): keep major GitHub Actions updates out of the grouped pull request`. The rule is in [.githooks/commit-msg](https://github.com/B-A-D-R-SL/iris/blob/main/.githooks/commit-msg).

- **ID:** `T-00.08.3` (task), `SET-08` or `SET-08.3` (setup), `FIX-01` (fix raised by an audit or review), `US-11` (user story) or `ES-01` (epic).
- **Type:** `feat`, `fix`, `docs`, `test`, `refactor`, `chore` or `ci`.
- **Scope:** lowercase letters, digits and hyphens, for example `listings` or `deps`.
- Merge commits are exempt.

Enable the hooks once in each clone with `git config --local core.hooksPath .githooks`. The `pre-commit` hook checks for whitespace errors and the `commit-msg` hook checks the subject. The required `commit-policy` check runs the same hook on every commit of a pull request.

## Pull requests

- **Title:** `[PR] <ID>: <summary>`, for example `[PR] US-17: Walk-in registration`. Several IDs are separated by commas: `[PR] US-17, FIX-03: ...`. The rule is the `TITLE` pattern in [pr_policy.py](https://github.com/B-A-D-R-SL/iris/blob/main/.github/scripts/pr_policy.py).
- **Description:** fill in the [pull request template](https://github.com/B-A-D-R-SL/iris/blob/main/.github/pull_request_template.md): `Closes #<issue>` (or `Part of #<issue>` into a story branch), what changes, how it was tested (at least one error or edge case, or `No tests:` with the reason), and the AI contribution level with the list of AI-assisted files.
- The required `pr-policy` check fails until the title, issue link, AI section, file headers and tests are in order.

## Merging into main

The `main` ruleset ([25370900](https://github.com/B-A-D-R-SL/iris/rules/25370900)) enforces:

- Changes go through a pull request; deleting `main` and force pushes are blocked. Repository admins ([[Repository Access]]) can bypass the ruleset, only when merging a pull request (added November 17, 2026 for [#741](https://github.com/B-A-D-R-SL/iris/pull/741)). It may be used only for a check that fails by design or for a cause outside the pull request, never to skip the teammate's review, and the reason is posted on the pull request before merging ([CONTRIBUTING.md](https://github.com/B-A-D-R-SL/iris/blob/main/CONTRIBUTING.md#review-and-merge)).
- **One approving human review**, which must cover the latest push; a new push dismisses earlier approvals.
- Every review conversation is resolved.
- The four required checks pass: `backend`, `frontend`, `pr-policy` and `commit-policy`, on a branch that is up to date with `main`.
- **Merge commits only**, no squash or rebase, so every commit stays in the history.

## Reviews

A teammate reviews every pull request before it is merged, and CodeRabbit adds its own review. Both check the [eleven review rules](https://github.com/B-A-D-R-SL/iris/blob/main/docs/05-process/review-rules.md).

**CodeRabbit's approval does not count as the human review.** The required approval must come from a teammate, and the course rubric does not count bot comments as a code review. A useful human review says what was checked, asks a technical question or requests a change; "LGTM" alone is not enough. A requested change is either made or answered with a technical reason before merge.

CodeRabbit's setup ([.coderabbit.yaml](https://github.com/B-A-D-R-SL/iris/blob/main/.coderabbit.yaml)):

- Uses the review rules as its guidelines, with path instructions for domain code, services, API code, tests and frontend code.
- Requests changes when an error-mode check fails, and approves once its comments are resolved. Only a requested reviewer can override a failed check.
- Runs **11 custom pre-merge checks**:
  - **8 errors:** sensitive data, role and ownership, error and edge tests, meaningful tests, size and complexity, no placeholders, errors and logging, AI declaration consistency.
  - **3 warnings:** RuleSet values, counters and uniqueness, front end decides nothing.
- Its built-in title and description checks are off, because the PR policy check covers them.
