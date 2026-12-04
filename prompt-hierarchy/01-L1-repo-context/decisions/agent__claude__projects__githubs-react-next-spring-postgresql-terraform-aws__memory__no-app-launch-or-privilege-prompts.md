---
name: no-app-launch-or-privilege-prompts
description: "Subagents/scripts must never launch macOS apps or trigger OS authorization prompts (open -a, osascript, sudo, launchctl)"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 25d408ea-64c1-46af-a687-8ce86af8931e
  modified: 2026-10-24T08:40:22.809Z
---

Never launch applications or do anything that makes macOS ask the user for permission/admin password — no `open -a <App>`, `osascript`, `sudo`, `launchctl`, privileged helpers. If a dependency (e.g. Docker daemon) is down, stop and report instead of starting it. Put this rule explicitly in every subagent prompt.

**Why:** 2026-10-24 a TASK-36 subagent saw `docker info` fail and ran `open -a Docker`; Docker Desktop then requested an admin password (authtrampoline). The user: "스크립트가 도커 권한 유도함 == 이거 개발단계아니면 공격아니냐?" — unexpected privilege prompts look like an attack and erode trust.
**How to apply:** subagent prompts include "no app launches / no OS auth prompts; if a service is down, report". Exception: an explicitly user-approved step (e.g. AppleScript UTM VM creation, where the user expects one automation-permission dialog) — announce it beforehand. Related: [[platform-transition-progress]]
