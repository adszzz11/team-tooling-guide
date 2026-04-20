---
title: "자동화 설정과 활용"
category: engineering
created: 2026-03-05
updated: 2026-03-05
author: "얼추마당"
status: draft
---

# 04-6. 자동화 설정과 활용

---

## 📌 핵심 개념

Linear은 반복적인 작업을 줄이기 위한 다양한 자동화 기능을 제공한다. "사람이 판단할 필요 없는 것은 자동화한다"가 원칙이다.

### Linear 내장 자동화

#### 1. Auto-Close (자동 닫기)

일정 기간 동안 활동이 없는 이슈를 자동으로 닫는다.

**설정:**
```
Settings → Team → Workflow → Auto-close
→ 활성화
→ 기간 설정 (예: 6개월)
→ 대상 상태 선택 (예: Backlog 상태만)
```

**동작 방식:**
- 설정한 기간 동안 업데이트가 없는 이슈가 자동으로 Canceled 상태로 이동
- 대상 상태를 제한할 수 있음 (예: Backlog만, Todo 제외)
- 자동 닫힘 전 알림 발송 가능

**추천 설정:**
| 상태 | Auto-close 기간 |
|------|-----------------|
| Backlog | 6개월 |
| Todo | 사용 안 함 (의도적으로 Todo에 넣은 것) |
| In Progress | 사용 안 함 |

#### 2. Auto-Archive (자동 아카이브)

완료되거나 취소된 이슈를 일정 기간 후 자동으로 아카이브한다.

**설정:**
```
Settings → Team → Workflow → Auto-archive
→ 활성화
→ 기간 설정 (예: 3개월)
```

**동작 방식:**
- Done/Canceled 상태로 변경된 후 설정 기간이 지나면 자동 아카이브
- 아카이브된 이슈는 검색에서는 찾을 수 있지만 기본 뷰에서 숨겨짐
- 필요 시 아카이브 해제 가능

**추천 설정:** 3개월

#### 3. Auto-Close Parent (부모 이슈 자동 닫기)

모든 Sub-issues가 완료되면 부모 이슈도 자동으로 완료한다.

**설정:**
```
Settings → Team → Workflow → Auto-close parent issues
→ 활성화
```

**동작 방식:**
```
ENG-100: 인증 시스템 리팩토링 (In Progress)
├── ENG-101: JWT 로직 개선         ✅ Done
├── ENG-102: 소셜 로그인 업데이트    ✅ Done
└── ENG-103: 테스트 추가            ✅ Done

→ 모든 Sub-issues Done → ENG-100 자동으로 Done
```

---

### GitHub/GitLab PR 연동 자동화

GitHub/GitLab 통합을 설정하면 PR 상태에 따라 이슈 상태가 자동으로 변경된다.

#### 자동 상태 변경 규칙

| PR 이벤트 | 이슈 상태 변경 | 설정 |
|-----------|----------------|------|
| PR 생성 | → In Progress (또는 In Review) | 선택 가능 |
| PR에 리뷰어 요청 | → In Review | 선택 가능 |
| PR 머지 | → Done | 기본 활성화 |
| PR 닫기 (머지 없이) | 변경 없음 | - |
| 브랜치 생성 | → In Progress | 선택 가능 |

#### 연결 방식

PR이나 커밋에 이슈 식별자를 포함하면 자동으로 연결된다.

**커밋 메시지:**
```
feat: add user authentication (ENG-123)
fix: resolve login redirect issue (ENG-456)
```

**브랜치 이름:**
```
eng-123-add-user-auth
feature/ENG-123-user-authentication
```

**PR 제목 또는 본문:**
```
[ENG-123] Add user authentication system
Fixes ENG-123
Closes ENG-456
```

---

### Triage Rules 자동화

[05-triage-and-sla.md](./05-triage-and-sla.md)에서 다룬 Triage Rules도 강력한 자동화 도구다.

**복습: Triage Rules 예시**
```
IF 제목 contains "crash" OR "error"
THEN Label = Bug, Priority = High

IF 소스 = Zendesk AND 제목 contains "billing"
THEN Label = Billing, Assignee = @billing-team-lead

IF Label = "Security"
THEN Priority = Urgent, Notify = @security-team
```

---

## 💻 워크플로우 자동화 예시 7가지

### 예시 1: PR 기반 완전 자동 워크플로우

```
개발자 흐름:
1. 이슈 선택 (ENG-123)
2. 브랜치 생성: git checkout -b eng-123-feature
   → 이슈 자동으로 In Progress
3. 코딩 & 커밋: git commit -m "feat: add feature (ENG-123)"
   → 커밋이 이슈에 자동 링크
4. PR 생성
   → 이슈 자동으로 In Review
5. PR 머지
   → 이슈 자동으로 Done
```

설정:
```
Settings → Team → Integrations → GitHub
→ Mark issues as started when: Branch is created
→ Mark issues as in review when: Pull request is opened
→ Mark issues as done when: Pull request is merged
```

### 예시 2: Sentry 에러 → 자동 이슈 생성

```
흐름:
1. Sentry에서 새 에러 감지
2. Linear에 자동으로 이슈 생성 (Triage 상태)
3. Triage Rules로 자동 분류:
   - Label = Bug
   - Priority = High (에러 빈도 기반)
4. Triage 담당자가 확인 후 수락
```

### 예시 3: 고객 요청 → Zendesk → Linear

```
흐름:
1. 고객이 Zendesk에 티켓 생성
2. 지원 담당자가 Linear 이슈 생성 (Zendesk 통합)
3. Triage Rules 자동 적용:
   - Label = Customer
   - Source = Zendesk
4. 이슈 해결 시 Zendesk 티켓에 자동 반영
```

### 예시 4: 사이클 자동 관리

```
흐름:
1. 사이클 시작 → 자동으로 새 사이클 생성
2. 사이클 진행 → 팀원들이 이슈 처리
3. 사이클 종료:
   - 완료된 이슈 → Done 유지
   - 미완료 이슈 → 다음 사이클로 자동 이월
4. 다음 사이클 시작 → 반복
```

설정:
```
Settings → Team → Cycles
→ Auto-schedule: Enabled
→ Duration: 2 weeks
→ Start day: Monday
→ Carry over incomplete issues: Enabled
```

### 예시 5: Backlog 자동 정리

```
흐름:
1. 이슈가 Backlog에 6개월간 방치
2. Auto-Close가 이슈를 Canceled로 변경
3. 3개월 후 Auto-Archive가 아카이브
4. 깨끗한 Backlog 유지
```

### 예시 6: Sub-issues 완료 → 부모 자동 완료

```
흐름:
1. 부모 이슈에 Sub-issues 3개 생성
2. 팀원들이 각각 Sub-issues 완료
3. 마지막 Sub-issue 완료 시
4. 부모 이슈 자동으로 Done
```

### 예시 7: 보안 이슈 자동 에스컬레이션

```
흐름:
1. 보안 관련 이슈 생성 (제목에 "security", "vulnerability" 포함)
2. Triage Rule 자동 적용:
   - Label = Security
   - Priority = Urgent
   - Assignee = @security-lead
3. SLA 자동 적용: 첫 응답 1시간, 해결 4시간
4. SLA At Risk → 팀 리드에게 알림
5. SLA Breach → 전체 팀에 알림
```

---

### Zapier/n8n 서드파티 자동화

Linear의 내장 자동화로 부족할 때 외부 자동화 도구를 활용한다.

#### Zapier 활용 예시

```
트리거: Linear에서 이슈가 Done으로 변경
→ 액션: Slack 채널에 축하 메시지 전송

트리거: Linear에서 Urgent 이슈 생성
→ 액션: PagerDuty 인시던트 생성

트리거: Google Form 응답 제출
→ 액션: Linear에 이슈 자동 생성

트리거: Linear에서 프로젝트 완료
→ 액션: Notion에 릴리즈 노트 페이지 생성
```

#### n8n 활용 예시 (오픈소스)

```javascript
// n8n 워크플로우: Linear Webhook → Discord 알림
{
  "trigger": "Linear Webhook (이슈 상태 변경)",
  "filter": "상태가 Done으로 변경된 경우",
  "action": "Discord Webhook으로 메시지 전송",
  "message": "✅ {issue.identifier}: {issue.title} 완료!"
}
```

#### Linear API 직접 활용

복잡한 자동화는 Linear API를 직접 호출하는 스크립트로 구현할 수 있다.

```typescript
// 매일 아침 미할당 Urgent 이슈 확인 스크립트
import { LinearClient } from "@linear/sdk";

const linear = new LinearClient({ apiKey: process.env.LINEAR_API_KEY });

async function checkUnassignedUrgent() {
  const issues = await linear.issues({
    filter: {
      priority: { eq: 1 }, // Urgent
      assignee: { null: true },
      state: { type: { nin: ["completed", "canceled"] } },
    },
  });

  if (issues.nodes.length > 0) {
    // Discord/Slack에 알림 전송
    console.log(`미할당 Urgent 이슈 ${issues.nodes.length}개 발견!`);
    for (const issue of issues.nodes) {
      console.log(`- ${issue.identifier}: ${issue.title}`);
    }
  }
}

checkUnassignedUrgent();
```

---

## ✅ 체크포인트

- [ ] Auto-Close를 설정하고 Backlog 이슈 자동 정리가 동작하는가?
- [ ] Auto-Archive를 설정해 완료된 이슈가 자동 아카이브되는가?
- [ ] Auto-Close Parent를 활성화했는가?
- [ ] GitHub PR 연동으로 이슈 상태가 자동 변경되는가?
- [ ] 커밋/PR에 이슈 식별자를 포함하는 습관이 있는가?
- [ ] (Business) Triage Rules를 최소 2개 설정했는가?
- [ ] 사이클 자동 생성과 미완료 이슈 이월을 설정했는가?
- [ ] 필요한 경우 Zapier/n8n 등 외부 자동화를 구성했는가?

---

## ⚠️ 흔한 실수 & 해결법

### 실수 1: Auto-Close 기간이 너무 짧음

**문제**: 1개월로 설정하면 아직 유효한 이슈까지 닫힌다.

**해결법**: 6개월부터 시작한다. Backlog 상태만 대상으로 설정하고, Todo/In Progress는 제외한다.

### 실수 2: GitHub 연동에서 이슈 식별자 빼먹음

**문제**: 커밋 메시지에 `ENG-123`을 안 넣으면 자동 연결이 안 된다.

**해결법**: 커밋 메시지 컨벤션을 정한다. Git hook으로 브랜치 이름에서 이슈 번호를 자동 추출하는 것도 방법이다.

```bash
# .git/hooks/prepare-commit-msg 예시
BRANCH_NAME=$(git rev-parse --abbrev-ref HEAD)
ISSUE=$(echo "$BRANCH_NAME" | grep -oE '[A-Z]+-[0-9]+')
if [ -n "$ISSUE" ]; then
  echo "($ISSUE)" >> "$1"
fi
```

### 실수 3: 자동화 규칙 간 충돌

**문제**: Triage Rule A가 Priority를 High로 설정하고, Rule B가 같은 이슈의 Priority를 Low로 설정한다.

**해결법**: 규칙의 우선순위를 정한다. 더 구체적인 조건의 규칙이 먼저 적용되도록 한다. 규칙을 문서화한다.

### 실수 4: 너무 많은 자동화

**문제**: 자동화가 20개 이상이면 예상치 못한 동작이 발생한다.

**해결법**: 자동화는 핵심적인 것만 설정한다. "이게 자동화가 아니라 수동이면 몇 분이 걸리는가?"를 기준으로 ROI를 판단한다.

### 실수 5: 자동화 테스트를 안 함

**문제**: Zapier/n8n 워크플로우를 설정하고 테스트 없이 배포하면 예상치 못한 결과가 발생할 수 있다.

**해결법**: 항상 테스트 이슈로 먼저 동작을 확인한다. 외부 자동화는 에러 알림을 설정한다.

---

## 🔗 더 알아보기

- [Linear Docs - Automation](https://linear.app/docs/automation)
- [Linear Docs - GitHub Integration](https://linear.app/docs/github)
- [Linear Docs - Triage Rules](https://linear.app/docs/triage#triage-rules)
- [Linear Method - Automate what you can](https://linear.app/method/automate)
- [Zapier - Linear Integrations](https://zapier.com/apps/linear/integrations)

---

## 다음 단계

자동화를 설정했다면 [07-api-and-sdk.md](./07-api-and-sdk.md)에서 GraphQL API와 SDK를 깊이 배우자.
