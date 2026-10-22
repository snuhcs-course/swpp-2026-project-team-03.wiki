> Team 3 (ROCKY) · Last updated: 2026-10-23 (Iteration 2)

## 0. Overview

ROCKY turns a band song (audio file) into sheet music for every instrument in the user's band, and generates a part for an instrument the original song does not have.

In Iteration 2 the Android app (Kotlin + Jetpack Compose) is a demo: it has sign-up/login with an on-device SQLite database and per-user Storage, and it shows pre-generated results bundled in `app/src/main/assets/demo/`. The backend server and the AI pipeline are not connected to the app yet, so Iteration 2 tests the Android app only. The plans for the components added later are included below as drafts.

**System components**

| Component | Description | Under test from |
|---|---|---|
| Android app | Kotlin + Jetpack Compose. Demo with login and per-user Storage in Iteration 2 | Iteration 2 |
| Server API | Upload, job status and result API that runs the AI pipeline on a GPU server | Iteration 3 |
| AI pipeline | Demucs (vocal removal) → MuScriptor (transcription) → Beat This! (beat alignment) → MIDI-GPT (missing-part generation) → MuseScore (PDF rendering) | Iteration 3 |
| Pipeline scripts | Python utilities around the models (MIDI preprocessing, evaluation) | Iteration 3 or later |

**Status of each section**

| Section | First required | Status |
|---|---|---|
| 1. Test Responsibility & Schedule | Iteration 2 | Done |
| 2. Unit & Integration Testing | Iteration 2 | Android plan and results done; server and pipeline plans drafted |
| 3. AI Module Testing | Iteration 3 | Draft plan (thresholds to be declared in Iteration 3 before running) |
| 4. Acceptance Testing | Iteration 3 (plan) / 4 (results) | Draft plan |
| 5. Alpha & Beta Testing | Iteration 5 | Draft plan |

---

## 1. Test Responsibility & Schedule

### Who

| Component | Responsible member | Tests |
|---|---|---|
| Android app (all layers, including sign-up/login) — Iteration 2 | Chaeyeon Kim | Unit tests (`app/src/test`), UI tests (`app/src/androidTest`), manual checklist |
| Server API (from Iteration 3) | TBD | API unit and integration tests |
| AI pipeline (from Iteration 3) | TBD | Evaluation set runs (Section 3) |
| Pipeline scripts (Iteration 3 or later) | TBD | pytest unit and integration tests |

Test owners for later iterations will be assigned at the start of each iteration.

**Policy for new code:** whoever writes a feature also writes its tests, and both go in the same pull request. A reviewer checks that tests are present before approving.

### When

| Test type | When it runs | Required to merge? |
|---|---|---|
| Android unit tests | Every push and PR (GitHub Actions, `.github/workflows/android-test.yml`) | Yes |
| Android UI tests (emulator) | Manually, before merging any UI change, and at the end of each iteration | Yes, for PRs that change UI |
| Server API and pipeline script tests (from Iteration 3) | Every push and PR (GitHub Actions) | Yes |
| AI evaluation set (GPU, from Iteration 3) | At the end of each iteration, and when a model or its settings change | No (results are reported in Section 3) |
| Manual checklist (audio playback, share sheet) | At the end of each iteration | No |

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

Environment: Android Studio bundled JDK 21, Gradle 9.5.0 (wrapper), Android Gradle Plugin 9.3.3, Kotlin 2.2.10, compileSdk 37 / minSdk 34, emulator API 34 or higher; Robolectric 4.16.1 (`@Config(sdk = [34])`), JaCoCo 0.8.14.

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

### 2.2 Results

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

> Draft. The evaluation set and thresholds will be committed in Iteration 3 before any results are produced. The evaluation design for generated parts will be discussed with our TA first.

### 3.1 Plan (draft)

**Evaluation set** (path: `eval/eval_set.csv`, at least 30 cases)

| Group | Cases | Input | Reference |
|---|---|---|---|
| Transcription | 20 | Band songs with per-instrument ground truth (e.g., Slakh tracks not used for training) | Ground-truth MIDI per instrument |
| Missing-part generation | 10+ | Band songs with one instrument absent (e.g., no piano) | No ground truth: judged by automatic checks and human rating |

**How each case is judged**

| Module | Assertion method |
|---|---|
| Transcription (Demucs + MuScriptor) | Note-level F1 against the reference MIDI, with an onset tolerance |
| Beat alignment (Beat This!) | Beat F-measure against annotated beats, or a human check that bar lines match the song |
| Missing-part generation (MIDI-GPT) | Automatic metrics (CP, GS, PCHE), playability checks (notes within the instrument's range, polyphony limit, no empty bars), and human rating on a 5-point scale by at least two raters |
| Whole pipeline | Output files are produced and valid (MIDI loads, PDF renders); processing time per song |

**Thresholds** (to be declared and committed in Iteration 3, before running)

| Metric | Threshold |
|---|---|
| Pipeline success rate (valid output produced) | 100% (tentative) |
| Processing time for a 3-minute song | ≤ 10 minutes (tentative, from our user survey) |
| Transcription note F1 | TBD |
| Notes out of instrument range | TBD |
| Mean human rating | TBD |

**Test settings to record:** model names and checkpoint versions, random seed, decoding parameters (temperature, polyphony limit), prompt/config version, and the exact evaluation command.

### 3.2 Results

To be completed in Iteration 3.

---

## 4. Acceptance Testing

> Draft. The user stories will be finalized in Iteration 3 and not changed afterwards.

### 4.1 Plan (draft)

| ID | User story | Acceptance criteria | Test procedure |
|---|---|---|---|
| AT1 | As a band member, I upload a song and get sheet music for the instruments my band has | A score is shown for exactly the selected instruments; a 3-minute song finishes within 10 minutes | Select instruments → upload a test song → wait → check the Result screen |
| AT2 | As a band with a keyboard player, I get a part for an instrument the original song does not have | The missing instrument appears in the score and is marked "AI generated" | Use a test song without piano, select piano → check the result |
| AT3 | As a band member, I play the audio while reading the score | Full-band and per-instrument audio play and stop; all score pages are readable | Open a result → press play → switch instruments → scroll through pages |
| AT4 | As a user, I save my work and open it again later | The saved work appears in my Storage and opens the same result after logging in again | Save → log out → log in → Storage → open the work |
| AT5 | As a band leader, I share the score with my bandmates | The PDF and MIDI files are sent and open in another app | Export → select files → share → open them on another device |

### 4.2 Results

To be completed in Iteration 4.

---

## 5. Alpha & Beta Testing

> Draft. To be finalized in Iteration 5.

### 5.1 Plan (draft)

**Alpha**
- **Participants and setting:** 3–5 testers from other teams or the TAs, in person, with a team member observing.
- **Scenarios:** user stories AT1–AT5, then free exploration. We record task completion, time taken, points of confusion, and errors.

**Beta**
- **Release:** APK attached to a GitHub Release (tag `v1.0-beta`), with the matching commit and release date.
- **Participants and schedule:** about 10 members of university band clubs, recruited from respondents to our needs survey who left contact details. Testing period of about one week.

**Feedback and bug handling (both)**
- Feedback is collected with a Google Form and short interviews. Bugs are filed as GitHub Issues.
- Severity: Critical (crash, data loss, wrong output files), Major (a user story cannot be completed), Minor (cosmetic).
- All Critical issues are fixed before the beta release and the final release. A fix is verified by re-running the related tests and the user story.

### 5.2 Results

To be completed in Iteration 5.
