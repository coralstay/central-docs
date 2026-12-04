---
name: workflow-decisions-2026-10-12
description: "2026-10-12 유저 결정 — 단계별 커밋(push 없음), 승격마다 작업 순서 파일, SOAP+AC+DoD 계획, Plan-Review-Go, RGR, API 예외는 PRG"
metadata:
  node_type: memory
  type: project
  originSessionId: 0dd95e0d-8341-444f-a4d3-3cff44bc3661
  modified: 2026-10-12T04:48:12.707Z
---

2026-10-12 유저 결정 (아직 draft 상태, 훅 구현 전):
- 카드 생애주기 단계마다 커밋만 한다. push는 하지 않는다(main 직접 push는 pre_git_safety_check가 막음).
- draft가 승격될 때마다 `--dep`로 의존을 정리하고, 순차 · 병렬 작업 순서 파일(backlog/work-order.md 예정)을 만들어 커밋한다.
- 구현 계획은 SOAP 노트(Subjective · Objective · Assessment · Plan) + AC + DoD 형식. backlog --plan에 항상 채우고, 예약 제목 `### Subjective` · `### Objective` · `### Assessment` · `### Plan`(키워드처럼 고정, 이 순서)으로 작성 여부를 판정한다. 착수 전 Plan-Review-Go(사람 리뷰 · go).
- 태스크 구현은 RGR(Red → Green → Refactor). "PRG"는 Post/Redirect/Get이고, API 예외 처리에 항상 쓴다.
- coralstay-software-factory는 2026-10-12에 `backlog init`을 했다(커밋 9cdba03). 그 전의 카드는 ~/githubs/backlog(testproject)에 잘못 쌓여 있었다.

**Why:** 유저가 워크플로를 훅으로 강제하려고 정한 규칙이다. claude-code-agile-hooks DRAFT-8 ~ DRAFT-12와 coralstay-software-factory DRAFT-1에 기록되어 있다.
**How to apply:** backlog 작업에서는 이 흐름을 따른다. PRG를 "Plan-Review-Go"로 혼동하지 않는다. 관련: [[test-first-ac-tdd]]
