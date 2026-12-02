# freewill-studio-mcp-dev 개발 규칙

사용자에게는 한국어로, 영어 낱말을 줄여 답한다. 본 저장소(freewill-studio-mcp)에 넣기 전 시험하는 곳 — 마켓플레이스 `freewill-dev`, 플러그인 `freewill-studio-dev`.

- **공개 저장소** — 비밀값 · 키 · 토큰 · 내부 주소 · 팀/프로젝트 실명 · 사내 숫자 · 개인 경로를 넣지 않는다.
- Claude 쪽 `plugin.json` · `marketplace.json` 에 `version` 을 넣지 않는다(커밋마다 새 판).
  **Codex 쪽 `.codex-plugin/plugin.json` 의 `version` 은 고쳐 올릴 때마다 손으로 올린다** — 번호가 같으면 Codex 가 새로 받지 않는다(이 저장소엔 자동으로 올리는 작업이 없다).
- `scripts/make-review.mjs` 는 본 저장소 것에 `--board-json` 을 더한 사본이다. 본 저장소 쪽이 바뀌면 같이 맞춘다. 합칠 때는 본 저장소로 옮긴다.
- 한글 경로 복사에 `fs.cpSync` 를 쓰지 않는다(Windows 의 Node 25 에서 말없이 죽음).
- 보드 자동 점검: `node plugins/freewill-studio-dev/board/server.mjs --http-only --port 7981` → `/sim?<모드>&qa=1&work=<시험용 작업 폴더>`, 네 모드 다.
  **반영(freewill_board_apply)은 시험용 작업 폴더에서만** — 실제 작업에선 파일이 옮겨지고 지워진다.
- 보드는 채팅에 스스로 글을 보내지 않는다(사람이 누를 때만).
