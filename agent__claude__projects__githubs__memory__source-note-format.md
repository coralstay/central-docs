---
name: source-note-format
description: 소스 주석 포맷 확정(2026-11-06) — 프론트매터 + 줄 끝 `# ---- N` 표식 + 파일 하단 노트 구역; 규격 본문은 source-header README '본문 노트 표식'(TASK-23 Done, PR #1)
metadata:
  type: project
---

2026-11-06 확정. 모든 사용자 소스(~/githubs)에 아래 포맷을 쓴다. 신규 파일뿐 아니라 이미 주석이 있는 파일도 일괄 변환한다.

```python
#!/usr/bin/env python3
# ---
# title: work-order
# description: 카드 상태를 읽어 편집 허용 여부를 판단한다
# authors: [coralstay]
# license: AGPL-3.0-only
# status: draft
# task: TASK-75
# created_date: '2026-11-01'
# updated_date: '2026-11-06'
# ---
# SPDX-License-Identifier: AGPL-3.0-only

def resolve_target_repo(cmd, cwd):  # ---- 1
    ...
        return DENY  # ---- 2

# ======== 노트 ========
# 1 대상 저장소 결정
#   설명: ...
#   관련: hooks/require_active_task.py · tests/test_gate.py
#   개념: cd / git -C / BACKLOG_CWD 우선순위
# 2 모르면 차단
#   설명: ...
#   개념: fail-closed
```

- 헤더 필드·status·lint 규칙은 `dev-tools/source-header/README.md`가 SSOT(필수: title, description, authors, license, status, created_date, updated_date).
- 코드 쪽 표식은 줄 끝 `<접두사> ---- N`(번호만), 번호는 파일 안 1부터 연속. 접두사 `#` / `//` / `--`.
- 설명은 파일 맨 아래 `======== 노트 ========` 구역에 `N 제목` → `설명 / 관련: / 개념:` 순서(없는 항목 생략). 표식:노트 = 1:1.
- 중요한 지점(진입점, 불변식, 비자명한 결정, 외부 연동)에만 단다.

**Why:** 코드 읽는 흐름이 끊기면 안 된다(코드 위 설명 방식은 사용자가 거절). 설명은 한곳에 모은다.
**How to apply:** 규격 본문은 source-header README '본문 노트 표식' 절(TASK-23, PR #1 병합 대기)이 SSOT다. 범위(2026-11-06 확정): 목표는 GitHub에 올라간 coralstay 저장소 20개 중 12개 — central-docs-collector, omnivim, source-header, agent-orchestrator, claude-code-agile-hooks, doctree, react-next-spring-postgresql-terraform-aws(toy-project 전체 포함), coding-agent-git-commit-tool, dev-toolchain, upkeep, troubleshooting, coralstay-software-factory(루트). 카드는 저장소당 1장(헤더+표식 합본 13장 = TASK-23 포함). **toy-project도 이번엔 제외(2026-11-11 사용자 결정)**: 카드 source-header 쪽이 아니라 toy-project 안의 TASK-68은 In Progress로 둔다. 이유: 커밋 훅이 `make test`를 돌리는데 Mac에서는 Rocky 개발 VM(ssh rocky-dev)으로 프록시되어 VM이 꺼져 있으면 모든 커밋이 실패하고 커밋당 수 분~10분이 걸린다. 재개하려면 VM을 켜고, `testFirst`가 소스 편집을 막으므로 `scripts/test/` 아래에 진짜 AC 테스트를 먼저 쓰는 방식으로 한다. **이번엔 제외** (freeride 제외 이유, 사용자 정정 2026-11-11: freeride는 이미 자체 구조가 잡혀 있어서): freeride 계열 7개(freeride, handcrafted-cpp/java/python, coding-style-refactoring-principles, databases, devOps-LifeCycle; source-header TASK-7~11 보관함, 나중에 복원 가능), coralstay 프로필 저장소(README·LICENSE뿐), ebpf-wire-to-code-tracer(GitHub에 없음, 올린 뒤에; TASK-14는 유지). doctree는 TASK-15로 복원해 포함. freeride 복원 시 제외 대상은 .md, 학습자가 타이핑하는 `main.<ext>`, `.skeleton/` 사본이고, 생성기(`apply_file_frontmatter.py`)는 프로젝트별로 따로 있음. Related: [[source-header-ssot]], [[license-agpl]]
