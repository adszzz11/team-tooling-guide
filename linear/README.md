---
title: "Linear 완전 정복 스터디 가이드"
category: engineering
created: 2026-03-05
updated: 2026-03-05
author: "얼추마당"
status: draft
---

# Linear 완전 정복 스터디 가이드

> **Linear은 빠르고 직관적인 프로젝트 관리 도구로, 소프트웨어 팀의 이슈 트래킹과 프로젝트 관리를 위해 설계되었다.**

## 3줄 요약

1. Linear은 키보드 중심의 빠른 UX와 오프라인 우선 아키텍처로, 개발 팀이 이슈 관리에 드는 마찰을 최소화한다.
2. Issues, Projects, Cycles, Initiatives라는 4단계 계층 구조로 개별 작업부터 전략적 목표까지 체계적으로 관리할 수 있다.
3. GraphQL API, Webhooks, 그리고 GitHub/Discord/Slack 등 다양한 통합을 통해 팀의 기존 워크플로우에 자연스럽게 녹아든다.

## 핵심 키워드

`#이슈트래킹` `#프로젝트관리` `#GraphQL` `#Cycles` `#Initiatives` `#워크플로우자동화` `#Triage` `#SLA` `#Discord통합` `#GitHub통합` `#LinearMethod`

---

## Quick Start - Linear 시작하기 30초 가이드

```
1. https://linear.app 접속 → 워크스페이스 생성 (또는 초대 링크로 참여)
2. 첫 번째 팀 생성 → 팀 식별자 설정 (예: ENG, DES, OPS)
3. 이슈 생성: 단축키 C → 제목 입력 → 우선순위/담당자 지정 → Enter
```

이게 끝이다. 나머지는 아래 가이드를 따라가며 익히면 된다.

---

## 전체 목차

| # | 파일 | 설명 |
|---|------|------|
| 0 | [README.md](./README.md) | 스터디 가이드 소개 및 학습 플랜 (현재 문서) |
| 1 | [01-overview.md](./01-overview.md) | Linear 핵심 개념 총정리 |
| 2 | [02-ecosystem.md](./02-ecosystem.md) | 생태계, 경쟁 도구 비교, 가격 정책 |
| 3 | [03-references.md](./03-references.md) | 공식 문서, 학습 자료, 커뮤니티 |
| 4-1 | [04-learning/01-workspace-and-teams.md](./04-learning/01-workspace-and-teams.md) | 워크스페이스와 팀 구조 설계 |
| 4-2 | [04-learning/02-issues-and-workflows.md](./04-learning/02-issues-and-workflows.md) | 이슈 관리와 워크플로우 |
| 4-3 | [04-learning/03-projects-and-cycles.md](./04-learning/03-projects-and-cycles.md) | 프로젝트와 사이클 운영 |
| 4-4 | [04-learning/04-initiatives-and-views.md](./04-learning/04-initiatives-and-views.md) | 이니셔티브와 커스텀 뷰 |
| 4-5 | [04-learning/05-triage-and-sla.md](./04-learning/05-triage-and-sla.md) | Triage 워크플로우와 SLA |
| 4-6 | [04-learning/06-automation.md](./04-learning/06-automation.md) | 자동화 설정과 활용 |
| 4-7 | [04-learning/07-api-and-sdk.md](./04-learning/07-api-and-sdk.md) | GraphQL API와 SDK |
| 4-8 | [04-learning/08-integrations.md](./04-learning/08-integrations.md) | 외부 서비스 통합 |
| 5 | [05-projects.md](./05-projects.md) | 실전 미니 프로젝트 |
| 6 | [cheatsheet.md](./cheatsheet.md) | 치트시트 (단축키, API, 빠른 참조) |

---

## 학습 플랜

### Day 1: 기초 다지기

- [01-overview.md](./01-overview.md) 읽기 - Linear의 전체 구조와 핵심 개념 파악
- [02-ecosystem.md](./02-ecosystem.md) 읽기 - 생태계와 포지셔닝 이해
- [04-learning/01-workspace-and-teams.md](./04-learning/01-workspace-and-teams.md) 실습 - 워크스페이스와 팀 설정
- **실습**: 워크스페이스 만들고 팀 1개 생성, 멤버 초대

### Day 2: 이슈와 워크플로우

- [04-learning/02-issues-and-workflows.md](./04-learning/02-issues-and-workflows.md) 실습 - 이슈 생성과 관리
- [04-learning/03-projects-and-cycles.md](./04-learning/03-projects-and-cycles.md) 실습 - 프로젝트와 사이클 운영
- [cheatsheet.md](./cheatsheet.md)의 단축키 섹션 암기
- **실습**: 이슈 10개 만들고 프로젝트에 묶기, 2주 사이클 생성

### Day 3: 전략적 관리와 뷰

- [04-learning/04-initiatives-and-views.md](./04-learning/04-initiatives-and-views.md) 실습 - 이니셔티브와 커스텀 뷰
- [04-learning/05-triage-and-sla.md](./04-learning/05-triage-and-sla.md) 실습 - Triage와 SLA 설정
- **실습**: 이니셔티브 생성, 커스텀 뷰 3개 만들기, Triage 설정

### Day 4: 자동화와 통합

- [04-learning/06-automation.md](./04-learning/06-automation.md) 실습 - 자동화 규칙 설정
- [04-learning/08-integrations.md](./04-learning/08-integrations.md) 실습 - GitHub, Discord 통합
- **실습**: GitHub PR 연동 설정, Discord 알림 연결

### Day 5: API와 실전 프로젝트

- [04-learning/07-api-and-sdk.md](./04-learning/07-api-and-sdk.md) 실습 - API와 SDK 활용
- [05-projects.md](./05-projects.md) - 미니 프로젝트 도전
- [03-references.md](./03-references.md)에서 추가 학습 자료 탐색
- **실습**: API Key 발급, SDK로 이슈 생성 스크립트 작성

---

## 사전 요구 사항

- Linear 계정 (Free 플랜도 가능)
- 기본적인 프로젝트 관리 경험
- API 실습을 위한 Node.js 환경 (Day 5)
- GitHub 계정 (통합 실습)
- Discord 서버 관리 권한 (통합 실습)
