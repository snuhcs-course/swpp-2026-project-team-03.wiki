# AI Collaboration Report – Iteration 1 – Prompt Log

보낸 그대로 인용함. 본문: [AI Collaboration Report – Iteration 1](AI-Collaboration-Report-Iteration-1).

## 김채연 (Claude)

- [~09-29] "midigpt의 전제는 올바른 입력이 되는거야…전사 오류 생각안해도 됨."
- [~10-01] "추가 조건: 예를 들어 기타가 여러 개 들어있는 경우 모든 기타 지우고 기타 생성… 앞 16마디가 아닌 전체 분량을 인풋으로 해야함."
- [10-05] "muscriptor돌리면 첨부한것 같은 결과가 나오는데 박자 바꿀 필요가 있어 보여?"
- [10-06] "Android Studio있으니, 이걸로 하자. 차근차근 알려줘. 화면 구성은 다음과 같이: 1. 홈: new, storage … 6. 내보내기: MIDI·PDF 파일 공유"
- "밴드곡 대중음악 데이터셋 찾아줘"
- "실제로 피아노/드럼/베이스/기타가 없는 대중음악의 미디 데이터 찾아줘. 생성 잘 되는지 실제 상황에서 테스트 해보고 싶어"
- "트랙별로 각 악기의 지표 정리해서 표로 줘"
- "각 트랙별로 다음을 열로 해서 정리해줘. 악기별로 나누지말고. [열 목록 + 팀원의 MIDI-RWKV 표 붙여넣음]"
- 전체 로그: Wiki 하위 페이지 "Iteration 1 – Prompt Log (Chaeyeon)"

## 박재욱 (Codex)

- "In this activity, if you press '피아노' or '드럼' button, nothing happens in current implementation.
  I want if I press the instrument button,
  1. "밴드 전체 듣기" button changes into "instrument 듣기" button.
  2. Music score showing all instruments changes into music score showing the only instrument that I chose.
  Implement it."
- "git commit updated rockyapp."
- "Upload updated rocky app to the git repository."

## 조수빈 (ChatGPT)

- "Bass octave normalization은 어떤 처리를 한 거야? 좀더 자세히 설명해봐"
- "이거 midi로 채보할 때부터 악기 4개로 collapse 해서 하는 코드 만들어줘"
- "Muscriptor가 박자 이상하게 채보하는 거 때문에 그 결과물을 beat-this랑 합쳐보는거 어떠냐는 의견이 나왔는데 beat-this는 인풋이 오디오라고 하더라고? 아웃풋은 뭐고 얘는 어떤 태스크를 푸는 모델이야?"
- "보기랑 듣기엔 괜찮은데 뭔가 정량적인 지표는 없나?"
- "근데 beat this가 잡은 beat grid를 기준으로 하면 당연히 그거 넣은게 제일 높게 채점되는거 아님?"
- "clean"

## 홍순형 (Claude Code)

- [10-05] "MulTTiPop 데이터셋을 내려받아 구조를 확인해줘. …" (6단계 명세 붙여넣음)
- [10-05] "지원 악기(키보드, 기타, 베이스, 드럼)로 MIDI 트랙을 collapse하는 … 파이프라인을 테스트" (명세 일부)
- [10-05] "되도록이면 최신 노래로 가능?"
- [10-05] "collapse 안하고 다시 해줘. collapse는 나중에 remi-z 적용할때 따로 할거같음"
- [10-06] "그럼 demucs 6묶음 모델 한번 받아와서 원곡 넣어볼테니까 분리하고 muscriptor에 넣어보자"
- [10-06] "어쨋든 지금 내가 목표로 하는건 보컬 삭제야. 방금걸로 보컬삭제가 잘 됐어?"
- [10-07] "해주긴 하는데 뭔가 들어보면 박자가 이상함. 단순히 뒤에가 밀리는게 아니라."
