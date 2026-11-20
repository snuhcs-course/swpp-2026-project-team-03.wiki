# AI Collaboration Report – Iteration 4 (2026-11-07 ~ 2026-11-20)

Written by: Soonhyung Hong | Contributors: Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong
Tools: Claude Code (Opus 5.5), Claude app agent (Opus 5.5), Claude claude.ai Project (model not recorded), Codex (GPT-6)

## 1. 🤖 Where AI Was Used

- **Server, deployment and score following** (Soonhyung, Claude Code):
  - HE tasks: server song deletion, measure-based page turning, server DB for members and bands (PR #19).
  - Public access without USB, then the API pod creating the GPU/PDF Pods itself (PR #28: `ac25e2b`, `42b484a`).
  - Score following from server-written measure positions, a faster part switch, and black bar numbers (PRs #33, #34, #35).
  - UAT prep on two phones and the 104-song guitar-count run; reviews of #9, #11, #14, #15, #24, #26 and #31.
- **App UI and UAT feedback** (Chaeyeon, Claude app agent):
  - Usability pass, design A theme and result screen (`222c60b`, `ad17b30`, PR #24).
  - UAT feedback: upload checks, library selection, auto-save (`1044a5d`, PR #27).
  - The "only one guitar made" notice (`116e584`, pipeline PR #29).
- **Guitar-count models and rating link** (Jaewook, Codex):
  - Threshold experiments and the three-arm classifier with rollback (`263dcba`, PR #30).
  - Job outcome, assigned model and rating stored together (`7166d01`, `8366bcc`, PR #31).
- **TAB, beat, rule gates and PDF reliability** (Soobin, Claude Project):
  - Separate guitar_1/guitar_2 PDFs, plus tuttut 0.0.7 and the 9/8 and 12/8 fixes (PR #17, deployed `640e843`).
  - Rule gates for non-band input (`ml/rule-gates`).
  - Volume cleanup with backup (`deploy_20261112.sh`) and PDF retry with failure messages (PR #25).
- **Not used:**
  - Judging audio and scores (by ear, on the phone).
  - Soobin ran every push and `kubectl apply` herself.
  - Chaeyeon recorded the demo video herself.
  - A teammate reviewed and merged #33 and #34.

## 2. 💬 Prompt History

Selected prompts, verbatim. All members' prompts are on the sub-page [AI Collaboration Report – Iteration 4 – Prompt Log](AI-Collaboration-Report-Iteration-4-Prompt-Log).

- [Soonhyung, 11-16] "일단 돌려보고 있는데 왜 악보 따라가는게 엄청 부정확해보이지? 진단해볼래? 지금 폰으로 돌리고 있으니까 그건 건들지 말고"
- [Chaeyeon, 11-18] "이 리스트 참고해서 ui 수정해줘. 단, 이제 재생성관련 화면이나 멘트는 전부 빼.아직 git엔 올리지 말고 수정 후 바뀐 화면들 이미지로 줘."
- [Jaewook, 11-20] "작업 ID-배정 모델-별점을 연결해 보존하는 코드를 추가해."
- [Soobin, ~11-09] "사용자 입력을 우선시할게. 사용자가 '모르겠어요' 했을 때만 규칙대로 하고, 사용자가 있다고 하면 일단 만드는 거로. …"

## 3. ✅ What AI Did Well

- **Measured before fixing:** Soonhyung's agent ran the app's recognition code on 44 real scores and found why highlighting fell back to whole lines. The fix took per-measure highlighting from 13/44 to 35/44, and to every part once the server wrote positions. A 31-page full score now shows its first page in 0.27 s instead of 1.0–1.4 s (PRs #33, #34).
- **Thresholds from data:** Soobin's rule gates came from 14 band songs and 45+ non-band files. With tuttut 0.0.7, nine parts took 11.5 s instead of 68 s.
- **Options before code:** Chaeyeon's agent showed design themes and screen layouts as images before editing, and never pushed before her confirm (`222c60b`, `ad17b30`).
- **Safe operations:** volume use fell from 88% to 71% (gpu05) and from 85% to 31% (gpu22), with backups. Every server file was backed up before it was replaced (`/data/deploy-backup-2026112*`).

## 4. ⚠️ Hallucinations / Errors

- **"Ready" without the full test run.** Soonhyung's agent ran only `test_publish_scores.py`; 16 other pipeline tests failed (caught in review, fixed in `052e75d`). Chaeyeon's Compose code had compile errors (`64dedf3`, `f183fd7`), and an e2e test still clicked a removed chip (`fb64186`). Soobin's first PDF-retry patch retried timeouts and could bring deleted jobs back (two review rounds on PR #25).
- **Wrong assumptions about the system.** A permission check said the API pod could create Pods, but it could not read `pods/status`, so the first song failed with 403. Codex said the tuned rule was missing from the candidates, but it was in the frozen record.
- **Wrong claims about audio.** Soobin's agent called real studio keyboard parts guitar leakage, and blamed problem 9 on a bar offset. In fact it was one note held for 11 s. She caught both by listening and by checking the PDF.
- **Ignoring existing work and decisions.** Chaeyeon's agent built a rating popup that already existed (3 commits and a revert, `d5e34ca`). It also used a title format that the 11/18 meeting had changed (`2e90bd9`).

## 5. 🔁 Prompt Revisions

- Before: "…(UI 변경 리스트와 밴드 구성 화면 재설계 요청)…" → After: "밴드구성 선택하는 화면은 일단 보류하고, 나머지 ui 수정부터 시작하자. … 내가 확인후 컨펌하면 git업데이트하는 순서로." (Chaeyeon). One workflow first, then the changes.
- Before: "git commit은 하지말고, 나에게 git content를 보여주고 승인 받은 후에 git commit해" → After: "git PR 수정 및 commit/push 등을 수행해." (Jaewook). Explicit authorization after review.
- Before: "pr 31 리뷰 ㄱㄱ" (9 findings, all "important") → After: "…그거 하나 달았다고 저렇게 오류가 많아?" (Soonhyung). The agent ranked them by impact and reproduced the one blocker on the server before posting.

## 6. ✋ Manual Fixes and Why

- **Commits and deploys:** Soobin applied every patch and ran every deploy herself (team rule). Jaewook committed only after reviewing the content.
- **Audio facts:** Soobin corrected the keyboard and problem 9 claims by ear and from the PDF.
- **Messages:** Soonhyung rewrote the request to the TA for the jump-host key himself.
- **Code:** no member reported rewriting AI code by hand.

## 7. 📌 Takeaway

- A change counts as ready only after the whole test suite, a CI build and one real run (phone or server). Before building, have the agent check existing features and the latest meeting notes.
- Keep work in progress on a pushed branch, not in a temp folder: a temp-folder clean-up nearly cost Soonhyung the uncommitted 11/15 score fix.
- Record standing permissions and team rules in the repo (`AGENTS.md`) so agents stop asking again.
