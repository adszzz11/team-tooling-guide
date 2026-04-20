---
title: "실전 셋업 가이드 — Linear + GitHub + Discord 연동"
category: engineering
created: 2026-04-21
updated: 2026-04-21
author: "Simon"
status: draft
---

# 실전 셋업 가이드

이 문서의 순서대로 따라하면 Linear + GitHub + Discord 3도구 연동이 완성된다.

**소요 시간**: 약 1~2시간  
**사전 준비**: Linear 계정 + GitHub 레포 + Discord 서버(관리 권한)

---

## Step 1. Linear 워크스페이스 셋업 (15분)

### 1-1. 팀 생성

```
linear.app > Create Workspace (또는 기존 워크스페이스 사용)
> Settings > Teams > Create Team
> 팀 식별자 설정 (예: ENG, OPS, DES)
```

### 1-2. 워크플로우 커스터마이징

```
Settings > Teams > {팀} > Workflow
> 상태 확인: Backlog → Todo → In Progress → In Review → Done → Cancelled
> "In Review" 상태가 없으면 추가 (GitHub PR 연동에 필요)
```

### 1-3. 라벨 설정

```
Settings > Teams > {팀} > Labels
> 추가 권장: feature, bug, docs, infra, design
```

---

## Step 2. GitHub 연동 (10분)

### 2-1. Linear에서 GitHub 연결

```
Linear > Settings > Workspace > Integrations > GitHub
> "Connect" 클릭
> GitHub 계정 인증 (OAuth)
> 연결할 저장소 선택 (여러 개 가능)
> 팀 ↔ 저장소 매핑 설정
```

### 2-2. 자동 상태 변경 설정

```
Linear > Settings > Integrations > GitHub
> "Auto-close issues" 활성화
> "Mark as In Review when PR is opened" 활성화
> "Mark as Done when PR is merged" 활성화
```

### 2-3. 브랜치 네이밍 규칙 확인

Linear 이슈에서 "Copy branch name" 클릭 시 생성되는 형식:

```
{username}/{team-id}-{issue-number}-{issue-title-slug}
예: simon/eng-123-add-user-authentication
```

---

## Step 3. Discord 서버 준비 (15분)

### 3-1. 채널 생성

```
Discord 서버 > 카테고리 생성: "📋 PROJECT"
> #linear-updates (Linear 알림 수신)
> #github-prs (PR 알림)
> #github-deploys (배포 알림)
```

### 3-2. Webhook URL 생성 (GitHub용)

```
#github-prs > 채널 설정(⚙️) > 연동 > 웹후크
> "새 웹후크" > 이름: "GitHub PR Bot"
> 웹후크 URL 복사 → 메모
```

#github-deploys에도 동일하게 생성.

### 3-3. GitHub → Discord Webhook 연결

```
GitHub > Repo > Settings > Webhooks > Add webhook
> Payload URL: {Discord Webhook URL}/github  ← 끝에 /github 붙이기!
> Content type: application/json
> Events: "Let me select individual events"
  > Pull requests ✅
  > Pushes ✅ (main 브랜치만 필터)
  > Workflow runs ✅
```

---

## Step 4. Linear ↔ Discord 연동 (10분)

### 4-1. Linear Discord 통합 활성화

```
Linear > Settings > Workspace > Integrations > Discord
> "Connect" 클릭
> Discord 계정 인증
> 서버 선택
> 알림 채널 선택: #linear-updates
```

### 4-2. 알림 범위 설정

```
Linear > Settings > Integrations > Discord
> 팀 선택: {팀 이름}
> 알림 이벤트:
  ✅ Issue created
  ✅ Issue status changed
  ✅ Issue assigned
  ☐ Issue comment (너무 많으면 끄기)
  ✅ Project status changed
```

---

## Step 5. Claude Code MCP 연동 (선택, 10분)

### 5-1. linear-mcp-server 설치

```bash
# Homebrew (macOS)
brew install linear-mcp-server

# 또는 npm
npm install -g @anthropic/linear-mcp-server
```

### 5-2. Linear API Key 발급

```
Linear > Settings > Account > API > Personal API keys
> "Create key" > 이름: "claude-code" > 생성 > 키 복사
```

### 5-3. .mcp.json 설정

프로젝트 루트에 `.mcp.json` 생성:

```json
{
  "mcpServers": {
    "linear": {
      "type": "stdio",
      "command": "linear-mcp-server",
      "env": {
        "LINEAR_API_KEY": "{발급받은 API 키}"
      }
    }
  }
}
```

> ⚠️ `.mcp.json`에 API 키가 포함되면 `.gitignore`에 추가할 것.

### 5-4. 연동 확인

```bash
claude
# 프롬프트: "Linear 팀 목록 조회해줘"
# → MCP를 통해 Linear API 호출, 팀 정보 반환
```

---

## Step 6. 검증 (10분)

### 전체 플로우 테스트

1. **Linear에서 이슈 생성** → Discord #linear-updates에 알림 오는지 확인
2. **이슈에서 "Copy branch name"** → 브랜치 생성 → 커밋 → PR 생성
3. **PR 생성** → Discord #github-prs에 알림 + Linear 이슈 상태 "In Review" 확인
4. **PR 머지** → Discord #github-deploys 알림 + Linear 이슈 상태 "Done" 확인
5. **(선택) Claude Code** → `/sync-linear` 실행 → 현황 문서 생성 확인

---

## 트러블슈팅

| 증상 | 원인 | 해결 |
|---|---|---|
| GitHub → Discord 알림 안 옴 | Webhook URL 끝에 `/github` 누락 | URL에 `/github` 추가 |
| Linear → Discord 알림 안 옴 | 알림 범위 설정 안 됨 | Linear Integration 설정에서 팀/이벤트 확인 |
| PR 머지해도 Linear 이슈 안 닫힘 | Auto-close 비활성 | Linear GitHub Integration > Auto-close 확인 |
| 커밋에 이슈 ID 넣었는데 연결 안 됨 | 이슈 식별자 형식 틀림 | `ENG-123` 형식 확인 (대문자 팀 ID) |
| MCP 연결 실패 | API Key 만료 또는 서버 미설치 | `linear-mcp-server` 설치 확인, 키 재발급 |

---

## 유지보수 체크리스트 (월 1회)

- [ ] Discord Webhook URL 유효성 확인
- [ ] Linear API Key 만료일 확인
- [ ] GitHub Webhook 전송 실패 로그 확인 (Settings > Webhooks > Recent Deliveries)
- [ ] 알림 채널 noise 레벨 적정한지 팀 피드백 수렴
- [ ] 불필요한 알림 이벤트 비활성화
