---
title: "이슈 관리와 워크플로우"
category: engineering
created: 2026-03-05
updated: 2026-03-05
author: "얼추마당"
status: draft
---

# 04-2. 이슈 관리와 워크플로우

---

## 📌 핵심 개념

### 이슈 (Issue)

이슈는 Linear에서 관리하는 작업의 기본 단위다. 버그 리포트, 기능 요청, 개선 사항, 기술 부채 등 모든 작업이 이슈로 표현된다.

### 이슈 생성

**방법 1: 단축키**
- `C` 키를 누르면 이슈 생성 모달이 열린다
- 가장 빠른 방법이며 Linear의 철학에 부합한다

**방법 2: 사이드바**
- 팀 이름 옆 `+` 버튼 클릭

**방법 3: Cmd+K**
- Command Palette에서 "Create issue" 검색

### 이슈 속성 상세

#### 우선순위 (Priority)

| 레벨 | 값 | 설명 | 사용 예시 |
|------|-----|------|-----------|
| 🔴 **Urgent** | 1 | 즉시 처리해야 함 | 프로덕션 장애, 보안 취약점 |
| 🟠 **High** | 2 | 현재 사이클에서 처리 | 핵심 기능 버그, 블로커 |
| 🟡 **Medium** | 3 | 곧 처리해야 함 | 일반 기능 개발, 개선 |
| 🔵 **Low** | 4 | 여유 있을 때 처리 | 개선 사항, 기술 부채 |
| ⚪ **None** | 0 | 미지정 | Triage 전 상태 |

> **팁**: 우선순위를 설정하는 단축키는 숫자 키를 활용한다. 이슈 선택 후 `1`=Urgent, `2`=High, `3`=Medium, `4`=Low.

#### 추정치 (Estimate)

Linear은 두 가지 추정 방식을 지원한다:

**Linear Scale (기본)**
| 값 | 의미 |
|-----|------|
| 0.25 | 매우 작은 작업 (30분 이내) |
| 0.5 | 작은 작업 (반나절) |
| 1 | 표준 작업 (하루) |
| 2 | 중간 작업 (2~3일) |
| 4 | 큰 작업 (일주일) |

**T-shirt Sizing**
| 값 | 의미 |
|-----|------|
| XS | 30분 이내 |
| S | 반나절 |
| M | 하루 |
| L | 2~3일 |
| XL | 일주일 |

> **팁**: 추정치가 4 또는 XL이면 이슈를 더 작게 쪼개는 것을 고려한다.

#### 라벨 (Labels)

라벨은 이슈를 분류하는 태그다. 복수 선택이 가능하다.

**Label Groups 활용:**

```
Type (유형)
├── Bug          → 버그
├── Feature      → 새 기능
├── Improvement  → 기존 기능 개선
├── Chore        → 유지보수, 설정
└── Docs         → 문서

Area (영역)
├── Frontend
├── Backend
├── Mobile
├── Database
└── DevOps

Source (출처)
├── Customer     → 고객 요청
├── Internal     → 내부 발견
└── Monitoring   → 모니터링 알림
```

Label Groups를 사용하면 필터링이 쉬워진다. 예를 들어 "Type이 Bug이고 Area가 Frontend인 이슈"를 빠르게 찾을 수 있다.

#### 담당자 (Assignee)

- 이슈당 1명의 담당자
- 단축키 `A`로 빠르게 할당
- 미할당 이슈는 Triage에서 분류

#### 마감일 (Due Date)

- 특정 날짜 지정 가능
- SLA 설정 시 자동으로 마감일 계산
- 단축키 `Shift+D`로 설정

---

### 이슈 관계 (Relations)

#### Sub-issues (서브이슈)

큰 작업을 작은 단위로 쪼갤 때 사용한다.

```
ENG-100: 사용자 인증 시스템 리팩토링
├── ENG-101: JWT 토큰 갱신 로직 개선
├── ENG-102: 소셜 로그인 연동 업데이트
├── ENG-103: 세션 관리 최적화
└── ENG-104: 인증 관련 테스트 추가
```

**서브이슈 특징:**
- 부모 이슈의 팀에 속함
- 독립적인 상태, 담당자, 우선순위
- 부모 이슈의 진행률에 반영됨
- Auto-Close Parent 설정 시 모든 서브이슈 완료 → 부모 자동 완료

#### Blocking / Blocked by (의존성)

```
ENG-200: API 엔드포인트 구현
  └── blocks → ENG-201: 프론트엔드 API 연동

ENG-201 (프론트엔드 API 연동)
  └── blocked by → ENG-200 (API 엔드포인트 구현)
```

- Blocked 이슈에 시각적 표시가 나타남
- 필터로 "Blocked" 이슈만 조회 가능

#### Related (관련)

- 의존성은 없지만 관련 있는 이슈를 연결
- 양방향 관계 (A가 B에 Related → B도 A에 Related)

#### Duplicate (중복)

- 중복 이슈를 표시
- 중복으로 표시된 이슈는 자동으로 Canceled 상태로 이동

---

### 이슈 식별자

모든 이슈는 `{팀식별자}-{번호}` 형식의 고유 식별자를 가진다.

```
ENG-123    → Engineering 팀의 123번째 이슈
DES-42     → Design 팀의 42번째 이슈
OPS-7      → Operations 팀의 7번째 이슈
```

**식별자 활용:**
- GitHub 커밋 메시지에 `ENG-123`을 포함하면 자동으로 이슈에 링크
- PR 제목이나 브랜치 이름에 포함 가능
- Linear 앱에서 `Cmd+K` → 식별자 입력으로 바로 이동

---

### 워크플로우 (Workflows)

#### 5개 상태 카테고리

Linear의 워크플로우는 5개의 상태 카테고리로 고정되어 있다. 각 카테고리 안에 커스텀 상태를 추가할 수 있다.

```
┌──────────────────────────────────────────────────────────────────┐
│                                                                  │
│  Backlog    Unstarted    Started       Completed    Canceled     │
│  ───────    ─────────    ───────       ─────────    ────────     │
│                                                                  │
│  Backlog    Todo         In Progress   Done         Canceled     │
│  Triage                  In Review                               │
│                          QA                                      │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

| 카테고리 | 의미 | 기본 상태 | 추가 가능 상태 예시 |
|----------|------|-----------|---------------------|
| **Backlog** | 시작 전, 낮은 우선순위 | Backlog, Triage | Icebox, Later |
| **Unstarted** | 곧 시작할 작업 | Todo | Ready, Planned |
| **Started** | 진행 중인 작업 | In Progress | In Review, QA, Testing |
| **Completed** | 완료된 작업 | Done | Deployed, Released |
| **Canceled** | 취소된 작업 | Canceled | Won't Fix, Duplicate |

#### 커스텀 상태 추가/편집

Settings → Team → Workflows에서:

1. 카테고리 선택
2. "Add status" 클릭
3. 상태 이름과 설명 입력
4. 상태 순서(Position) 지정

**엔지니어링 팀 추천 워크플로우:**

```
Backlog:     Triage → Backlog
Unstarted:   Todo
Started:     In Progress → In Review → QA
Completed:   Done
Canceled:    Canceled → Won't Fix
```

---

### 이슈 템플릿 (Issue Templates)

자주 만드는 유형의 이슈를 템플릿으로 저장한다.

**버그 리포트 템플릿 예시:**

```markdown
## 버그 설명
[버그를 간단히 설명]

## 재현 단계
1. ...
2. ...
3. ...

## 예상 결과
[기대하는 동작]

## 실제 결과
[실제로 일어나는 일]

## 환경
- OS:
- 브라우저:
- 버전:

## 스크린샷
[있으면 첨부]
```

**기능 요청 템플릿 예시:**

```markdown
## 개요
[기능을 한 줄로 설명]

## 배경
[왜 이 기능이 필요한지]

## 상세 요구사항
- [ ] 요구사항 1
- [ ] 요구사항 2

## 디자인
[Figma 링크 또는 와이어프레임]

## 기술 참고사항
[기술적 고려사항]
```

### 폼 템플릿 (Form Templates)

외부 사용자(고객, 비개발 팀)가 이슈를 제출할 수 있는 폼을 만든다.

- 필수/선택 필드 지정 가능
- 폼 URL을 공유하면 누구나 이슈 제출 가능
- Triage에 자동으로 들어감

---

## 💻 실전 활용 팁

### 빠른 이슈 생성 워크플로우

```
1. C 키로 이슈 생성
2. 제목 입력
3. Tab으로 설명 영역 이동 → Markdown으로 상세 내용 작성
4. Cmd+Shift+P → 우선순위 설정
5. A → 담당자 할당
6. L → 라벨 추가
7. Cmd+Enter → 이슈 생성
```

### 이슈 빠른 편집

이슈 목록에서 이슈를 선택한 상태로:
- `E` → 설명 편집
- `A` → 담당자 변경
- `L` → 라벨 변경
- `P` → 프로젝트 설정
- `Shift+C` → 사이클 설정
- `1~4` → 우선순위 설정

### 이슈 검색과 필터

- `F` → 필터 열기
- `/` → 검색 (현재 뷰 내)
- `Cmd+K` → 글로벌 검색

---

## ✅ 체크포인트

- [ ] 이슈를 `C` 단축키로 빠르게 생성할 수 있는가?
- [ ] 우선순위, 라벨, 담당자, 추정치를 적절히 설정하고 있는가?
- [ ] Sub-issues로 큰 작업을 쪼갤 수 있는가?
- [ ] Blocking/Related 관계를 설정할 수 있는가?
- [ ] 팀의 워크플로우 상태를 커스터마이징했는가?
- [ ] Label Groups를 활용해 체계적으로 라벨을 관리하고 있는가?
- [ ] 자주 쓰는 이슈 유형의 템플릿을 만들었는가?
- [ ] GitHub 커밋에 이슈 식별자를 포함하는 습관이 있는가?

---

## ⚠️ 흔한 실수 & 해결법

### 실수 1: 이슈 제목이 모호함

**나쁜 예:**
- "로그인 관련"
- "버그 수정"
- "UI 개선"

**좋은 예:**
- "소셜 로그인 시 redirect URI 오류 (Google OAuth)"
- "결제 페이지에서 쿠폰 적용 후 금액 표시 오류"
- "대시보드 차트 반응형 레이아웃 적용"

**규칙:** 이슈 제목만 읽고 무엇을 해야 하는지 알 수 있어야 한다.

### 실수 2: 모든 이슈가 High 우선순위

**문제**: 모두 높으면 아무것도 높지 않은 것과 같다.

**해결법**:
- Urgent는 프로덕션 장애에만 사용
- High는 현재 사이클에서 반드시 해야 할 것
- 대부분의 이슈는 Medium
- 팀에서 우선순위 기준을 문서화

### 실수 3: Sub-issues를 너무 깊게 중첩

**문제**: 3단계 이상 중첩되면 관리가 어려워진다.

**해결법**: Sub-issues는 최대 2단계까지만. 더 복잡하면 별도 프로젝트로 분리한다.

### 실수 4: 워크플로우 상태를 너무 자주 바꿈

**문제**: 상태를 자주 변경하면 팀원들이 혼란을 느낀다.

**해결법**: 워크플로우 변경은 사이클 시작 시에만, 팀 전체와 합의 후 진행한다.

### 실수 5: 라벨 없이 이슈를 생성

**문제**: 나중에 필터링이 어려워진다.

**해결법**: 이슈 생성 시 최소 Type 라벨은 반드시 붙인다. Triage 단계에서 라벨 확인을 체크리스트에 포함한다.

### 실수 6: 완료된 이슈를 Done으로 안 옮김

**문제**: 실제로 끝났는데 In Progress에 남아 있으면 팀 진행 상황이 왜곡된다.

**해결법**: GitHub PR 연동을 통해 PR merge 시 자동으로 Done 처리되게 설정한다.

---

## 🔗 더 알아보기

- [Linear Docs - Issues](https://linear.app/docs/issues)
- [Linear Docs - Workflows](https://linear.app/docs/workflows)
- [Linear Docs - Labels](https://linear.app/docs/labels)
- [Linear Docs - Issue Templates](https://linear.app/docs/issue-templates)
- [Linear Method - Write issues, not stories](https://linear.app/method/write-issues-not-user-stories)

---

## 다음 단계

이슈와 워크플로우를 익혔다면 [03-projects-and-cycles.md](./03-projects-and-cycles.md)에서 프로젝트와 사이클 운영을 배우자.
