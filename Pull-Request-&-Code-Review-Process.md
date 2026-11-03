How a change gets into `main`. The team's agreements on who reviews and how big pull requests are handled are on [[Rules]].

## Branches

Work moves from task branches into user story branches, then epic branches, then `main`. CI runs on pull requests at every level.

## Commits

Every commit message follows `<ID> <type>(<scope>): <summary>`, for example `T-00.08.3 chore(git): add commit policy hooks`.

- IDs start with `T`, `SET`, `FIX`, `US` or `ES`. `SET` is for setup tasks and `FIX` for fix tasks raised by audits and reviews, for example `FIX-01 refactor(listings): split post_listing`.
- Types: `feat`, `fix`, `docs`, `test`, `refactor`, `chore`, `ci`.
- Merge commits are exempt.

Enable the hooks once in each clone with `git config --local core.hooksPath .githooks`. The `pre-commit` hook checks for whitespace errors and the `commit-msg` hook checks the format. The Commit policy check repeats this on every pull request.

## Merging into main

- Changes go through a pull request; direct pushes, force pushes and deleting `main` are blocked.
- At least one approval, from someone other than the person who pushed last.
- A new push dismisses earlier approvals.
- Every review conversation is resolved.
- The `backend` and `frontend` checks pass on a branch that's up to date with `main`.
- Merge commits only, no squash or rebase, so every commit stays in the history.

## Reviews

A teammate reviews every pull request, and CodeRabbit adds its own review. Both check the [ten review rules](https://github.com/B-A-D-R-SL/iris/blob/main/docs/05-process/review-rules.md).

CodeRabbit's setup ([.coderabbit.yaml](https://github.com/B-A-D-R-SL/iris/blob/main/.coderabbit.yaml)):

- Uses the review rules as its guidelines, with extra instructions for business logic, services, API code, tests and front-end code.
- Requests changes when it finds problems, and approves once its comments are resolved.
- Runs five pre-merge checks, as warnings for now: sensitive data, role and ownership, rule settings values, counters and uniqueness, and "the front end decides nothing".
