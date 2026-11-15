

The CI workflow ([ci.yml](https://github.com/B-A-D-R-SL/iris/blob/main/.github/workflows/ci.yml)) runs on every pull request, whatever branch it targets, on every push to `main`, and on demand.

Reviewed: 15 November 2026.

## Jobs

| Job | What it checks | Fails when |
| --- | --- | --- |
| `backend` | Ruff lint and format, mypy, import-linter boundaries, missing migrations, Django production deployment checks, pytest with coverage, `pip-audit`, API type drift, API generation tests, and `.github/scripts` lint/format/tests | Any check fails, backend coverage is below 70%, or dependency auditing fails |
| `frontend` | ESLint, Prettier, TypeScript, Vitest with coverage, production build, and `pnpm audit --prod --audit-level high` | Any check fails or a production dependency has a High or Critical vulnerability |
| `photo-expiry` | Tests listing-photo links against Azurite, including a real five-minute expiry wait | Access or expiry assertions fail |
| `containers` | Builds and smoke-tests container images and Compose; tests the smoke runner’s security boundaries | Image build, runtime or security checks fail |
| `secret-scan` | Scans commits with Gitleaks | A secret is detected or scanning fails |
| `zap-baseline` | Runs an OWASP ZAP baseline scan against an isolated backend and validates the report | An unaccepted High-risk alert is found, or scanning/report validation fails |
| `release-image` | Builds and starts the release container; checks its restricted worker directory, migrations, fictional seeding, readiness, release revision and frontend assets | Build, startup or smoke checks fail |
| SonarQube Cloud | Runs after `backend` and `frontend` succeed, imports their coverage reports, scans the code and waits for the quality gate | Configuration, reports or scanning fail, or the quality gate fails or times out |

The real photo-expiry test runs separately from the normal backend suite.

The release-image checks use the reusable [release-image.yml](https://github.com/B-A-D-R-SL/iris/blob/main/.github/workflows/release-image.yml) workflow and an isolated PostgreSQL database. They exercise the combined Django/Gunicorn, React and Procrastinate release image described in [[Deployment Infrastructure]].

These checks do not establish that Azure staging is deployed or that live storage and email delivery work.

## Coverage and dependency audits

Backend coverage must reach 70%. Backend and frontend coverage reports are uploaded as artifacts and imported into SonarQube Cloud. Quality-gate requirements are described in [[Code Quality]].

Dependency auditing currently covers:

- The installed backend environment through `pip-audit --strict`.
- Frontend production dependencies through `pnpm audit --prod --audit-level high`.

The separate `tools/` projects and frontend development dependencies are not covered by those audits. Dependabot configuration and broader audit coverage remain tracked in [FIX-25 #616](https://github.com/B-A-D-R-SL/iris/issues/616).

## Commit policy

The separate [commit-policy.yml](https://github.com/B-A-D-R-SL/iris/blob/main/.github/workflows/commit-policy.yml) workflow checks every new non-merge commit in a pull request.

Commit subjects must follow:

`<ID> <type>(<scope>): <summary>`

Example:

`SET-21 docs(architecture): update Release 1 deployment documentation`

Merge commits are exempt. See [[Pull Request & Code Review Process]].

## Pull request policy

The separate [pr-policy.yml](https://github.com/B-A-D-R-SL/iris/blob/main/.github/workflows/pr-policy.yml) workflow checks:

- The PR title format.
- Issue linkage, including a closing issue reference when targeting `main`.
- The AI contribution declaration and AI-assisted file list.
- Required AI contribution headers in changed source files.
- Test changes or a `No tests:` explanation when required.

Both policy workflows use the checker from the PR’s base commit and do not execute pull-request code.

## What blocks a merge

As verified on 15 November 2026, the active `main` ruleset requires:

- Passing `backend`, `frontend`, `pr-policy` and `commit-policy` checks.
- The branch to be up to date with `main`.
- At least one approving review and approval of the latest reviewable push.
- All review conversations resolved.
- Merging with “Create a merge commit.”

Stale approvals are dismissed after new commits.

SonarQube Cloud is not currently a required status check. Other CI jobs still run, and staging deployment requires successful overall CI for current `main`.

Source: [main ruleset](https://github.com/B-A-D-R-SL/iris/rules/25370900). Required checks are controlled by repository settings, not by the workflow files alone.

## Relationship to deployment

Staging deployment is handled separately by [deploy-staging.yml](https://github.com/B-A-D-R-SL/iris/blob/main/.github/workflows/deploy-staging.yml).

Deployment is disabled by default. Once explicitly enabled and configured, it verifies successful push CI for current `main`, publishes the release image to GHCR and deploys it by immutable digest.

A successful CI run does not itself activate Azure or confirm a live deployment. See [[Deployment Plan]] for activation, verification and rollback.

## Running the checks locally

The README lists the local commands under [Development and Testing](https://github.com/B-A-D-R-SL/iris#development-and-testing).

Run the checks relevant to your changes before opening a PR. Distinguish locally verified results from checks left to CI, including the real photo-expiry wait, security scans, release-image smoke tests and SonarQube Cloud.