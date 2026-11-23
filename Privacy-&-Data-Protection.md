Iris handles low-income households' income documents, so Quebec's privacy law (Law 25) applies. B.A.D.R. is responsible for the data.

## Requirements

Status on November 17, 2026, with the same key as [[Security]]. **Done:** built and tested. **Partial:** part is built; what's missing and the issue that finishes it are under [Gaps](#gaps). **Planned:** not built yet; the story and its release are named. Code and test links point to `main`.

| ID | Requirement | Status | Release | Code | Tests |
| --- | --- | --- | --- | --- | --- |
| PRV-01 | Collect only what eligibility and pickups need: no social insurance number, no immigration status, no document numbers, only line 199 of the notice | Done | Release 1 | [households/models.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/models.py), [documents/models.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/documents/models.py), [api/serializers.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/api/serializers.py) | [test_record_notice.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/tests/notices/test_record_notice.py), [test_audit.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/audit/tests/test_audit.py) |
| PRV-02 | Clear consent per purpose before any upload; consent text versioned and stored (see [[User Consent]]) | Partial: walk-in consent done; online consent per purpose planned | Release 1 (walk-in); online in Release 2 (tentative) | [households/services.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/services.py), [notice_services.py line 32](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/notice_services.py#L32) | [test_walk_in.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/tests/test_walk_in.py), [test_record_notice.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/tests/notices/test_record_notice.py) |
| PRV-03 | Most private settings by default: optional emails off, priority scores never shown to households | Partial | Release 2 (tentative) | [reservations/api/serializers.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/reservations/api/serializers.py) | [browse/test_api.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/reservations/tests/browse/test_api.py) |
| PRV-04 | Data stored and processed in Canada, including the reading of notices | Partial | Release 2 (tentative) | Spike evidence only, not application code: [vlm_reader.py](https://github.com/B-A-D-R-SL/iris/blob/main/tools/notice_reading_spike/vlm_reader.py) | Spike: [test_vlm_reader.py](https://github.com/B-A-D-R-SL/iris/blob/main/tools/notice_reading_spike/tests/test_vlm_reader.py) |
| PRV-05 | Automated decisions announced, explained on the privacy page, and reviewable by a person on request | Partial | Release 1 (staff); households in Release 2 (tentative) | [eligibility/models.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/eligibility/models.py), [eligibility/services.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/eligibility/services.py), [DecisionOutcome.tsx](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/areas/staff/pages/WalkIn/DecisionOutcome.tsx) | [test_decision_service.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/eligibility/tests/test_decision_service.py), [test_walk_in_approve_api.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/tests/test_walk_in_approve_api.py), [NoticesDecision.test.tsx](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/areas/staff/pages/WalkIn/NoticesDecision.test.tsx) |
| PRV-06 | Access, correction, download and deletion on request; requests answered within 30 days | Planned | Release 3 (tentative), before the pilot with real households | Not built: [US-75](https://github.com/B-A-D-R-SL/iris/issues/568), [US-78](https://github.com/B-A-D-R-SL/iris/issues/571), [US-79](https://github.com/B-A-D-R-SL/iris/issues/572) | None yet |
| PRV-07 | Retention periods applied automatically (below) | Planned | Release 3 (tentative), before the pilot with real households | Periods stored as settings in [schemas.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/rules/domain/schemas.py); applied by [US-74](https://github.com/B-A-D-R-SL/iris/issues/567) | Settings only: [test_schemas.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/rules/tests/test_schemas.py) |
| PRV-08 | Register of confidentiality incidents; serious incidents reported to the Commission d'accès à l'information and the people affected | Planned | Release 2 (tentative) | Not built: [US-80](https://github.com/B-A-D-R-SL/iris/issues/573) | None yet |
| PRV-09 | B.A.D.R. signs a privacy impact assessment before any real personal data enters Iris | Planned | Before the pilot with real households (tentatively Release 3) | A process, not code: [SET-23](https://github.com/B-A-D-R-SL/iris/issues/414); evidence in [[Notice Reading – Law 25 Evidence]] | Not testable in code |
| PRV-10 | No real personal data in code, tests, seed data, screenshots, logs or issues; generated data only | Done | Release 1 | [seedset.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/iris/seedset.py), [mock_notices/layout.py](https://github.com/B-A-D-R-SL/iris/blob/main/tools/mock_notices/layout.py), [observability.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/iris/observability.py) | [test_seed.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/tests/test_seed.py), [test_generate.py](https://github.com/B-A-D-R-SL/iris/blob/main/tools/mock_notices/tests/test_generate.py), [test_observability.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/tests/test_observability.py) |

## Gaps

| ID | What's missing | Closed by | Release |
| --- | --- | --- | --- |
| PRV-02 | Online consent per purpose (data processing, AI reading, digest emails), with the consent text stored and not just its version. | [US-20](https://github.com/B-A-D-R-SL/iris/issues/472) | Release 2 (tentative) |
| PRV-03 | It holds today only because neither feature exists: no optional email is sent and no priority score is computed. Household screens return no score. Opt-in digest emails and hidden scores come with their features. | [US-20](https://github.com/B-A-D-R-SL/iris/issues/472), [US-60](https://github.com/B-A-D-R-SL/iris/issues/544), [US-50](https://github.com/B-A-D-R-SL/iris/issues/530) | Release 2 (tentative) |
| PRV-04 | Notice reading is locked to Montréal only in the SET-19 spike tool; the backend reader comes with US-22. Staging (SET-17) is meant for fictional data only and has not been deployed yet; its hosting region is pending: the student subscription's policy excludes Canadian compute regions, and the database couldn't be created in the two US regions it allows ([staging decision record](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-architecture/adr-set17-student-staging.md)). The email service keeps its data in Canada. Production targets Canada East. | [US-22](https://github.com/B-A-D-R-SL/iris/issues/474), [SET-24](https://github.com/B-A-D-R-SL/iris/issues/415) | Release 2 for US-22, Release 3 for SET-24 (tentative) |
| PRV-05 | Households hear a walk-in decision from staff at the counter. Iris doesn't yet explain automated decisions to them on a privacy page or let them ask a person to review one. | [US-73](https://github.com/B-A-D-R-SL/iris/issues/566), [US-77](https://github.com/B-A-D-R-SL/iris/issues/570) | Release 2 (tentative) |

## Retention

Default periods, stored as rule-set values ([schemas.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/rules/domain/schemas.py)). B.A.D.R. can't change them from a screen yet ([US-69](https://github.com/B-A-D-R-SL/iris/issues/560)), and no job applies them yet: [US-74 Scheduled deletion](https://github.com/B-A-D-R-SL/iris/issues/567) does (PRV-07). Rejected partner applications have no setting yet.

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

Each right is a user story ([ES-11 Privacy rights](https://github.com/B-A-D-R-SL/iris/issues/565)). None is built yet; all are planned for Release 2 (tentative).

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

- **Only what's needed (PRV-01).** Households and members hold contact, address, status and consent fields only. A notice keeps line 199 total income, the tax year, the name, postal code and date shown on it, and whether staff saw it in person ([households/models.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/models.py), [documents/models.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/documents/models.py)). Walk-in forms refuse any field not on the list ([api/serializers.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/api/serializers.py)), and the audit log refuses personal metadata. The uploaded notice file itself is kept until retention deletes it (PRV-07).
- **Walk-in consent (PRV-02).** Staff read the consent to the person; the time and the consent text version are stored ([households/services.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/services.py)). No notice can be recorded before consent is given ([notice_services.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/notice_services.py#L32), added by [FIX-30](https://github.com/B-A-D-R-SL/iris/issues/714) in [PR #716](https://github.com/B-A-D-R-SL/iris/pull/716), merged), and the file can't be submitted without it. Tests: `test_prv_02_notice_is_refused_until_the_household_consents` and `test_prv_02_consent_withdrawn_during_the_upload_still_refuses` in [test_record_notice.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/tests/notices/test_record_notice.py).
- **Decisions staff can explain (PRV-05).** Each eligibility decision keeps the incomes, threshold and rule version it used, and can't be changed afterwards ([eligibility/models.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/eligibility/models.py)). Staff see the outcome and its reasons in plain words before approving ([DecisionOutcome.tsx](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/areas/staff/pages/WalkIn/DecisionOutcome.tsx)).
- **Generated data only (PRV-10).** The seed command loads a fixed fictional dataset with H0H 0H0 postal codes and 555 phone numbers ([seedset.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/iris/seedset.py)). The mock notices of assessment used for testing carry the watermark *SPÉCIMEN – DOCUMENT FICTIF – NE PAS UTILISER* and a masked social insurance number ([spec](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-data/mock-notices-of-assessment.md)).
- **Logs without personal data (PRV-10).** Backend logs keep only a fixed list of fields (SEC-09 on [[Security]]).
- **AI reading providers checked against Law 25 (PRV-04).** [[Notice Reading – Law 25 Evidence]] compares Azure AI Document Intelligence and Gemini on Vertex AI for B.A.D.R.'s privacy impact assessment; only fictional or public redacted notices were sent to either service. Gemini is used only in this spike tool, not in the backend or frontend. The spike's Gemini reader refuses any region other than Montréal ([vlm_reader.py](https://github.com/B-A-D-R-SL/iris/blob/main/tools/notice_reading_spike/vlm_reader.py)).
- **Reviews check for personal data.** [Review rule 5](https://github.com/B-A-D-R-SL/iris/blob/main/docs/05-process/review-rules.md): never log, email or store a SIN, income amounts, immigration status or document text outside their tables. CodeRabbit's review setup also includes a "Sensitive data" check.
