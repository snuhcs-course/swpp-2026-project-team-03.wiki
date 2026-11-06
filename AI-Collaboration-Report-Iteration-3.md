# AI Collaboration Report – Iteration 3 (2026-10-22 ~ 2026-11-06)

Written by: Soonhyung Hong | Contributors: Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong
Tools: Claude Code (Opus 5.5), Claude app / claude.ai Project agent sessions (Opus 5.5), Codex (gpt-6-sol), Claude Docs

## 1. 🤖 Where AI Was Used

- **App UI, My Band, progress, alphaTab converter** (Soonhyung, Claude Code): `a1c7c0c`, `94f7fbd`, `d9e2287`, `124dfb5` (`app/my-band`); `ml/gp5_to_pdf/convert.js` (`5c9450f`, `ml/gp5-alphatab`)
- **Beat alignment, guitar/bass TAB, piano-stem merge, frozen evaluation set** (Soobin, Claude): `ml/beat_align/`, `ml/guitar_tab/` (PR #7), PR #6, `eval/` (`f564d99`, `7618d93`)
- **Unified pipeline, Tabtify GP5→PDF, latency, pipeline tests and their part of the testing doc** (Jaewook, Codex): `ml/pipeline/unified.py` (`49c070d`), `a9ee746`, `736432a`, PR #11
- **App–server connection, laptop agent, CI, SGS guides** (Chaeyeon, Claude): `server/`, `app/.../server/` (PR #10, `0204ebf`, `fc3539f`). Commits authored "Claude" there came from her agent sessions.
- **Not used:** judging audio and scores (by ear), and entering the HF token (by hand).

## 2. 💬 Prompt History

Selected prompts, verbatim. All members' prompts are on the sub-page [AI Collaboration Report – Iteration 3 – Prompt Log](AI-Collaboration-Report-Iteration-3-Prompt-Log).

- [Soonhyung, 11-04] "지금 돌려봤는데 왜 채보한게 드럼이고 기타고 싹다 피아노 소리로 나오내"
- [Soobin, 11-04] "저번처럼 팀원들과 함께 보면서 회의할 형식의 문서로 작성해"
- [Jaewook, 11-01] "아니야. gp5-to-pdf는 기타와 베이스를 gp5 형태로 변환했을 경우에만 이용해."
- [Chaeyeon, 11-04] "박재욱이 gpu05에 수정본을 올렸을 텐데 확인할 수 있어? 추가로 변경할 사항이 있는지 알려 줘."

## 3. ✅ What AI Did Well

- **Thresholds before results:** Soobin's agent froze the thresholds before the runs, found that 14% of reference notes lie outside the four instruments, and added T1'–T3' unseen (`f564d99`, `ee752de`).
- **Latency:** one song went from 497 s to about 371 s (`a9ee746`); 25 pipeline tests pass, 85% line coverage (`7381dfb`).
- **UI rework in one afternoon:** 24 files and 38 passing unit tests from a pasted list of HE issues (`a1c7c0c`).
- **Checking before building:** Chaeyeon's agent ran `kubectl auth can-i`, saw that team accounts cannot create RoleBindings, and switched to a laptop agent (`fc3539f`).

## 4. ⚠️ Hallucinations / Errors

- **"Instruments are preserved in the MP3s."** Codex claimed it; Claude Code called the soundfont and MIDI programs fine. MuseScore 3 actually drops GM programs in a direct MIDI → MP3 conversion, so every part played as piano. Caught by listening on the phone; fixed via MSCX (`736432a`). Cost: an extra fix cycle on demo day.
- **Answering from stale state.** Soobin's agent said nobody knew who created `~/rocky-my-band`, though it had told her to on 11-02; that worktree made the app open as the Iteration 2 build (~10 min). Chaeyeon's agent said the server needed no change, but gpu05 ran pipeline contract 10, which left progress stuck at 85% (`336bcae`, just before the demo).
- **Guessed APIs and settings.** Claude Code used a nonexistent alphaTab setting (~5 extra render rounds); Codex's PowerShell steps lacked `&` (two `CommandNotFoundException`); the first APK had minSdk 34 for Android 13 phones (`INSTALL_FAILED_OLDER_SDK`, `baaa4c6`).
- **Repeated mistake.** Claude Code again added `Co-Authored-By: Claude` to 4 of Soonhyung's commits, as in Iteration 2.

## 5. 🔁 Prompt Revisions

- Before: "…데이터셋을 가능한 한 많이 추천해 줘." → After: "…정답이 있는 셋과 없는 셋을 구분해 줘. 기타 두 대, 보컬 포함, 다양한 장르…" (Chaeyeon). Stating purpose and test cases split the list by ground truth and scenario.
- Before: "gp5를 pdf로 변환할 때는 gp5-to-pdf module을 이용해." → After: "아니야. gp5-to-pdf는 기타와 베이스를 gp5 형태로 변환했을 경우에만 이용해." (Jaewook). Naming the input boundary stopped it from converting every score.
- Before: a long pasted list of UI issues → After: "1. 완성! 눌러서 악보보기… 7. 원곡 밴드 구성을 알려주세요에 모르겠어요도 추가해줘" (Soonhyung). One numbered change per item: all seven done in one pass.

## 6. ✋ Manual Fixes and Why

- **SGS cluster:** members ran logins, kubeconfig, Pods and uploads themselves; agents had no access or were blocked.
- **Commits:** Soobin applied the AI's patches and pushed herself; Jaewook pushed only after reviewing the testing doc; Soonhyung will remove the co-author lines by force-push.
- **Audio and team facts:** Soobin found by ear that notes in "silent" bars were bleed, not the AI's guessed cause, and corrected team facts in the 11/4 agenda.
- **Code:** no member reported rewriting AI code by hand this iteration.

## 7. 📌 Takeaway

- Have the agent read its session record or a state file before answering "which version / what folder"; keep repo rules in the repo.
- A fix, or "no changes needed", counts only after one run in the real environment and a listen on the phone.
