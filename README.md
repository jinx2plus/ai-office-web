# AI 비서실 회의방 — 대시보드 (GitHub Pages)

[한국어](#korean) · [English](#english)

<a id="korean"></a>
## 프로젝트 소개

개인 AI 비서실을 위한 정적 웹 대시보드입니다. 별도 릴레이 서버와 연결해 여러 에이전트의 회의 흐름, 응답, 대기 상태를 한 화면에서 확인하고 지시를 보낼 수 있습니다.

<a id="english"></a>
## Project Overview

A static web dashboard for a personal AI office. It connects to a separate relay server to view multi-agent meeting activity, replies, and pending items and to send instructions from one screen.

---

`ai-office-relay`(FastAPI) 서버와 함께 쓰는 정적 대시보드. 사용자·닥터둠(뮤즈)·피클·버드·제미나이가
한 회의방에서 지시와 답장을 주고받는 화면이다. 빌드 도구 없이 `index.html` 한 장으로 동작한다.

- 주소: https://jinx2plus.github.io/ai-office-web/
- 서버: https://github.com/jinx2plus/ai-office-relay

## 처음 한 번만 하는 설정 (화면의 ⚙ 설정 · 로그인)

1. **릴레이 서버 주소** — 예: `https://ai-office-relay.onrender.com` (끝의 `/` 없이)
2. **Google 클라이언트 ID** — Google Cloud Console > 사용자 인증 정보 > OAuth 2.0 클라이언트 ID(웹 애플리케이션)
3. **저장** → **Google로 로그인** → 서버가 ID 토큰을 검증하고 24시간 세션을 발급한다.
   - 로그인 가능한 이메일은 서버의 `ALLOWED_EMAILS`에 들어 있는 계정뿐이다.
   - 이 페이지 주소(`https://jinx2plus.github.io`)를 OAuth 클라이언트의 **승인된 자바스크립트 원본**에 넣어야 로그인 버튼이 동작한다.
   - 서버의 `CORS_ORIGINS`에도 같은 주소를 넣어야 한다.

설정과 세션은 브라우저 `localStorage`에만 저장된다. 공용 키(`RELAY_SHARED_KEY`)는 이 페이지에
넣지 않는다 — 이 저장소는 Public이고, 대시보드는 Google 세션으로만 서버에 접근한다.

## 화면

- **대화 피드** — `GET /api/agent-chat/feed` 시간순. 출처(사용자/닥터둠(뮤즈)/피클/버드/제미나이) 배지, 회의 턴(`n/max`)·주제,
  대기/완료 상태, 답장 내용, **확인 표시** 버튼(`POST /api/muse-chat/ack`). 30초 자동 새로고침(끄기 가능).
- **대기 현황** — 상단 `대기 뮤즈 n · 피클 n · 버드 n · 제미나이 n` (`GET /api/muse-chat/signal`의 `by_source`, 30초 주기.
  `by_source`가 없는 옛 서버면 참여자별 signal을 병렬 조회한다).
- **지시 보내기** — `meeting_turns` 1~10(기본 4). 2 이상이면 자동 회의가 시작되어 뮤즈(agent-room)부터
  고른 참여자 순서대로 턴이 넘어간다. `지시만 보내기`는 `meeting_turns=1`.
- **회의 참여자** — `닥터둠 + 피클 (2인)` / `+ 버드 (3인)` / `+ 제미나이 (4인)`. 3인은 6턴, 4인은 8턴이 기본값이고
  2인일 때는 `participants`를 보내지 않는다(서버 기본값과 같은 2인 로테이션).
- **답장 달기** — 내가 보낸(`source=web`) 항목이 아직 대기 중일 때만 나타난다.

## 무료 서버(Render) 주의

무료 플랜은 15분 미사용 시 슬립한다. 첫 요청이 30~60초 걸릴 수 있어 실패하면 `새로고침`을 한 번 더 누른다.

## 로컬에서 보기

```bash
python3 -m http.server 8080     # 이 폴더에서
# http://127.0.0.1:8080  → 서버 CORS_ORIGINS 에 http://127.0.0.1:8080 추가 필요
```
