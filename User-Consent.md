How Iris records a household's consent to the use of its data. Privacy rules are on [[Privacy & Data Protection]] (PRV-02).

Status on November 17, 2026, against `main`.

## What exists in Release 1: walk-in verbal consent

Release 1 has one consent: consent to data processing, given verbally at a walk-in registration. There is no online application yet, so households never tick a box themselves.

- **On the screen.** In the walk-in form's holder step, the intake worker reads the notice aloud and ticks "I agree that B.A.D.R. uses this information to check my eligibility" ("J'accepte que B.A.D.R. utilise ces renseignements pour vérifier mon admissibilité") once the person agrees ([HolderStep.tsx](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/areas/staff/pages/WalkIn/HolderStep.tsx)). The help text says: "Read the notice aloud; the person agrees verbally. The time and the text version are saved."
- **What is stored.** The time consent was given and the consent text version (`2026-11-v1`), on the household ([households/models.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/models.py), `CONSENT_TEXT_VERSION` and `_apply_consent` in [households/services.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/services.py)). Sending consent again keeps the first time. While the file is a draft, unticking the box clears both values.
- **What it blocks.** No notice of assessment can be recorded before consent ([notice_services.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/notice_services.py#L32), [FIX-30](https://github.com/B-A-D-R-SL/iris/issues/714), [PR #716](https://github.com/B-A-D-R-SL/iris/pull/716)), and the file can't be submitted without it ([households/services.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/services.py)).
- **Tests.** [test_walk_in.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/tests/test_walk_in.py) (time and text version stored, first time kept, unticked consent removed, consent must be a boolean) and [test_record_notice.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/tests/notices/test_record_notice.py) (notice refused until consent, including consent withdrawn during the upload).

The partner application form has its own required box: the store agrees to be contacted about its application ([PartnerApply.tsx](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/areas/public/pages/PartnerApply.tsx)). It links to `/privacy`, which is still a placeholder until the privacy page story ([US-73](https://github.com/B-A-D-R-SL/iris/issues/566)).

## What is planned

None of the following exists yet. None of these stories has an iteration yet; all are targeted for Release 2 (tentative), before real households use Iris online.

| Story | What it adds |
| --- | --- |
| [US-20 Consent before any upload](https://github.com/B-A-D-R-SL/iris/issues/472) | A plain-language notice (purposes, AI reading, where data is stored, how long, rights, privacy officer) and separate boxes for each purpose, shown before an applicant uploads anything online. The consent text version and time are stored for each. |
| [US-76 Withdraw optional consents](https://github.com/B-A-D-R-SL/iris/issues/569) | Households withdraw optional consents later, such as the daily email. |
| [US-77 Ask a person to review an automated decision](https://github.com/B-A-D-R-SL/iris/issues/570) | Households ask for a person to review an eligibility decision. |

US-20 plans one box per purpose. Their French and English labels already exist in the translation files ([en/household.json](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/shared/i18n/en/household.json)), but only the first is shown today, on the walk-in screen.

| Purpose | Français | English | Required |
| --- | --- | --- | --- |
| Data processing | J'accepte que B.A.D.R. utilise ces renseignements pour vérifier mon admissibilité | I agree that B.A.D.R. uses this information to check my eligibility | Yes (walk-in today; online with US-20) |
| AI reading | J'accepte qu'un logiciel lise mes avis de cotisation pour remplir les champs | I agree that software reads my notices of assessment to fill in the fields | Yes, online (US-20) |
| Daily email | Je veux recevoir un courriel quotidien des nouvelles offres | I want a daily email of new listings | No, unticked by default (US-20) |
