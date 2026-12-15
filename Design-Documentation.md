# Design Documentation — ROCKY

**ROCKY turns a recording into practice scores on the server.** Android and iOS share music and networking rules. Each client owns its interface, file access, PDF rendering and playback. FastAPI owns the job, so a signed-in musician can leave and recover a finished score from the Library.

**Final source entry point: [`main`](https://github.com/snuhcs-course/swpp-2026-project-team-03/tree/main).** The complete mobile, API and processing source is integrated in one checkout. Use the stable [`final-source-2026-12-15` source snapshot](https://github.com/snuhcs-course/swpp-2026-project-team-03/tree/final-source-2026-12-15) for final review. `app/my-band` was the app/API component branch, not the whole system. See [source integration status](#33-source-integration-status-2026-12-15).

## Document Revision History

| Version | Date | Changes |
| --- | --- | --- |
| 0.1 | 2026-10-08 | Initial client/server/ML boundaries and Iteration 1 Android demo. |
| 0.2 | 2026-10-08 | Added the initial architecture graphic and proposed MuScriptor/Beat This/REMI-z flow. |
| 0.3 | 2026-10-22 | Revised authentication and adopted MIDI-GPT for missing parts. |
| 0.4 | 2026-10-23 | Documented single-meter inference from downbeats. |
| 0.5 | 2026-11-06 | Added architecture diagrams, local schemas and data contracts. |
| 0.6 | 2026-11-09 | Replaced external TAB rendering with local alphaTab. |
| 0.7 | 2026-11-20 | Added instrument detection, generation and the unified score pipeline. |
| 0.8 | 2026-12-03 | Added the public gateway, synchronized Library, four-job scheduling and score following. |
| 0.9 | 2026-12-11 | Moved completion to the server, repaired band links and refined generated parts. |
| 1.0 | 2026-12-13 | Added the shared Kotlin core, native iOS boundaries and chord display rules ([#114](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/114), [#115](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/115)). |
| **1.1** | **2026-12-15** | Consolidated final source on `main`; clarified component provenance, the beta build and open follow-ups. No production deployment. |

## 1. System Design

### 1.1 Scope and component boundaries

**One job ID connects both phones to the same result.** The API returns the ID after upload. Short status requests tolerate mobile suspension, and the client downloads only the files it needs.

```mermaid
flowchart LR
    A["Android · Compose"] --> K["Kotlin Multiplatform<br/>rules, Ktor, score timing"]
    I["iOS · SwiftUI"] --> K
    K -->|HTTPS REST| G["Public gateway"]
    I -->|URLSession files| G
    G --> T["GPU22 reverse SSH tunnel"]
    T --> S["FastAPI · JobStore and Worker"]
    S <--> DB[("SQLite · rocky.db")]
    S <-->|job JSON and files| V[("Shared volume /data")]
    S -->|1. transcribe| M["GPU Pod · unified.py"]
    S -->|2. publish| P["CPU Pod · publish_scores.py"]
    M <-->|stems, MIDI, GP5| V
    P <-->|PDF, MP3, measure maps| V
    H["GPU05 monitor"] -->|GET /health| G
    DB --> B["GPU22 online backup"]
    B --> V
```

**Figure 1.** The worker releases the GPU before rendering. The shared volume lets the CPU publisher read the same run without transferring intermediate files through the phone.

### 1.2 Main dependencies and choices

| Layer | Main dependencies | Reason |
| --- | --- | --- |
| Android | Jetpack Compose, AndroidX, PdfRenderer, MediaPlayer | Native page rendering, audio and lifecycle handling |
| iOS | SwiftUI, PDFKit, AVFoundation, URLSession, Keychain | Native document access, playback, file transfers and session storage |
| Shared | Kotlin Multiplatform, Ktor, kotlinx.serialization, SQLDelight | One API contract and common music rules with platform-specific drivers |
| API and orchestration | FastAPI/Uvicorn, SQLite, FFmpeg, Kubernetes Python client | Persist long-running jobs and operate GPU/CPU work Pods through the in-cluster service account. |
| Inference and arrangement | BS-RoFormer SW, MuScriptor large, Beat This!, `beat_fix`, MIDI-GPT, PrettyMIDI, NumPy/SciPy, SoundFile | Separate stems, transcribe instrument candidates, correct beats, and arrange or generate requested parts. |
| TAB and publication | `tuttut` 0.0.7, PyGuitarPro, MuseScore 3, local alphaTab, Node.js/Chromium, `pdf-lib`, Poppler | Preserve string/fret choices in GP5/TAB and publish notation, measure metadata, and playback audio. |

### 1.3 Data and failure boundaries

**The gateway is the public boundary.** GPU22 runs a separate reverse tunnel and a single API writer. A tunnel outage interrupts requests while the worker can continue using the shared volume. GPU05 probes the public entry point so it can detect a broken route even when the API Pod is healthy.

**Keep credentials separate.** The iOS build reads the API key from the build Mac’s Keychain. The packaged key identifies the client and can be extracted. Account access still requires a user session. See the [iOS build guide](https://github.com/snuhcs-course/swpp-2026-project-team-03/blob/de95affaa3c993b9284c1db13767b5d81cd736e5/ios/README.md) and [deployment manifest](https://github.com/snuhcs-course/swpp-2026-project-team-03/blob/de95affaa3c993b9284c1db13767b5d81cd736e5/server/k8s/ws2/api-pod.yaml).

## 2. Design Details

<a id="21-android-api-and-score-interaction"></a>

### 2.1 Mobile clients, API, and score interaction

**Share rules, keep platform I/O native.** The [shared module](https://github.com/snuhcs-course/swpp-2026-project-team-03/tree/de95affaa3c993b9284c1db13767b5d81cd736e5/shared/src/commonMain) contains lineup and guitar-count rules, signup validation, progress estimates and `MeasureClock`. [RockyClient.kt](https://github.com/snuhcs-course/swpp-2026-project-team-03/blob/de95affaa3c993b9284c1db13767b5d81cd736e5/shared/src/commonMain/kotlin/com/team3/rocky/server/RockyClient.kt) handles JSON requests and restricts redirects to the same origin to avoid forwarding credentials.

| Task | Android | iOS |
|---|---|---|
| Choose and upload | `RockyApp.kt` and `ScoreJobs.kt` stream the selected recording through Ktor. | `Home.swift` imports a private copy. `API.swift` uses URLSession for file transfers. |
| Resume work | Active jobs live in memory. A Library sync restores completed work. | Pending IDs are saved by account. `JobUpdates.swift` can check them when iOS grants background time. |
| Read and listen | `ResultScreens.kt` renders pages and seeks the selected part after a bar tap. | `Score.swift` pages through a PDF, follows measures and plays the selected part. |
| Notify | Android tracks jobs while the app is in use or backgrounded. | [#114](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/114) has a foreground banner and local alerts after confirmed completion. Background scheduling is discretionary. |

**Practice mode selects one instrument type, including one or two guitars.** Band mode accepts a lineup. Only rehearsal scores can be shared inside a band. The viewer keeps files private. [Requirements and Specifications §7](Requirements-and-Specifications#7-user-interface-requirements) describes the Android screens.

| API boundary | Input | Output or durable effect |
| --- | --- | --- |
| `POST /jobs`, `GET /jobs/{id}` | Multipart audio, requested lineup and mode, then job ID | Job ID, state, queue/stage/progress, failure or rejection reason. Authenticated uploads record an owner and mode ([#59](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/59)). |
| `POST /jobs/{id}/cancel`, `DELETE /jobs/{id}`, `POST /jobs/{id}/retry` | Job ID | Cancel/delete or resume a validated run. |
| `GET /jobs/{id}/result`, `GET /jobs/{id}/files/{path}` | Completed job and listed relative artifact path | Result manifest and only its allowed files, optional per-part measure JSON and result-level measure times. |
| `POST /jobs/{id}/transpositions/{semitones}` and matching `GET` | Completed score, cumulative offset | Cached or asynchronous score variant. The original result remains available. |
| `/auth/*`, `/me/*`, `/bands/*` | Session token, profile, library, band actions | Server-side accounts, profiles, works, membership, and shared-score metadata. Email verification, reset, and account deletion have explicit endpoints ([#72](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/72), [#73](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/73)). |
| `PUT /jobs/{id}/rating`, `POST /bug-reports` | Score feedback or issue report | Stored feedback linked to job/account where available ([#67](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/67)). |
| `POST /events` | Allowlisted, bounded app-event batch after device-side consent | Server-side `app_events` rows. The Android sender is documented in [#91](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/91). |

**Validate at both ends.** The phone checks supported files where decoding is available. FFmpeg normalizes uploads to stereo 44.1 kHz WAV. Duration, silence and band-energy checks can reject an input at different processing stages.

### 2.2 Persistence and ownership

**SQLite owns accounts and the Library.** [accounts.py](https://github.com/snuhcs-course/swpp-2026-project-team-03/blob/de95affaa3c993b9284c1db13767b5d81cd736e5/server/rocky_server/accounts.py) uses WAL, foreign keys and a lock around the shared connection, including result fetching. A new login replaces previous sessions. A local [SQLDelight schema](https://github.com/snuhcs-course/swpp-2026-project-team-03/blob/de95affaa3c993b9284c1db13767b5d81cd736e5/shared/src/commonMain/sqldelight/com/team3/rocky/db/Bands.sq) backs isolated band flows. The production clients resolve membership and shares through the API.

| Data | Important relationship or fields | Storage |
| --- | --- | --- |
| `users`, `sessions`, email-code records | Account identity/settings, hashed password/token, device/session state | SQLite |
| `bands`, `band_members`, `shared_scores` | Membership and shares linked by account and band IDs | SQLite |
| `works` | `(user_id, work_id)` with job ID, title and part metadata | SQLite |
| `auto_saved_jobs` | One-time server-save marker for an authenticated completed job | SQLite |
| `ratings`, `bug_reports` | Feedback linked to job/account where provided. Ratings survive job deletion | SQLite |
| `experiment_jobs` | Job owner/mode, status and failure, selected model, decoded audio duration, stage start/end times | SQLite |
| `app_events`, `request_log` | Allowlisted app events, API route template, status and response-start latency | SQLite |
| `Job` JSON, `manifest.json`, result files | Operational state, pipeline hashes/stages, MIDI/GP5/PDF/MP3 | PVC |

```mermaid
erDiagram
    users ||--o{ sessions : has
    users ||--o{ works : saves
    users ||--o{ band_members : joins
    bands ||--o{ band_members : contains
    bands ||--o{ shared_scores : holds
    users ||--o{ shared_scores : shares
    experiment_jobs o|--o{ ratings : "logical job_id link"
    experiment_jobs o|--o{ app_events : "optional job_id link"
```

**Figure 2.** Job identifiers in telemetry and ratings are logical links. The server saves a completed job once, using `auto_saved_jobs` to avoid recreating a deleted Library entry. If a share lacks its download ID, the server resolves it from the owner’s work and repairs older records ([#93](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/93), [#111](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/111)).

### 2.3 Job lifecycle and concurrency

**Persist transitions before acting on them.** `JobStore` records `uploading → queued → running → publishing → complete`, with exits to `failed` or `cancelling → cancelled`.

- **Scheduling.** `ROCKY_PARALLEL=4` caps active songs. The runner waits for quota, observes Pods and collects logs. The four-job configuration uses two CPUs and 8 GiB per work Pod, two MIDI threads and a 6 GiB free-space check ([#48](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/48), [#50](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/50)).
- **Cancellation.** Persist the request before stopping the Pod. Restart recovery resolves outstanding cancellations. Authenticated jobs with a work ID survive suspended polling. Legacy jobs retain a 30-minute default timeout.
- **Key changes.** Apply the cumulative offset to the original. A per-song lock serializes competing variants while other songs proceed independently.

### 2.4 Unified music-processing pipeline

**Transcribe what is present and generate only missing requested parts.** Both paths use the same beat grid before the score is assembled.

![Figure 3: ROCKY Post Iteration unified music-processing pipeline](images/rocky-post-iteration-pipeline-v09.png)

**Figure 3.** [Vector diagram](images/rocky-post-iteration-pipeline-v09.svg). The stages exchange files through a run directory.

| Stage | Decision and effect |
|---|---|
| Separation | BS-RoFormer splits the recording. Beat This! uses the five non-vocal stems summed as `no_vocals.wav`. Vocals have no score. |
| Transcription | MuScriptor receives `piano.wav + other.wav` for seven keyboard and synth labels. The note gate keeps audible candidates. Empty requested parts enter generation. |
| Beat correction | `beat_fix` repairs tempo, missing beats and bar grouping using keyboard or guitar/bass evidence. Revert a repair that worsens downbeat consistency. Fall back to `align.py` on failure ([#58](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/58)). |
| Keyboard | `audio_chord.py` combines audio chord estimates with MIDI evidence. Rank candidates by duration, repetition and harmony, then fit one two-hand part with at most five notes and a 14-semitone span per hand ([#83](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/83)). |
| Guitar and bass | Split two guitars into lead and rhythm. Preserve a lead double-stop within nine semitones when appropriate. `tuttut` and `refine_positions` choose strings and frets. Bass stays monophonic ([#64](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/64)). |
| Generated parts | MIDI-GPT fills missing parts. After normalization, if at least three source instruments were heard, rest generated notes in bars with at most one source playing. Preserve the original part if the filter would erase it ([#110](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/110)). |
| Generated piano | Compare against audio and aligned guitar/bass to prune weak chromatic conflicts. Keep the input when supporting evidence or a regular grid is missing ([#102](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/102)). |

**Resume only validated stages.** Contract 19 records input, configuration and module hashes in `manifest.json`. A mismatch requires a fresh run directory. `full_score.mid` is the assembled result. `scores/score_outputs.json` lists published files.

### 2.5 Publication, score following, and notation

**One publication step serves both platforms.** MuseScore renders the band and two-hand keyboard scores. Local alphaTab renders guitar and bass TAB from GP5. The server synthesizes MP3 from score MIDI, so playback follows the chosen part.

- **Measure mapping.** `*.measures.json` stores rectangles in PDF points. `measure_times.json` maps measures to recording time where available. The viewer maps a tap to a measure and seeks its audio. Android can infer barlines from images for legacy files. The merged iOS viewer relies on supplied geometry.
- **Readability.** The band score reuses the piano hand split, keeps one clef per guitar/bass staff and hides redundant rests without changing timing ([#74](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/74), [#82](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/82), [#100](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/100)).
- **Chord labels.** Place names over TAB, piano and the highest eligible non-drum staff. Merge same-root half-bar names and widen bars with two names ([#94](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/94), [#96](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/96)). [#115](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/115) hides a standalone fifth suffix (`F5 → F`, `Gb5 → Gb`). Preserve `m7b5`, pitches, MIDI and audio. Deployment affects newly rendered PDFs. Existing files stay unchanged.

### 2.6 Guitar-count model route

**Known counts bypass inference.** For unknown guitar counts with surviving notes, the bundled four-score ExtraTrees classifier avoids a second feature extraction pass. If the classifier or features fail, use the stereo/skyline rule and record the reason in `guitar_count.json`. Preserve the assigned model on resume. Earlier classifier choices remain selectable for reproducibility. Ratings do not update models online ([#75](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/75), [#76](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/76)).

### 2.7 Telemetry, retention, and operations

| Data | Policy |
|---|---|
| Android diagnostics | After consent, queue bounded event batches and send allowlisted properties. Exclude credentials, names, titles and free text. Crashlytics adds the screen name. The iOS client in [#114](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/114) has no equivalent event sender ([#89](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/89), [#91](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/91)). |
| Job and request records | Record status, model, duration and stages separately from API route, status and response-start latency. |
| Audio and scores | Delete uploaded audio after processing. Synthesized playback expires after 24 hours. Scores remain available through the Library. |
| Operations | Mask query values in saved API logs. Keep compressed logs and daily integrity-checked SQLite backups for 14 days on GPU22 ([#99](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/99)). |

### 2.8 Design patterns in the implementation

**Strategy varies execution. Repository varies storage.** The runner factory selects a strategy at startup. The Android band screens consume one repository interface.

#### Pattern 1 — Strategy: interchangeable job runners

**Use one worker for cluster and local execution.** Branching on the environment inside every stage would duplicate cancellation and retry logic. [`make_runner`](https://github.com/snuhcs-course/swpp-2026-project-team-03/blob/de95affaa3c993b9284c1db13767b5d81cd736e5/server/rocky_server/runners.py#L413) selects a concrete runner once.

```python
def make_runner(kind: str):
    if kind == "agent":
        from .agent_runner import AgentRunner
        return AgentRunner()
    if kind == "kubernetes":
        return KubernetesRunner()
    if kind == "subprocess":
        return SubprocessRunner()
    raise ValueError(f"unknown ROCKY_RUNNER {kind!r} (agent, kubernetes or subprocess)")
```

**Roles.** `Worker` is the caller. The runners expose MIDI, publication, transposition and cancellation operations. `KubernetesRunner` manages Pods, `SubprocessRunner` invokes local commands and `AgentRunner` delegates work. The job state machine stays in one place.

#### Pattern 2 — Repository: server-backed and local band data

**Keep storage decisions out of Compose.** Calling SQLite or HTTP from each screen would duplicate membership rules. [BandRepository.kt](https://github.com/snuhcs-course/swpp-2026-project-team-03/blob/de95affaa3c993b9284c1db13767b5d81cd736e5/app/src/main/java/com/team3/rocky/band/BandRepository.kt) defines the operations used by both paths. This excerpt omits unrelated methods.

```kotlin
interface BandRepository {
    suspend fun myBands(user: User): List<BandSummary>
    suspend fun detail(bandId: Long): BandDetail?
    suspend fun create(user: User, name: String, instrument: String): BandResult
    suspend fun share(user: User, bandId: Long, work: Work): Boolean
}
```

**Roles.** Band screens call `BandRepository`. [ServerBandRepository](https://github.com/snuhcs-course/swpp-2026-project-team-03/blob/de95affaa3c993b9284c1db13767b5d81cd736e5/app/src/main/java/com/team3/rocky/band/ServerBandRepository.kt) maps authenticated API responses to the domain model. `LocalBandRepository` delegates to `BandDatabase` and shared SQLDelight storage. Switching backends leaves screen logic intact.

## 3. Decisions, Limitations, and Integration

### 3.1 Key decisions

| Choice | Benefit | Cost |
|---|---|---|
| Server jobs and polling | Long inference survives mobile suspension. | Progress and completion depend on the next successful refresh. |
| Shared Kotlin rules with native views | Both clients use the same part and timing conventions. | Native controls, file permissions and notifications need separate implementations. |
| Separate GPU and publication Pods | Release scarce GPU capacity before rendering. | Stages must agree on file paths, hashes and formats. |
| Single SQLite writer | Simple transactions and online backups. | Horizontal API scaling needs a new concurrency design. |

### 3.2 Known limits and follow-up checks

- **Timing.** A separate intro meter can disagree with the keyboard arranger’s grid. Variable tempo and mid-song meter changes can shift measure alignment.
- **Availability.** One gateway and one course GPU workspace remain dependencies. A local cache cannot recover an unpublished score.
- **Versioning.** A source merge leaves installed clients, deployed Pods, model files and published PDFs at their previous versions until separately updated.

<a id="33-source-integration-status-2026-12-13"></a>

### 3.3 Source integration status (2026-12-15)

**Review and build from `main`; no component-branch assembly is required.** The stable tag `final-source-2026-12-15` identifies the integrated source. The root README and component guides describe the current layout, build commands and external runtime requirements. [Source revisions and boundaries](https://github.com/snuhcs-course/swpp-2026-project-team-03/blob/main/docs/SOURCE_INTEGRATION.md) and [integration validation](https://github.com/snuhcs-course/swpp-2026-project-team-03/blob/main/docs/INTEGRATION_VALIDATION.md) are in the same checkout.

| Area in `main` | Integrated component revision | Boundary |
|---|---|---|
| `app/`, `ios/`, `shared/`, `server/` | `app/my-band` at [de95aff](https://github.com/snuhcs-course/swpp-2026-project-team-03/commit/de95affaa3c993b9284c1db13767b5d81cd736e5) · #114 | Android, SwiftUI, shared Kotlin and FastAPI. Generate the Xcode project from `ios/project.yml`. |
| `ml/pipeline/`, `ml/gp5_to_pdf/` | `ml/unified-pipeline` at [16757ea](https://github.com/snuhcs-course/swpp-2026-project-team-03/commit/16757ea850cd900183168a8e548a93beb2b0b487) · #115 | Pipeline contract 19 and publication. Checkpoints and rendering dependencies remain external. |
| `ml/guitar_tab/` | `ml/guitar-tab` at [dc7c785](https://github.com/snuhcs-course/swpp-2026-project-team-03/commit/dc7c7855fefdc1ea6288dbbe20c905e4ef2f8e2f) · #119 | Repeat-aware lead/rhythm refinement; deploy `repeat_fix.py` with the TAB module. |
| `ml/beat_align/`, `experiments/beat-fix/` | Prior `main` at [9b41d8f](https://github.com/snuhcs-course/swpp-2026-project-team-03/commit/9b41d8fcfe6b70f1b77a589309a45033baa68647) · #117 | Beat/bar correction, including mixed beat levels. Runtime staging maps `experiments/beat-fix` to `beat_fix`. |
| `ml/midigpt/` | `feature/midigpt` at [d8b12fe](https://github.com/snuhcs-course/swpp-2026-project-team-03/commit/d8b12fec1c3c8b2a0d0ba9bd4990496cfbefb9f6) | Missing-part adapter; models and per-song result exports are not bundled. |

Former component branches retain their histories. The integrated source does not install itself on SGS, migrate the production database or publish a store build. Record the deployed client, API, module and model hashes separately for each rollout.

**Evaluated build.** Android 1.11 (12) was built from `147f06b315523d4a78cd38d38854107b68c9155f`. Its beta processing revision was `354f26c4ab855ad9be0c6120a5ffeb65409e7c41`. iOS and later fixes in the final source were outside that cohort. The [Release Readiness Report](Release-Readiness-Report) remains the source for those results.

**Open follow-ups at integration.** Transcribed-only audio and UI (#108/#109), further iOS UI/optional APNs (#116), and Library folders (#118) remain separate PRs. They are not presented as merged final-source features.
