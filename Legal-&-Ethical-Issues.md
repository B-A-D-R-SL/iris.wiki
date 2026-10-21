Iris decides who gets help and handles income documents from vulnerable households. These are the legal and ethical points that shape it. The related project risks are on [[Risks]].

## Privacy law

- Quebec's privacy law (Law 25) applies, and B.A.D.R. is responsible for the data. Details: [[Privacy & Data Protection]].
- B.A.D.R. signs a privacy impact assessment before any real personal data enters Iris.
- Serious confidentiality incidents are reported to the Commission d'accès à l'information and the people affected.

## Collect as little as possible

- No social insurance number, immigration status or document numbers; from the notice of assessment, only line 199 (total income).
- Checking immigration status is out of scope.
- Consent is asked before any upload, one box per purpose ([[User Consent]]).

## Fair and explainable decisions

- Eligibility uses fixed rules, and every decision stores its inputs, threshold, rule version and result ([US-16 Eligibility engine](https://github.com/B-A-D-R-SL/iris/issues/457)).
- Automated decisions are announced, explained on the privacy page, and a household can ask a person to review one ([US-77](https://github.com/B-A-D-R-SL/iris/issues/570)).
- Priority scores are never shown to households.

## No real data during development

We only use generated data. The mock notices of assessment are watermarked *SPÉCIMEN – DOCUMENT FICTIF – NE PAS UTILISER*, and no real personal data goes in code, tests, screenshots, logs or issues.

## Agreements and AI use

- B.A.D.R. and the team signed the Stakeholder Responsibilities and Liability Limitation form and the Sponsorship Acknowledgement form (see [[Stakeholder]]).
- We declare our use of AI tools; see [[AI Usage Policy]].
