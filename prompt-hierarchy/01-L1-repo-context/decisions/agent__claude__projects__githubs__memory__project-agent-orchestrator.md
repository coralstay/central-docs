---
name: project-agent-orchestrator
description: "사용자가 agent-orchestrator(Java, coralstay-software-factory/components)를 계속 발전시킬 계획 — 2026-11-17 최소 run(에이전트 1개 실제 실행)부터 시작"
metadata:
  node_type: memory
  type: project
  originSessionId: 69deb7c6-da2d-47a4-869b-e47cca0c76b5
  modified: 2026-11-17T13:55:19.385Z
---

2026-11-17 사용자: "그 오케스트레이터 런 작게 하나의 에이전트만 만들어서 실행해보자 … 이걸 계속 발전시켜나갈꺼야."

당시 상태: 부품(BacklogClient·CardSource·WorktreeManager·AgentSpawner·SessionRegistry·ModelPolicy)은 Done, `Main.run`은 taskId만 출력(AO-7 미배선), `ClaudeCodeRunner`는 pending 스텁. 빌드 산출물이 없어 `~/githubs/bin/agent-orchestrator` 링크가 끊겨 있었고 `./gradlew installDist`로 살렸다(dev-toolchain TASK-176 이 발견).

**Why:** 사용자 장기 목표인 Sigkill Foundry(역할형 에이전트를 독립 프로세스로 띄우고 회수)의 실행부다.
**How to apply:** 작게 한 조각씩(최소 run → AO-7 전체 → 토큰 기록·판정) 카드로 쌓는다. 헤드리스 에이전트는 사람 서명(Plan-Approved)을 못 하므로 대상 카드의 서명은 사용자가 미리 해야 한다. Related: [[fresh-start-2026-11]]
