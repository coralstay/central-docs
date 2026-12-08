---
name: project-agent-repo-split
description: 2026-11-22 저장소 단위 에이전트 분담 — Claude(이 세션)·Antigravity·다른 Claude 세션이 각각 맡는 저장소 목록; 남의 담당 저장소는 건드리지 않는다
metadata:
  node_type: memory
  type: project
  originSessionId: 69deb7c6-da2d-47a4-869b-e47cca0c76b5
  modified: 2026-11-22T11:18:34.110Z
---

2026-11-22 사용자 결정: 저장소를 나눠 갖는다. Claude 는 백로그·훅 규칙 안에서, Antigravity 는 자기 담당 저장소 안에서 자유롭게 일한다. 남의 담당 저장소는 건드리지 않는다.

- **Claude(이 세션)**: coralstay-software-factory, agent-orchestrator, claude-code-agile-hooks, coding-agent-git-commit-tool, dev-toolchain, source-header, .github-profile(coralstay/coralstay), troubleshooting, upkeep
- **Antigravity**: central-docs-collector, omnivim, freeride(루트), handcrafted-python, handcrafted-cpp, handcrafted-java, databases, coding-style-refactoring-principles, devOps-LifeCycle, doctree, freeride 의 저장소 아닌 폴더 7개(architecture·business·handcrafted-ts·learning·math·real-estate·research)
- **다른 Claude 세션**: ebpf-wire-to-code-tracer, toy-project

**Why:** Antigravity 는 카드·훅 없이 자유롭게 쓰고 싶다는 유저 의도. 같은 저장소를 두 에이전트가 동시에 고치면 충돌한다. Antigravity 는 이미 handcrafted-python 에서 ai-antigravity 키로 main 에 직접 커밋하며 일한다.
**How to apply:** Antigravity 담당 저장소에는 편집·커밋하지 않는다(읽기 전용 점검·보고는 가능). 계획 3번(central-docs)·5번(doctree)·freeride 주석·공개 준비의 실제 작업은 Antigravity 몫, Claude 는 기준(형식·라이선스·저작권)만 정한다. 담당 기록 SSOT 는 dev-toolchain workspace/repos.tsv 담당 열(TASK-179, decision-25). 2026-11-29 유저가 담당 넘기기를 검토 후 거절(1저장소 1주인). **2026-12-08 유저 확정 규칙: 남의 담당 저장소에 할 일이 생기면 그 저장소에 draft 를 만들고, 코드는 읽기만 한다**("다른 레포에서 할일이 필요하면 드래프트로 만들고 읽기만 한다"). draft 는 담당 에이전트가 이어받는다. 같은 날 Antigravity 가 decision-25 · agile-hooks 안내문 · upkeep 규칙을 'Weak Code Ownership(남의 저장소도 worktree 로 수정 허용)'으로 바꿨는데, 유저는 수정 허용 대신 이 draft 규칙으로 정했다 — 세 곳을 이 규칙으로 고치는 카드가 필요하다. 넘기기 · 위임 제안은 여전히 하지 않는다. Antigravity 저장소의 sh→py 전환(decision-26)도 Antigravity 몫. Related: [[project-agent-orchestrator]], [[fresh-start-2026-11]]
