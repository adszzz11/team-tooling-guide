---
title: "Discord 개요"
category: engineering
created: 2026-03-05
updated: 2026-03-05
author: "얼추마당"
status: draft
---

# Discord 개요

## Discord란?

Discord는 2015년 게이밍 커뮤니티용으로 시작하여, 현재는 개발 팀, 오픈소스 프로젝트, 교육, 비즈니스까지 폭넓게 사용되는 실시간 커뮤니케이션 플랫폼이다. Server(Guild) 단위로 텍스트, 음성, 비디오 채널을 구성하고, Role 기반 권한 시스템으로 접근을 제어한다.

## 핵심 개념

### Server (Guild)

Discord의 최상위 조직 단위. API에서는 **Guild**라고 부른다.

```
Server (Guild)
├── 서버 설정 (서버 이름, 아이콘, 배너)
├── 멤버 목록
├── 역할 (Roles)
├── 카테고리 (Categories)
│   └── 채널 (Channels)
├── 이모지 & 스티커
└── 통합 (Integrations)
```

- 하나의 서버에 최대 500,000명 멤버 수용
- 서버 부스트 레벨(1~3)에 따라 기능 확장
- Community 서버 활성화 시 추가 기능 (Welcome Screen, Discovery, Forum 채널)

### Categories

채널을 논리적으로 묶는 폴더. 카테고리 단위로 권한을 설정하면 하위 채널에 자동 상속된다.

```
📁 GENERAL
  ├── #공지
  ├── #자유-채팅
  └── #소개
📁 ENGINEERING
  ├── #개발-일반
  ├── #코드-리뷰
  └── 🔊 페어-프로그래밍
```

### Channels

| 채널 타입 | 아이콘 | 용도 | 특징 |
|-----------|--------|------|------|
| **Text** | `#` | 텍스트 대화, 파일 공유 | 기본 채널, 마크다운 지원 |
| **Voice** | `🔊` | 음성/비디오 통화 | 화면 공유, Go Live 지원 |
| **Forum** | `💬` | 구조화된 토론 | 태그, 정렬, 아카이브 기능 |
| **Announcement** | `📢` | 공지 발행 | 다른 서버에서 Follow 가능 |
| **Stage** | `🎙️` | 발표, 패널 토론 | 발표자/청중 구분, 손들기 |

### Threads

채널 내 하위 대화. 메시지에서 분기하여 주제별 토론을 진행한다.

- **공개 스레드**: 채널 멤버 모두 접근 가능
- **비공개 스레드**: 초대된 멤버만 접근 (Boost Level 2+)
- **자동 아카이브**: 1시간 / 24시간 / 3일 / 7일 후 자동 비활성화
- 포럼 채널의 각 게시물은 사실상 스레드로 작동

### Roles & Permissions 계층 구조

```
서버 소유자 (Owner)
  └── Administrator 역할
      └── 상위 역할 (Manage Server, Manage Channels...)
          └── 중간 역할 (Manage Messages, Kick Members...)
              └── 하위 역할 (Send Messages, View Channels...)
                  └── @everyone (기본 역할)
```

**권한 우선순위**:
1. 서버 소유자 → 모든 권한 보유 (오버라이드 불가)
2. Administrator 권한 → 모든 권한 부여 (위험!)
3. 역할 권한 → 여러 역할의 합집합(OR) 적용
4. 채널 오버라이드 → 특정 채널에서 역할/멤버별 허용/거부
5. 명시적 거부(Deny) → 허용보다 우선

### Gateway Intents

봇이 수신할 이벤트를 필터링하는 시스템. 불필요한 이벤트를 차단하여 성능을 최적화한다.

| 구분 | Intent 이름 | 설명 | 요구사항 |
|------|-------------|------|----------|
| **Standard** | `Guilds` | 서버, 채널, 역할 이벤트 | 기본 활성화 |
| **Standard** | `GuildMessages` | 메시지 생성/수정/삭제 | 기본 활성화 |
| **Standard** | `DirectMessages` | DM 이벤트 | 기본 활성화 |
| **Privileged** | `GuildMembers` | 멤버 입장/퇴장/업데이트 | Developer Portal에서 활성화 필요 |
| **Privileged** | `GuildPresences` | 온라인 상태 변경 | Developer Portal에서 활성화 필요 |
| **Privileged** | `MessageContent` | 메시지 본문 읽기 | Developer Portal에서 활성화 필요 |

> **주의**: Privileged Intent는 봇이 100개 이상 서버에 참여하면 Discord 승인이 필요하다.

### Bot vs User Account

| 구분 | Bot Account | User Account |
|------|-------------|--------------|
| 생성 방법 | Developer Portal에서 앱 생성 | 일반 회원가입 |
| 인증 | Bot Token | 이메일/비밀번호 (자동화 금지) |
| API 접근 | Bot 전용 엔드포인트 사용 | User 자동화는 ToS 위반 |
| Rate Limit | Bot 전용 제한 (더 관대) | 일반 유저 제한 |
| 서버 참여 | OAuth2 URL로 초대 | 초대 링크 클릭 |

> **중요**: User Account로 자동화 (Self-Bot)하는 것은 Discord Terms of Service 위반이다.

### Application Commands (Slash Commands)

`/` 로 시작하는 봇 명령어. Discord UI에 네이티브로 통합되어 자동완성, 옵션 검증, 권한 제어를 지원한다.

```
/ping                              → 단순 명령
/issue create title:"버그 수정"     → 옵션 포함
/team stats period:weekly           → 서브커맨드
```

- **글로벌 커맨드**: 모든 서버에 등록 (전파에 최대 1시간)
- **길드 커맨드**: 특정 서버에만 등록 (즉시 반영, 개발용 추천)

## 장단점

| 장점 | 단점 |
|------|------|
| 무료로 대부분 기능 사용 가능 | 비즈니스 전용 기능 부족 (감사 로그 제한) |
| 우수한 음성/비디오 품질 | 메시지 검색이 Slack 대비 약함 |
| 풍부한 봇 생태계 | 스레딩이 Slack 대비 제한적 |
| 강력한 역할/권한 시스템 | 외부 서비스 통합이 Slack 대비 적음 |
| Forum 채널로 구조화된 토론 | 기업 SSO/SCIM 미지원 (Nitro 제외) |
| 풍부한 API 및 개발자 도구 | UI가 게이밍 지향적 (비즈니스 인상 약함) |
| 무료 화면 공유 & Go Live | 파일 업로드 제한 (무료 25MB) |

## 주요 사용 사례

### 개발 팀
- 일일 스탠드업 및 팀 커뮤니케이션
- 코드 리뷰 알림 (GitHub Webhook 연동)
- 이슈 트래킹 알림 (Linear 연동)
- 페어 프로그래밍 (음성 + 화면 공유)
- 포럼 채널로 기술 토론 아카이브

### 오픈소스 커뮤니티
- 기여자 온보딩 및 Q&A
- 릴리즈 알림 (Announcement 채널)
- 버그 리포트 (Forum 채널)
- 기여자 역할 자동 부여 (봇)

### 게이밍
- 실시간 음성 채팅
- 게임별 채널 구성
- 이벤트 스케줄링
- 커뮤니티 모더레이션

## Discord가 적합한 경우 vs Slack이 적합한 경우

| 기준 | Discord 선택 | Slack 선택 |
|------|-------------|-----------|
| **팀 규모** | 소규모~중규모 팀, 커뮤니티 | 중규모~대규모 기업 |
| **음성/비디오** | 상시 음성 채팅 필요 | 가끔 허들 사용 |
| **비용** | 무료 우선, 예산 제한 | 기업 예산 확보 가능 |
| **스레딩** | 단순 대화 위주 | 깊은 스레드 토론 필요 |
| **통합** | 봇 직접 개발 의향 | Slack App Directory 활용 |
| **보안** | 기본 보안으로 충분 | SSO, SCIM, 감사 로그 필수 |
| **분위기** | 캐주얼, 개발자 문화 | 포멀, 기업 문화 |
| **커뮤니티** | 외부 커뮤니티 운영 병행 | 내부 팀 전용 |

## 다음 단계

- [02-ecosystem.md](./02-ecosystem.md) — Discord 생태계와 관련 기술 스택
- [04-learning/01-server-structure.md](./04-learning/01-server-structure.md) — 서버 구조 실습
