What B.A.D.R. saw and said during Iteration 4 (November 4 to 17, 2026), and what the team decided. The stakeholder and her role are described on [[Stakeholder]]. The Iteration 3 check-in is on [[Iteration 3 – Stakeholder Review]].

## Meeting with B.A.D.R., November 11, 2026

- **Format:** 30 minutes. The notes are in [[Meeting Minutes]] (November 11). The minutes do not list who attended.
- **Context:** the follow-up the team planned at the November 2 check-in, held once the main flows and the colour palette (SET-34, merged November 11) were in place.

### What B.A.D.R. said

- The visual design is calm, non-aggressive and pleasant to look at.
- B.A.D.R. suggested SMS notifications (Mailchimp was mentioned).
- B.A.D.R. asked for space to acknowledge the financial support of the City of Montréal and the City of Saint-Léonard, with their logos.
- B.A.D.R. appreciated the team's work and said it remains available to help.

### What the team explained

The minutes record these points as discussed. The status column says what is built on `main` on November 17, 2026.

| Point in the minutes | Status in Release 1 |
| --- | --- |
| No hard limit on the number of stores or users | No such limit exists in the code |
| A "forbidden list" lets B.A.D.R. block categories so no store can list them | Built: prohibited categories are refused when posting ([US-34](https://github.com/B-A-D-R-SL/iris/issues/497)) |
| Stores can change reservations | Stores confirm pickups ([US-44](https://github.com/B-A-D-R-SL/iris/issues/520)); there is no screen for a store to change a reservation |
| Staff review files, see creation and update dates, validate statuses | Built for walk-in files ([US-17](https://github.com/B-A-D-R-SL/iris/issues/461), [US-18](https://github.com/B-A-D-R-SL/iris/issues/466), [US-32](https://github.com/B-A-D-R-SL/iris/issues/487), [US-63](https://github.com/B-A-D-R-SL/iris/issues/551)) |
| Automated annual renewal reminder emails | The email system ([US-57](https://github.com/B-A-D-R-SL/iris/issues/538)) has an expiry reminder template; reminders on a schedule are later work |
| Automated SMS notifications | Not built. Opened as [US-94 #747](https://github.com/B-A-D-R-SL/iris/issues/747), not scheduled yet |
| Advanced rules, automated messages and final visuals targeted for February | Matches the Release 2 date, February 5, 2027 ([[Release 2 Overview]]) |

The SMS line in the minutes describes something that does not exist yet; the table above is the accurate status.

### Decisions on B.A.D.R.'s requests

| Request | Issue | Decision |
| --- | --- | --- |
| SMS notifications | [US-94 #747](https://github.com/B-A-D-R-SL/iris/issues/747) | Not in Release 1. Opened on November 17, 2026 as a "Could" story; its acceptance criteria cover consent, the provider and its cost. Not scheduled yet. |
| City of Montréal and City of Saint-Léonard acknowledgement, partner logos | [US-95 #748](https://github.com/B-A-D-R-SL/iris/issues/748) | Ammar said in the meeting that a partners and sponsors section can show these logos and the participating stores. Opened on November 17, 2026 as a "Should" story; not scheduled yet. The logos and permission to use them come from B.A.D.R. ([[Copyright & IP]]). |
| Follow-up meeting when more is ready | None | Iteration 5 review by December 1, 2026 ([[Iteration 5 – Plan]]); the Release 2 rules, messages and visuals are reviewed in February 2027. |

## Sign-off

The 11 Iteration 4 user stories were approved verbally by B.A.D.R. at the November 11, 2026 meeting, where the team went through all the user stories. The table of stories, pull requests and labels is on [[Iteration 4 – Sign-Off]]. Earlier iterations: [[Iteration 3 – Sign-Off]], [[Iteration 2 – Sign-Off]], [[Iteration 1 – Sign-Off]].
