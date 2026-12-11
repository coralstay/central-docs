---
trigger: always_on
description: ~/githubs 저장소별 담당 규칙(남의 담당 저장소는 draft 만 · 읽기만), ~/githubs/bin 통합 CLI 우선 사용, sh/py 경계, 주석 4절 형식
---
# coralstay 작업 규칙 (~/githubs)

## 저장소별 담당

`~/githubs` 아래 저장소는 저장소마다 담당 에이전트가 하나 있다(Claude Code · Antigravity · 다른 Claude 세션). 같은 저장소를 두 에이전트가 함께 고치지 않는다.

- 작업을 시작하기 전에 대상 저장소의 담당을 확인한다: `dev-toolchain workspace owner <경로>`
  - 담당 표의 원본은 dev-toolchain `workspace/repos.tsv`의 담당 열이다. 이 규칙에는 표를 옮겨 적지 않는다.
- 결과가 `antigravity`면 그 저장소에서 자유롭게 일한다.
- 결과가 `antigravity`가 아니면(`claude`, `claude-other`) 그 저장소에 할 일을 draft 만 만들고(`backlog draft create`, draft 1장 = 커밋 1개) 코드 · 설정은 읽기만 한다. draft 는 담당 에이전트가 이어받는다. backlog 가 없는 저장소면 유저에게 알린다.
- 결과가 `unknown`이면(목록에 없는 저장소) 손대기 전에 유저에게 묻는다.
- 커밋은 자기 키(ai-antigravity)로 서명한다. 다른 에이전트의 키나 사람 키(human)로 서명하지 않는다.
- 근거: dev-toolchain decision-25(2026-12-08 유저 확정 절)

## ~/githubs/bin 통합 CLI 우선 사용

- 작업을 수행할 때 `~/githubs/bin/`에 등록된 통합 CLI 명령어(자체 제작 도구 · 핀 고정 `@oss` 도구)로 실행할 수 있는 일이면, 임시 셸 조합·수동 스크립트·시스템 전역 바이너리 대신 **`~/githubs/bin/` 명령어를 최우선으로 사용**한다.
- 사용 가능한 CLI 목록의 원본(SSOT)은 `~/githubs/bin/README.md`와 dev-toolchain `workspace/tools.tsv`이며, 필요 시 `ls ~/githubs/bin`으로 확인한다(이 규칙에 전체 목록을 옮겨 적지 않는다).

## sh / py 경계

- 처음 진입점(원격으로 받아 처음 실행하는 `install.sh` 등)만 sh 로 둔다. 셸이 source 하는 설정 조각은 셸 문법, 생성물(`gradlew` 등)과 셸 템플릿은 대상이 아니다. 나머지 실행 파일은 py 로 쓴다(시스템 python3 3.9 · 표준 라이브러리). 근거: dev-toolchain decision-26

## 주석 형식

- 소스 · 테스트 파일은 source-header README 를 따른다: 파일 머리 YAML 헤더, 그 바로 아래 [왜] [동작] [확인] [한계] 4절(근거 있는 사실만, 근거가 없으면 '미검증'), 필요한 줄에만 줄 끝 `---- N` 표식과 하단 노트. `source-header lint` 로 확인한다. 근거: source-header decision-1
