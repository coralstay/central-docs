---
name: feedback-usage-limit-resume-prompt
description: How to interpret the user's standard "이어서 해. 버그 잡아가면서 리팩토링도 테스트도 해가면서 해. TDD 적극 활용해" prompt after a usage-limit pause.
metadata:
  type: feedback
---

The user told me (2026-09-19) that work will sometimes stop mid-task because a usage limit is hit,
and that when it resets they will resume with a short prompt like: "이어서 해. 그리고 버그를
잡아가면서 리팩토링도 해가면서 테스트도 해가면서 해. TDD 적극 활용해" ("Continue. And fix bugs
as you go, refactor as you go, test as you go. Make active use of TDD").

**How to interpret that prompt when it (or something close to it) arrives:**

1. Resume the exact task/work that was in progress when the session paused — don't ask what to
   continue, don't restart it from scratch. Check task/backlog state and any worktree/branch left
   behind to find where things stopped.
2. While continuing, proactively fix bugs discovered directly in the code path being touched rather
   than just noting them — this is a standing green light for that specific kind of in-scope fix.
   Still flag genuinely separate/unrelated scope expansions rather than silently absorbing them
   (matches [[feedback_writing_style]]-adjacent general scope discipline already used in this repo's
   workflow — e.g. GF-98 was split out from GF-97 rather than bundled in).
3. Refactor as reasonably needed while touching that code (not a license for unrelated cleanup
   elsewhere).
4. Prefer TDD for new/changed logic during the resumption: write or adjust the failing test first,
   then make it pass, rather than writing implementation first and tests after.

**Why:** the user is preemptively defining what their short resume-prompt means, so they don't have
to re-explain this every time a usage-limit pause interrupts a longer piece of work.

**How to apply:** treat this as standing guidance for any task, not specific to one backlog item —
apply it whenever a session resumes after an apparent interruption with this or a clearly equivalent
short "continue, fix/refactor/test as you go, use TDD" instruction.
