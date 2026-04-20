---
title: "역할과 권한"
category: engineering
created: 2026-03-05
updated: 2026-03-05
author: "얼추마당"
status: draft
---

# 02. 역할과 권한 (Roles & Permissions)

## 핵심 개념

### 역할 계층 구조

Discord의 역할은 **위에서 아래로** 계층을 이룬다. 상위 역할이 하위 역할보다 우선하며, 상위 역할의 멤버만 하위 역할을 관리할 수 있다.

```
┌─────────────────────────────┐
│  서버 소유자 (Owner)          │ ← 절대 권한, 양도만 가능
├─────────────────────────────┤
│  🔴 Admin                   │ ← Administrator 권한
├─────────────────────────────┤
│  🟠 Moderator               │ ← 관리 권한 (Manage Messages 등)
├─────────────────────────────┤
│  🟡 Senior Developer        │ ← 확장 접근
├─────────────────────────────┤
│  🟢 Developer               │ ← 기본 개발자 접근
├─────────────────────────────┤
│  🔵 Guest                   │ ← 제한된 접근
├─────────────────────────────┤
│  ⚪ @everyone (기본)         │ ← 모든 멤버의 기본 역할
└─────────────────────────────┘
```

**핵심 규칙**:
- 멤버는 **여러 역할**을 동시에 가질 수 있다
- 여러 역할의 권한은 **합집합(OR)**으로 적용된다
- 단, 채널 레벨에서 **명시적 거부(Deny)**는 허용보다 우선한다
- 역할 순서(높낮이)는 서버 설정 > Roles에서 드래그로 변경

### 핵심 권한 (Permissions)

#### 위험 권한 (신중하게 부여)

| 권한 | 비트 | 설명 | 위험도 |
|------|------|------|--------|
| **Administrator** | `0x8` | 모든 권한 부여, 채널 오버라이드 무시 | 매우 높음 |
| **Manage Server** | `0x20` | 서버 이름, 아이콘, 설정 변경 | 높음 |
| **Manage Roles** | `0x10000000` | 자신보다 낮은 역할 생성/수정/삭제 | 높음 |
| **Manage Channels** | `0x10` | 채널 생성/수정/삭제 | 높음 |
| **Ban Members** | `0x4` | 멤버 영구 차단 | 높음 |
| **Kick Members** | `0x2` | 멤버 추방 (재참여 가능) | 중간 |
| **Manage Webhooks** | `0x20000000` | Webhook 생성/관리 | 중간 |

#### 일반 관리 권한

| 권한 | 설명 |
|------|------|
| **Manage Messages** | 다른 멤버의 메시지 삭제, 핀 관리 |
| **Manage Threads** | 스레드 수정/삭제/아카이브 |
| **Manage Events** | 서버 이벤트 생성/수정 |
| **Mute Members** | 음성 채널에서 강제 음소거 |
| **Deafen Members** | 음성 채널에서 강제 청각 차단 |
| **Move Members** | 음성 채널 간 멤버 이동 |
| **Moderate Members** | 타임아웃(임시 제한) 부여 |

#### 기본 권한

| 권한 | 설명 |
|------|------|
| **View Channels** | 채널 목록에서 보기 |
| **Send Messages** | 텍스트 메시지 전송 |
| **Send Messages in Threads** | 스레드에 메시지 전송 |
| **Create Public Threads** | 공개 스레드 생성 |
| **Create Private Threads** | 비공개 스레드 생성 |
| **Embed Links** | URL 미리보기 표시 |
| **Attach Files** | 파일 첨부 |
| **Add Reactions** | 리액션 이모지 추가 |
| **Use External Emojis** | 다른 서버 이모지 사용 |
| **Read Message History** | 과거 메시지 조회 |
| **Connect** | 음성 채널 접속 |
| **Speak** | 음성 채널에서 말하기 |
| **Use Voice Activity** | 음성 감지 (Push-to-Talk 대신) |

### 채널 레벨 권한 오버라이드

서버 역할 권한과 별개로, **각 채널에서** 역할/멤버별 권한을 재설정할 수 있다.

```
채널 설정 > Permissions > 역할 또는 멤버 추가

┌─────────────┬────────────────────────────┐
│  설정 상태   │  의미                       │
├─────────────┼────────────────────────────┤
│  ✅ 허용     │  이 채널에서 해당 권한 부여   │
│  ❌ 거부     │  이 채널에서 해당 권한 차단   │
│  ⬜ 상속     │  서버 역할 설정을 따름        │
└─────────────┴────────────────────────────┘
```

**권한 결산 순서**:
1. 서버 소유자 → 모든 권한 (항상)
2. Administrator 역할 → 모든 권한 (채널 오버라이드 무시)
3. `@everyone` 채널 오버라이드 확인
4. 역할별 채널 오버라이드 확인 (합집합)
5. 멤버 개별 채널 오버라이드 확인
6. **명시적 거부(❌)는 허용(✅)보다 우선**

### 카테고리 동기화/비동기화

카테고리의 권한 설정은 하위 채널에 상속된다.

```
📁 ENGINEERING (카테고리)
  ├── #개발-일반      → 카테고리 권한 동기화 ✅
  ├── #코드-리뷰      → 카테고리 권한 동기화 ✅
  └── #비밀-채널      → 동기화 해제 ❌ (개별 설정)
```

- **동기화 상태**: 채널 권한이 카테고리와 동일. 카테고리 변경 시 자동 반영
- **비동기화 상태**: 채널 고유 권한. 카테고리 변경 영향 없음
- 채널을 다른 카테고리로 이동하면 **자동 동기화** 여부를 묻는 팝업 표시

## 서버 보안 및 모더레이션

### Verification Level

| 레벨 | 조건 | 추천 상황 |
|------|------|----------|
| None | 없음 | 테스트 서버 |
| Low | 이메일 인증 | 소규모 팀 |
| Medium | 가입 5분 경과 | 일반 커뮤니티 |
| High | 서버 참여 10분 경과 | 대규모 커뮤니티 |
| Highest | 전화번호 인증 | 보안 중요 서버 |

### AutoMod 설정

Discord 내장 자동 모더레이션 기능 (봇 불필요):

```
서버 설정 > Safety Setup > AutoMod

규칙 타입:
├── Block Custom Words: 금칙어 필터
├── Block Spam Content: 스팸 자동 감지
├── Block Mention Spam: 과도한 멘션 차단
└── Block Commonly Flagged Words: 비속어 자동 감지

액션:
├── Block Message: 메시지 차단
├── Send Alert: 모더레이션 채널에 알림
├── Timeout Member: 일시적 제한 (60초~1주)
└── Custom Message: 차단 시 안내 메시지
```

### 2FA 요구

서버 설정에서 관리 권한 행사 시 **2FA(이중 인증)**를 요구할 수 있다:

- 서버 설정 > Safety Setup > Require 2FA
- Manage Server, Manage Roles 등의 권한 행사 시 2FA 필수
- 서버 소유자가 설정

## 개발 팀을 위한 역할 설계 예시

### 역할 구조

```
🔴 Admin          — 서버 관리자 (1~2명)
  └── Administrator 권한

🟠 Tech Lead      — 기술 리더
  └── Manage Messages, Manage Threads, Manage Channels

🟡 Developer      — 개발자
  └── Send Messages, Create Threads, Attach Files,
      Connect, Speak, Stream

🟢 Designer       — 디자이너
  └── Developer와 유사, #design 채널 추가 접근

🔵 PM             — 프로젝트 매니저
  └── Developer와 유사, #project 채널 관리 권한

🟣 Bot            — 봇 전용 역할
  └── 필요한 최소 권한만 부여

⚪ Guest          — 게스트/외부 인원
  └── 제한된 채널만 View & Send Messages

⚫ @everyone      — 기본 (최소 권한)
  └── View Channels: 공개 채널만
      Send Messages: ❌ (역할 부여 후 가능하게 설정)
```

### 채널별 권한 오버라이드 예시

```
#공지 채널:
  @everyone    → 읽기 ✅, 쓰기 ❌
  Admin        → 읽기 ✅, 쓰기 ✅

#개발-일반:
  @everyone    → ❌ (숨김)
  Developer    → 읽기 ✅, 쓰기 ✅
  Designer     → 읽기 ✅, 쓰기 ✅
  Guest        → ❌ (숨김)

#linear-updates (봇 알림):
  @everyone    → ❌ (숨김)
  Developer    → 읽기 ✅, 쓰기 ❌
  Bot          → 읽기 ✅, 쓰기 ✅

#비밀-회의:
  @everyone    → ❌ (숨김)
  Admin        → ✅
  Tech Lead    → ✅
```

### 봇 역할 권한 설계

봇에게는 **최소 권한 원칙(Principle of Least Privilege)**을 적용한다:

| 봇 기능 | 필요 권한 |
|---------|----------|
| 메시지 전송 | Send Messages, Embed Links |
| 알림 봇 | Send Messages, Embed Links, Mention Everyone |
| 모더레이션 봇 | Manage Messages, Kick/Ban Members, Moderate Members |
| 역할 관리 봇 | Manage Roles (봇 역할보다 낮은 역할만) |
| 음성 봇 | Connect, Speak |
| 전체 관리 봇 | Administrator (가능하면 피하기) |

## 체크포인트

- [ ] @everyone의 기본 권한을 최소화했는가 (Send Messages 제거 등)
- [ ] 역할 계층을 적절하게 설계했는가 (높은 순서대로 정렬)
- [ ] 관리 권한(Administrator)을 최소 인원에게만 부여했는가
- [ ] 채널별 권한 오버라이드를 테스트했는가
- [ ] 카테고리 동기화/비동기화를 이해하고 적용했는가
- [ ] 봇 전용 역할을 만들고 최소 권한만 부여했는가
- [ ] AutoMod 규칙을 설정했는가
- [ ] 2FA 요구를 활성화했는가 (보안 중요 서버)

## 흔한 실수 & 해결법

| 실수 | 해결법 |
|------|--------|
| Administrator 권한을 여러 명에게 부여 | 최소 1~2명만. 나머지는 필요한 개별 권한만 부여 |
| @everyone에 과도한 권한 | @everyone은 최소 권한, 역할 부여로 점진적 확장 |
| 역할 순서를 고려하지 않음 | 서버 설정 > Roles에서 드래그로 올바른 순서 배치 |
| 채널 오버라이드에서 ❌거부를 남용 | ⬜상속을 기본으로, ❌거부는 정말 필요할 때만 |
| 봇 역할이 관리 역할보다 높음 | 봇 역할은 관리 역할 아래에 배치 |
| 멤버가 채널을 볼 수 없다고 신고 | View Channels 권한 확인, 역할 보유 여부 확인 |
| 역할 색상이 안 보임 | 가장 높은 역할의 색상이 표시됨. 역할 순서 확인 |
| Manage Roles로 상위 역할 변경 시도 | 자신보다 낮은 역할만 관리 가능 (Discord 보안 제한) |

## 더 알아보기

- [Discord 공식 - Roles & Permissions FAQ](https://support.discord.com/hc/en-us/articles/206029707)
- [Discord 공식 - Channel Permissions](https://support.discord.com/hc/en-us/articles/206143877)
- [Permissions Calculator](https://discordapi.com/permissions.html)
- 다음: [03-bot-development-basics.md](./03-bot-development-basics.md)
