---
name: check-two-levels-up
description: Before reviewing any backlog leaf task, always read its parent task and grandparent (milestone) in backlog.md CLI first
metadata:
  type: feedback
---

리뷰를 진행하기 전에 leaf task 하나만 보고 판단하지 않는다. **반드시** 그 task의 상위 2뎁스
(부모 task, 그리고 그 위 마일스톤 또는 조부모 task)까지 `backlog task view`/`backlog milestone`
등으로 확인한 뒤에 리뷰를 시작한다.

**Why**: 사용자가 명시적으로 "상위 2뎁스는 반드시 확인하고 리뷰를 진행해, 무조건이야"라고 지시함
(2026-09-11). leaf task의 AC/설명만 보면 왜 이렇게 스코프가 좁혀졌는지, 이 파일이 상위 task의
어떤 목적에 기여하는지 맥락을 놓치기 쉽다 — 예: TASK-3.1의 btree_gist AC 이연 판단처럼, 상위
task/마일스톤 맥락 없이는 "왜 이 AC를 스킵했는지"를 리뷰어가 오판할 수 있음.

**How to apply**: [[review-gate-workflow]]에 따라 리뷰할 때, leaf task(예: TASK-1.4) →
부모 task(TASK-1) → 마일스톤(m-1) 순으로 `backlog task view <ID> --plain`,
`backlog milestone list`/`view` 등으로 먼저 읽는다. 이미 [[plan-v1-invariants]]로 기획
전체 맥락은 확보돼 있지만, 그것과 별개로 backlog CLI 상의 실제 부모/마일스톤 메타데이터(마일스톤
배정, 부모 task의 AC/설명)도 매번 직접 확인해야 한다 — 문서 캐시(메모리)만 믿고 CLI 조회를
생략하지 않는다.
