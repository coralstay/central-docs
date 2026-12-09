# 처음 쓰는 사용자 준비(4번): doctor · 설치 프로필 · 개인 훅 분리 · 서명 설정 · 튜토리얼

## Context
정해 둔 순서의 4번. claude-code-agile-hooks 는 공개 저장소인데, 처음 받은 사람이 바로 쓰기 어렵다.
- README 설치 절이 `cd ~/githubs/claude-code-agile-hooks && ./install.sh` — 실제 경로는 `coralstay-software-factory/components/claude-code-agile-hooks` 라 그대로 치면 실패한다. 전제 조건(python3 · git · backlog CLI · uv)도 한곳에 없다.
- install.sh 가 훅 34개(등록 58건)를 무조건 전부 건다. 개인용 관측 · 기록 훅(standup · bounty board · nerf receipts · context hogs 등)까지 남의 세션에 걸리고, SessionStart 컨텍스트가 커진다(개인 훅 출력 포함 32KB 넘친 적 있음).
- 사람 서명(Plan-Approved · Manual-Verified) 게이트가 `human-signers` 지문 · `~/.ssh/allowed_signers` · git ssh 서명 설정에 기대는데, 처음 사용자는 무엇이 빠졌는지 알 길이 없다(README 계획 승인 절에만 흩어져 있음).
- 설치가 됐는지, 무엇이 빠졌는지 한 번에 점검하는 명령이 없다.
유저 선택(2026-12-09): 대상 = 둘 다(다른 개발자 기본 + 새 머신의 나), 프로필 = safety · backlog · personal 3단(기본 backlog), 튜토리얼 = 샌드박스 + 문서.

## 카드(저장소 claude-code-agile-hooks, 한 번에 한 장 · 순서대로)

### A. 설치 절 바로잡기 + `doctor`
- README '설치 방법' 절: 실제 경로(클론 위치 기준 상대 경로), 전제 조건 표(python3 ≥ 3.9 · git · backlog CLI · uv/uvx), 설치 뒤 `doctor` 로 확인.
- `scripts/doctor.py`(py, decision-26 — install.sh 진입점은 sh 유지, `install.sh --doctor` 는 이 py 로 넘김): 항목마다 OK · WARN · FAIL + 고치는 명령 한 줄.
  - 도구: python3 버전, git, backlog CLI, uv
  - 설치: `~/.claude/hooks/claude-code-agile-hooks/` 파일이 저장소와 같은지(해시), workflow_guide.md, settings.json 에 설치 프로필의 훅이 모두 등록됐는지 · 등록된 경로가 실제 있는지
  - 서명: git `gpg.format=ssh` · `user.signingkey` · `gpg.ssh.allowedSignersFile`, `human-signers` 존재 · 지문 형식
  - (cwd 가 backlog 프로젝트면) `.claude-code-agile-hooks.json` 형식 · testCommand 실행 가능 여부(실행은 안 함)
  - 종료 코드: FAIL 있으면 1, WARN 만 있으면 0
- 재사용: `scripts/merge_settings.py` 의 훅 항목 식별(이벤트 · matcher · 명령), `hooks/session_start.py` 의 frontmatter 처리.

### B. 설치 프로필 + 개인 훅 분리
- 훅 → 프로필 표(`profiles.tsv`: 훅 파일, 프로필). safety: block_dangerous_commands · case_insensitive_guard · protect_secrets · protect_tests · config_guard · config_watch · pre_git_safety_check · instructions_audit · reserved_tag_guard · permission_auto_allow · dedup_drift_guard · pre_compact_backup · auto_stage(검토), backlog: + session_start · require_* · pre_commit_check · pre_push_check · pre_push_coverage_check · backlog_commit_scope · block_stop_if_dirty · context_flags, personal: + standup_autopilot · bounty_board · nerf_receipts · context_hogs · dead_rules_audit · dead_end_registry · recap_archive · session_logger · pipeline_trace · pr_provenance_stamp. 프로필은 누적(personal ⊃ backlog ⊃ safety).
- `install.sh --profile safety|backlog|personal`(기본 backlog) → py 단계가 settings.hooks.json 에서 그 프로필 훅만 골라 병합. 다른 프로필로 바꾸면 이 저장소가 건 항목 중 프로필 밖 것은 settings.json 에서 뺀다(다른 도구 항목은 그대로 — merge_settings 의 '추가 전용' 원칙을 '이 저장소 항목만 정리'로 넓힘). 설치한 프로필을 설치 디렉터리에 기록 → doctor 가 읽는다.
- 나(새 머신)는 `--profile personal`.

### C. 서명 설정 도우미
- `scripts/setup_signing.py`(유저가 실행, 기본은 미리보기): ssh-agent · 파일 키 목록을 보여 주고 사람 키 · AI 키를 고르게 해, `human-signers` 지문, `~/.ssh/allowed_signers` 줄(human · ai-claude-code), git 전역 ssh 서명 설정을 '무엇을 쓸지' 보여 준 뒤 `--apply` 로만 쓴다. 이미 있으면 건드리지 않고 차이만 보인다.
- README 계획 승인 절에 '처음 설정' 소절로 연결. doctor 의 서명 항목이 이 스크립트를 가리킨다.
- 하지 않는 것: Secretive 등 특정 키 에이전트 설치 · 키 생성(안내 링크만).

### D. 튜토리얼(샌드박스 + 문서)
- `scripts/make_tutorial_sandbox.py`: 임시 위치에 git · backlog init, 예제 소스 · 테스트, `.claude-code-agile-hooks.json`(testCommand · testFirst · humanSigners), To Do 카드 1장(SOAP 계획 · AC 2 · DoD)을 main 에 커밋. agent-orchestrator `scripts/make-sandbox.sh`(AO-33)를 참고하되 py.
- `docs/tutorial.md`: 그 샌드박스에서 Claude 세션으로 draft → 승격 → 사람 서명(Plan-Approved) → In Progress · task 브랜치 → 테스트 먼저 → 구현 → Done → push 차단 · 허용까지. 훅이 막는 장면(테스트 없이 소스 편집, Done 전 push, 서명 없이 착수)을 일부러 한 번씩 보여 주고 메시지를 읽는 법을 적는다.

### (후속, 다른 저장소) dev-toolchain
- '새 머신의 나': `dev-toolchain workspace bootstrap` 뒤에 agile-hooks `install.sh --profile personal` 과 doctor 를 안내 — dev-toolchain 에 draft 로만 남긴다(이번 범위 밖).

## 하지 않는 것
훅 동작 변경(프로필은 '어느 훅을 거느냐'만), 훅 디렉터리 재구성(DRAFT-4), 라우터 · 디스패처(DRAFT-3), CI.

## 검증
- A: doctor 테스트(가짜 HOME · 가짜 PATH 로 OK/WARN/FAIL 각 경우), README 경로 · 전제 조건 테스트, 실제 머신에서 `install.sh --doctor` 출력.
- B: 프로필별 병합 결과 테스트(safety 만 → backlog → personal → 다시 safety 로 줄이기, 다른 도구 항목 보존), 모든 훅이 정확히 한 프로필에 속하는지, 실제 설치 후 doctor.
- C: 가짜 HOME 에서 미리보기 · --apply · 이미 있음 · 차이, 실제 키는 쓰지 않음.
- D: 샌드박스 스크립트 테스트(카드가 승격 가능한 형식, 테스트 명령이 처음엔 통과), 유저가 튜토리얼을 한 번 따라가 보는 수동 검증.
- 모든 카드: coverageCommand 100%, source-header lint --strict 0.

## 진행
이 계획 승인 → 카드 A draft(계획 · AC · DoD) → 유저 확인 → 승격 → 서명 → 테스트 먼저 → 구현 → Done → PR → 다음 카드. 카드마다 draft 를 보여 드린다.
