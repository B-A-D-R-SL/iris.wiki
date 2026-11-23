# Missing Knowledge & Independent Learning

Because **Iris** combines nonprofit operations, eligibility rules, sensitive financial documents, AI-assisted processing, and a production web platform, the team identified several areas where additional knowledge was required beyond our previous coursework and development experience.

This page records those knowledge gaps and how the team researches, validates, and applies what is learned.

## Knowledge Gaps and Learning

| Area | Knowledge We Needed | How We Are Acquiring and Applying It | Status |
| --- | --- | --- | --- |
| **Low-Income Eligibility** | How low-income eligibility should be calculated consistently and which official thresholds should be used for Montréal households. | Research official Statistics Canada low-income data, document the selected thresholds as versioned rules, validate the approach with B.A.D.R., and implement the calculation as a deterministic and testable eligibility engine. | Done in Release 1: thresholds researched and stored ([SET-08](https://github.com/B-A-D-R-SL/iris/issues/394), [lico-thresholds.md](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-data/lico-thresholds.md), [lico_2024.csv](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/eligibility/data/lico_2024.csv)); engine built and tested at, just below and just above each threshold ([US-16](https://github.com/B-A-D-R-SL/iris/issues/457), [eligibility.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/eligibility/domain/eligibility.py)) |
| **Revenu Québec Notices of Assessment** | Which information from a Notice of Assessment is actually required for eligibility and how variations in uploaded documents should be handled. | Study representative document structures, define only the required fields, create synthetic Notices of Assessment for development, and test the complete document-processing workflow without using real beneficiary data. | Done in Release 1: only line 199 and a few identity fields are kept (PRV-01 on [[Privacy & Data Protection]]); synthetic notices generated ([SET-09](https://github.com/B-A-D-R-SL/iris/issues/397), [tools/mock_notices](https://github.com/B-A-D-R-SL/iris/blob/main/tools/mock_notices), [mock-notices-of-assessment.md](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-data/mock-notices-of-assessment.md)); staff record notices at walk-in registration ([US-18](https://github.com/B-A-D-R-SL/iris/issues?q=US-18)). Online upload ([US-21](https://github.com/B-A-D-R-SL/iris/issues/473)) is planned for Release 2 |
| **AI Document Extraction** | Whether AI/document-recognition services can reliably extract the required information from photographs and PDFs of Notices of Assessment. | Conduct a dedicated engineering spike using synthetic documents, evaluate extraction accuracy and confidence values, test failure cases, and place the document-reading service behind an adapter so the implementation can be replaced if necessary. | Spike done in Release 1 ([SET-19](https://github.com/B-A-D-R-SL/iris/issues/410), [tools/notice_reading_spike](https://github.com/B-A-D-R-SL/iris/blob/main/tools/notice_reading_spike), [[Notice Reading – Results]]). [ADR 0005](https://github.com/B-A-D-R-SL/iris/blob/main/docs/adr/0005-notice-reading.md) proposes Gemini on Vertex AI (status: Proposed). Building it into the backend is [US-22](https://github.com/B-A-D-R-SL/iris/issues/474), planned for Release 2 |
| **Quebec Law 25 and Privacy Engineering** | How privacy legislation affects consent, automated decisions, retention, access to files, deletion requests, and the handling of sensitive financial information. | Research the applicable privacy requirements, translate them into explicit system requirements, use generated data during development, minimize collected information, and require a Privacy Impact Assessment before real beneficiary data can enter Iris. | Ongoing: requirements written ([[Privacy & Data Protection]], [[User Consent]]); walk-in consent enforced ([FIX-30](https://github.com/B-A-D-R-SL/iris/issues/714)); providers compared for the privacy impact assessment ([[Notice Reading – Law 25 Evidence]]). The assessment's technical sections ([SET-23](https://github.com/B-A-D-R-SL/iris/issues/414)) are open, planned for Iteration 8, and must be signed before the pilot with real households (tentatively Release 3) |
| **Large-Team Software Architecture** | How ten developers can work on a highly interconnected system without creating excessive coupling or deployment complexity. | Compare architectural alternatives and document the decision through an Architecture Decision Record (ADR). The team selected a modular monolith with explicit module boundaries, service interfaces, and automated boundary checks in CI. | Done: modular monolith chosen ([ADR 0001](https://github.com/B-A-D-R-SL/iris/blob/main/docs/adr/0001-tech-stack.md)); module boundaries checked in CI by import-linter ([[Code Quality]]); continuously evaluated |
| **Azure Deployment and Operations** | How to securely deploy and operate Django, React, PostgreSQL, private document storage, email services, and background processing in a Canadian cloud environment. | Research the required Azure services, build the infrastructure incrementally, deploy to staging before production, and document deployment decisions and configuration as they are implemented. | In progress: containers, release image and deploy workflow built and tested in CI ([SET-17](https://github.com/B-A-D-R-SL/iris/issues/408), [deploy-staging.yml](https://github.com/B-A-D-R-SL/iris/blob/main/.github/workflows/deploy-staging.yml), [staging decision record](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-architecture/adr-set17-student-staging.md)). Staging has not been deployed yet: the Azure subscription still has to be activated ([[Deployment Plan]]) |
| **Accessibility and Bilingual UX** | How to make a phone-first application usable by a diverse population in both French and English while meeting accessibility requirements. | Follow WCAG 2.1 AA requirements, build reusable accessible components, use automated accessibility testing where possible, and maintain French and English translations as part of the development process. | Ongoing: axe-core checks in 20 screen and component test files, theme contrast test, French and English key check ([[Accessibility]]); full audit planned ([SET-27](https://github.com/B-A-D-R-SL/iris/issues/418)) |

## Independent Learning Approach

The team does not treat missing knowledge as something that must be solved entirely before development begins. Instead, unfamiliar or uncertain areas are turned into concrete research, design, or implementation tasks.

Our approach includes:

- **Researching authoritative sources** when the problem involves government rules, privacy, accessibility, or external technologies
- **Engineering spikes and prototypes** when technical feasibility is uncertain
- **Synthetic and generated test data** when learning requires working with sensitive document formats
- **Architecture Decision Records (ADRs)** to document what alternatives were investigated and why a technical decision was made
- **Small proof-of-concept implementations** before committing major parts of the system to an unfamiliar technology
- **Automated tests** to turn newly learned rules and assumptions into reproducible engineering behaviour
- **Code review and knowledge sharing** so that knowledge acquired by one team member is transferred to the rest of the team
- **GitHub Issues and documentation** to preserve research, failed approaches, technical findings, and final decisions

## Independent-learning tasks

Tasks created specifically to resolve uncertainty before later functionality depends on it. Status on November 17, 2026.

| Task | Status |
| --- | --- |
| [SET-08 Low-income thresholds from Statistics Canada](https://github.com/B-A-D-R-SL/iris/issues/394) | Closed, Iteration 2 |
| [SET-09 Mock notices of assessment](https://github.com/B-A-D-R-SL/iris/issues/397) | Closed, Iteration 2 |
| [SET-19 AI reading spike: notice of assessment](https://github.com/B-A-D-R-SL/iris/issues/410) | Closed, Iteration 3 |
| [US-16 Eligibility engine](https://github.com/B-A-D-R-SL/iris/issues/457) | Closed, Iteration 3 |
| [SET-17 Azure staging environment and deploy workflow](https://github.com/B-A-D-R-SL/iris/issues/408) | Closed, Iteration 4; the workflow is built, but staging is not deployed until the Azure subscription is activated |
| [SET-23 Privacy impact assessment: technical sections](https://github.com/B-A-D-R-SL/iris/issues/414) | Open, planned for Iteration 8; needed before the pilot with real households (tentatively Release 3) |

As the project progresses, newly discovered knowledge gaps, experiments, and lessons learned will be added to this page together with links to the corresponding GitHub Issues, pull requests, code, or design decisions.