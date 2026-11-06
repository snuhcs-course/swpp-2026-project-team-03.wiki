# Design Documentation - ROCKY

## Document Revision History

| Version | Date | Changes |
| --- | --- | --- |
| 0.1 | 2026-10-08 | Initial client/server/ML boundaries and Iteration 1 Android demo. |
| 0.2 | 2026-10-08 | Added the initial architecture graphic and proposed MuScriptor/Beat This/REMI-z flow. |
| 0.3 | 2026-10-22 | Updated Android authentication and demo design; replaced the proposed REMI-z/M2M arrangement flow with vocal removal, transcription, beat alignment, and missing-part generation using MIDI-GPT. Clarified branch status and integration gaps. |
| 0.4 | 2026-10-23 | Corrected Beat This alignment's meter behavior: infer one N/4 meter from downbeats rather than force 4/4. |
| 0.5 | 2026-11-06 | Added the Iteration 3 live app/server/GPU design, data contracts, branch map, and integration plan. |

**Reading guide:** Sections 1–2 preserve the Iteration 2 design as it stood on 2026-10-23. They are historical; in particular, their Demucs, bundled-only app, and unconnected-backend descriptions do not describe the Iteration 3 implementation. Section 3 is the current Iteration 3 design.

## 1. System Design

ROCKY aims to transcribe an existing song and create band parts **only for instruments absent from that song**. Existing instrument parts are retained as transcription-derived material rather than rearranged by M2M. This document distinguishes the **implemented Iteration 2 Android demo**, **standalone ML modules**, and **planned integration**. The lower row of the diagram is a target composition of modules, not a claim that the Android app runs an end-to-end inference service.

### 1.1 System Architecture

![Iteration 2 architecture: a local Android demo above standalone audio-to-MIDI, beat-alignment, and MIDI-GPT modules](images/rocky-iteration-2-architecture.svg)

The solid Android paths are implemented on [`iteration-2-demo`](https://github.com/snuhcs-course/swpp-2026-project-team-03/tree/iteration-2-demo): authentication and saved-work metadata are local to the device, and the result screen reads bundled Immigrant Song files. The audio picker reads a filename; the processing screen displays timed stages. **Neither an upload service nor live ML inference is connected to the app.** The proposed backend boundary remains in `server/README.md`; no stable request/response API, job store, or result-storage contract is implemented.

The ML data flow has two inputs derived from the same original audio:

1. **Transcription branch:** Demucs `htdemucs` separates vocals, drums, bass, and other. The non-vocal stems are summed into `no_vocals.wav`; MuScriptor transcribes that instrumental mix to MIDI.
2. **Timing branch:** Beat This estimates beats and downbeats from the **original, pre-Demucs audio**. The beat-alignment module combines those times with MuScriptor's MIDI, producing beat-aligned MIDI with one tempo and one N/4 meter whose numerator is estimated from the spacing between downbeats.
3. **Part-completion branch:** MIDI-GPT receives the aligned transcription as context and generates requested **missing** instrument parts. The intended band result retains transcription-derived parts and adds generated parts. REMI-z/M2M Arranger was an earlier experiment, **not the selected Iteration 2 completion stage**.

These are currently separate branch-level tools. `ml/pipeline/audio_to_midi.sh` automates Demucs and MuScriptor, but its own README says later stages have not been integrated into that script. `ml/beat_align/align.py` and `midigpt/generate_missing.py` are independent entry points. Their outputs are not yet automatically handed to the Android app.

### 1.2 Components, Interfaces, and Branches

| Component / branch | Input and output | Implemented status |
| --- | --- | --- |
| Android app, [`iteration-2-demo`](https://github.com/snuhcs-course/swpp-2026-project-team-03/tree/iteration-2-demo) (based on `feature/auth`) | User actions, local account, and bundled `app/src/main/assets/demo/` files; displays score images and plays/shares media. | Implemented working demo; no backend connection. This is the latest frontend version identified for Iteration 2. |
| Backend, `server/` | Intended upload, job status, result references, and persistence interfaces. | Planned boundary only; no implemented API contract. |
| Vocal removal + transcription, [`ml/pipeline`](https://github.com/snuhcs-course/swpp-2026-project-team-03/tree/ml/pipeline) | Audio -> `stems/no_vocals.wav` -> `transcription.mid`. | Implemented in `ml/pipeline/audio_to_midi.sh` and `separate_stems.py`; independent of the app. |
| Beat alignment, [`ml/beat-alignment`](https://github.com/snuhcs-course/swpp-2026-project-team-03/tree/ml/beat-alignment) | Original audio or saved beat JSON + transcription MIDI -> aligned MIDI; optional beat JSON. | Implemented as standalone `ml/beat_align/align.py`. |
| Missing-part generation, [`feature/midigpt`](https://github.com/snuhcs-course/swpp-2026-project-team-03/tree/feature/midigpt) | Aligned MIDI + requested `piano`, `guitar`, `bass`, or `drums` -> per-instrument `_band.mid` and `_only.mid`. | Implemented as standalone `midigpt/generate_missing.py`; not integrated with `ml/pipeline` or Android. |
| Earlier arrangement experiment, [`ml/m2m-gpu-arranger`](https://github.com/snuhcs-course/swpp-2026-project-team-03/tree/ml/m2m-gpu-arranger) | MIDI -> M2M band/drum arrangements. | Preserved research branch, not the selected missing-part workflow. |

### 1.3 External Libraries and Platforms

The Android app uses Kotlin 2.2.10, Android Gradle Plugin 9.3.3, Jetpack Compose (BOM 2026.02.01), Material 3, AndroidX Activity Compose, and Android platform APIs for `SQLiteOpenHelper`, `SharedPreferences`, `MediaPlayer`, content selection, and `FileProvider`. Versions are declared in `gradle/libs.versions.toml` and dependencies in `app/build.gradle.kts` on `iteration-2-demo`.

The transcription script pins Demucs 4.1.0 and MuScriptor 0.4.0 and uses `uvx`; Demucs combines non-vocal stems before MuScriptor. The alignment branch depends on Beat This, PrettyMIDI, and NumPy. The MIDI-GPT branch pins `midigpt[inference]==0.3.2` and uses Mido, PrettyMIDI, and PyYAML. Model weights and GPU execution are outside the Android build. See each branch's requirements and README for environment-specific setup; these dependencies do not imply that the chain is installed or deployed as one service.

### 1.4 Architectural Decisions and Rationale

1. **Keep UI, orchestration, and ML separate.** The repository's `app/`, `server/`, and ML branches isolate Android interaction from GPU-heavy inference. The backend remains a planned boundary, so the demo must not be described as live audio processing.
2. **Remove vocals before instrument transcription.** ROCKY treats the vocal as the main melody and asks the band to support it. Demucs' instrumental mix is the input to MuScriptor so the transcription path focuses on instruments. The original audio still feeds Beat This because beat estimation is a separate timing task.
3. **Preserve existing instrumental material and generate only missing roles.** MIDI-GPT is selected for part completion, not wholesale rearrangement. Instrument presence is inferred from General MIDI program families and the drum channel; this is an imperfect proxy for musical roles. The current generator does **not** automatically reject a requested instrument that is already present: its caller must choose only absent targets. It retains existing tracks and adds a new one even when the requested class exists. Automatic missing-role selection is an integration task, not a completed guarantee.
4. **Normalize timing before generation.** MuScriptor's pipeline disables tempo detection and emits MIDI without useful bar structure. Beat alignment maps notes to Beat This's beat grid, quantizes to sixteenth notes, and writes one tempo and one N/4 meter estimated from the most common number of beats between downbeats. This can represent a stable non-4/4 meter such as 3/4, but not mid-song tempo or meter changes; the fixed denominator of 4 also cannot faithfully identify compound meters such as 6/8.
5. **Use bundled media for the working demo.** The Android app demonstrates navigation, local accounts, scores, playback, and export without a server. Its bundled MIDI and rendered media are precomputed examples, not evidence that the app executes the ML chain.

## 2. Design Details

### 2.1 Audio-to-MIDI and Beat Alignment

`ml/pipeline/audio_to_midi.sh` accepts an audio path, output directory, MuScriptor model, and device. It writes Demucs stems, `stems/no_vocals.wav`, `transcription.mid`, and stage logs beneath one song directory. `separate_stems.py` sums all stems except vocals; MuScriptor transcribes that mix with `--detect-tempo false`. The resulting MIDI carries instrument programs and note times but does not supply a useful musical tempo or bar grid.

The independent `ml/beat_align/align.py` accepts the MuScriptor MIDI plus either the **original audio** or previously saved Beat This beat/downbeat timestamps. It estimates a single BPM from beat intervals and one beats-per-bar value from the most common downbeat spacing (falling back to 4 when downbeats are insufficient), anchors the first downbeat, maps note boundaries to beat positions, quantizes to a sixteenth-note grid, and emits aligned MIDI with a single N/4 time signature. The common data contract is a MIDI whose note times still correspond to the original audio timeline. An orchestration script connecting these entry points is not yet in `ml/pipeline`.

### 2.2 Missing-Instrument Generation

`midigpt/prep_song.py` groups MIDI tracks using General MIDI programs: piano 0-7, guitar 24-31, bass 32-39, drums on MIDI channel 10 (zero-based 9), and all other programs as `other`. It prepares part files and chooses a single dominant tempo for MIDI-GPT. `midigpt/generate_missing.py` accepts one aligned MIDI and one or more **explicitly named** target instruments, calls `generate_part.py`, and writes a full-band MIDI plus a generated-part-only MIDI for each target. Multiple targets currently produce separate result pairs, not one automatically consolidated all-target band file.

The original parts are kept as generation context and retained in each band result; a requested instrument's existing track is renamed to an `other_existing_*` context file rather than deleted. However, preparation can normalize tempo and re-encode MIDI, so “preserved” means existing musical parts are kept, **not** that output files are byte-identical to the input. The generator has no built-in missing-instrument guard. The future orchestrator must detect intended missing roles, pass only those roles, and define how several generated parts are combined without duplication.

### 2.3 Android State, Authentication, and Local Data

`RockyApp.kt` owns a sealed `Screen` state and navigation stack for authentication, home, storage, instrument selection, upload, processing, result, and export. Authentication is handled by `auth/AuthRepository.kt`: signup validates inputs, stores a salted PBKDF2-HMAC-SHA256 password hash, and starts a session; login verifies the hash; logout removes the session. The active `user_id` is stored in `SharedPreferences`, so it survives app restart. The current provider is email; Google/Apple provider fields are schema placeholders, not working social login.

`auth/UserDatabase.kt` uses device-local SQLite (`rocky_users.db`). Its `users` table has `id` (primary key), unique `email`, `password_hash`, unique `nickname`, comma-joined `instruments`, `auth_provider`, optional `provider_user_id`, `terms_agreed_at`, `created_at`, and optional `last_login_at`. There is no remote identity service or cross-device synchronization. `DemoData.kt` defines `Work(id, title, instruments, date)` for saved demo metadata; `WorkStore` serializes records in `SharedPreferences` under a key based on the active user ID. This is a separate per-user local store, not a relational works table or generated-score database.

### 2.4 Demo Input and Result Assets

The upload screen uses Android's content picker for audio and reads its display name; it does not upload or transcribe the selected file. The processing screen simulates transcription, beat alignment, and arrangement. The result screen chooses a band or individual part through `selectedPart`, lists numbered score-page images, and plays matching local audio with `MediaPlayer`. `DemoData.kt` names the Immigrant Song example and marks piano as AI-generated for the badge. `app/src/main/assets/demo/` contains pre-rendered `band` and instrument files, including MIDI, score images, audio, and PDF; `Assets` copies shareable files to cache and `FileProvider` supplies temporary URIs. Selecting a different audio file still displays these same bundled results.

### 2.5 Integration Work Still Required

Before claiming an end-to-end product flow, the team needs a backend upload/job/result contract, a deterministic interface joining Demucs/MuScriptor to Beat This and MIDI-GPT, missing-role detection and multi-part merge rules, persistent output storage, and explicit failure/status handling. The separate branches establish useful module boundaries but are not yet merged into a single deployed service. Testing plans and results belong in the separate Testing Documentation, not this design document.

### 2.6 Design Patterns

The course guideline requires detailed design-pattern documentation in Iteration 5. This Iteration 2 update focuses on architecture, data models, and implementation decisions; it does not claim that the later pattern requirement is complete.

## 3. Iteration 3 Design (2026-11-06)

### 3.1 Scope and source-of-truth branches

Iteration 3 adds a live path from an Android audio selection to a FastAPI service and an SGS GPU pipeline. The app also keeps a separate **bundled demo** path that needs no server. These paths share the result UI but must not be confused: selecting the demo song reads `app/src/main/assets/demo/`; selecting a device audio file uploads that file and downloads newly generated results.

The implementation is distributed across branches. A deployed copy on the SGS volume is not a Git merge. The following table records the source locations and review state on 2026-11-06.

| Component | Source ref and path | Review/integration state |
| --- | --- | --- |
| Iteration 3 demo snapshot | [`iteration-3-demo`](https://github.com/snuhcs-course/swpp-2026-project-team-03/tree/iteration-3-demo) `fb98b5d` | Contains the app and server, **not** the unified ML source tree. Four commits ahead of `app/my-band` at inspection. |
| Android app and backend | [`app/my-band`](https://github.com/snuhcs-course/swpp-2026-project-team-03/tree/app/my-band) `3de85c3`: `app/`, `server/` | Server connection merged by [PR #10](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/10) into this branch; `iteration-3-demo` descends from it. |
| Unified orchestration and score publication | [`perf/pipeline-latency`](https://github.com/snuhcs-course/swpp-2026-project-team-03/tree/perf/pipeline-latency) `7381dfb`: `ml/pipeline/` | [PR #11](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/11) open, based on the piano integration [PR #9](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/9), also open. The SGS `/data/pipeline` deployment is a separate copy. |
| Guitar and bass TAB | [`ml/guitar-tab`](https://github.com/snuhcs-course/swpp-2026-project-team-03/tree/ml/guitar-tab) `bf84fe8`: `ml/guitar_tab/` | [PR #7](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/7) open; loaded by the unified runner from a separately installed module directory. |
| Beat alignment | [`ml/beat-alignment`](https://github.com/snuhcs-course/swpp-2026-project-team-03/tree/ml/beat-alignment) `f09a0a9`: `ml/beat_align/` | [PR #3](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/3) open; loaded from a separately installed module directory. |
| Missing-part generation | [`feature/midigpt`](https://github.com/snuhcs-course/swpp-2026-project-team-03/tree/feature/midigpt) `d8b12fe`: `ml/midigpt/` | [PR #4](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/4) open; model weights are installed separately. |
| GP5-to-PDF | [`ml/gp5-to-pdf`](https://github.com/snuhcs-course/swpp-2026-project-team-03/tree/ml/gp5-to-pdf) `647e19c`: `ml/gp5_to_pdf/` | Separate branch, no PR identified. Its Playwright converter is invoked during score publication. |

GitHub's comparison of `iteration-3-demo` and `perf/pipeline-latency` reports **no common ancestor**. They cannot be integrated with an ordinary common-base PR. PR #10 is merged into the app branch, whereas PRs #3, #4, #7, #9, and #11 are still open in their respective branch chains. Running all modules on the same GPU volume does not change those Git relationships.

### 3.2 System architecture and control flow

```text
Android app (Compose, local account/band/storage)
  ├── Demo song ────────────────────────► bundled assets ─────► result UI
  └── Selected audio + original/requested lineup
          │ POST /jobs; GET status/result/files
          ▼
FastAPI CPU Pod `rocky-api` on SGS ───► JSON job store + uploaded audio on PVC
          │ queue request (one song at a time in the current workspace)
          ▼
Laptop `rocky_agent.py` ── kubectl ──► GPU Pod: BS-RoFormer → MuScriptor →
          │                             Beat This/alignment → TAB/MIDI-GPT → full_score.mid
          └────────────── kubectl ──► CPU Pod: PDF + MP3 publication
                                            │ scores/score_outputs.json
                                            ▼
FastAPI result/file endpoints ─────────► app-private score files ─► PDF view,
                                                               playback and export
```

The API Pod is CPU-only and mounts the existing `muscriptor-data` PVC at `/data` on `ferrari`. The worker saves job JSON there and queues songs in creation order (`ROCKY_PARALLEL=1` in `server/k8s/api-pod.yaml`). The team account cannot grant the API Pod Kubernetes Pod-creation permissions, so `ROCKY_RUNNER=agent` asks `server/agent/rocky_agent.py` on an authenticated laptop to create and watch **`kind: Pod`** GPU and CPU work Pods. The agent heartbeats to the API, retries when GPU quota prevents creation, reports completion or failure, and removes only its work Pods. The phone reaches the CPU API through `kubectl port-forward` on the laptop and `adb reverse` over USB. The live path therefore needs the API Pod, laptop connection, and agent to remain available while processing.

This is an orchestration split, not two user operations. After an upload, the server runs `unified.py` with `--no-publish` in the GPU Pod, then `publish_scores.py` in a CPU Pod; the user does not manually convert GP5 or render PDF/MP3. Running `unified.py` alone without `--no-publish` also triggers publication when its rendering dependencies are available. Server work Pods inherit the TA-required Pod kind and use the same PVC; the historical Job manifests under `ml/pipeline/sgs/legacy/` are not the active deployment design.

### 3.3 Android, API, and persistence contracts

The app's four tabs are **New Score, Progress, Storage, and My Band**. `RockyApp.kt` owns screen and lineup state: a user chooses requested piano, bass, drums, and one or two guitars, selects a device audio file or bundled demo, then gives the original lineup or chooses “unknown” for the whole song. The app rejects a known original with zero guitars and a request for two generated guitars. Authentication, account/profile data, saved works, and bands remain device-local (`UserDatabase`, `WorkStore`, `BandDatabase`); band membership is not synchronized across devices. The new band screens support creating/joining a band and sharing saved works among local accounts. The demo email-verification flow displays the code in the app rather than delivering an email.

`ScoreJobs` keeps a live job list outside individual screens, uploads on an IO coroutine, polls every two seconds through `ServerProgress`, and downloads results before marking the job complete. Its in-memory job list does **not** survive an app-process restart. `ResultScreens.kt` reads the downloaded PDF as pages, uses the published MP3 (or MIDI fallback) for playback, and exports chosen full-band or part files. Downloaded scores are cached under the app's private `files/scores/<workId>/` directory, with `result.json` written last so it indicates a complete download. The server keeps job records and output files on the PVC; on restart, interrupted running/publishing jobs return to the queue and the pipeline can resume validated stages.

| Boundary | Request/input | Output/meaning |
| --- | --- | --- |
| App → API | `POST /jobs` multipart `file`, `title`, `requested`, `lineup`, `original`; an empty original means whole-song unknown | 12-character job ID and `queued` state. The app's `piano`, `guitar`, `guitar2` naming is converted server-side to pipeline `keyboard`, `guitar1` or `guitar2`. |
| App → API | `GET /jobs/{id}` | `uploading`, `queued`, `running`, `publishing`, `complete`, or `failed`; queue position, note/error, stage, completed/total, fraction, and ETA. Four app stages are separation, transcription, beats, and arrangement, weighted 10/75/5/10%. |
| API → pipeline | Uploaded WAV (other accepted formats are decoded by the server), output directory, `--original`, `--requested`, `--resume --no-publish` | Per-song `manifest.json` and `full_score.mid`; the current manifest contract is 10. The pipeline preserves stage logs and checks completed outputs before resuming. |
| Publisher → API | Run directory containing `full_score.mid` and processed GP5 files | `scores/score_outputs.json` version 5, full-band and part PDF/MP3/MIDI references, file hashes, page counts and conversion provenance. |
| API → app | `GET /jobs/{id}/result`, then `GET /jobs/{id}/files/{path}` | Full-band and per-instrument files plus original/generated-part labels. Only files named by the result contract can be downloaded. The app shows PDF pages, plays MP3 with MIDI fallback, and exports selected files. |

The server rejects unsupported audio extensions, empty files, oversized uploads, invalid `requested` values, the unsupported zero-to-two-guitars combination, and access to arbitrary paths on the PVC. `X-Rocky-Key` is optional in the API code; the current `rocky-api` manifest leaves it unset because the service is reached through local port forwarding. The API has no server-side user account mapping: its job IDs are independent of the app's local login. Public exposure would require a separate authentication and authorization design.

### 3.4 Unified music-processing data flow

`perf/pipeline-latency` runs one song per `unified.py` invocation. Models and checkpoints live on the SGS volume, outside the Android APK and Git source. The live pipeline is:

| Step | Input → output | Design rule |
| --- | --- | --- |
| 1. Separation | Uploaded audio → `stems/{vocals,drums,bass,guitar,piano,other}.wav` and `stems/no_vocals.wav` | BS-RoFormer SW fixed 6-stem model replaces Demucs. `no_vocals.wav` sums all five non-vocal stems, **including `other`**. |
| 2. Transcription | Declared original drum, bass, guitar, and piano stems → `stem_midi/<part>.mid` | MuScriptor **large** runs on the four stems when the original lineup is unknown, or only on declared original instruments when known. Two bounded GPU workers are the current default. Vocal and `other` are never transcribed. |
| 3. Merge and timing | Stem MIDI → `stems_merged.mid`; `no_vocals.wav` → `beats.json`; both → `aligned.mid` | Piano/electric-piano/organ notes from the piano stem become one piano track with duplicate/overlap cleanup. Beat This always receives `no_vocals.wav`, regardless of declared lineup. Alignment first applies drum-based timing correction, then maps notes to Beat This beats/downbeats. |
| 4. TAB and missing parts | `aligned.mid`, original/requested lineups → guitar/bass GP5 and processed MIDI; missing targets → MIDI-GPT `_only.mid` | `skyline_tab.py` chooses lead/rhythm split and reduces chords; `bass_tab.py` and tuttut assign playable string/fret positions. MIDI-GPT receives the aligned instrumental context and generates only requested missing roles, including a second guitar when the original has one. Generated notes are capped at the later of audio duration and aligned-MIDI end before assembly. |
| 5. Assembly | Processed requested parts + normalized generated parts → `full_score.mid` | Excludes vocal, `other`, and original instruments the user did not request from the **final** score. Existing but unrequested instrumental parts may remain as MIDI-GPT context before this step. |
| 6. Publication | `full_score.mid` and guitar/bass GP5 → `scores/*.pdf`, `scores/*.mp3`, `scores/*.mid`, `scores/score_outputs.json` | MuseScore renders full-band, piano, and drums notation; `ml/gp5_to_pdf/convert.js` uploads guitar/bass GP5 to Tabtify for TAB PDFs. MP3s are synthesized by rendering imported MuseScore `.mscx` scores to preserve the MIDI's instrument programs; they are **not** recordings of the source audio. PDF/MP3 exports use two bounded CPU workers by default. |

Guitar-count routing is explicit. Original 2 → requested 2 uses skyline `--split always`; 2 → 1 uses `--split never` and chord compression; 1 → 1 uses `--split never`; 1 → 2 keeps the transcribed guitar and generates another through MIDI-GPT. Original 0 → requested 1 generates one guitar; 0 → 2 is unsupported. When original lineup is unknown, skyline's automatic split estimates one or two original guitars and the same rules then apply. `guitar2` is a **count**, not a separate independent instrument class.

The full-band PDF uses standard notation. Part PDFs for guitar and bass carry TAB from processed GP5; when the second guitar was generated, the two guitars also have separate TAB PDFs. Publication creates part MIDI and MP3 files alongside the PDFs. MuseScore score import and explicit staff names preserve distinctions such as electric guitar, electric bass, piano, and drum set in published outputs. The source `full_score.mid` and processed GP5 files remain available for inspection. `manifest.json` records configuration, stage status and timings; `score_outputs.json` is written only after exports validate. This makes resuming an interrupted song different from starting a new song with different inputs.

### 3.5 Design decisions, limits, and branch integration plan

**Why these boundaries:** Android handles user interaction and local sharing; the API owns upload, queue, progress and result access; the laptop agent bridges the team's Kubernetes permission gap; the GPU Pod performs model inference and TAB; the CPU Pod renders shareable artifacts so GPU time is released after inference. The Pod/PVC arrangement is specific to the current SGS workspace, not a portable Android dependency. GP5-to-PDF requires Tabtify access and sends the score to that external service.

**Current limits:** Instrument-presence inference can be wrong when the original lineup is unknown. Beat alignment uses a song-level tempo/meter estimate rather than following every tempo change. TAB playability rules and MuScriptor piano cleanup are heuristics requiring musician review. The app's job list is in memory, app accounts/bands are local, the server has no per-user authorization, and USB plus the laptop agent is needed for live demos. A local `README.md` in the ML branch still describes Android as bundled-only, while `server/README.md` contains older Job and publication-contract terminology; the source code and this section describe the current cross-branch design. These README mismatches should be corrected during consolidation.

**Plan to produce one reviewable repository tree:**

1. Review the ML PR chain in dependency order: piano merge [#9](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/9), then latency/publication [#11](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/11). Review module PRs [#3](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/3), [#4](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/4), and [#7](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/7), plus the GP5-to-PDF branch. Record each accepted source SHA; do not treat an open PR as merged.
2. Create an integration branch **from `iteration-3-demo`**. Import only `ml/pipeline/` at `7381dfb` and the required `ml/beat_align/`, `ml/guitar_tab/`, `ml/midigpt/`, and `ml/gp5_to_pdf/` module source and tests at reviewed SHAs, in separate commits that name their source branches. Exclude model weights, caches, generated song outputs, and personal documents. This selective import avoids forcing two unrelated root histories together and makes one combined tree reviewable by PR.
3. Adapt installation paths and deployment documentation so the checked-in module versions, SGS `/data` installation, `pipeline_contract` 10, and publication contract 5 agree. Update the old README statements; keep active deployment manifests as `kind: Pod`. Verify that the server's lineup mapping, stage names, result parser, and the app's `guitar`/`guitar2` display match the imported pipeline.
4. Run the module and pipeline tests, server tests, Android unit/UI tests, and one **new** end-to-end audio upload through API → agent → GPU Pod → CPU Pod → app. Check the resulting full-band and per-part PDF, MIDI, and audible MP3 instrument identity. Then open an integration PR into `iteration-3-demo` for team review. Merge only after that review and update the deployment from the reviewed SHA.

This is a proposed integration sequence, **not** a claim that the branches have already been merged. The detailed executed tests and their exclusions are recorded in the Iteration 3 Testing Documentation; the design above describes interfaces and ownership.
