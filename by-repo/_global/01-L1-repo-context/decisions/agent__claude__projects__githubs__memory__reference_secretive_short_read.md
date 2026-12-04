---
name: reference-secretive-short-read
description: "Where the Secretive agent short-read analysis, socket/framing notes, C demo and #577 comment live (upkeep runbook)"
metadata:
  node_type: memory
  type: reference
  originSessionId: f8a26667-53d6-4acf-88a2-c199b81c3dff
  modified: 2026-11-06T05:42:40.714Z
---

All signing (human Touch ID key, AI notify keys, GitHub auth) goes through the Secretive 4.0.0 agent socket. That agent has a short-read (stream framing) defect: one `availableData` read is treated as one SSH-agent message. Signatures then fail intermittently with "communication with agent failed", mostly under load. It hit agile-hooks tests (fixed by TASK-74 test git isolation) and once a real rebase.

Saved in `~/githubs/upkeep/runbooks/secretive-short-read/`:
- `README.md`: the defect record
- `NOTES.md`: socket basics, read/buffer wording ("버퍼 크기만큼" for a fixed buffer, `r` = actual bytes), framing, overflow and snprintf, why OpenSSH writes the length and body separately, Secretive architecture, our signing path, options and the decision
- `framing_demo.c`: buggy vs fixed server
- `secretive_short_read_repro.py`: relay repro
- `issue-577-comment.md`

Decision (2026-11-06): not posted upstream for now. The user first cancelled the #577 comment, then said to post it later ("추후에 올리는걸로"). The draft to post later is `~/githubs/troubleshooting/troubleshooting-1.md`, which needs the comment form without the title/upstream header, plus `troubleshooting-1/`. When it is posted, either embed the script or make the repo public first so a link works. Any upstream PR would have to be the user's own code, because Secretive forbids AI-generated code.

Related: [[fresh-start-2026-11]], [[feedback-root-cause-naming]]
