What Iris costs to host on Azure each month, service by service, for staging and for production. Nothing is hosted yet, so these are estimates from Azure's public prices, not bills. Who pays is on [[Budget]].

Reviewed: November 17, 2026.

## What is being priced

The services are the ones the staging design actually uses ([SET-17 ADR](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-architecture/adr-set17-student-staging.md), [staging setup](https://github.com/B-A-D-R-SL/iris/blob/main/docs/guides/azure-staging.md), [deploy workflow](https://github.com/B-A-D-R-SL/iris/blob/main/.github/workflows/deploy-staging.yml)):

| Service | Role in Iris |
| --- | --- |
| App Service, Linux B1, one instance | Runs the single release container: Django/Gunicorn, the built React app and the Procrastinate worker |
| PostgreSQL Flexible Server, Burstable B1ms, 32 GB | Application data and the job queue |
| Blob Storage, Standard LRS (Hot) | Private notices and listing photos |
| Communication Services Email | Invitation and status emails, data stored in Canada |
| Key Vault, Standard | Runtime secrets (already created) |
| GitHub Container Registry (GHCR) | Holds the public release image; free for public packages, so no Azure Container Registry |
| GitHub OIDC sign-in to Azure | Lets the deploy job sign in without a stored password; no cost |

Not in the staging design, so not priced for staging: Azure Container Registry, deployment slots, scale-out, Application Insights / Log Analytics (the ADR keeps structured container logs instead). Production adds Log Analytics as an option.

## Prices and assumptions

- **Source:** the [Azure Retail Prices API](https://prices.azure.com/api/retail/prices) (the data behind Azure's public pricing pages), queried on November 17, 2026: pay-as-you-go, USD, before tax. Pages for reading: [App Service](https://azure.microsoft.com/en-us/pricing/details/app-service/linux/), [PostgreSQL Flexible Server](https://azure.microsoft.com/en-us/pricing/details/postgresql/flexible-server/), [Blob Storage](https://azure.microsoft.com/en-us/pricing/details/storage/blobs/), [Communication Services email](https://azure.microsoft.com/en-us/pricing/details/communication-services/), [Key Vault](https://azure.microsoft.com/en-us/pricing/details/key-vault/), [bandwidth](https://azure.microsoft.com/en-us/pricing/details/bandwidth/).
- **Hours:** 730 per month; everything runs all month.
- **PostgreSQL backups:** free up to the provisioned storage size ([Microsoft Learn](https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/concepts-backup-restore#backup-storage-cost)). Seven-day backups of a small database stay under 32 GB, so they cost nothing here.
- **Outbound data:** the first 100 GB per month are free; Iris stays well under that.
- **Volumes** (files, emails, operations) are the team's assumptions, stated in each table. They are small because staging holds fictional data and B.A.D.R. is one organization.

| Unit price (USD) | West US 2 | Canada East |
| --- | --- | --- |
| App Service Linux B1, per hour | 0.017 | 0.018 |
| App Service Linux B2, per hour | not used | 0.035 |
| PostgreSQL B1ms compute, per hour | 0.017 | 0.0204 |
| PostgreSQL B2s compute, per hour | not used | 0.0408 |
| PostgreSQL storage, per GB-month | 0.115 | 0.138 |
| Blob Hot LRS data, per GB-month | 0.0184 | 0.02 |
| Blob writes / reads, per 10,000 | 0.05 / 0.004 | 0.055 / 0.0044 |
| Email, per message sent / per MB | 0.00025 / 0.00012 | same (global service) |
| Key Vault operations, per 10,000 | 0.03 | 0.03 |
| Log Analytics ingestion, per GB after the free 5 GB | not used | 2.76 |

## Staging

**Region:** pending. The student subscription allows only West US 2 and West US, and on November 14, 2026 neither could create the B1ms database ([staging setup](https://github.com/B-A-D-R-SL/iris/blob/main/docs/guides/azure-staging.md#subscription-and-region)). Both West US 2 and Canada East (where staging goes on B.A.D.R.'s subscription once its Microsoft grant comes through) are shown. West US has no separate column; its prices were not checked.

Volume assumptions: 5 GB of files, 10,000 writes and 100,000 reads a month; 1,000 emails of about 50 KB; 100,000 Key Vault reads.

| Service | West US 2 | Canada East |
| --- | --- | --- |
| App Service B1 (730 h) | 12.41 | 13.14 |
| PostgreSQL B1ms compute (730 h) | 12.41 | 14.89 |
| PostgreSQL storage, 32 GB | 3.68 | 4.42 |
| PostgreSQL backups (within free size) | 0.00 | 0.00 |
| Blob Storage | 0.18 | 0.20 |
| Communication Services email | 0.26 | 0.26 |
| Key Vault | 0.30 | 0.30 |
| GHCR, OIDC, bandwidth | 0.00 | 0.00 |
| **Total per month** | **29.24** | **33.21** |

**With the student free database allowance:** the [operations guide](https://github.com/B-A-D-R-SL/iris/blob/main/docs/guides/azure-staging-operations.md#1-cost-check-before-creating-anything) expects Azure for Students to include 750 B1ms hours, 32 GB of storage and 32 GB of backup a month. If it applies, the West US 2 total drops to about **13.15 USD a month**, inside the 15 USD limit the SET-17 ADR sets so the 100 USD credit lasts six months. This allowance has not been confirmed for this subscription, and the database could not be created at all on November 14, 2026, which is why staging was not deployed for Release 1.

## Production estimate

**Region:** Canada East, on B.A.D.R.'s own subscription (SET-24, [#415](https://github.com/B-A-D-R-SL/iris/issues/415)). Production is not designed in detail yet, so two sizes are shown.

Volume assumptions: 20 GB of files, 50,000 writes and 500,000 reads a month; 3,000 emails of about 50 KB; 100,000 Key Vault reads.

| Service | Minimum (staging sizes) | With headroom |
| --- | --- | --- |
| App Service | B1: 13.14 | B2: 25.55 |
| PostgreSQL compute | B1ms: 14.89 | B2s: 29.78 |
| PostgreSQL storage | 32 GB: 4.42 | 64 GB: 8.83 |
| PostgreSQL backups (within free size) | 0.00 | 0.00 |
| Blob Storage | 0.90 | 0.90 |
| Communication Services email | 0.77 | 0.77 |
| Key Vault | 0.30 | 0.30 |
| Log Analytics | under 5 GB free: 0.00 | 10 GB: 13.80 |
| **Total per month** | **34.42** | **79.93** |
| **Per year** | **about 413** | **about 959** |

- The minimum matches the low end of ADR 0001's "35 to 50 USD per month".
- The headroom option is above the 60 USD per environment limit in NFR-07. The plan is to start at the minimum sizes and move up only when measured load needs it.
- Not included: AI notice reading (planned for Release 2; the service is still a proposal in [ADR 0005](https://github.com/B-A-D-R-SL/iris/blob/main/docs/adr/0005-notice-reading.md)), B.A.D.R.'s own email domain, taxes and currency conversion to CAD.

## Limits and alerts

- NFR-07: under 60 USD per month per environment, with a budget alert.
- The staging subscription already has a 60 USD monthly budget with alerts at 50, 80 and 100%. The operations guide adds an early 15 USD budget before any hosting is created. Budget alerts notify; they don't stop spending. The student subscription has no credit card, so Azure stops services when the credit runs out.

Actual costs will replace these estimates once staging runs.
