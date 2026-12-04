# 워크스페이스 실행 파일 설치 목록과 설치 명령 (dev-toolchain `workspace tools`)

## Context
유저(2026-11-17): "이 프로젝트를 사용하려면 설치하는 실행파일들 모두 리스트업해서 설치방법까지 스크립트로 만들어."
업스트림 소스 빌드는 하지 않는다. 지금 방향(진입점 `~/githubs/bin`, 실체는 Homebrew 등)이 맞다.
범위: `~/githubs/bin` 명령 54개와 그걸 설치하는 데 필요한 선행 도구까지(유저 선택).

확인한 사실:
- `~/githubs/bin` 54개의 최종 실체는 다음과 같다.
  - Homebrew formula 31개(gh, ripgrep, neovim, tlrc, …)
  - Homebrew cask 1개(tflint)
  - opensource sync 산출물 6개(yq·fzf·fzf-tmux는 upstream/bin 바이너리, bats·shellspec는 스크립트, backlog는 node_modules 바이너리)
  - uv tool 1개(vulture)
  - 시스템 1개(`/usr/bin/jq`)
  - 내 저장소 15개(스크립트 13 + 빌드 필요 2: agent-orchestrator `./gradlew installDist`, doctree `.venv`)
- **Homebrew 패키지를 설치하는 곳이 없다.** `scripts/oss_sync.sh:70-130`의 `populate_ref_bins`는 `/opt/homebrew/bin/<x>`가 이미 있을 때만 링크한다. 그래서 새 Mac에서는 `bin/` 절반 이상이 끊긴다.
- 선행 도구: Xcode CLT·Homebrew·asdf·언어 런타임(.tool-versions 8종)은 `dev-toolchain install`(sh, 01_bootstrap_asdf가 Homebrew 설치기를 체크섬 고정)이 이미 맡는다. claude CLI(cask `claude-code`), Secretive(cask, 사람 서명 키), uv(asdf)도 필요하다.
- decision-24: 새 코드는 py(표준 라이브러리, 시스템 python3 3.9), 진입점만 sh.

## 설계
### 목록 `workspace/tools.tsv`
열: `명령<TAB>공급자<TAB>패키지<TAB>비고`. 공급자는 아래 중 하나다.
- `brew <formula>` / `cask <name>`
- `uv-tool <pkg>`
- `oss <name>` → `dev-toolchain sync`(oss_sync)가 만든다
- `repo <저장소 경로>` (+ 빌드 명령이 있으면 비고에 `build: ./gradlew installDist` 같은 식으로)
- `system` (OS 기본, 설치 안 함)
- `prereq` (선행 도구: xcode-clt, homebrew, git, claude, secretive, uv, java/gradle 등 — 설치는 `dev-toolchain install` 또는 cask로)
머리 주석에 형식과 "새 Mac 순서"를 적는다.

### 명령 `dev-toolchain workspace tools <sub>` (scripts/workspace.py 확장, py)
| 서브 | 동작 |
|---|---|
| `status` | 행마다 OK / MISSING(명령이 안 풀림) / WRONG-PROVIDER(실체가 다른 공급자). `bin/*`과 목록 대조(누락·초과). 어긋남 있으면 1 |
| `install [--dry-run]` | 순서: ① prereq 확인(없으면 설치 안내 후 중단) → ② 빠진 brew formula를 한 번에 `brew install` → ③ 빠진 cask `brew install --cask` → ④ `uv tool install` → ⑤ `dev-toolchain sync`(oss) → ⑥ 저장소 빌드(빌드 산출물이 없을 때만) → ⑦ `workspace link`. 이미 있으면 건너뛴다 |
| `capture` | 지금 머신에서 `bin/*`의 realpath로 공급자를 분류해 tools.tsv를 다시 쓴다(결정적). prereq 행은 보존 |

README에 "새 Mac에서 처음부터" 절을 둔다: Xcode CLT → `curl … | sh`(dev-toolchain install) → `workspace bootstrap` → `dev-toolchain sync` → `workspace tools install` → `workspace status`·`tools status`.

## 비즈니스 규칙
- B1 (AC #3) install은 빠진 것만 설치한다. 이미 있는 패키지를 업그레이드·삭제하지 않는다(`brew upgrade`·`uninstall` 없음).
- B2 (AC #1) links.tsv의 `githubs bin/*` 이름 집합과 tools.tsv의 명령 집합이 같다(테스트로 강제).
- B3 (AC #3) sudo·GUI가 필요한 선행 도구(Xcode CLT, Homebrew)는 tools install이 직접 설치하지 않고 안내만 한다(그건 `dev-toolchain install` 몫).
- B4 (AC #3) `--dry-run`은 아무 명령도 실행하지 않는다.
- B5 (AC #4) capture는 결정적이고 prereq 행을 지우지 않는다.

## AC (DRAFT-20 → TASK-178 예정)
1. `workspace/tools.tsv`가 명령 54개 전부와 선행 도구를 공급자·패키지·빌드 방법과 함께 담는다. B2를 검사하는 테스트가 있다.
2. `tools status`가 상태 분류와 종료 코드를 지키고, 지금 머신에서 0이다.
3. `tools install`이 위 순서를 지키고 빠진 것만 설치한다. dry-run은 부작용이 없다. 선행 도구가 없으면 안내 후 중단한다(B1·B3·B4).
4. `tools capture`가 결정적이고, 지금 머신에서 다시 돌려도 diff가 0이다(B5).
5. README에 "새 Mac에서 처음부터" 순서와 `tools` 사용법이 있다.
6. pytest가 가짜 `brew`/`uv`/`git`/`dev-toolchain` 실행 파일로 위를 샌드박스에서 검증한다. 표식은 `<ID>#n`·`#Bk`.

DoD: pytest 전체 통과, ruff, `/usr/bin/python3` 실행, shellspec 회귀 없음, source-header lint 0, 실제 머신에서 `tools status` 0과 `tools install --dry-run`이 "할 일 없음"을 출력.

## 진행
- 먼저: TASK-177 AC #3을 유저 결정대로 고친다("중복 줄 제거, 실제 탐색 순서 동일, `.zprofile`은 로그인 비대화형 셸용으로 유지"). 그리고 체크·final summary·Done·PR까지 간다.
- DRAFT-20 생성 → 유저 확인 → 승격 → Plan-Approved 서명 → 테스트 먼저 → 구현(서브에이전트) → 내가 재검증·커밋 → PR.
- 실제 머신에서는 `install --dry-run`만 돌린다. 진짜 설치는 지금 할 일이 없으니 실행하지 않는다.

## 하지 않는 것
업스트림 소스 빌드, 버전 고정(Homebrew는 최신. 설치된 버전은 status에 표시만), Linux 지원, 새 Mac 실제 재현(언젠가 VM으로).
