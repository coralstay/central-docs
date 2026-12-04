---
name: feedback-latest-doc-wins
description: "When backlog documents (decisions, drafts, docs) conflict, the most recently dated one prevails — not just among decisions."
metadata:
  node_type: memory
  type: feedback
  originSessionId: e42ac6e9-6a58-4ac1-b88b-dfb2838eeb89
  modified: 2026-10-03T12:49:09.678Z
---

문서끼리 충돌하면 가장 최근 날짜의 문서를 우선한다 — decision끼리만이 아니라 draft·doc도 포함.

**Why:** 2026-10-03 유저 지시. decision-19(09-25, Signed-off-by 제거)와 DRAFT-19(09-26, Signed-off-by 대조 검사)가 충돌했을 때 "가장 최근 문서를 우선한다"고 답함 → Signed-off-by 유지, decision-25에 대체 기록.

**How to apply:** 충돌을 발견하면 날짜를 비교해 최근 쪽을 따르고, 대체된 조항은 새 decision(또는 진행 중 task의 decision)에 명시적으로 기록한다(decision CLI에 상태 변경이 없으므로). 규칙 적용 결과가 유저가 예전에 정한 것을 뒤집으면(예: "지운다"→"남긴다") 그 구체적 결과를 유저에게 한 줄로 짚어 준다 — 같은 날 유저가 "Signed-off-by 지웠는데 왜 남아 있나"고 물었다. 결과적으로 유저는 유지를 직접 확정했다(decision-28).
