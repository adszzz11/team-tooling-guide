---
title: "이니셔티브와 커스텀 뷰"
category: engineering
created: 2026-03-05
updated: 2026-03-05
author: "얼추마당"
status: draft
---

# 04-4. 이니셔티브와 커스텀 뷰

---

## 📌 핵심 개념

### Initiatives (이니셔티브)

이니셔티브는 Linear의 가장 높은 계층으로, 여러 프로젝트를 아우르는 전략적 목표다. 분기별/반기별 큰 방향을 나타낸다.

```
이니셔티브와 프로젝트의 관계:

Initiative: "2026 Q1 사용자 경험 개선"
├── Project: "온보딩 플로우 리디자인" (DES + ENG)
├── Project: "페이지 로드 속도 50% 개선" (ENG)
└── Project: "접근성(A11y) 기준 충족" (ENG + DES)

Initiative: "2026 Q1 결제 시스템 고도화"
├── Project: "해외 결제 지원" (ENG + OPS)
├── Project: "구독 과금 시스템 구축" (ENG)
└── Project: "결제 대시보드 개발" (ENG + PRD)
```

#### 이니셔티브 속성

| 속성 | 설명 |
|------|------|
| **이름** | 전략적 목표를 명확히 표현 |
| **설명** | 배경, 목적, 성공 기준 (Markdown) |
| **소유자(Owner)** | 이니셔티브 책임자 (보통 리더급) |
| **상태** | Planned / Active / Completed |
| **목표일(Target Date)** | 전체 이니셔티브 완료 목표 |
| **프로젝트들** | 포함된 프로젝트 목록 |

#### 이니셔티브 상태 업데이트 (Status Updates)

이니셔티브 레벨에서 정기적인 진행 상황을 공유한다.

**포함 내용:**
- Health: On Track / At Risk / Off Track
- 전체 진행률 요약
- 각 프로젝트별 상황
- 주요 성과/리스크
- 다음 단계

**활용 시나리오:**
- 경영진에게 분기 목표 진행 보고
- 팀 리드 간 방향 정렬
- 전사적 진행 상황 가시화

#### 이니셔티브 개요 페이지

이니셔티브 페이지에서 확인할 수 있는 정보:

- **Overview**: 설명, 소유자, 상태, 목표일
- **Projects**: 포함된 프로젝트 목록과 각각의 진행률
- **Resources**: 관련 문서, 링크
- **Updates**: 상태 업데이트 히스토리

#### 이니셔티브 리소스와 문서

이니셔티브에 관련 문서와 외부 링크를 첨부할 수 있다.

- Linear Documents 연결
- 외부 링크 (Notion, Google Docs 등)
- Figma 파일 링크
- 관련 참고 자료

---

### 이니셔티브 운영 가이드

#### 언제 이니셔티브를 만드는가?

```
✅ 이니셔티브로 만들어야 할 때:
- 2개 이상의 프로젝트가 같은 전략적 목표를 향함
- 경영진이나 리더십에게 보고해야 하는 큰 방향
- 분기/반기 목표

❌ 이니셔티브가 아닌 것:
- 단일 프로젝트 → 그냥 프로젝트로
- 개별 이슈 → 프로젝트에도 안 넣어도 됨
- 팀의 일상 업무 → 사이클로 관리
```

#### 이니셔티브 네이밍

```
좋은 예:
- "2026 Q1 국제화(i18n) 확장"
- "2026 H1 플랫폼 안정성 향상"
- "사용자 리텐션 20% 개선"

나쁜 예:
- "여러 가지 할 것들"
- "엔지니어링 작업"
- "Q1 작업" (너무 모호)
```

---

### Views (커스텀 뷰)

뷰는 이슈를 원하는 기준으로 필터링, 그룹화, 정렬해서 보는 화면이다. 자주 쓰는 필터 조합을 저장해 빠르게 접근할 수 있다.

#### 뷰 타입

| 타입 | 설명 | 적합한 용도 |
|------|------|------------|
| **List** | 이슈를 목록으로 표시 | 기본 이슈 관리, 빠른 스캔 |
| **Board** | 칸반 보드 형태 | 워크플로우 상태별 관리 |
| **Timeline** | 간트 차트 형태 | 프로젝트 일정 관리, 마감일 확인 |

#### 필터 옵션

뷰에서 사용할 수 있는 필터:

| 필터 | 예시 |
|------|------|
| **Status** | In Progress, Todo |
| **Assignee** | 특정 팀원, Me, Unassigned |
| **Priority** | Urgent, High |
| **Label** | Bug, Feature |
| **Project** | 특정 프로젝트 |
| **Cycle** | 현재 사이클, 다음 사이클 |
| **Due Date** | 이번 주 마감, 기한 초과 |
| **Created Date** | 최근 7일 |
| **Estimate** | 특정 범위 |
| **Subscriber** | 내가 구독한 이슈 |

#### 그룹화 (Group By)

이슈를 특정 기준으로 그룹화할 수 있다:
- Status (상태별)
- Assignee (담당자별)
- Priority (우선순위별)
- Label (라벨별)
- Project (프로젝트별)
- Cycle (사이클별)

#### 뷰 공유 범위

| 범위 | 설명 |
|------|------|
| **Personal** | 나만 볼 수 있음 |
| **Team** | 팀 전체가 볼 수 있음 |
| **Workspace** | 워크스페이스 전체 공유 |

---

### AI 자연어 필터링

Linear의 AI 기능으로, 자연어로 필터 조건을 입력하면 자동으로 적절한 필터를 생성한다.

**예시:**

| 자연어 입력 | 생성되는 필터 |
|-------------|--------------|
| "이번 주 생성된 높은 우선순위 버그" | Created: This week + Priority: High, Urgent + Label: Bug |
| "나에게 할당된 미완료 이슈" | Assignee: Me + Status: not Done, not Canceled |
| "마감일 지난 이슈" | Due Date: Past due |
| "지난 사이클에서 완료 안 된 이슈" | Cycle: Previous + Status: not Done |

---

## 💻 실전 활용

### 추천 커스텀 뷰 설정

#### 뷰 1: "내 할 일" (개인)

```
필터:
- Assignee: Me
- Status: Todo, In Progress, In Review

정렬: Priority (높은 순)
그룹화: Status
뷰 타입: List
```

#### 뷰 2: "팀 보드" (팀)

```
필터:
- Team: [현재 팀]
- Cycle: Current

그룹화: Status
뷰 타입: Board
```

#### 뷰 3: "긴급/높은 우선순위" (팀)

```
필터:
- Priority: Urgent, High
- Status: not Done, not Canceled

정렬: Priority → Created Date
뷰 타입: List
```

#### 뷰 4: "기한 초과" (팀)

```
필터:
- Due Date: Past due
- Status: not Done, not Canceled

정렬: Due Date (오래된 순)
뷰 타입: List
```

#### 뷰 5: "Unassigned 이슈" (팀)

```
필터:
- Assignee: Unassigned
- Status: not Backlog, not Canceled

정렬: Created Date
뷰 타입: List
```

#### 뷰 6: "이번 사이클 타임라인" (팀)

```
필터:
- Cycle: Current
- Status: not Canceled

그룹화: Assignee
뷰 타입: Timeline
```

### 이니셔티브 운영 리추얼

**월간 이니셔티브 리뷰 (30분):**

```
1. 각 이니셔티브 Health 확인 (5분)
   - On Track → 다음으로
   - At Risk → 원인 논의
   - Off Track → 즉시 대응 계획

2. 프로젝트별 진행률 확인 (15분)
   - 완료된 프로젝트 축하
   - 지연된 프로젝트 원인 분석
   - 리소스 재배치 필요성 확인

3. Status Update 작성 (10분)
   - Health 업데이트
   - 주요 성과 기록
   - 리스크와 대응 방안
```

---

## ✅ 체크포인트

- [ ] 이니셔티브를 만들고 관련 프로젝트를 연결할 수 있는가?
- [ ] 이니셔티브 Status Update를 작성할 수 있는가?
- [ ] 이니셔티브에 리소스(문서, 링크)를 첨부할 수 있는가?
- [ ] 커스텀 뷰를 생성하고 필터/그룹화를 설정할 수 있는가?
- [ ] 개인 뷰와 팀 뷰를 구분해서 만들 수 있는가?
- [ ] Board, List, Timeline 뷰를 상황에 맞게 사용할 수 있는가?
- [ ] AI 자연어 필터링을 활용할 수 있는가?
- [ ] 추천 뷰 6개를 만들었는가?

---

## ⚠️ 흔한 실수 & 해결법

### 실수 1: 이니셔티브를 너무 많이 만듦

**문제**: 이니셔티브가 10개 이상이면 집중이 분산된다.

**해결법**: 분기당 3~5개로 제한한다. 정말 전략적인 것만 이니셔티브로 만든다.

### 실수 2: 이니셔티브 Status Update를 안 씀

**문제**: 이니셔티브를 만들어 놓고 업데이트를 안 하면 형식적인 것이 된다.

**해결법**: 격주 또는 월간으로 Status Update를 작성하는 리추얼을 만든다.

### 실수 3: 뷰를 너무 많이 만듦

**문제**: 뷰가 20개 이상이면 어디서 뭘 봐야 하는지 혼란스럽다.

**해결법**: 자주 쓰는 뷰 5~7개만 유지한다. 사용하지 않는 뷰는 주기적으로 정리한다.

### 실수 4: 팀 뷰를 개인 뷰로 만듦

**문제**: 유용한 뷰인데 나만 볼 수 있으면 팀에서 활용하지 못한다.

**해결법**: "팀 보드", "긴급 이슈" 같은 공통 뷰는 팀 뷰로 만들어 공유한다.

### 실수 5: 프로젝트 없이 이니셔티브에 이슈를 직접 연결

**문제**: 이니셔티브는 프로젝트를 그룹화하는 용도다. 이슈가 직접 연결되면 구조가 흐려진다.

**해결법**: 이니셔티브 → 프로젝트 → 이슈 계층을 유지한다. 이슈는 항상 프로젝트를 통해 이니셔티브에 속한다.

### 실수 6: Timeline 뷰에 마감일이 없는 이슈

**문제**: 마감일이 없는 이슈는 Timeline 뷰에서 제대로 표시되지 않는다.

**해결법**: Timeline 뷰를 사용하려면 이슈에 마감일을 설정한다. 또는 사이클로 시간 범위를 관리한다.

---

## 🔗 더 알아보기

- [Linear Docs - Initiatives](https://linear.app/docs/initiatives)
- [Linear Docs - Custom Views](https://linear.app/docs/custom-views)
- [Linear Docs - Filtering](https://linear.app/docs/filtering)
- [Linear Method - Align teams with Initiatives](https://linear.app/method/align-teams)

---

## 다음 단계

이니셔티브와 뷰를 잡았다면 [05-triage-and-sla.md](./05-triage-and-sla.md)에서 Triage 워크플로우와 SLA를 배우자.
