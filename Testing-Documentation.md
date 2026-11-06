**Contents**
- [0. Overview](#0-overview)
- [1. Test Responsibility & Schedule](#1-test-responsibility--schedule)
- [2. Unit & Integration Testing](#2-unit--integration-testing) — [2.1 Plan](#21-plan) · [2.2 Results](#22-results)
- [3. AI Module Testing](#3-ai-module-testing) — [3.1 Plan](#31-plan) · [3.2 Results](#32-results)
- [4. Acceptance Testing](#4-acceptance-testing) — [4.0 Heuristic evaluation](#40-heuristic-evaluation-iteration-3) · [4.1 Plan](#41-plan-iteration-3-final) · [4.2 Results](#42-results)
- [5. Alpha & Beta Testing](#5-alpha--beta-testing) — [5.1 Plan](#51-plan-draft) · [5.2 Results](#52-results)

> Team 3 (ROCKY) · Last updated: 2026-11-06 (Iteration 3)

## 0. Overview

ROCKY turns a band song (audio file) into sheet music for every instrument in the user's band. Parts that are in the original song are transcribed; a part for an instrument the original song does not have is generated.

In Iteration 3 the Android app is connected to the AI pipeline. The app uploads a song to a FastAPI server; the server queues it, and a laptop agent starts the pipeline as a Pod on the course GPU cluster (SGS). Progress and results (PDF, MIDI, MP3) come back to the app. Iteration 3 adds tests for the server, the pipeline and its modules, and declares and runs the AI module evaluation.

**System components**

| Component | Description | Under test from |
|---|---|---|
| Android app | Kotlin + Jetpack Compose. Sign-up/login, My Band, upload, progress, result, export; talks to the server | Iteration 2 |
| Server API | FastAPI server (`server/rocky_server`): upload, job queue, progress, results | Iteration 3 |
| Laptop agent | `server/agent/rocky_agent.py`: starts the pipeline Pod for the server (team accounts cannot grant the server Pod rights) | Iteration 3 (manual only, see 2.1) |
| AI pipeline | `ml/pipeline/unified.py`: BS-RoFormer 6-stem separation → MuScriptor per stem → Beat This! beat alignment → guitar/bass TAB → MIDI-GPT (missing parts only) → full score → PDF and MP3 (`publish_scores.py`) | Iteration 3 |
| Pipeline modules | `ml/beat_align` (beat alignment), `ml/guitar_tab` (guitar/bass TAB, keyboard playability, full-score merge) | Iteration 3 |

**Status of each section**

| Section | First required | Status |
|---|---|---|
| 1. Test Responsibility & Schedule | Iteration 2 | Updated for Iteration 3 |
| 2. Unit & Integration Testing | Iteration 2 | Iteration 3 results for server, pipeline and modules; Android results pending (2.2) |
| 3. AI Module Testing | Iteration 3 | Plan committed before the runs; first results for T1–T3 and T1'–T3'; T4–T6 in Iteration 4 |
| 4. Acceptance Testing | Iteration 3 (plan) / 4 (results) | Plan final (stories fixed from now on) |
| 5. Alpha & Beta Testing | Iteration 5 | Draft plan |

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
### 2.2 Results

#### Iteration 3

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
#### Iteration 2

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

## 3. AI Module Testing

> The evaluation set and thresholds were committed on 2026-11-03 (`f564d99`, branch `ml/eval-set`), before any of the runs below. Four-instrument thresholds T1'–T3' were added the same day before the results were examined (`ee752de`). The full plan, with the reason for each threshold and the exact settings, is in [`eval/README.md`](https://github.com/snuhcs-course/swpp-2026-project-team-03/blob/ml/eval-set/eval/README.md). Summary of the outcome: **T1–T3 and T1'–T3' pass; T4–T6 are reported in Iteration 4.**

### 3.1 Plan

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
| T4–T6 | | | | | Not run under the declared settings yet; reported in Iteration 4 with the current pipeline |

Other numbers from the same runs (no threshold): instrument-agnostic onset F1 was 0.512 (no separation), 0.444 (Demucs) and 0.500 (BS-RoFormer), and 0.535 / 0.461 / 0.557 on the four instruments. Mean time per song on the A100: separation 13 s (Demucs) vs 21 s (BS-RoFormer), transcription of four stems 359 s vs 262 s.

**Failure analysis**
- **T1, RWC_P063** (the one song where BS-RoFormer did not beat no separation: 0.251 vs 0.266). This song has the largest share of reference notes outside the four instruments (36%), and its electric-piano track is labeled GM 99, outside the keyboard program range. With the four-instrument scoring (T1') it passes, 0.388 vs 0.310.
- **T3 / T3', RWC_P036:** keyboard onset F1 is 0 for all three methods. The keyboard part is an organ (GM 18). Not yet investigated whether the organ ends up in another stem or is transcribed under another instrument; checked in Iteration 4.
- **No separation scores near 0 keyboard F1 (≤ 0.02) on 7 of 9 songs.** MuScriptor on the full mix rarely labels notes as keyboard, which is the problem that led us to per-stem transcription.
- **What changed as a result:** the pipeline's separator was switched from Demucs to BS-RoFormer SW 6-stem (team decision 2026-11-02, confirmed by these results), and the four-instrument scores are reported next to the declared ones from now on.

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

#### Written interviews (in progress, 2026-11-06)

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

### 4.1 Plan (Iteration 3, final)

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

### 4.2 Results

To be completed in Iteration 4.
## 5. Alpha & Beta Testing

> Draft. To be finalized in Iteration 5.

### 5.1 Plan (draft)

**Alpha**
- **Participants and setting:** 3–5 testers from other teams or the TAs, in person, with a team member observing.
- **Scenarios:** user stories AT1–AT7, then free exploration. We record task completion, time taken, points of confusion, and errors.

**Beta**
- **Release:** APK attached to a GitHub Release (tag `v1.0-beta`), with the matching commit and release date.
- **Participants and schedule:** about 10 members of university band clubs, recruited from respondents to our needs survey who left contact details. Testing period of about one week.

**Feedback and bug handling (both)**
- Feedback is collected with a Google Form and short interviews. Bugs are filed as GitHub Issues.
- Severity: Critical (crash, data loss, wrong output files), Major (a user story cannot be completed), Minor (cosmetic).
- All Critical issues are fixed before the beta release and the final release. A fix is verified by re-running the related tests and the user story.

### 5.2 Results

To be completed in Iteration 5.
