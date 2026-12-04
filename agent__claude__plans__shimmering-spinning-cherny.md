# 나머지 9개 저장소 헤더·라이선스 작업 + 마지막에 ebpf

## Context
공개한 11개 저장소는 헤더(프론트매터 + AGPL-3.0-only)와 줄 끝 `---- N` 표식·하단 노트를 달고 병합·공개를 마쳤다. 남은 9개(GitHub 비공개)에도
같은 작업을 한다(사용자 지시 2026-11-12). ebpf-wire-to-code-tracer는 **제일 마지막**. 규격은 source-header README의 `## 본문 노트 표식`·`### 기존 주석 변환`이 SSOT.
공개 전환은 이번 범위가 아니다(요청 없음).

## 적용 범위 (사용자 결정)
- **포함**: 9개 저장소의 모든 파일 중 source-header가 주석 문법을 아는 것(소스 + 마크다운).
- **제외**: ① LLM이 읽고 만든 `README.md`(84개) ② 학습자가 타이핑하는 `practice/**/main.*`(약 850개) ③ `.skeleton/` 트랜스크라이브 사본 ④ `backlog/**`(Backlog.md 카드가 자기 프론트매터를 갖고 있어 충돌; 도구 기본 제외와 같다)
  ⑤ 도구가 접두사를 모르는 형식(JSON·lock·`.tf`·Makefile 등).
- 다른 `.md`는 헤더 대상(약 1,145개: PITFALLS.md 1,000+, PRACTICE_GUIDE.md, PROJECT_STRUCTURE.md, AGENTS.md, tips/*.md, Lesson-and-learn.md 66 등).
- 표식 범위(기본값, 승인 때 조정): **헤더는 전부, 본문 표식은 손으로 쓴 핵심 소스에만.** 생성 파일(practice 테스트, PITFALLS 등)과 테스트는 헤더만.

## 저장소별 규모 (origin/main 기준, 직접 측정)
| 저장소 | 소스 | 그중 제외(main.*) | 다른 md | 비고 |
|---|---|---|---|---|
| freeride(루트) | 1 | 0 | 0 | layout.yaml |
| handcrafted-cpp | 39 | 0 | 6 | 생성기 `scripts/apply_file_frontmatter.py` 있음 |
| handcrafted-java | 85 | 1 | 4 | 생성기 없음. `src/` 77, `scripts/` 6 |
| handcrafted-python | 1,816 | 440 | 469 | practice 테스트 880 + scripts 495 + PITFALLS 440. **LICENSE PR #1(병합 대기)이 선행** |
| coding-style-refactoring-principles | 1,071 | 358 | 525 | practice 테스트 373 + 기타 318 + scripts 22. 생성기 있음 |
| databases | 197 | 54 | 62 | practice 162 + scripts 33. 생성기 없음 |
| devOps-LifeCycle | 21 | 1 | 72 | Terraform(`.tf`)은 도구 미지원이라 소스 21개뿐. 자체 백로그 있음 |
| toy-project | 517 | 0 | 7 | **커밋마다 `make test`가 개발 VM(rocky-dev)에서 돈다**, testFirst 게이트 |
| coralstay(프로필) | 0 | — | 0 | 할 일 없음 |
| **ebpf (마지막)** | 31 | — | 0 | 아래 별도 절 |

## 접근 방식 (범주별)

### A. 생성 파일 (practice/ 테스트·기타·PITFALLS 등, 약 2,500 + md 1,000)
- 기존 `@file/@path/@book` 배너는 생성 스크립트(`handcrafted-python/scripts/handcrafted/frontmatter.py: apply_all`, cpp·coding-style 각자의 `apply_file_frontmatter.py`)가 만든다.
  `apply_all`은 **자기 배너 정규식만 지우고 새 배너를 맨 위에 다시 붙인다** → source-header 헤더를 먼저 넣으면 재생성 때 배너가 위에 중복된다.
- 해결: **생성기를 고쳐 배너 대신 source-header 헤더를 내보내게** 하고(`banner()`/`apply_banner()`/`_HASH_BANNER_RE` 대체, 옛 배너도 지우고 새 헤더로 정규화)
  `hc frontmatter`(= `apply_all`) 한 번으로 전체 변환한다. 배너 값 매핑은 README의 변환 규칙(B4): `@path` → `title`, `@book` → `description`, `@file`은 title과 같으면 생략.
  파일마다 AI가 읽지 않으므로 비용이 작고 멱등하다. description은 도서·장·절로 만든 정해진 문장.
- 생성기 테스트(해당 저장소에 있는 것)를 먼저 추가/수정(테스트 먼저)하고 읽기 전용 파일(0o444)은 쓰기 전 `chmod`하는 기존 `apply_all` 방식을 따른다.
- databases·java·devOps에는 생성기가 없다: `source-header init` + 경로 기반 정해진 description으로 일괄 삽입(스크립트).
- doctree(공개, 이번 대상 아님)의 `practice` 명령이 만드는 PITFALLS.md는 이후 재생성하면 헤더가 없다 → 후속 메모로만 남긴다.

### B. 손으로 쓴 소스 (scripts/, src/, 설정, 약 1,100)
- `source-header init`으로 헤더 삽입 → AI(서브에이전트)가 파일을 읽고 한 줄 description 작성 → 핵심 파일에만 표식·노트.
- 책마다 반복되는 생성 스크립트(`handcrafted-python/scripts/<도서>/`, 약 495)는 헤더만(표식 생략), `scripts/handcrafted/`(35) 같은 공용 도구와
  cpp `scripts/`, java `src/`, databases·coding-style `scripts/`의 핵심 로직은 표식까지.

### C. 마크다운 (README.md 제외)
- 1번째 줄에 일반 `---` YAML 블록. **본문은 한 글자도 바뀌지 않는다**(헤더 아래가 변환 전과 바이트 동일). GitHub 렌더링에서 프론트매터가 표로 보이는 점은 감수(11개 저장소 설계 문서와 같다).

## 진행 순서와 운영
0. **선행**: handcrafted-python LICENSE PR #1 병합(사용자). 병합 전에는 헤더의 `license:`가 저장소 LICENSE와 달라 L2 경고.
1. **1단계(작고 위험 낮은 것)**: freeride 루트, handcrafted-cpp, handcrafted-java, devOps-LifeCycle, databases.
2. **2단계(생성기 포함·대형)**: coding-style(1,071+525), handcrafted-python(1,816+469).
3. **3단계**: toy-project — **사용자가 VM(rocky-dev)을 켠 뒤**. 커밋은 3~4개로 줄이고 에이전트는 직렬. testFirst 게이트가 소스 편집을 막으므로 `scripts/test/` 아래에 AC를 검증하는 진짜 테스트를 먼저 쓴다(source-header TASK-6 방식).
4. **4단계(마지막)**: ebpf-wire-to-code-tracer.
- **격리**: 저장소마다 `git worktree add`로 `origin/main`에서 작업 브랜치를 판다. handcrafted-python은 로컬 작업 폴더에 미커밋 변경 14,157개가 있어 **절대 건드리지 않는다**.
- **카드**: source-header 백로그에서 보관된 TASK-7~11(freeride, cpp, coding-style, databases, java)을 복원하고 python·devOps용을 새로 만든다(toy-project는 자체 TASK-68). 카드마다 `Plan-Approved`는 사용자 서명 → **한 번에 모아 서명 요청**.
  이전 라운드 교훈: 서브에이전트는 카드가 있는 저장소를 시작 디렉터리로 띄운다(훅이 시작 디렉터리로 카드를 찾는다), 커밋은 에이전트가 아니라 내가 한다(같은 작업 트리 동시 편집 시), `Edit` 도구만 쓰고 훅을 Bash로 우회하지 않는다.
- **커밋 분리**: (1) 인프라(`.mailmap`, `.source-header.json`) (2) 헤더(기계) (3) description (4) 표식. 생성기 변경은 별도 커밋.
- **푸시·PR**: 브랜치 이름이 저장소의 다른 카드 번호와 겹치면 `task/SH-n`처럼 피한다. 푸시는 Touch ID 승인이 걸릴 수 있다. 병합은 사용자.

## 검증 (저장소·언어별, 코드 무변경 증명)
- `.py`: 변경 전후 `ast.dump` 동일. `.sh`: `bash -n` + `shfmt -mn` 구조 동일. `.java`/`.ts(x)`: 줄 끝 표식을 걷어낸 파일이 변경 전과 같고 빌드·테스트 통과.
- `.c/.cpp`: 변경 전후 오브젝트 파일 바이트 동일. `.sql`/`.yaml`/`.toml`: 주석·헤더 외 줄 불변 검사 + 파싱 동일.
- `.md`: 헤더를 뺀 나머지가 변경 전과 **바이트 동일**.
- 전 저장소: `source-header lint --strict .` 종료 코드 0, 표식 번호 연속·노트 1:1, 해당 저장소 기존 테스트·빌드 통과, 생성기는 두 번 돌려도 결과 동일(멱등).
- 각 에이전트 보고는 믿지 않고 내가 같은 검증을 직접 다시 돌린다.

## ebpf-wire-to-code-tracer (마지막)
- 로컬 저장소(커밋 8개, **미커밋 변경 41개 — 사용자 작업 중이라 건드리지 않는다**, worktree로 격리). 추적되는 소스 **31개**(.py 12, .c 10, .h 7, .cpp 2; 루트 15, `progs/` 7, `kray/` 5, `daemon/` 4). `references/`·빌드 산출물은 추적되지 않는다(이전의 63,793개는 착시).
- **라이선스가 둘**: `LICENSE`(AGPL-3.0)와 `LICENSE.GPL-2.0`. 커널 쪽 C는 이미 `SPDX-License-Identifier: GPL-2.0` 주석이 11개 파일에 있다 → 그 파일 헤더의 `license`는 **`GPL-2.0-only`**(SPDX 정식 식별자)이고 기존 SPDX 줄도 같은 값으로 맞춰야 L1 오류가 없다. 사용자 공간 `.py/.cpp`는 `AGPL-3.0-only`. 어느 파일이 어느 쪽인지는 파일별로 판단하고 의심되면 멈추고 묻는다.
- `origin`은 `coralstay/ebpf-wire-to-code-tracer`인데 GitHub에서는 `coralstay-archive`로 이전된 상태(현재 활성 원격 없음). 푸시·공개가 필요하면 새 원격을 만드는 결정이 따로 필요하다(이번 계획 범위 밖, 그때 묻는다).

## 이번에 하지 않는 것
공개 전환, 훅(.githooks)·CI, 기존 주석을 노트로 옮기는 변환(B4 2차), 확장자 없는 파일 지원, doctree 생성기 수정.

## 승인 후 첫 행동
1. 카드(TASK-7~11 복원 + python·devOps 신규)의 AC·DoD·계획을 채우고 서명 요청 목록을 한 번에 드린다.
2. 서명이 오는 대로 1단계 저장소부터 worktree 기준으로 시작한다.
