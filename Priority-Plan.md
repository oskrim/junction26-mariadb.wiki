# Priority Plan

Made on Saturday 14 November, about 16:45 Helsinki time. It ranks the [[Organizer Asks]] by the value they
add per hour of work, from now to the final submission on Sunday 15 November at 10:00. The scores are
estimates, not measurements. Update the "Status" columns as work moves.

## Framework

We use **CD3**: cost of delay divided by duration, a variant of WSJF (Weighted Shortest Job First).

| Part | How we measure it |
|---|---|
| Value | Expected points gained in the MariaDB rubric (5 criteria × 20), times the probability that it works in the demo. The Junction peer review criteria (innovation, impact, implementation) break ties. |
| Duration | Hours of human attention. AI agents and machine time are almost free, so they do not divide the score. Long machine jobs still start first, because their lead time cannot be shortened. |
| Required items | They are gates, not scored items. A missed gate makes every point zero, so each gate gets a fixed time slot. |

## Estimated score today

| Criterion (20% each) | Score | Why |
|---|---|---|
| Effective and creative use of MariaDB (M12) | 12 | System-versioned tables are strong; RAG with vector search is missing |
| Technical execution and scalability (M13) | 8 | L is not loaded; search is plain `LIKE` |
| Usefulness for readers or editors (M14) | 14 | |
| Design and demo quality (M15) | 12 | No story, video or deck yet |
| Originality (M16) | 16 | The strongest criterion |

## Gates (required, scheduled regardless)

| Gate | Asks | Item | Hours | Slot | Status |
|---|---|---|---|---|---|
| G1 | J16 | 2-minute public video | 2.5 | v1 uploaded by 00:30 | |
| G2 | J21 | Pitch deck PDF, 6 slides (designer) | 2 | v1 by 23:00 | |
| G3 | J8, J11–J15, J17–J20, J22–J23, M3 | Submission form: all fields, track "both"; set FINAL | 0.5 | Fields tonight, FINAL by Sunday 09:00 | |
| G4 | J24, CC BY-SA | Credit Wikipedia and its authors in the README and the page footer | 0.2 | With the README | |
| G5 | J25–J27 | Both of us at the venue for the live peer review at 10:30, and do the assigned reviews | — | Sleep tonight | |

Already met: M1, M2, J1–J5, J17–J18, J24. Check that the Friday pre-submission (J6, J7) exists.

## Ranked work

| Rank | Asks | Work item | Why now | Hours (attention; machine) | Gain × probability | Score | Status |
|---|---|---|---|---|---|---|---|
| 1 | J29, M15, M18, M20–M22 | Write the 2-minute story: 6 beats and 3 scripted demo questions | It decides what we build, film and draw. The NPOV point is one sentence: every claim carries a verified quote from a dated version. | 0.5 | 4 × 0.9 | 7.2 | |
| 2 | M36, J9, M19 | 15-minute mentor check: show the AS OF query and the planned vector query; ask what "scales" means to the judges | Mentors may leave tonight. The answer can re-rank 3 and 4. | 0.25 | 3 × 0.6 | 7.2 | |
| 3 | M13, M19, M33 | Load L into its own tables; FULLTEXT search on S, M and L; record row counts and p95 latency | Longest machine job, and M13 is the weakest criterion | 1.0; machine 3–6 | 7 × 0.7 | 4.9 | |
| 4 | M4, M10–M12, M17, M23, M32 | Load the ready bge-m3 vectors of S with a VECTOR index; vector retrieval in Ask and Find; "then vs now": retrieve by vector, read the article AS OF year X and today, answer what changed | Makes the entry "both tracks". M11 is the organizers' own headline example. | 1.5; agents 3–4 | 9 × 0.8 | 4.8 | |
| 5 | M12, M13, J17–J18 | README for judges: the 3 key SQL statements, a scale table, the architecture, credits | Cheap, and judges read repositories. Needs the numbers from rank 3. | 0.3 | 2 × 0.9 | 6.0 | |
| 6 | M15, J28 | Harden the demo path: one batch request in History, cached answers for the scripted questions | The peer review runs on the venue network | 1.0 | 3 × 0.8 | 2.4 | |
| 7 | M26, M16 | Cross-language row in Find (fi/sv/en through `wikidata_id`, same vectors) | Only if rank 4 works by 21:00 | 1.5 | 3 × 0.5 | 1.0 | |

Before rank 4, check the join key between S and M (19,285 against 19,742 articles). It takes 10 minutes.

## Time plan (Helsinki time)

| Time | Engineer and agents | Designer | Cut line |
|---|---|---|---|
| 16:45–17:15 | Story together; start the L load job | Story | — |
| 17:15–21:00 | Mentor check; agents on rank 4, FULLTEXT and rank 6; fill the form fields | Deck; layout of the "then vs now" answer | 21:00: if the cloud app gives no correct vector results, drop "then vs now" and ship vector retrieval in Find only. Rank 7 starts only if rank 4 is done. |
| 21:00–23:00 | Check the 3 scripted questions end to end | Deck v1 PDF | 23:00 feature freeze. With no vectors at all, submit as the SVT track. If L cannot be queried, it loads overnight and no app path depends on it. |
| 23:00–00:30 | Record video v1 from the frozen build, upload it, put the link in the form | Edit the video | If FINAL stays editable, set FINAL now. |
| 00:30–06:30 | Sleep | Sleep | Not negotiable: the peer review is mandatory and live. |
| 07:00–08:15 | Only bugs that break the demo; README numbers | Deck v2; re-cut the video only if v1 shows something false | If L is not finished, the README says "S and M live; L loader in the repository". |
| 08:15–09:00 | Start the last upload at 08:15, with phone tethering as backup; FINAL by 09:00; open every link in a private window | Same | No deploys after 09:00. |
| 09:00–10:00 | Buffer; rehearse the 3-minute pitch | Rehearse | — |

Attention budget: engineer about 6.5 hours, designer about 4.5 hours. Both fit with sleep.

## What we do not do

1. **An NPOV or bias-detection feature (M20, M30).** It is a "keep in mind", not a criterion. Verified quotes from a dated version already answer it; say so in one sentence.
2. **Embed M's 862,076 versions or L ourselves.** The vectors of S are ready-made and prove native vector search. More vectors cost GPU hours and network risk for no extra rubric point. L proves scale with FULLTEXT and row counts.
3. **A fourth view, or more polish on the 3D History view.** Originality (M16) is already the strongest criterion. The gaps are M12, M13 and M15, and every hour belongs there.
