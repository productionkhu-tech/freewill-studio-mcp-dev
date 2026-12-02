# 프리윌 스튜디오 MCP — 개발판

본 플러그인([freewill-studio-mcp](https://github.com/productionkhu-tech/freewill-studio-mcp))에 넣기 전에 시험하는 기능을 따로 설치해 쓰는 곳.
지금 들어 있는 것: **채팅 안 검수 보드**(`freewill_board`) — 작업 폴더의 결과를 씬 · 컷 번호대로 보고 OK · 보류 · 다시를 고른다. 생성 · 과금 없음.

본 플러그인과 **같이** 설치해서 쓴다(생성 · 프롬프트는 본 플러그인, 보드는 이것).

## 설치

Claude Code

```
/plugin marketplace add productionkhu-tech/freewill-studio-mcp-dev
/plugin install freewill-studio-dev@freewill-dev
```

**자동 업데이트도 같이 켠다(설치하는 에이전트가 할 일)** — Claude 는 외부 마켓플레이스 자동 업데이트가 기본으로 꺼져 있고, 플러그인이 스스로 켤 수 없다.
`~/.claude/settings.json` 의 `extraKnownMarketplaces` 에 이 항목을 넣는다(이미 있으면 `autoUpdate` 만 더함, 다른 설정은 그대로):

```json
"freewill-dev": { "source": { "source": "github", "repo": "productionkhu-tech/freewill-studio-mcp-dev" }, "autoUpdate": true }
```

이건 안전망이다 — 평소 업데이트는 아래 "새 채팅마다 최신"으로 퍼진다. 이미 깔린 PC 에서 꺼져 있으면 보드가 첫 대화에서 한 번만 켤지 묻는다.

Codex(GPT) — 플러그인 마켓플레이스에 `https://github.com/productionkhu-tech/freewill-studio-mcp-dev.git` 를 넣고 `freewill-studio-dev` 설치.
(안전망: GPT 로 켜질 때 12시간에 한 번 GPT 앱의 공식 명령 `plugin marketplace upgrade` → 새 판이면 `plugin add`.)

## 업데이트 — 설치 뒤엔 할 일 없음(새 채팅마다 최신)

Claude · GPT 둘 다 **새 채팅을 열면 보드 서버를 새로 띄운다**. 그때 보드 서버가 이 저장소에서 새 판을 확인해(최대 2.5초) 받아 그 채팅부터 쓴다 —
앱 다시 켜기 · 플러그인 업데이트 · 설정 바꾸기 없음. 화면(모양 · 동작)은 보드를 띄울 때마다 최신.

- 받는 것: 서버 속(`board/logic.mjs` · `board/board.html` · `scripts/make-review.mjs` · `hooks/hook-logic.mjs`)과 화면(`app.js` · `app.css`).
- **우리 서명이 맞는 것만** 쓴다(공개 열쇠는 `board/live.mjs` 에 박혀 있음). 서명 · 내용이 안 맞거나 인터넷이 없으면 전에 받은 판 → 설치된 판.
- 받은 판이 실제로 안 돌면 그 채팅은 설치된 판으로 돌고 기록(`~/.freewill-studio/board/mcp.log`)에 남긴다.
- 바뀌지 않는 껍데기: `board/server.mjs` · `board/live.mjs` · `hooks/board-hook.mjs` · `hooks/hooks.json` · `.codex-mcp.json` · `plugin.json` — 이걸 바꾸는 업데이트만 위의 안전망(플러그인 업데이트)으로 퍼진다. 그래서 거의 안 바꾼다.

고치는 쪽(개발): 서버 속을 고쳤으면 `node tools/sign-live.mjs` 로 서명하고 커밋 · 올린다(커밋 전 검사가 서명 · 껍데기 잠금을 확인). 시험: `node tools/live-test.mjs`.

Antigravity(제미나이) — **채팅 안 보드는 안 뜬다**(안티그래비티가 MCP 앱 화면을 아직 안 그림, 12/2 설치본 확인). 프리윌 커넥터만 연결해 쓰고,
결과는 검수 페이지(make-review --serve)를 안티그래비티 브라우저로 본다. 커넥터 연결 순서는 본 저장소 [SETUP.md](https://github.com/productionkhu-tech/freewill-studio-mcp/blob/main/SETUP.md) 3번(Antigravity).

필요한 것: Node.js · ffmpeg(썸네일 · 미리보기) · 시댄스 앱(아직 받지 않은 영상을 볼 때).

## 쓰는 법

- 아이데이션은 평소대로. **이미지 · 영상 결과가 나오면 보드가 늘 뜬다**(클로드 코드는 훅으로 확인). "보드 띄우지 마" 하면 끔, "다시 띄워" 하면 켬.

- "보드 띄워 줘 <작업 폴더>" — 한 번 연 작업은 기억한다. 큰 작업은 "S030 만 보드로"처럼 씬을 골라 연다.
- 보드에서 고르고 **채팅으로 보내기** → 에이전트가 작업 폴더에 반영(검수 페이지 저장과 같음 — OK 제자리 · KEEP 은 hold/ · NG 는 우리 사본을 지움).

자세한 구조는 [plugins/freewill-studio-dev/board/README.md](plugins/freewill-studio-dev/board/README.md).
