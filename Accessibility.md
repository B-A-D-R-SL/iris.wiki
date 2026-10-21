Iris should be usable by every household B.A.D.R. serves, including people with disabilities, people more comfortable in English, and people without a smartphone.

## Targets

| Area | Requirement |
| --- | --- |
| Accessibility | WCAG 2.1 AA: labels on every field, keyboard use, 4.5:1 contrast, visible focus |
| Languages | Every screen and email in French (default) and English |
| Devices | Works on phones from 360 px wide and on tablets; last two versions of Chrome, Safari (iOS), Firefox and Edge |

These are NFR-01 to NFR-03 in [[Non-Functional Requirements]].

## No smartphone needed

Households can register in person: a B.A.D.R. intake worker registers walk-in households and can reserve for people who need help ([US-17](https://github.com/B-A-D-R-SL/iris/issues?q=US-17), [US-18](https://github.com/B-A-D-R-SL/iris/issues?q=US-18)).

## How we check it

- **Translations:** an automated test checks that French and English have exactly the same keys and no empty text ([i18n test](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/test/i18n.test.ts)). [Review rule 7](https://github.com/B-A-D-R-SL/iris/blob/main/docs/05-process/review-rules.md): all visible text goes through translations, with French and English entries.
- **Audit:** [SET-27 Accessibility and security audit](https://github.com/B-A-D-R-SL/iris/issues/418).
