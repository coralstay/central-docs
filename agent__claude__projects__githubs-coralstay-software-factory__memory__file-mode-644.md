---
name: file-mode-644
description: 저장소 파일 권한은 항상 644 — 스크립트도 실행 권한(755) 주지 않고 python3로 실행
metadata:
  node_type: memory
  type: feedback
  originSessionId: a1185026-91d4-4e7e-8672-623197a8eeae
  modified: 2026-10-29T12:32:22.236Z
---

저장소 파일(스크립트 포함)의 권한은 항상 644로 둔다. 실행 권한(755) 변경을 커밋하지 않는다.

**Why:** 2026-10-29 hooks 저장소 `scripts/work_order.py`가 755로 바뀐 걸(유저가 직접 chmod) 어떻게 할지 묻자 유저가 "644로 한다. 항상."이라고 답함. README도 `python3 …/work_order.py`로 실행을 안내한다.

**How to apply:** 작업 트리에 모드 변경(644→755)이 보이면 커밋하지 말고 되돌린다. 스크립트 실행 안내는 `python3 <path>` 형식으로 쓴다. 설치본(~/.claude/hooks)은 config-guard 훅이 막으므로 유저에게 직접 바꾸도록 안내한다.
