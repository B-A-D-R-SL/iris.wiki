**Release 2** · Iteration 5, November 18 to December 1, 2026

The user stories of Iteration 5 were pre-approved by B.A.D.R. at the [November 11, 2026 meeting](Meeting-Minutes#november-11-2026), its last meeting with the team, where the team went through all the user stories ([[Iteration 4 – Stakeholder Review]]). US-93 was opened three days later to complete US-18 (walk-in registration), which B.A.D.R. approved at the same meeting ([[Iteration 4 – Sign-Off]]). There is no written sign-off; this page, written on December 23, 2026, is the record of the approval.

The `signed-off` label records this pre-approval. It was added to US-93 on November 25, 2026, the day it was merged, and to the other seven stories on December 4, 2026. The finished screens still have to be shown to B.A.D.R., at the review planned for January 18 or 19, 2027 ([[Iteration 5 – Stakeholder Review]]).

How sign-off works is described on [[Acceptance Criteria]]: each story's acceptance criteria are listed in its issue, and the approval is recorded with the `signed-off` label.

| Story | Pull requests | Acceptance criteria | `signed-off` label |
| --- | --- | --- | --- |
| [US-03 Reset a forgotten password](https://github.com/B-A-D-R-SL/iris/issues/427) | [#803](https://github.com/B-A-D-R-SL/iris/pull/803) | 2 of 2 built: single-use link valid 60 minutes; same message whether or not the email exists | Yes, December 4 |
| [US-08 Choose French or English](https://github.com/B-A-D-R-SL/iris/issues/435) | [#800](https://github.com/B-A-D-R-SL/iris/pull/800) | 2 of 2 built: switch on every page with French by default; choice saved on the account and used for emails | Yes, December 4 |
| [US-15 Store manager edits store details](https://github.com/B-A-D-R-SL/iris/issues/455) | [#804](https://github.com/B-A-D-R-SL/iris/pull/804) | 2 of 2 built: phone, email, hours and pickup instructions of their own store only; name and address go through an admin | Yes, December 4 |
| [US-40 Estimated value per listing](https://github.com/B-A-D-R-SL/iris/issues/511) | [#808](https://github.com/B-A-D-R-SL/iris/pull/808) | 1 of 1 built: optional value, otherwise the category default multiplied by the quantity | Yes, December 4 |
| [US-48 Pickup history](https://github.com/B-A-D-R-SL/iris/issues/527) | [#801](https://github.com/B-A-D-R-SL/iris/pull/801) | 1 of 1 built: date, store, item, quantity and status | Yes, December 4 |
| [US-59 No sensitive details in emails](https://github.com/B-A-D-R-SL/iris/issues/543) | [#802](https://github.com/B-A-D-R-SL/iris/pull/802) | 2 of 2 built: a test fails if a template contains sensitive data; emails say to sign in for details | Yes, December 4 |
| [US-73 Plain-language privacy page](https://github.com/B-A-D-R-SL/iris/issues/566) | [#805](https://github.com/B-A-D-R-SL/iris/pull/805) | 1 of 2 built as written (see note) | Yes, December 4 |
| [US-93 Link a walk-in household to its Iris account](https://github.com/B-A-D-R-SL/iris/issues/704) | [#798](https://github.com/B-A-D-R-SL/iris/pull/798) | 7 of 7 built | Yes, November 25 |

The tests for each story's criteria are in its pull request and listed by area on [[Iteration 5 – Unit Testing]].

## Notes

- **Privacy page (US-73).** The page exists in French and English with the required content. Its second criterion names Nadia Misraoui as the privacy officer, while the page on `main` shows another B.A.D.R. contact. B.A.D.R. must confirm which name is right; then the page, or the criterion and [[Legal & Ethical Issues]], can be corrected ([[Iteration 5 – Stakeholder Review]]).
- **Issue checkboxes.** The criteria are ticked in US-08, US-73 and US-93 only. The owners of the other five stories should tick theirs to match this page.

## Other sign-offs

- Release 1: [[Iteration 1 – Sign-Off]], [[Iteration 2 – Sign-Off]], [[Iteration 3 – Sign-Off]], [[Iteration 4 – Sign-Off]]
- Release 2: this page, 8 stories; [[Iteration 6 – Sign-Off]], 9 stories
