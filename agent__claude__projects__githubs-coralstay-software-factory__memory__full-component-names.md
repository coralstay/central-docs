---
name: full-component-names
description: "컴포넌트 저장소는 항상 풀네임으로 부른다 — \"commit-tool\" 같은 줄임말 금지"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 963a795d-e4f4-45e2-89d8-11817c196929
  modified: 2026-10-05T07:56:22.741Z
---

coding-agent-git-commit-tool은 대화·문서·PR 어디서든 항상 `coding-agent-git-commit-tool` 풀네임으로 부른다. "commit-tool" 같은 줄임말을 쓰지 않는다.

**Why:** 유저가 명시적으로 요청함(2026-10-05). 줄임말은 어느 저장소인지 모호해진다.

**How to apply:** 다른 컴포넌트 저장소(agent-orchestrator, interlock(구 claude-rails))도 같은 원칙으로 저장소 이름 그대로 부른다.
