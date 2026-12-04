---
name: feedback-rebase-merge
description: git-format은 append-only 이력 정책이다 — 병합은 머지 커밋, rebase는 push 전 로컬만, cherry-pick 금지
metadata:
  type: feedback
---

**2026-09-26에 정책이 뒤집혔다.** 이전 지시(GitHub rebase-merge 버튼을 항상 쓸 것,
2026-09-19)는 폐기됐다.

새 정책은 **append-only**다 — 커밋이 만들어진 뒤 그 객체를 다시 만들지 않는다.

- **병합은 머지 커밋으로.** rebase-merge/squash 금지
- **rebase는 push 전 로컬에서만.** 이미 push된 커밋을 다시 쓰는 rebase는 금지
- **cherry-pick 금지.** 같은 변경을 두 개의 다른 커밋으로 만드는 것은 로그에 중복 기록이다
- **`--amend` 금지**
- **revert는 권장**되는 되돌리기 수단이다 — 새 커밋을 만들므로 append-only에 맞는다

**Why:** 이 프로젝트의 전제는 "에이전트가 프로그래밍하고, git이 그 작업의 로그로
동작한다"다. rebase-merge가 실제로 기록을 거짓으로 만들고 있었다 — 실측: main의
커밋들이 `Signed-off-by: coralstay`를 달고 있는데 실제 committer는 `coralstay`(GitHub)다.
`post-commit`이 로컬 커미터로 트레일러를 쓴 뒤 GitHub이 rebase로 커밋을 다시 만들어서다.
`%G?`도 전부 `N`이다. 근거: Linux 커널 메인테이너 문서("공개된 이력은 바꾸지 말 것",
"reparenting은 그때의 검증을 무효화한다"), 서명이 rebase로 깨진다는 사실, force-push
1.6억 건 규모의 provenance 연구(arXiv 2607.02774), Gerrit `Change-Id`(SHA와 독립된
안정 식별자를 트레일러로 두는 선례).

**How to apply:** PR은 머지 커밋으로 병합한다. 선형 뷰가 필요하면
`git log --first-parent`를 쓴다. 과거에 이미 어긋난 커밋들은 **고치지 않는다** —
그것을 고치는 것 자체가 이력 재작성이다. 관련: [[project-no-direct-main-push]],
[[project-rebase-triggers-post-commit]].
