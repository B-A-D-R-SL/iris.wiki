Who owns what in Iris, and under which licence. This is the policy the team follows; points that need a lawyer or B.A.D.R.'s decision are marked. The rules for using the hosted service are separate: [[End User License Agreement]].

## Ownership

| What | Owner | Licence or terms |
| --- | --- | --- |
| Source code, tests, scripts, CI files and docs in [B-A-D-R-SL/iris](https://github.com/B-A-D-R-SL/iris) | Copyright notice: B.A.D.R-SL, the GitHub organization ([LICENSE](https://github.com/B-A-D-R-SL/iris/blob/main/LICENSE)). Each student keeps copyright in what they wrote and licenses it under MIT by contributing. | [[MIT License]] |
| This wiki | The team, under the same organization | Public. The team's policy is to treat it as documentation under the same MIT terms. |
| Design mockups in the repo ([docs/03-design/mockups](https://github.com/B-A-D-R-SL/iris/tree/main/docs/03-design/mockups)) and the Figma files | The team | Mockups in the repo: MIT. The Figma source files stay in the team's Figma account. |
| The name "B.A.D.R.", its logo and its own content (rules, category lists, text it supplies) | B.A.D.R. | Not covered by the MIT licence. Use in Iris is with B.A.D.R.'s permission as project sponsor ([[Stakeholder]]). No B.A.D.R. logo is committed to the repository. |
| City of Montréal and City of Saint-Léonard logos (requested at the [November 11 meeting](Meeting-Minutes#november-11-2026) for a partners section) | The cities | Not in the repo. Each city's logo-use rules must be followed and their permission obtained through B.A.D.R. before they're shown. |
| Partner store names and logos | Each store | Shown only for stores B.A.D.R. has approved, as part of their partnership. |
| Data in a running Iris (households, notices, listings) | Not owned by the team. B.A.D.R. is responsible for it under Law 25. | [[Privacy & Data Protection]] |
| Fictional seed data and mock notices of assessment | The team | MIT. The mock notices are drawn by the team's generator and carry a *SPÉCIMEN – DOCUMENT FICTIF* watermark; they follow the structure of a real notice but not its graphic design: no logo, and the form code reads `TPF-99 (SPÉCIMEN)` ([spec](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-data/mock-notices-of-assessment.md)). |

Whether Concordia University has any claim on student coursework is governed by its own intellectual property policy; the team has not had it reviewed. *To confirm with the instructor before the handover in April 2027 ([[Repository Retention]]).*

## Contributions: inbound = outbound

Anyone who contributes (team member or outsider) licenses their contribution under the same MIT licence as the rest of the repository. There is no separate contributor agreement. A contributor must only submit work they have the right to license this way. See [[Code Contribution Policy]] and [[External Developer Policy]].

## Third-party code

| Kind | Rule |
| --- | --- |
| Libraries | Each keeps its own licence. They're listed on [[External Libraries]] and pinned in `uv.lock` and `pnpm-lock.yaml`. A new dependency must have a licence compatible with MIT distribution (for example MIT, BSD, Apache 2.0, ISC); copyleft licences (GPL, AGPL) need a team decision first. |
| Fonts | Inter, bundled through `@fontsource/inter` ([main.tsx](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/main.tsx)), under the SIL Open Font License 1.1. JetBrains Mono is only named as a fallback in CSS and isn't bundled. |
| Icons | Tabler Icons (`@tabler/icons-react`), MIT. |
| Copied snippets | Code copied or adapted from elsewhere (documentation, Stack Overflow, another project) gets a comment with its source and licence where it's used. Stack Overflow content is CC BY-SA, so copy ideas, not large blocks. |

## AI-generated code

The team uses AI coding tools. AI-generated code is part of the repository under the same MIT licence, and the student who commits it is responsible for it as for their own code.

- Every source file starts with its AI contribution line; every feature or fix PR declares its level and lists the AI-assisted files ([AGENTS.md](https://github.com/B-A-D-R-SL/iris/blob/main/AGENTS.md), [PR template](https://github.com/B-A-D-R-SL/iris/blob/main/.github/pull_request_template.md)).
- Tools and AI-assisted features are recorded per iteration on [[AI Usage]].
- Copyright in purely AI-generated material is legally unsettled in Canada. The team's position is practical: the code is reviewed and changed by students before merge, it is released under MIT either way, and the declarations show exactly which files had AI help. *Not a legal opinion.*
- Reviewers watch for AI output that reproduces recognizable third-party code; if found, it's rewritten or attributed.

## Not yet done

- No third-party notices file is generated from the lock files. B.A.D.R. should get one with the handover so it can meet the attribution terms of the libraries when it redistributes Iris.
