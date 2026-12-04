# upkeep 저장소 + 운영 카드 Done 게이트 재설계(사람 서명 필수)

## Context
- 계기: TASK-20(보관·재초기화)을 Done으로 옮기려 하자 require_test_first가 AC·규칙·DoD 전부의 테스트 표식을 요구해 막았다. 운영 카드에는 쓸 테스트가 없다.
- 반대로 TASK-3·16은 브랜치가 task/TASK-20이어서 같은 검사를 받지 않고 Done이 됐다. 게이트에 구멍이 있다는 뜻이다.
- 점검해 보니 사람 서명 판정도 우회할 수 있다. `~/.ssh/allowed_signers`, 저장소 설정의 `humanSigners`, `.git/config`의 `gpg.ssh.allowedSignersFile`은 config_guard가 보호하지 않는다. 이 문제는 지금 Plan-Approved에도 해당한다.
- 운영 카드(TASK-17~22)가 헤더 도구 저장소 source-header에 있고, 운영 스크립트는 버전 관리 밖(`~/githubs-backup`)에 있다. CLI로 일하다 생긴 문제는 카드 Notes에 흩어져 있다.
- 유저 결정(2026-11-06):
  - 수동 항목은 `[수동 검증]` 접두어를 붙인다.
  - 수동 카드 Done에는 사람 서명이 필수다.
  - 수동 AC에 묶인 비즈니스 규칙도 증거와 사람 서명으로 통과한다(b).
  - 이 대화에서 나온 우회 경로 A1~D3은 모두 막는다.
  - 운영 저장소 이름은 `upkeep`, 운영 중 마찰 기록 라벨은 `friction`이다.

## 1. upkeep 저장소 (~/githubs/upkeep, Private, 공개 안 함)
- **구성**:
  - `backlog/`
  - `scripts/`: `~/githubs-backup/2026-11-01/`의 reinit.sh, reinit-preview.sh, archive-transfer.sh와 identity/*.sh를 옮긴다. 출력물과 백업 데이터는 그 자리에 둔다.
  - `runbooks/`: 키 교체, 보관, 재초기화, 공개 절차.
  - `.gitignore`: KEYS.md 같은 로컬 전용 파일.
  - AGPL LICENSE와 소스 헤더.
- **`.claude-code-agile-hooks.json`**:
  - `testFirst`: sourceGlobs `scripts/**`, testGlobs `tests/test_*`
  - `humanSigners`: `["human"]` (2절 A 이후에는 지문 고정 파일로 바뀐다)
- **부트스트랩**: 저장소가 생기기 전에는 카드를 만들 곳이 없다. 그래서 첫 커밋만 카드 없이 한다. 내가 파일을 준비하고, 유저가 사람 서명으로 첫 커밋을 만들고 `gh repo create coralstay/upkeep --private`와 push를 한다.
- **카드 이관**: backlog에는 카드를 옮기는 기능이 없다.
  - upkeep에 새 카드를 만든다. 원래 카드의 설명, AC, 규칙, Notes, 증거는 옮기고, 수동 항목에는 `[수동 검증]`을 붙인다.
  - 각 카드에 "source-header TASK-n에서 이관"을 적고, 원래 카드를 참조로 연결한다.
  - 대상: source-header TASK-17·18·19·20·21·22, DRAFT-4(ebpf·handcrafted-python).
  - source-header 쪽 원래 카드는 `backlog task archive`로 보관한다. Done 처리가 아니어서 게이트를 우회하지 않는다. 이관할 곳은 Notes에 적는다.
  - upkeep의 In Progress 카드는 유저가 새로 Plan-Approved 서명을 한다.
- **friction draft**: 라벨 `friction` + `tool:<이름>`. 내용은 증상과 원인 추정만 적고, 고치는 카드는 해당 저장소에 두고 연결한다. 지금까지 모인 것:
  1. tool:gh: 옮긴 저장소의 옛 주소가 자동 연결돼 `gh repo view`가 성공함 (reinit.sh의 owned_here로 해결)
  2. tool:bash: bash 3.2에서 `$var` 바로 뒤의 한글이 변수 이름에 붙어 unbound variable
  3. tool:upkeep-scripts: push 실패를 끝남으로 오판함. 스크립트는 원격 상태로 확인해야 함
  4. tool:git: `rm -rf .git` 하면 info/exclude가 사라짐
  5. tool:antigravity: commit.gpgsign을 우회해 서명 없이 커밋함 (gap → 3절 pre-push, GF-130)
  6. tool:agile-hooks: 세션 작업 폴더를 기준으로 판정함 (→ agile-hooks TASK-67)
  7. tool:agile-hooks: 운영 카드를 Done으로 못 옮김 (→ 2절 B)
  8. tool:agile-hooks: 브랜치의 카드가 아니면 Done 게이트를 건너뜀 (gap → 2절 B)
  9. tool:agile-hooks: 서명자 설정이 보호되지 않음 (gap → 2절 A)
  10. tool:agile-hooks: 설치본과 저장소가 어긋남 (test_block_dangerous_commands.py)
  11. tool:backlog: `draft create`에 `--ac`가 없고, 저장소 사이에 카드를 옮길 수 없음
  12. tool:tests: 테스트가 날짜와 전역 git 설정에 의존함 (→ source-header DRAFT-3)
  13. tool:toy-project: _vm.sh가 UseKeychain을 뺌 (→ toy-project DRAFT-24)
  14. tool:claude-code: settings.json과 ~/.claude는 유저만 고칠 수 있음 (의도된 마찰, 기록만)

## 2. claude-code-agile-hooks
### A. 사람 서명자 지문 고정 (새 카드, 먼저 함): A1~A3
- **사람 키 지문 파일**: `~/.claude/hooks/claude-code-agile-hooks/human-signers`에 사람 키 지문(SHA256:…)을 둔다. config_guard가 보호하는 위치라서 유저만 만들고 고칠 수 있다.
- **판정**: `%G?` = G이고 `%GK`가 이 지문 목록에 있어야 사람 서명이다. 서명자 이름(principal)과 `humanSigners`로는 판정하지 않는다.
- **git 실행**: 훅이 git을 부를 때 `-c gpg.ssh.allowedSignersFile=$HOME/.ssh/allowed_signers`를 넘겨 저장소 로컬 설정을 무시한다.
- **지문 파일이 없거나 형식이 틀릴 때**: 거부하고, 만드는 명령을 안내한다. 예: `ssh-keygen -lf ~/.ssh/secretive_git_signing.pub`
- **적용 대상**: require_implementation_plan(Plan-Approved). B의 Manual-Verified도 같은 판정을 쓴다.
- **테스트**:
  - AI 키를 allowed_signers에 `human`으로 넣어도 거부한다
  - humanSigners에 AI principal이 있어도 거부한다
  - 로컬 allowedSignersFile을 바꿔도 거부한다
  - 지문이 맞으면 통과한다

### B. TASK-69 재작성 (source-header DRAFT-2 흡수): 수동 검증 Done 게이트
- **표기**: AC·DoD 본문이 `[수동 검증]`으로 시작한다. 기존 `(수동)` 끝 표기는 쓰지 않으며, 쓰던 카드는 바꾼다.
- **증거 줄**: 수동 AC·DoD와 그 AC에 묶인 규칙(b)은 테스트 표식 대신 Notes에 `- 증거: <ID>#n|#B<k>|#D<n> — …` 줄이 있어야 한다. 줄마다 다시 확인할 수 있는 근거가 하나 이상 있어야 한다(C3). 근거로 인정하는 것:
  - 백틱으로 감싼 명령
  - 7자리 이상 커밋 해시
  - `/`가 들어간 경로
  - URL
- **사람 서명**: `[수동 검증]` 항목이 있는 카드는 Done 때 HEAD에서 닿는 커밋 중 제목이 정확히 `Manual-Verified: <ID>`이고 A의 사람 서명인 커밋이 있어야 한다.
  - 그 커밋 본문의 `Card-Digest: <sha256>`이 지금 카드에서 계산한 digest와 같아야 한다(C1·C2).
  - digest 대상은 정규화한 AC·DoD·규칙·증거 줄이다.
  - 거부 메시지는 수동 항목과 증거 요약, 서명 명령(`git commit --allow-empty -S -m "Manual-Verified: <ID>" -m "Card-Digest: …"`)을 보여 준다.
- **승인 시점과 비교 (B1~B3)**: Plan-Approved 커밋 시점의 카드(`git show <승인 커밋>:<카드 파일>`)와 비교해서, 다음 중 하나라도 있으면 거부한다.
  - `[수동 검증]`이 새로 붙음
  - 규칙과 AC의 연결이 바뀜
  - AC·DoD·규칙이 지워지거나 문구가 바뀜

  바꿔야 할 때는 Plan-Approved를 다시 받는다.
- **수동 전용 카드 (B4)**: AC가 모두 수동인 카드의 브랜치가 merge-base 이후 `sourceGlobs` 파일을 바꿨으면 거부한다.
- **브랜치 무관 (8번 friction)**: `-s Done`은 지금 브랜치의 카드가 아니어도, 그 프로젝트의 어느 카드든 검사한다. 수동이 아닌 항목은 지금처럼 테스트 표식을 요구한다.
- **검사 CLI**: `scripts/card_gate.py`를 만든다. 같은 판정을 하는 독립 실행 CLI로, `work_order.py`처럼 설치본 옆에 둔다. 3절의 pre-push와 4절의 CI가 쓴다.
  - 훅은 "외부 import 없음" 규칙을 지킨다. 그래서 같은 로직을 훅 안에 두고, 훅과 card_gate.py의 결과가 같은지 확인하는 테스트를 둔다.
- **완료 기준**: coverageCommand 100%. README와 CLAUDE.md.snippet에 반영한다.

## 3. coding-agent-git-commit-tool: pre-push 플러그인 (새 카드): D1~D2
- `githooks/pre-push.d/` 디스패처와 `card-gates` 플러그인을 만든다.
- 동작: push되는 ref의 커밋 범위에서 `status: Done`으로 바뀐 카드마다 card_gate.py를 실행한다. Claude 훅이 없는 Antigravity나 직접 쓰는 터미널에도 걸린다.
- 같은 플러그인에서 push되는 커밋 중 서명 없는(N) 커밋을 거부한다. 5번 friction이며 GF-130과 연결한다.
- `--no-verify`(D3)는 4절에서 막는다.

## 4. upkeep: CI 최종 방어선 (이관한 TASK-21·17 확장)
- 필수 검사 워크플로를 만든다. PR에서 Done으로 바뀐 카드마다 `Plan-Approved`와 `Manual-Verified` 커밋이 있는지, GitHub에서 Verified인지, 사람 키 지문과 맞는지를 확인한다.
  - 서명 키 지문은 워크플로 설정에 고정한다.
  - 판정은 card_gate.py를 그대로 쓴다.
- 무료 요금제에서 필수 검사(ruleset)는 public 저장소에서만 강제된다. private 저장소는 2·3절의 로컬 방어에 의존한다. 이 점을 runbook에 적는다.

## 실행 순서와 역할
1. 이 계획이 승인되면 draft를 만든다. 유저가 확인한 뒤 promote하고 커밋한다.
   - upkeep: 부트스트랩 뒤에 이관 카드, friction draft 14장
   - agile-hooks: A, B (TASK-69 재작성)
   - commit-tool: pre-push
2. upkeep 부트스트랩: 내가 파일을 준비하고, 유저가 서명한 첫 커밋과 create, push를 한다. 그다음 카드를 이관하고 원래 카드를 보관한다.
3. A → B → 3절 순서로 구현한다.
   - 구현은 각각 서브에이전트(워크트리)가 맡고, 테스트 먼저(`<ID>#n` 표식) 쓴다.
   - 설치(`install.sh`)는 config_guard 때문에 유저가 실행한다. 유저가 `human-signers` 지문 파일도 만든다.
4. upkeep의 TASK-20(이관본) 등에 증거 줄을 정리한다. 유저가 `Manual-Verified`에 서명하면 Done으로 옮기고 push한다. TASK-19 AC #4(AI 서명 커밋 Verified)도 이때 확인한다.
5. 4절 CI는 이관한 TASK-21·17에서 한다.
6. 지금 source-header `task/TASK-20` 브랜치(커밋 3개, push 안 함)는 이관 때 정리한다. 카드 보관 커밋과 함께 PR을 낸다.

## 검증
- **A**: 우회 시나리오 3종(AI 키를 human으로 등록, humanSigners에 AI 추가, 로컬 allowedSignersFile 변경)이 모두 거부되고, 사람 키는 통과한다. 테스트와 실제 저장소 양쪽에서 확인한다.
- **B**:
  - 운영 카드(이관한 TASK-20)는 증거 줄과 Manual-Verified가 있으면 Done이 되고, 하나라도 빠지면 거부된다.
  - 승인 뒤 `[수동 검증]` 추가, 규칙 재연결, 서명 뒤 증거 수정, 다른 브랜치에서 Done 전환이 각각 거부된다.
  - 수동 전용 카드가 sourceGlobs를 바꾸면 거부된다.
- **3절**: 서명 없는 커밋 push, Manual-Verified 없는 Done 카드 push가 git 단계에서 거부된다. Claude 밖 터미널에서 확인한다.
- **upkeep**:
  - `gh repo view coralstay/upkeep`이 PRIVATE이다.
  - 스크립트가 옮겨졌고 `~/githubs-backup`의 출력물은 그대로다.
  - source-header의 이관 대상 카드가 archive에 있다.
