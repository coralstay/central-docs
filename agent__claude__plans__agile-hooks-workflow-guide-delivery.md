# 워크플로 안내문을 훅과 함께 배달한다 (CLAUDE.md 블록 대신 session_start 가 출력)

## Context
유저(2026-11-18): 훅(강제)과 `~/.claude/CLAUDE.md`의 워크플로 안내문이 어긋나 있다. 반대 관점(안내문은 짧게, 상세 규칙은 README와 훅 차단 메시지)으로 가고, `/backlogging` 언급은 지운다. 배달 방식은 "session_start 훅이 항상 출력"으로 정했다.

- 어긋나는 원인은 설치 경로가 다르기 때문이다. `install.sh`는 훅(`hooks/*.py`)은 매번 덮어쓰지만, 안내문(`CLAUDE.md.snippet`)은 `~/.claude/CLAUDE.md` 마커 블록에 처음 한 번만 붙인다. 그래서 블록이 2026-10-11 판에서 멈췄다(39줄 + 유저 수정). 저장소 안내문 원본은 101줄로 늘었다.
- 이미 있는 것: `hooks/session_start.py`(SessionStart 훅)가 세션 시작 때 `additionalContext`로 안내를 넣는다. 다만 지금은 backlog 프로젝트 안에서 시작한 세션에만, `backlog instructions overview`만 넣는다(`session_start.py` main, `is_backlog_project(cwd)` 분기).

## 설계
1. **안내문 파일**: `hooks/workflow_guide.md`(새 파일, 약 20줄). 훅과 같은 폴더라 `install.sh`의 `cp hooks/*` 범위에 맞춘다(필요하면 `cp` 대상에 `.md` 추가). 내용은 아래와 같다.
   - 이 환경은 backlog 카드 워크플로를 훅으로 강제한다. 훅이 막으면 메시지대로 따르고 우회하지 않는다.
   - 브리핑 → plan mode 계획 → draft(SOAP · AC · DoD) → 승격과 `--add-ref`·`--doc`
   - `Plan-Approved`는 사람이 자기 키로 서명한다(Claude는 만들지 않는다). 승인 전에는 실행하지 않는다.
   - 실행: view → In Progress → `task/<ID>` → AC마다 테스트(`<ID>#n`·`#Bk`) → 구현 → 커밋. 단계마다 커밋한다. 범위 밖은 먼저 묻는다.
   - 대상 저장소 판정. 다른 저장소는 리터럴 경로로 다룬다.
   - 완료: 증거 → 체크 → final summary → Done. push는 Done 뒤에만, 병합은 사람이 한다.
   - 상세 규칙은 저장소 README가 SSOT라고 안내한다.
   - `/backlogging`·포팅 메모는 넣지 않는다.
2. **`session_start.py`**:
   - 세션 위치와 무관하게 **항상** `workflow_guide.md`를 `additionalContext`로 낸다.
   - backlog 프로젝트 안이면 기존 내용(`backlog instructions overview`, 무결성 경고)을 이어 붙인다.
   - 안내문 파일이 없으면 조용히 건너뛴다. SessionStart는 막을 수 없으므로 실패해도 세션을 방해하지 않는다.
3. **`CLAUDE.md.snippet` 삭제**. `install.sh`의 3단계(CLAUDE.md에 붙이기)도 삭제한다.
   - 대신 `~/.claude/CLAUDE.md`에 옛 마커 블록이 남아 있으면 "이제 session_start가 안내합니다. 블록을 지우세요"라는 안내만 낸다(자동 삭제 안 함, 기존 원칙 유지).
4. **README**: 안내문 배달 방식 절을 고친다. 안내문에서 빠진 상세 규칙이 README에 모두 있는지 대조한다.
5. **테스트**: snippet 문구를 단언하던 테스트 4곳을 README·안내문 대상으로 바꾼다(`test_require_stage_committed.py:251`, `test_require_implementation_plan.py:713`, `test_require_design_propagation.py:809`, `test_require_test_layout.py:285`). 새 테스트를 더한다.
   - 비프로젝트 cwd에서도 안내문을 낸다
   - 프로젝트에서는 안내문 + overview를 낸다
   - 안내문이 없어도 오류가 없다
   - 안내문이 짧다(줄 수 상한)
   - `/backlogging`이 없다
   - install이 CLAUDE.md를 건드리지 않는다

## 유저가 할 일(병합 후)
`install.sh` 재실행 → `~/.claude/CLAUDE.md` 1~39행(마커 블록)을 지운다. 백업은 내가 미리 떠 둔다. 서브에이전트 · 다이어그램 원칙은 그대로 둔다.

## 비즈니스 규칙
- B1 (AC #1) 안내문은 README에 없는 규칙을 두지 않는다(README가 SSOT).
- B2 (AC #2) 안내문은 세션 위치와 무관하게 매 세션 출력되고, 실패해도 세션을 막지 않는다.
- B3 (AC #3) install은 사용자의 `~/.claude/CLAUDE.md`를 쓰거나 지우지 않는다(안내만).
- B4 (AC #1) 안내문은 짧게 유지한다(줄 수 상한을 테스트로).

## 카드
agile-hooks 백로그 새 draft → 유저 확인 → 승격 → Plan-Approved 서명 → 테스트 먼저 → 구현(서브에이전트) → coverageCommand 100% → 설치 후 새 세션에서 안내문이 보이는지 확인 → PR.
브랜치는 PR #4(TASK-75) 병합 뒤 main에서 판다.

## 하지 않는 것
README 상세 규칙 재작성, 블록 밖의 유저 원칙(서브에이전트 · 다이어그램).
