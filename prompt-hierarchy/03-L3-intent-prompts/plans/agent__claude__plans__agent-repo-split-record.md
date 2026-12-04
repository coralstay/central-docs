# 저장소별 에이전트 담당을 기록하고 두 에이전트 안내문에 반영한다

## Context
유저 결정(2026-11-22): 저장소를 나눠 갖는다. Claude는 백로그·훅 규칙 안에서, Antigravity는 자기 담당 저장소에서 자유롭게 일하고, 남의 담당 저장소는 건드리지 않는다.

| 담당 | 저장소 |
|---|---|
| Claude(이 세션) | coralstay-software-factory, agent-orchestrator, claude-code-agile-hooks, coding-agent-git-commit-tool, dev-toolchain, source-header, .github-profile, troubleshooting, upkeep |
| Antigravity | central-docs-collector, omnivim, freeride(루트), handcrafted-python·cpp·java, databases, coding-style-refactoring-principles, devOps-LifeCycle, doctree (+ freeride 아래 저장소 아닌 폴더 7개) |
| 다른 Claude 세션 | ebpf-wire-to-code-tracer, toy-project |

지금은 이 분담이 대화와 메모리에만 있다. 두 에이전트가 같은 곳에서 읽을 기록과, 각자의 안내문이 필요하다.

## 설계
1. **SSOT: dev-toolchain `workspace/repos.tsv`에 3번째 열 "담당"을 추가한다.** 값은 `claude` · `antigravity` · `claude-other`.
   - 저장소가 아닌 폴더는 행을 따로 두지 않는다. "경로의 담당 = 그 경로를 품은 가장 가까운 목록 저장소의 담당"이라는 규칙을 헤더에 적는다. 그래서 freeride 아래 폴더 7개는 freeride(루트) = antigravity가 된다.
   - `scripts/workspace.py`:
     - `load_repos`는 3번째 열을 읽는다. 없으면 빈 값.
     - `capture`는 기존 담당 값을 보존한다. capture는 경로·URL만 머신에서 알아내므로, tools.tsv의 비고 보존과 같은 방식으로 기존 행의 담당을 이어 붙인다.
     - `status`는 담당을 함께 보여 준다.
     - 새 서브커맨드 `dev-toolchain workspace owner <경로>`는 그 경로의 담당을 출력한다. 경로가 상대면 githubs 루트 기준, 절대면 그대로 본다.
   - 테스트는 먼저 쓴다.
     - 담당 열 읽기와 보존
     - 가장 가까운 상위 저장소 규칙
     - 목록 밖 경로는 `unknown`
     - 커밋된 repos.tsv가 위 표와 일치(21행 전부 값 있음)
2. **Claude 안내문**(agile-hooks `hooks/workflow_guide.md`)에 한 줄을 추가한다: "저장소마다 담당 에이전트가 있다(`dev-toolchain workspace owner <경로>`). Claude 담당이 아닌 저장소는 편집·커밋하지 않고, 읽기와 보고만 한다." README에 같은 규칙을 넣는다(B1 대조 테스트 유지). → agile-hooks 카드 1장.
3. **Antigravity 안내문**: upkeep에 원본 `agents/antigravity-rules.md`를 둔다. 담당 규칙, 자기 키 서명, 담당 확인 명령, 자기 저장소에서는 자유롭다는 점, Claude 담당 저장소는 건드리지 않는다는 점을 담는다. 설치 스크립트 `scripts/install-antigravity-rules.sh`가 Antigravity 전역 지시문 위치에 복사한다.
   - **전역 지시문 경로는 구현 전에 Antigravity 문서·실제 설정으로 확인한다**(후보 `~/.gemini/GEMINI.md`. 지금 그 파일은 없고 `~/.gemini/antigravity/`만 있다). 확인되지 않으면 저장소별 `AGENTS.md`로 대체할지 유저에게 묻는다.
   - 설치는 유저가 실행한다(upkeep 규칙: 외부 상태를 바꾸는 스크립트는 유저가 실행). 기존 파일이 있으면 덮지 않고 차이를 보여 준다.
   → upkeep 카드 1장.

## 카드 (저장소마다 1장, 담당이 모두 Claude)
- dev-toolchain: 담당 열 + `workspace owner` + 테스트 (AC 4)
- claude-code-agile-hooks: 안내문 한 줄 + README (AC 2)
- upkeep: Antigravity 규칙 원본 + 설치 스크립트(테스트 먼저) (AC 3)
- 각 카드: draft → 유저 확인 → 승격 → Plan-Approved 서명 → 테스트 먼저 → 구현 → PR. 의존 순서는 dev-toolchain → (agile-hooks · upkeep)이다. 두 안내문이 `workspace owner` 명령을 가리키기 때문이다.

## 비즈니스 규칙
- B1 담당 SSOT는 repos.tsv 하나다. 안내문들은 표를 복사하지 않고 명령·파일을 가리킨다.
- B2 capture는 담당 값을 지우지 않는다.
- B3 목록에 없는 경로의 담당은 `unknown`이다. 이때 에이전트는 유저에게 묻는다.
- B4 설치 스크립트는 사용자의 기존 지시문 파일을 덮지 않는다.

## 검증
- pytest(dev-toolchain, agile-hooks 커버리지 100%, upkeep), shellspec 회귀, lint.
- 실제: `dev-toolchain workspace owner freeride/doctree` → antigravity, `… owner upkeep` → claude, `… owner freeride/math` → antigravity.
- Antigravity 쪽: 설치 후 Antigravity 세션에서 규칙을 받는지 유저가 확인한다.

## 하지 않는 것
훅으로 Claude의 Antigravity 저장소 편집을 막기(안내만), Antigravity 쪽 강제 장치.
