> Team 3 (ROCKY) · Beta Testing Plan · Version 1.0 · Written 2026-11-28 (Iteration 5), before the alpha test (2026-11-30) and the in-the-wild beta week (Monday 2026-12-07 – Friday 2026-12-11, right after the Iteration 5 deadline)
>
> This is a prospective plan. If a question, metric or threshold changes later, the original stays on this page and the change is added in [8. Change log](#8-change-log) with the date and the reason. Details that already exist elsewhere are linked rather than copied: [Testing Documentation](Testing-Documentation) (AI module evaluation in Section 3, UAT in Section 4, alpha test in Section 5), [Requirements & Specifications](Requirements-and-Specifications) (NFR-01 to NFR-10), [Design Documentation](Design-Documentation).

**Contents**
- [0. What is being tested](#0-what-is-being-tested)
- [1. Beta questions](#1-beta-questions)
- [2. Participants and distribution](#2-participants-and-distribution)
- [3. Telemetry and instrumentation](#3-telemetry-and-instrumentation)
- [4. Server operation and failover](#4-server-operation-and-failover)
- [5. AI quality evaluation](#5-ai-quality-evaluation)
- [6. Feedback and bug handling](#6-feedback-and-bug-handling)
- [7. Schedule and responsibilities](#7-schedule-and-responsibilities)
- [8. Change log](#8-change-log)

---

## 0. What is being tested

ROCKY turns a band song (audio file) into sheet music for every instrument the user selects. Parts heard in the original are transcribed; a selected part the original does not have is generated and marked ✨ AI-generated.

| Item | Beta build |
|---|---|
| Android app | Built from `app/my-band`, released on One Store (review passed on 2026-11-25). The exact commit and version name are recorded in the release notes. Android 8 (API 26) or later (NFR-08). |
| Server | FastAPI server on the course GPU cluster (SGS), workspace gpu22, reached through the public HTTPS entrance; up to four songs processed at once (PR #50). |
| AI pipeline | BS-RoFormer 6-stem separation → MuScriptor per stem → Beat This! beat alignment → guitar-count decision → guitar/bass TAB and keyboard playability → MIDI-GPT for missing parts → full score → PDF and MP3. Key change runs as a separate job. |
| Features in scope | Sign-up/login, band mode and personal practice mode, upload and progress, result viewer with score following, star rating, key change, Library (saved automatically and kept on the server, PR #55), bands (create, join by invite code, share scores). One account is logged in on one phone at a time (PR #55). Listening MP3s are kept for 24 hours after a song is made; scores stay (PR #54). |
| Out of scope | iOS (no iOS app), live/cover recordings as a target (accepted but not optimized; live-input experiment of 2026-11-22), score editing (Requirements, Section 9). |

In the beta, testers are people outside the course, they use **their own phones**, and **no team member is present**. Earlier tests (UAT on 2026-11-16 and 2026-11-23) ran on the team's phones with prepared songs and a team member watching.

---

## 1. Beta questions

Each objective is written as a question the beta must answer. For each question we state why it matters, the evidence we log and when, the success criterion where one applies, and what we will change depending on the answer. The same structure is used for the results in Testing Documentation 5.2 and in the Release Readiness Report.

**Small samples.** With 5–8 testers, one job can move a percentage by several points. A rate criterion is therefore judged pass or fail only when it rests on at least 20 jobs (S1-b, S1-c, S2-a, S4-d) or 20 delivered parts (S4-e), or at least 5 active users (S1-a, S3-a); below that it is reported as indicative only, like S4-c.

### Q1. At which step of the flow do users get stuck or give up?

**Why it matters.** In the UAT, testers followed a sheet with prepared files; one asked for a tutorial and said core actions were hard to find. In the beta, users pick their own songs and have nobody to ask.

**Evidence and when it is logged.** A funnel of app events (3.2), one event per step, logged when the user completes the step: app opened → signed up / logged in → mode chosen → instruments chosen → file picked → file accepted by the app (or rejected, with the reason) → upload finished → job complete → result opened → score played → rating sent. Server job outcomes (M3, M4) cover the steps between upload and result.

| ID | Criterion | Threshold |
|---|---|---|
| S1-a | Active users who obtained at least one complete score (M5) | ≥ 80% of active users |
| S1-b | Job success rate, excluding input rejections and user cancellations (M3) | ≥ 90% |
| S1-c | False-rejection rate: songs rejected as non-band, short or silent input that are in fact band songs (judged by the team from the title the user gave, or from a bug report), divided by all submitted songs | ≤ 5% |
| S1-d | Drop-off at each funnel step (users who reached a step but not the next / users who reached it) | reported per step; no threshold |

**What we change.** The step with the largest drop-off gets a UI or guidance fix for the final release; if it is file rejection, we check whether the rejection rule or the message is the cause.

### Q2. Does the progress display match the actual processing, and when do users think a job is stuck?

**Why it matters.** In UAT Cycle 2 on 2026-11-23, the TA noted that the progress bar seemed to rise without real progress, and that a job continued after the connection was lost without the expected Retry. The TA asked that users be able to tell whether a job is running, stuck or failed. PR #54 (2026-11-25) has since matched the stage weights to measured times on gpu22 and removed a one-minute stop at 99%; the beta checks whether the shown progress now follows the real processing.

**Evidence and when it is logged.**
- Server: the time each pipeline stage starts and ends, per job (I6).
- App: the stage and percentage shown to the user, logged each time the shown stage changes (`progress_shown`), and the user's actions during processing: leaving the app, cancelling, retrying, uploading the same file again (3.2).
- Comparing the two gives, for each job, how far the shown percentage was from the real stage, and when it stood still.

| ID | Criterion | Threshold |
|---|---|---|
| S2-a | Processing time normalized to a 3-minute song (processing seconds × 180 / audio seconds), 90th percentile | ≤ 10 minutes (NFR-04) |
| S2-b | Wait time before processing starts, median and 90th percentile | reported; no threshold |
| S2-c | Jobs where the user cancelled, left or re-uploaded while the shown percentage had not changed for more than 2 minutes | reported, with the stage it stood at; no threshold |

**What we change.** If the shown percentage stands still or runs ahead at a particular stage, the stage weights in the server's progress calculation (`server/rocky_server/progress.py`) or the waiting message for that stage are changed.

### Q3. Which errors stop users or surprise them, and where do they happen?

**Why it matters.** The TA asked that when an error happens we can see on which screen or step and find the related log.

**Evidence and when it is logged.** Crashes and ANRs from Firebase Crashlytics, with the last screen (3.2); an `error_shown` app event each time the app shows an error, with the screen and error code; server failure codes (M3); API errors from the server request log (I8).

| ID | Criterion | Threshold |
|---|---|---|
| S3-a | ANR rate: users with at least one ANR on a day / active users that day, averaged over the beta days (Android 11 or later, 3.3) | < 1% (course requirement) |
| S3-b | Crashes | reported (count, crash-free users); every crash is filed as a Critical bug (6.2) |
| S3-c | Server availability during the beta week (health check succeeds) | ≥ 95% of checks |

**What we change.** Each crash, ANR and repeated error becomes an issue; the most frequent ones are fixed first (6.2).

### Q4. How usable are the AI results, feature by feature?

**Why it matters.** This is the product goal. The automated checks (T4–T6) show that scores are complete and playable, and the RWC runs (T1–T3) measure accuracy on a research set, but neither says whether a musician would rehearse from the score. The written interviews (Testing Documentation 3.2) covered one earlier pipeline version and three songs the team chose; most transcribed parts were rated 3. The beta is the first time the current pipeline meets songs users chose.

**Evidence and when it is logged.** Star rating and optional comment on each result (sent at the last page of the score); automated checks on every beta output (5.2); which parts were generated and the guitar-count decision per job.

| ID | Criterion | Threshold |
|---|---|---|
| S4-a | Median star rating over rated results | ≥ 3 (most transcribed parts were rated 3 in the written interviews) |
| S4-b | Share of rated results with 1 or 2 stars | ≤ 30% |
| S4-c | Number of ratings | ≥ 10. If fewer, S4-a and S4-b are reported as indicative only, not as pass or fail. The rating submission rate (M7) is reported without a threshold |
| S4-d | Complete jobs whose outputs are all valid: full-score MIDI, GP5 for guitar/bass and PDF exist and open (as T4). The MP3 is not checked, because the server deletes it 24 hours after the song is made | ≥ 95% of complete jobs |
| S4-e | Delivered guitar, bass and keyboard parts with no onsets one player cannot play and no notes outside the instrument range (as T6) | ≥ 95% of these parts |

**What we change.** The feature or instrument with the lowest ratings, and the most frequent failure class (5.3), become the AI work for the final release.

**Secondary (no threshold): feature usage.** How often each feature is used (M11–M13, M20), to decide which features to polish for the final release and to report usage in the final presentation.

---

## 2. Participants and distribution

### 2.1 Testers

| Group | Number | Who | How they test | In the results |
|---|---|---|---|---|
| **Out-of-class beta testers** | **Target 8 recruited, minimum 5** | Recruited: members of university band clubs who play guitar, bass, keyboard or drums and own an Android phone, not members of the course. Anyone else who installs ROCKY from One Store during the beta week is also in this group | Install ROCKY from One Store on their own phone; use the app alone | Analyzed (all accounts that agreed to the updated terms, 3.6) |
| In-class testers | 4 (assigned by the course) | Students from other teams | As assigned by the course; they tell us their nickname | Analyzed, reported separately from the out-of-class group |
| Team members | 4 | Team ROCKY | Use the released build at the start of the beta to check the release (as the TA advised on 2026-11-18) | Excluded |

**Recruitment.**
1. Respondents to the needs survey (48 respondents, Requirements Section 2) who left contact details.
2. If fewer than 5 agree by 2026-12-03, a recruitment post in SNU band club group chats through team members' own clubs.

**Tester characteristics we aim for.** At least one player of each instrument (guitar, bass, keyboard, drums), and both beginners and experienced players (the UAT persona Minji is a beginner guitarist in a university band club). The instruments come from the account (instruments chosen when joining a band); experience is not collected.

**Exclusion.** People with iPhones cannot take part (no iOS build).

### 2.2 Dates

| Date | Step |
|---|---|
| By 2026-11-30 | Server-side instrumentation I1–I3, I6 and I9 in place, before the alpha test |
| 2026-11-30 | Alpha test in class (4 students); used as a rehearsal of the telemetry that is in place (7) |
| By 2026-12-06 | App update with the revised privacy notice and instrumentation I4, I5, I7 and I8 released on One Store; recruitment closed; recruited testers receive the One Store link and a short guide |
| 2026-12-06 | Team installs the released build on all four members' phones and runs AT1, AT6 and AT7 once; release blocked if any Critical bug is found |
| **2026-12-07 – 2026-12-11** | **Beta week**; one reminder message to recruited testers on 12/09 |
| 2026-12-12 | Data extraction (I9) and analysis; results added to Testing Documentation 5.2 |
| 2026-12-12 – 2026-12-13 | Short interviews with 3–5 testers (6.1); summary added to Testing Documentation 5.2 |

The beta week (12/7–12/11) is set by the course and starts right after the Iteration 5 deadline; the final submission is on 12/13.

### 2.3 Installation and access

ROCKY passed the One Store review on 2026-11-25 and is installed from One Store like any other app. One Store's developer guide offers a separate "베타" registration type, but it requires registering the app again under a different package name, and we found no option to limit a listing to invited testers. The beta is therefore **publicly available but recruited**:

- The store listing is public, so anyone can install the app. Testers are recruited directly (2.1) and receive the store link and a short guide by direct message.
- **Why an open listing is acceptable.** The server on gpu22 processes up to four songs at once (PR #50), and songs beyond that wait in the queue with a "waiting" notice instead of failing. With the expected number of testers, the queue should rarely be full. Wait time is measured separately (S2-b) so that queueing does not distort processing time.
- **Which accounts are analyzed.** All accounts that agreed to the updated terms (3.6), except the team's four accounts. In-class testers are identified by the nickname they send us and reported separately (2.1).

---

## 3. Telemetry and instrumentation

### 3.1 Data sources

| Source | What it holds | Status |
|---|---|---|
| Server DB `experiment_jobs` | One row per job, including failed and unrated ones: state, created/started/finished time, processing seconds, failure code, rejection reason, guitar-count model and prediction | Exists |
| Server DB `ratings`, `users`, `bands`, `band_members`, `shared_scores` | Star ratings and comments; accounts; bands, members and shared scores, with time stamps | Exists |
| Server DB `works` | Each member's Library: job ID, personal or band mode, time saved. Completed jobs are saved automatically, so this links each completed job to its account | Exists (PR #55) |
| Server log | Job cancellations because the app stopped asking for progress; key-change jobs | Exists; kept on the volume during the beta (I3) |
| **Pod status changes** | Phase, failure reason (for example out of memory), exit code, scheduling messages and restarts of the API and pipeline Pods | **To add (I3)** |
| **Firebase Crashlytics** | App crashes (stack trace, device model, OS version, app version, last screen) and ANRs | Added (I7, PR #89) |
| **Server DB `app_events`** | App events (3.2), sent by the app in batches; kept on the phone and sent later if offline | **To add (I5)** |
| **Server DB `request_log`** | One row per API request: route, status code, duration in ms | **To add (I8)** |

"Analyzed accounts" are defined in 2.3. An "active user" is an analyzed account that opened the app at least once on a given day (from `app_open` events); "active users" over the week counts each account once.

### 3.2 Required telemetry

The course requires ANR, crash reports, feature usage and response time.

**ANR and crashes (Firebase Crashlytics).** Crashlytics reports crashes, non-fatal errors and ANRs to the Firebase console. The ANR rate (S3-a) is computed by us: users with an ANR on a day (from Crashlytics) divided by active users that day (from our `app_open` events). The current screen name is set as a Crashlytics custom key on every screen change, so each crash or ANR shows where it happened.

**App events (`app_events`).** Each event carries the account number, app version, device model, OS version, client time and properties. No email, nickname, song audio or file name is sent.

| Event | Logged when | Properties | Used for |
|---|---|---|---|
| `app_open` | App comes to the foreground | – | Active users (S3-a) |
| `screen_view` | A screen is shown | screen | Funnel (Q1), crash context |
| `signup_done`, `login_done` | Sign-up or login succeeds | – | Funnel |
| `mode_chosen` | Band or personal mode is chosen | mode | Funnel, feature usage |
| `instruments_chosen` | Next is pressed on the instrument screen | instruments | Funnel |
| `file_picked` | A file is chosen | format, duration (s) | Funnel |
| `file_rejected` | The app rejects a file before upload | reason (damaged, too short, unsupported) | Funnel (Q1); not visible to the server otherwise |
| `upload_done`, `upload_failed` | Upload ends | duration (ms), size, error | Funnel, response time |
| `progress_shown` | The shown stage changes | job ID, stage, percentage | Q2 |
| `job_left`, `job_cancelled`, `retry_tapped`, `same_file_uploaded` | The user leaves the app while a job runs, cancels, retries, or uploads a file with the same name and size again | job ID | Q2 |
| `result_opened` | The first page of a score is drawn | job ID, time from tap to first page (ms) | Funnel, response time |
| `playback_started`, `part_switched`, `page_turned` | Playback starts; another part is opened; a page is turned | part | Funnel, feature usage |
| `key_change_requested`, `key_change_ready` | Key change is asked for; its result is shown | semitones, waiting time (ms) | Feature usage, response time |
| `rating_sent` | A rating is sent | stars | Funnel |
| `library_opened`, `band_created`, `band_joined`, `band_shared`, `guide_opened`, `bug_report_sent` | The feature is used | – | Feature usage |
| `error_shown` | The app shows an error message | screen, error code | Q3 |

**Response time.**
- API: duration of each request, by route, from `request_log` (median and 90th percentile).
- App: upload time, time from tap to the first page of a score, key-change waiting time (from the events above).
- Processing and waiting time per job (S2-a, S2-b).

Only processing time has a threshold (NFR-04); the others are reported, and the slowest routes or screens are listed as findings.

**Feature usage.** Count of each feature event per active user per day, and the share of active users who used each feature at least once.

### 3.3 Metrics

| ID | Metric | Definition | Source | Question |
|---|---|---|---|---|
| M1 | Unique users | Analyzed accounts with at least one `app_open` in the week | `app_events` | All |
| M2 | Jobs submitted | Jobs created in the week | `experiment_jobs` | Q1 |
| M3 | Job success rate | complete / (complete + failed for a server or pipeline reason). Input rejections (`too_short`, `silent`, `not_band_audio`) and user cancellations are excluded and counted separately. Failures broken down by error code (`pdf_network`, `timeout`, `no_agent`, `pipeline_error`, `upload_interrupted`) | `experiment_jobs` | Q1, Q3 |
| M4 | Input rejection rate | rejected / submitted, by reason; in-app rejections from `file_rejected` | `experiment_jobs`, `app_events` | Q1 |
| M5 | Users with ≥ 1 complete score | active users with a complete job / active users | `works` (completed jobs per account) | Q1 |
| M6 | Star rating | distribution, median, share of 1–2 stars; by instrument and by mode | `ratings` | Q4 |
| M7 | Rating submission rate | rated complete jobs / complete jobs | `ratings`, `experiment_jobs` | Q4 |
| M8 | Processing time | `finished_at − started_at`, raw and normalized to 3 minutes of audio | `experiment_jobs`, audio duration (I2) | Q2 |
| M9 | Wait time | `started_at − created_at` | `experiment_jobs` | Q2 |
| M10 | Progress gap | per job and stage: difference between the shown percentage and the real stage at each `progress_shown` | `app_events`, stage times (I6) | Q2 |
| M11 | Mode and instruments | personal vs band jobs, requested instruments | `works` for completed jobs; job record (I1) for the others | Feature usage |
| M12 | Key change | requests, completions, failures, waiting time | Server log, `app_events` | Feature usage, response time |
| M13 | Band use | bands created, members joined, scores shared | `bands`, `band_members`, `shared_scores` | Feature usage |
| M14 | Abandoned jobs | jobs the server cancelled because the app stopped asking for progress | Server log | Q2, Q3 |
| M15 | Server availability | successful `GET /health` checks / all checks, every 5 minutes | Health check (I4) | Q3 |
| M16 | Crashes | count, crash-free users, by screen and app version | Crashlytics | Q3 |
| M17 | ANR rate | as S3-a | Crashlytics, `app_events` | Q3 |
| M18 | Errors shown | count by screen and error code | `app_events` | Q3 |
| M19 | API response time | median and 90th percentile by route; share of 5xx responses | `request_log` | Q3 |
| M20 | Feature usage | as in 3.2 | `app_events` | Secondary |
| M21 | Guitar-count decision | model or rule used, predicted count | `experiment_jobs` | Q4 |

### 3.4 Instrumentation to add

| ID | Change | Needed by | Owner (proposed) |
|---|---|---|---|
| I1 | Store the account number and the mode with each job record, so that failed and rejected jobs can also be tied to an account (completed jobs already are, through `works`) | 11/30 | Chaeyeon Kim (server) |
| I2 | Store the input audio duration with each job record | 11/30 | Jaewook Park (pipeline) |
| I3 | Copy of the server log and of Pod status changes in the gpu22 namespace to the volume every minute (the workspace's service account cannot read Kubernetes events); query-string values masked; kept 14 days (3.6) | 11/30 | Soobin Jo (SGS operations) |
| I4 | Health check every 5 minutes, results to a log file, alert to the team (4.1); running on gpu05 since 2026-12-03 | 12/6 | Soobin Jo |
| I5 | `POST /events` and the `app_events` table; event calls in the app (3.2) | 12/6 | Chaeyeon Kim (server), Soonhyung Hong (app) |
| I6 | Start and end time of each pipeline stage per job, saved with the job record | 11/30 | Jaewook Park |
| I7 | Firebase Crashlytics in the app, with the screen name as a custom key; merged in PR #89 (12/4): collection starts only after the terms are accepted, and release builds fail without `app/google-services.json` | 12/6 | Soonhyung Hong |
| I8 | Request-timing middleware and the `request_log` table | 12/6 | Chaeyeon Kim |
| I9 | Data extraction script: copies the beta-week rows of all sources into CSV files with account numbers only: no email, nickname, password hash, song title or bug-report contact (3.6) | 11/30 | Soobin Jo |
| I10 | Report a problem in the app (score ⋮ menu and My info), `POST /bug-reports` and the `bug_reports` table (6.1, 6.2); implemented in PR #67 | 12/6 | Chaeyeon Kim |

### 3.5 Limits

- Crashlytics reports ANRs only on Android 11 or later, because the API it uses exists only there. ANRs on Android 8–10 are not counted; S3-a is computed for Android 11 or later and the share of users on older versions is reported.
- Events are sent in batches; events of a user who uninstalls the app before the next batch is sent are lost.

### 3.6 Privacy and consent

- **Updated privacy notice and terms (PR #61, 2026-11-28).** The sign-up screen "(Required) Privacy policy" now lists what is collected at sign-up (email, encrypted password, nickname, time of agreement), optional items (profile photo, instruments played in a band) and what is collected while the app is used: a device identifier stored in a form that cannot be reversed (one account on one phone), song titles and job records (processing time, result, failure reason, mode, instruments chosen), ratings and comments, app usage records (screens and features used, and when), device model, OS version, app version, and crash and ANR reports.
  - Transfer: crash and ANR reports and device details are sent to Google (Firebase Crashlytics).
  - Reporting: anything reported outside the team is only statistics in which no person can be identified.
  - Terms article 6 summarizes the same items and the transfer. The terms version was raised to 3, so every user, including those who signed up earlier, agrees again when the updated app is first opened (the privacy notice itself is shown only at sign-up).
  - The notice is already in the app code; it reaches testers with the One Store update by 12/6. If Crashlytics (I7) or app events (I5) are not ready by then, the matching items are removed from the notice.
- Only accounts that agreed to terms version 3 are analyzed.
- **Alpha test (11/30):** the alpha testers' data is used only to check the telemetry, not in the beta results.
- **Uploaded audio** is deleted by the server after each job, together with the separated stems (NFR-07); listening MP3s are deleted 24 hours after the song is made. The team does not download users' audio.
- **Server log and Pod status records (I3)** are kept on the gpu22 volume only. Files of earlier days are gzip-compressed, and each file is deleted 14 days after the day it covers (for example, 12/7 records are deleted on 12/21). Query-string values in the server log (for example the email in the sign-up check) are replaced with `***` before saving. Pod status records hold no account data.
- **Extracted CSV files (I9)** identify accounts only by account number; email, nickname, password hash, song titles and the contact in bug reports are not exported. Rating comments and bug-report text are exported because they are the testers' feedback (6.1).
- **Song titles** stay in the Library and rating records because the app needs them; the analysis uses them only to check false rejections (S1-c) and to reproduce failures (5.3); they are not published.
- **Rating comments** are reported only as summarized themes.
- **Reporting:** results in the Wiki are aggregates; where a single account must be mentioned, it is called U1, U2, …, never by name, email or nickname.

---

## 4. Server operation and failover

### 4.1 Monitoring and roles

- **Who responds.** Server problems are handled by whoever is on duty that day, in the same daily rotation as bug triage (6.2); any member who sees the alert first may start the recovery steps and tells the team. The steps in 4.2 are written so that any member can follow them.
- The health check (I4) runs on gpu05 (Pod `rocky-healthcheck`), not on gpu22, so that it still reports when gpu22 is down as a whole. It calls `GET /health` through the public entrance every 5 minutes, writes one line per check to `/data/logs/healthcheck/` on gpu05, and posts to the alert channel of the team's own Slack workspace (the course workspace had reached its app limit): after two failures in a row, every 60 minutes while the server stays down, and once when it answers again, with the downtime.
- Each down alert names the member on duty and the backup for that day, read from `duty.json` in the same ConfigMap as the script (Slack member IDs, so they are mentioned). A day without an entry asks whoever sees the alert first. The roster below is copied into `duty.json` once it is fixed; the file is read at each alert, so a change needs no restart.
- The member on duty also checks failed jobs (M3) and abandoned jobs (M14) once a day.
- **Duty roster.** One member per day, fixed by the team on 2026-12-05:

| Date | On duty | Backup |
|---|---|---|
| 12/7 (Mon) | Soonhyung Hong | Jaewook Park |
| 12/8 (Tue) | Soonhyung Hong | Chaeyeon Kim |
| 12/9 (Wed) | Soobin Jo | Chaeyeon Kim |
| 12/10 (Thu) | Jaewook Park | Soobin Jo |
| 12/11 (Fri) | Chaeyeon Kim | Soobin Jo |

- **Access.** Every member on the roster must be able to reach the gpu22 workspace and run 4.2. Chaeyeon Kim and Soobin Jo confirmed on 11/29; Jaewook Park and Soonhyung Hong check before 12/6.

### 4.2 Recovery steps

1. Check the `rocky-api` and `rocky-tunnel` Pods on gpu22 (status, last log lines).
2. API not responding: restart `rocky-api` (delete the Pod and apply `api-pod.yaml`, as in `server/DEPLOY_ko.md`). Jobs already running on GPU Pods continue.
3. Public entrance not responding while the API answers inside the cluster: restart `rocky-tunnel` from `server/k8s/ws2/tunnel-pod.yaml` (with Service `server/k8s/ws2/api-service.yaml`; steps in `server/deploy/README.md` section 0, PR #60, checked against the running Pod on 2026-11-28). The SSH key is not in the file but in the Secret `rocky-tunnel-key` (currently Chaeyeon Kim's course account key); if the Secret is also lost, she puts it back.
4. A recent deployment is the cause: roll back to the backup taken at that deployment (each deployment keeps the replaced files on the volume).
5. gpu22 unavailable as a whole: gpu05 is not ready as a fallback (no public entrance, no copy of the server database, and its `/data` fell to 1.4 GB free in the four-song test). The team decides after the alpha test (11/30) whether to prepare it before the beta week; if not, the team waits for gpu22.

**Database backup.** The server database is one SQLite file (Design Documentation 3.2). It is copied once a day during the beta so that accounts, Library and ratings can be restored.

### 4.3 Informing testers

- No separate downtime message is sent during the beta; with the expected number of testers, a short outage is unlikely to be noticed. Testers who report a problem are answered directly.
- Downtime periods are recorded and excluded from response-time and processing-time statistics.

### 4.4 External API cost

ROCKY uses no LLM or other paid external API; all models run on the course GPU cluster, so there is no API cost or rate limit for the beta week.

---

## 5. AI quality evaluation

### 5.1 AI features and quality dimensions

| AI feature | Quality dimension | Main evidence in the beta |
|---|---|---|
| Source separation (BS-RoFormer) | Notes of one instrument should not appear in another part | Rating comments; bug reports |
| Transcription (MuScriptor per stem) | Right pitches, nothing important missing, no phantom notes in silent passages | Star rating; rating comments |
| Beat alignment (Beat This!) | Notes on the right beats; bars and meter that match the song | Rating comments; bug reports on score following that drifts from the audio |
| Guitar-count decision | One or two guitar parts as in the original | Predicted count (M21); comments and bug reports that mention the guitars |
| TAB and keyboard playability | Every part playable by one player | Automated check (S4-e) |
| Generated parts (MIDI-GPT) | Fit with the song; on the beat; marked ✨ | Ratings with a generated part vs without; rating comments |
| Key change | Right transposition, still playable | Key-change failures (M12); bug reports |

### 5.2 Methods and thresholds

1. **Automated checks on every beta output** (results only, no audio). After the beta, the T4 and T6 checks (Testing Documentation 3.1.2–3.1.5: `eval/t6_tab.py` for guitar and bass, the `piano_playable.py` rules for keyboard) are run on the result files of every complete beta job. Thresholds S4-d and S4-e (≥ 95%). These are lower than T4 and T6 (100% and 0), which were met on 14 songs the team chose; beta songs are chosen by users and are not checked in advance.
2. **User ratings** (S4-a to S4-c), compared between instruments and between results with and without a generated part. The comparisons have no threshold; they show where to look.
3. **Rating comments** are sorted into the six aspects used in the written interviews (pitch, rhythm and timing, separation between instruments, fingering and playability, readability, fit of generated parts). No threshold.
4. **Guitar-count decision** is recorded per job and reported with the ratings of one- and two-guitar results. No threshold: there is no ground truth for users' songs.
5. **Fixed settings during the beta week.** The model versions and run settings (including MuScriptor's batch size and prelude setting) of the beta build are listed in the release notes and are not changed during the week, so that all beta results come from one configuration. A change is deployed during the beta only to fix a Critical bug, and only after it passes the frozen evaluation set (T1–T6, [`eval/README.md`](https://github.com/snuhcs-course/swpp-2026-project-team-03/blob/ml/eval-set/eval/README.md)); it is recorded in Section 8.

### 5.3 Failure analysis

A result is analyzed as a failure if it was rated 1 or 2, fails an automated check, or a user reports a specific problem with it.

1. **Collect what is needed, nothing more.** From the job record: requested instruments, mode, guitar-count decision, stage logs and times. From the rating comment or bug report, if the user wrote them: bar numbers or times of the problem. The song title comes from the job record. We do not ask for the audio file.
2. **Reproduce.** If the team has its own copy of the song, run it on gpu05 with the same pipeline commit and compare with the user's result files.
3. **Classify** each failure by the first stage that went wrong: input rejection, separation, transcription, beat alignment, guitar count, TAB/playability, generated part, PDF/MP3 publication, app display. Count failures per class.
4. **Act.** The most frequent class with a clear cause becomes an issue for the final release (6.2). Reproduced songs may be added to the evaluation set as new cases, following the rule in `eval/README.md`; audio is not committed, as for `band14`.

### 5.4 How beta usage informs evaluation

- The beta provides what the frozen evaluation set cannot: songs chosen by users, and musicians' ratings of the current pipeline.
- Beta ratings do not train or tune any model.
- The frozen set's results (T1–T6) and the beta results are reported side by side in Testing Documentation 5.2; where they disagree (for example, high F1 but low ratings for an instrument), that disagreement is reported as a finding.

---

## 6. Feedback and bug handling

### 6.1 Feedback

Feedback comes from inside the app through two channels during the beta week, and from short interviews with a few testers after it (added on 2026-12-04, see the change log). Testers are told which in-app channel to use:

| What | Where in the app | Stored in |
|---|---|---|
| How good a score is (accuracy, playability, AI parts) | Star rating and optional comment on the last page of each score | `ratings` |
| Problems while using the app (bugs, confusing screens, anything that did not work) | **Report a problem**: the ⋮ menu of a score, or My info for problems outside a score (upload, band, account) | `bug_reports` (I10) |

Rating comments are grouped into themes (the six aspects in 5.2) by two team members independently and then compared. Each theme is linked to an issue or marked "no action" with a reason.

**Encouraging participation** (the TA asked that users be guided to test and leave feedback):
- The guide sent to recruited testers explains what to try (one band-mode song, one personal-practice song, opening a result, sharing with a band) and that the rating is on the last page of each score.
- Testers are told the two channels above: in-class testers in the team's Slack channel, recruited testers in the guide. Because both are inside the app, users who were not recruited can use them too.
- One reminder message to recruited testers in the middle of the beta week (12/09).

**Short interviews after the beta week** (the Iteration 5 announcement asks for short interviews with beta testers to interpret the usage data):
- **Who:** 3–5 recruited testers who agree to it, chosen after the data extraction on 12/12 so that different instruments are covered and, where possible, testers who stopped partway (Q1) or gave a low rating (Q4) are included. In-class testers may also be asked and are reported separately.
- **When and how:** 12/12–12/13, about 10 minutes each, by call, video call or in person. Testers are asked through the contact they used when recruited; taking part is voluntary.
- **Questions:** where they stopped or hesitated (Q1); whether the progress and the waiting time matched what they expected (Q2); errors they met (Q3); whether they could play from their score and how the AI-generated parts fit (Q4); what we should fix first. The interviewer first looks at that tester's job records (by account number, from I9) so the questions can refer to their own songs and events.
- **Records:** notes without names or contact details, linked to the account number used in the extracted data; quotes are translated in the results. A summary goes into Testing Documentation 5.2 next to the telemetry. The interviews explain the numbers; they do not change whether a criterion S1–S4 passes.

### 6.2 Bug handling

**Reporting channels**
1. **Report a problem** in the app (the ⋮ menu of a score, or My info), saved on the server with the account number, app version, device model, OS version, the screen it was sent from and, from a score, its job ID (I10): what happened (required), what they were doing (optional), contact for a reply (optional). It is easier to process than an outside form because it lands next to the job records. Problems that stop the user before the menu is reachable (the app does not open, login fails) are reported to the team directly: in-class testers on Slack, recruited testers by the contact in the guide.
2. **Rating comments** on results, for problems in a score.
3. **Telemetry**: every crash and ANR in Crashlytics, and each new failure pattern in failed jobs (M3), abandoned jobs (M14) and errors shown (M18), becomes an issue even if nobody reported it.

**Issue tracking.** Every bug becomes a GitHub Issue with labels `beta`, a severity, a priority and a component (`app`, `server`, `pipeline`, `infra`). The issue links the report (no personal data in the issue), the job ID and the Crashlytics issue if there is one. One team member triages new reports each day of the beta (rotating).

**Severity**

| Severity | Definition | Examples |
|---|---|---|
| Critical | Crash, ANR, data loss, wrong or missing output files, a user's results visible to someone else, server down | App closes on upload; Library emptied; PDF missing for a complete job |
| Major | A core task cannot be completed, or a feature gives a wrong result | Band song always rejected; sharing to a band fails; key change gives wrong key |
| Minor | Cosmetic or confusing, with a workaround | Text cut off; unclear message |

**Priority and response**

| Priority | Rule | Response |
|---|---|---|
| P0 | Every Critical bug | Fix or workaround within 24 hours; reporters who left a contact are told |
| P1 | Major bugs in the core task (Q1), or Major bugs reported by 2 or more users | Fixed during the beta if possible, otherwise before the final release |
| P2 | Other Major and all Minor bugs | Before the final release if time allows; otherwise listed as known issues |

**Fix verification**
1. The fix comes with a test that fails before and passes after (policy in Testing Documentation 1); CI passes.
2. The bug's steps are repeated on a phone with the fixed build or server.
3. Server and pipeline fixes are deployed with the team's deployment procedure (backup and rollback script, never by one person alone), and only between jobs.
4. App fixes ship as a One Store update; each update goes through One Store review before testers can install it, so several fixes are bundled into one update where possible. (The alpha test on 11/30 uses the APK, which can be replaced at any time.) For a crash or ANR, the Crashlytics issue must not recur on the new app version. If the reporter left a contact, they are asked to confirm on their phone.
5. All Critical issues are closed before the final release (2026-12-13).

---

## 7. Schedule and responsibilities

| When | What | Owner (proposed) |
|---|---|---|
| 11/29 | This plan on the Wiki and PDF on eTL | Team |
| By 11/30 | Server-side instrumentation I1–I3, I6, I9 | Owners in 3.4 |
| 11/30 | Alpha test with 4 in-class students; telemetry rehearsal (checklist below) | Team |
| By 12/6 | App update on One Store (PR #54 MP3 24 hours, PR #55 server Library and one phone per account, PR #61 terms v3, I5 app events, I7 Crashlytics, I10 bug report); I4, I8; duty roster; recruitment | Owners in 3.4; Soonhyung Hong (app update); team (roster, recruitment) |
| 12/6 | Release check by all four members on their own phones | Team |
| 12/7–12/11 | Beta week; daily triage and server duty (4.1) | Rotating member on duty |
| 12/12 | Data extraction (I9), analysis, automated checks on outputs (5.2) | Soobin Jo (analysis), component owners for their bugs |
| 12/12–12/13 | Short interviews with 3–5 testers (6.1) | Team; interviewers assigned on 12/12 |
| 12/13 | Results in Testing Documentation 5.2 and the Release Readiness Report; fixes in the final release | Team |

**Telemetry rehearsal at the alpha test (11/30)**
- [ ] After the session, the data extraction script (I9) shows one job row for each song the testers submitted, with the account number, mode and audio duration (I1, I2) and the stage times (I6).
- [ ] The server log and Pod status changes of the session were saved (I3).
- [ ] Anything missing is fixed before the beta week.

**Telemetry check at the release check (12/6)**, for the instrumentation added after the alpha test
- [ ] A bug report sent from a team phone appears in `bug_reports` (I10).
- [x] A test crash sent from a team phone appears in Crashlytics with the screen name (I7). Done 12/4 with a debug build of `app/my-band` cd42930 (the test button exists only in debug builds): crashes from an emulator and a Galaxy S23 Ultra reached the console, with `screen = account`.
- [ ] The funnel and feature events of the team's test run appear in `app_events` (I5).
- [ ] `request_log` has rows for the requests of the test run (I8).
- [x] The health check has been running and alerts the team when the server is stopped on purpose (I4). Checked 2026-12-03: `rocky-tunnel` deleted on gpu22 at 14:45, down alert in Slack after two failed checks, recovery alert after the Pod was recreated from `server/k8s/ws2/tunnel-pod.yaml` (4.2 step 3).

**Pre-release checklist** (all must hold before the beta week)
- [ ] The release build connects to the public HTTPS entrance on a phone without any cable or laptop connection.
- [ ] gpu22 `/data` has at least 6 GB free (the condition for four songs at once, from the measurements of 2026-11-23).
- [ ] All instrumentation in 3.4 deployed and the data extraction script (I9) tested.
- [ ] App update with terms version 3 and the updated privacy notice live on One Store.
- [ ] Daily database backup and the recovery steps (4.2) tried once.
- [ ] Duty roster filled (4.1), and every member on it can reach the gpu22 workspace and run the recovery steps.
- [x] The `rocky-tunnel` Pod manifest saved in the repository so the Pod can be recreated (PR #60, 2026-11-28).
- [ ] No open Critical issue.

**Risks**

| Risk | Effect | Plan |
|---|---|---|
| Telemetry not ready before the beta week | Q1–Q3 cannot be fully answered | Telemetry check at the 12/6 release check (7); anything missing is reported as a limit of the results |
| Many sign-ups from outside the recruited group | Longer queues | Wait time reported separately (S2-b) |
| Public entrance or server down | Users cannot use the app | Health check and recovery steps (4); downtime reported with S3-c |
| Fewer than 5 recruited testers | Weak evidence | Recruitment step 2; results reported as indicative if fewer than 5 active users |
| Few ratings | S4-a/b not meaningful | S4-c rule (fewer than 10 ratings: indicative only) |

---

## 8. Change log

| Date | Section | Change | Reason |
|---|---|---|---|
| 2026-11-28 | All | First version | – |
| 2026-11-28 | 2.1, 2.2, 7 | One Store update by 12/6 (not 11/30); 4 in-class testers | Team review |
| 2026-11-29 | 1, 2.3, 3.2, 3.4, 3.6, 4.1–4.3, 6.1, 6.2, 7 | Small-sample rule for rate criteria; "do not promote" removed; consent text done (PR #61, terms v3); duty roster by date and access check; `rocky-tunnel` manifest in the repository (PR #60); gpu05 decided after the alpha test; no downtime message; bug report inside the app and saved on the server (I10) instead of a Google Form; One Store review before each app update | Team review (11/28–11/29) |
| 2026-11-29 | 6.1, 6.2, 3.4 | Feedback channels fixed: score quality in the star rating and comment, problems while using the app in Report a problem (score ⋮ menu or My info); I10 owner | Team decision (11/29) |
| 2026-11-29 | 3.4, 3.6 | I3: query values masked, records compressed after a day and deleted after 14 days; I9: exported fields (PR #71) | Team decision (11/29) |
| 2026-12-03 | 3.4, 4.1 | I4 running on gpu05; alerts in the team's own Slack workspace, naming the member on duty from the roster | Course Slack workspace at its app limit |
| 2026-12-03 | 7 | I4 release check item done: tunnel stopped on purpose, down and recovery alerts received | Test on 12/3 |
| 2026-12-04 | 2.2, 6.1, 7 | Short interviews with 3–5 testers after the beta week added (6.1); 6.1 no longer says that no interviews are run | The Iteration 5 announcement asks for short interviews with beta testers; matches Testing Documentation 5.1 |
| 2026-12-04 | 3.1, 3.4, 7 | I7 merged (PR #89) and checked: test crashes from an emulator and a phone reached Crashlytics with the screen name; collection starts only after the terms are accepted; release builds require `app/google-services.json` | I7 done |
| 2026-12-05 | 4.1 | Duty roster filled (12/7–12/11) | Team decision (12/5) |
