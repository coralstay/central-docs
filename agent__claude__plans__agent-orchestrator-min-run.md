# agent-orchestrator 최소 run: 에이전트 1개를 실제로 띄워 카드 1장을 처리한다

## Context
유저(2026-11-17): "오케스트레이터 런 작게 하나의 에이전트만 만들어서 실행해보자 … 계속 발전시켜나갈꺼야."

지금 상태:
- `Main.run`은 taskId만 출력한다(`Main.java:57-63`, "RunCommand 연결은 AO-7").
- 구현된 부품은 `BacklogClient`(view·isRunnable·hasUnmergedTaskBranch), `WorktreeManager`, `AgentSpawner`, `SessionRegistry`다.
- 아직 pending 스텁인 것은 `ClaudeCodeRunner`, `BacklogCardSource`, `ModelPolicy`, Token Budget 파싱이다.
- AO-7(전체 run 10단계)은 Token Budget, 모델 정책, runs.jsonl, 실제치 기록까지 요구해서 크다.

이번에는 AO-7의 **얇은 한 조각**만 만든다. 이미 있는 부품만 이어서 `orchestrator run <taskId>`로 Claude 헤드리스 에이전트 1개를 띄우고, 브랜치 상태로 결과를 판정해 출력한다. 그 위에 AO-7이 나머지(토큰·정책·기록)를 얹는다.

## 범위 (새 카드 AO-33, agent-orchestrator 백로그)
`RunCommand`(최소)의 흐름은 decision-2·3·7·14를 따른다.
1. **대상 저장소** = 현재 디렉터리(실행한 곳). HEAD가 `main`이 아니면 exit 3.
2. **실행 가능 판정**: `BacklogClient.view(taskId)`와 `isRunnable`(To Do, 의존 Done, 미병합 `task/<id>` 없음). 아니면 사유를 출력하고 exit 3. 스폰하지 않는다.
3. **워크트리 생성**: `WorktreeManager.create(taskId)`로 `<repo>-wt/<id>`, `task/<id>`를 만든다.
4. **실행**: `SessionRegistry.admit` → `AgentSpawner.start(worktree, 프롬프트, timeout)` → `await`. `retire`는 finally에서 반드시 부른다.
   - 프롬프트(고정 템플릿): "승인·승격된 태스크 <id>. 이 브랜치에서 카드를 In Progress로 바꾸고, claude-code-agile-hooks 절차대로 AC마다 커밋하고, 끝나면 AC 체크·final summary·Done 커밋. push 금지."
5. **판정**: 워크트리에서 `BacklogClient.view`를 다시 읽는다. 카드 Done, AC 전부 체크, `main..task/<id>` 커밋 수 ≥ AC 수이면 성공이다. 카드가 To Do 그대로면 "착수 안 됨"이다. 종료 코드 0만으로 성공 처리하지 않는다.
6. **정리**: 성공이면 워크트리를 제거하고(브랜치는 남김) 실패면 보존한다(decision-3).
7. **출력과 종료 코드**: 판정, 종료 코드, timedOut, 소요 시간, 커밋 수 대 AC 수, 워크트리 경로를 출력한다. 0 성공 / 1 실행했으나 실패 / 2 usage / 3 실행 불가.

`AgentSpawner.command`를 보강한다(AO-4 Done 부품의 작은 확장).
- `--disallowedTools "Bash(git push:*)"`: push 금지(decision-14). 지금 argv에는 없다.
- `--max-budget-usd <n>`: 한 번 실행 비용 상한. 기본 1.00이고 환경변수 `ORCHESTRATOR_MAX_BUDGET_USD`로 바꾼다.
- `--output-format json`: 결과 JSON을 stdout에 남긴다. 파싱은 AO-7/DRAFT-3 몫이고 이번에는 원문만 보존한다.
- `--model`: 이번에는 넣지 않는다(기본 모델). ModelPolicy는 pending이다.

이번에 하지 않는 것(AO-7·AO-8·DRAFT-1~4로 남김): Token Budget 검증·기록, ModelPolicy, runs.jsonl, CommitLedger, ClaudeCodeRunner 포트 전환, 헤드리스 JSON 파싱.

## 비즈니스 규칙
- B1 (AC #1) 실행 불가(HEAD≠main, 상태·의존·미병합 브랜치)면 워크트리도 프로세스도 만들지 않는다.
- B2 (AC #2) 예외·타임아웃이 나도 `retire`는 반드시 실행된다(프로세스 트리 회수).
- B3 (AC #3) 종료 코드 0만으로 성공 처리하지 않는다. 판정은 브랜치 카드 상태·AC·커밋 수로 한다.
- B4 (AC #4) 헤드리스 세션 argv에 push 금지와 비용 상한이 항상 들어간다.
- B5 (AC #3) main의 카드는 오케스트레이터가 고치지 않는다(decision-14).

## AC
1. 실행 불가 사유(HEAD, 상태, 의존, 미병합 브랜치)마다 스폰 없이 exit 3과 사유를 낸다(B1).
2. 순서가 create → admit → start/await → retire(finally)이고, 예외·타임아웃에도 retire가 실행된다(B2).
3. 판정: Done + AC 전부 체크 + 커밋 수 ≥ AC 수이면 성공(exit 0)이고 워크트리를 제거한다. 그 밖에는 실패(exit 1)이고 워크트리를 보존한다. To Do 그대로면 "착수 안 됨"이다(B3·B5).
4. `AgentSpawner.command`에 `--disallowedTools Bash(git push:*)`, `--max-budget-usd`, `--output-format json`이 들어간다(B4).
5. `Main`이 `run <taskId>`를 RunCommand로 연결한다(usage 2는 그대로).
6. **실제 1회 실행**: 샌드박스 저장소의 카드 1장(AC 1개: 파일 하나 추가)을 `agent-orchestrator run`으로 처리해 성공 판정(exit 0)을 받는다. 출력과 브랜치 로그를 Notes에 첨부한다.

DoD: `./gradlew test`·`check`(JaCoCo line+branch 100%) 통과, 테스트 `@DisplayName`에 `AO-33#n`·`#Bk` 표식, `installDist`로 `~/githubs/bin/agent-orchestrator` 갱신, 실제 실행 비용(JSON의 total_cost_usd) 기록.

## 샌드박스(AC #6)
- `scripts/make-sandbox.sh`(이 카드에서 최소판, AO-8의 make-fixture로 발전시킨다): `~/githubs-work/ao-sandbox`에 `git init`, `backlog init`, `.claude-code-agile-hooks.json`(humanSigners만), 카드 1장("hello.txt를 만든다", AC 1개, SOAP·DoD 포함, To Do)을 만들고 main에 커밋한다.
- **유저 서명 필요**: 헤드리스 에이전트는 사람 서명을 할 수 없다. 그래서 그 샌드박스에서 유저가 `git commit --allow-empty -S -m "Plan-Approved: SB-1"`을 해 둔다. 이 서명이 없으면 In Progress 훅에 막힌다. 그 경우 판정은 "착수 안 됨"이고, 그것도 의미 있는 결과다.
- 실행: `cd ~/githubs-work/ao-sandbox && agent-orchestrator run SB-1`. 실행 전에 유저에게 비용 상한($1)을 알리고 확인을 받는다.

## 구현 방식
- 카드: DRAFT-9로 만든다 → 유저 확인 → AO-33으로 승격 → Plan-Approved 서명(유저).
- 테스트 먼저(testFirst 훅이 강제):
  - `RunCommandTest`는 포트를 가짜로 주입한다. BacklogClient와 WorktreeManager는 executor 람다, 스포너는 `AgentSpawnerTest`의 가짜 claude 셸 스크립트 패턴을 재사용한다.
  - `AgentSpawnerTest`에 argv 테스트를 추가한다.
  - `MainTest`/`MainCoverageTest`의 `run` 경로 기대값을 고친다.
- 구현은 서브에이전트에 맡기고, 나는 같은 검증을 다시 돌린 뒤 커밋한다.
- 실제 실행 결과에 따라 AO-7의 남은 범위를 정리한다(이 카드가 AO-7의 2·4·5·6·8·9단계 일부를 먼저 채운다).

## 검증
- `./gradlew test check` 통과(커버리지 100%).
- 가짜 claude로 성공·실패·타임아웃·실행 불가 경로를 확인한다.
- 실제: 샌드박스에서 `agent-orchestrator run SB-1` → exit 0, `task/SB-1` 브랜치에 커밋 ≥1, 카드 Done, 워크트리 제거, origin push 없음(원격이 없는 샌드박스).
