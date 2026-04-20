---
title: "외부 서비스 통합"
category: engineering
created: 2026-03-05
updated: 2026-03-05
author: "얼추마당"
status: draft
---

# 04-8. 외부 서비스 통합

---

## 📌 핵심 개념

Linear은 다양한 외부 서비스와의 통합을 통해 팀의 기존 워크플로우에 자연스럽게 녹아든다. 통합은 크게 **네이티브 통합** (Linear이 직접 지원)과 **서드파티 통합** (Zapier, API 등을 통한 연결)으로 나뉜다.

---

## GitHub 통합

GitHub는 Linear의 가장 깊은 통합 중 하나다. 코드와 이슈를 양방향으로 연결한다.

### 설정

```
Settings → Workspace → Integrations → GitHub
→ "Connect" 클릭
→ GitHub 계정 인증
→ 연결할 저장소 선택
→ 팀과 저장소 매핑
```

### PR/커밋/브랜치 연결

#### 브랜치에서 자동 연결

Linear 이슈 상세에서 "Copy branch name" 버튼을 클릭하면 이슈 기반 브랜치 이름이 복사된다.

```bash
# Linear이 제안하는 브랜치 이름 형식
git checkout -b username/eng-123-add-user-authentication
```

#### 커밋 메시지에서 연결

커밋 메시지에 이슈 식별자를 포함하면 자동으로 연결된다.

```bash
git commit -m "feat: add OAuth flow (ENG-123)"
git commit -m "fix: resolve redirect issue

Fixes ENG-456"
```

#### PR에서 연결

PR 제목이나 본문에 이슈 식별자를 포함한다.

```
PR 제목: [ENG-123] Add OAuth authentication flow
PR 본문: Closes ENG-123, Related to ENG-124
```

**키워드:**
- `Fixes ENG-123` / `Closes ENG-123` → PR 머지 시 이슈 자동 완료
- `Related to ENG-123` → 이슈에 링크만 추가

### 자동 상태 업데이트

| GitHub 이벤트 | Linear 이슈 상태 | 설정 필요 |
|---------------|------------------|-----------|
| 브랜치 생성 (이슈 식별자 포함) | → In Progress | Settings에서 활성화 |
| PR 생성 | → In Progress 또는 In Review | Settings에서 선택 |
| PR에 리뷰어 요청 | → In Review | Settings에서 활성화 |
| PR 머지 | → Done | 기본 활성화 |

### GitHub 통합 설정 상세

```
Settings → Team → GitHub
├── Auto-link: ON (이슈 식별자 자동 감지)
├── Auto-close: ON (PR 머지 시 이슈 닫기)
├── Mark as started on branch: ON
├── Mark as started on PR open: ON (또는 In Review)
└── Default branch: main
```

---

## Discord 통합

Discord는 팀 커뮤니케이션에 Linear 알림과 명령어를 통합한다.

### 설정

```
1. Settings → Workspace → Integrations → Discord
2. "Add to Discord" 클릭
3. Discord 서버 선택 및 권한 부여
4. 알림을 받을 채널 설정
```

### Discord 슬래시 명령어

Linear Discord 봇이 설치되면 다음 명령어를 사용할 수 있다.

#### `/linear issue` - 이슈 생성

```
/linear issue
→ 모달이 열림
→ 제목, 설명, 팀, 우선순위, 담당자 설정
→ Submit으로 이슈 생성
```

Discord 대화 중 바로 이슈를 만들 수 있어 컨텍스트 전환이 없다.

#### `/linear search` - 이슈 검색

```
/linear search query: 로그인 버그
→ 검색 결과 목록 표시
→ 이슈 클릭으로 상세 보기
```

#### `/linear wrap` - 주간/일간 요약

```
/linear wrap
→ 팀의 최근 활동 요약
→ 생성/완료된 이슈 수
→ 활발한 프로젝트 현황
```

### Discord 알림 설정

알림을 받을 이벤트와 채널을 설정한다.

```
Settings → Team → Notifications → Discord
├── 이슈 생성: #linear-issues
├── 이슈 완료: #linear-done
├── 코멘트: #linear-comments
├── 프로젝트 업데이트: #linear-projects
├── 사이클 시작/종료: #linear-cycles
└── SLA 위반: #linear-urgent (중요!)
```

**추천 채널 구성:**

```
Discord 서버
├── #linear-all      → 모든 Linear 알림 (작은 팀)
├── #linear-urgent   → Urgent/SLA 위반만 (모든 팀)
├── #eng-linear      → Engineering 팀 알림
├── #des-linear      → Design 팀 알림
└── #linear-done     → 완료된 이슈 (축하/공유용)
```

### Discord 알림 메시지 형태

Linear에서 이벤트 발생 시 Discord 채널에 다음과 같은 메시지가 전송된다:

```
━━━━━━━━━━━━━━━━━━━━━━
🆕 New Issue
ENG-123: 로그인 페이지 UI 개선
Priority: 🟡 Medium
Assignee: Alice
Project: 사용자 경험 개선
🔗 View in Linear
━━━━━━━━━━━━━━━━━━━━━━
```

---

## Slack 통합

Slack은 Linear의 가장 풍부한 통합 중 하나다.

### 설정

```
Settings → Workspace → Integrations → Slack
→ "Add to Slack" 클릭
→ Slack 워크스페이스 인증
→ 채널 매핑
```

### `/linear` 슬래시 명령어

| 명령어 | 설명 |
|--------|------|
| `/linear` | Linear 액션 메뉴 열기 |
| `/linear create` | 이슈 생성 모달 |
| `/linear search [query]` | 이슈 검색 |
| `/linear my issues` | 내 이슈 목록 |

### @linear AI 에이전트 (Slack)

Slack에서 `@linear`를 멘션하면 AI 에이전트가 자연어로 Linear 데이터를 질의할 수 있다.

```
@linear 이번 주에 완료된 버그 이슈가 몇 개야?
@linear ENG 팀의 현재 사이클 진행률은?
@linear 미할당된 urgent 이슈 보여줘
@linear "결제 시스템" 프로젝트 현황 알려줘
```

### Slack 알림 설정

```
Settings → Team → Notifications → Slack
├── 이슈 변경: #linear-updates
├── 멘션: DM으로 전송
├── 프로젝트 업데이트: #project-updates
└── SLA 위반: #alerts
```

### Slack에서 이슈 프리뷰

Slack 대화에 Linear 이슈 URL을 붙여넣으면 자동으로 프리뷰가 표시된다:
- 이슈 제목, 상태, 우선순위
- 담당자, 프로젝트
- 최근 활동

---

## 기타 통합 개요

### Figma

```
설정: Settings → Integrations → Figma
기능:
- Figma 파일 링크를 이슈에 첨부하면 미리보기 표시
- Figma 코멘트에서 Linear 이슈 생성
- 디자인 파일과 구현 이슈 연결
```

### Sentry

```
설정: Settings → Integrations → Sentry
기능:
- Sentry 에러에서 직접 Linear 이슈 생성
- 에러 발생 빈도 기반 우선순위 제안
- 이슈 해결 시 Sentry에 반영
- 스택트레이스와 에러 정보 자동 포함
```

### Zendesk

```
설정: Settings → Integrations → Zendesk
기능:
- Zendesk 티켓에서 Linear 이슈 생성
- 이슈 상태가 Zendesk에 동기화
- 고객 영향도(Customer Impact) 추적
- 이슈 해결 시 Zendesk 티켓 자동 업데이트
```

### Notion

```
설정: Settings → Integrations → Notion (또는 URL 붙여넣기)
기능:
- Notion 페이지 URL 붙여넣기 시 미리보기
- Linear 문서에서 Notion 링크 참조
- (직접 통합은 제한적, API를 통한 커스텀 연결 가능)
```

---

## 💻 통합 설정 실전 가이드

### GitHub + Linear 최적 설정

```
Step 1: GitHub 앱 설치
  Settings → Integrations → GitHub → Connect
  → 모든 저장소 또는 특정 저장소 선택

Step 2: 팀-저장소 매핑
  각 팀이 주로 작업하는 저장소를 매핑
  ENG 팀 → myapp-backend, myapp-frontend
  DES 팀 → myapp-design-system

Step 3: 자동화 규칙 설정
  ├── 브랜치 생성 시 → In Progress
  ├── PR 생성 시 → In Review
  └── PR 머지 시 → Done

Step 4: 브랜치 이름 컨벤션
  Linear 앱에서 "Copy branch name" 활용
  또는 팀 컨벤션에 맞게 수동 작성
```

### Discord + Linear 최적 설정

```
Step 1: Discord 봇 설치
  Settings → Integrations → Discord → Add to Discord
  → 서버 선택, 봇 권한 부여

Step 2: 알림 채널 설정
  ├── #linear-notifications → 일반 알림
  ├── #linear-urgent → Urgent/SLA 알림만
  └── (팀별 채널 선택적 추가)

Step 3: 알림 필터링
  너무 많은 알림은 무시되므로 중요한 것만 선택
  추천: 이슈 생성, 상태 변경(Done), SLA 위반

Step 4: 팀원에게 명령어 교육
  /linear issue → 이슈 생성
  /linear search → 검색
  /linear wrap → 요약
```

### 통합 시 주의사항

```
✅ DO
─────
- 알림 채널을 목적에 맞게 분리
- 중요한 알림만 선택 (알림 피로 방지)
- 통합 설정을 문서화해서 팀에 공유
- 정기적으로 통합 상태 확인 (연결 끊김 등)

❌ DON'T
────────
- 모든 이벤트를 하나의 채널에 보내기
- 통합 설정을 개인만 알고 있기
- 테스트 없이 프로덕션에 통합 설정
- 불필요한 통합 유지 (사용하지 않으면 제거)
```

---

## ✅ 체크포인트

- [ ] GitHub 통합을 설정하고 PR이 이슈와 연결되는가?
- [ ] PR 머지 시 이슈가 자동으로 Done이 되는가?
- [ ] 커밋/PR에 이슈 식별자를 일관되게 포함하고 있는가?
- [ ] Discord 통합을 설정하고 알림이 올바른 채널로 오는가?
- [ ] Discord에서 `/linear issue`, `/linear search`를 사용할 수 있는가?
- [ ] (Slack 사용 시) Slack 통합을 설정하고 알림/명령어가 동작하는가?
- [ ] 알림이 과도하지 않게 필터링되어 있는가?
- [ ] 팀에 통합 사용법을 공유했는가?

---

## ⚠️ 흔한 실수 & 해결법

### 실수 1: GitHub 저장소를 팀에 매핑하지 않음

**문제**: 저장소를 연결했는데 PR이 이슈와 자동 연결되지 않는다.

**해결법**: Settings → Team → GitHub에서 팀과 저장소 매핑을 확인한다.

### 실수 2: 모든 알림을 하나의 채널로

**문제**: 하루에 100개 이상 알림이 오면 아무도 안 본다.

**해결법**: 채널을 목적에 맞게 분리한다. 특히 Urgent/SLA 알림은 별도 채널로 분리해야 놓치지 않는다.

### 실수 3: Discord 봇 권한 부족

**문제**: 봇이 특정 채널에 메시지를 보내지 못한다.

**해결법**: Discord 서버 설정에서 Linear 봇의 채널 접근 권한을 확인한다. Send Messages, Embed Links 권한이 필요하다.

### 실수 4: GitHub 통합이 끊어진 것을 모름

**문제**: GitHub 앱 권한이 변경되거나 연결이 끊어지면 자동화가 멈춘다.

**해결법**: 주기적으로 Settings → Integrations에서 연결 상태를 확인한다. 팀 중 한 명이 통합 담당자(owner)가 되어 관리한다.

### 실수 5: Slack과 Discord를 동시에 같은 알림으로

**문제**: 같은 알림이 두 곳에서 오면 정보 과부하가 된다.

**해결법**: 팀의 주 커뮤니케이션 도구 하나에 집중한다. Slack이 주라면 Discord 알림은 최소화하고, 반대도 마찬가지.

### 실수 6: 통합 설정을 문서화하지 않음

**문제**: 설정한 사람이 퇴사하면 아무도 통합 구조를 모른다.

**해결법**: 어떤 통합이 어떤 설정으로 연결되어 있는지 문서화한다. Linear의 Project Document에 기록하는 것도 좋다.

---

## 🔗 더 알아보기

- [Linear Docs - GitHub Integration](https://linear.app/docs/github)
- [Linear Docs - Discord Integration](https://linear.app/docs/discord)
- [Linear Docs - Slack Integration](https://linear.app/docs/slack)
- [Linear Docs - Figma Integration](https://linear.app/docs/figma)
- [Linear Docs - Sentry Integration](https://linear.app/docs/sentry)
- [Linear Docs - All Integrations](https://linear.app/docs/integrations)

---

## 다음 단계

통합을 설정했다면 [../05-projects.md](../05-projects.md)에서 실전 미니 프로젝트에 도전하자.
