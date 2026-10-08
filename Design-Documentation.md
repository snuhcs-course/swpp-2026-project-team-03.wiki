# Design Documentation - ROCKY

## Document Revision History

| Version | Date | Changes |
| --- | --- | --- |
| 0.1 | 2026-10-08 | Initial design document. Records the repository's intended client/server/ML boundaries and distinguishes those plans from the implemented Iteration 1 Android demo. |
| 0.2 | 2026-10-08 | Adds the frontend-to-backend architecture graphic and the audio-processing flow from the team's framework sketch. |

## 1. System Design

ROCKY is a music transcription and arrangement project. Its intended architecture separates the Android client, backend orchestration, and machine-learning pipeline so model execution and data processing can evolve independently of the user interface. The repository's `main` branch README describes these as component responsibilities; it does not yet specify a concrete network API or persistence schema. The Android demo implementation is available on `iteration-1-demo`.

### 1.1 System Architecture

![ROCKY high-level architecture: Android frontend, backend responsibilities, and the audio-processing pipeline](images/rocky-high-level-architecture.svg)

The solid path is the current demo behavior. The dotted client/server/ML and persistence paths are the intended project boundary described in the repository READMEs; they are not implemented by the Iteration 1 app. In the demo, upload selection only supplies a displayed filename, a timed progress screen simulates processing, and the result screen reads pre-generated assets. No live API call or on-device model inference occurs.

The backend framework shown in the graphic uses three open-source components. The audio is sent to both MuScriptor and `beat_this`: `beat_this` estimates beat and bar positions, and that timing information helps MuScriptor transcribe the audio into MIDI. The transcribed MIDI is then passed to the REMI-z-based arrangement stage, which arranges it into band-instrument parts. REMI-z is the structured MIDI representation/tokenization used in this stage; the arrangement model performs the generation. Vocal separation or removal is shown as an optional research step because its exact method and placement have not been decided. The Android demo does not yet call these models.

### 1.2 Components and Interfaces

| Component | Responsibility | Current interface/status |
| --- | --- | --- |
| Android client (`app/`) | Instrument selection, audio file selection, progress/result screens, score preview, playback, save, and export UI. | Implemented as a Kotlin Android application using Jetpack Compose. Iteration 1 data is local and demo-backed. |
| Backend (`server/`) | Request validation, authentication, job orchestration, persistence, and storage integration. | Planned component boundary in `server/README.md`; API schema and endpoints remain to be defined. |
| ML (`ml/`) | Audio preprocessing, transcription, score generation, evaluation, and model experiments. | Planned component boundary in `ml/README.md`; model candidates have been explored separately, but none is invoked by the app. |
| Result assets | Pre-rendered score images, audio, MIDI, and PDF files used by the demo. | Bundled under `app/src/main/assets/demo/`; addressed by base names such as `band`, `piano`, `drums`, `bass`, and `guitar`. |

The planned ML pipeline uses the open-source [MuScriptor](https://github.com/muscriptor/muscriptor) transcription project, [Beat This](https://github.com/CPJKU/beat_this) for beat tracking, and the [REMI-z](https://github.com/Sonata165/REMI-z) representation/toolkit with an arrangement model. REMI-z should not be confused with the learned arrangement model itself. These are backend pipeline components, not Android client dependencies, and are not invoked by the current demo.

### 1.3 External Libraries and Platforms

The Iteration 1 Android client uses Kotlin 2.2.10, Android Gradle Plugin 9.3.3, Jetpack Compose (BOM 2026.02.01), Material 3, AndroidX Activity Compose 1.13.0, Core KTX 1.19.1, and Lifecycle Runtime KTX 2.6.1. These versions are declared in `gradle/libs.versions.toml`; app dependencies are wired in `app/build.gradle.kts`. Android platform APIs handle audio playback (`MediaPlayer`), file selection (`ActivityResultContracts.GetContent`), local preferences, and file sharing (`FileProvider`). Server and ML runtime libraries are not specified by the current `main`-branch component READMEs.

### 1.4 Architectural Decisions

1. **Separate client, server, and ML responsibilities.** The repository is organized as a monorepo with `app/`, `server/`, `ml/`, and `docs/`. The client owns user interaction; the server is intended to validate requests and orchestrate jobs; the ML component owns preprocessing and model execution. This keeps model frameworks and long-running inference out of the Android UI layer.
2. **Use bundled results for the Iteration 1 demo.** The current interface can be demonstrated without a running server or GPU. This also makes explicit that the demo is not evidence of an end-to-end live AI pipeline. Replace the asset-backed path with documented service contracts when backend integration begins.
3. **Keep score outputs in separate named assets.** The UI selects predictable per-instrument filenames and can render/play a part independently. This supports interaction prototyping while the generation service contract is undecided.

## 2. Design Details

### 2.1 Client Navigation and State

`app/src/main/java/com/team3/rocky/RockyApp.kt` defines a sealed `Screen` hierarchy for Home, Storage, Instruments, Upload, Processing, Result, and Export. `RockyApp()` keeps a screen stack and routes callbacks between composables; Android back navigation removes the current screen. Instrument choices and the displayed song title are held as Compose state for the active flow.

On the result screen, `selectedPart` is either an instrument key or `null`. `null` means band-wide score/audio; a selected key means that part's score and playback. Score pages are discovered by filename, sorted by page suffix, decoded to bitmaps, and shown in a scrollable column. `MediaPlayer` plays the audio file selected by the same base name and is released when the result screen leaves composition.

### 2.2 Data Model and Local Persistence

The demo's result metadata is represented by `Work(id: Long, title: String, instruments: List<String>, date: String)` in `DemoData.kt`. It describes a saved job, not the score contents. `WorkStore` serializes records into Android `SharedPreferences` as newline-separated, tab-delimited fields and prepends a new save while replacing an existing record with the same ID. This simple format is suitable for a prototype; a versioned database or backend persistence model should be chosen when search, migration, or synchronization requirements are defined.

`Demo` holds the asset directory, band base name, demo title, supported instrument keys, and display labels. `Assets` lists files in the asset directory, finds media by base name and extension, and copies a file into the app cache when playback or sharing needs a filesystem URI. The manifest configures a `FileProvider` so exported files can be shared with a temporary read grant.

### 2.3 Input, Processing, and Result Flow

The upload screen uses Android's system content picker for `audio/*`. The current demo reads the selected URI's display name but does not upload or decode the audio. The processing screen displays three timed stages—transcription, beat alignment, and arrangement—then navigates to a result built from `Demo` and the bundled assets. The result screen supports part selection, playback, saving metadata, and sharing selected output files. It does not edit notes or create scores at runtime.

For the planned end-to-end flow, the team still needs to define the request/response contract, upload and result storage strategy, job identifiers/statuses, failure representation, and the boundary between server orchestration and ML inference. The candidate models discussed by the team (Pop-DiffuSeq, MIDI-RWKV, and M2M Arranger) are research alternatives, not interchangeable production modules; model choice and supported input/output conventions must be finalized before those interfaces are fixed.

### 2.4 Design Patterns

The guideline marks the Design Patterns section for Iteration 5. It is not included in this Iteration 1 document; the current code is intentionally described through its component structure and state/data flow.
