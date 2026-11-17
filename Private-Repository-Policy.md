The Iris repository ([B-A-D-R-SL/iris](https://github.com/B-A-D-R-SL/iris)) is **public** and released under the [[MIT License]]. Anyone can read, clone and fork the code, the issues, the pull requests and this wiki. The page keeps its old name because other pages link to it; what it describes is the policy for a public repository.

## Visibility

| Item | Status |
| --- | --- |
| Visibility | Public (GitHub API, checked November 17, 2026) |
| Since | The repository was created on September 27, 2026. Neither the minutes nor the history record the day it was made public; the wiki has described it as public since October 21, 2026. |
| License | MIT, copyright B.A.D.R-SL ([LICENSE](https://github.com/B-A-D-R-SL/iris/blob/main/LICENSE)) |
| Forking | Allowed |

Because it's public, anything committed is published for good: deleting a file later doesn't remove it from the history or from forks.

## What never goes in the repository

This applies to code, tests, seed data, fixtures, screenshots, logs, issues, pull requests, comments and the wiki.

| Never commit | Instead |
| --- | --- |
| Secrets: passwords, API keys, tokens, connection strings, private keys | Local `backend/.env` (ignored by Git), GitHub Actions secrets, Azure Key Vault for staging ([azure-staging.md](https://github.com/B-A-D-R-SL/iris/blob/main/docs/guides/azure-staging.md)). Only `.env.example` templates are committed. |
| Real personal data: names, addresses, phone numbers, incomes, notices of assessment, social insurance numbers | The fictional seed set ([seedset.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/iris/seedset.py)) and the watermarked mock notices ([spec](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-data/mock-notices-of-assessment.md)). See PRV-10 on [[Privacy & Data Protection]]. |
| Signed agreements and anything with signatures | Submitted privately to the instructor ([[Stakeholder]]) |
| B.A.D.R. internal information not meant for the public | Kept out of the repository; see [[NDA]] |

## How it's enforced

| Control | What it does | Where |
| --- | --- | --- |
| `.gitignore` | Ignores `.env`, `.env.*`, `*.pem` and `*.key` | [.gitignore](https://github.com/B-A-D-R-SL/iris/blob/main/.gitignore) |
| gitleaks in CI | The `secret-scan` job scans the commits of every pull request and every push to `main`, including merge commits ([FIX-17 #643](https://github.com/B-A-D-R-SL/iris/issues/643)) | [ci.yml](https://github.com/B-A-D-R-SL/iris/blob/main/.github/workflows/ci.yml) |
| Review rule 5 | Never log, email or store a SIN, income amounts, immigration status or document text outside their tables | [review-rules.md](https://github.com/B-A-D-R-SL/iris/blob/main/docs/05-process/review-rules.md) |
| Log field allow-list | Backend logs keep only a fixed list of fields (SEC-09) | [observability.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/iris/observability.py), [[Security]] |
| Required review | One approving review from someone else before any merge to `main` ([[Repository Access]]) | `main` ruleset |
| CodeRabbit | Its review setup includes a "Sensitive data" check (a bot, so it adds to the human review and doesn't replace it) | [.coderabbit.yaml](https://github.com/B-A-D-R-SL/iris/blob/main/.coderabbit.yaml) |

Gap: `secret-scan` runs on every pull request but isn't yet one of the required status checks on `main` (those are `backend`, `frontend`, `pr-policy` and `commit-policy`), so a reviewer has to look at its result. Making it required is a ruleset change only an admin can make. The PR template's checklist doesn't ask about secrets or personal data either; rule 5 and the scan cover that.

## If something slips through

1. Treat a committed secret as leaked: revoke or rotate it first (Key Vault, Azure, GitHub), then remove it from the code.
2. Tell an admin ([[Repository Access]]) the same day.
3. Real personal data in the repository would be a confidentiality incident under Law 25: it is reported to B.A.D.R., which keeps the register (PRV-08, [[Privacy & Data Protection]]). Since Release 1 uses fictional data only, none is expected.
