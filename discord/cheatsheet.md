---
title: "Discord 치트시트"
category: engineering
created: 2026-03-05
updated: 2026-03-05
author: "얼추마당"
status: draft
---

# Discord 치트시트

빠른 참조용 레퍼런스. 자주 쓰는 문법, 코드 패턴, API 정보를 모았다.

## Discord 마크다운 문법

### 텍스트 포맷

| 문법 | 결과 | 예시 |
|------|------|------|
| `*이탤릭*` 또는 `_이탤릭_` | *이탤릭* | `*중요*` |
| `**볼드**` | **볼드** | `**핵심**` |
| `***볼드 이탤릭***` | ***볼드 이탤릭*** | `***매우 중요***` |
| `~~취소선~~` | ~~취소선~~ | `~~삭제~~` |
| `__밑줄__` | 밑줄 | `__강조__` |
| `__**밑줄 볼드**__` | 밑줄 볼드 | `__**중요**__` |
| `\|\|스포일러\|\|` | 스포일러 (클릭해야 보임) | `\|\|정답\|\|` |

### 코드

| 문법 | 결과 |
|------|------|
| `` `인라인 코드` `` | `인라인 코드` |
| ` ```코드 블록``` ` | 코드 블록 (줄바꿈 포함) |
| ` ```js 코드``` ` | JavaScript 구문 강조 코드 블록 |

지원 언어: `js`, `py`, `ts`, `bash`, `json`, `css`, `html`, `sql`, `yaml`, `md`, `diff`, `rust`, `go`, `java`, `cpp`, `ruby` 등

```diff
+ 추가된 줄 (초록)
- 삭제된 줄 (빨강)
```

### 인용 & 구분선

```
> 한 줄 인용
>>> 여러 줄 인용
(>>> 이후 모든 텍스트가 인용)

---
(구분선은 Discord에서 지원하지 않음. 대안: 빈 줄)
```

### 제목 (텍스트 채널)

```
# 큰 제목
## 중간 제목
### 작은 제목
```

### 목록

```
- 비순서 목록
- 항목 2
  - 하위 항목

1. 순서 목록
2. 항목 2
```

### 링크

```
마크다운 링크: [텍스트](https://example.com)
자동 링크: https://example.com (자동으로 클릭 가능)
링크 임베드 방지: <https://example.com>
```

### 타임스탬프

```
<t:UNIX_TIMESTAMP:FORMAT>

포맷:
t → 16:20        (Short Time)
T → 16:20:30     (Long Time)
d → 2026/03/05   (Short Date)
D → 2026년 3월 5일 (Long Date)
f → 2026년 3월 5일 16:20 (Short Date/Time, 기본)
F → 2026년 3월 5일 수요일 16:20 (Long Date/Time)
R → 2시간 전      (Relative)

예시: <t:1772870400:R> → "3일 전"
```

생성 도구: https://hammertime.cyou

## 멘션 형식

| 형식 | 설명 | 예시 |
|------|------|------|
| `<@USER_ID>` | 유저 멘션 | `<@123456789012345678>` |
| `<@&ROLE_ID>` | 역할 멘션 | `<@&987654321098765432>` |
| `<#CHANNEL_ID>` | 채널 링크 | `<#111222333444555666>` |
| `@everyone` | 전체 멤버 멘션 | |
| `@here` | 온라인 멤버만 멘션 | |
| `<@!USER_ID>` | 닉네임 멘션 (레거시) | |

### ID 복사 방법

Developer Mode 활성화 필요: 설정 > Advanced > Developer Mode

- **유저**: 프로필 우클릭 > Copy User ID
- **역할**: 서버 설정 > Roles > 역할 우클릭 > Copy Role ID
- **채널**: 채널 우클릭 > Copy Channel ID
- **서버**: 서버 이름 우클릭 > Copy Server ID
- **메시지**: 메시지 우클릭 > Copy Message ID

## Webhook curl 명령어 템플릿

### 기본 메시지

```bash
curl -X POST "$WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{"content": "메시지 내용"}'
```

### 커스텀 이름 + 아바타

```bash
curl -X POST "$WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{
    "content": "메시지 내용",
    "username": "봇 이름",
    "avatar_url": "https://example.com/avatar.png"
  }'
```

### Embed 메시지

```bash
curl -X POST "$WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{
    "embeds": [{
      "title": "제목",
      "description": "설명",
      "color": 5814783,
      "fields": [
        {"name": "필드1", "value": "값1", "inline": true},
        {"name": "필드2", "value": "값2", "inline": true}
      ],
      "timestamp": "'$(date -u +%Y-%m-%dT%H:%M:%S.000Z)'"
    }]
  }'
```

### 멘션 포함

```bash
curl -X POST "$WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{
    "content": "<@USER_ID> 리뷰 요청!",
    "allowed_mentions": {"users": ["USER_ID"]}
  }'
```

### 파일 첨부

```bash
curl -X POST "$WEBHOOK_URL" \
  -F "payload_json={\"content\": \"파일 첨부\"}" \
  -F "file=@./screenshot.png"
```

## discord.js v14 자주 쓰는 코드 패턴

### 클라이언트 초기화

```javascript
const { Client, GatewayIntentBits, Events } = require('discord.js');

const client = new Client({
  intents: [
    GatewayIntentBits.Guilds,
    GatewayIntentBits.GuildMessages,
    GatewayIntentBits.MessageContent,    // Privileged
    GatewayIntentBits.GuildMembers,      // Privileged
  ],
});

client.once(Events.ClientReady, (c) => {
  console.log(`${c.user.tag} 온라인!`);
});

client.login(process.env.DISCORD_TOKEN);
```

### Slash Command 등록

```javascript
const { REST, Routes, SlashCommandBuilder } = require('discord.js');

const commands = [
  new SlashCommandBuilder()
    .setName('name')
    .setDescription('설명')
    .addStringOption(opt => opt.setName('arg').setDescription('인자').setRequired(true)),
];

const rest = new REST({ version: '10' }).setToken(process.env.DISCORD_TOKEN);

// 길드 (즉시 반영)
await rest.put(
  Routes.applicationGuildCommands(CLIENT_ID, GUILD_ID),
  { body: commands.map(c => c.toJSON()) }
);

// 글로벌 (최대 1시간)
await rest.put(
  Routes.applicationCommands(CLIENT_ID),
  { body: commands.map(c => c.toJSON()) }
);
```

### 인터랙션 처리

```javascript
client.on(Events.InteractionCreate, async (interaction) => {
  if (!interaction.isChatInputCommand()) return;

  // 즉시 응답 (3초 이내)
  await interaction.reply('응답');
  await interaction.reply({ content: '비공개', ephemeral: true });

  // 지연 응답
  await interaction.deferReply();
  await interaction.editReply('지연 후 응답');

  // 후속 메시지
  await interaction.followUp('추가 메시지');

  // 옵션 읽기
  const str = interaction.options.getString('name');
  const num = interaction.options.getInteger('name');
  const user = interaction.options.getUser('name');
  const channel = interaction.options.getChannel('name');
  const sub = interaction.options.getSubcommand();
});
```

### Embed 생성

```javascript
const { EmbedBuilder } = require('discord.js');

const embed = new EmbedBuilder()
  .setTitle('제목')
  .setURL('https://example.com')
  .setDescription('설명')
  .setColor(0x5865F2)
  .setAuthor({ name: '작성자', iconURL: 'url' })
  .setThumbnail('url')
  .addFields(
    { name: '필드', value: '값', inline: true },
    { name: '\u200B', value: '\u200B' },  // 빈 줄
  )
  .setImage('url')
  .setTimestamp()
  .setFooter({ text: '하단', iconURL: 'url' });

await channel.send({ embeds: [embed] });
```

### 채널에 메시지 보내기

```javascript
// ID로 채널 가져오기
const channel = client.channels.cache.get('CHANNEL_ID');
await channel.send('메시지');
await channel.send({ embeds: [embed] });

// 스레드 생성
const thread = await channel.threads.create({
  name: '스레드 이름',
  autoArchiveDuration: 1440,  // 24시간
});
await thread.send('스레드 메시지');
```

### 역할 부여/제거

```javascript
const member = await interaction.guild.members.fetch('USER_ID');

// 역할 부여
await member.roles.add('ROLE_ID');

// 역할 제거
await member.roles.remove('ROLE_ID');

// 역할 확인
const hasRole = member.roles.cache.has('ROLE_ID');
```

### Webhook 클라이언트

```javascript
const { WebhookClient } = require('discord.js');

const webhook = new WebhookClient({ url: process.env.WEBHOOK_URL });

await webhook.send({
  content: '메시지',
  username: '커스텀 이름',
  avatarURL: 'https://example.com/avatar.png',
  embeds: [embed],
});
```

### 에러 핸들링

```javascript
// 글로벌 에러 핸들링
process.on('unhandledRejection', (error) => {
  console.error('Unhandled rejection:', error);
});

client.on('error', console.error);
client.on('warn', console.warn);

// 인터랙션 에러 핸들링
client.on(Events.InteractionCreate, async (interaction) => {
  try {
    // ... 커맨드 처리
  } catch (error) {
    console.error(error);
    const reply = interaction.deferred || interaction.replied
      ? interaction.editReply
      : interaction.reply;
    await reply.call(interaction, {
      content: '오류가 발생했습니다.',
      ephemeral: true,
    });
  }
});
```

## Embed 필드 제한 테이블

| 항목 | 제한 |
|------|------|
| `title` | 256자 |
| `description` | 4,096자 |
| `fields` | 최대 25개 |
| `field.name` | 256자 |
| `field.value` | 1,024자 |
| `footer.text` | 2,048자 |
| `author.name` | 256자 |
| 전체 텍스트 합계 | 6,000자 |
| 메시지당 Embed | 최대 10개 |
| `content` (메시지 본문) | 2,000자 |

## Gateway Intents 목록

### Standard Intents

| Intent | 비트 | 이벤트 |
|--------|------|--------|
| `GUILDS` | `1 << 0` | GUILD_CREATE, GUILD_UPDATE, GUILD_DELETE, CHANNEL_*, THREAD_*, STAGE_INSTANCE_* |
| `GUILD_MODERATION` | `1 << 2` | GUILD_AUDIT_LOG_ENTRY_CREATE, GUILD_BAN_ADD/REMOVE |
| `GUILD_EXPRESSIONS` | `1 << 3` | GUILD_EMOJIS_UPDATE, GUILD_STICKERS_UPDATE |
| `GUILD_INTEGRATIONS` | `1 << 4` | GUILD_INTEGRATIONS_UPDATE, INTEGRATION_* |
| `GUILD_WEBHOOKS` | `1 << 5` | WEBHOOKS_UPDATE |
| `GUILD_INVITES` | `1 << 6` | INVITE_CREATE, INVITE_DELETE |
| `GUILD_VOICE_STATES` | `1 << 7` | VOICE_STATE_UPDATE, VOICE_SERVER_UPDATE |
| `GUILD_MESSAGES` | `1 << 9` | MESSAGE_CREATE/UPDATE/DELETE (길드) |
| `GUILD_MESSAGE_REACTIONS` | `1 << 10` | MESSAGE_REACTION_ADD/REMOVE (길드) |
| `GUILD_MESSAGE_TYPING` | `1 << 11` | TYPING_START (길드) |
| `DIRECT_MESSAGES` | `1 << 12` | MESSAGE_CREATE/UPDATE/DELETE (DM) |
| `DIRECT_MESSAGE_REACTIONS` | `1 << 13` | MESSAGE_REACTION_ADD/REMOVE (DM) |
| `DIRECT_MESSAGE_TYPING` | `1 << 14` | TYPING_START (DM) |
| `GUILD_SCHEDULED_EVENTS` | `1 << 16` | GUILD_SCHEDULED_EVENT_* |
| `AUTO_MODERATION_CONFIGURATION` | `1 << 20` | AUTO_MODERATION_RULE_* |
| `AUTO_MODERATION_EXECUTION` | `1 << 21` | AUTO_MODERATION_ACTION_EXECUTION |

### Privileged Intents (Developer Portal 활성화 필요)

| Intent | 비트 | 이벤트 |
|--------|------|--------|
| `GUILD_MEMBERS` | `1 << 1` | GUILD_MEMBER_ADD/REMOVE/UPDATE |
| `GUILD_PRESENCES` | `1 << 8` | PRESENCE_UPDATE |
| `MESSAGE_CONTENT` | `1 << 15` | 메시지 content, embeds, attachments, components 접근 |

## 권한 비트 자주 쓰는 조합

### 기본 봇 (읽기 + 쓰기)

```
View Channels          = 0x0000000000000400 (1024)
Send Messages          = 0x0000000000000800 (2048)
Embed Links            = 0x0000000000004000 (16384)
Attach Files           = 0x0000000000008000 (32768)
Read Message History   = 0x0000000000010000 (65536)
Add Reactions          = 0x0000000000000040 (64)
Use Slash Commands     = 0x0000000080000000 (2147483648)
─────────────────────────────────────────────
합계: 2147568640
```

### 모더레이션 봇

```
위 기본 권한 +
Kick Members           = 0x0000000000000002 (2)
Ban Members            = 0x0000000000000004 (4)
Manage Messages        = 0x0000000000002000 (8192)
Moderate Members       = 0x0000010000000000 (1099511627776)
─────────────────────────────────────────────
합계: 1101659204622
```

### 관리 봇

```
위 모더레이션 권한 +
Manage Channels        = 0x0000000000000010 (16)
Manage Roles           = 0x0000000010000000 (268435456)
Manage Server          = 0x0000000000000020 (32)
Manage Webhooks        = 0x0000000020000000 (536870912)
─────────────────────────────────────────────
합계: 1102464510926 (또는 Administrator = 8)
```

## API 엔드포인트 빠른 참조

Base URL: `https://discord.com/api/v10`

### 메시지

| 메서드 | 엔드포인트 | 설명 |
|--------|-----------|------|
| `GET` | `/channels/{id}/messages` | 메시지 목록 |
| `GET` | `/channels/{id}/messages/{id}` | 메시지 상세 |
| `POST` | `/channels/{id}/messages` | 메시지 전송 |
| `PATCH` | `/channels/{id}/messages/{id}` | 메시지 수정 |
| `DELETE` | `/channels/{id}/messages/{id}` | 메시지 삭제 |
| `POST` | `/channels/{id}/messages/bulk-delete` | 대량 삭제 |

### 채널

| 메서드 | 엔드포인트 | 설명 |
|--------|-----------|------|
| `GET` | `/channels/{id}` | 채널 정보 |
| `PATCH` | `/channels/{id}` | 채널 수정 |
| `DELETE` | `/channels/{id}` | 채널 삭제 |
| `POST` | `/guilds/{id}/channels` | 채널 생성 |

### 서버 (Guild)

| 메서드 | 엔드포인트 | 설명 |
|--------|-----------|------|
| `GET` | `/guilds/{id}` | 서버 정보 |
| `GET` | `/guilds/{id}/channels` | 채널 목록 |
| `GET` | `/guilds/{id}/members` | 멤버 목록 |
| `GET` | `/guilds/{id}/members/{id}` | 멤버 정보 |
| `GET` | `/guilds/{id}/roles` | 역할 목록 |

### 멤버 & 역할

| 메서드 | 엔드포인트 | 설명 |
|--------|-----------|------|
| `PUT` | `/guilds/{id}/members/{id}/roles/{id}` | 역할 부여 |
| `DELETE` | `/guilds/{id}/members/{id}/roles/{id}` | 역할 제거 |
| `PATCH` | `/guilds/{id}/members/{id}` | 멤버 수정 (닉네임 등) |
| `DELETE` | `/guilds/{id}/members/{id}` | 멤버 추방 |
| `PUT` | `/guilds/{id}/bans/{id}` | 멤버 차단 |

### Webhook

| 메서드 | 엔드포인트 | 설명 |
|--------|-----------|------|
| `POST` | `/channels/{id}/webhooks` | Webhook 생성 |
| `GET` | `/channels/{id}/webhooks` | 채널 Webhook 목록 |
| `POST` | `/webhooks/{id}/{token}` | Webhook 메시지 전송 |
| `PATCH` | `/webhooks/{id}/{token}/messages/{id}` | Webhook 메시지 수정 |
| `DELETE` | `/webhooks/{id}/{token}/messages/{id}` | Webhook 메시지 삭제 |

### OAuth2

| 메서드 | 엔드포인트 | 설명 |
|--------|-----------|------|
| `POST` | `/oauth2/token` | 토큰 발급/갱신 |
| `POST` | `/oauth2/token/revoke` | 토큰 폐기 |
| `GET` | `/users/@me` | 현재 유저 정보 |
| `GET` | `/users/@me/guilds` | 참여 서버 목록 |

### 인증 헤더

```
Bot:     Authorization: Bot MTIzNDU2Nzg5...
Bearer:  Authorization: Bearer eyJhbGciOiJ...
```

## 색상 코드 빠른 참조

| 색상 | Hex | 10진수 | 용도 |
|------|-----|--------|------|
| Discord Blurple | `#5865F2` | `5793266` | 기본 Discord 색상 |
| Green (성공) | `#57F287` | `5763719` | 성공, 완료 |
| Yellow (경고) | `#FEE75C` | `16705372` | 경고, 주의 |
| Red (에러) | `#ED4245` | `15548997` | 에러, 실패 |
| Fuchsia | `#EB459E` | `15418782` | 강조 |
| White | `#FFFFFF` | `16777215` | 밝은 테마 |
| GitHub Green | `#238636` | `2327094` | GitHub PR 열림 |
| GitHub Purple | `#8957E5` | `9001957` | GitHub PR 머지 |
| GitHub Red | `#DA3633` | `14300723` | GitHub PR 닫힘 |
| Linear Purple | `#5E6AD2` | `6187730` | Linear 브랜드 |
