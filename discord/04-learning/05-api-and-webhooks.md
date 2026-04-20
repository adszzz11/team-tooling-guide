---
title: "API와 Webhooks"
category: engineering
created: 2026-03-05
updated: 2026-03-05
author: "얼추마당"
status: draft
---

# 05. API와 Webhooks

## 핵심 개념

Discord는 두 가지 API를 제공한다:
- **REST API**: HTTP 요청으로 리소스를 생성/조회/수정/삭제
- **Gateway API**: WebSocket으로 실시간 이벤트 수신

**Webhook**은 REST API의 특수한 형태로, 인증 없이 특정 채널에 메시지를 전송할 수 있는 URL이다.

```
┌──────────────┐     REST API      ┌──────────────┐
│   봇/서버     │ ──────────────────▶ │  Discord     │
│              │ ◀────────────────── │  서버        │
│              │     Gateway API    │              │
│              │ ◀═══════════════╗  │              │
└──────────────┘     (WebSocket) ║  └──────────────┘
                                 ║
                    실시간 이벤트 수신
```

## REST API v10 기본

### Base URL

```
https://discord.com/api/v10
```

### 인증 헤더

```bash
# Bot 토큰
Authorization: Bot MTIzNDU2Nzg5.AbCdEf.xyz...

# Bearer 토큰 (OAuth2)
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
```

### 주요 엔드포인트

| 엔드포인트 | 메서드 | 설명 |
|-----------|--------|------|
| `/channels/{id}/messages` | `POST` | 메시지 전송 |
| `/channels/{id}/messages` | `GET` | 메시지 목록 조회 |
| `/channels/{id}/messages/{id}` | `PATCH` | 메시지 수정 |
| `/channels/{id}/messages/{id}` | `DELETE` | 메시지 삭제 |
| `/channels/{id}` | `GET` | 채널 정보 조회 |
| `/channels/{id}` | `PATCH` | 채널 수정 |
| `/guilds/{id}` | `GET` | 서버 정보 조회 |
| `/guilds/{id}/members` | `GET` | 멤버 목록 조회 |
| `/guilds/{id}/members/{id}` | `GET` | 멤버 정보 조회 |
| `/guilds/{id}/members/{id}/roles/{id}` | `PUT` | 멤버에 역할 부여 |
| `/guilds/{id}/members/{id}/roles/{id}` | `DELETE` | 멤버 역할 제거 |
| `/guilds/{id}/roles` | `GET` | 역할 목록 조회 |
| `/guilds/{id}/channels` | `GET` | 채널 목록 조회 |
| `/users/@me` | `GET` | 현재 유저 정보 |
| `/users/@me/guilds` | `GET` | 참여 서버 목록 |

### REST API 호출 예시

```bash
# 채널에 메시지 전송
curl -X POST "https://discord.com/api/v10/channels/CHANNEL_ID/messages" \
  -H "Authorization: Bot YOUR_BOT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"content": "안녕하세요!"}'

# 서버 정보 조회
curl -X GET "https://discord.com/api/v10/guilds/GUILD_ID" \
  -H "Authorization: Bot YOUR_BOT_TOKEN"

# 멤버에 역할 부여
curl -X PUT "https://discord.com/api/v10/guilds/GUILD_ID/members/USER_ID/roles/ROLE_ID" \
  -H "Authorization: Bot YOUR_BOT_TOKEN"
```

### Rate Limiting

Discord API는 Rate Limit을 적용한다. 응답 헤더를 확인해야 한다:

```
X-RateLimit-Limit: 5          # 제한 횟수
X-RateLimit-Remaining: 4      # 남은 횟수
X-RateLimit-Reset: 1234567890 # 리셋 Unix 타임스탬프
X-RateLimit-Reset-After: 1.5  # 리셋까지 남은 초
X-RateLimit-Bucket: abc123    # Rate Limit 버킷 ID
```

- **429 Too Many Requests** 응답 시 `Retry-After` 헤더만큼 대기
- discord.js, discord.py는 Rate Limit을 자동 처리한다

## Gateway API (WebSocket)

Gateway는 WebSocket 기반의 실시간 이벤트 시스템이다. 봇 라이브러리가 내부적으로 관리하므로, 직접 다룰 일은 거의 없다.

### 연결 흐름

```
1. REST API로 Gateway URL 조회
   GET /gateway/bot → wss://gateway.discord.gg

2. WebSocket 연결

3. Hello 이벤트 수신 (heartbeat_interval)

4. Identify 전송 (토큰, Intents)

5. Ready 이벤트 수신 (세션 시작)

6. 이벤트 수신 루프
   ├── MESSAGE_CREATE
   ├── INTERACTION_CREATE
   ├── GUILD_MEMBER_ADD
   └── ... (구독한 Intent에 따라)

7. Heartbeat 주기적 전송 (연결 유지)
```

### 주요 Gateway 이벤트

| 이벤트 | 필요 Intent | 설명 |
|--------|-------------|------|
| `READY` | - | 봇 연결 완료 |
| `MESSAGE_CREATE` | GuildMessages | 메시지 생성 |
| `MESSAGE_UPDATE` | GuildMessages | 메시지 수정 |
| `MESSAGE_DELETE` | GuildMessages | 메시지 삭제 |
| `INTERACTION_CREATE` | - | 인터랙션 (Slash Command 등) |
| `GUILD_MEMBER_ADD` | GuildMembers (P) | 멤버 입장 |
| `GUILD_MEMBER_REMOVE` | GuildMembers (P) | 멤버 퇴장 |
| `PRESENCE_UPDATE` | GuildPresences (P) | 상태 변경 |

> **(P)** = Privileged Intent 필요

## Webhooks

### Webhook이란?

Webhook은 특정 채널에 메시지를 보내는 URL이다. 봇 토큰이 필요 없고, URL만 있으면 누구나(외부 서비스도) 메시지를 전송할 수 있다.

```
외부 서비스 (GitHub, Linear, CI/CD)
  │
  │ POST https://discord.com/api/webhooks/ID/TOKEN
  │
  ▼
Discord 채널에 메시지 표시
```

### Webhook 설정 방법

**서버 내에서 생성**:
1. 채널 설정 (톱니바퀴) > **Integrations** 탭
2. **Webhooks** > **New Webhook**
3. 이름과 아바타 설정
4. **Copy Webhook URL** 클릭

**API로 생성** (봇에 Manage Webhooks 권한 필요):
```bash
curl -X POST "https://discord.com/api/v10/channels/CHANNEL_ID/webhooks" \
  -H "Authorization: Bot YOUR_BOT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "GitHub Alerts"}'
```

### Webhook URL 형식

```
https://discord.com/api/webhooks/{webhook.id}/{webhook.token}
```

- `webhook.id`: Webhook 고유 ID
- `webhook.token`: 인증 토큰 (이 URL 자체가 비밀키!)

### curl 예제

#### 기본 메시지 전송

```bash
WEBHOOK_URL="https://discord.com/api/webhooks/YOUR_ID/YOUR_TOKEN"

# 단순 텍스트
curl -X POST "$WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{"content": "배포가 완료되었습니다!"}'
```

#### 커스텀 이름과 아바타

```bash
curl -X POST "$WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{
    "content": "새 릴리즈 v1.2.0이 출시되었습니다.",
    "username": "Release Bot",
    "avatar_url": "https://example.com/bot-avatar.png"
  }'
```

#### Embed 포함 메시지

```bash
curl -X POST "$WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{
    "username": "GitHub Bot",
    "avatar_url": "https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png",
    "embeds": [{
      "title": "PR #42 Merged",
      "description": "feat: 로그인 기능 구현",
      "url": "https://github.com/org/repo/pull/42",
      "color": 5763719,
      "fields": [
        {"name": "Author", "value": "@kimdev", "inline": true},
        {"name": "Branch", "value": "`feature/login` → `main`", "inline": true},
        {"name": "Files Changed", "value": "12 files (+340 / -120)", "inline": false}
      ],
      "timestamp": "2026-03-05T10:00:00.000Z",
      "footer": {"text": "GitHub Webhook"}
    }]
  }'
```

#### 멘션 포함

```bash
curl -X POST "$WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{
    "content": "<@123456789012345678> 리뷰 요청이 있습니다! <@&987654321098765432>",
    "allowed_mentions": {
      "users": ["123456789012345678"],
      "roles": ["987654321098765432"]
    }
  }'
```

### 페이로드 구조

```json
{
  "content": "텍스트 메시지 (최대 2,000자)",
  "username": "표시 이름 (선택, Webhook 기본 이름 대체)",
  "avatar_url": "아바타 URL (선택, Webhook 기본 아바타 대체)",
  "tts": false,
  "embeds": [
    {
      "title": "제목 (256자)",
      "description": "설명 (4,096자)",
      "url": "제목 링크 URL",
      "color": 5814783,
      "fields": [
        {
          "name": "필드명 (256자)",
          "value": "필드값 (1,024자)",
          "inline": true
        }
      ],
      "author": { "name": "작성자 (256자)", "icon_url": "아이콘" },
      "footer": { "text": "하단 텍스트 (2,048자)", "icon_url": "아이콘" },
      "image": { "url": "이미지 URL" },
      "thumbnail": { "url": "썸네일 URL" },
      "timestamp": "ISO 8601 형식"
    }
  ],
  "allowed_mentions": {
    "parse": ["users", "roles", "everyone"],
    "users": ["USER_ID"],
    "roles": ["ROLE_ID"]
  }
}
```

### 문자 제한 정리

| 항목 | 제한 |
|------|------|
| `content` | 2,000자 |
| Embed `title` | 256자 |
| Embed `description` | 4,096자 |
| Embed `fields` | 최대 25개 |
| Embed field `name` | 256자 |
| Embed field `value` | 1,024자 |
| Embed `footer.text` | 2,048자 |
| Embed `author.name` | 256자 |
| 전체 Embed 텍스트 합계 | 6,000자 |
| 메시지당 Embed | 최대 10개 |

### 멘션 형식

| 형식 | 설명 | 예시 |
|------|------|------|
| `<@USER_ID>` | 유저 멘션 | `<@123456789012345678>` |
| `<@&ROLE_ID>` | 역할 멘션 | `<@&987654321098765432>` |
| `<#CHANNEL_ID>` | 채널 링크 | `<#111222333444555666>` |
| `@everyone` | 전체 멘션 | `@everyone` |
| `@here` | 온라인 멤버 멘션 | `@here` |

> **주의**: Webhook에서 멘션이 작동하려면 `allowed_mentions` 설정이 필요하다.

### 보안 주의사항

Webhook URL은 **비밀키**와 같다:

- URL을 알면 누구나 해당 채널에 메시지를 보낼 수 있다
- **절대로** 공개 저장소, 블로그, 스크린샷에 노출하지 않는다
- `.env` 파일이나 시크릿 관리 도구에 저장한다
- 노출 시 채널 설정에서 즉시 삭제하고 새로 생성한다
- Webhook은 **메시지 전송만** 가능 (읽기, 삭제 불가)

```bash
# .env에 저장
DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/ID/TOKEN
```

### GitHub 전용 Webhook

Discord는 GitHub Webhook을 네이티브로 지원한다. Webhook URL 뒤에 `/github`를 붙이면 GitHub 페이로드를 자동으로 파싱하여 예쁜 Embed로 표시한다.

```
일반 Webhook URL:
https://discord.com/api/webhooks/ID/TOKEN

GitHub 전용 URL:
https://discord.com/api/webhooks/ID/TOKEN/github
```

**GitHub 설정**:
1. GitHub Repository > Settings > Webhooks > Add webhook
2. Payload URL: `https://discord.com/api/webhooks/ID/TOKEN/github`
3. Content type: `application/json`
4. Events: Push, Pull Request, Issues 등 선택
5. Active: 체크

**지원 이벤트**: Push, Pull Request, Issues, Issue Comment, Commit Comment, Create/Delete Branch, Fork, Star, Release, Wiki 등

## discord.js에서 Webhook 사용

```javascript
const { WebhookClient, EmbedBuilder } = require('discord.js');

// Webhook 클라이언트 생성
const webhook = new WebhookClient({
  url: process.env.DISCORD_WEBHOOK_URL,
});

// 메시지 전송
await webhook.send({
  content: '배포 완료!',
  username: 'Deploy Bot',
  avatarURL: 'https://example.com/deploy-icon.png',
  embeds: [
    new EmbedBuilder()
      .setTitle('Production Deploy')
      .setDescription('v1.2.0 배포가 성공적으로 완료되었습니다.')
      .setColor(0x57F287)
      .setTimestamp(),
  ],
});
```

## 체크포인트

- [ ] REST API 기본 구조(Base URL, 인증 헤더)를 이해하는가
- [ ] curl로 Discord API에 메시지를 전송할 수 있는가
- [ ] Gateway API(WebSocket)의 역할을 이해하는가
- [ ] Webhook을 서버 채널에 생성할 수 있는가
- [ ] curl로 Webhook 메시지(텍스트, Embed)를 전송할 수 있는가
- [ ] 멘션 형식과 `allowed_mentions`를 이해하는가
- [ ] Webhook URL의 보안 중요성을 인지하는가
- [ ] GitHub 전용 Webhook URL(`/github`)을 설정할 수 있는가

## 흔한 실수 & 해결법

| 실수 | 해결법 |
|------|--------|
| Webhook URL을 Git에 커밋 | .env 사용, 즉시 Webhook 삭제 후 재생성 |
| 429 Rate Limit 에러 | `Retry-After` 헤더 확인 후 대기. 라이브러리 사용 시 자동 처리 |
| Webhook 메시지에 멘션이 안 됨 | `allowed_mentions` 설정 필요 |
| GitHub Webhook이 Discord에 안 뜸 | URL 끝에 `/github` 추가 확인. Content-Type: `application/json` 확인 |
| Embed가 표시 안 됨 | content나 embeds 중 하나는 있어야 함. JSON 형식 오류 체크 |
| "Unknown Webhook" 에러 | Webhook이 삭제됨. 새로 생성 필요 |
| 큰 파일 전송 실패 | Webhook 파일 첨부는 25MB 제한 (Boost에 따라 증가) |

## 더 알아보기

- [Discord API - REST API Reference](https://discord.com/developers/docs/reference)
- [Discord API - Webhooks](https://discord.com/developers/docs/resources/webhook)
- [Discord API - Rate Limits](https://discord.com/developers/docs/topics/rate-limits)
- [Discohook](https://discohook.org) — Webhook 메시지 미리보기 도구
- 다음: [06-oauth2-and-auth.md](./06-oauth2-and-auth.md)
