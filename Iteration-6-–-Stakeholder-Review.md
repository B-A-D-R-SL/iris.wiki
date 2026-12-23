B.A.D.R.'s involvement during Iteration 6 (December 2 to 15, 2026). The stakeholder and her role are described on [[Stakeholder]].

There was no meeting with B.A.D.R. in this window. The last one was the [November 11, 2026 meeting](Meeting-Minutes#november-11-2026) ([[Iteration 4 – Stakeholder Review]]). [[Release 2 – Plan]] allowed this review to be held by email during exams; no such email is recorded. This page was written on December 23, 2026.

## What B.A.D.R. contributed

- **Pre-approval of the stories.** B.A.D.R. pre-approved the 9 user stories of this iteration at the November 11 meeting, where the team went through all the user stories ([[Iteration 6 – Sign-Off]]).

## Decisions made by the team

These change what B.A.D.R. and its households will see, so they are worth showing at the next review.

| Decision | Date | Where |
| --- | --- | --- |
| The confirmation email shows the store name, its address, the pickup window and the pickup code, and no other personal detail | December 3 | [US-42 #518](https://github.com/B-A-D-R-SL/iris/issues/518#issuecomment-7398035192) |
| A file only has to be valid when the household reserves. A reservation made before the file expired stays valid | December 15 | [#838](https://github.com/B-A-D-R-SL/iris/pull/838) (rule BR-RES-006) |
| Closing a missed reservation does not record a strike yet. Strikes come with US-54 in Iteration 8 | December 15 | [US-46 #525](https://github.com/B-A-D-R-SL/iris/issues/525#issuecomment-7752848021) |

## Ready to show at the next review

All nine stories are on `main` and run locally with Docker Compose:

| What B.A.D.R. can see | Story |
| --- | --- |
| A household creates an account and confirms its email with a link | [US-02](https://github.com/B-A-D-R-SL/iris/issues/426) |
| The home screen shows the status of the file, its expiry date and the days left | [US-27](https://github.com/B-A-D-R-SL/iris/issues/482) |
| A file past its expiry date is limited by a nightly job: the household keeps its history but can't reserve | [US-28](https://github.com/B-A-D-R-SL/iris/issues/483) |
| A reservation comes with a QR code and a confirmation email, and a reminder is sent when the pickup window opens | [US-42](https://github.com/B-A-D-R-SL/iris/issues/518), [US-58](https://github.com/B-A-D-R-SL/iris/issues/542) |
| A household cancels a reservation and the units return to the listing | [US-43](https://github.com/B-A-D-R-SL/iris/issues/519) |
| Reservations and listings close by themselves after the pickup window | [US-46](https://github.com/B-A-D-R-SL/iris/issues/525) |
| A store manager invites and removes the store's staff | [US-06](https://github.com/B-A-D-R-SL/iris/issues/433) |
| B.A.D.R. administrators see the emails that could not be delivered | [US-61](https://github.com/B-A-D-R-SL/iris/issues/545) |

## Still open

- The Iteration 6 work has not been shown to B.A.D.R. in a meeting yet, so there is no feedback on it.
- The two points of Iteration 5 are still to be confirmed with B.A.D.R.: Release 2 staying private, and the name of the privacy officer ([[Iteration 5 – Stakeholder Review]]).
- The decision on the Azure subscription, planned for December 2, is not recorded yet ([[Deployment Plan]]).

The next review is planned for January 18 or 19, 2027 ([SET-40 #893](https://github.com/B-A-D-R-SL/iris/issues/893)). It should cover Iterations 5, 6 and 7.

## Sign-off

The table of stories, pull requests and labels is on [[Iteration 6 – Sign-Off]].
