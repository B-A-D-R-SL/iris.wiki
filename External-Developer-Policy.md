How someone outside the team can contribute to Iris. The repository is public under the [[MIT License]], so anyone can read it, fork it and propose changes. Team members follow [[Code Contribution Policy]] instead.

## How to contribute

1. **Open an issue first.** Describe the bug or idea. A team member labels it and, if it fits the plan, gives it an ID such as `FIX-33`. Commit subjects must start with that ID (for example `FIX-25 fix(deps): ...`) and the pull request must say `Closes #<issue>`; the `commit-policy` and `pr-policy` checks fail otherwise, so start here.
2. **Fork and branch.** Outsiders can't push to the repository; work on a fork.
3. **Follow the project rules:** the [ten review rules](https://github.com/B-A-D-R-SL/iris/blob/main/docs/05-process/review-rules.md), [[Naming Conventions]], commit subjects as checked by [.githooks/commit-msg](https://github.com/B-A-D-R-SL/iris/blob/main/.githooks/commit-msg), and tests for what you change, including an error or edge case.
4. **Declare AI use.** Put the AI contribution line at the top of every source file you add or change (`No substantial AI-generated code`, `Below 50% AI-generated` or `50% or more AI-generated`) and fill in the AI section of the PR ([AGENTS.md](https://github.com/B-A-D-R-SL/iris/blob/main/AGENTS.md)). Don't edit `AI_USAGE.md`.
5. **Open a pull request** to `main` with the [PR template](https://github.com/B-A-D-R-SL/iris/blob/main/.github/pull_request_template.md), filled in completely.
6. **Review.** CI on a first-time outside contributor's pull request runs only after a team member approves it (the repository requires approval for all outside contributors). A team member must approve the pull request with a substantive review; CodeRabbit comments don't count. Merges are merge commits only.

By submitting a pull request you license your contribution under the MIT licence (inbound = outbound, see [[Copyright & IP]]) and confirm you have the right to do so.

## Never include

- **Real personal data** of anyone: no real names, addresses, incomes, notices of assessment or screenshots of them, in code, tests, issues or attachments. Use the fictional seed data ([[Privacy & Data Protection]]).
- **Secrets** of any kind. Every pull request is scanned by gitleaks ([[Private Repository Policy]]).
- B.A.D.R. logos or content not already in the repository ([[Copyright & IP]]).

## Security problems

Don't open a public issue. Report it privately through the repository's **Security** tab → **Report a vulnerability** (GitHub private vulnerability reporting is turned on). An admin ([[Repository Access]]) answers. The repository has no `SECURITY.md` yet; until it does, this page is the reporting policy. Don't test against a deployed Iris without B.A.D.R.'s written permission ([[End User License Agreement]]).

## What outsiders can't access

| Not available | Why |
| --- | --- |
| GitHub Actions secrets and variables | Admins only; GitHub doesn't pass them to workflows started from forks |
| Azure subscription, Key Vault, staging and production | Named team members only ([[Repository Access]]) |
| Real household data | Only people who sign B.A.D.R.'s confidentiality agreement and need it for the pilot ([[NDA]]) |
| The Project Iris board's editing, issue assignment, merging | Team members |

## After April 2027

The team's course ends on April 13, 2027. Who reviews outside contributions after that depends on the handover to B.A.D.R. ([[Repository Retention]]).
