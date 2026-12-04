---
name: feedback-exit-code-scope
description: "'Make signals human-readable' applies to exposed semantic values (e.g. commit trailer content), not to plain Unix process exit codes — those stay 1/2/3 as-is."
metadata:
  type: feedback
---

During GF-97 planning I was told to stop using bare numeric `return 1` inside
`measure_claude_code_token_usage()` to signal several distinct failure reasons — that got fixed by
introducing `MEASUREMENT_STATUS`/`MEASUREMENT_REASON` string variables (values like `unavailable
(jq-not-installed)`), because those values are exposed directly in commit trailer content that a
human/LLM reads later.

Separately, the user then told me: leave plain process/script exit codes (`exit 1`, `exit 2`, a
hook's `sys.exit(2)`, etc.) exactly as plain numbers — don't rename/wrap them into named constants,
and don't treat a hook's `exit 2`-and-block behavior (e.g. `require_active_task.py`) as something to
"fix" or narrate about; if it ever genuinely needs changing, that's a separate task, not an inline
detour.

**Why:** these are two different things. A function overloading one bit (`return 0/1`) to mean six
different failure reasons is genuinely ambiguous to a future reader and worth naming. A script's OS-
level exit status following the ordinary 0/1/2 Unix convention is not ambiguous — it's a widely
understood convention, and "fixing" it into named constants would be exactly the kind of
unrequested abstraction/refactor this environment's general guidance (`no gratuitous abstractions`)
warns against.

**How to apply:** when asked to make "signals"/status readable, scope it to values that get exposed
to a human/LLM reader as data (trailer values, log output, structured status fields) — not to a
script's own process exit code. Never spend a turn "fixing" a hook's `exit N` blocking behavior or
messaging about having hit it; apply whatever established workaround already exists (see
[[feedback_active_task_hook_workaround]]) silently, and if the hook's behavior itself seems wrong,
raise it as a separate task instead of changing it inline.
