---
title: "봇 개발 기초"
category: engineering
created: 2026-03-05
updated: 2026-03-05
author: "얼추마당"
status: draft
---

# 03. 봇 개발 기초

## 핵심 개념

Discord 봇은 **Application** 안에 생성되는 자동화 계정이다. REST API와 Gateway (WebSocket)를 통해 Discord와 통신하며, discord.js (Node.js) 또는 discord.py (Python) 같은 라이브러리로 개발한다.

```
Developer Portal
└── Application (앱)
    ├── Bot (봇 계정)
    │   ├── Token (인증 키)
    │   ├── Intents (이벤트 구독)
    │   └── Permissions (권한)
    ├── OAuth2 (인증 설정)
    │   ├── Client ID
    │   ├── Client Secret
    │   └── Redirect URLs
    └── Interactions (인터랙션 설정)
```

## Developer Portal 앱 생성

### 단계별 가이드

1. https://discord.com/developers/applications 접속
2. **New Application** 클릭
3. 앱 이름 입력 (예: "My Dev Bot")
4. **Bot** 탭 > **Add Bot** 클릭
5. 봇 이름과 아바타 설정
6. **Token** 섹션에서 **Reset Token** > 토큰 복사

> **주의**: 토큰은 한 번만 표시된다. 분실 시 Reset 필요.

### Developer Portal 주요 설정

```
Application
├── General Information
│   ├── Application ID (= Client ID)
│   ├── Public Key
│   └── Description
├── Bot
│   ├── Token (비밀 유지!)
│   ├── Public Bot (체크 해제하면 본인만 초대 가능)
│   ├── Requires OAuth2 Code Grant
│   └── Privileged Gateway Intents ← 중요!
├── OAuth2
│   ├── Client ID
│   ├── Client Secret
│   ├── Redirects
│   └── URL Generator
└── Installation
    └── Install Link 설정
```

## 봇 토큰 관리

봇 토큰은 **비밀번호**와 같다. 절대로 코드에 직접 넣거나 Git에 커밋하면 안 된다.

### .env 파일 사용

```bash
# .env 파일 (프로젝트 루트)
DISCORD_TOKEN=your-bot-token-here
CLIENT_ID=123456789012345678
GUILD_ID=987654321098765432
```

```bash
# .gitignore에 반드시 추가
echo ".env" >> .gitignore
echo "node_modules/" >> .gitignore
```

### Node.js에서 사용

```javascript
// dotenv 설치
// npm install dotenv

require('dotenv').config();
const token = process.env.DISCORD_TOKEN;
```

### Python에서 사용

```python
# python-dotenv 설치
# pip install python-dotenv

import os
from dotenv import load_dotenv

load_dotenv()
token = os.getenv('DISCORD_TOKEN')
```

## Gateway Intents 설정

### Standard Intents vs Privileged Intents

| 구분 | Intent | 이벤트 예시 | 설정 |
|------|--------|------------|------|
| **Standard** | `Guilds` | 서버 참여/퇴장, 채널 생성/삭제 | 코드에서 활성화 |
| **Standard** | `GuildMessages` | 메시지 생성/삭제 (본문 제외) | 코드에서 활성화 |
| **Standard** | `GuildMessageReactions` | 리액션 추가/삭제 | 코드에서 활성화 |
| **Standard** | `DirectMessages` | DM 수신 | 코드에서 활성화 |
| **Privileged** | `GuildMembers` | 멤버 입장/퇴장/업데이트 | **Portal + 코드** |
| **Privileged** | `GuildPresences` | 온라인 상태 변경 | **Portal + 코드** |
| **Privileged** | `MessageContent` | 메시지 본문 텍스트 | **Portal + 코드** |

### Developer Portal에서 Privileged Intent 활성화

```
Developer Portal > Application > Bot 탭
└── Privileged Gateway Intents
    ├── PRESENCE INTENT ← 온라인 상태가 필요하면 ON
    ├── SERVER MEMBERS INTENT ← 멤버 목록이 필요하면 ON
    └── MESSAGE CONTENT INTENT ← 메시지 내용을 읽어야 하면 ON
```

> **주의**: 봇이 100개 이상 서버에 참여하면 Discord의 승인 절차가 필요하다.
> Slash Command만 사용하면 MessageContent Intent가 불필요하다.

## OAuth2 봇 초대 URL 생성

### URL Generator 사용

```
Developer Portal > Application > OAuth2 > URL Generator

1. Scopes 선택:
   ✅ bot                    ← 봇 계정으로 서버 참여
   ✅ applications.commands   ← Slash Command 등록

2. Bot Permissions 선택:
   ✅ Send Messages
   ✅ Embed Links
   ✅ Attach Files
   ✅ Read Message History
   ✅ Use Slash Commands
   ✅ (추가 필요 권한)

3. 생성된 URL 복사 > 브라우저에서 열기 > 서버 선택 > 인증
```

### URL 형식

```
https://discord.com/api/oauth2/authorize?client_id=CLIENT_ID&permissions=PERMISSION_INTEGER&scope=bot%20applications.commands
```

| 파라미터 | 설명 |
|---------|------|
| `client_id` | Application ID |
| `permissions` | 권한 비트 합계 (Permissions Calculator로 계산) |
| `scope` | `bot applications.commands` |

## discord.js v14 기본 봇 코드

### 프로젝트 초기화

```bash
mkdir my-discord-bot
cd my-discord-bot
npm init -y
npm install discord.js dotenv
```

### 전체 동작하는 예제

```javascript
// index.js
require('dotenv').config();
const {
  Client,
  GatewayIntentBits,
  Events,
  Collection,
  REST,
  Routes,
  SlashCommandBuilder,
  EmbedBuilder,
} = require('discord.js');

// ─── 클라이언트 생성 ───
const client = new Client({
  intents: [
    GatewayIntentBits.Guilds,           // 서버 정보
    GatewayIntentBits.GuildMessages,     // 메시지 이벤트
    GatewayIntentBits.GuildMembers,      // 멤버 이벤트 (Privileged)
  ],
});

// ─── Slash Command 정의 ───
const commands = [
  new SlashCommandBuilder()
    .setName('ping')
    .setDescription('봇의 응답 속도를 확인합니다'),

  new SlashCommandBuilder()
    .setName('info')
    .setDescription('서버 정보를 표시합니다'),

  new SlashCommandBuilder()
    .setName('hello')
    .setDescription('인사를 합니다')
    .addStringOption(option =>
      option
        .setName('name')
        .setDescription('이름을 입력하세요')
        .setRequired(false)
    ),
];

// ─── 커맨드 등록 함수 ───
async function registerCommands() {
  const rest = new REST({ version: '10' }).setToken(process.env.DISCORD_TOKEN);

  try {
    console.log('Slash Command 등록 중...');

    // 길드(서버) 커맨드 등록 (즉시 반영, 개발용)
    await rest.put(
      Routes.applicationGuildCommands(
        process.env.CLIENT_ID,
        process.env.GUILD_ID
      ),
      { body: commands.map(cmd => cmd.toJSON()) }
    );

    console.log('Slash Command 등록 완료!');
  } catch (error) {
    console.error('커맨드 등록 실패:', error);
  }
}

// ─── 봇 준비 완료 ───
client.once(Events.ClientReady, (readyClient) => {
  console.log(`✅ ${readyClient.user.tag} 온라인!`);
  console.log(`📡 ${readyClient.guilds.cache.size}개 서버에 연결됨`);
  registerCommands();
});

// ─── 인터랙션 처리 ───
client.on(Events.InteractionCreate, async (interaction) => {
  if (!interaction.isChatInputCommand()) return;

  const { commandName } = interaction;

  if (commandName === 'ping') {
    const latency = Date.now() - interaction.createdTimestamp;
    await interaction.reply(`🏓 Pong! 지연시간: ${latency}ms`);
  }

  if (commandName === 'info') {
    const { guild } = interaction;
    const embed = new EmbedBuilder()
      .setTitle(guild.name)
      .setThumbnail(guild.iconURL())
      .addFields(
        { name: '멤버 수', value: `${guild.memberCount}명`, inline: true },
        { name: '채널 수', value: `${guild.channels.cache.size}개`, inline: true },
        { name: '역할 수', value: `${guild.roles.cache.size}개`, inline: true },
        { name: '생성일', value: guild.createdAt.toLocaleDateString('ko-KR'), inline: true },
      )
      .setColor(0x5865F2)
      .setTimestamp();

    await interaction.reply({ embeds: [embed] });
  }

  if (commandName === 'hello') {
    const name = interaction.options.getString('name') || interaction.user.displayName;
    await interaction.reply(`👋 안녕하세요, ${name}님!`);
  }
});

// ─── 멤버 입장 이벤트 ───
client.on(Events.GuildMemberAdd, (member) => {
  console.log(`새 멤버: ${member.user.tag}`);
  // 환영 메시지를 보내려면 채널 ID를 지정
  // const channel = member.guild.channels.cache.get('CHANNEL_ID');
  // channel.send(`${member} 님, 환영합니다!`);
});

// ─── 봇 로그인 ───
client.login(process.env.DISCORD_TOKEN);
```

### .env 파일

```bash
DISCORD_TOKEN=your-bot-token-here
CLIENT_ID=your-client-id-here
GUILD_ID=your-test-server-id-here
```

### 실행

```bash
node index.js
# 출력: ✅ MyBot#1234 온라인!
# 출력: 📡 1개 서버에 연결됨
# 출력: Slash Command 등록 완료!
```

## discord.py 기본 봇 코드

### 프로젝트 초기화

```bash
mkdir my-discord-bot-py
cd my-discord-bot-py
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install discord.py python-dotenv
```

### 전체 동작하는 예제

```python
# bot.py
import os
import discord
from discord import app_commands
from discord.ext import commands
from dotenv import load_dotenv

load_dotenv()

# ─── 봇 설정 ───
intents = discord.Intents.default()
intents.members = True  # Privileged: 멤버 이벤트
# intents.message_content = True  # Privileged: 메시지 내용 (필요 시)

bot = commands.Bot(command_prefix='!', intents=intents)

# ─── 봇 준비 완료 ───
@bot.event
async def on_ready():
    print(f'✅ {bot.user} 온라인!')
    print(f'📡 {len(bot.guilds)}개 서버에 연결됨')

    # Slash Command 동기화 (길드 단위, 개발용)
    guild = discord.Object(id=int(os.getenv('GUILD_ID')))
    bot.tree.copy_global_to(guild=guild)
    await bot.tree.sync(guild=guild)
    print('Slash Command 동기화 완료!')

# ─── /ping 커맨드 ───
@bot.tree.command(name='ping', description='봇의 응답 속도를 확인합니다')
async def ping(interaction: discord.Interaction):
    latency = round(bot.latency * 1000)
    await interaction.response.send_message(f'🏓 Pong! 지연시간: {latency}ms')

# ─── /info 커맨드 ───
@bot.tree.command(name='info', description='서버 정보를 표시합니다')
async def info(interaction: discord.Interaction):
    guild = interaction.guild
    embed = discord.Embed(
        title=guild.name,
        color=0x5865F2,
    )
    embed.set_thumbnail(url=guild.icon.url if guild.icon else '')
    embed.add_field(name='멤버 수', value=f'{guild.member_count}명', inline=True)
    embed.add_field(name='채널 수', value=f'{len(guild.channels)}개', inline=True)
    embed.add_field(name='역할 수', value=f'{len(guild.roles)}개', inline=True)
    embed.add_field(name='생성일', value=guild.created_at.strftime('%Y-%m-%d'), inline=True)
    embed.timestamp = discord.utils.utcnow()

    await interaction.response.send_message(embed=embed)

# ─── /hello 커맨드 ───
@bot.tree.command(name='hello', description='인사를 합니다')
@app_commands.describe(name='이름을 입력하세요')
async def hello(interaction: discord.Interaction, name: str = None):
    display_name = name or interaction.user.display_name
    await interaction.response.send_message(f'👋 안녕하세요, {display_name}님!')

# ─── 멤버 입장 이벤트 ───
@bot.event
async def on_member_join(member: discord.Member):
    print(f'새 멤버: {member}')
    # channel = member.guild.get_channel(CHANNEL_ID)
    # await channel.send(f'{member.mention} 님, 환영합니다!')

# ─── 봇 실행 ───
bot.run(os.getenv('DISCORD_TOKEN'))
```

### .env 파일

```bash
DISCORD_TOKEN=your-bot-token-here
GUILD_ID=your-test-server-id-here
```

### 실행

```bash
python bot.py
# 출력: ✅ MyBot#1234 온라인!
# 출력: 📡 1개 서버에 연결됨
# 출력: Slash Command 동기화 완료!
```

## 봇 실행 및 테스트

### 테스트 체크리스트

1. **Developer Portal** 에서 Privileged Intents 활성화 확인
2. **봇 초대 URL**로 테스트 서버에 봇 초대
3. 봇 실행 후 온라인 상태 확인
4. `/ping` 명령어 테스트
5. `/info` 명령어로 서버 정보 확인
6. `/hello` 명령어 테스트

### 개발 편의 도구

```bash
# Node.js: nodemon으로 자동 재시작
npm install -D nodemon
npx nodemon index.js

# Python: watchdog으로 자동 재시작
pip install watchdog
watchmedo auto-restart --patterns="*.py" -- python bot.py
```

### 디버깅 팁

```javascript
// discord.js: 디버그 로그 활성화
client.on('debug', console.log);
client.on('warn', console.warn);
client.on('error', console.error);
```

```python
# discord.py: 로깅 활성화
import logging
logging.basicConfig(level=logging.DEBUG)
```

## 체크포인트

- [ ] Developer Portal에서 Application을 생성했는가
- [ ] Bot을 추가하고 Token을 안전하게 저장했는가
- [ ] .env 파일을 만들고 .gitignore에 추가했는가
- [ ] 필요한 Gateway Intents를 Portal에서 활성화했는가
- [ ] OAuth2 URL Generator로 봇을 테스트 서버에 초대했는가
- [ ] discord.js 또는 discord.py 기본 봇을 실행하고 온라인을 확인했는가
- [ ] /ping 커맨드가 정상 동작하는가
- [ ] /info 커맨드로 Embed 메시지가 표시되는가

## 흔한 실수 & 해결법

| 실수 | 해결법 |
|------|--------|
| 토큰을 Git에 커밋 | 즉시 Developer Portal에서 Token Reset. .env + .gitignore 사용 |
| Privileged Intent 미활성화 | Developer Portal > Bot > Privileged Gateway Intents 확인 |
| "Missing Access" 에러 | 봇에 필요한 권한이 없음. 초대 URL의 permissions 확인 |
| "Missing Permissions" 에러 | 봇 역할이 대상보다 낮음. 역할 순서 확인 |
| Slash Command가 안 보임 | 커맨드 등록 코드 확인, 길드 커맨드는 즉시, 글로벌은 최대 1시간 |
| "Used a disallowed intent" | Developer Portal에서 해당 Intent 활성화 필요 |
| 봇이 오프라인 | Token 확인, 네트워크 확인, 에러 로그 확인 |
| 모듈 not found | `npm install` 또는 `pip install` 재실행 |

## 더 알아보기

- [discord.js Guide - Setting Up](https://discordjs.guide/preparations/)
- [discord.py - Quickstart](https://discordpy.readthedocs.io/en/stable/quickstart.html)
- [Discord Developer Portal](https://discord.com/developers/applications)
- 다음: [04-slash-commands.md](./04-slash-commands.md)
