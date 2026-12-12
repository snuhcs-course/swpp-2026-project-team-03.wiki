> Team 3 (ROCKY) · Release Readiness Report · Written 2026-12-12, after the beta week (Monday 2026-12-07 – Friday 2026-12-11)
>
> This report evaluates the beta build against the [Beta Testing Plan](Beta-Testing-Plan) (version 1.0, 2026-11-28; criteria S1–S4, metrics M1–M21) and the earlier test evidence in [Testing Documentation](Testing-Documentation). Measured values are compared with the thresholds written before the beta. Findings that the plan did not ask for are marked **(unplanned)**. Deviations from the plan are listed in [2.7](#27-deviations-from-the-plan-and-limitations).

**Contents**
- [1. Executive summary and release decision](#1-executive-summary-and-release-decision)
- [2. Quantitative telemetry analysis](#2-quantitative-telemetry-analysis)
- [3. AI quality evaluation](#3-ai-quality-evaluation)
- [4. Defects, regression evidence and test readiness](#4-defects-regression-evidence-and-test-readiness)
- [5. Final readiness assessment and action plan](#5-final-readiness-assessment-and-action-plan)

---

## 1. Executive summary and release decision

### 1.1 What was evaluated

| Item | Beta build |
|---|---|
| Android app | Version **1.11 (12)** on One Store, built from `app/my-band` at **`147f06b315523d4a78cd38d38854107b68c9155f`** (2026-12-06; last app merge before the beta: PR #107). All 1,353 app events of the beta week came from version 1.11. |
| Server | `app/my-band` `d196b3d` (deployed 2026-12-05), then `30eb681` from 2026-12-08 19:34 KST (PR #111, bug B1 in 4.1). Server on gpu22, reached through the public HTTPS entrance. |
| AI pipeline | `ml/unified-pipeline` `354f26c` (PR #110, deployed 2026-12-06 21:57 KST). Not changed during the beta week, as the plan requires (Beta Testing Plan 5.2 item 5). |
| Beta period | 2026-12-07 00:00 – 2026-12-11 24:00 KST (5 days). The One Store listing was public; testers used their own phones with no team member present. |
| Testers | **12 active accounts** (at least one app event in the week): 4 in-class testers assigned by the course and 8 out-of-class testers. Each of the 4 in-class testers also gave the team individual feedback. 10 accounts signed up during the week; no team accounts were active. Telemetry is reported for all 12 together because the account events did not retain the tester-group label (2.7). |

### 1.2 Key findings

- **Reliability was strong.** All 22 submitted jobs finished (0 failed, 0 rejected, 0 cancelled). Crashlytics reported 0 crashes and 0 ANRs. The server answered 6,235 API requests with no 5xx response, and the health check succeeded in 99.9% of 5-minute slots.
- **Speed meets the requirement.** Processing time, normalized to a 3-minute song, was 6.5 minutes at the 90th percentile (NFR-04 limit: 10 minutes).
- **Not every user reached a score.** 8 of 12 active users (67%) obtained a complete score; the target was 80% (S1-a). The 4 who did not all stopped before choosing a file.
- **Automated output checks passed; subjective quality evidence remains thin.** S4-d found valid outputs for 22/22 complete jobs, and S4-e found 56/56 delivered guitar, bass and keyboard parts playable by the planned rules. Only 2 results were rated (both 5 stars), against the planned minimum of 10 ratings. The second round of written interviews, on the final pipeline, rated all 7 answers 4.5–5 of 5 (round 1: mostly 3), but on 2 songs the team chose. The controlled evaluation (T1–T6) also passed its thresholds, but used an earlier pipeline.
- **One Major bug was found and fixed during the beta.** A score shared to a band opened blank for the other members (B1). The server fix and a data repair were deployed on 12/8 (PR #111), with 4 regression tests.

### 1.3 Decision: Conditional Go

ROCKY is ready to be released as a beta-labeled public version under the conditions below.

**Why Go.** Every reliability and performance criterion that rests on enough data passed: S1-b, S3-a, S3-b and S3-c, and S2-a. No Critical bug is open. The only beta bug that blocked a core task (B1) was fixed, verified and deployed within the week.

The beta output checks S4-d and S4-e also passed on 2026-12-12 (3.2). They test file validity and rule-defined playability, not whether the notes match the recording or musicians find the score useful.

**Why only conditional.**
1. S1-a failed (67% vs ≥ 80%). The drop-off happens before the first upload, so new users need more help there.
2. Beta evidence on score quality is too small to judge: 2 ratings (S4-c requires ≥ 10).

**Completed release gate.** C1: the automated output checks (S4-d, S4-e) passed on 2026-12-12; both measured 100% against the ≥ 95% thresholds (3.2).

**Conditions before a public, non-beta release.**
- C2. Ask for a rating where users will see it, then repeat the measurement until there are ≥ 10 ratings (S4-a to S4-c).
- C3. Improve guidance on the step from choosing instruments to choosing a file. Then measure S1-a again with ≥ 5 new users.

The remaining conditions and how to verify them are in [5.2](#52-prioritized-action-plan-hypothetical).

---

## 2. Quantitative telemetry analysis

### 2.1 Data sources and definitions

All metrics follow the definitions in Beta Testing Plan 3.3. Data were read on 2026-12-12 from a read-only connection to the server database: `experiment_jobs`, `app_events`, `request_log`, `ratings`, `works`, `bands`, `band_members`, `shared_scores` and `bug_reports`. Accounts appear only as numbers; no email, nickname, song title or audio was read. The team provided the in-class and out-of-class participant counts and confirmed the individual in-class feedback; these group labels were not stored in app events. Crash and ANR figures come from the Firebase Crashlytics console (version 1.11 (12), 2026-12-07 – 12-11).

- **Active user:** an account with at least one app event in the week. The plan used `app_open`, but that event is sent only when the app returns to the foreground, so 5 of 12 users who clearly used the app have none; any event is therefore used instead (2.7).
- **Small-sample rule (from the plan):** a rate criterion is judged only if it rests on ≥ 20 jobs, ≥ 20 parts or ≥ 5 active users; otherwise it is marked *indicative*.

### 2.2 Results against the success criteria

| ID | Criterion (plan) | Threshold | Measured | Basis | Result |
|---|---|---|---|---|---|
| S1-a | Active users with ≥ 1 complete score (M5) | ≥ 80% | **67%** (8 / 12) | 12 users | ❌ Fail |
| S1-b | Job success rate (M3) | ≥ 90% | **100%** (22 / 22) | 22 jobs | ✅ Pass |
| S1-c | False-rejection rate | ≤ 5% | **0%** (0 rejections of 22 submissions; 0 in-app rejections) | 22 jobs | ✅ Pass |
| S1-d | Drop-off per funnel step | reported | see 2.3 | – | Reported |
| S2-a | Processing time for a 3-minute song, 90th percentile (M8) | ≤ 10 min | **6.5 min** (391 s) | 22 jobs | ✅ Pass |
| S2-b | Wait before processing (M9) | reported | 0 s recorded for every job (see 2.7: queue time is included in processing time) | 22 jobs | Reported |
| S2-c | Jobs left or re-uploaded while the shown percentage stood still > 2 min | reported | Not measurable as planned (2.7); see 2.4 | – | Reported |
| S3-a | ANR rate (M17) | < 1% | **0%** (0 ANRs; all 12 users on Android 13 or later) | 12 users | ✅ Pass |
| S3-b | Crashes (M16) | reported; each is Critical | **0 crashes**, crash-free users 100%, crash-free sessions 100% | Crashlytics | ✅ |
| S3-c | Server availability (M15) | ≥ 95% | **99.9%** (1,438 / 1,440 slots) | 5 days | ✅ Pass |
| S4-a | Median star rating (M6) | ≥ 3 | 5 | 2 ratings | Indicative |
| S4-b | Ratings of 1–2 stars | ≤ 30% | 0% | 2 ratings | Indicative |
| S4-c | Number of ratings | ≥ 10 | **2** | – | ❌ Not met |
| S4-d | Complete jobs with valid outputs | ≥ 95% | **100%** (22 / 22) | 22 jobs | ✅ Pass |
| S4-e | Delivered guitar, bass and keyboard parts that are playable | ≥ 95% | **100%** (56 / 56) | 56 parts | ✅ Pass |

### 2.3 Usage and the funnel (Q1)

| Measure | Value |
|---|---|
| Active users (M1) | 12 (10 signed up during the week) |
| Daily active users | 12/07: 2 · 12/08: 6 · 12/09: 2 · 12/10: 1 · 12/11: 6 |
| Jobs submitted (M2) | 22: 16 band mode, 6 personal practice. By day: 1, 4, 2, 2, 13 |
| Jobs per user | 1–9 (median 2) among the 8 users who uploaded |
| Input files | 23 MP3, 4 WAV chosen; audio 154–327 s (median 240 s) |
| Requested lineups (M11) | Full band with one guitar: 9; with two guitars: 7; one instrument (personal): 6 |

**Funnel (users who reached each step, S1-d)**

| Step | Users | Lost from previous step |
|---|---|---|
| Signed up or logged in | 12 | – |
| Mode chosen | 12 | 0 |
| Instruments chosen | 11 | 1 (8%) |
| **File picked** | **8** | **3 (27%)** |
| Upload finished | 8 | 0 |
| Result opened | 8 | 0 |
| Playback started | 8 | 0 |
| Rating sent | 2 | 6 (75%) |

**Interpretation.**
- The largest loss before a score is between choosing instruments and picking a file. The four users who never uploaded behaved differently:
  - Two signed up on 12/8, reached the upload screen once and left.
  - One opened the app 10 times and returned to the lineup and upload screens four times without picking a file.
  - One only browsed the home, Library and band screens.
- All four also opened the guide, so the guide alone did not get them past this step. Users may also lack a band song as an audio file on their phone. No beta testers were interviewed after the beta (2.7), so this stays a hypothesis for a follow-up interview.
- Every user who picked a file got a complete score and played it. Once a song is uploaded, the flow works.
- **Ratings are the weakest step.** Only 2 of 8 users who opened a result rated it. The rating appears only on the last page of the score, and few users read that far.

### 2.4 Progress and processing time (Q2)

| Measure | Median | 90th percentile | Max |
|---|---|---|---|
| Processing time, raw (M8) | 331 s | 505 s | 656 s |
| Processing time, normalized to 3 minutes | 251 s | 391 s | 490 s |
| Longest pipeline stage: transcription (MuScriptor) | 235 s | – | – |
| Score publication (PDF and MP3) | 35 s | – | – |
| Separation (BS-RoFormer) | 17 s | – | – |

- **Peak load (unplanned finding).** On 12/11, 10 songs were submitted between 17:33 and 17:52, more than the four that run at once. All finished; the slowest took 636 s (10.6 min raw, 8.2 min normalized). This was the highest load the server has handled, and the 90th percentile still met NFR-04.
- **Progress gap (M10, partly measured).** The app logs `progress_shown` only when the shown stage changes, not every percentage. At these points:
  - Transcription begins at 5–6% shown, which matches the elapsed time (3–13%).
  - The "beats" stage is shown at 55–58% when 54–87% of the job time has passed.
  - So the bar runs behind during transcription and then catches up quickly at the end. The transcription weight in `server/rocky_server/progress.py` is too small for the beta songs.
  - This is a smaller version of the UAT cycle 2 complaint ("seems stuck"). The fix is listed as A4.
- **Leaving during processing.** 3 users left the app 14 times while a song was running (`job_left`). Every one of those jobs finished and was saved to the Library. 2 users uploaded the same file again 3 times (`same_file_uploaded`). The plan's S2-c (leaving after the percentage stood still for 2 minutes) cannot be computed (2.7).

### 2.5 Errors and response time (Q3)

| Measure | Value |
|---|---|
| Crashes / ANRs (Firebase Crashlytics console, 12/7–12/11, version 1.11 (12)) | 0 crashes; 0 ANRs; crash-free users 100%; crash-free sessions 100% |
| Errors shown in the app (M18) | 2 (one user: one on the progress screen, one in the Library) |
| Upload failures | 1 (`ConnectionResetException` after 3.2 s; the user's next upload succeeded) |
| Bug reports in the app | 0 |
| API requests (M19) | 6,235; **0 with 5xx**; 4xx: 32 × 401 (expired session), 7 × 422, 1 × 404, 1 × 409 |
| API time, all routes | median 1.5 ms, 90th percentile 8.0 ms |
| Slowest routes (90th percentile) | `POST /jobs` (upload body) 1.7 s; `POST /auth/signup` 20 ms; `POST /auth/login` 19 ms; `GET /jobs/{id}` 8.4 ms |
| Upload time in the app | median 1.9 s, 90th percentile 7.5 s (22 uploads) |
| Tap to first score page | median 104 ms, 90th percentile 2.1 s (77 openings) |
| Availability (M15) | 99.9%. One 10-minute window with no requests (12/11 13:36–13:46 KST) |

Server app-event records for the same period show 12 users on version 1.11 (12). This server count is separate from Crashlytics' crash-free user and session measures.

The 2.1 s at the 90th percentile for the first page happens when a score is opened before its files have been downloaded. It is the largest response time a user sees, outside processing.

### 2.6 Feature usage (secondary)

| Feature | Users (of 12) | Events |
|---|---|---|
| Library opened | 9 | 103 |
| Guide opened | 11 | 13 |
| Playback started | 8 | 43 |
| Part switched | 6 | 91 |
| Page turned | 6 | 56 |
| Bands created / joined / scores shared (M13) | 3 / 2 / 5 | 3 / 2 / 6 |
| Key change (M12) | 0 | 0 |

- **Band features** were used as intended: one band of three members shared four scores among themselves, and this use exposed bug B1.
- **Key change** was not used at all. That feature has no beta evidence.

### 2.7 Deviations from the plan and limitations

| Planned | What happened | Effect |
|---|---|---|
| 5–8 recruited out-of-class testers and 4 in-class testers, reported separately | 8 out-of-class and 4 in-class testers participated; all 4 in-class testers gave individual feedback to the team. The app events did not retain group labels | Group counts and the in-class feedback are known; quantitative telemetry is reported for all 12 together |
| Active users from `app_open` | `app_open` is sent only when the app returns to the foreground; 5 users have none | Any event used instead (2.1) |
| Wait time = `started_at − created_at` (S2-b) | The server sets `started_at` when the job is accepted, not when the GPU starts | Queue time is inside processing time; S2-a is therefore conservative |
| S2-c and M10 from every percentage shown | The app logs only stage changes | S2-c not computed; M10 only at stage changes |
| Availability from the health-check log (I4) | Computed from the health-check requests in `request_log` (a 5-minute slot counts as up if a `GET /health` returned 200), and cross-checked with the health-check log on gpu05 | Same conclusion: the gpu05 log for 12/7 00:04 – 12/11 23:47 has 1,437 checks with 2 failures, never two in a row, so no down alert was sent |
| Every bug as a GitHub Issue with labels `beta`, severity, priority | B1 was tracked in its pull request (PR #111) with the report, cause and fix | Traceable, but no issue labels |
| Automated checks on beta outputs (S4-d, S4-e) on 12/12 | Completed after the first draft on 12/12 using read-only result files | Both met ≥ 95%; method and counts in 3.2 |
| Short interviews with 3–5 beta testers on 12/12–13 | Not held. The team replaced them with the second round of written interviews on the final pipeline (Testing Documentation 3.2, 5.1, 5.2) | Score quality on the final pipeline is covered by musicians' answers (3.1), but the funnel and rating findings (2.3) are not explained by the beta testers themselves |

**General limits.** Five days and 12 users; 13 of the 22 jobs came from one afternoon (12/11), and one user submitted 9 of them. Usage was concentrated, so percentages per user move a lot with one person. ANRs are counted only on Android 11 or later, but all users were on Android 13–17, so none were excluded.

---

## 3. AI quality evaluation

### 3.1 Controlled evaluation (before the beta)

Full results are in Testing Documentation 3.2. All thresholds declared before the runs passed:

| ID | Measure | Result |
|---|---|---|
| T1 / T1' | Separation helps transcription (Multi F1, RWC band songs) | BS-RoFormer 0.289 vs no separation 0.227 (four instruments: 0.327 vs 0.258) ✅ |
| T2 / T2' | BS-RoFormer ≥ Demucs | 0.289 vs 0.233 ✅ |
| T3 / T3' | Keyboard onset F1 | 0.568 vs 0.270 ✅ |
| T4 | Valid outputs, 14 band songs | 14 / 14 ✅ |
| T5 | Processing time ≤ 10 min | ✅ |
| T6 | Playability (guitar, bass, keyboard) | 0 unplayable onsets ✅ |

- **Written interviews, round 1 (earlier pipeline).** 12 band musicians rated most transcribed parts 3 of 5: usable after about 30 minutes of editing. The weakest areas were generated keyboard parts and separation.
- **Written interviews, round 2 (final pipeline).** The same kind of written interview was repeated on scores made with the final pipeline: the keyboard of 한 페이지가 될 수 있게 (DAY6, 2 players) and the guitar, bass and drums of Sweet Child O' Mine (1 player each); both keyboard players also rated the generated keyboard of Sweet Child O' Mine. 5 players gave 7 answers, all rated **4.5–5** of 5. Parts rated 3 in round 1 rose to 4.5–4.9, and all 6 answers that gave an editing time said about 10 minutes or less (round 1: 30 minutes or more). This round replaced the short post-beta interviews (2.7). Details in Testing Documentation 3.2.
- **Changes between the two rounds.** Iteration 5 changed the pipeline in these areas, each evaluated on its own (Testing Documentation 3.2, Iteration 5):
  - two-hand keyboard score: readability penalty 5.36 → 1.08;
  - beat and bar correction: downbeat agreement 79% → 92%;
  - fewer rests in band scores: voice rests 216 → 0;
  - chord names, the guitar-count model, and rests in AI-generated parts in quiet bars.
- **Not re-run.** The full T1–T6 evaluation was not repeated on the beta pipeline.

### 3.2 Beta evidence

| Measure (plan) | Result |
|---|---|
| Ratings (M6, S4-a/b/c) | 2 ratings, both 5 stars, both on full-band results. One comment: the score display is clear. Below the minimum of 10, so indicative only |
| Rating submission rate (M7) | 9% (2 of 22 complete jobs) |
| Jobs with AI-generated parts | 7 of 22: generated guitar 3, keyboard 4, bass 1. All finished; MIDI-GPT took 18–217 s |
| Guitar-count decision (M21) | ExtraTrees model on 15 of 16 band jobs (the other had no guitar stage): 2 guitars predicted in 9, 1 in 6. No fallback to the rule was needed. No ground truth exists for users' songs |
| Valid outputs (S4-d) | **22/22 complete jobs (100%)**. Each had a parseable full-score MIDI, all contracted PDFs, and the applicable guitar/bass GP5 files |
| Playability (S4-e) | **56/56 delivered parts (100%)**: 23 guitar, 16 bass, 17 keyboard parts passed the planned rule-based checks |
| Reports of wrong notes | None (no bug reports, no low ratings) |

**Post-beta output check (2026-12-12, 17:41 KST).** A read-only evaluation selected the 22 jobs created during 12/7–12/11 KST and marked complete in `experiment_jobs`. It opened 22 full-score MIDI files, 105 contracted PDFs and 34 distinct GP5 source files; the latter were located through the publication contract rather than assuming all guitar files share one directory. Guitar/bass checks followed the [T6 TAB rules](https://github.com/snuhcs-course/swpp-2026-project-team-03/blob/ml/eval-set/eval/t6_tab.py): one note per string, no more notes than strings, fretted span ≤ 4, frets 0–20, and one bass note per onset. Keyboard onsets were checked for two hands of at most five notes within 14 semitones per hand, with notes in MIDI range 21–108, following the [`piano_playable.py` rules](https://github.com/snuhcs-course/swpp-2026-project-team-03/blob/ml/guitar-tab/ml/guitar_tab/piano_playable.py). The 56-part denominator counts individual guitar tracks rather than the combined `guitar` PDF. MP3 was excluded as specified by S4-d because it expires after 24 hours. Result files were used only for this check; no audio, title, account detail or per-song result is published here.

These checks establish structural validity and rule-defined playability. They do not measure pitch or rhythm accuracy against the original recording, or whether musicians would choose to rehearse from the score.

**Representative successes.**
- Every submitted job finished and produced scores, including 10 jobs whose input audio exceeded 4 minutes and the 10-job peak on 12/11.
- Users opened and played their results, switched parts 91 times and turned pages 56 times. This suggests the scores were read, not just generated.

**Failure modes.** No AI failure was reported in the beta. The known failure modes come from the controlled evaluation and the alpha test:
- dense or wide keyboard passages (addressed by PRs #56, #74, #83);
- notes of one instrument appearing in another part (separation);
- generated parts that double the guitar or drift from the beat (addressed by PRs #102, #110);
- transcription rhythm errors that beat correction cannot fix.

The beta cannot confirm or rule these out, because so few ratings came back.

### 3.3 Is the AI reliable enough for release?

- **Operationally, yes.** All 22 beta jobs completed, and S4-d confirmed that their published MIDI, PDF and applicable GP5 files opened. S4-e found every delivered guitar, bass and keyboard part playable by the declared rules.
- **For score quality, the evidence supports only the claim the app already makes.** Scores are a starting point that a musician edits, and AI-generated parts are marked ✨. The controlled tests show measured gains from separation. The beta output checks establish validity and playability, and the second round of written interviews on the final pipeline rated every part 4.5–5 of 5. But only 2 beta ratings exist, and the interviews cover 2 songs chosen by the team, not songs users chose.
- Before the app claims more than that, condition C2 must be met.

---

## 4. Defects, regression evidence and test readiness

### 4.1 Defects found in the alpha and beta tests

Severity and priority as defined in Beta Testing Plan 6.2.

| ID | Found | Defect | Severity / priority | Status | Fix and verification |
|---|---|---|---|---|---|
| **B1** | Beta, 12/8 (member's report) | A score shared to a band opened blank for the other members. The sharer's phone had not opened the score yet, so it sent no job number | Major / P1 (band sharing) | **Fixed, deployed 12/8 19:34** | PR #111: the server takes the job number from the sharer's Library; sharing again fills it in; start-up repairs old rows. The affected row was repaired the same day (recorded in `DEPLOYED_COMMITS.txt`). 4 regression tests fail before and pass after; server suite 284 passed. After deployment, every score shared in the beta has a job number (6 of 6) |
| B2 | Beta telemetry (unplanned) | Progress bar behind during transcription, catching up at the end (2.4) | Minor / P2 | Open | A4 |
| B3 | Beta telemetry | 1 upload failed with a connection reset; the retry succeeded | Minor / P2 | Open, not reproduced | A6 |
| B4 | Beta telemetry | 2 error messages shown to one user (progress, Library) | Minor / P2 | Open; error code not logged | A6 |
| A1 | Alpha 11/30 | Some keyboard passages hard to play with two hands | Major / P1 | Fixed | PRs #56, #74 (two-hand score, penalty 5.36 → 1.08), #83 (chord-based note ranking); Testing Documentation 3.2 |
| A2 | Alpha | Tapping a bar should move playback there | Minor (request) | Fixed | PR #77; later fixes for the audio after a tap: PRs #95, #98 |
| A3 | Alpha | Processing feels slow | Minor | Mitigated | Four songs at once (PR #50); S2-a met in the beta |
| A4 | Alpha | One network error at the start of a job | Major / P1 | Fixed | Connection loss cancels the job with a clear message (Testing Documentation 4.3) |
| A5 | Alpha | "Personal practice → keyboard" could be read as a whole-song accompaniment | Minor / P2 | Open (deferred) | A5 in 5.2 |
| A6 | Alpha | PDF export requested | – (feature request) | Deferred, out of scope | Export removed on 2026-11-13 |
| R1 | Release check 12/5 | Songs lost when leaving the app; random logout under load | Critical / P0 | Fixed before the beta | PR #93 (server saves finished songs to the Library; DB lock). In the beta, users left the app 14 times while a song was running, and every one of those songs finished and was saved |
| R2 | Release check 12/5 | Layout broken with a large phone font size | Minor | Fixed before the beta | PRs #104–#106 (fixed text scale) |

**Release blockers.** None. No Critical defect is open, and no crash or ANR was reported.

### 4.2 Regression evidence

- **Server.** PR #111 was deployed with the team's procedure: a backup at `/data/server-backup-20261208`, recorded in `DEPLOYED_COMMITS.txt`. After it, the server handled the rest of the beta week (3.5 days, 17 jobs, 4,303 requests) with no 5xx response.
- **Pipeline.** Unchanged during the week. Its last change before the beta (PR #110) passed the pipeline suite (157 passed, 1 skipped), and 7 beta jobs ran that stage without error.
- **App.** The beta app was not updated during the week, so no app regression could be introduced. Crashlytics reported no crash.

### 4.3 Status of automated tests

Details are in Testing Documentation 2.2. Below are the latest runs; the bold rows changed after 2026-12-04.

| Suite | Latest status | Coverage (target) |
|---|---|---|
| **Android unit + instrumented** | CI on `app/my-band` `1a9c9c1` (2026-12-11, [run](https://github.com/snuhcs-course/swpp-2026-project-team-03/actions/runs/48811006021)) passed; 57 instrumented tests, 0 failed, 0 skipped. PR #113 also restored the 8 end-to-end server tests that had been skipped since PR #31 | UI **57.0%** (40%), up from 39.0%; data and logic 82.2% (80%) |
| **Server API** | 284 passed (PR #111, 2026-12-08) | 89% (80%) on 2026-12-03 |
| AI pipeline | 157 passed, 1 skipped (PR #110, 2026-12-06) | 84% (70%) |
| **`beat_fix`** | 35 passed (PR #112, 2026-12-11) | **77%** (70%), up from 15% |
| `ml/beat_align`, `ml/guitar_tab` | 82 and 370 passed (2026-12-03) | 96%, 79% (70%) |
| AI module evaluation | T1–T6 all pass (Testing Documentation 3.2) | – |

Every coverage target is now met; Android UI and `beat_fix` were the two misses on 12/3. The pipeline and module tests still run by hand, not in CI.

---

## 5. Final readiness assessment and action plan

### 5.1 Readiness by area

| Area | Readiness | Evidence | Remaining risk |
|---|---|---|---|
| Core functionality | High | 22/22 jobs complete; funnel loses no user after the upload | Key change has no beta use |
| Usability / onboarding | **Medium** | S1-a 67%; 27% lost before picking a file; 75% of readers never reach the rating | New users without a ready audio file, or unsure of the next step |
| Stability | High | 0 crashes, 0 ANRs, 0 5xx, 99.9% availability | 12 users and 5 days; one 10-minute unexplained gap |
| Performance | High | 90th percentile 6.5 min for 3 minutes of audio, including a 9-song peak | More users would queue: four songs at a time on one shared GPU workspace |
| AI quality | **Medium** | T1–T6 pass on earlier material; beta S4-d 22/22 and S4-e 56/56 pass | 2 ratings; no beta reference-note accuracy measure; final-pipeline interviews cover only 2 team-chosen songs (7 answers) |
| Privacy / security | Medium-high | Terms v3 consent before telemetry; no email, nickname or audio in telemetry; uploaded audio deleted after each job, MP3s after 24 h; one account per phone | Course cluster and one SSH tunnel key held by one member; no external security review |
| Deployment and operations | Medium | Backup-and-record deployment; daily DB backup (PR #99); health check with alerts; recovery steps tested 12/3 | Depends on the course GPU cluster, which ends with the course; no fallback server (Beta Testing Plan 4.2 step 5) |

### 5.2 Prioritized action plan (hypothetical)

This assumes the team continues toward a real public release after the course. The order follows user impact first, then the risk of a wrong release decision. Implementation is not required for this report.

| Priority | Action | Why this priority | Verified when |
|---|---|---|---|
| **P1 — C2** | Ask for the rating when the user leaves a result they have played (not only on the last page) | Score quality on users' own songs has almost no beta evidence; the written interviews cover only 2 songs the team chose | ≥ 10 ratings in a follow-up week; median ≥ 3 and ≤ 30% at 1–2 stars |
| **P1 — C3** | On the upload screen, say which files work and where to find them (phone storage, downloads), and offer a short sample song for a first try | Largest drop-off (27%) and the only failed criterion with enough data | S1-a ≥ 80% with ≥ 5 new users; drop-off at "file picked" < 15% |
| P2 — A4 | Re-weight the transcription stage in `progress.py` using the 22 beta stage times (transcription ≈ 70% of the time) | Users already left the app 14 times during processing; a lagging bar makes jobs look stuck | Shown percentage within 10 points of the elapsed share at every stage change on the next 20 jobs |
| P2 — A5 | Reword "personal practice → keyboard"; log the error code with `error_shown` | Open alpha finding; beta errors could not be diagnosed without the code | Wording reviewed in the next usability session; `error_shown` events carry a code |
| P2 — A6 | Retry an upload once automatically after a connection reset | One failed upload in 22; cheap to fix | Upload failures retried in tests with a dropped connection |
| P2 — A7 | Separate queue time from processing time (`started_at` when the GPU starts) and log progress every 10% | Needed to measure S2-b and S2-c as planned | Next beta export shows non-zero waits under load and computable S2-c |
| P3 — A8 | Plan hosting after the course (a GPU server with a public entrance and DB backup), and move the tunnel key off one personal account | The course cluster will not stay available; required before any real public release | A rehearsal of 4.2 recovery on the new host, end to end, from a phone |
| P3 — A9 | Re-run T1–T6 on the final pipeline (the written interviews were already repeated on it) | The controlled accuracy results predate the Iteration 5 changes | T1–T6 pass on the frozen set |
| P3 — A10 | Put the pipeline and module tests in CI | They now run only by hand | Pipeline, `beat_align`, `guitar_tab` and `beat_fix` suites run on every PR |

**Overall.** ROCKY works reliably for the users who reach an upload, and it does so fast enough. C1 is complete: the beta outputs passed the planned validity and playability checks. What it lacks for a full public release is stronger evidence that users like the scores, and a smoother first step. Conditions C2–C3 address those gaps and can be verified with the existing telemetry.
