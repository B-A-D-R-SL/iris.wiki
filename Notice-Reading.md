Spike **SET-19** ([#410](https://github.com/B-A-D-R-SL/iris/issues/410), pull request [#612](https://github.com/B-A-D-R-SL/iris/pull/612)), Iteration 3. **Status:** measured on 2026-10-30; recommendation **proposed**, waiting for B.A.D.R.'s decision ([ADR 0005](https://github.com/B-A-D-R-SL/iris/blob/main/docs/adr/0005-notice-reading.md)).

## The question

Online registration reads each adult's Revenu Québec notice of assessment (name, address, tax year, total income on line 199, notice date), so households type less and clean files can be approved automatically ([US-22](https://github.com/B-A-D-R-SL/iris/issues/474), US-24). Which service should read it, and could it legally read B.A.D.R.'s real notices?

## The two options

| Option | How it reads |
| --- | --- |
| A. Azure AI Document Intelligence | Its layout model returns the page text; our parser finds the labelled values. |
| B. Gemini on Vertex AI, Montréal | A vision model reads images of the pages and answers in JSON, which is checked before use. |

## How they were compared

- **50 generated notices** (34 PDFs, 16 phone photos): 8 to tune each reader, 42 held out, two full runs per reader with the settings frozen first. Pass criteria were fixed before measuring: income at least 95% right on PDFs and 85% on photos, no wrong income given with high confidence, other fields at least 90%, a result within 60 s, at most 0.05 USD per notice.
- **Real-notice conditions:** a public redacted notice and two app screenshots that are not notices.
- **Law 25:** what each provider's documentation and contract say, quoted, for B.A.D.R.'s privacy officer.

## Result

| | A. Document Intelligence | B. Gemini 3.5 Flash |
| --- | --- | --- |
| Total income (held-out PDFs, photos) | 100%, 100% | 100%, 100% |
| Name, address | 90.2%, **80.5% (fails)** | 100%, 100% |
| Tax year, notice date | 100%, 100% | 100%, 100% |
| Wrong values returned | 0 | 0 |
| Unreadable photo and non-notices | nothing returned with high confidence | nothing returned with high confidence |
| Time (95th percentile) | 38 s, from free-tier waits (median 5.6 s) | 5 s |
| Cost per notice | 0.017 USD | 0.014 USD |
| Where it processes | Canada Central (Toronto) | Montréal endpoint; Google commits processing to Canada |
| Law 25 at a glance | Deletes each notice after reading; contract keeps stored data in Canada; training on our data not stated; covered by the Microsoft credits | No training on our data; caching can be turned off; prompts flagged for abuse may be kept 90 days and read by Google staff unless B.A.D.R. has a Google Cloud Master Agreement; a second vendor |

Gemini's figures are from its second run; in its first run one call failed (a transient refusal by Google) and the notice was read correctly when replayed. Details: [[Notice Reading – Results]].

## Recommendation

**Gemini on Vertex AI, Montréal**, behind the `DocumentReader` interface, still proposed. Before it is accepted, B.A.D.R. decides:

1. **Prompt logging:** sign a Google Cloud Master Agreement, which exempts it, or accept that flagged prompts may be read by Google staff.
2. **A second vendor**, billed outside the Microsoft nonprofit credits.
3. **Model lifetime:** Gemini 3.5 Flash is the only Gemini Flash model with processing committed to Canada, and Google already routes it to a newer model on its Gemini API.

Fallback: Document Intelligence, after fixing the line-split problem behind its address misses. Neither option keeps notices in Québec, so the s. 17 assessment applies either way, and no real notice is read before the conditions in ADR 0005 are met.

## Pages

- [[Notice Reading – Results]]: accuracy, failure causes, repeatability, real-notice conditions and limits.
- [[Notice Reading – Law 25 Evidence]]: 11 questions per provider, with quotes and sources, and the questions for B.A.D.R.'s privacy officer.
- [ADR 0005](https://github.com/B-A-D-R-SL/iris/blob/main/docs/adr/0005-notice-reading.md): the interface, pass criteria, results and decision.
- [Harness and runbook](https://github.com/B-A-D-R-SL/iris/tree/main/tools/notice_reading_spike) and the [raw results](https://github.com/B-A-D-R-SL/iris/tree/main/tools/notice_reading_spike/results).
