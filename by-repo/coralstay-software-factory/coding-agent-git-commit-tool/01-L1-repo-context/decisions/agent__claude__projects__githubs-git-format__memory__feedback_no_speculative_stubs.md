---
name: feedback-no-speculative-stubs
description: Don't write stub functions/placeholder code for hypothetical future support (e.g. "other AI tools might use this later") — capture the idea as a backlog draft via the CLI instead.
metadata:
  type: feedback
---

While implementing GF-97 (Tokens-Used/Tool-Calls trailers), the design already prepared a
`case "$AI_TOOL_ID" in ...)` dispatch so a future AI tool could be added with one new branch —
that's fine (it's live, needed-now fallback behavior, not a stub). But the user explicitly warned
against going further: don't pre-write actual stub functions/placeholder code anticipating specific
future tool integrations just because "other AI tools might become usable later."

**Why:** this is the same "don't design for hypothetical future requirements" principle already in
my base instructions, but the user is naming the concrete failure mode (speculative stub functions)
and the concrete right answer for this project specifically.

**How to apply:** if a forward-looking idea comes up ("we could support tool X once it exposes a
usage channel"), do not write any code for it — not a stub function, not a TODO block, not commented-
out scaffolding. Instead run `backlog draft create` (via the `backlog` CLI, per this project's
CRITICAL_INSTRUCTION to never hand-edit backlog markdown) to record the idea for later, and stop
there.
