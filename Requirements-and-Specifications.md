# ROCKY — AI-Powered Band Scores

Team 03 · 영양실조 \| Version 0.4 \| November 20, 2026

## 1. Document Revision History

| Version | Date | Major changes |
|---|---|---|
| 0.1 | 2026-10-09 | Initial requirements reflecting the confirmed band-arrangement scope, full-song 4/4 support, account-based arrangement library, and planned musician evaluations. |
| 0.2 | 2026-10-23 | Narrowed the scope from re-arranging any song for any lineup to band songs only: parts in the original are transcribed as recorded, and only selected instruments absent from the original are generated. Rewrote US-03 and NFR-02 accordingly; added US-11 (sign-up and sign-out), US-12 (form a team), US-13 (share a song with my team), labeling of AI-generated parts, and NFR-10 (per-user results, except songs shared with the owner's team); reordered US-01/US-02 so the lineup is chosen before upload, as in the app; added a survey-findings section (48 respondents) mapped to requirements; added Iteration 2 implementation status and planned improvements (multi-song upload, per-song progress, browsing while processing, background processing, key change); updated the wireframe, scope boundaries, and validation plan. Removed the 4/4-only input restriction, which came from the dropped arrangement model. |
| 0.3 | 2026-11-06 | Connected the requirements to the working app, server, and final pipeline. Added US-14 (enter the original lineup) and US-15 (track progress while using the app, from PL-02 and PL-03). Added one or two guitars to US-01 and two-guitar handling to US-03. Rewrote US-07 and US-10 for server-side accounts and results; rewrote US-09 to cover sharing and saving PDF and MIDI files; replaced team member lookup with invite codes in US-12 and made one shared library per band the target of US-13. Fixed the input to MP3 and WAV, replaced the band-song restriction with a notice on the upload screen, set the latency target, redefined lineup fidelity for guitar counts, and revised the access-control and device requirements. Added PL-07 (cancel removes queued GPU work) and removed PL-01 (multi-song upload) and PL-05 (key change). Added live and cover versions to the scope, and moved key change, lyric alignment, and score editing out of scope. Redrew the wireframe with transition arrows and failure handling, and updated the evaluation set, musician evaluation, and scope. Selected seven user stories for UAT and linked them to the requirements. |
| 0.4 | 2026-11-20 | Applied the results of the written musician evaluation (12 answers on three songs) and the in-class UAT (November 16). Removed the original-lineup input: ROCKY now decides from the recording which parts are transcribed and which are generated, and US-14 (enter the original lineup) and the regenerate-with-another-guitar-count option were dropped. Added a personal practice mode (US-16) next to band mode, score ratings (US-17), and key change (PL-05, now implemented). Removed exporting and saving score files to the phone (US-09). Added terms agreement and onboarding slides to US-11 and removed the email verification code and the instrument question from sign-up; members now choose one or more instruments when they create or join a band, band roles were removed, and a band has at most eight members. Completed results are now saved to the Library automatically. Server failures are reported and removed from the progress list; retry is offered for connection problems. When no guitar is found in the original and two guitars are requested, one guitar is generated with a notice. Inputs now also include FLAC and OGG, and recordings that are too short, nearly silent, or have almost no band-instrument sound are rejected. Moved the server-side account and band database and server-side cancellation to implemented; the personal Library is still kept on the phone. Added the musician-evaluation results and the changes made in response (Section 8.2), the UAT results (Section 8.3), updated the UAT wording with the reasons for each change, and replaced the wireframe with numbered screens of the current app and a description of the transitions and failure handling. |

## 2. Project Abstract

ROCKY is an Android application that turns a recording of a band song into rehearsal-ready scores. University band clubs often spend hours transcribing parts by ear, and a member whose instrument is not in the original song usually sits out. In band mode, a user selects the band's lineup of keyboard, one or two guitars, bass, and drums and uploads a full-length recording. ROCKY decides from the recording which instruments the original uses, transcribes each selected instrument that appears in the original as recorded, and generates a fitting part, marked as AI-generated, for each selected instrument the original lacks. When guitar counts differ, it compresses two guitars into one playable part or generates a second guitar. In personal mode, a player picks one instrument and receives only that score. Users receive scores with tablature for guitar and bass, follow processing while using the app, listen to synthesized audio while reading a score, change the key, rate a result, find every completed result in their Library, and share results with their band.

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

ROCKY combines uploaded-audio analysis with as-recorded transcription of every band part and generation of parts the original lacks, delivered as playable notation. The table summarizes the primary product emphasis of the comparable services; ROCKY entries describe functionality in the Iteration 4 app.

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

The following user stories describe the mandatory release scope. Every story has a testable Given–When–Then acceptance scenario. Acceptance criteria check that the right parts are delivered in the right form; transcription accuracy and the musical quality of generated parts are assessed separately (Section 8). Section 5.1 reports what the Iteration 4 app implements.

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
> **AC-03-4:** Given the server cannot complete the request, when the job fails, then the app shows the failure reason in a pop-up and removes the song from the progress list, so that I can start a new request; it never shows a misleading completed result. Connection failures between the app and the server offer a retry instead (AC-15-4).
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
> **AC-04-5:** Given I open a result for the first time, when the score screen appears, then a five-page guide explains the instrument choices, the AI-generated mark, and the other controls; I can skip it and reopen it later from the ⋮ menu.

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

### US-07 Find and Reopen a Result

As a registered user, I want every completed result to be kept in my Library, so that I do not lose it and do not need to rerun expensive inference for each rehearsal.

> **AC-07-1:** Given a song I submitted completes while I am signed in, when I open the Library, then the result appears there with its lineup and available scores without a separate save step, and the progress tab marks the song as completed.
>
> **AC-07-2:** Given a result is in my Library, when I reopen it, then its previously generated outputs are displayed without automatically rerunning the pipeline.
>
> **AC-07-3:** Given a result is in my Library, when I sign out and sign back in with the same account, including on another device, then the same result opens from my Library.
>
> **AC-07-4:** Given a result is in my Library, when I rename or delete it, then the Library shows the new title or no longer lists it.

### US-08 Retain an In-Progress Request

As a registered user, I want to leave and reopen the app while my request is processing, so that my request and eventual result are not lost.

> **AC-08-1:** Given the server has accepted a job, when I leave the Android app while it stays in the background and later return to it, then I can see the job status and access its result after completion.

*Scope: "leave" means the app is no longer on screen but is still in the background (for example, the home button or switching apps). This story does not cover the app being removed from the background (swiped away from recent apps or ended by the system); in that case the server keeps processing, but the app loses its job list. If I sign out while a song is still processing, the app warns me first that the song in progress will stop and disappear, while completed results stay in the Library.*

### US-09 Export and Save Scores (removed in v0.4)

Removed from the release scope by a team decision on November 13. Results are opened only inside the app, through the Library (US-07) and the band's shared library (US-13). Exporting files is listed as out of scope in Section 9.

### US-10 Sign In to My Library

As a registered user, I want to sign in to my account, so that my results remain associated with me.

> **AC-10-1:** Given valid account credentials are provided, when I sign in, then the app opens with my account and my account-linked Library is available.
>
> **AC-10-2:** Given authentication fails, when I try to sign in, then the app shows an error without revealing another user's results.

### US-11 Create an Account and Sign Out

As a new user, I want to create an account with a nickname, and to sign out when I am done, so that my results are kept under my own account.

> **AC-11-1:** Given I enter a valid email, password, password confirmation, and nickname, and agree to the required terms, when I submit the sign-up form, then my account is created and I am signed in.
>
> **AC-11-2:** Given the email or nickname is already registered, or a field is invalid, when I submit the sign-up form, then the app shows an error on that field and does not create an account.
>
> **AC-11-3:** Given I am signed in, when I sign out, then the app returns to the sign-in screen and my Library is not accessible until I sign in again.
>
> **AC-11-4:** Given I open the app for the first time, when the terms of use are shown, then I must agree to continue; if I do not agree, the app closes.
>
> **AC-11-5:** Given I agreed to the terms, when the onboarding slides are shown, then I can page through them, skip them, or choose not to see them again, and I can reopen them later from the home screen.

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
> **AC-13-5:** Given I am in the Library, when I select one or more songs, then I can share them with my band or delete them; the menu of each song offers renaming.

### US-14 Enter the Original Lineup (removed in v0.4)

Removed by a team decision on November 13. In the heuristic evaluation, the original-lineup screen looked the same as the band-lineup screen and made users recall the original instruments. ROCKY now decides from the recording which instruments the original uses (US-03). The option that replaced it, regenerating a result with a different original guitar count, was also removed on November 18: in the UAT, having to choose the same file again was confusing, and the team decided to rely on the detection and treat wrong guitar counts as a limitation of the model (Section 9).

### US-15 Track Progress While Using the App

As a band member, I want to see each song's progress while I use other screens, so that I know when each result will be ready and can continue using the app.

> **AC-15-1:** Given a song is processing, when I open the progress tab, then the song is listed with its current stage and percentage.
>
> **AC-15-2:** Given a song is processing, when I move to another tab, then processing continues and I can use that tab.
>
> **AC-15-3:** Given a song is waiting for the GPU or for another song, when I open the progress tab, then the app shows "waiting" and the number of songs ahead of it.
>
> **AC-15-4:** Given a song failed because of a connection problem between the app and the server, when I choose retry, then the app sends the request again.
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

### 5.1 Iteration 4 Implementation Status

The Iteration 4 Android app ([`app/my-band`](https://github.com/snuhcs-course/swpp-2026-project-team-03/tree/app/my-band)) uploads real songs to the ROCKY server, which processes them on a GPU through the final pipeline. Accounts, bands, songs shared with a band, and ratings are stored in the server database; the personal Library list and the downloaded result files are kept on the phone. The demo song and demo results were removed. Live processing still needs the phone to be connected to a laptop over USB, and that laptop must stay connected to the server; a public address that works without USB is on the [`deploy/public-access`](https://github.com/snuhcs-course/swpp-2026-project-team-03/tree/deploy/public-access) branch, which is not merged, and the laptop must still stay on.

"Changed after UAT" marks behavior the team decided on November 18 after the in-class UAT. These changes were merged into `app/my-band` on November 20 (PR #27). Their server-side parts (profile photos, several instruments per member, rating comments, and the one-guitar notice) go live when the server is deployed again, and the pipeline change for AC-03-8 is in [PR #29](https://github.com/snuhcs-course/swpp-2026-project-team-03/pull/29), which is not merged yet (as of November 20).

| Story | Status in Iteration 4 |
|---|---|
| US-01 | Implemented, including the mode choice and one or two guitars. |
| US-02 | Implemented, including title editing and rejection of short, silent, and non-band inputs. Changed after UAT: corrupted, non-audio, and 30-second-or-shorter files are rejected in the app before uploading. |
| US-03 | Implemented, including automatic detection of the original instruments and separate Guitar 1 and Guitar 2 scores. Changed after UAT: server failures are removed from the list with a pop-up (AC-03-4), and one guitar is generated with a notice instead of failing (AC-03-8; app done, pipeline in PR #29, not merged). |
| US-04 | Implemented for full-band and per-instrument PDF scores. Changed after UAT: page swiping and the fixed instrument grid (AC-04-3, AC-04-4). |
| US-05 | Implemented in guitar and bass PDF scores. There is no separate TAB screen. |
| US-06 | Implemented for full-band and per-instrument synthesized audio, including position-preserving part changes. Score following is partly done: in the full-score view the highlighted bar is one bar off the audio, and personal mode follows line by line instead of bar by bar (fix in progress). Changed after UAT: personal mode plays the chosen instrument instead of the original recording. |
| US-07 | Partial. Reopening, renaming, and deleting work on the same phone; the Library list is kept on the phone, so AC-07-3 on another device is not met. Changed after UAT: automatic saving on completion (AC-07-1); until then, a result had to be saved from the score screen menu. |
| US-08 | Implemented for an app that stays in the background. Changed after UAT: the warning when signing out during processing (Screen 20). Keeping in-progress songs after signing out is not implemented. |
| US-09 | Removed. |
| US-10 | Implemented with the server database. |
| US-11 | Implemented with the server database, including terms agreement and onboarding slides; the email verification code was removed. Changed after UAT: sign-up no longer asks for an instrument. |
| US-12 | Implemented with the server database, including the eight-member limit. Changed after UAT: several instruments per member (including vocals) instead of one band role, preselection of my instrument in shared songs, and profile photos in the member list (server side pending deployment). |
| US-13 | Implemented with the server database, including the block on personal-mode results. Changed after UAT: selection mode in the Library (AC-13-5); sharing was previously only in the score screen menu. |
| US-14 | Removed. |
| US-15 | Implemented, including notifications. Changed after UAT: retry only for connection problems (AC-15-4), and queued songs show "waiting". |
| US-16 | Implemented. Changed after UAT: removal of the instrument choices and of the original-recording playback (AC-16-2, AC-06-4), and the "{song title}_{instrument}" name. |
| US-17 | Implemented with the server rating API. Changed after UAT: the rating page after the last score page and the optional comment (server side pending deployment). |

### 5.2 Planned Improvements (Not Mandatory)

The team plans the following improvements. They are not part of the mandatory release scope above and may change. PL-05 (key change) returned in this version because it was implemented.

**PL-04 Process in the Background.** As a band member, I want processing to continue while the app is in the background, so that I can use other apps while I wait. *Status: implemented (see US-08).*

> **AC-PL-04-1:** Given songs are processing, when I move the app to the background and later return to it, then processing has continued and the progress screen shows the current progress.

**PL-05 Change the Key.** As a band member, I want to change the key of a completed result, so that we can play it in a key that suits our singer. *Status: implemented.*

> **AC-PL-05-1:** Given a completed result is open, when I choose a new key, then ROCKY produces the scores and audio of that result in the new key.

**PL-07 Cancel Server Processing.** As a band member, I want cancelling a song to stop its server work, so that the GPU becomes available for other songs. *Status: implemented.*

> **AC-PL-07-1:** Given a song is queued or processing, when I cancel it, then the server removes it from the queue or stops its GPU work.

**PL-08 Chord Symbols.** As a guitarist or keyboardist, I want chord names above each bar, so that I can see the harmony at a glance. *Status: planned, not implemented. Four answers in the written evaluation asked for it (Section 8.2), and a heuristic evaluator also suggested it.*

> **AC-PL-08-1:** Given a completed result is open, when I open a guitar or keyboard score, then each bar shows the chord name above it.

## 6. Non-functional Requirements

Requirements below are testable where possible.

| ID | Category | Requirement / verification |
|---|---|---|
| NFR-01 | Input scope | Accept decodable MP3, WAV, FLAC, and OGG audio of full-length songs, including live and cover versions. ROCKY is designed for band songs, i.e., songs whose instrumental parts are played by keyboard, guitar, bass, and/or drums; songs played only by these instruments, such as a piano or guitar solo, are processed. Recordings shorter than 30 seconds, nearly silent recordings, and recordings with almost no band-instrument sound (for example, speech or everyday noise) are rejected right after source separation, with the reason, so that they do not occupy the GPU. |
| NFR-02 | Lineup fidelity | Functional tests shall verify all 23 possible non-empty band-mode lineups (keyboard, bass, and drums each on or off, with zero to two guitars) and the five personal-mode choices (keyboard, bass, drums, one guitar, two guitars). Delivered parts must match the requested lineup, selected instruments found in the original must be transcribed, and selected instruments not found in the original must be generated and labeled AI-generated. The guitar cases 2→2, 2→1, 1→1, 1→2, 0→1, and 0→2 (one generated guitar with a notice) shall each be verified, where the first number is the guitar count ROCKY found in the original. |
| NFR-03 | Processing robustness | Accepted jobs persist server-side if the Android app closes; successful outputs can be recovered through the user account. A PDF-stage failure is retried by the server up to three times before it is reported. |
| NFR-04 | Performance | A 3-minute song shall complete within 10 minutes, measured from the start of processing with a GPU available. Time spent waiting for a free GPU is reported separately. Record median, 90th-percentile, and failure rates for complete song processing. In the survey, 31 of 48 respondents would wait 10 minutes or more, and 5 would wait 5 minutes or less. |
| NFR-05 | Musical usability | Transcription is evaluated against reference MIDI. After TAB and keyboard processing, delivered parts, including generated parts, shall contain no onsets one player cannot play and no notes outside the instrument range, and their notes shall lie on the same beat grid as the transcribed parts. Scores must be evaluated for physical playability, rhythmic legibility, musical fit, and rehearsal readiness using a consistent musician evaluation protocol. |
| NFR-06 | Output integrity | Generated PDF documents must open and contain parts for the intended instrument(s); audio must correspond to the saved result. |
| NFR-07 | Access control | Only the account owner and, for shared songs, members of the owner's band may open a saved result in the app; account and band requests to the server require the user to be signed in. Passwords are never stored in plain text. After a job completes, the server deletes the uploaded audio and separated stems and keeps only the result files. Results of a deleted Library entry must also be removed from the server. |
| NFR-08 | Device compatibility | Core workflows shall be tested on Android 13 on the team's Galaxy phones (Galaxy S22 and S23 Ultra were used in the UAT). The app supports Android 8 (API 26) and later. Text and controls must not be cut off on these screens. |
| NFR-09 | Resource reuse | Opening a saved result does not trigger new AI inference; repeat-request caching, if provided, must distinguish source audio and lineup settings. |
| NFR-10 | Per-user results | Each user's results are stored separately. A result generated for one user is never reused or shown for another user, even when the same song and lineup are requested, unless the owner has shared that song with their band (US-13). |

**Changes from v0.3 and current gaps**

| ID | Change from v0.3 | Reason and current gap |
|---|---|---|
| NFR-01 | Added FLAC and OGG, and rejection of short, silent, and non-band recordings. | The team accepts FLAC and OGG in addition to MP3 and WAV; M4A is not accepted. Non-band input was the only major (severity 3) issue in the heuristic evaluation. Rejecting it right after separation ends the job in about 20 seconds and frees the GPU. |
| NFR-02 | Added personal-mode choices; the original guitar count now comes from ROCKY's detection; 0→2 now generates one guitar. | The original-lineup input was removed (US-14), so the user can no longer be blocked before processing when the original has no guitar (AC-03-8). |
| NFR-03 | Added the automatic PDF retry. | PDF failures in deployment tests came from network errors while installing the PDF tools; the tools are now installed from files kept on the server volume, and the server retries. |
| NFR-04 | Unchanged target. | On the Iteration 4 pipeline a song takes about 5 minutes when the GPU is free; the median and 90th percentile required here have not been measured yet. In the UAT, two testers submitted songs at the same time and one found the wait long, because the second song waits for the GPU. |
| NFR-05 | Generated parts must also meet the playability limit and lie on the beat grid. | Generated parts skipped beat alignment and the two-hand limit; the generated piano of Sweet Child O' Mine had up to 12 notes starting together (Section 8.2). |
| NFR-07 | Account and band requests now require signing in. | Accounts and bands are now on the server, and deleting a Library entry also deletes its server files. In the UAT, a tester could not see results of a band they had not joined. The app shows only the user's own and band results, but the server's job and result requests are checked by job ID and the app key, not by account (Design Documentation); this must change before any public deployment. |
| NFR-08 | Added the no-cut-off condition. | UAT testers found text cut off on the Galaxy S22 and S23 Ultra. |

## 7. User Interface Requirements

The Android UI must make the path from choosing a mode to scores clear. Screens and transitions must specify both valid user actions and recoverable failures. The bottom tabs are Home, In Progress, Library (the Storage tab in the Design Documentation), and My Band. Figure 1 shows the screens of the current app; the transitions and failure handling are described in Section 7.2.

**Figure 1. Screens of the Iteration 4 app (numbered 01–20)**

![ROCKY Iteration 4 screens](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-03/images/ROCKY-screens-v0.4.png)

The numbers in parentheses below refer to the screens in Figure 1.

### 7.1 Screen Specifications

| Screen | Key actions | Validation / failure handling |
|---|---|---|
| Terms of use (first launch) | Agree to the terms to continue. | Without agreement the app closes. |
| Onboarding slides (19) | Page through four slides; skip; do not show again. Reopened from the home screen. | — |
| Sign-in / sign-up / profile (15, 20) | Sign in; sign up with email, password, nickname, and the required terms; edit nickname and photo; sign out (with a warning if a song is still processing). | Sign-in errors; sign-up field errors and duplicate email/nickname. |
| Home (18) | Choose personal mode or band mode; expand "How ROCKY makes scores" (the expanded text scrolls into view). | — |
| Personal instrument choice (17) | Choose one instrument in a 2×2 grid; set one or two guitars. | Choosing another instrument replaces the previous one; two or more instrument types lead to band mode. |
| Band lineup selection (16) | Toggle keyboard, drums, bass, and guitar; set one or two guitars; continue to upload. | Block empty selection; Guitar 2 cannot be chosen without Guitar 1; the guitar notice and check marks must stay visible. |
| Upload (07, 08) | Select an MP3, WAV, FLAC, or OGG file; edit the title; start. | Corrupted, non-audio, or 30-second-or-shorter file: the reason is shown and another file can be chosen. A notice warns that songs not played by band instruments may give poor results. |
| In Progress (09, 10) | View waiting, running, and completed songs with stage, percentage, and time left; open a result; cancel. | Server failure: a pop-up with the reason, and the song leaves the list. Connection failure: retry. Notifications when the app is not on screen. |
| Score viewer (01–06) | Choose full band (band mode only) or a part in a fixed grid at the top; swipe through pages and pinch to zoom in the middle; play, pause, and follow the score at the bottom; open the menu for band sharing, key change, follow mode, and full screen; rate on the page after the last page. Generated parts carry an AI-generated label. | Indicate unavailable audio or files; personal-mode results cannot be shared; notice when only one guitar was generated (AC-03-8). |
| Library (11, 12) | List all completed results; reopen; rename from each song's menu; tap Select or long-press to select several songs and share them with the band or delete them. | Empty Library state. |
| My Band (13, 14) | Create or join a band by invite code and choose the instruments I play in it (piano, drums, bass, guitar, vocals); copy the code; view members with their instruments and profile photos; open the band's shared library; leave. | Invalid invite code; full band (eight members); sharing without a band prompts to create or join one. |

### 7.2 Transitions and Failure Handling

- **First launch:** terms of use → onboarding slides (19; Skip or Next, "do not show again") → sign-in. Without agreeing to the terms, the app closes.
- **Creating a score:** Home (18) → Personal practice → instrument choice (17), or Band → lineup selection (16) → Next → song upload (step 2 of 2) → Start → In Progress (09). The Next button stays disabled until an instrument is chosen; Guitar 2 cannot be chosen before Guitar 1; choosing a second instrument type in personal mode replaces the first.
- **Upload failures:** a corrupted or non-audio file (07) or a recording of 30 seconds or less (08) opens a dialog with the reason; "Choose another song" returns to the file picker, and nothing is uploaded.
- **Processing:** In Progress (09) shows the stage, percentage, and time left, or "waiting" with the number of songs ahead. When a song completes, its card shows that it was saved to the Library. If the server cannot make the score, a dialog (10) explains the reason and the song leaves the list; "Make a new one" starts a new request. A connection failure offers Retry.
- **Reading a result:** score viewer (01–04) → choose an instrument chip at the top, swipe pages, play at the bottom; ⋮ opens band sharing, key change, follow mode, and full screen. The first time, a guide (06) explains these controls; ⋮ "How to use" reopens it. After the last page, the rating page (05) appears; after the stars, an optional comment and Submit, then it disappears. Notices on the result screen: songs that are not band songs may give inaccurate scores (01); only one guitar was generated (03).
- **Library:** list (12) → tap to open, ⋮ to rename; Select or long-press → selection mode (11) → Delete from Library or Share with band. Personal-practice results cannot be shared.
- **Band:** My Band → New band or Join with code (13) → choose my instruments → Join. An invalid code or a full band (eight members) shows an error and the user does not join. The band page (14) shows the invite code (Copy), members, and shared scores.
- **Sign-out:** if a song is still processing, a warning (20) asks to confirm; Cancel keeps the user signed in.

## 8. Validation and Evaluation

### 8.1 AI Evaluation

The team declared the evaluation set and thresholds on 2026-11-03, before the runs. `eval/eval_set.csv` on `ml/eval-set` contains 129 cases: 12 RWC band songs for separation and transcription, 103 other RWC songs for a transcription baseline, and 14 commercial band songs for whole-pipeline and playability checks. Separation and transcription use the F1 metrics in Section 3.3 of the MuScriptor paper. Beat alignment moves notes to a 16th-note grid, so it is not judged by time-based F1. Generated parts have no reference answer, so they are evaluated with automatic metrics, playability checks, and human ratings. Thresholds and results are recorded in the [Testing Documentation](Testing-Documentation): T1–T3 passed in Iteration 3 on the RWC band songs, and T4–T6 passed in Iteration 4 on the 14 band songs.

| ID | Check | Pass if |
|---|---|---|
| T1 | Multi F1 with and without separation | The adopted separator beats no separation |
| T2 | Multi F1, BS-RoFormer against Demucs | BS-RoFormer is at least as high |
| T3 | Keyboard onset F1, BS-RoFormer against Demucs | BS-RoFormer is higher |
| T4 | Valid output on 14 band songs | 100% of songs |
| T5 | GPU stage time for a 3-minute song | 10 minutes or less |
| T6 | Unplayable onsets and out-of-range notes | 0 |

### 8.2 Musician Evaluation (Written Interviews)

**Method.** The team sent the scores and MIDI of three songs (Guns N' Roses "Sweet Child O' Mine", 적재 "우연을 믿어요", DAY6 "한 페이지가 될 수 있게") to band musicians, one per song and instrument (guitar, keyboard, bass, drums), with a 21-question written interview. Each musician received the original audio, the MIDI audio of all instruments, the full score, and the score of their own instrument. An answer counts only if the musician played the score on their instrument. Existing parts were judged by how well they reproduce the original, and generated parts by how well they fit the song. The materials were made on October 29 with the pipeline of that time (Demucs separation and Tabtify PDFs), so several findings were already addressed by later changes.

**Answers.** 12 answers came back. They cover 11 of the 12 song–instrument parts: there was no answer for the drums of "우연을 믿어요", and the keyboard part of "한 페이지가 될 수 있게" was answered twice. Each part was judged by one or two people, so the results show tendencies, not statistics.

| Song | Part | Score (1–5) | Time to fix before rehearsal | Main comments |
|---|---|---|---|---|
| Sweet Child O' Mine | Keyboard | 5 | Under 10 min | The generated piano plays only a single note (A) in places; asked for chord symbols. |
| Sweet Child O' Mine | Guitar | 4.5 | None | TAB is readable; the fingering jumps back and forth in bars 110, 111, and 136; asked for chord symbols. |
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

**Changes made in response.** The table maps each finding to the change and the requirement it affects. The team listened to the flagged passages again on the updated pipeline while making each change; the musicians have not re-rated the new results.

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
| Odd rest positions, uneven bar layout, no rhythm marks in TAB, broken header text | Two keyboardists, drums, 한 페이지가 될 수 있게 bass and guitar | PDFs are now drawn with alphaTab instead of Tabtify. Being finished. | NFR-06 |
| Half-step-down tuning not shown | Sweet Child O' Mine bass | The tuning is detected and written into the guitar and bass files. Whether the PDF shows it must be confirmed. | US-05 |
| Chord symbols above bars | Four answers (guitar and keyboard) | Planned (PL-08). | PL-08 |
| Guitar 1 and Guitar 2 split | 한 페이지가 될 수 있게 guitar | Felt natural; supports separate Guitar 1 and Guitar 2 scores (AC-03-5). | US-03 |
| Drum notation: hi-hat pedal marks, ride not distinguished from hi-hat, unidentified marks and toms | Both drummers | Not addressed; no owner yet. | Section 9 |
| Open and closed hi-hat alternating; half-time played as four beats | 한 페이지가 될 수 있게 drums | Not addressed (drum transcription). | Section 9 |
| Generated piano too sparse (a single repeated note) | Sweet Child O' Mine keyboard | Not decided: the default style of generated parts. | Section 9 |
| Bar count differs from another release of the song | Sweet Child O' Mine bass | Not decided: whether to show which recording the score was made from. | Section 9 |
| Palm mutes, the original artist's chord shapes, solo fingering | 우연을 믿어요 guitar | Hard to solve with rules; known limitation. | Section 9 |
| Lyrics in the score | Sweet Child O' Mine drums (optional) | Dropped for copyright reasons. | Section 9 |

One musician (the 한 페이지가 될 수 있게 guitarist) commented on the two-guitar split and found the division into Guitar 1 and Guitar 2 natural. The musicians did not evaluate whether ROCKY detects the number of guitars in the original correctly.

### 8.3 User Acceptance Test

The seven user stories below are the key stories for UAT. They were fixed at the end of Iteration 3, but the app's flow changed in Iteration 4, so the wording was updated to test the same goals in the current app. The reason for each change is in the last column. Pass conditions and test procedures are in the Acceptance Testing section of the [Testing Documentation](Testing-Documentation).

| ID | User story | Requirements | Change from v0.3 and reason |
|---|---|---|---|
| AT1 | Choose a mode and the instruments (personal mode) or the band lineup (band mode), upload a song, and receive scores | US-01, US-02, US-03, US-16, NFR-04 | The original-lineup step was removed (US-14), and personal mode was added. Pass conditions are unchanged: a score for every selected part, and a 3-minute song within 10 minutes. |
| AT2 | Receive a part for an instrument in our lineup that the original lacks | US-03, US-16 | Unchanged. In personal mode, the chosen instrument is generated if the original lacks it. |
| AT3 | Receive parts for a band with two guitars | US-01, US-03 | The original guitar count is now decided by ROCKY, not entered. The regenerate option tested in the November 16 UAT was removed afterwards (US-14). |
| AT4 | Follow progress while using other screens; on failure, see the reason and retry or start again | US-03, US-15 | Retry is offered only when it can succeed; otherwise the app offers a new request. |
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

## 9. Scope Boundaries and Pending Decisions

| Confirmed for initial release | Still to decide / refine |
|---|---|
| Full-length MP3, WAV, FLAC, and OGG inputs, including live and cover versions; rejection of recordings that are too short, nearly silent, or have almost no band-instrument sound; a notice that songs not played by band instruments may give poor results; personal mode (one instrument) and band mode (keyboard, bass, drums, and one or two guitars); automatic detection of the original instruments; as-recorded transcription for selected instruments found in the original; generated parts, labeled AI-generated, for selected instruments the original lacks; two-guitar separation, compression, and second-guitar generation; one generated guitar when the original has none and two are requested; individual and ensemble scores; TAB for guitar/bass; synthesized audio playback; progress tracking, notifications, failure reasons, and retry after connection failures; background processing and retention of in-progress requests while the app stays in the background; terms agreement and onboarding; sign-up, sign-in, and sign-out; a Library that keeps every completed result; bands of up to eight members with invite codes, several instruments per member, and one shared library per band; per-user results; key change; result ratings; server-side cancellation; Korean and English interface. Planned, not mandatory: chord symbols (PL-08). | Server access without a running laptop, and distribution of the APK; several users sharing one GPU per workspace; keeping in-progress songs after signing out; a Library that follows the account to another phone; default style of generated parts (simpler or richer); drum notation (hi-hat pedal, ride, toms) and its owner; showing which recording a score was made from; preprocessing for live and cover recordings (crowd-noise removal models are being reviewed); whether the owner can stop sharing a song. |
| Out of scope: re-arranging a song for a smaller lineup, except compressing two original guitars for a one-guitar band (other instruments of the original that the band lacks are not redistributed to other parts); entering the original lineup or regenerating with another guitar count; exporting score files or saving them to the phone; uploading several songs in one request; lyric alignment in the score; score editing; difficulty adjustment; source-separation backing tracks; band roles per member. | Known limitations: songs not played by band instruments can give poor results; automatic guitar-count detection can be wrong, and there is no way to correct it in the app; synthesizer sounds can be separated into the "other" track and then not transcribed; palm mutes, the original artist's chord shapes, and solo fingering are not reproduced; parts can still switch between instruments mid-song; the timing stage assumes a single tempo and meter for the whole song; the Library list is kept on the phone. |

Development context (not a user-facing requirement): the app sends the mode and the requested lineup to a server. The server separates the recording into instrument tracks, rejects unsuitable input, decides which requested instruments are in the original, transcribes the tracks, aligns notes to beats and bars, prepares playable guitar, bass, and keyboard parts, generates parts the original lacks and aligns them to the same beats, and publishes PDF, MIDI, and MP3 files. The earlier M2M arrangement approach was dropped because it altered the original riffs and fills. Technical details are in the [Design Documentation](Design-Documentation), and evaluation details are in the [Testing Documentation](Testing-Documentation).
