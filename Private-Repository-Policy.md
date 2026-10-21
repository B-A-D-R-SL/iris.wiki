The Iris repository is **public**, so nothing confidential may ever go in it: not in code, tests, seed data, screenshots, logs, issues or pull requests.

## What never goes in the repository

- **Real personal data.** No real names, addresses, documents or incomes. We only use generated data; the mock notices of assessment are watermarked *SPÉCIMEN – DOCUMENT FICTIF – NE PAS UTILISER*. See [[Privacy & Data Protection]].
- **Secrets.** Passwords, tokens and keys live in environment variables and GitHub secrets. `.env` files are ignored by Git; only the `.env.example` templates are committed. See [[Security]].
- **Signed agreements.** The Stakeholder Responsibilities and Liability Limitation form and the Sponsorship Acknowledgement form contain signatures, so they were submitted privately to the instructor instead. See [[Stakeholder]].

## How we check

- Reviewers check every pull request against [review rule 5](https://github.com/B-A-D-R-SL/iris/blob/main/docs/05-process/review-rules.md): never log, email or store a SIN, income amounts, immigration status or document text outside their tables.
- CodeRabbit's review setup includes a "Sensitive data" check.
