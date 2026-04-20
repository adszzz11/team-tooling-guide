---
title: "이벤트 흐름 — 어떤 액션이 어떤 결과를 만드는가"
category: engineering
created: 2026-04-21
updated: 2026-04-21
author: "Simon"
status: draft
---

# 이벤트 흐름

팀이 일상적으로 하는 행동이 3개 도구에 어떻게 전파되는지 정리.

---

## 이벤트 맵 (전체)

| # | 트리거 (누가 뭘 하면) | Linear | GitHub | Discord |
|---|---|---|---|---|
| 1 | Linear에서 이슈 생성 | 이슈 생성됨 | — | #linear-updates 알림 |
| 2 | Linear에서 이슈 담당자 지정 | 담당자 업데이트 | — | #linear-updates 알림 |
| 3 | Linear에서 "Copy branch name" 클릭 | — | (사용자가 수동으로 브랜치 생성) | — |
| 4 | GitHub에서 커밋 (메시지에 ENG-123) | 이슈에 커밋 링크 표시 | 커밋 기록 | — |
| 5 | GitHub에서 PR 생성 (제목에 ENG-123) | 이슈 상태 → In Review | PR 생성됨 | #github-prs 알림 |
| 6 | GitHub에서 PR 리뷰 승인 | 이슈에 리뷰 상태 표시 | 리뷰 승인 | — |
| 7 | GitHub에서 PR 머지 | 이슈 상태 → Done | 머지됨 | #github-deploys 알림 |
| 8 | GitHub Actions 성공/실패 | — | 워크플로우 결과 | #ci-results 알림 |
| 9 | Linear에서 프로젝트 상태 변경 | 프로젝트 업데이트 | — | #linear-updates 알림 |
| 10 | Discord에서 `/linear create "제목"` | 이슈 생성됨 | — | 생성 확인 메시지 |
| 11 | Claude `/sync-linear` 실행 | — | — | (문서 생성, 수동 공유 가능) |

---

## 상세 시퀀스

### 시퀀스 A: 기능 개발 (가장 흔한 플로우)

```
[PM/리드]                    [개발자]                    [시스템]
─────────                    ─────────                   ─────────
Linear: 이슈 생성
  (ENG-123: "인증 구현")
                                                         → Discord 알림
                             Linear: 이슈 할당받음
                             Linear: "Copy branch name"
                             
                             GitHub: 브랜치 생성
                             GitHub: 코드 작성 + 커밋
                               (feat: auth (ENG-123))
                                                         → Linear: 커밋 링크
                             GitHub: PR 생성
                                                         → Linear: In Review
                                                         → Discord: PR 알림
[리뷰어]
GitHub: 리뷰 승인
                             GitHub: PR 머지
                                                         → Linear: Done
                                                         → Discord: 머지 알림
```

### 시퀀스 B: 버그 리포트 (Discord → Linear)

```
[팀원]                       [시스템]                    [개발자]
─────────                    ─────────                   ─────────
Discord: "로그인 안 돼요"
Discord: /linear create 
  "로그인 실패 버그"
                             Linear: 이슈 자동 생성
                             Discord: "ENG-456 생성됨" 응답
                             
                                                         Linear: 이슈 확인
                                                         (이하 시퀀스 A와 동일)
```

### 시퀀스 C: 배포 알림

```
[개발자]                     [시스템]
─────────                    ─────────
GitHub: main에 PR 머지       
                             GitHub Actions: 빌드 시작
                             GitHub Actions: 테스트 실행
                             GitHub Actions: 배포 완료
                             → Discord #ci-results: "✅ 배포 성공"
                             
                             (실패 시)
                             → Discord #ci-results: "❌ 빌드 실패"
                             → (개발자에게 멘션)
```

---

## 알림 필터 설계

### 과도한 알림 방지 기준

| 채널 | 수신 이벤트 | 제외 이벤트 |
|---|---|---|
| #linear-updates | 이슈 생성, 상태 변경, 담당자 변경 | 코멘트, 라벨 변경 |
| #github-prs | PR 생성, PR 머지 | 커밋, 리뷰 코멘트 |
| #github-deploys | main 머지, 릴리즈 생성 | feature 브랜치 푸시 |
| #ci-results | 실패만 (성공은 무시하거나 하루 1회 요약) | 모든 성공 알림 |

### 팀 규모별 권장

| 팀 규모 | 채널 수 | 알림 수준 |
|---|---|---|
| 2~3명 | 1개 (#project) | 모든 이벤트 통합 |
| 4~6명 | 2~3개 | Linear + GitHub 분리 |
| 7명+ | 4~5개 | 상세 분리 + 요약 채널 |

---

## 자동화 확장 아이디어

### 즉시 구현 가능

- [ ] GitHub Actions에서 Discord Webhook으로 빌드 결과 전송
- [ ] Linear 이슈 닫힐 때 Discord에 "🎉 ENG-123 완료!" 축하 메시지
- [ ] 매일 아침 봇이 Discord에 "오늘 할 일" 요약 발송 (Linear API 조회)

### 중기 (커스텀 봇 필요)

- [ ] Discord에서 `/standup` 입력하면 각자 어제/오늘/블로커 수집 → Linear에 기록
- [ ] PR이 24시간 넘게 리뷰 안 되면 Discord에서 리뷰어 멘션
- [ ] Sprint 마감 3일 전 자동 리마인더

### 장기 (복잡한 연동)

- [ ] Linear Cycle 종료 시 자동 릴리즈 노트 생성 → GitHub Release + Discord 공유
- [ ] 이슈 SLA 위반 시 자동 에스컬레이션 (Discord DM + Linear 우선순위 상향)
