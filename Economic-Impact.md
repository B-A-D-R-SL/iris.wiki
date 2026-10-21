Iris will help B.A.D.R. show the economic value of the goods it redistributes, and it's designed to be cheap to run.

## Measuring the value redistributed

- **Each listing has a value.** Stores can enter an estimated value. If they leave it empty, Iris uses the category's default value × quantity ([US-40](https://github.com/B-A-D-R-SL/iris/issues/511)).
- **Iris adds it up.** The value redistributed is the sum of the estimated value of picked-up units for a date range, by category ([US-72](https://github.com/B-A-D-R-SL/iris/issues/564)).
- **B.A.D.R. can report it.** A dashboard for any date range ([US-70](https://github.com/B-A-D-R-SL/iris/issues/562)) and a CSV export for grant applications ([US-71](https://github.com/B-A-D-R-SL/iris/issues/563)). Both show totals only, never names.

## Default value per category

Set by the team where B.A.D.R. hadn't specified anything; an admin can change them ([business rules](https://github.com/B-A-D-R-SL/iris/blob/main/docs/02-requirements/business-rules.md)).

| Category | Food | Default value |
| --- | --- | --- |
| Fruits and vegetables | Yes | $5 |
| Bakery | Yes | $4 |
| Dairy and eggs | Yes | $6 |
| Meat and fish | Yes | $10 |
| Prepared meals | Yes | $8 |
| Dry goods | Yes | $4 |
| Canned goods | Yes | $3 |
| Frozen food | Yes | $7 |
| Beverages | Yes | $3 |
| Baby food | Yes | $5 |
| Personal hygiene | No | $5 |
| Household cleaning | No | $5 |
| Baby care | No | $8 |
| Clothing | No | $10 |
| School supplies | No | $5 |
| Other | No | $5 |

## Low running cost

B.A.D.R. is a nonprofit with no developers, so Iris has to be cheap to run after the project ends. Hosting is estimated at about 35 to 50 USD per month, covered by B.A.D.R.'s Microsoft nonprofit grant. See [[Cloud Cost Estimation]].
