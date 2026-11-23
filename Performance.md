The overall performance targets are NFR-04 on [[Non-Functional Requirements]]: 95% of data requests answered in under 500 ms at 100 requests per second, household search under 1 second with 5,000 households, and the first page load under 3 seconds on a mid-range phone with 4G.

Status on November 17, 2026. Code and test links point to `main`. The audit indexes, the query-count tests and the audit timing test come from [FIX-19 (#645)](https://github.com/B-A-D-R-SL/iris/issues/645).

## Story targets

| Story | Target |
| --- | --- |
| [US-22 AI reads the notice of assessment](https://github.com/B-A-D-R-SL/iris/issues/474) | Result within 60 seconds; if it fails, the notice is left for manual entry |
| [US-33 Post a listing](https://github.com/B-A-D-R-SL/iris/issues/491) | Median time to post 60 seconds or less with three test users (not measured yet; see [Not measured yet](#not-measured-yet)) |
| [US-63 Find a household](https://github.com/B-A-D-R-SL/iris/issues/551) | Results in under 1 second with 5,000 households |

## Expected bottlenecks and our approach

| Bottleneck | Why it could be slow | Approach | Code | Evidence |
| --- | --- | --- | --- | --- |
| Household search with 5,000 households ([US-63](https://github.com/B-A-D-R-SL/iris/issues/551)) | Partial, accent-insensitive matches on names, email, phone, member number and address can't use ordinary indexes, and every search also counts its results | Trigram (`pg_trgm`) GIN indexes on stored, normalized search columns. One query returns the page and the total (a window count). 20 results a page, at most 100. The files returned are audited with one batch insert. Database connections are reused for 60 seconds | [households/models.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/models.py), [0004_staff_search_indexes.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/migrations/0004_staff_search_indexes.py), [households/queries.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/queries.py), [household search guide](https://github.com/B-A-D-R-SL/iris/blob/main/docs/guides/household-search.md) | [test_search_performance.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/tests/test_search_performance.py), [test_search_load.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/tests/test_search_load.py) |
| A popular listing being reserved ([US-41](https://github.com/B-A-D-R-SL/iris/issues/513)) | Many households try to take the last units at the same moment | The household's row is locked (`select_for_update`), so one household's requests run one at a time. Units are taken with one conditional update (`quantity_reserved + n`, only while `quantity_total` allows it), so the listing is never read, changed and written back, and only that update briefly locks it. A household that loses the race is told what is left | [households/services.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/services.py) (`lock_approved_household`), [listings/services.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/listings/services.py) (`take_units`), [reservations/services.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/reservations/services.py) (`reserve`) | [test_concurrency.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/reservations/tests/test_concurrency.py), [test_take_units.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/listings/tests/test_take_units.py); under load: [SET-26](https://github.com/B-A-D-R-SL/iris/issues/417) |
| Browsing listings when a drop is announced ([US-36](https://github.com/B-A-D-R-SL/iris/issues/504)) | Many households open the list at once | One query per page. Listings are indexed on (status, pickup end) and (store, pickup start) | [listings/models.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/listings/models.py), [listings/queries.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/listings/queries.py) (`browse_listings`) | [test_visible_listings.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/listings/tests/test_visible_listings.py) |
| AI reading a notice of assessment ([US-22](https://github.com/B-A-D-R-SL/iris/issues/474), not built yet) | A model call can take tens of seconds. The server runs 2 web workers with a 60-second timeout, so a reading inside the request would hold a worker that long | Planned: read the notice in a background job (Procrastinate, which already sends email with retries), so the upload returns at once. Stop after 60 seconds and leave the notice for manual entry. See [ADR 0005](https://github.com/B-A-D-R-SL/iris/blob/main/docs/adr/0005-notice-reading.md) and [[Notice Reading]] | [notifications/tasks.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/notifications/tasks.py) (the job pattern to reuse), [release.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/iris/release.py) (workers and timeout) | Pass criteria are in ADR 0005; measured when US-22 is built |
| Photo upload with a listing ([US-33](https://github.com/B-A-D-R-SL/iris/issues/491)) | Decoding and resizing a large phone photo uses the web worker's CPU | The size limit (5 MiB) is checked before the file is read as an image, and the pixel limit (20 megapixels) before it is decoded. Photos are resized to at most 1280 pixels and stored in private Blob Storage. The photo is deleted if posting fails. Processing stays in the request for now. If [SET-26](https://github.com/B-A-D-R-SL/iris/issues/417) shows slow posting, it moves to a background job | [adapters/photos.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/adapters/photos.py), [adapters/blob_photos.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/adapters/blob_photos.py), [listings/services.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/listings/services.py) | [test_photos.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/tests/test_photos.py), [test_blob_photos.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/tests/test_blob_photos.py) |
| Audit search ([US-62](https://github.com/B-A-D-R-SL/iris/issues/547)) | Every household view is an audit event (each household search result counts as one), so the audit log becomes the largest table | Two indexes, newest first: (target type, target ID, created at) for one household's history, and (created at) for date ranges and the first page. Searches by staff member can use the index Django adds to the actor column. The dates searched are turned into a time range, so the indexes apply. 20 events a page, at most 100 | [audit/models.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/audit/models.py), [0009_search_indexes.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/audit/migrations/0009_search_indexes.py), [audit/queries.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/audit/queries.py), [audit/api/views.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/audit/api/views.py) | [audit/tests/test_search_performance.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/audit/tests/test_search_performance.py) |

## Measurements

### Audit search with 100,010 events

[audit/tests/test_search_performance.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/audit/tests/test_search_performance.py) seeds a year of fictional events: 274 a day, over 5,000 households and 20 staff members. It runs six searches three times each through the API. It fails if the 95th percentile reaches 500 ms or any search reaches 1 second. With `EXPLAIN`, it also checks that household, date-range and first-page searches read the audit table through an index. It runs in CI on every pull request.

Measured on a developer laptop (Windows 11, PostgreSQL 17 in Docker) on November 15, 2026. "Before" is the same test run without the FIX-19 indexes and date filter. The timings below come from that local run; its raw output is not committed. In CI the test enforces only the limits (95th percentile under 500 ms, every search under 1 second).

| Search | Before | After |
| --- | --- | --- |
| One household | 22 ms | 5 ms |
| One household, one week | 25 ms | 5 ms |
| One staff member | 12 ms | 8 ms |
| One week | 103 ms | 6 ms |
| First page, no filter | 42 ms | 10 ms |
| Page 50, no filter | 37 ms | 10 ms |
| **95th percentile, 18 searches** | **104 ms** | **12 ms** |

Before, the date filter turned each event's time into a date, so PostgreSQL read the whole table. That time grows with the table: at ten times the events, the one-week search would take about a second. The first request after start-up took 0.7 to 1.0 seconds because Django loads its URL configuration then. The test logs it but leaves it out of the limits.

### Database queries per request

These tests fix the number of queries with `django_assert_num_queries`. A change that adds a query, or one query per row, fails CI.

| Request | Queries | Test |
| --- | --- | --- |
| Post a listing | 35, the same with 0 or 10 earlier listings | [test_post_listing_api.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/listings/tests/test_post_listing_api.py) (`test_fix19_posting_takes_a_fixed_number_of_queries`) |
| Search the audit log | 2 (the count, then the page), the same for 1 or 25 events by different staff | [audit/tests/test_search_performance.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/audit/tests/test_search_performance.py) |
| Browse listings | 1 for a page of listings from many stores | [test_visible_listings.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/listings/tests/test_visible_listings.py) |

Posting is the heaviest request. Of its 35 queries, 26 come from Django's model validation (`full_clean`). It checks the foreign keys, then checks the seven database constraints again, one savepoint each. A store posts a few times a day, and the US-33 target is a person's time to post, so we keep the validation and its clear error messages. If [SET-26](https://github.com/B-A-D-R-SL/iris/issues/417) shows posting is slow, the constraint checks can be left to the database.

### Household search with 5,000 households

From US-63 (Iteration 3), in CI on every pull request: [test_search_performance.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/tests/test_search_performance.py) requires the first search under 1 second and checks that the household table is read once per search. [test_search_load.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/tests/test_search_load.py) sends 300 requests at 100 per second and requires 95% of them under 500 ms.

## Not measured yet

- Time to post a listing (US-33): the target "median 60 seconds or less with three test users" has never been measured. The study protocol and timing scripts exist ([time-to-post.md](https://github.com/B-A-D-R-SL/iris/blob/main/docs/usability/time-to-post.md), [frontend/scripts/usability](https://github.com/B-A-D-R-SL/iris/tree/main/frontend/scripts/usability)), but the planned sessions were not run and its results section is empty. It is now part of the [[Pilot Usability Testing]] plan, scheduled for Iteration 8 (by February 5, 2027, tentative: [[Release 2 – Plan]]).
- Load on staging: [SET-26](https://github.com/B-A-D-R-SL/iris/issues/417), with Locust. Staging has not been deployed yet ([[Deployment Plan]]), and SET-26 is not scheduled to an iteration. 200 users, one popular listing, browsing and reserving, and 95% of reads under 500 ms at 100 requests per second.
- First page load under 3 seconds on a mid-range phone with 4G.
- Notice reading time, once [US-22](https://github.com/B-A-D-R-SL/iris/issues/474) is built.

## Known limits

- The audit pager counts every matching event, so a search with no filter counts the whole log. With millions of events, require a date range or show an estimated count.
- The two audit indexes add a little work to every audit write, including the batch of views each household search records.
