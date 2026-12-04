---
name: feedback-latest-doc-wins
description: When backlog documents (decisions, drafts, docs) conflict, the most recently dated one prevails — not just among decisions.
metadata:
  type: feedback
---

문서끼리 충돌하면 가장 최근 날짜의 문서를 우선한다 — decision끼리만이 아니라 draft·doc도 포함.

**Why:** 2026-10-03 유저 지시. decision-19(09-25, Signed-off-by 제거)와 DRAFT-19(09-26, Signed-off-by 대조 검사)가 충돌했을 때 "가장 최근 문서를 우선한다"고 답함 → Signed-off-by 유지, decision-25에 대체 기록.

**How to apply:** 충돌을 발견하면 날짜를 비교해 최근 쪽을 따르고, 대체된 조항은 새 decision(또는 진행 중 task의 decision)에 명시적으로 기록한다(decision CLI에 상태 변경이 없으므로).
