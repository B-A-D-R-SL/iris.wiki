**Status: not run in Release 1.** The protocol and the timing tools are ready, but no session has taken place and no results exist. The pilot is planned for Iteration 8 (January 20 to February 5, 2027), on the private staging deployment ([[Release 2 – Plan]], tentative).

The full protocol is in the repository: [`docs/usability/time-to-post.md`](https://github.com/B-A-D-R-SL/iris/blob/main/docs/usability/time-to-post.md). This page summarises it.

## What it checks

[US-33 Post a listing](https://github.com/B-A-D-R-SL/iris/issues/491) asks that store staff post a listing from their phone in under a minute, so posting fits a shift. Its acceptance criterion, also the target on [[Performance]]: **median time to post 60 seconds or less with three test users.** The persona is a busy store worker with one hand free (Marc on [[Personas]]; the protocol calls him Karim).

## Success criteria

- The median of the three participants' first attempts is 60 seconds or less. Only first attempts count, because first use is the cautious measure.
- If the median is above 60 seconds, the check still ends with an issue filed for each thing that slowed someone down.

## Task

Each participant reads a scenario card (in French, all values made up): post 5 day-old loaves, good until tomorrow, pickup today between 4 and 6 p.m. A correct post has the category Boulangerie, quantity 5, best before tomorrow, the default pickup window and the safety box ticked.

## Protocol

1. Three people who did not build the form, coded P1, P2 and P3. No names, ages or other personal details are recorded (PRV-10). Each gives verbal agreement after being told what is timed and that they can stop at any time.
2. The app runs in a desktop browser's phone view at 360 × 800 px, in French.
3. The page opens with the participant's code in the address. The clock starts when the form appears and stops when the post is accepted. Errors shown by the form don't stop the clock.
4. No help unless the participant is stuck for 30 seconds; any help is noted.
5. Afterwards, one question: "What slowed you down?"

## Data collected

| Data | How |
| --- | --- |
| Time to post per attempt, and whether the post matches the scenario | The preview API times each run and writes one JSON line per run to `frontend/usability-runs.jsonl` (ignored by Git); `pnpm usability:report` prints the table and median |
| Help given | Noted by the facilitator |
| What slowed each person down | Their answer, one row per issue, with the fix or the issue filed |

The timing rules and the preview API have unit tests ([`frontend/scripts/usability/`](https://github.com/B-A-D-R-SL/iris/tree/main/frontend/scripts/usability)).

## Limitations

- A desktop browser's phone view, not a real phone: mouse and physical keyboard instead of a thumb and an on-screen keyboard. A real phone may be slower.
- The protocol was written before sign-in existed, so it uses a preview API that answers instantly and saves nothing. Sign-in and posting are now on `main`; at the Iteration 8 planning meeting the team decides whether to keep the preview API or run the sessions against the staging deployment (or, if it is not running, the local Docker Compose stack) with a seeded store account.
- Three people who are not store staff: enough for the acceptance criterion, not for statistics.

## History

- October 30, 2026: protocol and tools prepared; [T-05.33.5 #496](https://github.com/B-A-D-R-SL/iris/issues/496) closed. The sessions planned for October 30 to November 1 did not take place.
- Iteration 8: sessions to run and results to fill in, here and in the repository document.
