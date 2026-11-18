The team's meetings with B.A.D.R. during Release 1, and how each one fed the requirements. The stakeholder and the Product Owner role are on [[Stakeholder]]; team meetings are on [[Meeting Minutes]]. This page only reports what those records show. Where a record has no date or attendee list, it says so.

## Summary

| When | Meeting | Record |
| --- | --- | --- |
| September 2026, before September 28 (no exact date recorded) | First contact and requirements gathering | [#591](https://github.com/B-A-D-R-SL/iris/issues/591), [[Iteration 1 – Summary]], [[Contributions]] |
| November 2, 2026 | Informal Iteration 3 check-in, in person, 1 hour | [[Iteration 3 – Stakeholder Review]] |
| November 11, 2026 | Review meeting with B.A.D.R., 30 minutes | [Meeting minutes](Meeting-Minutes#november-11-2026) |

## Iteration 1: first contact and requirements

**Records:** kickoff issue [#591](https://github.com/B-A-D-R-SL/iris/issues/591) (written on October 8, 2026, after the fact), Ammar Ranko's entry on [[Contributions]], [[Stakeholder]]. No minutes were taken, and none of these records give dates or attendees for the meetings themselves.

What the records say happened:

- Ammar Ranko made the first contact with B.A.D.R. and was the team's main contact with its General Coordinator, who became the Product Owner.
- The team met B.A.D.R. to understand its goals, expectations and constraints, and collected functional and non-functional requirements.
- The Stakeholder Responsibilities and Liability Limitation form and the Sponsorship Acknowledgement form were signed and submitted to the instructor, who approved the project on **September 28, 2026**.
- Funding for Azure hosting and AI services was discussed.

How it fed the requirements:

| Outcome | Where it went |
| --- | --- |
| Who decides what: B.A.D.R. sets eligibility, redistribution and priority rules; the team builds | [[Stakeholder Responsibilities]] |
| Scope and backlog: epics, user stories and tasks | [[User Stories]], [[Functional Requirements]] |
| Privacy and data in Canada, as constraints | [[Non-Functional Requirements]], [[Privacy & Data Protection]] |
| Tech stack chosen with the Azure funding in mind | [ADR 0001](https://github.com/B-A-D-R-SL/iris/blob/main/docs/adr/0001-tech-stack.md) |

The October 5 team meeting then listed "Determine whether an NDA is required" as a next step; see [[NDA]].

## November 2, 2026: Iteration 3 check-in

**Present:** Nadia Misraoui (Product Owner) and Ammar Ranko. Informal, not the official review. Full notes: [[Iteration 3 – Stakeholder Review]].

- The team showed its progress, the main user flows and the current state of the application.
- Feedback: the flows follow the plans agreed with B.A.D.R., and she likes the direction of the project.
- B.A.D.R. gave the team $1,000 in gift cards ($100 per member) toward AI tools ([[Budget]]).
- Effect on requirements: none changed; it confirmed the planned flows. The next day's team meeting ([November 3](Meeting-Minutes#november-3-2026)) decided to arrange a full stakeholder meeting and kept SET-31 ([#590](https://github.com/B-A-D-R-SL/iris/issues/590)) pending a stakeholder discussion.

On [November 10](Meeting-Minutes#november-10-2026), the team planned a document listing all user stories for the sponsor to review and sign (Danial Kouba and Firas Al Haddad). Stories B.A.D.R. accepts carry the `signed-off` label ([[User Stories]]).

## November 11, 2026: review meeting

**Duration:** 30 minutes. The minutes name Ammar Ranko on the team side and don't list other attendees.

| Topic | What the minutes record | Effect on requirements |
| --- | --- | --- |
| Visual design | B.A.D.R. found the colours calm and pleasant | Confirms the palette ([SET-33 #651](https://github.com/B-A-D-R-SL/iris/issues/651)) |
| Notifications | B.A.D.R. suggested SMS notifications and mentioned Mailchimp | Not in the backlog yet: [ES-08 Notifications](https://github.com/B-A-D-R-SL/iris/issues/537) covers email only. Needs a story. |
| No capacity limits | No hard limit on the number of merchants or users | Consistent with the current design; no change |
| Forbidden list | B.A.D.R. can block products or categories (for example under Ministry of Health rules) so no store can list them | Already built: [SET-12 #403](https://github.com/B-A-D-R-SL/iris/issues/403), [US-34 #497](https://github.com/B-A-D-R-SL/iris/issues/497) |
| Merchant controls | Merchants can modify reservations | Store-side pickup stories are in [ES-06 Reservations & pickup #512](https://github.com/B-A-D-R-SL/iris/issues/512) (for example [US-38 #509](https://github.com/B-A-D-R-SL/iris/issues/509), [US-45 #524](https://github.com/B-A-D-R-SL/iris/issues/524)); none lets a store edit a reservation yet, so this needs checking against the backlog |
| Admin side | Reviewing files, statuses and annual renewal reminders | Planned: [US-29 Expiry reminders #484](https://github.com/B-A-D-R-SL/iris/issues/484), [US-30 Renew #485](https://github.com/B-A-D-R-SL/iris/issues/485) |
| Phase 2 | Advanced rules, automated messages and final visuals targeted for February, with a B.A.D.R. review then | Matches Release 2 (February 5, 2027) on [[Release Strategy]] |
| Municipal acknowledgments | B.A.D.R. asked for a mention or logo for the financial support of the City of Montréal and the City of Saint-Léonard; Ammar confirmed a partners and sponsors section can show them with participating stores | Not in the backlog yet. Needs a story; logo permissions on [[Copyright & IP]]. |

Next B.A.D.R. reviews: the Iteration 5 review by December 1, 2026 ([[Iteration 5 – Plan]]), and the Release 2 rules, messages and visuals in February 2027.

## Follow-ups not yet in GitHub

| Follow-up | From |
| --- | --- |
| Story for SMS notifications (provider choice, consent, cost) | November 11 |
| Story for a partners and sponsors section with the two cities' logos | November 11 |
| Phase 2 validation meeting with B.A.D.R. | November 11, planned for February 2027 |
