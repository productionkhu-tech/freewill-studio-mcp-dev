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

Codex(GPT) — 플러그인 마켓플레이스에 `https://github.com/productionkhu-tech/freewill-studio-mcp-dev.git` 를 넣고 `freewill-studio-dev` 설치.

Antigravity(제미나이) — **채팅 안 보드는 안 뜬다**(안티그래비티가 MCP 앱 화면을 아직 안 그림, 12/2 설치본 확인). 프리윌 커넥터만 연결해 쓰고,
결과는 검수 페이지(make-review --serve)를 안티그래비티 브라우저로 본다. 커넥터 연결 순서는 본 저장소 [SETUP.md](https://github.com/productionkhu-tech/freewill-studio-mcp/blob/main/SETUP.md) 3번(Antigravity).

필요한 것: Node.js · ffmpeg(썸네일 · 미리보기) · 시댄스 앱(아직 받지 않은 영상을 볼 때).

## 쓰는 법

- 아이데이션은 평소대로. **이미지 · 영상 결과가 나오면 보드가 늘 뜬다**(클로드 코드는 훅으로 확인). "보드 띄우지 마" 하면 끔, "다시 띄워" 하면 켬.

- "보드 띄워 줘 <작업 폴더>" — 한 번 연 작업은 기억한다. 큰 작업은 "S030 만 보드로"처럼 씬을 골라 연다.
- 보드에서 고르고 **채팅으로 보내기** → 에이전트가 작업 폴더에 반영(검수 페이지 저장과 같음 — OK 제자리 · KEEP 은 hold/ · NG 는 우리 사본을 지움).

자세한 구조는 [plugins/freewill-studio-dev/board/README.md](plugins/freewill-studio-dev/board/README.md).
