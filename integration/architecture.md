---
title: "Linear + GitHub + Discord 통합 아키텍처"
category: engineering
created: 2026-04-21
updated: 2026-04-21
author: "Simon"
status: draft
---

# Linear + GitHub + Discord 통합 아키텍처

## 전체 구조

```
┌─────────────────────────────────────────────────────────────────────┐
│                          팀 워크플로우                                │
│                                                                     │
│  기획/계획         개발             소통/알림          자동화         │
│  ┌────────┐       ┌────────┐       ┌────────┐       ┌────────┐     │
│  │ Linear │◀═══▶│ GitHub │◀═════▶│Discord │       │ Claude │     │
│  │        │       │        │       │        │       │  Code  │     │
│  └───┬────┘       └───┬────┘       └───┬────┘       └───┬────┘     │
│      │                │                │                │          │
│      └────────────────┴────────────────┴────────────────┘          │
│                              │                                      │
│                    ┌─────────▼─────────┐                            │
│                    │   연결 레이어      │                            │
│                    │  Webhooks / API /  │                            │
│                    │  OAuth2 / MCP      │                            │
│                    └───────────────────┘                            │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 각 도구의 역할

| 도구 | 역할 | 핵심 개념 |
|---|---|---|
| **Linear** | "무엇을 할 것인가" | Issues, Projects, Cycles, Initiatives |
| **GitHub** | "어떻게 만들 것인가" | Repos, Branches, PRs, Actions |
| **Discord** | "누가 무슨 말을 할 것인가" | Channels, Threads, Bots, Webhooks |
| **Claude Code** (보조) | "자동으로 할 수 있는 건 자동으로" | MCP, Agents, Skills |

---

## 연동 프로토콜

### 1. Linear ↔ GitHub (네이티브 통합)

가장 깊은 수준의 양방향 연동. Linear이 공식 지원.

```
Linear                                     GitHub
──────                                     ──────
이슈 생성                                   
  └─► "Copy branch name"                  
       └─► git checkout -b {branch}  ───►  브랜치 생성
                                           
                                           커밋 (메시지에 ENG-123)
                                    ◄───   PR 생성 (제목에 ENG-123)
이슈에 PR 링크 표시 ◄──────────────────    PR 오픈
이슈 상태 → In Review ◄───────────────    PR 리뷰 시작
이슈 상태 → Done ◄────────────────────    PR 머지
```

**연결 메커니즘**: OAuth2 기반 네이티브 통합
**설정 위치**: Linear > Settings > Workspace > Integrations > GitHub

### 2. Linear ↔ Discord (네이티브 통합)

일방향(알림) + Slash Command.

```
Linear                                     Discord
──────                                     ───────
이슈 생성        ──── Webhook ────────►    #linear-updates 채널에 알림
이슈 상태 변경   ──── Webhook ────────►    임베드 메시지 (상태 변경 내용)
프로젝트 업데이트 ──── Webhook ────────►    프로젝트 알림

                                           /linear create "이슈 제목"
이슈 생성 ◄──── Slash Command ────────     /linear search "키워드"
결과 반환  ──── Slash Command 응답 ──►     검색 결과 표시
```

**연결 메커니즘**: Linear Discord App (OAuth2)
**설정 위치**: Linear > Settings > Integrations > Discord > Connect

### 3. GitHub ↔ Discord (Webhook)

일방향(알림). GitHub Webhook → Discord Webhook.

```
GitHub                                     Discord
──────                                     ───────
Push to main     ──── Webhook ────────►    #github-deploys 알림
PR 생성          ──── Webhook ────────►    #github-prs 알림
Actions 성공/실패 ──── Webhook ────────►    #ci-results 알림
Release 생성     ──── Webhook ────────►    #releases 알림
```

**연결 메커니즘**: GitHub Webhook → Discord Webhook URL  
**설정 위치**: 
- Discord: 채널 설정 > 연동 > 웹후크 > 새 웹후크 → URL 복사
- GitHub: Repo > Settings > Webhooks > Add webhook → Discord URL + `/github` 접미사

### 4. Claude Code ↔ Linear (MCP)

Claude Code가 Linear API를 직접 호출.

```
Claude Code                                Linear
───────────                                ──────
MCP Server (linear-mcp-server)
  └─► list_teams()                   ───►  팀 목록 반환
  └─► search_issues("키워드")       ───►  이슈 검색 결과
  └─► create_issue({...})            ───►  이슈 생성
  └─► update_issue({id, status})     ───►  이슈 상태 변경
```

**연결 메커니즘**: MCP (Model Context Protocol) over stdio
**설정 파일**: `.mcp.json`

---

## 이벤트 흐름 — 전형적 개발 사이클

```
[1] 기획 (Linear)
    └─► 이슈 생성 (ENG-123: "사용자 인증 구현")
         └─► Discord #linear-updates에 알림 자동 발송

[2] 개발 시작 (GitHub)
    └─► Linear에서 "Copy branch name" → 브랜치 생성
    └─► git checkout -b simon/eng-123-user-auth
    └─► 코드 작성 + 커밋 ("feat: add OAuth flow (ENG-123)")
         └─► Linear 이슈에 커밋 링크 자동 표시

[3] PR 생성 (GitHub)
    └─► PR 제목에 ENG-123 포함
         └─► Linear 이슈 상태 → "In Review" 자동 변경
         └─► Discord #github-prs에 PR 생성 알림

[4] 리뷰 & 머지 (GitHub)
    └─► PR 승인 + 머지
         └─► Linear 이슈 상태 → "Done" 자동 변경
         └─► Discord #github-deploys에 머지 알림

[5] 보고 (Claude Code)
    └─► "/sync-linear" → 주간 현황 문서 자동 생성
    └─► Discord에 주간 요약 공유 (수동 또는 봇 자동)
```

---

## 채널 구조 설계 (Discord)

통합을 위한 Discord 서버 채널 구성 권장안:

```
📋 PROJECT
├── #linear-updates       ← Linear Webhook (이슈 변경 알림)
├── #github-prs           ← GitHub Webhook (PR 알림)
├── #github-deploys       ← GitHub Webhook (배포 알림)
└── #ci-results           ← GitHub Actions (빌드 결과)

💬 TEAM
├── #general              일반 소통
├── #random               잡담
└── #standup              일일 스탠드업 (봇 자동 질문)

📚 REFERENCE
├── #decisions            의사결정 아카이브
└── #til                  오늘 배운 것 공유
```

---

## 보안 고려사항

| 항목 | 권장 |
|---|---|
| Linear API Key | 환경 변수로 관리, 레포에 커밋하지 않음 |
| Discord Bot Token | 환경 변수, 최소 권한 원칙 |
| GitHub Token | Fine-grained PAT, 필요 권한만 부여 |
| Webhook URL | Secret으로 관리, 검증 시그니처 확인 |
| MCP 설정 (`.mcp.json`) | API 키 포함 시 `.gitignore` 처리 |

---

## 이 아키텍처의 장점

1. **도구별 독립성** — 하나를 교체해도 나머지에 영향 최소화
2. **알림 중앙화** — Discord 하나만 보면 모든 변경사항 파악 가능
3. **자동 상태 동기** — PR 머지하면 이슈가 자동으로 닫힘, 수동 업데이트 불필요
4. **이력 추적** — 이슈(계획) → 브랜치(구현) → PR(리뷰) → 머지(배포) 전 과정 연결

## 한계

1. **초기 셋업 비용** — 3개 도구 OAuth 연동 + Webhook 설정에 시간 소요
2. **알림 과부하** — 필터 설정 안 하면 채널이 알림으로 넘침
3. **Linear 무료 플랜 제한** — 통합 기능 일부 유료
4. **디버깅 어려움** — Webhook 실패 시 원인 파악이 번거로움
