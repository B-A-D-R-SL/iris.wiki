The CI workflow ([ci.yml](https://github.com/B-A-D-R-SL/iris/blob/main/.github/workflows/ci.yml)) runs on every pull request, whatever branch it targets, on every push to `main`, and on demand.

## Jobs

| Job | What it checks | Fails when |
| --- | --- | --- |
| `backend` | Ruff lint and format, mypy types, import-linter module boundaries, missing migrations, pytest with coverage, `pip-audit`, generated API types up to date, API generation tests | Any check fails, total coverage is under 70%, or a dependency has a known vulnerability |
| `frontend` | ESLint, Prettier, TypeScript, Vitest with coverage, production build, `pnpm audit` | Any check fails, or a dependency has a high or critical vulnerability |
| SonarQube Cloud | Runs after both pass: imports their coverage reports, scans the code and waits for the quality gate | The quality gate fails (see [[Code Quality]]) |

## Commit policy

A second workflow checks that every new commit in a pull request follows the commit format (see [[Pull Request & Code Review Process]]). Merge commits are exempt.

## What blocks a merge

`main` requires `backend` and `frontend` to pass on a branch that's up to date with `main`. The SonarQube Cloud and commit policy checks aren't required yet.

## Running the checks locally

The README lists the same checks as commands: [Development and Testing](https://github.com/B-A-D-R-SL/iris#development-and-testing).
