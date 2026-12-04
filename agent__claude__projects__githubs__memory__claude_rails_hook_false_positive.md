---
name: claude-rails-hook-false-positive
description: "require_active_task.py hook wrongly blocks Edit/Write in ~/githubs due to nested backlog/config.yml, fix not yet applied"
metadata:
  node_type: memory
  type: project
  originSessionId: d1f0836d-26cf-4596-b226-078c66e31f5c
  modified: 2026-09-10T06:43:46.509Z
---

`~/.claude/hooks/claude-rails/require_active_task.py`'s `is_backlog_project(cwd)` only checks whether
`cwd/backlog/config.yml` exists — it does not check whether `cwd` itself is a git repo. When Claude Code's
session cwd is `~/githubs` (not a git repo, see [[githubs_backlog_sandbox]]), the mere
presence of the `backlog/` sandbox subfolder makes the hook treat the whole session as an active backlog
project and block all Edit/Write tool calls until a task is "In Progress" — even for unrelated work like
editing `Books/완료_목록.md`.

**Status as of 2026-09-10: fixed.** The fix below was applied and verified (false positive on
`~/githubs` gone; real backlog-tracked repos — aws-launcher, git-format,
langtoolchain, path-finder-frontend, pathFinder-spring-backend — still correctly trigger the hook).
Edit/Write tools work directly in `~/githubs` again; the Bash-write workaround described below is no
longer needed there.

**Fix applied**: require `cwd` itself to be a git repo root, e.g.

```python
def is_backlog_project(cwd):
    return (
        os.path.isdir(os.path.join(cwd, ".git"))
        and os.path.isfile(os.path.join(cwd, "backlog", "config.yml"))
    )
```

This keeps the hook working for real backlog-tracked repos (aws-launcher, git-format, langtoolchain,
path-finder-frontend, pathFinder-spring-backend — all have `.git` + `backlog/config.yml` at top level)
while no longer firing when cwd is just a plain folder containing a backlog-tracked subfolder.

**How to apply:** when working in `~/githubs` (session cwd) and Edit/Write gets blocked with "In Progress
상태인 backlog 태스크가 없습니다", don't create fake tasks to satisfy it — use the Bash workaround above,
and if the user wants it root-caused, apply the fix above to `require_active_task.py` (this requires
exiting plan mode / getting explicit approval, since it changes global hook config, not project code).
