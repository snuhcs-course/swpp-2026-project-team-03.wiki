# ROCKY — AI-Powered Band Scores

Team 03 · 영양실조 \| Version 0.2 \| October 23, 2026

## 1. Document Revision History

| Version | Date       | Major changes                                                                                                                                                                                                                                                                                                                                                                                                                       |
|---------|------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 0.1     | 2026-10-09 | Initial requirements reflecting the confirmed band-arrangement scope, full-song 4/4 support, account-based arrangement library, and planned musician evaluations.                                                                                                                                                                                                                                                                  |
| 0.2     | 2026-10-23 | Narrowed the scope from re-arranging any song for any lineup to band songs only: parts in the original are transcribed as recorded, and only selected instruments absent from the original are generated. Rewrote US-03 and NFR-03 accordingly; added US-11 (sign-up and sign-out), US-12 (form a team), US-13 (share a song with my team), labeling of AI-generated parts, and NFR-11 (per-user results, except songs shared with the owner's team); reordered US-01/US-02 so the lineup is chosen before upload, as in the app; added a survey-findings section (48 respondents) mapped to requirements; added Iteration 2 implementation status and planned improvements (multi-song upload, per-song progress, browsing while processing, background processing, key change); updated the wireframe, scope boundaries, and validation plan. |

## 2. Project Abstract

ROCKY is an Android application that turns a recording of a band song into rehearsal-ready scores for the instruments a band actually has. University band clubs often spend hours transcribing parts by ear, and when a member plays an instrument the original song does not use, such as a keyboardist in a band covering a song without keyboard, that member usually sits the song out. With ROCKY, a user selects any combination of one to four supported instruments (keyboard, guitar, bass, and drums) and uploads a full-length MP3 or WAV recording of a band song. For each selected instrument that appears in the original, ROCKY transcribes the part as recorded. For each selected instrument that the original lacks, ROCKY generates a new part that fits the song and marks it as AI-generated. Users receive an individual score for every selected instrument and a full score, with tablature for guitar and bass. They can listen to an audio preview, download PDF scores, reopen completed results from a personal Library, and share selected songs with their band's team. The initial release supports songs in 4/4 time.

## 3. Customer

Primary customers are university band-club members who play songs written for keyboard, guitar, bass, and drums, and who need scores that match the original recording. The key use case is a band with a member whose instrument does not appear in the original song: that member needs a new part that fits the song, while the other members need their parts transcribed as recorded. Secondary customers are individual amateur instrumentalists who want an as-recorded score for their instrument.

| Customer type                             | Typical need                                                                                                                     |
|-------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| Band with an instrument the song lacks    | Get as-recorded parts for the instruments in the original and a new part for the extra member (e.g., a keyboardist).             |
| Band with the same lineup as the original | Get as-recorded scores for every member without transcribing by ear.                                                             |
| Band missing an instrument of the song    | Get as-recorded scores for the instruments the band does have. ROCKY does not re-arrange the missing part onto other instruments. |
| Individual instrumentalist                | Get an as-recorded score, with TAB for guitar and bass, for their own instrument.                                                |

### 3.1 Requirements Survey

In October 2026 the team surveyed 48 band-club members (guitar 22, drums 11, keyboard 7, bass 7, vocals 1). Instrument-specific questions were answered only by players of that instrument. The table links each finding to the requirement it supports; findings that point outside the current scope are listed too, so the scope decisions are visible.

| Finding | Respondents | Reflected in |
|---|---|---|
| Play rock or band music | 48 / 48 | Band songs only (NFR-01, Section 9) |
| At least 60% of songs played in the past year were originally performed by band instruments | 38 / 48 | Band songs only (NFR-01) |
| When the original lacks an instrument the team has, that member sits the song out or the team gives up the song | 37 / 48 | Generated parts for missing instruments (US-03) |
| Gave up a song because a score existed but not for our lineup (e.g., no piano score) | 16 / 48 | US-03 |
| Would use an app that gives each part of a band song exactly as recorded (4–5 / 5) | 42 / 48 | As-recorded transcription (US-03) |
| Would use an app that keeps the original parts and adds only our missing instruments (4–5 / 5) | 28 / 48 | US-03 |
| Riffs, solos, and drum fills must stay as in the original (mean, 1–5) | 3.88 | Transcribe existing parts instead of re-arranging (US-03, Section 9) |
| Expect an AI score to be "almost perfect" before using it (others: 80% correct and fix a little 14, only chords and rhythm 4) | 30 / 48 | Accuracy evaluation (NFR-06, Section 8) |
| After getting a score, still have to fix wrong parts by hand | 24 / 48 | NFR-06; score editing is pending (Section 9) |
| Spend more than one hour preparing one song's part | 24 / 48 | Customer need (Section 3) |
| Prepare parts from paid score sites 35, YouTube covers 32, by ear 26 (multiple choice) | — | Competitive landscape (Section 4) |
| Guitarists who prefer TAB or TAB with standard notation | 20 / 22 | TAB for guitar (US-05) |
| Bassists who prefer TAB or both | 7 / 7 | TAB for bass (US-05) |
| Keyboardists who prefer a two-hand (grand-staff) score | 6 / 7 | Musician evaluation of notation readability (Section 8) |
| Drummers who need fills in the score (exact fills 7, basic pattern with main fills 4) | 11 / 11 | NFR-06, Section 8 |
| Guitarists who say a score split into rhythm and lead parts is necessary when there are two guitars (4–5 / 5) | 16 / 22 | Known limitation: two guitars merged into one part (Section 9) |
| Would wait 10 minutes or more for a result (5 minutes or less: 5) | 31 / 48 | Latency target, pending (NFR-05) |
| Single feature respondents would pick (Q17): live/cover version 18, as recorded 13, re-arrange non-band songs 12, as recorded plus missing parts 5 | — | Core scope stays as recorded plus missing parts (US-03); live and cover versions considered only if time remains (Section 9) |
| Original part missing from our team happens often (4–5 / 5); usually another instrument covers it (37) or the part is dropped (22) | 26 / 48 | Out of scope: re-arranging for a smaller lineup (Section 9) |
| Gave up a song because the original was not a band song | 20 / 48 | Out of scope: songs not played by band instruments (Section 9) |
| Most wanted extra features: backing track without my instrument 30, key change 27, score editing 24, playback while reading the score 22, sharing with members 16, difficulty adjustment 12 | — | Sharing with members: US-12, US-13. Key change: planned (PL-05). Backing tracks and difficulty adjustment out of scope; score editing and playback while reading the score pending (Section 9) |

## 4. Competitive Landscape

ROCKY combines uploaded-audio analysis with as-recorded transcription of every band part and generation of parts the original lacks, delivered as playable notation. The table summarizes the primary product emphasis of the comparable services; ROCKY entries describe planned functionality, not released functionality.

| Capability                                    | Moises          | Guitar2Tabs   | Songsterr             | ROCKY         |
|-----------------------------------------------|-----------------|---------------|-----------------------|---------------|
| Audio upload / analysis                       | Yes             | Yes           | Limited / varies      | Yes           |
| Existing-part notation / TAB                  | No full score   | Guitar / bass | TAB library           | Yes           |
| New part for an instrument the song lacks     | No score output | No            | No                    | Yes (planned) |
| Individual + ensemble score                   | No              | No            | Existing arrangements | Yes (planned) |
| Generated audio preview                       | Audio tools     | Not core      | Playback              | Yes (planned) |

Unlike transcription-only tools, ROCKY also writes new parts for instruments the original song does not use, so every member of the band has something to play. Unlike audio-stem generation tools, its principal deliverable is rehearsal-ready notation rather than audio alone.

## 5. Functional Requirements

The following user stories describe the mandatory release scope. Every story has a testable Given–When–Then acceptance scenario. Acceptance criteria check that the right parts are delivered in the right form; transcription accuracy and the musical quality of generated parts are assessed separately (Section 8).

### US-01 Choose the Band Lineup

As a band member, I want to select any non-empty combination of keyboard, guitar, bass, and drums, so that the scores match our available instruments.

> **AC-01-1:** Given I start a new request, when I choose between one and four distinct supported instruments and continue, then the request records exactly that instrument set and the app moves to song upload.
>
> **AC-01-2:** Given no instrument is selected, when I attempt to continue, then the app prevents it and requests at least one instrument.

### US-02 Upload a Full-Length Song

As a band member, I want to upload an MP3 or WAV recording of a band song, so that I can get scores for a song I want to perform.

> **AC-02-1:** Given I am signed in, have chosen a lineup, and have selected a decodable MP3 or WAV recording, when I confirm the upload, then the app creates a score request for that lineup and shows its status.
>
> **AC-02-2:** Given I select a corrupted or unsupported file, when I attempt to upload it, then the app explains the failure and permits another selection.

### US-03 Get Transcribed and Generated Parts

As a band member, I want ROCKY to transcribe the parts that are in the original song and generate parts for our instruments that the original lacks, so that every member of our band can play the song without transcribing by ear.

> **AC-03-1:** Given a 4/4 band song and a supported instrument set have been submitted, when the job completes successfully, then every selected instrument that appears in the original is delivered as a part transcribed from the recording.
>
> **AC-03-2:** Given a selected instrument does not appear in the original, when the job completes successfully, then a newly generated part is delivered for that instrument and is labeled as AI-generated.
>
> **AC-03-3:** Given the original contains an instrument that I did not select, when the job completes successfully, then no part for that instrument is delivered and the other delivered parts are not re-arranged to cover it.
>
> **AC-03-4:** Given the server cannot complete the request, when the job fails, then the app displays a failure state rather than a misleading completed result.

### US-04 Read Individual and Ensemble Scores

As an instrumentalist, I want to switch between my instrument score and the complete ensemble score, so that I can practice my part and understand its role in the band.

> **AC-04-1:** Given a completed result is open, when I choose an available instrument tab, then its individual score is displayed.
>
> **AC-04-2:** Given a completed result is open, when I select Full Score, then a combined score for all chosen instruments is displayed.

### US-05 View Guitar and Bass Tablature

As a guitarist or bassist, I want to view tablature for my part, so that I can rehearse in a familiar string-and-fret notation.

> **AC-05-1:** Given a completed result includes guitar or bass, when I select its TAB view, then the app displays tablature for that part alongside or instead of standard notation.
>
> **AC-05-2:** Given an instrument other than guitar or bass is selected, when I inspect available score formats, then the app does not offer an unsupported TAB conversion.

### US-06 Listen to the Result

As a band member, I want to play an audio preview of the delivered parts, so that I can hear the combined instrumental result before rehearsal.

> **AC-06-1:** Given a completed result has a prepared preview, when I press Play, then the app plays the delivered instrumentation and offers pause or stop controls.
>
> **AC-06-2:** Given a preview is not yet available, when I open its playback area, then the app communicates its status without silently failing.

### US-07 Save and Reopen a Result

As a registered user, I want to access previous results in my Library, so that I do not need to rerun expensive inference for each rehearsal.

> **AC-07-1:** Given a job completes while I am signed in, when I open my Library, then the completed result appears with its selected lineup and available scores.
>
> **AC-07-2:** Given a saved result exists, when I reopen it, then its previously generated outputs are displayed without automatically rerunning the pipeline.

### US-08 Retain an In-Progress Request

As a registered user, I want to leave and reopen the app while my request is processing, so that my request and eventual result are not lost.

> **AC-08-1:** Given the server has accepted a job, when I close the Android app and later sign back in, then I can recover the job status and access its result after completion.

### US-09 Download PDF Scores

As a band member, I want to download individual and ensemble scores as PDFs, so that I can print or distribute rehearsal materials.

> **AC-09-1:** Given a completed result is open, when I request the PDF for an individual or full score, then the app provides the selected PDF through the device download or save flow.

### US-10 Sign In to My Library

As a registered user, I want to sign in to my account, so that my saved results remain associated with me.

> **AC-10-1:** Given valid account credentials are provided, when I sign in, then the app opens my account-linked Library.
>
> **AC-10-2:** Given authentication fails, when I try to sign in, then the app shows an error without revealing another user's results.

### US-11 Create an Account and Sign Out

As a new user, I want to create an account with a nickname and the instruments I play, and to sign out when I am done, so that my results are kept under my own account and my instruments are ready when I start a new request.

> **AC-11-1:** Given I enter a valid email, password, password confirmation, nickname, and the required agreements, when I submit the sign-up form, then my account is created and I am signed in.
>
> **AC-11-2:** Given the email or nickname is already registered, or a field is invalid, when I submit the sign-up form, then the app shows an error on that field and does not create an account.
>
> **AC-11-3:** Given I chose my instruments at sign-up, when I start a new request, then those instruments are preselected in the lineup selection and I can change them.
>
> **AC-11-4:** Given I am signed in, when I sign out, then the app returns to the sign-in screen and my Library is not accessible until I sign in again.

### US-12 Form a Team

As a band member, I want to create a team and add my bandmates by their account email or nickname, so that I can share scores with the people I rehearse with.

> **AC-12-1:** Given I am signed in, when I create a team and add a member by the email or nickname of a registered account, then that user is listed as a member of my team.
>
> **AC-12-2:** Given the email or nickname I enter does not belong to a registered account, when I try to add it, then the app shows an error and no member is added.

### US-13 Share a Song with My Team

As a band member, I want to choose, song by song, which results in my Library are shared with my team, so that every member can open the same scores without processing the song again.

> **AC-13-1:** Given a completed result is in my Library and I have a team, when I choose to share that song with my team, then every team member sees it in their own Library and can view its scores, play its preview, and download its PDFs.
>
> **AC-13-2:** Given I have not shared a song, when a team member opens their Library, then that song does not appear.
>
> **AC-13-3:** Given I am not in a team, when I open the share option for a song, then the app asks me to create a team first.

### 5.1 Iteration 2 Implementation Status

The Iteration 2 Android app ([`iteration-2-demo`](https://github.com/snuhcs-course/swpp-2026-project-team-03/tree/iteration-2-demo)) implements the user flow on precomputed results for one demo song (Immigrant Song). No backend or live AI inference is connected to the app yet; the pipeline stages run as separate scripts on the team's GPU server (see [Design Documentation](Design-Documentation)).

| Story | Status in Iteration 2                                                                                                                                                                 |
|-------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| US-01 | Implemented in the app (one to four instruments; Next is disabled while nothing is selected).                                                                                          |
| US-02 | Partial. The app opens the device file picker for audio and reads the file name; the file is not uploaded or processed.                                                                |
| US-03 | Not connected to the app. The app shows precomputed demo results and simulates the processing stages. The AI-generated label is implemented on the demo result (piano part). Transcription, beat alignment, and missing-part generation exist as standalone pipeline scripts. |
| US-04 | Implemented on demo data (full score and per-instrument score pages).                                                                                                                 |
| US-05 | Not implemented. Demo scores use standard notation only.                                                                                                                              |
| US-06 | Implemented on demo data (full-band and per-instrument audio).                                                                                                                        |
| US-07 | Partial. Result metadata is saved per user on the device and reopened without processing; outputs are the bundled demo files, not stored results.                                     |
| US-08 | Not implemented (requires the backend job service).                                                                                                                                  |
| US-09 | Partial. The full-score PDF can be shared through the Android share sheet; individual-part PDFs are not yet available.                                                                |
| US-10 | Implemented with email and password on a device-local account database.                                                                                                               |
| US-11 | Implemented (sign-up with field validation and duplicate email/nickname checks, instrument preselection, sign-out).                                                                  |
| US-12 | Not implemented (requires accounts on the server; current accounts are device-local).                                                                                                |
| US-13 | Not implemented (requires server-side result storage).                                                                                                                                |

### 5.2 Planned Improvements (Not Mandatory)

The team plans the following improvements. They are not part of the mandatory release scope above and may change.

**PL-01 Upload Several Songs at Once.** As a band member, I want to upload several songs in one request, so that I can prepare a whole setlist at once.

> **AC-PL-01-1:** Given I choose the lineup for the first song and check "Apply the same instruments to the next songs", when I add more songs, then every song in the request uses that lineup.
>
> **AC-PL-01-2:** Given I leave the checkbox unchecked, when I add the next song, then the app asks me to choose a lineup for that song.

**PL-02 See Each Song's Progress.** As a band member, I want to see how far each song has been processed, so that I know when each result will be ready.

> **AC-PL-02-1:** Given several songs are processing, when I open the progress screen, then each song is listed with its progress as a percentage.

**PL-03 Use the App While Songs Process.** As a band member, I want to browse my Library and other screens while songs are processing, so that I can keep using the app instead of waiting on one screen.

> **AC-PL-03-1:** Given songs are processing, when I open the Library, then I can view and open completed results while processing continues.

**PL-04 Process in the Background.** As a band member, I want processing to continue while the app is in the background, so that I can use other apps while I wait.

> **AC-PL-04-1:** Given songs are processing, when I move the app to the background and later return to it, then processing has continued and the progress screen shows the current progress.

**PL-05 Choose the Key.** As a band member, I want to enter the key I want before processing, so that the scores match the key our vocalist sings in.

> **AC-PL-05-1:** Given I enter a target key together with the lineup and song, when the job completes, then every delivered part is written in that key.

## 6. Non-functional Requirements

Requirements below are testable where possible. Performance thresholds requiring measurements are intentionally pending calibration rather than being presented as established results.

| ID     | Category              | Requirement / verification                                                                                                                                                                                                       |
|--------|-----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| NFR-01 | Input scope           | Accept decodable MP3 and WAV audio of full-length band songs, i.e., songs whose instrumental parts are played by keyboard, guitar, bass, and/or drums. Maximum file size and duration safety limits will be measured and documented. |
| NFR-02 | Meter                 | Initial supported music is 4/4. Unsupported or unprocessable meter must produce a clear limitation/error message rather than a claim of verified score quality.                                                                  |
| NFR-03 | Lineup fidelity       | For each of the 15 possible non-empty instrument combinations, functional tests shall verify that delivered parts match the requested set, that selected instruments present in the original are delivered as transcribed parts, and that selected instruments absent from the original are delivered as generated parts labeled AI-generated. |
| NFR-04 | Processing robustness | Accepted jobs persist server-side if the Android app closes; successful outputs can be recovered through the user account.                                                                                                      |
| NFR-05 | Performance           | Record median, 90th-percentile and failure rates for complete song processing; establish an end-to-end latency target from these measurements. In the survey, 31 of 48 respondents would wait 10 minutes or more, and 5 would wait 5 minutes or less. |
| NFR-06 | Musical usability     | Transcribed parts are evaluated for note and timing accuracy against reference MIDI. Scores must be evaluated for physical playability, rhythmic legibility, musical fit, and rehearsal readiness using a consistent musician evaluation protocol. |
| NFR-07 | Output integrity      | Generated PDF documents must open and contain parts for the intended instrument(s); previews must correspond to the saved result.                                                                                              |
| NFR-08 | Access control        | Only the owner and, for songs the owner has shared, members of the owner's team may retrieve a saved result; passwords are never stored in plain text; uploaded content is handled according to a stated retention/deletion policy. |
| NFR-09 | Device compatibility  | Core workflows shall be tested on the team's Galaxy S22 and Galaxy S23 devices.                                                                                                                                                 |
| NFR-10 | Resource reuse        | Opening a saved result does not trigger new AI inference; repeat-request caching, if provided, must distinguish source audio and lineup settings.                                                                              |
| NFR-11 | Per-user results      | Each user's results are stored separately. A result generated for one user is never reused or shown for another user, even when the same song and lineup are requested, unless the owner has shared that song with their team (US-13). |

## 7. User Interface Requirements

The Android UI must make the path from upload to scores clear. Screens and transitions must specify both valid user actions and recoverable failures. The wireframe below is a low-fidelity functional specification and may be refined after app-based testing. Its lower-right panel shows the planned improvements in Section 5.2, which are not mandatory.

![ROCKY UI Wireframe](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-03/images/ROCKY-wireframe.png)

### 7.1 Screen Specifications

| Screen            | Key actions                                                                                       | Validation / failure handling                                                           |
|-------------------|---------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------|
| Account / Library | Sign in; sign up; sign out; list own and team-shared results; reopen completed or running jobs; share a song with my team. | Sign-in errors; sign-up field errors and duplicate email/nickname; empty Library state; share without a team prompts team creation. |
| Team              | Create a team; add members by email or nickname; view members.                                     | Unregistered email or nickname shows an error.                                           |
| Lineup selection  | Toggle one to four supported instruments (sign-up instruments preselected); continue to upload.    | Block empty selection; clearly display chosen configuration.                            |
| Upload            | Select MP3/WAV; confirm upload.                                                                   | Invalid, oversized, or undecodable file; retry.                                         |
| Processing        | View queued/running/completed/failed states; leave app safely.                                     | Failure status and retry; restore job after relaunch.                                   |
| Score viewer      | Choose instrument/full score; TAB where available; preview; PDF export. Generated parts carry an AI-generated label. | Indicate unavailable preview/format; failed export feedback.                            |

## 8. Validation and Planned Evaluation

**Quantitative evaluation (Iteration 3).** The team will compare MuScriptor transcription alone against MuScriptor followed by Beat This! beat alignment, using the same metrics as the MuScriptor paper. Real band recordings with aligned reference MIDI are scarce: RWC provides about 20 band songs, MulTTiPop contains only excerpts of a few tens of seconds per song, and Slakh2100 is rendered from MIDI with virtual instruments rather than recorded. The team will explore multi-genre datasets containing piano, guitar, bass, and drums to reduce genre bias, and will consider music-generation AI for creating additional samples.

**Formative musician study.** Before full app integration, the team will evaluate generated audio and notation directly with eight recruited instrumentalists (two each for keyboard, guitar, bass, and drums). Song and lineup selection remain to be finalized for the revised scope. These sessions are formative score evaluations, not substitutes for later app-based UAT.

Participants will listen to the source audio, read their assigned score, attempt selected passages on their actual instruments, and rate technical playability, rhythmic accuracy, musical fit, notation readability, and rehearsal readiness on five-point scales. Researchers will log the measure numbers, severity, and causes of problematic passages, along with whether changes are necessary before rehearsal and estimated correction time. Interviews will ask about recent real-world song preparation, missing or mismatched scores, decisions to reject a score, and desired app features.

Findings will be grouped by instrument and failure type, used to prioritize one or more pipeline/notation changes, and then re-evaluated with the same rubric. To reduce overfitting to the study songs, separate held-out songs should be included in regression tests. Functional coverage of all 15 supported instrument combinations will be verified independently of subjective performance quality.

**User acceptance test.** Key user stories for UAT will be chosen by the end of Iteration 3.

## 9. Scope Boundaries and Pending Decisions

| Confirmed for initial release                                                                                                                                                                                                                                                                                  | Still to decide / refine                                                                                                                                                                                                                                                                                                                                                                   |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Band songs only; 4/4 full-length MP3/WAV inputs; arbitrary 1–4 instrument selection; as-recorded transcription for selected instruments in the original; generated parts, labeled AI-generated, for selected instruments the original lacks; individual and ensemble scores; TAB for guitar/bass; audio preview; sign-up, sign-in, and sign-out; Library; PDF download; teams and per-song sharing with team members; per-user results. Planned, not mandatory: multi-song upload, per-song progress, browsing while processing, background processing, key change. | How to detect and reject songs that are not band songs (candidates: check the transcription for missing guitar/bass/drums or a high share of other instruments; check the energy share of the Demucs "other" stem); processing latency threshold; final upload-size limits; audio retention policy; preview implementation (server-rendered compressed audio versus Android MIDI synthesis); how users are informed when a 4/4 assumption is uncertain; study songs and lineups; whether invited members must accept before joining a team; whether the owner can stop sharing a song; whether to add survey-requested features outside the current scope (score editing, playback while reading the score). |
| Out of scope: re-arranging a song for a smaller lineup (instruments of the original that the band lacks are not redistributed to other parts); songs not played by band instruments; difficulty adjustment; source-separation backing tracks. Live and cover versions will be considered only if time remains. | Known limitations under investigation in Iteration 3: two guitars in one song can be transcribed as a single, unplayable part, and reliable separation of multiple guitars is treated as a limitation rather than a guaranteed feature; parts can switch between instruments mid-song (guitar/piano); some notes are classified as "other" instruments; some guitar parts need impractical hand movement; the timing stage currently assumes a single tempo for the whole song. |

Development context (not a user-facing requirement): the pipeline selected in Iteration 2 is audio → Demucs vocal removal → MuScriptor transcription → Beat This! beat and downbeat alignment → MIDI-GPT generation of missing parts → notation rendering via MuseScore. The earlier M2M arrangement approach was dropped because it altered the original riffs and fills. Model limitations and changes are recorded in the [Design Documentation](Design-Documentation) and [Testing Documentation](Testing-Documentation).
