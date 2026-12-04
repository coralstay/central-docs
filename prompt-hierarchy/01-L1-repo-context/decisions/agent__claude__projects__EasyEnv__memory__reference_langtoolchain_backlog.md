---
name: reference-langtoolchain-backlog
description: "Where langtoolchain's test/task tracking lives and how to query it"
metadata: 
  node_type: memory
  type: reference
  originSessionId: e7c81aaa-7c60-441b-92b0-a7758381d482
  modified: 2026-08-24T13:20:03.236Z
---

`langtoolchain`'s test plan and known issues are tracked with the `backlog.md` CLI (npm package
`backlog.md`, globally installed via this repo's own asdf-managed Node — `command -v backlog` resolves to
`~/.asdf/shims/backlog`), not GitHub Issues. The board lives at `backlog/` inside the repo
(`~/langtoolchain/backlog/`), committed to git with `--no-git` mode (i.e. backlog itself
doesn't auto-commit; changes are added and committed manually like any other file).

Useful commands (need `ASDF_DATA_DIR`/`PATH` set first, see [[project-langtoolchain]]):
- `backlog overview` — counts, priority breakdown
- `backlog task list -s "To Do" --plain` / `-s Done`
- `backlog milestone list` — the 6 epics
- `backlog task view task-N --plain` — full detail on one task
- `backlog task create "<title>" -d "<desc>" -l <labels> -m "<milestone>" --priority <P> --status "<S>" --ac "<criterion>"` — create; note titles can NOT start with a literal `--` (e.g. `"--all 플래그로..."`) — the CLI's arg parser treats it as an unknown option flag, not a positional title. Reword to put the flag name mid-sentence instead.
- Reparenting an existing task under another (making it a sub-task/"story child") has **no CLI flag** — `--parent` only works at `task create` time, and even then renumbers the ID to dotted `TASK-N.M` notation. To attach an *already-existing* task to a parent without renumbering it, hand-edit `parent_task_id: TASK-N` into the task's YAML frontmatter directly (under the `dependencies:` line) — confirmed the CLI reads/renders this identically to a properly-created child, no dotted-ID renumbering required.
