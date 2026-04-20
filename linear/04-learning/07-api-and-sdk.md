---
title: "GraphQL API와 SDK"
category: engineering
created: 2026-03-05
updated: 2026-03-05
author: "얼추마당"
status: draft
---

# 04-7. GraphQL API와 SDK

---

## 📌 핵심 개념

Linear은 GraphQL 기반 API를 제공한다. REST가 아닌 GraphQL을 선택한 이유는 클라이언트가 필요한 데이터만 정확히 요청할 수 있고, 단일 엔드포인트로 모든 데이터에 접근할 수 있기 때문이다.

### API 엔드포인트

```
https://api.linear.app/graphql
```

모든 API 요청은 이 단일 엔드포인트로 보낸다. HTTP POST 메서드를 사용한다.

---

### 인증 (Authentication)

#### 방법 1: Personal API Key

개인 사용이나 간단한 스크립트에 적합하다.

**발급 방법:**
```
Linear 앱 → Settings → Account → API → Personal API keys → Create key
```

**사용 방법:**
```bash
curl -X POST https://api.linear.app/graphql \
  -H "Content-Type: application/json" \
  -H "Authorization: lin_api_YOUR_API_KEY" \
  -d '{"query": "{ viewer { id name email } }"}'
```

**특징:**
- 간단하게 발급/사용
- 발급한 사용자의 권한으로 동작
- 키 노출 시 즉시 revoke 가능
- 서비스 간 연동보다는 개인 스크립트/테스트에 적합

#### 방법 2: OAuth2

서드파티 앱이나 팀 전체가 사용하는 통합에 적합하다.

**OAuth2 흐름:**
```
1. Linear Developer Settings에서 OAuth Application 생성
2. 사용자를 Linear 인증 페이지로 리다이렉트
   → https://linear.app/oauth/authorize?client_id=...&redirect_uri=...&scope=...
3. 사용자가 승인하면 authorization code 반환
4. Code를 access token으로 교환
   → POST https://api.linear.app/oauth/token
5. Access token으로 API 호출
```

**OAuth Scopes:**
| Scope | 설명 |
|-------|------|
| `read` | 데이터 읽기 |
| `write` | 데이터 쓰기 |
| `issues:create` | 이슈 생성만 |
| `admin` | 워크스페이스 관리 |

---

### Rate Limits

Linear API에는 요청 제한이 있다. GraphQL은 쿼리 복잡도 기반으로 제한한다.

#### 요청 제한

| 제한 유형 | 값 | 설명 |
|-----------|-----|------|
| **요청 수** | 시간당 1,800 요청 | HTTP 요청 기준 |
| **복잡도** | 요청당 최대 10,000 | 쿼리 복잡도 기준 |
| **페이로드 크기** | 요청당 최대 1MB | 요청 본문 크기 |

#### Rate Limit 응답 헤더

```
X-RateLimit-Requests-Limit: 1800
X-RateLimit-Requests-Remaining: 1795
X-RateLimit-Requests-Reset: 1709654400
X-RateLimit-Complexity-Limit: 10000
X-RateLimit-Complexity-Remaining: 9500
```

### 복잡도 계산

GraphQL 쿼리의 복잡도는 요청하는 필드와 연결(connections)에 따라 계산된다.

**기본 규칙:**
- 스칼라 필드: 0 복잡도
- 객체 필드: 1 복잡도
- 연결(Connection/목록): `first` 또는 `last` 값 x 하위 필드 복잡도
- 중첩이 깊을수록 복잡도 증가

**예시:**
```graphql
# 복잡도: 낮음 (~5)
query {
  issue(id: "issue-id") {
    id
    title
    state { name }
  }
}

# 복잡도: 중간 (~250)
query {
  issues(first: 50) {
    nodes {
      id
      title
      state { name }
      assignee { name }
    }
  }
}

# 복잡도: 높음 (~2500+)
query {
  issues(first: 50) {
    nodes {
      id
      title
      state { name }
      assignee { name }
      comments(first: 10) {
        nodes { body }
      }
      labels(first: 5) {
        nodes { name }
      }
    }
  }
}
```

**복잡도 줄이기 팁:**
- `first`/`last` 값을 최소화
- 필요한 필드만 요청
- 중첩 연결을 줄이기 (별도 쿼리로 분리)
- 페이지네이션 활용

---

## 💻 핵심 쿼리/뮤테이션 예제

### 쿼리: 현재 사용자 정보

```graphql
query Me {
  viewer {
    id
    name
    email
    admin
    createdAt
  }
}
```

### 쿼리: 이슈 목록 조회

```graphql
query Issues($teamId: String!, $first: Int) {
  team(id: $teamId) {
    issues(first: $first, orderBy: updatedAt) {
      nodes {
        id
        identifier
        title
        priority
        state {
          name
          type
        }
        assignee {
          name
        }
        labels {
          nodes {
            name
          }
        }
        createdAt
        updatedAt
      }
      pageInfo {
        hasNextPage
        endCursor
      }
    }
  }
}
```

Variables:
```json
{
  "teamId": "team-uuid",
  "first": 20
}
```

### 쿼리: 특정 이슈 상세 조회

```graphql
query IssueDetail($id: String!) {
  issue(id: $id) {
    id
    identifier
    title
    description
    priority
    estimate
    dueDate
    state {
      name
      type
    }
    assignee {
      id
      name
      email
    }
    project {
      id
      name
    }
    cycle {
      id
      name
      number
    }
    labels {
      nodes {
        id
        name
        color
      }
    }
    comments {
      nodes {
        id
        body
        user {
          name
        }
        createdAt
      }
    }
    children {
      nodes {
        id
        identifier
        title
        state {
          name
        }
      }
    }
    relations {
      nodes {
        type
        relatedIssue {
          identifier
          title
        }
      }
    }
  }
}
```

### 뮤테이션: 이슈 생성

```graphql
mutation CreateIssue($input: IssueCreateInput!) {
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
```

Variables:
```json
{
  "input": {
    "teamId": "team-uuid",
    "title": "로그인 페이지 UI 개선",
    "description": "로그인 폼의 반응형 레이아웃을 개선한다.",
    "priority": 3,
    "labelIds": ["label-uuid-1"],
    "assigneeId": "user-uuid"
  }
}
```

### 뮤테이션: 이슈 업데이트

```graphql
mutation UpdateIssue($id: String!, $input: IssueUpdateInput!) {
  issueUpdate(id: $id, input: $input) {
    success
    issue {
      id
      identifier
      title
      state {
        name
      }
      priority
    }
  }
}
```

Variables:
```json
{
  "id": "issue-uuid",
  "input": {
    "stateId": "done-state-uuid",
    "priority": 2
  }
}
```

### 뮤테이션: 코멘트 추가

```graphql
mutation CreateComment($input: CommentCreateInput!) {
  commentCreate(input: $input) {
    success
    comment {
      id
      body
      createdAt
    }
  }
}
```

Variables:
```json
{
  "input": {
    "issueId": "issue-uuid",
    "body": "PR이 머지되었습니다. QA 확인 부탁드립니다."
  }
}
```

---

## TypeScript SDK (@linear/sdk)

### 설치

```bash
npm install @linear/sdk
# 또는
pnpm add @linear/sdk
```

### 기본 사용법

```typescript
import { LinearClient } from "@linear/sdk";

// 클라이언트 초기화
const linear = new LinearClient({
  apiKey: process.env.LINEAR_API_KEY,
});

// 현재 사용자 정보
async function getMe() {
  const me = await linear.viewer;
  console.log(`${me.name} (${me.email})`);
}

// 이슈 목록 조회
async function getTeamIssues(teamKey: string) {
  const team = await linear.team(teamKey);
  const issues = await team.issues({
    first: 20,
    orderBy: LinearDocument.PaginationOrderBy.UpdatedAt,
  });

  for (const issue of issues.nodes) {
    const state = await issue.state;
    const assignee = await issue.assignee;
    console.log(
      `${issue.identifier}: ${issue.title} [${state?.name}] → ${assignee?.name || "미할당"}`
    );
  }
}

// 이슈 생성
async function createIssue(teamId: string) {
  const issue = await linear.createIssue({
    teamId,
    title: "SDK로 생성한 이슈",
    description: "TypeScript SDK를 사용해 생성한 이슈입니다.",
    priority: 3, // Medium
  });

  if (issue.success && issue.issue) {
    const created = await issue.issue;
    console.log(`생성됨: ${created.identifier} - ${created.title}`);
    console.log(`URL: ${created.url}`);
  }
}

// 이슈 상태 업데이트
async function updateIssueStatus(issueId: string, stateId: string) {
  const result = await linear.updateIssue(issueId, {
    stateId,
  });

  if (result.success) {
    console.log("이슈 상태 업데이트 완료");
  }
}

// 팀 목록 조회
async function getTeams() {
  const teams = await linear.teams();
  for (const team of teams.nodes) {
    console.log(`${team.name} (${team.key})`);
  }
}
```

### 페이지네이션

```typescript
async function getAllIssues(teamId: string) {
  let hasMore = true;
  let cursor: string | undefined;
  const allIssues = [];

  while (hasMore) {
    const response = await linear.issues({
      first: 50,
      after: cursor,
      filter: {
        team: { id: { eq: teamId } },
        state: { type: { nin: ["completed", "canceled"] } },
      },
    });

    allIssues.push(...response.nodes);
    hasMore = response.pageInfo.hasNextPage;
    cursor = response.pageInfo.endCursor;
  }

  console.log(`총 ${allIssues.length}개 이슈`);
  return allIssues;
}
```

### 필터링

```typescript
// 미할당 Urgent/High 이슈 조회
async function getUnassignedHighPriority() {
  const issues = await linear.issues({
    filter: {
      priority: { in: [1, 2] }, // Urgent, High
      assignee: { null: true },
      state: { type: { nin: ["completed", "canceled"] } },
    },
  });

  return issues.nodes;
}

// 특정 라벨의 이슈 조회
async function getIssuesByLabel(labelName: string) {
  const issues = await linear.issues({
    filter: {
      labels: { name: { eq: labelName } },
    },
  });

  return issues.nodes;
}
```

---

## Webhooks

Webhooks를 사용하면 Linear에서 이벤트가 발생할 때 지정한 URL로 HTTP POST 요청을 보낸다.

### 지원 리소스

| 리소스 | 이벤트 |
|--------|--------|
| **Issue** | create, update, remove |
| **Comment** | create, update, remove |
| **Cycle** | create, update, remove |
| **Project** | create, update, remove |
| **ProjectUpdate** | create, update, remove |
| **IssueLabel** | create, update, remove |
| **Reaction** | create, remove |

### HTTP 헤더

Webhook 요청에 포함되는 헤더:

```
Content-Type: application/json
User-Agent: Linear-Webhook
Linear-Delivery: <delivery-uuid>
Linear-Event: <event-type>
Linear-Signature: <hmac-signature>
```

### 페이로드 구조

```json
{
  "action": "create",
  "type": "Issue",
  "createdAt": "2026-03-05T10:00:00.000Z",
  "data": {
    "id": "issue-uuid",
    "identifier": "ENG-123",
    "title": "새로운 이슈",
    "priority": 3,
    "state": {
      "id": "state-uuid",
      "name": "Todo",
      "type": "unstarted"
    },
    "team": {
      "id": "team-uuid",
      "key": "ENG",
      "name": "Engineering"
    },
    "assignee": {
      "id": "user-uuid",
      "name": "Alice"
    },
    "labels": [
      {
        "id": "label-uuid",
        "name": "Bug"
      }
    ]
  },
  "url": "https://linear.app/workspace/issue/ENG-123",
  "organizationId": "org-uuid"
}
```

**업데이트 시 추가 필드 (updatedFrom):**
```json
{
  "action": "update",
  "type": "Issue",
  "data": {
    "id": "issue-uuid",
    "stateId": "new-state-uuid",
    "priority": 2
  },
  "updatedFrom": {
    "stateId": "old-state-uuid",
    "priority": 3,
    "updatedAt": "2026-03-04T10:00:00.000Z"
  }
}
```

### 보안: HMAC-SHA256 서명 검증

Webhook 요청의 진위를 확인하기 위해 HMAC-SHA256 서명을 검증한다.

```typescript
import crypto from "crypto";

function verifyWebhookSignature(
  body: string,
  signature: string,
  secret: string
): boolean {
  const hmac = crypto.createHmac("sha256", secret);
  hmac.update(body);
  const digest = hmac.digest("hex");
  return crypto.timingSafeEqual(
    Buffer.from(signature),
    Buffer.from(digest)
  );
}

// Express.js 예시
app.post("/webhook/linear", (req, res) => {
  const signature = req.headers["linear-signature"] as string;
  const isValid = verifyWebhookSignature(
    JSON.stringify(req.body),
    signature,
    process.env.LINEAR_WEBHOOK_SECRET!
  );

  if (!isValid) {
    return res.status(401).send("Invalid signature");
  }

  // Webhook 처리
  const { action, type, data } = req.body;
  console.log(`${type} ${action}: ${data.identifier || data.id}`);

  res.status(200).send("OK");
});
```

### 재시도 정책

Webhook 전송이 실패하면 Linear은 자동으로 재시도한다.

| 재시도 | 대기 시간 |
|--------|-----------|
| 1차 | 1분 후 |
| 2차 | 5분 후 |
| 3차 | 30분 후 |
| 4차 | 2시간 후 |
| 5차 | 12시간 후 |

- 응답 코드 2xx → 성공
- 응답 코드 4xx/5xx 또는 타임아웃(30초) → 재시도
- 5회 재시도 후에도 실패하면 Webhook 비활성화

### IP 화이트리스트

Linear Webhook은 고정 IP 범위에서 전송된다. 방화벽이 있는 경우 화이트리스트에 추가해야 한다.

```
35.231.147.226
35.243.134.228
```

> 최신 IP 목록은 Linear 공식 문서를 확인한다.

### 웹훅 생성 GraphQL 뮤테이션

```graphql
mutation CreateWebhook($input: WebhookCreateInput!) {
  webhookCreate(input: $input) {
    success
    webhook {
      id
      url
      enabled
      createdAt
    }
  }
}
```

Variables:
```json
{
  "input": {
    "url": "https://your-server.com/webhook/linear",
    "teamId": "team-uuid",
    "resourceTypes": ["Issue", "Comment"],
    "secret": "your-webhook-secret",
    "enabled": true
  }
}
```

웹훅 목록 조회:
```graphql
query Webhooks {
  webhooks {
    nodes {
      id
      url
      enabled
      resourceTypes
      team {
        name
      }
      createdAt
    }
  }
}
```

---

## ✅ 체크포인트

- [ ] Personal API Key를 발급받았는가?
- [ ] GraphQL 쿼리로 이슈 목록을 조회할 수 있는가?
- [ ] 뮤테이션으로 이슈를 생성/업데이트할 수 있는가?
- [ ] @linear/sdk를 설치하고 기본 작업을 수행할 수 있는가?
- [ ] 페이지네이션을 사용해 전체 데이터를 가져올 수 있는가?
- [ ] Rate Limits를 이해하고 복잡도를 관리할 수 있는가?
- [ ] Webhook을 생성하고 서명 검증을 구현할 수 있는가?
- [ ] Apollo Studio에서 API 스키마를 탐색할 수 있는가?

---

## ⚠️ 흔한 실수 & 해결법

### 실수 1: API Key를 코드에 하드코딩

**문제**: API Key가 Git에 커밋되면 보안 위험이 있다.

**해결법**: 환경 변수를 사용한다. `.env` 파일에 저장하고 `.gitignore`에 추가한다.

```bash
# .env
LINEAR_API_KEY=lin_api_xxxxxxxxxxxx
```

```typescript
const linear = new LinearClient({
  apiKey: process.env.LINEAR_API_KEY,
});
```

### 실수 2: 복잡도를 고려하지 않은 쿼리

**문제**: 한 번에 모든 데이터를 가져오려 해서 복잡도 제한에 걸린다.

**해결법**: `first` 값을 작게 시작하고 (20~50), 중첩 연결은 최소화한다. 필요하면 별도 쿼리로 분리한다.

### 실수 3: Webhook 서명 검증 안 함

**문제**: 서명을 검증하지 않으면 누구나 가짜 Webhook 요청을 보낼 수 있다.

**해결법**: 반드시 HMAC-SHA256 서명을 검증한다. `crypto.timingSafeEqual`을 사용해 타이밍 공격을 방지한다.

### 실수 4: Webhook 응답 시간 초과

**문제**: Webhook 핸들러에서 무거운 작업을 동기적으로 처리하면 30초 타임아웃에 걸린다.

**해결법**: Webhook을 받으면 즉시 200 응답을 보내고, 실제 처리는 비동기/큐로 처리한다.

```typescript
app.post("/webhook/linear", (req, res) => {
  // 즉시 응답
  res.status(200).send("OK");

  // 비동기 처리
  processWebhook(req.body).catch(console.error);
});
```

### 실수 5: 페이지네이션 없이 전체 데이터 요청

**문제**: `first: 250`으로 한 번에 가져오면 복잡도 초과/응답 지연이 발생한다.

**해결법**: `first: 50`으로 페이지네이션을 구현한다. `pageInfo.hasNextPage`와 `endCursor`를 활용한다.

### 실수 6: OAuth Access Token을 영구 저장

**문제**: Access Token이 만료될 수 있다.

**해결법**: Refresh Token을 사용해 자동 갱신 로직을 구현한다.

---

## 🔗 더 알아보기

- [Linear API Reference](https://developers.linear.app/docs)
- [Linear SDK Getting Started](https://developers.linear.app/docs/sdk/getting-started)
- [Linear Webhooks](https://developers.linear.app/docs/webhooks)
- [Linear OAuth](https://developers.linear.app/docs/oauth/authentication)
- [Apollo Studio - Linear API](https://studio.apollographql.com/public/Linear-API/variant/current/home)
- [Linear GraphQL Examples](https://developers.linear.app/docs/graphql/working-with-the-graphql-api)

---

## 다음 단계

API와 SDK를 익혔다면 [08-integrations.md](./08-integrations.md)에서 외부 서비스 통합을 배우자.
