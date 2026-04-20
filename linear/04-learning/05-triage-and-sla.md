---
title: "Triage 워크플로우와 SLA"
category: engineering
created: 2026-03-05
updated: 2026-03-05
author: "얼추마당"
status: draft
---

# 04-5. Triage 워크플로우와 SLA

---

## 📌 핵심 개념

### Triage (트리아지)

Triage는 "분류"라는 뜻으로, Linear에서 팀의 인박스 역할을 한다. 외부에서 들어오는 이슈(고객 리포트, 자동 생성 이슈, 다른 팀 요청 등)를 체계적으로 분류하고 처리하는 워크플로우다.

**Triage의 핵심 아이디어:**
> 이슈가 들어오면 쌓아두지 말고, 즉시 분류한다: 수락, 중복, 거절, 보류.

#### Triage 흐름

```
새 이슈 도착 (Triage 상태)
        │
        ├──→ Accept (수락)   → 팀 Backlog/Todo로 이동
        ├──→ Duplicate (중복) → 기존 이슈에 연결, Canceled
        ├──→ Decline (거절)   → Canceled + 사유 기록
        └──→ Snooze (보류)    → 지정 시간 후 다시 Triage에 나타남
```

#### Triage 활성화

Settings → Team → Triage에서 활성화한다.

활성화하면:
1. Triage 상태가 워크플로우에 추가됨 (Backlog 카테고리)
2. 새로운 이슈의 기본 상태가 Triage로 설정됨
3. 팀 사이드바에 Triage 섹션이 나타남

---

### Triage 액션과 단축키

이슈를 Triage 뷰에서 빠르게 처리할 수 있는 단축키가 있다.

| 액션 | 단축키 | 설명 |
|------|--------|------|
| **Accept** | `1` | 이슈를 수락하고 Backlog/Todo로 이동 |
| **Duplicate** | `2` | 중복 이슈로 표시, 원본 이슈 연결 |
| **Decline** | `3` | 이슈를 거절 (Canceled) |
| **Snooze** | `H` | 지정 기간 동안 숨김 (나중에 다시 표시) |

#### Accept (수락) 시 설정

이슈를 수락할 때 다음을 함께 설정한다:
- **상태**: Backlog 또는 Todo
- **우선순위**: Urgent ~ Low
- **담당자**: 팀원 할당
- **라벨**: 분류 라벨
- **프로젝트**: 관련 프로젝트
- **사이클**: 현재 또는 다음 사이클

#### Snooze (보류) 옵션

| 기간 | 용도 |
|------|------|
| 1일 | 내일 다시 확인 |
| 3일 | 이번 주 중 확인 |
| 1주 | 다음 주 확인 |
| 2주 | 다음 사이클에서 확인 |
| Custom | 특정 날짜 지정 |

---

### Triage Intelligence (AI 분석)

> Business/Enterprise 플랜에서 사용 가능

Triage Intelligence는 AI가 새로 들어온 이슈를 분석해 자동으로 제안을 해주는 기능이다.

**AI가 제안하는 것:**
- **우선순위**: 이슈 내용 기반 우선순위 제안
- **라벨**: 적합한 라벨 자동 제안
- **담당자**: 과거 패턴 기반 담당자 제안
- **중복 탐지**: 기존 이슈와 유사한지 자동 감지

**동작 방식:**
1. 새 이슈가 Triage에 들어옴
2. AI가 이슈 제목과 설명을 분석
3. 팀의 과거 이슈 데이터를 학습해 제안 생성
4. Triage 담당자가 제안을 수락/수정

**장점:**
- Triage 시간 단축
- 일관된 분류
- 팀이 커질수록 학습 데이터가 많아져 정확도 향상

---

### Triage Rules (자동 액션 트리거)

> Business/Enterprise 플랜에서 사용 가능

Triage Rules는 특정 조건을 만족하는 이슈에 자동으로 액션을 수행하는 규칙이다.

**규칙 구성:**

```
조건 (Condition) → 액션 (Action)

예시:
IF 라벨 = "Security" AND 우선순위 = Urgent
THEN 담당자 = @security-lead, 상태 = Todo

IF 제목에 "crash" 포함
THEN 라벨 = Bug, 우선순위 = High

IF 소스 = Zendesk
THEN 라벨 = Customer, 상태 = Triage
```

**조건으로 사용 가능한 필드:**
- 이슈 제목 (키워드 포함)
- 라벨
- 우선순위
- 소스 (통합에서 생성된 경우)
- 설명 내용

**액션으로 설정 가능한 것:**
- 상태 변경
- 담당자 할당
- 라벨 추가
- 우선순위 설정
- 프로젝트 할당

---

### Triage Responsibility (온콜 로테이션)

팀원들이 번갈아가며 Triage를 담당하는 시스템이다.

**설정 방법:**
1. Settings → Team → Triage → Responsibility
2. 로테이션 주기 설정 (일간/주간)
3. 참여 팀원 선택
4. 시작 날짜 설정

**운영 예시:**

```
주간 Triage 로테이션:
├── 1주차: Alice
├── 2주차: Bob
├── 3주차: Charlie
└── 4주차: Alice (반복)

매일 Triage 당번:
├── 월: Alice
├── 화: Bob
├── 수: Charlie
├── 목: Alice
└── 금: Bob
```

**Triage 담당자의 역할:**
- 새 이슈 즉시 확인 (하루 2~3회)
- 이슈 분류 (Accept, Duplicate, Decline, Snooze)
- 긴급 이슈 에스컬레이션
- 불완전한 이슈에 추가 정보 요청

---

### SLA 트래킹

SLA(Service Level Agreement)는 이슈의 응답/해결 시간 목표를 설정하고 추적하는 기능이다.

#### SLA 설정 옵션

| 설정 | 설명 |
|------|------|
| **First Response** | 첫 응답까지의 목표 시간 |
| **Resolution** | 이슈 해결까지의 목표 시간 |
| **영업 시간** | SLA 계산에 사용할 영업 시간 (예: 월~금 9~18시) |
| **타임존** | 기준 타임존 |

#### 우선순위별 SLA 기본 규칙 예시

| 우선순위 | 첫 응답 | 해결 |
|----------|---------|------|
| **Urgent** | 1시간 | 4시간 |
| **High** | 4시간 | 24시간 |
| **Medium** | 8시간 | 72시간 |
| **Low** | 24시간 | 1주 |

> 위 수치는 예시다. 팀과 고객 기대에 맞게 조정한다.

#### SLA 시각적 표시

SLA 상태는 이슈에 아이콘으로 표시된다:

| 아이콘 | 상태 | 설명 |
|--------|------|------|
| 🟢 (녹색) | On Time | SLA 기한 내 |
| 🟡 (노란색) | At Risk | SLA 기한이 임박 (75% 경과) |
| 🔴 (빨간색/불) | Breached | SLA 기한 초과 |

SLA 위반 이슈에는 불 아이콘(🔥)이 표시되어 즉각적인 주의를 끈다.

#### SLA 알림

SLA 기한에 따른 자동 알림 설정:

- **At Risk 알림**: SLA 기한의 75% 경과 시
- **Breach 알림**: SLA 기한 초과 시
- **알림 대상**: 이슈 담당자, 팀 리드, Triage 담당자
- **알림 채널**: Linear 인앱, Slack, Discord, 이메일

---

## 💻 실전 설정 가이드

### Step 1: Triage 활성화

```
Settings → Team → Triage → Enable Triage
```

### Step 2: Triage Responsibility 설정

```
Settings → Team → Triage → Responsibility
→ 로테이션 주기: Weekly (주간 추천)
→ 참여 멤버 선택
→ 시작 날짜 설정
```

### Step 3: SLA 설정 (Business/Enterprise)

```
Settings → Team → SLA
→ Enable SLA
→ 영업 시간 설정 (예: 월~금 09:00~18:00 KST)
→ 우선순위별 목표 시간 설정
```

### Step 4: Triage Rules 설정 (Business/Enterprise)

```
Settings → Team → Triage → Rules
→ "Add Rule" 클릭
→ 조건 설정 (IF)
→ 액션 설정 (THEN)
→ 규칙 활성화
```

### Triage 일일 루틴

```
매일 2~3회 Triage 확인 (아침, 점심 후, 퇴근 전)
──────────────────────────────────────────────────
1. Triage 뷰 열기 (팀 사이드바 → Triage)
2. 새 이슈 확인
3. 각 이슈에 대해:
   a. 제목과 설명 읽기
   b. 우선순위 판단
   c. 액션 수행:
      - 수락(1) → 상태/담당자/라벨 설정
      - 중복(2) → 원본 이슈 연결
      - 거절(3) → 사유 코멘트
      - 보류(H) → 기간 설정
4. Triage 비우기 목표: 0건
```

---

## ✅ 체크포인트

- [ ] Triage를 활성화하고 팀에 적용했는가?
- [ ] Triage 단축키 (1, 2, 3, H)를 사용할 수 있는가?
- [ ] Triage Responsibility (로테이션)을 설정했는가?
- [ ] (Business) Triage Intelligence가 제안하는 내용을 확인하고 있는가?
- [ ] (Business) Triage Rules를 최소 2개 이상 설정했는가?
- [ ] SLA를 설정하고 우선순위별 목표 시간을 정했는가?
- [ ] SLA 상태 아이콘 (녹색/노란색/빨간색)의 의미를 알고 있는가?
- [ ] 매일 Triage를 비우는 루틴을 실행하고 있는가?

---

## ⚠️ 흔한 실수 & 해결법

### 실수 1: Triage를 쌓아둠

**문제**: Triage에 이슈가 50개 이상 쌓이면 분류 자체가 부담이 된다.

**해결법**: 하루 3번 Triage를 확인한다. 매일 0건을 목표로 한다. Triage Responsibility로 담당자를 명확히 한다.

### 실수 2: 모든 이슈를 Accept

**문제**: 거절 없이 모두 수락하면 Backlog이 무한히 커진다.

**해결법**: 명확한 기준을 세운다. 팀의 미션/범위에 맞지 않으면 Decline한다. Decline 시 반드시 사유를 코멘트로 남긴다.

### 실수 3: SLA를 너무 빡빡하게 설정

**문제**: Urgent 첫 응답 15분, 해결 1시간으로 설정하면 항상 SLA가 위반된다.

**해결법**: 처음에는 현실적인 수치로 시작한다. 3개월간 데이터를 모은 후 점진적으로 조정한다.

### 실수 4: SLA 위반 알림을 무시

**문제**: 알림이 자주 오면 사람들이 무시하게 된다 (알림 피로).

**해결법**: SLA 수치를 조정하거나, 알림 대상을 줄인다. 위반이 잦으면 근본 원인(리소스 부족, 잘못된 목표)을 해결한다.

### 실수 5: Triage Rules가 너무 많음

**문제**: 규칙이 20개 이상이면 어떤 규칙이 왜 적용됐는지 추적하기 어렵다.

**해결법**: 핵심 규칙 5~10개로 유지한다. 정기적으로 규칙을 리뷰하고 효과가 없는 것은 삭제한다.

### 실수 6: Snooze를 남용

**문제**: 결정을 미루기 위해 Snooze를 반복하면 같은 이슈가 계속 돌아온다.

**해결법**: Snooze는 "지금 판단하기 어려운" 경우에만 사용한다. 2번 이상 Snooze되면 강제로 Accept 또는 Decline한다.

---

## 🔗 더 알아보기

- [Linear Docs - Triage](https://linear.app/docs/triage)
- [Linear Docs - SLA](https://linear.app/docs/sla)
- [Linear Docs - Triage Intelligence](https://linear.app/docs/triage-intelligence)
- [Linear Method - Triage bugs, don't collect them](https://linear.app/method/triage-bugs)

---

## 다음 단계

Triage와 SLA를 잡았다면 [06-automation.md](./06-automation.md)에서 자동화 설정을 배우자.
