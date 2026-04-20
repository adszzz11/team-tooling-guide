---
title: "워크스페이스와 팀 구조 설계"
category: engineering
created: 2026-03-05
updated: 2026-03-05
author: "얼추마당"
status: draft
---

# 04-1. 워크스페이스와 팀 구조 설계

---

## 📌 핵심 개념

### 워크스페이스 (Workspace)

워크스페이스는 Linear의 최상위 컨테이너다. 하나의 조직 = 하나의 워크스페이스가 원칙이다.

**워크스페이스 구성 요소:**
- **URL**: `https://linear.app/{slug}` (생성 후 변경 불가)
- **멤버**: Admin, Member, Guest 3가지 역할
- **설정**: 통합, 보안, 라벨, 이슈 추정치 단위 등 전역 설정

**워크스페이스 설정 시 결정 사항:**

| 설정 | 추천 | 설명 |
|------|------|------|
| 워크스페이스 이름 | 회사/조직명 | 한글 가능 |
| URL slug | 영문 소문자 | 변경 불가, 신중하게 선택 |
| 추정치 단위 | Linear (0.25~4) 또는 T-shirt (XS~XL) | 팀 문화에 맞게 |
| 기본 라벨 | Bug, Feature, Improvement | 필요에 따라 추가 |

### 워크스페이스 권한 체계

| 역할 | 권한 |
|------|------|
| **Admin** | 모든 설정 변경, 멤버 관리, 통합 관리, 워크스페이스 삭제 |
| **Member** | 이슈/프로젝트 생성/편집, 뷰 생성, 본인 설정 변경 |
| **Guest** | 초대받은 팀/프로젝트만 접근, 이슈 생성/코멘트 가능 |

---

### 팀 (Teams)

팀은 함께 일하는 사람들의 그룹이다. 각 팀은 독립적인 워크플로우, 사이클, 라벨, Triage 설정을 가진다.

**팀 생성 시 결정 사항:**

| 설정 | 예시 | 설명 |
|------|------|------|
| 팀 이름 | Engineering | 명확하고 간결하게 |
| 팀 식별자 | ENG | 2~5자, 이슈 번호 접두사 |
| 팀 아이콘 | 🔧 | 시각적 구분용 |
| 기본 워크플로우 | Backlog → Todo → In Progress → In Review → Done | 팀에 맞게 |
| 사이클 설정 | 2주, 월요일 시작 | 자동 생성 주기 |

### 팀 구조 설계 원칙

**원칙 1: 작은 팀은 하나로 시작**

```
❌ 5명인데 3개 팀으로 나누기
   → 관리 오버헤드만 증가

✅ 5~10명이면 하나의 팀으로 시작
   → 필요할 때 나누기
```

**원칙 2: 기능/도메인 기준으로 팀 분리**

```
좋은 예:
├── Engineering (ENG)
├── Design (DES)
├── Product (PRD)
└── Operations (OPS)

나쁜 예:
├── Project A Team
├── Project B Team
└── Project C Team
→ 프로젝트가 끝나면 팀이 무의미해짐
```

**원칙 3: 팀당 5~15명 유지**

- 5명 미만: 팀을 나눌 필요 없음
- 15명 초과: Sub-teams로 분리 고려

---

### Sub-teams (하위 팀)

2025년 3월 도입. 큰 팀 안에 하위 그룹을 만든다.

```
Engineering (ENG)
├── Frontend (ENG-FE)
├── Backend (ENG-BE)
└── Infrastructure (ENG-INFRA)
```

**Sub-teams의 특징:**
- 상위 팀의 워크플로우를 상속
- 독립적인 필터/뷰 가능
- 이슈는 상위 팀의 식별자 사용 (ENG-123)
- Triage, 사이클은 상위 팀 레벨에서 관리

**언제 Sub-teams을 써야 할까?**

| 상황 | 추천 |
|------|------|
| 팀 15명 이상, 도메인이 명확히 나뉨 | Sub-teams 사용 |
| 팀 10명 미만, 모두 같은 코드베이스 | 그냥 하나의 팀 |
| 팀 간 워크플로우가 완전히 다름 | 별도 팀으로 분리 |
| 임시 프로젝트 팀 | Sub-teams 또는 프로젝트 활용 |

---

### Team Owners (팀 오너)

2025년 12월 도입. Workspace Admin이 아닌 멤버에게 특정 팀의 관리 권한을 위임한다.

**Team Owner가 할 수 있는 것:**
- 팀 설정 변경 (이름, 아이콘, 설명)
- 워크플로우 상태 추가/수정/삭제
- 팀 라벨 관리
- 팀 멤버 추가/제거
- 사이클 설정 변경
- Triage 설정 변경

**Team Owner가 할 수 없는 것:**
- 워크스페이스 설정 변경
- 다른 팀 관리
- 통합 설정 (워크스페이스 레벨)
- 멤버 역할 변경 (Admin/Member/Guest)

---

## 💻 실전 설정 가이드

### Step 1: 워크스페이스 생성

1. https://linear.app 접속
2. "Create a workspace" 클릭
3. 워크스페이스 이름과 URL 설정
4. 팀원 초대 (이메일 또는 링크)

### Step 2: 첫 번째 팀 생성

1. 사이드바에서 "Create team" 클릭
2. 팀 이름 입력 (예: Engineering)
3. 팀 식별자 설정 (예: ENG)
4. 기본 워크플로우 확인/수정

### Step 3: 워크플로우 커스터마이징

기본 워크플로우에서 팀에 맞는 상태를 추가한다.

```
기본:
Backlog → Todo → In Progress → Done → Canceled

엔지니어링 팀 추천:
Backlog → Todo → In Progress → In Review → QA → Done → Canceled

디자인 팀 추천:
Backlog → Todo → Designing → Review → Done → Canceled
```

### Step 4: 팀 라벨 설정

```
추천 기본 라벨:
├── Type
│   ├── Bug
│   ├── Feature
│   ├── Improvement
│   └── Chore
├── Area (선택)
│   ├── Frontend
│   ├── Backend
│   └── Mobile
└── Priority 관련 (Linear 내장 사용 권장)
```

### Step 5: 사이클 설정

Settings → Team → Cycles에서:
- **사이클 기간**: 2주 (추천)
- **시작 요일**: 월요일
- **자동 생성**: 활성화
- **미완료 이슈 이월**: 활성화

### Step 6: Sub-teams 설정 (필요한 경우)

1. 팀 Settings → General → Sub-teams
2. "Create sub-team" 클릭
3. Sub-team 이름과 필터 설정

### Step 7: Team Owners 지정

1. 팀 Settings → Members
2. 원하는 멤버 선택 → "Set as Team Owner"

---

## ✅ 체크포인트

- [ ] 워크스페이스를 생성하고 URL을 확인했는가?
- [ ] 팀을 최소 1개 생성하고 팀 식별자를 설정했는가?
- [ ] 팀 멤버를 초대했는가?
- [ ] 워크플로우 상태를 팀에 맞게 커스터마이징했는가?
- [ ] 기본 라벨을 설정했는가?
- [ ] 사이클 자동 생성을 설정했는가?
- [ ] (필요한 경우) Sub-teams을 구성했는가?
- [ ] (필요한 경우) Team Owners를 지정했는가?

---

## ⚠️ 흔한 실수 & 해결법

### 실수 1: 팀 식별자를 나중에 바꾸려 함

**문제**: 팀 식별자(ENG, DES 등)는 생성 후 변경할 수 없다. 기존 이슈의 식별자(ENG-1, ENG-2...)도 유지된다.

**해결법**: 팀 생성 전에 식별자를 신중하게 결정한다. 짧고 명확한 것을 선택한다 (2~4자 추천).

### 실수 2: 너무 많은 팀을 만듦

**문제**: 5명이 4개 팀을 만들면 크로스팀 이슈가 복잡해진다.

**해결법**: 최소한의 팀으로 시작한다. 팀이 15명을 넘거나 워크플로우가 완전히 다를 때만 분리한다.

### 실수 3: 워크플로우 상태를 너무 많이 만듦

**문제**: Backlog → Todo → Design → Dev → Review → QA → Staging → Production → Done 처럼 9개 상태를 만들면 이슈가 어디에 있는지 오히려 혼란스럽다.

**해결법**: 5~7개 이내로 유지한다. 상태가 아닌 라벨로 세분화할 수 있는 건 라벨을 쓴다.

### 실수 4: 모든 사람을 Admin으로 설정

**문제**: 실수로 워크스페이스 설정이나 통합이 변경될 수 있다.

**해결법**: Admin은 1~2명만, 나머지는 Member로 설정한다. Team Owners를 활용해 팀 레벨 관리를 위임한다.

### 실수 5: 라벨 체계 없이 시작

**문제**: 시간이 지나면 중복/모호한 라벨이 난립한다.

**해결법**: 시작 단계에서 Label Groups(Type, Area 등)를 정하고 팀에 공유한다.

---

## 🔗 더 알아보기

- [Linear Docs - Teams](https://linear.app/docs/teams)
- [Linear Docs - Workspace settings](https://linear.app/docs/workspace-settings)
- [Linear Docs - Sub-teams](https://linear.app/docs/sub-teams)
- [Linear Method - Teams](https://linear.app/method/manage-your-teams)

---

## 다음 단계

팀 구조를 잡았다면 [02-issues-and-workflows.md](./02-issues-and-workflows.md)에서 이슈 관리와 워크플로우를 익히자.
