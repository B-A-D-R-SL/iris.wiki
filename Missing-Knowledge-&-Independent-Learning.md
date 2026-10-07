# Missing Knowledge & Independent Learning

Because **Iris** combines nonprofit operations, eligibility rules, sensitive financial documents, AI-assisted processing, and a production web platform, the team identified several areas where additional knowledge was required beyond our previous coursework and development experience.

This page records those knowledge gaps and how the team researches, validates, and applies what is learned. It will be updated throughout the project as new technical and domain-specific challenges arise.

## Knowledge Gaps and Learning

| Area | Knowledge We Needed | How We Are Acquiring and Applying It | Status |
| --- | --- | --- | --- |
| **Low-Income Eligibility** | How low-income eligibility should be calculated consistently and which official thresholds should be used for Montréal households. | Research official Statistics Canada low-income data, document the selected thresholds as versioned rules, validate the approach with B.A.D.R., and implement the calculation as a deterministic and testable eligibility engine. | In progress |
| **Revenu Québec Notices of Assessment** | Which information from a Notice of Assessment is actually required for eligibility and how variations in uploaded documents should be handled. | Study representative document structures, define only the required fields, create synthetic Notices of Assessment for development, and test the complete document-processing workflow without using real beneficiary data. | In progress |
| **AI Document Extraction** | Whether AI/document-recognition services can reliably extract the required information from photographs and PDFs of Notices of Assessment. | Conduct a dedicated engineering spike using synthetic documents, evaluate extraction accuracy and confidence values, test failure cases, and place the document-reading service behind an adapter so the implementation can be replaced if necessary. | Planned |
| **Quebec Law 25 and Privacy Engineering** | How privacy legislation affects consent, automated decisions, retention, access to files, deletion requests, and the handling of sensitive financial information. | Research the applicable privacy requirements, translate them into explicit system requirements, use generated data during development, minimize collected information, and require a Privacy Impact Assessment before real beneficiary data can enter Iris. | Ongoing |
| **Large-Team Software Architecture** | How ten developers can work on a highly interconnected system without creating excessive coupling or deployment complexity. | Compare architectural alternatives and document the decision through an Architecture Decision Record (ADR). The team selected a modular monolith with explicit module boundaries, service interfaces, and automated boundary checks in CI. | Initial decision completed; continuously evaluated |
| **Azure Deployment and Operations** | How to securely deploy and operate Django, React, PostgreSQL, private document storage, email services, and background processing in a Canadian cloud environment. | Research the required Azure services, build the infrastructure incrementally, deploy to staging before production, and document deployment decisions and configuration as they are implemented. | Planned / ongoing |
| **Accessibility and Bilingual UX** | How to make a phone-first application usable by a diverse population in both French and English while meeting accessibility requirements. | Follow WCAG 2.1 AA requirements, build reusable accessible components, use automated accessibility testing where possible, and maintain French and English translations as part of the development process. | Ongoing |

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

## Current Independent-Learning Tasks

Several planned tasks exist specifically to resolve uncertainty before later functionality depends on it:

- [SET-08 – Low-income thresholds from Statistics Canada](https://github.com/B-A-D-R-SL/iris/issues?q=SET-08)
- [SET-09 – Mock Notices of Assessment](https://github.com/B-A-D-R-SL/iris/issues?q=SET-09)
- [SET-19 – AI reading spike: Notice of Assessment](https://github.com/B-A-D-R-SL/iris/issues?q=SET-19)
- [US-16 – Eligibility engine](https://github.com/B-A-D-R-SL/iris/issues?q=US-16)
- [SET-17 – Azure staging environment and deployment workflow](https://github.com/B-A-D-R-SL/iris/issues?q=SET-17)

As the project progresses, newly discovered knowledge gaps, experiments, and lessons learned will be added to this page together with links to the corresponding GitHub Issues, pull requests, code, or design decisions.