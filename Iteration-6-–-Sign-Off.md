**Release 2** · Iteration 6, December 2 to 15, 2026

The 9 user stories of Iteration 6 were pre-approved by B.A.D.R. at the [November 11, 2026 meeting](Meeting-Minutes#november-11-2026), its last meeting with the team, where the team went through all the user stories ([[Iteration 4 – Stakeholder Review]]). There is no written sign-off; this page, written on December 23, 2026, is the record of the approval.

The `signed-off` label records this pre-approval. It was added to all nine stories on December 4, 2026, before their code was merged (December 6 to 15). The finished screens still have to be shown to B.A.D.R., at the review planned for January 18 or 19, 2027 ([[Iteration 6 – Stakeholder Review]]).

How sign-off works is described on [[Acceptance Criteria]]: each story's acceptance criteria are listed in its issue, and the approval is recorded with the `signed-off` label.

| Story | Pull requests | Acceptance criteria | `signed-off` label |
| --- | --- | --- | --- |
| [US-02 Create a household account](https://github.com/B-A-D-R-SL/iris/issues/426) | [#811](https://github.com/B-A-D-R-SL/iris/pull/811) | 3 of 3 built: required fields and password rules; email confirmed by a 24-hour link; beneficiary account with no household yet | Yes, December 4 |
| [US-06 Store manager invites store staff](https://github.com/B-A-D-R-SL/iris/issues/433) | [#828](https://github.com/B-A-D-R-SL/iris/pull/828) | 2 of 2 built: invitations for their own store only; staff can be removed from the store (see note) | Yes, December 4 |
| [US-27 Status and expiry on the home screen](https://github.com/B-A-D-R-SL/iris/issues/482) | [#827](https://github.com/B-A-D-R-SL/iris/pull/827) | 2 of 2 built: status, expiry date and days left; banner 30 days before, with a renew button that is disabled until renewal exists | Yes, December 4 |
| [US-28 Expired files limited automatically](https://github.com/B-A-D-R-SL/iris/issues/483) | [#835](https://github.com/B-A-D-R-SL/iris/pull/835), [#839](https://github.com/B-A-D-R-SL/iris/pull/839) | 3 of 3 built: nightly job at 02:00; no reservation when renewal is needed or the file is suspended; history stays visible | Yes, December 4 |
| [US-42 QR code and confirmation email](https://github.com/B-A-D-R-SL/iris/issues/518) | [#829](https://github.com/B-A-D-R-SL/iris/pull/829) | 2 of 2 built: QR code with the reservation and its code; email with store, address, window and code only | Yes, December 4 |
| [US-43 Cancel a reservation](https://github.com/B-A-D-R-SL/iris/issues/519) | [#838](https://github.com/B-A-D-R-SL/iris/pull/838) | 2 of 2 built: units return before the window; during the window it is allowed and marked as a late cancellation | Yes, December 4 |
| [US-46 Close reservations when the window ends](https://github.com/B-A-D-R-SL/iris/issues/525) | [#832](https://github.com/B-A-D-R-SL/iris/pull/832) | 2 of 3 built: missed reservations and past listings closed every 15 minutes. The strike moved to [US-54](https://github.com/B-A-D-R-SL/iris/issues/534) | Yes, December 4 |
| [US-58 Pickup window reminder](https://github.com/B-A-D-R-SL/iris/issues/542) | [#816](https://github.com/B-A-D-R-SL/iris/pull/816) | 1 of 1 built: sent when the pickup window opens | Yes, December 4 |
| [US-61 Failed emails listed for staff](https://github.com/B-A-D-R-SL/iris/issues/545) | [#836](https://github.com/B-A-D-R-SL/iris/pull/836) | 1 of 1 built: recipient and template shown, without the content | Yes, December 4 |

The tests for each story's criteria are in its pull requests and listed by area on [[Iteration 6 – Unit Testing]].

## Notes

- **US-28 was closed twice.** The first pull request ([#835](https://github.com/B-A-D-R-SL/iris/pull/835)) only added tests. The issue was closed on December 15, then reopened the same evening because the nightly job was missing, and closed again once [#839](https://github.com/B-A-D-R-SL/iris/pull/839) had added it.
- **US-06 has a limit.** A manager who has accepted an invitation can't be removed by another manager. This needs the deactivation of accounts by an admin ([US-05](https://github.com/B-A-D-R-SL/iris/issues/432), Iteration 8).
- **US-61 is not verified with the real service.** The reports of undelivered emails were tested with signed messages in CI. The live connection with Azure needs the staging environment.
- **Issue checkboxes.** The criteria are ticked in US-02 only. The owners of the other eight stories should tick theirs to match this page.

## Other sign-offs

- Release 1: [[Iteration 1 – Sign-Off]], [[Iteration 2 – Sign-Off]], [[Iteration 3 – Sign-Off]], [[Iteration 4 – Sign-Off]]
- Release 2: [[Iteration 5 – Sign-Off]], 8 stories; this page, 9 stories
