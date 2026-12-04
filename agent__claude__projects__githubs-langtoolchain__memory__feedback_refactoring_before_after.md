---
name: feedback-refactoring-before-after
description: "for refactoring work in langtoolchain, present Martin Fowler-style before/after and let the user decide — don't auto-apply"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: dcf5daea-f802-4f51-92b6-26b8742fd78b
  modified: 2026-08-29T11:51:59.854Z
---

When asked to refactor code in this repo (as opposed to fixing bugs), do NOT unilaterally choose which refactorings to apply and commit them. Instead:

1. Frame findings using Martin Fowler's refactoring catalog/vocabulary (Extract Function, Replace Duplicated Code, etc.) rather than generic "simplify/reuse/efficiency" labels.
2. Present each candidate as an explicit before/after (diff or side-by-side), not just a prose description.
3. For each candidate, state which option I'd personally recommend and why (not just neutral options) — user confirmed this explicitly ("네가 찾아봤을때 나은방법도 제안해야겠지?"). A recommendation is expected, but the user still decides.
4. Let the user pick which ones to apply. Do not commit refactorings the user hasn't approved.

**Why:** User said refactoring choices often involve conflicting/competing design concepts (e.g. reuse vs. readability, DRY vs. locality), and the tradeoff judgment is the user's to make, not mine — "리팩토링은 서로 상충한 개념들이 함께있어서 비포어 애프터 내가 해줘야함." This was said right after I had already auto-applied a batch of 6 refactorings in commit 25ff730 without asking first — that was the wrong workflow for this kind of task, even though the equivalent workflow for bug fixes (find bugs → fix them directly) was fine and explicitly requested ("전부 모두 진행해").

**How to apply:** Bug fixes found via /code-review: still fine to fix directly when asked. Cleanup/refactoring found via /simplify or similar: stop at presenting before/after candidates, don't auto-commit. See also [langtoolchain POSIX conventions](project_langtoolchain_posix_conventions.md).
