---
name: main-via-pr
description: main 반영은 브랜치 푸시 + PR로 하고 병합은 유저가 한다 (main 직접 푸시·로컬 병합 푸시 금지)
metadata:
  type: feedback
---

agent-orchestartor의 main 반영은 작업 브랜치를 푸시하고 PR을 연다. PR 병합은 유저가 한다.
로컬에서 main에 병합해 푸시하지 않는다(claude-rails pre_git_safety_check가 main 직접 푸시를 막음).

**Why:** 유저 2026-10-03 "앞으로 PR" — main 직접 푸시가 안전 훅에 막힌 뒤 결정.
**How to apply:** 태스크 Done 후 `task/<ID>` 브랜치를 push → `gh pr create`(본문 끝에 Claude Code 표기) → 링크 보고. pre_push_check는 현재 체크아웃 브랜치의 태스크가 Done인지 보므로 푸시할 브랜치를 체크아웃한 상태에서 푸시. 관련: [[docs-flow-to-factory]]
