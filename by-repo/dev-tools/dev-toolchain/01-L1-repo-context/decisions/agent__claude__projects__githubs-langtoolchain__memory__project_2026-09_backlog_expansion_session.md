---
name: project-2026-09-backlog-expansion-session
description: 2026-09-03 session snapshot — 3 new milestones (m-11/m-12/m-13) backlogged from an external review, all To Do, priority order for resuming
metadata:
  type: project
---

2026-09-03 세션에서 langtoolchain에 대한 외부 리뷰(강점/약점 분석)를 코드로 사실검증한 뒤, `backlog` CLI로만 계획을 백로그화했다. **구현은 전혀 시작 안 함 — 전부 To Do 상태.** 커밋 7b3a310로 push 완료(main).

## 생성된 것 (전부 To Do)

- **m-11 다운로드/설치 체인 무결성 검증**: TASK-116(spike, 조사) → TASK-117(하드닝) + 자식 117.1~117.6. 117.6(REPO_URL/BRANCH 오버라이드)과 TASK-120(위협모델 범위 결정기록: 브랜치 드리프트/재현성만 방어, 계정 탈취는 범위 밖)이 이번에 추가됨.
- **m-12 언어 버전 기본값 자동화**: TASK-118(spike, 조사) → TASK-119(구현) + 자식들. TASK-121(동반 도구 uv/poetry 확장, m-12 연장)이 이번에 추가됨 — 자식 121.1(후보 결정, 미결) → 121.2 → 121.3(TASK-119 헬퍼 재사용).
- **m-13 Uninstall 안전성 — 기존 asdf 상태 보호** (신규 마일스톤, Critical): `scripts/uninstall/05_purge_asdf_core.sh`가 `$ASDF_DATA_DIR` 전체를 무조건 `rm -rf`해서 이 도구 설치 전부터 있던 asdf 상태까지 날리는 데이터 유실 리스크 대응. TASK-123(사전 상태 감지) → TASK-124(삭제 범위 축소, dep 123).
- **TASK-122** (마일스톤 없음): TASK-86(mise 감지 로직 스코프 제외 결정, Done)을 재검토할지 여부 — 미결 결정 태스크.

## 우선순위 (사용자 확정, 2026-09-03)

1. m-13 (Critical, 데이터 유실 방지) — 시작점은 TASK-123
2. TASK-121 동반 도구 확장
3. TASK-117.6 REPO_URL/BRANCH 오버라이드 (TASK-117.1과 절충 설계 필요)
4. ~~TASK-122 mise 재검토 여부 결정~~ — 2026-09-03 Done: mise 미사용, TASK-86 결정(문서화까지만) 유지로 확정
5. TASK-120 (이미 결정기록 작성 완료, 후속 조치 불필요)

## 아직 안에 남아있는 미결 판단

- TASK-118.3: 버전 소스 채택안 (git tags/GitHub API vs asdf latest, 아직 비교표 없음)
- TASK-121.1: python 동반 도구 uv vs poetry 미결

## 세션 재개 시 할 일

다음 세션에서 이어받으면: `backlog board view` 또는 `backlog milestone list --plain`으로 이 3개 마일스톤이 여전히 To Do인지 먼저 확인하고(이 메모리는 스냅샷일 뿐 최신 상태 아닐 수 있음), 우선순위 1번인 TASK-123부터 [[project_claude_rails_hooks]]에 정리된 표준 흐름(`task view` → In Progress → `task/TASK-123` 브랜치 → 구현 → 커밋 → Done → push)으로 진행.

**주의**: 이번 세션에서 plan-mode 중 `require-active-task.sh` 훅이 plan 파일(`~/.claude/plans/` 하위, 저장소 밖)에 대한 Write까지 막는 걸 재확인함 — 기존 메모리([[project_claude_rails_hooks]])의 "Write 전반에 걸림" 서술과 일치. 다만 이번 백로그 커밋+푸시(git commit/push)는 task/TASK-ID 브랜치나 In-Progress 상태 없이 main에서 바로 성공함 — 기존 메모리의 "브랜치 없으면 커밋 차단" 서술과 어긋나는 관찰이라 pre-commit-check.sh/pre-push-check.sh가 항상 걸리는 건 아닐 수 있음(백로그 파일만 변경된 경우 예외일 수도). 확실치 않으니 실제 구현 작업(코드 수정) 커밋 시엔 여전히 task 브랜치 워크플로우를 기본으로 가정할 것.
