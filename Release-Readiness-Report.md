> Team 3 (ROCKY) · Release Readiness Report · 2026-12-12 · Updated 2026-12-13
>
> **Conditional Go for the Android beta. Hold general release.** All 22 submitted jobs finished, but only 8 of 12 users obtained a score (67% against 80%). Two ratings cannot establish musical quality. The next decision depends on first-use completion and ratings from users’ own songs.

**Contents**
- [1. Executive summary and release decision](#1-executive-summary-and-release-decision)
- [2. Quantitative telemetry analysis](#2-quantitative-telemetry-analysis)
- [3. AI quality evaluation](#3-ai-quality-evaluation)
- [4. Defects, regression evidence and test readiness](#4-defects-regression-evidence-and-test-readiness)
- [5. Final readiness assessment and action plan](#5-final-readiness-assessment-and-action-plan)

---

## 1. Executive summary and release decision

### 1.1 What was evaluated

**Final commit hash of evaluated Android 1.11 (12) build:** `147f06b315523d4a78cd38d38854107b68c9155f`

**The evaluated build is Android 1.11 (12).** Later merges are listed separately in [§4.3](#43-status-of-automated-tests). No iOS use is included in the beta measures.

| Item | Beta scope |
|---|---|
| Distribution and dates | Public One Store listing, 7–11 December 2026 KST. Testers used their own phones without supervision. |
| Participants | **4 in-class and 8 external** active accounts. Ten accounts were new. No team accounts were active. |
| Android | `app/my-band` [147f06b](https://github.com/snuhcs-course/swpp-2026-project-team-03/commit/147f06b315523d4a78cd38d38854107b68c9155f) · [#107](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/107). All 1,353 app events came from this version. |
| API on GPU22 | [d196b3d](https://github.com/snuhcs-course/swpp-2026-project-team-03/commit/d196b3db177bccd6ddcca10c5c7896e9dc4415ed) at launch, then [30eb681](https://github.com/snuhcs-course/swpp-2026-project-team-03/commit/30eb681731330bc527e37d560c1f772057d4e0f2) from 8 December, 19:34 KST, to fix blank band scores ([#111](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/111)). |
| AI pipeline | `ml/unified-pipeline` [354f26c](https://github.com/snuhcs-course/swpp-2026-project-team-03/commit/354f26c4ab855ad9be0c6120a5ffeb65409e7c41) · [#110](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/110). Deployed 6 December at 21:57 KST and held constant throughout the beta. |

### 1.2 Key findings

- **The main loss came before upload.** Four users stopped before picking a file. All eight who chose a file opened a result and started playback.
- **Processing met the time target.** The 90th percentile was 391 seconds per three minutes of music, below the 600-second limit. No crash, ANR or server 5xx was recorded.
- **The team fixed the only major beta defect.** After the 8 December repair, all six shared scores had a job ID. No critical defect remains open in the beta record.

### 1.3 Decision: Conditional Go

**Continue the labeled beta while collecting stronger evidence.** Version 1.0 of the [Beta Testing Plan](Beta-Testing-Plan) set the thresholds before launch. [Testing Documentation §5.2](Testing-Documentation#52-results) and [Requirements §8.5](Requirements-and-Specifications#85-beta-test) summarize the same cohort.

| Gate | Decision | Evidence needed |
|---|---|---|
| C1 · Output integrity | **Met** | 22/22 valid jobs and 56/56 playable parts exceeded both 95% thresholds. |
| C2 · User judgment | **Open** | Collect at least 10 ratings. Require a median of at least 3 and at most 30% low ratings. |
| C3 · First use | **Open** | At least 80% of a new cohort of five or more users must obtain a score. |

The [action plan](#52-prioritized-action-plan-hypothetical) also addresses hosting and access controls before a public rollout.

---

## 2. Quantitative telemetry analysis

### 2.1 Data sources and definitions

**The unit of analysis changes by question.** Count accounts for adoption, jobs for reliability and parts for playability. Follow [the plan’s metric definitions](Beta-Testing-Plan#33-metrics) with the exceptions in [§2.7](#27-deviations-from-the-plan-and-limitations).

- **Server snapshot, 12 December.** The team used read-only counts from `app_events`, `experiment_jobs`, `works`, `ratings`, band tables, `bug_reports` and `request_log`. The analysis used account numbers and excluded audio, song titles and personal details.
- **Independent sources.** The Firebase Crashlytics console, filtered to 7–11 December 2026 and Android version 1.11 (12), reported 0 crashes, 0 ANRs, and 100% crash-free users and sessions. Server app events identified 12 users on that version in the same period; this count is separate from the Crashlytics user and session measures. GPU05 supplied a second health log. The team supplied tester-group counts.
- **Sample rule.** Rate decisions require at least five users, 20 jobs or 20 parts as applicable. Rating thresholds require ten ratings.

### 2.2 Results against the success criteria

**S1-a fell short and S4-c received only two ratings.** S2-c could not be measured. Reporting-only criteria carry no pass mark.

| ID | Criterion (plan) | Threshold | Measured | Basis | Result |
|---|---|---|---|---|---|
| S1-a | Active users with ≥ 1 complete score (M5) | ≥ 80% | **67%** (8 / 12) | 12 users | ❌ Fail |
| S1-b | Job success rate (M3) | ≥ 90% | **100%** (22 / 22) | 22 jobs | ✅ Pass |
| S1-c | False-rejection rate | ≤ 5% | **0%** (0/22 rejected (M4), none rejected in-app) | 22 jobs | ✅ Pass |
| S1-d | Drop-off per funnel step | reported | see 2.3 | – | Reported |
| S2-a | Processing time for a 3-minute song, 90th percentile (M8) | ≤ 10 min | **6.5 min** (391 s) | 22 jobs | ✅ Pass |
| S2-b | Wait before processing (M9) | reported | Median and p90 recorded as 0 s. Actual wait unknown. | 22 jobs | Reported |
| S2-c | Cancellation, exit or repeat upload during a stall > 2 min | Report | Stage changes only | – | Unmeasured |
| S3-a | Daily ANR user rate, averaged across days (M17) | < 1% | 0 ANRs, 0% using active accounts | 12 users on Android 13+ | ✅ Pass with proxy |
| S3-b | Crashes (M16) | Report | 0 crashes, 100% crash-free users and sessions | Crashlytics | Reported |
| S3-c | Availability (M15) | ≥ 95% | **99.9%** of slots (1,438/1,440) | 5 days | ✅ Pass |
| S4-a | Median star rating (M6) | ≥ 3 | 5 | 2 ratings | Indicative |
| S4-b | Ratings of 1–2 stars | ≤ 30% | 0% | 2 ratings | Indicative |
| S4-c | Number of ratings | ≥ 10 | **2** | – | ❌ Not met |
| S4-d | Complete jobs with valid outputs | ≥ 95% | **100%** (22 / 22) | 22 jobs | ✅ Pass |
| S4-e | Delivered guitar, bass and keyboard parts that are playable | ≥ 95% | **100%** (56 / 56) | 56 parts | ✅ Pass |

### 2.3 Usage and the funnel (Q1)

**Four users did not pick a file.** Of the eleven who chose instruments, two did so once before leaving and one repeated instrument selection three times without picking a file. The fourth never chose instruments. All four opened the guide. Telemetry cannot distinguish confusion from lack of a suitable recording.

| Measure | Value |
|---|---|
| Active users (M1) | 12 (10 signed up during the week) |
| Daily active users | 12/07: 2 · 12/08: 6 · 12/09: 2 · 12/10: 1 · 12/11: 6 |
| Jobs submitted (M2) | 22: 16 band mode, 6 personal practice. By day: 1, 4, 2, 2, 13 |
| Jobs per user | 1–9 (median 2) among the 8 users who uploaded |
| Input files | 27 selections (23 MP3, 4 WAV), audio 154–327 s (median 240 s) |
| Requested lineups (M11) | 9 with one guitar, 7 with two guitars, 6 personal |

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

**Only two of eight readers rated a result.** The 75% loss after playback limits the evidence on perceived quality. The rating page follows the final sheet, and the events do not identify why users skipped it.

### 2.4 Progress and processing time (Q2)

**Transcription dominated processing.** M8 measures finish time minus recorded start. Normalize each job by multiplying seconds by 180 and dividing by the recording length in seconds.

| Measure | Median | 90th percentile | Max |
|---|---|---|---|
| Processing time, raw (M8) | 331 s | 505 s | 656 s |
| Processing time, normalized to 3 minutes | 251 s | 391 s | 490 s |
| Longest pipeline stage: transcription (MuScriptor) | 235 s | – | – |
| Score publication (PDF and MP3) | 35 s | – | – |
| Separation (BS-RoFormer) | 17 s | – | – |

- **Progress gap (M10, partial).** At the beats stage, the bar showed 55–58% while 54–87% of elapsed time had passed. The display sometimes lagged during transcription. See [UAT cycle 2](UAT-Cycle-2-Analysis-Report).
- **Leaving and retrying (M14).** Three users left 14 times during processing. All affected jobs were saved. Two users repeated files three times. No job was cancelled or abandoned. These events cannot establish a two-minute stall.
- **Peak load (unplanned).** Ten submissions arrived between 17:33 and 17:52 on 11 December. All finished. The slowest took 636 seconds raw, 8.2 minutes normalized.

### 2.5 Errors and response time (Q3)

**One transfer failed before a successful retry.** This is separate from the 22 jobs accepted by the API. Request latency measures time to response start.

| Measure | Value |
|---|---|
| Errors shown (M18) | Two messages for one account, in Progress and Library. Error codes unavailable. |
| Upload | One connection reset after 3.2 s. The next upload succeeded. No in-app bug reports. |
| API (M19) | 6,235 requests, 0% 5xx. The 41 client errors comprised 32 × 401, 7 × 422, one 404 and one 409. |
| API time, all routes | median 1.5 ms, 90th percentile 8.0 ms |
| Slowest routes (90th percentile) | `POST /jobs` (upload body) 1.7 s, `POST /auth/signup` 20 ms, `POST /auth/login` 19 ms, `GET /jobs/{id}` 8.4 ms |
| Upload time in the app | median 1.9 s, 90th percentile 7.5 s (22 uploads) |
| Tap to first score page | median 104 ms, 90th percentile 2.1 s (77 openings) |
| Health | Two missing five-minute slots on 11 December, 13:36–13:46 KST. Cause unknown. |

### 2.6 Feature usage (secondary)

**Part selection saw repeated use.** No one requested a key change, so the beta provides no timing or completion evidence for transposition.

| Feature (M20) | Users (of 12) | Events |
|---|---|---|
| Library opened | 9 | 103 |
| Guide opened | 11 | 13 |
| Playback started | 8 | 43 |
| Part switched | 6 | 91 |
| Page turned | 6 | 56 |
| Bands created / joined / scores shared (M13) | 3 / 2 / 5 | 3 / 2 / 6 |
| Key change (M12) | 0 | 0 |

### 2.7 Deviations from the plan and limitations

**Five days and 12 users limit generalization.** One person submitted nine jobs. Thirteen of the 22 jobs arrived on the final day.

| Planned | Actual | Consequence |
|---|---|---|
| Compare tester groups | Events lacked group labels. | Report all 12 together. |
| Count `app_open` (M1, M17) | Five users had events but no foreground-return event. | Use any event for activity. The ANR denominator differs from the plan. |
| Measure queue time (M9) | Acceptance sets `started_at`. | Waiting is included in M8. |
| Identify stalls (S2-c) | Only stage changes were logged. | M10 is partial. No stall-related exit rate can be inferred. |
| Health probes (M15) | Count five-minute slots with a successful health request. GPU05 separately logged 1,437 probes with two failures. | Both exceed 95%. The two probe failures were nonconsecutive. |
| Track each defect in an issue | B1 was tracked in [#111](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/111). | The PR holds the report, fix and regression evidence. |
| Interview 3–5 beta users | The team substituted written reviews of two selected songs. | These reviews do not represent the beta cohort. |

---

## 3. AI quality evaluation

**The evidence supports editable practice scores.** Files opened and parts met playability rules. Accuracy on users’ own recordings remains uncertain.

### 3.1 Controlled evaluation (before the beta)

**All six controlled criteria passed on an earlier pipeline.** The team did not rerun the full set on the beta revision. See [AI module results](Testing-Documentation#32-results).

| ID | Measure | Result |
|---|---|---|
| T1 / T1' | Separation helps transcription (Multi F1, RWC band songs) | BS-RoFormer 0.289 vs no separation 0.227 (four instruments: 0.327 vs 0.258) ✅ |
| T2 / T2' | BS-RoFormer ≥ Demucs | 0.289 vs 0.233 ✅ |
| T3 / T3' | Keyboard onset F1 | 0.568 vs 0.270 ✅ |
| T4 | Valid outputs, 14 band songs | 14 / 14 ✅ |
| T5 | GPU stage ≤ 10 min per 3-minute song | Passed on the 14-song set ✅ |
| T6 | Playability (guitar, bass, keyboard) | 0 unplayable onsets ✅ |

**Written reviews improved on two selected songs.** In round one, 12 answers typically rated transcribed parts 3/5 and expected about 30 minutes of editing. Separation and generated keyboards were weak. On the final pipeline, five players gave seven ratings of 4.5–5/5 across two songs. Six estimated editing time, all at about ten minutes or less.

Separate component studies found lower keyboard readability penalties (5.36 → 1.08), better downbeat agreement (79% → 92%) and fewer redundant voice rests (216 → 0). These are controlled comparisons, separate from beta telemetry.

### 3.2 Beta evidence

**Output checks passed. User ratings are inconclusive.** The team inspected all 22 completed beta jobs on 12 December at 17:41 KST using saved results only.

| Measure | Evidence |
|---|---|
| Validity (S4-d) | 22/22 jobs passed. All 22 full-score MIDI files, 105 required PDFs and 34 distinct GP5 files opened. Expiring MP3s were excluded by plan. |
| Playability (S4-e) | 56/56 parts passed. Counted 23 guitar tracks individually, 16 bass and 17 keyboard parts. |
| Ratings (M6, M7) | 2/22 completed jobs rated (9%). Both were band scores rated 5. One comment praised readability. No meaningful instrument or generated-part comparison is possible. |
| Generation | Seven jobs needed generated parts. Three included guitar, four keyboard and one bass, with overlap. MIDI-GPT took 18–217 seconds. |
| Guitar count (M21) | ExtraTrees predicted two guitars nine times and one six times. One band job skipped this stage. No fallback occurred. There were no reference counts. |

The [TAB checker](https://github.com/snuhcs-course/swpp-2026-project-team-03/blob/ml/eval-set/eval/t6_tab.py) enforces one note per string, frets 0–20, a fretted span of at most four and one bass note per onset. The [keyboard rules](https://github.com/snuhcs-course/swpp-2026-project-team-03/blob/ml/guitar-tab/ml/guitar_tab/piano_playable.py) allow five notes and 14 semitones per hand within MIDI 21–108.

### 3.3 Is the AI reliable enough for release?

**Yes for rehearsal drafts, with clear limits.** All ten songs longer than four minutes produced scores. Users switched parts 91 times. Neither observation verifies the notes.

Earlier tests found instrument bleed, rhythm errors, wide keyboard passages and generated parts doubling the guitar. Musicians may need to redistribute notes or correct timing. No beta user reported these errors, but two ratings and no reference transcriptions cannot establish their absence.

---

## 4. Defects, regression evidence and test readiness

### 4.1 Defects found in the alpha and beta tests

**No critical defect remains open for the labeled Android beta.** The table uses the [plan’s severity definitions](Beta-Testing-Plan#62-bug-handling). Open items link to work in §5.2.

| ID | Phase | Severity | Defect or request | Status and evidence |
|---|---|---|---|---|
| B1 | Beta | Major · P1 | A band member opened a blank score. | **Fixed and deployed 8 December.** [#111](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/111) restored missing job IDs. See §4.2. |
| B2 | Beta | Minor · P2 | Progress lagged during transcription (not a planned measure). | Open. Recalibrate after measuring stalls. |
| B3 | Beta | Minor · P2 | One upload connection reset. | Unreproduced. Retry succeeded. |
| B4 | Beta | Minor · P2 | Two errors lacked diagnostic codes. | Open. Add allowlisted codes. |
| A1 | Alpha | Major · P1 | Dense keyboard passages | Fixed in [#56](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/56), [#74](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/74) and [#83](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/83). See the keyboard study in §3.1. |
| A2 | Alpha | Minor request | Seek by tapping a bar | Implemented in [#77](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/77). [#95](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/95) and [#98](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/98) aligned the selected audio and seek completion. |
| A3 | Alpha | Minor | Slow processing | Mitigated by four concurrent jobs ([#50](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/50)). S2-a passed. |
| A4 | Alpha | Major · P1 | Connection failure at job start | Handled with cancellation and a clear message. See [UAT results](Testing-Documentation#43-results-iteration-5-uat-cycle-2). |
| A5 | Alpha | Minor · P2 | Practice keyboard mistaken for full accompaniment | Deferred. Clarify the mode description. |
| A6 | Alpha | Request | PDF export | Out of scope. Sharing stays within bands. |
| R1 | Pre-beta | Critical · P0 | Lost jobs and unexpected logout | Fixed in [#93](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/93) by server-side saving and database locking. Jobs survived all 14 observed exits. |
| R2 | Pre-beta | Minor | Large fonts broke layouts. | Fixed by [#104](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/104), [#105](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/105) and [#106](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/106). Fixed scaling still warrants accessibility review. |

### 4.2 Regression evidence

**B1 failed before the fix and passed afterward in four regression tests.** A share created before the uploader opened the result could omit its job ID. The server now resolves the owner’s Library entry and repairs older rows. The affected row was repaired that day. All six beta shares had IDs after the fix.

The deployment record identifies the 8 December backup and rollout. The API then handled 17 jobs and 4,303 requests without a 5xx. The Android binary and AI pipeline stayed fixed through the week.

### 4.3 Status of automated tests

**Post-beta checks cover source changes.** The [design overview](Design-Documentation#33-source-integration-status-2026-12-13) identifies each revision. Coverage comes from the [documented test runs](Testing-Documentation#22-results).

| Suite | Evidence | Scope |
|---|---|---|
| Android | [#113](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/113) restored eight end-to-end tests. [Android CI](https://github.com/snuhcs-course/swpp-2026-project-team-03/actions/runs/49010886707) passed unit tests and 57 emulator tests. | UI coverage 57% against 40%, logic 82.2% against 80% in the documented coverage run. |
| API | 284 tests passed at [#111](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/111). The [later API run](https://github.com/snuhcs-course/swpp-2026-project-team-03/actions/runs/49010886707/job/150749588341) passed 285. | Recorded coverage 89% against 80%. |
| iOS and shared core | [#114](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/114) added Kotlin Multiplatform and SwiftUI. [CI](https://github.com/snuhcs-course/swpp-2026-project-team-03/actions/runs/49010886727) passed shared tests and three iPhone simulator tests. | Separate from Android 1.11. No iOS beta cohort. The simulator run does not establish device readiness. |
| Pipeline | [#110](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/110) recorded 157 passed and one skipped. [#115](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/115) later reported 25 chord and publication tests passing. | 84% coverage against 70% for the earlier suite. The standalone fifth suffix change applies to new PDFs once deployed. |
| AI modules | [#112](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/112) recorded 35 beat-fix tests; tests added on 11 December raised coverage to 78%. Beat alignment and guitar TAB recorded 82 and 370 passes, with 96% and 79% coverage. | All exceed 70%. The full pipeline and module suites still run manually. |

---

## 5. Final readiness assessment and action plan

### 5.1 Readiness by area

**The largest product risks are first use and unverified musical accuracy.** Hosting and credential ownership must also be resolved before the course infrastructure ends.

| Area | Assessment | Remaining exposure |
|---|---|---|
| Core flow | Reliable after upload | No beta evidence for key changes. |
| Usability | Below target | Four users stopped before selecting a recording. |
| Stability and speed | Met measured targets | Five days on one shared workspace cannot predict sustained traffic. |
| AI quality | Suitable for editable drafts | Sparse ratings and no reference notes for beta songs. |
| Privacy and security | Review required | Consent, bounded telemetry and audio expiry reduce exposure. A single maintainer holds the tunnel key. Packaged client keys can be extracted. |
| Deployment | Course-dependent | GPU22 has [daily backups](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/99) and GPU05 monitors health. No replacement host is confirmed. |

### 5.2 Prioritized action plan (hypothetical)

**Resolve release conditions first.** The checks below are proposed acceptance criteria for follow-up work. Only S1–S4 were fixed before the beta.

| Priority | Action and rationale | Verify completion |
|---|---|---|
| P1 · C2 | Offer a rating when leaving a played score to reach more readers. | In a follow-up week collect ≥10 ratings, median ≥3, with ≤30% at 1–2 stars. |
| P1 · C3 | Explain where to find supported files and offer a licensed sample at the highest-loss step. | ≥80% of ≥5 new users obtain a score. File-step drop-off falls below 15%. |
| P1 · Operations | Provision a replacement GPU host, rotate credentials and assign two operators. Review server-side access independently of the app key. | Restore a backup on the new host, complete a song, deny unauthorized downloads and rehearse rollback. |
| P2 · B2 | Timestamp GPU start and log progress intervals before changing stage weights. | Compute wait and stall metrics under load. For 20 jobs keep displayed progress within ten points of elapsed share at stage changes. |
| P2 · B3/B4 | Log safe error codes and prevent duplicates before retrying interrupted uploads. | Simulate lost responses and confirm one job per request and a diagnostic code for each failure. |
| P2 · A5 | Explain practice mode and check accessibility with larger text. | New users correctly describe the keyboard output and complete selection on narrow screens. |
| P2 · AI | Repeat T1–T6 on the frozen set with the release pipeline. Automate component regressions. | Publish all six comparisons against the original thresholds and run module checks on each PR. |
