# AI Collaboration Report – Iteration 5 (2026-11-21 ~ 2026-12-04)

Written by: Chaeyeon Kim | Contributors: Chaeyeon Kim, Jaewook Park, Soobin Jo, Soonhyung Hong
Tools: Claude app agent with a cloud shell and a bridge to the member's Mac (Opus 5.5; Chaeyeon, Soobin), Claude Code in VS Code (Opus 5.5; Soonhyung), Codex (GPT-6 Sol; Jaewook)

## 1. 🤖 Where AI Was Used

- **Server, accounts and beta readiness** (Chaeyeon, Claude app agent): UAT cycle 2 fixes and HTTPS (PRs #47, #49, #51); MP3 kept 24 h (PR #54); server-side Library and one phone per account (PR #55); terms, bug reports, account deletion, email verification and the telemetry endpoint (PRs #59–#61, #67, #72, #73, #78); gpu22 deployments through a runner on her Mac; reviews of #56, #58, #65, #75, #76, #82, #83; UAT sheet and Wiki documents.
- **Keyboard arrangement and guitar-count model** (Jaewook, Codex): piano–synth experiments and the selected merge with note pruning (`soft_chord.py`, PR #65); audio chord prior (PR #83); one ExtraTrees guitar-count model after the alpha (PRs #75, #76); tap a bar to seek (PR #77); stage-time telemetry (PRs #68, #69).
- **Score readability and app telemetry** (Soonhyung, Claude Code): chord symbols on TAB, piano and band scores (PRs #46, #80); Fold two-page view (PR #52); two-hand grand staff (PRs #56, #74) with a readability benchmark (PR #81); fewer rests (PRs #82, #87); app events (PR #88); Crashlytics branch.
- **Beta operations** (Soobin, Claude app agent): data extraction without personal data and a log keeper (PR #71); health check with Slack alerts and an outage drill (PR #86); alpha score metrics; Beta Testing Plan edits.
- **Not used:** judging scores by ear and in MuseScore (all members); the final keyboard choice (team listening); restarting server Pods in the duty drill; creating the Slack webhook and the team Gmail and their secrets (Soobin, Chaeyeon, by hand so they never entered the chat); Soobin's GitHub writes (she ran every push and merge herself).

## 2. 💬 Prompt History

Selected prompts, verbatim. More prompts from every member are on the sub-page [AI Collaboration Report – Iteration 5 – Prompt Log](AI-Collaboration-Report-Iteration-5-Prompt-Log).

- [Chaeyeon, 11-26] "계정 동기화 문제해결하자. 현재 다른 기기에서 로그인 시 해당 계정 보관함에 있던 곡들이 다 사라짐. … 두 기기 동시 로그인은 막아. … 완료 후 깃에 올려. 머지는 하지 말고"
- [Jaewook, 11-25] "단순 음표의 수 보다는 전체 곡에서 그 악기가 연주되는 분량을 따지면 더 좋을 것 같아. 또한 반복되는 음을 연주하는 경우, 음악의 메인 멜로디 또는 리프로 간주하여 보존하는 것도 좋을 것 같아."
- [Soonhyung, 11-27] "혹시 악보가 좋은 악보인지 정량적으로 판단하는 기준이 있어? 너가 만든거라도 상관없어"
- [Soobin, 11-30] "코드 더 보고 원인 파악해서 PR 74의 comment로 달아두자. 해봐."

## 3. ✅ What AI Did Well

- **Measured before deciding.** Soonhyung's agent defined a readability penalty and cut it from 5.36 to 1.08 per bar on 7 songs, from 4–12 staves to 2 (PRs #56, #81). Soobin's metrics over 8 keyboard songs: clef changes 287 → 0, melody kept 99.1%. Jaewook turned each round of musical feedback into a reproducible variant, and the team picked one by ear (PR #65).
- **Reviews with reproductions.** Chaeyeon's agent rebuilt cases before commenting: in #83, chords read from the audio matched only 1 / 24 bars when the first beat was at 1 s; in #58, held notes were cut to a quarter. Soonhyung's agent found the tap-to-seek rounding bug in #77 before merge. Soobin's agent answered a review with a regression test that fails on the old commit (PR #86).
- **Root causes from records.** Chaeyeon's agent found from run records that the alpha guitar-count models had never run (import order, PR #44). Soonhyung's agent traced missing TAB chords to TABs ending at the last note (22 of 47 parts; 47 / 47 after PR #80).
- **Operations proven, not assumed.** The MP3 clean-up went from 309 files to 9 on its first run (PR #54). The health check sent down and recovery alerts in a real outage drill (PR #86). Two-phone login was tested on emulators in CI (PR #55).

## 4. ⚠️ Hallucinations / Errors

- **A destructive rollback command.** Soobin's agent listed `rm -rf /data/pipeline && mv …bak-1130 …` with the deploy steps without a warning. The backup did not exist, so the pipeline folder was deleted just before the alpha test and redeployed in a hurry.
- **Wrong numbers and wrong blame.** Soobin's agent first reported ledger lines 121 vs 437 and an 8va bug in PR #74; MSCX already stores written pitch, so the notes were lowered twice. It also said #74 needed `-M`; the author's reply showed it did not.
- **"Ready" before review.** Soonhyung's first #56 used only the first tempo (bars shifted after a tempo change) and #80 ignored tuplets; Soobin's first health check counted failed Slack posts as sent. Chaeyeon's first #55 rejected a second login, which would lock accounts when a phone is lost. Teammates caught all of these in review.
- **Wrong assumptions about access.** Chaeyeon's agent called the tunnel key a team key; it is her own course account. Soonhyung's agent said it could not create GPU Pods; it was using the gpu05 kubeconfig. Soobin's agent expected to read Kubernetes events; the account gets 403.
- **Unrequested additions.** Chaeyeon's agent signed a PR review "Review written with Claude (AI)" and put Soobin's AI evaluation into her poster draft.

## 5. 🔁 Prompt Revisions

- Before: "PR. 74를 리뷰해줘" → After: "코드 더 보고 원인 파악해서 PR 74의 comment로 달아두자. 해봐." (Soobin). Asking for the cause in code made the agent recheck its own numbers.
- Before: "…반복되는 음을 연주하는 경우, 음악의 메인 멜로디 또는 리프로 간주하여 보존하는 것도 좋을 것 같아." → After: "내가 언급한 '반복음'은 말 그대로 동일한 음이 빠르게 반복된다는 의미가 아니라, 동일한 멜로디가 노래 전반적으로 반복되는 경우가 있다라는 의미였어." (Jaewook). Defining the musical term changed what was preserved.
- Before: "HTTPS 공지 드디어 올라왔는데 이걸로 이제 내 개인키 안쓰고 할 수 있는 건지 확인부탁. (우린 팀3) …" → After: "원스토어용 새 버전은 다른 것들도 수정하고 할거라 아직 주지 말고, runner 켰으니 말한 앞단(HTTPS)만 수정해줘." (Chaeyeon). Limiting the request to one change kept the agent from building a new store version before the other fixes were in (PR #49 only).

## 6. ✋ Manual Fixes and Why

- **Secrets and accounts:** Soobin made the Slack webhook and Chaeyeon the team Gmail app password, entered through `read -rs` or the clipboard, so neither entered the chat or the repo.
- **GitHub and servers:** Soobin ran every push and merge herself; Chaeyeon ran the deploy runner on her Mac and decided which PRs to merge ("다른 pr들은 건들이지말고 44만 머지해줘"); Soonhyung approved each push.
- **Code:** no member reported rewriting AI code by hand; reviews and self-reviews fixed it through new commits.

## 7. 📌 Takeaway

- Mark destructive and rollback commands "do not run", and ask the agent to check data and code before it claims a bug or a cause.
- Give access rules, approval points and edge cases (tempo changes, tuplets, missing files, account loss) up front, and let a teammate review before merge.
