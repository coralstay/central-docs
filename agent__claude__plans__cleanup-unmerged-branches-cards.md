# 미병합 브랜치와 오래된 카드 정리 — source-header · upkeep

## Context
유저(2026-11-22): "원격에 모든 디렉터리를 뒤져서 머지할 거 찾아와. 모두 머지하게." → 열린 PR은 0개다. 대신 PR로 올라가지 않은 로컬 작업 브랜치가 남아 있다. "정리 카드를 먼저 하고 진행하자."(TASK-179 담당 기록보다 먼저)

확인한 사실:
- **source-header**
  - `task/TASK-4`: 커밋 89개(원격 71 + 미push 18). 백로그 파일만 담겼다. 2차 헤더 작업 카드 TASK-29~41, 사람 서명 15개, 2026-11-17 Done 처리가 들어 있다. main에 충돌 없이 합쳐진다.
  - `task/TASK-25`: 커밋 25개, 원격 없음. README + `test_source_header.py`(ruff ERA001 안내). 충돌 없이 합쳐진다.
  - `task/TASK-20`: 커밋 6개, 원격 없음. 백로그만 담겼고 `backlog/work-order.md` 하나가 충돌한다.
  - main 쪽 백로그는 이 브랜치들을 반영하지 못해 낡았다.
  - 카드 상태: In Progress 15장, To Do 7장. 실제로 끝났는데 Done이 아닌 카드가 섞여 있다.
    - TASK-4: AC 4/4, final summary 있음, PR 병합됨
    - TASK-5·6·12·13·15·24: 11-12 공개 라운드에서 적용하고 PR까지 병합됐는데 AC가 0/4다
    - TASK-3·16: AC 4/4, 8/8
  - upkeep으로 옮긴 운영 카드 TASK-17~22의 원본이 여기 그대로 남아 있다.
- **upkeep**
  - `task/TASK-1`: 커밋 53개, 원격 없음. 운영 카드 TASK-1~6과 `runbooks/secretive-short-read/`가 담겼다. main에는 이 카드들이 아예 없다(main에는 TASK-7만 있다). `backlog/work-order.md` 하나가 충돌한다.

## 방식 (저장소마다 카드 1장)
1. **정리 브랜치**: 새 카드 번호로 `task/<ID>`를 origin/main에서 판다. 기존 브랜치들을 차례로 merge한다. 이력을 보존하려고 rebase나 squash는 하지 않는다.
   - `work-order.md` 충돌은 손으로 풀지 않는다. 합친 뒤 `work-order`로 다시 생성한다(파일 머리 주석의 규칙).
   - 기존 브랜치는 병합 뒤 지운다. 원격 `task/TASK-4`도 지운다.
2. **카드 분류**: 카드마다 하나로 분류한다. 근거(병합된 PR·커밋·lint 출력)가 있는 것만 상태를 바꾼다.
   | 분류 | 처리 |
   | --- | --- |
   | 실제로 끝남 | AC·DoD를 증거와 함께 체크하고 final summary를 쓴 뒤 Done. 증거는 병합 PR 링크·커밋 해시·지금 main에서 돌린 `source-header lint --strict` 결과 |
   | 다른 곳으로 옮김 | source-header TASK-17~22 → "upkeep TASK-n으로 이관" 노트 후 archive(기록은 남는다) |
   | 다른 담당 | TASK-35(handcrafted-python → Antigravity), TASK-14·36(ebpf → 다른 Claude 세션): 노트로 담당을 적고 To Do 유지 |
   | 접은 일 | TASK-28 · DRAFT-14: **손대지 않는다**(유저 지시: 먼저 꺼낼 때까지 그대로) |
   | 아직 남은 일 | TASK-18·19·20·26·27 등: 남은 AC를 노트로 적고 상태 유지. 증거가 애매하면 유저에게 묻는다 |
3. **upkeep**: TASK-1~6을 main에 처음 들인다. TASK-2·3·4는 원래 Manual-Verified 게이트(agile-hooks TASK-73, 미구현)를 기다리는 카드라 상태를 유지하고 노트만 남긴다.
4. **검증**: 합친 뒤 저장소 테스트(source-header pytest, upkeep pytest)와 lint, `backlog task list`가 정상인지 확인한다. 분류표 전체를 Notes에 첨부한다.
5. **PR**: 저장소마다 1개. 병합은 유저가 한다.

## 비즈니스 규칙
- B1 근거 없는 Done 금지. 증거 링크·출력이 없는 카드는 상태를 바꾸지 않는다.
- B2 이력 보존: rebase·squash·force push를 하지 않는다. 기존 브랜치의 사람 서명 커밋(Plan-Approved)이 그대로 남아야 한다.
- B3 TASK-28 · DRAFT-14는 건드리지 않는다.
- B4 Antigravity · 다른 세션 담당 저장소의 파일은 고치지 않는다(카드 노트만).

## 카드
- source-header 정리 카드(AC: 브랜치 3개 병합 · 카드 분류·처리 · 이관 카드 archive · 검증/PR)
- upkeep 정리 카드(AC: task/TASK-1 병합 · 카드 상태 노트 · 검증/PR)
- 각각 draft → 유저 확인 → 승격 → Plan-Approved 서명 → 작업 → PR. 끝나면 TASK-179(담당 기록)로 돌아간다.

## 하지 않는 것
남은 카드의 실제 작업(TASK-18 민감정보 정리 등), Antigravity 저장소의 미push 커밋 · 미커밋 변경(담당에게 알림만), TASK-73 구현.
