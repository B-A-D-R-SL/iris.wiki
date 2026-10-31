Iris handles low-income households' income documents, so Quebec's privacy law (Law 25) applies. B.A.D.R. is responsible for the data.

## Requirements

| ID | Requirement |
| --- | --- |
| PRV-01 | Collect only what eligibility and pickups need: no social insurance number, no immigration status, no document numbers, only line 199 of the notice |
| PRV-02 | Clear consent per purpose before any upload; consent text versioned and stored (see [[User Consent]]) |
| PRV-03 | Most private settings by default: optional emails off, priority scores never shown to households |
| PRV-04 | Data stored and processed in Canada, including the reading of notices |
| PRV-05 | Automated decisions announced, explained on the privacy page, and reviewable by a person on request |
| PRV-06 | Access, correction, download and deletion on request; requests answered within 30 days |
| PRV-07 | Retention periods applied automatically (below) |
| PRV-08 | Register of confidentiality incidents; serious incidents reported to the Commission d'accès à l'information and the people affected |
| PRV-09 | B.A.D.R. signs a privacy impact assessment before any real personal data enters Iris |
| PRV-10 | No real personal data in code, tests, seed data, screenshots, logs or issues; generated data only |

## Retention

Default periods, planned as settings B.A.D.R. can change.

| Data | Kept for |
| --- | --- |
| Notice of assessment files | 30 days after the file decision |
| Read and confirmed notice values | While the file is active, then 12 months |
| Household files not renewed | Anonymized 12 months after expiry |
| Rejected partner applications | 12 months after the decision |
| Email logs | 12 months |
| Audit events | 2 years |
| Assistant chats | 30 days |
| Closed accounts | Deleted or anonymized immediately, except audit events and totals |

## Privacy rights

Each right is a user story ([ES-11 Privacy rights](https://github.com/B-A-D-R-SL/iris/issues/565)):

| Story | Priority |
| --- | --- |
| [US-73 Plain-language privacy page](https://github.com/B-A-D-R-SL/iris/issues/566) | Must |
| [US-74 Scheduled deletion](https://github.com/B-A-D-R-SL/iris/issues/567) | Must |
| [US-75 Download my data](https://github.com/B-A-D-R-SL/iris/issues/568) | Must |
| [US-76 Withdraw optional consents](https://github.com/B-A-D-R-SL/iris/issues/569) | Must |
| [US-77 Ask a person to review an automated decision](https://github.com/B-A-D-R-SL/iris/issues/570) | Must |
| [US-78 Ask for a correction](https://github.com/B-A-D-R-SL/iris/issues/571) | Must |
| [US-79 Close my account and delete my data](https://github.com/B-A-D-R-SL/iris/issues/572) | Must |
| [US-80 Confidentiality incident register](https://github.com/B-A-D-R-SL/iris/issues/573) | Should |

## What we do today

- **Generated data only.** The mock notices of assessment used for testing carry the watermark *SPÉCIMEN – DOCUMENT FICTIF – NE PAS UTILISER* ([spec](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-data/mock-notices-of-assessment.md)).
- **AI reading providers checked against Law 25.** [[Notice Reading – Law 25 Evidence]] compares Azure AI Document Intelligence and Gemini on Vertex AI for B.A.D.R.'s privacy impact assessment; only fictional or public redacted notices were sent to either service.
- **Reviews check for personal data.** [Review rule 5](https://github.com/B-A-D-R-SL/iris/blob/main/docs/05-process/review-rules.md): never log, email or store a SIN, income amounts, immigration status or document text outside their tables. CodeRabbit's review setup also includes a "Sensitive data" check.
