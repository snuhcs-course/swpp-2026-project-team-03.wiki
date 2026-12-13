# UAT Analysis Report – Cycle 2 (Iteration 5)

**Result: 42 of 44 steps accepted (95.5%), 0 rejected, every rating 5/5.** The 2 steps not tested were accepted by the other tester. Two comments led to changes, both shipped in PR #47.

Team 3 · ROCKY · UAT session 2026-11-23 · Sheet snapshot: `team3-iter5-uat.xlsx` (eTL). Step-by-step results and cycle 1: [Testing Documentation 4.2–4.3](Testing-Documentation#43-results-iteration-5-uat-cycle-2).

## 1. Session

- **Testers:** Tester 1 (Team 14, Galaxy S23) and the TA (Galaxy S22), each alone on one phone; band steps together.
- **Scope:** 22 steps in 5 requirements (AT1–AT7), with songs A–D and test files X1–X3 on both phones.
- **Changed since cycle 1:** each step names its song and lineup; added steps for playback with the bar highlight (AT5), file checks after picking, solo practice, ✨ labels, the sign-out warning and privacy between users; regeneration steps removed with the feature.

## 2. Acceptance rate

**All executed steps were accepted, up from 43/54 (79.6%) in cycle 1, and satisfaction rose from 4.67 to 5.0.**

| Requirement | Steps | Tester 1 | TA | Accepted |
|---|---|---|---|---|
| Generating scores for a selected practice mode (AT1) | 7 | 7 / 7 | 6 / 7 (1 not tested) | 13 / 14 |
| Generating and labeling missing instrument parts (AT2, AT3) | 4 | 4 / 4 | 4 / 4 | 8 / 8 |
| Tracking score generation progress (AT4) | 3 | 3 / 3 | 3 / 3 | 6 / 6 |
| Keeping my scores (AT5, AT6) | 3 | 3 / 3 | 3 / 3 | 6 / 6 |
| Sharing scores with my band (AT7) | 5 | 5 / 5 | 4 / 5 (1 not tested) | 9 / 10 |
| **Total** | **22** | **22 / 22** | **20 / 22** | **42 / 44 (95.5%)** |

- **Cycle 1** (3 sessions including the TA's review, 18 steps): 43/54 accepted, 11 not tested, 0 rejected; mean 4.67, five ratings of 3 or lower (lowest 2).
- **Cycle 1 issues re-checked, all accepted and rated 5 by both testers:** automatic saving to the Library (2/5 in cycle 1), Library selection and band sharing (3/5), the ✨ label on the first result (3/5), file checks after picking (4/5).

## 3. Failure cases and comments

**No step failed.** The TA did not test S1-2 (solo-practice song D was not generated) and S5-5 (needs S1-2's result); Tester 1 accepted both.

| Comment (step) | Problem | Action |
|---|---|---|
| "The job keeps going regardless of airplane mode"; "the progress seems to rise even when nothing is happening" (Tester 1 and TA, S3-3) | Offline, the bar kept rising by its time estimate and the GPU job kept running for a phone that might not return | **Done (PR #47):** losing the connection cancels the job ("Make it again from Home"); the server cancels any job nobody asks about for 180 s |
| "The ⋮ next to a song should show Rename / Delete / Share" (Tester 1, S5-5) | Single-song actions needed selection mode | **Done (PR #47):** ⋮ menu on each Library song (Share disabled for personal results) |
| Testers told results apart by file name (TA, S4-3) | Both accounts used the same songs, so privacy was checked by file name only | **Plan:** in the 12/6 release check each phone uses its own account and song titles |

Also shipped after the session: progress keeps rising on any tab; jump and press-and-slide page turning; ✨ for generated personal parts; the result guide shown once (PR #51). PR #47 passed CI (build, 163 server tests, emulator end-to-end).

## 4. Plans for release

**Outcome:** the beta ran 2026-12-07 – 12-11; results are in [Testing Documentation 5.2](Testing-Documentation#52-results) and the [Release Readiness Report](Release-Readiness-Report). The plan as written for cycle 2:

- **Path:** One Store review passed (11/25) → in-class alpha (11/30: 19/20 scenarios unaided, SUS 83.8) → beta week 12/7–12/11 (target 8, minimum 5 band-club testers, plus 4 in-class testers) → final release 12/13.
- **Release build (by 12/6):** UAT and alpha changes, server-side Library and one phone per account (PR #55), MP3 kept 24 h (PR #54), account deletion (PR #72), email verification (PR #73), terms v3 (PR #61), "Report a problem" (PR #67), server telemetry (PR #78).
- **Release gate (12/6):** all four members run AT1, AT6 and AT7 on the store build; any Critical bug blocks release. Also: public HTTPS without cable or laptop, ≥ 6 GB free on gpu22 `/data`, daily DB backup with recovery tried once, duty roster, health-check alerts (tested 12/3).
- **During the beta:** bugs from "Report a problem", rating comments and telemetry become GitHub Issues; Critical (P0) fixed or worked around within 24 h and closed before 12/13; fixes with a test, deployed between jobs with backup and rollback.
- **Measured:** completion through the flow, progress vs. actual stage times, errors and abandoned jobs, ratings, crashes and ANRs, server response time ([Beta Testing Plan](Beta-Testing-Plan)).
- **Known issues at release:** about 5–10 min per song (up to 4 at once, others wait); no undo after deleting a score; no PDF export.
