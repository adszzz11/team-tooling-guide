---
title: "서버 구조"
category: engineering
created: 2026-03-05
updated: 2026-03-05
author: "얼추마당"
status: draft
---

# 01. 서버 구조

## 핵심 개념

### Server (Guild)

Discord의 최상위 단위. 하나의 독립된 커뮤니케이션 공간이다.

```
Server (Guild)
├── 서버 설정
│   ├── 서버 이름, 아이콘, 배너
│   ├── Verification Level (없음 ~ 최고)
│   ├── Content Filter (자동 스캔)
│   └── Community 기능 (Forum, Discovery, Welcome)
├── 카테고리 (Categories)
│   └── 채널 (Channels)
├── 역할 (Roles)
├── 이모지 & 스티커
├── 통합 (Integrations, Webhooks, Bots)
└── 서버 부스트 (레벨 1~3)
```

**서버 생성 시 설정 항목**:
- **Verification Level**: 멤버가 메시지를 보내기 전 요구되는 인증 수준
  - 없음 → 이메일 인증 → 가입 5분 경과 → 서버 참여 10분 경과 → 전화번호 인증
- **Explicit Content Filter**: 미디어 콘텐츠 자동 스캔
- **Default Notification**: 모든 메시지 vs 멘션만

### 카테고리 (Categories)

채널을 그룹화하는 폴더 역할. 최대 50개 카테고리를 만들 수 있다.

**원칙**: 카테고리당 **4~5개 채널**이 적정. 너무 많으면 찾기 어렵고, 너무 적으면 카테고리 의미가 없다.

```
📁 카테고리 A (접힘 가능)
  ├── #채널-1
  ├── #채널-2
  ├── #채널-3
  └── #채널-4

📁 카테고리 B
  ├── #채널-5
  └── 🔊 음성-채널-1
```

**카테고리 권한 상속**:
- 카테고리에 설정한 권한은 하위 채널에 자동 적용
- 채널별로 **동기화 해제** 후 개별 권한 설정 가능
- 새 채널 생성 시 카테고리 권한을 자동 상속

### 채널 타입별 용도

#### Text Channel (`#`)

가장 기본적인 채널. 텍스트, 이미지, 파일을 공유한다.

```
서버 설정 > 채널 생성 > Text Channel
├── 이름: kebab-case 권장 (예: dev-general)
├── 주제 (Topic): 채널 설명 (상단에 표시)
├── Slowmode: 메시지 전송 간격 제한 (0초~6시간)
├── NSFW: 연령 제한 콘텐츠 여부
└── Default Thread Auto-Archive: 스레드 자동 아카이브 기간
```

#### Voice Channel (`🔊`)

음성/비디오 통화 채널. 화면 공유와 Go Live를 지원한다.

```
서버 설정 > 채널 생성 > Voice Channel
├── 이름: 용도 명시 (예: pair-programming)
├── Bitrate: 음질 (8kbps~384kbps, 부스트 레벨에 따라)
├── User Limit: 최대 인원 (0=무제한, 최대 99)
├── Video Quality: 자동/720p
└── Region Override: 서버 위치 (자동 권장)
```

**활용**: 상시 열어두는 "라운지" 채널, 페어 프로그래밍 전용 채널

#### Forum Channel (`💬`)

구조화된 토론 채널. 각 게시물이 독립 스레드로 운영된다.

```
서버 설정 > 채널 생성 > Forum Channel
├── 이름: tech-discussion, bug-reports 등
├── Guidelines: 게시 규칙 (첫 화면에 표시)
├── Tags: 분류 태그 (최대 20개)
│   ├── "bug" 🔴
│   ├── "feature-request" 🟢
│   ├── "question" 🟡
│   └── "resolved" ✅
├── Default Reaction: 기본 리액션 이모지
├── Sort Order: 최근 활동 / 생성일
└── Require Tag: 태그 필수 여부
```

> **주의**: Forum 채널은 **Community 기능**이 활성화된 서버에서만 생성 가능하다.
> 서버 설정 > Enable Community 에서 활성화.

#### Announcement Channel (`📢`)

공지를 발행하고, 다른 서버에서 **Follow**하여 받아볼 수 있는 채널.

```
서버 설정 > 채널 생성 > Announcement Channel
├── 다른 서버에서 "Follow" 가능
├── Published 메시지만 전파
└── Community 서버에서만 생성 가능
```

**사용 예**: 릴리즈 노트, 서비스 공지, 주간 업데이트

#### Stage Channel (`🎙️`)

발표자와 청중이 구분되는 오디오 채널.

```
서버 설정 > 채널 생성 > Stage Channel
├── Speaker: 발표 권한
├── Audience: 청취만 가능
├── Hand Raise: 청중이 발언 요청
└── Topic: 현재 세션 주제
```

**사용 예**: 기술 발표, AMA(Ask Me Anything), 팀 올핸즈 미팅

### 포럼 채널 심화

포럼 채널은 기술 토론, 버그 리포트, Q&A 운영에 매우 효과적이다.

**Community 서버 활성화 방법**:
1. 서버 설정 > Enable Community
2. 규칙 채널 (#rules) 지정
3. 커뮤니티 업데이트 채널 지정
4. 안전 설정 확인 후 활성화

**포럼 채널 베스트 프랙티스**:
- 태그는 **10개 이하**로 유지 (너무 많으면 혼란)
- `Require Tag`를 활성화하여 분류 강제
- Guidelines에 게시 규칙과 예시를 명확히 작성
- 해결된 글에는 `resolved` 태그 추가 규칙 수립

### 스레드 활용

스레드는 메인 채널의 대화 흐름을 방해하지 않으면서 세부 토론을 진행하는 방법이다.

**스레드 생성**:
- 메시지 우클릭 > "Create Thread" 또는 메시지 위 아이콘
- 채널 상단 `+` 버튼으로 새 스레드 생성

**자동 아카이브 설정**:

| 기간 | 요구사항 |
|------|---------|
| 1시간 | 기본 |
| 24시간 | 기본 |
| 3일 | 기본 |
| 7일 | Boost Level 1+ |

**모더레이션**:
- 스레드 잠금 (Lock): 새 메시지 차단, 기존 메시지는 보존
- 스레드 아카이브: 비활성화 (다시 메시지 보내면 재활성화)
- 스레드 삭제: 완전 삭제 (복구 불가)

## 개발 팀을 위한 채널 구조 예시

```
📁 GENERAL (일반)
  ├── #공지           ← Announcement 채널, 중요 공지만
  ├── #자유-채팅       ← 일상 대화, 잡담
  ├── #소개           ← 새 멤버 자기소개
  └── #유용한-링크     ← 기사, 도구, 자료 공유

📁 ENGINEERING (개발)
  ├── #개발-일반       ← 개발 관련 일반 대화
  ├── #코드-리뷰       ← PR 리뷰 요청 및 토론
  ├── #버그-리포트     ← Forum 채널, 버그 추적
  ├── #기술-토론       ← Forum 채널, 아키텍처/기술 토론
  └── 🔊 페어-프로그래밍 ← 음성 + 화면 공유

📁 PROJECT (프로젝트)
  ├── #프로젝트-a      ← 프로젝트별 채널
  ├── #프로젝트-b
  └── #스탠드업        ← 일일 스탠드업 기록

📁 INTEGRATIONS (알림)
  ├── #github-alerts   ← GitHub Webhook 알림
  ├── #linear-updates  ← Linear 연동 알림
  └── #deploy-alerts   ← 배포 알림

📁 RESOURCES (자료)
  ├── #문서           ← 중요 문서 링크 모음
  ├── #회의록         ← 미팅 노트
  └── #온보딩         ← 신규 멤버 가이드

📁 VOICE (음성)
  ├── 🔊 일반-회의     ← 팀 미팅
  ├── 🔊 포커스-룸     ← 집중 작업 (음소거)
  └── 🎙️ 발표         ← Stage 채널, 기술 세미나
```

## 체크포인트

- [ ] 테스트 서버를 생성하고 Developer Mode를 활성화했는가
- [ ] 카테고리를 만들고 4~5개의 채널을 구성했는가
- [ ] Text, Voice, Forum 채널을 각각 생성해 보았는가
- [ ] Community 기능을 활성화하고 Forum 채널을 만들었는가
- [ ] 포럼 채널에 태그를 설정하고 테스트 게시물을 작성했는가
- [ ] 스레드를 생성하고 자동 아카이브 설정을 확인했는가
- [ ] 개발 팀 구조를 참고하여 나만의 채널 레이아웃을 설계했는가

## 흔한 실수 & 해결법

| 실수 | 해결법 |
|------|--------|
| 채널을 너무 많이 만듦 (20개+) | 카테고리당 4~5개로 제한. 비활성 채널은 아카이브 |
| 카테고리 없이 채널을 나열 | 반드시 카테고리로 그룹화. 가독성이 핵심 |
| Forum 채널이 생성 안 됨 | Community 기능 활성화 필요 (서버 설정 > Enable Community) |
| 채널 이름에 공백 사용 | Discord는 자동으로 `-`로 변환. 처음부터 kebab-case 사용 |
| Announcement 채널에 일반 대화 | 공지 전용으로만 사용. 일반 대화는 Text 채널로 |
| 스레드가 사라짐 | 아카이브 된 것. 채널 상단 스레드 목록에서 확인 가능 |
| 모든 채널이 @everyone에게 보임 | 카테고리 수준에서 @everyone 뷰 권한 제어 |

## 더 알아보기

- [Discord 공식 - 서버 설정 가이드](https://support.discord.com/hc/en-us/categories/200404378)
- [Discord 공식 - Community 서버 설정](https://support.discord.com/hc/en-us/articles/360047132851)
- [Discord 공식 - Forum 채널](https://support.discord.com/hc/en-us/articles/6208479917079)
- 다음: [02-roles-and-permissions.md](./02-roles-and-permissions.md)
