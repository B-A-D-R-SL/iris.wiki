What Release 1 would have cost if the team had been paid, what hosting costs, and who pays for what.

Reviewed: November 17, 2026.

## Funding

- During Iteration 1, the team and B.A.D.R. discussed and secured funding for the recurring costs: Azure hosting and AI services ([#591](https://github.com/B-A-D-R-SL/iris/issues/591)).
- B.A.D.R. signed a Sponsorship Acknowledgement form (see [[Stakeholder]]).
- On November 2, 2026, B.A.D.R. gave the team $1,000 in gift cards ($100 per team member) to help fund the AI tools the team uses (see [[Iteration 3 – Stakeholder Review]]).

### Who pays for hosting

| Environment | Subscription | Who pays | Status on November 17, 2026 |
| --- | --- | --- | --- |
| Staging | The goal is B.A.D.R.'s own subscription, once its grant comes through. Until then: Azure for Students, owned by Ammar Ranko ([[Deployment Plan]]) | On B.A.D.R.'s subscription: the nonprofit grant. On the student subscription: its 100 USD credit (no credit card; Azure stops services when the credit runs out); the SET-17 ADR caps staging at 15 USD a month so the credit lasts six months. Fallback, if there is still no answer by Iteration 6: a larger paid database on the student subscription, which would use up the credit in much less than six months. | Resource group, Key Vault and email service exist. The database could not be created in either allowed region, so staging was not deployed ([staging setup](https://github.com/B-A-D-R-SL/iris/blob/main/docs/guides/azure-staging.md)). |
| Production | B.A.D.R.'s own Azure subscription, Canada East (SET-24, [#415](https://github.com/B-A-D-R-SL/iris/issues/415)) | B.A.D.R.'s Microsoft nonprofit credit, USD 2,000 per year ([ADR 0001](https://github.com/B-A-D-R-SL/iris/blob/main/docs/adr/0001-tech-stack.md), [SET-17 ADR](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-architecture/adr-set17-student-staging.md)) | Not created. Microsoft refused B.A.D.R.'s nonprofit validation four times without giving a reason. B.A.D.R., with the help of @ammarranko, opened a second support case on November 14, 2026 (severity C); Microsoft has not replied yet. B.A.D.R. qualifies for the grant; the delay is Microsoft's validation. The team is confident it will come through and expects an answer very soon ([[Deployment Plan]]). |

The production estimate (about 413 USD a year at minimum size, about 959 USD with headroom) fits inside the nonprofit credit. Details: [[Cloud Cost Estimation]].

## Release 1 cost if the team were paid

The team is not paid. This estimates what Release 1 (Iterations 1 to 4, up to November 17, 2026) would have cost if the same work had been done by employees or consultants.

### Hours

The team estimates every story and setup/fix task with an "Ideal time" in the issue body. The figures below are the sum of those values for the issues in the Release 1 milestones ([Iteration 1](https://github.com/B-A-D-R-SL/iris/milestone/31) to [Iteration 4](https://github.com/B-A-D-R-SL/iris/milestone/34)), read with `gh api` and a regex on November 17, 2026.

| Work | Issues | Hours | Basis |
| --- | --- | --- | --- |
| User stories, closed | 20 | 190.0 | Ideal time in the issue |
| Setup (SET) and fix (FIX) tasks, closed | 54 | 356.5 | Ideal time in the issue |
| Story subtasks (T-…) | 84 | 0 | No separate estimate; they are part of their story's time |
| Kickoff epic and individual learning (LLL) issues | 4 | 0 | No estimate in the issue |
| **Tracked work** | | **546.5** | |
| Team meetings | | 100.0 | Assumption: 10 weekly meetings of 1 hour with 10 people. The [[Meeting Minutes]] record 5 of them. |
| Meetings with B.A.D.R. | | 12.0 | Assumption: 4 meetings of 1 hour with 3 team members |
| Code review, wiki and reports not in issues | | 109.3 | Assumption: 20% of tracked work |
| **Total** | | **767.8, rounded to 768** | |

Three Release 1 issues that closed late on November 17 (FIX-32 #739, FIX-33 #740, SET-31 #590, 14 hours together) are left out: the hours were counted before they closed. "Ideal time" is uninterrupted time, so real effort was probably higher; the 20% allowance covers only part of that.

### Rates

- Source: [Job Bank, Software developers and programmers (NOC 21232), Montréal region](https://www.jobbank.gc.ca/marketreport/wages-occupation/22531/22446), wages updated November 19, 2025, checked November 17, 2026: low 29.00 $/h, median 45.67 $/h, high 67.31 $/h (CAD).
- Junior employee: the low wage, 29.00 $/h. A student team is closest to this.
- Employer costs: assumption of +15% on wages (Quebec Pension Plan, EI, QPIP, health services fund, CNESST, vacation pay). Not taken from a published source.
- Consultant: assumption of 75 $/h, a typical billed rate for a junior consultant in Montréal. Not taken from a published source.

### Formula and result

Labour cost = total hours × hourly rate (× 1.15 for employees).

| Scenario | Rate (CAD/h) | Hours | Labour cost (CAD) |
| --- | --- | --- | --- |
| Junior employees | 29.00 × 1.15 = 33.35 | 768 | 25,613 |
| Employees at the median wage | 45.67 × 1.15 = 52.52 | 768 | 40,335 |
| Junior consultants | 75.00 | 768 | 57,600 |

### Other Release 1 costs

| Item | Cost | Note |
| --- | --- | --- |
| Azure hosting | 0 | Nothing was deployed. The existing resource group, Key Vault and email service are on the student credit; actual credit use was not checked. Had staging run for the last two months of the release, it would have cost about 58 to 66 USD at pay-as-you-go prices ([[Cloud Cost Estimation]]). |
| AI tools | 1,000 CAD | B.A.D.R.'s gift cards, see Funding |
| GitHub (repository, Actions, GHCR, wiki, project board) | 0 | Public repository |
| CodeRabbit | 0 | Open-source tier for public repositories |
| SonarQube Cloud | 0 | Free plan for public projects |
| Figma | 0 | Free/education plan (assumption: no team member paid) |

**Release 1 total, junior employee scenario:** 25,613 + 1,000 = about **26,600 CAD**, plus hosting if staging had run.

## Tools

CodeRabbit is free for us: the repository is public, so its open-source tier applies.
