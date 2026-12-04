---
name: feedback-one-card-per-repo
description: "every change in a backlog repo gets its own card in that repo — no bundling into a later card, no hook exemption, even for a chmod or one doc line"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 69deb7c6-da2d-47a4-869b-e47cca0c76b5
  modified: 2026-11-29T08:58:30.607Z
---

저장소마다 카드를 한 장씩 만든다(2026-11-29 유저: "저장소마다 카드를 한장씩 만드는 규칙을 고정해").
여러 저장소에 걸친 일은 저장소별 카드로 나누고(예: TASK-78 agile-hooks + TASK-9 upkeep), 실행 권한 하나 · 문서 한 줄 같은 작은 변경도 그 저장소의 카드로 처리한다.

**Why:** backlog 프로젝트는 task/<ID> 브랜치에서만 커밋된다. 나중 카드에 묶거나 훅 예외를 만드는 대신 카드 단위 기록을 지킨다. 내가 "다음 카드에 묶기"를 추천했을 때 유저가 이 규칙으로 정했다.

**How to apply:** 백로그 저장소에서 커밋할 변경이 생기면 그 저장소에 draft → 승격 → Plan-Approved 서명 순으로 카드를 만든다. 묶기 · 예외는 제안하지 않는다. 백로그가 아닌 저장소(.github-profile)는 일반 브랜치 + PR. 관련: [[project-agent-repo-split]]
