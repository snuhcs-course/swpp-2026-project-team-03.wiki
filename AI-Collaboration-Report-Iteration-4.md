# AI Collaboration Report – Iteration 4 (2026-11-07 ~ 2026-11-20)

Written by: Soonhyung Hong | Contributors: Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong
Tools: Claude Code (Opus 5.5), Claude app agent (Opus 5.5), Claude claude.ai Project (model not recorded), Codex (GPT-6)

## 1. 🤖 Where AI Was Used

- **Server, deployment, score following** (Soonhyung, Claude Code): HE tasks and the server DB (PR #19); public access without USB and the API pod starting GPU/PDF Pods itself (PR #28); server-written measure positions, faster part switching, black bar numbers (PRs #33–#35); UAT phone setup and the 104-song guitar-count run; reviews of #9, #11, #14, #15, #24, #26, #31.
- **App UI and UAT feedback** (Chaeyeon, Claude app agent): design A theme and result screen (`222c60b`, PR #24); UAT feedback such as upload checks, library selection and auto-save (`1044a5d`, PR #27); the "only one guitar made" notice (`116e584`, PR #29).
- **Guitar-count models and rating link** (Jaewook, Codex): threshold experiments and the three-arm classifier with rollback (`263dcba`, PR #30); job outcome, assigned model and rating stored together (PR #31).
- **TAB, beat, rule gates, PDF reliability** (Soobin, Claude Project): separate guitar_1/guitar_2 PDFs; tuttut 0.0.7 and 9/8 and 12/8 fixes (PR #17); rule gates for non-band input; volume cleanup with backup; PDF retry and failure messages (PR #25).
- **Not used:** judging audio and scores (by ear); Soobin's pushes and deploys, which she ran herself; Chaeyeon's demo recording; merging #33 and #34 (a teammate reviewed them).

## 2. 💬 Prompt History

Selected prompts, verbatim. All members' prompts are on the sub-page [AI Collaboration Report – Iteration 4 – Prompt Log](AI-Collaboration-Report-Iteration-4-Prompt-Log).

- [Soonhyung, 11-16] "일단 돌려보고 있는데 왜 악보 따라가는게 엄청 부정확해보이지? 진단해볼래? 지금 폰으로 돌리고 있으니까 그건 건들지 말고"
- [Chaeyeon, 11-18] "이 리스트 참고해서 ui 수정해줘. 단, 이제 재생성관련 화면이나 멘트는 전부 빼.아직 git엔 올리지 말고 수정 후 바뀐 화면들 이미지로 줘."
- [Jaewook, 11-20] "작업 ID-배정 모델-별점을 연결해 보존하는 코드를 추가해."
- [Soobin, ~11-09] "사용자 입력을 우선시할게. 사용자가 '모르겠어요' 했을 때만 규칙대로 하고, 사용자가 있다고 하면 일단 만드는 거로. …"

## 3. ✅ What AI Did Well

- **Measured before fixing:** Soonhyung's agent tested the app's score reading on 44 real scores. Per-measure highlighting went from 13/44 to every part, and a 31-page score's first page now appears in 0.27 s instead of 1.0–1.4 s (PRs #33, #34).
- **Thresholds from data:** Soobin's rule gates came from 14 band and 45+ non-band files; tuttut 0.0.7 cut nine parts from 68 s to 11.5 s.
- **Options before code:** Chaeyeon's agent showed themes and layouts as images first and pushed only after her confirm (`222c60b`).
- **Safe operations:** volume use fell to 71% (gpu05) and 31% (gpu22) with backups; every replaced server file was backed up first.

## 4. ⚠️ Hallucinations / Errors

- **"Ready" without the full test run.** Soonhyung's agent ran one test file while 16 other pipeline tests failed (`052e75d`). Chaeyeon's code had compile errors and a broken e2e test (`64dedf3`, `fb64186`). Soobin's first PDF-retry patch could revive deleted jobs (two review rounds on PR #25).
- **Wrong assumptions.** A permission check passed, but the API pod could not read `pods/status`, so the first song failed with 403. Codex said the tuned rule was missing from the candidates; it was in the frozen record.
- **Wrong claims about audio.** Soobin's agent called real keyboard parts guitar leakage and blamed problem 9 on a bar offset (it was one note held for 11 s). She caught both by ear and from the PDF.
- **Ignoring existing work.** Chaeyeon's agent rebuilt an existing rating screen (3 commits and a revert) and used a title format the 11/18 meeting had changed.

## 5. 🔁 Prompt Revisions

- Before: "…(UI 변경 리스트와 밴드 구성 화면 재설계 요청)…" → After: "밴드구성 선택하는 화면은 일단 보류하고, 나머지 ui 수정부터 시작하자. … 내가 확인후 컨펌하면 git업데이트하는 순서로." (Chaeyeon). One workflow first, then the changes.
- Before: "git commit은 하지말고, 나에게 git content를 보여주고 승인 받은 후에 git commit해" → After: "git PR 수정 및 commit/push 등을 수행해." (Jaewook). Explicit authorization after review.
- Before: "pr 31 리뷰 ㄱㄱ" (9 findings) → After: "…그거 하나 달았다고 저렇게 오류가 많아?" (Soonhyung). The agent ranked them by impact and reproduced the blocker before posting.

## 6. ✋ Manual Fixes and Why

- **Commits and deploys:** Soobin applied patches and deployed herself; Jaewook committed only after review.
- **Facts and messages:** Soobin corrected the audio claims; Soonhyung rewrote the TA request himself.
- **Code:** no member reported rewriting AI code by hand.

## 7. 📌 Takeaway

- "Ready" means the whole test suite, a CI build and one real run on a phone or the server; before building, the agent checks existing features and the latest meeting notes.
- Keep work on a pushed branch, not in a temp folder (a clean-up nearly lost the 11/15 score fix), and record standing permissions in `AGENTS.md`.
