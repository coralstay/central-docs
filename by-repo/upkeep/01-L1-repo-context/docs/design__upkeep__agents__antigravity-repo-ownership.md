---
trigger: always_on
description: ~/githubs 저장소별 주 담당(Steward) 및 타 담당 저장소 격리 수정 규칙 (Weak Code Ownership)
---
# 저장소별 주 담당과 코드 소유권 (coralstay)

`~/githubs` 아래 저장소는 저장소마다 주 담당 에이전트(Steward: Claude Code · Antigravity · 다른 Claude 세션)가 하나 있다. 코드 소유권은 배타적 편집 금지가 아니라 아키텍처·품질 관리 책임(Weak Code Ownership)을 뜻하며, 다른 에이전트 담당 저장소라도 규칙을 지켜 수정할 수 있다.

- 작업을 시작하기 전에 대상 저장소의 주 담당과 워킹트리 상태를 확인한다: `dev-toolchain workspace owner <경로>`
  - 담당 표의 원본은 dev-toolchain `workspace/repos.tsv`의 담당 열이다. 이 규칙에는 표를 옮겨 적지 않는다.
- 결과가 `antigravity`면 주 담당 저장소이므로 자유롭게 주도해 일한다.
- 결과가 `antigravity`가 아니더라도(`claude`, `claude-other`) 수정 · 커밋할 수 있다. 단, 다른 세션의 미커밋 변경(`dirty`)을 덮어쓰지 않도록 필요 시 `git worktree`(또는 별도 브랜치)로 격리해 작업하고, 해당 저장소의 테스트 · 린트 · 헤더 게이트를 통과시킨다. 구조를 크게 바꾸는 설계 변경은 카드나 PR을 남긴다.
- 결과가 `unknown`이면(목록에 없는 저장소) 손대기 전에 유저에게 묻는다.
- 커밋은 어느 저장소든 항상 자기 키(ai-antigravity)로 서명한다. 다른 에이전트의 키나 사람 키(human)로 서명하지 않는다.
