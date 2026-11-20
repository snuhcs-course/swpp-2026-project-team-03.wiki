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
| 0.7 | 2026-11-20 | Restructured the document for Iteration 4. The API Pod now creates the GPU and CPU work Pods itself (no laptop agent), and the laptop only bridges the public address through the team server. Added the server persistence (accounts, bands, ratings), job state and cancellation, the printed-measure and score-follow contract (Section 2.5), the guitar-count alpha design of the open PRs (Section 2.6), storage and deployment, and the branch and PR status on 2026-11-20. |
| **0.7** | **2026-11-20** | **Updated Iteration 4 app, server, and pipeline design: automatic source-instrument decisions, personal practice, server accounts and ratings, cancellation and key changes, input gates, alpha guitar-count candidates, direct in-cluster Pod orchestration, PDF measure metadata, and score-follow rendering. Distinguished merged source, open PRs, and SGS deployment.** |

## 1. System Design

This is the development team's implementation map for Iteration 4. It describes the live source on the component branches as of **2026-11-20** and labels features that remain in open pull requests. A Git merge does not update an already running SGS Pod or a code copy on a PVC. Requirements and acceptance results belong in the separate [Requirements and Specifications](https://github.com/snuhcs-course/swpp-2026-project-team-03/wiki/Requirements-and-Specifications) and [Testing Documentation](https://github.com/snuhcs-course/swpp-2026-project-team-03/wiki/Testing-Documentation) pages.

### 1.1 Product and runtime scope

The Android app accepts a band recording and a **requested** lineup. The user no longer enters the song's original lineup. In band mode, the requested lineup can contain keyboard, bass, drums, and one or two guitars. In personal mode, the user selects one instrument kind. The service decides which original instruments are present, transcribes those it can hear, and uses MIDI-GPT only for requested missing parts. The score is accompanied by synthesized playback audio. The bundled demo flow was removed from the current app branch.

The app, API, and pipeline are maintained on different Git branches. The diagram shows their **intended integration boundary**; it is not a claim that all of these commits are on `main` or installed in the active SGS service.

### 1.2 High-level architecture and interfaces

```mermaid
flowchart LR
    A["Android app<br/>Compose UI, ScoreJobs, ScoreStore"] -->|"REST"| G["Public gateway<br/>course proxy + team nginx"]
    G --> L["Laptop network bridge<br/>SSH tunnel + port-forward"]
    L --> S["FastAPI rocky-api<br/>CPU Pod, KubernetesRunner"]
    S <-->|"accounts, sessions, bands,<br/>shared scores, ratings"| DB[("SQLite rocky.db<br/>on persistent volume")]
    S <-->|"job JSON, uploaded audio,<br/>runs and published artifacts"| PVC[("SGS PVC /data")]
    S -->|"create / watch / delete Pod"| GPU["GPU work Pod<br/>unified.py --no-publish"]
    S -->|"create / watch / delete Pod"| PDF["CPU publication Pod<br/>publish_scores.py"]
    GPU <-->|"stems, MIDI, GP5, manifest"| PVC
    PDF <-->|"MIDI, GP5 in / PDF, MP3 out"| PVC
    A <-->|"private cached result files<br/>and local Library metadata"| D[("Android storage")]
```

**Figure 1.** The job ID joins the app, API job record, pipeline run directory, and downloaded result. The API has no GPU. In the 2026-11-20 deployment described by [PR #28](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/28), `ROCKY_RUNNER=kubernetes` makes the API Pod create, read, and delete its GPU and PDF Pods using the workspace's default service account. The account can read Pods but not `pods/status`, so `runners.py` reads each Pod object and its embedded status. The GPU Pod releases the GPU before the CPU publication Pod renders scores. All work Pods exchange files through the mounted PVC. The laptop carries only the public address's port-forward and SSH tunnel: losing that bridge interrupts app access, but a song already started continues inside SGS. PR #28 is still open in Git even though its deployment is reported as active.

### 1.3 Libraries and architectural choices

| Layer | Main dependencies | Design reason |
| --- | --- | --- |
| Android | Kotlin, Jetpack Compose, AndroidX, `HttpURLConnection`, `PdfRenderer`, `MediaPlayer`, `SharedPreferences`, `FileProvider` | Keep UI, PDF viewing, playback, and local caching on the phone; run large models on SGS. |
| API and orchestration | Python, FastAPI/Uvicorn, SQLite, FFmpeg, Kubernetes Python client | REST job IDs support polling and retries; the API creates work Pods directly with its in-cluster identity. |
| Inference | BS-RoFormer SW, MuScriptor large, Beat This!, MIDI-GPT, PrettyMIDI | Separate six stems, transcribe instrumental parts, align beats, and generate absent requested parts. |
| Guitar-count routing | Guitar-stem stereo and MIDI/TAB scores; open PR #30 adds frozen ExtraTrees/SVM models | Predict one or two guitars before TAB splitting; preserve an explicit fallback. |
| Score publication | MuseScore 3, PyGuitarPro, tuttut, local alphaTab, Node.js/Chromium, `pdf-lib`, Poppler | Keep guitar/bass fret information in GP5-derived TAB PDFs and render the final MIDI into shareable PDFs and MP3s. |

### 1.4 Architectural choices and rationale

| Choice | Rationale | Consequence |
| --- | --- | --- |
| API Pod creates work Pods directly | The workspace default service account can create, read, and delete Pods. | `KubernetesRunner` starts `rocky-midi-*` then `rocky-pdf-*` without a laptop agent. It reads the Pod object because `pods/status` is unavailable. |
| Laptop is a network bridge only | The public ingress currently reaches the cluster through an SSH tunnel and `kubectl port-forward`. | A laptop outage stops new app connections, while an already started cluster job continues. Moving the tunnel inside the cluster remains planned. |
| REST job IDs and polling | A song is long-running and has discrete states and downloadable artifacts. | The app can query a job after a transient HTTP interruption; the API persists its state. |
| GPU inference followed by CPU publication | Score rendering does not require a GPU. | The GPU is released before PDF/MP3 publication, with files exchanged through the PVC. |

`ROCKY_PARALLEL=1` limits active **songs** in the API queue; bounded MuScriptor and publisher workers are separate within-song controls. The API persists job JSON and files on the PVC so it can recover or resume a matching run. The account database is SQLite because the current service has one API Pod; this design is not a multi-replica database architecture.

## 2. Design Details

### 2.1 Android and API data flow

The app's main areas are **Home, Progress, Library, and My Band**. `RockyApp.kt` collects mode, requested lineup, and audio. `ScoreJobs.kt` uploads in the background, polls job status, handles cancellation and retry, and downloads the completed bundle. Its active-job list is process memory, so a process restart does not reconstruct that list. The Library uses `WorkStore` metadata and `ScoreStore` files in app-private storage; completed results are saved there automatically. `ResultScreens.kt` displays full-band or part PDFs, plays the published audio, permits key changes, and presents a star rating after the score. Open PR #33 adds server-supplied measure highlighting and incremental PDF rendering to this screen. `RatingStore.kt` submits a rating only when the downloaded result supplies a server job ID. Server-backed login and band operations are mediated by `AccountService.kt` and `ServerBandRepository.kt`; local database implementations remain in the tree for isolated/local use.

| Boundary | Input | Output and state |
| --- | --- | --- |
| `POST /jobs` | Multipart audio, title, requested lineup, `mode=band\|personal`; an empty `original` means unknown for current UI | A 12-character job ID and `queued` state. The server retains `original` for older clients, but the Iteration 4 UI does not ask for it. |
| `GET /jobs/{id}` | Job ID | State, queue position, stage/fraction/ETA, and failure or rejection reason. |
| `POST /jobs/{id}/cancel`; `DELETE /jobs/{id}` | Job ID | Cancellation state or deletion outcome. A queued job can be removed before Pod creation; `KubernetesRunner` deletes an active work Pod directly. |
| `POST /jobs/{id}/retry` | Failed job ID | Requeues the same job; validated pipeline stages or an already produced `full_score.mid` can be reused. |
| `GET /jobs/{id}/result`; `GET /jobs/{id}/files/{path}` | Completed job ID and a path listed by its result manifest | Full-band and per-part PDF, MIDI, and MP3. PR #33 adds optional per-part `measures` and result-level `measure_times` JSON paths. Only listed paths inside the run directory are downloadable. |
| `POST /jobs/{id}/transpositions/{semitones}`; matching `GET` | Completed job ID; integer offset from -12 to +12 | Immediate cached result or asynchronous `queued/running` state, then a new score bundle. The original remains available. |
| `PUT /jobs/{id}/rating` | Stars, optional comment, job ID, optional authenticated rater | A rating row tied to the job; open PR #31 additionally copies the assigned/applied guitar model identity. |
| `/auth/*`, `/me/*`, `/bands/*` | Login token, member and band operations | Server-side accounts, membership, invite codes, profile photo, and shared-score metadata. |
| `/agent/*` | Legacy agent request, heartbeat, completion | Kept for the optional agent runner; not used by the deployed `ROCKY_RUNNER=kubernetes` path. |

The server accepts `.wav`, `.mp3`, `.flac`, `.m4a`, and `.ogg` extensions and decodes compressed uploads to stereo 44.1 kHz WAV with FFmpeg. The phone checks for decodable audio and a duration over 30 seconds before upload. The pipeline rechecks length, silence, and band-instrument energy after separation. These checks are separate: a file can pass the phone and still be rejected by the pipeline.

### 2.2 Server persistence and ownership

`server/rocky_server/accounts.py` stores `rocky.db` under `ROCKY_HOME` (normally on the PVC). Passwords are salted PBKDF2 hashes; sessions store a hash of the login token. Database access uses one SQLite connection behind a lock, foreign keys, and WAL mode. `server/rocky_server/jobs.py` separately stores one JSON job record per job ID and retains pipeline runs and published files on the PVC.

| Data structure | Key fields and relationship | Owner |
| --- | --- | --- |
| `users`, `sessions` | User ID, unique account identity, password hash, terms agreement; session token hash references user | API SQLite |
| `bands`, `band_members` | Band ID and invite code; membership key `(band_id, user_id)`; up to eight members, each with selected instruments | API SQLite |
| `shared_scores` | Band ID, sharer, work ID, optional server job ID, title and part metadata | API SQLite |
| `ratings` | `(job_id, rater)` key, 1-5 stars, optional comment; open PR #31 adds verified model identity | API SQLite |
| `experiment_jobs` (open PR #31) | One row per job: state, timestamps, duration, failure/rejection, assigned and applied model, model hash, probability, prediction, eligibility, deletion | API SQLite |
| `Job` JSON and run directory | Job ID, mode, lineups, state, errors; `manifest.json`, MIDI/GP5, `scores/score_outputs.json` | PVC / API and pipeline |
| `WorkStore`, `ScoreStore` | Per-user Library metadata and downloaded bundle | Android private storage |

The main server relationships are:

```mermaid
erDiagram
    users ||--o{ sessions : has
    users ||--o{ band_members : joins
    bands ||--o{ band_members : contains
    bands ||--o{ shared_scores : holds
    users ||--o{ shared_scores : shares
    experiment_jobs o|--o{ ratings : "linked by job_id"
    users o|--o{ ratings : submits
```

The last two lines describe a **logical job-ID/rater link**, not an SQLite foreign key from `ratings` to `experiment_jobs`: rating history must survive job deletion. The job JSON and run directory also use the same job ID without SQLite foreign keys.

The `experiment_jobs` row is intentionally kept for unrated, failed, or deleted work so a later comparison can include rating submission and failure rates. A `ratings` row is joined by job ID. `processing_seconds` measures the interval from worker start to terminal state, not classifier inference time or initial queue time. Ratings do **not** change assignment probabilities or model parameters during alpha testing.

The account/band database is server-side, while the personal Library's saved-work list and downloaded bundle are still device-local. The job/result endpoints currently use the job ID and optional shared `X-Rocky-Key`; they are not yet protected by per-user ownership checks. This is an important boundary for any public deployment.

### 2.3 Job state, cancellation, and key-change concurrency

`JobStore` uses `uploading → queued → running → publishing → complete`, with `failed` and `cancelling → cancelled` exits. Cancellation is persisted before the runner is signalled. In the deployed Kubernetes runner, the API deletes the matching GPU/PDF Pod itself. The optional legacy agent mode distinguishes an unclaimed request, which can finish cancellation immediately, from a claimed request, which waits for Pod cleanup acknowledgement. A restarted API turns residual `cancelling` jobs into `cancelled`. Use the app cancel action or `/cancel` rather than manually deleting a Pod; a still-active request may otherwise recreate it.

Key change is a separate asynchronous job over an already completed score. The client sends a **cumulative semitone offset** from the original rather than a chain of edits to successive variants. The server transposes pitched MIDI and GP5, leaves drums/timing intact, and republishes PDF/MP3/MIDI. It caches each offset. A lock serializes variants of the **same song** while different songs can render concurrently; the HTTP request does not wait for the rendering Pod. When a low open string would exceed the playable fret range, only the affected GP5 track is retuned. The GP5's changed tuning is written as a visible top-to-bottom string label in its alphaTab PDF, using flat names for a down-tuned string and omitting octave numbers.

The PDF publication stage uses offline MuseScore/Poppler packages on the volume when present and retries transient publication failures without rerunning the GPU inference stage. Both the regular PDF Pod and the key-change Pod use the offline package path. The retry policy applies to ordinary publication, not automatic key-change retries.

### 2.4 Unified music-processing pipeline

```mermaid
flowchart TD
    I["Uploaded WAV + requested lineup + mode"] --> R["BS-RoFormer SW<br/>vocals / drums / bass / guitar / piano / other"]
    R --> C{"Input check<br/>length, silence, band energy"}
    C -->|reject| X["Rejected manifest + reason"]
    C -->|accept| T["MuScriptor large<br/>instrumental stems"]
    R --> B["Non-vocal stem mix<br/>Beat This! beats/downbeats"]
    T --> N["Note gate<br/>trim low-energy hallucinations, infer presence"]
    N --> M["Merge stem MIDI + drum correction"]
    B --> M
    M --> A["Beat-aligned MIDI"]
    A --> G{"Guitar present and requested?"}
    G -->|yes| Q["Guitar count<br/>selected model or rule fallback*"]
    Q --> TAB["Skyline + tuttut<br/>guitar/bass GP5 + playable MIDI"]
    G -->|no| TAB
    A --> GEN["MIDI-GPT<br/>requested missing parts only"]
    TAB --> F["Assemble full_score.mid"]
    GEN --> F
    F --> P["CPU publication<br/>MuseScore + local alphaTab"]
    P --> O["Full-band / part PDF, MIDI, MP3<br/>score_outputs.json + optional measure JSON"]
```

**Figure 2.** The input check runs after separation and before transcription. The note gate uses stem activity to remove spurious notes and infer which instruments are present when the original lineup is unknown. `no_vocals.wav` contains the five non-vocal stems, including `other`, for Beat This!; vocals and `other` do not become final score tracks. Beat alignment and drum-based timing correction precede TAB and generation. The GPU stage produces MIDI/GP5; the CPU stage publishes the final files. The guitar-count model box is the open PR #30 design and must not be read as an already deployed default.

For a **personal bass, keyboard, or drum** request, `--personal` first transcribes the chosen stem and drums (needed for timing). If the chosen part is present, it avoids transcribing the remaining stems and does not generate a replacement. If absent, it transcribes the other instrumental stems for MIDI-GPT context. Personal guitar and band requests still take the full transcription path. This branch was merged through [PR #26](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/26).

`manifest.json` records input/configuration hashes, stage status, inferred parts, and run metadata. The merged pipeline branch uses pipeline contract **14**; open PR #30 advances it to **16** for the alpha model configuration. `--resume` can reuse only validated stages with matching input and configuration, so a run started under an older contract must not be resumed under the changed configuration. `full_score.mid` is the GPU stage's assembled output. `scores/score_outputs.json` is publication contract **6**: full-band and per-instrument file paths, hashes, page counts, provenance, and optional measure metadata. MP3s are synthesized from the score, not extracted source stems. Guitar and bass PDFs are rendered from GP5 with local alphaTab, preserving TAB and the explicit string-tuning label.

### 2.5 Printed measures and score-follow contract

Merged [PR #34](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/34) makes the CPU publication stage write optional `scores/<part>.measures.json` files, including one for the full-band PDF. Each measure contains one or more boxes `[page, x, y, width, height]` in PDF points from the **top-left** of its page; a two-guitar TAB can have a box for each track. MuseScore notation uses its exported `.mpos` coordinates, converted to PDF points. The local alphaTab renderer inserts temporary per-measure links in the PDF, reads their rectangles, then removes the link annotations. If position extraction fails, publication still succeeds and the app can use image-based barline detection. PR #34 also changes guitar and bass TAB measure numbers from red to black.

Merged [PR #35](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/35) returns the beat times and period used by `beat_align`. The pipeline records alignment metadata in `manifest.json`; publication derives `scores/measure_times.json`, with the original recording's start time in seconds for each score measure. It is optional when alignment data is unavailable. Publication contract 6 keeps its version and adds optional `measures` paths per part plus optional `measure_times` at the result level. Open [PR #33](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/33) makes the API include these paths in `/result` and permits downloads only when a listed relative path remains inside the run directory. The current app does **not** consume `measure_times`; its result screen plays synthesized score audio.

PR #33 also changes the app's PDF viewer. `PrintedMeasures` maps PDF-point boxes to the rendered, cropped page. It uses them only when the number of printed measures equals the MIDI measure count or exceeds it by one terminal measure; otherwise `ScoreLayout`/`MeasureLayout` fall back to barlines found in the page image. `ScorePages` renders incrementally so the first pages appear while later pages continue, and a 160 MiB LRU cache reuses rendered pages when switching instruments. The rendering cap rises from 30 to 60 pages. These app/API changes remain in an open PR even though the matching pipeline metadata is merged.

### 2.6 Guitar-count decision and alpha design (open PRs)

The earlier unknown-original route uses guitar-stem left/right correlation and balance first, then `skyline_tab.decide_split`'s unplayable-chord and wide-range ratios if stereo evidence is insufficient. In the Iteration 4 alpha design, [PR #30](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/30) changes the **new-job default** to `alpha_three_arm`. A new eligible job is assigned one frozen model with probability 1/3, and only that model is loaded and evaluated:

| Arm | Classifier | Inputs |
| --- | --- | --- |
| `fusion_extra_trees` | ExtraTrees | Four stereo/TAB numeric scores, MuScriptor decoder summary, RoFormer guitar summary |
| `fusion_rbf_svm` | RBF SVM | The same inputs |
| `fusion_stem_extra_trees` | ExtraTrees | The same inputs plus four guitar-stem audio scores |

The model's predicted count selects the guitar TAB split and downstream one-/two-guitar routing; the old rule's thresholds do not make that decision on a successful model path. The assigned arm, artifact hash, prediction, and eligibility are written to `manifest.json`/`guitar_count.json`. Resume reuses the assignment. If the required stereo measurements are unavailable, the pipeline explicitly records a rule fallback. Model scores are not calibrated probabilities.

The Git tree also bundles a four-score ExtraTrees model (`guitar_count_extra_trees_v1.json`), selected for new jobs with `--guitar-count-classifier extra_trees`. The earlier sequential rule remains selectable with `rule`. [PR #32](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/32) updates that rule's TAB thresholds, while PR #30 updates its stereo thresholds. These are rollback values, not hidden thresholds inside the three frozen classifiers. [PR #31](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/31) passes the new default from the API and records each job's model/outcome before linking a submitted star rating.

**Post-alpha decision:** Compare rating distribution and submission rate with completion rate, failure rate, and total processing time. Then select one arm through a reviewed change, or switch new jobs to the bundled four-score ExtraTrees model. Keep the 1:1:1 assignment fixed during alpha; ratings do not train the models online. Already started jobs retain their manifest assignment. This is an implementation decision procedure, not an accuracy claim or a testing result.

### 2.7 Storage and deployment

The deployed copy under SGS `/data/pipeline`, model checkpoints/cache, API Pod code, Git branches, and Wiki are distinct artifacts. The source branches carry no training audio or model checkpoint downloads. The server's ordinary queue remains one active song unless its deployment configuration changes. Large uploaded/decoded audio and separated WAV stems are reclaimed after a completed or input-rejected job; manifest, MIDI/GP5, publication outputs, and compact job metadata remain. The alpha classifier files and four-score rollback artifact are Git-tracked in PR #30.

Live score creation requires an available API, Pod quota, and shared PVC. The deployed API is reported to create its own work Pods; the laptop is still needed for the current public network bridge. Open PR #28 records that configuration in Git. A laptop outage blocks app access but does not stop an already-started in-cluster job. Any publicly reachable API must also address the current job-ID/shared-key authorization boundary. The small server SQLite design needs a backup and multi-instance plan before scaling. Classification can still fail on ambiguous guitars or noisy live/cover recordings. A request for two guitars when no guitar is detected has a one-generated-guitar behavior in open [PR #29](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/29); it is not yet part of the merged pipeline branch.

## 3. Decisions, Limitations, and Integration

### 3.1 Design decisions

The architecture favors a staged job over a single long HTTP request, isolates GPU inference from CPU publication, and keeps the guitar-count choice explicit and reproducible in the run manifest. The API now uses its in-cluster Pod permissions rather than a laptop agent for orchestration. This lets a started song finish while the network bridge is unavailable. The optional score-position files are additive to publication contract 6, so an older result or a failed coordinate extraction does not prevent PDF delivery.

### 3.2 Current limits

The public ingress still depends on one laptop's port-forward and SSH tunnel. If that laptop disconnects, new app requests stop until the bridge returns; already started Kubernetes work continues. The team has requested jump-host key registration to move the tunnel into the cluster, but this migration is **not complete**. Public exposure also retains the job-ID/shared-key authorization boundary described in Section 2.2. The API's SQLite database needs backup and multi-instance decisions before scaling. The app's active-job list is not reconstructed after process death, and older score bundles do not have printed-measure metadata, so they use image-based barline detection. The viewer deliberately renders at most 60 PDF pages. Ambiguous guitar mixtures and noisy live/cover recordings can still affect instrument detection.

### 3.3 Source branches, PRs, and deployment

| Area | Source status on 2026-11-20 | Design consequence |
| --- | --- | --- |
| `main` | Contains guitar TAB, beat alignment, and the beat-time API from merged [#35](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/35), but not the full app/server or unified pipeline tree. | `AlignResult` can supply the beat times used to derive recording measure starts. |
| `app/my-band` | Includes cancellation/key change [#20](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/20), server accounts/UI [#24](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/24), offline PDF recovery [#25](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/25), and UAT UI changes [#27](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/27). | Open [#33](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/33) adds the API result fields, viewer coordinate use, progressive rendering, and cache. |
| `ml/unified-pipeline` | Includes alphaTab/tuning, input/note gates, personal focus [#26](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/26), and merged measure publication [#34](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/34). | PDF positions and recording measure times are produced here; open PRs #29 and #30 are separate. |
| `ml/guitar-tab` | Includes guitar split recalibration [#17](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/17). | The alpha rollback threshold update is separate [#32](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/32). |
| Public network and Pod runner | [#28](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/28) remains open. Its branch sets `ROCKY_RUNNER=kubernetes` and documents the laptop's network-only bridge. | The team reports this configuration already deployed; PR state and runtime state are separate. |
| Open alpha change set | [#30](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/30) pipeline/model artifacts, [#31](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/31) API/rating records, [#32](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/32) TAB rule thresholds. | Review their shared feature contract, dependencies, and deployment order together. |

The team reports the direct Pod runner and measure-position changes already installed on SGS, while PR #28 and #33 remain open. That deployment report does not merge their source branches or imply that PRs #30–#32 are deployed. Verification procedures, UAT observations, and model accuracy belong in Testing Documentation.
