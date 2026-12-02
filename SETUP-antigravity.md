# 세팅 안내 — Antigravity 항목(초안)

본 저장소 `SETUP.md` 의 "1. Codex · 2. Claude" 다음에 **3. Antigravity** 로 넣을 글. 12/2 사용자가 안티그래비티에서 실제로 세팅해 본 순서 그대로.
넣을 때 `SETUP.md` 0단계 끝의 "도구가 없으면 … 1(Codex) 또는 2(Claude)로 간다" 를 "… 1(Codex) · 2(Claude) · 3(Antigravity)로 간다" 로 같이 고친다.

---

### 3. Antigravity (구글)

설정 파일은 에이전트가 고치고, 로그인은 사람이 안티그래비티 화면에서 누른다. 플러그인은 없다 — 커넥터만으로 쓴다(지침 · 스크립트 · 생성 다 됨).

1. 안티그래비티의 **전역 MCP 설정 파일** `mcp_config.json` 을 연다(안티그래비티 화면의 MCP Servers 에서 원문 설정으로 여는 그 파일).
   버전마다 자리가 다르다 — 이 PC 예: `%USERPROFILE%\.gemini\config\mcp_config.json` · `%USERPROFILE%\.gemini\antigravity\mcp_config.json`. 어느 것인지 모르면 사용자에게 화면에서 열어 달라고 한다.
   파일이 없으면 `{ "mcpServers": {} }` 로 만든다.
2. `mcpServers` 안에 아래 한 항목만 더한다. 다른 서버 · 항목은 바꾸거나 지우지 않는다. `freewill` 이 이미 있고 주소가 같으면 그대로 둔다.
   ```json
   "freewill": { "url": "https://freewill-mcp.production-khu.workers.dev/mcp" }
   ```
3. 사용자에게 한 줄로: "안티그래비티 화면에서 **Skills & Customizations → Installed → MCP Servers**(또는 `…` → MCP Servers)로 가서 `freewill` 의
   **Authenticate** 를 누르고 회사 구글 계정(@studiofreewill.com)을 골라 주세요. 목록에 안 보이면 새로고침해 주세요." 로그인은 30일 유지.
4. 끝나면: "새 대화를 열고 이 파일을 넣고 '확인해 줘'라고 보내 주세요."

알려 줄 것(안티그래비티만)
- 안티그래비티 터미널은 샌드박스에서 이 PC 의 앱 주소(127.0.0.1)를 막는다 — 앱 상태 읽기(read-local-apps) · 보내기 스크립트는 **샌드박스 밖 실행 승인**이 필요하다.
- 결과를 채팅 안 보드로 보는 기능은 안티그래비티에선 안 된다(MCP 앱 화면 미지원) — 결과는 검수 페이지(make-review --serve)를 안티그래비티 브라우저로 연다.
