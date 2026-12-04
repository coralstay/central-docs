# 모든 소스 · 테스트 파일에 "왜 · 동작 · 확인 · 한계" 4절 주석

## Context
유저(2026-11-30)가 주석 형식에 네 가지 질문을 더하기로 했다 — 1) 왜 만들었나(실제로 겪은 불편 · 사고, 기존 기능으로 안 된 이유) 2) 어떻게 동작하나(입력 → 처리 순서 → 출력) 3) 무엇으로 확인했나(테스트 · 실측 · 사용 결과) 4) 어디까지이고 한계는(일부러 안 만든 것, 남은 한계 · 감수한 불편). "4가지를 모든 파일에 주석을 달아."
선택(AskUserQuestion): 형식 = **헤더 바로 아래 고정 4절**, 범위 = **소스 + 테스트**, 순서 = **규칙 먼저, 저장소별 카드**.
지금 형식(source-header README): YAML 헤더(lint 검사) + 줄 끝 `---- N` 표식 + 하단 노트 구역(사람용 관례, lint 없음). 점검(2026-11-29): 내 담당 8개 저장소 헤더는 거의 다 있고 lint 실패 2곳(upkeep runbook 2파일 헤더 없음, commit-tool `.claude/commands/review-full.md`), agile-hooks `hooks/backlog_commit_scope.py` 표식 순서 …17 19 18(내 TASK-77 실수).

## 형식(규격)
닫는 헤더 줄 바로 다음에, 정해진 순서로 4절. 이어지는 줄은 접두사 + 두 칸 들여쓰기. 기존 `[설계 메모]` 자유 서술은 4절 뒤에 그대로 둔다.
```
# ---
# title: …
# ---
# [왜] 겪은 불편 · 사고(카드 · 날짜), 기존 기능으로 안 된 이유
# [동작] 입력: … → 처리: ①…②… → 출력: …(종료 코드 · 파일 · 메시지)
# [확인] 테스트 파일 · 개수 · 결과, 실측 · 실사용(카드 Notes 근거)
# [한계] 일부러 안 만든 것 · 남은 한계 · 감수한 불편
```
- 테스트 파일: [왜] 지키는 규칙 · AC, [동작] 준비 → 실행 → 단언, [확인] "이 파일 자체, 마지막 실행 결과", [한계] 덮지 않는 경우.
- 쓰는 원칙: **사실만 쓴다.** 근거는 카드(Notes · final summary) · decision · 커밋 · 테스트. 근거가 없으면 지어내지 않고 `[확인] 미검증 — <이유>`, `[한계] 알려진 한계 없음(YYYY-MM-DD 기준)`처럼 적는다.
- 줄 끝 표식 · 하단 노트는 지금 규칙 그대로(중요한 곳만, 선택). 테스트 파일은 헤더 + 4절(표식은 선택).
- md · 설정(`*.toml` · `*.yml` · `*.gradle.kts`) 파일: 헤더만(4절 대상 아님). md 는 지금처럼 lint 대상에서 뺀다.

## 단계
### A. 규칙 — source-header 카드 1장 (+ 결정 문서)
- decision(source-header): 4절 형식 · 범위 · 사실만 원칙.
- `README.md` 헤더 형식 절에 4절 규격과 예시, `templates/*`(python · shell · sql · go · typescript) 갱신.
- `source-header.py` lint 규칙 추가(테스트 먼저, `test_source_header.py`):
  - **Q001** 4절 누락 · 순서 틀림 — 처음엔 **warning**(`--strict` 면 error). 전 저장소 적용이 끝나면 별도 카드로 error 승격(지금 error 면 각 저장소 pre-commit 훅이 바로 커밋을 막는다).
  - **N001** 줄 끝 표식 번호 연속 · 노트 1:1 — 지난 논의 추천 1번, 이번 순서 실수를 기계가 잡게 한다. warning.
- `new` 명령이 4절 자리를 채운 뼈대를 만든다.
- 주의: source-header 에 In Progress 카드 TASK-26 · 27 · 28 이 남아 있다. TASK-28 은 손대지 않는다(유저 지시). TASK-26 · 27 은 노트 변환 카드라 이번 형식에 맞춰 닫을지 유저에게 따로 묻는다.

### B. 적용 — 내 담당 저장소마다 카드 1장(규칙 카드 병합 뒤, 한 번에 한 장)
순서와 규모(소스 / 테스트): agile-hooks 46/50 → dev-toolchain 23/20 → agent-orchestrator 14/23 → coding-agent-git-commit-tool 3/23 → source-header 6/2 → upkeep 9/3 → troubleshooting 2/0 → factory 1/0.
각 카드에 그 저장소의 지난 점검 결과도 함께 넣는다:
- agile-hooks: `backlog_commit_scope.py` 표식 순서(18 ↔ 19) 고침
- upkeep: runbook `secretive_short_read_repro.py` · `framing_demo.c` 헤더 + 4절(source-header DRAFT-11 은 upkeep 파일이라 이 카드로 옮기고 그 draft 는 보관)
- coding-agent-git-commit-tool: `.source-header.json` 에서 md 제외
카드마다: 파일별로 카드 · decision · 테스트를 읽고 4절을 쓴다 → `source-header lint --strict` 0 → 테스트 · 커버리지 그대로 통과(주석만 바뀜) → Done → PR(머지 명령 + 맥락).

### C. 다른 담당
- Antigravity: upkeep DRAFT-19(sh/py 경계 한 줄)에 "주석 형식 = source-header README(헤더 + 4절)" 한 줄을 더한다. 적용은 Antigravity 가 자기 저장소에서.
- 다른 Claude 세션(ebpf · toy-project): 이 세션은 손대지 않는다. 결과만 알린다.

## 하지 않는 것
md · 설정 파일에 4절, Antigravity · 다른 세션 저장소 직접 수정, Q001 을 처음부터 error 로.

## 검증
- A: `test_source_header.py` 에 Q001 · N001 테스트(통과 · 누락 · 순서 · 1:1 어긋남), coverageCommand, 각 저장소에서 `source-header lint` 가 warning 만 내고 exit 0 인지.
- B: 저장소마다 `source-header lint --strict` exit 0, 기존 테스트 · 커버리지 결과가 변경 전과 같음, `git diff` 가 주석 줄만 바꿨는지(`git diff -U0 | grep '^[+-][^+-]' | grep -v '^[+-]\s*\(#\|//\|--\)'` 결과 없음).

## 진행(워크플로)
이 계획 승인 → source-header draft(A) + decision → 유저 확인 → 승격 → Plan-Approved 서명 → 테스트 먼저 → 구현 → Done → PR. B 는 A 병합 뒤 저장소마다 draft → 승격 → 서명 순.
