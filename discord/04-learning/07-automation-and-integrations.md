---
title: "자동화와 통합"
category: engineering
created: 2026-03-05
updated: 2026-03-05
author: "얼추마당"
status: draft
---

# 07. 자동화와 통합 (Automation & Integrations)

## 핵심 개념

Discord는 외부 서비스와 다양한 방식으로 연동할 수 있다:
- **공식 통합**: Discord App Directory에 등록된 앱 (Linear, GitHub 등)
- **Webhook**: 외부 서비스 → Discord 채널로 알림 전송
- **커스텀 봇**: 양방향 연동 (Discord ↔ 외부 API)
- **자동화 도구**: Zapier, n8n 등 노코드/로우코드 플랫폼

```
┌──────────────┐     공식 통합       ┌──────────────┐
│   Linear     │ ◀═══════════════▶  │              │
│   GitHub     │     Webhook        │   Discord    │
│   Vercel     │ ──────────────────▶ │   서버       │
│              │     커스텀 봇       │              │
│   Zapier     │ ◀═══════════════▶  │              │
│   n8n        │                    │              │
└──────────────┘                    └──────────────┘
```

## Linear 연동

### 공식 Discord 통합 설정

Linear는 Discord 공식 통합을 제공한다. 설정하면 이슈 변경 사항이 자동으로 Discord 채널에 알림된다.

**설정 단계**:

1. Linear 워크스페이스 > Settings > Integrations
2. **Discord** 찾기 > **Connect**
3. Discord 계정 인증 및 서버 선택
4. 알림을 받을 채널 선택
5. 알림 범위 설정 (팀, 프로젝트, 라벨 등)

### Linear 봇 Slash Commands

Linear Discord 통합이 활성화되면 다음 Slash Commands를 사용할 수 있다:

| 커맨드 | 설명 | 예시 |
|--------|------|------|
| `/linear issue` | 새 이슈 생성 | `/linear issue` → 모달에서 제목, 설명 입력 |
| `/linear search` | 이슈 검색 | `/linear search query:로그인 버그` |
| `/linear wrap` | 스레드를 이슈로 변환 | 스레드에서 `/linear wrap` 실행 |

### /linear issue 사용법

```
1. Discord 채널에서 /linear issue 입력
2. 모달 팝업:
   ├── Team: 팀 선택
   ├── Title: 이슈 제목
   ├── Description: 이슈 설명 (마크다운)
   ├── Priority: 우선순위
   ├── Assignee: 담당자
   └── Label: 라벨
3. Submit → Linear에 이슈 생성 + Discord에 확인 메시지
```

### /linear search 사용법

```
/linear search query:API 오류

결과:
├── [ENG-42] API 인증 오류 수정 (In Progress)
├── [ENG-38] API Rate Limit 처리 (Done)
└── [ENG-35] API 엔드포인트 리팩토링 (Backlog)
```

### /linear wrap 사용법

Discord 스레드의 대화 내용을 Linear 이슈로 자동 변환한다:

```
1. 스레드 내에서 /linear wrap 실행
2. 스레드 제목 → 이슈 제목
3. 스레드 내용 → 이슈 설명에 포함
4. Linear 이슈 링크가 스레드에 표시
```

### Linear 알림 설정 상세

```
Linear Settings > Integrations > Discord

알림 타입:
├── Issue Created: 새 이슈 생성 시
├── Issue Updated: 상태/담당자/우선순위 변경 시
├── Issue Commented: 댓글 추가 시
├── Cycle Started/Completed: 사이클 시작/완료 시
└── Project Updated: 프로젝트 업데이트 시

필터링:
├── Team: 특정 팀만
├── Project: 특정 프로젝트만
├── Label: 특정 라벨만
└── Priority: 특정 우선순위 이상만
```

### Linear Webhook (고급)

커스텀 연동이 필요하면 Linear Webhook을 사용한다:

```
Linear Settings > API > Webhooks

Webhook URL: https://your-server.com/linear-webhook
Events: IssueCreate, IssueUpdate, Comment, ...
```

```javascript
// Express 서버에서 Linear Webhook 수신 → Discord 전송
const { WebhookClient, EmbedBuilder } = require('discord.js');

const discordWebhook = new WebhookClient({
  url: process.env.DISCORD_LINEAR_WEBHOOK,
});

app.post('/linear-webhook', async (req, res) => {
  const { action, data, type } = req.body;

  if (type === 'Issue' && action === 'create') {
    const embed = new EmbedBuilder()
      .setTitle(`새 이슈: ${data.title}`)
      .setURL(data.url)
      .addFields(
        { name: '상태', value: data.state?.name || 'N/A', inline: true },
        { name: '우선순위', value: `${data.priority}`, inline: true },
        { name: '담당자', value: data.assignee?.name || '미지정', inline: true },
      )
      .setColor(0x5E6AD2) // Linear 브랜드 색상
      .setTimestamp();

    await discordWebhook.send({
      username: 'Linear',
      embeds: [embed],
    });
  }

  res.sendStatus(200);
});
```

## GitHub 연동

### 방법 1: Discord Webhook + /github 엔드포인트

가장 간단한 방법. Discord가 GitHub 페이로드를 자동으로 파싱한다.

**설정 단계**:

1. Discord 채널 설정 > Integrations > Webhooks > New Webhook
2. Webhook URL 복사
3. URL 끝에 `/github` 추가:
   ```
   https://discord.com/api/webhooks/ID/TOKEN/github
   ```
4. GitHub Repository > Settings > Webhooks > Add webhook
5. Payload URL에 위 URL 입력
6. Content type: `application/json`
7. Events 선택:
   ```
   추천 이벤트:
   ├── ✅ Pushes
   ├── ✅ Pull requests
   ├── ✅ Issues
   ├── ✅ Issue comments
   ├── ✅ Releases
   └── ✅ Workflow runs (CI/CD)
   ```
8. Active 체크 > Add webhook

### 방법 2: GitHub 공식 Discord 통합

GitHub Marketplace에서 Discord 통합을 설치하는 방법도 있다.

```
GitHub Repository > Settings > Integrations & Services
또는
GitHub Marketplace > Discord (Notifications)
```

### 방법 3: 커스텀 봇으로 양방향 연동

GitHub API와 Discord API를 모두 사용하여 양방향 연동을 구현한다.

```javascript
// GitHub Webhook 수신 → Discord 알림 (커스텀 포맷)
app.post('/github-webhook', async (req, res) => {
  const event = req.headers['x-github-event'];
  const payload = req.body;

  if (event === 'pull_request' && payload.action === 'opened') {
    const pr = payload.pull_request;
    const embed = new EmbedBuilder()
      .setTitle(`🔀 새 PR: ${pr.title}`)
      .setURL(pr.html_url)
      .setDescription(pr.body?.substring(0, 200) || '설명 없음')
      .addFields(
        { name: 'Author', value: pr.user.login, inline: true },
        { name: 'Branch', value: `\`${pr.head.ref}\` → \`${pr.base.ref}\``, inline: true },
        { name: 'Changes', value: `+${pr.additions} / -${pr.deletions}`, inline: true },
      )
      .setColor(0x238636)
      .setTimestamp();

    await discordWebhook.send({ embeds: [embed] });
  }

  res.sendStatus(200);
});
```

## Zapier / n8n으로 커스텀 워크플로우

### Zapier

노코드 자동화 플랫폼. GUI로 워크플로우를 구성한다.

**예시 워크플로우**:

```
트리거: Linear에서 이슈 상태가 "Done"으로 변경
  ↓
필터: 우선순위가 "High" 이상
  ↓
액션: Discord Webhook으로 축하 메시지 전송
```

**Zapier Discord 설정**:
1. https://zapier.com 에서 계정 생성
2. **Make a Zap** 클릭
3. Trigger: Linear > Issue Updated
4. Filter: Priority is Urgent or High
5. Action: Discord > Send Channel Message (또는 Webhook)
6. 메시지 내용 설정 (Linear 이슈 데이터 매핑)

### n8n

오픈소스 자동화 플랫폼. 셀프 호스팅 가능하며 더 유연한 로직을 구현할 수 있다.

**n8n 워크플로우 예시**:

```
[Webhook 트리거]
  ↓
[IF: action === "create"]
  ├── True → [Discord: 새 이슈 알림 전송]
  └── False → [IF: status === "done"]
                ├── True → [Discord: 완료 알림 전송]
                └── False → [아무것도 안 함]
```

**n8n 설치**:
```bash
# Docker
docker run -d --name n8n -p 5678:5678 n8nio/n8n

# npm
npm install n8n -g
n8n start
```

## 모더레이션 봇

### MEE6

| 기능 | 무료 | Premium |
|------|------|---------|
| 자동 모더레이션 (금칙어, 스팸) | 기본 | 고급 |
| 레벨링 & 랭킹 | 기본 | 커스텀 |
| 환영 메시지 | 텍스트 | 이미지 카드 |
| 역할 보상 (레벨업 시) | 기본 | 고급 |
| 커스텀 커맨드 | 5개 | 무제한 |
| 음악 재생 | ❌ | ✅ |

**설정**: https://mee6.xyz > Add to Discord > 서버 선택 > 대시보드에서 설정

### Dyno

| 기능 | 무료 | Premium |
|------|------|---------|
| 자동 모더레이션 | ✅ | ✅ |
| 커스텀 커맨드 | ✅ | ✅ |
| 로깅 (메시지 삭제, 수정) | ✅ | ✅ |
| 타이머 & 리마인더 | ✅ | ✅ |
| 자동 역할 부여 | ✅ | ✅ |
| 공지 시스템 | ❌ | ✅ |

**설정**: https://dyno.gg > Add to Server > 대시보드에서 설정

### Carl-bot

| 기능 | 무료 | Premium |
|------|------|---------|
| 리액션 역할 | ✅ (무제한) | ✅ |
| 로깅 | ✅ | ✅ |
| 자동 모더레이션 | ✅ | ✅ |
| 커스텀 Embed | ✅ | ✅ |
| 태그 (정보 저장) | ✅ | ✅ |
| 자동 포스팅 | ❌ | ✅ |

**설정**: https://carl.gg > Add to Server > 대시보드에서 설정

### 개발 팀 추천

| 니즈 | 추천 봇 |
|------|---------|
| 리액션 역할, 간단한 모더레이션 | Carl-bot |
| 레벨링, 커뮤니티 참여 유도 | MEE6 |
| 로깅, 메시지 감사 추적 | Dyno |
| 완전 커스텀 로직 | 직접 개발 |

## AI 봇

### eesel AI

팀 지식 베이스를 학습하여 Discord에서 질문에 답변하는 AI 봇.

```
설정:
1. https://eesel.ai 에서 계정 생성
2. Knowledge Base 연결 (Notion, Confluence, Google Docs 등)
3. Discord 봇으로 연동
4. 채널에서 @eesel로 질문하면 지식 기반 답변 제공
```

**활용**: 온보딩 Q&A, 기술 문서 검색, 반복 질문 자동 응답

## 알림 봇

### 서비스 모니터링 알림

```javascript
// Discord Webhook으로 서비스 상태 알림
const alertWebhook = new WebhookClient({
  url: process.env.DISCORD_ALERT_WEBHOOK,
});

// 서버 다운 감지 시
async function sendAlert(service, status, error) {
  const embed = new EmbedBuilder()
    .setTitle(`🚨 서비스 장애: ${service}`)
    .setDescription(error || '서비스가 응답하지 않습니다.')
    .addFields(
      { name: '서비스', value: service, inline: true },
      { name: '상태', value: status, inline: true },
      { name: '시각', value: new Date().toLocaleString('ko-KR'), inline: true },
    )
    .setColor(0xED4245) // 빨간색
    .setTimestamp();

  await alertWebhook.send({
    content: '<@&ONCALL_ROLE_ID>', // 온콜 역할 멘션
    embeds: [embed],
    allowed_mentions: { roles: ['ONCALL_ROLE_ID'] },
  });
}
```

### 배포 알림

```javascript
// CI/CD 파이프라인에서 배포 완료 시
async function sendDeployNotification(version, environment, changelog) {
  const embed = new EmbedBuilder()
    .setTitle(`🚀 배포 완료: v${version}`)
    .addFields(
      { name: '환경', value: environment, inline: true },
      { name: '버전', value: `v${version}`, inline: true },
      { name: '변경 사항', value: changelog.substring(0, 1000) },
    )
    .setColor(0x57F287) // 초록색
    .setTimestamp();

  await alertWebhook.send({
    username: 'Deploy Bot',
    embeds: [embed],
  });
}
```

## 체크포인트

- [ ] Linear 공식 Discord 통합을 설정할 수 있는가
- [ ] `/linear issue`, `/linear search`, `/linear wrap` 커맨드를 사용할 수 있는가
- [ ] GitHub Webhook + `/github` 엔드포인트를 설정할 수 있는가
- [ ] Zapier 또는 n8n으로 간단한 워크플로우를 만들 수 있는가
- [ ] 모더레이션 봇(MEE6, Dyno, Carl-bot) 중 하나를 설정할 수 있는가
- [ ] 커스텀 알림 봇(배포, 모니터링)을 Webhook으로 구현할 수 있는가

## 흔한 실수 & 해결법

| 실수 | 해결법 |
|------|--------|
| Linear 통합이 연결 안 됨 | Linear 워크스페이스 Admin 권한 필요. Discord 서버 권한 확인 |
| GitHub Webhook 알림이 안 옴 | URL 끝에 `/github` 추가 확인. Content-Type `application/json` 확인 |
| Zapier 무료 플랜 제한 | 월 100 태스크 제한. 핵심 워크플로우만 설정 |
| 봇이 너무 많아 알림 과다 | 채널별 알림 분리, 필터링 강화, Mute 설정 활용 |
| Webhook URL 노출 | 즉시 삭제 후 재생성. .env 파일로 관리 |
| 모더레이션 봇 권한 충돌 | 봇 역할 순서 확인. 모더레이션 봇은 일반 멤버보다 위에 배치 |

## 더 알아보기

- [Linear - Discord Integration](https://linear.app/docs/discord)
- [Discord - GitHub Webhook](https://support.discord.com/hc/en-us/articles/228383668)
- [Zapier - Discord Integrations](https://zapier.com/apps/discord/integrations)
- [n8n - Discord Node](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.discord/)
- 다음: [08-team-operations.md](./08-team-operations.md)
