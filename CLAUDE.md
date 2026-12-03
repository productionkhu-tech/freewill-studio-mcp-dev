# freewill-studio-mcp-dev 개발 규칙

사용자에게는 한국어로, 영어 낱말을 줄여 답한다. 본 저장소(freewill-studio-mcp)에 넣기 전 시험하는 곳 — 마켓플레이스 `freewill-dev`, 플러그인 `freewill-studio-dev`.

**실제 배포는 공식 저장소다(사용자 12/3 "dev 는 테스트용, 실제 배포는 실제 배포로").** 12/3 보드를 공식 플러그인에 넣었다가 **다시 뺐다**
(사용자: 힉스필드처럼 연결만으로 돼야 함 — Node · ffmpeg · 플러그인 설치 · 여러 번 승인을 요구하면 팀원이 쓰다 오류 남). 지금 공식에는 보드가 없다.
다음 길(12/3 사용자 "ㅇㅇ 해보고"): **커넥터가 설치 스크립트 하나를 내주고, 없으면 Node · ffmpeg 까지 알아서** — `plugins/freewill-studio-dev/install/`(README 참고).
**12/3 공식으로 옮김** — 공식 저장소 `board-app/` · `BOARD.md` · 커넥터 `install-board` · SETUP. 진짜 보드는 이제 공식이다. 여기는 새 기능을 먼저 시험하는 곳 —
시험한 것은 공식 `board-app/` 으로 옮기고 공식에서 `node tools/sign-live.mjs`(개발판 판은 같은 열쇠지만 받는 주소가 다르다).
두 판이 한 PC 에 같이 켜져 있으면 보드가 두 번 잡히니 시험할 때만 켠다.

- **공개 저장소** — 비밀값 · 키 · 토큰 · 내부 주소 · 팀/프로젝트 실명 · 사내 숫자 · 개인 경로를 넣지 않는다.
- Claude 쪽 `plugin.json` · `marketplace.json` 에 `version` 을 넣지 않는다(커밋마다 새 판).
  **Codex 쪽 `.codex-plugin/plugin.json` 의 `version` 은 고쳐 올릴 때마다 손으로 올린다** — 번호가 같으면 Codex 가 새로 받지 않는다(이 저장소엔 자동으로 올리는 작업이 없다).
- **새 채팅마다 최신(12/2 사용자 기준)**: 사용자는 설치 뒤 아무것도 안 한다 — 앱 재부팅 · 플러그인 업데이트 · "이것도 해 주세요" 없음.
  서버 속(`board/logic.mjs` · `board/board.html` · `scripts/make-review.mjs` · `hooks/hook-logic.mjs`)은 껍데기(`board/live.mjs`)가 새 채팅마다 깃허브에서 받아 **서명 확인 뒤** 쓴다.
  고치면 `node tools/sign-live.mjs`(비밀 열쇠 `~/.freewill-studio/signing/` — 저장소에 절대 안 넣음) → 커밋(커밋 전 검사가 확인) → 올림. 시험 `node tools/live-test.mjs`.
  **껍데기(server.mjs · live.mjs · board-hook.mjs · hooks.json · .codex-mcp.json · plugin.json)는 바꾸지 않는다** — 바꾸면 사용자 PC 에 플러그인 업데이트가 있어야 퍼진다.
  어쩔 수 없을 때만: SHELL 올림 → `sign-live.mjs --shell` → Codex 판 번호 올림. 새 설치물(npm · 파이썬 등) · 새 키 · 새 설정이 필요한 기능은 만들지 않는다(사용자 손이 가니까).
- **잠수함 업데이트(안전망)**: 화면은 깃허브에서 늘 최신. 서버 · 훅 · 스킬은 — Claude: 설치 때 `extraKnownMarketplaces.freewill-dev.autoUpdate: true`(README 설치),
  꺼진 PC 는 시작 훅이 한 번만 켤지 묻게 함(허락 없이 설정 안 바꿈). Codex: 보드 서버가 12시간에 한 번 `codex plugin marketplace upgrade` → 새 판이면 `plugin add`(logic.mjs selfUpdate).
  그래서 Codex 판 번호를 안 올리면 팀원 GPT 에 안 퍼진다 — 서버를 고치면 반드시 올린다.
- `scripts/make-review.mjs` 는 본 저장소 것에 `--board-json` 을 더한 사본이다. 본 저장소 쪽이 바뀌면 같이 맞춘다. 합칠 때는 본 저장소로 옮긴다.
- 한글 경로 복사에 `fs.cpSync` 를 쓰지 않는다(Windows 의 Node 25 에서 말없이 죽음).
- 보드 자동 점검: `node plugins/freewill-studio-dev/board/server.mjs --http-only --port 7981` → `/sim?<모드>&qa=1&work=<시험용 작업 폴더>`, 네 모드 다.
  브라우저 패널이 숨어 있으면 창 폭이 0이라 자리 · 크기 시험이 거짓으로 실패한다 — 먼저 창 크기를 정한다(예: 1280×900). 폭이 400 아래면 점검이 스스로 멈춘다.
  **반영(freewill_board_apply)은 시험용 작업 폴더에서만** — 실제 작업에선 파일이 옮겨지고 지워진다.
- 보드는 채팅에 스스로 글을 보내지 않는다(사람이 누를 때만).
- **보드 화면(app.js · app.css)은 우리가 내려준다** — 설치된 보드 서버가 보드를 띄울 때 이 저장소 main 에서 받아 실어 보낸다(깃허브 파일 서버 캐시 5분 — 올린 판은 최대 5분 뒤 퍼짐 · 사무실 여럿이 받아도 깃허브에 거의 안 닿음. 이 PC 에서 실행 안 함).
  그래서 화면만 고친 건 올리면 다음 보드부터 모두에게 바로. 서버(logic.mjs) · 훅 · 스킬은 플러그인 업데이트(앱 다시 켜기)로.
  화면이 서버의 새 도구 · 데이터를 쓰게 되면 logic.mjs SERVER_LEVEL 과 app.js 첫 줄 level 을 같이 올린다(옛 서버는 들어 있는 화면을 씀).
  파일을 바꾸는 도구(freewill_board_apply)는 화면이 못 부르게(모델 전용) 둔다.
