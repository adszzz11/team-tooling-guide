---
title: "Linear 핵심 개념 총정리"
category: engineering
created: 2026-03-05
updated: 2026-03-05
author: "얼추마당"
status: draft
---

# 01. Linear 핵심 개념 총정리

Linear은 소프트웨어 팀을 위한 프로젝트 관리 도구다. 2019년 Karri Saarinen(전 Airbnb 디자인 시스템 리드)과 Tuomas Artman(전 Uber 엔지니어링)이 공동 창업했다. "도구가 팀의 속도를 늦추면 안 된다"는 철학 위에 만들어졌다.

---

## 핵심 개념 계층 구조

```
Workspace (조직)
├── Initiatives (전략적 목표)
│   └── Projects (프로젝트)
│       ├── Milestones (마일스톤)
│       ├── Documents (문서)
│       └── Updates (진행 상황)
├── Teams (팀)
│   ├── Sub-teams (하위 팀)
│   ├── Issues (이슈)
│   │   ├── Sub-issues (서브이슈)
│   │   └── Relations (관계)
│   ├── Cycles (사이클)
│   ├── Views (커스텀 뷰)
│   └── Workflows (워크플로우)
└── Members (멤버)
```

---

## Workspace (워크스페이스)

워크스페이스는 Linear의 최상위 단위로, 하나의 조직에 해당한다. 모든 팀, 프로젝트, 이슈가 이 안에 존재한다.

- 워크스페이스별 고유 URL: `https://linear.app/{workspace-slug}`
- 멤버 관리, 권한 설정, 통합 구성이 워크스페이스 레벨에서 이루어진다
- 일반적으로 회사당 하나의 워크스페이스를 사용한다

---

## Teams (팀)

팀은 함께 일하는 사람들의 그룹이다. 각 팀은 독립적인 워크플로우, 라벨, 사이클을 가진다.

### 팀 식별자

팀을 만들 때 2~5자의 **팀 식별자**(Team Identifier)를 설정한다. 이 식별자는 해당 팀의 모든 이슈 번호 앞에 붙는다.

- 예: `ENG` 팀의 첫 번째 이슈 → `ENG-1`
- 예: `DES` 팀의 42번째 이슈 → `DES-42`

### Sub-teams (하위 팀)

2025년 3월 도입된 기능으로, 팀 내부에 하위 그룹을 만들 수 있다. 큰 팀을 기능별로 나눌 때 유용하다.

- 예: `Engineering` 팀 아래 `Frontend`, `Backend`, `Infrastructure` Sub-teams
- 상위 팀의 워크플로우와 설정을 상속받으면서 독자적인 뷰를 가질 수 있다

### Team Owners (팀 오너)

2025년 12월 도입. 팀의 관리 책임을 특정 멤버에게 위임할 수 있다.

- 팀 설정 변경, 워크플로우 관리, 멤버 관리 권한
- Workspace Admin이 아니어도 팀 레벨 관리가 가능

---

## Issues (이슈)

Linear의 가장 기본 단위. 하나의 작업 항목을 나타낸다.

### 이슈 속성

| 속성 | 설명 |
|------|------|
| **Title** | 이슈 제목 (필수) |
| **Description** | Markdown 지원 설명 |
| **Status** | 워크플로우 상태 (Backlog, Todo 등) |
| **Assignee** | 담당자 (1명) |
| **Priority** | Urgent / High / Medium / Low / None |
| **Labels** | 분류 라벨 (복수 선택 가능) |
| **Estimate** | 작업량 추정치 (포인트) |
| **Due Date** | 마감일 |
| **Cycle** | 소속 사이클 |
| **Project** | 소속 프로젝트 |
| **Parent Issue** | 상위 이슈 (서브이슈인 경우) |

### 이슈 관계 (Relations)

- **Sub-issue**: 큰 이슈를 작은 단위로 쪼갤 때 사용
- **Blocking / Blocked by**: 이슈 간 의존성 표현
- **Related**: 관련 있지만 의존성은 없는 이슈
- **Duplicate**: 중복 이슈 표시

### 이슈 식별자

모든 이슈는 `{팀식별자}-{번호}` 형식의 고유 식별자를 가진다. 이 식별자는 GitHub 커밋 메시지, PR 제목 등에서 자동으로 링크된다.

---

## Projects (프로젝트)

프로젝트는 하나의 목표를 달성하기 위한 이슈들의 묶음이다.

### 프로젝트 속성

- **이름과 설명**: 프로젝트의 목적을 명확히
- **리드(Lead)**: 프로젝트 책임자
- **멤버**: 참여하는 팀원들
- **상태**: Planned → Started → Paused → Completed / Canceled
- **시작일/목표일**: 타임라인 설정
- **Health**: On Track / At Risk / Off Track

### Milestones (마일스톤)

프로젝트 내 중요한 단계를 표시한다. 하나의 프로젝트를 여러 단계로 나눌 때 사용한다.

### Documents (문서)

프로젝트에 문서를 직접 작성할 수 있다. Markdown 기반이고 실시간 협업 편집을 지원한다. PRD, 기술 설계 문서, 회의록 등을 프로젝트와 함께 관리한다.

### Updates (업데이트)

프로젝트 진행 상황을 정기적으로 공유하는 기능이다. 팀원들에게 자동 알림이 간다.

---

## Cycles (사이클)

사이클은 Linear의 스프린트 개념이다. 정해진 기간 동안 완료할 이슈들을 담는 시간 박스다.

- **추천 주기**: 2주 (Linear 공식 권장)
- **자동 스케줄링**: 한 번 설정하면 사이클이 자동으로 생성/시작/종료
- **미완료 이슈 이월**: 사이클이 끝나면 미완료 이슈는 자동으로 다음 사이클로 이동
- **Velocity 메트릭**: 사이클별 완료 이슈 수/포인트 추적

---

## Views (커스텀 뷰)

뷰는 이슈를 원하는 기준으로 필터링하고 정렬해서 보는 화면이다.

- **개인 뷰**: 자신만 볼 수 있는 뷰
- **팀 뷰**: 팀 전체가 공유하는 뷰
- **뷰 타입**: Board (칸반), List (목록), Timeline (간트)
- **AI 필터링**: 자연어로 필터 조건 입력 가능 (예: "이번 주에 만들어진 높은 우선순위 버그")

---

## Initiatives (이니셔티브)

이니셔티브는 여러 프로젝트를 아우르는 전략적 목표다. 분기별/반기별 큰 방향을 설정하고 관련 프로젝트들의 진행을 한눈에 볼 수 있다.

- 예: "2026 Q1 성능 개선" 이니셔티브 아래 "API 응답 속도 개선", "프론트엔드 번들 최적화" 프로젝트들
- 상태 업데이트(Status Updates)로 전체 진행 상황을 경영진에게 보고

---

## Workflows (워크플로우)

Linear의 워크플로우는 5개의 상태 카테고리로 구성된다.

```
Backlog → Todo → In Progress → Done → Canceled
(대기)    (할일)   (진행중)     (완료)   (취소)
```

### 상태 카테고리 상세

| 카테고리 | 기본 상태 | 설명 |
|----------|-----------|------|
| **Backlog** | Backlog | 아직 시작하지 않은 작업. 우선순위가 낮거나 미정 |
| **Unstarted (Todo)** | Todo | 곧 시작할 예정인 작업 |
| **Started (In Progress)** | In Progress | 현재 진행 중인 작업 |
| **Completed (Done)** | Done | 완료된 작업 |
| **Canceled** | Canceled | 취소된 작업 |

각 카테고리 안에 커스텀 상태를 추가할 수 있다. 예를 들어 "In Progress" 카테고리 안에 "In Review", "QA" 같은 상태를 만들 수 있다.

---

## 장단점

| 장점 | 단점 |
|------|------|
| 빠른 속도 (오프라인 우선, 로컬 캐시) | Jira 대비 커스터마이징 제한 |
| 키보드 단축키 중심 UX | Free 플랜 기능 제한 |
| 깔끔하고 직관적인 UI | 대규모 조직(500명+)에서 검증 부족 |
| 강력한 GitHub 통합 | 타임 트래킹 미지원 (서드파티 필요) |
| GraphQL API 제공 | Jira에서 마이그레이션 시 일부 데이터 손실 가능 |
| 자동화 기능 내장 | 권한 관리가 상대적으로 단순 |
| AI 기능 지속 도입 | 온프레미스 배포 불가 |

---

## 주요 사용 사례

### 스타트업 (5~30명)

- 하나의 팀, 하나의 워크스페이스로 시작
- 간단한 워크플로우: Backlog → Todo → In Progress → Done
- 2주 사이클로 빠른 반복
- GitHub PR 연동으로 이슈 자동 관리

### 엔지니어링 팀 (30~100명)

- 팀별 워크스페이스 분리 (Frontend, Backend, Mobile, DevOps)
- Sub-teams로 세분화
- Triage 워크플로우로 버그 리포트 관리
- SLA 설정으로 응답 시간 보장
- Initiatives로 분기 목표 관리

### 크로스펑셔널 팀

- Engineering, Design, Product 팀이 하나의 워크스페이스에서 협업
- 프로젝트를 여러 팀에 걸쳐 공유
- Views로 각 역할에 맞는 대시보드 구성
- Discord/Slack 통합으로 실시간 알림

---

## 채택 기업

- **Vercel** - Next.js를 만든 회사, 개발 워크플로우에 Linear 전면 도입
- **Loom** - 비디오 메시징 플랫폼, 엔지니어링 팀 이슈 관리
- **Ramp** - 기업용 카드/금융 플랫폼
- **Retool** - 내부 도구 개발 플랫폼
- **Watershed** - 기후 기술 스타트업
- **Liveblocks** - 실시간 협업 인프라
- 그 외 수천 개의 스타트업과 성장 기업에서 사용 중

---

## Linear Method 핵심 원칙 8가지

Linear Method는 Linear 팀이 제안하는 소프트웨어 개발 방법론이다. 도구 사용법이 아니라 팀이 어떻게 일해야 하는지에 대한 원칙이다.

### 1. Write issues, not stories
- 유저 스토리 형식에 집착하지 말고, 명확한 이슈를 작성하라
- "As a user, I want to..." 대신 구체적인 작업 내용을 쓴다

### 2. Build momentum with Cycles
- 정기적인 사이클(스프린트)로 리듬감 있게 일한다
- 2주 사이클을 추천하며, 팀의 속도를 꾸준히 측정한다

### 3. Keep the backlog clean
- Backlog은 깨끗하게 유지한다. 6개월 이상 된 이슈는 과감히 정리한다
- Auto-Archive 기능을 활용한다

### 4. Set direction with Projects
- 프로젝트는 명확한 목표와 기한이 있어야 한다
- 끝이 없는 프로젝트는 프로젝트가 아니다

### 5. Align teams with Initiatives
- 이니셔티브로 조직 전체의 방향을 맞춘다
- 경영진은 이니셔티브 레벨에서 진행 상황을 파악한다

### 6. Triage bugs, don't collect them
- 버그가 들어오면 즉시 분류한다: 지금 고칠지, 나중에 할지, 안 할지
- Triage 워크플로우를 팀에 정착시킨다

### 7. Automate what you can
- 반복 작업은 자동화한다
- 상태 변경, 라벨링, 할당 등을 규칙 기반으로 처리한다

### 8. Measure what matters
- Velocity, cycle time, throughput을 추적한다
- 지표에 집착하지 않되, 팀의 건강 상태를 파악하는 데 활용한다

---

## 다음 단계

핵심 개념을 이해했다면 [02-ecosystem.md](./02-ecosystem.md)에서 Linear의 생태계와 경쟁 도구 비교를 살펴보자.
