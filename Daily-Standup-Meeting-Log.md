# Daily Standup Meeting Log

Members: Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong
Regular meetings: Mon & Wed 13:00–15:30 (extra meetings as needed)

## Log Format
- Each meeting is recorded with the outcome first:
  1. Meeting info
  2. Decisions
  3. Action items (owner / due date)
  4. Progress (what was done since the last meeting) and discussion, folded under "Progress and discussion"

---

## Iteration 1 (2026-09-26 ~ 2026-10-09)

| Date | Time | Type | Main topics |
|---|---|---|---|
| 09/26 (Sat) | 16:00–18:00 | Online (Zoom) | Kick-off: MVP scope, tasks/owners/deadlines/estimates, module I/O formats |
| 09/30 (Wed) | 13:30–15:30 | In person | Test results shared, model selection method, user interview plan |
| 10/03 (Sat) | 09:00–11:10 | Online (Zoom) | Transcription & generation model results, interview design and song selection, instrument grouping issue |
| 10/05 (Mon) | 15:00–18:00 | In person | Transcription model decided (MuScriptor), REMI-z arrangement structure, beat/tempo issue |
| 10/07 (Wed) | 13:20–14:10 | In person | Demucs & beat_this results, pipeline decided, Iteration 1 deliverable assignments |
---

### 2026-09-26 (Sat) – Kick-off

| Item | Details |
|---|---|
| Time | 16:00–18:00 (120 min) |
| Type | In person |
| Attendees | Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong |

**Decisions**
- MVP scope fixed as in the discussion (below).
- Iteration 1 tasks, owners, deadlines and estimated hours fixed (schedule sheet).
- I/O format between modules agreed: Audio → transcription MIDI → generated MIDI → MusicXML.
- Each member tests one model.

**Action Items**
| Owner | Task | Due |
|---|---|---|
| Chaeyeon | Test MIDI-GPT: read the paper, download data and code, run it (check the paper's performance + run on our dataset) | 09/30 |
| Jaewook | Test Pop-DiffuSeq (same steps) | 09/30 |
| Soonhyung | Test MuScriptor (same steps) | 09/30 |
| Soobin | Test YourMT3+ (same steps) | 09/30 |

<details>
<summary>Progress and discussion</summary>

**Progress**
- Project proposal completed. First meeting of Iteration 1.

**Discussion**
- MVP scope
  - Keep only the core features: transcribing instruments that exist in the original song, and generating instruments that are missing.
  - Non-essential features (login, difficulty adjustment) are left out of Iteration 1.
  - Use AI models instead of rule-based methods wherever possible.
- Module pipeline and I/O formats
  - Audio → transcription MIDI (multi-track) → generated MIDI → MusicXML (→ PDF score)
- Candidate models (2 transcription, 2 generation)
  - Transcription: MuScriptor, YourMT3+
  - Generation: MIDI-GPT, Pop-DiffuSeq

</details>

---

### 2026-09-30 (Wed)

| Item | Details |
|---|---|
| Time | 13:30–15:30 (120 min) |
| Type | In person |
| Attendees | Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong |

**Decisions**
- Model selection uses BabySlakh (20 songs). Each member runs their model on all 20 songs.
- User interview plan
  - Pick 2 songs where both transcription models score high on F1.
  - Transcription: original audio + transcribed scores from both models → interviewees rank them.
  - Generation: original audio with the target instrument removed + generated audio and scores from both models.
    - Audio: does it fit the original?
    - Score: which is more playable?
  - Audio ranked 1–3 and scores ranked 1–4, for each of the 4 instruments (drums, bass, guitar, piano).

**Action Items**
| Owner | Task | Due |
|---|---|---|
| All | Run your model on the 20 BabySlakh songs and bring 20 F1 scores | 10/03 09:00 |

<details>
<summary>Progress and discussion</summary>

**Progress**
- Each member shared test results of their model on test data.
- Generation candidates are now MIDI-GPT and MIDI-RWKV (MIDI-RWKV replaced Pop-DiffuSeq).

**Discussion**
- MIDI vs. sheet music
  - MIDI only stores performance events (pitch, start, duration, velocity, instrument).
  - A readable score needs notation processing: quantization, measures, rests, ties, beams, left/right hand for piano, string/fret for guitar, drum notation.
  - Flow: MIDI → notation processing → MusicXML → PDF (e.g., MuseScore CLI).
- Pipeline per model
  - YourMT3+: audio → multi-track MIDI → extract needed instruments → notation processing → MusicXML → PDF
  - MuScriptor: has its own utility for MIDI → MusicXML → PDF, which can also be reused for generated MIDI.
  - Generation: transcribed multi-track MIDI → MIDI-GPT / MIDI-RWKV → new instrument MIDI → MusicXML → PDF
- Dataset for model selection: BabySlakh
  - First 20 tracks of Slakh2100, with aligned MIDI and audio.
  - Every song has piano, bass, guitar and drums (50+ notes each), and it is meant for prototyping.
  - Other datasets reviewed (MAPS, 2025 AMT Challenge test set, MedleyDB, MUSDB18, GuitarSet / ENST-Drums / SMT-Bass). Each has limits: piano only, no note-level labels, or already used in YourMT3+ training.
- Transcription metrics
  - Use mir_eval-based scores (Onset / Offset / Frame / Drums Onset / Multi F1), with Multi F1 as the main ranking.
  - Also record reference note count, TP/FP/FN and per-instrument F1. Exclude songs with too few reference notes.
  - A high F1 does not guarantee the best score, so check the actual scores before the final choice.
- Generation metrics
  - Options: MIDI-RWKV metrics (F1, CP, GS, PCHE), Pop-DiffuSeq statistics (pitch-class histogram, transition matrix, note duration, onset interval), StyleRank.
  - Both models must get the same input and conditions and be evaluated with the same procedure.
  - Main evaluation: fit with the original's harmony + rhythm/structure + listening test by musicians.

</details>

---

### 2026-10-03 (Sat)

| Item | Details |
|---|---|
| Time | 09:00–11:10 (about 130 min) |
| Type | Online (Zoom) |
| Attendees | Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong |

**Decisions**
- Interview design changed.
  - For each instrument, separate transcription evaluators and generation evaluators (8 people in total).
  - Each evaluator compares two models' scores (2 scores per song) for 4 songs.
- Interview songs selected.
  - Transcription: Tracks 13, 19 (top), 14 (low), 20 (similar scores for both models)
  - Generation: Tracks 20, 13, 6 and one more (final list in the meeting sheet, 10/03 page)
  - Track 18 was excluded because MIDI-RWKV generation failed.
- Only the 4 selected songs will be regenerated and re-transcribed with the unified instrument grouping to make interview materials.
- Guitar and bass will be delivered as TAB scores (MuseScore).

**Action Items**
| Owner | Task | Due |
|---|---|---|
| All | Define the 4-instrument grouping rule; regenerate and re-transcribe the 4 selected songs | 10/05 |
| Soobin, Soonhyung | Unify instrument classes in transcription output; make guitar/bass TAB scores | 10/05 |
| Soobin | Recruit keyboard interviewees (2 each for guitar, bass, drums already recruited) | 10/05 |
| All | Review results at the 10/05 meeting; if new issues come up, postpone interviews to Iteration 2 | 10/05 |

<details>
<summary>Progress and discussion</summary>

**Progress**
- Soonhyung: Transcribed 20 BabySlakh songs with MuScriptor. The small model was too inaccurate, so the medium model was used.
- Soobin: Transcribed 20 BabySlakh songs with YourMT3+.
- Chaeyeon: Generated 20 songs × 4 instruments with MIDI-GPT and computed metrics.
  - 2 failures: Track 8 drums were not generated because of the note-limit constraint, and Track 17 has no bass in the original.
- Jaewook: Generated 20 songs × 4 instruments with MIDI-RWKV.
  - Track 17 failed completely; Tracks 10, 11, 16 and 18 each failed for one instrument.

**Discussion**
- Listening to transcription results
  - Most outputs kept the original melody, but they tended to add instruments that are not in the original, making the sound fuller.
  - MuScriptor Track 16 scored Multi F1 0.0037 and was effectively broken.
  - F1 scores often did not match what we heard. For example, a result shifted up an octave scored low on F1 but sounded similar.
- Instrument class unification
  - Transcription results list piano and electric piano as separate instruments.
  - MuScriptor can specify output instruments. YourMT3+ cannot, so its output needs post-processing to merge into 4 instruments.
- Comparing generation results
  - MIDI-GPT keeps the pitches but is sparser than the original, so the parts become easier.
  - MIDI-RWKV produced piano scores in some songs too complex for a person to play.
  - In MIDI-RWKV, note lengths differ between the generated-only MIDI and the combined MIDI, so evaluation will use the combined MIDI.
- Instrument grouping issue
  - If synth and organ are left in when generating piano, the part a keyboard player should cover is already filled.
  - Likewise, leaving percussion in prevents drum generation from being evaluated properly.
  - We need a 4-category instrument rule that all four members use.
- Question about the test setup
  - Our current test is "remove an instrument from a finished song and fill it in."
  - The real feature is "add an instrument to a finished song," which may be a different kind of generation.

</details>

---

### 2026-10-05 (Mon)

| Item | Details |
|---|---|
| Time | 15:00–18:00 (about 3 hours) |
| Type | In person |
| Attendees | Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong |

**Decisions**
- Transcription model: MuScriptor. YourMT3+ is dropped.
- Generation: REMI-z first; MIDI-GPT if REMI-z does not work.
- The app will be an Android app (a Galaxy test device has been received).
- User interviews will continue, to document the reasons for model selection.

**Action Items**
| Owner | Task | Due |
|---|---|---|
| Soonhyung | Research vocal removal (Demucs) | 10/07 |
| Soobin | Align transcription timing with beat tracking (beat_this) | 10/07 |
| Jaewook | Try band arrangement of transcription output with REMI-z | 10/07 |
| Chaeyeon | Build the MVP demo app | 10/07 |

<details>
<summary>Progress and discussion</summary>

**Progress**
- Jaewook: Researched and tried REMI-z (band arrangement model).
- Soonhyung, Soobin: Compared MuScriptor and YourMT3+ transcriptions on the same song (Owl City).
- Chaeyeon: Tested MIDI-GPT on Oasis "Champagne Supernova".

**Discussion**
- REMI-z structure
  - All transcribed tracks are merged without instrument labels. Given a set of output instruments, REMI-z arranges the song for those instruments.
  - The instrument combination the user selects can be used directly as REMI-z input.
  - If REMI-z is not good enough, a fallback is to generate the keyboard (or other parts) with MIDI-GPT.
- Transcription model comparison
  - By listening, MuScriptor was much closer to the original than YourMT3+, even though F1 scores said the opposite.
  - We judged listening evaluation to be more reliable than the numbers.
- Beat/tempo issue
  - The timing of transcription output is messy because it is saved at a default 120 BPM.
  - Songs with tempo changes (Champagne Supernova) are not handled.
  - REMI-z is sensitive to timing, so a beat-alignment step is needed between transcription and arrangement.
- Vocals
  - The vocal melody is transcribed as another instrument (daegeum/flute). We need to decide how to handle vocals.
- Reference services
  - Mirelo is a MuScriptor-based web service; Klang.io also handles beat alignment and vocals.
  - Used only as a reference for completeness.
- Alternative
  - If 4-instrument arrangement does not work, consider changing the app to produce a score for one instrument the user selects.

</details>

---

### 2026-10-07 (Wed)

| Item | Details |
|---|---|
| Time | 13:20–14:10 (about 50 min) |
| Type | In person |
| Attendees | Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong |

**Decisions**
- Pipeline: Demucs (vocal removal) → MuScriptor (transcription) → beat_this (beat alignment) → REMI-z (band arrangement)
- Vocal handling: compare two approaches in Iteration 2.
  - Plan A: remove vocals before arrangement.
  - Plan B: include vocals in arrangement and separate the vocal part in REMI-z.
- Iteration 2 goal: implement the backend (connect the pipeline).
- User research in two stages.
  - Iteration 2: requirements survey via Google Forms
  - After results are ready: interviews
- Replace the demo app's result files with the beat-aligned version.

**Action Items**
| Owner | Task | Due |
|---|---|---|
| Soobin | Write the Requirements & Specifications wiki page | 10/08 |
| Jaewook | Write the Design Documentation wiki page | 10/08 |
| Chaeyeon | Update MVP demo results; `iteration-1-demo` branch & README; organize meeting log | 10/08 |
| Soonhyung | Compile the AI Collaboration Report (everyone sends their AI usage) | 10/09 |
| Soonhyung | TA meeting slides (schedule review, implementation demo, repository management) | 10/08, before TA meeting |
| All | Update schedule sheet A2–A5 descriptions (Demucs, beat_this, REMI-z) and log work hours | 10/08 |
| Chaeyeon | Final eTL submission | 10/09 |

<details>
<summary>Progress and discussion</summary>

**Progress**
- Soonhyung: Tested vocal separation with Demucs.
  - Vocals separate well.
  - Feeding the vocal-removed audio to MuScriptor produced a piano-only transcription.
  - The 6-stem model splits instruments too finely, so Demucs will be used only for vocal removal.
- Soobin: Applied beat_this to MuScriptor output.
  - The result was beat-aligned and looked playable.
  - The BabySlakh reference MIDI has its BPM wrongly recorded as 60 (the original is 90), so applying beat_this to it doubled the speed. Fixed by correcting the tempo value.
- Jaewook: Fed beat-aligned MuScriptor output into REMI-z.
  - Processing is fast.
  - It sounded good apart from one stray note.
- Chaeyeon: Built the MVP demo app.

**Discussion**
- Arranging without vocals may lose the melody line and the feel of the song. MIDI-GPT also generated poorly when the main instrument was removed.
- Because the dataset's reference BPM is wrong, F1 cannot be used for a numeric comparison. Beat-aligned results will be evaluated by listening.
- One idea: split the audio into per-instrument stems with Demucs and transcribe each stem separately. Put on hold because it adds more steps.
- Another idea: run both variants and let the backend pick the better result by a metric.

</details>

---

## Iteration 2 (2026-10-12 ~ 2026-10-23)

| Date | Time | Type | Main topics |
|---|---|---|---|
| 10/12 (Mon) | 13:40–16:20 | In person | Iteration 2 scope, pipeline testing, survey/interviews, authentication, midterm preparation |
| 10/19 (Mon) | 13:30–15:20 | In person | Midterm presentation and demo review, core scope, MIDI-GPT pipeline, evaluation, TA meeting preparation |
| 10/21 (Wed) | 13:40–15:00 | In person | Documentation, testing plan, Git management, pipeline integration, Iteration 3 preparation |
| 10/21 (Wed) | 21:00–23:00 | In person | TA feedback, dataset exploration, guitar-guitar separation, guitar-piano issue, live/concert audio |
| 10/23 (Fri) | 13:40–14:40 | In person | Documentation, testing, backing track scope, MIDI/audio alignment, guitar separation, dataset planning |

### 2026-10-12 (Mon)

| Item | Details |
|---|---|
| Time | 13:40–16:20 (160 min) |
| Type | In person |
| Attendees | Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong |

**Decisions**
- Prioritize basic authentication and a demonstration-ready pipeline for Iteration 2.
- Test approximately ten songs and compare candidate pipelines using both listening and quantitative results.
- Add a `Regenerate` action for stochastic or slightly varying outputs.
- Store each user's generated result separately; do not share results solely because the requested song is identical.
- Defer detailed storage architecture and non-musical-input validation until after pipeline stabilization.
- Collect survey responses by 10/18 and review the results while completing interviews by 10/19.

**Action Items**
| Owner | Task | Due |
|---|---|---|
| Soonhyung | Implement basic sign-up, login, logout, and a demonstration account database | 10/19 |
| All | Test approximately ten representative songs and compare candidate pipelines | 10/17–10/18 |
| All | Finalize and distribute the anonymous requirements survey | ASAP |
| All | Recruit survey participants with band or instrument experience | 10/18 |
| All | Conduct at least one user interview per team member | 10/19 |
| Jaewook, Soobin | Prepare the Iteration 2 / midterm presentation demo and materials | 10/19 |
| All | Complete required documents and testing materials | 10/23 |

**Open Questions**
- Which candidate pipeline will be the final production pipeline?
- Should the application target only band music or a wider range of popular music?
- Should users select instruments before generation, or should all four instruments be generated by default?
- Should storage be organized per user, per team, or both?
- What generation time is acceptable to users, and which quantitative metrics should determine the final comparison?

<details>
<summary>Progress and discussion</summary>

**Progress**
- Reviewed the Iteration 2 schedule and the scope to complete before the midterm presentation.
- Continued preparing the requirements survey and user interviews.
- Reviewed the current transcription and arrangement pipeline and identified follow-up tests for representative songs.

**Discussion**
- **Iteration 2 scope and midterm target**
  - The team will prioritize a demonstrable backend/pipeline and a reliable midterm demo.
  - Basic authentication (sign-up, login, logout, and a simple account database) is included in the near-term scope.
  - A complete song-storage schema and full media-storage design will be deferred until the pipeline and output format are confirmed.
- **Model and pipeline testing**
  - Test approximately ten representative songs, especially rock or band-oriented songs.
  - Compare candidate pipelines using both listening tests and quantitative evaluation.
  - Candidate pipelines discussed included MuScriptor + MIDI-GPT, REMI-based generation, and audio separation followed by transcription/arrangement.
  - Vocal-inclusive generation often produced noisy or choir-like results; removing vocals before arrangement appeared cleaner, but the two vocal-handling approaches still need comparison.
- **Regeneration and result storage**
  - Some stages may include random shifts or stochastic generation, so identical inputs may not always produce exactly the same score.
  - Provide a `Regenerate` button instead of generating several outputs at once, and explain that regenerated results may differ slightly.
  - Do not reuse one user's generated result for another user, even when the requested song is the same.
  - A per-user or per-team storage structure is needed eventually, but the detailed schema is postponed.
- **Instrument arrangement and validation**
  - Bass and guitar outputs can overlap or fall outside a practical playing range; four-string electric bass should be the initial priority.
  - The application should eventually reject speech, noise, poor-quality audio, and unrelated media, but input validation is deferred until the core pipeline is stable.
- **Survey and interviews**
  - Finalize and distribute an anonymous survey to people with band or instrument-playing experience.
  - Remove or revise redundant questions, including Question 20 and overlapping feature-necessity questions.
  - Ask about required features, usefulness, difficulty adjustment, instrument-specific needs, acceptable generation time, and willingness to wait.
  - Each team member should conduct at least one interview.

</details>

### 2026-10-19 (Mon)

| Item | Details |
|---|---|
| Time | 13:30–15:20 (110 min) |
| Type | In person |
| Attendees | Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong |

**Decisions**
- Focus the core scope on `transcribe as recorded` and `add our missing part`.
- Keep live & cover outside the core scope unless time remains.
- Use MIDI-GPT instead of the M2M arranger and update the presentation accordingly.
- Exclude source songs containing instruments unavailable in the user's band.
- Carry duplicate-instrument transcription and alternating output to Iteration 3.
- Compare MuScriptor with MuScriptor + beat_this using the MuScriptor paper's metrics.
- Use the midterm presentation materials as the basis for the 10/21 TA meeting.
- Hold a follow-up meeting on 10/21 at 21:00 to review TA feedback.

**Action Items**
| Owner | Task | Due |
|---|---|---|
| Soobin | Revise the midterm presentation to reflect the core scope and MIDI-GPT pipeline | Before 10/21 |
| Chaeyeon | Continue editing the demo video | Before midterm presentation |
| Jaewook | Present the midterm presentation | Midterm presentation |
| All | Investigate duplicate-instrument transcription, especially two-guitar arrangements | Iteration 3 |
| All | Investigate how to preserve simultaneous parts in multi-instrument output | Iteration 3 |
| All | Evaluate MuScriptor vs. MuScriptor + beat_this using the MuScriptor paper's metrics | Iteration 3 |
| All | Prepare TA meeting materials based on the midterm presentation | 10/21 |
| All | Meet at 21:00 after the TA meeting to review TA feedback | 10/21 21:00 |

<details>
<summary>Progress and discussion</summary>

**Progress**
- Soobin prepared the midterm presentation slides, and the team reviewed them together.
- During the PPT review, Chaeyeon edited the demo video.
- The discussion refined the core scope, model pipeline, evaluation plan, and preparation for the upcoming TA meeting.

**Discussion**
- Midterm presentation and scope
  - The survey showed the highest demand for a live & cover version, but `transcribe as recorded` and `add our missing part` also had high demand.
  - The team decided to focus the core scope on transcribing the recorded instruments and adding missing instruments. Live & cover will be considered only if time remains.
  - The model pipeline was finalized as MIDI-GPT rather than the M2M arranger. The PPT pipeline diagram and model descriptions should be updated accordingly.
- Supported use cases
  - MIDI-GPT can generate instruments missing from an input song.
  - If the source song contains an instrument unavailable in the user's band, the current pipeline cannot reliably adapt it. This case is excluded from the current scope.
- Duplicate instruments and output behavior
  - Songs with two guitars may be merged into one track, omitted, or classified inconsistently during transcription. Guitar-only separation and categories such as clean/distorted or acoustic/electric were discussed, but automatic detection remains unreliable.
  - Some outputs alternate instruments instead of playing their parts simultaneously: one instrument plays while another is silent, then the parts switch. Both issues will be investigated in Iteration 3.
- Evaluation and schedule
  - The evaluation will compare ordinary MuScriptor with the team's MuScriptor + beat_this pipeline to demonstrate the performance improvement from beat alignment.
  - The evaluation metrics will be the same as those used in the MuScriptor paper.
  - A TA meeting is scheduled for 10/21. Its materials will be nearly the same as the midterm presentation materials.
  - After the TA meeting, the team will meet again on 10/21 at 21:00 to discuss and apply the TA feedback.

</details>

### 2026-10-21 (Wed)

| Item | Details |
|---|---|
| Time | 13:40–15:00 (80 min) |
| Type | In person |
| Attendees | Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong |

**Decisions**
- Update the requirements and design documentation to reflect the refined scope and MIDI-GPT pipeline.
- Focus Iteration 2 on MVP testing, unit tests, integration tests, and a working demo.
- Move the full quantitative evaluation to Iteration 3.
- Compare MuScriptor with MuScriptor + beat_this using the MuScriptor paper's metrics.
- Merge the branches needed for the shared front-end and working demo.
- Keep large model files outside Git and use an external storage solution.
- Investigate duplicate-instrument and overlapping-part issues in Iteration 3.

**Action Items**
| Owner | Task | Due |
|---|---|---|
| Soobin, Jaewook | Update the requirements and design documentation to reflect the refined scope and MIDI-GPT pipeline | 10/23 |
| Soonhyung | Merge the designated front-end, feature, and working-demo branches into the shared pipeline | By the end of Iteration 2 |
| Chaeyeon | Prepare MVP unit and integration tests and document the testing plan | By the end of Iteration 2 |
| Jaewook | Check and correct the Iteration 2 working-demo video filename and link | Before the presentation |
| All | Decide how to store and access large model files and parameters outside Git | By the end of Iteration 2 |
| All | Investigate duplicate instruments and overlapping guitar/piano parts | Iteration 3 |
| All | Evaluate MuScriptor vs. MuScriptor + beat_this using the MuScriptor paper's metrics | Iteration 3 |

<details>
<summary>Progress and discussion</summary>

**Progress**
- The team reviewed the Iteration 2 and midterm/TA presentation materials.
- The current scope, MIDI-GPT-based pipeline, testing plan, and Git branch management strategy were discussed.
- The team discussed organizing the Iteration 2 working demo and integrating the relevant branches.

**Discussion**
- The requirements and design documentation need to be updated to reflect the refined scope and the MIDI-GPT-based pipeline.
- The project focuses on bands that need to transcribe recorded music and add missing instruments. Songs containing instruments unavailable to the band remain outside the current scope.
- Iteration 2 will focus on MVP functionality, unit testing, integration testing, and a working demo. The full quantitative evaluation will be conducted in Iteration 3 using the metrics from the MuScriptor paper.
- Unit tests will evaluate individual model components, while integration tests will verify that the complete pipeline works correctly.
- The team discussed merging the front-end, feature, and working-demo branches into a shared pipeline.
- Large model files and parameters cannot be reliably stored in Git because of their size. The team discussed using the GPU server, Drive, or another external storage solution while keeping the code and pipeline configuration in Git.
- The guitar/guitar and guitar/piano issues remain important problems, including duplicate instruments, overlapping parts, and degraded sound after instrument separation. Candidate solutions will be investigated in Iteration 3.
- The Iteration 2 working-demo link and filename were reviewed, and a possible mismatch was identified.

</details>

### 2026-10-21 (Wed) – Follow-up Meeting

| Item | Details |
|---|---|
| Time | 21:00–23:00 (120 min) |
| Type | In person |
| Attendees | Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong |

**Decisions**
- Explore multi-genre datasets containing piano, guitar, bass, and drum to reduce genre bias.
- Investigate the use of music-generation AI for creating additional dataset samples.
- Continue developing the guitar-guitar separation prototype based on relevant methods.
- Treat reliable separation of multiple guitars as a limitation or future-work item rather than a guaranteed core feature.
- Continue investigating the guitar-piano issue, degraded sound, and live/concert audio processing.
- Use rule-based post-processing to improve guitar playability where appropriate.

**Action Items**
| Owner | Task | Due |
|---|---|---|
| Jaewook | Further investigate and improve the guitar-guitar separation issue using relevant methods, algorithms, and the current prototype | 10/23 |
| Soonhyung | Further investigate and improve the guitar-piano issue, live/concert audio processing, and degraded sound after separation | 10/23 |
| All | Explore multi-genre datasets containing piano, guitar, bass, and drum, and consider AI-generated music for dataset expansion | Iteration 3 |
| All | Test the pipeline on difficult cases involving multiple guitars, incorrect instrument mapping, and simultaneous parts | Iteration 3 |
| All | Investigate playable guitar fingering and rule-based note-placement methods | Iteration 3 |

<details>
<summary>Progress and discussion</summary>

**Progress**
- The team reviewed feedback from the TA meeting, focusing on the dataset and current system limitations.
- The latter part of the meeting examined the previously identified guitar-guitar separation, guitar-piano issue, live/concert audio, and degraded sound caused by audio separation.
- A prototype of the guitar-guitar separation module was created based on relevant research and methods.

**Discussion**
- TA feedback and dataset
  - The team discussed the need for a dataset suitable for developing and evaluating the system.
  - One possible approach is to use music-generation AI to create additional dataset samples.
  - To avoid genre bias, the team should explore datasets from multiple genres containing piano, guitar, bass, and drum.
  - The dataset should be evaluated for whether it provides sufficient diversity and realistic instrument combinations.
- Guitar-guitar issue
  - The team explored relevant methods and algorithms for distinguishing riff guitar from chord/rhythm guitar.
  - These methods were used as a basis for building a prototype of the guitar-guitar separation module.
  - The current system still has difficulty separating two guitars when their parts overlap or switch between riff, chord, and solo sections.
  - The team will continue investigating whether additional rule-based or model-based processing can improve the separation.
- Guitar-piano issue and instrument mapping
  - Stem-based transcription improved some guitar and piano errors, but incorrect `Other` classifications and duplicated parts remained.
  - Instruments classified as `Other` should be mapped to piano, guitar, bass, or drum when the mapping is reliable.
  - Incorrect mapping may introduce extra notes or produce misleading independent parts.
- Playability and degraded sound
  - Some generated guitar parts require excessive hand movement or are difficult for amateur players.
  - Possible solutions include selecting playable string/fret positions and applying rule-based post-processing.
  - Audio separation may also degrade the sound quality, so the quality of separated stems must be checked before transcription.
- Live/concert audio
  - Live recordings may be considered as an extended use case if vocal, crowd, and background noise can be removed reliably.
  - Multiple-guitar separation and degraded audio quality remain major challenges for live recordings.

</details>

### 2026-10-23 (Fri)

| Item | Details |
|---|---|
| Time | 13:40–14:40 (60 min) |
| Type | In person |
| Attendees | Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong |

**Decisions**
- Revise the documentation to clearly separate data flow, application state, bundled assets, and generated outputs.
- Continue comparing rule-based and GNN-based guitar-guitar separation methods.
- Prioritize playable guitar output and handling notes outside the instrument range.
- Treat backing tracks as a high-demand additional feature, while prioritizing core pipeline and synchronization issues.
- Explore multi-genre datasets and AI-generated music for dataset expansion.
- Continue investigating MIDI/audio synchronization and automatic start-point correction.

**Action Items**
| Owner | Task | Due |
|---|---|---|
| Jaewook | Compare and improve guitar-guitar separation methods and playable guitar-output logic | 10/28 |
| Soonhyung | Investigate live/concert audio processing and MIDI/audio synchronization issues | 10/28 |
| All | Explore multi-genre datasets containing piano, guitar, bass, and drum, including AI-generated music | 10/28 |
| All | Compare beat-aligned and non-beat-aligned outputs and investigate automatic start-point correction | 10/28 |
| All | Define the UI and audio-generation flow for backing tracks | Iteration 3 |

<details>
<summary>Progress and discussion</summary>

**Progress**
- The team reviewed the requirements, design, and testing documentation.
- The data-flow diagram, storage categories, output formats, and backend orchestration were discussed.
- Existing test results, guitar-guitar separation methods, backing tracks, and MIDI/audio synchronization were reviewed.

**Discussion**
- Documentation and architecture
  - The design diagram should distinguish device-local state, bundled research assets, backend processing, and generated outputs.
  - The final output should clearly include MIDI, PDF scores, and optional audio.
  - The backend can use the existing model pipeline without requiring an additional language model.
- Testing and output
  - Current tests mainly verify the tested demo cases and do not represent overall system reliability.
  - Additional tests are needed for multiple instruments, incorrect instrument mapping, and timing errors.
  - Key changes may create notes outside the playable range, especially for guitar. The system should identify or handle such notes while preserving the original rhythm where possible.
- Backing tracks
  - Backing tracks received high demand in the survey and may be added as an additional feature.
  - Existing instrument-wise playback can be reused by excluding the user's selected instrument.
  - When generated instruments are included, their MIDI output must be rendered to audio and combined with the remaining tracks.
  - Mobile playback will require MP3 or WAV files. The UI flow and storage behavior remain open questions.
- MIDI/audio alignment
  - The original audio, MIDI playback, and beat-aligned output did not always remain synchronized.
  - Possible causes include initial silence, BPM assumptions, cumulative timing differences, and imperfect source separation.
  - Beat-aligned and non-beat-aligned versions will be compared, and automatic start-point correction will be investigated.
- Guitar-guitar separation and dataset
  - A rule-based approach and a GNN-based approach adapted from a piano-separation model were compared.
  - Remaining issues include missing or excessive rests, incorrect upbeats, missing riffs, duplicated notes, and difficult guitar parts.
  - The team will explore playable note positions by minimizing hand movement and removing redundant notes.
  - Multi-genre datasets containing piano, guitar, bass, and drum will be explored using sources such as Slakh and music-generation AI.

</details>

---

## Iteration 3 (2026-10-24 ~ 2026-11-06)

| Date | Time | Type | Main topics |
|---|---|---|---|
| 10/28 (Wed) | 13:30–15:30 | In person | Iteration 3 kick-off: scope, quantitative evaluation plan, written interview questions and participants, task assignment |
| 11/02 (Mon) | 13:30–15:30 | In person | Pipeline status and 14-song GPU run, separation model (BS-RoFormer), guitar count and original-lineup input, PDF with alphaTab, app UI review |
| 11/04 (Wed) | 13:30–15:30 | In person | Evaluation results (separation, stem-parallel), server and GPU pod operation, heuristic evaluation preparation and feedback |
| 11/04 (Wed) | About 30 min | TA meeting | User evaluation, pipeline safety checks, metrics vs. human judgment, GPU server, dataset |

### 2026-10-28 (Wed) – Kick-off

| Item | Details |
|---|---|
| Time | 13:30–15:30 (120 min) |
| Type | In person |
| Attendees | Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong |

**Decisions**
- Iteration 3 scope as in the discussion (below); app UI improvements and group features move to Iteration 4.
- Separation: 6-stem. Processing-time target: 10 minutes per song. Songs not in 4/4 are included in the test set.
- Transcription is evaluated with the MuScriptor paper's F1 metrics (MuScriptor, and separation + MuScriptor). Beat alignment is shown with before/after scores.
- Written interviews with three groups: a friend's band of Jaewook (적재 "우연을 믿어요", the song they requested), individual players for a song with a generated part (Sweet Child O' Mine), and individual players for a song without one (DAY6 "한 페이지가 될 수 있게").
- Answers are collected by the weekend after next (11/08).

**Action Items**
| Owner | Task | Due |
|---|---|---|
| Chaeyeon | Finalize the interview questions | 10/28 |
| Soobin | Confirm participants | 10/28 |
| Soonhyung, Soobin, Chaeyeon | Prepare the interview audio and scores | 10/29 |
| Soobin | Send the interview materials, then collect the answers | 10/30 (send), 11/08 (collect) |
| Jaewook | Integrate the model pipeline | 10/31 |
| Chaeyeon | Connect the server and the mobile app | 11/03 |
| Soonhyung | App UI | 11/03 |

The server–app connection (Chaeyeon) and app UI (Soonhyung) owners were confirmed at a later meeting.

<details>
<summary>Progress and discussion</summary>

**Progress**
- Iteration 2 retrospective: actual hours exceeded planned hours, so this iteration's planned hours are set with more margin.
- Iteration 3 items already done: guitar riff/chord split (skyline, rule-based), playable guitar TAB (tuttut), gp5 → PDF conversion, draft of the user evaluation questions.
- MuScriptor vs. MuScriptor + Beat This! was evaluated on RWC.

**Discussion**
- Iteration 3 scope
  - Connect the pipeline (separation → MuScriptor → Beat This! → MIDI-GPT → gp5/PDF) before the heuristic evaluation, then connect it to a server so the app can call it.
  - Multiple uploads, background processing, progress display and group sharing are app features for Iteration 4.
  - Heuristic evaluation target: the app connected to the pipeline. Minimum: the pipeline connected on its own.
- Quantitative evaluation
  - The Beat This! version scored much lower than MuScriptor alone. The reference MIDI follows the recording's timing, while beat alignment is meant to make the score readable, so F1 cannot show its benefit.
  - Beat alignment will be justified by showing the score before and after alignment. F1 is reported for transcription only.
  - Compare separation + MuScriptor with MuScriptor alone, to justify the separation step.
  - MIDI-GPT generation has no reference score; use the metric results from Iteration 1.
  - Some RWC reference files look unusual (human-made transcriptions), which should be kept in mind when reading the results.
- Open technical decisions: 6-stem separation; processing-time target; whether to include songs not in 4/4.
- User evaluation (written interview)
  - Reviewed the draft questions together: removed questions that overlapped, removed playing the MIDI together with the original, asked for the time of each step in the current score-finding process, and changed the "what to improve first" question to a ranking.
  - Participants play the part before answering. Materials: original audio, MIDI audio of all instruments, PDF score of their own part.
  - Written answers in a document rather than a Google Form.

</details>

### 2026-11-02 (Mon)

| Item | Details |
|---|---|
| Time | 13:30–15:30 (120 min) |
| Type | In person |
| Attendees | Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong |

**Decisions**
- Merge the piano stem tracks into one part.
- Upload flow: (1) the band's lineup → (2) upload the song → (3) the song's original lineup, each chosen from keyboard, bass, guitar 1, guitar 2 and drums. This replaces automatic guitar-count and instrument-present detection.
  - Original 2 guitars → band 1 guitar: compress into one part (chord reduction).
  - Original 1 guitar → band 2 guitars: transcribe one and generate the other.
- Guitar sound: majority vote per part (lead and rhythm separately).
- Replace Demucs with BS-RoFormer 6-stem for all stems, after checking more songs. The weights' license looked fine, so no inquiry to the TA.
- Build the PDF with alphaTab instead of Tabtify.
- Run on SGS as Pods and process two songs at once on the two GPUs.
- Deferred: 6/8 → 12/8 rule, removing notes in rests, labelling reference data, the F1 drop after beat alignment.
- App UI: bottom tabs (New score / Progress / Storage / My info), go to the Progress tab after upload, allow up to two guitars, "연주할 악기" → "밴드 구성", add English.

**Action Items**
| Owner | Task | Due |
|---|---|---|
| Soobin | Open the piano-merge PR to the integrated pipeline (review: Jaewook) | ASAP |
| Soobin | Guitar sound majority vote | – |
| Soobin | Check volume space for BS-RoFormer; update the SGS README to Pods and two GPUs | – |
| Soobin | Compare Demucs and BS-RoFormer on the 14 songs (time, memory, reproducibility, indirect metrics, F1 where references exist) | Before 11/04 |
| Jaewook | Add the original-lineup input to `unified.py` (guitar count, generate only missing instruments) | – |
| Jaewook | Replace Demucs with BS-RoFormer in the pipeline | After Soobin's check |
| Soonhyung | Upload-flow screens (band lineup → upload → original lineup) | – |
| Soonhyung | PDF with alphaTab instead of Tabtify | – |
| Chaeyeon | Send both lineups from the app to the server and pipeline | – |
| Chaeyeon | Process two songs in parallel on two GPUs | – |
| All | TA meeting slides | 11/04 |

<details>
<summary>Progress and discussion</summary>

**Progress**
- Integrated pipeline (`ml/unified-pipeline`): Demucs 6-stem → MuScriptor per stem → Beat This! → beat alignment (drum-based correction, time signature detection) → guitar (one or two guitars, skyline split, chord reduction, tuttut) → bass TAB → merge → MIDI-GPT for missing instruments → PDF.
- Soobin ran 14 songs on the SGS GPU as a Pod (11/01): all succeeded; processing took 1.2–2.8× the song length (about 2× on average); MuScriptor took 79% of the time; peak GPU memory 11.2 GB.
- Soobin tested BS-RoFormer 6-stem on DAY6 "한 페이지가 될 수 있게": the piano stem was much cleaner, and the timing drift in bars 46–55 mostly disappeared.
- Soonhyung shared the current app for a UI review.

**Discussion**
- The piano part is split into several tracks (piano, electric piano, organ).
- The two-guitar detection is wrong on some songs (8 correct, 3 wrong, 3 unknown out of 14) and depends on the separation model.
- Guitar sound names differ from song to song (nylon, jazz, overdrive), which shows up when the MIDI is opened in MuseScore.
- Piano stem quality from Demucs is low; BS-RoFormer looked better on one song and needs checking on more songs.
- There is no rule for deciding that an instrument is present (e.g., a piano part with only 19 notes).
- Some 12/8 songs come out as 6/8.
- gp5 → PDF depends on an external site (Tabtify); MuseScore drops the TAB staff.
- SGS: the TA's guidance is to run Pods, not Jobs; the team has two GPUs.
- Notes are transcribed in passages where the instrument rests.
- Non-band audio: show a "band music only" notice on the upload screen instead of filtering at first.
- App UI review: bottom tabs, sign-up input checks, editable profile and score names, band invite link, choosing two guitars, going to the progress screen after upload, Korean/English.

</details>

### 2026-11-04 (Wed)

| Item | Details |
|---|---|
| Time | 13:30–15:30 (120 min) |
| Type | In person |
| Attendees | Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong |

**Decisions**
- BS-RoFormer adopted (already applied in the integrated pipeline).
- Guitar: original 1 → band 2 is generated with MIDI-GPT; original 2 → band 1 is merged with skyline.
- Reduce notes transcribed in silent passages.
- Add Korean/English language selection.
- The playing cursor and tap-to-seek come with the alphaTab score view that Soonhyung is building.
- The other heuristic evaluation items stay under discussion for Iteration 4.

**Action Items**
| Owner | Task | Due |
|---|---|---|
| Soonhyung | alphaTab score view | Iteration 4 |
| All | Wiki documents (Requirements & Specifications, Design, Testing), README, AI Collaboration Report, standup log | 11/06 |
| Soobin | Collect the written interview answers | 11/08 |

<details>
<summary>Progress and discussion</summary>

**Progress**
- Pushed: guitar sound majority vote, nylon → steel guitar, playable keyboard part (`piano_playable.py`), `tuning.json`, bass tests (`ml/guitar-tab`, PR #7); piano stem merge (PR #6); Pod examples and README (PR #8); evaluation set and thresholds (`ml/eval-set`).
- Separation comparison on 12 RWC songs: BS-RoFormer passed all six thresholds; keyboard onset F1 was more than twice that of Demucs.
- Stem-parallel transcription on 14 songs: only 6–11% faster, with 1.3–3× the GPU memory; results identical.
- The APK was submitted on eTL and installed on the team's test phones.
- Heuristic evaluation in class (4 evaluators).

**Discussion**
- BS-RoFormer adoption and when to remove the Demucs code.
- Keep stem transcription sequential, or use 4 threads.
- A GPU Pod that waits for requests can be stopped after 30 idle minutes; the request server should run without a GPU and start GPU Pods only for jobs.
- The two workspaces do not share a volume; the second one lacks the app pipeline code.
- T4–T6 results were run before the thresholds were declared.
- Heuristic evaluation feedback: an empty main screen, non-band input (the only severity-3 issue), a crowded result screen, a playing-position cursor and tap-to-seek, chord symbols, vocal scores, key change, Korean/English.

</details>

### 2026-11-04 (Wed) – TA Meeting

| Item | Details |
|---|---|
| Time | About 30 min |
| Type | TA meeting |
| Attendees | Team ROCKY, TA |

**Decisions**
- Document the reasons for choosing the dataset and the models in the Iteration 3 documents.
- Decide UI priorities after the written interview results.

<details>
<summary>Progress and discussion</summary>

**Discussion**
- User evaluation: interview forms were sent to three players per instrument, free of charge, to check whether the scores can be played as given, how much needs fixing and how long it takes, and whether the problems are in pitch or rhythm.
- Pipeline safety checks: the TA asked what happens if one instrument fails or its output is broken. The team had not yet added checks between steps.
- GPU throughput: running several songs at once gives little gain when the GPU is already near 100%. Users wait for results, so under 10 minutes per song is acceptable.
- Documentation: record why the dataset (RWC) and the models were chosen.
- UI is not the main factor in user satisfaction for this app, so it can be improved later; set priorities after the user evaluation.
- Metrics vs. human judgment: tuning a metric alone rarely works; collect human evaluations. For now, check many results within the team and make the demo work well. The TA said the current results are usable after small fixes.
- Limited reference data: synthesizing reference audio from scores is optional; listing frequent errors one by one can be more effective. Combining cheap automatic metrics with human selection is reasonable. Fine-tuning the model is hard on the current GPU.
- Cancel and GPU server: cancelling does not stop the GPU job yet. The GPU server is not for production; the department will provide an alternative for a real service. OpenRouter is supported up to $200 per team.
- Roles: two members on the server and pipeline, one on connecting the back end and front end, one on the front end.

</details>

---

## Iteration 4 (2026-11-07 ~ 2026-11-20)

Meeting dates and lengths follow the team schedule sheet; the clock times of these meetings were not recorded.

| Date | Time | Type | Main topics |
|---|---|---|---|
| 11/09 (Mon) | About 2 h | In person | Iteration 4 kick-off: integration over new features, cross PR review, integration test list, GPU and namespaces, user-evaluation results |
| 11/11 (Wed) | About 4 h | In person | User flow: band lineup only (Plan A) vs. per-part choice (Plan B), guitar 1/2 cases, UAT preparation, data retention and copyright |
| 11/16 (Mon) | About 3 h, plus the in-class UAT | In person | UAT preparation, in-class UAT with two testers, issues found, giving the TA an APK |
| 11/18 (Wed) | Before class | In person | Decisions on the UAT feedback |
| 11/18 (Wed) | After class | UAT with the TA | The TA tested the app with the UAT sheet and gave feedback |
| 11/18 (Wed) | After the TA's feedback | In person | Assignments, TA meeting preparation |
| 11/18 (Wed) | About 30 min | TA meeting | Iteration 4 results, Cycle 2 UAT and alpha testing, always-on server, One Store, GPU usage |

The 11/18 meetings together took about 3 hours (team schedule sheet).

### 2026-11-09 (Mon) – Kick-off

| Item | Details |
|---|---|
| Time | About 2 h |
| Type | In person |
| Attendees | Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong |

**Decisions**
- Cross-review each other's PRs.
- Tell a CI failure caused by the server being off apart from a real code error.
- Merge in order by Wednesday, then test the whole flow on phones and the emulator.
- Fix the separate guitar 1/2 scores this iteration.
- Multi-instrument playback, social log-in and live/cover input are deferred.

**Action Items**
| Owner | Task | Due |
|---|---|---|
| All | Cross-review and merge the open PRs | 11/11 |
| All | Whole-flow test on phones and the emulator after the merges | 11/11 |
| Soobin | Separate guitar 1/2 PDFs | – |
| – | Check cancel cleanup and each audio format end to end | – |
| – | Ask about the GPU quota and using both namespaces | – |
| Soobin | Share the raw user-evaluation answers | – |
| – | Draft the UAT format and the data-retention rules | – |

<details>
<summary>Progress and discussion</summary>

**Progress**
- Soobin added seven rule-based pipeline steps (PRs #15–#18).
  - Deployed to both workspaces: rejection of non-band input, removal of phantom notes, and a list of faint parts.
  - On hold until #15, #17 and #18 are deployed together: two-guitar detection, TAB fingering, AI-part beat alignment, and drum-sync correction.
  - Rejecting non-band input: all 14 band songs passed and 38 non-band files were rejected; a rejected song ends in about 20 s.
- Written user evaluation: 11 of 12 answers returned.
  - Bass and most guitar/keyboard parts scored 4–5 (usable as is).
  - The parts of one song (적재) scored 1–2.
  - Many of the complaints are already addressed by later changes: BS-RoFormer, playable keyboard parts, phantom-note removal, alphaTab PDFs.
- Soonhyung: HE tasks in PR #19 (server song deletion, page turning by the measure being played, members and bands stored on the server).

**Discussion**
- Iteration 4 is for integrating and checking what exists, not for large new features. Several PRs had been merged without review.
- Integration test list:
  - Accounts: sign-up and log-in.
  - Bands: create, join and share.
  - Jobs: upload, pipeline run, progress and pop-ups, cancel.
  - Results: score and audio, export, library.
  - Server and database connection.
  - Whether the APK works on a phone without a computer attached.
- GPU parallelism: overlapping two songs on one GPU saved only about a minute. The namespace GPU quota is effectively one, and the second namespace may not have the latest code.
- With two namespaces, keep one main server and database, and copy job files to the other workspace for processing.
- Cancel: check that the GPU job really stops and that temporary files are removed.
- Formats beyond WAV/MP3 (FLAC, OGG, M4A) arrive on the server; check that each one runs end to end.
- Guitar 1 and 2 must give separate scores, both when the second guitar is transcribed and when it is generated.
- Playing any chosen mix of instruments is complex; whole band and one instrument are enough for now.
- User evaluation: share the raw answers, fix repeated problems first with rule-based post-processing, and consider a simple star rating under the result.
- Retention: delete the original audio and the separated stems after processing; decide what intermediate data may be kept for key change.
- UI is cleaned up after the merges; email verification and social log-in are low priority.

</details>

### 2026-11-11 (Wed) – User Flow Design

| Item | Details |
|---|---|
| Time | About 4 h |
| Type | In person (recorded) |
| Attendees | Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong |

**Decisions**
- Go with Plan A. Switch to Plan B only if guitar-count detection proves too inaccurate.
- UAT preparation comes first; detailed qualitative comparisons wait until after the UAT.
- Target: by Friday 11/13, main PRs merged, Plan A UI and GPU deployment done. Phone testing on 11/14–15, UAT on 11/16.
- Still open: the guitar 1→2 / 2→1 policy, the cache and retention period, the exact copyright answer, and the Plan B screens.

**Action Items**
| Owner | Task | Due |
|---|---|---|
| Soobin | GPU 05/22 environments and integrated deployment | 11/13 |
| Chaeyeon | Plan A UI (instruments only; regeneration asks for the song's lineup) | 11/13 |
| Soonhyung | Phone tests on the merged version, server connection, UAT scenarios | 11/15 |
| All | Check UAT documents, test accounts, library data, regeneration and error scenarios | 11/16 |
| – | Questions for a copyright agency and the TA | – |

<details>
<summary>Progress and discussion</summary>

**Discussion**
- Instrument input
  - Plan A: the user enters only the band's lineup (including one or two guitars), and the pipeline decides which parts are transcribed from the song and which are generated.
  - Plan B: the user chooses "transcribe" or "generate" for each part.
  - Users may not know the song's real lineup, and a wrong answer would be treated as fact. The song's guitar count and the band's guitar count are different questions and must not be confused.
- Guitar 1/2 cases: the song, the model and the request can each be 1 or 2, giving eight cases (table in the team doc).
  - Splitting one guitar into two gives poor scores; merging two into one can be hard to play.
  - The last measured detection was 8 of 14 correct, 3 wrong and 3 unsure, and has to be re-measured on the current pipeline.
- App: a simpler home screen centred on "new score", a first-run tutorial, and help.
  - Separate "retry after an error" from "regenerate with a different lineup".
  - Check behaviour when Wi-Fi drops or the app goes to the background.
- Retention: keeping audio, stems and MIDI makes regeneration easy but raises space and rights issues. Not keeping them means the user uploads the song again.
- GPU use: gpu05 (about 80 GB) for experiments, gpu22 (about 40 GB) for app integration and UAT; keep the database consistent if it exists in both.
- Copyright: a policy for lawfully obtained audio for personal practice, limits on outside distribution, and short retention were suggested.
  - These views are not legal advice; ask a copyright agency and the TA about earlier projects and app-store scope.

</details>

### 2026-11-16 (Mon) – UAT Preparation and In-class UAT

| Item | Details |
|---|---|
| Time | About 3 h, plus the in-class UAT |
| Type | In person |
| Attendees | Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong; testers in class |

**Decisions**
- Fix the major issues before Cycle 2.
- Deploy the server so that the app works without USB, to let the TA and testers use an APK on their own phones.
- Make the UAT sheet easier to follow before the TA's session on 11/18.

<details>
<summary>Progress and discussion</summary>

**Progress**
- The merged app and pipeline were tested on two phones (Galaxy S22, S23 Ultra) over 11/14–15.
- The UAT ran in class with two testers.
  - Tester 1: 17 accepted, 1 not tested, average satisfaction 4.4.
  - Tester 2: 15 accepted, 3 not tested, average satisfaction 4.8.
  - No test failed; the low scores were about usability.

**Discussion: issues found during the UAT**
- Major UI issues
  - Personal practice played the whole original song.
  - Save and share to band were hidden in the ⋮ menu.
  - Some content needed scrolling to find, e.g. the piano chip and the notice under the guitar choice.
  - Notices were hard to read.
  - The full score drifted by one measure during playback.
  - One person could not pick several instruments.
  - With two guitarists in a band, both showed "my part: guitar 1".
- Minor UI issues
  - Clipped checkmarks and list items on S22/S23 Ultra.
  - The rating card was hard to find.
  - The player sat above the score.
  - Personal practice highlighted whole lines instead of measures.
- Functional issues
  - The "in progress" list disappeared after logging out and in, and finished songs not saved to the library were lost.
  - Regenerating with a different guitar count asked for the same file again.
  - Broken or very short files took too long to fail, and the failure message was too vague.
- Giving the TA an APK: every account, band and library lives on the server, so an APK alone is useless without a reachable server.
- UAT sheet: give each scenario its input song, and make the scenario text easier to read (show the Korean version as well).

</details>

### 2026-11-18 (Wed) – Before Class: Decisions on the UAT Feedback

| Item | Details |
|---|---|
| Time | Before class |
| Type | In person |
| Attendees | Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong |

**Decisions**
- Save finished songs to the library automatically.
  - The "in progress" list shows "done" and "waiting".
  - The library gets a selection mode with share-to-band and delete.
- Show the notices more clearly, and fix the clipped checkmarks and list items on S22/S23 Ultra.
- Fix the measure highlighting:
  - Measure by measure in personal practice too.
  - No drift in the full score.
  - Personal practice plays only the selected instrument, not the original song.
- Failure reasons in more detail. Reject very short or broken files before running the model, and offer no retry for them.
- Personal practice titles use `{original file name}_{instrument}`.
- Remove regeneration by guitar count from the UI. Produce one guitar when the song has none but the band has two.

<details>
<summary>Progress and discussion</summary>

**Progress**
- The UAT feedback was summarized from the tester sheets.
- The server became reachable at a public address through the team server (nginx, SSH tunnel, API key), so phones no longer need USB. An APK with the public address was posted on eTL.

**Discussion**
- Instrument chips on the result screen need sideways scrolling; options were toggles or a 2×2 grid with a wide "All" button.
- Several instruments per member at sign-up and in bands. The "my part" label in shared scores was confusing, and a per-song part setting seemed too much.
- Ratings were hard to reach at the bottom of the score. Options: swipe the score pages sideways and put the rating after the last page.
- Player position: keep it consistent between normal and full-screen views.
- Logout and the "in progress" queue: keep running jobs, or at least warn before logging out.
- Regeneration with a different guitar count: many UI problems around it; the team considered removing it and trusting the model (keeping a backup of the current version).
- If the song has no guitar but the band has two, the job failed; make one guitar instead and tell the user.

</details>

### 2026-11-18 (Wed) – After Class: UAT with the TA

| Item | Details |
|---|---|
| Time | After class |
| Type | UAT with the TA |
| Attendees | Team ROCKY, TA (tester 3 on the UAT sheet) |

**TA feedback on the UAT sheet**
- Separate test data (accounts, existing data, input audio) from user actions, and name the song and lineup for each scenario.
- Make the expected results checkable: for example, show how to compare an AI-generated part with the matching part of the song.
- App suggestions:
  - Check that a re-uploaded song matches the original.
  - Show "none" instead of "0" for the guitar count.
  - Reject unsupported files (PDF, Excel) right away with a clear message.
  - Make AI-generated parts easier to spot, and improve the tutorial.
- Measure GPU utilization and VRAM while scores are made, as evidence for resource requests.

<details>
<summary>Progress and discussion</summary>

**Progress**
- After class, the TA tested the app on a Galaxy S22 following the UAT sheet and gave feedback on the sheet and the app.

</details>

### 2026-11-18 (Wed) – After the TA's Feedback: Assignments and TA Meeting Preparation

| Item | Details |
|---|---|
| Time | After the TA's feedback |
| Type | In person |
| Attendees | Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong |

**Action Items**
| Owner | Task | Due |
|---|---|---|
| All | Update own wiki documents | 11/20 20:00 |
| Chaeyeon | UI fixes from the UAT and this meeting, then a new APK | 11/22 |
| Chaeyeon | Cycle 2 UAT preparation (documents, test files) | 11/22 |
| Chaeyeon | One Store review application and APK submission | 11/22, 11/25 |
| Jaewook | Submit the Google Form | 11/22 |
| Jaewook | Measure the current synth-separation failure rate and try transcribing the other stem as synth | – |
| Jaewook | Personal practice: original-song playback fix, measure drift, detailed failure reasons | – |
| Soobin | Live input: re-check Mel-Band RoFormer Crowd on a 20-song live set and connect it | – |
| Soonhyung | Finish the alphaTab score work | – |
| Soonhyung | Server that runs without the laptop, or SSH access from off campus | – |

<details>
<summary>Progress and discussion</summary>

**Discussion**
- Rewrite the UAT sheet for Cycle 2 with the TA's points: test data apart from user actions, a named song and lineup for each scenario, and checkable expected results.
- Prepare the TA meeting slides: Iteration 4 results, the UAT feedback and the planned fixes.

</details>

### 2026-11-18 (Wed) – TA Meeting

| Item | Details |
|---|---|
| Time | About 30 min |
| Type | TA meeting |
| Attendees | Team ROCKY, TA |

**Decisions**
- Before Cycle 2: fix UI/UX defects in the core scenarios, make the APK reachable, and finish the test-song list and sheet.
- Document the team's score-quality evaluation.
- Make the server reachable without a member's laptop.
- Measure GPU usage and test concurrent requests.

<details>
<summary>Progress and discussion</summary>

**Discussion**
- Cycle 2 UAT and alpha testing
  - Clear UI or usability defects in the five core scenarios of the alpha-testing survey can lower the grade, so earlier UAT problems in those scenarios must be fixed.
  - The planned fixes were presented: auto-save, important actions out of the ⋮ menu, readable notices, earlier failures with reasons.
  - Grouping the 27 items by purpose was fine.
  - Rather than splitting every screen transition, check sequences that are missing: back navigation, returning to a screen, loading.
  - Watch real delays and state updates, and tell slow processing (e.g. key change) apart from slow screen transitions.
- Score quality: the playing-position highlight has limits where the tempo changes.
  - Focus on score quality over new features.
  - Document the team's own evaluation: songs, conditions, results, error cases, before/after and limits.
- Server: depending on a member's laptop on the campus network is a problem. The TA suggested receiving requests on an externally reachable CPU server and linking it to the GPU work.
- One Store: submit early because the first review takes time, then patch. Test the released app with all four members at once.
- GPU
  - "GPU 5" and "GPU 22" are not physical GPU numbers.
  - The TA expects two GPUs to be available continuously around 11/26 (not confirmed).
  - Prepare figures on utilization, VRAM and demand.
  - Check waiting time and stability under concurrent requests. Batching several inputs on one model is worth investigating but not required.

</details>

---

## Iteration 5 (2026-11-21 ~ 2026-12-04)

| Date | Time | Type | Main topics |
|---|---|---|---|
| 11/23 (Mon) | 13:52–15:18 | In person (recorded) | Synth vs. piano stem results, live input, device compatibility, GPU concurrency, schedule to the alpha test |
| 11/25 (Wed) | 14:07–15:32 | In person (recorded) | Five keyboard-merge versions, live songs, GPU and storage, account sync, tasks before the One Store upload |
| 11/30 (Mon) | 13:30–15:30 | In person | Piano score clean-up, poster draft assignments, beta testing plan, UI, weekend agenda |

### 2026-11-23 (Mon)

| Item | Details |
|---|---|
| Time | 13:52–15:18 (about 86 min) |
| Type | In person (recorded) |
| Attendees | Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong |

**Decisions**
- Try Plan A first; if the result is poor, use Plan B.
- Electric piano counts as piano.
- No crowd-removal model for live input.
- Finish the current tasks by 11/25 and build the final APK by 11/27.

**Action Items**
| Owner | Task | Due |
|---|---|---|
| Jaewook | Synth/piano merge experiment (Plan A, Plan B as fallback) | 11/25 |
| Soobin | Run more songs at once on the GPU; check the namespace quota; test MuScriptor batching | 11/25 |
| Soonhyung | Device compatibility check (Fold, tablets, Android versions) | 11/25 |
| Jaewook | Post the pod and resource findings in the shared doc | 11/25 |
| Chaeyeon | UI fixes from the Cycle 2 UAT; ask the TA about the team key; One Store resubmission | 11/27 |

<details>
<summary>Progress and discussion</summary>

**Progress**
- Jaewook listened to the piano and "other" stems of the evaluation songs to study synth parts.
  - In some songs the piano's high notes went to the "other" stem (e.g. "Rolling in the Deep").
  - Songs labelled synth-only gave an empty piano stem, as expected (e.g. "그대에게", "The Final Countdown").
  - In several songs the piano got quieter once other instruments came in, so it was unclear how far to transcribe it.
  - In a few songs piano and synth were mixed between the two stems, and some songs labelled with synth had almost nothing in either stem.
- Soonhyung pushed the alphaTab chord work to a branch (no PR yet).
- Jaewook reduced the GPU pod size (CPU 8 → 4, memory 32 → 16 GB), so two songs now run at the same time. The team's base usage is about CPU 6 of 16 and memory 15 of 64 GB.
- Chaeyeon: the public server runs without a laptop using her personal key; the TA has not yet answered the request to register a team key. The first One Store submission (an old build with a local server address) was rejected.
- Cycle 2 UAT is ready. Chaeyeon and Soobin run the team's session in class; the other two test other teams' apps.

**Discussion**
- Synth and piano
  - Plan A: transcribe the piano stem and the "other" stem together with MuScriptor (piano and synth-family instruments), then merge them into one keyboard part and remove unplayable notes, as with guitar 2 → 1.
  - Plan B: give the piano stem only, and use the synth only when the song has no piano.
  - A separate synth part was rejected: it adds a new instrument to the app.
  - Following only the main melody (loudest or "lead" line) was suggested, but deciding the main part is as hard as the guitar 1/2 split.
  - A gate of −40 dB below the peak is used now; normalizing loudness before gating may help because loudness changes a lot within a song.
- Live input: no crowd-removal model will be added. Check whether crowd noise goes to the "other" stem with the current model.
- Device compatibility: the team has only two phones. Fold, Flip and tablet screens and Android versions need checking, probably on emulators with recorded sizes.
- GPU: unclear whether the gpu05 and gpu22 namespaces share one quota. More songs at once may be possible by shrinking pods further.
- MuScriptor batching: batch size up to 4 is possible, but the "prelude" option only works with batch 1 and accuracy drops a little. Test before choosing.
- Schedule: TA meeting 11/25, One Store registration by 11/29, alpha test 11/30, Iteration 5 ends 12/4, beta week 12/7–12/11, then the poster. One Store review takes about two days, so the final APK is needed by 11/27.
- Schedule sheet: the "play only chosen stems" item is removed; "adjust the guitar-count model from alpha results" stays for after the alpha test (the app still picks one of three models at random).

</details>

### 2026-11-25 (Wed)

| Item | Details |
|---|---|
| Time | 14:07–15:32 (about 85 min) |
| Type | In person (recorded) |
| Attendees | Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong |

**Decisions**
- Keyboard: use version 5.
- No MuScriptor batching; accuracy comes first.
- Keep MP3s for 24 hours after a song is finished, then delete them; keep scores and MIDI.
- Store the library on the server so the same account sees it on any phone. One account uses one phone: logging in on a second phone shows "다른 핸드폰에서 로그인중입니다. 돌리고 있는 곡이 있으면 취소됩니다" and the first phone is logged out.
- Try cleaning up score readability (ties, rests, clef changes); keep it only if it works.
- Finish APK work by 11/27 so the One Store upload can be made on 11/28 (final APK due 11/29).

**Action Items**
| Owner | Task | Due |
|---|---|---|
| Chaeyeon | MP3 24-hour storage (app and server) | 11/27 |
| Soonhyung | Account sync and one-phone login (with Chaeyeon for phone tests) | 11/27 |
| Jaewook | Apply keyboard version 5; run live songs; decide on score clean-up | 11/27 |
| Soobin | Beta Testing Plan from the TA's feedback; sources/copyright PDF | 11/29 |
| Chaeyeon | One Store upload and registration screenshot | 11/28 |
| All | Add own work to the TA meeting slides | 11/25 |

<details>
<summary>Progress and discussion</summary>

**Progress**
- Jaewook transcribed the piano and "other" stems together with seven keyboard and synth instruments (e.g. electric piano, organ, synth strings, synth lead, synth pad, brass) and made five versions:
  1. Every instrument as a separate part (no merge).
  2. All parts merged into one with the existing rules (playable by two hands, at most five notes per hand).
  3. Piano first: bars with meaningful piano keep the piano family, and synth is used only where there is no piano.
  4. Piano first, decided within each bar.
  5. Priority by how much of the song each instrument plays, plus extra weight for repeated figures and the melody; lower-weight notes are removed first when the part is made playable.
- Listening together, version 5 sounded closest to the original. Re-merging takes about 10 minutes for 70 songs because the seven-part MIDI already exists.
- Soobin: four songs can now run at once (base usage CPU 6, memory 10 GB). The two namespaces cannot be combined into eight; sending jobs from gpu05 to gpu22 is possible but too complex. The GPU volume is short of storage.
- Soobin: with MuScriptor batching, accuracy drops a little on some songs and rises on others.

**Discussion**
- Remaining score problems (not caused by the merge): Beat This! sometimes detects a wrong tempo (about 190 BPM); notes tied across bar lines, rests shown with notes, and clefs that change too often make scores hard to read. Shifts by a beat are too late to fix now.
- Live songs: try a few official live recordings with the current pipeline. Scope is official recordings, not fan videos.
- Storage: scores and MIDI are small; MP3s fill the volume. Options were caching MP3s or letting users play them only for a limited time.
- Account sync: the library is saved on the phone, so logging in on another phone shows an empty library. The data is already on the server; the app needs to sync it. Logging in on two phones at once must also be handled.
- Due 11/29: Beta Testing Plan (after the TA's feedback today), and the One Store registration screenshot with a sources/copyright PDF.

</details>

### 2026-11-30 (Mon)

| Item | Details |
|---|---|
| Time | 13:30–15:30 (120 min) |
| Type | In person (not recorded) |
| Attendees | Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong |

**Decisions**
- Apply the piano score improvement to guitar and bass as well.
- Keep the current UI.
- Poster drafts:
  - 1. Title & Concept: Soonhyung
  - 2. Motivation & Competitive Landscape: Soonhyung
  - 3. Key Features (main user scenarios and core features): Soonhyung
  - 5. Technical Depth: each member writes their part; Jaewook compiles
  - 6. Testing & Evaluation Results: Chaeyeon, Soobin
- Weekend meeting agenda:
  1. Alpha test review
  2. Beta test preparation, including the duty roster
  3. Share poster drafts
  4. Check the piano score improvement and that the rest problem is fixed for the other instruments

**Action Items**
| Owner | Task | Due |
|---|---|---|
| – | Apply the piano score clean-up to guitar and bass | Weekend meeting |
| Soonhyung | Poster drafts 1–3 | Weekend meeting |
| All, Jaewook | Poster draft 5 (Jaewook compiles) | Weekend meeting |
| Chaeyeon, Soobin | Poster draft 6 | Weekend meeting |

<details>
<summary>Progress and discussion</summary>

**Progress**
- Checked whether the piano score improvement worked: strange rests and unplayable passages.
- Reviewed the beta testing document.

**Discussion**
- Whether to apply the piano clean-up to other instruments.
- Whether to change the UI further.
- Poster draft sections and owners.

</details>

