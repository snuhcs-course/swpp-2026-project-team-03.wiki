# Daily Standup Meeting Log

Members: Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong
Regular meetings: Mon & Wed 13:00–15:30 (extra meetings as needed)

## Log Format
- Each meeting is recorded in this order:
  1. Meeting info
  2. Progress (what was done since the last meeting)
  3. Discussion
  4. Decisions
  5. Action items (owner / due date)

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

**Decisions**
- MVP scope fixed as above.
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

---

### 2026-09-30 (Wed)

| Item | Details |
|---|---|
| Time | 13:30–15:30 (120 min) |
| Type | In person |
| Attendees | Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong |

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

---

### 2026-10-03 (Sat)

| Item | Details |
|---|---|
| Time | 09:00–11:10 (about 130 min) |
| Type | Online (Zoom) |
| Attendees | Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong |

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

---

### 2026-10-05 (Mon)

| Item | Details |
|---|---|
| Time | 15:00–18:00 (about 3 hours) |
| Type | In person |
| Attendees | Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong |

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

---

### 2026-10-07 (Wed)

| Item | Details |
|---|---|
| Time | 13:20–14:10 (about 50 min) |
| Type | In person |
| Attendees | Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong |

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


### 2026-10-19 (Mon)

| Item | Details |
|---|---|
| Time | 13:30–15:20 (110 min) |
| Type | In person |
| Attendees | Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong |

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

### 2026-10-21 (Wed)

| Item | Details |
|---|---|
| Time | 13:40–15:00 (80 min) |
| Type | In person |
| Attendees | Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong |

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

### 2026-10-21 (Wed) – Follow-up Meeting

| Item | Details |
|---|---|
| Time | 21:00–23:00 (120 min) |
| Type | In person |
| Attendees | Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong |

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

### 2026-10-23 (Fri)

| Item | Details |
|---|---|
| Time | 13:40–14:40 (60 min) |
| Type | In person |
| Attendees | Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong |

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

---

## Iteration 3 (2026-10-26 ~ 2026-11-06)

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

**Decisions**
- Iteration 3 scope as above; app UI improvements and group features move to Iteration 4.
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

### 2026-11-02 (Mon)

| Item | Details |
|---|---|
| Time | 13:30–15:30 (120 min) |
| Type | In person |
| Attendees | Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong |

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

### 2026-11-04 (Wed)

| Item | Details |
|---|---|
| Time | 13:30–15:30 (120 min) |
| Type | In person |
| Attendees | Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong |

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

### 2026-11-04 (Wed) – TA Meeting

| Item | Details |
|---|---|
| Time | About 30 min |
| Type | TA meeting |
| Attendees | Team ROCKY, TA |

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

**Decisions**
- Document the reasons for choosing the dataset and the models in the Iteration 3 documents.
- Decide UI priorities after the written interview results.
