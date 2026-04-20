---
title: "OAuth2와 인증"
category: engineering
created: 2026-03-05
updated: 2026-03-05
author: "얼추마당"
status: draft
---

# 06. OAuth2와 인증

## 핵심 개념

Discord OAuth2는 외부 애플리케이션이 사용자의 Discord 계정 정보에 접근하거나, 봇을 서버에 초대할 때 사용하는 인증 프로토콜이다.

```
┌──────────────┐     1. 인증 요청      ┌──────────────┐
│   사용자      │ ──────────────────────▶ │  Discord     │
│   (브라우저)  │                        │  OAuth2      │
│              │ ◀────────────────────── │  서버        │
│              │     2. 인증 코드 반환    │              │
└──────┬───────┘                        └──────────────┘
       │
       │ 3. 인증 코드 전달
       ▼
┌──────────────┐     4. 토큰 교환      ┌──────────────┐
│   백엔드     │ ──────────────────────▶ │  Discord     │
│   서버       │                        │  Token       │
│              │ ◀────────────────────── │  서버        │
│              │     5. Access Token     │              │
└──────────────┘                        └──────────────┘
```

## OAuth2 Authorization Code Grant 흐름

### 1단계: 인증 URL로 사용자 리다이렉트

```
https://discord.com/api/oauth2/authorize
  ?client_id=CLIENT_ID
  &redirect_uri=http%3A%2F%2Flocalhost%3A3000%2Fcallback
  &response_type=code
  &scope=identify%20guilds
  &state=RANDOM_STATE_STRING
```

| 파라미터 | 필수 | 설명 |
|---------|------|------|
| `client_id` | 필수 | Application의 Client ID |
| `redirect_uri` | 필수 | 인증 후 리다이렉트 URL (Developer Portal에 등록 필요) |
| `response_type` | 필수 | `code` (Authorization Code Grant) |
| `scope` | 필수 | 요청 권한 범위 (공백으로 구분) |
| `state` | 권장 | CSRF 방지용 랜덤 문자열 |
| `prompt` | 선택 | `consent` (매번 동의 요청) 또는 `none` |

### 2단계: 사용자가 동의하면 인증 코드 반환

```
http://localhost:3000/callback?code=AUTHORIZATION_CODE&state=RANDOM_STATE_STRING
```

### 3단계: 인증 코드를 Access Token으로 교환

```bash
curl -X POST "https://discord.com/api/v10/oauth2/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "client_id=CLIENT_ID" \
  -d "client_secret=CLIENT_SECRET" \
  -d "grant_type=authorization_code" \
  -d "code=AUTHORIZATION_CODE" \
  -d "redirect_uri=http://localhost:3000/callback"
```

**응답**:
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIs...",
  "token_type": "Bearer",
  "expires_in": 604800,
  "refresh_token": "D43f5y0ahjqew82jZ4NViEr2YafMKhue",
  "scope": "identify guilds"
}
```

### 4단계: Access Token으로 API 호출

```bash
curl -X GET "https://discord.com/api/v10/users/@me" \
  -H "Authorization: Bearer ACCESS_TOKEN"
```

### 5단계: Token 갱신

```bash
curl -X POST "https://discord.com/api/v10/oauth2/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "client_id=CLIENT_ID" \
  -d "client_secret=CLIENT_SECRET" \
  -d "grant_type=refresh_token" \
  -d "refresh_token=REFRESH_TOKEN"
```

### Node.js 구현 예제

```javascript
// server.js (Express)
require('dotenv').config();
const express = require('express');
const fetch = require('node-fetch');

const app = express();

const CLIENT_ID = process.env.CLIENT_ID;
const CLIENT_SECRET = process.env.CLIENT_SECRET;
const REDIRECT_URI = 'http://localhost:3000/callback';

// 1단계: 인증 URL 생성
app.get('/login', (req, res) => {
  const state = Math.random().toString(36).substring(7);
  // 실제로는 state를 세션에 저장하여 콜백에서 검증

  const url = new URL('https://discord.com/api/oauth2/authorize');
  url.searchParams.set('client_id', CLIENT_ID);
  url.searchParams.set('redirect_uri', REDIRECT_URI);
  url.searchParams.set('response_type', 'code');
  url.searchParams.set('scope', 'identify guilds');
  url.searchParams.set('state', state);

  res.redirect(url.toString());
});

// 3단계: 콜백에서 토큰 교환
app.get('/callback', async (req, res) => {
  const { code, state } = req.query;

  // state 검증 (CSRF 방지)
  // if (state !== savedState) return res.status(403).send('Invalid state');

  // 토큰 교환
  const tokenResponse = await fetch('https://discord.com/api/v10/oauth2/token', {
    method: 'POST',
    headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
    body: new URLSearchParams({
      client_id: CLIENT_ID,
      client_secret: CLIENT_SECRET,
      grant_type: 'authorization_code',
      code,
      redirect_uri: REDIRECT_URI,
    }),
  });

  const tokenData = await tokenResponse.json();

  // 4단계: 유저 정보 조회
  const userResponse = await fetch('https://discord.com/api/v10/users/@me', {
    headers: { Authorization: `Bearer ${tokenData.access_token}` },
  });

  const user = await userResponse.json();
  res.json({ user, tokens: { expires_in: tokenData.expires_in } });
});

app.listen(3000, () => console.log('서버 시작: http://localhost:3000'));
```

## Developer Portal 설정

### OAuth2 설정 위치

```
Developer Portal > Application > OAuth2
├── General
│   ├── Client ID (공개 가능)
│   ├── Client Secret (비밀 유지!)
│   └── Redirects (콜백 URL 등록)
└── URL Generator
    ├── Scopes 선택
    └── Permissions 선택 (bot scope 선택 시)
```

### Redirect URL 등록

Developer Portal > OAuth2 > Redirects 에서 콜백 URL을 **정확히** 등록해야 한다.

```
개발: http://localhost:3000/callback
스테이징: https://staging.example.com/callback
프로덕션: https://example.com/callback
```

> **주의**: URL이 정확히 일치해야 한다. 후행 슬래시(`/`) 차이도 에러를 발생시킨다.

## 주요 스코프 (Scopes)

| 스코프 | 설명 | 용도 |
|--------|------|------|
| `identify` | 유저 기본 정보 (ID, 이름, 아바타) | 로그인, 프로필 표시 |
| `email` | 유저 이메일 주소 | 계정 연동 |
| `guilds` | 유저가 참여한 서버 목록 | 서버 대시보드 |
| `guilds.join` | 유저를 서버에 참여시킴 | 초대 시스템 |
| `guilds.members.read` | 서버 멤버 정보 조회 | 멤버 관리 |
| `bot` | 봇을 서버에 추가 | 봇 초대 |
| `applications.commands` | Slash Command 등록 | 봇 커맨드 |
| `connections` | 유저의 연결된 서비스 (GitHub 등) | 소셜 연동 |
| `messages.read` | 유저의 DM 읽기 | 봇-유저 상호작용 |

### 스코프 조합 예시

```bash
# 봇 초대 (가장 일반적)
scope=bot+applications.commands

# Discord 로그인 (웹 앱)
scope=identify+email+guilds

# 전체 기능 (대시보드 앱)
scope=identify+email+guilds+guilds.members.read
```

## state 파라미터 보안

`state` 파라미터는 **CSRF(Cross-Site Request Forgery)** 공격을 방지한다.

### 올바른 구현

```javascript
const crypto = require('crypto');

// 1. 인증 요청 시 랜덤 state 생성 후 세션에 저장
app.get('/login', (req, res) => {
  const state = crypto.randomBytes(32).toString('hex');
  req.session.oauthState = state; // 세션에 저장

  const url = `https://discord.com/api/oauth2/authorize?...&state=${state}`;
  res.redirect(url);
});

// 2. 콜백에서 state 검증
app.get('/callback', (req, res) => {
  const { code, state } = req.query;

  // state가 세션에 저장된 값과 일치하는지 확인
  if (state !== req.session.oauthState) {
    return res.status(403).send('Invalid state - CSRF 공격 가능성');
  }

  // state 일치 시 토큰 교환 진행
  delete req.session.oauthState; // 사용 후 삭제
  // ...
});
```

### state 없이 발생할 수 있는 공격

1. 공격자가 자신의 인증 코드로 URL을 생성
2. 피해자가 해당 URL을 클릭
3. 피해자의 계정이 공격자의 Discord와 연동됨
4. state 검증이 있으면 이를 방지할 수 있음

## 봇 권한 비트 계산

봇을 서버에 초대할 때 `permissions` 파라미터로 필요한 권한을 지정한다. 각 권한은 비트 플래그로 표현되며, 필요한 권한의 합(OR)을 계산한다.

### 주요 권한 비트

| 권한 | 비트 값 | 16진수 |
|------|---------|--------|
| View Channels | `1024` | `0x400` |
| Send Messages | `2048` | `0x800` |
| Send Messages in Threads | `274877906944` | `0x4000000000` |
| Embed Links | `16384` | `0x4000` |
| Attach Files | `32768` | `0x8000` |
| Read Message History | `65536` | `0x10000` |
| Add Reactions | `64` | `0x40` |
| Use Slash Commands | `2147483648` | `0x80000000` |
| Manage Messages | `8192` | `0x2000` |
| Manage Roles | `268435456` | `0x10000000` |
| Manage Channels | `16` | `0x10` |
| Kick Members | `2` | `0x2` |
| Ban Members | `4` | `0x4` |
| Administrator | `8` | `0x8` |

### 계산 예시

```
기본 봇 권한:
  View Channels     = 1024
  Send Messages     = 2048
  Embed Links       = 16384
  Read Message History = 65536
  Use Slash Commands = 2147483648
  ─────────────────────────────
  합계              = 2147568640

초대 URL:
https://discord.com/api/oauth2/authorize
  ?client_id=CLIENT_ID
  &permissions=2147568640
  &scope=bot%20applications.commands
```

### Permissions Calculator 활용

직접 계산 대신 온라인 도구를 사용하라:
- **공식**: https://discordapi.com/permissions.html
- 체크박스로 필요한 권한 선택 → 하단에 정수값 표시

## Intents 비트 계산

Gateway Intents도 비트 플래그로 표현된다.

### 주요 Intents 비트

| Intent | 비트 값 | 설명 |
|--------|---------|------|
| `GUILDS` | `1 << 0` = 1 | 서버 관련 이벤트 |
| `GUILD_MEMBERS` | `1 << 1` = 2 | **Privileged** - 멤버 이벤트 |
| `GUILD_MODERATION` | `1 << 2` = 4 | 모더레이션 이벤트 |
| `GUILD_EXPRESSIONS` | `1 << 3` = 8 | 이모지/스티커 |
| `GUILD_INTEGRATIONS` | `1 << 4` = 16 | 통합 이벤트 |
| `GUILD_WEBHOOKS` | `1 << 5` = 32 | Webhook 이벤트 |
| `GUILD_INVITES` | `1 << 6` = 64 | 초대 이벤트 |
| `GUILD_VOICE_STATES` | `1 << 7` = 128 | 음성 상태 |
| `GUILD_PRESENCES` | `1 << 8` = 256 | **Privileged** - 상태 변경 |
| `GUILD_MESSAGES` | `1 << 9` = 512 | 길드 메시지 |
| `GUILD_MESSAGE_REACTIONS` | `1 << 10` = 1024 | 메시지 리액션 |
| `DIRECT_MESSAGES` | `1 << 12` = 4096 | DM 메시지 |
| `MESSAGE_CONTENT` | `1 << 15` = 32768 | **Privileged** - 메시지 내용 |

### 코드에서 Intents 설정

```javascript
// discord.js v14 - 개별 지정
const client = new Client({
  intents: [
    GatewayIntentBits.Guilds,           // 1
    GatewayIntentBits.GuildMessages,     // 512
    GatewayIntentBits.GuildMembers,      // 2 (Privileged)
    GatewayIntentBits.MessageContent,    // 32768 (Privileged)
  ],
});

// discord.js v14 - 비트 연산
const client = new Client({
  intents: 1 | 512 | 2 | 32768, // = 33283
});
```

```python
# discord.py
intents = discord.Intents.default()   # Standard Intents 전부
intents.members = True                # Privileged
intents.message_content = True        # Privileged
bot = commands.Bot(command_prefix='!', intents=intents)
```

### Intents Calculator 활용

온라인 도구로 편하게 계산:
- https://discord-intents-calculator.vercel.app
- 체크박스 선택 → 정수값 및 코드 스니펫 생성

## 체크포인트

- [ ] OAuth2 Authorization Code Grant 흐름을 설명할 수 있는가
- [ ] Developer Portal에서 Client ID, Client Secret, Redirect URL을 설정할 수 있는가
- [ ] 주요 스코프(identify, email, guilds, bot, applications.commands)를 이해하는가
- [ ] state 파라미터의 CSRF 방지 역할을 이해하는가
- [ ] Permissions Calculator로 봇 권한 비트를 계산할 수 있는가
- [ ] Intents Calculator로 필요한 Intent를 설정할 수 있는가
- [ ] Access Token과 Refresh Token의 역할을 이해하는가

## 흔한 실수 & 해결법

| 실수 | 해결법 |
|------|--------|
| Client Secret을 프론트엔드에 노출 | Client Secret은 **반드시** 백엔드에서만 사용 |
| Redirect URI 불일치 에러 | Developer Portal에 등록된 URL과 **정확히** 일치해야 함 (후행 / 포함) |
| state 검증 미구현 | CSRF 공격 위험. 반드시 state 생성 → 세션 저장 → 콜백 검증 |
| 불필요한 스코프 요청 | 최소 권한 원칙. 필요한 스코프만 요청 |
| Token 만료 미처리 | Refresh Token으로 자동 갱신 로직 구현 |
| Administrator 권한으로 봇 초대 | 필요한 개별 권한만 선택. Administrator는 피하기 |
| Privileged Intent를 Portal에서 안 켬 | "Disallowed intents" 에러 발생. Portal에서 활성화 필요 |

## 더 알아보기

- [Discord API - OAuth2](https://discord.com/developers/docs/topics/oauth2)
- [Discord API - Permissions](https://discord.com/developers/docs/topics/permissions)
- [Discord API - Gateway Intents](https://discord.com/developers/docs/topics/gateway#gateway-intents)
- [Permissions Calculator](https://discordapi.com/permissions.html)
- [Intents Calculator](https://discord-intents-calculator.vercel.app)
- 다음: [07-automation-and-integrations.md](./07-automation-and-integrations.md)
