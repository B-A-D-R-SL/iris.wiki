## Targets

From NFR-04 in [[Non-Functional Requirements]]:

- 95% of data requests answered in under 500 ms at 100 requests per second
- Household search under 1 second with 5,000 households
- First page load under 3 seconds on a mid-range phone with 4G

## Story targets

| Story | Target |
| --- | --- |
| [US-22 AI reads the notice of assessment](https://github.com/B-A-D-R-SL/iris/issues/474) | Result within 60 seconds; if it fails, the notice is left for manual entry |
| [US-33 Post a listing](https://github.com/B-A-D-R-SL/iris/issues/491) | Median time to post 60 seconds or less with three test users |
| [US-63 Find a household](https://github.com/B-A-D-R-SL/iris/issues/551) | Results in under 1 second with 5,000 households |

## How we'll check

[SET-26 Load test](https://github.com/B-A-D-R-SL/iris/issues/417), planned with Locust. Nothing has been measured yet.
