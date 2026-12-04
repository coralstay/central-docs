---
name: feedback-merge-request-format
description: "when a PR needs merging, always hand the user the ready-to-run `! gh pr merge` command together with the situation/context — don't just say \"merge please\" or re-explain the hook"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 69deb7c6-da2d-47a4-869b-e47cca0c76b5
  modified: 2026-11-29T11:21:11.621Z
---

머지가 필요할 때는 항상 실행할 명령과 상황 맥락을 함께 준다(2026-11-29 유저: "머지가 필요할때 항상 명령어 주고 상황 맥락을 줄 것").

**Why:** 에이전트는 `gh pr merge` 를 훅 때문에 못 하고 유저가 `!` 로 직접 친다. 유저가 "네가 머지해"를 반복했다 — 매번 이유 설명만 듣는 대신, 바로 칠 명령과 무엇을 병합하는지를 한 번에 받고 싶어 한다.

**How to apply:** PR 을 열면 그 자리에서 다음을 같이 준다.
- 맥락: 저장소 · 카드 ID · 무엇이 바뀌었나(한두 줄) · 검증 결과 · 함께 딸려 들어가는 커밋 · 병합 뒤 내가 할 일(브랜치 삭제 · main 갱신)
- 명령: 펜스 코드블록 안 `! gh pr merge <N> -R coralstay/<repo> --merge` (여러 개면 `&&` 로 한 줄)
"훅이 막는다" 설명은 반복하지 않는다. 관련: [[feedback-delete-merged-branches]]
