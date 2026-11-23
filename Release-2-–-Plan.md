**Release 2** · Iterations 5 to 8, November 18, 2026 to February 5, 2027 · Whole team

**Status: tentative and subject to change.** Not releasing Iris to the public in Release 2 is the team's current choice. The team confirms it with B.A.D.R. at the Iteration 5 stakeholder review (by December 1, 2026) and records the answer on this page.

**Goal:** Release 2 ends with Iris deployed on Azure, privately. The team and B.A.D.R. use it with fictional data, and it is not open to the public. On it, a household can create an account, apply online and have its notice of assessment read by AI. A clean file is approved automatically; any other file goes to the staff review queue. Priority tiers decide who sees listings first, no-shows earn strikes, and staff sign in with two factors.

**Load:** Iterations 5 and 6 are light (about 22 points each) because they fall at the end of the fall term and during final exams. Most of the work is in Iteration 7, which covers the winter break, and Iteration 8, which ends with the deployment and the release.

Written on November 23, 2026 from the milestones, the open issues, [[Iteration 5 – Plan]], [[Deployment Plan]] and [[Release Strategy]]. The team confirms each iteration's items and owners at its planning meeting and records any change on this page, with its date.

**Change from the earlier target (to confirm with B.A.D.R.):** [[Release Strategy]] planned a production pilot with real households for Release 2. Release 2 now tentatively stops at a private Azure deployment with fictional data, and the production pilot moves to Release 3. No real personal data enters Iris before B.A.D.R. signs the privacy impact assessment, and the team cannot run a production service with real data through the exam period and the winter break.

## At a glance

| Iteration | Dates | Committed points | Focus | Deployment step |
| --- | --- | --- | --- | --- |
| 5 | November 18 to December 1, 2026 | 22 | Link walk-in households to their accounts; one small item per person | Follow up on B.A.D.R.'s Microsoft case |
| 6 | December 2 to 15, 2026 (final exams) | 22 | Small items with no open dependencies; first step of online registration | Choose the Azure subscription on December 2 |
| 7 | December 16, 2026 to January 19, 2027 (winter break) | 63 | Online registration with AI reading, review queue, priority tiers, two-factor sign-in, end-to-end tests | First deployment to private Azure staging |
| 8 | January 20 to February 5, 2027 | 43 (+14 stretch) | Automatic approval, strikes, privacy requests, load test, usability pilot | Deploy Release 2, record it, tag `Release2` |
| **Release 2** | | **150** | | |

For comparison, Release 1 closed 36 points in Iteration 2, 49 in Iteration 3 and 137 in Iteration 4 (43 of them user stories). Every item's dependencies are closed or planned in an earlier iteration, or earlier in the same iteration where the table says so.

## Deployment by the end of Release 2 (tentative)

**Target, subject to B.A.D.R.'s confirmation:** on February 5, 2027, the `Release2` commit runs on Azure in the staging setup described on [[Deployment Plan]]: one App Service container, PostgreSQL, private Blob Storage, Communication Services email and Key Vault. It holds fictional data only, and accounts exist only for the team and B.A.D.R. staff. Access is limited to them; the method (App Service access restrictions or a sign-in in front of the site) is chosen in the Iteration 7 deployment task and recorded on [[Deployment Plan]]. In [[Release Strategy]] terms, this reaches the stakeholder demo and alpha stages.

| When | Step | Owner |
| --- | --- | --- |
| Iteration 5 stakeholder review (by December 1, 2026) | Confirm with B.A.D.R. that Release 2 stays private, with fictional data, and that the pilot with real households moves to Release 3 | Whole team |
| Iteration 5 | Follow up on B.A.D.R.'s Microsoft nonprofit case ([[Iteration 5 – Plan]]) | @ammarranko, @DaniK1001 |
| December 2, 2026 (start of Iteration 6) | Choose the subscription: B.A.D.R.'s, if Microsoft has validated the grant; otherwise the fallback on [[Deployment Plan]], a larger paid database on Azure for Students. Record the decision and its monthly cost on [[Deployment Plan]] and [[Cloud Cost Estimation]] | @ammarranko, @DaniK1001 |
| Iteration 7 (target January 9, 2027) | New task: deploy staging on Azure privately. Provision the database, storage and App Service; limit access; enable the deployment workflow; run the live checks; first row on [[Deployment Records]] | Platform & setup |
| Iteration 8 | New task: deploy the Release 2 commit, run the smoke checks, then the load test (SET-26) and the usability pilot on it. Record the tag, environment, date and outcome in the GitHub Release and on [[Deployment Records]] | Platform & setup |

Production ([SET-24](https://github.com/B-A-D-R-SL/iris/issues/415): production resource group, backups, approved release deployments) tentatively moves to Release 3, with the pilot with real households.

## Iteration 5: November 18 to December 1, 2026

The end of the fall term, so this iteration is light: US-93, plus one small item for each other team member. Owners, unit-tests tasks and the small tasks are on [[Iteration 5 – Plan]].

| Item | Points | Pair | Priority | Why now |
| --- | --- | --- | --- | --- |
| [US-93 Link a walk-in household to its Iris account](https://github.com/B-A-D-R-SL/iris/issues/704) | 5 | Registration | Must | Walk-in households can't browse or reserve until their account is linked; high risk, so it goes first |
| [FIX-27 Walk-in members: correct another adult's details after their notice is recorded](https://github.com/B-A-D-R-SL/iris/issues/666) | 2 | Registration | Should | Bug raised in the review of [PR #661](https://github.com/B-A-D-R-SL/iris/pull/661) |
| [US-03 Reset a forgotten password](https://github.com/B-A-D-R-SL/iris/issues/427) | 1 | Platform & setup | Must | Small: the reset email already exists |
| [US-08 Choose French or English](https://github.com/B-A-D-R-SL/iris/issues/435) | 2 | Platform & setup | Must | Small: the public and staff screens already have the language switch |
| [US-48 Pickup history](https://github.com/B-A-D-R-SL/iris/issues/527) | 2 | Goods | Must | Gives households a list of their reservations; cancelling (US-43) follows in Iteration 6 |
| [US-59 No sensitive details in emails](https://github.com/B-A-D-R-SL/iris/issues/543) | 2 | Platform & setup | Must | Small: one test over every email template |
| [US-73 Plain-language privacy page](https://github.com/B-A-D-R-SL/iris/issues/566) | 2 | Staff & insight | Must | Replaces the `/privacy` placeholder that the partner form and welcome page link to |
| [US-15 Store manager edits store details](https://github.com/B-A-D-R-SL/iris/issues/455) | 2 | Fairness & partners | Should | Small: reuses the admin store form |
| [US-40 Estimated value per listing](https://github.com/B-A-D-R-SL/iris/issues/511) | 2 | Goods | Should | Small: categories already have a default value |
| [FIX-35 Split PartnerApply and PartnerApplications under the size limits](https://github.com/B-A-D-R-SL/iris/issues/758) | 1 | Fairness & partners | Should | The partner screens' part of FIX-28 |
| [FIX-36 Align the repository docs with the tentative Release 2 deployment target](https://github.com/B-A-D-R-SL/iris/issues/759), PR [#774](https://github.com/B-A-D-R-SL/iris/pull/774) | 1 | Platform & setup | Should | Brings the repository docs in line with this plan |
| **Total** | **22** | | | |

## Iteration 6: December 2 to 15, 2026

Final exams, so this iteration is about the same size as Iteration 5: one small item per person, owners chosen at the December 2 planning meeting.

| Item | Points | Pair | Priority | Why now |
| --- | --- | --- | --- | --- |
| [US-02 Create a household account](https://github.com/B-A-D-R-SL/iris/issues/426) | 3 | Platform & setup | Must | First step of online registration; US-19 in Iteration 7 needs it |
| [US-27 Status and expiry on the home screen](https://github.com/B-A-D-R-SL/iris/issues/482) | 2 | Registration | Must | Linked walk-in households (US-93) can see their file |
| [US-28 Expired files limited automatically](https://github.com/B-A-D-R-SL/iris/issues/483) | 2 | Registration | Must | Needed by expiry reminders (US-29) in Iteration 8 |
| [US-42 QR code and confirmation email](https://github.com/B-A-D-R-SL/iris/issues/518) | 2 | Goods | Must | Completes the reservation flow at pickup |
| [US-43 Cancel a reservation](https://github.com/B-A-D-R-SL/iris/issues/519) | 2 | Goods | Must | Listed as missing in [[Release 1 Overview]]; follows pickup history (US-48) |
| [US-46 Close reservations when the window ends](https://github.com/B-A-D-R-SL/iris/issues/525) | 3 | Goods | Must | Needed by strikes (US-54) and forgotten pickups (US-45) in Iteration 8 |
| [US-58 Pickup window reminder](https://github.com/B-A-D-R-SL/iris/issues/542) | 2 | Platform & setup | Must | Small: email and scheduled jobs already exist |
| [US-06 Store manager invites store staff](https://github.com/B-A-D-R-SL/iris/issues/433) | 2 | Platform & setup | Should | Small: invitations already exist |
| [US-61 Failed emails listed for staff](https://github.com/B-A-D-R-SL/iris/issues/545) | 2 | Platform & setup | Should | Small: failed emails are already logged |
| [FIX-28 Split the screens still over the size limits](https://github.com/B-A-D-R-SL/iris/issues/694): the walk-in screens and `CategoryDialog.tsx` (the partner screens are FIX-35 in Iteration 5) | 2 (to set on the issue) | Registration, Goods | Should | Last functions over the 50-line and complexity limits |
| **Total** | **22** | | | |

Small tasks: the subscription decision (above), the Iteration 6 wiki pages, and the stakeholder review, which can be held by email if B.A.D.R. prefers during exams.

## Iteration 7: December 16, 2026 to January 19, 2027

The winter break, and the largest iteration of the release. Owners are chosen at the December 16 planning meeting, where each person also gives the dates they are away.

| Item | Points | Pair | Priority | Notes |
| --- | --- | --- | --- | --- |
| [US-19 Online application form](https://github.com/B-A-D-R-SL/iris/issues/471) | 5 | Registration | Must | Needs US-02 (Iteration 6) |
| [US-20 Consent before any upload](https://github.com/B-A-D-R-SL/iris/issues/472) | 2 | Registration | Must | After US-19 |
| [US-21 Upload notices of assessment](https://github.com/B-A-D-R-SL/iris/issues/473) | 3 | Registration | Must | After US-20; removes photo metadata (SEC-06) |
| [US-22 AI reads the notice of assessment](https://github.com/B-A-D-R-SL/iris/issues/474) | 5 | Registration | Must | After US-21; uses the prompt-injection spike ([#703](https://github.com/B-A-D-R-SL/iris/issues/703)) |
| [US-23 Check and correct read values](https://github.com/B-A-D-R-SL/iris/issues/475) | 3 | Registration | Must | After US-22 |
| [US-26 Clear status for submitted files](https://github.com/B-A-D-R-SL/iris/issues/480) | 2 | Registration | Must | After US-19 |
| [US-64 Household page](https://github.com/B-A-D-R-SL/iris/issues/555) | 5 | Staff & insight | Must | Needed by US-53 in Iteration 8 |
| [US-66 Review queue](https://github.com/B-A-D-R-SL/iris/issues/557) | 5 | Staff & insight | Must | Needed by US-24, US-67 and US-77 in Iteration 8 |
| [US-68 Approve, reject or invite in person](https://github.com/B-A-D-R-SL/iris/issues/559) | 3 | Staff & insight | Must | After US-66 |
| [US-50 Score and tier every household](https://github.com/B-A-D-R-SL/iris/issues/530) | 5 | Fairness & partners | Must | Starts the priority epic |
| [US-51 Early access by tier](https://github.com/B-A-D-R-SL/iris/issues/531) | 5 | Fairness & partners | Must | After US-50 |
| [US-52 Never show scores to households](https://github.com/B-A-D-R-SL/iris/issues/532) | 1 | Fairness & partners | Must | After US-50 |
| [US-09 Two-factor sign-in for staff](https://github.com/B-A-D-R-SL/iris/issues/436) | 3 | Platform & setup | Must | Before staff use the deployed app; needed by US-05 |
| [US-07 Role-based access on every request](https://github.com/B-A-D-R-SL/iris/issues/434) | 2 | Platform & setup | Must | Permission matrix tested on every endpoint before deployment |
| [SET-20 End-to-end test harness](https://github.com/B-A-D-R-SL/iris/issues/411) | 5 | Platform & setup | Must | Needed by the nightly workflow (SET-22) |
| New task: deploy staging on Azure privately | 3 (estimate) | Platform & setup | Must | See "Deployment by the end of Release 2 (tentative)" |
| [US-37 Edit or cancel a listing](https://github.com/B-A-D-R-SL/iris/issues/508) | 3 | Goods | Must | |
| [US-38 Today's expected pickups](https://github.com/B-A-D-R-SL/iris/issues/509) | 3 | Goods | Must | |
| **Total** | **63** | | | |

Registration carries 20 points in a chain of dependent stories, while Goods has 6, so the Goods pair helps with the online registration screens. As in Iteration 5, people take items outside their pair to balance the load.

## Iteration 8: January 20 to February 5, 2027

Ends with the deployment and the release. **Feature freeze on Sunday, January 31, 2027:** after it, only fixes, the deployment, the release notes and the wiki pages.

| Item | Points | Pair | Priority | Notes |
| --- | --- | --- | --- | --- |
| [US-24 Automatic approval for clean files](https://github.com/B-A-D-R-SL/iris/issues/476) | 5 | Registration | Must | Needs US-23 and US-66 (Iteration 7); first in the iteration |
| [US-67 Notice beside the read values](https://github.com/B-A-D-R-SL/iris/issues/558) | 3 | Staff & insight | Must | |
| [US-77 Ask a person to review an automated decision](https://github.com/B-A-D-R-SL/iris/issues/570) | 2 | Staff & insight | Must | After US-24 |
| [US-76 Withdraw optional consents](https://github.com/B-A-D-R-SL/iris/issues/569) | 2 | Staff & insight | Must | |
| [US-53 Explain a household's tier](https://github.com/B-A-D-R-SL/iris/issues/533) | 3 | Fairness & partners | Must | |
| [US-54 Strikes for no-shows](https://github.com/B-A-D-R-SL/iris/issues/534) | 5 | Fairness & partners | Must | Needs US-46 (Iteration 6) and US-50 (Iteration 7) |
| [US-45 Confirm a forgotten pickup afterwards](https://github.com/B-A-D-R-SL/iris/issues/524) | 2 | Goods | Must | |
| [US-05 Admin invites staff](https://github.com/B-A-D-R-SL/iris/issues/432) | 3 | Platform & setup | Must | Needs US-09 (Iteration 7) |
| [US-29 Expiry reminders](https://github.com/B-A-D-R-SL/iris/issues/484) | 2 | Registration | Must | Needs US-28 (Iteration 6) |
| [SET-22 Nightly workflow](https://github.com/B-A-D-R-SL/iris/issues/413) | 3 | Platform & setup | Must | Needs SET-20 (Iteration 7) |
| [SET-26 Load test](https://github.com/B-A-D-R-SL/iris/issues/417) | 3 | Platform & setup | Must | Against the deployed staging |
| [SET-23 Privacy impact assessment: technical sections](https://github.com/B-A-D-R-SL/iris/issues/414) | 3 | Platform & setup | Must | So B.A.D.R. can sign it before the Release 3 pilot |
| New task: deploy Release 2 on Azure and record it | 3 (estimate) | Platform & setup | Must | See "Deployment by the end of Release 2 (tentative)" |
| New task: time-to-post usability pilot with three participants ([[Pilot Usability Testing]]) | 2 (estimate) | Whole team | Must | Moved from Iteration 7 so it runs on the deployed app |
| [SET-25 Release 2 documentation update](https://github.com/B-A-D-R-SL/iris/issues/416) | 2 | Platform & setup | Must | |
| **Total** | **43** | | | |

**Stretch, taken only once the items above are merged:**

| Item | Points | Priority |
| --- | --- | --- |
| [US-55 Forgive a strike or override a tier](https://github.com/B-A-D-R-SL/iris/issues/535) | 3 | Must |
| [US-56 Change priority rules in settings](https://github.com/B-A-D-R-SL/iris/issues/536) | 3 | Must |
| [US-47 Reserve on someone's behalf](https://github.com/B-A-D-R-SL/iris/issues/526) | 3 | Must |
| [US-65 Staff notes](https://github.com/B-A-D-R-SL/iris/issues/556) | 2 | Should |
| [US-95 Partners and funders section with logos](https://github.com/B-A-D-R-SL/iris/issues/748) | 3 | Should |
| **Total** | **14** | |

Stretch items not started by the freeze move to Iteration 9.

## Moved to Release 3 (tentative)

The initial backlog plan recommended these for Release 2. They move because Release 2 no longer goes to production (tentative, see above), or to keep Iterations 5 and 6 light.

| Item | Points | Why it moves |
| --- | --- | --- |
| [SET-24 Production environment and release workflow](https://github.com/B-A-D-R-SL/iris/issues/415) | 5 | Release 2 stops at a private staging deployment |
| [US-74 Scheduled deletion](https://github.com/B-A-D-R-SL/iris/issues/567), [US-75 Download my data](https://github.com/B-A-D-R-SL/iris/issues/568) | 10 | Needed before real data enters Iris, which is now Release 3 |
| [US-30 Renew with a new notice of assessment](https://github.com/B-A-D-R-SL/iris/issues/485), [US-31 Report a household change](https://github.com/B-A-D-R-SL/iris/issues/486) | 8 | Build on automatic approval (US-24), which lands at the end of Release 2 |
| [US-69 Rule settings screens](https://github.com/B-A-D-R-SL/iris/issues/560), [US-70 Dashboard for any date range](https://github.com/B-A-D-R-SL/iris/issues/562) | 10 | Reporting is Release 3 scope ([[Release Strategy]]); the rule settings screens move with it to keep Iteration 8 within capacity |
| [US-10 Name an alternate for pickups](https://github.com/B-A-D-R-SL/iris/issues/437), [US-49 Report a pickup problem](https://github.com/B-A-D-R-SL/iris/issues/528) | 4 | Should items |
| [US-94 Pickup reminders by text message](https://github.com/B-A-D-R-SL/iris/issues/747) | 5 | Could item, requested by B.A.D.R. on November 11, 2026; needs US-58 and US-59 |

## Risks

In order of priority.

| Risk | Likelihood and impact | Mitigation |
| --- | --- | --- |
| Azure hosting is still blocked: Microsoft has not validated B.A.D.R.'s grant, and the student subscription could not create the free database | High, high: no deployment means Release 2 misses its goal | Decide the route on December 2 instead of waiting longer, and deploy in Iteration 7 so Iteration 8 only redeploys. If staging is not running by January 19, it becomes the first item of Iteration 8, and the load test and usability pilot wait for it |
| B.A.D.R. expects the pilot with real households in Release 2, as [[Release Strategy]] said until November 23, 2026 | Medium, high: the plan changes late | Ask at the Iteration 5 review, before Iteration 6 is planned. If B.A.D.R. needs the pilot in Release 2, production (SET-24), the confidentiality agreement ([[NDA]]) and the data-rights stories US-74 and US-75 come back into Iteration 8, B.A.D.R. signs the privacy impact assessment (SET-23) before February 5, 2027, and the stretch and Should items move out to make room |
| The online registration chain (US-19 to US-23 in Iteration 7, then US-24 in Iteration 8) has six stories that each wait on the previous one | High, high: a slip pushes automatic approval out of Release 2 | US-02 lands in Iteration 6, so the chain can start on December 16. The Goods pair helps the Registration pair. AI reading (US-22) is built against the notices that walk-in registration already stores, so it doesn't wait for the upload screen |
| People are away over the winter break | Medium, medium | Everyone gives their away dates at the December 16 planning meeting. Each item has a named reviewer, and work is merged as soon as it is ready, not at the end of the iteration |
| AI reading (US-22) brings in LLM security requirements: model output must not trigger privileged actions, and document text must never be treated as instructions | Medium, high | The prompt-injection spike ([#703](https://github.com/B-A-D-R-SL/iris/issues/703)) feeds US-22, and its security requirements are written on [[Security]] in the same iteration |
| Iteration 8 is short and also carries the release work | Medium, medium | The deployment and documentation are planned items with points, the feature freeze is January 31, and stretch items are listed separately |

## Closing Release 2 (by February 5, 2027)

- `Release2` tag on the deployed commit, and a GitHub Release with the environment (private Azure staging), date, outcome and known limitations
- A row on [[Deployment Records]]; [[Deployment Plan]], [[Deployment Infrastructure]] and [[Release Strategy]] describe what actually runs
- [[Release 2 Overview]] rewritten as delivered, in the same form as [[Release 1 Overview]]
- B.A.D.R.'s sign-off on the deployed app, and every story's `signed-off` label
- Every student adds their Release 2 contribution to [[Contributions]]
- The Iteration 8 pages listed on [[Release 2 Overview]]

## Tracking the plan

Each iteration's Summary compares its closed points with its committed points. If an iteration closes less than 80% of its committed points, the next one drops its stretch items first, then its Should items, and this page records the change and its date.
