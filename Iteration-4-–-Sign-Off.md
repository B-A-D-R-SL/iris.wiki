**Release 1** · Iteration 4, November 4 to 17, 2026

The 11 user stories of Iteration 4 were approved verbally by B.A.D.R. at the [November 11, 2026 meeting](Meeting-Minutes#november-11-2026), where the team showed the application and went through all the user stories ([[Iteration 4 – Stakeholder Review]]). There is no written sign-off; this page, written on November 17, 2026, is the record of the approval.

How sign-off works is described on [[Acceptance Criteria]]: each story's acceptance criteria are listed in its issue, and the approval is recorded with the `signed-off` label.

| Story | Pull requests | Acceptance criteria | `signed-off` label |
| --- | --- | --- | --- |
| [US-04 Accept an invitation and set a password](https://github.com/B-A-D-R-SL/iris/issues/428) | [#657](https://github.com/B-A-D-R-SL/iris/pull/657) | Approved as met | Yes |
| [US-13 Admin reviews partner applications](https://github.com/B-A-D-R-SL/iris/issues/447) | [#665](https://github.com/B-A-D-R-SL/iris/pull/665), [#674](https://github.com/B-A-D-R-SL/iris/pull/674) | Approved as met | Yes |
| [US-14 Admin edits or deactivates a store](https://github.com/B-A-D-R-SL/iris/issues/452) | [#710](https://github.com/B-A-D-R-SL/iris/pull/710) | Approved as met | Yes |
| [US-18 Walk-in registration: notices and approval](https://github.com/B-A-D-R-SL/iris/issues/466) | [#661](https://github.com/B-A-D-R-SL/iris/pull/661), [#675](https://github.com/B-A-D-R-SL/iris/pull/675), [#698](https://github.com/B-A-D-R-SL/iris/pull/698) | Approved as met | Yes |
| [US-25 Catch duplicate households](https://github.com/B-A-D-R-SL/iris/issues/477) | [#660](https://github.com/B-A-D-R-SL/iris/pull/660) | Approved as met | Yes |
| [US-32 Suspend or reactivate a file](https://github.com/B-A-D-R-SL/iris/issues/487) | [#669](https://github.com/B-A-D-R-SL/iris/pull/669) | Approved as met | Yes |
| [US-36 Browse listings](https://github.com/B-A-D-R-SL/iris/issues/504) | [#659](https://github.com/B-A-D-R-SL/iris/pull/659), [#685](https://github.com/B-A-D-R-SL/iris/pull/685) | Approved as met (see note) | Yes |
| [US-41 Reserve a unit](https://github.com/B-A-D-R-SL/iris/issues/513) | [#691](https://github.com/B-A-D-R-SL/iris/pull/691) | Approved as met (see note) | Yes |
| [US-44 Confirm pickup by scan or code](https://github.com/B-A-D-R-SL/iris/issues/520) | [#684](https://github.com/B-A-D-R-SL/iris/pull/684), [#686](https://github.com/B-A-D-R-SL/iris/pull/686) | Approved as met | Yes |
| [US-57 Email system and core emails](https://github.com/B-A-D-R-SL/iris/issues/538) | [#697](https://github.com/B-A-D-R-SL/iris/pull/697) | Approved as met | Yes |
| [US-63 Find a household](https://github.com/B-A-D-R-SL/iris/issues/551) | [#662](https://github.com/B-A-D-R-SL/iris/pull/662) | Approved as met | Yes |

The tests for each story's criteria are in its pull requests and listed by area on [[Iteration 4 – Unit Testing]].

## Notes

- **Browse and reserve (US-36, US-41)** are implemented and tested through the API. In a running instance no household can use them yet, because an approved walk-in household's account is not linked to its file. Linking is [US-93](https://github.com/B-A-D-R-SL/iris/issues/704), planned for Iteration 5.
- **Issue checkboxes.** In most of these issues the acceptance-criteria checkboxes and the definition-of-done boxes have not been ticked. This page is the approval record; the owners should tick the boxes to match it.
- **Labels.** All 20 Release 1 stories carry the `signed-off` label: US-11 (Iteration 2), the 8 Iteration 3 stories and the 11 above. Ten labels were added on November 14 and the other ten on November 17, when this record was written.

## All Release 1 sign-offs

- [[Iteration 1 – Sign-Off]]: planning deliverables
- [[Iteration 2 – Sign-Off]]: US-11 and the setup work
- [[Iteration 3 – Sign-Off]]: 8 stories
- Iteration 4: this page, 11 stories
