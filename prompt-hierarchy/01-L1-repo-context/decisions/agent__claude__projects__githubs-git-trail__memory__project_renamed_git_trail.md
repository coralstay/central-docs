---
name: project-renamed-git-trail
description: "Project renamed git-format → git-logbook → git-trail → coding-agent-git-commit-tool (all 2026-10-03); repo, local folder, memory dir moved. Older memories' \"git-format\"/\"git-trail\" are the same project."
metadata:
  node_type: memory
  type: project
  originSessionId: e42ac6e9-6a58-4ac1-b88b-dfb2838eeb89
  modified: 2026-10-03T13:16:45.580Z
---

2026-10-03에 이름이 git-format → git-logbook → git-trail → coding-agent-git-commit-tool로 바뀌었다(decision-25, 26, 29). GitHub은 coralstay/coding-agent-git-commit-tool(예전 세 이름은 리다이렉트), 로컬 폴더는 ~/githubs/coding-agent-git-commit-tool.

**Why:** "git-trail"이 하는 일을 말해주지 못한다고 유저가 판단. 하는 일을 그대로 적어 헷갈리지 않게 했다. Claude 전용(git-claude)은 거부 — 여러 AI 도구 지원 범위 유지.

**How to apply:** 다른 메모리의 "git-format"/"git-trail"은 이 프로젝트다. 설정 키 `gitformat.*`와 `gitformat.conf`는 아직 예전 이름(GF-133). 예전 메모리 디렉터리(-git-format, -git-trail)는 복사 전 원본이라 더 이상 갱신하지 않는다. 폴더를 옮길 때 core.hooksPath를 쓰는 저장소(이 저장소, ~/githubs/agent-orchestartor)는 `install.sh --no-global <repo>`로 다시 맞춰야 한다 — [[project-shared-worktree-hookspath-hazard]].
