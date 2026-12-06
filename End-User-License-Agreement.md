**Status: draft.** These are the terms of use for the hosted Iris service. The draft was approved by B.A.D.R., recorded by the team on November 17, 2026. It has not been reviewed by a lawyer. Before the pilot with real households (tentatively Release 3), B.A.D.R. still has to have it checked by a lawyer, adopt it formally (board or delegated authority) and publish the French and English versions in the app. Until then nobody is asked to accept it, because Release 1 runs only on fictional data and has no public deployment.

## Two different licences

| What | Governed by | Who it binds |
| --- | --- | --- |
| The **source code** in [B-A-D-R-SL/iris](https://github.com/B-A-D-R-SL/iris) | [[MIT License]] | Anyone who copies, changes or redistributes the code |
| **Using the Iris service** that B.A.D.R. hosts (accounts, listings, reservations, the data in it) | These terms, together with the privacy policy | B.A.D.R. staff, partner stores and households who sign in |

The MIT licence gives no right to use B.A.D.R.'s hosted service, its data or its accounts. These terms give no rights over the code beyond what the MIT licence already gives.

## Where users accept it

Households accept them when they create an account ([US-02 (#426)](https://github.com/B-A-D-R-SL/iris/issues/426), [PR #811](https://github.com/B-A-D-R-SL/iris/pull/811)): the sign-up form requires an "I accept the terms of use and the privacy policy" box ([SignUpFields.tsx](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/areas/public/pages/SignUpFields.tsx)), and the account records when it was ticked (`terms_accepted_at`). For now the box links only to the privacy policy: these terms are an English draft, and Iris must show an approved French version before linking them (Charter of the French language, s. 55). Staff and partner stores will accept them when they first sign in. This is planned for Release 2 and not built yet.

---

## Terms of use (draft)

### 1. Who operates Iris

Iris is operated by B.A.D.R. (Bureau Associatif pour la Diversité et la Réinsertion), a nonprofit in Montréal, Québec. B.A.D.R. decides who can use the service, its eligibility and redistribution rules, and how the data is used. The software was built by a team of Concordia University students for SOEN 490; the students don't operate the service.

### 2. Who may use it

| User | Access |
| --- | --- |
| B.A.D.R. staff (admins, intake workers) | Invited by an admin; access limited to their role |
| Partner stores | After B.A.D.R. approves their application; they post donated goods and manage pickups for their store only |
| Households | After B.A.D.R. confirms eligibility; they browse and reserve goods for their own household |

### 3. Accounts

- Give accurate information. Households must give true information about their household and income; B.A.D.R. may check it.
- Keep your password to yourself and don't share your account. Staff and partner accounts belong to one person, not to an office.
- Tell B.A.D.R. right away if you think someone else used your account.
- B.A.D.R. may suspend or close an account that breaks these terms or its rules (for example, repeated missed pickups under its strike rules), and will tell the person why.

### 4. Acceptable use

You may not:

- use Iris for anything other than redistributing donated goods through B.A.D.R.;
- resell goods received through Iris, or reserve goods for someone outside your household;
- list goods that B.A.D.R. forbids (its restricted categories and safety lists, [US-34](https://github.com/B-A-D-R-SL/iris/issues/497));
- look at, copy or share another person's information unless your role needs it for B.A.D.R.'s work;
- try to get around access controls, overload the service, scrape it or test its security without B.A.D.R.'s written permission (security problems: [[External Developer Policy]]).

### 5. Your data

B.A.D.R. is responsible for personal information in Iris under Quebec's Act respecting the protection of personal information in the private sector (Law 25). In short:

- Iris collects only what eligibility and pickups need, and never a social insurance number or immigration status.
- Data is stored and processed in Canada.
- Eligibility is decided by fixed rules approved by B.A.D.R.; you can ask a person to review an automated decision.
- Data is deleted or anonymized after set periods.
- You can ask to see, correct, download or delete your data.

The details, the retention periods and your rights are in the privacy policy: [[Privacy & Data Protection]] and [[User Consent]]. If the privacy policy and these terms disagree on personal information, the privacy policy applies.

### 6. Goods and pickups

B.A.D.R. and partner stores give goods as donations. B.A.D.R. doesn't guarantee that a given item will be available, and a reservation isn't a sale. Partner stores are responsible for the condition and safety of what they list.

### 7. No warranty

Iris is provided "as is". B.A.D.R. tries to keep it available and correct but doesn't promise that it will be uninterrupted or error-free.

### 8. Limits of liability

To the extent Quebec law allows, B.A.D.R. isn't liable for indirect losses or for losses caused by goods given through Iris. Nothing in these terms limits liability for intentional or gross fault, or for bodily or moral injury, which the Civil Code of Québec does not allow to be excluded (art. 1474), or any right a consumer has under the Consumer Protection Act. *Lawyer to confirm the wording.*

### 9. Changes

B.A.D.R. may change these terms. It will tell users in the app and by email at least 30 days before a change that affects their rights, and show the date of the current version. Using Iris after that date means accepting the new version; a user who doesn't accept can close their account. *Lawyer to confirm the notice period, including the Consumer Protection Act rules on changing a contract.*

### 10. Language

These terms are written in French and English. Iris shows the French version first, as the Charter of the French language (s. 55) requires for contracts of adhesion; a user may then choose to be bound by the English version. If the two differ, the French version applies.

### 11. Governing law

These terms are governed by the laws of Québec and the federal laws of Canada that apply there. Disputes go to the courts of the judicial district of Montréal, without limiting a consumer's right to sue where they live.

### 12. Contact

B.A.D.R.'s privacy officer (see [[Stakeholder]]) answers questions about these terms and about personal information. *Contact details to be added by B.A.D.R.*

---

## Open points for B.A.D.R. and its lawyer

| Point | Why it needs a decision |
| --- | --- |
| Consumer Protection Act | Households may count as consumers even though the service is free; this affects sections 8, 9 and 11. |
| Liability exclusions | Must respect art. 1474 C.c.Q. and the Consumer Protection Act. |
| Partner store terms | Partner stores may need their own agreement (food safety, recalls, liability for listed goods). |
| French version | To be written and approved; it must be shown first (Charter of the French language, s. 55), and the draft makes it prevail over the English text. |
| Strike and suspension rules | Must match the rules B.A.D.R. sets in Iris's rule settings. |
| Contact details | B.A.D.R. to supply the privacy officer's published contact. |
