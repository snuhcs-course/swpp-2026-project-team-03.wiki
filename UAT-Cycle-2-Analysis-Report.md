# UAT Analysis Report – Cycle 2 (Iteration 5)

Team 3 · ROCKY (band score transcription and missing-part generation, Android) · UAT session 2026-11-23 · Sheet snapshot: `team3-iter5-uat.xlsx` (eTL). Full step-by-step results and the cycle 1 report are in [Testing Documentation 4.2–4.3](Testing-Documentation#43-results-iteration-5-uat-cycle-2).

## 1. Session

- **Testers:** Tester 1, a member of Team 14 (Galaxy S23), and the TA (Galaxy S22). Each ran every step alone on one phone; the two did the band steps together.
- **Scope:** 22 steps in 5 requirements covering AT1–AT7. Songs A–D and test files X1–X3 were placed on both phones beforehand.
- **Changes from cycle 1:** each step names its song and lineup, and test data is separated from user actions. Steps were added for playback with the bar highlight (AT5, missing in cycle 1), file checks right after picking (corrupted file, 20-second clip, PDF), solo practice, AI labels (✨ shown or not shown), the sign-out warning and privacy between users. The regeneration steps were removed together with the feature.

## 2. Acceptance rate

| Requirement | Steps | Tester 1 | TA | Accepted |
|---|---|---|---|---|
| Generating scores for a selected practice mode (AT1) | 7 | 7 / 7 | 6 / 7 (1 not tested) | 13 / 14 |
| Generating and labeling missing instrument parts (AT2, AT3) | 4 | 4 / 4 | 4 / 4 | 8 / 8 |
| Tracking score generation progress (AT4) | 3 | 3 / 3 | 3 / 3 | 6 / 6 |
| Keeping my scores (AT5, AT6) | 3 | 3 / 3 | 3 / 3 | 6 / 6 |
| Sharing scores with my band (AT7) | 5 | 5 / 5 | 4 / 5 (1 not tested) | 9 / 10 |
| **Total** | **22** | **22 / 22** | **20 / 22** | **42 / 44 (95.5%)** |

- **0 rejected steps; 100% of the executed steps were accepted.** All 42 ratings were 5 / 5 (mean 5.0).
- **Compared with cycle 1** (3 testers including the TA's review, 18 steps): accepted 43 / 54 (79.6%, 11 not tested), 0 rejected, mean satisfaction 4.67, five ratings of 3 or lower (lowest 2). Cycle 2: 42 / 44, mean 5.0, no rating below 5.
- **Cycle 1 issues re-checked:** every step that tests a cycle 1 change was accepted and rated 5 by both testers: automatic saving to the Library (lowest in cycle 1, 2/5), Library selection and band sharing (3/5), the ✨ label on the first result screen (3/5), and the file checks right after picking (4/5).

## 3. Failure cases and comments

No step failed. The two not-tested steps were in the TA session: S1-2 (solo-practice song D was not generated) and S5-5, which needs S1-2's personal result. Both were accepted by Tester 1.

| Comment (step) | Analysis | Action |
|---|---|---|
| "The job keeps going regardless of airplane mode" (Tester 1, S3-3, severity 4, minor); "It continues without pressing Retry; the progress seems to rise on screen even when nothing is happening" (TA, S3-3) | Accepted because nothing broke, but the expected behavior was wrong for the user. While offline, the app kept moving the bar by its time estimate for up to 3 minutes, and the GPU job kept running for a phone that might never come back. The progress shown did not match reality. | **Done (PR #47):** when the phone loses its connection the job is cancelled at once with "Make it again from Home". The app asks the server to drop the job when the connection returns, and the server cancels any job nobody has asked about for 180 s, freeing the GPU queue. AT4 wording updated. |
| "In the Library, the ⋮ next to a song should show Rename / Delete / Share" (Tester 1, S5-5) | Single-song actions required entering selection mode, which was added for multi-song sharing in cycle 1. Users expect the per-item menu pattern. | **Done (PR #47):** ⋮ on each Library song with Rename, Delete (with confirmation) and Share with band (disabled for personal results). |
| Testers told their results apart by giving song B a different file name (TA note, S4-3) | Test-data issue: both accounts used the same songs, so "another user's results are not visible" was checked by file name only. | **Plan:** in the release check (12/6), each phone uses its own account and its own song titles; an account now stays signed in on one phone only. |

Changes found by the team after the session and shipped with the same update: progress keeps rising on any tab; tap the page number to jump and press-and-slide to flip long scores; ✨ for generated personal-practice parts; the result guide shown once after install (PR #51). PR #47 passed CI (build, server with 163 tests including 6 for abandoned jobs, and emulator end-to-end).

## 4. Plans for release

- **Path:** One Store review passed (2026-11-25) → in-class alpha with the store build (2026-11-30: 19 / 20 scenarios unaided, SUS 83.8) → **beta week 2026-12-07 – 12-11**, a public listing with recruited testers (target 8, minimum 5 university band-club members) plus 4 in-class testers → final release 2026-12-13.
- **Release build (by 12/6):** One Store update with the UAT and alpha changes, server-side Library and one phone per account (PR #55), MP3 kept 24 h (PR #54), account deletion (PR #72), email verification (PR #73), terms v3 (PR #61), in-app "Report a problem" (PR #67) and telemetry (PR #78 on the server). The server on gpu22 already runs the matching version.
- **Release gate (12/6):** all four members install the store build and run AT1, AT6 and AT7 on their own phones; any Critical bug blocks the release. Also required: the public HTTPS entrance works without cable or laptop, at least 6 GB free on gpu22 `/data`, a daily DB backup with the recovery steps tried once, a filled duty roster, and the health check alerting the team (tested 12/3: tunnel Pod deleted → Slack alert → Pod recreated from the repository manifest).
- **During the beta:** bugs come from "Report a problem", rating comments and telemetry, and become GitHub Issues with a severity. Critical = P0, fixed or worked around within 24 h; all Critical issues are closed before 12/13. Fixes come with a test and are deployed only between jobs, with backup and rollback.
- **What we measure:** task completion through the flow, progress versus actual stage times, errors shown and abandoned jobs, ratings and comments on results, crashes and ANRs, and server response time. Results go to [Testing Documentation 5.2](Testing-Documentation#52-results) on 12/12. Details: [Beta Testing Plan](Beta-Testing-Plan).
- **Known issues at release:** processing takes about 5–10 min per song (up to 4 songs at once, with a "waiting" state for the rest); no undo after deleting a score; no PDF export.
