# Design Documentation — ROCKY

## Document Revision History

| Version | Date | Changes |
| --- | --- | --- |
| 0.1 | 2026-10-08 | Initial client/server/ML boundaries and Iteration 1 Android demo. |
| 0.2 | 2026-10-08 | Added the initial architecture graphic and proposed MuScriptor/Beat This/REMI-z flow. |
| 0.3 | 2026-10-22 | Updated Android authentication and demo design; replaced the proposed REMI-z/M2M arrangement flow with vocal removal, transcription, beat alignment, and missing-part generation using MIDI-GPT. Clarified branch status and integration gaps. |
| 0.4 | 2026-10-23 | Corrected Beat This alignment's meter behavior: infer one N/4 meter from downbeats rather than force 4/4. |
| 0.5 | 2026-11-06 | Updated the current app/server/GPU design; added system and music-pipeline figures, dependencies, data contracts, local schemas, and branch integration plan. |
| 0.6 | 2026-11-09 | Updated GP5-to-PDF design and figures from external Tabtify to local alphaTab; distinguished the SGS deployment from open PR #14, and recorded PR #7's merge into main after clarifying its single-tempo output. |
| 0.7 | 2026-11-20 | Updated Iteration 4 app, server, and pipeline design: automatic source-instrument decisions, personal practice, server accounts and ratings, cancellation and key changes, input gates, alpha guitar-count candidates, direct in-cluster Pod orchestration, PDF measure metadata, and score-follow rendering. Distinguished merged source, open PRs, and SGS deployment. |
| 0.8 | 2026-12-03 | Iteration 5 public tunnel, synchronized accounts and library, four-job queue, revised guitar-count default, piano/synth arrangement with audio chord prior, beat correction, TAB and notation improvements, telemetry and operations. Added implementation-level design patterns and updated source-versus-deployment status. |
| **0.9** | **2026-12-11** | **Post Iteration design: server-owned job completion and Library recovery, part-matched score playback, generated-part rests and piano harmony guidance, notation refinements, beta telemetry and DB backup. Replaced Figure 3 with a compact source-flow diagram and updated source integration status.** |

This is an implementation map for the development team, based on the component branches and merged PRs available on 2026-12-11. `main`, the component branches, the released APK, and the copies running on SGS are different artifacts. A merged PR does not itself deploy a Pod or replace code on a PVC. Requirements and measured evaluation results belong in [Requirements and Specifications](Requirements-and-Specifications) and [Testing Documentation](Testing-Documentation), respectively.

## 1. System Design

### 1.1 Scope and component boundaries

The Android application uploads a recording and a requested band lineup or a single practice instrument. It does not require the user to identify every instrument in the source. The API persists a job, schedules GPU transcription and CPU publication, and returns a manifest of downloadable score files. The pipeline decides which requested parts are already present and invokes MIDI-GPT only for missing parts. The result includes a full-band score, individual parts, and temporary synthesized playback audio. The app also supports accounts, a synchronized Library, bands, feedback, and score-follow playback.

```mermaid
flowchart LR
    A["Android app<br/>Compose, upload/poll, Library, PDF + MP3"] -->|HTTPS REST| G["Public team gateway"]
    G --> T["GPU22 rocky-tunnel Pod<br/>reverse SSH tunnel"]
    T --> S["rocky-api CPU Pod<br/>FastAPI + KubernetesRunner"]
    S <-->|"accounts, bands, works, jobs ledger,<br/>ratings, events"| DB[("SQLite rocky.db")]
    S <-->|"uploads, job JSON, runs, scores"| PVC[("SGS shared PVC /data")]
    S -->|"create / observe / delete"| M["GPU MIDI Pod<br/>unified.py --no-publish"]
    S -->|"create / observe / delete"| P["CPU PDF Pod<br/>publish_scores.py"]
    M <-->|"stems, MIDI, GP5, manifest"| PVC
    P <-->|"PDF, MP3, measure files"| PVC
    A <-->|"downloaded files and local cache"| L[("Android private storage")]
    H["GPU05 health-check Pod"] -->|"public /health + alerts"| G
    B["GPU22 rocky-dbbackup Pod"] -->|"SQLite online backup + integrity check"| DB
    B -->|"compressed 14-day copies"| PVC
```

**Figure 1.** A job ID connects the app, API job JSON, run directory, experiment ledger, and result manifest. The API Pod does not run GPU inference. The [in-cluster tunnel](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/60) replaces the old laptop port-forward path; the app requires HTTPS ([#49](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/49)). The GPU05 health check is independent of GPU22 ([#86](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/86)); GPU22 also has a daily SQLite backup design ([#99](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/99)). The diagram describes the source design; verify current Pod and PVC versions before making a deployment claim.

### 1.2 Main dependencies and choices

| Layer | Main dependencies | Reason |
| --- | --- | --- |
| Android | Kotlin, Jetpack Compose, AndroidX, `HttpURLConnection`, `PdfRenderer`, `MediaPlayer`, `SharedPreferences`, `FileProvider` | Keep interaction, PDF rendering, audio playback, and downloaded files on the device while large inference runs on SGS. |
| API and orchestration | FastAPI/Uvicorn, SQLite, FFmpeg, Kubernetes Python client | Persist long-running jobs and operate GPU/CPU work Pods through the in-cluster service account. |
| Inference and arrangement | BS-RoFormer SW, MuScriptor large, Beat This!, `beat_fix`, MIDI-GPT, PrettyMIDI, NumPy/SciPy, SoundFile | Separate stems, transcribe instrument candidates, correct beats, and arrange or generate requested parts. |
| TAB and publication | `tuttut` 0.0.7, PyGuitarPro, MuseScore 3, local alphaTab, Node.js/Chromium, `pdf-lib`, Poppler | Preserve string/fret choices in GP5/TAB and publish notation, measure metadata, and playback audio. |

The API uses a staged job and polling instead of a long HTTP request. `KubernetesRunner` creates a GPU Pod and then a separate CPU publication Pod, releasing the GPU before score rendering. Both exchange artifacts through the PVC. `ROCKY_PARALLEL=4` permits up to four active songs per workspace; Pod resource settings are configurable ([#48](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/48), [#50](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/50)). The four-job settings use GPU and PDF/key-change Pods of 2 CPU / 8 GiB and `ROCKY_MIDI_THREADS=2`. When quota or a GPU is temporarily unavailable, the runner waits and retries. Four simultaneous jobs require adequate free `/data` space; the deployment guide sets a 6 GiB preflight floor. The API is designed for one SQLite-writing API Pod, not multiple API replicas.

### 1.3 Data and failure boundaries

The public gateway forwards to an in-cluster tunnel, not to a developer laptop. The tunnel is a separate Pod using a Kubernetes Secret for its SSH key; credentials are not in source. Work Pods mount the shared PVC. GPU inference and publication can be retried separately because the run manifest records input/configuration hashes and completed stages. The app's cached Library files do not replace server ownership or the source run directory. The API uses hashed session tokens; job IDs and file manifests remain security boundaries for result access.

## 2. Design Details

### 2.1 Android, API, and score interaction

`RockyApp.kt` collects the requested lineup and recording. `ScoreJobs.kt` uploads it, polls progress, handles cancellation/retry, and downloads the result. The app's in-memory active-job list is not reconstructed after process death, but new authenticated uploads include the Library `work_id`; the server saves a completed job to that account's `works` even if the app is absent. The next Library sync can recover the completed score without resuming the old in-memory screen ([#93](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/93)). Background polling failures no longer count as an immediate network-loss cancellation; foreground failures still count. `LibrarySync` mirrors the server `works` list and queues offline edits for later reconciliation; downloaded bundles remain in `ScoreStore` under app-private storage ([#55](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/55)). `ProfileSync` synchronizes profile fields and UI settings across devices ([#70](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/70)). A login from another active device requires an explicit replacement; the previous session then expires.

`ResultScreens.kt` renders full-band or part PDFs and plays the corresponding synthesized MP3. Printed measure boxes and a measure clock drive highlighting and page following. A tap on an **exact** printed measure seeks the audio for the displayed job and part to that measure's MIDI-derived start while preserving playing/paused state; the player reloads the selected file and resumes only after seek completes ([#77](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/77), [#95](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/95), [#98](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/98)). Approximate layout or unavailable audio does not enable the action. Wide screens can display two score pages; folding preserves the current screen and playback state ([#52](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/52)). Playback MP3s expire after the configured TTL, while score PDFs/MIDI remain ([#54](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/54)).

The network client follows the public gateway's HTTPS redirects. Foreground network failure remains actionable, while a backgrounded phone no longer cancels its server job merely because Android suspended polling ([#38](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/38), [#47](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/47), [#93](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/93)). Progress weights and final UI smoothing change presentation, not pipeline execution ([#54](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/54)). The app shows score-use guidance once and warns about mid-song meter changes ([#51](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/51), [#57](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/57)). New installations start at login; signup contains the required terms and privacy checkboxes. Device-side app events and Crashlytics start after sign-in consent, and first-time guidance appears after login ([#61](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/61), [#89](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/89), [#107](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/107)).

| API boundary | Input | Output or durable effect |
| --- | --- | --- |
| `POST /jobs`, `GET /jobs/{id}` | Multipart audio, requested lineup, mode; then job ID | Job ID, state, queue/stage/progress, failure or rejection reason. Authenticated uploads record an owner and mode ([#59](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/59)). |
| `POST /jobs/{id}/cancel`, `DELETE /jobs/{id}`, `POST /jobs/{id}/retry` | Job ID | Cancel/delete or resume a validated run. |
| `GET /jobs/{id}/result`, `GET /jobs/{id}/files/{path}` | Completed job and listed relative artifact path | Result manifest and only its allowed files; optional per-part measure JSON and result-level measure times. |
| `POST /jobs/{id}/transpositions/{semitones}` and matching `GET` | Completed score, cumulative offset | Cached or asynchronous score variant; original result remains available. |
| `/auth/*`, `/me/*`, `/bands/*` | Session token, profile, library, band actions | Server-side accounts, profiles, works, membership, and shared-score metadata. Email verification, reset, and account deletion have explicit endpoints ([#72](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/72), [#73](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/73)). |
| `PUT /jobs/{id}/rating`, `POST /bug-reports` | Score feedback or issue report | Stored feedback linked to job/account where available ([#67](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/67)). |
| `POST /events` | Allowlisted, bounded app-event batch after device-side consent | Server-side `app_events` rows. The Android sender is merged through [#91](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/91); an actual APK and server deployment must still be checked. |

The phone checks whether the selected audio is decodable and long enough. The server decodes supported uploads to stereo 44.1 kHz WAV with FFmpeg. The pipeline then checks duration, silence, and separated band-instrument energy. Each gate may reject an input at a different stage.

### 2.2 Persistence and ownership

`server/rocky_server/accounts.py` uses `ROCKY_HOME/rocky.db`, SQLite WAL mode, foreign keys, and one shared connection. Statements and row consumption run under the connection lock to prevent concurrent reads and writes from corrupting a request's session lookup ([#93](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/93)). Passwords are salted PBKDF2 hashes; only hashes of login tokens are stored. `server/rocky_server/jobs.py` keeps job JSON and run files on the PVC, keyed by job ID. The server's `works` rows synchronize the Library across phones; `auto_saved_jobs` makes a completed authenticated upload's server-side save idempotent, so a deletion is not undone by a later worker pass. Android keeps private cached files. A member may not save another member's uploaded job to their Library; this is a specific ownership check, not a claim that every job endpoint is per-user authorized.

Band sharing uses the completed job ID as the file download link. If a phone has not cached a server-saved score, the API can obtain its job ID from the sharer's `works` row. Sharing again fills a missing job ID, and startup migration backfills older eligible shares ([#111](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/111)).

| Data | Important relationship or fields | Storage |
| --- | --- | --- |
| `users`, `sessions`, email-code records | Account identity/settings, hashed password/token, device/session state | SQLite |
| `bands`, `band_members`, `shared_scores` | Membership and shares linked by account and band IDs | SQLite |
| `works` | `(user_id, work_id)` with job ID, title and part metadata | SQLite |
| `auto_saved_jobs` | One-time server-save marker for an authenticated completed job | SQLite |
| `ratings`, `bug_reports` | Feedback linked to job/account where provided; rating survives job deletion | SQLite |
| `experiment_jobs` | Job owner/mode, status and failure, selected model, decoded audio duration, stage start/end times | SQLite |
| `app_events`, `request_log` | Allowlisted app events; API route template, status and response-start latency | SQLite |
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

**Figure 2.** The job-related lines represent logical identifiers, not necessarily SQLite foreign keys. `experiment_jobs` retains failed or unrated outcomes. Pipeline `manifest.json` contains `stage_times` with start, finish, and status; the API copies them into `experiment_jobs.stage_times_json` and adds a separate publication stage. `audio_duration_seconds` measures decoded input, not MIDI length ([#68](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/68), [#69](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/69)).

### 2.3 Job lifecycle and concurrency

`JobStore` persists `uploading → queued → running → publishing → complete`, with `failed` and `cancelling → cancelled` exits. Cancellation is stored before the runner is signalled; the Kubernetes runner stops the active work Pod. A matching manifest allows validated stages to be reused, but changing the pipeline contract or hashed arrangement files requires a fresh output directory. A restarted API resolves residual cancellation state. Authenticated jobs carrying `work_id` complete and enter `works` even if the app is closed; they are not dropped by the abandoned-poll timeout. Legacy jobs without that identity retain the configured timeout, now 30 minutes by default ([#93](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/93)). Key change is a separate asynchronous publication job over the original score; the offset is cumulative from the original, and a per-song lock serializes variants of that song. Other songs can proceed concurrently.

The four-job queue is bounded by `ROCKY_PARALLEL`, while per-Pod CPU, memory, and inference-thread limits bound each song. The API observes Kubernetes Pod status through the Pod object and collects logs; a scheduling wait is surfaced as a wait instead of a song failure. The default service account requires Pod read/create/delete permissions but does not rely on a `pods/status` subresource.

### 2.4 Unified music-processing pipeline

![Figure 3: ROCKY Post Iteration unified music-processing pipeline](images/rocky-post-iteration-pipeline-v09.png)

**Figure 3.** The [vector version](images/rocky-post-iteration-pipeline-v09.svg) shows the same flow. `no_vocals.wav` sums all five non-vocal stems for Beat This! The vocal stem is not scored; `other` contributes to the keyboard candidate through a sample-wise sum with `piano.wav`, but is not an independent score part. Heard parts and requested missing parts join only after their separate refinement paths. The generation path now includes eligible quiet-bar rests ([#110](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/110)) and optional whole-song harmony guidance for a generated piano ([#102](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/102)). The figure is a source-design map, not proof that the same versions are deployed on SGS.

**Beat correction.** If `modules_root/beat_fix/run_song.py` is installed, the align stage uses `run_song.align_song()` to repair half/double tempo, missing beats, inconsistent bar grouping and the intro using keyboard evidence, or guitar/bass when keyboard evidence is sparse. It applies the repaired beat/bar grid to every part, with keyboard-specific note fixes. A repair that makes downbeats less consistent is reverted; an aligner failure falls back to `align.py` ([#58](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/58), [#63](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/63), [#66](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/66)). `--beat-fix off` disables it. `alignment.method` and `alignment.intro_bars` record the path and any intro bars in another meter. Deployment of the optional module must be checked on each serving PVC.

**Keyboard and synth arrangement.** When the keyboard candidate is transcribed, `piano.wav` and `other.wav` are summed sample by sample into `stems/piano_other.wav`. MuScriptor receives `acoustic_piano`, `electric_piano`, `organ`, `synth_strings`, `synth_lead`, `synth_pad`, and `brass_section` hints. Labels survive the note gate and drum-synced alignment as `keyboard_raw.mid` and `keyboard_aligned.mid`. The current source uses `keyboard_arrangement/audio_chord.py`: it estimates bar chords from the combined WAV and uses a MIDI-derived chord prior when audio confidence is insufficient. It removes only brief, unsupported off-chord candidates, then scores all labels by sounding duration, local context, repeated melodic phrases, riff and cross-label evidence, and harmony. It reduces conflicts under two hands, at most five simultaneous notes per hand, and a fourteen-semitone span per hand. Acoustic/electric piano candidates are grouped; the output is a single playable GM program-0 part. `keyboard_audio_chord.mid`, `.json`, and `keyboard_chord_chart.txt` preserve the result and audit; `aligned_arranged.mid` replaces only the keyboard labels for downstream stages. An empty transcription continues through the missing-part path. This supersedes the earlier `keyboard_soft_chord` default ([#65](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/65), [#83](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/83); [module contract](https://github.com/snuhcs-course/swpp-2026-project-team-03/blob/ml/unified-pipeline/ml/pipeline/keyboard_arrangement/README.md)). The audio chord chart used for reduction is distinct from the later chord-symbol estimation used by PDF/TAB publication.

**Guitar, bass, and missing parts.** For an unknown original with surviving guitar notes, the guitar-count route decides one versus two guitars before skyline splitting. Two guitars use lead/rhythm skyline; a simultaneous upper pair within nine semitones can stay together as a lead double-stop while a rhythm chord sounds ([#64](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/64)). `tuttut` 0.0.7 plus `refine_positions` selects playable string/fret positions; GP5 follows meter changes. Bass keeps a single line and receives its own TAB. A requested part absent from the source is generated with MIDI-GPT; the pipeline retains other heard parts as context but excludes unrequested parts from `full_score.mid`. In personal bass, keyboard, and drum modes, a focused probe can avoid transcribing unrelated stems when the requested part is present.

**Generated-part refinement.** After MIDI-GPT, `normalize_generated` snaps and arranges each generated part against the aligned source. The `generated_rests` stage then examines **all** transcribed source instruments, including those omitted from the requested score. When at least three were heard, a bar with at most one playing source instrument becomes a rest in generated parts; the stage clips notes held into that bar. With fewer than three instruments it leaves the part unchanged. It also keeps an otherwise empty result unchanged and falls back to the normalized MIDI on error. Its `generated_rests.json` audit records the decision ([#110](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/110)). If piano was generated, `generated_piano_harmony` compares that rested piano with the normalized input WAV and aligned original guitar/bass MIDI, removes weakly supported chromatic conflicts, and records its decisions in `generated_harmony/piano.json` and `piano.chords.tsv`. Without independent backing, a matching regular bar grid, or a successful optional stage, it passes the input piano through ([#102](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/102)). These stages affect generated parts; the earlier `keyboard_audio_chord` stage affects **transcribed** keyboard candidates.

`unified.py` on `ml/unified-pipeline` currently records `pipeline_contract: 19` and hashes the keyboard arrangement, generated-rest, and generated-piano modules. Its stages may resume only with matching input/configuration and validated outputs. `full_score.mid` is the assembled GPU-stage result. `scores/score_outputs.json` is the publication manifest with allowed artifact paths and optional measure data. MP3s are synthesized from score MIDI, not copied from source stems. Large separator/transcription checkpoints and user recordings are not part of the source tree; the smaller guitar-count artifacts are versioned in Git.

### 2.5 Publication, score following, and notation

`publish_scores.py` uses MuseScore for notation and local alphaTab for GP5-derived guitar/bass TAB. Per-part `*.measures.json` stores printed measure rectangles in PDF points; `measure_times.json` maps score measures to original-recording time when alignment data is available. Missing or mismatched printed positions fall back to image-based barline detection without failing publication. The Android viewer maps the precise boxes to rendered pages, incrementally renders pages, caches recent pages, and uses the measure clock for playback highlighting. Seeking by tapping requires exact boxes and an available MP3 ([#33](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/33), [#34](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/34), [#77](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/77)).

`piano_score.py` turns the arranged keyboard into a two-hand grand staff for `piano.pdf`; the same hand layout is used in `full_band.pdf` ([#56](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/56), [#74](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/74)). Guitar and bass in the band PDF are normalized to one notation voice per staff, and lower drum-voice rests are hidden without moving their timing ([#82](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/82)). Guitar staves use one treble-8vb clef and bass staves one bass-8vb clef throughout the band score instead of MuseScore's automatic mid-song changes ([#100](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/100)). These are notation transformations; the playback MIDI/MP3 is not changed by them.

Chord symbols estimated for publication appear on guitar/bass TAB, the piano score, and the topmost eligible non-drum band staff. A held note or rest at a chord beat no longer sends the name to a lower staff when another eligible staff has an attachment point ([#94](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/94)). Two same-root half-bar names collapse to one, while bars retaining two names receive additional MuseScore width; unclear or unplaceable names may still be omitted ([#96](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/96)). A chord-writing failure leaves the score usable ([#46](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/46), [#80](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/80)). Publication cache stamps invalidate affected score renders when these notation rules change; earlier published files do not update automatically.

### 2.6 Guitar-count model route

The alpha route assigns one of three frozen classifiers to an eligible new job and records the assigned/applied model in the manifest and server ledger. Ratings do not train the models online. After alpha, the source default for **new** jobs is the bundled four-score ExtraTrees model; the richer three-source arms remain explicitly selectable to reproduce earlier assignments, and the stereo/skyline rule remains a fallback ([#30](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/30), [#75](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/75), [#76](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/76)). This avoids a second RoFormer feature pass for the release default. If required features or a selected model fail, the rule fallback and reason are recorded in `guitar_count.json`. Known original guitar counts bypass model selection. The server passes the classifier explicitly to the pipeline, and a resume must retain the manifest's original assignment. The model artifact/feature contract is frozen; no independent evaluation material is used for development selection.

### 2.7 Telemetry, retention, and operations

`experiment_jobs` keeps status, failure/rejection, model assignment, decoded audio duration and stage times. The server accepts bounded, allowlisted `POST /events` batches; it filters properties that could contain identity, song titles, filenames, comments, or credentials. The Android sender queues bounded events locally and flushes before logout when possible ([#91](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/91)). Crashlytics records crash/ANR reports with a screen key only when the Firebase configuration is present in the built app ([#89](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/89)). On a new installation, both device-side event collection and Crashlytics start after sign-in consent ([#107](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/107)). `request_log` stores route **templates**, status and time until response start, without a raw URL or query values. It writes asynchronously in bounded batches, so logging failure does not block a request ([#78](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/78)). A merged sender or optional Firebase integration alone does not establish that the released APK sent data; deployment and receipt require separate verification.

On GPU22, `rocky-logkeeper` periodically saves API logs with masked query-string values and Pod state transitions under `/data/logs/`. It compresses older daily files and applies a fourteen-day retention rule; Kubernetes events are optional because the workspace may deny event reads. `rocky-dbbackup` performs a daily SQLite online backup, integrity-checks and compresses it under `/data/backups/rocky-db`, then retains fourteen days ([#99](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/99)). `server/ops/beta_extract.py` exports a selected period from an in-memory SQLite backup, dropping direct account identifiers and song titles from CSV while retaining the feedback fields needed by the team's analysis policy ([#71](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/71)). A GPU05 health-check Pod checks the public `/health` route and alerts after repeated failures ([#86](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/86)). `ml/pipeline/sgs/record_deploy.sh` appends branch, commit, component, time and backup reference to the deployment log; a Git merge is not a deployment ([#84](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/84)).

### 2.8 Design patterns in the implementation

#### Pattern 1 — Strategy: interchangeable job runners

**Location:** [`server/rocky_server/runners.py`](https://github.com/snuhcs-course/swpp-2026-project-team-03/blob/app/my-band/server/rocky_server/runners.py), `SubprocessRunner`, `KubernetesRunner`, `make_runner`; optional `AgentRunner` in `agent_runner.py`; consumer `Worker` in `jobs.py`.

**Problem and choice.** The same job lifecycle must run in SGS Kubernetes and in local development without embedding scheduler-specific commands in the job state machine. Duplicating `Worker` for each environment would duplicate cancellation, retry, and publication transitions. The runner strategy keeps those transitions in `Worker` while choosing an execution mechanism at startup.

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

`Worker` calls the selected runner's `run_midi`, `run_pdf`, `run_transpose`, and cancellation operations. `KubernetesRunner` owns Pod creation, observation, log capture, and cleanup; `SubprocessRunner` owns local processes; `AgentRunner` preserves the legacy agent path. The benefit is one durable job state machine with a replaceable execution boundary. The Python implementation uses a shared method contract rather than a formal base class, so a new strategy must implement the same operations and be checked against worker tests.

#### Pattern 2 — Repository: server-backed and local band data

**Location:** [`BandRepository.kt`](https://github.com/snuhcs-course/swpp-2026-project-team-03/blob/app/my-band/app/src/main/java/com/team3/rocky/band/BandRepository.kt), [`ServerBandRepository.kt`](https://github.com/snuhcs-course/swpp-2026-project-team-03/blob/app/my-band/app/src/main/java/com/team3/rocky/band/ServerBandRepository.kt), `LocalBandRepository`, and the band screens.

**Problem and choice.** The band UI needs membership and shared-score operations while production state belongs on the server and isolated/local flows need a device implementation. Binding screens directly to HTTP or SQLite would duplicate UI rules and make local testing difficult. The repository interface keeps those storage details behind the same suspend functions.

```kotlin
interface BandRepository {
    suspend fun myBands(user: User): List<BandSummary>
    suspend fun detail(bandId: Long): BandDetail?
    suspend fun create(user: User, name: String, instrument: String): BandResult
    suspend fun share(user: User, bandId: Long, work: Work): Boolean
}
```

The snippet abbreviates the full interface; the linked source contains join/leave/rename operations too. Band screens consume `BandRepository`; `ServerBandRepository` maps REST/JSON and session identity to domain models; `LocalBandRepository` maps the same operations to the local database. This isolates presentation from storage and enables the production server and local test paths to share UI behavior. The server remains authoritative for cross-device state; the local implementation is not a second production source of truth.

## 3. Decisions, Limitations, and Integration

### 3.1 Key decisions

The pipeline publishes one playable keyboard part by first retaining all seven keyboard/synth candidate labels and then reducing notes with audio-supported harmony and playability constraints. The team chose this all-label reduction to avoid losing a meaningful riff merely because MuScriptor assigned it to another label. The audio chord prior uses the source WAV to check transcription-derived notes rather than assuming the transcription itself supplies a correct chord. The original keyboard labels and rejected-note evidence are kept in audit files for diagnosis, while the user-facing part is one GM piano track.

The job/API boundary keeps long processing off the request thread and separates GPU work from CPU publication. The server's synchronized `works` and profile data make account state portable; saving a completed authenticated job on the server lets the Library recover it after the app is closed. Private downloaded score files remain on each device. The in-cluster public tunnel eliminates laptop availability as a runtime dependency. ExtraTrees is the release default for guitar count because it uses the existing four-score feature path; older alpha assignments remain reproducible. The optional generated-rest and piano-harmony stages improve missing parts without making their failures fatal to the score. Score-only notation transforms keep playback and measure timing stable.

### 3.2 Known limits and follow-up checks

- A separate-meter intro written by `beat_fix` can disagree with the keyboard arranger's aligned-MIDI `get_downbeats()` bar segmentation; check intro timing and chord placement before treating that combination as resolved.
- The present alignment is principally a single meter/tempo design with explicit intro exceptions; variable meter/tempo throughout a song needs further work. Printed-measure extraction can fail and then uses approximate image-based layout, which cannot support precise tap-to-seek.
- The app's active-job list is in memory. Server-side `works` restores a completed authenticated job in the Library after the app returns, but it does not reconstruct the old in-progress screen; older clients/jobs without `work_id` retain timeout behavior. SQLite is a single-API-Pod design and needs a multi-replica decision before broader scaling. Public job/result authorization should be reviewed beyond the specific Library ownership check.
- MP3 playback is temporary by policy; PDFs/MIDI remain. A finished result is not automatically republished when notation code changes. Cached score stamps and an explicit publication rerun are required for earlier jobs.
- Git source, released APK, deployed Pod image/code, PVC module copy, model files, and Wiki revision may differ. In particular, optional `beat_fix`, SciPy for audio-chord arrangement, generated-rest/harmony modules, and the server/pipeline guitar-count defaults must be checked together on each serving workspace. Do not infer deployment from PR merge.
- The source includes the Android event sender and optional Crashlytics integration, but actual receipt depends on the released APK, consent, Firebase configuration, network, and server deployment. An offline logout may leave events for a later anonymous send. Older accounts created before the latest terms screen require care when interpreting consent records ([#91](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/91), [#107](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/107)).
- The optional transcribed-only playback path remains in open [pipeline #108](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/108) and [app #109](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/109); Figure 3 and the main output contract do not present it as merged.

### 3.3 Source integration status (2026-12-11)

| Area | Source status | Deployment implication |
| --- | --- | --- |
| `main` | Contains the `experiments/beat-fix` prototype from [#58](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/58) and standalone modules. It is not the integrated Android/API/unified-pipeline branch. | The prototype must be installed next to `beat_align` for the optional pipeline path. |
| `app/my-band` | Includes the earlier tunnel, synchronized Library/profile, queue, and score-follow design, then merged app events/Crashlytics, server-owned completion, part-matched seek playback, DB backup, sign-in consent flow, and shared-score job-ID repair ([#91](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/91), [#89](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/89), [#93](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/93), [#98](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/98), [#99](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/99), [#107](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/107), [#111](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/111)). | Verify the deployed API and released APK independently; changing Git alone does not update either. |
| `ml/unified-pipeline` | Includes the prior beat fix, audio-chord keyboard, ExtraTrees and TAB path, then generated-piano harmony, generated quiet-bar rests, and notation/chord placement refinements ([#94](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/94), [#96](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/96), [#100](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/100), [#102](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/102), [#110](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/110)). Pipeline contract is 19 in current source. | Deploy the matching code, keyboard and generated-part modules, and dependencies as a unit; new jobs need fresh run directories after contract changes. Open #108 is not included. |
| `ml/guitar-tab` | Includes `tuttut` 0.0.7 and skyline/fingering refinements plus double-stop and meter handling ([#17](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/17), [#64](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/64)). | TAB runtime/version must match the pipeline adapter. |

For reproducible changes, record the component commit and deployed copy before rollout, run a new output directory under the current pipeline contract, inspect `manifest.json` and `scores/score_outputs.json`, and use the previous deployed component as rollback. Step-by-step test procedures, alpha/beta observations, and measured comparisons are maintained in Testing Documentation, not on this design page.

Evaluation-only changes such as the live-audio evaluation set ([#45](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/45)), two-hand score benchmark ([#81](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/81)), and interview TAB comparison ([#85](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/85)) are intentionally cited through Testing Documentation rather than reproduced here as design results.
