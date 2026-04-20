---
title: "미니 프로젝트"
category: engineering
created: 2026-03-05
updated: 2026-03-05
author: "얼추마당"
status: draft
---

# 미니 프로젝트

실습을 통해 Discord 활용 능력을 강화하는 4개의 미니 프로젝트. 난이도별로 구성되어 있으며, 순서대로 진행하는 것을 추천한다.

## 미니 프로젝트 1: 개발 팀 Discord 서버 셋업 :green_circle: 입문

### 목표

개발 팀에 최적화된 Discord 서버를 처음부터 설계하고 구축한다.

### 소요 시간

약 1~2시간

### 요구사항

- Discord 계정
- 서버 생성 권한

### 단계별 구현 가이드

#### 1단계: 서버 생성 및 기본 설정

```
1. Discord > 좌측 "+" 버튼 > "Create My Own"
2. "For me and my friends" 선택
3. 서버 이름: "Team Alpha Dev" (예시)
4. 서버 설정:
   ├── Overview: 아이콘, 배너 설정
   ├── Roles: 역할 체계 설계
   ├── Safety Setup: Verification Level = Medium
   └── Community: Enable Community 활성화
```

#### 2단계: 역할 설계

```
역할 생성 순서 (위에서 아래로):

🔴 Admin          — Administrator
🟠 Tech Lead      — Manage Messages, Manage Threads, Manage Channels
🟡 Developer      — Send Messages, Create Threads, Attach Files, Connect, Speak
🟢 Designer       — Developer와 유사
🔵 PM             — Developer와 유사
🟣 Bot            — Send Messages, Embed Links, Read Message History
⚫ @everyone      — View Channels (공개 채널만)
```

#### 3단계: 채널 구조 구축

```
카테고리 및 채널 생성:

📁 GENERAL
  ├── 📢 #공지 (Announcement, @everyone 쓰기 ❌)
  ├── #자유-채팅
  ├── #소개
  └── #유용한-링크

📁 ENGINEERING
  ├── #개발-일반
  ├── #코드-리뷰
  ├── 💬 #기술-토론 (Forum)
  ├── 💬 #버그-리포트 (Forum)
  └── #til

📁 PROJECT
  ├── #스탠드업
  └── #회고

📁 INTEGRATIONS
  ├── #github-alerts
  ├── #linear-updates
  └── #deploy-alerts

📁 RESOURCES
  ├── #온보딩 (@everyone 쓰기 ❌)
  └── #회의록

📁 VOICE
  ├── 🔊 일반-회의
  ├── 🔊 페어-프로그래밍
  └── 🔊 포커스-룸
```

#### 4단계: 채널 권한 설정

```
#공지:
  @everyone → 읽기 ✅, 쓰기 ❌
  Admin     → 쓰기 ✅

#온보딩:
  @everyone → 읽기 ✅, 쓰기 ❌

#github-alerts:
  @everyone → ❌ (숨김)
  Developer → 읽기 ✅, 쓰기 ❌
  Bot       → 읽기 ✅, 쓰기 ✅

ENGINEERING 카테고리:
  @everyone → ❌ (숨김)
  Developer → ✅
  Designer  → ✅
  PM        → 읽기 ✅
```

#### 5단계: 포럼 채널 구성

```
#기술-토론:
  Tags: architecture, dependency, tooling, performance, decided, open
  Require Tag: ✅
  Guidelines: "기술 의사결정 토론. 배경/선택지/기준 포함"

#버그-리포트:
  Tags: critical, major, minor, investigating, resolved, wont-fix
  Require Tag: ✅
  Guidelines: "재현 단계, 예상/실제 동작, 환경 포함"
```

#### 6단계: AutoMod 설정

```
1. Block Custom Words: "api_key=", "password=", "token="
2. Block Spam Content: ON
3. Block Mention Spam: 5회 이상 → Timeout 60초
```

#### 7단계: 온보딩 가이드 작성

```
#온보딩 채널에 핀 메시지:
1️⃣ 팀 소개
2️⃣ 채널 가이드 (각 채널 용도 설명)
3️⃣ 역할 설명
4️⃣ 행동 강령
5️⃣ 개발 환경 설정 링크
```

### 완성 체크리스트

- [ ] 서버 생성 및 Community 활성화
- [ ] 6개 이상 역할 생성 및 계층 설정
- [ ] 5개 카테고리, 15개 이상 채널 생성
- [ ] 채널별 권한 오버라이드 설정
- [ ] Forum 채널 2개 (태그, 가이드라인 포함)
- [ ] AutoMod 규칙 3개 이상
- [ ] 온보딩 가이드 핀 메시지

---

## 미니 프로젝트 2: GitHub 알림 Webhook 봇 :yellow_circle: 중급

### 목표

GitHub 이벤트(PR, Issue, Push)를 Discord 채널에 자동으로 알리는 커스텀 Webhook 시스템을 구축한다.

### 소요 시간

약 2~3시간

### 요구사항

- Node.js 18+
- GitHub 저장소 (Admin 권한)
- Discord 서버 (Manage Webhooks 권한)

### 기술 스택

```
GitHub Webhook → Express 서버 → Discord Webhook
```

### 단계별 구현 가이드

#### 1단계: 프로젝트 초기화

```bash
mkdir github-discord-webhook
cd github-discord-webhook
npm init -y
npm install express discord.js dotenv
```

#### 2단계: 환경 변수 설정

```bash
# .env
DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/ID/TOKEN
GITHUB_WEBHOOK_SECRET=your-webhook-secret
PORT=3000
```

#### 3단계: Webhook 서버 구현

```javascript
// server.js
require('dotenv').config();
const express = require('express');
const crypto = require('crypto');
const { WebhookClient, EmbedBuilder } = require('discord.js');

const app = express();
app.use(express.json());

const discordWebhook = new WebhookClient({
  url: process.env.DISCORD_WEBHOOK_URL,
});

// GitHub Webhook 시그니처 검증
function verifySignature(req) {
  const signature = req.headers['x-hub-signature-256'];
  if (!signature) return false;

  const hmac = crypto.createHmac('sha256', process.env.GITHUB_WEBHOOK_SECRET);
  const digest = 'sha256=' + hmac.update(JSON.stringify(req.body)).digest('hex');
  return crypto.timingSafeEqual(Buffer.from(signature), Buffer.from(digest));
}

// 이벤트별 Embed 생성
function createEmbed(event, payload) {
  const embed = new EmbedBuilder().setTimestamp();

  switch (event) {
    case 'push': {
      const commits = payload.commits || [];
      const commitList = commits
        .slice(0, 5)
        .map(c => `[\`${c.id.substring(0, 7)}\`](${c.url}) ${c.message.split('\n')[0]}`)
        .join('\n');

      embed
        .setTitle(`🔀 Push: ${payload.ref.replace('refs/heads/', '')}`)
        .setURL(payload.compare)
        .setDescription(commitList || '커밋 없음')
        .addFields(
          { name: 'Pusher', value: payload.pusher.name, inline: true },
          { name: 'Commits', value: `${commits.length}개`, inline: true },
          { name: 'Repository', value: payload.repository.full_name, inline: true },
        )
        .setColor(0x5865F2);
      break;
    }

    case 'pull_request': {
      const pr = payload.pull_request;
      const actionEmoji = {
        opened: '🟢', closed: pr.merged ? '🟣' : '🔴',
        synchronize: '🔄', review_requested: '👀',
      };

      embed
        .setTitle(`${actionEmoji[payload.action] || '📝'} PR #${pr.number}: ${pr.title}`)
        .setURL(pr.html_url)
        .setDescription(pr.body?.substring(0, 200) || '설명 없음')
        .addFields(
          { name: 'Action', value: payload.action, inline: true },
          { name: 'Author', value: pr.user.login, inline: true },
          { name: 'Branch', value: `\`${pr.head.ref}\` → \`${pr.base.ref}\``, inline: true },
          { name: 'Changes', value: `+${pr.additions} / -${pr.deletions} (${pr.changed_files} files)`, inline: false },
        )
        .setColor(pr.merged ? 0x8957E5 : payload.action === 'opened' ? 0x238636 : 0xDA3633);
      break;
    }

    case 'issues': {
      const issue = payload.issue;
      embed
        .setTitle(`📋 Issue #${issue.number}: ${issue.title}`)
        .setURL(issue.html_url)
        .setDescription(issue.body?.substring(0, 200) || '설명 없음')
        .addFields(
          { name: 'Action', value: payload.action, inline: true },
          { name: 'Author', value: issue.user.login, inline: true },
          { name: 'Labels', value: issue.labels.map(l => l.name).join(', ') || '없음', inline: true },
        )
        .setColor(payload.action === 'opened' ? 0x238636 : 0xDA3633);
      break;
    }

    case 'issue_comment': {
      const comment = payload.comment;
      embed
        .setTitle(`💬 Comment on #${payload.issue.number}: ${payload.issue.title}`)
        .setURL(comment.html_url)
        .setDescription(comment.body?.substring(0, 300) || '')
        .addFields(
          { name: 'Author', value: comment.user.login, inline: true },
        )
        .setColor(0x0969DA);
      break;
    }

    default:
      embed
        .setTitle(`GitHub Event: ${event}`)
        .setDescription(`Action: ${payload.action || 'N/A'}`)
        .setColor(0x848D97);
  }

  return embed;
}

// Webhook 엔드포인트
app.post('/webhook', async (req, res) => {
  // 시그니처 검증
  if (!verifySignature(req)) {
    return res.status(401).send('Invalid signature');
  }

  const event = req.headers['x-github-event'];
  const payload = req.body;

  // ping 이벤트 (Webhook 설정 시)
  if (event === 'ping') {
    console.log('GitHub Webhook ping received');
    return res.sendStatus(200);
  }

  try {
    const embed = createEmbed(event, payload);
    await discordWebhook.send({
      username: 'GitHub',
      avatarURL: 'https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png',
      embeds: [embed],
    });

    console.log(`${event} 이벤트 Discord로 전송 완료`);
    res.sendStatus(200);
  } catch (error) {
    console.error('Discord 전송 실패:', error);
    res.sendStatus(500);
  }
});

app.get('/health', (req, res) => res.json({ status: 'ok' }));

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => console.log(`서버 시작: http://localhost:${PORT}`));
```

#### 4단계: GitHub Webhook 설정

```
GitHub Repository > Settings > Webhooks > Add webhook

Payload URL: https://your-server.com/webhook (또는 ngrok URL)
Content type: application/json
Secret: (your-webhook-secret과 동일)
Events:
  ✅ Pushes
  ✅ Pull requests
  ✅ Issues
  ✅ Issue comments
Active: ✅
```

#### 5단계: 로컬 테스트 (ngrok)

```bash
# ngrok 설치 후
ngrok http 3000
# 생성된 URL을 GitHub Webhook Payload URL에 입력

# 서버 실행
node server.js
```

#### 6단계: 배포 (선택)

```bash
# Railway 배포
npm install -g @railway/cli
railway login
railway init
railway up

# 또는 Render, Fly.io 등
```

### 완성 체크리스트

- [ ] Express 서버가 GitHub Webhook을 수신하는가
- [ ] 시그니처 검증이 작동하는가
- [ ] Push 이벤트가 Discord에 알림되는가
- [ ] PR 이벤트(open, close, merge)가 Discord에 알림되는가
- [ ] Issue 이벤트가 Discord에 알림되는가
- [ ] Embed 메시지가 깔끔하게 포맷되는가

---

## 미니 프로젝트 3: Linear 이슈 생성 커스텀 봇 :red_circle: 고급

### 목표

Discord Slash Command로 Linear 이슈를 생성하고, 이슈 목록을 조회하는 커스텀 봇을 개발한다.

### 소요 시간

약 3~4시간

### 요구사항

- Node.js 18+
- Discord Developer Portal 앱
- Linear API Key (Settings > API > Personal API Keys)

### 기술 스택

```
Discord Bot (discord.js v14) ↔ Linear API (GraphQL)
```

### 단계별 구현 가이드

#### 1단계: 프로젝트 초기화

```bash
mkdir linear-discord-bot
cd linear-discord-bot
npm init -y
npm install discord.js @linear/sdk dotenv
```

#### 2단계: 환경 변수

```bash
# .env
DISCORD_TOKEN=your-discord-bot-token
CLIENT_ID=your-discord-client-id
GUILD_ID=your-test-server-id
LINEAR_API_KEY=lin_api_xxxxxxxxxxxxxxxxxxxx
LINEAR_TEAM_ID=your-linear-team-id
```

#### 3단계: Linear 클라이언트 설정

```javascript
// linear.js
const { LinearClient } = require('@linear/sdk');

const linearClient = new LinearClient({
  apiKey: process.env.LINEAR_API_KEY,
});

module.exports = { linearClient };
```

#### 4단계: 봇 구현

```javascript
// index.js
require('dotenv').config();
const {
  Client, GatewayIntentBits, Events,
  SlashCommandBuilder, EmbedBuilder,
  REST, Routes, ActionRowBuilder,
  StringSelectMenuBuilder,
} = require('discord.js');
const { linearClient } = require('./linear');

const client = new Client({
  intents: [GatewayIntentBits.Guilds],
});

// Slash Commands 정의
const commands = [
  new SlashCommandBuilder()
    .setName('issue')
    .setDescription('Linear 이슈 관리')
    .addSubcommand(sub =>
      sub
        .setName('create')
        .setDescription('새 이슈를 생성합니다')
        .addStringOption(opt =>
          opt.setName('title').setDescription('이슈 제목').setRequired(true)
        )
        .addStringOption(opt =>
          opt.setName('description').setDescription('이슈 설명').setRequired(false)
        )
        .addStringOption(opt =>
          opt.setName('priority')
            .setDescription('우선순위')
            .setRequired(false)
            .addChoices(
              { name: '긴급', value: '1' },
              { name: '높음', value: '2' },
              { name: '보통', value: '3' },
              { name: '낮음', value: '4' },
            )
        )
    )
    .addSubcommand(sub =>
      sub
        .setName('list')
        .setDescription('이슈 목록을 조회합니다')
        .addStringOption(opt =>
          opt.setName('status')
            .setDescription('상태 필터')
            .setRequired(false)
            .addChoices(
              { name: '진행 중', value: 'started' },
              { name: '대기 중', value: 'unstarted' },
              { name: '완료', value: 'completed' },
            )
        )
        .addIntegerOption(opt =>
          opt.setName('limit')
            .setDescription('조회 개수 (기본 5)')
            .setRequired(false)
            .setMinValue(1)
            .setMaxValue(20)
        )
    )
    .addSubcommand(sub =>
      sub
        .setName('search')
        .setDescription('이슈를 검색합니다')
        .addStringOption(opt =>
          opt.setName('query').setDescription('검색어').setRequired(true)
        )
    ),
];

// 커맨드 등록
async function registerCommands() {
  const rest = new REST({ version: '10' }).setToken(process.env.DISCORD_TOKEN);
  await rest.put(
    Routes.applicationGuildCommands(process.env.CLIENT_ID, process.env.GUILD_ID),
    { body: commands.map(cmd => cmd.toJSON()) }
  );
  console.log('Slash Commands 등록 완료');
}

// 우선순위 이모지 매핑
const priorityEmoji = { 0: '⬜', 1: '🔴', 2: '🟠', 3: '🟡', 4: '🟢' };
const priorityLabel = { 0: '없음', 1: '긴급', 2: '높음', 3: '보통', 4: '낮음' };

client.once(Events.ClientReady, (c) => {
  console.log(`${c.user.tag} 온라인!`);
  registerCommands();
});

client.on(Events.InteractionCreate, async (interaction) => {
  if (!interaction.isChatInputCommand()) return;
  if (interaction.commandName !== 'issue') return;

  const subcommand = interaction.options.getSubcommand();

  // ─── /issue create ───
  if (subcommand === 'create') {
    await interaction.deferReply();

    const title = interaction.options.getString('title');
    const description = interaction.options.getString('description') || '';
    const priority = parseInt(interaction.options.getString('priority') || '3');

    try {
      const issue = await linearClient.createIssue({
        teamId: process.env.LINEAR_TEAM_ID,
        title,
        description: `${description}\n\n---\n_Discord에서 생성 by ${interaction.user.tag}_`,
        priority,
      });

      const createdIssue = await issue.issue;

      const embed = new EmbedBuilder()
        .setTitle(`✅ 이슈 생성 완료`)
        .setDescription(`[${createdIssue.identifier}: ${createdIssue.title}](${createdIssue.url})`)
        .addFields(
          { name: '우선순위', value: `${priorityEmoji[priority]} ${priorityLabel[priority]}`, inline: true },
          { name: '상태', value: '대기 중', inline: true },
          { name: '생성자', value: interaction.user.tag, inline: true },
        )
        .setColor(0x5E6AD2)
        .setTimestamp();

      await interaction.editReply({ embeds: [embed] });
    } catch (error) {
      console.error('이슈 생성 실패:', error);
      await interaction.editReply('이슈 생성에 실패했습니다: ' + error.message);
    }
  }

  // ─── /issue list ───
  if (subcommand === 'list') {
    await interaction.deferReply();

    const limit = interaction.options.getInteger('limit') || 5;

    try {
      const issues = await linearClient.issues({
        first: limit,
        orderBy: 'updatedAt',
        filter: { team: { id: { eq: process.env.LINEAR_TEAM_ID } } },
      });

      const issueList = issues.nodes
        .map(issue => {
          const p = priorityEmoji[issue.priority] || '⬜';
          return `${p} [**${issue.identifier}**](${issue.url}): ${issue.title}`;
        })
        .join('\n');

      const embed = new EmbedBuilder()
        .setTitle(`📋 이슈 목록 (최근 ${limit}개)`)
        .setDescription(issueList || '이슈가 없습니다.')
        .setColor(0x5E6AD2)
        .setTimestamp()
        .setFooter({ text: `총 ${issues.nodes.length}개 표시` });

      await interaction.editReply({ embeds: [embed] });
    } catch (error) {
      console.error('이슈 목록 조회 실패:', error);
      await interaction.editReply('이슈 목록 조회에 실패했습니다.');
    }
  }

  // ─── /issue search ───
  if (subcommand === 'search') {
    await interaction.deferReply();

    const query = interaction.options.getString('query');

    try {
      const results = await linearClient.searchIssues(query, { first: 5 });

      if (results.nodes.length === 0) {
        await interaction.editReply(`"${query}" 검색 결과가 없습니다.`);
        return;
      }

      const searchList = results.nodes
        .map(result => {
          const issue = result;
          const p = priorityEmoji[issue.priority] || '⬜';
          return `${p} [**${issue.identifier}**](${issue.url}): ${issue.title}`;
        })
        .join('\n');

      const embed = new EmbedBuilder()
        .setTitle(`🔍 검색: "${query}"`)
        .setDescription(searchList)
        .setColor(0x5E6AD2)
        .setTimestamp()
        .setFooter({ text: `${results.nodes.length}개 결과` });

      await interaction.editReply({ embeds: [embed] });
    } catch (error) {
      console.error('검색 실패:', error);
      await interaction.editReply('검색에 실패했습니다.');
    }
  }
});

client.login(process.env.DISCORD_TOKEN);
```

#### 5단계: 실행 및 테스트

```bash
node index.js

# 테스트:
# /issue create title:"로그인 버그 수정" description:"500 에러 발생" priority:긴급
# /issue list limit:10
# /issue search query:로그인
```

### 완성 체크리스트

- [ ] `/issue create`로 Linear에 이슈가 생성되는가
- [ ] 우선순위 옵션이 정상 작동하는가
- [ ] `/issue list`로 이슈 목록이 Embed로 표시되는가
- [ ] `/issue search`로 검색 결과가 표시되는가
- [ ] 에러 처리가 되어 봇이 크래시하지 않는가

---

## 미니 프로젝트 4: 팀 대시보드 봇 (Linear + GitHub 통합) :red_circle: 고급

### 목표

Linear 이슈 현황과 GitHub PR 현황을 통합하여 팀 대시보드를 Discord에 표시하는 봇을 개발한다.

### 소요 시간

약 4~5시간

### 요구사항

- Node.js 18+
- Discord Developer Portal 앱
- Linear API Key
- GitHub Personal Access Token

### 기술 스택

```
Discord Bot (discord.js v14) ↔ Linear API + GitHub API (Octokit)
```

### 단계별 구현 가이드

#### 1단계: 프로젝트 초기화

```bash
mkdir team-dashboard-bot
cd team-dashboard-bot
npm init -y
npm install discord.js @linear/sdk @octokit/rest dotenv node-cron
```

#### 2단계: 환경 변수

```bash
# .env
DISCORD_TOKEN=your-discord-bot-token
CLIENT_ID=your-discord-client-id
GUILD_ID=your-test-server-id
DASHBOARD_CHANNEL_ID=your-dashboard-channel-id
LINEAR_API_KEY=lin_api_xxxxxxxxxxxxxxxxxxxx
LINEAR_TEAM_ID=your-linear-team-id
GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxx
GITHUB_OWNER=your-org-or-username
GITHUB_REPO=your-repo-name
```

#### 3단계: API 클라이언트 설정

```javascript
// clients.js
const { LinearClient } = require('@linear/sdk');
const { Octokit } = require('@octokit/rest');

const linearClient = new LinearClient({
  apiKey: process.env.LINEAR_API_KEY,
});

const octokit = new Octokit({
  auth: process.env.GITHUB_TOKEN,
});

module.exports = { linearClient, octokit };
```

#### 4단계: 데이터 수집 함수

```javascript
// data.js
const { linearClient, octokit } = require('./clients');

// Linear 이슈 현황 조회
async function getLinearStats() {
  const teamId = process.env.LINEAR_TEAM_ID;

  const [inProgress, todo, done] = await Promise.all([
    linearClient.issues({
      filter: {
        team: { id: { eq: teamId } },
        state: { type: { eq: 'started' } },
      },
    }),
    linearClient.issues({
      filter: {
        team: { id: { eq: teamId } },
        state: { type: { eq: 'unstarted' } },
      },
    }),
    linearClient.issues({
      filter: {
        team: { id: { eq: teamId } },
        state: { type: { eq: 'completed' } },
        updatedAt: { gte: new Date(Date.now() - 7 * 24 * 60 * 60 * 1000).toISOString() },
      },
    }),
  ]);

  return {
    inProgress: inProgress.nodes,
    todo: todo.nodes,
    recentlyDone: done.nodes,
  };
}

// GitHub PR 현황 조회
async function getGitHubStats() {
  const owner = process.env.GITHUB_OWNER;
  const repo = process.env.GITHUB_REPO;

  const [openPRs, recentMerged] = await Promise.all([
    octokit.pulls.list({ owner, repo, state: 'open', per_page: 20 }),
    octokit.pulls.list({ owner, repo, state: 'closed', per_page: 10, sort: 'updated' }),
  ]);

  const mergedPRs = recentMerged.data.filter(
    pr => pr.merged_at &&
    new Date(pr.merged_at) > new Date(Date.now() - 7 * 24 * 60 * 60 * 1000)
  );

  return {
    openPRs: openPRs.data,
    mergedThisWeek: mergedPRs,
  };
}

module.exports = { getLinearStats, getGitHubStats };
```

#### 5단계: 대시보드 봇 구현

```javascript
// index.js
require('dotenv').config();
const {
  Client, GatewayIntentBits, Events,
  SlashCommandBuilder, EmbedBuilder,
  REST, Routes,
} = require('discord.js');
const cron = require('node-cron');
const { getLinearStats, getGitHubStats } = require('./data');

const client = new Client({
  intents: [GatewayIntentBits.Guilds],
});

const priorityEmoji = { 0: '⬜', 1: '🔴', 2: '🟠', 3: '🟡', 4: '🟢' };

// Slash Commands
const commands = [
  new SlashCommandBuilder()
    .setName('dashboard')
    .setDescription('팀 대시보드를 표시합니다'),

  new SlashCommandBuilder()
    .setName('prs')
    .setDescription('오픈 PR 목록을 표시합니다'),

  new SlashCommandBuilder()
    .setName('weekly')
    .setDescription('주간 리포트를 생성합니다'),
];

async function registerCommands() {
  const rest = new REST({ version: '10' }).setToken(process.env.DISCORD_TOKEN);
  await rest.put(
    Routes.applicationGuildCommands(process.env.CLIENT_ID, process.env.GUILD_ID),
    { body: commands.map(cmd => cmd.toJSON()) }
  );
}

// 대시보드 Embed 생성
async function createDashboardEmbeds() {
  const [linearStats, githubStats] = await Promise.all([
    getLinearStats(),
    getGitHubStats(),
  ]);

  // Linear 이슈 현황 Embed
  const linearEmbed = new EmbedBuilder()
    .setTitle('📊 Linear 이슈 현황')
    .addFields(
      {
        name: `🔄 진행 중 (${linearStats.inProgress.length})`,
        value: linearStats.inProgress.slice(0, 5)
          .map(i => `${priorityEmoji[i.priority]} [${i.identifier}](${i.url}): ${i.title}`)
          .join('\n') || '없음',
      },
      {
        name: `📋 대기 중 (${linearStats.todo.length})`,
        value: linearStats.todo.slice(0, 5)
          .map(i => `${priorityEmoji[i.priority]} [${i.identifier}](${i.url}): ${i.title}`)
          .join('\n') || '없음',
      },
      {
        name: `✅ 이번 주 완료 (${linearStats.recentlyDone.length})`,
        value: linearStats.recentlyDone.slice(0, 5)
          .map(i => `[${i.identifier}](${i.url}): ${i.title}`)
          .join('\n') || '없음',
      },
    )
    .setColor(0x5E6AD2)
    .setTimestamp();

  // GitHub PR 현황 Embed
  const githubEmbed = new EmbedBuilder()
    .setTitle('🔀 GitHub PR 현황')
    .addFields(
      {
        name: `🟢 오픈 PR (${githubStats.openPRs.length})`,
        value: githubStats.openPRs.slice(0, 5)
          .map(pr => {
            const reviewers = pr.requested_reviewers.map(r => r.login).join(', ') || '미지정';
            return `[#${pr.number}](${pr.html_url}): ${pr.title}\n  └ by ${pr.user.login} | 리뷰어: ${reviewers}`;
          })
          .join('\n') || '없음',
      },
      {
        name: `🟣 이번 주 머지 (${githubStats.mergedThisWeek.length})`,
        value: githubStats.mergedThisWeek.slice(0, 5)
          .map(pr => `[#${pr.number}](${pr.html_url}): ${pr.title} (by ${pr.user.login})`)
          .join('\n') || '없음',
      },
    )
    .setColor(0x238636)
    .setTimestamp();

  return [linearEmbed, githubEmbed];
}

client.once(Events.ClientReady, (c) => {
  console.log(`${c.user.tag} 온라인!`);
  registerCommands();

  // 매일 오전 9시에 자동 대시보드 전송
  cron.schedule('0 9 * * 1-5', async () => {
    try {
      const channel = client.channels.cache.get(process.env.DASHBOARD_CHANNEL_ID);
      const embeds = await createDashboardEmbeds();
      await channel.send({ content: '📊 **일일 팀 대시보드**', embeds });
    } catch (error) {
      console.error('자동 대시보드 전송 실패:', error);
    }
  }, { timezone: 'Asia/Seoul' });
});

client.on(Events.InteractionCreate, async (interaction) => {
  if (!interaction.isChatInputCommand()) return;

  if (interaction.commandName === 'dashboard') {
    await interaction.deferReply();
    try {
      const embeds = await createDashboardEmbeds();
      await interaction.editReply({ embeds });
    } catch (error) {
      await interaction.editReply('대시보드 생성 실패: ' + error.message);
    }
  }

  if (interaction.commandName === 'prs') {
    await interaction.deferReply();
    try {
      const { openPRs } = await getGitHubStats();
      const embed = new EmbedBuilder()
        .setTitle(`🔀 오픈 PR (${openPRs.length}개)`)
        .setDescription(
          openPRs.map(pr => {
            const age = Math.floor((Date.now() - new Date(pr.created_at)) / (1000 * 60 * 60 * 24));
            return `[#${pr.number}](${pr.html_url}) **${pr.title}**\n` +
                   `  └ by ${pr.user.login} | ${age}일 전 | +${pr.additions}/-${pr.deletions}`;
          }).join('\n\n') || '오픈 PR이 없습니다.'
        )
        .setColor(0x238636)
        .setTimestamp();

      await interaction.editReply({ embeds: [embed] });
    } catch (error) {
      await interaction.editReply('PR 조회 실패: ' + error.message);
    }
  }

  if (interaction.commandName === 'weekly') {
    await interaction.deferReply();
    try {
      const [linearStats, githubStats] = await Promise.all([
        getLinearStats(),
        getGitHubStats(),
      ]);

      const embed = new EmbedBuilder()
        .setTitle('📈 주간 리포트')
        .addFields(
          { name: '완료 이슈', value: `${linearStats.recentlyDone.length}개`, inline: true },
          { name: '진행 중 이슈', value: `${linearStats.inProgress.length}개`, inline: true },
          { name: '대기 중 이슈', value: `${linearStats.todo.length}개`, inline: true },
          { name: '머지된 PR', value: `${githubStats.mergedThisWeek.length}개`, inline: true },
          { name: '오픈 PR', value: `${githubStats.openPRs.length}개`, inline: true },
        )
        .setColor(0x5865F2)
        .setTimestamp()
        .setFooter({ text: '지난 7일 기준' });

      await interaction.editReply({ embeds: [embed] });
    } catch (error) {
      await interaction.editReply('리포트 생성 실패: ' + error.message);
    }
  }
});

client.login(process.env.DISCORD_TOKEN);
```

#### 6단계: 실행 및 테스트

```bash
node index.js

# 테스트:
# /dashboard — 전체 대시보드
# /prs — 오픈 PR 목록
# /weekly — 주간 리포트
```

### 완성 체크리스트

- [ ] `/dashboard`로 Linear + GitHub 통합 대시보드가 표시되는가
- [ ] `/prs`로 오픈 PR 목록이 표시되는가
- [ ] `/weekly`로 주간 리포트가 생성되는가
- [ ] 매일 오전 9시에 자동 대시보드가 전송되는가
- [ ] API 에러 시 봇이 크래시하지 않고 에러 메시지를 표시하는가

---

## Best Practices 체크리스트

### 봇 개발

- [ ] 봇 토큰을 `.env`에 저장하고 `.gitignore`에 추가했는가
- [ ] 최소 권한 원칙을 적용했는가 (필요한 Intent와 Permission만)
- [ ] 에러 핸들링이 충분한가 (try/catch, process.on('unhandledRejection'))
- [ ] Rate Limit을 고려했는가 (라이브러리 자동 처리 또는 수동 대기)
- [ ] 민감 정보가 Discord 메시지에 노출되지 않는가
- [ ] 로깅이 적절한가 (에러, 주요 이벤트)

### 서버 운영

- [ ] 채널 구조가 직관적이고 문서화되어 있는가
- [ ] 역할 계층이 적절한가
- [ ] AutoMod 규칙이 설정되어 있는가
- [ ] 온보딩 가이드가 준비되어 있는가
- [ ] 행동 강령이 공유되어 있는가
- [ ] 월간 정리 루틴이 수립되어 있는가

### 통합

- [ ] Webhook URL이 안전하게 관리되는가
- [ ] 알림 채널이 목적별로 분리되어 있는가
- [ ] 알림이 과도하지 않고 필터링되어 있는가
- [ ] 중요 알림에 적절한 멘션이 설정되어 있는가
