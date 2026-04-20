---
title: "Discord 생태계"
category: engineering
created: 2026-03-05
updated: 2026-03-05
author: "얼추마당"
status: draft
---

# Discord 생태계

## 관련 용어 맵

```
                          ┌─────────────────┐
                          │   Discord API    │
                          │   (REST + WS)    │
                          └────────┬────────┘
                                   │
              ┌────────────────────┼────────────────────┐
              │                    │                     │
     ┌────────▼────────┐ ┌────────▼────────┐ ┌─────────▼────────┐
     │   Bot Libraries  │ │    Webhooks     │ │     OAuth2       │
     │                  │ │                  │ │                  │
     │ discord.js (JS)  │ │ Incoming Webhook│ │ Authorization    │
     │ discord.py (Py)  │ │ GitHub Webhook  │ │ Code Grant       │
     │ JDA (Java)       │ │ Linear Webhook  │ │ Bot Invite Flow  │
     │ Serenity (Rust)  │ │ Custom Webhook  │ │ Scopes & Perms   │
     └────────┬────────┘ └────────┬────────┘ └─────────┬────────┘
              │                    │                     │
              └────────────────────┼────────────────────┘
                                   │
           ┌───────────────────────┼───────────────────────┐
           │                       │                       │
  ┌────────▼────────┐   ┌─────────▼────────┐   ┌──────────▼───────┐
  │  Server Mgmt     │   │   Integrations   │   │   Automation     │
  │                  │   │                  │   │                  │
  │ Roles/Perms      │   │ Linear           │   │ Zapier           │
  │ Channels         │   │ GitHub           │   │ n8n              │
  │ Categories       │   │ Jira             │   │ Make             │
  │ Forum/Threads    │   │ Notion           │   │ Pipedream        │
  │ Moderation       │   │ Google Calendar  │   │ IFTTT            │
  └──────────────────┘   └──────────────────┘   └──────────────────┘
```

## 함께 쓰는 기술 스택

### 핵심 스택

| 기술 | 역할 | Discord와의 관계 |
|------|------|------------------|
| **Node.js** | 런타임 | discord.js v14의 실행 환경 |
| **Python** | 런타임 | discord.py의 실행 환경 |
| **Linear** | 이슈 트래킹 | 이슈 생성/업데이트 알림, `/linear` 커맨드 |
| **GitHub** | 코드 관리 | PR/Issue/Push 알림 Webhook 연동 |
| **VS Code** | 코드 에디터 | 봇 개발 환경 |

### 개발 도구

| 도구 | 용도 |
|------|------|
| **dotenv** | 봇 토큰 등 환경 변수 관리 |
| **nodemon** | 개발 중 자동 재시작 |
| **pm2** | 프로덕션 프로세스 관리 |
| **Docker** | 봇 컨테이너화 배포 |
| **Railway / Render** | 봇 클라우드 호스팅 |

### 데이터베이스 (봇 데이터 저장용)

| DB | 특징 | 추천 상황 |
|----|------|----------|
| **SQLite** | 파일 기반, 설정 간단 | 소규모 봇, 빠른 프로토타입 |
| **PostgreSQL** | 관계형, 안정적 | 프로덕션 봇, 복잡한 데이터 |
| **MongoDB** | 문서형, 유연한 스키마 | 빠른 개발, 비정형 데이터 |
| **Redis** | 인메모리, 초고속 | 캐싱, 세션, Rate Limiting |

## 경쟁 기술 비교: Discord vs Slack

| 항목 | Discord | Slack |
|------|---------|-------|
| **가격** | 무료 (Nitro $9.99/월 선택) | 무료 제한적, Pro $8.75/월/유저 |
| **음성/비디오** | 상시 음성 채널, Go Live, Stage | 허들, 클립 (제한적) |
| **화면 공유** | 무료 (720p, Nitro로 4K) | Pro 이상 |
| **스레딩** | 기본적 (채널 스레드, 포럼) | 강력 (모든 메시지에서 스레드) |
| **메시지 검색** | 기본적 | 강력 (필터, 수정자) |
| **메시지 이력** | 무제한 (무료) | 무료 90일 제한 |
| **파일 업로드** | 25MB (무료), 500MB (Nitro) | 1GB (Pro) |
| **앱 통합** | 봇 생태계, Webhook | 2,600+ App Directory |
| **SSO/SCIM** | 미지원 (Enterprise 제외) | Business+ 지원 |
| **감사 로그** | 기본적 | 상세 (Compliance) |
| **API** | REST + WebSocket Gateway | REST + Events API + Socket Mode |
| **봇 개발** | discord.js, discord.py 등 | Bolt.js, Bolt.py 등 |
| **커뮤니티** | 외부 커뮤니티 운영 적합 | 내부 팀 운영 적합 |

### 비용 상세 비교 (50명 팀 기준)

| 항목 | Discord | Slack Pro |
|------|---------|-----------|
| 기본 비용 | $0 | $437.50/월 |
| 화면 공유 | 포함 | 포함 |
| 메시지 이력 | 무제한 | 무제한 |
| 파일 저장 | 제한적 | 10GB/멤버 |
| **월 비용** | **$0** | **$437.50** |
| **연 비용** | **$0** | **$5,250** |

## 인기 봇 비교

| 봇 | 주요 기능 | 무료 기능 | 프리미엄 | 서버 수 |
|----|----------|----------|---------|---------|
| **MEE6** | 레벨링, 모더레이션, 커스텀 커맨드 | 기본 모더레이션, 레벨링 | $11.95/월 | 19M+ |
| **Dyno** | 모더레이션, 커스텀 커맨드, 로깅 | 대부분 무료 | $4.99/월 | 7M+ |
| **Carl-bot** | 역할 관리, 로깅, 자동 모더레이션 | 대부분 무료 | $4.99/월 | 11M+ |

### 봇 선택 가이드

- **레벨링 + 리워드** 중심 → MEE6
- **자동 모더레이션** 중심 → Dyno
- **역할 관리 + 리액션 역할** 중심 → Carl-bot
- **개발 팀 커스텀 니즈** → 직접 개발 추천

## 자동화 도구

| 도구 | 특징 | Discord 연동 | 가격 |
|------|------|-------------|------|
| **Zapier** | GUI 기반, 쉬운 설정 | 트리거 + 액션 지원 | 무료 100 태스크/월 |
| **n8n** | 오픈소스, 셀프 호스팅 | HTTP Request 노드 | 무료 (셀프 호스팅) |
| **Make (Integromat)** | 비주얼 워크플로우 | Discord 모듈 내장 | 무료 1,000 ops/월 |
| **Pipedream** | 코드 기반, 개발자 친화 | Discord 트리거/액션 | 무료 10,000 호출/일 |
| **IFTTT** | 간단한 자동화 | Webhook 기반 | 무료 2 Applet |

### 자동화 예시

```
Linear 이슈 생성 → Zapier → Discord Webhook → #linear-updates 채널에 알림

GitHub PR 머지 → GitHub Webhook → Discord #deploy-alerts 채널에 알림

Discord 메시지 (특정 채널) → n8n → Linear 이슈 자동 생성
```

## 최신 트렌드

### 1. Application Commands 중심 전환
- 기존 접두사 명령어 (`!ping`)에서 Slash Command (`/ping`)로 완전 전환
- MessageContent Intent가 Privileged로 전환되면서 필수 흐름

### 2. Forum 채널 활성화
- Stack Overflow 스타일의 Q&A 운영
- 태그 기반 분류와 검색
- 개발 커뮤니티에서 채택 증가

### 3. Activities (Embedded Apps)
- Discord 내장 앱 (게임, 도구, 화이트보드)
- iframe 기반으로 동작
- 팀 빌딩, 아이스브레이커 활용

### 4. AutoMod 강화
- 키워드 필터, 스팸 감지, 멘션 제한
- 봇 없이도 기본 모더레이션 가능
- Custom Regex 패턴 지원

### 5. AI 봇 통합
- Clyde (Discord 공식 AI)는 종료, 서드파티 AI 봇 활성화
- eesel AI, ChatGPT 봇 등
- 팀 지식 베이스 Q&A 봇 트렌드

### 6. 개발자 도구 통합 강화
- Linear, GitHub, Vercel 등 공식 Discord 통합 증가
- 개발 팀의 커뮤니케이션 허브로 자리매김

## 다음 단계

- [03-references.md](./03-references.md) — 공식 문서와 학습 자료
- [04-learning/03-bot-development-basics.md](./04-learning/03-bot-development-basics.md) — 봇 개발 시작
