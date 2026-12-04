---
name: feedback-delete-merged-branches
description: PR 병합 후에는 원격 작업 브랜치를 묻지 않고 바로 지운다(main 에 다 들어갔는지 확인 후)
metadata:
  node_type: memory
  type: feedback
  originSessionId: 69deb7c6-da2d-47a4-869b-e47cca0c76b5
  modified: 2026-11-17T11:45:16.298Z
---

PR이 병합되면 원격 작업 브랜치(task/SH-n 등)를 묻지 않고 지운다. 로컬 브랜치·worktree 정리와 같이 한다.

**Why:** 사용자 지시 "머지후에는 지워."(2026-11-17). 이날 coralstay 전체에서 병합된 채 남아 있던 원격 브랜치 30개를 정리했다.
**How to apply:** 지우기 전에 `gh api repos/coralstay/<r>/compare/<main>...<branch>`가 ahead_by=0인지 확인하고, 병합 뒤에 커밋이 더 쌓인 브랜치는 지우지 말고 알린다. Related: [[public-release-2026-11-12]]
