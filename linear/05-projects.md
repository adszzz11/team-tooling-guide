---
title: "실전 미니 프로젝트"
category: engineering
created: 2026-03-05
updated: 2026-03-05
author: "얼추마당"
status: draft
---

# 05. 실전 미니 프로젝트

학습한 내용을 실전에 적용하는 4개의 미니 프로젝트다. 난이도 순서대로 진행하는 것을 추천한다.

---

## 미니 프로젝트 1: 팀 워크스페이스 셋업

**난이도: 🟢 입문**
**소요 시간: 1~2시간**
**관련 학습: [01-workspace-and-teams.md](./04-learning/01-workspace-and-teams.md), [02-issues-and-workflows.md](./04-learning/02-issues-and-workflows.md)**

### 목표

실제 팀에서 사용할 수 있는 Linear 워크스페이스를 처음부터 끝까지 설정한다.

### 단계별 구현 가이드

#### Step 1: 워크스페이스 생성 (10분)

```
1. https://linear.app 접속 → "Create a workspace"
2. 워크스페이스 이름: 팀/회사 이름 (예: 얼추마당)
3. URL slug: 영문 소문자 (예: eolchu)
4. 추정치 단위: Linear Scale 선택 (0.25~4)
```

#### Step 2: 팀 생성 (15분)

```
최소 2개 팀 생성:

팀 1: Engineering
├── 식별자: ENG
├── 아이콘: 🔧
└── 설명: "소프트웨어 개발 및 유지보수"

팀 2: Product
├── 식별자: PRD
├── 아이콘: 📦
└── 설명: "제품 기획 및 관리"
```

#### Step 3: 워크플로우 커스터마이징 (15분)

```
Engineering 팀 워크플로우:
Backlog:     Triage → Backlog
Unstarted:   Todo
Started:     In Progress → In Review → QA
Completed:   Done → Deployed
Canceled:    Canceled → Won't Fix

Product 팀 워크플로우:
Backlog:     Triage → Backlog
Unstarted:   Todo → Ready for Dev
Started:     In Progress → Reviewing
Completed:   Done
Canceled:    Canceled
```

#### Step 4: 라벨 설정 (15분)

```
워크스페이스 라벨 (모든 팀 공유):
Type:
├── Bug           (🔴 빨간색)
├── Feature       (🟢 초록색)
├── Improvement   (🔵 파란색)
├── Chore         (⚪ 회색)
└── Docs          (🟡 노란색)

Engineering 팀 라벨:
Area:
├── Frontend      (🟣 보라색)
├── Backend       (🟤 갈색)
├── Mobile        (🟠 주황색)
└── DevOps        (⚫ 검은색)
```

#### Step 5: 사이클 설정 (10분)

```
각 팀에 사이클 설정:
├── 기간: 2주
├── 시작 요일: 월요일
├── 자동 생성: ON
└── 미완료 이월: ON
```

#### Step 6: 멤버 초대 (10분)

```
1. Settings → Members → "Invite people"
2. 이메일 주소 입력 또는 초대 링크 공유
3. 역할 설정: Admin (1~2명), Member (나머지)
4. 팀 할당
```

#### Step 7: 샘플 이슈 생성 (15분)

```
각 팀에 최소 5개 이슈 생성:

ENG-1: 사용자 인증 API 구현 (Feature, High, 2pt)
ENG-2: 로그인 페이지 UI (Feature, Medium, 1pt)
ENG-3: CI/CD 파이프라인 설정 (Chore, Medium, 2pt)
ENG-4: 메인 페이지 로딩 속도 개선 (Improvement, Low, 1pt)
ENG-5: 회원가입 이메일 인증 오류 (Bug, High, 0.5pt)

PRD-1: 회원가입 플로우 기획 (Feature, High, 2pt)
PRD-2: 대시보드 UX 리서치 (Feature, Medium, 4pt)
PRD-3: 경쟁사 분석 문서 (Docs, Low, 1pt)
PRD-4: 결제 기능 PRD 작성 (Feature, High, 2pt)
PRD-5: 사용자 인터뷰 정리 (Chore, Medium, 1pt)
```

#### Step 8: 프로젝트 생성 (10분)

```
프로젝트: "MVP 출시"
├── 팀: Engineering + Product
├── 리드: [팀 리드]
├── 시작일: 오늘
├── 목표일: 6주 후
├── 관련 이슈: ENG-1, ENG-2, PRD-1, PRD-4
└── Milestone 1: "인증 시스템 완성" (2주 후)
    Milestone 2: "핵심 기능 구현" (4주 후)
    Milestone 3: "베타 테스트 & 출시" (6주 후)
```

### 완료 기준

- [ ] 워크스페이스가 생성되었다
- [ ] 2개 이상 팀이 있고 각각 커스텀 워크플로우가 설정되었다
- [ ] 라벨 체계 (Label Groups)가 잡혀있다
- [ ] 사이클 자동 생성이 설정되었다
- [ ] 최소 10개 이슈가 있고 속성이 채워져 있다
- [ ] 프로젝트가 생성되고 마일스톤이 설정되었다
- [ ] 멤버가 초대되었다 (최소 본인)

---

## 미니 프로젝트 2: 이슈 트리아지 워크플로우 구축

**난이도: 🟡 중급**
**소요 시간: 2~3시간**
**관련 학습: [05-triage-and-sla.md](./04-learning/05-triage-and-sla.md), [06-automation.md](./04-learning/06-automation.md)**

### 목표

팀에 들어오는 이슈를 체계적으로 분류하는 Triage 시스템을 구축한다.

### 단계별 구현 가이드

#### Step 1: Triage 활성화 (5분)

```
Settings → Team → Triage → Enable
→ 새 이슈의 기본 상태가 Triage로 변경됨
```

#### Step 2: Triage Responsibility 설정 (10분)

```
Settings → Team → Triage → Responsibility
├── 로테이션 주기: Weekly
├── 참여 멤버: 팀원 전체 (또는 선택)
└── 시작 날짜: 다음 월요일
```

#### Step 3: Triage Rules 설정 (30분)

최소 5개 규칙을 만든다:

```
Rule 1: 보안 이슈 자동 에스컬레이션
  IF 제목 contains "security" OR "vulnerability" OR "CVE"
  THEN Label = Security, Priority = Urgent

Rule 2: 버그 자동 분류
  IF 제목 contains "bug" OR "error" OR "crash" OR "fix"
  THEN Label = Bug

Rule 3: 고객 요청 분류 (Zendesk 연동 시)
  IF Source = Zendesk
  THEN Label = Customer

Rule 4: 문서 요청 분류
  IF 제목 contains "docs" OR "documentation" OR "문서"
  THEN Label = Docs, Priority = Low

Rule 5: 긴급 키워드 감지
  IF 제목 contains "urgent" OR "긴급" OR "hotfix" OR "P0"
  THEN Priority = Urgent
```

#### Step 4: SLA 설정 (20분)

```
Settings → Team → SLA
├── 영업 시간: 월~금 09:00~18:00 (KST)
├── Urgent: 첫 응답 2시간, 해결 8시간
├── High: 첫 응답 4시간, 해결 24시간
├── Medium: 첫 응답 8시간, 해결 72시간
└── Low: 첫 응답 24시간, 해결 1주
```

#### Step 5: 알림 설정 (15분)

```
SLA 알림:
├── At Risk (75% 경과): 담당자에게 알림
├── Breached (기한 초과): 담당자 + 팀 리드에게 알림
└── Discord/Slack 채널: #linear-urgent
```

#### Step 6: 테스트 이슈로 검증 (30분)

```
테스트 이슈 생성:

1. "보안 취약점 발견: XSS in login form"
   → Triage Rule이 Label=Security, Priority=Urgent 자동 설정되는지 확인

2. "버그: 결제 완료 후 화면 멈춤"
   → Label=Bug 자동 설정되는지 확인

3. "기능 요청: 다크 모드 지원"
   → Triage에 들어가고 수동 분류 필요한지 확인

4. 각 이슈를 Triage 단축키로 처리:
   → 1 (Accept), 2 (Duplicate), 3 (Decline), H (Snooze) 연습
```

#### Step 7: Triage 일일 루틴 문서화 (20분)

```
팀 위키/Linear Document에 기록:

## Triage 일일 루틴
1. 아침 9시: Triage 뷰 확인
2. 각 이슈 검토 (제목, 설명 읽기)
3. 분류:
   - Accept(1): 유효한 이슈 → 상태/담당자/라벨 설정
   - Duplicate(2): 중복 → 원본 이슈 연결
   - Decline(3): 범위 밖 → 사유 코멘트
   - Snooze(H): 추가 정보 필요 → 기간 설정
4. 점심 후: 2차 확인
5. 퇴근 전: 3차 확인
6. 목표: Triage 0건
```

### 완료 기준

- [ ] Triage가 활성화되어 새 이슈가 Triage 상태로 생성된다
- [ ] Triage Responsibility 로테이션이 설정되었다
- [ ] Triage Rules가 최소 5개 설정되었다
- [ ] SLA가 우선순위별로 설정되었다
- [ ] 테스트 이슈로 자동 분류가 동작하는 것을 확인했다
- [ ] Triage 루틴이 문서화되었다

---

## 미니 프로젝트 3: Linear API로 커스텀 대시보드 만들기

**난이도: 🔴 고급**
**소요 시간: 4~6시간**
**관련 학습: [07-api-and-sdk.md](./04-learning/07-api-and-sdk.md)**

### 목표

Linear API를 사용해 팀의 이슈 현황을 한눈에 보여주는 CLI 대시보드 스크립트를 만든다.

### 사전 요구 사항

- Node.js 18+ 설치
- Linear Personal API Key
- TypeScript 기본 지식

### 단계별 구현 가이드

#### Step 1: 프로젝트 초기화 (10분)

```bash
mkdir linear-dashboard && cd linear-dashboard
npm init -y
npm install @linear/sdk typescript ts-node dotenv
npx tsc --init
```

`.env` 파일:
```
LINEAR_API_KEY=lin_api_your_key_here
LINEAR_TEAM_KEY=ENG
```

#### Step 2: 기본 연결 확인 (15분)

```typescript
// src/index.ts
import { LinearClient } from "@linear/sdk";
import dotenv from "dotenv";

dotenv.config();

const linear = new LinearClient({
  apiKey: process.env.LINEAR_API_KEY!,
});

async function main() {
  // 연결 확인
  const me = await linear.viewer;
  console.log(`연결됨: ${me.name} (${me.email})`);

  // 팀 목록
  const teams = await linear.teams();
  for (const team of teams.nodes) {
    console.log(`팀: ${team.name} (${team.key})`);
  }
}

main().catch(console.error);
```

```bash
npx ts-node src/index.ts
```

#### Step 3: 대시보드 데이터 수집 (1시간)

```typescript
// src/dashboard.ts
import { LinearClient } from "@linear/sdk";
import dotenv from "dotenv";

dotenv.config();

const linear = new LinearClient({
  apiKey: process.env.LINEAR_API_KEY!,
});

interface DashboardData {
  teamName: string;
  totalIssues: number;
  byStatus: Record<string, number>;
  byPriority: Record<string, number>;
  unassigned: number;
  overdue: number;
  currentCycle: {
    name: string;
    progress: number;
    total: number;
  } | null;
}

async function collectDashboardData(
  teamKey: string
): Promise<DashboardData> {
  // 팀 정보
  const teams = await linear.teams({
    filter: { key: { eq: teamKey } },
  });
  const team = teams.nodes[0];
  if (!team) throw new Error(`팀 ${teamKey}를 찾을 수 없습니다`);

  // 활성 이슈 조회
  const issues = await linear.issues({
    filter: {
      team: { key: { eq: teamKey } },
      state: { type: { nin: ["completed", "canceled"] } },
    },
    first: 200,
  });

  // 상태별 집계
  const byStatus: Record<string, number> = {};
  const byPriority: Record<string, number> = {};
  let unassigned = 0;
  let overdue = 0;
  const now = new Date();

  const priorityNames: Record<number, string> = {
    0: "None",
    1: "Urgent",
    2: "High",
    3: "Medium",
    4: "Low",
  };

  for (const issue of issues.nodes) {
    // 상태별
    const state = await issue.state;
    const stateName = state?.name || "Unknown";
    byStatus[stateName] = (byStatus[stateName] || 0) + 1;

    // 우선순위별
    const priorityName = priorityNames[issue.priority] || "Unknown";
    byPriority[priorityName] = (byPriority[priorityName] || 0) + 1;

    // 미할당
    const assignee = await issue.assignee;
    if (!assignee) unassigned++;

    // 기한 초과
    if (issue.dueDate && new Date(issue.dueDate) < now) overdue++;
  }

  // 현재 사이클
  let currentCycle = null;
  const cycles = await team.cycles({
    filter: { isActive: { eq: true } },
    first: 1,
  });

  if (cycles.nodes.length > 0) {
    const cycle = cycles.nodes[0];
    const cycleIssues = await cycle.issues();
    const completed = cycleIssues.nodes.filter(async (i) => {
      const s = await i.state;
      return s?.type === "completed";
    });

    currentCycle = {
      name: cycle.name || `Cycle ${cycle.number}`,
      progress: completed.length,
      total: cycleIssues.nodes.length,
    };
  }

  return {
    teamName: team.name,
    totalIssues: issues.nodes.length,
    byStatus,
    byPriority,
    unassigned,
    overdue,
    currentCycle,
  };
}

function renderDashboard(data: DashboardData) {
  const line = "═".repeat(50);
  console.log(`\n${line}`);
  console.log(`  ${data.teamName} 팀 대시보드`);
  console.log(line);

  console.log(`\n📊 전체 활성 이슈: ${data.totalIssues}개`);
  console.log(`👤 미할당: ${data.unassigned}개`);
  console.log(`⏰ 기한 초과: ${data.overdue}개`);

  console.log(`\n📋 상태별:`);
  for (const [status, count] of Object.entries(data.byStatus)) {
    const bar = "█".repeat(Math.min(count, 30));
    console.log(`  ${status.padEnd(15)} ${bar} ${count}`);
  }

  console.log(`\n🎯 우선순위별:`);
  for (const [priority, count] of Object.entries(data.byPriority)) {
    const bar = "█".repeat(Math.min(count, 30));
    console.log(`  ${priority.padEnd(10)} ${bar} ${count}`);
  }

  if (data.currentCycle) {
    const pct = data.currentCycle.total > 0
      ? Math.round(
          (data.currentCycle.progress / data.currentCycle.total) * 100
        )
      : 0;
    console.log(`\n🔄 현재 사이클: ${data.currentCycle.name}`);
    console.log(
      `   진행률: ${data.currentCycle.progress}/${data.currentCycle.total} (${pct}%)`
    );
  }

  console.log(`\n${line}\n`);
}

async function main() {
  const teamKey = process.env.LINEAR_TEAM_KEY || "ENG";
  console.log(`${teamKey} 팀 데이터 수집 중...`);
  const data = await collectDashboardData(teamKey);
  renderDashboard(data);
}

main().catch(console.error);
```

#### Step 4: 실행 및 확인 (10분)

```bash
npx ts-node src/dashboard.ts
```

#### Step 5: 추가 기능 (선택)

```
아이디어:
- 여러 팀 동시 조회
- JSON 출력 모드 (다른 도구와 연동)
- cron으로 매일 아침 자동 실행 → Discord/Slack 전송
- 사이클 Velocity 차트 (텍스트 기반)
```

### 완료 기준

- [ ] @linear/sdk를 설치하고 API 연결이 성공했다
- [ ] 팀의 이슈를 상태별, 우선순위별로 집계할 수 있다
- [ ] 미할당/기한 초과 이슈를 파악할 수 있다
- [ ] 현재 사이클 진행률을 확인할 수 있다
- [ ] CLI에서 보기 좋은 형태로 출력된다

---

## 미니 프로젝트 4: Linear + Discord 알림 봇 만들기

**난이도: 🔴 고급**
**소요 시간: 4~8시간**
**관련 학습: [07-api-and-sdk.md](./04-learning/07-api-and-sdk.md), [08-integrations.md](./04-learning/08-integrations.md)**

### 목표

Linear Webhook을 받아 Discord 채널에 커스텀 알림을 보내는 봇을 만든다. Linear 내장 Discord 통합보다 더 세밀한 알림 제어가 가능하다.

### 사전 요구 사항

- Node.js 18+ 설치
- Discord 서버 관리 권한
- Linear Personal API Key
- 공인 URL (ngrok 또는 배포 서버)

### 단계별 구현 가이드

#### Step 1: Discord Webhook 생성 (10분)

```
1. Discord 서버 → 채널 설정 → Integrations → Webhooks
2. "New Webhook" 클릭
3. 이름: "Linear Bot"
4. 아이콘: Linear 로고 (선택)
5. Webhook URL 복사 → .env에 저장
```

#### Step 2: 프로젝트 초기화 (10분)

```bash
mkdir linear-discord-bot && cd linear-discord-bot
npm init -y
npm install express @linear/sdk dotenv node-fetch@2
npm install -D typescript ts-node @types/express @types/node
npx tsc --init
```

`.env` 파일:
```
LINEAR_API_KEY=lin_api_your_key
LINEAR_WEBHOOK_SECRET=your_webhook_secret
DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/xxx/yyy
PORT=3000
```

#### Step 3: Webhook 서버 구현 (2시간)

```typescript
// src/server.ts
import express from "express";
import crypto from "crypto";
import dotenv from "dotenv";

dotenv.config();

const app = express();
app.use(express.json());

// HMAC-SHA256 서명 검증
function verifySignature(body: string, signature: string): boolean {
  const secret = process.env.LINEAR_WEBHOOK_SECRET!;
  const hmac = crypto.createHmac("sha256", secret);
  hmac.update(body);
  const digest = hmac.digest("hex");

  try {
    return crypto.timingSafeEqual(
      Buffer.from(signature),
      Buffer.from(digest)
    );
  } catch {
    return false;
  }
}

// Discord에 메시지 전송
async function sendToDiscord(embed: object) {
  const fetch = (await import("node-fetch")).default;
  await fetch(process.env.DISCORD_WEBHOOK_URL!, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ embeds: [embed] }),
  });
}

// 우선순위 이모지
function priorityEmoji(priority: number): string {
  const emojis: Record<number, string> = {
    0: "⚪",
    1: "🔴",
    2: "🟠",
    3: "🟡",
    4: "🔵",
  };
  return emojis[priority] || "⚪";
}

// 우선순위 이름
function priorityName(priority: number): string {
  const names: Record<number, string> = {
    0: "None",
    1: "Urgent",
    2: "High",
    3: "Medium",
    4: "Low",
  };
  return names[priority] || "Unknown";
}

// 이슈 이벤트 처리
function handleIssueEvent(action: string, data: any, url: string) {
  const colors: Record<string, number> = {
    create: 0x5e6ad2, // Linear 보라
    update: 0xf2c94c, // 노란색
    remove: 0xeb5757, // 빨간색
  };

  const actionText: Record<string, string> = {
    create: "새 이슈 생성",
    update: "이슈 업데이트",
    remove: "이슈 삭제",
  };

  return {
    title: `${actionText[action] || action}`,
    description: `**${data.identifier}**: ${data.title}`,
    color: colors[action] || 0x5e6ad2,
    fields: [
      {
        name: "우선순위",
        value: `${priorityEmoji(data.priority)} ${priorityName(data.priority)}`,
        inline: true,
      },
      {
        name: "상태",
        value: data.state?.name || "N/A",
        inline: true,
      },
      {
        name: "담당자",
        value: data.assignee?.name || "미할당",
        inline: true,
      },
    ].filter(Boolean),
    url: url,
    timestamp: new Date().toISOString(),
    footer: {
      text: `${data.team?.name || "Linear"} | ${data.identifier}`,
    },
  };
}

// Webhook 엔드포인트
app.post("/webhook/linear", (req, res) => {
  // 서명 검증
  const signature = req.headers["linear-signature"] as string;

  if (signature) {
    const isValid = verifySignature(
      JSON.stringify(req.body),
      signature
    );
    if (!isValid) {
      console.error("Invalid webhook signature");
      return res.status(401).send("Invalid signature");
    }
  }

  // 즉시 응답 (타임아웃 방지)
  res.status(200).send("OK");

  // 비동기 처리
  const { action, type, data, url } = req.body;
  console.log(`수신: ${type} ${action} - ${data?.identifier || data?.id}`);

  // 이슈 이벤트만 처리 (확장 가능)
  if (type === "Issue") {
    const embed = handleIssueEvent(action, data, url);
    sendToDiscord(embed).catch((err) =>
      console.error("Discord 전송 실패:", err)
    );
  }

  // 코멘트 이벤트
  if (type === "Comment" && action === "create") {
    const embed = {
      title: "새 코멘트",
      description: data.body?.substring(0, 200) || "내용 없음",
      color: 0x27ae60,
      timestamp: new Date().toISOString(),
      footer: {
        text: `by ${data.user?.name || "Unknown"}`,
      },
    };
    sendToDiscord(embed).catch(console.error);
  }
});

// 헬스체크
app.get("/health", (req, res) => {
  res.json({ status: "ok", timestamp: new Date().toISOString() });
});

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`Linear Webhook 서버 실행 중: http://localhost:${PORT}`);
  console.log(`Webhook URL: http://localhost:${PORT}/webhook/linear`);
});
```

#### Step 4: Linear에 Webhook 등록 (15분)

로컬 개발 시 ngrok으로 공인 URL을 만든다:

```bash
# 터미널 1: 서버 실행
npx ts-node src/server.ts

# 터미널 2: ngrok 실행
ngrok http 3000
# → https://xxxx.ngrok.io 형태의 URL 생성
```

Linear API로 Webhook 등록:

```bash
curl -X POST https://api.linear.app/graphql \
  -H "Content-Type: application/json" \
  -H "Authorization: lin_api_YOUR_KEY" \
  -d '{
    "query": "mutation { webhookCreate(input: { url: \"https://xxxx.ngrok.io/webhook/linear\", teamId: \"TEAM_UUID\", resourceTypes: [\"Issue\", \"Comment\"], secret: \"your_secret\", enabled: true }) { success webhook { id url } } }"
  }'
```

또는 Linear Settings → Workspace → API → Webhooks에서 UI로 생성.

#### Step 5: 테스트 (30분)

```
1. Linear에서 이슈 생성 → Discord에 알림이 오는지 확인
2. 이슈 상태 변경 → Discord에 업데이트 알림
3. 코멘트 추가 → Discord에 코멘트 알림
4. 각 알림의 embed 형태가 올바른지 확인
```

#### Step 6: 커스텀 필터링 추가 (1시간)

```typescript
// 필터링 예시: Urgent/High만 알림
if (type === "Issue" && action === "create") {
  if (data.priority <= 2) {
    // Urgent(1) 또는 High(2)만
    const embed = handleIssueEvent(action, data, url);
    sendToDiscord(embed).catch(console.error);
  }
}

// 필터링 예시: 특정 라벨만 알림
if (type === "Issue") {
  const hasBugLabel = data.labels?.some(
    (l: any) => l.name === "Bug"
  );
  if (hasBugLabel) {
    const embed = handleIssueEvent(action, data, url);
    sendToDiscord(embed).catch(console.error);
  }
}
```

#### Step 7: 배포 (선택)

```
배포 옵션:
├── Vercel Serverless Functions
├── Railway
├── Fly.io
├── AWS Lambda + API Gateway
└── 자체 서버 (Docker)
```

### 완료 기준

- [ ] Express 서버가 Linear Webhook을 수신한다
- [ ] HMAC-SHA256 서명 검증이 동작한다
- [ ] 이슈 생성/업데이트 시 Discord에 embed 메시지가 전송된다
- [ ] 코멘트 생성 시 Discord에 알림이 간다
- [ ] 우선순위별/라벨별 필터링이 동작한다
- [ ] 에러 처리가 되어 있다 (서명 실패, Discord 전송 실패)

---

## Best Practices 체크리스트

### 팀 운영

- [ ] 팀 구조가 명확하고 문서화되어 있다
- [ ] 워크플로우 상태가 5~7개 이내다
- [ ] 라벨 체계 (Label Groups)가 정해져 있다
- [ ] 이슈 작성 가이드가 있다 (제목 규칙, 필수 속성)
- [ ] 2주 사이클이 돌아가고 있다
- [ ] 사이클 플래닝 미팅이 정기적으로 진행된다

### Triage & SLA

- [ ] Triage가 활성화되어 있다
- [ ] Triage 담당자 로테이션이 설정되어 있다
- [ ] Triage 일일 루틴이 문서화되어 있다
- [ ] SLA가 우선순위별로 설정되어 있다
- [ ] SLA 위반 알림이 올바른 채널로 간다

### 자동화 & 통합

- [ ] GitHub PR 연동이 설정되어 이슈 상태가 자동 변경된다
- [ ] Discord/Slack 알림이 적절히 필터링되어 있다
- [ ] Auto-Close, Auto-Archive가 설정되어 있다
- [ ] 커밋 메시지에 이슈 식별자를 포함하는 컨벤션이 있다

### 전략적 관리

- [ ] 분기 이니셔티브가 3~5개 설정되어 있다
- [ ] 프로젝트에 리드, 타임라인, 마일스톤이 있다
- [ ] Project Updates를 정기적으로 작성한다
- [ ] 커스텀 뷰가 개인/팀별로 구성되어 있다
