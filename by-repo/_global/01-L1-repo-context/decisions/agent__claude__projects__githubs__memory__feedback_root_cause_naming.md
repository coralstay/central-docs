---
name: feedback-root-cause-naming
description: "Name the defect mechanism precisely (e.g. short read), not the condition that exposes it (concurrency, race)"
metadata:
  node_type: memory
  type: feedback
  originSessionId: f8a26667-53d6-4acf-88a2-c199b81c3dff
  modified: 2026-11-05T21:04:48.397Z
---

When explaining a failure, name the actual defect mechanism, not the condition under which it shows up. 2026-11-06: I called Secretive's "communication with agent failed" a concurrency problem / race; the user pushed back ("이걸 race라고 말해?") — it is a short read (stream framing) bug: the agent treats one `availableData` read as a whole SSH-agent message while OpenSSH writes length and body separately. Load only widens the gap.

**Why:** Mislabeling the cause led me to propose mitigations (serializing signatures, retries) as if they were fixes. The user wants to understand how things actually work before choosing a solution, and rejects workarounds presented as solutions.

**How to apply:** Before proposing fixes, read the implementation (fetch upstream source if needed), confirm the mechanism with logs or measurements, and use the precise term (short read, framing, TOCTOU, …). Keep "trigger/condition" and "cause" separate. Label mitigations as mitigations. Related: [[fresh-start-2026-11]]
