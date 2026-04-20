---
title: "Slash Commands"
category: engineering
created: 2026-03-05
updated: 2026-03-05
author: "얼추마당"
status: draft
---

# 04. Slash Commands

## 핵심 개념

Slash Command는 Discord의 공식 명령어 시스템이다. `/` 를 입력하면 자동완성 목록이 표시되며, 옵션 타입 검증, 권한 제어, 설명을 Discord UI가 네이티브로 지원한다.

```
사용자가 /issue create title:"버그 수정" priority:high 입력
  ↓
Discord 서버에서 인터랙션 이벤트 발생
  ↓
봇이 InteractionCreate 이벤트 수신
  ↓
봇이 interaction.reply()로 응답 (3초 이내)
```

### 커맨드 이름 규칙

- 길이: **1~32자**
- **소문자**만 허용 (대문자 불가)
- 허용 문자: `a-z`, `0-9`, `-`, `_`
- 공백 불가
- 예: `ping`, `create-issue`, `team_stats`

### 커맨드 등록: 글로벌 vs 길드

| 구분 | 글로벌 커맨드 | 길드 커맨드 |
|------|-------------|-----------|
| 범위 | 봇이 참여한 모든 서버 | 특정 서버만 |
| 반영 시간 | **최대 1시간** | **즉시** |
| 용도 | 프로덕션 | **개발/테스트** |
| API 엔드포인트 | `applicationCommands` | `applicationGuildCommands` |
| 제한 | 앱당 100개 | 서버당 100개 |

> **개발 팁**: 개발 중에는 항상 **길드 커맨드**를 사용하라. 변경사항이 즉시 반영되어 테스트가 빠르다.

## discord.js v14 SlashCommandBuilder

### 기본 커맨드

```javascript
const { SlashCommandBuilder } = require('discord.js');

// 단순 커맨드
const pingCommand = new SlashCommandBuilder()
  .setName('ping')
  .setDescription('봇의 응답 속도를 확인합니다');
```

### 옵션 포함 커맨드

```javascript
const issueCommand = new SlashCommandBuilder()
  .setName('issue')
  .setDescription('이슈를 생성합니다')
  .addStringOption(option =>
    option
      .setName('title')
      .setDescription('이슈 제목')
      .setRequired(true)
      .setMaxLength(100)
  )
  .addStringOption(option =>
    option
      .setName('priority')
      .setDescription('우선순위')
      .setRequired(false)
      .addChoices(
        { name: '긴급', value: 'urgent' },
        { name: '높음', value: 'high' },
        { name: '보통', value: 'normal' },
        { name: '낮음', value: 'low' },
      )
  )
  .addUserOption(option =>
    option
      .setName('assignee')
      .setDescription('담당자')
      .setRequired(false)
  );
```

## 옵션 타입

| 타입 | 메서드 | 설명 | 예시 |
|------|--------|------|------|
| **String** | `addStringOption` | 텍스트 입력 | 제목, 설명 |
| **Integer** | `addIntegerOption` | 정수 | 수량, 페이지 번호 |
| **Number** | `addNumberOption` | 소수 포함 숫자 | 비율, 점수 |
| **Boolean** | `addBooleanOption` | true/false | 공개 여부 |
| **User** | `addUserOption` | 서버 멤버 선택 | 담당자, 멘션 대상 |
| **Channel** | `addChannelOption` | 채널 선택 | 대상 채널 |
| **Role** | `addRoleOption` | 역할 선택 | 알림 대상 역할 |
| **Mentionable** | `addMentionableOption` | 유저 또는 역할 | 멘션 대상 |
| **Attachment** | `addAttachmentOption` | 파일 첨부 | 이미지, 문서 |

### 옵션 값 읽기

```javascript
client.on(Events.InteractionCreate, async (interaction) => {
  if (!interaction.isChatInputCommand()) return;

  if (interaction.commandName === 'issue') {
    const title = interaction.options.getString('title');         // 필수
    const priority = interaction.options.getString('priority');   // 선택 (null 가능)
    const assignee = interaction.options.getUser('assignee');     // 선택 (null 가능)
    const channel = interaction.options.getChannel('channel');    // 선택
    const count = interaction.options.getInteger('count');        // 선택
    const flag = interaction.options.getBoolean('public');        // 선택

    await interaction.reply(`이슈 "${title}" 생성됨 (우선순위: ${priority || '보통'})`);
  }
});
```

## Subcommands & Subcommand Groups

복잡한 커맨드를 그룹화하여 체계적으로 구성한다.

### Subcommands

```javascript
// /team add, /team remove, /team list
const teamCommand = new SlashCommandBuilder()
  .setName('team')
  .setDescription('팀 관리 명령어')
  .addSubcommand(sub =>
    sub
      .setName('add')
      .setDescription('팀 멤버를 추가합니다')
      .addUserOption(option =>
        option.setName('user').setDescription('추가할 멤버').setRequired(true)
      )
      .addRoleOption(option =>
        option.setName('role').setDescription('부여할 역할').setRequired(true)
      )
  )
  .addSubcommand(sub =>
    sub
      .setName('remove')
      .setDescription('팀 멤버를 제거합니다')
      .addUserOption(option =>
        option.setName('user').setDescription('제거할 멤버').setRequired(true)
      )
  )
  .addSubcommand(sub =>
    sub
      .setName('list')
      .setDescription('팀 멤버 목록을 표시합니다')
  );
```

### Subcommand Groups

```javascript
// /project issue create, /project issue list
// /project member add, /project member remove
const projectCommand = new SlashCommandBuilder()
  .setName('project')
  .setDescription('프로젝트 관리')
  .addSubcommandGroup(group =>
    group
      .setName('issue')
      .setDescription('이슈 관리')
      .addSubcommand(sub =>
        sub.setName('create').setDescription('이슈 생성')
          .addStringOption(opt => opt.setName('title').setDescription('제목').setRequired(true))
      )
      .addSubcommand(sub =>
        sub.setName('list').setDescription('이슈 목록')
      )
  )
  .addSubcommandGroup(group =>
    group
      .setName('member')
      .setDescription('멤버 관리')
      .addSubcommand(sub =>
        sub.setName('add').setDescription('멤버 추가')
          .addUserOption(opt => opt.setName('user').setDescription('멤버').setRequired(true))
      )
      .addSubcommand(sub =>
        sub.setName('remove').setDescription('멤버 제거')
          .addUserOption(opt => opt.setName('user').setDescription('멤버').setRequired(true))
      )
  );
```

### Subcommand 처리

```javascript
client.on(Events.InteractionCreate, async (interaction) => {
  if (!interaction.isChatInputCommand()) return;

  if (interaction.commandName === 'team') {
    const subcommand = interaction.options.getSubcommand();

    if (subcommand === 'add') {
      const user = interaction.options.getUser('user');
      const role = interaction.options.getRole('role');
      await interaction.reply(`${user.tag}에게 ${role.name} 역할을 부여합니다.`);
    }

    if (subcommand === 'remove') {
      const user = interaction.options.getUser('user');
      await interaction.reply(`${user.tag}를 팀에서 제거합니다.`);
    }

    if (subcommand === 'list') {
      await interaction.reply('팀 멤버 목록을 조회합니다.');
    }
  }

  if (interaction.commandName === 'project') {
    const group = interaction.options.getSubcommandGroup();
    const subcommand = interaction.options.getSubcommand();

    if (group === 'issue' && subcommand === 'create') {
      const title = interaction.options.getString('title');
      await interaction.reply(`이슈 "${title}" 생성됨`);
    }
  }
});
```

## 커맨드 등록

### 길드 커맨드 등록 (개발용, 즉시 반영)

```javascript
const { REST, Routes } = require('discord.js');

const rest = new REST({ version: '10' }).setToken(process.env.DISCORD_TOKEN);

// 등록
await rest.put(
  Routes.applicationGuildCommands(process.env.CLIENT_ID, process.env.GUILD_ID),
  { body: commands.map(cmd => cmd.toJSON()) }
);

// 삭제 (전체)
await rest.put(
  Routes.applicationGuildCommands(process.env.CLIENT_ID, process.env.GUILD_ID),
  { body: [] }
);
```

### 글로벌 커맨드 등록 (프로덕션용, 최대 1시간)

```javascript
await rest.put(
  Routes.applicationCommands(process.env.CLIENT_ID),
  { body: commands.map(cmd => cmd.toJSON()) }
);
```

### 독립 등록 스크립트

```javascript
// deploy-commands.js
require('dotenv').config();
const { REST, Routes, SlashCommandBuilder } = require('discord.js');

const commands = [
  new SlashCommandBuilder().setName('ping').setDescription('Pong!'),
  // ... 추가 커맨드
];

const rest = new REST({ version: '10' }).setToken(process.env.DISCORD_TOKEN);

(async () => {
  try {
    console.log('커맨드 등록 시작...');
    await rest.put(
      Routes.applicationGuildCommands(process.env.CLIENT_ID, process.env.GUILD_ID),
      { body: commands.map(cmd => cmd.toJSON()) }
    );
    console.log('커맨드 등록 완료!');
  } catch (error) {
    console.error(error);
  }
})();
```

```bash
node deploy-commands.js
```

## 인터랙션 응답

### 응답 타입별 사용법

```javascript
client.on(Events.InteractionCreate, async (interaction) => {
  if (!interaction.isChatInputCommand()) return;

  // 1. 즉시 응답 (3초 이내)
  await interaction.reply('즉시 응답!');

  // 2. Ephemeral 응답 (본인만 보임)
  await interaction.reply({
    content: '이 메시지는 당신만 볼 수 있습니다.',
    ephemeral: true,
  });

  // 3. 지연 응답 (시간이 걸리는 작업)
  await interaction.deferReply(); // "봇이 생각 중..." 표시
  // ... 시간이 걸리는 작업 수행
  await interaction.editReply('작업 완료!'); // 지연 후 편집

  // 4. Ephemeral 지연 응답
  await interaction.deferReply({ ephemeral: true });
  await interaction.editReply('비공개 작업 완료!');

  // 5. 후속 메시지 (reply 후 추가 메시지)
  await interaction.reply('첫 번째 메시지');
  await interaction.followUp('두 번째 메시지');
  await interaction.followUp({ content: '비공개 추가 메시지', ephemeral: true });
});
```

### 응답 시간 제한

| 동작 | 시간 제한 |
|------|----------|
| `reply()` | **3초** 이내 |
| `deferReply()` | **3초** 이내 (이후 15분) |
| `editReply()` | deferReply 후 **15분** 이내 |
| `followUp()` | 초기 응답 후 **15분** 이내 |

> **중요**: 3초 이내에 `reply()` 또는 `deferReply()`를 호출하지 않으면 인터랙션이 실패한다.

## Embed 메시지 (EmbedBuilder)

### 기본 Embed

```javascript
const { EmbedBuilder } = require('discord.js');

const embed = new EmbedBuilder()
  .setColor(0x5865F2)                          // 왼쪽 라인 색상
  .setTitle('이슈 #42: 로그인 버그 수정')        // 제목
  .setURL('https://linear.app/team/issue/42')  // 제목 링크
  .setAuthor({
    name: '김개발',
    iconURL: 'https://example.com/avatar.png',
  })
  .setDescription('로그인 시 500 에러가 발생하는 문제를 수정했습니다.')
  .setThumbnail('https://example.com/thumb.png')
  .addFields(
    { name: '상태', value: '✅ 완료', inline: true },
    { name: '우선순위', value: '🔴 긴급', inline: true },
    { name: '담당자', value: '<@123456789>', inline: true },
    { name: '\u200B', value: '\u200B' },       // 빈 줄 구분
    { name: '변경 사항', value: '`auth.js` 파일의 토큰 검증 로직 수정' },
  )
  .setImage('https://example.com/screenshot.png')
  .setTimestamp()
  .setFooter({
    text: 'Linear Bot',
    iconURL: 'https://example.com/linear-icon.png',
  });

await interaction.reply({ embeds: [embed] });
```

### Embed 제한

| 항목 | 제한 |
|------|------|
| Title | 256자 |
| Description | 4,096자 |
| Fields | 최대 25개 |
| Field Name | 256자 |
| Field Value | 1,024자 |
| Footer Text | 2,048자 |
| Author Name | 256자 |
| 전체 Embed | 6,000자 (모든 텍스트 합계) |
| 메시지당 Embed | 최대 10개 |

### 여러 Embed 전송

```javascript
const embed1 = new EmbedBuilder().setTitle('첫 번째').setColor(0xFF0000);
const embed2 = new EmbedBuilder().setTitle('두 번째').setColor(0x00FF00);

await interaction.reply({ embeds: [embed1, embed2] });
```

## 실전 예제: 팀 정보 커맨드

```javascript
const { SlashCommandBuilder, EmbedBuilder } = require('discord.js');

// 커맨드 정의
const statsCommand = new SlashCommandBuilder()
  .setName('stats')
  .setDescription('팀 통계를 확인합니다')
  .addStringOption(option =>
    option
      .setName('period')
      .setDescription('조회 기간')
      .setRequired(false)
      .addChoices(
        { name: '오늘', value: 'today' },
        { name: '이번 주', value: 'week' },
        { name: '이번 달', value: 'month' },
      )
  );

// 인터랙션 처리
if (interaction.commandName === 'stats') {
  await interaction.deferReply(); // 데이터 조회에 시간이 걸릴 수 있음

  const period = interaction.options.getString('period') || 'week';

  // 실제로는 API 호출 등으로 데이터를 가져옴
  const stats = {
    issues_created: 15,
    issues_closed: 12,
    prs_merged: 8,
    deployments: 3,
  };

  const periodLabel = { today: '오늘', week: '이번 주', month: '이번 달' };

  const embed = new EmbedBuilder()
    .setTitle(`📊 팀 통계 — ${periodLabel[period]}`)
    .setColor(0x5865F2)
    .addFields(
      { name: '생성된 이슈', value: `${stats.issues_created}개`, inline: true },
      { name: '완료된 이슈', value: `${stats.issues_closed}개`, inline: true },
      { name: '머지된 PR', value: `${stats.prs_merged}개`, inline: true },
      { name: '배포 횟수', value: `${stats.deployments}회`, inline: true },
    )
    .setTimestamp()
    .setFooter({ text: `조회 기간: ${periodLabel[period]}` });

  await interaction.editReply({ embeds: [embed] });
}
```

## 체크포인트

- [ ] SlashCommandBuilder로 커맨드를 정의할 수 있는가
- [ ] 다양한 옵션 타입(String, Integer, User, Channel 등)을 추가할 수 있는가
- [ ] Subcommands와 Subcommand Groups를 구현할 수 있는가
- [ ] 길드 커맨드와 글로벌 커맨드의 차이를 이해하는가
- [ ] reply, deferReply, editReply, followUp을 적절히 사용할 수 있는가
- [ ] ephemeral 응답을 구현할 수 있는가
- [ ] EmbedBuilder로 풍부한 메시지를 만들 수 있는가
- [ ] 커맨드 등록 스크립트를 독립 실행할 수 있는가

## 흔한 실수 & 해결법

| 실수 | 해결법 |
|------|--------|
| "Unknown interaction" 에러 | 3초 이내에 reply 또는 deferReply 호출 필요 |
| 커맨드가 목록에 안 보임 | 등록 코드 확인. 글로벌은 최대 1시간 대기, 길드는 즉시 |
| "Already replied" 에러 | reply()를 두 번 호출함. 추가 메시지는 followUp() 사용 |
| 커맨드 이름에 대문자 사용 | 소문자만 허용. `myCommand` → `my-command` |
| 옵션 값이 null | `setRequired(true)` 미설정. 선택 옵션은 null 체크 필요 |
| Embed가 안 보임 | Embed Links 권한 필요. 또는 전체 텍스트가 6,000자 초과 |
| Subcommand 처리가 안 됨 | `getSubcommand()`로 분기. if-else 확인 |
| 이전 커맨드가 남아있음 | 등록 시 `body: []`로 초기화 후 재등록 |

## 더 알아보기

- [discord.js Guide - Slash Commands](https://discordjs.guide/creating-your-bot/slash-commands.html)
- [discord.js Guide - Response Methods](https://discordjs.guide/slash-commands/response-methods.html)
- [Discord API - Application Commands](https://discord.com/developers/docs/interactions/application-commands)
- 다음: [05-api-and-webhooks.md](./05-api-and-webhooks.md)
