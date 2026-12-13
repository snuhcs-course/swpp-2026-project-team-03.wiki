# ROCKY — AI-Powered Band Scores

Team 03 · 영양실조 \| Version 1.0 (final) \| December 12, 2026

**At a glance**
- **Scope:** 16 user stories in the release (US-09 and US-14 were removed), 4 planned improvements, 10 non-functional requirements.
- **Status:** all 16 stories and all 4 improvements are implemented in the merged source; US-08 does not keep in-progress songs after signing out (5.1).
- **Validation:** T1–T6 passed; musicians rated every round 2 part 4.5–5; UAT cycle 2 accepted 42 of 44 steps; alpha 19 of 20 scenarios unaided; beta: all 22 songs completed, but 8 of 12 users obtained a score, so the release decision is Conditional Go (Section 8).

## 1. Document Revision History

**Current version: 1.0 (final, 2026-12-12).** Six versions since 2026-10-09.

<details>
<summary>Revision history (v0.1–v1.0)</summary>

| Version | Date | Major changes |
|---|---|---|
| 0.1 | 2026-10-09 | Initial requirements reflecting the confirmed band-arrangement scope, full-song 4/4 support, account-based arrangement library, and planned musician evaluations. |
| 0.2 | 2026-10-23 | Narrowed the scope from re-arranging any song for any lineup to band songs only: parts in the original are transcribed as recorded, and only selected instruments absent from the original are generated. Rewrote US-03 and NFR-02 accordingly; added US-11 (sign-up and sign-out), US-12 (form a team), US-13 (share a song with my team), labeling of AI-generated parts, and NFR-10 (per-user results, except songs shared with the owner's team); reordered US-01/US-02 so the lineup is chosen before upload, as in the app; added a survey-findings section (48 respondents) mapped to requirements; added Iteration 2 implementation status and planned improvements (multi-song upload, per-song progress, browsing while processing, background processing, key change); updated the wireframe, scope boundaries, and validation plan. Removed the 4/4-only input restriction, which came from the dropped arrangement model. |
| 0.3 | 2026-11-06 | Connected the requirements to the working app, server, and final pipeline. Added US-14 (enter the original lineup) and US-15 (track progress while using the app, from PL-02 and PL-03). Added one or two guitars to US-01 and two-guitar handling to US-03. Rewrote US-07 and US-10 for server-side accounts and results; rewrote US-09 to cover sharing and saving PDF and MIDI files; replaced team member lookup with invite codes in US-12 and made one shared library per band the target of US-13. Fixed the input to MP3 and WAV, replaced the band-song restriction with a notice on the upload screen, set the latency target, redefined lineup fidelity for guitar counts, and revised the access-control and device requirements. Added PL-07 (cancel removes queued GPU work) and removed PL-01 (multi-song upload) and PL-05 (key change). Added live and cover versions to the scope, and moved key change, lyric alignment, and score editing out of scope. Redrew the wireframe with transition arrows and failure handling, and updated the evaluation set, musician evaluation, and scope. Selected seven user stories for UAT and linked them to the requirements. |
| 0.4 | 2026-11-20 | Applied the results of the written musician evaluation (12 answers on three songs) and the in-class UAT (November 16). Removed the original-lineup input: ROCKY now decides from the recording which parts are transcribed and which are generated, and US-14 (enter the original lineup) and the regenerate-with-another-guitar-count option were dropped. Added a personal practice mode (US-16) next to band mode, score ratings (US-17), and key change (PL-05, now implemented). Removed exporting and saving score files to the phone (US-09). Added terms agreement and onboarding slides to US-11 and removed the email verification code and the instrument question from sign-up; members now choose one or more instruments when they create or join a band, band roles were removed, and a band has at most eight members. Completed results are now saved to the Library automatically. Server failures are reported and removed from the progress list; retry is offered for connection problems. When no guitar is found in the original and two guitars are requested, one guitar is generated with a notice. Inputs now also include FLAC and OGG, and recordings that are too short, nearly silent, or have almost no band-instrument sound are rejected. Moved the server-side account and band database and server-side cancellation to implemented; the personal Library is still kept on the phone. Added the musician-evaluation results and the changes made in response (Section 8.2), the UAT results (Section 8.3), updated the UAT wording with the reasons for each change, and replaced the wireframe with numbered screens of the current app and a description of the transitions and failure handling. |
| 0.5 | 2026-12-04 | Applied the results of the second UAT cycle (November 23), the alpha test (November 30), and the Iteration 5 AI evaluations, and prepared the requirements for the beta week (December 7–11). The app now reaches the server over a public HTTPS address without USB or a laptop, so this limitation was removed. The Library and the profile settings now follow the account to another phone (AC-07-3 met), and an account can be signed in on one phone at a time (AC-10-3). Sign-up again requires an email verification code (removed in v0.4, restored because accounts could be made with addresses that do not exist), and password reset (AC-10-4) and account deletion (AC-11-6) were added; the terms of use (version 3) now list the usage and error records collected during the beta. Added US-18 (report a problem from the app). Added the two-page view on wide and foldable screens and page jumping (AC-04-6, AC-04-7), the mid-song meter-change notice (AC-04-8), tapping a bar to play from there (AC-06-5), and the 24-hour limit on playback audio (AC-06-6). A lost connection now cancels the song at once instead of offering a retry (AC-15-4), and per-song Library actions moved to each song's ⋮ menu (AC-13-5). PL-08 (chord symbols) moved from planned to implemented. Updated NFR-03, NFR-04, NFR-05, NFR-07, and NFR-08. Section 5.1 reports the status of the merged source on `app/my-band` and `ml/unified-pipeline`. Added the UAT cycle 2 and alpha results with the changes made for each finding (Sections 8.3, 8.4), the Iteration 5 AI evaluations (Section 8.1), and the status of the second written interview round (Section 8.2). Updated the scope: live-audio preprocessing was evaluated and not adopted, and PDF export stays out of scope. |
| 1.0 | 2026-12-12 | Final version after the beta week (December 7–11), aligned with the Release Readiness Report and the final poster, reflecting the source merged after v0.5 and the One Store release v1.11 used in the beta. Songs now survive leaving the app: a song keeps running while the app is in the background or has been closed, and the server saves a finished song to the uploader's Library (AC-08-1, AC-15-4, NFR-03, PR #93); the same PR fixed random sign-outs under load. The first-run terms screen was removed: the terms are accepted with the required boxes on the sign-up form, usage and crash records start only after that consent, and the onboarding slides open after the first sign-in (AC-11-4, AC-11-5, NFR-07, PR #107). The score caution became a one-time pop-up (AC-04-8, PR #97). Updated Section 5.1 with the fixes merged from December 5 to 8 (playback matching the opened score and bar-tap seeking, band-score chord names and clefs, sparser generated piano, text layout, a shared-score fix, daily database backups), and NFR-08 with a fixed text scale; replaced Figure 1 with screens of the v1.11 app and aligned Section 7 with PRs #93, #97, and #107. Corrected the first-round score of the Sweet Child O' Mine guitar in Section 8.2 from 4.5 to 4, and added the second round of the written interviews (mean 3.5 → 4.7 on six parts, Section 8.2), the RWC-P evaluation of the final pipeline (Section 8.1), and the beta results (Section 8.5). |

</details>

## 2. Project Abstract

ROCKY is an Android application that turns a recording of a band song into rehearsal-ready scores. University band clubs often spend hours transcribing parts by ear, and a member whose instrument is not in the original song usually sits out. In band mode, a user selects the band's lineup of keyboard, one or two guitars, bass, and drums and uploads a full-length recording. ROCKY decides from the recording which instruments the original uses, transcribes each selected instrument that appears in the original as recorded, and generates a fitting part, marked as AI-generated, for each selected instrument the original lacks. When guitar counts differ, it compresses two guitars into one playable part or generates a second guitar. In personal mode, a player picks one instrument and receives only that score. Users receive scores with tablature for guitar and bass, a two-hand keyboard score, and chord names above the bars, follow processing while using the app, listen to synthesized audio while the score follows the playback, tap a bar to play from there, change the key, rate a result, find every completed result in their Library on any phone they sign in to, share results with their band, and report problems from the app.

## 3. Customer

Primary customers are university band-club members who play songs written for keyboard, guitar, bass, and drums, and who need scores that match the original recording. The key use case is a band with a member whose instrument does not appear in the original song: that member needs a new part that fits the song, while the other members need their parts transcribed as recorded. Secondary customers are individual amateur instrumentalists who practice alone and want an as-recorded score for their own instrument.

| Customer type | Typical need |
|---|---|
| Band with an instrument the song lacks | Get as-recorded parts for the instruments in the original and a new part for the extra member (e.g., a keyboardist). |
| Band with the same lineup as the original | Get as-recorded scores for every member without transcribing by ear. |
| Band whose guitar count differs from the original | Get one playable guitar part from two original guitars, or a generated second guitar part when the original has one guitar. |
| Band missing an instrument of the song | Get as-recorded scores for the instruments the band does have. ROCKY does not re-arrange the missing part onto other instruments. |
| Individual instrumentalist | Use personal mode to get the score of one instrument, with TAB for guitar and bass, and listen to that part. |

### 3.1 Requirements Survey

In October 2026 the team surveyed 48 band-club members (guitar 22, drums 11, keyboard 7, bass 7, vocals 1). Instrument-specific questions were answered only by players of that instrument. The table links each finding to the requirement it supports; findings that point outside the current scope are listed too, so the scope decisions are visible. The written musician evaluation of the pipeline's scores is reported in Section 8.2.

| Finding | Respondents | Reflected in |
|---|---|---|
| Play rock or band music | 48 / 48 | Band-song focus (NFR-01, Section 9) |
| At least 60% of songs played in the past year were originally performed by band instruments | 38 / 48 | Band-song focus (NFR-01) |
| When the original lacks an instrument the team has, that member sits the song out or the team gives up the song | 37 / 48 | Generated parts for missing instruments (US-03) |
| Gave up a song because a score existed but not for our lineup (e.g., no piano score) | 16 / 48 | US-03 |
| Would use an app that gives each part of a band song exactly as recorded (4–5 / 5) | 42 / 48 | As-recorded transcription (US-03) |
| Would use an app that keeps the original parts and adds only our missing instruments (4–5 / 5) | 28 / 48 | US-03 |
| Riffs, solos, and drum fills must stay as in the original (mean, 1–5) | 3.88 | Transcribe existing parts instead of re-arranging (US-03, Section 9) |
| Expect an AI score to be "almost perfect" before using it (others: 80% correct and fix a little 14, only chords and rhythm 4) | 30 / 48 | Accuracy evaluation (NFR-05, Section 8) |
| After getting a score, still have to fix wrong parts by hand | 24 / 48 | NFR-05; score editing is out of scope (Section 9) |
| Spend more than one hour preparing one song's part | 24 / 48 | Customer need (Section 3) |
| Prepare parts from paid score sites 35, YouTube covers 32, by ear 26 (multiple choice) | — | Competitive landscape (Section 4) |
| Guitarists who prefer TAB or TAB with standard notation | 20 / 22 | TAB for guitar (US-05) |
| Bassists who prefer TAB or both | 7 / 7 | TAB for bass (US-05) |
| Keyboardists who prefer a two-hand (grand-staff) score | 6 / 7 | Musician evaluation of notation readability (Section 8) |
| Drummers who need fills in the score (exact fills 7, basic pattern with main fills 4) | 11 / 11 | NFR-05, Section 8 |
| Guitarists who say a score split into rhythm and lead parts is necessary when there are two guitars (4–5 / 5) | 16 / 22 | Two-guitar handling (US-01, US-03) |
| Would wait 10 minutes or more for a result (5 minutes or less: 5) | 31 / 48 | Latency target (NFR-04) |
| Single feature respondents would pick (Q17): live/cover version 18, as recorded 13, re-arrange non-band songs 12, as recorded plus missing parts 5 | — | Core scope stays as recorded plus missing parts (US-03); live and cover versions are accepted as input (Section 9) |
| Original part missing from our team happens often (4–5 / 5); usually another instrument covers it (37) or the part is dropped (22) | 26 / 48 | Out of scope: re-arranging for a smaller lineup (Section 9) |
| Gave up a song because the original was not a band song | 20 / 48 | Songs played only by our instruments (e.g., piano or guitar solo) are processed; recordings with almost no band-instrument sound are rejected (NFR-01) |
| Most wanted extra features: backing track without my instrument 30, key change 27, score editing 24, playback while reading the score 22, sharing with members 16, difficulty adjustment 12 | — | Key change: PL-05. Sharing with members: US-12, US-13. Playback while reading the score: US-06. Score editing, backing tracks, and difficulty adjustment are out of scope (Section 9) |

## 4. Competitive Landscape

ROCKY combines uploaded-audio analysis with as-recorded transcription of every band part and generation of parts the original lacks, delivered as playable notation. The table summarizes the primary product emphasis of the comparable services; ROCKY entries describe functionality in the Iteration 5 app.

| Capability | Moises | Guitar2Tabs | Songsterr | ROCKY |
|---|---|---|---|---|
| Analyze an uploaded recording | O | O | △ | O |
| Notation or TAB for recorded parts | X | O (guitar, bass) | O (library songs) | O |
| New part for an instrument the song lacks | X | X | X | O |
| Individual and full-band scores | X | X | △ (library songs) | O |
| Audio playback of the result | O | X | O | O |

O: supported. X: not supported. △: limited. Moises can separate recorded parts and work with audio, but it does not deliver a score for each band member.

Unlike transcription-only tools, ROCKY also writes new parts for instruments the original song does not use, so every member of the band has something to play. Unlike audio-stem generation tools, its principal deliverable is rehearsal-ready notation rather than audio alone.

## 5. Functional Requirements

The following user stories describe the mandatory release scope. Every story has a testable Given–When–Then acceptance scenario. Acceptance criteria check that the right parts are delivered in the right form; transcription accuracy and the musical quality of generated parts are assessed separately (Section 8). Section 5.1 reports what the Iteration 5 app and server implement.

### US-01 Choose the Practice Mode and Lineup

As a band member, I want to choose band mode and select any non-empty combination of keyboard, one or two guitars, bass, and drums, so that the scores match our available instruments.

> **AC-01-1:** Given I start a new request, when I choose band mode, select at least one supported instrument, with one or two guitars if guitar is selected, and continue, then the request records exactly that lineup and the app moves to song upload.
>
> **AC-01-2:** Given no instrument is selected, when I attempt to continue, then the app prevents it and requests at least one instrument.
>
> **AC-01-3:** Given I start a new request, when I open the home screen, then I can choose between personal mode (one instrument, US-16) and band mode.

### US-02 Upload a Full-Length Song

As a band member, I want to upload a recording of a band song, so that I can get scores for a song I want to perform.

> **AC-02-1:** Given I am signed in, have chosen a lineup, and have selected a decodable MP3, WAV, FLAC, or OGG recording, when I confirm the song and press Start, then the app uploads the recording, creates a score request for that lineup, and shows its status.
>
> **AC-02-2:** Given I select a corrupted, non-audio, or unsupported file, or a recording of 30 seconds or less, when I attempt to upload it, then the app explains the reason before uploading and permits another selection.
>
> **AC-02-3:** Given I am on the upload screen, when I choose a song, then the app shows a notice that songs not played by band instruments may give poor results.
>
> **AC-02-4:** Given I have chosen a song, when I edit its title, then the app accepts a title in any language of up to 60 characters and shows the result under that title.
>
> **AC-02-5:** Given the recording is nearly silent or has almost no band-instrument sound, when processing starts, then ROCKY rejects it with the reason and does not offer a retry.

### US-03 Get Transcribed and Generated Parts

As a band member, I want ROCKY to transcribe the parts that are in the original song and generate parts for our instruments that the original lacks, so that every member of our band can play the song without transcribing by ear.

> **AC-03-1:** Given a band song and a supported lineup have been submitted, when the job completes successfully, then every selected instrument that ROCKY found in the original is delivered as a part transcribed from the recording.
>
> **AC-03-2:** Given ROCKY did not find a selected instrument in the original, when the job completes successfully, then a newly generated part is delivered for that instrument and is labeled as AI-generated.
>
> **AC-03-3:** Given the original contains an instrument that I did not select, when the job completes successfully, then no part for that instrument is delivered and the other delivered parts are not re-arranged to cover it.
>
> **AC-03-4:** Given the server cannot complete the request, when the job fails, then the app shows the failure reason in a pop-up and removes the song from the progress list, so that I can start a new request; it never shows a misleading completed result. A lost connection between the app and the server cancels the song instead (AC-15-4).
>
> **AC-03-5:** Given ROCKY found two guitars in the original and my lineup has two guitars, when the job completes successfully, then the guitars are delivered as two separated parts, Guitar 1 and Guitar 2, each with its own score.
>
> **AC-03-6:** Given ROCKY found one guitar in the original and my lineup has two guitars, when the job completes successfully, then the original guitar is delivered as a transcribed part and the second guitar is delivered as a generated part labeled as AI-generated.
>
> **AC-03-7:** Given ROCKY found two guitars in the original and my lineup has one guitar, when the job completes successfully, then the guitars are delivered as one part that one player can perform.
>
> **AC-03-8:** Given ROCKY found no guitar in the original and my lineup has two guitars, when the job is processed, then one guitar part is generated and labeled as AI-generated, and the result screen explains that only one guitar part was made because the original has no guitar.

### US-04 Read Individual and Ensemble Scores

As an instrumentalist, I want to switch between my instrument score and the complete ensemble score, so that I can practice my part and understand its role in the band.

> **AC-04-1:** Given a completed result is open, when I choose an available instrument, then its individual score is displayed.
>
> **AC-04-2:** Given a completed band-mode result is open, when I select the full band, then a combined score for all chosen instruments is displayed.
>
> **AC-04-3:** Given a score is displayed, when I swipe left or right, then I move to the previous or next page and can reach every page of that score.
>
> **AC-04-4:** Given a completed result is open, when the score screen appears, then the instrument choices are at the top in a fixed grid, with instruments that have no part greyed out, the score is in the middle, and the playback controls are at the bottom; all instrument choices are visible without scrolling.
>
> **AC-04-5:** Given I open a result for the first time after installing the app, when the score screen appears, then a five-page guide explains the instrument choices, the AI-generated mark, and the other controls; I can skip it or choose not to see it again, and reopen it later from the ⋮ menu.
>
> **AC-04-6:** Given the screen is wide (the inner screen of a foldable phone or a tablet), when a score is displayed, then two pages are shown side by side, and I can switch between one page and two pages; when I fold or unfold the phone, the app stays on the same screen, part, page, and playback state.
>
> **AC-04-7:** Given a long score is displayed, when I tap the page number, then I can jump to a page; when I press and slide, the pages flip quickly.
>
> **AC-04-8 (changed in v1.0):** Given I open a score screen for the first time after installing the app, when the score screen appears, then a pop-up says that scores can be inaccurate for songs not played by band instruments and for songs whose time signature changes mid-song; it does not appear again for later songs.

### US-05 View Guitar and Bass Tablature

As a guitarist or bassist, I want to view tablature for my part, so that I can rehearse in a familiar string-and-fret notation.

> **AC-05-1:** Given a completed result includes guitar or bass, when I open that part's score, then the score includes tablature for that part.
>
> **AC-05-2:** Given an instrument other than guitar or bass is selected, when I inspect its score, then the app does not offer an unsupported TAB conversion.

### US-06 Listen to the Result

As a band member, I want to play synthesized audio of the delivered parts while reading the score, so that I can hear the result before rehearsal.

> **AC-06-1:** Given a completed result has prepared audio, when I press Play, then the app plays the full band or selected instrument and offers a stop or pause control.
>
> **AC-06-2:** Given audio is not yet available, when I open its playback area, then the app communicates its status without silently failing.
>
> **AC-06-3:** Given audio is playing, when I switch between the full band and an instrument, then playback continues from the same position and the score follows the playback position bar by bar.
>
> **AC-06-4:** Given a personal-mode result is open, when I press Play, then the app plays the synthesized audio of the chosen instrument only, not the original recording.
>
> **AC-06-5 (new in v0.5):** Given a score whose bar positions are known exactly and whose audio is available, when I tap a bar, then playback moves to the start of that bar and keeps its playing or paused state. When the bar positions are only approximate, a tap does not move playback.
>
> **AC-06-6 (new in v0.5):** Given a result was completed more than 24 hours ago, when I open it, then the playback controls are hidden and the scores remain available; the first time I open a playable result, a tip explains this limit.

### US-07 Find and Reopen a Result

As a registered user, I want every completed result to be kept in my Library, so that I do not lose it and do not need to rerun expensive inference for each rehearsal.

> **AC-07-1:** Given a song I submitted completes while I am signed in, when I open the Library, then the result appears there with its lineup and available scores without a separate save step, and the progress tab marks the song as completed.
>
> **AC-07-2:** Given a result is in my Library, when I reopen it, then its previously generated outputs are displayed without automatically rerunning the pipeline.
>
> **AC-07-3:** Given a result is in my Library, when I sign out and sign back in with the same account, including on another device, then the same result opens from my Library.
>
> **AC-07-4:** Given a result is in my Library, when I rename or delete it, including on another phone signed in to the same account, then the Library shows the new title or no longer lists it. A change made without a connection is sent when the server can be reached again.

### US-08 Retain an In-Progress Request

As a registered user, I want to leave and reopen the app while my request is processing, so that my request and eventual result are not lost.

> **AC-08-1:** Given the server has accepted a job, when I leave the Android app while it stays in the background and later return to it, then I can see the job status and access its result after completion.
>
> **AC-08-2 (new in v1.0):** Given the server has accepted a job, when the app is closed (swiped away from recent apps or ended by the system) before the song completes, then the server finishes the song and saves it to my Library once, and it appears in the Library the next time I open the app. If I delete it, it is not saved again.

*Scope: "leave" means the app is no longer on screen, whether it stays in the background (for example, the home button or switching apps) or is closed. A closed app cannot show a notification when the song completes. If I sign out while a song is still processing, the app warns me first that the song in progress will stop and disappear, while completed results stay in the Library.*

### US-09 Export and Save Scores (removed in v0.4)

Removed from the release scope by a team decision on November 13. Results are opened only inside the app, through the Library (US-07) and the band's shared library (US-13). Exporting files is listed as out of scope in Section 9.

### US-10 Sign In to My Library

As a registered user, I want to sign in to my account, so that my results remain associated with me.

> **AC-10-1:** Given valid account credentials are provided, when I sign in, then the app opens with my account and my account-linked Library is available.
>
> **AC-10-2:** Given authentication fails, when I try to sign in, then the app shows an error without revealing another user's results.
>
> **AC-10-3 (new in v0.5):** Given my account is signed in on another phone, when I try to sign in on this phone, then the app asks me to sign out on the other phone first and does not sign me in. Signing in again on the same phone (for example, after reinstalling) is allowed, and a phone that has not used the server for 14 days does not block a new sign-in.
>
> **AC-10-4 (new in v0.5):** Given I forgot my password, when I choose "Forgot your password?", enter my email and the code sent to it, and set a new password, then I can sign in with the new password and every phone signed in to the account is signed out. The answer does not reveal whether an email is registered.
>
> **AC-10-5 (new in v0.5):** Given I change my profile photo, nickname, instruments, dark mode, or language on one phone, when I use the app on another phone signed in to the same account, then the same settings are shown.

### US-11 Create an Account and Sign Out

As a new user, I want to create an account with a nickname, to sign out when I am done, and to delete my account when I stop using ROCKY, so that my results are kept under my own account and my data does not stay behind.

> **AC-11-1:** Given I enter a valid email, verify it with the six-digit code sent to it, and enter a password, password confirmation, and nickname, and agree to the required terms, when I submit the sign-up form, then my account is created and I am signed in.
>
> **AC-11-2:** Given the email or nickname is already registered, a field is invalid, or the email is not verified, when I submit the sign-up form, then the app shows an error on that field and does not create an account. A wrong or expired code (valid for 10 minutes) can be requested again after 60 seconds.
>
> **AC-11-3:** Given I am signed in, when I sign out, then the app returns to the sign-in screen and my Library is not accessible until I sign in again.
>
> **AC-11-4 (changed in v1.0):** Given I open the app for the first time, when it starts, then it shows the sign-in screen without a separate terms screen; the terms of use and the privacy notice are accepted with the required boxes on the sign-up form (age 14 or older, terms of use, and privacy notice), and they list the data collected, including usage and error records, and which data is sent outside ROCKY. Usage and crash records are not collected on a phone until I have signed up or signed in there.
>
> **AC-11-5 (changed in v1.0):** Given I sign in for the first time on a phone, when the home screen appears, then the onboarding slides are shown; I can page through them, skip them, or choose not to see them again, and I can reopen them later from the home screen.
>
> **AC-11-6 (new in v0.5):** Given I am signed in, when I choose "Delete account" in My Info, read what will be deleted and what stays, and confirm with my password, then my account, sessions, Library songs and their files, profile photo, and songs in progress are deleted and the app returns to the sign-in screen. Scores I shared stay in the band, band ownership passes to the earliest remaining member, and I can sign up again with the same email.

### US-12 Form a Band

As a band member, I want to create a band and let my bandmates join with an invite code, so that I can share scores with the people I rehearse with.

> **AC-12-1:** Given I am signed in, when I create a band and choose the instruments I play in it, then the app creates a six-character invite code that I can copy and send.
>
> **AC-12-2:** Given I have a valid invite code and the band has fewer than eight members, when I enter it and choose one or more instruments I play in that band, then I join that band and appear in its member list with those instruments and my profile photo.
>
> **AC-12-5:** Given I chose my instruments in a band, when I open a song shared with that band, then one of my instruments that the song contains is selected first and I can change it.
>
> **AC-12-3:** Given the invite code is invalid, when I try to join, then the app shows an error and I do not join a band.
>
> **AC-12-4:** Given the band already has eight members, when I enter its invite code, then the app explains that the band is full and I do not join it.

### US-13 Share a Song with My Band

As a band member, I want to share selected results with my band's shared library, so that every member can open the same scores on their own device without processing the song again.

> **AC-13-1:** Given a completed band-mode result is in my Library and I belong to a band, when I share it with that band, then every member sees it in the band's shared library on their own device and can view its scores and play its audio.
>
> **AC-13-2:** Given I have not shared a song, when a band member opens the band's shared library, then that song does not appear.
>
> **AC-13-3:** Given I do not belong to a band, when I open the share option for a song, then the app asks me to create or join a band first.
>
> **AC-13-4:** Given a result was made in personal mode, when I try to share it with a band, then the app does not allow it.
>
> **AC-13-5:** Given I am in the Library, when I select one or more songs, then I can share them with my band or delete them; the ⋮ menu of each song offers Rename, Delete (with a confirmation), and Share with band (greyed out for personal-mode results).

### US-14 Enter the Original Lineup (removed in v0.4)

Removed by a team decision on November 13. In the heuristic evaluation, the original-lineup screen looked the same as the band-lineup screen and made users recall the original instruments. ROCKY now decides from the recording which instruments the original uses (US-03). The option that replaced it, regenerating a result with a different original guitar count, was also removed on November 18: in the UAT, having to choose the same file again was confusing, and the team decided to rely on the detection and treat wrong guitar counts as a limitation of the model (Section 9).

### US-15 Track Progress While Using the App

As a band member, I want to see each song's progress while I use other screens, so that I know when each result will be ready and can continue using the app.

> **AC-15-1:** Given a song is processing, when I open the progress tab, then the song is listed with its current stage, percentage, and time left, and the percentage keeps rising while I am on other tabs.
>
> **AC-15-2:** Given a song is processing, when I move to another tab, then processing continues and I can use that tab.
>
> **AC-15-3:** Given a song is waiting for the GPU or for another song, when I open the progress tab, then the app shows "waiting" and the number of songs ahead of it.
>
> **AC-15-4 (changed in v1.0):** Given a song is processing and the app is on screen, when the phone loses its connection, then the app cancels the song and tells me to make it again from Home; it does not keep showing rising progress. Failed requests while the app is not on screen do not cancel the song, because Android limits the network of apps in the background; a real loss is detected when I return. The server stops the song's GPU work when the app cancels it; a song from an older app version that no app has asked about for 30 minutes is also stopped.
>
> **AC-15-5:** Given the app is not on screen, when a song completes or fails, then the app shows a notification.

### US-16 Practice One Instrument (new in v0.4)

As an individual player, I want to pick only my instrument and receive that score, so that I can practice alone without a band lineup.

> **AC-16-1:** Given I choose personal mode, when I select an instrument, then only one instrument type can be selected (guitar with one or two guitars), and selecting another instrument replaces the previous choice.
>
> **AC-16-2:** Given a personal-mode job completes successfully, when I open the result, then only the chosen instrument's score is shown, without a full-band view or instrument choices (except Guitar 1 and Guitar 2 when I chose two guitars), and the result is named "{song title}_{instrument}".
>
> **AC-16-3:** Given ROCKY did not find the chosen instrument in the original, when the job completes successfully, then the delivered part is generated and labeled as AI-generated.
>
> **AC-16-4:** Given I want to choose two or more instrument types, when I am in personal mode, then the app directs me to band mode.

### US-17 Rate a Result (new in v0.4)

As a user, I want to rate a result after reading it, so that the team learns which results are useful.

> **AC-17-1:** Given a completed result is open, when I swipe past the last page of the score, then a rating page with 1–5 stars appears.
>
> **AC-17-2:** Given I chose a rating, when I submit it, optionally with a comment, then the rating is saved on the server and the rating page no longer appears for that result; until I submit, I can change it.

### US-18 Report a Problem (new in v0.5)

As a user, I want to report a problem from inside the app, so that the team can fix it without me having to find another channel.

> **AC-18-1:** Given I am on a score screen or in My Info, when I choose "Report a problem", describe what happened (required), and optionally what I was doing and a contact, and send it, then the report is saved on the server with the app version, phone model, and Android version, and the dialog closes with a confirmation. A report sent from a score screen also carries that song's job number.
>
> **AC-18-2:** Given the report cannot be sent, when I press Send, then the dialog stays open with my text so that I can send it again.
>
> **AC-18-3:** Given I want to rate a score rather than report a problem, when I open the dialog, then it points me to the rating page after the last score page (US-17).

### 5.1 Iteration 5 Implementation Status

**All 16 stories in the release scope are implemented** (US-08 without keeping in-progress songs after signing out); US-09 and US-14 were removed.

The Iteration 5 Android app ([`app/my-band`](https://github.com/snuhcs-course/swpp-2026-project-team-03/tree/app/my-band)) is distributed through One Store (review passed on November 25). It reaches the ROCKY server on the gpu22 workspace over the public address `https://team3.swpp-2026-b.snu.ac.kr`, through a tunnel Pod inside the cluster, so neither USB nor a laptop is needed any more (PRs #28, #38, #49, #60). The server processes up to four songs at a time (PR #50). Accounts, bands, shared songs, ratings, the Library list, profile settings, and problem reports are stored in the server database; downloaded result files are cached on each phone.

The status below is that of the merged source on `app/my-band` (30eb681) and `ml/unified-pipeline` as of December 11. The beta used One Store release v1.11 (built from 147f06b, PR #107), the server from `app/my-band` (d196b3d from December 5, then 30eb681 with PR #111 from December 8), and the pipeline at `ml/unified-pipeline` 354f26c (PR #110, deployed December 6 and unchanged during the beta week). The database is backed up every day at 04:00 with 14 days kept (PR #99). App changes reach testers through a One Store update.

| Story | Status in Iteration 5 |
|---|---|
| US-01 | Implemented. |
| US-02 | Implemented, including the checks in the app before uploading (corrupted, non-audio, and 30-second-or-shorter files). |
| US-03 | Implemented, including one generated guitar with a notice when the original has none (AC-03-8, PR #29). New jobs choose the original guitar count with one model (four-score ExtraTrees, PRs #75, #76); the alpha test compared three models (Section 8.1). After v0.5: generated piano notes outside the song's harmony are removed (PR #102), and AI-generated parts rest in bars where at most one transcribed instrument plays (PR #110). |
| US-04 | Implemented. New in Iteration 5: two pages on wide and foldable screens with state kept on folding (AC-04-6, PR #52), page jump and fast flipping (AC-04-7, PR #47), and the meter-change notice (AC-04-8, PR #57). The keyboard is written as one two-hand grand staff (PRs #56, #74); the full-band and drum scores show fewer rests (PR #82). After v0.5: the score caution became a one-time pop-up (AC-04-8, PR #97); in the full-band score, chord names stay on the top staff with fewer crowded names (PRs #94, #96) and each guitar and bass staff has one clef (PR #100). |
| US-05 | Implemented in guitar and bass PDF scores, with chord names above the bars (PL-08) and lead double-stops (PR #64). There is no separate TAB screen. |
| US-06 | Implemented, including bar-by-bar score following in band and personal mode (PRs #33, #34) and the 24-hour audio limit (AC-06-6, PR #54). Tap a bar to play from there (AC-06-5, PR #77). After v0.5: the audio played always matches the score that is open (PR #95), and playback resumes after a bar tap once the seek has finished (PR #98). |
| US-07 | Implemented. The Library is stored on the server, so it follows the account to another phone (AC-07-3, PR #55). |
| US-08 | Implemented for an app that stays in the background, with the warning when signing out during processing. Keeping in-progress songs after signing out is not implemented. After v0.5: a song keeps running when the app is in the background or closed, and the server saves the finished song to the Library (AC-08-2, PR #93). |
| US-09 | Removed. |
| US-10 | Implemented, including one phone per account (AC-10-3, PR #55), password reset (AC-10-4, PR #73), and profile sync (AC-10-5, PR #70). After v0.5: random sign-outs when several requests arrived at once were fixed on the server (PR #93). |
| US-11 | Implemented, including the email verification code (PR #73), terms version 3 (PR #61), and account deletion (AC-11-6, PR #72). Accounts made before the verification code are kept and not asked to verify. After v0.5: no first-run terms screen; consent through the sign-up boxes, records only after consent, and onboarding after the first sign-in (AC-11-4, AC-11-5, PR #107). Nicknames may use Korean initial consonants, success messages are shown in green, and the server connection setting was removed from the sign-in screen (PR #92). |
| US-12 | Implemented, including several instruments per member and profile photos. |
| US-13 | Implemented. Changed after UAT cycle 2: each Library song's ⋮ menu (AC-13-5, PR #47). After v0.5: a shared song saved without a job number now opens for members instead of a blank screen; the server takes the job from the sharer's Library and repairs older rows at start-up (PR #111). |
| US-14 | Removed. |
| US-15 | Implemented, including notifications. Changed after UAT cycle 2: cancellation on a lost connection and server-side cleanup of abandoned songs (AC-15-4, PR #47), and progress that keeps rising on other tabs. After v0.5: songs are cancelled for a lost connection only while the app is on screen (AC-15-4, PR #93). |
| US-16 | Implemented. Generated personal-mode parts are labeled on the result screen and in the Library (PR #47). |
| US-17 | Implemented. |
| US-18 | Implemented (PR #67). |

### 5.2 Planned Improvements (Not Mandatory)

**All four planned improvements are implemented.** They are not part of the mandatory release scope above.

**PL-04 Process in the Background.** As a band member, I want processing to continue while the app is in the background, so that I can use other apps while I wait. *Status: implemented (see US-08).*

> **AC-PL-04-1:** Given songs are processing, when I move the app to the background and later return to it, then processing has continued and the progress screen shows the current progress.

**PL-05 Change the Key.** As a band member, I want to change the key of a completed result, so that we can play it in a key that suits our singer. *Status: implemented.*

> **AC-PL-05-1:** Given a completed result is open, when I choose a new key, then ROCKY produces the scores and audio of that result in the new key.

**PL-07 Cancel Server Processing.** As a band member, I want cancelling a song to stop its server work, so that the GPU becomes available for other songs. *Status: implemented.*

> **AC-PL-07-1:** Given a song is queued or processing, when I cancel it, then the server removes it from the queue or stops its GPU work.

**PL-08 Chord Symbols.** As a guitarist or keyboardist, I want chord names above each bar, so that I can see the harmony at a glance. *Status: implemented. Four answers in the written evaluation asked for it (Section 8.2), and a heuristic evaluator also suggested it. Guitar and bass TAB (PR #46), the piano score and the full-band score (PR #80).*

> **AC-PL-08-1:** Given a completed result is open, when I open a guitar, bass, or keyboard score or the full-band score, then chord names appear above the bars, one per bar or half bar. Where the notes do not clearly fit one chord, no name is written, because a wrong chord is worse for a band than none.

## 6. Non-functional Requirements

Requirements below are testable where possible.

| ID | Category | Requirement / verification |
|---|---|---|
| NFR-01 | Input scope | Accept decodable MP3, WAV, FLAC, and OGG audio of full-length songs, including live and cover versions. ROCKY is designed for band songs, i.e., songs whose instrumental parts are played by keyboard, guitar, bass, and/or drums; songs played only by these instruments, such as a piano or guitar solo, are processed. Recordings shorter than 30 seconds, nearly silent recordings, and recordings with almost no band-instrument sound (for example, speech or everyday noise) are rejected right after source separation, with the reason, so that they do not occupy the GPU. |
| NFR-02 | Lineup fidelity | Functional tests shall verify all 23 possible non-empty band-mode lineups (keyboard, bass, and drums each on or off, with zero to two guitars) and the five personal-mode choices (keyboard, bass, drums, one guitar, two guitars). Delivered parts must match the requested lineup, selected instruments found in the original must be transcribed, and selected instruments not found in the original must be generated and labeled AI-generated. The guitar cases 2→2, 2→1, 1→1, 1→2, 0→1, and 0→2 (one generated guitar with a notice) shall each be verified, where the first number is the guitar count ROCKY found in the original. |
| NFR-03 | Processing robustness | Accepted jobs persist server-side if the Android app closes; successful outputs can be recovered through the user account. A PDF-stage failure is retried by the server up to three times before it is reported. Up to four songs are processed at a time; further songs wait in a queue and are shown as waiting. A song from an app version that does not send a Library number and that no app has asked about for 30 minutes is cancelled so that it does not hold the GPU; songs from the current app are kept until they finish and are then saved to the uploader's Library. The server database is backed up daily. The public address must work without a laptop, and a health check alerts the team when it stops answering. |
| NFR-04 | Performance | A 3-minute song shall complete within 10 minutes, measured from the start of processing with a GPU available. Time spent waiting for a free GPU is reported separately. Record median, 90th-percentile, and failure rates for complete song processing, using the stage start and end times and the decoded audio length the server records for every job. In the survey, 31 of 48 respondents would wait 10 minutes or more, and 5 would wait 5 minutes or less. |
| NFR-05 | Musical usability | Transcription is evaluated against reference MIDI. After TAB and keyboard processing, delivered parts, including generated parts, shall contain no onsets one player cannot play and no notes outside the instrument range, and their notes shall lie on the same beat grid as the transcribed parts. The keyboard part is written as one two-hand grand staff. Notation changes made for readability (hand split, fewer rests, chord names) must not move, add, or drop notes in the playback audio. Scores must be evaluated for physical playability, rhythmic legibility, musical fit, and rehearsal readiness using a consistent musician evaluation protocol. |
| NFR-06 | Output integrity | Generated PDF documents must open and contain parts for the intended instrument(s); audio must correspond to the saved result. |
| NFR-07 | Access control | Only the account owner and, for shared songs, members of the owner's band may open a saved result in the app; account and band requests to the server require the user to be signed in. Passwords, login tokens, and email codes are never stored in plain text, and the device identifier used for one-phone sign-in is stored as a hash. Sign-up requires a verified email. After a job completes, the server deletes the uploaded audio and separated stems and keeps only the result files; the playback MP3 is deleted 24 hours after completion, while PDF, MIDI, and TAB files stay. Results of a deleted Library entry must also be removed from the server, and deleting an account removes its personal data (AC-11-6). Usage records collected for the beta (app events, request logs, job records) must not contain email addresses, nicknames, song titles, file names, or audio, and are analyzed only as statistics; the data collected and any data sent outside ROCKY are listed in the terms the user agrees to (AC-11-4). |
| NFR-08 | Device compatibility | Core workflows shall be tested on Android 13 or later on Galaxy phones (Galaxy S22, S23, and S23 Ultra were used in the UATs). The app supports Android 8 (API 26) and later. Text and controls must not be cut off on these screens, including the outer and inner screens of foldable phones, and folding or unfolding must not reset the screen. The app uses a fixed text scale, so the phone's font-size setting does not break the layouts. |
| NFR-09 | Resource reuse | Opening a saved result does not trigger new AI inference; repeat-request caching, if provided, must distinguish source audio and lineup settings. |
| NFR-10 | Per-user results | Each user's results are stored separately. A result generated for one user is never reused or shown for another user, even when the same song and lineup are requested, unless the owner has shared that song with their band (US-13). |

<details>
<summary>Changes from v0.4 and current gaps (rows marked v1.0 were changed after v0.5)</summary>

| ID | Change from v0.4 | Reason and current gap |
|---|---|---|
| NFR-01 | Unchanged. | Crowd-noise removal for live recordings was evaluated on 84 recordings and not adopted (Section 8.1), so live and cover versions are accepted without preprocessing. |
| NFR-03 | Added the four-song limit, the cleanup of abandoned songs, and the laptop-free public address with a health check. | In UAT cycle 2, a song kept running on the GPU after the phone went into airplane mode (Section 8.3). Since November 21 the app reaches the server without USB, and since November 28 the tunnel runs as a Pod in the cluster. The health check was tested on December 3 by deleting the tunnel Pod: the team received the alert and restored the Pod from the repository manifest. |
| NFR-03 (v1.0) | Raised the abandoned-song limit from 180 seconds to 30 minutes, stopped cancelling songs sent with a Library number, saved finished songs to the Library on the server, and added daily database backups. | In the release check on December 5, 8 of 9 songs on one phone were cancelled after the app had been in the background for 1 to 2.5 minutes: Android blocks the network of background apps, so the app took the failed requests for a lost connection (PRs #93, #99). |
| NFR-04 | Named the data used to measure it. | The target is unchanged. In the alpha test, results took about 5 to 10 minutes; two of four testers found this slow, and two found it acceptable because the progress and time left were shown (Section 8.4). On the 15 songs completed on the server during the alpha test (November 30; songs of about 2 to 4 minutes judged by the length of the score MIDI, up to four at a time), the time from the first pipeline stage to the finished PDF and MP3 files had a median of 5.0 minutes, a 90th percentile of 8.6 minutes, and a maximum of 9.1 minutes, so every song met the 10-minute target; the seven songs of 2.5 to 3.5 minutes took 1.6 to 6.7 minutes. These times come from the stage times in each run's manifest and the time the score files were written; they exclude uploading and waiting for a free GPU, and the failure rate is not included because only completed runs were counted. In the beta (22 jobs), processing time normalized to a 3-minute song had a median of 4.2 minutes and a 90th percentile of 6.5 minutes, including 10 songs submitted within 20 minutes on December 11; no job failed (Section 8.5). Queue time is included in these times, because the server records the start when a job is accepted. |
| NFR-05 | Added the two-hand keyboard staff and the condition that notation changes do not change the playback. | Musicians and alpha testers found the keyboard score hard to read and play (Sections 8.2, 8.4). On the team's songs the two-hand split lowered a per-bar readability penalty from 5.36 to 1.08 while keeping 97.6% of the source notes; one-voice guitar and bass in the full-band score removed all 216 voice rests without losing a note (Section 8.1). In the second round of the written interviews, the two keyboard players rated the new keyboard scores 4.5 and 4.9 (round 1: 3 and 3; Section 8.2). |
| NFR-07 | Added hashed device identifiers and email codes, email verification, MP3 deletion after 24 hours, account deletion, and rules for beta usage records. | Accounts could be created with email addresses that do not exist; the beta collects usage and error records, which the terms (version 3) now list. Remaining gap: the server's job and result requests are still checked by job ID and the app key, not by account (checked in the `app/my-band` server code on December 4; Design Documentation 3.2). The app shows only the user's own and band results, and job IDs are random, but this check must move to the account; until then it is a known limitation (Section 9). |
| NFR-07 (v1.0) | Usage records and crash reports start only after the user has agreed to the terms on the sign-up form or signed in. | The first-run terms screen was removed (PR #107). The server stores when a user agreed, not which terms version; beta data is therefore counted only for accounts created with the v3 sign-up form. |
| NFR-08 | Added foldable screens and keeping the screen when folding. | Fold phones and tablets are common for reading scores (alpha tester 4). Before the change, unfolding the phone during playback sent the user back to Home; this was checked on foldable-phone emulators (PR #52). |
| NFR-08 (v1.0) | Added the fixed text scale and wrapping of long text. | Large phone font sizes squeezed the band screen and dialogs, and long sentences left wide right margins (PRs #101, #103–#106). |

</details>

## 7. User Interface Requirements

The Android UI must make the path from choosing a mode to scores clear. Screens and transitions must specify both valid user actions and recoverable failures. The bottom tabs are Home, In Progress, Library (the Storage tab in the Design Documentation), and My Band. Figure 1 shows the screens of the v1.11 app used in the beta, captured on a Galaxy A23 on December 13 with a test recording; the transitions and failure handling are described in Section 7.2.

**Figure 1. Screens of the v1.11 app (numbered 01–25)**

![ROCKY v1.11 screens](https://raw.githubusercontent.com/snuhcs-course/swpp-2026-project-team-03/docs/reqspec-v0.3/docs/images/ROCKY-screens-v1.0.png)

Screens 01–20 keep the numbers of the Iteration 4 figure (v0.4), now in the soft-emboss style of PR #92; screens 21–25 show Iteration 5 features: the terms on the sign-up form, password reset, the "Report a problem" dialog, the ⋮ menu of a Library song, and account deletion. Chord names appear on the scores in 01–04. Not shown: the two-page view on wide and foldable screens (AC-04-6), because the screenshots were taken on a phone, and the connection-lost message. The invite code in 14 is blurred, and the scores in 02 are older than 24 hours, so their playback controls are hidden (AC-06-6).

The numbers in parentheses below refer to the screens in Figure 1.

### 7.1 Screen Specifications

| Screen | Key actions | Validation / failure handling |
|---|---|---|
| Onboarding slides (19) | Shown after the first sign-in on a phone; page through four slides; skip; do not show again. Reopened from the home screen. | — |
| Sign-in / sign-up / password reset / My Info (15, 20, 21, 22, 25) | Sign in; sign up with email and its six-digit code, password, nickname, and the required terms; reset a forgotten password with an email code; edit nickname, photo, instruments, dark mode, and language (kept for the account); sign out (with a warning if a song is still processing); report a problem; delete the account with the password. | Sign-in errors; account already signed in on another phone; sign-up field errors, duplicate email/nickname, unverified email, wrong or expired code (resend after 60 s); wrong password when deleting the account. |
| Home (18) | Choose personal mode or band mode; expand "How ROCKY makes scores" (the expanded text scrolls into view). | — |
| Personal instrument choice (17) | Choose one instrument in a 2×2 grid; set one or two guitars. | Choosing another instrument replaces the previous one; two or more instrument types lead to band mode. |
| Band lineup selection (16) | Toggle keyboard, drums, bass, and guitar; set one or two guitars; continue to upload. | Block empty selection; Guitar 2 cannot be chosen without Guitar 1; the guitar notice and check marks must stay visible. |
| Upload (07, 08) | Select an MP3, WAV, FLAC, or OGG file; edit the title; start. | Corrupted, non-audio, or 30-second-or-shorter file: the reason is shown and another file can be chosen. A notice warns that songs not played by band instruments may give poor results. |
| In Progress (09, 10) | View waiting, running, and completed songs with stage, percentage, and time left; open a result; cancel. Completed cards leave the list after 24 hours (the result stays in the Library). | Server failure: a pop-up with the reason, and the song leaves the list. Lost connection while the app is on screen: the song is cancelled with a message to make it again from Home. Notifications when the app is not on screen. |
| Score viewer (01–06) | Choose full band (band mode only) or a part in a fixed grid at the top; swipe through pages, tap the page number to jump, and pinch to zoom in the middle; two pages side by side on wide screens; play, pause, and follow the score at the bottom; tap a bar to play from there; open the menu for band sharing, key change, follow mode, full screen, the guide, and "Report a problem"; rate on the page after the last page. Generated parts carry an AI-generated label; chord names appear above the bars. | Indicate unavailable audio or files; hide playback 24 hours after completion; personal-mode results cannot be shared; notices for non-band songs, mid-song meter changes, and when only one guitar was generated (AC-03-8). |
| Library (11, 12, 24) | List all completed results of the account; reopen; ⋮ on each song for Rename, Delete, and Share with band; tap Select or long-press to select several songs and share them with the band or delete them. | Empty Library state; delete asks for confirmation; Share is greyed out for personal-mode results; changes made offline are sent later. |
| Report a problem (23) | Describe the problem (required), what I was doing and a contact (optional); send. | The app version and phone model are attached and shown; on failure the dialog stays open with the text. |
| My Band (13, 14) | Create or join a band by invite code and choose the instruments I play in it (piano, drums, bass, guitar, vocals); copy the code; view members with their instruments and profile photos; open the band's shared library; leave. | Invalid invite code; full band (eight members); sharing without a band prompts to create or join one. |

### 7.2 Transitions and Failure Handling

- **First launch (changed in v1.0):** the app opens on the sign-in screen; there is no separate terms screen. The terms of use and the privacy notice are accepted with the required boxes on the sign-up form (21). After the first sign-in on a phone, the onboarding slides (19; Skip or Next, "do not show again") appear.
- **Sign-up and sign-in:** sign-up (15, 21) → enter the email → "Get code" → enter the six-digit code (checked as soon as six digits are entered) → password, nickname, terms → Sign up. Changing the email after verification starts again. Sign-in → "Forgot your password?" (22) → email → code and new password → back to sign-in. If the account is signed in on another phone, sign-in stops with a message to sign out there first.
- **Account deletion:** My Info → Delete account → a dialog (25) lists what is deleted and what stays → password → sign-in screen.
- **Creating a score:** Home (18) → Personal practice → instrument choice (17), or Band → lineup selection (16) → Next → song upload (step 2 of 2) → Start → In Progress (09). The Next button stays disabled until an instrument is chosen; Guitar 2 cannot be chosen before Guitar 1; choosing a second instrument type in personal mode replaces the first.
- **Upload failures:** a corrupted or non-audio file (07) or a recording of 30 seconds or less (08) opens a dialog with the reason; "Choose another song" returns to the file picker, and nothing is uploaded.
- **Processing:** In Progress (09) shows the stage, percentage, and time left, or "waiting" with the number of songs ahead. When a song completes, its card shows that it was saved to the Library. If the server cannot make the score, a dialog (10) explains the reason and the song leaves the list; "Make a new one" starts a new request. If the phone loses its connection while the app is on screen, the song is cancelled with a message to make it again from Home; a song whose app is in the background or closed keeps running and is saved to the Library.
- **Reading a result:** score viewer (01–04) → choose an instrument chip at the top, swipe pages or tap the page number to jump, play at the bottom, tap a bar to play from there; ⋮ opens band sharing, key change, follow mode, full screen, and "Report a problem". On a wide screen, two pages are shown; folding or unfolding keeps the page and playback. The first time after installing, a guide (06) explains these controls; ⋮ "How to use" reopens it. The first time a playable result is opened, a tip says that audio is available for 24 hours after completion. After the last page, the rating page (05) appears; after the stars, an optional comment and Submit, then it disappears. Notices: the first time a score screen opens after installing, a pop-up says that songs that are not band songs may give inaccurate scores and that quality may be lower if the time signature changes mid-song; when only one guitar was generated, the result screen says so (03).
- **Library:** list (12) → tap to open, ⋮ (24) for Rename, Delete (with confirmation), or Share with band; Select or long-press → selection mode (11) → Delete from Library or Share with band. Personal-practice results cannot be shared. The list is the same on every phone signed in to the account.
- **Report a problem:** score viewer ⋮ or My Info → "Report a problem" (23) → description (required), what I was doing and a contact (optional) → Send → a confirmation, and the dialog closes. If sending fails, the dialog stays open.
- **Band:** My Band → New band or Join with code (13) → choose my instruments → Join. An invalid code or a full band (eight members) shows an error and the user does not join. The band page (14) shows the invite code (Copy), members, and shared scores.
- **Sign-out:** if a song is still processing, a warning (20) asks to confirm; Cancel keeps the user signed in.

## 8. Validation and Evaluation

### 8.1 AI Evaluation

**Result: all thresholds passed** (T1–T3 in Iteration 3 on the RWC band songs, T4–T6 in Iteration 4 on the 14 band songs; details in the [Testing Documentation](Testing-Documentation)).

The team declared the evaluation set and thresholds on 2026-11-03, before the runs. `eval/eval_set.csv` on `ml/eval-set` contains 129 cases: 12 RWC band songs for separation and transcription, 103 other RWC songs for a transcription baseline, and 14 commercial band songs for whole-pipeline and playability checks. Separation and transcription use the F1 metrics in Section 3.3 of the MuScriptor paper. Beat alignment moves notes to a 16th-note grid, so it is not judged by time-based F1. Generated parts have no reference answer, so they are evaluated with automatic metrics, playability checks, and human ratings.

| ID | Check | Pass if |
|---|---|---|
| T1 | Multi F1 with and without separation | The adopted separator beats no separation |
| T2 | Multi F1, BS-RoFormer against Demucs | BS-RoFormer is at least as high |
| T3 | Keyboard onset F1, BS-RoFormer against Demucs | BS-RoFormer is higher |
| T4 | Valid output on 14 band songs | 100% of songs |
| T5 | GPU stage time for a 3-minute song | 10 minutes or less |
| T6 | Unplayable onsets and out-of-range notes | 0 |

**Iteration 5 evaluations.** T1–T6 were not re-run. No thresholds were declared before the Iteration 5 evaluations, so they are exploratory; each led to a decision that affects a requirement. Details are in Section 3.2 of the [Testing Documentation](Testing-Documentation).

| Evaluation | Main result | Decision | Requirement |
|---|---|---|---|
| MuScriptor batch decoding (12 RWC band songs) | Batch 4 cut transcription time by 65%, but needs the prelude turned off, which lowered guitar onset F1 on 8 of 12 songs | Kept the current setting: missing notes are worse than wrong notes | NFR-04, NFR-05 |
| Crowd-noise removal for live audio (84 recordings) | Original audio judged better in 5 of 8 windows; removing notes in crowd-only seconds removed real playing in 38 of 76 checked cases | No live-audio preprocessing | NFR-01, Section 9 |
| Beat and bar correction (`beat_fix`, 35 development songs) | Downbeats on the first beat of a bar: 79% → 92% and 85% → 96%; no song worse | Adopted (PRs #58, #63) | NFR-05 |
| Keyboard: piano and synth transcribed together | Synth riffs that were missing are kept (747 of 770 notes in one sample passage); hand limits hold on every output | Adopted (PR #65); chords from the audio added after the alpha test (PR #83) | US-03, NFR-05 |
| Two-hand keyboard staff (7 songs, 24 MIDI files) | Readability penalty per bar 5.36 → 1.08 and 8.37 → 1.54; 97.6% and 99.4% of the source notes kept | Adopted (PRs #56, #74) | US-04, NFR-05 |
| Guitar-count models in the alpha test | Only one star rating was submitted, so the three models could not be compared | Four-score ExtraTrees as the default (PRs #75, #76); no new accuracy claim | US-03, NFR-02 |
| Chord names (16 app results, 47 TAB parts; 5 full-band scores) | Chord names on 47 of 47 TAB parts; the chord root is among the bar's bass notes for 83–85% of chords. On 5 server runs drawn again with MuseScore 3.2.3 (as on the server, December 4), all full-band PDFs rendered and 717 of 718 estimated chords were written, above the top guitar staff or, where the guitar has no note, the next staff down | Adopted (PL-08); the chord names themselves were not checked against reference chords | PL-08 |
| Fewer rests (5 server runs) | Guitar and bass voice rests 216 → 0, all rests 1,202 → 789, no note lost; drum rests shown 1,429 → 359 | Adopted (PR #82) | NFR-05 |
| Final pipeline against MuScriptor alone (RWC-P, 89 songs; onset F1 × 100 against the RWC aligned MIDI) | Keyboard 16.1 → 47.7 (higher on 73 of 78 songs), guitar 28.7 → 36.0, drums 44.1 → 45.9, multi-instrument F1 22.2 → 25.5 for four instruments and 19.1 → 22.0 for all; bass 68.5 → 66.9 (higher on 36 of 89) | Keep the separation stage; bass is the only family where separation does not help | US-03, NFR-05 |
| Notes outside the playable range (RWC-P, 89 songs) | 3,700 of about 350,000 notes (1.06%) with MuScriptor alone → 0 of about 460,000 in the final scores (guitar 301 → 0, bass 3,399 → 0, keyboard 0 → 0) | Range and hand limits stay in the pipeline | NFR-05 |
| Clef changes in the keyboard score (RWC-P, 88 songs) | 6,260 → 55 with the two-hand split, keeping 99.3% of the rhythm | Adopted (two-hand staff above) | US-04, NFR-05 |

### 8.2 Musician Evaluation (Written Interviews)

**Result:** in round 1 (12 answers, earlier pipeline) the weakest areas were keyboard timing and playability and source separation; in round 2 (7 answers, final pipeline) every answer was 4.5–5, and the six re-rated parts rose from a mean of 3.5 to 4.7.

**Method.** The team sent the scores and MIDI of three songs (Guns N' Roses "Sweet Child O' Mine", 적재 "우연을 믿어요", DAY6 "한 페이지가 될 수 있게") to band musicians, one per song and instrument (guitar, keyboard, bass, drums), with a 21-question written interview. Each musician received the original audio, the MIDI audio of all instruments, the full score, and the score of their own instrument. An answer counts only if the musician played the score on their instrument. Existing parts were judged by how well they reproduce the original, and generated parts by how well they fit the song. The materials were made on October 29 with the pipeline of that time (Demucs separation and Tabtify PDFs), so several findings were already addressed by later changes.

**Answers.** 12 answers came back. They cover 11 of the 12 song–instrument parts: there was no answer for the drums of "우연을 믿어요", and the keyboard part of "한 페이지가 될 수 있게" was answered twice. Each part was judged by one or two people, so the results show tendencies, not statistics.

| Song | Part | Score (1–5) | Time to fix before rehearsal | Main comments |
|---|---|---|---|---|
| Sweet Child O' Mine | Keyboard | 5 | Under 10 min | The generated piano plays only a single note (A) in places; asked for chord symbols. |
| Sweet Child O' Mine | Guitar | 4 | None | TAB is readable; the fingering jumps back and forth in bars 110, 111, and 136; asked for chord symbols. |
| 우연을 믿어요 | Bass | 4–5 | Under 10 min | Syncopation slightly early; would play at the 5th fret rather than the open string. |
| 한 페이지가 될 수 있게 | Bass | 4 | None | Off-beat connections in the interlude are moved onto the beat (1:23, 3:11). |
| Sweet Child O' Mine | Bass | 3 | Under 10 min to 10–30 min | Bars 9–13 of the bass went to the guitar; open strings alternate back and forth (bars 13, 17–18, 52); half-step-down tuning is not shown. |
| Sweet Child O' Mine | Drums | 3 | 10–30 min | Ride and hi-hat are not distinguished; hi-hat pedal notation. |
| 한 페이지가 될 수 있게 | Drums | 3 | About 30 min | Open and closed hi-hat and the pedal are mixed; the keyboard loses the beat at 2:38–2:42 (the drummer took it for an added part, but this keyboard part was transcribed). |
| 한 페이지가 될 수 있게 | Keyboard (1) | 3 | Over 30 min | Half a beat early after 2:49; chords one hand cannot play (bars 143–146). |
| 한 페이지가 될 수 있게 | Keyboard (2) | 3 | Over 30 min | Eight straight eighth notes instead of the syncopation; nine keys at once; asked for chord symbols. |
| 한 페이지가 될 수 있게 | Guitar | 3 | Re-transcribe | The split into Guitar 1 and Guitar 2 felt natural; transcribed too literally, losing the rests of short, choppy strokes; the TAB has no rhythm marks, one bar fills a line, and the BPM and tuning text in the header is broken; asked for chord symbols. |
| 우연을 믿어요 | Guitar | 1–2 | Re-transcribe | Palm mutes come out as open strings; notes not in the original in every riff; the solo (from bar 98) is not playable as written. |
| 우연을 믿어요 | Keyboard | 1 | Re-transcribe | Repeated notes are mixed with the drums; the comping does not match; range and leaps (bars 55, 100, 124–129). |

**What worked.** Two bass players said the parts were faithful to the basics, so they could grasp the chords and the flow at once. The Sweet Child O' Mine guitarist rated the TAB fingering and readability highly. Musicians named buying and comparing scores and transcribing by ear (1 to 10 hours per musician) as the steps ROCKY would shorten.

**Weakest areas.** The lowest-rated parts were the keyboard (1) and guitar (1–2) of "우연을 믿어요". Problems that recurred across answers were the timing and playability of transcribed keyboard parts and source separation (one instrument's notes ending up in another part). For guitar and bass TAB, the basics were usable, but the string choice was often unnatural.

**Changes made in response.** The table maps each finding to the change and the requirement it affects. The team listened to the flagged passages again on the updated pipeline while making each change; round 2 of the written interviews (below) rated six of these parts again on the final pipeline.

| Finding | From | Change | Requirement |
|---|---|---|---|
| Keyboard loses the beat at 2:38–2:42 and comes in half a beat early after 2:49 | 한 페이지가 될 수 있게 drums and keyboard (1) | This keyboard part was transcribed, not generated; the cause was not identified. | NFR-05 |
| Generated parts did not go through beat alignment or the two-hand limit | Found in the pipeline code while tracing the keyboard answers | Generated parts are now aligned to the same 16th-note grid as the transcribed parts; if the generated file's tempo differs, it is read by beats instead of seconds (PR #15, #18, deployed November 12). | NFR-05 |
| Chords one or two hands cannot play; nine keys at once | Keyboard (1) and (2), 우연을 믿어요 keyboard | Transcribed keyboards are limited to what two hands can play (November 3); generated keyboards now go through the same limit (PR #15). In a re-run of Sweet Child O' Mine, the maximum number of notes starting together in the generated piano fell from 12 to 5. | NFR-05 |
| Open strings alternating back and forth; frets far from the hand; "5th fret rather than open string" | Sweet Child O' Mine bass and guitar, 우연을 믿어요 bass | TAB fingering moves open-string and distant notes to frets near the hand position, keeping open strings in first position (PR #17, deployed November 12); the TAB library was updated (tuttut 0.0.6 → 0.0.7). | US-05, NFR-05 |
| "Write it one beat at a time" | Sweet Child O' Mine bass | Note lengths are cut at beat boundaries and joined with ties (PR #17). | US-05 |
| Off-beat connections moved onto the beat | 한 페이지가 될 수 있게 bass | Drum synchronization now moves a note only when that brings it closer to the beat grid. In synthetic tests, syncopated notes pulled onto the beat fell from 20 of 23 to 1 (PR #18). | NFR-05 |
| Notes of one instrument in another part (bass in guitar, piano melody in guitar, repeated keyboard notes in drums) | Sweet Child O' Mine bass, 한 페이지가 될 수 있게 keyboard (2), 우연을 믿어요 keyboard | Separation changed from Demucs to BS-RoFormer. | US-03 |
| Notes not in the original in rests and riffs | 우연을 믿어요 guitar, 한 페이지가 될 수 있게 keyboard (1) | Notes in silent stretches of a separated track are removed (deployed November 9). | NFR-05 |
| Odd rest positions, uneven bar layout, no rhythm marks in TAB, broken header text | Two keyboardists, drums, 한 페이지가 될 수 있게 bass and guitar | TAB PDFs are drawn with alphaTab instead of Tabtify. In Iteration 5 the keyboard became one two-hand grand staff (PRs #56, #74), and the full-band and drum scores show fewer rests (PR #82). | NFR-05, NFR-06 |
| Half-step-down tuning not shown | Sweet Child O' Mine bass | The tuning is detected and written into the guitar and bass files, and the TAB PDFs show it under the title (for example, "String tuning (top to bottom): Eb · Bb · Gb · Db · Ab · Eb"; checked on an alpha-test song detected as half step down). | US-05 |
| Chord symbols above bars | Four answers (guitar and keyboard) | Implemented in Iteration 5 on TAB, the piano score, and the full-band score (PL-08; PRs #46, #80). | PL-08 |
| Guitar 1 and Guitar 2 split | 한 페이지가 될 수 있게 guitar | Felt natural; supports separate Guitar 1 and Guitar 2 scores (AC-03-5). | US-03 |
| Drum notation: hi-hat pedal marks, ride not distinguished from hi-hat, unidentified marks and toms | Both drummers | Not addressed; no owner yet. | Section 9 |
| Open and closed hi-hat alternating; half-time played as four beats | 한 페이지가 될 수 있게 drums | Not addressed (drum transcription). | Section 9 |
| Generated piano too sparse (a single repeated note) | Sweet Child O' Mine keyboard | Not decided: the default style of generated parts. An alpha tester also found a generated part "fits fairly well but a bit simple" (Section 8.4). | Section 9 |
| Bar count differs from another release of the song | Sweet Child O' Mine bass | Not decided: whether to show which recording the score was made from. | Section 9 |
| Palm mutes, the original artist's chord shapes, solo fingering | 우연을 믿어요 guitar | Hard to solve with rules; known limitation. | Section 9 |
| Lyrics in the score | Sweet Child O' Mine drums (optional) | Dropped for copyright reasons. | Section 9 |

One musician (the 한 페이지가 될 수 있게 guitarist) commented on the two-guitar split and found the division into Guitar 1 and Guitar 2 natural. The musicians did not evaluate whether ROCKY detects the number of guitars in the original correctly.

**Round 2 (December 5–10).** To see whether the changes above help, the parts of two songs were made again with the final pipeline and sent to players: the keyboard of 한 페이지가 될 수 있게 (two players) and the guitar, bass, and drums of Sweet Child O' Mine (one player each); both keyboard players also rated the AI-generated keyboard of Sweet Child O' Mine, so 5 players gave 7 answers. Each player received the full-band score and audio and the score and audio of their own part. Every answer was 4.5–5. The mean rating of the six parts below rose from 3.5 in round 1 to 4.7, and no part was rated lower than before.

| Song | Part | Round 1 score | Round 2 score | Time to fix before rehearsal (round 1 → round 2) |
|---|---|---|---|---|
| 한 페이지가 될 수 있게 | Keyboard (player A) | 3 | 4.5 | Over 30 min → under 10 min |
| 한 페이지가 될 수 있게 | Keyboard (player B) | 3 | 4.9 | Over 30 min → under 10 min |
| Sweet Child O' Mine | Keyboard (AI-generated; both keyboard players in round 2) | 5 | 5.0 | Under 10 min → under 10 min |
| Sweet Child O' Mine | Guitar | 4 | 4.5 | None → none |
| Sweet Child O' Mine | Bass | 3 | 4.7 | 10–30 min → under 10 min |
| Sweet Child O' Mine | Drums | 3 | 4.5 | 10–30 min → about 10 min |

The largest gains are on the keyboard, where the two-hand limit, the two-hand staff, and the change of separator applied (rows above). Round 1 used the October 29 pipeline and round 2 the final one, so the comparison covers all changes together; each part was rated by one or two players, on two songs the team chose. The next question is how well generated parts fit the song, which only one part in round 2 tested.

### 8.3 User Acceptance Test

**Result:** no acceptance item failed in either cycle; cycle 2 (November 23) accepted 42 of 44 steps, the other 2 were not tested.

The seven user stories below are the key stories for UAT. They were fixed at the end of Iteration 3, but the app's flow changed in Iteration 4, so the wording was updated to test the same goals in the current app. The reason for each change is in the last column. Pass conditions and test procedures are in the Acceptance Testing section of the [Testing Documentation](Testing-Documentation).

| ID | User story | Requirements | Change from v0.3 and reason |
|---|---|---|---|
| AT1 | Choose a mode and the instruments (personal mode) or the band lineup (band mode), upload a song, and receive scores | US-01, US-02, US-03, US-16, NFR-04 | The original-lineup step was removed (US-14), and personal mode was added. Pass conditions are unchanged: a score for every selected part, and a 3-minute song within 10 minutes. |
| AT2 | Receive a part for an instrument in our lineup that the original lacks | US-03, US-16 | Unchanged. In personal mode, the chosen instrument is generated if the original lacks it. |
| AT3 | Receive parts for a band with two guitars | US-01, US-03 | The original guitar count is now decided by ROCKY, not entered. The regenerate option tested in the November 16 UAT was removed afterwards (US-14). |
| AT4 | Follow progress while using other screens; on failure, see the reason and start again | US-03, US-15 | Retry is offered only when it can succeed; otherwise the app offers a new request. Changed after UAT cycle 2: a lost connection cancels the song at once (AC-15-4), so the AT4 wording no longer includes retry. |
| AT5 | Listen to the audio while reading the score | US-04, US-06 | Unchanged. |
| AT6 | Reopen a saved score later | US-07, US-10 | Unchanged; now works on other devices through the server database. |
| AT7 | Share a score with band members: members open the same score in the app on their own phones | US-12, US-13 | Replaces "export scores", because exporting was removed (US-09). |

**Results (November 16, 2026).** Two testers who are not team members ran the UAT sheet on Galaxy S23 Ultra and Galaxy S22 phones, with the server on the team GPU workspace. There were no failed items: tester 1 accepted 17 items (1 not tested) with a mean satisfaction of 4.4, and tester 2 accepted 15 items (3 not tested) with a mean of 4.8. The plan asked for 3–5 band-club testers, and the sheet had no step for AT5, so AT5 was not tested; these gaps are planned for the final UAT. Low ratings came from usability rather than errors:

| UAT finding | Decision (November 18) | Requirement |
|---|---|---|
| Saving a finished result to the Library separately was unexpected, and unsaved results disappeared after signing out (lowest rating, 2) | Save completed results automatically; warn when signing out during processing | US-07, US-08 |
| Saving and band sharing were hidden in the ⋮ menu | Automatic saving; a selection bar for sharing in the Library | US-07, US-13 |
| The AI-generated label and the piano part needed scrolling to find | All instrument choices visible without scrolling; page swiping | US-04 |
| Regenerating with another guitar count required choosing the same file again | Regeneration removed; when no guitar is found and two are requested, one is generated with a notice | US-14, US-03 |
| Failure reasons should be more specific, e.g., a corrupted file | Corrupted and too-short files are rejected in the app before uploading; server failures show the reason and leave the list | US-02, US-03 |
| Personal mode played the original recording | Play the chosen instrument only | US-06, US-16 |
| Text cut off on the S22 and S23 Ultra | Fix the layouts | NFR-08 |
| Processing felt slow with two testers at once | Measure again (NFR-04) | NFR-04 |

**Results of cycle 2 (November 23, 2026).** A student from another team (Galaxy S23) and the course TA (Galaxy S22) ran a revised sheet of 22 steps that covers AT1–AT7, including AT5, which was missing in cycle 1. 42 of 44 steps were accepted, none failed, and the two steps not tested depended on one personal-mode song the TA did not make. All 42 ratings were 5 (cycle 1, counting the TA's review session on November 18 as well as the two in-class testers: 43 of 54 steps accepted, mean 4.67, five ratings of 3 or lower). Every step that checks a cycle 1 change was accepted and rated 5 by both testers, including automatic saving to the Library, which had the lowest rating in cycle 1. The full report is the [UAT Cycle 2 Analysis Report](UAT-Cycle-2-Analysis-Report).

| UAT cycle 2 finding | Change | Requirement |
|---|---|---|
| In airplane mode the song kept going and the progress kept rising; Retry was not needed (both testers) | A lost connection cancels the song at once; the server cancels songs nobody has asked about for 180 seconds (PR #47) | AC-15-4, NFR-03 |
| A Library song's ⋮ menu should offer Rename, Delete, and Share (tester 1) | ⋮ on each Library song with the three actions (PR #47) | AC-13-5 |
| Progress rose only when the user returned to the In Progress tab (team) | Progress keeps rising on every tab (PR #47) | AC-15-1 |
| Long scores are slow to page through (team) | Tap the page number to jump; press and slide to flip quickly (PR #47) | AC-04-7 |
| Whether a personal-mode part was generated was not shown (team) | AI-generated label on the result screen and in the Library (PR #47) | AC-16-3 |
| The result guide reopened every time a song was opened (team) | The guide opens once after installing, with "Don't show again" (PR #51) | AC-04-5 |
| Testers told their results apart only by file name, because both used the same songs (TA note) | In the release check, each phone uses its own account and song titles | Section 8.5 |

### 8.4 Alpha Test

**Results.** 19 of 20 scenarios were completed without help and none failed; one was not tested because there was no test song without a keyboard. The mean SUS score was 83.8 (77.5, 87.5, 80.0, 90.0). Testers rated the accuracy of their own instrument's score 4, 4, and 5 (one answered "mostly well transcribed"), and the fit of the generated part 5 and 3 (one answered "fits fairly well but a bit simple"). The three testers who checked the guitar count found it matched the recording. All four would use ROCKY instead of their current method, at least for songs without published scores.

**Setting (November 30, 2026).** Four students from other teams, assigned by the course, tested the One Store build in class with the gpu22 server processing up to four songs at a time. Each tester ran five scenarios based on AT1–AT7, filled in the System Usability Scale (SUS) and five questions, and left comments. Details are in Section 5.2 of the [Testing Documentation](Testing-Documentation).

| Alpha finding | Change | Requirement |
|---|---|---|
| Some piano passages are hard to play with two hands; chords could be used to correct wrong notes (testers 1, 2) | Keyboard notes are ranked against chords estimated from the audio (PR #83); one two-hand grand staff (PRs #56, #74) | NFR-05, US-04 |
| Tap a place on the score to move playback there (tester 3) | Tap a bar to play from there (PR #77) | AC-06-5 |
| Processing feels slow (testers 2, 3) | Four songs at a time (PR #50); stage times recorded for every job (PRs #68, #69) to report waiting and processing time separately | NFR-04 |
| Scores are usually read on a tablet or paper; PDF export would help (tester 4) | Two pages on wide screens (PR #52). Export stays out of scope | AC-04-6, Section 9 |
| "Personal practice → keyboard" could be read as an accompaniment score for the whole song (tester 4) | Open; to be reviewed with the beta feedback | Section 9 |
| One network error at the start of a scenario although data was on (tester 3) | A lost connection cancels the song with a clear message (AC-15-4); the event is recorded in the beta telemetry | AC-15-4 |
| The star ratings could not compare the three guitar-count models (one rating) | One default model for new jobs (PRs #75, #76) | US-03 |

### 8.5 Beta Test

**Result: Conditional Go.** All 22 songs completed with no crash, but 8 of 12 users obtained a score (criterion 80%) and only 2 results were rated.

The beta ran from December 7 to 11 with One Store release v1.11 and the gpu22 server, for recruited university band-club members and in-class testers. Before the release (December 5–6), team members installed the store build and ran AT1, AT6, and AT7 on their own phones with their own accounts; this release check found the background cancellations and random sign-outs that PR #93 fixed before the beta. During the week, team members took turns watching the server and the problem reports. The questions, metrics, and privacy rules are on the [Beta Testing Plan](Beta-Testing-Plan) page.

**Results (December 7–11).** From the server database (read on December 12, accounts by number only) and Crashlytics; the full analysis and the release decision (Conditional Go) are in the [Release Readiness Report](Release-Readiness-Report).

| Measure | Value | Criterion (Beta Testing Plan) |
|---|---|---|
| Active accounts | 12 (10 signed up during the week); no team account was active | – |
| Users who obtained a complete score | 8 of 12 (67%); the 4 others stopped before choosing a file | ≥ 80%: not met |
| Jobs | 22 (16 band mode, 6 personal mode); all completed, none failed, rejected, or cancelled | ≥ 90% success: met |
| Processing time, normalized to a 3-minute song | Median 4.2 min, 90th percentile 6.5 min (NFR-04) | ≤ 10 min: met |
| Valid outputs and playable parts | 22 of 22 complete jobs with valid MIDI, PDF, and GP5 files; 56 of 56 guitar, bass, and keyboard parts playable by the T6 rules | ≥ 95%: met |
| Server | 6,233 API requests with no server error (5xx); health check answered in 99.9% of 5-minute slots | ≥ 95% availability: met |
| App crashes and ANRs | 0 and 0 | – |
| Ratings and problem reports | 2 ratings, both 5 stars; 0 problem reports | ≥ 10 ratings: not met |
| Leaving during processing | 3 users left the app 14 times while a song was running; every song finished and was saved to the Library (AC-08-2) | – |

One Major bug was found: a score shared to a band opened blank for the other members. It was fixed and deployed on December 8 (PR #111, AC-13-1). The two unmet criteria lead to the two conditions for a non-beta release in the Release Readiness Report: ask for a rating where users will see it, and guide the step from choosing instruments to choosing a file. The progress bar fell behind during transcription and caught up at the end (AC-15-1); the stage weights are to be adjusted from the beta stage times.

## 9. Scope Boundaries and Pending Decisions

| Confirmed for initial release | Still to decide / refine |
|---|---|
| Full-length MP3, WAV, FLAC, and OGG inputs, including live and cover versions; rejection of recordings that are too short, nearly silent, or have almost no band-instrument sound; a notice that songs not played by band instruments may give poor results; personal mode (one instrument) and band mode (keyboard, bass, drums, and one or two guitars); automatic detection of the original instruments; as-recorded transcription for selected instruments found in the original; generated parts, labeled AI-generated, for selected instruments the original lacks; two-guitar separation, compression, and second-guitar generation; one generated guitar when the original has none and two are requested; individual and ensemble scores; TAB for guitar/bass; synthesized audio playback; progress tracking, notifications, failure reasons, and cancellation with a clear message when the connection is lost; background processing and retention of in-progress requests while the app stays in the background; terms agreement and onboarding; sign-up, sign-in, and sign-out; a Library that keeps every completed result; bands of up to eight members with invite codes, several instruments per member, and one shared library per band; per-user results; key change; result ratings; server-side cancellation; Korean and English interface. Added in Iteration 5: access through a public HTTPS address without USB or a laptop, distribution through One Store; up to four songs at a time; a Library and profile settings that follow the account, with one phone per account; email verification, password reset, and account deletion; in-app problem reports; two-page view on wide and foldable screens; tap a bar to play from there; chord symbols (PL-08); a two-hand keyboard score; playback audio kept for 24 hours. Added after v0.5: songs that finish while the app is in the background or closed are saved to the Library by the server; terms accepted on the sign-up form; daily server database backups. | Default style of generated parts (simpler or richer; also raised in the alpha test); drum notation (hi-hat pedal, ride, toms) and its owner; showing which recording a score was made from; whether the owner can stop sharing a song; keeping in-progress songs after signing out; the wording of "Personal practice → keyboard" (alpha tester 4); undo after deleting a score; account-based checks on the server's job and result requests (NFR-07). |
| Out of scope: re-arranging a song for a smaller lineup, except compressing two original guitars for a one-guitar band (other instruments of the original that the band lacks are not redistributed to other parts); entering the original lineup or regenerating with another guitar count; exporting score files or saving them to the phone (requested again in the alpha test, kept out of scope for the beta); uploading several songs in one request; lyric alignment in the score; score editing; difficulty adjustment; source-separation backing tracks; band roles per member; preprocessing for live recordings (crowd-noise removal evaluated and not adopted, Section 8.1). | Known limitations: songs not played by band instruments can give poor results; automatic guitar-count detection can be wrong, and there is no way to correct it in the app; palm mutes, the original artist's chord shapes, and solo fingering are not reproduced; parts can still switch between instruments mid-song; the timing stage assumes one tempo and meter for the whole song (except an intro in its own meter), and the result screen warns about this; chord names are not checked against reference chords; processing takes about 5 to 10 minutes per song; playback audio is deleted 24 hours after completion; results completed before a notation change keep their old PDFs unless they are published again; a closed app shows no notification when its song completes; the server checks job and result requests by job ID and the app key, not by account (NFR-07). |

Development context (not a user-facing requirement): the app sends the mode and the requested lineup to a server. The server separates the recording into instrument tracks, rejects unsuitable input, decides which requested instruments are in the original, transcribes the tracks, corrects the beat and bar grid and aligns notes to it, prepares playable guitar, bass, and keyboard parts, generates parts the original lacks and aligns them to the same beats, and publishes PDF, MIDI, and MP3 files with chord names. The earlier M2M arrangement approach was dropped because it altered the original riffs and fills. Technical details are in the [Design Documentation](Design-Documentation), and evaluation details are in the [Testing Documentation](Testing-Documentation).
