---
title: "팀 운영"
category: engineering
created: 2026-03-05
updated: 2026-03-05
author: "얼추마당"
status: draft
---

# 08. 팀 운영 (Team Operations)

## 핵심 개념

Discord를 개발 팀의 커뮤니케이션 허브로 활용하기 위한 운영 가이드. 채널 구조, 일일 루틴, 알림 관리, 모더레이션 정책을 체계적으로 설계하면 팀 생산성과 만족도를 동시에 높일 수 있다.

## 채널 구조 템플릿

### 개발 팀 채널 구조 (추천)

```
📁 GENERAL
  ├── 📢 #공지                  ← Announcement, 중요 공지만 (쓰기: Admin만)
  ├── #자유-채팅               ← 일상, 잡담, 팀 빌딩
  ├── #소개                    ← 새 멤버 자기소개
  └── #유용한-링크              ← 아티클, 도구, 자료 공유

📁 ENGINEERING
  ├── #개발-일반               ← 개발 관련 일반 대화
  ├── #코드-리뷰               ← PR 리뷰 요청/토론
  ├── 💬 #기술-토론             ← Forum 채널, 아키텍처/기술 의사결정
  ├── 💬 #버그-리포트           ← Forum 채널, 버그 추적
  └── #til                    ← Today I Learned, 일일 학습 공유

📁 PROJECT
  ├── #프로젝트-alpha          ← 프로젝트별 채널 (필요 시 생성/아카이브)
  ├── #프로젝트-beta
  ├── #스탠드업                ← 비동기 스탠드업
  └── #회고                    ← 스프린트 회고

📁 INTEGRATIONS
  ├── #github-alerts           ← GitHub PR/Issue/Push 알림
  ├── #linear-updates          ← Linear 이슈 상태 변경 알림
  ├── #deploy-alerts           ← CI/CD 배포 알림
  └── #error-alerts            ← 에러 모니터링 (Sentry 등)

📁 RESOURCES
  ├── #문서                    ← 중요 문서 링크 핀
  ├── #회의록                  ← 미팅 노트 아카이브
  ├── #온보딩                  ← 신규 멤버 가이드 (읽기 전용)
  └── #도구-셋업               ← 개발 환경 설정 가이드

📁 VOICE
  ├── 🔊 일반-회의             ← 팀 미팅, 스크럼
  ├── 🔊 페어-프로그래밍        ← 화면 공유 + 음성
  ├── 🔊 포커스-룸             ← 집중 작업 (모두 음소거)
  └── 🎙️ 발표                 ← Stage 채널, 기술 세미나
```

### 채널 운영 원칙

| 원칙 | 설명 |
|------|------|
| **카테고리당 4~5개** | 너무 많으면 찾기 어렵고, 너무 적으면 의미 없음 |
| **목적이 명확한 채널** | 채널 이름과 Topic으로 용도를 명시 |
| **Slowmode 활용** | #공지는 6시간, #자유-채팅은 0초 |
| **비활성 채널 정리** | 2주 이상 비활성 → 아카이브 또는 삭제 |
| **알림 채널 분리** | 봇 알림은 별도 카테고리 (INTEGRATIONS) |
| **읽기 전용 채널** | #공지, #온보딩은 일반 멤버 쓰기 권한 제거 |

## 스탠드업 운영

### 비동기 스탠드업

시간대가 다르거나 유연 근무인 팀에 적합하다.

**#스탠드업 채널 운영법**:

```
매일 오전, 각 멤버가 다음 형식으로 작성:

📅 2026-03-05 (수) — 김개발

✅ 어제 한 일:
- PR #42 코드 리뷰 완료
- 로그인 API 버그 수정 (ENG-38)

📋 오늘 할 일:
- 결제 모듈 설계 문서 작성
- 디자인 리뷰 미팅 참석

🚧 블로커:
- 없음

💬 공유:
- 새 ESLint 룰 적용 PR 올렸으니 확인 부탁!
```

**자동화 아이디어**:
- 매일 오전 9시 봇이 스탠드업 리마인더 전송
- 스레드로 각 날짜 스탠드업 아카이브
- 미작성자에게 DM 리마인더

### 봇으로 스탠드업 자동화

```javascript
const cron = require('node-cron');

// 매일 오전 9시 (한국 시간)
cron.schedule('0 9 * * 1-5', async () => {
  const channel = client.channels.cache.get(STANDUP_CHANNEL_ID);
  const today = new Date().toLocaleDateString('ko-KR', {
    year: 'numeric',
    month: '2-digit',
    day: '2-digit',
    weekday: 'short',
  });

  const thread = await channel.threads.create({
    name: `📅 스탠드업 — ${today}`,
    autoArchiveDuration: 1440, // 24시간
  });

  await thread.send(
    '좋은 아침입니다! 오늘의 스탠드업을 작성해주세요.\n\n' +
    '**형식:**\n' +
    '✅ 어제 한 일:\n' +
    '📋 오늘 할 일:\n' +
    '🚧 블로커:\n' +
    '💬 공유:'
  );
}, { timezone: 'Asia/Seoul' });
```

## 페어 프로그래밍 (화면 공유)

Discord의 음성 채널 + 화면 공유는 실시간 페어 프로그래밍에 최적화되어 있다.

### 설정

```
🔊 페어-프로그래밍 채널 설정:
├── User Limit: 2~4명 (필요 시 조정)
├── Bitrate: 96kbps 이상 (음질)
└── Video Quality: 자동
```

### 활용 팁

| 팁 | 설명 |
|----|------|
| **Go Live 사용** | 화면 공유보다 지연이 적고 품질이 좋음 |
| **코드 에디터 공유** | VS Code를 Go Live로 공유하면 코드에 집중 |
| **Push-to-Talk** | 키보드 소리 방지. 설정 > Voice > Input Mode |
| **노이즈 제거** | 설정 > Voice > Noise Suppression 활성화 |
| **포커스 룸** | 집중 작업 시 음성 채널에 접속만 (대화 없이 같이 일하는 느낌) |

## 포럼 채널로 기술 토론 아카이브

포럼 채널은 기술 의사결정, Q&A, 버그 리포트를 **구조화하고 검색 가능**하게 아카이브하는 데 효과적이다.

### 기술 토론 포럼 설정

```
💬 #기술-토론 (Forum Channel)
├── Guidelines:
│   "기술적 의사결정이나 아키텍처 관련 토론을 진행합니다.
│    제목에 주제를 명확히 작성하고, 배경/선택지/기준을 포함해주세요."
├── Tags:
│   ├── 🏗️ architecture
│   ├── 📦 dependency
│   ├── 🔧 tooling
│   ├── 📊 performance
│   ├── 🔒 security
│   ├── ✅ decided
│   └── 🔄 open
├── Require Tag: ✅
├── Default Reaction: 👍
└── Sort: 최근 활동순
```

### 버그 리포트 포럼 설정

```
💬 #버그-리포트 (Forum Channel)
├── Guidelines:
│   "버그를 리포트할 때 다음을 포함해주세요:
│    1. 재현 단계
│    2. 예상 동작
│    3. 실제 동작
│    4. 환경 (OS, 브라우저, 버전)"
├── Tags:
│   ├── 🔴 critical
│   ├── 🟡 major
│   ├── 🟢 minor
│   ├── 🔧 investigating
│   ├── ✅ resolved
│   └── ❌ wont-fix
├── Require Tag: ✅
└── Sort: 생성일순
```

## GitHub / Linear 알림 채널 운영

### 알림 채널 분리 원칙

```
📁 INTEGRATIONS
  ├── #github-alerts
  │   ├── PR 열림/닫힘/머지
  │   ├── Issue 생성/닫힘
  │   ├── Push (main 브랜치만 추천)
  │   └── Release
  │
  ├── #linear-updates
  │   ├── 이슈 상태 변경
  │   ├── 이슈 생성 (High 이상)
  │   └── 사이클 완료
  │
  ├── #deploy-alerts
  │   ├── 배포 시작/완료/실패
  │   └── 롤백 발생
  │
  └── #error-alerts
      ├── Sentry 에러 알림
      ├── 서버 다운 알림
      └── 성능 임계치 초과
```

### 알림 과다 방지

| 전략 | 설명 |
|------|------|
| **필터링** | 중요한 이벤트만 알림 (모든 Push 대신 main Push만) |
| **채널 분리** | 목적별 채널로 원하는 알림만 구독 |
| **Mute 설정** | 불필요한 채널 Mute (우클릭 > Mute Channel) |
| **알림 설정** | 서버 기본 알림을 "Mentions Only"로 변경 |
| **요약 봇** | 일일 요약을 만들어 전체 알림 대신 제공 |

## 모더레이션 정책 및 행동 강령

### 행동 강령 (Code of Conduct) 예시

```markdown
# 팀 행동 강령

## 핵심 원칙
1. 서로를 존중하고 건설적인 피드백을 제공한다
2. 기술적 의견 차이는 데이터와 근거를 기반으로 논의한다
3. 개인 공격, 차별적 발언은 절대 허용하지 않는다
4. 업무 관련 없는 민감한 주제(정치, 종교)는 자제한다

## 채널 사용 규칙
- 채널의 목적에 맞는 대화만 진행
- 긴 토론은 스레드 사용
- @everyone, @here 멘션은 정말 중요한 때만
- 파일 공유 시 민감 정보(토큰, 비밀번호) 제거

## 위반 시 절차
1차: 경고 DM
2차: 임시 Timeout (24시간)
3차: 역할 제한 (채널 접근 차단)
4차: 서버 추방
```

### AutoMod 설정 (개발 팀용)

```
서버 설정 > Safety Setup > AutoMod

1. Block Custom Words
   └── 민감 정보 패턴: "api_key=", "password=", "token=", "secret="
       액션: Block Message + Alert to #mod-logs

2. Block Spam Content
   └── 반복 메시지, 서버 초대 링크
       액션: Block Message + Alert

3. Block Mention Spam
   └── 5회 이상 멘션
       액션: Block Message + Timeout 60초
```

## 멤버 유지율 향상 팁

### 온보딩 경험

| 단계 | 액션 |
|------|------|
| **가입 직후** | 환영 메시지 (봇 자동) + 역할 부여 안내 |
| **첫 날** | #온보딩 채널 안내 (개발 환경 설정, 도구 소개) |
| **첫 주** | 1:1 음성 채팅 (팀 리더) |
| **첫 달** | 피드백 수렴 (개선점, 불편한 점) |

### 온보딩 채널 구성

```
#온보딩 (읽기 전용)

핀 메시지:
1️⃣ 팀 소개 및 조직 구조
2️⃣ 개발 환경 설정 가이드
3️⃣ Git 워크플로우 (브랜치 전략, PR 규칙)
4️⃣ 사용 도구 목록 (Linear, GitHub, Figma 등)
5️⃣ Discord 채널 가이드 (각 채널 설명)
6️⃣ 행동 강령
7️⃣ FAQ
```

### 참여도 높이기

| 전략 | 구현 방법 |
|------|----------|
| **TIL (Today I Learned)** | #til 채널에 매일 학습 내용 공유 |
| **코드 챌린지** | 주간 미니 코딩 문제 출제 |
| **기술 세미나** | Stage 채널에서 월 1회 발표 |
| **게임 나잇** | Activities로 팀 빌딩 (가끔) |
| **리액션 문화** | 좋은 공유에 적극적으로 리액션 |
| **쇼케이스** | #쇼케이스 채널에서 작업물 공유 |

### 번아웃 방지

| 전략 | 설명 |
|------|------|
| **Do Not Disturb** | 퇴근 후 DND 상태 권장 |
| **알림 스케줄** | 업무 시간 외 알림 비활성화 설정 안내 |
| **비동기 기본** | 즉각 응답 기대하지 않는 문화 |
| **포커스 룸** | 집중 시간에는 음성 채널 접속 + 음소거 |

## 서버 관리 체크리스트 (월간)

```
[ ] 비활성 채널 정리 (2주 이상 대화 없는 채널)
[ ] 역할 정리 (퇴사자 제거, 새 멤버 역할 확인)
[ ] Webhook/봇 통합 동작 확인
[ ] AutoMod 로그 검토
[ ] 멤버 피드백 수렴
[ ] 채널 Topic 업데이트
[ ] 핀 메시지 정리 (오래된 핀 해제)
[ ] 서버 부스트 상태 확인
```

## 체크포인트

- [ ] 개발 팀을 위한 채널 구조를 설계하고 생성했는가
- [ ] 비동기 스탠드업 채널 운영 방식을 이해하는가
- [ ] 포럼 채널을 기술 토론과 버그 리포트에 활용할 수 있는가
- [ ] 알림 채널을 목적별로 분리하고 필터링을 설정했는가
- [ ] 행동 강령(CoC)을 작성하고 공유했는가
- [ ] AutoMod 규칙을 개발 팀에 맞게 설정했는가
- [ ] 온보딩 채널을 구성하고 가이드를 작성했는가
- [ ] 월간 서버 관리 체크리스트를 적용할 수 있는가

## 흔한 실수 & 해결법

| 실수 | 해결법 |
|------|--------|
| 모든 알림을 하나의 채널에 몰아넣음 | 목적별 채널 분리 (github, linear, deploy, error) |
| 스탠드업을 강제함 | 비동기/자율적으로 운영, 형식보다 내용에 집중 |
| @everyone 남용 | 정말 전원이 봐야 할 때만 사용. @here은 온라인 멤버만 |
| 채널이 무한 증가 | 분기별 정리. 비활성 프로젝트 채널은 아카이브 |
| 퇴사자 역할 미정리 | 퇴사 프로세스에 Discord 역할 제거 포함 |
| 온보딩 가이드 부재 | #온보딩 채널에 핀 메시지로 가이드 정리 |
| 업무 외 시간 알림 | DND/스케줄 알림 설정을 팀원에게 안내 |

## 더 알아보기

- [Discord 공식 - Server Setup](https://support.discord.com/hc/en-us/articles/206143877)
- [Discord 공식 - Community Server Guide](https://discord.com/community)
- [Discord 공식 - AutoMod](https://support.discord.com/hc/en-us/articles/4421269296535)
- 이전: [07-automation-and-integrations.md](./07-automation-and-integrations.md)
- 프로젝트: [../05-projects.md](../05-projects.md)
