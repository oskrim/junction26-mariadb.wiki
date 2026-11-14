# Priority Plan

Made on Saturday 14 November, about 16:45 Helsinki time. It ranks the [[Organizer Asks]] by the value they
add per hour of work, from now to the final submission on Sunday 15 November at 10:00. The scores are
estimates, not measurements. Update the "Status" columns as work moves.

## Work now (live list)

Last updated: Saturday 14 November, 18:16 Helsinki time. This list is re-ranked after every finished task,
by the CD3 scoring below: the item that adds the most value per hour of your attention, with gates in their
time slots and long machine jobs started early. Take the top item that has your name on it.

| # | Item | Owner | Asks | Status | Next step |
|---|---|---|---|---|---|
| 1 | Mentor check (15 min): show the AS OF query and the vector query; ask what "scales" means to the judges | Oskari | M19, M36 | Partly done: mentors advised VECTOR INDEX M=16, ef_search=80 for 100% recall | Still ask what "scales" means to the judges |
| 2 | All data in one table: L (~549k articles) into the main system-versioned table; FULLTEXT search over all ~568k | Agent | M12, M13, M19, M33 | Done: 568,873 articles in one table; FULLTEXT p50 51 ms over all of them | `L=1 server/local.sh` for laptops |
| 3 | Vectors: one per article (current version) in `article_vector`; hybrid search; retrieval and "then vs now" in Ask | Agent | M4, M10–M12, M17, M23, M32 | Done: all 568,873 articles have bge-m3 vectors (A100, 58 min); hybrid search = linear sum of saturated scores; Ask/Learn retrieve by meaning; "then vs now" live. True BM25 in MariaDB done (85.4M postings, p50 11 ms). Next: Voyage vectors (Oskari runs `server/voyage.py`) | Vector search over S, then retrieval in Ask and Learn |
| 4 | Pitch deck v1 PDF, 6 slides (gate G2) | Designer | J21 | Not started | Due 23:00 |
| 5 | Fill the submission form fields; track "both" (gate G3) | Oskari | J8, J11–J15, J17–J20, J22–J23, M3 | Not started | 30 minutes; set FINAL by Sunday 09:00 |
| 6 | README for judges: the 3 key SQL statements, scale table, architecture | Agent | M12, M13, J17, J18 | Blocked by 2 and 3 (needs the numbers) | Start when the loads finish |
| 7 | Record and upload the 2-minute video v1 (gate G1) | Oskari + designer | J16 | Not started | 23:00–00:30, from the frozen build |
| 8 | Cross-language row in Find (fi/sv/en) | Agent | M26, M16 | Waiting | Only if 3 works by 21:00 |

Done today: the 2-minute story; local setup tested on Oskari's laptop (all of M in about 15 min); real backend and cloud deploy; all of M in one system-versioned table; Ask, Find, Learn with live
steps and verified-quote tooltips; infobox rendering; Explore rework (two-step expansion, undo, labels);
latency work (cold views −31% to −38%, warm ~0.7 s); local setup script; top-level README with the credit (G4).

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

## Every ask, placed

Each ask from [[Organizer Asks]] and where it stands in this plan. "Met" means a feature that is live today
already answers it. "Rank N" and "G N" point to the tables above.

### MariaDB

| Ask | Short form | Placement |
|---|---|---|
| M1 | Build a missing or underused tool for Wikipedia | Met |
| M2 | MariaDB at the core | Met |
| M3 | Pick a track: RAG, SVT or both | G3: "both" once rank 4 works; "SVT" if not |
| M4 | RAG with MariaDB vector search, grounded and cited answers | Rank 4 (answers are grounded and cited today, but without vector search) |
| M5 | Example: research assistant for the history of Finland | Met in part by Ask and Learn; rank 4 makes it real RAG |
| M6 | SVT: tools that query how knowledge changes | Met |
| M7 | Example: what an article said on any date | Met (Article view at any version, History panel) |
| M8 | Example: surface edit wars | Met (History: revert detection and edit-war replay) |
| M9 | Example: how the story of an event was rewritten | Met in part (History, Find "since when"); rank 4 "then vs now" makes it explicit |
| M10 | Both tracks combined | Rank 4 |
| M11 | Example: "what did Wikipedia say in 2015, and what changed since?" | Rank 4 ("then vs now") |
| M12 | Judged: effective and creative use of MariaDB | Ranks 3 and 4 |
| M13 | Judged: execution and scalability across the datasets | Rank 3 |
| M14 | Judged: usefulness for readers or editors | Met in part; rank 1 (the story names the user) |
| M15 | Judged: design and demo quality | Ranks 1 and 6, G1, G2 |
| M16 | Judged: originality | Strongest today; rank 7 adds to it |
| M17 | Bonus: SVT or both tracks | Rank 4 |
| M18 | "Most useful and original tool" | Rank 1 |
| M19 | Scale: prototype on S, prove on L, M for history | Rank 3; mentor check in rank 2 |
| M20 | LLM world view vs Wikipedia's NPOV | Not doing as a feature; one sentence in the story (rank 1) |
| M21 | Choose the user group: readers, editors or both | Rank 1 |
| M22 | Easier to digest, verify and trust | Met (Learn, verified quotes, tooltips); rank 1 tells it |
| M23 | Example: source-grounded Q&A | Met (Ask); rank 4 adds vector retrieval |
| M24 | Example: fact-checking assistant | Met in part: Find checks every quote against the stored text. No separate feature |
| M25 | Example: gaps and weak spots in coverage | Not doing (no slot before the deadline) |
| M26 | Example: compare an article between languages | Rank 7 |
| M27 | SVT focus: time-travel tools | Met |
| M28 | Example: point-in-time views | Met |
| M29 | Example: change visualizations | Met (History 3D path, diffs in the panel) |
| M30 | Example: edit wars or bias detection | Edit wars met; bias detection not doing |
| M31 | Example: edit-history analytics | Met (edits, editors, edit wars per article) |
| M32 | Multilingual embedding model | Rank 4 (the bge-m3 vectors of S are multilingual) |
| M33 | Use the provided datasets S, M, L | S and M met; L in rank 3 |
| M34 | Free choice of LLM, embeddings, frontend | Met (Gemini, bge-m3, own front end) |
| M35 | Use the starter documentation and examples | Met (schema patterns from the starter repositories) |
| M36 | Use the MariaDB mentors | Rank 2 |
| CC BY-SA | Credit Wikipedia, share alike | G4 |

### Junction

| Ask | Short form | Placement |
|---|---|---|
| J1–J3 | All code written at the event, no prior project | Met |
| J4 | Team of 1–4 | Met |
| J5 | At least one challenge | Met |
| J6, J7 | Friday pre-submission and team draft | Check that it exists |
| J8 | One member creates the project submission | G3 |
| J9 | Read the judging criteria | Done in this plan; rank 2 confirms with a mentor |
| J10 | Fill the platform profile for recruitment | Optional, 5 minutes, not ranked |
| J11–J15 | FINAL by 10:00; name, punchline, description, challenge, technologies | G3 |
| J16 | 2-minute public video | G1 |
| J17, J18 | Demo and source code links; organizers can access the source | Met (public repository, public URL); enter them in G3 |
| J19, J20 | Source code publicity; credit choice | G3 |
| J21 | Pitch deck PDF | G2 |
| J22, J23 | Phone numbers, Discord usernames | G3 |
| J24 | MIT licence | Met (LICENSE in the repository) |
| J25–J27 | Present for live peer review; review assigned projects | G5 |
| J28 | Peer review criteria: innovation, impact, implementation | Tie-breaker in the scoring |
| J29 | Prepare the pitch in time | Rank 1, then rehearsal 09:00–10:00 |
| J30, J31 | Top 5 only: practice; exactly 3 minutes plus 3 minutes of questions | Rehearsal 09:00–10:00 covers it |
| J32–J34 | Register individually, badge visible, follow staff | At the venue |
| J35 | Watch email | At the venue |
