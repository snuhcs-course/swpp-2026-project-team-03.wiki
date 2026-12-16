**Contents**
- [0. Overview](#0-overview)
- [1. Test Responsibility & Schedule](#1-test-responsibility--schedule)
- [2. Unit & Integration Testing](#2-unit--integration-testing) — [2.1 Plan](#21-plan) · [2.2 Results](#22-results)
- [3. AI Module Testing](#3-ai-module-testing) — [3.1 Plan](#31-plan) · [3.2 Results](#32-results)
- [4. Acceptance Testing](#4-acceptance-testing) — [4.0 Heuristic evaluation](#40-heuristic-evaluation-iteration-3) · [4.0.1 Usability improvements](#401-usability-improvements-iteration-4) · [4.1 Plan](#41-plan-iteration-3-final) · [4.2 Results](#42-results-iteration-4-uat) · [4.3 UAT cycle 2](#43-results-iteration-5-uat-cycle-2)
- [5. Alpha & Beta Testing](#5-alpha--beta-testing) — [5.1 Plan](#51-plan) · [5.2 Results](#52-results) — [Alpha](#alpha-testing-2026-11-30) · [Beta](#beta-testing-2026-12-07--12-11) · [5.3 Telemetry](#53-telemetry-iteration-5)

> Team 3 (ROCKY) · Last updated: 2026-12-13 (Iteration 5, final)

## 0. Overview

ROCKY turns a band song (audio file) into sheet music for every instrument in the user's band. Parts that are in the original song are transcribed; a part for an instrument the original song does not have is generated.

**Final summary (2026-12-11).** Every declared target is met except two beta participation criteria (S1-a, S4-c).

| Area | Target (declared in advance) | Final result | Where |
|---|---|---|---|
| Unit and integration coverage | Android data and logic 80%, Android UI 40%, server 80%, pipeline and modules 70% | ✅ All met. Android UI 57.0%, data and logic 82.2%, `beat_fix` 78% (tests added 2026-12-11) | 2.2 |
| AI module, accuracy | T1–T3, T1'–T3' on `rwc_band12` | ✅ All pass (Iteration 3) | 3.2 |
| AI module, valid output, time, playability | T4–T6 on `band14` | ✅ All pass (Iteration 4) | 3.2 |
| AI module, final pipeline on RWC-P | – (exploratory) | Onset F1 over MuScriptor alone: keyboard 0.161 → 0.477, guitar 0.287 → 0.360; bass 0.685 → 0.669 and downbeat F 0.976 → 0.941 lower | 3.2 |
| Musicians | – | Round 2 on the final pipeline: all 7 answers 4.5–5 (round 1, same parts: 3–5) | 3.2 |
| Acceptance (UAT) | Acceptance criteria per story (4.1) | Cycle 1: 43/54 accepted; cycle 2: 42/44; 0 failed in both | 4.2, 4.3 |
| Alpha | – | 19/20 scenarios completed unaided, 0 failed; SUS 83.8 | 5.2 |
| Beta | S1–S4 (Beta Testing Plan) | ✅ 22/22 songs complete, 6.5 min (p90, 3-min song), availability 99.9%, 0 crashes and ANRs, outputs 22/22 valid, parts 56/56 playable. ❌ S1-a 67%, S4-c 2 ratings | 5.2 |

**Known limitations in the final release**
- Generated parts and keyboard and guitar fingering: the first improvements named in the round 2 interviews.
- Drum notation: open hi-hat marks.
- 'Report a problem' failed-send case (AC-18-2): no UI test.

**System components**

| Component | Description | Under test from |
|---|---|---|
| Android app | Kotlin + Jetpack Compose. Sign-up/login, personal and band mode, upload, progress, result viewer, Library, My Band; talks to the server (export was removed in Iteration 4) | Iteration 2 |
| Server API | FastAPI server (`server/rocky_server`): upload, job queue, progress, results | Iteration 3 |
| Laptop agent | `server/agent/rocky_agent.py`: starts the pipeline Pod for the server (team accounts cannot grant the server Pod rights). Since PR #28 (2026-11-20) the API Pod starts the Pods itself (`ROCKY_RUNNER=kubernetes`); the agent remains as an optional mode | Iteration 3 (manual only, see 2.1) |
| AI pipeline | `ml/pipeline/unified.py`: BS-RoFormer 6-stem separation → MuScriptor per stem → Beat This! beat alignment (with `beat_fix` when deployed, Iteration 5) → guitar/bass TAB → keyboard arrangement of piano and synth (Iteration 5) → MIDI-GPT (missing parts only) → full score → PDF and MP3 (`publish_scores.py`) | Iteration 3 |
| Pipeline modules | `ml/beat_align` (beat alignment), `ml/guitar_tab` (guitar/bass TAB, keyboard playability, full-score merge), `beat_fix` (beat and bar correction, `experiments/beat-fix`) | Iteration 3; `beat_fix` Iteration 5 |

**Status of each section**

| Section | First required | Status |
|---|---|---|
| 1. Test Responsibility & Schedule | Iteration 2 | Updated for Iteration 5 |
| 2. Unit & Integration Testing | Iteration 2 | Iteration 5 results for all components (2.2); all targets met on 2026-12-11 after UI tests (Android UI 57.0%) and `beat_fix` rule tests (78%) were added |
| 3. AI Module Testing | Iteration 3 | All thresholds pass: T1–T3 and T1'–T3' (Iteration 3), T4–T6 (Iteration 4); written interviews complete (round 1, Iteration 4; round 2 on the final pipeline, Iteration 5); Iteration 5 evaluations without thresholds (batching, crowd removal, beat correction, tuttut, keyboard arrangement, two-hand score, guitar-count models, chord names, band-score rests, final pipeline on RWC-P) |
| 4. Acceptance Testing | Iteration 3 (plan) / 4 (results) | Usability changes (4.0.1); UAT wording updated for the Iteration 4 app (4.1); UAT cycle 1 results and follow-up actions (4.2); UAT cycle 2 results and changes (4.3, Iteration 5) |
| 5. Alpha & Beta Testing | Iteration 5 | Plan summarized from the [Beta Testing Plan](Beta-Testing-Plan) page, with the Iteration 4 draft and what changed (5.1); alpha results and changes (5.2); beta results (5.2); telemetry: data, metrics and user stories (5.3) |


<details>
<summary>How the system and the tests changed by iteration (Iterations 3–5)</summary>

In Iteration 3 the Android app is connected to the AI pipeline. The app uploads a song to a FastAPI server; the server queues it, and a laptop agent starts the pipeline as a Pod on the course GPU cluster (SGS). Progress and results (PDF, MIDI, MP3) come back to the app. Iteration 3 adds tests for the server, the pipeline and its modules, and declares and runs the AI module evaluation.

In Iteration 4 accounts, Library and bands moved to the server database, the original-lineup input was removed (ROCKY decides from the recording), and a personal practice mode was added. The team ran the in-class UAT on 2026-11-16, decided on changes on 2026-11-18, and implemented them in PR #27 (merged into `app/my-band` on 2026-11-20) and PR #29 (pipeline, under review). This iteration adds the Iteration 4 test results (2.2), the usability changes made for the Iteration 3 heuristic evaluation (4.0.1), and the UAT scenarios, results and follow-up actions (4.1, 4.2).

In Iteration 5 the team ran UAT cycle 2 on 2026-11-23 (4.3) and the in-class alpha test on 2026-11-30 with the One Store build (5.2). Each round's findings were turned into changes before the next round; the tables below list each finding with the change made. The plan for the alpha and beta tests is summarized in 5.1 and the telemetry for the beta (data, metrics and their link to the user stories) in 5.3. This iteration also adds the Iteration 5 unit and integration results (2.2) and the Iteration 5 AI evaluations: MuScriptor batching, live-audio crowd removal, beat and bar correction, the TAB fingering library, the piano and synth keyboard arrangement, the two-hand keyboard score, the guitar-count models, the chord names and the rests in the band scores (3.2).

</details>

---

## 1. Test Responsibility & Schedule

### Who

| Component | Responsible member | Tests |
|---|---|---|
| Android app (all layers, including sign-up/login) | Soonhyung Hong | Unit tests (`app/src/test`), UI and end-to-end tests (`app/src/androidTest`), manual checklist |
| Server API and laptop agent | Chaeyeon Kim | `server/tests` (pytest) |
| AI pipeline (`ml/pipeline`) | Jaewook Park | `ml/pipeline/tests` (pytest) |
| Pipeline modules (`ml/beat_align`, `ml/guitar_tab`) | Soobin Jo | `ml/beat_align/tests`, `ml/guitar_tab/tests` (pytest) |
| AI module evaluation and written interviews (Section 3) | Soobin Jo | `eval/`, interview forms and answers |

Iteration 2 listed the server, pipeline and script owners as TBD; they are filled in above from who wrote each component, following the policy below.

**Policy for new code:** whoever writes a feature also writes its tests, and both go in the same pull request. A reviewer checks that tests are present before approving.

**Iteration 4:** the post-UAT changes to the app and server (PR #27) were made by Chaeyeon Kim, who also updated their tests in the same PR (`FailureTest`, `LineupTest`, `AuthFlowTest`, server `test_accounts.py`, `test_ratings.py`, `test_progress.py`). The pipeline change for "no guitar heard, two requested" (PR #29) was written by Chaeyeon Kim with tests in `test_unified.py` and is under review by Jaewook Park. The UAT (Section 4) was prepared and run by the whole team.

**Iteration 5:** new app, server and pipeline features came with their tests in the same PRs (listed in 2.1). Soobin Jo measured the Iteration 5 coverage (2.2) and ran the MuScriptor batching, crowd-removal and beat-correction evaluations (3.2). The keyboard arrangement and the guitar-count models were evaluated by Jaewook Park, the two-hand keyboard score, the chord names and the band-score rests by Soonhyung Hong (3.2).

### When

| Test type | When it runs | Required to merge? |
|---|---|---|
| Android unit tests | Every push and PR (GitHub Actions, `.github/workflows/android-build.yml`, job `build`) | Yes |
| Android UI and end-to-end tests (emulator, API 33, against the real server code with a fake pipeline) | Every push and PR (same workflow, job `android-e2e`) | Yes |
| Server API tests | Every push and PR (same workflow, job `server`) | Yes |
| Pipeline and module tests (`ml/`) | By the author before opening a PR, with the commands in 2.1 (not in CI yet) | Yes (results noted in the PR) |
| AI evaluation set (GPU) | At the end of each iteration, and when a model or its settings change | No: it runs on the GPU outside CI, and it judges models and settings rather than code changes. A failed threshold blocks adopting that model or setting in the pipeline instead (results in Section 3) |
| Manual checklist (audio playback, share sheet, real GPU run) | At the end of each iteration | No |

In Iteration 2 the emulator tests ran manually. Since 2026-11-04 they run in CI (job `android-e2e`) on every push and pull request to a branch that contains the workflow; the workflow is not on `main` yet because the app branches are not merged (see the Design Documentation).

---

## 2. Unit & Integration Testing

### 2.1 Plan

#### Frameworks

| Component | Test framework | Mocking / isolation | Coverage |
|---|---|---|---|
| Android app (logic) | JUnit 4, Robolectric | In-memory SQLite DB for auth tests | JaCoCo |
| Android app (UI) | Jetpack Compose UI Test (`createAndroidComposeRule`), Espresso-Intents | Share intent stubbed with Espresso-Intents | JaCoCo |
| Server API (Iteration 3, tentative) | pytest + FastAPI `TestClient` | `unittest.mock`; AI pipeline replaced by a fake job | pytest-cov |
| Pipeline scripts (Iteration 3 or later) | pytest | `unittest.mock`; models replaced by mocks that return a fixed MIDI | pytest-cov |

#### Coverage goals by architectural layer

| Layer | Target | Reason |
|---|---|---|
| Data and logic (`RockyLogic.kt`, `WorkStore`, `Assets`, `auth` logic) | 80% line coverage | Saved work, accounts and result files are handled here, so bugs lose user data |
| UI (Compose screens) | 40% line coverage | We test the main screen flows. Layout and styling code is checked by eye |
| Server API (Iteration 3) | 80% line coverage | Every request from the app goes through it |
| Pipeline scripts (Iteration 3 or later) | 70% line coverage | Core data transformations. Model inference itself is excluded and evaluated in Section 3 |

#### Scope and exclusions

- **Excluded from coverage:** `Theme.kt` and `ui/theme/` (colors and fonts only), `MainActivity` (entry point only), generated code (`BuildConfig`, `R`, `ComposableSingletons`).
- **Isolating dependencies:**
  - Pure logic (storage format, file lookup, page order) lives in `RockyLogic.kt` and is tested with plain file-name lists, without Android.
  - `WorkStore` is tested with Robolectric's SharedPreferences; the logged-in user is simulated by writing the session value.
  - Auth repository tests use an in-memory SQLite database, so the app's real account DB is not touched.
  - UI tests create a test account before the app starts and clear accounts and Storage before each test. They use the bundled demo files in `assets/demo/`.
- **Not automated:** actual audio playback (`MediaPlayer`) and the Android share sheet. Automated tests only check that the share intent is sent. The rest is in the manual checklist.

#### Test cases

**Unit tests (`app/src/test/`)**

| ID | Target | What is checked |
|---|---|---|
| U1 | `WorkCodec`, `WorkStore.add` / `load` | A saved work comes back with the same title, instruments and date |
| U2 | `WorkCodec.upsert`, `WorkStore.add` | Saving the same id twice keeps one entry and moves it to the top |
| U3 | `WorkCodec.encode` | A title containing a tab or line break does not break the stored format |
| U4 | `WorkCodec.decode`, `WorkStore.load` | Empty or malformed stored data is skipped without crashing |
| U5 | `findAsset` | Finds `band.flac` when `band.mp3` is missing, finds per-instrument audio, and returns `null` when no file matches |
| U6 | `scorePageFiles` | `band-1.png` … `band-10.png` are shown in numeric order (2 before 10); selecting an instrument shows only its pages |
| U7 | `korName`, `mimeOf`, `exportFiles` | Instrument names, MIME types per file extension, and the export list are correct |
| U8 | `workKey`, `WorkStore` | Each logged-in user has a separate Storage |
| A1 | `SignUpValidator` | Email, password, nickname and agreement rules |
| A2 | `PasswordHasher` | Passwords are salted and hashed; wrong or malformed values are rejected |

**UI / integration tests (`app/src/androidTest/`)**

| ID | Flow | What is checked |
|---|---|---|
| I1 | Full flow | (logged in) Home → New → select instruments → "Try demo song" → Processing → Result screen |
| I2 | Instrument selection | "Next" is disabled with nothing selected, and the count "(N selected)" matches the selection |
| I3 | Upload | "Start" is disabled until a file or the demo song is chosen |
| I4 | Save → Storage | After saving on the Result screen, the save button is disabled and the work appears in Storage |
| I5 | Export | "Share" is disabled when no file is checked, and sends a share intent when files are checked |
| I6 | Back navigation | Back returns to the previous screen on every screen, and closes the app from Home |
| A3 | `AuthRepository` with SQLite | Sign-up stores a hashed password and logs in; duplicate email/nickname rejected; login/logout cycle |
| A4 | Sign-up → logout → login (UI) | Errors are shown for an empty form, a wrong password is rejected, login persists after the app is recreated |

**Manual checklist (end of each iteration)**

| ID | Check |
|---|---|
| M1 | The full-band and per-instrument audio plays and stops on the Result screen |
| M2 | Every score page (full band and each instrument) can be scrolled and read |
| M3 | Shared PDF and MIDI files open on another app or device |

#### Test cases planned for later iterations (draft)

**Server API (Iteration 3)** — the exact endpoints will follow the Design Documentation.

| ID | Target | What is checked |
|---|---|---|
| S1 | Upload | MP3/WAV files are accepted; other formats and oversized files are rejected with an error |
| S2 | Job status | A job moves from queued → running → done, or to failed with a reason when the pipeline fails |
| S3 | Results | Score files (PDF, MIDI) are returned only for a finished job and only to its owner |
| S4 | App API client | The app shows progress, results and error screens correctly against a fake server (timeouts, server errors) |

**Pipeline scripts (Iteration 3 or later)** — small MIDI fixtures instead of full songs.

| ID | Target | What is checked |
|---|---|---|
| P1 | `prep_song.classify` | Program numbers map to the right class (0 → piano, 25 → guitar, 33 → bass, channel 9 → drums, others → other) |
| P2 | `prep_song.main_tempo` | With several tempos, the one used longest is chosen |
| P3 | Evaluation metrics | Comparing a MIDI file with itself gives the maximum score; an empty MIDI gives 0 |
| P4 | `prep_song` (integration) | A fixture MIDI produces the expected folder layout (`MIDI/piano.mid`, …) |
| P5 | prep → generation (integration, model mocked) | The output MIDI has exactly one new track of the target instrument and keeps the others |

#### Reproducible commands

Environment: 
Iteration 2: Android Studio bundled JDK 21, Gradle 9.5.0 (wrapper), Android Gradle Plugin 9.3.3, Kotlin 2.2.10, compileSdk 37 / minSdk 34, emulator API 34 or higher; Robolectric 4.16.1 (`@Config(sdk = [34])`), JaCoCo 0.8.14.
Iteration 3 (`iteration-3-demo`): same JDK, Gradle, AGP, Kotlin, compileSdk 37 and JaCoCo; minSdk 26, targetSdk 37, emulator API 33 in CI; Robolectric is not used on this branch.

```bash
# Unit tests + coverage report
./gradlew testDebugUnitTest jacocoTestReport
#   tests:    app/build/reports/tests/testDebugUnitTest/index.html
#   coverage: app/build/reports/jacoco/jacocoTestReport/html/index.html

# UI tests (emulator or device must be running), then the combined coverage report
./gradlew connectedDebugAndroidTest
./gradlew jacocoTestReport
#   tests:    app/build/reports/androidTests/connected/debug/index.html
```


#### Iteration 3 additions to the plan

**Iteration 3 additions:** server API, AI pipeline, pipeline modules and Android end-to-end tests (pytest / Compose UI on CI with a fake pipeline); coverage goals unchanged.

<details>
<summary>Details: frameworks, exclusions and test cases added in Iteration 3</summary>

The plan above is from Iteration 2 and is kept as submitted. The items below add the components that exist from Iteration 3, and record where the plan changed.

**Frameworks**

| Component | Test framework | Mocking / isolation | Coverage |
|---|---|---|---|
| Server API | pytest + FastAPI `TestClient` (httpx) | The pipeline is replaced by a fake runner; Kubernetes calls are replaced by a fake agent | pytest-cov |
| AI pipeline (`ml/pipeline`) | pytest | Model commands are stubbed; small WAV/MIDI fixtures | pytest-cov |
| Pipeline modules (`ml/beat_align`, `ml/guitar_tab`) | pytest | Small MIDI fixtures built in the tests; no model is loaded | pytest-cov |
| Android end-to-end | Compose UI Test on an emulator | The real server code runs in CI with `server/tests/ci_fake_pipeline.py` in place of the GPU pipeline | JaCoCo |

**Coverage goals:** unchanged. Server API 80% line coverage; pipeline and modules count as "pipeline scripts", 70%.

**Exclusions added in Iteration 3**

| File | Why it is excluded |
|---|---|
| `server/agent/rocky_agent.py` | Runs on a team laptop and calls `kubectl` with the user's cluster login. `server/tests/test_agent.py` runs it end to end as a separate process against a fake `kubectl`, so it is tested, but pytest-cov does not record coverage inside that process. It is also checked by the manual checklist (M4) |
| `ml/pipeline/separate_stems.py` | Demucs separation, no longer called by the pipeline since BS-RoFormer replaced it (Iteration 3) |
| `ml/pipeline/bench_transcription.py`, `ml/guitar_tab/verify_gp5.py` | Manual measurement and checking tools, not part of a pipeline run |
| `tests/` folders | Test code itself |

**Planned cases vs what was built**

| Planned (Iteration 2) | Status in Iteration 3 |
|---|---|
| S1 Upload (format and size checks) | Covered by `server/tests` (upload limit raised to 200 MB so whole-song WAV files fit) |
| S2 Job status (queued → running → done / failed) | Covered by `server/tests` (job and progress tests) |
| S3 Results only for a finished job and its owner | Partly covered: `server/tests` check that only a finished job's listed files can be downloaded and that requests need the API key. The server has no per-user accounts yet (accounts are on the device), so "only its owner" is not tested; this stays open for Iteration 4 |
| S4 App API client against a fake server | Covered by the Android unit tests (`app/src/test/.../server`) and the CI end-to-end job |
| P1–P5 `prep_song` (MIDI-GPT input) | Dropped: there is no reference to compare a generated part against, so separate tests for the MIDI-GPT input step would not give a measurable result. Generated parts are judged by musicians in the written interviews (3.1.4). `ml/pipeline/tests` still checks, with the model stubbed, that the pipeline calls MIDI-GPT only when a requested instrument is missing from the original (`test_lineup_routing.py`) |

**Manual checklist (added)**

| ID | Check |
|---|---|
| M4 | With the laptop agent running, a song uploaded from the Galaxy test phone finishes on SGS and its PDF, MIDI and MP3 open in the app |

**Reproducible commands (Iteration 3)**

Server (Python 3.12 in CI; 3.13 also works):

```bash
cd server
pip install -r requirements-dev.txt pytest-cov
pytest -q --cov=rocky_server --cov-report=term
```

Pipeline and modules (Python 3.13; `tuttut` is installed with `--no-deps` because its optional GUI dependency `eel` does not build on Linux; without it the bass end-to-end tests are skipped):

```bash
pip install pytest pytest-cov pretty_midi mir_eval numpy soundfile pyguitarpro
pip install --no-deps tuttut
cd ml/pipeline    && pytest -q --cov=. --cov-report=term && coverage report --omit='tests/*,bench_transcription.py,separate_stems.py'
cd ml/beat_align  && pytest -q --cov=. --cov-report=term && coverage report --omit='tests/*'
cd ml/guitar_tab  && pytest -q --cov=. --cov-report=term && coverage report --omit='tests/*,verify_gp5.py'
```

Android (Iteration 3): the same Gradle commands as above. JaCoCo was added back to `app/build.gradle.kts` (same settings as Iteration 2). In CI, the `build` job uploads the unit report and the `android-e2e` job uploads the merged unit + emulator report (`app/build/reports/jacoco/jacocoTestReport/`) as Actions artifacts.

</details>

#### Iteration 4 additions to the plan

**Iteration 4 additions:** tests for the Iteration 4 code (accounts, bands, ratings, personal mode, rule gates) and manual check M5; goals and exclusions unchanged.

<details>
<summary>Details: tests and manual check added in Iteration 4</summary>

The frameworks, coverage goals and exclusions above are unchanged. Iteration 4 adds the following tests and one manual check.

| Component | New or changed tests | What is checked |
|---|---|---|
| Android unit | `progress.FailureTest` (11), `server.RockyApiTest` (13), `server.ApiJsonTest` (11), `LineupTest` (9), `score.MeasureTest` (11), `band.BandRulesTest` (5), `RatingStoreTest` (2), `progress.ScoreJobsMappingTest` (5), `progress.SmoothProgressTest` (5), `UnrecognizedTest` (5) | Failure messages and when "Retry" is offered (connection problems only); personal/band `mode` sent to the server; lineup rules (one instrument type in personal mode, Guitar 2 needs Guitar 1); bar positions for score following; band size limit; rating state; queued jobs stay at 0% |
| Android emulator | `FirstRunTest`, `server.ServerCleanupTest`, `server.ServerEndToEndTest`, `auth.AuthFlowTest` (sign-up without an instrument) | Terms agreement and onboarding on first launch; deleting a Library entry removes its server files; upload → progress → result against the real server code |
| Server | `test_accounts.py`, `test_ratings.py`, `test_failure_messages.py`, `test_pdf_retry.py`, `test_transpose_scores.py`, `test_agent_recovery.py`, `test_progress.py` | Server accounts, Library and bands (eight-member limit, several instruments per member, profile photos); rating with comment; plain failure messages and `retryable`; automatic PDF retry; key change; agent recovery; `guitars_delivered` in the result |
| AI pipeline | `test_personal_focus.py`, `test_rule_gates.py`, `test_generated_alignment.py`, `test_unified.py` | Personal mode transcribes only what it needs; too short, silent and non-band input is rejected after separation; generated parts land on the beat grid and within the two-hand keyboard limit; no guitar heard + two requested gives one guitar (PR #29) |

| ID | Manual check (added) |
|---|---|
| M5 | On a Galaxy S22 and S23 Ultra, no text or control is cut off on Home, the lineup and personal instrument screens, the onboarding slides and the result screen (NFR-08) |

**Tests added on 2026-11-20 for the new Iteration 4 code** (PR #36, after the first Iteration 4 measurement showed data-and-logic coverage below target; see 2.2):

| Test | Type | What is checked |
|---|---|---|
| `server.MemberApiTest` (6) | JVM, against a small local HTTP server (`testutil/FakeHttp.kt`, JDK `HttpServer`) | API key and login token headers, JSON body, server rejection with message and field, non-JSON errors, photo upload/download, missing photo (404) |
| `auth.ServerAccountsTest` (7) | JVM, same fake server | Sign-up and login sessions, duplicate email or nickname, wrong password, other server errors not hidden, "taken" checks, logout with an unreachable server, user JSON round trip |
| `AudioFormatsTest` (3) | JVM | MP3, WAV, FLAC and OGG accepted in any case; PDF, XLSX, M4A and names without an extension rejected |
| `AudioCheckTest` (5) | Emulator | 35-second WAV accepted; 30- and 10-second WAV reported as too short with their length; a spreadsheet renamed to .mp3, an empty file and a missing file reported as broken |
| `band.ServerBandRepositoryTest` (4) | Emulator, two new accounts on the real server code | Create, join with a lower-case dashed code, share, rename band and score, leave; wrong names and codes; unreachable server; profile, login and profile photo |
| `RatingStoreDeviceTest` (3) | Emulator | Stars clamped to 1–5; unsent ratings kept without a server and marked sent with one; the comment step finishes the rating page |
| `progress.JobNotifierTest` (2) | Emulator | Ready and failure notifications are shown, replace each other for the same song, and are cleared |

Desktop `HttpURLConnection` cannot send PATCH, so the PATCH requests (profile and rename) are tested on the emulator only.

</details>

#### Iteration 5 additions to the plan

**Iteration 5 additions:** the `beat_fix` module and tests for the Iteration 5 code; goals unchanged. Tests added on 2026-12-11 are in 2.2 (final status).

<details>
<summary>Details: clarifications and tests added in Iteration 5</summary>

The frameworks, coverage goals and exclusions above are unchanged, with two clarifications. (1) Android files are counted as UI when they contain a `@Composable` function and as data and logic otherwise; this is the rule the Iteration 4 numbers already follow, written down here because the Iteration 3 file list does not include the screens added later. (2) In `ml/pipeline`, `decoder_logits_feature.py` and `roformer_shared_feature.py` extract features for the alpha guitar-count models and need PyTorch and the models on the GPU; they have no unit tests, so the pipeline is reported both with and without them (2.2).

New pipeline module: `beat_fix` (`experiments/beat-fix/beat_fix.py`, `run_song.py`; PR #58 into `main`), which the pipeline's align stage calls when it is deployed next to `beat_align` (PR #63). Its tests (`experiments/beat-fix/tests`) run the same way as the other modules: `pytest -q --cov=. tests` in its folder.

New or changed tests (number of test functions in brackets):

| Component | New or changed tests | What is checked |
|---|---|---|
| Android unit | `TermsPrivacyTest` (3), `auth.DeleteAccountTest` (3), `auth.EmailCodeTest` (6), `auth.ProfileSyncJsonTest` (2), `progress.OneGuitarOnlyTest` (3), `score.PrintedMeasuresTest` (3), `server.AudioExpiryTest` (6), `server.FrontGateTest` (6), `server.LibrarySyncJsonTest` (2), `server.ServerSettingsTest` (3); extended `RockyApiTest`, `MemberApiTest`, `ServerAccountsTest`, `SmoothProgressTest`, `MeasureTest` | Terms and privacy policy name the new data items, changed terms are asked again; account deletion with password; e-mail codes for sign-up and password reset; profile settings sync; the one-guitar notice when the song has no guitar but the band has two; printed measure boxes on rendered pages; MP3 kept 24 hours, scores kept; HTTPS public entrance (retry after a bounced request, give up after three tries); saved HTTP public address becomes HTTPS |
| Android emulator | `server.LibrarySyncServerTest` (2, new); `FirstRunTest`, `ServerBandRepositoryTest`, `ServerEndToEndTest` updated | Library follows the account and only one phone stays logged in; a song the server does not know stays on the phone |
| Server | `test_abandoned_jobs.py` (6), `test_audio_expiry.py` (6), `test_bug_reports.py` (4), `test_delete_account.py` (4), `test_email_codes.py` (18), `test_experiment_jobs.py` (21), `test_job_owner.py` (8), `test_one_phone_and_library.py` (14), `test_profile_sync.py` (2), `test_telemetry.py` (14); `test_ratings.py` 8 → 11 | Jobs nobody polls are cancelled; MP3 hidden and deleted after a day while scores stay; bug reports; account deletion keeps bands and shared scores; e-mail codes and limits; per-job telemetry (input length, stage times, guitar-count model assignment); job owner; one phone per account and Library on the server; profile sync; app events and request log never break requests |
| AI pipeline | `test_chord_symbols.py` (6), `test_guitar_count_alpha.py` (8), `test_guitar_count_model.py` (3), `test_keyboard_soft_chord.py` (4), `test_measure_positions.py` (8), `test_piano_score.py` (16); `test_unified.py` 15 → 17 | Chord names on TAB; alpha guitar-count assignment survives resume and falls back to the rule on failure; four-score ExtraTrees model; piano and synth labels reach the keyboard arranger; measure boxes and measure times (also with an intro in its own meter); two-hand keyboard score (note caps per hand, one grand staff without clef changes) |
| `ml/guitar_tab` | `test_refine_and_beats.py` (14, new); `test_skyline_tab.py` 26 → 30 | Open-string and far-note fingering fixes; note pieces split on beats in GP5; compound-meter whole-bar notes; lead double-stops over a ringing rhythm chord (PR #64) |
| `beat_fix` | `tests/test_run_song.py` (smoke tests) | `run_song.align_song` finishes for each mix of parts (keyboard, drums, other) |

</details>

### 2.2 Results

**All coverage targets are met (final status, 2026-12-11): Android UI 57.0%, Android data and logic 82.2%, `beat_fix` 78%; server 89%, pipeline 84%, `ml/beat_align` 96% and `ml/guitar_tab` 79% as measured on 2026-12-03. No test failed in either run.** The Iteration 5 run (2026-12-03) is below; the tests added on 2026-12-11 are under *Final status*.

#### Iteration 5

- **Test date:** 2026-12-03 (server, pipeline and modules); Android from the CI run of 2026-12-02 (below)
- **Commands:** as in 2.1. For the pipeline, `ml/beat_align` (from `main`), `ml/guitar_tab` (from `ml/guitar-tab`) and `beat_fix` (`experiments/beat-fix` from `main`) were copied next to `ml/pipeline`, the layout on the SGS volume, so that no test is skipped.
- **Environment:** server, pipeline and module tests in a Linux container (Python 3.13.18, pytest with pytest-cov; `tuttut` installed with `--no-deps`); Android tests on GitHub Actions

| Component | Branch | Commit |
|---|---|---|
| Server | `app/my-band` (after PR #78) | `508a4a0` |
| Android app | `app/my-band` (after PR #78) | latest CI run on the branch, 2026-12-02 23:06 KST: merged unit + emulator JaCoCo report and emulator test results (artifact `android-e2e-reports`) |
| AI pipeline | `ml/unified-pipeline` (after PR #74) | `eeea21e` |
| `ml/beat_align`, `beat_fix` | `main` (after PR #58) | `12795ef` |
| `ml/guitar_tab` | `ml/guitar-tab` (after PR #64) | `b959814` |

**Coverage by component** (line coverage; for Python, statements)

| Component | Target | Iteration 4 | Iteration 5 | Command / Report |
|---|---|---|---|---|
| Android data and logic | 80% | 83.7% | **82.0%** (1861/2269) ✅ | merged JaCoCo report of the CI run above |
| Android UI | 40% | 42.6% | **39.0%** (1479/3796) ❌ | same report |
| Server API (`rocky_server`) | 80% | 88% | **89%** (2099/2348) ✅ | `pytest -q --cov=rocky_server` |
| AI pipeline (`ml/pipeline`) | 70% | 89% | **84%** (2611/3111) ✅; 87% (2611/2985) without the two GPU-only feature extractors | `pytest -q --cov=.`, excluding `tests/`, `bench_transcription.py`, `separate_stems.py`, `measure_gates.py` |
| `ml/beat_align` | 70% | 96% | **96%** (513/536) ✅ | `pytest -q --cov=.` |
| `ml/guitar_tab` | 70% | 82% | **79%** (552/698) ✅; 85% (552/652) without `verify_gp5.py` | `pytest -q --cov=.` |
| `beat_fix` (new) | 70% | – | **15%** (220/1495) ❌ | `pytest -q --cov=.` in `experiments/beat-fix` |

Coverage reports (evidence): the merged unit + emulator JaCoCo report of the CI run on 2026-12-02, and `coverage report` for each Python component on 2026-12-03 (same omit lists as the table).

![Android coverage, Iteration 5](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-03/images/iter5_android_coverage.png)

![Python coverage, Iteration 5](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-03/images/iter5_python_coverage.png)

Files below the target, or new in Iteration 5:

| Component | File | Covered / total statements | Coverage |
|---|---|---|---|
| Android data and logic | `auth/AuthRepository.kt` | 61 / 151 | 40.4% |
| Android data and logic | `auth/ProfileSync.kt` (new: profile sync) | 6 / 37 | 16.2% |
| Android data and logic | `progress/ScoreJobs.kt` | 236 / 349 | 67.6% |
| Android data and logic | `server/ScoreStore.kt` | 65 / 87 | 74.7% |
| Android data and logic | `server/LibrarySync.kt` (new: Library on the server) | 90 / 93 | 96.8% |
| Android data and logic | `server/FrontGate.kt` (new: HTTPS entrance retries) | 12 / 12 | 100% |
| Android UI | `RockyApp.kt` | 265 / 968 | 27.4% |
| Android UI | `band/BandScreens.kt`, `BandStage.kt`, `PersonalPick.kt` | 0 / 693 | 0% |
| Android UI | `BugReportDialog.kt` (new: "Report a problem") | 0 / 65 | 0% |
| Server API | `mailer.py` (new: e-mail codes) | 34 / 62 | 55% |
| Server API | `runners.py` | 138 / 207 | 67% |
| Server API | `transpose_scores.py` | 56 / 92 | 61% |
| Server API | `telemetry.py` (new: app events, request log) | 101 / 105 | 96% |
| AI pipeline | `stem_audio_features.py` (new: guitar-stem audio scores for one alpha model) | 16 / 71 | 23% |
| AI pipeline | `decoder_logits_feature.py`, `roformer_shared_feature.py` (new: GPU-only alpha features) | 0 / 126 | 0% |
| AI pipeline | `transcribe_with_progress.py` | 76 / 113 | 67% |
| AI pipeline | `piano_score.py` (new: two-hand keyboard score) | 345 / 375 | 92% |
| AI pipeline | `keyboard_arrangement/` (new: piano and synth arrangement) | 516 / 598 | 86% |
| `ml/guitar_tab` | `verify_gp5.py` (manual GP5 check script) | 0 / 46 | 0% |
| `ml/guitar_tab` | `full_score.py` | 57 / 78 | 73% |
| `beat_fix` | `beat_fix.py` | 139 / 1388 | 10% |
| `beat_fix` | `run_song.py` | 81 / 107 | 76% |

**Test counts**

| Suite | Iteration 4 | Iteration 5 tests | Passed | Failed | Skipped |
|---|---|---|---|---|---|
| Android unit (`testDebugUnitTest`) | 120 | 165 | 165 | 0 | 0 |
| Android UI and end-to-end (`connectedDebugAndroidTest`, emulator API 33) | 38 | 40 | 40 | 0 | 0 |
| Server API (`server/tests`) | 134 | 241 | 241 | 0 | 0 |
| AI pipeline (`ml/pipeline/tests`) | 57 | 116 | 116 | 0 | 0 |
| `ml/beat_align/tests` | 82 | 82 | 82 | 0 | 0 |
| `ml/guitar_tab/tests` | 84 | 370 | 370 | 0 | 0 |
| `experiments/beat-fix/tests` (new) | – | 5 | 5 | 0 | 0 |

**Known failing or skipped tests:** none in the runs above.

**Where the results fall short and what we will do**
- **`beat_fix` is far below target (15%).** It was written as an experiment and has only smoke tests that run `run_song.align_song` end to end; most rules in `beat_fix.py` (beat repair, bar phase, keyboard note fixes) are not tested one by one. Since PR #63 the pipeline's align stage calls it when it is deployed, so it now needs rule-level unit tests like `ml/beat_align` has.
- **Pipeline 89% → 84%.** Most of the drop comes from the alpha guitar-count feature code: two GPU-only extractors (0%) and `stem_audio_features.py` (23%). The alpha path is checked by `test_guitar_count_alpha.py` with the extractors replaced, and by the GPU smoke run recorded in `GUITAR_COUNT_MODELS.md`.
- **`ml/guitar_tab` 82% → 79%** because `verify_gp5.py`, a check script run by hand, is now counted; without it the module is at 85%.
- **Server:** `mailer.py` (55%) does not test the SMTP connection itself; `runners.py` and `transpose_scores.py` stay below the 80% file level for the reasons given in Iteration 4. The server total (89%) passes.
- **Android UI is below target (39.0%; 42.6% in Iteration 4).** The counted UI grew from 3,149 to 3,796 lines in Iteration 5 while the UI tests did not: the band and lineup screens (`BandScreens.kt`, `BandStage.kt`, `PersonalPick.kt`) are still at 0%, and the new "Report a problem" dialog (`BugReportDialog.kt`) has no test. The lineup and band UI flow test planned since Iteration 3 is still open; it and a test for the dialog are the next tests to add.
- **Android data and logic passes (82.0%) but `ProfileSync.kt` (16.2%) and `AuthRepository.kt` (40.4%) are low.** Profile sync is checked only for its JSON (`ProfileSyncJsonTest`), not for the upload and download.
- **Pipeline and module tests are still not in CI**; they were run by hand as above.

**Final status (2026-12-11).** All targets are met after tests were added on 2026-12-11.

| Component | Before | Final | Target |
|---|---|---|---|
| Android UI | 39.0% | **57.0%** (2276/3991) ✅ | 40% |
| Android data and logic | 82.0% | **82.2%** (2110/2566) ✅ | 80% |
| `beat_fix` | 15% | **78%** (1166/1495) ✅ | 70% |

- **Android (PR #113, reviewed by Chaeyeon Kim).** 15 UI tests for the screens that had none: `BandScreensTest` (8), `LineupScreensTest` (4), `BugReportDialogTest` (3). `BandScreens.kt` 0% → 84.4%, `BandStage.kt` 0% → 99.0%, `PersonalPick.kt` 0% → 100%, `BugReportDialog.kt` 0% → 77.6%. CI on `9fb93e6`: 57 instrumented tests, 0 failed, 0 skipped; merged unit + emulator report, UI = files with a `@Composable` function.
  - *CI fix in the same PR:* since PR #31 (2026-11-21) the CI server had not started (its `ROCKY_MIDI_CMD` lacked `{guitar_count}`), so 8 server tests were skipped. They run again.
  - *Not covered:* the failed send of 'Report a problem' (AC-18-2). Its toast runs on the IO thread in the Compose test and crashes it; testing it would need a change to the dialog, left as is before the release.
- **`beat_fix` (PR #112, reviewed by Jaewook Park).** 36 tests (5 before): each beat and note fix on an input that needs it and one that does not; one run with every option on a synthetic song with three planted Beat This! errors; `--compound-as-4` on a 6/8 and a 4/4 song.
- **Not re-measured:** the server, pipeline and module results above (2026-12-03). Later logic changes came with their own tests (e.g. PR #111: `test_share_job_id.py`, 5 tests).

#### Iteration 4

**Result (2026-11-20):** all targets met: Android data and logic 83.7% (after PR #36), UI 42.6%, server 88%, pipeline 89%, `beat_align` 96%, `guitar_tab` 82%.

<details>
<summary>Details: Iteration 4 measurement (2026-11-20)</summary>

- **Test date:** 2026-11-20
- **Commands:** as listed in "Reproducible commands (Iteration 3)" in 2.1. For the pipeline, `ml/beat_align` and `ml/guitar_tab` were copied next to `ml/pipeline` (the layout on the SGS volume) so that `test_generated_alignment.py` runs instead of being skipped.
- **Environment:** Android tests on GitHub Actions (`ubuntu-latest`, Temurin JDK 21, emulator API 33); server, pipeline and module tests in a Linux container (Python 3.13.18, pytest with pytest-cov)

| Component | Branch (PR) | Commit |
|---|---|---|
| Android app, server | `app/my-band` (after PR #27, the post-UAT changes) | `d3bb35e`; Android tests and coverage from CI run [44695787810](https://github.com/snuhcs-course/swpp-2026-project-team-03/actions/runs/44695787810) (jobs `build`, `server`, `android-e2e` all passed) |
| Android tests added for the new code, FLAC/OGG on screen | `test/iter4-coverage` (PR #36, merged into `app/my-band` on 2026-11-20 as `5a92372`) | `80d15ea` = `d3bb35e` + tests; CI run [44707055255](https://github.com/snuhcs-course/swpp-2026-project-team-03/actions/runs/44707055255) (all jobs passed) |
| AI pipeline | `fix/no-guitar-two-requested` (PR #29 into `ml/unified-pipeline`, open) | `4976bc6` |
| `ml/beat_align`, `ml/guitar_tab` | `main` (PR #3, #7, #18 merged) | `c90dd53` |

**Coverage by component** (line coverage; for Python, statements)

| Component | Target | Iteration 3 | Iteration 4 | Command / Report |
|---|---|---|---|---|
| Android data and logic | 80% | 85.0% | **83.7%** (1502/1795) ✅ — 70.4% (1261/1790) before PR #36 | CI job `android-e2e` of run 44707055255, merged unit + emulator JaCoCo report |
| Android UI | 40% | 45.3% | **42.6%** (1343/3149) ✅ | same report |
| Server API (`rocky_server`) | 80% | 90% | **88%** (1346/1533) ✅ | `pytest -q --cov=rocky_server` |
| AI pipeline (`ml/pipeline`) | 70% | 85% | **89%** (1170/1310) ✅ | `pytest -q --cov=.`, excluding `tests/`, `bench_transcription.py`, `separate_stems.py`, `measure_gates.py` |
| `ml/beat_align` | 70% | 95% | **96%** (511/534) ✅ | `pytest -q --cov=.` |
| `ml/guitar_tab` | 70% | 82% | **82%** (438/535) ✅ | `pytest -q --cov=.` (no change since Iteration 3) |

`measure_gates.py` is added to the pipeline exclusions: like `bench_transcription.py`, it is a measurement tool run by hand on finished runs to choose the rule-gate thresholds, not part of a pipeline run.

Files below the target, or new in Iteration 4 (after PR #36; the value before PR #36 in brackets):

| Component | File | Covered / total lines | Coverage |
|---|---|---|---|
| Android data and logic | `AudioCheck.kt` (new: corrupted / short file check) | 18 / 27 | 66.7% (0%) |
| Android data and logic | `AudioFormats.kt` (new: accepted formats) | 5 / 5 | 100% |
| Android data and logic | `band/ServerBandRepository.kt` (new: bands on the server) | 86 / 87 | 98.9% (0%) |
| Android data and logic | `server/MemberApi.kt` (new: profile photos, account and band requests) | 50 / 51 | 98.0% (2.0%) |
| Android data and logic | `progress/JobNotifier.kt` (new: notifications) | 29 / 30 | 96.7% (20.0%) |
| Android data and logic | `RatingStore.kt` (new: ratings) | 55 / 65 | 84.6% (40.0%) |
| Android data and logic | `auth/AccountService.kt` (new: server accounts) | 50 / 55 | 90.9% (41.8%) |
| Android data and logic | `auth/AuthRepository.kt` | 58 / 88 | 65.9% |
| Android data and logic | `progress/ScoreJobs.kt` | 189 / 284 | 66.5% |
| Android data and logic | `server/ScoreStore.kt` | 60 / 85 | 70.6% |
| Android data and logic | `score/MeasureClock.kt`, `score/MeasureLayout.kt`, `score/ScoreLayout.kt` (new: score following) | 222 / 223 | 99.6% |
| Android UI | `band/BandScreens.kt` | 0 / 421 | 0% |
| Android UI | `BandStage.kt` (new: band lineup screen) | 0 / 190 | 0% |
| Android UI | `PersonalPick.kt` (new: personal instrument screen) | 0 / 88 | 0% |
| Android UI | `RockyApp.kt` | 252 / 896 | 28.1% |
| Android UI | `ResultScreens.kt` | 321 / 591 | 54.3% |
| Android UI | `auth/AuthScreens.kt` | 385 / 437 | 88.1% |
| Server API | `runners.py` | 119 / 194 | 61% |
| Server API | `transpose_scores.py` (new: key change) | 56 / 92 | 61% |
| Server API | `accounts.py` (new: accounts, bands, ratings, photos) | 284 / 296 | 96% |
| AI pipeline | `unified.py` | 495 / 555 | 89% |
| AI pipeline | `rule_gates.py` (new: input rejection) | 167 / 173 | 97% |

**Test counts**

| Suite | Iteration 3 | Iteration 4 tests | Passed | Failed | Skipped |
|---|---|---|---|---|---|
| Android unit (`testDebugUnitTest`) | 58 | 120 (104 before PR #36) | 120 | 0 | 0 |
| Android UI and end-to-end (`connectedDebugAndroidTest`, emulator API 33) | 21 | 38 (24 before PR #36) | 38 | 0 | 0 |
| Server API (`server/tests`) | 42 | 134 | 134 | 0 | 0 |
| AI pipeline (`ml/pipeline/tests`) | 25 | 57 | 57 | 0 | 0 |
| `ml/beat_align/tests` | 72 | 82 | 82 | 0 | 0 |
| `ml/guitar_tab/tests` | 84 | 84 | 84 | 0 | 0 |

**Known failing or skipped tests:** none. Without `ml/beat_align` and `ml/guitar_tab` next to `ml/pipeline`, `test_generated_alignment.py` (2 tests) is skipped by design.

**Manual checks:** M4 was exercised in the in-class UAT on 2026-11-16, where testers processed real songs on SGS from Galaxy phones (Section 4.2). M1 (playback) and M2 (all score pages) were not recorded as separate checks; the UAT sheet did not cover them (see AT5 in 4.2). M3 no longer applies because export was removed. M5 (no cut-off text) found problems on the S22 and S23 Ultra in the UAT; the layouts were fixed in PR #27 and checked again on the team's phones.

**Where the results fall short and what we will do**
- **Android data and logic: below target at first, now 83.7%.** The first Iteration 4 run (`d3bb35e`) gave 70.4%, because code added in Iteration 4 had no tests: the server band repository, member photos, notifications, ratings, server accounts and the file check (about 350 lines at 0–42%). We added 30 tests for exactly these files (16 JVM, 14 emulator; 2.1, PR #36), which brought them to 67–100% and the layer to 83.7%. The lowest remaining files are `AuthRepository.kt` (65.9%) and `ScoreJobs.kt` (66.5%).
- **Android UI passes (42.6%), but the band and lineup screens are untested** (`BandScreens.kt`, `BandStage.kt`, `PersonalPick.kt` at 0%). A UI flow test for choosing a lineup and creating and joining a band, planned in Iteration 3, is still open.
- **Server:** `runners.py` stays at 61% for the reasons given in Iteration 3; `transpose_scores.py` (key change, 61%) lacks tests for its MIDI-only and failure paths. The server total (88%) passes.
- **Pipeline tests are still not in CI** (planned in Iteration 3). PR #29 was checked by running the suite by hand, as above.
- The JaCoCo XML report of CI run 44707055255 is the evidence for the Android numbers; the test reports are that run's `unit-test-reports` and `android-e2e-reports` artifacts.

</details>

#### Iteration 3

**Result (2026-11-06):** all targets met: Android data and logic 85.0%, UI 45.3%, server 90%, pipeline 85%, `beat_align` 95%, `guitar_tab` 82%.

<details>
<summary>Details: Iteration 3 measurement (2026-11-06)</summary>

- **Test date:** 2026-11-06
- **Commands:** as listed in "Reproducible commands (Iteration 3)" in 2.1
- **Environment:** Python tests in a Linux container (Python 3.13.17, pytest 9.2.0, Coverage.py 7.17.2); server tests also on GitHub Actions (Python 3.12); Android tests on GitHub Actions (`ubuntu-latest`, Temurin JDK 21, emulator API 33)

The code is spread over several branches that are not merged into `main` yet (see the Design Documentation), so each component was tested at the commit that is deployed or under review:

| Component | Branch (PR) | Commit |
|---|---|---|
| Android app, server | `iteration-3-demo` (= `app/my-band` after PR #10, plus the JaCoCo setup) | `3de85c3` for the app and server code; Android tests and coverage ran in CI (run #13) on `2829379` (`3de85c3` + JaCoCo setup + README + `DemoDataTest`), the head of `iteration-3-demo` |
| AI pipeline | `perf/pipeline-latency` (PR #11, the code deployed on SGS) | `7381dfb` |
| `ml/beat_align` | `ml/beat-alignment` (PR #3) | `f09a0a9` |
| `ml/guitar_tab` | `ml/guitar-tab` (PR #7) | `bf84fe8` |

**Coverage by component** (line coverage)

| Component | Frameworks | Target | Actual | Date | Command / Report |
|---|---|---|---|---|---|
| Android data and logic | JUnit, Compose UI Test, JaCoCo | 80% | **85.0%** (800/941) ✅ | 11/06 | `./gradlew connectedDebugAndroidTest jacocoTestReport` (CI job `android-e2e`) |
| Android UI | Compose UI Test, JaCoCo | 40% | **45.3%** (903/1994) ✅ | 11/06 | same report |
| Server API (`rocky_server`) | pytest, FastAPI TestClient, pytest-cov | 80% | **90%** (560/622) ✅ | 11/06 | `pytest -q --cov=rocky_server` |
| AI pipeline (`ml/pipeline`) | pytest, pytest-cov | 70% | **85%** (856/1007) ✅ | 11/06 | `pytest -q --cov=.` |
| `ml/beat_align` | pytest, pytest-cov | 70% | **95%** (444/467) ✅ | 11/06 | `pytest -q --cov=.` |
| `ml/guitar_tab` | pytest, pytest-cov | 70% | **82%** (438/535) ✅ | 11/06 | `pytest -q --cov=.` |

| Component | File | Covered / total lines | Coverage |
|---|---|---|---|
| Android data and logic | `auth/SignUpValidator.kt`, `auth/PasswordHasher.kt`, `auth/EmailVerification.kt`, `auth/User.kt` | 89 / 89 | 100% |
| Android data and logic | `auth/AuthRepository.kt` | 58 / 74 | 78.4% |
| Android data and logic | `auth/UserDatabase.kt` | 38 / 55 | 69.1% |
| Android data and logic | `band/Band.kt` | 44 / 44 | 100% |
| Android data and logic | `band/BandDatabase.kt` | 113 / 127 | 89.0% |
| Android data and logic | `band/BandRepository.kt` | 47 / 66 | 71.2% |
| Android data and logic | `progress/JobProgress.kt` | 45 / 46 | 97.8% |
| Android data and logic | `progress/ScoreJobs.kt` | 81 / 106 | 76.4% |
| Android data and logic | `server/ApiModels.kt`, `server/ServerProgress.kt` | 73 / 73 | 100% |
| Android data and logic | `server/RockyApi.kt` | 58 / 62 | 93.5% |
| Android data and logic | `server/ScoreStore.kt` | 50 / 54 | 92.6% |
| Android data and logic | `DemoData.kt` | 104 / 145 | 71.7% |
| Android UI | `auth/AuthScreens.kt` | 414 / 457 | 90.6% |
| Android UI | `ResultScreens.kt` | 232 / 306 | 75.8% |
| Android UI | `CommonUi.kt` | 80 / 97 | 82.5% |
| Android UI | `RockyApp.kt` | 177 / 698 | 25.4% |
| Android UI | `band/BandScreens.kt` | 0 / 436 | 0% |
| Server API | `app.py` | 106 / 117 | 91% |
| Server API | `jobs.py` | 129 / 132 | 98% |
| Server API | `progress.py` | 114 / 116 | 98% |
| Server API | `agent_runner.py` | 90 / 93 | 97% |
| Server API | `lineup.py` | 31 / 33 | 94% |
| Server API | `runners.py` | 90 / 131 | 69% |
| AI pipeline | `unified.py` | 390 / 452 | 86% |
| AI pipeline | `publish_scores.py` | 301 / 362 | 83% |
| AI pipeline | `separate_bs_roformer.py` | 102 / 122 | 84% |
| AI pipeline | `transcribe_with_progress.py` | 63 / 71 | 89% |
| `ml/beat_align` | `align.py` | 388 / 410 | 95% |
| `ml/beat_align` | `drum_sync.py` | 56 / 57 | 98% |
| `ml/guitar_tab` | `skyline_tab.py` | 231 / 297 | 78% |
| `ml/guitar_tab` | `bass_tab.py` | 61 / 62 | 98% |
| `ml/guitar_tab` | `full_score.py` | 57 / 78 | 73% |
| `ml/guitar_tab` | `piano_playable.py` | 89 / 98 | 91% |

**Test counts**

| Suite | Tests | Passed | Failed | Skipped |
|---|---|---|---|---|
| Android unit (`testDebugUnitTest`) | 58 | 58 | 0 | 0 |
| Android UI and end-to-end (`connectedDebugAndroidTest`, emulator API 33) | 21 | 21 | 0 | 0 |
| Server API (`server/tests`) | 42 | 42 | 0 | 0 |
| AI pipeline (`ml/pipeline/tests`) | 25 | 25 | 0 | 0 |
| `ml/beat_align/tests` | 72 | 72 | 0 | 0 |
| `ml/guitar_tab/tests` | 84 | 84 | 0 | 0 |

**Known failing or skipped tests:** none. If `tuttut` is not installed, the bass end-to-end tests in `ml/guitar_tab/tests/test_bass_main.py` are skipped by design (`pytest.importorskip`, reported as 1 skipped), and `bass_tab.py` coverage drops to 44%.

**Where the results fall short and what we will do**
- **Android data and logic** meets the target (85.0%). The lowest files are the error paths of the account and band repositories (`UserDatabase.kt` 69%, `BandRepository.kt` 71%) and sharing to other apps in `DemoData.kt`, which needs the system share sheet; tests for the repository error paths are planned for Iteration 4. The JVM unit tests alone cover 10.3% of the app, because the repositories and databases are tested on the emulator (Robolectric is not used on this branch); the targets are judged on the merged report, as in Iteration 2.
- **Android UI: `band/BandScreens.kt` is 0%.** My Band was added in Iteration 3 without a UI test; its repository logic is tested (`LocalBandRepositoryTest`, 6 tests). A UI flow test for creating and joining a band is planned for Iteration 4. Coverage of `RockyApp.kt` fell from 92.9% (Iteration 2) to 25.4% because the app grew (new tabs, background jobs, server settings) while the UI flows tested are mainly sign-up, the server end-to-end flow and export.
- `runners.py` (69%) is below the 80% target on its own, though the server total passes. The uncovered lines are the subprocess runner (exercised by the CI end-to-end job, not by pytest), the audio-to-WAV conversion, the Kubernetes client setup and the runner factory. We will add unit tests for the conversion and the factory in Iteration 4.
- `ml/pipeline` and the modules are not in CI yet. In Iteration 4 we will add a CI job for them, so they run on every push like the server tests.
- `full_score.py` (73%) and `skyline_tab.py` (78%): most uncovered lines are the command-line entry points (`main`/`cli`); the merge, split and TAB logic is covered.

**Evidence**

*Server tests and coverage*

![Server tests](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-03/images/iter3_server_tests.png)

*Pipeline and module tests and coverage*

![Pipeline tests](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-03/images/iter3_ml_tests.png)

*Android tests and JaCoCo coverage*

*Unit test report (`testDebugUnitTest`, CI)*

![Android unit tests](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-03/images/iter3_android_unit.png)

*Emulator test report (`connectedDebugAndroidTest`, CI)*

![Android UI tests](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-03/images/iter3_android_ui.png)

*JaCoCo coverage report (unit + emulator merged)*

![Android coverage](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-03/images/iter3_android_coverage.png)

</details>

#### Iteration 2

**Result (2026-10-22):** Android only; data and logic 92.1%, UI 93.5%; all 53 tests passed.

<details>
<summary>Details: Iteration 2 measurement (2026-10-22)</summary>

- **Test date:** 2026-10-22
- **Commit:** `6e3fc87` (branch `feature/android-tests`, PR [#5](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/5) into `iteration-2-demo`)
- **Commands:** as listed in 2.1
- **Environment:** unit tests on the local machine and on GitHub Actions (`ubuntu-latest`, Temurin JDK 21); UI tests on the Android Emulator (Medium Phone, API 36) from Android Studio

**Coverage by layer** (JaCoCo line coverage, unit + UI tests combined)

| Component | Frameworks | Target | Actual | Date | Command / Report |
|---|---|---|---|---|---|
| Data and logic | JUnit, Robolectric, JaCoCo | 80% | **92.1%** (232/252 lines) ✅ | 10/22 | `./gradlew testDebugUnitTest jacocoTestReport` |
| UI | Compose UI Test, Espresso-Intents, JaCoCo | 40% | **93.5%** (650/695 lines) ✅ | 10/22 | `./gradlew connectedDebugAndroidTest jacocoTestReport` |

| Layer | File | Covered / total lines | Coverage |
|---|---|---|---|
| Data and logic | `RockyLogic.kt` | 37 / 37 | 100% |
| Data and logic | `DemoData.kt` (`WorkStore`, `Assets`, sharing) | 31 / 42 | 73.8% |
| Data and logic | `auth/SignUpValidator.kt` | 40 / 40 | 100% |
| Data and logic | `auth/PasswordHasher.kt` | 17 / 17 | 100% |
| Data and logic | `auth/AuthRepository.kt` | 51 / 56 | 91.1% |
| Data and logic | `auth/UserDatabase.kt` | 38 / 42 | 90.5% |
| Data and logic | `auth/User.kt` | 18 / 18 | 100% |
| UI | `RockyApp.kt` | 394 / 424 | 92.9% |
| UI | `auth/AuthScreens.kt` | 256 / 271 | 94.5% |
| **Total** | | **882 / 947** | **93.1%** |

**Test counts**

| Suite | Tests | Passed | Failed | Skipped |
|---|---|---|---|---|
| Android unit (`testDebugUnitTest`) | 41 | 41 | 0 | 0 |
| Android UI (`connectedDebugAndroidTest`) | 12 | 12 | 0 | 0 |

| Manual check | Result | Notes |
|---|---|---|
| M1 | Pass | |
| M2 | Pass | |
| M3 | Pass | Checked with Quick Share |

**Known failing or skipped tests:** None.

**Why coverage is high, and what changes next:** the Iteration 2 app is a small demo. It has no network code and no backend: processing is a timed animation and results are bundled files, so a few UI flows reach almost every line. Uncovered lines are `displayName()` (reading a file picked in the system file picker), playback error branches, and database error paths. In Iteration 3 the app will call the server API (upload, job status, results). That code adds network and error handling that the current tests do not reach, so we expect coverage to drop. We will test the API client with a fake server and add tests for upload and error screens, keeping the same 80% / 40% targets.

**Evidence** (the local unit run took 21 minutes only because Robolectric downloaded the Android runtime on its first run; later runs take seconds)

*Unit test report (`testDebugUnitTest`)*

![Android unit tests](https://raw.githubusercontent.com/kite7104/rocky-team03-fork/feature/android-tests/docs/images/iter2_android_unit.png)

*UI test report (`connectedDebugAndroidTest`)*

![Android UI tests](https://raw.githubusercontent.com/kite7104/rocky-team03-fork/feature/android-tests/docs/images/iter2_android_ui.png)

*JaCoCo coverage report (unit + UI combined)*

![Android coverage](https://raw.githubusercontent.com/kite7104/rocky-team03-fork/feature/android-tests/docs/images/iter2_android_coverage.png)


---

</details>

## 3. AI Module Testing

> The evaluation set and thresholds were committed on 2026-11-03 (`f564d99`, branch `ml/eval-set`), before any of the runs below. Four-instrument thresholds T1'–T3' were added the same day before the results were examined (`ee752de`). The full plan, with the reason for each threshold and the exact settings, is in [`eval/README.md`](https://github.com/snuhcs-course/swpp-2026-project-team-03/blob/ml/eval-set/eval/README.md). Summary of the outcome: **all thresholds pass. T1–T3 and T1'–T3' passed in Iteration 3; T4–T6 were run on the Iteration 4 pipeline and pass (3.2).** The written interviews are complete (3.2). The Iteration 5 evaluations had no thresholds declared beforehand and are reported as exploratory, each with the decision it led to (3.2, Iteration 5).

### 3.1 Plan

**Accuracy is checked against reference MIDI on real band recordings (RWC), and valid output, time and playability on 14 band songs (`band14`), with thresholds T1–T6 committed on 2026-11-03 before any run. Written interviews with band players add a qualitative check without a pass threshold.**

The Iteration 2 draft (Slakh tracks, F1 thresholds "TBD") is replaced by the plan below. Slakh is rendered from MIDI with virtual instruments, so we used real band recordings with aligned reference MIDI (RWC) instead, and the pipeline changed from one transcription of the whole mix to separation followed by per-stem transcription. The draft's human rating of generated parts is replaced by the written interviews in 3.1.4.

#### 3.1.1 Frozen evaluation set

Path: [`eval/eval_set.csv`](https://github.com/snuhcs-course/swpp-2026-project-team-03/blob/ml/eval-set/eval/eval_set.csv) (129 cases). Cases may be added but not removed or edited; additions are listed at the end of `eval/README.md`.

| Subset | Cases | Module | Input | Reference |
|---|---|---|---|---|
| `rwc_band12` | 12 | separation + transcription | RWC 2.0 original mixes (Zenodo record 18656623): RWC_P009, P035, P036, P045, P047, P051, P063, P065, P067, P068, P070, P095 (4/4, live guitar, bass and drums) | RWC aligned MIDI annotations (`rwc-music/rwc-annotations`, commit `0a1a6c3`) |
| `rwc` | 103 | transcription | the other RWC-P and RWC-R songs | same |
| `band14` | 14 | whole pipeline, playability | 14 commercial band songs (audio on the team SGS volume, not committed for copyright reasons) | none: validity, time and playability checks |

#### 3.1.2 Ground truth and assertion method

| Module | Ground truth | Assertion per case |
|---|---|---|
| Separation + transcription (`rwc_band12`, `rwc`) | RWC aligned MIDI, made by the RWC authors | Note F1 with `mir_eval` one-to-one matching (MuScriptor paper, Section 3.3): onset within 50 ms, offset within max(50 ms, 0.2 × note length), frames 62.5 ms; Multi F1 also requires the instrument group (MT3_FULL_PLUS); per-family onset F1 for keyboard, guitar, bass and drums |
| Whole pipeline (`band14`) | none (expected behavior only) | All output files exist and load (aligned MIDI, full-score MIDI, GP5, PDF); GPU-stage time per song from the stage logs; playability counted by rule (below) |
| Playability (`band14`) | rules in our TAB code | Guitar/bass: one note per string, no more notes than strings, fretted notes within 4 frets, frets 0–20 (`eval/t6_tab.py`). Keyboard: at most 5 notes within 14 semitones per hand, two hands (`ml/guitar_tab/piano_playable.py`) |
| Generated parts (MIDI-GPT) | no ground truth | Written interviews with band musicians (3.1.4), qualitative |

**Why four-instrument scores (T1'–T3') were added.** A one-song smoke test (RWC_P035) showed that the RWC reference contains every part of the song, including the vocal melody, strings, brass and synths, while our pipeline transcribes only the drums, bass, guitar and piano stems. Listing the 12 references (`eval/rwc_separation/ref_tracks.py`) found 4–36% of the notes per song (14% overall) outside those four families. The original scores therefore count parts the pipeline never tries to transcribe as missed notes, while the no-separation baseline can still get credit for them. T1'–T3' score the same outputs after dropping those parts from the reference and the estimate (`eval/rwc_separation/rescore4.py`). Two tracks needed a manual decision, recorded in the README: RWC_P047 `MELODY` (GM 22) is the vocal line and is dropped; RWC_P063 `E.PIANO` (GM 99) is a keyboard part and is kept.

#### 3.1.3 Thresholds (declared before the runs)

| ID | Cases | Metric | Pass if |
|---|---|---|---|
| T1 | rwc_band12 | Multi F1, mean over songs | pipeline with the adopted separator > no separation (MuScriptor on the mix) |
| T2 | rwc_band12 | Multi F1, mean over songs | BS-RoFormer SW 6-stem ≥ Demucs htdemucs_6s |
| T3 | rwc_band12 | keyboard onset F1, mean over songs with keyboard notes in the reference | BS-RoFormer > Demucs |
| T1' | rwc_band12 | Multi F1 on the four instruments | as T1 |
| T2' | rwc_band12 | Multi F1 on the four instruments | as T2 |
| T3' | rwc_band12 | keyboard onset F1 on the four instruments | as T3 |
| T4 | band14 | valid output (aligned MIDI, full-score MIDI, GP5, PDF) | 100% of songs |
| T5 | band14 | GPU-stage processing time for a 3-minute song | ≤ 10 minutes (from our user survey) |
| T6 | band14 | onsets one player cannot play, notes outside the instrument range (guitar, bass, keyboard) | 0 |

`rwc` (103 songs) is reported as a transcription baseline without a threshold (results in 3.2, "Transcription baseline on all 115 RWC songs").

#### 3.1.4 Human evaluation: written interviews (qualitative, no pass threshold)

Objective ground truth for "is this score usable in rehearsal" and for generated parts does not exist, so we collect musicians' judgments.

- **Purpose:** find which aspect of the scores needs work first (pitch, rhythm and timing, separation between instruments, fingering and playability, readability, fit of generated parts).
- **Participants:** 12 band-club musicians, one per song and instrument: 3 songs (DAY6 "한 페이지가 될 수 있게", Guns N' Roses "Sweet Child O' Mine", 적재 "우연을 믿어요") × 4 instruments (guitar, keyboard, bass, drums). The keyboard part of "Sweet Child O' Mine" is generated (the original has no keyboard); the other 11 parts are transcribed.
- **Materials sent to each participant (5 files):** the interview form (21 questions, Korean), the score of their own instrument (PDF), the full score (PDF), the MIDI audio of all instruments, and the original audio.
- **Pipeline version of the materials:** made on 2026-10-29 for this study with the earlier pipeline: Demucs 6-stem separation → MuScriptor per stem → Beat This! on the no-vocals audio → beat alignment with drum-based correction → guitar: one/two-guitar decision, skyline split, tuttut TAB → bass: tuttut TAB → merge into one full score → MIDI-GPT for the missing keyboard. The branches were not merged at the time, so no single commit corresponds to these files. The current pipeline (BS-RoFormer separation, keyboard playability, lineup input) differs.
- **What is recorded:** answers per question with bar numbers or MIDI time positions; usability rating (Q10, 1 = unusable to 5 = usable as is); estimated editing time (Q18); first thing to improve (Q19).
- **Validity rule:** an answer is analyzed only if the participant played the score on their instrument (Section 4 of the form). Answers given without playing are excluded and the part is re-sent to another musician.
- **Schedule:** sent in Iteration 3; answers due 2026-11-08.

#### 3.1.5 Test settings and commands

- **Transcription:** MuScriptor large (`muscriptor==0.4.0`, local weights), `use_sampling=False`, `temperature=1.0`, `cfg_coef=1.0`, `beam_size=1`, `prelude_forcing=True`, no tempo detection. Separated runs give the app pipeline's stem instrument hints (`ml/pipeline/unified.py`); the no-separation baseline gives none.
- **Separation:** Demucs `htdemucs_6s` (shifts=1, split, overlap 0.25); BS-RoFormer SW 6-stem (`bs-roformer-infer==0.1.5`, model `roformer-model-bs-roformer-sw-by-jarredou`).
- **Scoring:** before beat alignment, because alignment moves notes onto a 16th-note grid and a performance-time reference counts that as timing error.
- **Hardware:** SGS, NVIDIA A100 40 GB (node `ford`), second team workspace.

```bash
bash eval/rwc_separation/setup_env.sh                               # once: /data/envs/{sep,mus}
/data/envs/mus/bin/python eval/rwc_separation/eval_sep.py eval/rwc_separation/songs12.txt
/data/envs/mus/bin/python eval/rwc_separation/rescore4.py eval/rwc_separation/songs12.txt
# -> /data/rwc/results/summary.csv (T1-T3), /data/rwc/results/summary4.csv (T1'-T3')
python eval/t6_tab.py RESULTS_DIR                                   # T6 for guitar and bass
```

### 3.2 Results

**All thresholds pass (T1–T3 and T1'–T3' in Iteration 3, T4–T6 in Iteration 4).** Iteration 5 evaluations are exploratory: on RWC-P (89 songs) the final pipeline beats MuScriptor alone on keyboard (onset F1 0.161 → 0.477) and guitar (0.287 → 0.360), with bass and downbeat F slightly lower. Round 2 interviews on the final pipeline: all 7 answers 4.5–5. Pipeline results run Iteration 3 → 5; the interviews follow, newest first.

#### Iteration 3

- **Test date:** 2026-11-03 (RWC runs), commit `ee752de` (`ml/eval-set`; scripts identical to the thresholds commit `f564d99` plus `rescore4.py`)
- **Cases run:** `rwc_band12` (12 songs × 3 methods = 36 results). Two Demucs songs (P065, P067) first failed because the download from Zenodo failed; they were re-run with the same settings after the audio was cached.

| ID | No separation | Demucs | BS-RoFormer | Threshold | Result |
|---|---|---|---|---|---|
| T1 Multi F1 | 0.227 | – | **0.289** | BS-RoFormer > no separation | ✅ Pass (11/12 songs) |
| T2 Multi F1 | – | 0.233 | **0.289** | BS-RoFormer ≥ Demucs | ✅ Pass (12/12 songs) |
| T3 keyboard onset F1 (9 songs) | 0.151 | 0.270 | **0.568** | BS-RoFormer > Demucs | ✅ Pass (8/9 songs) |
| T1' Multi F1, four instruments | 0.258 | – | **0.327** | BS-RoFormer > no separation | ✅ Pass (12/12 songs) |
| T2' Multi F1, four instruments | – | 0.253 | **0.327** | BS-RoFormer ≥ Demucs | ✅ Pass (12/12 songs) |
| T3' keyboard onset F1, four instruments (10 songs) | 0.136 | 0.244 | **0.613** | BS-RoFormer > Demucs | ✅ Pass (9/10 songs) |
| T4–T6 | | | | | Not run in Iteration 3; results in "Iteration 4" below |

Other numbers from the same runs (no threshold): instrument-agnostic onset F1 was 0.512 (no separation), 0.444 (Demucs) and 0.500 (BS-RoFormer), and 0.535 / 0.461 / 0.557 on the four instruments. Mean time per song on the A100: separation 13 s (Demucs) vs 21 s (BS-RoFormer), transcription of four stems 359 s vs 262 s.

**Failure analysis**
- **T1, RWC_P063** (the one song where BS-RoFormer did not beat no separation: 0.251 vs 0.266). This song has the largest share of reference notes outside the four instruments (36%), and its electric-piano track is labeled GM 99, outside the keyboard program range. With the four-instrument scoring (T1') it passes, 0.388 vs 0.310.
- **T3 / T3', RWC_P036:** keyboard onset F1 is 0 for all three methods. The keyboard part is an organ (GM 18). Not yet investigated whether the organ ends up in another stem or is transcribed under another instrument; checked in Iteration 4.
- **No separation scores near 0 keyboard F1 (≤ 0.02) on 7 of 9 songs.** MuScriptor on the full mix rarely labels notes as keyboard, which is the problem that led us to per-stem transcription.
- **What changed as a result:** the pipeline's separator was switched from Demucs to BS-RoFormer SW 6-stem (team decision 2026-11-02, confirmed by these results), and the four-instrument scores are reported next to the declared ones from now on.

#### Iteration 4

T4–T6 were run on the 14 songs of `band14` with the Iteration 4 pipeline deployed on SGS, with the settings and commands in 3.1.5 (`eval/t6_tab.py` for guitar and bass, `ml/guitar_tab/piano_playable.py` rules for keyboard).

| ID | Cases | Threshold | Result |
|---|---|---|---|
| T4 valid output | band14 (14 songs) | aligned MIDI, full-score MIDI, GP5 and PDF exist and load for 100% of songs | ✅ Pass (14 / 14) |
| T5 processing time | band14, 3-minute song | GPU stage ≤ 10 minutes | ✅ Pass |
| T6 playability | band14, guitar, bass and keyboard parts | 0 onsets one player cannot play, 0 notes outside the instrument range | ✅ Pass (0) |

**What T4–T6 do not show.** They check that the files are complete, fast enough and playable, not that the notes are the right ones. Accuracy against a reference is measured by T1–T3 on RWC, and usefulness for rehearsal by the written interviews.

#### Additional measurements (no threshold)

**Separation, 14 band songs (`band14`), 2026-11-01/02.** No reference exists for these songs, so we compared indirect signs of separation quality. "Reproducibility" is the share of notes that are identical when the same song is processed twice.

| Measure | Demucs | BS-RoFormer |
|---|---|---|
| Reproducibility, 5 songs run twice: piano | 34.5–47.1% (4 songs with piano) | 100% |
| Reproducibility: drums / bass / guitar | 87.0–95.5% / 69.6–98.9% / 62.7–81.3% | 100% / 100% / 100% |
| Piano notes on off-beat 16ths, median over 12 songs with piano | 29.8% | 14.0% |
| Piano onsets that coincide with a guitar onset, median | 54.5% | 63.5% |
| Separation time per song, median (team SGS workspace) | 47 s | 101 s |
| Whole GPU stage per song, median | 457 s | 478 s |

**Stem-parallel transcription, `band14`, 2026-11-03** (A100 40 GB, `stem_parallel.py`, not committed). The four stems were transcribed one after another (the pipeline before PR #11; the deployed PR #11 uses two worker processes), by four threads sharing one model, and by two or three worker processes. Model loading (≤ 5 s) is excluded.

| Mode | Total time vs one after another | Time / song length | Peak GPU memory | Notes different from sequential |
|---|---|---|---|---|
| One after another | 1.00 (4,040 s for 14 songs) | 1.16 | 10.9 GB | – |
| 4 threads, 1 model | 0.94 | 1.10 | 13.8 GB | 0 |
| 2 processes | 0.91 | 1.05 | 22.4 GB | 0 |
| 3 processes | 0.89 | 1.04 | 33.3 GB | 0 |

The gain is small because one MuScriptor model already keeps the GPU busy (our reading; GPU utilization was not logged). PR #11 measured the pipeline's own two-worker mode on one song (Immigrant Song) and found 200.5 s → 160.8 s; that measurement includes per-process start-up, and it starts the longest stems (guitar, bass) first. Both runs found byte-identical or note-identical output.

**Transcription baseline on all 115 RWC songs (`rwc` + `rwc_band12`), 2026-10-27/28.** The team ran this before the thresholds were declared (2026-11-03), so it is reported as a reference baseline, not against a threshold. It also covers the `rwc` subset (103 songs), which has no threshold (3.1.3).

- **Setup:** RWC 2.0 original mixes (100 RWC-P + 15 RWC-R songs), the same RWC aligned MIDI references as above; MuScriptor large, `muscriptor==0.4.0`, `cfg_coef=1`, no separation, no instrument hints; one Kubernetes Job on the team SGS workspace (A100), `rocky-rwc-115-eval`. Scoring as in 3.1.2 (`mir_eval`, MuScriptor paper Section 3.3), on all reference parts (not the four-instrument scoring).
- **Two variants:** MuScriptor output as it is, and the same MIDI after beat alignment (`ml/beat_align` at commit `dd86fe8`, Beat This! `final0`, `dbn=False`).
- **Completion:** 115/115 songs for both variants, no failures. Drum F1 is averaged over the 107 songs that have drums in the reference or the output.

| Set | Variant | Onset F1 | Frame F1 | Offset F1 | Drums F1 | Multi F1 |
|---|---|---|---|---|---|---|
| All 115 songs | MuScriptor | **0.435** | **0.633** | **0.200** | **0.416** | **0.190** |
| All 115 songs | + beat alignment | 0.114 | 0.416 | 0.043 | 0.145 | 0.053 |
| RWC-P (100) | MuScriptor | 0.433 | 0.628 | 0.197 | 0.419 | 0.197 |
| RWC-R (15) | MuScriptor | 0.448 | 0.667 | 0.215 | 0.395 | 0.147 |
| `rwc` subset (103) | MuScriptor | 0.426 | 0.630 | 0.193 | – | 0.186 |
| `rwc_band12` (12) | MuScriptor | 0.512 | | | | 0.227 |

Values are means over songs (macro). Pooled (micro) values are within 0.02 of these, e.g. onset 0.422 and Multi 0.183 on all 115 songs; both are in `summary.csv`.

What we take from it:
- **It agrees with the Iteration 3 run.** On the 12 songs of `rwc_band12`, this run gives Multi F1 0.227 and onset F1 0.512 without separation, the same as the "No separation" column of T1 measured a week later in a separate run. The results are reproducible across runs.
- **The 12 band songs score higher than the rest of RWC on onset F1 (0.512 vs 0.426), but Multi F1 is low on both (0.227 vs 0.186).** Without separation, MuScriptor finds many notes but often assigns them to the wrong instrument, which is what separation addresses (T1–T3).
- **Beat alignment lowers every score (onset 0.435 → 0.114).** This does not mean the aligned score is worse to play from. Beat alignment rewrites note times onto a grid with one tempo per song (the median beat interval), while the RWC reference is in audio time; any tempo change or drift moves notes outside the 50 ms window. For this reason the thresholds in 3.1.3 are scored before beat alignment, and beat alignment is checked by its own unit tests (2.2) and by the written interviews.

#### Iteration 5

No thresholds were declared before the Iteration 5 evaluations, so they are reported as exploratory, with the decision each one led to.

The full T1–T6 evaluation on band14 was not re-run in Iteration 5 (latest: Iteration 4). The beta and the final release run pipeline `354f26c` (deployed on gpu22 on 2026-12-06).

<details>
<summary>Deployment history on gpu22</summary>

As of 2026-12-04, the pipeline deployed on gpu22 (`/data/pipeline`) is `eeea21e` (PR #74, 2026-11-30), checked by comparing the MD5 of `unified.py`, `publish_scores.py` and `piano_score.py` with the repository; the later merges #75, #80, #82 and #83 are not deployed yet. **Update (2026-12-11):** the deployment log on gpu22 (`/data/pipeline/DEPLOYED_COMMITS.txt`) records `7f71cef` on 2026-12-04 (PRs #75, #80, #82, #83), `05e56cd` on 12-05 (PRs #94, #96: chord names on the top staff of the band score, fewer crowded chord names), `5377605` on 12-05 (PRs #100, #102: one clef per guitar and bass staff, harmony for the generated piano) and `354f26c` on 12-06 (PR #110: generated parts rest in bars where the band is quiet). The beta and the final release run `354f26c`; on 2026-12-11 the MD5 of `unified.py`, `publish_scores.py` and `piano_score.py` on gpu22 matched `origin/ml/unified-pipeline` at that commit.

</details>

| Evaluation | Result | Decision | Date | Code in the repository (merge commit) |
|---|---|---|---|---|
| MuScriptor batch size and prelude | Batch size does not change scores; prelude off is faster but guitar F1 is slightly lower | Kept the current setting | 2026-11-23 | Not merged (the current setting was kept); run script `/data/rwc-eval/batch-exp/rwc_batch_exp.py` on the gpu05 volume |
| Live-audio crowd removal | Original audio better in 5 of 8 judged windows | No live-audio preprocessing | 2026-11-19 – 11-22 | `6dca36d` (PR #45, `ml/eval/live_crowd_eval/`); pipeline versions per run in the report, 2.6 |
| Beat and bar correction | Downbeat agreement 79% → 92% (24 songs), 85% → 96% (11); none worse | Adopted | 2026-11-26 – 11-29 | `12795ef` (PR #58, `main`), `4ced8ce` (PR #63, pipeline) |
| tuttut 0.0.6 → 0.0.7 | 6× faster (68 → 11.5 s), fewer large hand moves (38 → 33) | 0.0.7 adopted (PR #17) | 2026-11-12 | `640e843` (PR #17) |
| Keyboard arrangement | Riffs kept better (e.g. 680 → 747 of 770 notes); preferred by listening | Adopted | 2026-11-24 – 12-03 | `323a44a` (PR #65); follow-up `21de438` (PR #83) |
| Two-hand keyboard score | Readability penalty 5.36 → 1.08 (7 songs), 8.37 → 1.54 (24 files); rhythm kept ≥ 97.6% | Adopted | 2026-11-27 | `17b1ecb` (PR #56), `eeea21e` (PR #74); record `5b49b28` (PR #81) |
| Guitar-count models | 1 alpha rating: models could not be compared | ExtraTrees as default | 2026-11-20 – 12-02 | `6605170` (PR #30); default `f27c331` (PR #75), `9541353` (PR #76) |
| Chord names | Chords on all 47 TAB parts (25 before), 96% of piano chords written; names not checked against references | Adopted | 2026-12-02 | `77e6b85` (PR #46), `f83ebd7` (PR #80) |
| Rests in the band scores | Guitar/bass voice splits 155 → 0, rests 1,202 → 789; drum rests 1,429 → 359 | Adopted | 2026-12-03 | `5ec2f94` (PR #82); record `7f71cef` (PR #87) |
| Final pipeline end to end on RWC-P (89 songs) | Keyboard onset F1 0.161 → 0.477, guitar 0.287 → 0.360; bass and downbeat slightly lower | No change | 2026-12-05 – 12-06 | Pipeline `7f71cef` (PR #87); scripts and logs in [`ml/eval/rwc_iter5`](https://github.com/snuhcs-course/swpp-2026-project-team-03/tree/main/ml/eval/rwc_iter5) |
| GPU use per pipeline stage (F6) | MuScriptor 60–86% of the time; 5.1–7.9 min per 3-min song | No change | 2026-12-11 | Pipeline `354f26c` (PR #110, release); script in [`ml/eval/f6_gpu`](https://github.com/snuhcs-course/swpp-2026-project-team-03/tree/main/ml/eval/f6_gpu) |


<details>
<summary>MuScriptor batch size and prelude, rwc_band12, 2026-11-23</summary>

**MuScriptor batch size and prelude, `rwc_band12`, 2026-11-23**

- **Question:** can MuScriptor transcribe faster by decoding several chunks at once (batch) without losing accuracy? Batching works only with `prelude_forcing` off, so the test also measures the effect of turning prelude off.
- **Criterion (team):** bass and guitar F1 must not be lower than with the current setting.
- **Setup:** the 12 songs of `rwc_band12`. Each song was separated once with the app's BS-RoFormer script; the drums, bass, guitar and piano stems were transcribed under each condition with the app's instrument hints, the four MIDI files merged and scored as in 3.1.2 (before beat alignment), plus onset F1 per instrument (50 ms). gpu05 (A100 80 GB, one GPU), 4 CPU / 16Gi, MuScriptor 0.4.0 large, model loaded once. Transcription time is the sum of the four stems run one after another (the app runs two worker processes).

| Condition | `batch_size` | `prelude_forcing` | Multi F1 | Onset F1 | Bass onset | Guitar onset | Keyboard onset (11 songs) | Drums | Transcription time per song |
|---|---|---|---|---|---|---|---|---|---|
| Current setting | 1 | on | 0.279 | 0.485 | 0.592 | 0.447 | 0.455 | 0.579 | 312 s |
| A | 1 | off | 0.291 | 0.504 | 0.650 | 0.442 | 0.471 | 0.579 | 288 s |
| B | 2 | off | 0.291 | 0.504 | 0.650 | 0.442 | 0.471 | 0.579 | 177 s |
| C | 4 | off | 0.291 | 0.504 | 0.650 | 0.442 | 0.471 | 0.579 | 108 s |

Means over songs. The keyboard mean leaves out RWC_P095, which has no keyboard in the reference.

- **Batch size does not change the scores** (A, B and C agree to three decimals); only turning prelude off does. With prelude off, batch 4 cuts transcription time by 65%.
- **The bass gain comes from one song.** On RWC_P065 the current setting produced 3,414 bass notes against 208 in the reference, mostly short repeated notes in the last part of the song where the bass is almost silent (F1 0.102); with C it produced 271 notes (F1 0.818). Without this song the mean bass change is about −0.002 (6 songs up, 5 down, including −0.120 on RWC_P047 and −0.096 on RWC_P095).
- **Guitar is slightly lower:** −0.006 on average, lower on 8 of 12 songs (median −0.003, largest −0.028). A sign test gives p = 0.39, so 12 songs cannot show a real difference, but the criterion is not met. On RWC_P095, prelude off cut short repeated guitar notes from 1,032 to 284 but also cut correctly transcribed notes from 1,239 to 975 (recall 0.355 → 0.279).
- **Decision (team meeting, 2026-11-25):** keep the current setting (batch 1, prelude on). Guitar misses the criterion, and the team treats missing notes as worse than wrong notes (users can delete a wrong note more easily than they can add a missing one).
- **Limits:** RWC had been used once before (3.2, Iteration 3), so these songs are no longer an independent test set; scores are before beat alignment. Results are on the gpu05 volume (`/data/rwc-eval/batch-exp/`).

</details>

<details>
<summary>Live-audio crowd removal, 84 recordings, 2026-11-19 – 11-22</summary>

**Live-audio crowd removal, 84 recordings, 2026-11-19 – 11-22**

Full report: [Live-Audio Preprocessing (Crowd Removal) — AI Module Evaluation](Live-Audio-Preprocessing-Evaluation); evaluation set, scripts and results in `ml/eval/live_crowd_eval/` (PR #45).

- **Question:** does removing crowd noise (Mel-Band RoFormer Crowd) before the pipeline improve transcription of live recordings?
- **Set:** 20 live recordings, 10 studio versions of the same songs, 8 live versions of songs in the team's song set, 27 studio songs and 19 non-band inputs. No note-level reference exists for live audio, so we used note agreement between conditions, a blind listening test by the four team members, comparison with studio originals where available, and a listening check of removed notes.
- **Results:** the original audio was better in 5 of 8 judged windows and crowd-removed audio in 2 (both guitar); in one window the crowd-removed input produced 480 bass notes, none of them in the reference. Removing only the notes in crowd-only seconds removed real playing in about half of the checked cases (38 of 76 removed notes), and only about 0.08% of all notes start in crowd-only seconds. The pipeline gave identical output for identical input (5 songs run twice).
- **Decision:** keep the current pipeline; no live-audio preprocessing.

</details>

<details>
<summary>Beat and bar correction (beat_fix), 2026-11-26 – 11-29</summary>

**Beat and bar correction (`beat_fix`), 2026-11-26 – 11-29**

`beat_fix` corrects the beat and bar grid before notes are aligned to it: it fills half-tempo sections, merges double-tempo sections, repairs bars of 3 or 5 beats in 4/4, re-counts the intro, and places the bar line using crash cymbals and Beat This! downbeats. For keyboard parts it also moves chords and runs to the grid together and makes notes that start together end together. Each beat repair is undone if it makes the Beat This! downbeats fall less consistently on one position in the bar. Code and the full list of rules: `experiments/beat-fix/README.md` (PR #58); the pipeline uses it from PR #63. It was deployed to the gpu22 server on 2026-11-29 (`/data/rocky-unified/ml/beat_fix/`).

- **Measure:** downbeat agreement, the share of Beat This! downbeats that fall on the first beat of a bar in the output. It treats Beat This! downbeats as correct, so it cannot show errors where Beat This! itself is wrong.
- **Songs:** the team's development songs: 24 songs with keyboard and drums transcribed separately, and 11 other songs. The rules were developed on these same songs; no held-out set was used.

| Set | Before | After | Songs worse |
|---|---|---|---|
| 24 songs | 79% | 92% | 0 |
| 11 songs | 85% | 96% | 0 |

Largest changes: Warriors 23% → 100%, Welcome to the Black Parade 22% → 92%, 그대에게 9% → 86%, 흰수염고래 4% → 95%, Heroine 3% → 67%.

- **Checked by listening:** the intro chords of 21 Guns, which had no beats, are now written as half notes over five intro bars; the intro of Welcome to the Black Parade, written at half tempo before, is now bars 1–20 at ♩=150; double-tempo sections in SPYAIR (bars 71–84), Let Her Go (bars 66–73) and 한 페이지가 될 수 있게 (bar 123) were halved, so the score now plays for as long as the recording (SPYAIR 211 s → 190 s for a 187 s recording; Let Her Go 249 s → 228 s for 229 s).
- **Not fixed:** rhythm errors in the transcription itself (e.g. Warriors bars 63–68); a half-tempo section that is not at the start of the song (end of Welcome to the Black Parade); meter changes in the middle of a song (one meter per song, except an intro meter).
- **Tried and not adopted:** nine other methods (reasons listed in the README).
- **Unit tests:** only smoke tests so far (15% coverage, 2.2).

</details>

<details>
<summary>Guitar and bass fingering: tuttut 0.0.6 → 0.0.7, 2026-11-12 (measured in Iteration 4, not reported then)</summary>

**Guitar and bass fingering: tuttut 0.0.6 → 0.0.7, 2026-11-12** (measured in Iteration 4, not reported then)

Nine parts (guitar 1, guitar 2 and bass of 한 페이지가 될 수 있게, Sweet Child O' Mine and 우연을 믿어요), with our fingering fixes applied after tuttut:

| | 0.0.6 | 0.0.7 |
|---|---|---|
| Processing time (9 parts) | 68 s | 11.5 s |
| Hand moves of more than 5 frets | 38 | 33 |
| Open-string share | 12.2% | 12.3% |
| Chords that cannot be held within 4 frets | 0 | 0 |

The largest difference is guitar 1 of 한 페이지가 될 수 있게 (42 of 132 bars differ): notes at fret 12 or higher fell from 40% to 14%. 0.0.7 was adopted (PR #17) and installed on the team servers on 2026-11-12. Details: `ml/guitar_tab/README.md`.

</details>

<details>
<summary>Keyboard part: piano and synth transcribed together, 2026-11-24 – 11-29 (Jaewook Park; PR #65)</summary>

**Keyboard part: piano and synth transcribed together, 2026-11-24 – 11-29** (Jaewook Park; PR #65)

- **Question:** BS-RoFormer puts synths in the `other` stem, which was not transcribed, so synth parts were missing from the keyboard score (e.g. The Final Countdown). Can piano and synth be transcribed together and arranged into one playable keyboard part without losing the main riffs?
- **Method now in the pipeline:** `piano.wav` and `other.wav` are added sample by sample and transcribed by MuScriptor with seven keyboard labels (acoustic and electric piano, organ, synth strings, synth lead, synth pad, brass section). The usual quiet-note gate, the drum-based beat correction and Beat This! alignment run first. The two piano labels are grouped and isolated weak bursts removed; then every note of every label is a candidate, and each is scored by how long it sounds in the song, in its bar and in the surrounding two bars, by repeated phrases and riffs, by agreement between labels and by fit with the chords inferred from all candidates. Lower-scoring notes are removed until each hand plays at most five notes within 14 semitones ("soft chord": a note outside the chord loses score but is not deleted for that reason alone).
- **Setup:** 19 experiment rounds on gpu05 on the team's development songs (the independent test songs were not used), each round writing to a new output folder.
- **Checks on the final round's outputs:** the MIDI is read back, input and output hashes match, no duplicate pitches, and the hand limits (5 notes and 14 semitones per hand, 10 notes in total) hold; all passed.
- **Riff preservation** (notes of the transcribed synth lead found again, same pitch and onset, in the final keyboard part; one sample song each):

| Passage | Previous merge of all labels | Soft chord |
|---|---|---|
| Sample song A, bars 54–72 | 680 / 770 | **747 / 770** |
| Sample song B, bars 6–10 | 27 / 27 | 27 / 27 |
| Sample song C, bars 2–9 (organ and synth lead) | 34 / 39 | 35 / 39 |

- **Listening:** the team's listening comparison preferred this all-label, chord-scored reduction over arrangements that chose a single label and lost prominent parts, and it was adopted (`keyboard_arrangement/README.md`). The riff counts above and this listening result are exploratory and perceptual findings, not an accuracy estimate against a reference transcription.
- **Alpha follow-up (PR #83, merged):** the alpha testers found dense or wide keyboard passages and suggested using chords to correct stray notes (5.2). A development experiment then estimated chords from the combined audio, independently of MuScriptor, used the confident ones to strengthen the note ranking and fell back to the MIDI-derived chords elsewhere; the team's listening review preferred it for keeping the main melody while removing most audible stray notes. PR #83 made it the pipeline default. That listening result is for the development experiment, not an end-to-end result for PR #83, whose integrated GPU run through PDF and MP3 is still to be checked.
- **Limits:** there is no note-level reference transcription for these songs and no threshold was declared beforehand, so no F1 is reported; the MIDI and hand-limit checks show structural correctness, not musical fidelity. More notes are kept than before (37,442 vs 33,835 on the core songs), which is not in itself a quality gain. For an intro in its own meter (`beat_fix`), the arrangement's bar context may be shifted (known follow-up in the README).
- **Next check:** before calling the new default validated in the app, run the integrated pipeline through MIDI, PDF and MP3, check drum alignment and riff retention, and check songs with and without an original keyboard.
- **Documents:** `ml/pipeline/keyboard_arrangement/README.md`; PR #83; experiment code and per-round notes on branch `experiment/piano-synth-midi-20261126` (`experiments/piano-synth/`, round 19: `19_all_merge_prune/README_ko.md`).

</details>

<details>
<summary>Keyboard score as one two-hand grand staff, 2026-11-27 (Soonhyung Hong; PRs #56, #74; benchmark in PR #81)</summary>

**Keyboard score as one two-hand grand staff, 2026-11-27** (Soonhyung Hong; PRs #56, #74; benchmark in PR #81)

- **Question:** the keyboard PDF was hard to read (high notes on the lower staff, notes and rests overlapping in several voices, frequent clef changes; alpha findings in 5.2). Is it easier to read if we split the hands ourselves before MuseScore draws the score, instead of letting MuseScore's MIDI import split them?
- **Setup:** 7 songs transcribed by the production pipeline and 24 keyboard MIDI files after beat alignment; MuseScore 3.2.3 as on the server, on gpu22 in an experiment folder only.
- **Measures:** a readability penalty per bar counted from the MuseScore file (`benchmarks/tools/mscx_metrics.py`: clef changes, bars with several voices, voice rests, notes with 2 or 3+ ledger lines, very short notes, tuplets, ties, rests, chords one hand cannot hold, 8va brackets; lower is easier to read), checked against the rendered PDFs; and rhythm kept, the share of the source notes (on the sixteenth grid, by pitch class) still present after the hand split (`benchmarks/tools/rhythm_kept.py`).

| Set (11/27 experiment version) | MuseScore import, penalty | Two-hand split, penalty | Rhythm kept |
|---|---|---|---|
| 7 production transcriptions | 5.36 | **1.08** | 97.6% |
| 24 keyboard MIDI files | 8.37 | **1.54** | 99.4% |

| Problem per bar (11/27 experiment version) | MuseScore import | Two-hand split |
|---|---|---|
| Notes with 3+ ledger lines | 0.65–0.76 | 0.03–0.06 |
| Notes and rests overlapping (several voices, voice rests) | present | 0 |
| Clef changes | 0.19–0.37 | 0.01 |

Keyboard MIDI with separate piano, organ and synth tracks also becomes one grand staff (Adele: 5 staves → 2, penalty 20.1 → 4.1; Silica Gel "Big Void": 12 staves → 2, penalty 10.6 → 4.3).

- **Decision:** adopted (PR #56 for `piano.pdf`, PR #74 for the keyboard in the full-band score). Variants that were tried and dropped: changing only MuseScore's import settings (more ties), an eighth-note grid (rhythm kept fell to 79%), and writing a key signature ourselves (more accidentals).
- **Limits:** the penalties were measured on the 11/27 version and not re-measured after the PR #56 review; rhythm kept was re-measured on the merged code for the 24 MIDI files (99.4%). No player rated the scores. Triplets and swing become sixteenths; aligning chord ends shortens a held note under a moving melody.
- **Document:** `ml/pipeline/benchmarks/2026-11-27-piano-two-hand.md` (PR #81).

</details>

<details>
<summary>Guitar-count models in the alpha test, 2026-11-20 – 12-02 (Jaewook Park; PRs #30, #75, #76)</summary>

**Guitar-count models in the alpha test, 2026-11-20 – 12-02** (Jaewook Park; PRs #30, #75, #76)

- **Question:** for a song whose original guitar count is unknown, which of three frozen models (two ExtraTrees and one RBF SVM, using the four existing guitar-count scores plus MuScriptor and RoFormer summaries, one also guitar-stem audio scores) should decide one or two guitars?
- **Setup:** during the alpha test each new job was assigned one model at random (probability 1/3), stored in the job's manifest and in the server's `experiment_jobs` table and kept on resume, to compare the star ratings per model. The candidate models were developed with folds grouped by artist on the development data; the independent test songs were not used to choose the default, tune settings or inspect errors. If a model step fails, the job falls back to the earlier stereo-then-skyline rule.
- **Checks:** an isolated GPU run completed through `full_score.mid` with all three models producing a count; this verifies the code path, not accuracy (`GUITAR_COUNT_MODELS.md`).
- **Result:** only one star rating was submitted during the alpha test, so the ratings cannot separate the three models. In the development cross-validation grouped by artist, the best of the three models was ahead by only one correctly classified case.
- **Decision (PRs #75, #76, merged):** use the four-score ExtraTrees model as the default for new jobs; the small difference does not justify the second RoFormer pass and extra dependencies. This is a deployment choice under sparse alpha feedback, not a new accuracy result; the alpha assignment is kept on resume and the rule stays as the fallback. Merging the PRs alone does not verify or deploy the model on the beta server.
- **Limits:** no independent accuracy is reported for any of the models. Songs chosen by users have no known guitar count, so beta ratings or comments cannot show classifier accuracy by themselves.
- **Next check:** in the beta deployment, check the pipeline and server paths together, including resume and the fallback to the rule; beta job records show the assigned model, predicted count and any fallback.

</details>

<details>
<summary>Chord names on the scores, 2026-11-23 – 12-03 (Soonhyung Hong; PRs #46, #80)</summary>

**Chord names on the scores, 2026-11-23 – 12-03** (Soonhyung Hong; PRs #46, #80)

- **What:** one chord per bar or half bar is estimated from the final score MIDI by matching pitch-class templates (major, minor, power chord, 7, maj7, m7). A window whose notes do not clearly fit one chord stays blank, since a wrong chord is worse for a band than none. PR #46 writes the names above the guitar and bass TAB; PR #80 also writes them above the two-hand piano score and once above the full-band score, and keeps them on TAB parts that end before the score.
- **Checks** (2026-12-02, gpu22 experiment Pod, on the 16 latest app results with 47 guitar and bass TAB parts; section 5 of `ml/pipeline/benchmarks/2026-11-27-piano-two-hand.md`, PR #81):
  - TAB parts with chord names: 25 of 47 before PR #80, 47 of 47 after; parts that already had chords were unchanged.
  - Piano score: 1,732 of 1,803 estimated chords (96%) were written; the other 4% fall where notes are still sounding in both hands, so there is no note or rest to attach them to.
  - Bar alignment: on bass TAB the chord root was among the bar's bass notes for 85% of chords on newly drawn parts and 83% on parts that had chords before; shifting the chords by one bar lowers this to 26%.
  - One `piano.pdf` (N.Flying, "Flashback") was drawn with MuseScore 3.2.3 and checked page by page: the chord names sit above the right-hand staff on their beats.
  - Full-band score (2026-12-04, `7f71cef`): 5 server runs were drawn again with MuseScore 3.2.3, as on the server. All 5 `full_band.pdf` files rendered, and 717 of 718 estimated chords were written, above the top guitar staff or, where the guitar has no note, the next staff down.
- **Limits:** these checks show that chords land on the right bars and beats, not that the chord names are correct; no song was checked against reference chords, for PR #46 or PR #80.

</details>

<details>
<summary>Fewer rests in the full-band and drum scores, 2026-12-03 (Soonhyung Hong; PR #82)</summary>

**Fewer rests in the full-band and drum scores, 2026-12-03** (Soonhyung Hong; PR #82)

- **Question:** feedback said the full-band score has too many rests. MuseScore splits a guitar or bass staff into several voices when the notes of one chord end at different times, and fills each voice with rests and ties; in the drum score most rests belong to the lower voice (bass drum, pedal hi-hat). Can the scores show fewer rests without moving any note? (The app's guitar and bass screens use TAB and are not affected.)
- **Method:** guitar and bass tracks are turned into one voice before MuseScore draws them (snapped to the sixteenth grid, one chord with one length per onset, cut at the next onset, gaps shorter than an eighth note filled); in the drum score only the rests of the lower voice are hidden, keeping their length. Only the PDFs change: `band.mid`, the MP3 and the measure positions stay the same, and if one step fails only that part is drawn the old way.
- **Setup:** 5 server runs drawn again with MuseScore 3.2.3 (as on the server) in a gpu22 experiment Pod, output in an experiment folder only.

| Guitar and bass staves | Before | After |
|---|---|---|
| Bars split into two voices | 155 | **0** |
| Voice rests | 216 | **0** |
| All rests | 1,202 | **789** |
| Rests of a sixteenth or shorter | 96 | 27 |
| Ties | 1,778 | 1,475 |
| Notes lost | | 0 |

| Drums | Before | After |
|---|---|---|
| Visible rests | 1,429 | **359** |

- **Limits:** 5 runs only, and no player was asked whether the scores are easier to read. The server does not redraw finished songs; each song needs `publish_scores.py` again after deployment.
- **Document:** `ml/pipeline/benchmarks/2026-12-03-band-rests.md` (PR #87), with before and after images.

</details>

<details>
<summary>Final pipeline end to end on RWC-P, 89 songs, 2026-12-05 – 12-06 (Soobin Jo)</summary>

**Final pipeline end to end on RWC-P, 89 songs, 2026-12-05 – 12-06** (Soobin Jo)

- **Result:** ROCKY's transcription beats MuScriptor alone on keyboard (onset F1 0.161 → 0.477, 73 of 78 songs higher) and guitar (0.287 → 0.360); bass and downbeat F are slightly lower. Exploratory: no threshold was declared.
- **Question:** how does the whole final pipeline compare with MuScriptor alone on the full mix?
- **Setup:** 89 RWC-P songs with drums; references: RWC aligned MIDI (3.1.2) and `rwc-annotations` downbeats (`0a1a6c3`). Pipeline `7f71cef` (PR #87), `beat_fix` `12795ef`, `guitar_tab` `e180948`; band request with two guitars, `--no-publish`; gpu05. Baseline: MuScriptor large on the full mix.
- **Measures:** F1 (3.1.2) on ROCKY's transcription `stems_merged.mid` (separation, per-stem MuScriptor, rule gates; before alignment, TAB and arrangement; no generated parts), families by General MIDI program. Downbeat F before and after `beat_fix`. On the final `full_score.mid`: out-of-range notes and keyboard-score readability.

| Measure (mean over songs) | Songs | MuScriptor alone | ROCKY transcription | Songs where ROCKY is higher |
|---|---|---|---|---|
| Keyboard onset F1 | 78 (with keyboard in the reference) | 0.161 | **0.477** | 73 |
| Guitar onset F1 | 84 (with guitar in the reference) | 0.287 | **0.360** | 57 |
| Bass onset F1 | 89 | **0.685** | 0.669 | 36 |
| Drum onset F1 | 89 | 0.441 | **0.459** | 60 |
| Multi F1, four instruments | 89 | 0.222 | **0.255** | 61 |
| Multi F1, all instruments | 89 | 0.191 | **0.220** | 62 |

| Other measure | Before | After |
|---|---|---|
| Downbeat F, Beat This! alone → after `beat_fix` (89 songs) | **0.976** | 0.941 (18 songs higher, 60 within ±0.005, 11 lower) |
| Notes outside the range of the tuning written on the TAB (guitar and bass: open strings to fret 20; keyboard: 88 keys) | MuScriptor alone, standard tuning: 3,700 of 350,157 (1.06%; guitar 301, bass 3,399) | ROCKY: 0 of 460,578 |
| Keyboard score, 88 songs with a keyboard part: MuseScore's MIDI import → two-hand grand staff | penalty 9.17, clef changes 6,260, bars with several voices 7,241 | penalty **1.66**, clef changes 55, bars with several voices 0; rhythm kept 99.3% |

- **Reading the results:**
  - The keyboard gain comes from separation and per-stem transcription. Bass is lower on 53 of 89 songs.
  - Downbeat F is lower after `beat_fix`, but Beat This! was trained on RWC, so its score here is optimistic; on the team's development songs `beat_fix` raised downbeat agreement (beat and bar correction above).
  - Out-of-range notes are 0 by construction (TAB uses the detected tuning). Against standard tuning only, 702 notes (0.15%) are below the range: drop-D or half-step-down parts.
- **Limits:** F1 covers transcription only (no generated parts; later steps are checked by the downbeat, range and readability measures). The release pipeline `354f26c` changed only chord names, clefs and generated parts, which F1 does not measure. Notes labelled with other programs (e.g. synthesizers) are not scored. Guitar count cannot be scored on RWC.
- **Decision:** no change; these numbers are the ones on the final poster.
- **Reproduction:** scripts, Pod files and logs in [`ml/eval/rwc_iter5`](https://github.com/snuhcs-course/swpp-2026-project-team-03/tree/main/ml/eval/rwc_iter5); per-song results in `/work/rwc-iter5` on the gpu05 `rocky-work` volume (not committed).

</details>

<details>
<summary>GPU use per pipeline stage, 3 RWC-P songs, 2026-12-11 (Soobin Jo; follow-up F6 in 4.2)</summary>

**GPU use per pipeline stage, 3 RWC-P songs, 2026-12-11** (Soobin Jo; follow-up F6 in 4.2)

- **Result:** MuScriptor is the bottleneck: 60–86% of each song's time, GPU 86–90% busy, up to 22.3 GB. All three songs are within NFR-04 (5.1–7.9 min for a 3-minute song, without export).
- **Setup:** release pipeline `354f26c` on gpu05 (A100 80 GB), one song at a time, band request with two guitars, default two MuScriptor processes, `--no-publish`. `nvidia-smi` every 0.5 s, assigned to stages by the times in `manifest.json`.

| Stage | Seconds (P001 / P007 / P054) | GPU utilization, mean % | GPU utilization, max % | GPU memory, max (MiB) |
|---|---|---|---|---|
| BS-RoFormer separation | 36.6 / 80.7 / 52.6 | 11–18 | 94 | 5,461 |
| MuScriptor transcription (two processes) | 293.3 / 462.9 / 504.8 | 86–90 | 100 | 22,343 |
| MIDI-GPT (only P007 had a part to generate) | – / 193.6 / – | 9.5 | 75 | 2,329 |
| Beat This!, alignment, keyboard chords, guitar count, TAB, rests, assembly | each under 6 s | 0–20 | 59 | 931 |

| Song | Audio | Time to the score MIDI/GP5 | Normalized to a 3-minute song |
|---|---|---|---|
| RWC_P001 | 207 s | 349 s | 5.1 min |
| RWC_P007 | 297 s | 766 s (including 194 s of MIDI-GPT) | 7.7 min |
| RWC_P054 | 221 s | 585 s | 7.9 min |

- **Reading the results:** separation and MIDI-GPT use the GPU in short bursts; the other stages run on the CPU. PDF and MP3 export (CPU) is not included.
- **Server capacity:** on gpu22 each song gets its own GPU Pod with one whole GPU, and `ROCKY_PARALLEL=4` matches the 4-GPU quota. So the 22.3 GB is per GPU; the limit is the number of GPUs: four songs at once, a fifth waits. (The out-of-memory in the 2026-12-05 RWC-P run came from four songs in one Pod on one GPU, not the server's setup.)
- **Limits:** three songs, one at a time; waiting for a free GPU is not measured here (see the beta, 5.2).
- **Reproduction:** `f6_gpu_profile.py` and its Pod file in [`ml/eval/f6_gpu`](https://github.com/snuhcs-course/swpp-2026-project-team-03/tree/main/ml/eval/f6_gpu); output in `/work/f6-gpu` on the gpu05 `rocky-work` volume (not committed).

</details>

#### Written interviews, round 2 (final pipeline, Iteration 5)

**Result:** on the final pipeline all 7 answers rated their part 4.5–5, and every part rated 3 in round 1 rose to 4.5–4.9 with about 10 minutes or less of fixing. One or two players per part, so these are tendencies.

**Setup.** Round 1 (below) used an earlier pipeline. Parts of two songs were made with the final pipeline and sent with the same questionnaire (full-band and own-part score and audio). 7 answers from 5 players; respondents are named by instrument only.

| Song | Parts sent | Players |
|---|---|---|
| 한 페이지가 될 수 있게 (DAY6) | keyboard (transcribed) | 2 |
| Sweet Child O' Mine (Guns N' Roses) | guitar, bass, drums (transcribed); generated keyboard answered by both keyboard players | 1 each |

**Ratings compared with round 1** (Q10, 1 = unusable, 5 = usable as is; Q18, time to fix before a rehearsal)

| Song | Part | Round 1 rating | Round 2 rating | Round 1 time to fix | Round 2 time to fix |
|---|---|---|---|---|---|
| 한 페이지가 될 수 있게 | Keyboard | 3, 3 | **4.5** (player A), **4.9** (player B) | over 30 min (both) | under 10 min (both) |
| Sweet Child O' Mine | Keyboard (generated) | 5 | 5 (player A), 4.9 (player B) | under 10 min | under 10 min (both) |
| Sweet Child O' Mine | Guitar | 4 | 4.5 | none | not answered |
| Sweet Child O' Mine | Bass | 3 | **4.7** | under 10 min to 10–30 min | under 10 min |
| Sweet Child O' Mine | Drums | 3 | **4.5** | 10–30 min | about 10 min |

**What the players said** (translated and summarized)

| Part | Better than round 1 | Remaining problems (bars) |
|---|---|---|
| 한페될 keyboard A | No major timing problems; notation easy to read; no notes from other instruments; hand ranges and leaps realistic | The same note struck repeatedly (bars 12–18, 115–119, 141–143) is hard to lock with the band and would be merged into one note; the chord name in bar 109 runs into the next bar |
| 한페될 keyboard B | Nothing sounded off; no notes from other instruments; notation easy to read | Chords one hand cannot press in 15 bars (for example 17, 42, 66, 93, 138); dropping or moving one note would fix each |
| Sweet Child keyboard (generated) A | Easy to read; hand ranges realistic | Voicing notes beyond the chord tones sound cluttered (bars 59–60); notes outside the chord get in the way of the guitar solo (bars 81–100); the part seems to take over chord comping of the second guitar and bass, and plays the intro and the ending (bars 2–11, 150–155), unlike the original |
| Sweet Child keyboard (generated) B | Playable with practice | The left-hand notation in bar 66 is hard to read; the intro sounds as if the keyboard took over the guitar |
| Sweet Child guitar | Cleaner notation; chord names above the bars show the structure; the lead and rhythm split between Guitar 1 and Guitar 2 is clearer; the generated keyboard now has chords and a bass line and fits the song better | The intro sits at frets 17–20 (frets 12–15 would be easier); fast jumps between positions and strings in bars 105–106 and 132–133; would like the accompaniment density to change with the song section |
| Sweet Child bass | More readable; the tuning is shown; ready for rehearsal | Two fingerings to change (bars 49, 84); bars 114–115 and 122–123 take too much width; the generated keyboard should be simpler and stay out of the guitar-riff intro; the MIDI audio sounds late around 0:30–0:35 |
| Sweet Child drums | Playable; groove and fills fit the song; no notes from other instruments | The open hi-hat is written as a separate note instead of a hi-hat note with an "o" mark; a hi-hat in bars 66–68 would be more natural |

**First thing to improve (Q19):** fit of the generated part (3), fingering and playability (2, plus the guitarist's fret positions), readability (1). Players said ROCKY saves finding or writing a score (the guitarist: about an hour of collecting chords before); the remaining work is simplifying parts.

**Outcome.** Round 1 problems not raised again: missing tuning and chord names, hard-to-read rests, and, in transcribed parts, notes from other instruments. Still open and not changed before the release: one-hand chords in some keyboard bars, generated-keyboard style, fret positions, repeated keyboard notes, hi-hat notation (known limitations in the final summary at the top).

#### Written interviews, round 1 (final, Iteration 4)

All answers arrived after the Iteration 3 deadline: 12 valid answers covering 11 of the 12 song–instrument parts (no answer for the drums of "우연을 믿어요"; the keyboard of "한 페이지가 될 수 있게" was answered twice). Ratings (Q10, 1–5) ranged from 1 to 5; most transcribed parts were rated 3 (usable after editing). The weakest areas were generated keyboard parts (timing and playability) and separation (notes of one instrument in another part). The full table, and the change made for each finding, are in Section 8.2 of the [Requirements and Specifications](Requirements-and-Specifications); the musicians have not re-rated the results of the updated pipeline. The second round on the final pipeline is reported above. The early observations recorded on 2026-11-06 are kept below.

#### Written interviews, round 1 (early observations, 2026-11-06)

**Superseded** by the final round 1 results above.

<details>
<summary>Details: early observations (5 answers, superseded by the final round 1 above)</summary>

Answers received so far: 5. One (DAY6, guitar) was excluded under the validity rule because the participant did not play the score, and the part was re-sent to another guitarist. The 4 valid answers come from 3 musicians and cover 3 of the 12 parts. One keyboard player answered for two parts (DAY6 keyboard, which another keyboard player had also answered, and the generated keyboard of "Sweet Child O' Mine"). No valid guitar or bass answer has arrived yet. With 4 answers these are early observations, not results; the full analysis follows when the answers are in (due 2026-11-08).

| Part | Respondent | Q10 rating (1–5) | Q18 editing time | Q19 first to improve | Main problems reported |
|---|---|---|---|---|---|
| DAY6, keyboard (transcribed) | keyboard A | 3 | 30 min or more | fingering and playability | chords one hand cannot reach (e.g., bars 57–59, 107–111); bars 143–146 nearly impossible; runs of eighth notes sound rhythmically off; timing shifts by about half a beat after 2:49 in the MIDI audio; misplaced or unnecessary rests (bars 3–5, 8–9, 113–120, 141–146) |
| DAY6, keyboard (transcribed) | keyboard B | 3 | 30 min or more | 1. rhythm and onsets, 2. playability, 3. readability, 4. fit of generated parts | the original's syncopated rhythm is replaced by eight straight eighth notes per bar (e.g., bars 11–18, 85–92); the piano melody is split into the guitar and bass parts and the piano part keeps only the chords; bars 114–122 (piano in the original) appear as electric guitar; up to about nine keys at once in bars 143–145; rests in odd places (bars 136–146) |
| Sweet Child O' Mine, drums (transcribed) | drummer | 3 | about 30 min | fit of the generated part | open and closed hi-hat mixed so one player cannot play it (e.g., bars 3–4); unexplained tom notes (bars 85, 111); fills too busy (bars 26, 41–42). On the generated keyboard, heard in the full MIDI: doubles the guitar notes and loses the beat from about 2:38 |
| Sweet Child O' Mine, keyboard (generated) | keyboard B | 5 | under 10 min | 1. other: add chord symbols, 2. fit of the generated part | no playing problems; the part plays a single note (A) throughout, which the player read as keeping clear of the bass line, and adds a piano-and-drums ending after bar 149 that the original does not have; would discuss it with the band rather than use it as is |

Early observations:
- **Playability of keyboard chords** is the most consistent problem: both DAY6 keyboard players found chords one hand cannot reach, and both named bars 143–146 as unplayable. This is what `piano_playable.py` now limits (5 notes within 14 semitones per hand); it was added after these materials were made, so the next materials will show whether it helps.
- **Instrument separation:** one keyboard player reports piano lines appearing in the guitar and bass parts. The materials were made with Demucs; the separator was since switched to BS-RoFormer (3.2, T2/T3).
- **Generated keyboard:** the two answers that mention it disagree. The keyboard player rated the part 5 because it plays without problems, while noting that it is one repeated note that the band might extend to follow the chords; the drummer heard keyboard notes doubling the guitar and losing the beat. We will check which notes in the full MIDI come from the generated part before drawing a conclusion.
- **Chord symbols:** one keyboard player asked for chord names above the part in both answers, as did one heuristic evaluator (4.0).
- **A rating of 3** (usable for rehearsal after editing, 30 minutes or more) is the most common answer for transcribed parts so far.
---

</details>

## 4. Acceptance Testing

### 4.0 Heuristic evaluation (Iteration 3)

On 2026-11-04 four evaluators from other teams (two from Team 17, one from Team 10, one from Team 12) used the Iteration 3 app on the team's Galaxy phones and rated it against Nielsen's 10 usability heuristics, severity 0 (no problem) to 4 (usability catastrophe). The completed sheet is submitted as `team3-iter3-he.xlsx`. Two evaluators rated every heuristic 0 or 1; the issues below come mainly from the other two.

| Heuristic | Highest severity | Issue found | Area for improvement (suggested by the evaluators) |
|---|---|---|---|
| Error prevention | **3** | Any audio file can be selected and processed (classical music, sound effects, speech). The screen says "MP3 · WAV" but the file picker accepts every audio file, and an unsuitable file is only discovered after several minutes of processing. | Check the audio briefly after upload and ask before processing if band instruments are barely heard; limit the picker to supported formats; show the file's length and format first. |
| Visibility of system status | 2 | While audio plays, the score only scrolls in proportion to the song length; it never shows which bar is playing and drifts with intros, repeats or tempo changes. | A cursor or highlight on the current bar, the bar number ("Measure 23 / 120"), tap a bar to play from there. |
| Aesthetic and minimalist design | 2 | The result screen stacks part chips, notices, the player, a checkbox and three buttons, so the score gets a small area. | Dismissible notices, the player in a bottom bar, actions in one menu. |
| Help users recover from errors | 2 | A WAV upload showed a "wrong file format" error that was not the real cause; some messages show developer exception text. | Plain messages with the cause and the next step, and a retry button. |
| Match with the real world | 1 | "기타" (guitar) also reads as "other" in Korean; no chord symbols above the parts; some unnatural phrasing ("당신의 밴드"). | "일렉 기타" or lead/rhythm guitar; optional chord symbols; natural Korean. |
| Recognition rather than recall | 1 | On the original-lineup screen users must remember the original's instruments, and it looks the same as the band-lineup screen. | Pre-fill a detected lineup for the user to confirm; label the two steps clearly. |
| User control and freedom | 1 | A deleted score cannot be restored; Back from any tab returns to the New score tab. | An undo snackbar after deleting. |
| Flexibility and efficiency | 1 | No playback speed, section repeat or pinch zoom while practicing. | Speed 0.5–1.0×, A–B repeat, zoom and full-screen score. |
| Help and documentation | 1 | No tutorial for first-time users (two evaluators). | A short tutorial on first launch, reopened from a "?" button. |

Strengths the evaluators named: making scores in the background with stage, percentage and time left; the ✨ mark on AI-generated parts; confirmation dialogs before deleting or cancelling; uploading any song instead of choosing from a list. One evaluator also suggested showing an estimated accuracy of the score.

**What we do with the findings.** The team discussed them on 2026-11-04. Decided so far: reduce notes transcribed in silent passages (pipeline, also relevant to accuracy) and add Korean/English language selection. The bar cursor depends on the alphaTab score renderer that is in progress. The other items, including how to handle non-band audio (the severity-3 issue), are under discussion for Iteration 4. Two of the acceptance stories below check behaviors the evaluators pointed out: progress during processing and what happens on failure (AT4, related to the error-recovery finding), and the AI-generated mark (AT2).

### 4.0.1 Usability improvements (Iteration 4)

The table follows up every issue from the heuristic evaluation in 4.0, in order of severity. "Result" is what the in-class UAT (4.2) or the tests (2.2) showed after the change. The changes made after the UAT are listed separately in 4.2.

| Issue (heuristic, severity) | Change made | Result | Status |
|---|---|---|---|
| Any audio file can be processed; an unsuitable file is found only after minutes (error prevention, **3**) | (1) The file picker shows only MP3, WAV, FLAC and OGG files, and the upload screen names these formats (PR #36). (2) The pipeline rejects recordings that are too short, nearly silent, or have almost no band-instrument sound right after separation (`rule_gates.py`), so the job ends in about 20 seconds with a plain reason (server `REJECTION_MESSAGES`). (3) After the UAT: the app opens the file as soon as it is picked (`AudioCheck.kt`); a corrupted or non-audio file, or one of 30 seconds or less, gets a dialog and nothing is uploaded. (4) The upload screen says songs not played by band instruments may give poor results. | UAT S1-4 (corrupted file) accepted by both testers (satisfaction 4 and 4) and S3-3 (10-second clip) accepted (5 and 5). Both testers asked for a clearer reason for the corrupted file, which led to change (3). Tests: `test_rule_gates.py`, `test_failure_messages.py` (12), `FailureTest` (11), `AudioCheckTest` (5), `AudioFormatsTest` (3). | Resolved. A song played by band instruments but not a band song (e.g., a piano solo) is still processed by design (Req&Spec NFR-01). |
| No indication of which bar is playing (visibility of system status, 2) | Score following: the bar being played is highlighted and pages turn with the audio (`MeasureClock`, `MeasureLayout`; `MeasureTest`, 11 tests, 99.6% coverage). Page indicator "2 / 3". | Not raised by the UAT testers. In the team meeting of 2026-11-18 two problems were found: in the full-score view the highlighted bar is one bar off the audio, and personal mode moves line by line instead of bar by bar. | Resolved in Iteration 5: the bar offset and personal-mode following were fixed (PRs #33–#35, merged 2026-11-20), and a tapped bar starts playback from that bar (PR #77). |
| Crowded result screen, small score area (aesthetic and minimalist design, 2) | New layout: instrument choices at the top in fixed positions (full band / piano, drums / bass, guitar; instruments not in the song are grey), the score in the middle, swiped page by page, and the playback bar at the bottom, also in full screen. The save button and export were removed; band sharing, key change, follow mode and full screen are in the ⋮ menu. Instrument cells were made thinner (about 26 dp high) to give the score more room. | In the UAT one tester rated finding the AI-generated piano 3/5 because the piano chip needed scrolling; the fixed grid shows every instrument without scrolling. | Resolved. |
| Misleading error, developer exception text (help users recover from errors, 2) | Failure messages rewritten in plain language with the cause and the next step. After the UAT, "Retry" is offered only for connection problems; other server failures show a pop-up with the reason and "Make a new one", and the song leaves the list. | UAT S3-2 (retry) and S3-3 (rejected input) accepted by both testers, 5/5 each. Tests: `FailureTest`, `test_failure_messages.py`. | Resolved. |
| "기타" also reads as "other"; no chord symbols; unnatural phrasing (match with the real world, 1) | Phrasing reviewed (e.g., "당신의 밴드" removed); Korean/English language setting added (`I18n.kt`); each instrument chip has an icon. | No language problems were reported in the UAT; the TA asked for Korean button names, which the Korean setting now uses. | Partly resolved. Since Iteration 5, guitar and bass TAB show a chord name per bar (PR #46); chord names above the piano and full-band scores were added in PR #80 (3.2). |
| Users must remember the original lineup (recognition rather than recall, 1) | The original-lineup screen was removed (2026-11-13). ROCKY decides from the recording which parts are transcribed and which are generated. | UAT S1-1: the app does not ask for the original lineup; accepted by both testers, 5/5. | Resolved. |
| A deleted score cannot be restored; Back returns to the New tab (user control and freedom, 1) | Not changed. Deleting still asks for confirmation first. | — | Open, low priority: the UAT findings (4.2) were handled first. |
| No playback speed, section repeat or zoom (flexibility and efficiency, 1) | Pinch zoom (up to 4×), full-screen score and key change were added. | — | Partly resolved. Playback speed and A–B repeat are not planned for this release. |
| No tutorial (help and documentation, 1) | Onboarding slides on first launch (4 slides, reopened from Home); a 5-page guide the first time a result opens (choosing parts, swiping and zoom, following the score, key change and full screen, saving, sharing and rating), reopened from ⋮ "How to use". | UAT tester 1 asked for a tutorial because features were hard to find in the ⋮ menu; the result-screen guide was added in response. | Resolved. |

### 4.1 Plan (Iteration 3, final)

**Seven acceptance stories (AT1–AT7), fixed in Iteration 3 and reworded in Iteration 4 for the changed app (see "Iteration 4 revision of the stories"). They were run in UAT cycle 1 (4.2) and cycle 2 (4.3); no acceptance criterion failed in either.**

The seven user stories below are fixed from Iteration 3 and will not be changed. They revise the Iteration 2 draft (AT1–AT5) because the app's flow changed in Iteration 3: the user now enters both the band's lineup and the song's original lineup, and parts in the original are transcribed while parts not in the original are generated. **AT1 covers instruments that are in the original song, which ROCKY transcribes; AT2 covers instruments that the original does not have, which ROCKY generates.**

**Setup for every story:** the team's Galaxy test phone with the release-candidate APK, the server (`rocky-api`) running on the team SGS workspace, and the laptop agent running, as in `server/DEMO_jaewook_ko.md`. Test songs are chosen from `band14` (Section 3) before the test, and each song's original lineup is confirmed by the team. Songs for AT1 and AT2 are about 3 minutes long.

| ID | User story | Acceptance criteria (pass when) | Test procedure |
|---|---|---|---|
| AT1 | As a band member, I enter my band's lineup and the song's original lineup, upload the song, and get scores. | A score appears for every part selected in the band lineup, and a 3-minute song finishes within 10 minutes(NFR-04). | Select the band lineup → upload the song → enter the original lineup → check the result. |
| AT2 | As a band member, I get a part for an instrument that is in our lineup but not in the original song. | A part for that instrument is generated and is marked "AI generated". | Put an instrument the original does not have into the band lineup and upload the song → check the result. |
| AT3 | As a band with two guitarists, I get two guitar parts. | If the original has two guitars, they are delivered as two separate parts. If the original has one guitar, the second guitar part is generated. If the original has no guitar, a request for two guitars is blocked. | Enter each of the three cases (original with two guitars, one guitar, no guitar; band lineup with two guitars) and check the result. |
| AT4 | As a user, I use other screens while my song is processed and check its progress. | The progress shows the stage and a percentage; if processing fails, the reason and a retry option are shown. | Upload a song → move to another tab → open the Progress tab and check it. |
| AT5 | As a band member, I listen to the audio while reading the score. | Full-band and per-instrument audio can be played and stopped, and every page of the score can be viewed. | Open a result → play → switch instruments → move through the pages. |
| AT6 | As a user, I open a saved score again later. | After logging in again, the same result opens from Storage. | Save → log out → log in → open it from Storage. |
| AT7 | As a band member, I export the score. | The PDF and MIDI files can be shared and opened on another device, and they can also be saved to my phone. | Export → share and open the files on another device / save them to the phone and open them. |

**Changes from the Iteration 2 draft**

| Current ID | Iteration 2 | Change |
|---|---|---|
| AT1 | AT1: select instruments → upload a song → the scores of the selected instruments are shown; a 3-minute song within 10 minutes | Added the step of entering the original lineup (including "잘 모르겠어요", "Not sure"). The time criterion is unchanged. |
| AT2 | AT2: a band with a keyboard player gets a piano part for a song without piano, marked "AI generated" | No longer limited to piano: extended to every instrument that is in the band lineup but not in the original. |
| AT3 | – | New: separating, generating and blocking two guitar parts. |
| AT4 | – | New: checking progress during processing, and the reason and retry option on failure. |
| AT5 | AT3: play and stop full-band and per-instrument audio; view every page of the score | Same content, renumbered. |
| AT6 | AT4: save, log in again and find the same result in Storage | Same content, renumbered. No restriction to the same phone is added. |
| AT7 | AT5: share the PDF and MIDI and open them on another device | Added saving to the phone; both sharing and saving must work to pass. |

#### Testers and recording (Iteration 4)

1. **Team check:** two team members run all seven stories on the test phones and record pass or fail per criterion. Problems are fixed before step 2.
2. **Final judgment:** 3–5 band-club members from outside the team (recruited among the interview participants and survey respondents) each run all seven stories, guided only by the story and the procedure. A team member observes and does not help unless a tester is stuck for 2 minutes, which is recorded.
3. **Recorded per story and tester:** pass/fail per criterion, time taken, where the tester hesitated or asked for help, and problems with a severity of 0–4 (the scale used in the heuristic evaluation).
4. **A story passes** when every criterion passes for every external tester. A story that fails is reported with the failing criterion and the cause.


#### Iteration 4 revision of the stories

The stories were fixed at the end of Iteration 3, but the app's flow changed in Iteration 4 (the original lineup is no longer entered, personal mode was added, and export was removed). The wording below tests the same goals in the current app; the reason for each change is in Section 8.3 of the [Requirements and Specifications](Requirements-and-Specifications).

| ID | User story (Iteration 4) | Acceptance criteria (pass when) | Change |
|---|---|---|---|
| AT1 | Choose a mode and my instrument (personal mode) or the band lineup (band mode), upload a song, and receive scores. | A score appears for every selected part, and a 3-minute song finishes within 10 minutes (NFR-04). | Original-lineup step removed; personal mode added. Criteria unchanged. |
| AT2 | Receive a part for an instrument in our lineup that the original lacks. | The part is generated and marked AI-generated (✨); transcribed parts are not marked. | Unchanged; in personal mode the chosen instrument is generated if the original lacks it. |
| AT3 | Receive parts for a band with two guitars. | Two guitars in the original are delivered as Guitar 1 and Guitar 2; with one guitar, Guitar 2 is generated; with no guitar, one guitar is generated and a notice says so. | The original guitar count is decided by ROCKY. The UAT on 2026-11-16 tested "regenerate with another guitar count" and "block 0 → 2"; both were replaced on 2026-11-18–20 by the notice. |
| AT4 | Follow progress while using other screens; on failure, see the reason and retry or start again. | Stage and percentage are shown (queued songs show "waiting"); on failure the reason is shown, with "Retry" for connection problems and "Make a new one" otherwise. | Retry only where it can succeed. |
| AT5 | Listen to the audio while reading the score. | Full-band and per-instrument audio play and stop, and every page can be viewed. | Unchanged. |
| AT6 | Reopen a saved score later. | After signing in again, the same result opens from the Library. | Unchanged; completed results are now saved automatically. |
| AT7 | Share a score with band members. | Members open the same score in the app on their own phones; people outside the band cannot. | Replaces "export the score" (export removed). |

#### UAT sheet

The UAT sheet (`team3-iter4-uat.xlsx`) groups the stories into five requirements with 18 scenario steps. Each step has test data, a precondition (Given), a user action (When), whether it is a positive or negative case, and an expected result (Then). The mapping to the stories:

| Sheet requirement | Steps | Story |
|---|---|---|
| Generating Scores for a Selected Practice Mode | S1-1 band mode, 3-minute song · S1-2 personal mode, bass · S1-3 no instrument selected (negative) · S1-4 corrupted file renamed to .mp3 (negative) | AT1, AT4 |
| | S1-5 regenerate with two guitars · S1-6 regenerate with no guitar is blocked (negative) | AT3 |
| Generating and Labeling Missing Instrument Parts | S2-1 keyboard generated and marked · S2-2 transcribed part not marked (negative) | AT2 |
| Tracking Score Generation Progress | S3-1 use other tabs while processing · S3-2 retry after a forced failure · S3-3 rejected 10-second clip (negative) | AT4 |
| Keeping my scores | S4-1 sign out, sign in, reopen from the Library · S4-2 another user cannot open my result (negative) | AT6 |
| Sharing scores with my band | S5-1 share with a band, open on another phone · S5-2 invalid invite code · S5-3 non-member cannot open · S5-4 full band (8) · S5-5 personal result cannot be shared (all negative except S5-1) | AT7 |

AT5 has no step in the sheet; this gap was found when writing this report and is added to the final sheet (F5 in 4.2).

**Setup:** the team's Galaxy S22 and S23 Ultra phones with the app as of 2026-11-16 (`app/my-band` before PR #27), connected over USB to team laptops that forward to the server (`rocky-api`) and run the agent on the team SGS workspace. Test songs were prepared by the team; the audio is not committed for copyright reasons.

### 4.2 Results (Iteration 4 UAT)

#### Summary

| Measure | Tester 1 | Tester 2 | Both |
|---|---|---|---|
| Steps accepted | 17 / 18 | 15 / 18 | 32 / 36 (89%) |
| Steps not tested | 1 | 3 | 4 |
| Steps failed | 0 | 0 | 0 |
| Mean satisfaction (rated steps) | 4.4 (16 steps) | 4.8 (15 steps) | 4.6 (31 ratings) |
| Ratings of 3 or lower | 4 (S1-6, S2-1, S4-1, S5-1) | 1 (S1-5) | 5 |

| Story | Steps | Outcome under the rule in 4.1 ("every criterion passes for every external tester") |
|---|---|---|
| AT1 | S1-1–S1-4 | **Met.** All steps accepted by both testers. The 10-minute limit was judged by the testers but not timed; on the Iteration 4 pipeline a song takes about 5 minutes when the GPU is free, but a second song waits for the GPU (F6). |
| AT2 | S2-1, S2-2 | **Met, with partial coverage.** S2-1 was run by tester 1 only. |
| AT3 | S1-5, S1-6 | **Met for the tested version, with partial coverage** (S1-5 by tester 2 only). The tested behavior was replaced after the UAT; the new behavior (one guitar with a notice) needs the pipeline change in PR #29, which is not merged yet (F2). |
| AT4 | S3-1–S3-3, S1-4 | **Met.** |
| AT5 | — | **Not tested.** The sheet had no step for it (F5). |
| AT6 | S4-1, S4-2 | **Met, with partial coverage** (S4-2 by tester 1 only); lowest satisfaction of the UAT (2) because of the separate save step. |
| AT7 | S5-1–S5-5 | **Met, with partial coverage** (S5-3 by tester 1 only). |

No acceptance criterion failed. The criteria not yet met are those that were not tested (AT5; S1-5, S2-1, S4-2, S5-3 for one tester each) and the timing part of AT1, which was not measured. The low ratings came from usability, not from wrong behavior.

#### Sessions and testers

| Session | Date | Tester | Device | Purpose |
|---|---|---|---|---|
| TA review | before the in-class UAT | course TA | Galaxy S22 | Review of the draft sheet with an app demonstration; 11 steps accepted, 7 not tested, none failed |
| In-class UAT | 2026-11-16 | Tester 1 (not a team member) | Galaxy S23 Ultra | Final judgment |
| In-class UAT | 2026-11-16 | Tester 2 (not a team member) | Galaxy S22 | Final judgment |

The plan in 4.1 asked for 3–5 band-club members from outside the team. Only the two in-class testers took part, and tester 1 said they know little about band rehearsal, so the results judge whether the flows work and are understandable, not whether the scores suit band musicians (that is covered by the written interviews, Section 3). The time per step and where testers hesitated were noted in the comments but not timed.

#### Results per step

<details>
<summary>Details: result of every step (18 steps, 3 sessions)</summary>

Satisfaction is 1 (very unsatisfied) to 5 (very satisfied). No step failed, so no severity was recorded.

| Step | Expected result (abridged) | Tester 1 | Tester 2 | Tester comments (summarized) |
|---|---|---|---|---|
| S1-1 Band mode, 3-minute song | No original-lineup step; full and per-part scores; within 10 minutes | Accepted (5) | Accepted (5) | Processing felt slow when both testers submitted at once (overall comment, tester 1) |
| S1-2 Personal mode, bass | One instrument only; only the bass score; within 10 minutes | Accepted (5) | Accepted (5) | |
| S1-3 No instrument selected | Next stays disabled | Accepted (5) | Accepted (5) | |
| S1-4 Corrupted .mp3 | Job ends with a reason; nothing shown as complete | Accepted (4) | Accepted (4) | Say that the file may be broken, i.e., that the problem is the file and not the app; give a more specific reason |
| S1-5 Regenerate with two guitars | New job; two transcribed guitars | Not tested (no test data prepared) | Accepted (3) | Having to pick the same MP3 again was confusing; reuse the uploaded file |
| S1-6 Regenerate with no guitar | Blocked with an explanation | Accepted (3) | Accepted (5) | "Guitar part looks wrong?" banner hard to find on the result screen |
| S2-1 Keyboard generated and marked | Keyboard part marked AI-generated | Accepted (3) | Not tested | The mark appears when the piano chip is tapped, but the piano chip needed scrolling from the first ("All") view |
| S2-2 Transcribed part not marked | No AI mark on a transcribed part | Accepted (5) | Accepted (5) | Tester 2 checked another transcribed part |
| S3-1 Other tabs while processing | Stage and percentage kept | Accepted (5) | Accepted (5) | |
| S3-2 Retry after forced failure | Reason and Retry; same song runs again | Accepted (5) | Accepted (5) | |
| S3-3 Rejected 10-second clip | Reason with "New score"; removed from the list | Accepted (5) | Accepted (5) | |
| S4-1 Reopen from the Library | Same result opens without reprocessing | Accepted (**2**) | Accepted (5) | Saved results reopened correctly, but a finished result that was not saved to the Library disappeared after signing out; save automatically, or at least warn when signing out |
| S4-2 Other user cannot open | Not visible to user B | Accepted (no rating) | Not tested | Tester 2 confirmed only indirectly: a band one has not joined cannot be opened at all |
| S5-1 Share with the band | B opens the same score and audio | Accepted (3) | Accepted (5) | Works, but having to save a finished score to the Library first was unintuitive |
| S5-2 Invalid invite code | Error; not joined | Accepted (5) | Accepted (5) | |
| S5-3 Non-member cannot open | Not visible to user C | Accepted (5) | Not tested | Same indirect check as S4-2 |
| S5-4 Full band (8 members) | "Band is full"; not joined | Accepted (5) | Accepted (5) | |
| S5-5 Personal result cannot be shared | No band sharing offered | Accepted (5) | Accepted (5) | Make band sharing a visible button rather than an item in ⋮ |

**Overall comments.** Tester 1: the idea is useful, but one song takes long, especially with two testers at once, which may be a problem in beta testing; the UI needs a tutorial, and core actions should not be hidden in the ⋮ menu. Tester 2: features work well; some failure messages could be clearer; show a button to move the result to the Library right away, because users do not expect to save it separately and cannot find the button.

**Problems the team observed during the sessions.** Team members watched the testers and wrote down every problem, sorted by how much it blocks use (team notes of 2026-11-16). They overlap with the testers' comments but add layout problems on the two phones.

| Class | Problem observed | Handled in |
|---|---|---|
| Severe (function) | Signing out and in again empties In Progress, both running and finished songs; a finished song not saved to the Library is lost | Automatic saving; warning when signing out during processing (PR #27) |
| Major (UI) | Personal mode plays the whole original recording | Plays the chosen instrument only (PR #27) |
| Major (UI) | Core actions (save, band sharing, regenerate) are inside the ⋮ menu | Automatic saving; Library selection mode; regeneration removed |
| Major (UI) | Content needs scrolling: the piano chip on the result screen, the guitar notice on the lineup screen | Fixed instrument grid; smaller lineup area with auto-scroll |
| Major (UI) | Notices are hard to read ("Guitar part looks wrong?", "Guitar 1 first") | Regeneration notices removed; notices larger with an orange border |
| Major (UI) | In the full-score view the highlighted bar is one bar off the audio | Open (F3) |
| Major (UI) | One instrument per member at sign-up and one role per band; two guitarists both shown as "my part: Guitar 1" | Several instruments per member when joining a band; "my part" label removed (PR #27) |
| Minor (UI) | Check mark cut off on the band lineup screen; first line of "How ROCKY makes scores" cut off on the S22; third onboarding slide cut off on the S23 Ultra; "Guitar 2" written vertically on shared scores (S22) | Layouts fixed (PR #27) |
| Minor (UI) | The rating page is almost invisible at the end of a long score | Page swiping; rating page after the last page (PR #27) |
| Minor (UI) | The play bar sits above the score; personal mode follows the score line by line | Play bar at the bottom (PR #27); bar-by-bar following open (F3) |
| Minor (function) | Choosing the same file again to regenerate is awkward; failures of a renamed .xlsx or a clip under 30 seconds should be reported faster | Regeneration removed; files checked in the app before upload (PR #27) |

</details>

#### TA review of the UAT sheet

The TA reviewed the draft sheet with a demonstration of the app and asked for changes to the sheet and the app.

| TA feedback | What we did |
|---|---|
| Separate test data (accounts, existing DB state, input files) from user actions (choosing the lineup, uploading) | To do in the final sheet: lineup choices move to the User Action column (F5). |
| Name the actual test song and its instruments for each step, with file or folder names, so testers do not need musical knowledge | To do in the final sheet: the song used in each step instead of descriptions such as "a song without piano" (F5; also decided in the team meeting of 2026-11-18). |
| Make the expected result checkable: explain transcribed vs generated parts and how to compare a part with the matching passage of the original | To do in the final sheet: describe the ✨ mark in the expected result, and add a step that plays the matching passage of the original next to the score (F5). |
| Regenerating accepts a different song than the original upload; guitar count "0" should read "none" | Regeneration was removed (2026-11-18), so both problems no longer exist. |
| Check unsupported files (e.g., PDF, Excel) early, with a message that explains the cause and the next step | The picker offers audio files only; picked files are opened in the app before upload, and corrupted or non-audio files are rejected with the reason (`AudioCheck.kt`). |
| Make AI-generated parts easier to identify; add a tutorial; offer a pre-generated example because processing takes long | The ✨ meaning is shown when a chip is tapped and in the result guide; tutorials were added (4.0.1). A pre-generated example was not added (the demo results were removed on 2026-11-11); open (F9). |
| Measure GPU utilization and VRAM during processing to support a request for more GPU resources | Not yet measured (F6). |

#### Key findings and changes made

The team discussed the results on 2026-11-18. The changes were implemented in PR #27 (app and server, merged into `app/my-band` on 2026-11-20, CI passed) and PR #29 (pipeline, merged into `ml/unified-pipeline`).

| UAT finding | Source | Change | Status |
|---|---|---|---|
| A finished result had to be saved to the Library separately, and unsaved results were lost after signing out | S4-1 (2), S5-1 (3), both overall comments | Completed results are saved to the Library automatically; the In Progress card shows "Done · saved to Library"; signing out while songs are processing shows a warning | Implemented (PR #27) |
| Saving and band sharing were hidden in the ⋮ menu | S5-5, both overall comments | Library selection mode ("Select" or long-press) with Delete and Share with band for several songs at once; each song's ⋮ only renames | Implemented (PR #27) |
| The AI-generated piano part needed scrolling to find | S2-1 (3) | Fixed instrument grid without scrolling; ✨ meaning shown on tap and in the result guide | Implemented (PR #27) |
| Regenerating needed the same file again, and its banner was hard to find | S1-5 (3), S1-6 (3), TA | Regeneration removed. When ROCKY finds no guitar and two are requested, one guitar is generated with the notice "the original has no guitar, so one guitar part was made" instead of failing | App and server implemented (PR #27); pipeline in PR #29, not merged |
| Failure reasons should say the file is broken | S1-4 (4, 4) | Corrupted, non-audio and ≤ 30-second files are rejected right after picking; server failures show the reason in a pop-up and leave the list; Retry only for connection problems | Implemented (PR #27) |
| Features are hard to discover; a tutorial is needed | Tester 1 overall | Result-screen guide (5 pages) and "How to use" in ⋮ | Implemented (PR #27) |
| Text cut off on the S22 and S23 Ultra (lineup screen, Home, onboarding, shared scores) | UAT session on the S22 and S23 Ultra | Smaller lineup area, auto-scroll to the guitar notice, wrapping fixes, slide height fitted to the longest slide | Implemented (PR #27) |
| Processing felt slow with two testers at once | Tester 1 overall | Measure again, separating GPU wait time from processing time (NFR-04) | Open (F6) |

The changes in PR #27 were checked by the CI suites (2.2: 104 unit, 24 emulator and 134 server tests passing) and by the team on the S22 and S23 Ultra. The server-side parts (profile photos, several instruments per member, rating comments) go live with the server deployment (F1), and the one-guitar notice with PR #29 (F2).

#### Follow-up actions

| ID | Action | Owner | When | Final status (2026-12-11) |
|---|---|---|---|---|
| F1 | Deploy the server from `app/my-band` to both SGS workspaces (profile photos, several instruments per member, comments and the one-guitar notice depend on it) | Chaeyeon Kim | Before the Iteration 4 demo | Done: the `app/my-band` server ran UAT cycle 2 (4.3), the alpha and the beta on gpu22 |
| F2 | Review and merge PR #29, deploy it to both volumes, and check it against the guitar-count detection branches (`feat/guitar-count-*`) | Jaewook Park | Iteration 5, week 1 | Done: PR #29 merged on 2026-11-21; the one-guitar notice was accepted in UAT cycle 2 (4.3) |
| F3 | Fix the one-bar offset in the full-score view and bar-by-bar following in personal mode | Soonhyung Hong, Jaewook Park | Iteration 5, week 1 | Done: PRs #33–#35 merged on 2026-11-20 (4.0.1) |
| F4 | Team check of the server-side changes and the one-guitar notice on both phones after F1 and F2 | Team | After F1–F2 | No separate record of this check; the one-guitar notice was then checked in UAT cycle 2 (4.3) |
| F5 | Final UAT sheet: actual song and file per step, test data separated from user actions, steps for AT5, the one-guitar notice (replacing S1-5/S1-6), in-app file rejection (S1-4), automatic saving (S4-1) and Library sharing (S5-1); re-run with external testers, preferably band-club members | Team | Iteration 5 (with alpha testing) | Done for the sheet (4.3: 22 steps with songs, files and the new steps). Cycle 2 was run with one student of another team and the TA, not band-club members; band-club members were recruited for the beta instead (5.2) |
| F6 | Measure NFR-04 on 3-minute songs (median, 90th percentile, failures; GPU wait reported separately) and GPU utilization and VRAM per stage for the TA | Jaewook Park, Chaeyeon Kim | Iteration 5, week 1 | Done: on the 15 songs completed in the alpha, median 5.0 min, 90th percentile 8.6 min ([Requirements and Specifications](Requirements-and-Specifications), NFR-04); GPU utilization and memory per stage measured on 2026-12-11 (3.2, Iteration 5: MuScriptor 86–90% mean, 22.3 GB peak); waiting time and failure rate come from the beta job records (5.2) |
| F7 | Add a UI test for the lineup and band screens (PR #36 already added tests for the new data and logic code) | Chaeyeon Kim, Soonhyung Hong | Iteration 5 | Done: UI tests for the band and lineup screens and 'Report a problem' (15 tests, 2026-12-11; 2.2, final status) |
| F8 | Keep in-progress songs after signing out (needs a server-side job list per user); only the warning exists now | Chaeyeon Kim | Not scheduled | Team decided not to do it; only the warning when signing out during processing remains. (Since PR #93, 2026-12-05, the server adds a finished song to its owner's Library itself, even if the app was closed.) |
| F9 | Decide whether to offer a pre-generated example result | Team | Iteration 5 | Team decided not to offer one |

### 4.3 Results (Iteration 5, UAT cycle 2)

**42 of 44 steps accepted, 0 failed, every rating 5/5 (cycle 1: 43 of 54, mean 4.67).** Per-requirement results and the release plan are in the [UAT Cycle 2 Analysis Report](UAT-Cycle-2-Analysis-Report).

<details>
<summary>Sessions, sheet changes and step counts (same as the analysis report, Sections 1–2)</summary>

#### Sessions and testers

| Session | Date | Tester | Device |
|---|---|---|---|
| In-class UAT, cycle 2 | 2026-11-23 | Tester 1 (Team 14, not a team member) | Galaxy S23 |
| In-class UAT, cycle 2 | 2026-11-23 | Course TA | Galaxy S22 |

Each tester ran every step alone on one phone; the two testers did the band steps together. Songs are named A–D and files X1–X3 in the sheet; they were copied to both phones before the session (file picker → Audio → 알 수 없음 → ROCKY_UAT2).

#### Changes to the sheet since cycle 1

Cycle 1 findings F5 and the TA's review (4.2) were applied:
- Each step names its song and the band lineup, and test data is separated from user actions.
- Steps removed: regeneration by guitar count (the feature was removed), a forced server failure, and a full eight-member band.
- Steps added: playback with the bar highlight and part switching (AT5, missing in cycle 1), file checks right after picking (X1 corrupted, X2 20 seconds, X3 PDF), a solo-practice song, an original piano part that must not be marked AI-generated, a generated second guitar, the warning when signing out during processing, and another user's results not being visible.
- 22 steps in five requirements (cycle 1: 18).

#### Results

| Measure | Tester 1 | TA | Both |
|---|---|---|---|
| Steps accepted | 22 / 22 | 20 / 22 | **42 / 44** |
| Steps not tested | 0 | 2 (solo practice song D, sharing a personal result) | 2 |
| Steps failed | 0 | 0 | **0** |
| Mean satisfaction (1–5) | 5.0 (22) | 5.0 (20) | **5.0 (42 ratings)** |
| Ratings of 3 or lower | 0 | 0 | **0** |

**Cycle 1 compared with cycle 2** (cycle 1 counts the TA's review session as well as the two in-class testers)

| Measure | Cycle 1 (2026-11-16, 11-18) | Cycle 2 (2026-11-23) |
|---|---|---|
| Testers | 3 | 2 |
| Steps accepted | 43 / 54 | 42 / 44 |
| Steps failed | 0 | 0 |
| Mean satisfaction | 4.67 (40 ratings) | 5.0 (42 ratings) |
| Ratings of 3 or lower | 5 (lowest 2) | 0 |

The steps that check the cycle 1 changes were all accepted and rated 5 by both testers: automatic saving to the Library (S1-1), the warning before signing out during processing (S4-1), Library selection and sharing (S5-1), the ✨ mark on the first result screen (S2-1), and the file checks right after picking (S1-4 to S1-6).

</details>

#### Findings and changes made

| Finding | Source | Change | Status |
|---|---|---|---|
| A Library song's ⋮ menu should offer Rename / Delete / Share | Tester 1, S5-5 | ⋮ on each Library song: Rename, Delete (with confirmation), Share with band (greyed out for personal-practice results) | Implemented (PR #47) |
| With airplane mode on, the job kept going and the progress kept rising; "Retry" was not needed | Tester 1 and TA, S3-3 (severity 4, minor) | When the phone loses its connection, the job is cancelled at once with "Make it again from Home"; the app asks the server to drop the job when the connection returns, and the server cancels any job that nobody has asked about for 180 s (`ROCKY_ABANDON_SEC`, separate watcher thread) so the GPU queue is freed. AT4 wording updated accordingly | Implemented (PR #47) |
| The progress only rose when the user came back to the In progress tab | Team, after the session | Progress is advanced by the job list every 0.1 s, so it keeps rising on any tab | Implemented (PR #47) |
| Long scores are slow to page through | Team, after the session | Tap the page number to jump to a page; press and slide to flip pages quickly | Implemented (PR #47) |
| Whether a personal-practice result was generated was not shown | Team, after the session | "✨ AI-generated because the song has no such instrument" on the result screen and in the Library | Implemented (PR #47) |
| The result guide reopened every time a song was opened; a saved `http://` server address could not connect after the HTTPS change | Team, phone check after PR #47 | The guide opens once after install (with "Don't show again"); a saved public address is upgraded to `https://` | Implemented (PR #51) |

PR #47 was checked by CI (build, server and `android-e2e` jobs; 163 server tests, including 6 for abandoned jobs) and on the team's S22.

## 5. Alpha & Beta Testing

### 5.1 Plan

The full plan for the beta week is the [Beta Testing Plan](Beta-Testing-Plan) page (version 1.0, submitted 2026-11-29; changes are listed in its change log). This section summarizes it. The draft written in Iteration 4 is kept at the end of this section, with what changed and why.

**Alpha (in class, 2026-11-30)**
- **Participants and setting:** four students from other teams, assigned by the course; in class, with the build registered on One Store and team members present.
- **Scenarios and what is recorded:** five scenarios S1–S5 based on the UAT stories (S1 generate scores for my band: AT1; S2 a missing instrument part: AT2; S3 track generation while using the app: AT4; S4 keep and reopen my scores: AT6; S5 share scores with my band), then free use. Each tester filled in the team's alpha sheet: completion of each scenario (success unaided, success with help, failed, not tested), the System Usability Scale (SUS), five questions on processing time, score quality, the AI-generated part, the guitar count and intention to use, and free comments. The alpha test was also the rehearsal of the server-side telemetry (5.3); the alpha testers' data is not used in the beta results.

**Beta (in the wild, 2026-12-07 – 12-11)**
- **Release and participants:** v1.11 (`147f06b`) on One Store, server on gpu22; at least 5 and a target of 8 band-club testers plus 4 in-class testers ([Beta Testing Plan 2](Beta-Testing-Plan#2-participants-and-distribution)).
- **Questions and criteria:** Q1–Q4 with success criteria S1–S4 ([Beta Testing Plan 1, 3.3](Beta-Testing-Plan#1-beta-questions)); results in 5.2.
- **Feedback and bugs (alpha and beta):** in-app rating and "Report a problem"; every bug a GitHub Issue with severity and priority, Critical fixed or worked around within 24 hours ([Beta Testing Plan 6](Beta-Testing-Plan#6-feedback-and-bug-handling)). *Changed after the beta:* the post-beta interviews were not held; the round 2 written interviews (3.2) serve instead.

<details>
<summary>Beta, feedback and bug handling as summarized before the beta (full text)</summary>

**Beta (in the wild, 2026-12-07 – 12-11)**
- **Release:** the Android app on One Store (review passed on 2026-11-25), built from `app/my-band`; the update with the revised privacy notice and the app-side telemetry is released by 2026-12-06. Release used in the beta: `ROCKY-v1.11-release.apk` (versionName 1.11, versionCode 12), built from `app/my-band` at `147f06b` (PR #107, 2026-12-06). Server: gpu22, reached through the public HTTPS entrance, up to four songs at a time.
- **Participants and schedule:** at least 5 and a target of 8 recruited testers outside the course (members of university band clubs who play guitar, bass, keyboard or drums and have an Android phone; first from the needs-survey respondents who left contact details, then through band-club group chats), plus the 4 in-class testers assigned by the course, reported separately. Team accounts are excluded. Testers use their own phones with no team member present. One reminder on 12/09; data extraction and analysis on 12/12.
- **Beta questions and success criteria:** Q1 where users get stuck or give up, Q2 whether the progress display matches the processing, Q3 which errors stop users, Q4 how usable the AI results are; criteria S1–S4 with thresholds (5.3).

**Feedback and bug handling (alpha and beta)**
- **Feedback:** inside the app: the star rating and optional comment on the last page of each score (score quality), and "Report a problem" from a score's ⋮ menu or My info (problems while using the app). Rating comments are grouped into themes by two members independently. After the beta week (12/12–12/13), short interviews with 3–5 testers are held to interpret the usage data, as the Iteration 5 announcement asks (Beta Testing Plan 6.1, updated on 2026-12-04). *Changed after the beta:* these interviews were not held; the second round of written interviews on the final pipeline (3.2) is used for feedback on score quality (5.2).
- **Triage:** every bug becomes a GitHub Issue (labels `beta`, severity, priority, component); one member on duty per day triages new reports, failed jobs and abandoned jobs. Severity: Critical (crash, ANR, data loss, wrong or missing output files, another user's results visible, server down), Major (a core task cannot be completed or a feature gives a wrong result), Minor (cosmetic or confusing, with a workaround). Priority: P0 every Critical bug, fix or workaround within 24 hours; P1 Major bugs in the core task, during the beta if possible; P2 the rest, before the final release if time allows.
- **Fix verification:** a test that fails before and passes after, CI green; the steps repeated on a phone with the fixed build or server; server and pipeline fixes deployed with the team's procedure (backup, rollback, recorded with `record_deploy.sh`); app fixes shipped as a One Store update; a crash must not recur on the new app version in Crashlytics. All Critical issues are closed before the final release (2026-12-13).

</details>

<details>
<summary>Original draft (Iteration 4) and what changed</summary>

| Draft (Iteration 4) | Final plan | Why |
|---|---|---|
| Alpha: 3–5 testers from other teams or the TAs; AT1–AT7 and free exploration | 4 students assigned by the course; scenarios S1–S5 from AT1, AT2, AT4, AT6 and sharing, plus SUS and five questions | The course assigned the alpha testers. AT7 (export) was removed from the app |
| Beta release: APK on a GitHub Release (tag `v1.0-beta`) | One Store | The course requires One Store registration (announcement of Iteration 5) |
| About 10 band-club members from the needs survey | At least 5, target 8, recruited first from the needs survey and then through band clubs; anyone installing from One Store is also counted | The One Store listing is public: it cannot be limited to invited testers (Beta Testing Plan 2.3) |
| Feedback with a Google Form and short interviews; bugs as GitHub Issues | In-app rating and "Report a problem"; telemetry; short interviews after the beta; bugs as GitHub Issues | A report saved next to the job records can be linked to the job, account and app version (Beta Testing Plan 6.2) |

The draft as written in Iteration 4:

> **Alpha** — Participants and setting: 3–5 testers from other teams or the TAs, in person, with a team member observing. Scenarios: user stories AT1–AT7, then free exploration. We record task completion, time taken, points of confusion, and errors.
>
> **Beta** — Release: APK attached to a GitHub Release (tag `v1.0-beta`), with the matching commit and release date. Participants and schedule: about 10 members of university band clubs, recruited from respondents to our needs survey who left contact details. Testing period of about one week.
>
> **Feedback and bug handling (both)** — Feedback is collected with a Google Form and short interviews. Bugs are filed as GitHub Issues. Severity: Critical (crash, data loss, wrong output files), Major (a user story cannot be completed), Minor (cosmetic). All Critical issues are fixed before the beta release and the final release. A fix is verified by re-running the related tests and the user story.

</details>

### 5.2 Results

#### Alpha testing (2026-11-30)

**19 of 20 scenarios completed unaided, none failed; SUS mean 83.8.**

**Setting.** In-class alpha test with the build registered on One Store. Four students from other teams, assigned by the course, tested the app. Each tester filled in the team's alpha sheet: five scenarios (S1–S5: AT1, AT2, AT4 and AT6 from the UAT stories, and band sharing, US-13, which has no UAT story), the System Usability Scale (SUS), five additional questions and free comments. The team's server on gpu22 processed up to four songs at a time.

<details>
<summary>Result of each scenario per tester</summary>

| Scenario | Tester 1 | Tester 2 | Tester 3 | Tester 4 |
|---|---|---|---|---|
| S1 Generate scores for my band | Success, unaided | Success, unaided | Success, unaided | Success, unaided |
| S2 Generate a missing instrument part | Success, unaided | Not tested (no test song without keyboard) | Success, unaided | Success, unaided |
| S3 Track generation while using the app | Success, unaided | Success, unaided | Success, unaided | Success, unaided |
| S4 Keep and reopen my scores | Success, unaided | Success, unaided | Success, unaided | Success, unaided |
| S5 Share scores with my band | Success, unaided | Success, unaided | Success, unaided | Success, unaided |

</details>

All four testers rated their match with the target user 4 of 5, and none had used a similar app before.

| Measure | Result |
|---|---|
| SUS score | 77.5, 87.5, 80.0, 90.0 → **mean 83.8** (above the commonly used average of 68) |
| SUS items all four agreed on | "Most people would learn to use this app very quickly" (all 5); functions well integrated (4–5); not unnecessarily complex (1–2) |
| Q1 Time from Start to scores | about 5 to 10 minutes; two testers found it slow, two found it acceptable because the progress and time left were shown |
| Q2 Accuracy and playability of their own instrument's score (1–5) | 4, "mostly well transcribed", 4, 5 |
| Q3 Fit of the AI-generated part (1–5) | 5, not tested, 3, "fits fairly well but a bit simple" |
| Q4 Guitar count matched the recording | yes for all three who checked |
| Q5 Would use ROCKY instead of the current method | Yes or yes for songs without published scores (all four); one would still buy a published score when one exists |

What testers liked (translated): a clean UI and clear UX writing ("neat, like Toss"); progress with percentage and time left ("less frustrating because it is transparent"); the playing position following on the score; free scores, including for live versions that rarely have published arrangements.

**Findings and changes made**

| Finding | Source | Change |
|---|---|---|
| Some piano passages are hard to play with two hands (wide spreads, many notes at once); extracting the chords first could correct wrong notes | Tester 2 (S1, Q2), tester 1 (Q2) | Keyboard notes are ranked against chords estimated from the audio, with the MIDI-derived chords where the audio is unclear (Jaewook Park, PR #83, merged; checked by listening in a development experiment, 3.2). The keyboard score is written as one two-hand grand staff, at most 4 notes in the right hand and 3 in the left: on a sample song, clef changes 71 → 0 and bars with several voices 97 → 0 (PRs #56, #74). The same clean-up of rests and playability is applied to guitar and bass |
| Tap a place on the score to move playback there | Tester 3 (S2) | Tapping a bar starts playback from that bar, keeping the play or pause state (PR #77) |
| Guitar-count model | Alpha job records (`experiment_jobs`) | During the alpha period each song used one of three guitar-count models; the four-score ExtraTrees model is now the default for new jobs (PRs #75, #76; 3.2) |
| Processing feels slow | Testers 2 and 3 (Q1) | Up to four songs run at once on gpu22 (PR #50). Stage times and song length are recorded for every beta job (PRs #68, #69) to report waiting and processing time separately |
| Scores are usually read on a tablet or paper; PDF export would help | Tester 4 | Not changed for the beta. The two-page view on wide screens (PR #52) covers Fold phones and tablets; export was removed on 2026-11-13 and stays out of scope |
| "Personal practice → keyboard" could be read as an accompaniment score for the whole song | Tester 4 | Not changed in the final release |
| One network error at the start of S3 although data was on | Tester 3 | Connection loss now cancels the job at once with a clear message (4.3); the event is recorded in the beta telemetry to check how often it happens |

<details>
<summary>Usage data recorded in the alpha test (rehearsal of the beta telemetry)</summary>

**Usage data recorded in the alpha test.** The alpha test was the rehearsal of the server-side telemetry (5.1). On 2026-12-04 the job records of 2026-11-30 were read from a read-only copy of the server database (`experiment_jobs`):

| Check | Result |
|---|---|
| Jobs created on 2026-11-30 (14:02–16:26 KST) | 16: 15 complete, 1 cancelled, none failed |
| State, start and end time, processing seconds, input audio length, start and end of each pipeline stage, account, mode (PRs #68, #69) | Recorded for 16 of 16 jobs |
| Guitar-count model and prediction | Prediction recorded for the 11 jobs that ran the guitar-count stage; the other 5 (4 complete jobs without that stage and the cancelled job) have none |
| "Report a problem" submissions (PR #67) | 0 that day |

App events (I5), the request log (I8, PR #78, merged on 2026-12-02) and Crashlytics (I7) were not in place at the alpha test, so they were not checked there (status in 5.3).

</details>

#### Beta testing (2026-12-07 – 12-11)

**Result:** the service met every reliability and output criterion (22/22 songs complete, 0 crashes and ANRs, availability 99.9%, outputs and parts 100% valid), but two participation criteria failed: 8 of 12 users got a score (S1-a, 67%) and only 2 results were rated (S4-c).

- **Release:** `ROCKY-v1.11-release.apk` on One Store (1.11, versionCode 12), built from `app/my-band` `147f06b` (PR #107). Version numbers and release secrets are added only at build time, so the repository keeps 1.0 / 1. The app code at `30eb681` is the same (PR #111 changed only the server). Server on gpu22; pipeline `354f26c`.
- **Period:** 2026-12-07 – 12-11, as planned.
- **Data:** `server/ops/beta_extract.py` on the gpu22 database (2026-12-12; account numbers only), Firebase Crashlytics (1.11 (12)), and read-only output checks for S4-d/e (method in the [Release Readiness Report](Release-Readiness-Report), 3.2).
- **Who is analyzed:** all 12 accounts active in the week: 4 in-class testers and 8 external testers (10 created during the week, 2 before it). No team account was active.

<details>
<summary>Participation and flow (Q1): accounts at each step</summary>

**Participation and flow (Q1)**

| Step (app events) | Accounts that reached it (of 12) |
|---|---|
| Signed up (10) or signed in (2) | 12 |
| Chose a mode | 12 |
| Chose instruments | 11 |
| Picked a file | 8 |
| Upload finished | 8 |
| Song complete | 8 |
| Opened a result | 8 |
| Played a score | 8 |
| Sent a rating | 2 |

The largest drop-off is before picking a file: 4 accounts never picked a song. Everyone who picked a file got, opened and played a complete score. No file was rejected.

</details>

**Results against the success criteria**

| ID | Criterion | Result | Verdict |
|---|---|---|---|
| S1-a | ≥ 80% of active users obtain a complete score | 8 of 12 (67%) | ❌ Not met |
| S1-b | Job success rate ≥ 90% | 22 of 22 complete (100%) | ✅ Met |
| S1-c | False rejections ≤ 5% | 0 rejections of 22 songs | ✅ Met |
| S1-d | Drop-off per step | table above | Reported |
| S2-a | Processing time for a 3-minute song, 90th percentile ≤ 10 min | 6.5 min (median 4.2, maximum 8.2; songs of 2.6–5.5 min, median 4.0 min) | ✅ Met |
| S2-b | Wait before processing starts | 0 s for every job (queue time is recorded inside processing time, so S2-a includes it; [Release Readiness Report](Release-Readiness-Report) 2.7) | Reported |
| S2-c | Jobs left while the shown progress stood still for more than 2 minutes | Not measurable as planned (`progress_shown` logs stage changes only; [Release Readiness Report](Release-Readiness-Report) 2.7). Closest: 14 "left the app" events on 10 jobs, 10 during transcription, 1 more than 2 min after the last stage change; all 10 jobs completed | Reported |
| S3-a | ANR rate < 1% | 0 ANRs (Crashlytics, 1.11 (12), 2026-12-07 – 12-11) | ✅ Met |
| S3-b | Crashes | 0; crash-free users and sessions 100% (Crashlytics, 1.11 (12)) | ✅ No crash |
| S3-c | Server availability ≥ 95% of health checks | 99.9% (1,438 of 1,440 five-minute slots with a `GET /health` 200 in the request log, as in the [Release Readiness Report](Release-Readiness-Report) 2.7); no down alert | ✅ Met |
| S4-a, S4-b | Median rating ≥ 3; ≤ 30% rated 1–2 | 2 ratings, both 5 stars | Indicative (S4-c not met) |
| S4-c | ≥ 10 ratings | 2 (rating rate 2 of 22 complete songs, 9%) | ❌ Not met |
| S4-d | Complete jobs whose outputs are valid ≥ 95% | 100% (22/22): 22 MIDI, 105 PDF and 34 GP5 files open; MP3 not checked (kept 24 h only) | ✅ Met |
| S4-e | Delivered guitar, bass and keyboard parts playable by the T6 rules ≥ 95% | 100% (56/56: 23 guitar, 16 bass, 17 keyboard) | ✅ Met |

Funnel and feature use in detail: [Release Readiness Report 2.3 and 2.6](Release-Readiness-Report#23-usage-and-the-funnel-q1).

<details>
<summary>Other measures (songs per account, modes, guitar count, band and feature use, errors, API)</summary>

**Other measures**

| Measure | Result |
|---|---|
| Songs per account (M2) | 22 songs from 8 accounts (9, 4, 2, 2, 2, 1, 1, 1), every day of the week |
| Mode and instruments (M11) | band 16 (two guitars in 7), personal 6 (drums 4, bass 1, keyboard 1) |
| Guitar count (M21) | ExtraTrees model on 15 of the 16 band songs: 2 guitars 9, 1 guitar 6 |
| Band use (M13) | 3 bands created, 2 members joined, 6 scores shared, by 5 accounts |
| Feature use (M20) | Library opened by 9 accounts, the guide by 11, part switching and page turning by 6; key change was not used |
| Errors shown (M18) | 2, one account: an upload cut by a connection reset, then a failed score download |
| API (M19) | 6,235 requests, 0 server errors (5xx), 41 client errors; median 2 ms, 90th percentile 8 ms |
| "Report a problem" (US-18) | 0 reports |

</details>

**Feedback.** One rating comment: the score display is clear (translated). The planned post-beta interviews were not held; the round 2 written interviews on the final pipeline (3.2: 7 answers, all 4.5–5) serve as the score-quality feedback.

**Reading the results.**
- **Reliable:** every song finished within NFR-04, with no server error, crash or ANR, and every output passed the automated checks. These checks cover file validity and playability rules, not accuracy or player satisfaction.
- **Participation is the gap:** 4 of 12 accounts stopped before picking a song, and 2 ratings are too few to judge score quality; the written interviews remain the evidence for it.
- **Next to look at:** the step before picking a file (Beta Testing Plan, Q1). The data does not show why users stopped there.

**Bugs found during the beta**

| Bug | Found | Severity | Fix |
|---|---|---|---|
| A shared score showed blank to other members when the sharer's phone had not opened it yet (no job number on the shared entry, after PR #93) | 2026-12-08 | Major (wrong result) | Server fills the job number from the sharer's Library and repairs old entries ([PR #111](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/111), merged 2026-12-08; `test_share_job_id.py`, 5 tests: 4 in the PR description plus 1 added in review, `3ce1b07`) |

No other bug was found or reported, and no Critical issue.

### 5.3 Telemetry (Iteration 5)

**Every planned data source was in place by 2026-12-04, before the beta.** The second table maps each beta question to its metrics, success criteria and user stories; results are in 5.2.

Details, event lists and privacy handling are in the [Beta Testing Plan](Beta-Testing-Plan), Section 3; this section summarizes what we collect, what we track and how it relates to the user stories in the [Requirements and Specifications](Requirements-and-Specifications).

**Usage data collected**

| Source | What it records | Instrumentation | Status (2026-12-04, `app/my-band`) |
|---|---|---|---|
| Job records (`experiment_jobs`) | One row per job, also failed, rejected and unrated ones: account and mode, created / started / finished time, processing seconds, input audio length, start and end of each pipeline stage, failure code, rejection reason, guitar-count model and prediction | I1, I2, I6 | In place (PRs #59, #68, #69) |
| Ratings, Library, bands (`ratings`, `works`, `bands`, `band_members`, `shared_scores`) | Star ratings and comments; each member's saved scores with mode; bands, members and shared scores, with times | – | In place (PRs #24, #55) |
| App events (`app_events`, `POST /events`) | One event per step of the main flow (open, sign-up/login, mode, instruments, file picked or rejected, upload, progress shown, leave/cancel/retry, result opened, playback, page turn, key change, rating, Library, band features, errors shown), with account number, app version, device and OS; no email, nickname, audio or file name | I5 | In place: server (PR #78); app (PR #88, reverted in #90 and merged again with review fixes in #91 on 2026-12-04) |
| Request log (`request_log`) | Route, status code and duration of each API request | I8 | In place (PR #78) |
| Bug reports (`bug_reports`) | "Report a problem" from the app (US-18), with screen, app version, device and job | I10 | In place (PR #67) |
| Crashes and ANRs (Firebase Crashlytics) | Stack trace, device, OS, app version and current screen | I7 | In place (PR #89, merged on 2026-12-04) |
| Server log and Pod status | API log and Pod status changes copied to the volume every minute, query values masked, kept 14 days | I3 | In place (PR #71) |
| Health check | `GET /health` through the public entrance every 5 minutes, from gpu05, with Slack alerts | I4 | In place (PR #86); release check done on 2026-12-03 |
| Extraction | Beta-week rows of all sources to CSV, accounts by number only | I9 | In place (PR #71) |

**Metrics, success criteria and the user stories they check**

| Beta question | Metrics (Beta Testing Plan 3.3) | Success criteria | User stories |
|---|---|---|---|
| Q1. Where do users get stuck or give up? | Funnel from app events (M1), jobs submitted (M2), job success rate (M3), input rejections (M4), users with a complete score (M5), mode and instruments (M11) | S1-a ≥ 80% of active users obtain a complete score; S1-b job success rate ≥ 90%; S1-c false rejections ≤ 5%; S1-d drop-off per step (reported) | US-01 choose mode and lineup, US-02 upload a song, US-03 get parts, US-16 practice one instrument, US-10/US-11 sign in and create an account |
| Q2. Does the progress display match the processing? | Processing time (M8), wait time (M9), progress gap (M10), abandoned jobs (M14) | S2-a processing time for a 3-minute song, 90th percentile ≤ 10 minutes (NFR-04); S2-b, S2-c reported | US-15 track progress, US-08 retain an in-progress request |
| Q3. Which errors stop or surprise users? | Failures by error code (M3), server availability (M15), crashes (M16), ANR rate (M17), errors shown (M18), API response time (M19) | S3-a ANR rate < 1%; S3-b every crash filed as Critical; S3-c server availability ≥ 95% | US-02 (rejections), US-15 (failure and retry), US-18 report a problem, all stories (stability) |
| Q4. How usable are the AI results? | Star ratings (M6), rating rate (M7), guitar-count decision (M21) | S4-a median rating ≥ 3; S4-b ≤ 30% rated 1–2; S4-c ≥ 10 ratings; S4-d ≥ 95% of complete jobs with valid outputs (as T4); S4-e ≥ 95% of parts playable (as T6) | US-03 get parts, US-04 read scores, US-05 TAB, US-17 rate a result |
| Feature use (secondary) | Key change (M12), band use (M13), feature events per active user (M20) | reported | US-06 listen, US-07 reopen, US-12 form a band, US-13 share with my band |

A rate criterion is judged pass or fail only on at least 20 jobs (or 20 delivered parts) or 5 active users; with fewer it is reported as indicative (Beta Testing Plan 1).

**Results.** In 5.2 (beta testing): met: S1-b, S1-c, S2-a (22 jobs, no failure or rejection, 90th percentile 6.5 minutes for a 3-minute song), S3-a and S3-b (no ANR or crash), S3-c (99.9% of 5-minute slots), S4-d (22/22 jobs with valid outputs) and S4-e (56/56 playable parts); not met: S1-a (67%) and S4-c (2 ratings); S4-a and S4-b are indicative.
