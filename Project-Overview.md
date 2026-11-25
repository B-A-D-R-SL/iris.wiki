## Project Overview

**Iris** is a phone-first, bilingual web application developed for **B.A.D.R.**, a Montréal nonprofit organization. The platform combines two main functions: **verifying household eligibility for assistance** and **redistributing surplus goods to eligible households**.

Households register **in person at B.A.D.R.** (Release 1); **online applications are planned for Release 2** (tentative, [[Release Strategy]]). Eligibility is determined using the household's composition, the income reported on each adult's **Revenu Québec Notice of Assessment**, and official low-income thresholds. In Release 1, staff enter the notice values and Iris computes the decision. **AI-assisted notice reading** for online applications, with uncertain or sensitive cases sent to staff for human review, is **planned for Release 2**; only a spike exists so far ([[Notice Reading]]).

Once approved, households will browse surplus goods posted by participating businesses and by **B.A.D.R. itself**, reserve available items, and collect them from the store with a **pickup code**. In Release 1 the browse, reserve and pickup steps are built, and store staff can type the code or scan it as a QR code. Approved walk-in households receive an account by email invitation, and accepting it links the account to their household file; staff can also link an account the household already has, after checking the person's ID (US-93 [#704](https://github.com/B-A-D-R-SL/iris/issues/704), Release 2). Showing the household its pickup code is also planned for Release 2. **Priority tiers**, which give households with greater need earlier access to new listings when demand exceeds supply, are **planned for Release 2**.

The platform supports several types of users:

- **Households** – browse goods and make reservations (built; usable by a household whose account is linked to its approved file, US-93, Release 2), apply online and manage their file (Release 2)
- **Partner stores** – publish surplus goods and confirm pickups (editing, cancelling and reposting listings are planned: US-37 [#508](https://github.com/B-A-D-R-SL/iris/issues/508), US-39 [#510](https://github.com/B-A-D-R-SL/iris/issues/510), not yet scheduled)
- **Businesses** – apply to become approved Iris partners
- **B.A.D.R. intake workers** – register and assist households in person
- **B.A.D.R. administrators** – decide partner applications, manage stores and categories, suspend files and read the audit log (Release 1); the review queue, changing rule values and reporting are planned

Iris is designed with **privacy, fairness, and accountability** as core requirements. Personal information is minimized, important actions are recorded in an audit log, and personal data will be hosted in Canada (Azure Canada East) in accordance with **Quebec Law 25**. Human review of decisions is planned for Release 2 (US-77). Until the pilot with real households (tentatively Release 3), Iris holds fictional data only.

The core workflow of the system is:

**Household Registration → Eligibility Verification → Goods Published → Priority & Browsing → Reservation → Pickup**

Release 1 covers walk-in registration, the eligibility decision, publishing goods, browsing, reservation and pickup confirmation; priority is Release 2. What each release includes: [[Release 1 Overview]] and [[Release Strategy]].

Additional features such as **needs-based matching, a community-resource assistant, and furniture redistribution** are planned as secondary or stretch functionality depending on project progress. The full scope is on [[Functional Requirements]].