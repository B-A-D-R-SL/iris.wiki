Whether the team needs a non-disclosure or confidentiality agreement with B.A.D.R. and what has to be signed before real data enters Iris.

## Release 1: no NDA needed

Release 1 uses fictional data only (PRV-10 on [[Privacy & Data Protection]]): a generated seed set and watermarked mock notices. The team received no personal information from B.A.D.R., and the repository is public ([[Private Repository Policy]]). There was nothing for an NDA to protect beyond what the signed forms already cover.

What the team still keeps confidential now:

- **The signed forms**, because they carry signatures (kept out of the repository).
- **Anything B.A.D.R. shares that isn't meant to be public.** The minutes so far record product feedback, not internal procedures or beneficiary information ([November 11 meeting](Meeting-Minutes#november-11-2026)). If B.A.D.R. shares internal documents, they stay out of the repository and the wiki unless B.A.D.R. agrees.
- **Secrets and staging credentials** ([[Repository Access]]).

## Before the pilot with real households: confidentiality agreement required

The pilot, tentatively in Release 3, brings real household data into Iris once B.A.D.R. signs the privacy impact assessment (PRV-09, [SET-23 #414](https://github.com/B-A-D-R-SL/iris/issues/414)). Law 25 requires that only people who need personal information for their work can see it, and B.A.D.R. remains responsible for it. A written confidentiality agreement is therefore required first.

| Item | Plan |
| --- | --- |
| What it covers | Real household information, notices of assessment and the values read from them, eligibility decisions, B.A.D.R. internal procedures, and any production credentials |
| Who signs | B.A.D.R. and every team member who could see real data: anyone with production access, database access or staff accounts used during the pilot. Team members who only work on code with fictional data don't need production access. |
| When | Before the first real household is registered, and before anyone gets production access |
| Main terms | Use only for the pilot; no copies outside Iris (no screenshots, exports or real data in issues, tests or chats, including AI tools); report any incident to B.A.D.R. at once (PRV-08); return or destroy on request and at the end of the course ([[Repository Retention]]) |
| Who drafts it | B.A.D.R. supplies or approves the text; the team does not write its own legal terms. *A lawyer or B.A.D.R.'s board should confirm the text.* |

This plan was approved by B.A.D.R., recorded by the team on November 17, 2026. The agreement itself is not yet drafted or signed.

Providers that process notices for B.A.D.R. (Azure or Google) are covered by their own data processing terms, signed between B.A.D.R. and the provider, not by this agreement; see [[Notice Reading – Law 25 Evidence]].
