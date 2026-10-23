# Design Documentation - ROCKY

## Document Revision History

| Version | Date | Changes |
| --- | --- | --- |
| 0.1 | 2026-10-08 | Initial client/server/ML boundaries and Iteration 1 Android demo. |
| 0.2 | 2026-10-08 | Added the initial architecture graphic and proposed MuScriptor/Beat This/REMI-z flow. |
| 0.3 | 2026-10-22 | Updated Android authentication and demo design; replaced the proposed REMI-z/M2M arrangement flow with vocal removal, transcription, beat alignment, and missing-part generation using MIDI-GPT. Clarified branch status and integration gaps. |
| 0.4 | 2026-10-23 | Corrected Beat This alignment's meter behavior: infer one N/4 meter from downbeats rather than force 4/4. |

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
