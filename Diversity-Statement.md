How Iris deals with equity and diversity. B.A.D.R. is the *Bureau Associatif pour la Diversité et la Réinsertion*: the people it serves differ in age, disability, language, family structure, culture, immigration history, work hours and access to technology. Iris has to work for all of them, not only for someone with a recent smartphone who reads French well.

B.A.D.R. sets eligibility and distribution policy; the team makes that policy visible, testable and open to correction ([[Stakeholder Responsibilities]]).

**Draft approved by B.A.D.R.** (Nadia Misraoui, General Coordinator), recorded by the team on November 17, 2026.

Status on November 17, 2026, against `main`.

## Commitments and evidence

| Commitment | What Iris does | Evidence | Still to do |
| --- | --- | --- | --- |
| No smartphone or email needed | Staff register households in person; consent is read aloud and given verbally | [US-17 #461](https://github.com/B-A-D-R-SL/iris/issues/461), [US-18 #466](https://github.com/B-A-D-R-SL/iris/issues/466), [[User Consent]] | Staff reserving goods for a household who has no phone (not built) |
| French and English | Every screen and email in both, French by default | [i18n.test.ts](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/test/i18n.test.ts) fails on a missing or empty text (NFR-01) | Check that the wording is understood, not only that it exists, in the [[Pilot Usability Testing]] sessions |
| People with disabilities | WCAG 2.1 AA target: labelled fields, keyboard use, contrast, status not shown by colour alone | axe checks in 20 test files, [contrast.test.ts](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/app/contrast.test.ts), shared status badges with text ([[Accessibility]]) | Keyboard, focus and screen-reader checks: [SET-20 #411](https://github.com/B-A-D-R-SL/iris/issues/411), [SET-27 #418](https://github.com/B-A-D-R-SL/iris/issues/418) |
| Older or cheaper phones | Phone-first layouts from 360 px | Responsive Mantine layouts (NFR-02) | Not yet checked on real devices (NFR-02, SET-20) |
| Decisions based only on need | Eligibility uses household size and line-199 income against the official low-income cut-offs, nothing else. Iris doesn't ask for ethnicity, religion, immigration status or social insurance number, so it can't use them | [Business rules BR-ELIG-001 to 003](https://github.com/B-A-D-R-SL/iris/blob/main/docs/02-requirements/business-rules.md), PRV-01 on [[Privacy & Data Protection]] | Fairness review of the priority formula with B.A.D.R. before [US-50 #530](https://github.com/B-A-D-R-SL/iris/issues/530) |
| Households without a tax return | B.A.D.R. decides these case by case: an agent checks the person's entry papers in person, and newcomers who just arrived without a notice are helped most of the time (B.A.D.R., November 17, 2026). In Iris, staff record a non-filing reason, the file goes to a person, and non-filers are never counted as zero income. Iris has no field for entry papers or immigration status (PRV-01) | BR-DOC-003 and walk-in approval rules ([business rules](https://github.com/B-A-D-R-SL/iris/blob/main/docs/02-requirements/business-rules.md)) | The review queue that resolves these files (US-66, US-68): until it exists, such a file can't be approved in Iris |
| Dignity | No stigmatizing labels; priority scores never shown to households or stores; files visible only to authorized staff | PRV-03, role tests in each module's `test_api.py` | Plain-language privacy page [US-73 #566](https://github.com/B-A-D-R-SL/iris/issues/566) |
| A right to a human answer | Staff see the reasons for every decision; households will be able to ask a person to review one | [DecisionOutcome.tsx](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/areas/staff/pages/WalkIn/DecisionOutcome.tsx) | [US-77 #570](https://github.com/B-A-D-R-SL/iris/issues/570) |
| Practical constraints | Pickup windows, no-show strikes and exceptions are reviewed for people who work, care for others, have a disability or no car | Not built: priority and strikes are not coded yet (the [priority module](https://github.com/B-A-D-R-SL/iris/tree/main/backend/modules/priority) is an empty skeleton, and every approved household sees every listing). The team's proposals are in [US-50 #530](https://github.com/B-A-D-R-SL/iris/issues/530) and [US-54 #534](https://github.com/B-A-D-R-SL/iris/issues/534). The proposed priority rules and the warnings and penalties for missed pickups (strikes) are planned for Iteration 7 (December 16, 2026 to January 19, 2027, [[Iteration 5 – Plan]]). They have been shared with B.A.D.R. and are under its validation; this page will be updated once B.A.D.R. validates them | Strike and exception rules from B.A.D.R. ([ES-07](https://github.com/B-A-D-R-SL/iris/issues/529)); the UI never invents a penalty or exemption |

These are delivery targets with their evidence; Iris has not passed a full accessibility audit, and fairness can only be judged once B.A.D.R. approves the priority rules.

## Languages beyond French and English

Most households B.A.D.R. serves are immigrants. Besides French and English, the languages it hears most are **Creole, Arabic, Spanish and Italian** (B.A.D.R., November 17, 2026). Release 1 covers French and English only, so people like Lina, a newcomer parent ([[Personas]]), rely on B.A.D.R. staff in person. The team will decide with B.A.D.R. whether household screens and emails, or the planned community-resource assistant ([[Functional Requirements]]), add some of these languages.

## Testing with real people

Feedback is collected through B.A.D.R., voluntarily, from people with different needs and from the staff who help them. Taking part never affects anyone's access to help. Until the privacy impact assessment is signed, tests use fictional scenarios only, and no identifying feedback goes into issues or screenshots. Iris does not collect demographic data just to report on diversity.

## In the team

The team of ten works across modules in pairs, documents decisions in issues and ADRs, and reviews every pull request, so no part of Iris depends on one person ([[Rules]], [[Pull Request & Code Review Process]]). Examples and personas are reviewed for stereotypes. A reported barrier becomes an issue with an owner, not a one-off fix.

## Review record

SET-31 ([#590](https://github.com/B-A-D-R-SL/iris/issues/590)). Teammate review: pending. Record the reviewer, the date and a link to their review comment on #590 here.
