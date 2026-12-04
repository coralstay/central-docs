---
name: feedback-use-plan-mode-more-rigorously
description: "User wants stricter upfront Plan Mode definition before building CI/tooling pipelines, after a multi-day cycle of duplicated code and complex flow"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: e78fb08f-e8c1-41b5-bbb0-14ec73babca3
  modified: 2026-08-21T14:18:36.799Z
---

User deleted a large batch of hand-built GitHub Actions tooling (doc-watch/doc-sync/diff-review/
content-equivalence pipelines and their human-review/ output) with this commit message (2026-08-21):
"몇일간 클로드에게 문서와 개발코드 일치문제에대해 질의하고 클로드의 질의대로 혹은 약간의 피드백으로
진행해보았을때, 원하는결과물을 얻는데까지 중복된코드와 복잡한 프로그램흐름등을 보였음. 이에 삭제하고
다른방법으로 시도해보려함. - 플랜모드를 좀 더 활용해서 명확히 동작을 정의하는 방법으로 시도합니다."

**Why:** Over several days, iterating on doc/code-consistency tooling by following Claude's proposals
(or with light feedback) led to duplicated code and overly complex program flow before reaching the
desired result. The user is restarting with a different approach.

**How to apply:** For future CI/tooling/pipeline-building work in this repo, lean harder on Plan Mode
up front — get the full behavior/design nailed down and confirmed (via AskUserQuestion where genuinely
ambiguous) *before* writing scripts, rather than building iteratively and discovering duplication or
overcomplicated flow after the fact. Prefer fewer, clearly-scoped abstractions over ad hoc per-pipeline
copies. When a pattern repeats across 2+ scripts, surface the extraction as a design decision in the
plan rather than doing it reactively later. See [[project_doc_watch_scope]] for related context on the
same tooling family's history.
