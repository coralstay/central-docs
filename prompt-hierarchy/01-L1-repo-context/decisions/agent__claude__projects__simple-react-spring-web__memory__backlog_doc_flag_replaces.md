---
name: backlog-doc-flag-replaces
description: backlog task edit --doc <id> REPLACES the task's documentation field, it does not append — always view existing docs first and pass every doc id together in one call
metadata:
  type: reference
---

`backlog task edit <ID> --doc <docId>`는 그 task의 documentation 필드를 **그 시점의 인자값으로
통째로 교체**한다(append 아님). 이미 doc-2가 걸려 있는 task에 `--doc doc-4`만 호출하면 doc-2
링크가 사라진다 — 실제로 이 사고가 M1 리뷰 때 발생했음(2026-09-11, reviewer가 doc-4를 걸며
verify의 doc-2 링크를 지웠고, 구현 세션이 발견해 수정, docs/plans/plan-v11.md에 규칙으로 기록).

**Why**: `--doc`은 "add"가 아니라 "set"이라 여러 세션(reviewer/verify)이 같은 task에 각자 다른
시점에 문서를 연결하면 서로의 링크를 지우는 경합이 생긴다.

**How to apply**: 어떤 task에 새 문서를 연결하기 전에 **반드시** 먼저
`backlog task view <ID> --plain`으로 현재 Documentation 필드를 확인하고, 기존 doc id 전체 +
새로 추가할 id를 **한 번의 명령에 전부** 나열한다:

```
backlog task edit TASK-1 --doc doc-2 --doc doc-5 --doc doc-6
```

[[record-review-as-doc]]에 따라 리뷰를 doc으로 기록해 task에 연결할 때마다 이 순서(view 먼저,
그다음 전체 목록으로 set)를 빠짐없이 지킨다.
