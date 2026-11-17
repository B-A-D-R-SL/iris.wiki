Iris should be usable by every household B.A.D.R. serves, including people with disabilities, people more comfortable in English, and people without a smartphone.

The targets (WCAG 2.1 AA, French and English, phone-first) are NFR-01 to NFR-03 on [[Non-Functional Requirements]].

Status on November 17, 2026, against `main`.

## No smartphone needed

Households can register in person: a B.A.D.R. intake worker registers walk-in households at the counter ([US-17](https://github.com/B-A-D-R-SL/iris/issues?q=US-17), [US-18](https://github.com/B-A-D-R-SL/iris/issues?q=US-18)), and consent is given verbally ([[User Consent]]). Reserving on someone's behalf is not built yet.

## How we check it

- **Automated accessibility checks (axe).** `expectNoAxeViolations` in [render.tsx](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/test/render.tsx) runs axe-core on a rendered screen and fails on any violation. 20 test files use it, covering the sign-in, invitation and partner application screens, staff search, household, walk-in and store screens, store listing posting and pickup confirmation, household listings, listing detail and reserving, categories, and the shared form fields, states and status badges. Example: [SignIn.test.tsx](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/areas/public/pages/SignIn.test.tsx).
- **Contrast.** axe's colour-contrast rule is turned off because jsdom doesn't render colours. Instead, [contrast.test.ts](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/app/contrast.test.ts) checks the theme's colour pairs against the WCAG 2.1 ratios. Colours on a real screen still need a browser review.
- **Translations:** an automated test checks that French and English have exactly the same keys and no empty text ([i18n test](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/test/i18n.test.ts)). [Review rule 7](https://github.com/B-A-D-R-SL/iris/blob/main/docs/05-process/review-rules.md): all visible text goes through translations, with French and English entries.
- **Not checked automatically yet:** full keyboard use, visible focus, screen-reader use and phone sizes. They are planned for the end-to-end harness ([SET-20](https://github.com/B-A-D-R-SL/iris/issues/411)) and the audit below.
- **Audit:** [SET-27 Accessibility and security audit](https://github.com/B-A-D-R-SL/iris/issues/418), planned for Release 3.
