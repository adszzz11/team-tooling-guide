# sync-linear

Linear 워크스페이스의 현재 상태를 요약하고 문서와 동기화한다.

## Trigger
다음 상황에서 이 스킬을 사용:
- "linear 동기화", "리니어 싱크", "linear sync"
- "프로젝트 현황", "이니셔티브 상태"
- "linear 상태 업데이트"

## Instructions

### 실행 순서

1. **Linear 팀 확인**
   - `list_teams`: 얼추마당 팀 조회
   - 팀이 없으면 사용자에게 알림

2. **Linear 상태 수집**
   - `list_initiatives`: 모든 이니셔티브와 진행률 조회
   - `list_projects`: 프로젝트별 상태 조회
   - `list_issues`: 최근 업데이트된 이슈 조회 (updatedAt: -P7D)

3. **현황 요약 생성**
   ```markdown
   ---
   title: "Linear 현황 요약"
   category: operations
   created: {today}
   updated: {today}
   author: "Claude"
   status: published
   ---

   # Linear 현황 요약 ({date})

   ## 이니셔티브 현황
   | 이니셔티브 | 상태 | 진행률 | 목표일 |
   |---|---|---|---|
   | ... | ... | ... | ... |

   ## 프로젝트 현황
   ...

   ## 최근 이슈 활동
   ...
   ```

4. **문서 업데이트**
   - `docs/operations/` 에 현황 요약 저장
   - 기존 문서의 outdated 정보 식별 및 보고

5. **결과 보고**
   - 변경 사항 요약
   - 주의가 필요한 항목 하이라이트
