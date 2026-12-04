---
name: orchestrator-scope
description: 오케스트레이터 범위 — 카드는 사용자의 LLM 도구가 만들고, 오케스트레이터는 카드의 예상 토큰으로 Claude만 헤드리스 배정·실제 토큰 기록(실행부는 인터페이스)
metadata:
  type: project
---

태스크 카드는 오케스트레이터가 만들지 않는다. 사용자가 쓰는 LLM 도구(지금은 Claude + claude-rails)가 backlog.md 카드를 만든다.
오케스트레이터는 카드 본문 `## Token Budget` 섹션의 예상 토큰(`in=N out=M`)을 읽고, 정책으로 모델을 골라 Claude Code만 헤드리스로 띄운다.
끝나면 git-trail 커밋 트레일러로 실제 토큰을 합산해 카드에 기록한다. 다른 코딩 에이전트 지원은 원래 의도가 아니므로 하지 않되,
에이전트 실행부(AgentRunner)만 인터페이스로 분리해 둔다.

**Why:** 유저 2026-10-03 — "태스크 카드는 오케스트레이터가 만들지 않고, 사용자가 사용하는 llm 도구가 만드는 것", 다중 제품 확장은 "처음 의도와 달라. 줄일까".
**How to apply:** 다른 제품 어댑터·커밋 대행을 계획에 넣지 않는다. 라벨은 분류용이라 값 저장에 쓰지 않는다. 관련: [[token-measurement-git-logbook]]
