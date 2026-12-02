# Live-Audio Preprocessing (Crowd Removal) — AI Module Evaluation

> **Status:** exploratory evaluation, run 2026-11-19 – 2026-11-22 and reported in Iteration 5 ([Testing Documentation](Testing-Documentation), 3.2).
> **One-line outcome:** Feeding crowd-removed audio to the pipeline did **not** improve transcription overall (original audio better in 5 of 8 judged windows, crowd-removed better in 2). Dropping notes inside crowd-only seconds also removed real playing in about half of the checked cases. **Decision: keep the current pipeline; no live-audio preprocessing for now.** Thresholds were *not* declared before this run (see §2.4).

---

## 1. Background

ROCKY users may upload audio ripped from live-performance videos. Cheering, applause and sing-alongs can leak into the BS-RoFormer stems and be transcribed as notes. We evaluated whether adding a crowd-removal model in front of the current pipeline helps.

Pipeline under test (unchanged except for the input):
`normalized WAV → BS-RoFormer SW (6 stems) → MuScriptor per stem → note gate → Beat This! alignment → …`

Crowd-removal model: **Mel-Band RoFormer Crowd** (aufr33 & viperx, checkpoint `mel_band_roformer_crowd_aufr33_viperx_sdr_8.7144.ckpt`), which outputs a `crowd` stem; everything else is `original − crowd`.

---

## 2. Plan

### 2.1 Evaluation set

84 audio files + 3 reference recordings. The list, labels and source URLs are in [`ml/eval/live_crowd_eval/manifest.csv`](https://github.com/snuhcs-course/swpp-2026-project-team-03/tree/ml/live-crowd-eval/ml/eval/live_crowd_eval) (branch `ml/live-crowd-eval`), together with the scripts, result tables and listening sheets. Audio files are **not** committed because they are copyrighted YouTube material for internal testing only; `fetch_wav.py` re-downloads them.

| Group | IDs | Count | Content | Source |
|---|---|---|---|---|
| Live | L01–L20 | 20 | Live performances with varied crowd conditions (strong cheering, sing-along, applause, TV studio audience, no audience, rehearsal-room cover, festival fancam) and varied line-ups (3–4 instruments, 1–2 guitars, with/without keys) | YouTube |
| Studio control | S01–S10 | 10 | Studio versions of 10 of the L songs (S05, S06 = team's existing test files) | YouTube official channels / team files |
| Live pair | P01–P08 | 8 | Live versions of songs in the team's existing `band_songs` set | YouTube |
| Studio (clean) | B01–B27 | 27 | Team's existing `band_songs` studio files | Team files |
| Non-band | N01–N19 | 19 | Non-band inputs ≥ 30 s from `nonband/accept` and `nonband/reject` (street recordings, sound effects, theatre music) | Team files |
| Reference | R01, B13, B22 | 3 | Studio originals used as reference for windows 03, 05, 07 | YouTube / team files |

Each file was labeled with recording type, expected crowd level (strong / medium / weak / none) and expected line-up. Labels for the ambiguous live items were verified by listening (P03, P05–P08, L05, L07, S03); the rest are pre-listening estimates.

### 2.2 Conditions compared

| Condition | Input to the pipeline | Notes |
|---|---|---|
| **A** | Original audio | Current app behaviour |
| **B** | Model's "other" stem as written by `audio-separator` | **Discarded:** the package rescaled the whole file when its peak exceeded 1.0 (10 of 38 songs, −0.14 to −1.10 dB) |
| **C** | `original − crowd`, computed directly, saved as 32-bit float WAV | Intended crowd-removed input |
| **A2** | Original audio, second run | Determinism check (5 songs) |
| **Cm** | C, with notes starting in crowd-only seconds removed | Post-processing only |
| **Option 1** | A, with notes starting in crowd-only seconds removed | Candidate; rejected after §3.10 |

*Crowd-only second:* a 1-s frame where the crowd stem is ≥ 6 dB louder than `original − crowd` and the mix is above −60 dBFS. *Music second:* crowd stem ≥ 20 dB quieter than the music.

### 2.3 Ground truth & evaluation design

No note-level ground truth exists for live recordings, so four complementary methods were used:

1. **Objective proxies (all 38 L/S/P songs):** A–vs–C note agreement per instrument; note counts inside crowd-only vs music seconds.
2. **Blind listening test (4 raters: 수빈, 채연, 재욱, 순형):** 9 windows of 30 s where A and C differ most. Each window: the instrument stem separated from the original (reference) and the A/C transcriptions rendered with a General MIDI sound (GeneralUser GS), randomly labeled X/Y. Raters chose X / Y / similar. The answer key was kept outside the shared folder.
3. **Reference comparison** where a studio original exists:
   - Window 05 (P04, busking): the backing track is the studio MR of B13, aligned by chroma cross-correlation (constant offset −10.56 s across the song).
   - Windows 03 (L04 ↔ R01) and 07 (P08 ↔ B22): aligned by chroma DTW. Live tempo/arrangement differ from the studio version, so this is weaker evidence. B22 is the 1991 solo version while P08 is the 1988 band performance.
4. **Option 1 listening check:** for the 5 songs with the most A notes in crowd-only seconds (L01, L10, L13, L16, P03), the 76 removed notes were grouped into 10 time ranges, and one listener (수빈) judged from the original live audio whether the instrument was actually playing there (real / phantom / unsure). The full-song A and Option 1 MIDI and renders are in `analysis/demo_option1/`.

### 2.4 Assertion methods and thresholds

- Note match: same pitch and onset within ±50 ms (`mir_eval.transcription.match_notes`, offsets ignored); ±100 ms for DTW-aligned live windows. Octave-insensitive matches reported separately.
- Precision = matched / transcribed notes; recall = matched / reference notes; pitch-class similarity = cosine similarity of duration-weighted pitch-class histograms.
- Listening: majority vote per window; ties and "unknown" counted separately.
- **Thresholds:** none were declared before running this evaluation. This round is reported as exploratory. Proposed thresholds for a confirmatory run are listed in §5 and should be committed before that run.

### 2.5 Test settings

| Item | Value |
|---|---|
| Hardware | SGS gpu22 (node `ford`), NVIDIA A100-SXM4-40GB |
| Pipeline | `/data/pipeline/unified.py` as deployed on gpu22 — the deployment changed during the experiment; see §2.6 |
| Pipeline command | `unified.py <wav> <out> --original unknown --requested piano,drums,bass,guitar --bsroformer-models-dir /data/bsrofo/models --bsroformer-lib-dir /data/bsrofo/pylib --resume --no-publish` (same as the app server, PDF stage skipped) |
| Separator / transcriber | BS-RoFormer SW 6-stem (`bs-roformer-infer==0.1.5`), MuScriptor (`/data/model/model.safetensors`), seed 0 |
| Crowd model | `audio-separator==0.48.0` (installed without `diffq`), Python 3.11, torch 2.5.1 |
| Scripts | `ml/eval/live_crowd_eval/cluster/` (`run_all.sh`, `run_crowd.sh`, `crowd_sep.py`, `run_clean2.sh`, `make_clean2.py`, `run_repeat.sh`, `crowd_segments.py`, `crowd_secs.py`, …) and `ml/eval/live_crowd_eval/analysis/` (`compare_ab.py`, `mask_c.py`, `make_listen_final.py`, `compare_ref05.py`, `compare_ref_live.py`, `make_option1_demo.py`) |

### 2.6 Pipeline versions used

The gpu22 deployment changed three times during the experiment (times in KST, from the deployment backup folders and file timestamps on the volume).

| Deployment | Time | Recorded commit | Runs that used it |
|---|---|---|---|
| Last recorded before the experiment | 11/12 04:44 | pipeline `526faa9`, beat_align `c90dd53`, guitar_tab `640e843` | A, B (11/20 04:29–11:30) |
| `deploy-backup-20261120-measures` | 11/20 15:13 | not recorded | A2 (11/20 16:23–16:50) |
| `deploy-backup-20261120-incluster` | 11/20 16:52 | not recorded | C (11/20 20:36–11/21 00:56) |
| Current | 11/21 01:01 (`unified.py`), 11/21 16:20 (record) | pipeline `be66b3a`, beat_align `c90dd53`, guitar_tab `3ee835e` | Reference transcriptions R01, B13, B22 (11/21 21:20 onward) |

Whether deployments between 11/12 and 11/20 changed `unified.py` is not recorded; A and B are therefore attributed to the last recorded deployment with that caveat.

**Effect on the comparisons.** Between `526faa9` and `be66b3a`, the files that produce the compared notes did not change in ways that affect them: BS-RoFormer separation (`separate_bs_roformer.py`) is unchanged; the note-gate thresholds in `rule_gates.py` are unchanged (only the two-guitar stereo thresholds changed, 0.2/0.17 → 0.15/0.10); `transcribe_with_progress.py` gained an optional hook that saves decoder logits for the new guitar-count model. Empirically, A2 (after the 11/20 15:13 deployment) reproduced A exactly, and A-vs-C agreement on clean studio songs (e.g. S08 0.997, S09 0.991, S10 0.996) is as high as A-vs-B (S08 0.996, S09 0.992, S10 0.996), where A and B ran on the same deployment. A version effect on the per-stem notes is therefore unlikely, but it was not verified by re-running A on the current version. The two-guitar decisions reported in §3.5 used the thresholds of the deployment each run used.

---

## 3. Results

### 3.1 Runtime (A100 40 GB)

| Stage | Mean |
|---|---|
| Crowd separation | 32 s per song (≈ 7.7 s per minute of audio) |
| Pipeline, original input (A, 38 songs) | 344 s per song |
| Pipeline, crowd-removed input (C, 38 songs) | 357 s per song |

### 3.2 Song-level crowd score vs labels

Crowd score = crowd-stem energy / original energy over the whole song (dB).

| Label | Count | Range (dB) |
|---|---|---|
| Live, strong | 14 | −10.4 to −18.9 (P03: −23.6) |
| Live, medium | 6 | −11.4 to −20.6 |
| Live, weak | 6 | −19.9 to −28.5 |
| Live, no audience | 2 | −32.7, −41.3 |
| Studio (S + B) | 37 | 33 below −31; S03 −14.4, B02 −17.8, S02 −21.2, B08 −24.9 |
| Non-band | 19 | −0.3 to −67.3 |

The song-level score reflects song structure as much as crowd level (P08 scores high because of an 85-s applause/interview intro; P03 scores low because its sing-along is mixed with the band). Street recordings in the non-band set also score high, so **input rejection (`input_check`) must be run on the original audio**.

### 3.3 Per-second crowd detection

Detected crowd-only seconds matched the timestamps written down by a listener in every checked song (L05, L07, P03, P07, P08, S03). Crowd sounds *during* playing (sing-along, cheering over the band) are not flagged, which is the desired behaviour for masking. S03 (Coldplay "Fix You" official MV) turned out to end with live crowd audio; its 4 flagged seconds are correct. **No studio song had a falsely flagged second.**

### 3.4 Determinism and sensitivity

- A vs A2 (5 songs): identical notes, beats and tempo for every instrument → the pipeline is deterministic for identical input.
- Inaudible input differences change the output: in the first crowd-removed run (B), S04 and S07 differed from the original by only −43 / −47 dB, yet piano F1 (A vs B) was 0.81 for S04 and bass F1 0.75 for S07. Small A–C differences on individual songs should therefore not be over-interpreted.

### 3.5 A vs C agreement (median onset+pitch F1 by crowd level)

| Instrument | Strong (≥ −17 dB, 12 songs) | Medium (−17 to −26) | Clean (< −30) |
|---|---|---|---|
| Drums | 0.925 | 0.978 | 0.996 |
| Bass | 0.919 | 0.969 | 0.997 |
| Guitar | 0.821 | 0.945 | 0.963 |
| Piano | 0.831 | 0.858 | 0.881 |

Beat F-measure A vs C ≥ 0.92 for all songs; the 1- vs 2-guitar decision was unchanged in all 38 songs.

### 3.6 Notes inside crowd-only seconds

| | A | C | Cm |
|---|---|---|---|
| Crowd-only seconds (215 s total) | 136 | 290 | 0 |
| Music seconds (9,217 s total) | 177,448 | 179,132 | 179,132 |

C removed crowd-induced notes in 7 songs (e.g. L13 drums 16 → 0) but created new ones in 8 (e.g. P06 bass 0 → 161).

**Failure analysis — P06 (Green Day "21 Guns", 287–290 s):** after the band stops, a piano note decays under loud cheering. In A the cheering masks it and the bass stem is silent (−104 dB). In C the cheering is removed, the decay is exposed, BS-RoFormer routes it to the bass stem (−41 to −49 dBFS), and MuScriptor transcribes 161 notes of 0.13 s / velocity 100, including pitches outside the bass range. The note gate (−40 dB relative / −65 dBFS absolute) does not catch it. Listening confirmed the crowd stem contained no instruments. The same mechanism appears in A for S03 (piano decay transcribed as 4 bass notes). Masking crowd-only seconds removes both, but see §3.10 for what else it removes.

### 3.7 Blind listening test (A vs C, 4 raters)

| # | Song · instrument | 수빈 | 채연 | 재욱 | 순형 | Majority |
|---|---|---|---|---|---|---|
| 01 | L01 RHCP · bass | A | = | = | A | A |
| 02 | L12 Journey · bass | = | = | = | = | = |
| 03 | L04 White Stripes · guitar | A | C | ? | C | C |
| 04 | L04 White Stripes · bass | A | A | = | A | A |
| 05 | P04 busking · bass | A | C | ? | C | C |
| 06 | P05 Silica Gel · piano | A | C | A | C | tie |
| 07 | P08 무한궤도 · guitar | C | C | C | C | **C (4/4)** |
| 08 | L16 Killers · guitar | A | A | A | A | **A (4/4)** |
| 09 | P06 Green Day · bass | A | A | A | A | **A (4/4)** |

`=` similar, `?` undecided. Totals: A 17, C 10, similar/undecided 9.

**Limitation found:** the reference stem is not ground truth (it contains crowd and other leakage), so raters answered different questions in windows 05 and 06 ("silence is correct" vs "it caught nothing"). Window 06 was excluded: no member plays synth on video and a backing-track synth could not be confirmed by ear.

### 3.8 Reference comparison

| Window | Reference | A precision / recall | C precision / recall | Verdict |
|---|---|---|---|---|
| 05 P04 bass (185–215 s) | B13 bass, constant offset | 0 notes | 480 notes, **0 % / 0 %** (pitches 0–113) | **A** |
| 03 L04 guitar (175–205 s) | R01 guitar, DTW | 6.6 % / 12.5 %, pitch-class sim. 0.88 | 11.2 % / 47.5 %, pitch-class sim. 0.94 | **C** |
| 07 P08 guitar (90–120 s) | B22 guitar, DTW (alignment doubtful: local tempo ratio 1.45) | 0 % / 0 %, pitch-class sim. 0.14 | 0.9 % / 5.8 %, pitch-class sim. 0.70, 915 notes (6.6× reference) | C (weak) |

Over the whole of P04, A matched 23 of 786 reference bass notes and C 9 of 829 (drums: A precision 0.65, C 0.77, confirming the alignment).

### 3.9 Combined verdict per window

Listening majority, with window 05 decided by the reference comparison. Note that the team later agreed that **a missing note is worse than a wrong note** (wrong notes are easier for a user to delete than missing notes are to add); window 05 is decided the same way under either criterion, because C added 480 wrong notes and recovered no reference notes.

| Better | Windows |
|---|---|
| A (original) — 5 | 01, 04, 05, 08, 09 |
| C (crowd-removed) — 2 | 03, 07 (07 weak) |
| Similar / excluded | 02 / 06 |

All 4 bass windows favoured A; both C wins were guitar. With 8 windows this is a hypothesis, not a result.

### 3.10 Option 1 listening check: were the removed notes real?

| Judgement | Time ranges | Removed notes |
|---|---|---|
| Real playing | L01 0:00–0:04 (hi-hat count-in), L01 0:22, L16 0:02 (start of the guitar riff), P03 1:05 (guitar), P03 0:59 (keys, unsure) | 38 |
| Phantom | L10 5:02 (bass), L13 5:55–6:03 (drums under cheering), L10 4:57 and L16 5:25 (unsure) | 32 |
| Unsure | L10 4:51 | 6 |

The 6 dB / 1 s rule also catches moments where the band keeps playing under loud cheering (count-ins, riff starts, accompaniment under sing-alongs). About half of the removed notes were real. Over all 38 songs A had only 136 notes in crowd-only seconds (≈ 0.08 % of ≈ 177,000 notes), so both the gain and the loss are small.

---

## 4. Decision

**Keep the current pipeline; do not add live-audio preprocessing for now.**

- Team criterion (agreed 11/22): a missing note is worse than a wrong note, because users can delete wrong notes more easily than they can transcribe missing ones.
- Option 2 (transcribe crowd-removed audio) helped guitar in 2 windows but produced hundreds of phantom bass notes in others, did not recover missing notes in window 05, and its effect cannot be predicted from the crowd score.
- Option 1 (mask crowd-only seconds) removed real playing in about half of the checked cases, which is a loss under the team criterion, and its total effect is ≈ 0.08 % of notes while adding ≈ 32 s of GPU time per song.

If live preprocessing is revisited, `input_check` must run on the original audio, and any masking must be applied before beat alignment, TAB and score generation.

---

## 5. Follow-up

1. **Synth transcription:** BS-RoFormer puts synths into `other`, which is not transcribed; the team plans to transcribe synth as the keyboard part. `other` also receives most crowd sound, so live inputs risk cheering being transcribed as synth notes. Revisit crowd-only-second detection then, with a stricter rule (e.g. a higher dB margin, keeping regular drum patterns) and pre-declared thresholds, e.g.: notes in music seconds 100 % identical to A; 0 falsely flagged seconds on the studio set; on a listener-checked set, removed notes that are real playing ≤ 10 %.
2. **Guitar-only hybrid:** check with more songs whether the guitar gains in windows 03 and 07 hold; this doubles GPU time.
3. Record every deployment in `/data/pipeline/DEPLOYED_COMMITS.txt` (two 11/20 deployments were not recorded).
4. Watch for transients removed with applause: in P06 the drumstick count-in became slightly less clear in the crowd-removed audio.
