---
title: "Claude Code MCP 서버 설정 예시"
category: engineering
created: 2026-04-21
updated: 2026-04-21
author: "Simon"
status: draft
---

# Claude Code MCP 서버 설정 예시

Claude Code에서 외부 도구(Linear, GitHub 등)를 직접 호출하기 위한 MCP(Model Context Protocol) 설정.

---

## .mcp.json 예시

프로젝트 루트에 `.mcp.json` 파일 생성:

```json
{
  "mcpServers": {
    "linear": {
      "type": "stdio",
      "command": "linear-mcp-server",
      "env": {
        "LINEAR_API_KEY": "lin_api_xxxxxxxxxxxxxxxxxxxx"
      }
    }
  }
}
```

---

## 설치 방법

### linear-mcp-server

```bash
# macOS (Homebrew)
brew install linear-mcp-server

# 또는 npm 글로벌 설치
npm install -g @anthropic/linear-mcp-server
```

### API Key 발급

```
Linear > Settings > Account > API > Personal API keys
> "Create key" > 이름 입력 > 생성 > 키 복사
```

---

## 사용 가능한 도구 (Linear MCP)

| 도구 | 설명 |
|---|---|
| `linear_search_issues` | 이슈 검색 |
| `linear_create_issue` | 이슈 생성 |
| `linear_update_issue` | 이슈 상태/담당자/우선순위 변경 |
| `linear_get_user_issues` | 특정 사용자의 이슈 목록 |
| `linear_add_comment` | 이슈에 코멘트 추가 |

---

## 보안 주의사항

1. **`.mcp.json`을 `.gitignore`에 추가** (API 키 포함 시)
2. API Key는 **최소 권한**으로 발급
3. 팀 공유 시 환경 변수로 분리:

```json
{
  "mcpServers": {
    "linear": {
      "type": "stdio",
      "command": "linear-mcp-server",
      "env": {
        "LINEAR_API_KEY": "${LINEAR_API_KEY}"
      }
    }
  }
}
```

그리고 `.env`에:
```
LINEAR_API_KEY=lin_api_xxxxxxxxxxxxxxxxxxxx
```

---

## Claude Code에서 활용 예시

```
# 프롬프트 예시
"Linear에서 이번 주 내 이슈 현황 조회해줘"
"ENG-123 이슈 상태를 Done으로 변경해줘"
"버그 라벨이 붙은 이슈 검색해줘"
"/sync-linear"  ← 스킬 호출 (현황 문서 자동 생성)
```
