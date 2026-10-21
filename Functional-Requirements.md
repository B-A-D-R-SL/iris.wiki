Iris has two jobs for B.A.D.R.:

1. **Verify that a household is low-income**, online or at B.A.D.R.'s office, using each adult's Revenu Québec notice of assessment and the official low-income cut-offs.
2. **Get surplus food and goods to those households.** Partner stores, and B.A.D.R. itself as a store, post their surplus. Verified households reserve it and pick it up at the store with a code. Households most in need see new listings first.

Every requirement is written as a user story in GitHub. This page gives the overview; the stories themselves are in [[User Stories]].

## Users

| User | What they do in Iris |
| --- | --- |
| Household (account holder) | Applies, uploads notices of assessment, browses and reserves surplus, picks it up |
| Partner store staff and managers | Post surplus, see today's pickups, confirm pickups; managers invite their staff |
| Business applying to be a partner | Fills in the public "Become a partner" form |
| B.A.D.R. intake worker | Registers walk-in households, searches files, reserves for people who need help |
| B.A.D.R. admin | Approves partners, decides review cases, sets the rules, sees reports and the audit log |

See [[Personas]] for the people behind these roles.

## Feature areas

Each feature area is an epic in GitHub.

| Epic | What it covers |
| --- | --- |
| [ES-01 Accounts & access](https://github.com/B-A-D-R-SL/iris/issues/421) | Sign-in, household accounts, staff and store invitations, roles, two-factor sign-in, language |
| [ES-02 Partner stores](https://github.com/B-A-D-R-SL/iris/issues/438) | B.A.D.R. as a store, businesses applying to become partners, admin approval, store management |
| [ES-03 Household registration & verification](https://github.com/B-A-D-R-SL/iris/issues/456) | Walk-in and online registration, notices of assessment, AI reading, eligibility, automatic approval, duplicates |
| [ES-04 Household file lifecycle](https://github.com/B-A-D-R-SL/iris/issues/481) | Status, expiry, reminders, renewal, changes, suspension |
| [ES-05 Surplus listings](https://github.com/B-A-D-R-SL/iris/issues/490) | Posting, safety checks, categories, browsing, editing, store pickup list |
| [ES-06 Reservations & pickup](https://github.com/B-A-D-R-SL/iris/issues/512) | Reserving, pickup codes, cancelling, confirming pickups, no-shows, history |
| [ES-07 Priority & fairness](https://github.com/B-A-D-R-SL/iris/issues/529) | Priority score and tiers, early access by tier, strikes, overrides, priority settings |
| [ES-08 Notifications](https://github.com/B-A-D-R-SL/iris/issues/537) | Emails, reminders, digest, failed emails, no sensitive data in emails |
| [ES-09 Staff console, review & audit](https://github.com/B-A-D-R-SL/iris/issues/546) | Audit log, household search and page, notes, review queue and decisions, rule settings |
| [ES-10 Reporting](https://github.com/B-A-D-R-SL/iris/issues/561) | Dashboard, CSV export, value redistributed |
| [ES-11 Privacy rights (Law 25)](https://github.com/B-A-D-R-SL/iris/issues/565) | Privacy page, retention, data download, consents, human review, corrections, account closure, incident register |
| [ES-12 Needs & matching](https://github.com/B-A-D-R-SL/iris/issues/574) | Households declare needs and get matching listings |
| [ES-13 Community resource assistant](https://github.com/B-A-D-R-SL/iris/issues/578) | Answers about local resources from approved sources |
| [ES-14 Furniture](https://github.com/B-A-D-R-SL/iris/issues/584) | Donors offer furniture through B.A.D.R. |

## Scope

| Level | What |
| --- | --- |
| **Must** | Accounts and roles; partner applications and stores (B.A.D.R. included); walk-in and online registration with the notice of assessment; eligibility with the low-income cut-offs; AI reading and automatic approval; duplicates; file expiry and renewal; listings with safety checks; reservations, pickup codes, no-shows; priority tiers and strikes; email notifications; staff console, review queue, audit log; reporting; Law 25 privacy rights |
| **Should** (if time allows) | Needs matching, community resource assistant, conveniences (repost, digest, store self-service, alternate for pickups) |
| **Could** (stretch) | Furniture through B.A.D.R. |
| **Won't** (out of scope) | Food bank management (memberships, baskets, weekly slots); online payment; SMS; native mobile apps; delivery routing; demand forecasting; immigration status checks; other organizations using Iris |
