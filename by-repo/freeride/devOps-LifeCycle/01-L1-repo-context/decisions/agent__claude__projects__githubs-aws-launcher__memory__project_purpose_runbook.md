---
name: project-purpose-runbook
description: "aws-launcher's real goal is a hands-on runbook — settings/configs/examples exist so a human can type and practice, not to be pre-completed or fully automated."
metadata: 
  node_type: memory
  type: project
  originSessionId: 6c6033a6-6e1e-4ad6-9981-103f7e5c734e
  modified: 2026-09-06T01:20:31.253Z
---

The user framed the whole point of `aws-launcher` directly: "결국 하려는건 여러가지 세팅들이나 설정들 그리고 예시들을 만들고 사람이 타이핑하고 실습하며 익히는데에 있어 runbook 만드는데 있다" — the various settings/configs and examples (modules, scenarios, TLA+ specs, CI pipeline) all exist to build a **runbook for hands-on human practice**: typing code out, running the real toolchain, learning by doing. This matches [[project-purpose-runbook]]'s own repo convention already visible in the backlog (m-0..m-16 tasks deliberately left `To Do`, never pre-completed) and in `specs/README.md`'s own stated philosophy (solved reference specs exist, but the learning value is in retyping and running them yourself).

**Why:** Said explicitly when asked to summarize project status, as the lens for interpreting everything else in the repo — not a one-off remark, but the organizing principle behind why so much of the backlog is intentionally incomplete rather than a bug.

**How to apply:** When proposing new work in this repo, default to producing *material to practice with* (a scenario, a runbook step, a task left in `To Do` for the user to execute by hand) rather than fully automating/pre-completing something the user was meant to do themselves. Only fully automate/execute end-to-end when the user explicitly asks for the real thing to be done now (e.g. an actual `terraform apply`), not as a shortcut past the learning exercise. This also explains why milestones like `m-19`/`m-22`/`m-23` are structured as real, ordered runbook steps (get credentials → bootstrap → deploy → verify → destroy) rather than one big script.
