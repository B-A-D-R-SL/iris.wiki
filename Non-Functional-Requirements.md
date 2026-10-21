How well Iris must work, beyond what it does.

| ID | Area | Requirement | How we'll check it |
| --- | --- | --- | --- |
| NFR-01 | Languages | Every screen and email in French (default) and English | Automated check that French and English have the same text keys |
| NFR-02 | Devices | Works on phones from 360 px wide and on tablets; last two versions of Chrome, Safari (iOS), Firefox and Edge | Checked at phone size on every pull request that changes a screen |
| NFR-03 | Accessibility | WCAG 2.1 AA: labels on every field, keyboard use, 4.5:1 contrast, visible focus | Automated accessibility checks in tests; [SET-27 Accessibility and security audit](https://github.com/B-A-D-R-SL/iris/issues/418) |
| NFR-04 | Performance | 95% of data requests answered in under 500 ms at 100 requests per second; household search under 1 second with 5,000 households; first page load under 3 seconds on a mid-range phone with 4G | [SET-26 Load test](https://github.com/B-A-D-R-SL/iris/issues/417) |
| NFR-05 | Availability | 99% during the pilot (business hours); planned downtime announced | Uptime monitoring and alerts |
| NFR-06 | Backups | Daily backup kept 7 days | Restore tested at least once |
| NFR-07 | Cost | Hosting under 60 USD per month per environment | Monthly budget alert |

## Privacy and security

Quebec's privacy law (Law 25) applies, and B.A.D.R. is responsible for the data. Two rules shape everything:

- No real personal data goes into Iris before B.A.D.R. signs the privacy impact assessment. Until then we only use generated test data.
- Iris collects only what eligibility and pickups need.

The full lists are on [[Privacy & Data Protection]] (PRV-01 to PRV-10) and [[Security]] (SEC-01 to SEC-10).
