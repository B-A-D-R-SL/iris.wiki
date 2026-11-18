Iris decides who gets help and handles income documents from vulnerable households. This page sums up the legal and ethical points and where each one is covered. The project risks behind several of them are on [[Risks]] (R-01, R-02, R-07).

**Draft approved by B.A.D.R.** (Nadia Misraoui, General Coordinator), recorded by the team on November 17, 2026.

Status on November 17, 2026. This is the team's understanding, not a legal opinion.

## Agreements and licence

| Document | Status | Where |
| --- | --- | --- |
| Software licence | MIT, copyright B.A.D.R-SL; no warranty and no liability for the authors | [LICENSE](https://github.com/B-A-D-R-SL/iris/blob/main/LICENSE), [[MIT License]] |
| Stakeholder Responsibilities and Liability Limitation form | Signed; submitted privately to the instructor (it carries signatures) | [[Stakeholder]], [[Stakeholder Responsibilities]] |
| Sponsorship Acknowledgement form | Signed; submitted privately | [[Stakeholder]] |
| Concordia IP opt-out | Not needed: the course outline says it isn't required when the project uses the MIT licence | [[Copyright & IP]] |
| NDA | None for Release 1 (fictional data only). A confidentiality agreement is required before the Release 2 pilot | [[NDA]] |
| Terms of use for the hosted service | Draft approved by B.A.D.R.; lawyer review and formal adoption before the pilot | [[End-User License Agreement]], [[User Consent]] |

The MIT licence covers the code only. It gives no right to household data, uploaded documents, B.A.D.R.'s name and logo, the cities' logos or partner store logos ([[Copyright & IP]]). Third-party packages keep their own licences ([[External Libraries]]); a third-party notices file is still to be produced for the handover.

## Privacy: Quebec's Law 25

B.A.D.R. is responsible for the personal information in Iris under the *Act respecting the protection of personal information in the private sector*, as amended by Law 25 ([the Act](https://www.legisquebec.gouv.qc.ca/en/document/cs/p-39.1), [CAI guide](https://www.cai.gouv.qc.ca/uploads/pdfs/CAI_GU_Responsabilites_Entreprises.pdf)). The requirements and their status are PRV-01 to PRV-10 on [[Privacy & Data Protection]].

| Obligation | Section | What Iris does or will do |
| --- | --- | --- |
| A person in charge of personal information, with published contact details | s. 3.1 | **Nadia Misraoui, General Coordinator of B.A.D.R.**, is the person in charge; Iris shows her as its privacy officer. The Act gives this role to the person with the highest authority, who may delegate it in writing. Her name, title and phone number will be published in Iris (privacy page [US-73 #566](https://github.com/B-A-D-R-SL/iris/issues/566) and the [[End-User License Agreement]]) when Iris starts handling real documents, before the Release 2 pilot. Until then Iris holds fictional data only, so it is too early |
| Privacy impact assessment for an information-system project | s. 3.3 | B.A.D.R. signs it before any real data (PRV-09, [SET-23 #414](https://github.com/B-A-D-R-SL/iris/issues/414)) |
| Collect only what is necessary; say why | ss. 5, 8 | Only line 199 of the notice; no SIN, immigration status or document number (PRV-01, built) |
| Clear consent per purpose | ss. 9.1, 14 | Walk-in verbal consent stored with its text version (built); online consent per purpose ([US-20 #472](https://github.com/B-A-D-R-SL/iris/issues/472)) |
| Inform people of decisions made only by automated processing; let them be reviewed | s. 12.1 | Decisions store their reasons (built); privacy page and review on request ([US-73 #566](https://github.com/B-A-D-R-SL/iris/issues/566), [US-77 #570](https://github.com/B-A-D-R-SL/iris/issues/570)) |
| Processing outside Quebec only after an assessment and a written agreement | s. 17 | See *Data in Canada* below |
| Written contract with every service provider | s. 18.3 | Microsoft or Google terms signed by B.A.D.R. ([[Notice Reading – Law 25 Evidence]]) |
| Destroy or anonymize when no longer needed | s. 23 | Retention periods set (notices: 30 days after the decision); automatic deletion [US-74 #567](https://github.com/B-A-D-R-SL/iris/issues/567) |
| Access, portability, correction | ss. 27, 28 | [US-75](https://github.com/B-A-D-R-SL/iris/issues/568), [US-78](https://github.com/B-A-D-R-SL/iris/issues/571), [US-79](https://github.com/B-A-D-R-SL/iris/issues/572); answered within 30 days (s. 32) |
| Confidentiality incident register and notification | ss. 3.5 to 3.8 | [US-80 #573](https://github.com/B-A-D-R-SL/iris/issues/573) and an incident procedure at B.A.D.R. |

## Data in Canada

Keeping personal data in Canada is a **project commitment**, stricter than the law. Law 25 does not forbid processing outside Canada; section 17 asks for an assessment and a written agreement before data leaves **Quebec**, and Ontario counts as outside Quebec too. So:

- Production targets Azure **Canada East** (Québec City) ([SET-24 #415](https://github.com/B-A-D-R-SL/iris/issues/415)); the email service keeps its data in Canada; the reading spike refuses any region other than Montréal (PRV-04).
- Staging holds fictional data only; its region is still pending because the student subscription allows only US regions ([staging decision](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-architecture/adr-set17-student-staging.md)).
- Before the pilot, the privacy impact assessment lists every place data goes: database and backups, file storage, notice reading, email, logs, support access and each provider's subprocessors.

## Ethics

- **Fair and explainable decisions.** Eligibility uses fixed rules; every decision stores its inputs, threshold, rule version and result ([US-16 #457](https://github.com/B-A-D-R-SL/iris/issues/457)). Uncertain cases go to a person. A household will be able to ask a person to review an automated decision ([US-77 #570](https://github.com/B-A-D-R-SL/iris/issues/570)).
- **AI never decides.** In Release 2, AI only reads a notice to fill in fields; the person confirms them, and uncertain values go to staff ([[Notice Reading]]).
- **No discrimination against minority groups.** Decisions use only household size and income against official thresholds. Iris doesn't collect ethnicity, religion, immigration status or a SIN, so it can't use them. Newcomers without a tax return are reviewed by a person, never counted as zero income. Priority and strike rules get a fairness review with B.A.D.R. before they're built ([[Diversity Statement]]).
- **B.A.D.R. decides policy.** The team builds; B.A.D.R. defines and approves eligibility, priority and allowed goods ([[Stakeholder Responsibilities]]).
- **Jobs.** Iris supports B.A.D.R.'s staff and volunteers and doesn't replace them; intake workers still meet households and decide uncertain cases ([[Societal Impact]]).
- **Environment.** Iris redirects surplus food and goods away from the bin and runs on minimal cloud resources ([[Societal Impact]]).
- **Food safety is shared** between B.A.D.R. and the stores (B.A.D.R., November 17, 2026). Stores answer for what they post and confirm it is safe. B.A.D.R.'s admins follow public-health alerts and add prohibited items or categories so no store can post them ([US-34 #497](https://github.com/B-A-D-R-SL/iris/issues/497)). B.A.D.R. also asked that households get instructions on what to bring to a pickup, for example a cooler bag for meat, in the reservation email (story to open). The store's confirmation is not a regulatory approval.
- **No real data during development.** Generated data only, including watermarked mock notices (PRV-10).
- **Declared AI use.** Every AI-assisted change is declared ([[AI Usage]]).

## Review record

SET-31 ([#590](https://github.com/B-A-D-R-SL/iris/issues/590)). Teammate review: pending. Record the reviewer, the date and a link to their review comment on #590 here.
