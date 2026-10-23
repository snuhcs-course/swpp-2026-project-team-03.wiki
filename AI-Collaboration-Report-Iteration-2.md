# AI Collaboration Report – Iteration 2 (2026-10-10 ~ 2026-10-21)

Written by: Soonhyung Hong | Contributors: Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong
Tools: Claude Code (Opus 5.5), Claude, ChatGPT, Codex

## 1. 🤖 Where AI Was Used

- **Vocal removal + transcription pipeline** (Soonhyung, Claude Code): `ml/pipeline/` (PR #2, `873a336`), Demucs → MuScriptor `large` on the SGS GPU server
- **App login** (Soonhyung, Claude Code): `app/.../auth/` with 15 unit + 5 device tests (`fbd2f2d`, branch `feature/auth`)
- **Beat alignment** (Soobin, ChatGPT → Claude): notebook (`a236011`), then module `ml/beat_align/` with 21 tests (PR #3, `b153686`)
- **M2M arrangement and demo** (Jaewook, Codex): `ml/m2m/notebooks/` (`5befd18`), demo assets (`0d14c7e`)
- **MIDI-GPT generation, testing doc, Android tests** (Chaeyeon, Claude): `ml/midigpt/` (`5740d8a`, branch `feature/midigpt`); `RockyLogic.kt` + tests + CI not pushed yet
- **Not used:** choosing the final models and pipeline. We decided by listening to the outputs, not by AI-computed metrics.

## 2. 💬 Prompt History

Selected prompts, verbatim. All four members' prompts are on the sub-page [AI Collaboration Report – Iteration 2 – Prompt Log](AI-Collaboration-Report-Iteration-2-Prompt-Log).

- [Soonhyung, 10-13] "demucs 처리된거를 바로 muscriptor처리할수 있게 연결하수 있나?"
- [Soobin, 10-13] "오케이 그럼 이제 corrected_midi 이거 M2M 모델에 넣을 수 있는 상태인거 맞지"
- [Jaewook, 10-16] "Change demo file into attached midi file. (Simply replace files using attached midi file.)"
- [Chaeyeon, 10-21] "테스트 코드와 설정 만들어줘"

## 3. ✅ What AI Did Well

- **GPU pipeline:** one script now takes a song to MIDI on SGS. A 2:27 song runs in 3:16 on the A100, against about 14× song length on a Mac CPU (`ml/pipeline/README.md`).
- **Testable modules from notebooks:** Soobin's `correct_midi()` became a CLI module whose output matched the notebook on all 10 songs (21 tests, 90% coverage, PR #3).
- **Login in one pass:** sign-up, login and logout with hashed passwords, 20 passing tests (`fbd2f2d`).
- **Finding a real data problem:** per-stem transcription showed 534 of 550 "acoustic bass" notes duplicated the electric bass, caused by listing two bass types; fixed in `merge_stem_midis.py`.

## 4. ⚠️ Hallucinations / Errors

- **Wrong paths and sources.** ChatGPT searched `/content/rocky_test/` instead of the Drive folder (0 matches); Codex picked the wrong local notebook for M2M. Caught by running them. Cost: one failed run and rework.
- **Wrong Git metadata.** Codex set the author to 김채연 on Jaewook's commits; Claude Code added a `Co-Authored-By: Claude` line and committed two `.idea/` files Android Studio had staged (removed in `3729e09`); Claude wrote a dead `Claude-Session:` link and a 73-character title. All caught on GitHub; history was rewritten twice.
- **Unverified numbers.** "4 test files, 23 tests" (actually 3 and 21); "MuScriptor large on CPU takes 4× song length" (measured 14×); "the test account is still on the emulator" (wiped, because the emulator had been started with `-no-snapshot-save`). Caught by recounting, timing, and a failed login.
- **Musical assumptions.** Adding 4/4 metadata was treated as making a song 4/4; an auto-detector treated YOASOBI's synth as a guitar because of its program number. Caught by follow-up questions and by reading the outputs.

## 5. 🔁 Prompt Revisions

- Before: "지금 6stem 하나만 해보고싶음" → After: "피아노, 베이스, 드럼은 하나로 하고 기타는 최대 2개로 할수 있게 설정 ㄱㄱ". Stating the output constraint produced the merge rule directly.
- Before: "그럼 없는 악기 생성하는 코드 10개 전부 대상으로 다시 짜줘" → After: "…없는 악기가 뭔지는 따로 줄 수 있어". Supplying the missing instruments replaced an unreliable auto-detector.
- Before: "Change demo file into attached midi file…" → After: "Replace score previews, audio, and individual instrument assets…". Naming every dependent asset fixed a half-updated demo.

## 6. ✋ Manual Fixes and Why

- **Git history:** the agent was not allowed to force-push, so Soonhyung removed the co-author lines by hand; Jaewook corrected the author on `5befd18`.
- **Credentials:** tokens, kubeconfig and Drive sharing need personal logins, so we did them by hand.
- **Paths and final slides:** Soobin fixed the Drive paths and finished the midterm slides in PowerPoint.
- **Judging output:** every transcription and arrangement was checked by ear; the AI cannot hear whether a score is right.

## 7. 📌 Takeaway

- Give real paths, data and constraints in the first prompt.
- Treat AI-written commits, counts and untested code as drafts until we run, count or review them ourselves.
