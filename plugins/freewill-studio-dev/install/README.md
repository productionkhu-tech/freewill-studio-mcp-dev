# 프리윌 보드 설치 (커넥터가 내주는 스크립트 하나)

사용자 할 일: 새 대화에서 "보드 띄워 줘"라고 말하기 → 실행 허락 **한 번** → Claude 는 새 대화, GPT 는 앱을 한 번 껐다 켜고 새 대화.
그다음 업데이트는 할 일 없음 — 새 대화를 열 때마다 보드가 서명된 최신 판을 받는다.

`install-board.ps1`(Windows) 이 하는 일 — 관리자 권한 · 설치 창 없음, 다시 돌려도 됨(고침 · 업데이트):
1. Node — 이 PC 에 v20 이상이 있으면 그것. 없으면 nodejs.org 의 휴대용 Node(판 고정 · SHA256 확인)를 `~/.freewill-studio/runtime` 에.
2. ffmpeg · ffprobe — 있으면 그것. 없으면 GitHub `GyanD/codexffmpeg` 의 휴대용(판 고정 · SHA256 확인)에서 두 파일만.
3. 보드 파일 — 이 저장소에서 받아 `board/install.json` 의 우리 서명(ed25519)과 파일마다 SHA256 이 맞을 때만 `~/.freewill-studio/board-app` 에.
   받은 뒤 보드 서버를 한 번 띄워 도구 목록이 나오는지 확인한다.
4. 등록 — Claude Code(사용자 범위 `freewill-board`) · Codex(`freewill_board`, 시간 제한 30초 · 180초)에 **절대 경로**로. PATH 에 node 가 없어도 돈다.
5. 받은 것이 있으면 그 폴더만 사용자 PATH **맨 뒤**에(다른 프리윌 스크립트도 앱을 다시 켠 뒤 쓸 수 있게).
그 밖의 설정 · 플러그인은 건드리지 않는다. 받는 양: 둘 다 없으면 약 155MB(디스크 약 310MB).

스크립트는 ASCII 로만 쓴다 — Windows PowerShell 5.1 은 BOM 없는 .ps1 을 ANSI 로 읽어서 한글이 깨진다(에이전트가 저장하는 파일은 BOM 이 없음).
출력 마지막 줄들: `FREEWILL-BOARD-INSTALL OK` · `registered: claude, codex` · node · ffmpeg · board 자리. 실패면 `FREEWILL-BOARD-INSTALL FAIL: <까닭>` 과 기록 파일 자리.

시험용 인자: `-UserHome <가짜 홈>`(그 아래에만 설치) · `-NoSystem`(이 PC 의 node · ffmpeg 를 없는 셈) · `-For none|claude|codex|all` · `-NoPath`.
판을 올릴 때: `$NODE_VER` · `$NODE_SHA`(nodejs.org `SHASUMS256.txt`) · `$FF_URL` · `$FF_SHA`(GitHub 릴리스 자산의 sha256)를 같이 바꾼다.
보드 파일을 고치면 `node tools/sign-live.mjs` 가 `board/live.json` 과 `board/install.json` 을 같이 서명한다.

## 에이전트에게 (커넥터 안내에 넣을 글 — 공식에 넣기 전 초안)

- 사용자가 보드를 부르는데("보드 띄워 · 불러와 · 열어 · 보여 줘", "검수 보드") 이름이 `freewill_board` 로 끝나는 도구가 없으면 **그 말이 설치 동의**다 — 다시 묻지 말고
  "보드가 아직 없어서 지금 깔게요(처음 한 번, 1분 안쪽)" 한 줄만 알리고 설치한다.
- `freewill_script("install-board")` 로 받아 `%TEMP%\fw-install-board.ps1` 로 저장하고 아래를 **한 번** 실행한다(Codex 는 샌드박스 밖 · 네트워크 허용 승인).
  `powershell -NoProfile -ExecutionPolicy Bypass -File "$env:TEMP\fw-install-board.ps1"`
- 끝나면: Claude — "새 대화를 열고 '보드 띄워 줘'라고 해 주세요(앱을 다시 켤 필요 없어요)". GPT — "GPT 앱을 트레이에서 완전히 껐다 켜고 새 대화를 열어 주세요(처음 한 번만)".
  Node · ffmpeg 를 받았으면 "Node · ffmpeg 를 사용자 폴더에 받았어요(관리자 권한 없이)"도 한 줄.
- 실패하면 까닭 줄을 그대로 짧게 알린다. 서명 · 체크섬이 안 맞음 → 5분 뒤 한 번만 다시. 회사망이 막아 못 받음 → TA팀 문의. 되풀이해 돌리지 않는다.
- Claude 자동 권한 검사가 막으면 → 입력창 아래 권한 모드를 '권한 묻기'로 바꾸고 다시(허용 창에서 허용).
- Mac 은 아직 없음 — 알리기만 한다.
- 빼기: `claude mcp remove -s user freewill-board` · `codex mcp remove freewill_board` · `~/.freewill-studio/board-app` · `runtime` 폴더 지우기(휴지통).
