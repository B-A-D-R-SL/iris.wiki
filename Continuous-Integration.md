Iris uses GitHub Actions. The workflows are in [.github/workflows](https://github.com/B-A-D-R-SL/iris/tree/main/.github/workflows). This page lists each one, its jobs and what blocks a merge.

Reviewed: November 17, 2026, against `main` at `c13fc04`.

## Workflows

| Workflow | Runs on | Required for merge |
| --- | --- | --- |
| [ci.yml](https://github.com/B-A-D-R-SL/iris/blob/main/.github/workflows/ci.yml) (CI) | Every pull request, whatever branch it targets; every push to `main`; on demand | Jobs `backend` and `frontend` |
| [pr-policy.yml](https://github.com/B-A-D-R-SL/iris/blob/main/.github/workflows/pr-policy.yml) (PR policy) | Pull request opened, edited, reopened, updated or marked ready | Job `pr-policy` |
| [commit-policy.yml](https://github.com/B-A-D-R-SL/iris/blob/main/.github/workflows/commit-policy.yml) (Commit policy) | Pull request opened, reopened or updated | Job `commit-policy` |
| [dependency-audit.yml](https://github.com/B-A-D-R-SL/iris/blob/main/.github/workflows/dependency-audit.yml) (Dependency audit) | Pull requests and pushes to `main` that change a dependency manifest or lock file; every Monday at 10:00 UTC; on demand | No |
| [release-image.yml](https://github.com/B-A-D-R-SL/iris/blob/main/.github/workflows/release-image.yml) (Release image smoke) | Called by CI | No |
| [deploy-staging.yml](https://github.com/B-A-D-R-SL/iris/blob/main/.github/workflows/deploy-staging.yml) (Deploy staging) | After a successful CI run on a push to `main`, or on demand | No |

## CI jobs

| Job | Steps | Fails when |
| --- | --- | --- |
| `backend` | Ruff lint, Ruff format check, mypy, import-linter (`lint-imports`), vulture (dead code), missing-migration check, Django production deployment check (`check --deploy --fail-level WARNING`), pytest with coverage against PostgreSQL 17 and Azurite, `pip-audit --strict`, Ruff and unit tests for `.github/scripts`, upload of the coverage report, generated API type drift check (`pnpm gen:api --check`) and API generation tests (`pnpm test:api`) | Any step fails, or backend coverage is below 70% |
| `frontend` | ESLint, Prettier check, TypeScript (`tsc`), Vitest with coverage, production build, `pnpm audit --prod --audit-level high`, upload of the coverage report | Any step fails, or a production dependency has a High or Critical advisory |
| `photo-expiry` | Listing-photo links tested against Azurite, including a real five-minute expiry wait (kept out of the normal backend run) | A link still works after its deadline, or access fails before it |
| `containers` | Tests the smoke runner's security boundaries, then builds the non-root images and smoke-tests them with Compose ([container-smoke.sh](https://github.com/B-A-D-R-SL/iris/blob/main/tools/container-smoke.sh)) | A build, start-up or security check fails |
| `secret-scan` | Gitleaks over the commits of the pull request or push ([.gitleaks.toml](https://github.com/B-A-D-R-SL/iris/blob/main/.gitleaks.toml)) | A secret is found or the scan fails |
| `zap-baseline` | Migrates and seeds a backend, starts it with production settings, runs an OWASP ZAP baseline scan, checks the report with [zap_gate.py](https://github.com/B-A-D-R-SL/iris/blob/main/.github/scripts/zap_gate.py) and uploads it | A High-risk alert is not in the accepted list, or the report is missing |
| `release-image` | Calls release-image.yml: builds the release image, checks the private worker directory, boots it against an isolated PostgreSQL, migrates, seeds fictional data and runs [staging_smoke.py](https://github.com/B-A-D-R-SL/iris/blob/main/.github/scripts/staging_smoke.py) over the trusted-proxy HTTPS header | Build, start-up or smoke checks fail |
| `sonar` (SonarQube Cloud) | Runs after `backend` and `frontend`; checks its configuration, downloads both coverage reports, scans and waits up to 5 minutes for the quality gate ([sonar-project.properties](https://github.com/B-A-D-R-SL/iris/blob/main/sonar-project.properties)) | Configuration or reports are missing, or the quality gate fails or times out |

The CI workflow has read-only repository access and pins every action to a full commit SHA.

## Dependency audits and updates

Finished in [FIX-25 #616](https://github.com/B-A-D-R-SL/iris/issues/616), merged in [PR #724](https://github.com/B-A-D-R-SL/iris/pull/724).

- **In CI (required):** `pip-audit --strict` on the backend environment, and `pnpm audit --prod --audit-level high` on the frontend's production dependencies.
- **Dependency audit workflow (not required):** job `pip-audit (<project>)` runs `pip-audit` on the locked requirements of `backend`, `tools/mock_notices` and `tools/notice_reading_spike`; job `pnpm audit (frontend, all dependencies)` runs `pnpm audit --audit-level high` with development dependencies included. It also runs weekly because a new advisory can affect an unchanged lock file. [test_dependency_coverage.py](https://github.com/B-A-D-R-SL/iris/blob/main/.github/scripts/test_dependency_coverage.py) fails when a locked project is missing from it.
- **Dependabot ([dependabot.yml](https://github.com/B-A-D-R-SL/iris/blob/main/.github/dependabot.yml)):** weekly, Mondays at 06:00 Toronto time, with a 7-day cooldown, for the three uv projects, the frontend (npm) and GitHub Actions. Minor and patch updates are grouped; security updates have their own group; major GitHub Actions updates come as separate pull requests.

## Commit policy

Job `commit-policy` runs the base branch's [commit-msg hook](https://github.com/B-A-D-R-SL/iris/blob/main/.githooks/commit-msg) on every non-merge commit of the pull request. Subjects must match `<ID> <type>(<scope>): <summary>`, for example `SET-21 docs(architecture): update Release 1 deployment documentation`. Merge commits are exempt, and so are Dependabot's own commits on a pull request Dependabot opened. Details are on [[Pull Request & Code Review Process]].

## Pull request policy

Job `pr-policy` runs [pr_policy.py](https://github.com/B-A-D-R-SL/iris/blob/main/.github/scripts/pr_policy.py) from the base commit. It checks:

- The title format `[PR] <ID>: <summary>`.
- An issue link: `Closes #<issue>` when the pull request targets `main`, a `#<issue>` reference otherwise.
- The AI contribution section, its level, and the list of AI-assisted files.
- The AI contribution line near the top of each changed source file.
- Test changes, or a `No tests:` explanation, when code changes.
- That `AI_USAGE.md` is not changed and no other AI usage file is added. A change to the tools list in `AI_USAGE.md` fails this on purpose and is merged by an admin after a teammate's review, as [#741](https://github.com/B-A-D-R-SL/iris/pull/741) was.

Both policy workflows read the checker from the base commit and never run pull request code. Dependabot, Renovate and GitHub Actions bot pull requests are exempt from the PR policy.

## What blocks a merge

The active `main` ruleset ([25370900](https://github.com/B-A-D-R-SL/iris/rules/25370900), checked on November 17, 2026 with `gh api repos/B-A-D-R-SL/iris/rulesets/25370900`) requires:

- The four status checks `backend`, `frontend`, `pr-policy` and `commit-policy`, on a branch that is up to date with `main`.
- One approving review, including approval of the latest push; new commits dismiss earlier approvals.
- All review conversations resolved.
- Merge commits only (no squash or rebase).
- No deletion of `main` and no force pushes.
- Repository admins ([[Repository Access]]) can bypass the ruleset, only when merging a pull request (added November 17, 2026 for [#741](https://github.com/B-A-D-R-SL/iris/pull/741)). It may be used only for a check that fails by design or for a cause outside the pull request, never to skip the teammate's review, and the reason is posted on the pull request before merging ([CONTRIBUTING.md](https://github.com/B-A-D-R-SL/iris/blob/main/CONTRIBUTING.md#review-and-merge)).

The other CI jobs (`photo-expiry`, `containers`, `secret-scan`, `zap-baseline`, `release-image`, SonarQube Cloud) and the Dependency audit workflow are not required checks; a failure shows on the pull request. Staging deployment needs a successful CI run on `main`.

## Relationship to deployment

Staging deployment is handled by [deploy-staging.yml](https://github.com/B-A-D-R-SL/iris/blob/main/.github/workflows/deploy-staging.yml). It runs only when the repository variable `STAGING_DEPLOY_ENABLED` is `true`. Once enabled, it checks that CI passed on the current `main`, builds and pushes the image to GHCR, signs in to Azure, deploys the image by digest and runs the smoke test against the new revision.

As of November 17, 2026 the variable is not set, so every run of this workflow has been skipped and staging has never been deployed. The Azure subscription still has to be activated; see [[Deployment Plan]].

## Running the checks locally

The README lists the local commands under [Development and Testing](https://github.com/B-A-D-R-SL/iris#development-and-testing). Run the checks for the code you changed before opening a pull request. The real photo-expiry wait, the security scans, the release-image smoke test and SonarQube Cloud are left to CI.
