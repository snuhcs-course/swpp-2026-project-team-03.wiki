# AI Collaboration Report – Iteration 2 – Prompt Log

Input prompts quoted verbatim, as each member sent them. Main page: [AI Collaboration Report – Iteration 2](AI-Collaboration-Report-Iteration-2).

## Soonhyung Hong (Claude Code)

- [10-12] "이제 이 파일들로 아까처럼 다시 demucs 돌리고 muscriptor(colab으로) 돌릴거임. 이 wav 파일 위치들 다 옮겨줘"
- [10-13] "gpu 서버 받았는데 거기서 돌려도 되나"
- [10-13] "demucs 처리된거를 바로 muscriptor처리할수 있게 연결하수 있나?"
- [10-13] "내가 지금 demucs랑 muscriptor 합친거를 git에 올려서 그 다음 팀원이 자기 모델 합치는 방식으로 전체 파이프라인 구성할라고 함"
- [10-13] "어차피 여기서 돌리는거 아니라 gpu서버에서 돌릴거라 large를 기본모델로 ㄱㄱ"
- [10-15] "앱화면 받아와서 로그인, 회원가입, 로그아웃 기능을 구현할거야. 회원가입은 나중에는 구글 이메일이나 애플로도 가능하게 할거지만 아직은 단순 정보를 받아서 회원가입이 가능하게 할거야. 우리 앱의 목적과 하는일을 고려해서 회원가입시 필요한 정보를 알아서 생각하고 그에 맞게 회원가입을 할수 있게 해줘. 회원가입 기능을 만들었으니 로그인 기능과 로그아웃 기능도 만들어줘. 물론 userDB도 만들어야 회원정보 저장이 가능하겟지? 나에게 중간중간 물어보지 말고 다 구현한 이후에 알려줘"
- [10-15] "이메일과 비밀번호가 맞지 않다는데"
- [10-21] "기타 두개로 연주한거를 어떻게 분리할까? 소리로는 하나의 기타처럼 들리니까..."
- [10-21] "2번 방법을 어떻게 할수 있을까? 그런 알고리즘이 있는지 찾아봐줘"
- [10-21] "지금 6stem 하나만 해보고싶음"
- [10-21] "피아노, 베이스, 드럼은 하나로 하고 기타는 최대 2개로 할수 있게 설정 ㄱㄱ"
- [10-21] "other에서 분류한 악기의 악보를 원래 5개의 stem(보컬 제외 4stems)에 포함시켜버릴수 있나"

## Soobin Jo (ChatGPT, Claude)

- [10-13] "아 내가 아까 경로 DRIVE_DIR = Path("/content/drive/MyDrive/SWPP/10_beat_this") WORK_DIR = Path("/content/drive/MyDrive/SWPP/rocky_test") 이렇게 바꿔서 그렇다"
- [10-13] "rocky_test 이 폴더 안에 원본 데이터랑 결과 다 저장된거지? 이 10곡이 4/4박자인지 검색해서 확인해줘"
- [10-13] "오케이 그럼 이제 corrected_midi 이거 M2M 모델에 넣을 수 있는 상태인거 맞지"
- [10-16] "어제 말한 것처럼 bs-roformer 같은 모델로 악기별로 분리한다음 각각에 맞는 transcription 모델에 넣으면 너무 헤비해져? 그리고 bs-roformer는 6-stem이면 무조건 6개로 분리해 아니면 있는 거 같은 악기만 분리해?"
- [10-21] "TA meeting을 위해 "Discussion: 현재 당면한 가장 중요한 문제점 위주로 설명" (이번주는 세부 항목 별로 중요한 부분을 잘 짚어서 발표해주면 좋겠습니다) 슬라이드 1페이지를 만들어야 하는데 어떤 문제를 넣는 게 좋을까? 1. 기타 2개가 분리 안 되는 문제 2. 키보드-기타 베이스 바톤터치 되는 문제 (한페될) 3. 위 둘다 '채보 품질' 문제로 묶어서 4. 내가 미처 생각하지 못한 다른 후보가 또 있나? 5. 데이터셋 문제!! 정답 MIDI- 한곡 전체 오디오파일이 둘다 존재하는 거대 데이터셋이 아예 없다는 점.. 아니 그니까 있긴 한데, 우리가 입력을 '밴드 음악'으로 제한했는데, 밴드 음악에서 저 조건의 데이터셋은 RWC의 20곡 가량 뿐. 그리고 어떤 것을 '밴드 음악'으로 규정할 것인지도 애매하긴 함."
- [10-21] "beat-this 깃허브에 올렸던 거 있잖아 그거 그 상태 그대로 다른 팀원이 사용할 수 있나?"
- [10-21] "그럼 쓸 수 있게 하나로 만들고 readme도 생성해줘"
- [10-21] "10곡 test 폴더에 muscriptor_large_outputs-5 이게 원본 MuScriptor MIDI야."

## Jaewook Park (Codex)

- [10-11] "For GM configuration, use electric piano instead of Acoustic grand piano."
- [10-12] "Make three different colab notebooks based on original two notebooks and Hugging Space open source code."
- [10-16] "Change demo file into attached midi file. (Simply replace files using attached midi file.)"
- [10-16] "Replace score previews, audio, and individual instrument assets still belong to the new song. (Immigrant Song - Led Zeppelin)"
- [10-17] "gpu 환경에 맞게 편집한 후에는 corrected_midi 폴더의 midi 파일들을 이용해 output을 generate해."
- [10-17] "근데 왜 사용자가 '김채연'으로 써 있어?"
- [10-18] "Android Studio에서 진행한 iteration 2 작업물을 git에 올려줘. 위의 설명과 기존에 만든 iteration-1-demo branch를 참고해."
- [10-21] "open source code와 existing paper를 이용해 input midi의 기타를 리프와 코드로 구분하는 framework를 완성해. .py를 만들거나 colab notebook을 만들면 내가 code를 review할게."

## Chaeyeon Kim (Claude)

- [date unknown] "그럼 없는 악기 생성하는 코드 10개 전부 대상으로 다시 짜줘"
- [date unknown] "muscriptor없이 midigpt만 쓸거야. prep_song 그럼 수정해야하나? 없는 악기가 뭔지는 따로 줄 수 있어"
- [date unknown] "지금 iteration2인데 우리가 mvp만들고 모델 테스트 정도 해뒀는데 뭘 해서 테스팅해야해"
- [date unknown] "Android 앱 (MVP) 테스팅할 거 알려주고 앞으로 계획 포함해서 테스팅 document 어떤 내용으로 구성할지 구상해줘"
- [10-19] "라이브 버전 채보가 가능할까싶은데, 함성 등 노이즈를 없애는 모델도 있나? 우리 모델에 넣기 전에 노이즈 제거하야하니까"
- [10-21] "테스트 코드와 설정 만들어줘"
- [10-21] "이번 ta session에서 현재까지 이루어진 testing 진행 상황 혹은 iteration 2 마감까지 목표로 하고있 는 testing plan을 구체적으로 설명하라고 되어있어서 우리의 계획에 맞게 말할 내용 정리해줘 불렛으로 깔끔하게"
- [10-21] "지금까지 한 것엔 '테스팅'내용 만이기때문에 관련된 거 없으면 빼"
- [10-21] "iteration1 대비 바뀐 내용 설명해야해. 이것도 말할 내용 정리부터해줘. Req & Spec / Design Documents 내용 바뀔거라는 거 설명해야해서 iter1버전이랑 iter2기준 ppt 줄게. 아래에 가장 중요한 변화는 적었는데 자세한 내용은 iter별 문서 확인해서 차이점 너가 스스로 파악해서 정리"
- [10-21] "내 담당인 midigpt 코드를 git에 올려야하는데 어떤형태로 뭐 올리면되는지 차근차근 쉽게 안내해줘"
