# ROCKY — AI-Powered Band Arrangement

Team 03 · 영양실조 \| Version 0.1 \| October 9, 2026

## 1. Document Revision History

| Version | Date       | Major changes                                                                                                                                                     |
|---------|------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 0.1     | 2026-10-09 | Initial requirements reflecting the confirmed band-arrangement scope, full-song 4/4 support, account-based arrangement library, and planned musician evaluations. |

## 2. Project Abstract

ROCKY is an Android application that helps amateur bands perform songs whose original instrumentation does not match their available musicians. University band clubs often spend significant effort transcribing recordings or adapting parts by ear, particularly when the desired song has no usable score for their lineup. With ROCKY, a user uploads a full-length MP3 or WAV recording and selects any combination of one to four supported instruments: keyboard, guitar, bass, and drums. The system analyzes the recording and creates a new arrangement for the chosen lineup, providing an ensemble score and an individual score for every selected instrument. Guitar and bass players can also access tablature. Users can listen to an audio preview, download PDF scores, and revisit completed arrangements through a personal library. The initial release focuses on songs in 4/4 time, prioritizing practical rehearsal usefulness over unrestricted genre or meter coverage. ROCKY aims to make song choice less dependent on the availability of professional arrangements and more dependent on what bands actually want to play.

## 3. Customer

Primary customers are university band-club members and other amateur ensembles that perform with a subset of keyboard, guitar, bass, and drums. They need a complete, mutually compatible set of parts rather than isolated transcriptions. Secondary customers are individual amateur instrumentalists who want a performable version of a song for their instrument.

| Customer type              | Typical need                                                                                                            |
|----------------------------|-------------------------------------------------------------------------------------------------------------------------|
| Four-piece student band    | Convert a complex studio recording into keyboard, guitar, bass, and drum parts suitable for rehearsal.                  |
| Reduced-lineup band        | Rearrange a song for only two or three available instruments without leaving essential musical roles unassigned.        |
| Individual instrumentalist | Receive a playable part and notation appropriate for their instrument even when no corresponding original track exists. |

## 4. Competitive Landscape

ROCKY combines uploaded-audio analysis with arrangement for a user-selected instrumental lineup and delivery of playable notation. The table summarizes the primary product emphasis of the comparable services; ROCKY entries describe planned functionality, not released functionality.

| Capability                        | Moises          | Guitar2Tabs   | Songsterr             | ROCKY         |
|-----------------------------------|-----------------|---------------|-----------------------|---------------|
| Audio upload / analysis           | Yes             | Yes           | Limited / varies      | Yes           |
| Existing-part notation / TAB      | No full score   | Guitar / bass | TAB library           | Yes           |
| New arrangement for chosen lineup | No score output | No            | No                    | Yes (planned) |
| Individual + ensemble score       | No              | No            | Existing arrangements | Yes (planned) |
| Generated audio preview           | Audio tools     | Not core      | Playback              | Yes (planned) |

Unlike transcription-only tools, ROCKY aims to redistribute musical material across the selected instruments. Unlike audio-stem generation tools, its principal deliverable is rehearsal-ready notation rather than audio alone.

## 5. Functional Requirements

The following user stories describe the mandatory release scope. Every story has a testable Given–When–Then acceptance scenario. A generated score is not automatically guaranteed to be professionally arranged: musical suitability is assessed separately through musician testing.

### US-01 Upload a Full-Length Song

As a band member, I want to upload an MP3 or WAV recording, so that I can request a new arrangement from a song I want to perform.

> **AC-01-1:** Given I am signed in and have selected a decodable MP3 or WAV recording, when I confirm the upload, then the app creates an arrangement request and shows its status.
>
> **AC-01-2:** Given I select a corrupted or unsupported file, when I attempt to upload it, then the app explains the failure and permits another selection.

### US-02 Choose the Band Lineup

As a band member, I want to select any non-empty combination of keyboard, guitar, bass, and drums, so that the arrangement matches our available instruments.

> **AC-02-1:** Given an audio file is selected, when I choose between one and four distinct supported instruments and submit, then the request records exactly that instrument set.
>
> **AC-02-2:** Given no instrument is selected, when I attempt to continue, then the app prevents submission and requests at least one instrument.

### US-03 Generate the Arrangement

As a band member, I want to generate an arrangement for my selected lineup, so that we can perform a song without manually assigning every musical part.

> **AC-03-1:** Given a valid 4/4 recording and a supported instrument set have been submitted, when the arrangement job completes successfully, then the resulting arrangement contains a part for each selected instrument and excludes unselected instruments from its delivered lineup.
>
> **AC-03-2:** Given the server cannot complete the request, when the job fails, then the app displays a failure state rather than a misleading completed result.

### US-04 Read Individual and Ensemble Scores

As an instrumentalist, I want to switch between my instrument score and the complete ensemble score, so that I can practice my part and understand its role in the arrangement.

> **AC-04-1:** Given a completed arrangement is open, when I choose an available instrument tab, then its individual score is displayed.
>
> **AC-04-2:** Given a completed arrangement is open, when I select Full Score, then a combined score for all chosen instruments is displayed.

### US-05 View Guitar and Bass Tablature

As a guitarist or bassist, I want to view tablature for my generated part, so that I can rehearse in a familiar string-and-fret notation.

> **AC-05-1:** Given a completed arrangement includes guitar or bass, when I select its TAB view, then the app displays tablature for that part alongside or instead of standard notation.
>
> **AC-05-2:** Given an instrument other than guitar or bass is selected, when I inspect available score formats, then the app does not offer an unsupported TAB conversion.

### US-06 Listen to the Generated Arrangement

As a band member, I want to play an audio preview of the generated arrangement, so that I can hear the combined instrumental result before rehearsal.

> **AC-06-1:** Given a completed arrangement has a prepared preview, when I press Play, then the app plays the arranged instrumentation and offers pause or stop controls.
>
> **AC-06-2:** Given a preview is not yet available, when I open its playback area, then the app communicates its status without silently failing.

### US-07 Save and Reopen an Arrangement Project

As a registered user, I want to access previous arrangements in my Library, so that I do not need to rerun expensive inference for each rehearsal.

> **AC-07-1:** Given an arrangement completes while I am signed in, when I open my Library, then the completed arrangement project appears with its selected lineup and available scores.
>
> **AC-07-2:** Given a saved project exists, when I reopen it, then its previously generated outputs are displayed without automatically rerunning the arrangement pipeline.

### US-08 Retain an In-Progress Request

As a registered user, I want to leave and reopen the app while my arrangement is processing, so that my request and eventual result are not lost.

> **AC-08-1:** Given the server has accepted an arrangement job, when I close the Android app and later sign back in, then I can recover the job status and access its result after completion.

### US-09 Download PDF Scores

As a band member, I want to download individual and ensemble scores as PDFs, so that I can print or distribute rehearsal materials.

> **AC-09-1:** Given a completed arrangement is open, when I request the PDF for an individual or full score, then the app provides the selected PDF through the device download or save flow.

### US-10 Sign In to My Library

As a registered user, I want to sign in to my account, so that my saved arrangement projects remain associated with me.

> **AC-10-1:** Given valid account credentials are provided, when I sign in, then the app opens my account-linked Library.
>
> **AC-10-2:** Given authentication fails, when I try to sign in, then the app shows an error without revealing another user's arrangement projects.

## 6. Non-functional Requirements

Requirements below are testable where possible. Performance thresholds requiring measurements are intentionally pending calibration rather than being presented as established results.

| ID     | Category              | Requirement / verification                                                                                                                                            |
|--------|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| NFR-01 | Input scope           | Accept decodable MP3 and WAV audio; support full-length songs. Maximum file size and duration safety limits will be measured and documented.                          |
| NFR-02 | Meter                 | Initial supported music is 4/4. Unsupported or unprocessable meter must produce a clear limitation/error message rather than a claim of verified arrangement quality. |
| NFR-03 | Lineup fidelity       | For each of the 15 possible non-empty instrument combinations, functional tests shall verify delivered parts match the requested set.                                 |
| NFR-04 | Processing robustness | Accepted jobs persist server-side if the Android app closes; successful outputs can be recovered through the user account.                                            |
| NFR-05 | Performance           | Record median, 90th-percentile and failure rates for complete song processing; establish an end-to-end latency target after Iteration 2 profiling.                    |
| NFR-06 | Musical usability     | Scores must be evaluated for physical playability, rhythmic legibility, musical fit, and rehearsal readiness using a consistent musician evaluation protocol.         |
| NFR-07 | Output integrity      | Generated PDF documents must open and contain parts for the intended instrument(s); previews must correspond to the saved arrangement.                                |
| NFR-08 | Access control        | Only authorized account holders may retrieve private saved arrangement projects; uploaded content is handled according to a stated retention/deletion policy.         |
| NFR-09 | Device compatibility  | Core workflows shall be tested on the team’s Galaxy S22 and Galaxy S23 devices.                                                                                       |
| NFR-10 | Resource reuse        | Opening a saved arrangement does not trigger new AI inference; repeat-request caching, if provided, must distinguish source audio and lineup settings.                |

## 7. User Interface Requirements

The Android UI must make the path from upload to generated scores clear. Screens and transitions must specify both valid user actions and recoverable failures. The wireframe below is a low-fidelity functional specification and may be refined after app-based testing.

[[/Users/soobin/Library/Mobile\ Documents/com\~apple\~CloudDocs/School\ study/2026-2/소개원실/project/swpp-2026-project-team-03/swpp-2026-project-team-03.wiki/ROCKY_GitHub_Wiki_Ready/images/ROCKY-wireframe.png|ROCKY interface flow and failure-handling wireframe]]

### 7.1 Screen Specifications

| Screen             | Key actions                                                             | Validation / failure handling                                  |
|--------------------|-------------------------------------------------------------------------|----------------------------------------------------------------|
| Account / Library  | Sign in; list projects; reopen completed or running jobs.               | Authentication errors; permission checks; empty Library state. |
| Upload             | Select MP3/WAV; confirm upload.                                         | Invalid, oversized, or undecodable file; retry.                |
| Lineup selection   | Toggle one to four supported instruments; submit request.               | Block empty selection; clearly display chosen configuration.   |
| Processing         | View queued/running/completed/failed states; leave app safely.          | Failure status and retry; restore job after relaunch.          |
| Arrangement viewer | Choose instrument/full score; TAB where available; preview; PDF export. | Indicate unavailable preview/format; failed export feedback.   |

## 8. Validation and Planned Formative User Study

Before full app integration, the team will evaluate generated audio and notation directly with eight recruited instrumentalists (two each for keyboard, guitar, bass, and drums). The initial plan is to test two band songs: Song A as a four-instrument arrangement assessed by all eight musicians, and Song B in two different two-instrument arrangements assessed by the relevant players. Song selection and pairing remain to be finalized. These sessions are formative score evaluations, not substitutes for later app-based UAT.

Participants will listen to the source audio, read their assigned score, attempt selected passages on their actual instruments, and rate technical playability, rhythmic accuracy, musical fit, notation readability, and rehearsal readiness on five-point scales. Researchers will log the measure numbers, severity, and causes of problematic passages, along with whether changes are necessary before rehearsal and estimated correction time. Interviews will ask about recent real-world song preparation, missing or mismatched scores, decisions to reject an arrangement, and desired app features.

Findings will be grouped by instrument and failure type, used to prioritize one or more pipeline/notation changes, and then re-evaluated with the same rubric. To reduce overfitting to the study songs, separate held-out songs should be included in regression tests. Functional coverage of all 15 supported instrument combinations will be verified independently of subjective performance quality.

## 9. Scope Boundaries and Pending Decisions

| Confirmed for initial release                                                                                                                                                                | Still to decide / refine                                                                                                                                                                                             |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 4/4 full-length MP3/WAV inputs; arbitrary 1–4 instrument selection; arranged individual and ensemble scores; TAB for guitar/bass; audio preview; login; project-based Library; PDF download. | Preview implementation (server-rendered compressed audio versus Android MIDI synthesis); final upload-size limits; processing latency threshold; audio retention policy; Song B pairing and user-testing selections. |
| Difficulty adjustment is excluded. Source-separation backing tracks are not part of the mandatory scope.                                                                                     | How users are informed when a 4/4 assumption is uncertain; further limits on genre or instrumentation complexity based on test outcomes.                                                                             |

Development context (not a user-facing requirement): the prototype pipeline currently under investigation is audio → MuScriptor transcription and Beat This! beat/downbeat estimation → rhythm-aware MIDI reconstruction → M2M arrangement using REMI-z representation → notation rendering via MuseScore. Model limitations and changes will be recorded in design and testing documentation.
