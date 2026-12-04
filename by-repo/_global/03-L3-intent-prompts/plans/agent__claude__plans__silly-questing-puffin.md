# [플랫폼] 개발 VM 접속 키를 Secretive(ai-claude-code)로 교체

## Context
- TASK-69 에서 VM 접속 키를 "파일 키 + 암호 필수(B2) + 맥 키체인(UseKeychain)"으로 만들었다.
- 그런데 이 맥의 ssh-agent 는 Secretive 라 파일 키를 받지 않는다(`ssh-add` → agent refused). 그 결과 키체인에 암호가 남지 않거나 꺼내지지 않아, 스크립트의 BatchMode ssh 가 수시로 `Permission denied` 로 실패한다.
  - 2026-11-29 진단: 서버는 키를 받아들였고(`Server accepts key`), 실패는 맥 쪽 서명이었다. 로그인 키체인은 no-timeout 인데도 SSH 암호 항목이 없었다.
  - 이 때문에 make test·커밋 훅·TASK-36 실행 확인이 반복해서 멈췄다(11/18, 11/21, 11/26, 11/29).
- 유저 결정(2026-11-29): VM 접속을 이미 agent 에 있는 Secretive 키 `ai-claude-code`(Secure Enclave, 암호·Touch ID 없음)로 바꾼다.
- 결과: 파일 개인키·암호·키체인 의존이 없어진다. 개인키는 Secure Enclave 밖으로 나오지 않는다.

## 설계
- 새 변수 `VM_SSH_PUBKEY`(기본 `~/.ssh/secretive_ai_claude_code.pub`)를 `scripts/_vm.sh` 이름 블록에 둔다. `VM_SSH_KEY`(파일 개인키)는 없앤다.
- 생성 ssh 블록(`vm_write_ssh_config`)
  - `IdentityFile <공개키 경로>` + `IdentitiesOnly yes` + `IdentityAgent <Secretive 소켓>`
  - 소켓은 `$SSH_AUTH_SOCK` 를 그대로 쓰거나 `VM_SSH_AGENT` 로 덮을 수 있다.
  - `UseKeychain`·`AddKeysToAgent` 는 뺀다. HostKeyAlias·StrictHostKeyChecking accept-new 는 그대로 둔다.
- 사전 검사 `vm_check_agent_key`
  - 공개키 파일이 없거나 agent(`ssh-add -l`)에 그 지문이 없으면, 이유와 해결(Secretive 앱에서 키 확인)을 출력하고 실패한다.
  - `vm_verify_identity` 실패 안내(`vm_ssh_fail_hint`)도 ssh-add/키체인 대신 이 검사로 바꾼다.
- `vm-create`
  - seed 의 `ssh_authorized_keys` 에 이 공개키를 넣는다.
  - `vm_make_key`·`vm_check_existing_key`(파일 키 생성·평문 키 거부)는 없앤다.
  - B2 는 "VM 접속에 파일 개인키를 만들거나 쓰지 않는다"로 바꾼다.
- 기존 VM 이전: `make vm-authorize`(1회)
  - 맥 터미널에서 대화형 ssh(암호 입력 가능)로 VM `~/.ssh/authorized_keys` 에 새 공개키를 더한다.
  - 그다음 BatchMode 로 새 키 접속을 확인한다.
  - 옛 파일 키 줄은 확인 뒤 지운다(`--drop-old`).
  - 파일 키 정리(`~/.ssh/board-rocky9.8_ed25519*`)는 README 안내만 한다. 지우는 건 유저가 한다.
- 다른 에이전트(Antigravity)용 `ai-antigravity` 키는 이번 범위가 아니다. `VM_SSH_PUBKEY` 로 바꿔 쓸 수 있다는 것만 README 에 적는다.

## 카드 (승인 후 draft → 승격 → Plan-Approved 서명)
제목 `[플랫폼] 개발 VM 접속 키를 Secretive(ai-claude-code)로`, TASK-36 보다 먼저(TASK-36 이 이것에 의존).

AC:
1. ssh 블록이 Secretive 공개키·IdentityAgent 를 쓰고, UseKeychain·파일 개인키 참조가 없다.
2. 공개키 파일이나 agent 의 키가 없으면 VM 명령 전에 이유·해결을 출력하고 실패한다.
3. vm-create 가 그 공개키로 VM 을 만들고, 파일 키를 만들지 않는다.
4. `make vm-authorize` 로 기존 VM 에 새 키를 넣고 BatchMode 접속을 확인한다. `--drop-old` 는 확인 뒤에만 옛 키를 지운다.
5. README 를 갱신하고(이름 표·키 절·옛 파일 키 정리 안내), TASK-69 #5 관련 테스트를 새 규칙으로 바꾼다.

비즈니스 규칙:
- B1 (AC #2) 키를 확인하지 못하면 fail-closed
- B2 (AC #3) VM 접속용 파일 개인키를 만들지 않는다
- B3 (AC #4) 옛 키 제거는 새 키 BatchMode 성공 확인 뒤에만

## 실행
1. 테스트 먼저(`scripts/test/vm_test.sh`, 가짜 ssh-add·ssh), 구현은 서브에이전트(메인 작업 디렉터리).
2. 유저가 별도 터미널에서 `make vm-authorize` 를 한 번 실행한다(옛 키 암호 입력). 지금 Claude 쪽 ssh 가 막혀 있어 이 한 번만 대화형이 필요하다.
3. 부모가 `make test` 로 검증 → 독립 리뷰 → Done. 그 뒤 TASK-36 2단계(stash@{0})를 되돌려 실행 확인·커밋으로 이어간다.

## 고칠 파일
`scripts/_vm.sh`(이름 블록·vm_write_ssh_config·vm_ssh_fail_hint·vm_create·키 함수), `scripts/vm.sh`(authorize 하위 명령), `Makefile`(vm-authorize), `scripts/test/vm_test.sh`, `README.md`.

## 검증
- 맥: `bash scripts/test/vm_test.sh`·repo·k8s·source-header 전부 0 실패, shellcheck 0.
- 실 VM: `ssh -o BatchMode=yes board-rocky9.8 hostname` 이 키체인 없이 성공한다. 맥 재시동·로그아웃 뒤에도 성공하는지 유저 확인.
- 커밋 훅 `make test` 녹색.
