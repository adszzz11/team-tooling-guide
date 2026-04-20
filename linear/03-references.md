---
title: "Linear 참고 자료 모음"
category: engineering
created: 2026-03-05
updated: 2026-03-05
author: "얼추마당"
status: draft
---

# 03. Linear 참고 자료 모음

학습 레벨 분류:
- 🟢 입문: Linear을 처음 쓰는 사람
- 🟡 중급: 기본 사용은 하지만 더 깊이 알고 싶은 사람
- 🔴 고급: API, 자동화, 대규모 팀 운영

---

## 공식 문서

| 자료 | URL | 설명 |
|------|-----|------|
| **Linear Docs** | https://linear.app/docs | 공식 사용 가이드 전체 |
| **Developers** | https://developers.linear.app | API 문서, SDK, Webhooks |
| **Linear Method** | https://linear.app/method | Linear이 제안하는 프로젝트 관리 방법론 |
| **Changelog** | https://linear.app/changelog | 기능 업데이트 기록 |
| **Start Guide** | https://linear.app/docs/start-guide | 신규 사용자 시작 가이드 |
| **Status** | https://linearstatus.com | Linear 서비스 상태 모니터링 |
| **Apollo Studio** | https://studio.apollographql.com/public/Linear-API/variant/current/home | GraphQL API 스키마 탐색기 |
| **Linear README** | https://linear.app/readme | 제품 소개 및 철학 |

---

## 추천 학습 자료

### 🟢 입문

| 자료 | 유형 | 설명 |
|------|------|------|
| [Linear Start Guide](https://linear.app/docs/start-guide) | 문서 | 공식 시작 가이드, 기본 개념과 설정 |
| [Linear YouTube - Getting Started](https://www.youtube.com/@linear) | 영상 | 공식 튜토리얼 영상 |
| [Linear Method - Introduction](https://linear.app/method/introduction) | 문서 | Linear의 프로젝트 관리 철학 입문 |

### 🟡 중급

| 자료 | 유형 | 설명 |
|------|------|------|
| [Linear Docs - Triage](https://linear.app/docs/triage) | 문서 | Triage 워크플로우 상세 가이드 |
| [Linear Docs - Projects](https://linear.app/docs/projects) | 문서 | 프로젝트 관리 심화 |
| [Linear Docs - Cycles](https://linear.app/docs/cycles) | 문서 | 사이클 운영 가이드 |
| [Linear Docs - Integrations](https://linear.app/docs/integrations) | 문서 | 통합 설정 가이드 |
| [Linear Method - Practices](https://linear.app/method/practices) | 문서 | 팀 운영 모범 사례 |

### 🔴 고급

| 자료 | 유형 | 설명 |
|------|------|------|
| [Linear API Reference](https://developers.linear.app/docs) | 문서 | GraphQL API 전체 레퍼런스 |
| [Linear SDK (@linear/sdk)](https://developers.linear.app/docs/sdk/getting-started) | 문서 | TypeScript SDK 사용법 |
| [Linear Webhooks](https://developers.linear.app/docs/webhooks) | 문서 | Webhook 설정 및 보안 |
| [Linear OAuth](https://developers.linear.app/docs/oauth/authentication) | 문서 | OAuth2 인증 흐름 |

---

## 한국어 리소스

### 블로그 & 아티클

| 자료 | 플랫폼 | 주요 내용 |
|------|--------|-----------|
| "Linear를 써야 하는 이유" | Brunch | Linear 도입 경험기, Jira 비교 |
| "스타트업 이슈 트래커 비교" | Velog | Linear vs Jira vs Notion 비교 |
| "Linear Method로 팀 생산성 높이기" | Medium (Korean) | Linear Method 실전 적용기 |
| "Linear API 활용기" | Velog | API를 활용한 자동화 사례 |
| "Moba Works의 Linear 사용기" | Moba Works 블로그 | 실제 스타트업 도입 사례 |
| "프로덕트 팀의 Linear 활용법" | Careerly | PM/PO 관점의 Linear 활용 |
| "Linear로 프로젝트 관리하기" | WikiDocs | 단계별 튜토리얼 |

> 한국어 자료는 시간이 지남에 따라 링크가 변경될 수 있다. 검색 시 "Linear 사용기", "Linear 후기", "Linear 도입" 키워드를 활용하자.

---

## GitHub 리소스

| 저장소 | URL | 설명 |
|--------|-----|------|
| **linear/linear** | https://github.com/linear/linear | Linear TypeScript SDK 공식 저장소 |
| **linear/sdk** | npm: `@linear/sdk` | 공식 TypeScript/JavaScript SDK |
| **awesome-linear** | GitHub 검색 | Linear 관련 도구/통합 모음 |
| **linear-cli** | GitHub 검색 | 비공식 CLI 도구들 |

### SDK 설치

```bash
npm install @linear/sdk
# 또는
yarn add @linear/sdk
# 또는
pnpm add @linear/sdk
```

---

## 커뮤니티

| 채널 | URL | 설명 |
|------|-----|------|
| **Linear Community (Slack)** | Linear 앱 내 링크 | 공식 Slack 커뮤니티, 질문/답변, 피드백 |
| **Twitter/X** | https://x.com/linear | 공식 계정, 업데이트 소식 |
| **YouTube** | https://www.youtube.com/@linear | 공식 채널, 튜토리얼/업데이트 영상 |
| **LinkedIn** | https://www.linkedin.com/company/linearapp | 채용, 회사 소식 |

---

## 관련 도서 & 방법론

Linear을 더 잘 쓰기 위해 참고할 만한 방법론들:

| 자료 | 유형 | 관련성 |
|------|------|--------|
| Shape Up (Basecamp) | 온라인 책 (무료) | Cycles/Projects 운영에 참고 |
| Scrum Guide | 온라인 문서 | Cycles 개념의 원형인 Sprint 이해 |
| Kanban (David Anderson) | 책 | Board 뷰 활용, WIP 제한 개념 |
| The Phoenix Project | 책 | DevOps/워크플로우 이해 |

---

## 다음 단계

자료를 확인했다면 [04-learning/01-workspace-and-teams.md](./04-learning/01-workspace-and-teams.md)부터 실습을 시작하자.
