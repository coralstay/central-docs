---
name: project-plan-v1-mutable
description: 'docs/plans/plan-v1.md is no longer permanently frozen — the "never modify directly" policy and its "실행 불변식" section were removed by explicit user decision on 2026-09-18.'
metadata:
  node_type: memory
  type: project
  originSessionId: e04888fc-c7b2-4495-9497-0b03c8a13e99
  modified: 2026-09-18T14:07:11.794Z
---

Previously, `docs/plans/README.md` stated plan-v1.md is "최초 승인된 기획 문서... 이후 절대
직접 수정하지 않는다" (never modify directly — all changes go through new plan-vN delta files),
and plan-v1.md itself had a "## 실행 불변식 (변경 금지)" section (leaf task = 1 file, leaf
implementation must always go through a subagent, use Backlog.md CLI for hierarchy).

**Why:** On 2026-09-18 the user said "planv1에 불변식이니 뭐니 그런거 지워. 절대 수정하지않는다
라고 표현을 바꿔" — explicitly ending the immutability policy and asking for the invariants
section removed.

**How to apply:** Don't cite the old "leaf=1 file / subagent-required / never touch plan-v1"
invariants as still-binding rules going forward — check the current plan-v1.md/README.md text
before assuming they still apply. plan-vN delta files (v2~v15 as of this writing) remain valid
historical record regardless.
