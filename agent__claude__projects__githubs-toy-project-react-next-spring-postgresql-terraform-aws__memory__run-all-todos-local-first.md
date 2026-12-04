---
name: run-all-todos-local-first
description: "2026-10-29 유저 지시 — 남은 To Do 전부 의존 순서대로 진행, 실제 AWS apply·배포는 맨 마지막까지 하지 않음"
metadata:
  node_type: memory
  type: project
  originSessionId: 603205ae-2795-47ac-b743-866ef1ac71fb
  modified: 2026-10-29T03:46:59.675Z
---

2026-10-29 유저가 "남은 to-do 모두 진행해"라고 지시. 순서는 TASK-64 → TASK-36(VM 안 k3s 재작업) → 37/43/46 → … → 51 → 52.

**Why:** 유저 방침은 "로컬에서 테스트·구현할 수 있는 것을 최대한 한 뒤 배포". 실제 AWS 배포(TASK-18 AC #1)는 TASK-52로 이관됨.

**How to apply:** 태스크마다 확인을 다시 받지 않고 진행하되, TASK-52는 Terraform 코드·tftest까지만 하고 apply·실 AWS 호출은 유저 확인 후. `gh pr merge`는 git 안전 훅이 금지. 2026-10-29 유저: "PR은 하지 말고 로컬에서 계속 작업" — push·PR 생성·병합 안내 없이 로컬 브랜치에서만 진행한다. AWS draft-17~22 매핑은 2026-10-29 확정: 임시 배포 계획 없음 → 로컬 가능 항목은 TASK-40·42·60·61·62로 흡수, AWS 전용은 TASK-52, EC2+Compose 레거시 보강 항목은 폐기(draft 에 사유 남겨 보관). decision-1 은 superseded 처리 후보. 2026-10-29 유저(최종): 검진센터 TASK-56~58은 이 프로젝트에 맞게 그대로 구현한다. 장애 실험(TASK-59)만 빼고 보관한다 — 유저가 따로 만든다. "오로지 구현에만 집중" — 범위 질문을 늘리지 말고 진행.

**2026-11-26 갱신(유저):** "배포까지 하는 걸로 하자" + 선택 "계획대로 맨 마지막에 k3s로" — 순서는 그대로(TASK-36 → … → TASK-51 → TASK-52), TASK-52 에서 실제 AWS 배포(k3s 스팟 노드)까지 한다. apply 직전에는 여전히 유저 확인(AWS 자격 증명·비용).
