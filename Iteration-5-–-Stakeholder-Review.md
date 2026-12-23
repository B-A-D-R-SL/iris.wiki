B.A.D.R.'s involvement during Iteration 5 (November 18 to December 1, 2026). The stakeholder and her role are described on [[Stakeholder]].

No meeting with B.A.D.R. is recorded in this window. The last one on [[Meeting Minutes]] is November 11, 2026 ([[Iteration 4 – Stakeholder Review]]). [[Iteration 5 – Plan]] asked for a review by December 1, 2026; neither the repository nor the wiki has a record of it. This page was written on December 23, 2026 from the GitHub history.

## What B.A.D.R. contributed

- **US-93** ([#704](https://github.com/B-A-D-R-SL/iris/issues/704)), which links a walk-in household to its account, was signed off by B.A.D.R. It has carried the `signed-off` label since November 25, 2026, the day it was merged ([[Iteration 5 – Sign-Off]]).
- **The requests of November 11** became issues on November 17, and [[Release 2 – Plan]] gives each one a place:

| Request | Issue | Decision |
| --- | --- | --- |
| Partner and funder logos (City of Montréal, City of Saint-Léonard) | [US-95 #748](https://github.com/B-A-D-R-SL/iris/issues/748) | Stretch item of Iteration 8. B.A.D.R. provides the logos and the permission to use them ([[Copyright & IP]]) |
| SMS notifications | [US-94 #747](https://github.com/B-A-D-R-SL/iris/issues/747) | Moved to Release 3 (tentative), as a "Could" story |

## Ready to show at the next review

All eight stories are on `main` and run locally with Docker Compose:

| What B.A.D.R. can see | Story |
| --- | --- |
| Staff link a walk-in household to an account at the counter, or send its invitation again; the household then browses and reserves | [US-93](https://github.com/B-A-D-R-SL/iris/issues/704) |
| A household sees its past and upcoming pickups | [US-48](https://github.com/B-A-D-R-SL/iris/issues/527) |
| Anyone resets a forgotten password, and switches between French and English on every page | [US-03](https://github.com/B-A-D-R-SL/iris/issues/427), [US-08](https://github.com/B-A-D-R-SL/iris/issues/435) |
| A store manager edits the phone, email, opening hours and pickup instructions of their store | [US-15](https://github.com/B-A-D-R-SL/iris/issues/455) |
| A listing has an estimated value, entered by the store or taken from its category | [US-40](https://github.com/B-A-D-R-SL/iris/issues/511) |
| The privacy page explains in French and English what Iris does with personal information | [US-73](https://github.com/B-A-D-R-SL/iris/issues/566) |

US-59 ([#543](https://github.com/B-A-D-R-SL/iris/issues/543)) has no screen: it adds tests that keep income, scores and dates of birth out of every email.

## To confirm with B.A.D.R.

- **Release 2 stays private.** The plan is an Azure deployment with fictional data for the team and B.A.D.R. staff, with the pilot with real households in Release 3. This was to be confirmed at the Iteration 5 review ([[Release 2 – Plan]]).
- **The name of the privacy officer.** The acceptance criteria of US-73 and [[Legal & Ethical Issues]] name Nadia Misraoui, but the privacy page on `main` shows another B.A.D.R. contact. [The difference was raised in the review of #805](https://github.com/B-A-D-R-SL/iris/pull/805#discussion_r4733109525) and no decision is recorded.

## What is not recorded

- No demonstration of the Iteration 5 work to B.A.D.R., and no feedback on it.
- No reply from Microsoft on B.A.D.R.'s nonprofit grant, which the staging environment depends on ([[Deployment Plan]]).

The next review is planned for January 18 or 19, 2027 ([SET-40 #893](https://github.com/B-A-D-R-SL/iris/issues/893)).

## Sign-off

The table of stories, pull requests and labels is on [[Iteration 5 – Sign-Off]].
