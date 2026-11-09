# Design Documentation - ROCKY

## Document Revision History

| Version | Date | Changes |
| --- | --- | --- |
| 0.1 | 2026-10-08 | Initial client/server/ML boundaries and Iteration 1 Android demo. |
| 0.2 | 2026-10-08 | Added the initial architecture graphic and proposed MuScriptor/Beat This/REMI-z flow. |
| 0.3 | 2026-10-22 | Updated Android authentication and demo design; replaced the proposed REMI-z/M2M arrangement flow with vocal removal, transcription, beat alignment, and missing-part generation using MIDI-GPT. Clarified branch status and integration gaps. |
| 0.4 | 2026-10-23 | Corrected Beat This alignment's meter behavior: infer one N/4 meter from downbeats rather than force 4/4. |
| 0.5 | 2026-11-06 | Updated the current app/server/GPU design; added system and music-pipeline figures, dependencies, data contracts, local schemas, and branch integration plan. |
| 0.6 | 2026-11-09 | Updated GP5-to-PDF design and figures from external Tabtify to local alphaTab; distinguished the SGS deployment from open PR #14, and recorded PR #7's merge into main after clarifying its single-tempo output. |

## 1. System Design

This page describes the **current ROCKY implementation and planned Git consolidation**. It distinguishes the live audio-processing path from the bundled offline demo and distinguishes deployed SGS copies from source branches. A user selects the band's desired instruments and either supplies the original lineup or marks it unknown. The pipeline transcribes only the allowed original instrumental stems, generates requested missing parts, and publishes full-band and per-part scores and playback audio.

### 1.1 Runtime scope

The current application includes a live path from an Android audio selection to a FastAPI service and an SGS GPU pipeline. The app also keeps a separate **bundled demo** path that needs no server. These paths share the result UI but must not be confused: selecting the demo song reads `app/src/main/assets/demo/`; selecting a device audio file uploads that file and downloads newly generated results.

### 1.2 System architecture and control flow

![ROCKY system architecture: Android device, laptop bridge and agent, SGS API and work Pods, persistent volume, and local alphaTab rendering](images/rocky-iteration-3-architecture.svg)

**Figure 1.** The blue path carries the user's selected audio and lineup to the API, then returns job status and downloadable files to the app. Purple links are Pod-control requests and agent heartbeats. Green links represent shared files on the SGS PVC. The offline demo reads bundled Android assets and does not enter the server path.

[Open the architecture figure at full size](images/rocky-iteration-3-architecture.svg).

The API Pod is CPU-only and mounts the existing `muscriptor-data` PVC at `/data` on `ferrari`. The worker saves job JSON there and queues songs in creation order (`ROCKY_PARALLEL=1` in `server/k8s/api-pod.yaml`). The team account cannot grant the API Pod Kubernetes Pod-creation permissions, so `ROCKY_RUNNER=agent` asks `server/agent/rocky_agent.py` on an authenticated laptop to create and watch **`kind: Pod`** GPU and CPU work Pods. The agent heartbeats to the API, retries when GPU quota prevents creation, reports completion or failure, and removes only its work Pods. The phone reaches the CPU API through `kubectl port-forward` on the laptop and `adb reverse` over USB. The live path therefore needs the API Pod, laptop connection, and agent to remain available while processing.

This is an orchestration split, not two user operations. After an upload, the server runs `unified.py` with `--no-publish` in the GPU Pod, then `publish_scores.py` in a CPU Pod; the user does not manually convert GP5 or render PDF/MP3. Running `unified.py` alone without `--no-publish` also triggers publication when its rendering dependencies are available. Server work Pods inherit the TA-required Pod kind and use the same PVC; the historical Job manifests under `ml/pipeline/sgs/legacy/` are not the active deployment design.

### 1.3 External libraries and services

| Layer | Dependencies used by the current design | Role |
| --- | --- | --- |
| Android | Kotlin, Jetpack Compose/Material 3, AndroidX, `HttpURLConnection`, `PdfRenderer`, `MediaPlayer`, `SQLiteOpenHelper`, `SharedPreferences`, `FileProvider` | UI and navigation, REST client, PDF viewing, playback, device-local identity/storage, and sharing. |
| API and Pod control | Python, FastAPI/Uvicorn, `python-multipart`, Kubernetes Python client for Pod specifications, laptop `kubectl`, FFmpeg for audio decoding | Upload/status/result endpoints, queue coordination, Pod creation, and WAV preparation. |
| Inference and music processing | BS-RoFormer SW via `bs-roformer-infer`, MuScriptor large, Beat This!, PrettyMIDI, MIDI-GPT, PyGuitarPro, tuttut | Six-stem separation, per-stem transcription, beat-grid detection, MIDI editing/generation, and playable guitar/bass TAB. |
| Score publication | MuseScore 3, local alphaTab renderer (Node.js/Chromium), `pdf-lib`, Poppler `pdfinfo` | Standard-notation PDFs and synthesized MP3s; GP5-based guitar/bass TAB PDFs; artifact and page validation. |

The Android APK contains neither model weights nor the Python inference runtime. The source branches pin package-level dependencies; the SGS installation stores model checkpoints and caches under `/data`. The deployed GP5-to-PDF path renders with local alphaTab on SGS, so GP5 files do not need to leave the workspace for conversion. This source change is under review in PR #14 and is not yet merged into `perf/pipeline-latency`.

### 1.4 Architectural choices and rationale

| Choice | Why it was made | Consequence |
| --- | --- | --- |
| Android client + REST API + SGS inference instead of on-device inference | Six-stem separation, MuScriptor large, and MIDI-GPT require the existing GPU/model environment; the phone remains an interaction and playback client. | A live run requires network access to the SGS service; the bundled demo remains available offline. |
| REST upload/status polling instead of a persistent WebSocket | A song is a long-running job with discrete states and downloadable artifacts; job IDs allow the app to poll after transient connection loss. | The app polls every two seconds and the server stores job state independently of any one HTTP connection. |
| Laptop agent instead of Kubernetes permissions on the API Pod | The team account cannot grant the API Pod the Role/RoleBinding needed to create Pods. | The agent must remain connected; it starts and cleans up work Pods using the laptop's authorized `kubectl` identity. |
| Separate GPU and CPU publication Pods | Inference and TAB need a GPU, while MuseScore and PDF/MP3 export do not. | The GPU is released before publication; both stages exchange files through the same PVC. |
| Explicit original and requested lineups | Stem presence and guitar count are ambiguous when inferred only from audio. | Known absent stems are not transcribed; an unknown original still uses automatic detection, with its inherent errors. |

## 2. Design Details

### 2.1 Android, API, and persistence contracts

The app's four tabs are **New Score, Progress, Storage, and My Band**. `RockyApp.kt` owns screen and lineup state: a user chooses requested piano, bass, drums, and one or two guitars, selects a device audio file or bundled demo, then gives the original lineup or chooses “unknown” for the whole song. The app rejects a known original with zero guitars and a request for two generated guitars. Authentication, account/profile data, saved works, and bands remain device-local (`UserDatabase`, `WorkStore`, `BandDatabase`); band membership is not synchronized across devices. The new band screens support creating/joining a band and sharing saved works among local accounts. The demo email-verification flow displays the code in the app rather than delivering an email.

`ScoreJobs` keeps a live job list outside individual screens, uploads on an IO coroutine, polls every two seconds through `ServerProgress`, and downloads results before marking the job complete. Its in-memory job list does **not** survive an app-process restart. `ResultScreens.kt` reads the downloaded PDF as pages, uses the published MP3 (or MIDI fallback) for playback, and exports chosen full-band or part files. Downloaded scores are cached under the app's private `files/scores/<workId>/` directory, with `result.json` written last so it indicates a complete download. The server keeps job records and output files on the PVC; on restart, interrupted running/publishing jobs return to the queue and the pipeline can resume validated stages.

| Boundary | Request/input | Output/meaning |
| --- | --- | --- |
| App → API | `GET /health` | A simple `ok` response for the app's server-connection check. |
| App → API | `POST /jobs` multipart `file`, `title`, `requested`, `lineup`, `original`; an empty original means whole-song unknown | 12-character job ID and `queued` state. The app's `piano`, `guitar`, `guitar2` naming is converted server-side to pipeline `keyboard`, `guitar1` or `guitar2`. |
| App → API | `GET /jobs/{id}` | `uploading`, `queued`, `running`, `publishing`, `complete`, or `failed`; queue position, note/error, stage, completed/total, fraction, and ETA. Four app stages are separation, transcription, beats, and arrangement, weighted 10/75/5/10%. |
| Agent ↔ API | `GET /agent/next`, `POST /agent/requests/{rid}/heartbeat`, `POST /agent/requests/{rid}/done` | A Pod specification, lease/heartbeat updates, and a terminal Pod phase/log. The API itself does not create the work Pod in the current deployment. |
| API → pipeline | Uploaded WAV (other accepted formats are decoded by the server), output directory, `--original`, `--requested`, `--resume --no-publish` | Per-song `manifest.json` and `full_score.mid`; the current manifest contract is 10. The pipeline preserves stage logs and checks completed outputs before resuming. |
| Publisher → API | Run directory containing `full_score.mid` and processed GP5 files | `scores/score_outputs.json` version 5, full-band and part PDF/MP3/MIDI references, file hashes, page counts and conversion provenance. |
| API → app | `GET /jobs/{id}/result`, then `GET /jobs/{id}/files/{path}` | Full-band and per-instrument files plus original/generated-part labels. Only files named by the result contract can be downloaded. The app shows PDF pages, plays MP3 with MIDI fallback, and exports selected files. |

The server rejects unsupported audio extensions, empty files, oversized uploads, invalid `requested` values, the unsupported zero-to-two-guitars combination, and access to arbitrary paths on the PVC. `X-Rocky-Key` is optional in the API code; the current `rocky-api` manifest leaves it unset because the service is reached through local port forwarding. The API has no server-side user account mapping: its job IDs are independent of the app's local login. Public exposure would require a separate authentication and authorization design.

| State owner | Stored data | Lifetime and responsibility |
| --- | --- | --- |
| Android `UserDatabase`, `BandDatabase`, and `WorkStore` | Accounts, local band membership/shared-work metadata, per-user saved works | Device-local SQLite and preferences; no cross-device synchronization. |
| Android `ScoreJobs` | Active progress, server job ID, error, selected lineups | Process memory only; navigation does not cancel it, but an app-process restart loses this list. |
| Android `ScoreStore` | Downloaded PDF, MP3, MIDI, and `result.json` | App-private files keyed by local work ID; the last-written `result.json` marks a finished bundle. |
| API `JobStore` | Job ID, upload name, original/requested lineups, state and error | JSON files on the SGS PVC; queued/running work is recovered on server restart. |
| Pipeline run directory | `manifest.json`, stage logs, intermediate MIDI/GP5 and final files | PVC files for stage validation, resume, publication and result download. |

### 2.2 Local database schemas and server job model

The two Android SQLite files are independent. The primary keys and relationships below are the schema implemented by `auth/UserDatabase.kt` and `band/BandDatabase.kt` in the app branch, rather than a proposed server database.

| Database / table | Key columns and constraints | Relationship |
| --- | --- | --- |
| `rocky_users.db / users` | `id` PK; unique `email` and case-insensitive unique `nickname`; `password_hash`, `instruments`, `auth_provider`, `provider_user_id`, `terms_agreed_at`, `created_at`, `last_login_at` | Local login/profile record. A unique index covers `(auth_provider, provider_user_id)`; only email login is currently active. |
| `rocky_bands.db / bands` | `id` PK; `name`, unique `invite_code`, `owner_id`, `created_at` | One band has many members and shared scores. `owner_id` is a logical reference to a user in the **other** database, not an SQLite foreign key. |
| `rocky_bands.db / band_members` | Composite PK `(band_id, user_id)`; `nickname`, `instrument`, `joined_at` | `band_id` references `bands(id)` with cascade delete; `user_id` is a logical local-user reference. |
| `rocky_bands.db / shared_scores` | `id` PK; `band_id`, `work_id`, `title`, `instruments`, `work_date`, `original`, sharer fields, `shared_at`; unique `(band_id, work_id)` | `band_id` references `bands(id)` with cascade delete. `work_id` points to device-local saved-work metadata, not a server-owned score. |

`WorkStore` serializes per-user saved-work lists in Android preferences; `ScoreStore` places the corresponding downloaded files in app-private storage. The API instead uses one JSON `Job` record per ID on the PVC: title, uploaded filename, app and pipeline lineups, state, timestamps, note, and error. It has no relational user or band key. A run's `manifest.json` records input/configuration hashes and completed stages; `scores/score_outputs.json` version 5 describes the full-band and per-instrument artifact paths, pages, audio sources, and hashes. The API exposes only existing paths named by that publication record.

### 2.3 State and failure semantics

The server persists the uploaded audio before placing a job in the queue, then runs GPU inference and CPU publication in order. A stage failure changes the job to `failed` and exposes the pipeline's stage-specific error when available. `unified.py --resume` skips only completed stages whose outputs still validate and rejects a manifest created for another input or configuration. The app retries status requests after a transient network error and can retry its own failed flow; after upload, retry can reuse the known server job ID. Removing a job from the app's progress list cancels its local coroutine; the API does **not** expose a server-side cancel endpoint, so it does not guarantee that an already queued or running Pod stops.

### 2.4 Unified music-processing data flow

`perf/pipeline-latency` runs one song per `unified.py` invocation. Models and checkpoints live on the SGS volume, outside the Android APK and Git source. The live pipeline is:

![ROCKY Iteration 3 pipeline: BS-RoFormer six stems, per-instrument MuScriptor, Beat This alignment, TAB and MIDI-GPT branches, assembly, and automatic publication](images/rocky-iteration-3-pipeline.svg)

**Figure 2.** The six separated stems form the tree. Only drums, bass, guitar, and piano can enter MuScriptor; the declared original lineup selects which of those four are transcribed. All five non-vocal WAV stems, including `other`, make the Beat This input, while neither vocals nor `other` becomes a MIDI track. The branches meet at `aligned.mid`, split again for TAB, retained parts, and missing-part generation, then rejoin at `full_score.mid`. The GPU Pod produces MIDI/GP5; the CPU Pod publishes PDFs and MP3s without manual conversion. [Open the pipeline figure at full size](images/rocky-iteration-3-pipeline.svg).

| Step | Input → output | Design rule |
| --- | --- | --- |
| 1. Separation | Uploaded audio → `stems/{vocals,drums,bass,guitar,piano,other}.wav` and `stems/no_vocals.wav` | BS-RoFormer SW fixed 6-stem model replaces Demucs. `no_vocals.wav` sums all five non-vocal stems, **including `other`**. |
| 2. Transcription | Declared original drum, bass, guitar, and piano stems → `stem_midi/<part>.mid` | MuScriptor **large** runs on the four stems when the original lineup is unknown, or only on declared original instruments when known. Two bounded GPU workers are the current default. Vocal and `other` are never transcribed. |
| 3. Merge and timing | Stem MIDI → `stems_merged.mid`; `no_vocals.wav` → `beats.json`; both → `aligned.mid` | Piano/electric-piano/organ notes from the piano stem become one piano track with duplicate/overlap cleanup. Beat This always receives `no_vocals.wav`, regardless of declared lineup. Alignment first applies drum-based timing correction, then maps notes to Beat This beats/downbeats. |
| 4. TAB and missing parts | `aligned.mid`, original/requested lineups → guitar/bass GP5 and processed MIDI; missing targets → MIDI-GPT `_only.mid` | `skyline_tab.py` chooses lead/rhythm split and reduces chords; `bass_tab.py` and tuttut assign playable string/fret positions. MIDI-GPT receives the aligned instrumental context and generates only requested missing roles, including a second guitar when the original has one. Generated notes are capped at the later of audio duration and aligned-MIDI end before assembly. |
| 5. Assembly | Processed requested parts + normalized generated parts → `full_score.mid` | Excludes vocal, `other`, and original instruments the user did not request from the **final** score. Existing but unrequested instrumental parts may remain as MIDI-GPT context before this step. |
| 6. Publication | `full_score.mid` and guitar/bass GP5 → `scores/*.pdf`, `scores/*.mp3`, `scores/*.mid`, `scores/score_outputs.json` | MuseScore renders full-band, piano, and drums notation; `ml/gp5_to_pdf/convert.js` renders guitar/bass GP5 to TAB PDFs with local alphaTab. MP3s are synthesized by rendering imported MuseScore `.mscx` scores to preserve the MIDI's instrument programs; they are **not** recordings of the source audio. PDF/MP3 exports use two bounded CPU workers by default. |

Guitar-count routing is explicit. Original 2 → requested 2 uses skyline `--split always`; 2 → 1 uses `--split never` and chord compression; 1 → 1 uses `--split never`; 1 → 2 keeps the transcribed guitar and generates another through MIDI-GPT. Original 0 → requested 1 generates one guitar; 0 → 2 is unsupported. When original lineup is unknown, skyline's automatic split estimates one or two original guitars and the same rules then apply. `guitar2` is a **count**, not a separate independent instrument class.

The full-band PDF uses standard notation. Part PDFs for guitar and bass carry TAB from processed GP5; when the second guitar was generated, the two guitars also have separate TAB PDFs. Publication creates part MIDI and MP3 files alongside the PDFs. MuseScore score import and explicit staff names preserve distinctions such as electric guitar, electric bass, piano, and drum set in published outputs. The source `full_score.mid` and processed GP5 files remain available for inspection. `manifest.json` records configuration, stage status and timings; `score_outputs.json` is written only after exports validate. This makes resuming an interrupted song different from starting a new song with different inputs.

### 2.5 Concurrency, retention, and caching

The server's current `ROCKY_PARALLEL=1` allows one active song on its GPU workspace and keeps later uploads queued. Within that song, `transcribe_with_progress.py` runs two bounded MuScriptor workers by default, starting guitar and bass stems first; it does not launch an unbounded process for every stem. The publication stage uses two bounded workers for independent score and audio exports. These are distinct concurrency controls: increasing per-song workers does not increase the number of songs the server admits.

The SGS PVC provides stage exchange and restart recovery. Model downloads and Python caches are directed to `/data/cache` rather than recreated per Pod; models themselves are installed on the PVC, not committed to Git. Each stage records validated output and logs in the run directory, so `--resume` can reuse only matching work. When a server job completes, `server/rocky_server/jobs.py` removes the uploaded/decoded audio and separated WAV stems to reclaim space; MIDI, GP5, published PDFs/MP3s, manifests, and job metadata remain. The app downloads its own result bundle into private storage. This retention strategy favors reproducible published artifacts over keeping every large intermediate audio file.

## 3. Decisions, Limitations, and Integration

### 3.1 Design decisions

Android handles user interaction and local sharing; the API owns upload, queue, progress and result access; the laptop agent bridges the team's Kubernetes permission gap; the GPU Pod performs model inference and TAB; the CPU Pod renders shareable artifacts so GPU time is released after inference. The Pod/PVC arrangement is specific to the current SGS workspace, not a portable Android dependency. GP5-to-PDF runs locally with alphaTab in the CPU publication environment.

The API uses file-backed job JSON instead of introducing a server database for the current single-workspace queue. Atomic writes and a persistent volume permit restart recovery with a small deployment surface; the tradeoff is that this is not yet a multi-tenant service. BS-RoFormer supplies the six stem categories required by the band workflow; the vocal and `other` stems still contribute to separation/beat context but not final instrument tracks. The GP5-to-PDF path uses local alphaTab to preserve guitar/bass TAB formatting rather than treating a MIDI notation export as equivalent to the GP5 fingering. Rendering MP3 from an imported MuseScore score preserves instrument patches that direct MIDI-to-MP3 export did not preserve.

### 3.2 Current limits

Instrument-presence inference can be wrong when the original lineup is unknown. Beat alignment uses a song-level tempo/meter estimate rather than following every tempo change. TAB playability rules and MuScriptor piano cleanup are heuristics requiring musician review. The app's job list is in memory, app accounts/bands are local, the server has no per-user authorization, and USB plus the laptop agent is needed for live demos. A local `README.md` in the ML branch still describes Android as bundled-only, while `server/README.md` contains older Job and publication-contract terminology; the source code and this section describe the current cross-branch design. These README mismatches should be corrected during consolidation.

The deployed SGS publisher uses local alphaTab for GP5-to-PDF. The corresponding pipeline integration is in [PR #14](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/14) (`feat/gp5-alphatab-pipeline`, `4b829a2`), still open against `perf/pipeline-latency`; deployment on the PVC does not imply that PR is merged.

### 3.3 Source branches and integration plan

The implementation is distributed across branches. A deployed copy on the SGS volume is not a Git merge. The following table began as a 2026-11-06 source snapshot; the GP5-to-PDF and guitar TAB rows were updated on 2026-11-09.

| Component | Source ref and path | Review/integration state |
| --- | --- | --- |
| Iteration 3 demo snapshot | [`iteration-3-demo`](https://github.com/snuhcs-course/swpp-2026-project-team-03/tree/iteration-3-demo) `8b702bc` | Contains the app and server, **not** the unified ML source tree. Five commits ahead of `app/my-band` at inspection. |
| Android app and backend | [`app/my-band`](https://github.com/snuhcs-course/swpp-2026-project-team-03/tree/app/my-band) `3de85c3`: `app/`, `server/` | Server connection merged by [PR #10](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/10) into this branch; `iteration-3-demo` descends from it. |
| Unified orchestration and score publication | [`perf/pipeline-latency`](https://github.com/snuhcs-course/swpp-2026-project-team-03/tree/perf/pipeline-latency) `7381dfb`: `ml/pipeline/` | [PR #11](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/11) open, based on the piano integration [PR #9](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/9), also open. The SGS `/data/pipeline` deployment is a separate copy. |
| Guitar and bass TAB | [`ml/guitar-tab`](https://github.com/snuhcs-course/swpp-2026-project-team-03/tree/ml/guitar-tab) `c70ad03`: `ml/guitar_tab/` | [PR #7](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/7) merged into `main` as `0ae06bb` on 2026-11-09; the SGS unified runner loads a separately installed module copy, which must still be version-checked independently. |
| Beat alignment | [`ml/beat-alignment`](https://github.com/snuhcs-course/swpp-2026-project-team-03/tree/ml/beat-alignment) `f09a0a9`: `ml/beat_align/` | [PR #3](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/3) open; loaded from a separately installed module directory. |
| Missing-part generation | [`feature/midigpt`](https://github.com/snuhcs-course/swpp-2026-project-team-03/tree/feature/midigpt) `d8b12fe`: `ml/midigpt/` | [PR #4](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/4) open; model weights are installed separately. |
| GP5-to-PDF | [`feat/gp5-alphatab-pipeline`](https://github.com/snuhcs-course/swpp-2026-project-team-03/tree/feat/gp5-alphatab-pipeline) `4b829a2`: `ml/gp5_to_pdf/` | [PR #14](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/14) open against `perf/pipeline-latency`; matching publisher and converter files are deployed on the SGS shared volume. |

GitHub's comparison of `iteration-3-demo` and `perf/pipeline-latency` reports **no common ancestor**. They cannot be integrated with an ordinary common-base PR. PR #10 is merged into the app branch and PR #7 into `main`, whereas PRs #3, #4, #9, and #11 remain open in their respective branch chains. Running all modules on the same GPU volume does not change those Git relationships.

**Plan for one reviewable repository tree:**

1. Review the ML PR chain in dependency order: piano merge [#9](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/9), then latency/publication [#11](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/11). Review module PRs [#3](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/3), [#4](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/4), and [#7](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/7), plus the GP5-to-PDF branch. Record each accepted source SHA; do not treat an open PR as merged.
2. Create an integration branch **from `iteration-3-demo`**. Import only `ml/pipeline/` at `7381dfb` and the required `ml/beat_align/`, `ml/guitar_tab/`, `ml/midigpt/`, and `ml/gp5_to_pdf/` module source and tests at reviewed SHAs, in separate commits that name their source branches. Exclude model weights, caches, generated song outputs, and personal documents. This selective import avoids forcing two unrelated root histories together and makes one combined tree reviewable by PR.
3. Adapt installation paths and deployment documentation so the checked-in module versions, SGS `/data` installation, `pipeline_contract` 10, and publication contract 5 agree. Update the old README statements; keep active deployment manifests as `kind: Pod`. Verify that the server's lineup mapping, stage names, result parser, and the app's `guitar`/`guitar2` display match the imported pipeline.
4. Open an integration PR into `iteration-3-demo` for team review. Keep verification procedures and results in the separate Testing Documentation; merge only after the reviewers accept the interface and deployment changes, then deploy the reviewed SHA.

This is a proposed integration sequence, **not** a claim that the branches have already been merged. The design above describes interfaces and ownership; the separate Testing Documentation records verification.
