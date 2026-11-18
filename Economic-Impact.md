How Iris creates value without making money, what it would cost to build, and who pays to run it. Detailed costs are on [[Budget]] and [[Cloud Cost Estimation]].

**Draft approved by B.A.D.R.** (Nadia Misraoui, General Coordinator), recorded by the team on November 17, 2026.

Status on November 17, 2026.

## Does Iris make money?

No, by design. Households never pay, B.A.D.R. is a nonprofit, Iris sells no data and shows no advertising, and partner stores don't pay to donate. Its value is **measurable impact**: the goods it puts in the hands of households that need them, and the staff time it saves B.A.D.R. That impact supports B.A.D.R.'s grant applications, which is how the service is funded in the long run.

## Measuring the value redistributed

- **Each listing has a value.** Stores can enter an estimated value. If they leave it empty, Iris uses the category's default value × quantity ([US-40](https://github.com/B-A-D-R-SL/iris/issues/511)).
- **Iris adds it up.** The value redistributed is the sum of the estimated value of **picked-up** units for a date range, by category ([US-72](https://github.com/B-A-D-R-SL/iris/issues/564)). A reservation that was never collected doesn't count.
- **B.A.D.R. can report it.** A dashboard for any date range ([US-70](https://github.com/B-A-D-R-SL/iris/issues/562)) and a CSV export for grant applications ([US-71](https://github.com/B-A-D-R-SL/iris/issues/563)). Both show totals only, never names; small totals are checked so they can't identify a household.

The total is an estimate of retail value. It is not revenue, a tax receipt, or a measured saving for households, and the reports say so.

### Default value per category

These are starting estimates set by the team, not official prices ([business rules](https://github.com/B-A-D-R-SL/iris/blob/main/docs/02-requirements/business-rules.md)). B.A.D.R. will validate them in more depth before they appear in a grant report, and review them once a year so they follow inflation and changes in food and goods prices. An admin changes a value in the category settings, without new code, and the reports then use the new value.

| Category | Food | Default value |
| --- | --- | --- |
| Fruits and vegetables | Yes | $5 |
| Bakery | Yes | $4 |
| Dairy and eggs | Yes | $6 |
| Meat and fish | Yes | $10 |
| Prepared meals | Yes | $8 |
| Dry goods | Yes | $4 |
| Canned goods | Yes | $3 |
| Frozen food | Yes | $7 |
| Beverages | Yes | $3 |
| Baby food | Yes | $5 |
| Personal hygiene | No | $5 |
| Household cleaning | No | $5 |
| Baby care | No | $8 |
| Clothing | No | $10 |
| School supplies | No | $5 |
| Other | No | $5 |

### Other measurable impact

- **Households served:** approved files and completed pickups per month (totals only).
- **Staff time:** intake time per household, before and after Iris, measured with B.A.D.R. during the pilot ([[Societal Impact]]).

## What Iris would cost if built by paid developers

The students are not paid. From the [[Budget]] page: Release 1 took about **768 hours** (546.5 hours of estimated issue time, plus meetings, review and documentation).

| Scenario | Rate (CAD/h) | Release 1 labour |
| --- | --- | --- |
| Junior employees | 33.35 (29.00 wage + 15% employer costs) | about 25,600 CAD |
| Employees at the Montréal median wage | 52.52 (45.67 + 15%) | about 40,300 CAD |
| Junior consultants | 75.00 | about 57,600 CAD |

Wages are from [Job Bank, NOC 21232, Montréal](https://www.jobbank.gc.ca/marketreport/wages-occupation/22531/22446); the employer-cost and consultant rates are the team's assumptions. Releases 2 and 3 are not priced yet; each iteration adds its own estimate on its summary page.

## Running cost and who pays

| Item | Cost | Paid by |
| --- | --- | --- |
| Production hosting, Azure Canada East | About 34 USD a month at minimum size, 80 USD with headroom (about 413 to 959 USD a year) | B.A.D.R.'s Microsoft nonprofit grant, USD 2,000 a year of Azure credit ([Microsoft nonprofit offer](https://www.microsoft.com/en-us/nonprofits/azure)), once Microsoft validates B.A.D.R. (below) |
| Staging | About 13 to 33 USD a month | Goal: the same B.A.D.R. grant, in Canada East. Worst-case fallback: the Azure for Students 100 USD credit ([[Deployment Plan]]) |
| AI notice reading (Release 2) | Not priced yet: depends on the provider ([ADR 0005](https://github.com/B-A-D-R-SL/iris/blob/main/docs/adr/0005-notice-reading.md)) | B.A.D.R., funding discussed at kickoff ([#591](https://github.com/B-A-D-R-SL/iris/issues/591)) |
| AI tools for the team | 1,000 CAD in gift cards | B.A.D.R. (November 2, 2026) |
| GitHub, CodeRabbit, SonarQube Cloud | 0 | Free tiers for public repositories |

The nonprofit credit covers hosting even at the larger size. Azure budget alerts notify but don't stop charges, so someone at B.A.D.R. must own them.

## Keeping it running after the course

- B.A.D.R. owns the Azure subscription, the domain and every service account.
- One container and one database keep maintenance small ([[Deployment Infrastructure]]); a French admin guide comes with the handover (Release 3).
- **Maintenance after April 2027 is B.A.D.R.'s decision.** B.A.D.R. is considering hiring a company to maintain and secure Iris once it is deployed; the discussion is ongoing (B.A.D.R., November 17, 2026). The credit pays for hosting, not for that work.
- **The grant is not in question, only Microsoft's validation.** B.A.D.R. qualifies, but Microsoft refused its nonprofit validation four times without a reason. B.A.D.R., with @ammarranko's help, opened a second support case on November 14, 2026; it has been escalated and an answer is expected soon ([[Deployment Plan]]).
- **Still to confirm once the grant is active:** its renewal date, who at B.A.D.R. receives the Azure billing alerts, and what happens if the grant ends.

## Review record

SET-31 ([#590](https://github.com/B-A-D-R-SL/iris/issues/590)). Teammate review: pending. Record the reviewer, the date and a link to their review comment on #590 here.
