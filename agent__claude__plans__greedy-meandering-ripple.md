# claude-code-agile-hooks 동작 방식 정의 — 설계 문서부터

## Context

hooks 작업 중 "humanSigners가 필요한가"라는 질문이 나왔다(2026-10-30). 유저 판단: 이런 질문은 결정을 되돌려 풀 일이 아니다. hooks는 **여러 절차(게이트)의 묶음**이고, 절차마다 **갈래(variant)를 골라 쓸 수 있어야** 한다. 갈래 설정은 **사람만** 바꾼다. 그 전에 프로젝트를 다시 읽고, **설계 문서부터** 동작 방식을 정의한다. 코드에만 있고 설계 문서에 빠진 것도 찾아 넣는다.

조사 결과(2026-10-30, 읽기 전용 3건):
- **hooks의 design/는 거의 비어 있다.** 21개 장 중 5개(00 · 1.01 · 1.02 · 3.01 · 4.03)만 내용이 있다. 그나마 TASK-56 무렵(훅 33개, RAIL-019)에서 멈췄다. main은 훅 39개 · 등록 58건이고, 최상위 2.03은 RAIL-001~025, BL-001~017을 정의한다.
- **실제 동작 설명은 README(L296-453)와 CLAUDE.md.snippet에만 있다.** 생애주기 · 계획 승인 · 작업 순서 · 커버리지 · 전파가 여기 있다. 설계 문서에 있어야 할 내용이 README에 중복되어 있다.
- **최상위 설계는 "키마다 opt-in"까지만 있다**(3.04 §7: 키가 없으면 검사 안 함, 예외 coverageCommand · humanSigners). 절차 묶음 단위 스위치나 갈래 개념은 없다. ADR-023은 "프로젝트가 커버리지 임계값을 정하기"를 기각했다(낮춰서 우회 가능). 갈래 설계가 이 기각과 충돌하지 않으려면, 갈래 설정을 사람만 바꿀 수 있어야 한다. 이는 유저 조건과 같다. 근거 원칙은 P6("레일은 필요한 만큼만").
- **문서 계층 규칙(최상위 00 L59-67):** 요구사항 ID와 원칙은 최상위에서만 정한다. 그래서 갈래 개념도 최상위 결정(ADR)과 요구사항부터 시작하고, 컴포넌트 design/로 전파한다.

## 범위와 순서

```
D1 hooks 현행 동작 정의(설계 문서) ─┐
D2 절차 갈래 · 사람 전용 설정 설계(최상위 → hooks) ─┴→ (나중) 코드 카드: 설정 로더 · config_guard 확장 · 훅별 갈래 · TASK-67~70 재조정
```
- 이번 단계에서는 **draft만 만든다**(D1 · D2). 승인을 받은 뒤 승격해서 실행한다.
- TASK-67~70은 착수하지 않고 보류한다. D2가 끝나면 갈래 구조에 맞춰 범위를 다시 정한다. 예: TASK-68의 승인 검사는 `planApproval` 갈래 안으로 들어간다.

### D1 — hooks 현행 동작 정의 (hooks 저장소 design/, 코드 기준 "있는 그대로")
TASK-65(To Do, "최상위 설계 변경을 hooks design/에 반영")와 범위가 거의 겹친다. 그래서 **새 draft 대신 TASK-65의 범위를 D1로 넓혀 다시 쓴다.** 갈래는 아직 넣지 않고 지금 코드의 동작을 정확히 적는다.
- **3.02 동작 명세(중심):** 카드 생애주기 전체를 적는다. 흐름은 draft 작성 → 커밋 → 승격 → 커밋 → 의존 · 작업 순서 → 커밋 → 승인 → 브랜치 · In Progress → AC 루프 → Done → push. 각 단계마다 어떤 훅이 무엇을 막는지 표로 적는다. 시퀀스는 mermaid, 흐름은 DOT로 그린다.
- **3.01 갱신:** 훅 39개와 등록 58건, 세 가지 성격의 분류, 다이어그램 `01-three-natures.dot`을 재생성한다. 문서마다 다른 숫자(33 · 32 · 34)를 하나로 맞춘다.
- **3.03 훅별 명세:** 훅마다 이벤트 · matcher, 검사 내용, 설정 키, RAIL ID, 실패 메시지를 적는다(조사 표 기반).
- **3.04 인터페이스:** 훅 입력 payload, 출력(deny · additionalContext · exit code), `.claude-code-agile-hooks.json` 키 전체(humanSigners · coverageReportDir 포함), 환경변수(HOOK_SAFETY_LEVEL · CONFIG_GUARD_ALLOW 등), install.sh · merge_settings 동작을 적는다.
- **2.02 · 2.03:** 도메인 모델(카드 · 브랜치 · 착수 · 단계 커밋)과 RAIL-001~025 · BL을 훅에 대응시키는 표를 만든다.
- **3.05:** decision-1~15를 ADR로 옮긴다. decision-13~15의 빈 본문을 채우고, decision-5 · 13의 상태를 superseded로 바로잡는다.
- **4.03 미결:** "코드에 있으나 설계에 없던 것 · 알려진 결함"을 Q로 등록한다(아래 목록).
- **README · snippet:** 동작 설명은 design/를 가리키게 하고, README에는 요약과 설치만 남긴다(중복 제거).

**코드에는 있는데 설계에 없거나 설계와 다른 것** (D1에 기록하고, 고칠 것은 Q로 둔다):
1. 새 훅 6개(require_implementation_plan · stage_committed · work_order · test_layout · coverage_on_done · design_propagation)가 설계 전체에 없다
2. 설정 키 `humanSigners` · `coverageReportDir`가 설계에 없다. `testTimeoutSeconds`는 코드에도 없다(TASK-67)
3. 세션 cwd로 저장소를 판정하는 결함: pre_commit · pre_push · pre_push_coverage · backlog_commit_scope와 backlog 명령 훅 8개. pre_git_safety_check의 `after_cd`가 참고할 구현이다
4. require_active_task는 아무 카드나 In Progress면 통과하고, "task view" 검사는 transcript 아무 곳의 문자열이다
5. require_test_first의 Done 검사는 현재 브랜치 카드에만 걸린다
6. pre_commit_check의 브랜치 규칙은 `task/` 접두어만 보고 ID 일치는 보지 않는다
7. pre_push_coverage_check는 backlog 프로젝트 확인이 없고(모든 저장소에 적용), 통과하면 push를 자동 허용한다
8. 설정 JSON 오류 처리가 훅마다 다르다(예외 · 거부 · 무시)
9. config_guard는 `.claude-code-agile-hooks.json` · `allowed_signers` · git 서명 설정을 보호하지 않는다
10. protect_secrets는 문서에는 HOOK_SAFETY_LEVEL을 읽는다고 적혀 있지만 실제로 읽지 않는다
11. auto_stage(편집 즉시 git add)가 단계 커밋 게이트와 어떻게 맞물리는지 적힌 곳이 없다
12. 사람 판단 지점이 문서마다 "둘"과 "셋"으로 다르다

### D2 — 절차 갈래 · 사람 전용 설정 (최상위 먼저, hooks로 전파)
- **최상위:**
  - 새 ADR: "절차는 갈래를 설정으로 고른다. 설정은 사람만 바꾼다." ADR-023의 '프로젝트가 임계값 정하기 기각'과의 관계를 정리한다. 사람만 바꿀 수 있으면 우회 위험이 해소된다.
  - 새 요구사항 RAIL-026(갈래 설정)과 RAIL-027(설정은 사람만 변경, config-guard 보호)
  - 3.04 §7: 설정 구조(`procedures` 블록)와 기존 키(testCommand · testFirst · humanSigners · coverage*)의 관계, 기본값, 모르는 값 · 잘못된 값의 처리(fail-closed)
- **hooks:** 3.03 · 3.04에 절차 목록과 갈래 표를 적는다. 후보는 조사 표에서 가져온다: activeTask · testFirst · testLayout · stageCommits · intake · planFormat · **planApproval(signed · commit · none)** · startCheckAt · workOrder · designPropagation · pushRequires · coverage · dirtyStop · commitTaskId · autoStage.
- **갈래 하나하나는 유저와 하나씩 정한다.** 이름 · 선택지 · 기본값을 추측해서 채우지 않는다.
- "사람만 변경"의 수단(config_guard 보호 대상 추가 · 변경 감지)도 D2에서 정한다.

## 진행 방법
- D1은 TASK-65를 고쳐 쓴다(`backlog task edit`). D2는 최상위와 hooks에 각각 draft를 만든다. draft마다 SOAP 계획 · AC · DoD를 쓰고, 테스트할 수 없는 항목에는 `(수동)`을 붙인다.
- 문서 작업은 서브에이전트에 맡기고, 장 단위로 커밋한다. 각 커밋에 TASK ID와 `Refs: coralstay-software-factory TASK-n`을 넣는다.
- 착수에는 승인 게이트가 걸린다. hooks 저장소에는 humanSigners가 없어서, **카드를 In Progress로 옮기는 것은 유저가 터미널에서 직접** 한다(D2에서 갈래로 정리될 때까지 임시 운영).

## 검증
- D1: 문서에 적힌 훅 수 · 등록 수가 `settings.hooks.json`과 일치하는지 스크립트로 센다. 각 훅이 RAIL ID를 갖는지(00 추적 규칙) grep으로 확인한다. 깨진 상대 링크가 0인지, 다이어그램이 `build-diagrams.py`로 재생성되는지 확인한다.
- D2: 최상위 ADR · RAIL · 3.04 §7과 hooks 3.03 · 3.04가 같은 갈래 목록을 갖는지 확인한다. 전파 커밋(Refs) 또는 Propagation-None이 있는지 확인한다.
