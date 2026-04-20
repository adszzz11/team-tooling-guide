---
title: "Linear 치트시트"
category: engineering
created: 2026-03-05
updated: 2026-03-05
author: "얼추마당"
status: draft
---

# Linear 치트시트

빠른 참조를 위한 치트시트. 자주 쓰는 단축키, 상태, API 스니펫을 모아놓았다.

---

## 키보드 단축키

### 글로벌

| 단축키 | 동작 |
|--------|------|
| `?` | 키보드 단축키 목록 보기 |
| `Cmd+K` | Command Palette (글로벌 검색/명령) |
| `/` | 현재 뷰에서 검색 |
| `C` | 새 이슈 생성 |
| `Cmd+Shift+C` | 어디서든 새 이슈 생성 (글로벌) |

### 네비게이션

| 단축키 | 동작 |
|--------|------|
| `G` then `I` | My Issues (내 이슈) |
| `G` then `V` | Views (커스텀 뷰) |
| `G` then `B` | Backlog |
| `G` then `A` | Active Cycle (현재 사이클) |
| `G` then `P` | Projects |
| `G` then `S` | Settings |
| `G` then `T` | Triage |

### 이슈 목록에서

| 단축키 | 동작 |
|--------|------|
| `J` / `K` | 아래/위 이슈 이동 |
| `X` | 이슈 선택/해제 |
| `Enter` | 이슈 상세 열기 |
| `Space` | 이슈 미리보기 (Peek) |
| `Shift+H` | 이슈 숨기기 (Triage Snooze) |

### 이슈 편집 (이슈 선택 상태에서)

| 단축키 | 동작 |
|--------|------|
| `E` | 설명 편집 |
| `T` | 제목 편집 |
| `A` | 담당자 변경 |
| `L` | 라벨 변경 |
| `P` | 프로젝트 설정 |
| `Shift+P` | 우선순위 설정 |
| `Shift+C` | 사이클 설정 |
| `Shift+D` | 마감일 설정 |
| `S` | 상태 변경 |
| `F` | 필터 열기 |
| `V` | 뷰 변경 (List/Board/Timeline) |

### 우선순위 설정

| 단축키 | 우선순위 |
|--------|---------|
| `1` | 🔴 Urgent |
| `2` | 🟠 High |
| `3` | 🟡 Medium |
| `4` | 🔵 Low |
| `0` | ⚪ None |

### Triage 단축키

| 단축키 | 동작 |
|--------|------|
| `1` | Accept (수락) |
| `2` | Duplicate (중복) |
| `3` | Decline (거절) |
| `H` | Snooze (보류) |

### 편집기 (Markdown)

| 단축키 | 동작 |
|--------|------|
| `Cmd+B` | 볼드 |
| `Cmd+I` | 이탤릭 |
| `Cmd+Shift+K` | 코드 |
| `Cmd+Shift+X` | 취소선 |
| `Cmd+Shift+7` | 번호 목록 |
| `Cmd+Shift+8` | 불릿 목록 |
| `Cmd+Shift+9` | 체크리스트 |
| `Cmd+Enter` | 이슈 생성/저장 |

---

## 이슈 상태 카테고리

```
┌────────────────────────────────────────────────────┐
│                                                    │
│  Backlog    Unstarted   Started    Completed  Canceled │
│  ────────   ─────────   ───────   ─────────  ──────── │
│  ○ 점선원   ○ 빈 원     ◐ 반원    ● 채운 원   ⊘ 취소   │
│  (회색)     (회색)      (노란색)   (보라색)    (회색)   │
│                                                    │
└────────────────────────────────────────────────────┘
```

| 카테고리 | 아이콘 | 기본 상태 | 설명 |
|----------|--------|-----------|------|
| **Backlog** | ○ (점선) | Backlog, Triage | 시작 전, 우선순위 낮음/미정 |
| **Unstarted** | ○ (빈 원) | Todo | 곧 시작할 작업 |
| **Started** | ◐ (반원) | In Progress | 진행 중 |
| **Completed** | ● (채운 원) | Done | 완료 |
| **Canceled** | ⊘ (취소) | Canceled | 취소/안 할 것 |

---

## 우선순위 레벨

| 값 | 이름 | 아이콘 | 설명 | 사용 예시 |
|-----|------|--------|------|-----------|
| 1 | **Urgent** | 🔴 | 즉시 처리 | 프로덕션 장애, 보안 이슈 |
| 2 | **High** | 🟠 | 이번 사이클에 처리 | 핵심 기능 버그, 블로커 |
| 3 | **Medium** | 🟡 | 곧 처리 | 일반 기능, 개선 |
| 4 | **Low** | 🔵 | 여유 있을 때 | 기술 부채, 미미한 개선 |
| 0 | **None** | ⚪ | 미지정 | Triage 전 |

---

## SLA 상태 아이콘

| 상태 | 아이콘 | 의미 | 경과율 |
|------|--------|------|--------|
| **On Time** | 🟢 (녹색) | SLA 기한 내 | 0~74% |
| **At Risk** | 🟡 (노란색) | SLA 기한 임박 | 75~99% |
| **Breached** | 🔥 (빨간색/불) | SLA 기한 초과 | 100%+ |

---

## 추정치 (Estimate)

### Linear Scale

| 값 | 의미 |
|-----|------|
| 0.25 | 매우 작은 작업 (30분 이내) |
| 0.5 | 작은 작업 (반나절) |
| 1 | 표준 작업 (하루) |
| 2 | 중간 작업 (2~3일) |
| 4 | 큰 작업 (일주일) → 쪼개기 고려 |

### T-shirt Sizing

| 값 | 의미 |
|-----|------|
| XS | 30분 이내 |
| S | 반나절 |
| M | 하루 |
| L | 2~3일 |
| XL | 일주일 → 쪼개기 고려 |

---

## API Rate Limits

| 제한 유형 | 값 |
|-----------|-----|
| 요청 수 | 시간당 1,800 요청 |
| 복잡도 | 요청당 최대 10,000 |
| 페이로드 | 요청당 최대 1MB |

**응답 헤더:**
```
X-RateLimit-Requests-Limit: 1800
X-RateLimit-Requests-Remaining: 1795
X-RateLimit-Requests-Reset: <unix-timestamp>
X-RateLimit-Complexity-Limit: 10000
X-RateLimit-Complexity-Remaining: 9500
```

---

## Webhook IP 화이트리스트

```
35.231.147.226
35.243.134.228
```

> 최신 IP는 Linear 공식 문서 확인: https://developers.linear.app/docs/webhooks

---

## GraphQL 자주 쓰는 쿼리 스니펫

### 현재 사용자

```graphql
query {
  viewer {
    id
    name
    email
  }
}
```

### 팀 목록

```graphql
query {
  teams {
    nodes {
      id
      name
      key
    }
  }
}
```

### 이슈 목록 (필터링)

```graphql
query($teamId: String!) {
  team(id: $teamId) {
    issues(
      first: 50
      filter: {
        state: { type: { nin: ["completed", "canceled"] } }
      }
      orderBy: updatedAt
    ) {
      nodes {
        id
        identifier
        title
        priority
        state { name type }
        assignee { name }
      }
      pageInfo {
        hasNextPage
        endCursor
      }
    }
  }
}
```

### 이슈 생성

```graphql
mutation($input: IssueCreateInput!) {
  issueCreate(input: $input) {
    success
    issue {
      id
      identifier
      title
      url
    }
  }
}
# Variables:
# {
#   "input": {
#     "teamId": "...",
#     "title": "이슈 제목",
#     "priority": 3
#   }
# }
```

### 이슈 상태 업데이트

```graphql
mutation($id: String!, $input: IssueUpdateInput!) {
  issueUpdate(id: $id, input: $input) {
    success
    issue {
      id
      identifier
      state { name }
    }
  }
}
# Variables:
# {
#   "id": "issue-uuid",
#   "input": { "stateId": "done-state-uuid" }
# }
```

### 코멘트 추가

```graphql
mutation($input: CommentCreateInput!) {
  commentCreate(input: $input) {
    success
    comment {
      id
      body
    }
  }
}
# Variables:
# {
#   "input": {
#     "issueId": "issue-uuid",
#     "body": "코멘트 내용"
#   }
# }
```

### 워크플로우 상태 목록

```graphql
query($teamId: String!) {
  team(id: $teamId) {
    states {
      nodes {
        id
        name
        type
        position
      }
    }
  }
}
```

### 현재 사이클 이슈

```graphql
query($teamId: String!) {
  team(id: $teamId) {
    activeCycle {
      id
      name
      number
      startsAt
      endsAt
      issues {
        nodes {
          identifier
          title
          state { name }
          assignee { name }
        }
      }
    }
  }
}
```

### Webhook 생성

```graphql
mutation($input: WebhookCreateInput!) {
  webhookCreate(input: $input) {
    success
    webhook {
      id
      url
      enabled
    }
  }
}
# Variables:
# {
#   "input": {
#     "url": "https://your-server.com/webhook",
#     "teamId": "team-uuid",
#     "resourceTypes": ["Issue", "Comment"],
#     "secret": "your-secret"
#   }
# }
```

### 프로젝트 목록

```graphql
query {
  projects(
    first: 20
    filter: { state: { type: { eq: "started" } } }
  ) {
    nodes {
      id
      name
      state
      progress
      startDate
      targetDate
      lead { name }
    }
  }
}
```

---

## SDK 빠른 시작

```bash
npm install @linear/sdk
```

```typescript
import { LinearClient } from "@linear/sdk";

const linear = new LinearClient({ apiKey: "lin_api_xxx" });

// 내 이슈
const me = await linear.viewer;
const myIssues = await me.assignedIssues({
  filter: { state: { type: { nin: ["completed", "canceled"] } } },
});

// 이슈 생성
await linear.createIssue({
  teamId: "team-uuid",
  title: "새 이슈",
  priority: 3,
});

// 이슈 업데이트
await linear.updateIssue("issue-uuid", {
  stateId: "done-state-uuid",
});
```

---

## GitHub 연동 키워드

| 키워드 | 위치 | 효과 |
|--------|------|------|
| `ENG-123` | 커밋/PR/브랜치 | 이슈에 링크 |
| `Fixes ENG-123` | PR 본문 | 머지 시 이슈 Done |
| `Closes ENG-123` | PR 본문 | 머지 시 이슈 Done |
| `Related to ENG-123` | PR 본문 | 이슈에 링크만 |

---

## Discord 명령어

| 명령어 | 설명 |
|--------|------|
| `/linear issue` | 이슈 생성 모달 |
| `/linear search [query]` | 이슈 검색 |
| `/linear wrap` | 팀 활동 요약 |

---

## 프로젝트 상태 흐름

```
Planned ──→ Started ──→ Completed
                │
                ├──→ Paused ──→ Started
                │
                └──→ Canceled
```

---

## 이니셔티브 상태

| 상태 | 설명 |
|------|------|
| Planned | 계획 단계 |
| Active | 진행 중 |
| Completed | 완료 |

---

## 빠른 참조 URL

| 리소스 | URL |
|--------|-----|
| Linear 앱 | https://linear.app |
| API 엔드포인트 | https://api.linear.app/graphql |
| API 문서 | https://developers.linear.app |
| Changelog | https://linear.app/changelog |
| Status | https://linearstatus.com |
| Apollo Studio | https://studio.apollographql.com/public/Linear-API |
