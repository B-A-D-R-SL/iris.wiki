Who Iris helps, who it could hurt, and how the design reduces the harm. Risks are on [[Risks]]; equity is on [[Diversity Statement]].

**Draft approved by B.A.D.R.** (Nadia Misraoui, General Coordinator), recorded by the team on November 17, 2026.

Status on November 17, 2026. These are intended effects to measure with B.A.D.R. during the pilot, not results: Iris has not run with real households yet.

## Why Iris exists

Montréal stores throw away usable food and goods while households nearby can't afford them. B.A.D.R. connects the two, but checking eligibility and coordinating donations by hand takes staff time. Iris checks eligibility with fixed, reviewable rules and lets approved households reserve donated goods and collect them with a code ([[Introduction]], [[Project Overview]]).

## Effects on each group

| Group | Intended benefit | Possible harm | How the design reduces it |
| --- | --- | --- | --- |
| Households asking for help | A clear decision, free goods, fewer trips for nothing | A wrong decision denies help; handing over income documents can feel exposing or stigmatizing | Only line 199 of the notice is kept (PRV-01); decisions store their reasons; uncertain cases go to a person; files are private ([[Privacy & Data Protection]]) |
| People without a smartphone, or with limited literacy or French/English | Can still be served | A digital-only service would exclude them | In-person registration with consent read aloud ([[User Consent]]); plain French and English; accessible forms ([[Accessibility]]) |
| Households competing for scarce goods | Fair access when demand exceeds supply | Work hours, transport, disability or child care decide who gets there first; no-show penalties can hit the same people | Priority tiers and strikes are B.A.D.R.'s policy, approved before they are built ([ES-07](https://github.com/B-A-D-R-SL/iris/issues/529)); priority scores are never shown to households (PRV-03). Not built: priority and strikes are not coded yet (the [priority module](https://github.com/B-A-D-R-SL/iris/tree/main/backend/modules/priority) is an empty skeleton, and every approved household sees every listing). The team's proposals are in [US-50 #530](https://github.com/B-A-D-R-SL/iris/issues/530) and [US-54 #534](https://github.com/B-A-D-R-SL/iris/issues/534). The proposed priority rules and the warnings and penalties for missed pickups (strikes) are planned for Iteration 7 (December 16, 2026 to January 19, 2027, [[Iteration 5 – Plan]]). They have been shared with B.A.D.R. and are under its validation; this page will be updated once B.A.D.R. validates them |
| Partner stores | Donating surplus is quick: post, then confirm pickup by code | Wrong quantities waste a household's trip; unsafe goods could reach people | Validated quantities and pickup windows; B.A.D.R.'s forbidden categories are refused at posting ([US-34 #497](https://github.com/B-A-D-R-SL/iris/issues/497)); store confirms each pickup ([US-44 #520](https://github.com/B-A-D-R-SL/iris/issues/520)); households will be told what to bring, such as a cooler bag for meat (requested by B.A.D.R.) |
| B.A.D.R. staff and volunteers | Less paperwork, one shared file, an audit trail | Automation can hide a mistake; an outage stops intake | Staff see the reasons before approving; every action is audited; B.A.D.R. works without Iris during an outage (below) |

## Jobs and work

Iris does not replace anyone (B.A.D.R., November 17, 2026). Intake workers still meet walk-in households and decide uncertain cases; Iris removes calculation and paperwork, not positions. If demand grows, it may open new roles for staff and volunteers who help validate requests and manage the program. Store staff spend a few minutes per listing ([time-to-post protocol](https://github.com/B-A-D-R-SL/iris/blob/main/docs/usability/time-to-post.md)).

## If Iris is down

B.A.D.R.'s initial response (B.A.D.R., November 17, 2026), which is how it works today: households register at the counter, staff check their documents and scan them to B.A.D.R.'s own server, and people get immediate help from B.A.D.R.'s food bank. When demand is high, B.A.D.R. staff and the stores coordinate by email. A full continuity plan is still to be written; documents scanned to B.A.D.R.'s server should follow the same retention rules ([[Privacy & Data Protection]]).

## Environment

- **Less waste.** Food and goods that stores would throw away go to households. Iris counts the units actually picked up and their estimated value ([US-72 #564](https://github.com/B-A-D-R-SL/iris/issues/564)); that is a count, not a measurement of landfill or emissions avoided.
- **Small footprint.** One small App Service instance and one burstable database ([[Cloud Cost Estimation]]); notice files are to be deleted 30 days after the decision once scheduled deletion is built ([US-74 #567](https://github.com/B-A-D-R-SL/iris/issues/567), [[Privacy & Data Protection]]), so storage doesn't grow without limit.
- **Trips.** Pickups mean travel. Listings show the store and pickup window so households only go when an item is reserved for them.

## How we will measure it in the pilot

To agree with B.A.D.R. before the Release 2 pilot. Only totals are reported; no new personal data is collected just for this.

| Question | Evidence |
| --- | --- |
| Can people complete registration, alone or helped? | Completion and help needed, observed in the [[Pilot Usability Testing]] sessions |
| Do pickups happen? | Completed pickups, cancellations and no-shows per month, reviewed with staff |
| Can people challenge a decision? | Number of review requests and corrections after [US-77 #570](https://github.com/B-A-D-R-SL/iris/issues/570) |
| Is staff work lighter? | Intake time before and after, from staff |
| What was redistributed? | Units picked up and their estimated value ([[Economic Impact]]) |

## Review record

SET-31 ([#590](https://github.com/B-A-D-R-SL/iris/issues/590)). Teammate review: pending. Record the reviewer, the date and a link to their review comment on #590 here.
