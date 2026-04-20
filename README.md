# team-tooling-guide

**Linear + GitHub + Discord** 를 하나의 팀 생산성 스택으로 엮는 통합 아키텍처 가이드.

실제 팀(얼추마당, 6명)에서 셋업하면서 만든 심층 스터디 자료 + 연동 설정 + Claude Code 자동화 패턴을 정리했다.

---

## 왜 이 조합인가

```
┌──────────────┐     이슈 → PR 자동 연결     ┌──────────────┐
│              │ ◀══════════════════════════▶ │              │
│    Linear    │     PR 머지 → 이슈 Close    │    GitHub    │
│   (계획)     │                              │   (코드)     │
│              │                              │              │
└──────┬───────┘                              └──────┬───────┘
       │                                             │
       │ 이슈 변경 알림                               │ PR/배포 알림
       │ Slash Command                              │ Webhook
       │                                             │
       ▼                                             ▼
┌─────────────────────────────────────────────────────────────┐
│                        Discord                               │
│                      (소통 허브)                              │
│                                                             │
│  #linear-updates    #github-deploys    #general             │
│  이슈 생성/완료 알림  PR/배포 알림       팀 소통              │
└─────────────────────────────────────────────────────────────┘
```

- **Linear**: 뭘 할 건지 계획 (Issues, Projects, Cycles)
- **GitHub**: 코드를 어떻게 만들 건지 (Repos, PRs, Actions)
- **Discord**: 누가 무슨 말을 할 건지 (Channels, Threads, Bots)
- **세 도구의 연결점**: Webhook, API, OAuth2, MCP

---

## 이 레포의 구조

```
team-tooling-guide/
├── linear/                     # Linear 완전 정복 (14개 문서)
│   ├── README.md               # 5일 학습 플랜
│   ├── 01-overview.md          # 핵심 개념 총정리
│   ├── 02-ecosystem.md         # 생태계, 경쟁 도구 비교, 가격
│   ├── 03-references.md        # 공식 문서, 학습 자료
│   ├── 04-learning/
│   │   ├── 01-workspace-and-teams.md
│   │   ├── 02-issues-and-workflows.md
│   │   ├── 03-projects-and-cycles.md
│   │   ├── 04-initiatives-and-views.md
│   │   ├── 05-triage-and-sla.md
│   │   ├── 06-automation.md           # ⭐ 자동화 규칙
│   │   ├── 07-api-and-sdk.md          # ⭐ GraphQL API
│   │   └── 08-integrations.md         # ⭐ GitHub/Discord 연동
│   ├── 05-projects.md          # 미니 프로젝트
│   └── cheatsheet.md           # 단축키, API 빠른 참조
│
├── discord/                    # Discord 심화 학습 (14개 문서)
│   ├── README.md               # 5일 학습 플랜
│   ├── 01-overview.md          # 핵심 개념
│   ├── 02-ecosystem.md         # 생태계, 기술 스택
│   ├── 03-references.md        # 공식 문서, 도구
│   ├── 04-learning/
│   │   ├── 01-server-structure.md
│   │   ├── 02-roles-and-permissions.md
│   │   ├── 03-bot-development-basics.md  # ⭐ 봇 개발
│   │   ├── 04-slash-commands.md          # ⭐ Slash Command
│   │   ├── 05-api-and-webhooks.md        # ⭐ API/Webhook
│   │   ├── 06-oauth2-and-auth.md         # ⭐ OAuth2
│   │   ├── 07-automation-and-integrations.md # ⭐ Linear/GitHub 연동
│   │   └── 08-team-operations.md
│   ├── 05-projects.md          # 미니 프로젝트
│   └── cheatsheet.md           # 마크다운, API 빠른 참조
│
├── integration/                # 통합 아키텍처
│   ├── architecture.md         # 3도구 연동 전체 아키텍처
│   ├── setup-guide.md          # 실전 셋업 순서
│   └── event-flow.md           # 이벤트 흐름 (어떤 액션이 어떤 알림을 트리거하는지)
│
├── claude-setup/               # Claude Code 자동화 연동
│   ├── linear-sync.md          # Linear 동기화 에이전트
│   ├── sync-linear.md          # Linear 동기화 스킬
│   └── mcp-config-example.md   # MCP 서버 설정 예시
│
└── README.md                   # 이 파일
```

---

## 핵심 연동 포인트 (빠른 참조)

### Linear ↔ GitHub

| 기능 | 방향 | 설정 위치 |
|---|---|---|
| 이슈 → 브랜치 이름 자동 생성 | Linear → GitHub | Linear 이슈 상세 "Copy branch name" |
| 커밋 메시지에 이슈 ID → 자동 링크 | GitHub → Linear | `git commit -m "feat: ... (ENG-123)"` |
| PR 머지 → 이슈 상태 변경 | GitHub → Linear | Linear Settings > GitHub > Auto-close |
| PR 리뷰 상태 → Linear 표시 | GitHub → Linear | 네이티브 통합 (자동) |

**상세**: [linear/04-learning/08-integrations.md](linear/04-learning/08-integrations.md)

### Linear ↔ Discord

| 기능 | 방향 | 설정 위치 |
|---|---|---|
| 이슈 생성/변경 → 채널 알림 | Linear → Discord | Linear Settings > Discord > Connect |
| `/linear create` → Discord에서 이슈 생성 | Discord → Linear | Linear Bot Slash Command |
| 프로젝트 상태 업데이트 알림 | Linear → Discord | 알림 범위 설정 (팀/프로젝트/라벨) |

**상세**: [discord/04-learning/07-automation-and-integrations.md](discord/04-learning/07-automation-and-integrations.md)

### GitHub ↔ Discord

| 기능 | 방향 | 설정 위치 |
|---|---|---|
| PR/Push/배포 → 채널 알림 | GitHub → Discord | GitHub Webhook → Discord Webhook URL |
| GitHub Actions 결과 → 채널 알림 | GitHub → Discord | Actions workflow + Discord webhook step |
| `/github issue` → Discord에서 이슈 생성 | Discord → GitHub | GitHub Bot 또는 커스텀 봇 |

**상세**: [discord/04-learning/05-api-and-webhooks.md](discord/04-learning/05-api-and-webhooks.md)

---

## 학습 순서 (권장)

### Week 1: 개별 도구 익히기
1. **Day 1~2**: [linear/README.md](linear/README.md) → Linear 기초 + 이슈/워크플로우
2. **Day 3~4**: [discord/README.md](discord/README.md) → Discord 기초 + 봇 개발
3. **Day 5**: GitHub Actions 기초 (별도 자료 참고)

### Week 2: 통합하기
4. **Day 6**: [integration/architecture.md](integration/architecture.md) → 전체 연동 아키텍처 이해
5. **Day 7**: [integration/setup-guide.md](integration/setup-guide.md) → 실전 셋업
6. **Day 8**: [integration/event-flow.md](integration/event-flow.md) → 이벤트 흐름 설계
7. **Day 9~10**: [claude-setup/](claude-setup/) → Claude Code 연동으로 자동화 강화

---

## 사전 준비

- Linear 계정 (Free 플랜 OK)
- GitHub 계정 + 테스트 레포
- Discord 계정 + 관리 권한이 있는 테스트 서버
- Node.js 18+ (봇 개발용)
- Claude Code (AI 자동화 연동, 선택)
