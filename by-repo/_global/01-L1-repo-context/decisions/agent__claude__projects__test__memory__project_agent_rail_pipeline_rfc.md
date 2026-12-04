---
name: project-agent-rail-pipeline-rfc
description: Ongoing multi-agent SDLC orchestrator RFC (backlog.md + claude-rails + git-format + JVM orchestrator) — where it lives and current status
metadata:
  node_type: memory
  type: project
  originSessionId: 0470b035-6afa-4543-8f7a-9eedcaa0adc3
  modified: 2026-09-20T22:44:10.226Z
---

사용자가 개인 프로젝트로 설계 중인 멀티에이전트 SDLC 오케스트레이터 RFC 문서.
Implementer/Reviewer/Verifier/Logger 4-역할 에이전트를 backlog.md 태스크
단위로 동적 스폰·회수하고, Java 25 JVM 오케스트레이터가 정책을 외부 주입.

**어디 있는지**:

- 아티팩트(정본, 버전관리됨): https://claude.ai/artifact/6Q7dUhE3EE4rf6RjmSQVi8
- 로컬 사본: `~/Desktop/agent-rail-pipeline-rfc.html`
- 인용 출처 27개 다운로드 모음: `~/Desktop/agent-rail-pipeline-references/`
  (`README.md`에 각주 번호별 파일·상태 정리돼 있음)

**핵심 구성 요소**(전부 로컬 `~/githubs/`에 실재):

- `backlog.md` — 오픈소스 CLI(MrLesk/Backlog.md), 채택만 함. 실제 상태값은
  To Do/In Progress/Done 3개뿐(7개 아님 — 한 번 잘못 쓴 적 있으니 주의),
  마일스톤은 평평한 목록(중첩 없음), 태스크는 `parentTaskId`로 서브태스크
  가능, `--dep`로 의존성 선언하면 `isReady`/`isBlocked`를 자동 계산해줌.
- `claude-rails` — 사용자가 이 설계를 위해 직접 만든 Claude Code 훅 모음
  (28개 훅, 브리핑→draft→promote 워크플로 강제).
- `git-format` — 사용자가 직접 만든 git 훅 도구. 커밋 토큰 사용량 실측
  로직(`post-commit`의 `measure_claude_code_token_usage()`)이 이미 있어서
  Logger 설계가 이걸 그대로 재사용함.

**문서의 성격**: 처음엔 캐주얼한 정리 노트였다가, 여러 차례 박사디펜스급
독립검증(가짜 인용 발견·정정)과 리서치 라운드를 거쳐 지금은 각주 31개짜리
RFC로 발전함. 방어할 결론을 먼저 정해둔 게 아니라 "에이전트를 왜·언제·
어떻게·얼마나 써야 하는가"라는 호기심에서 출발했다는 게 저자 본인이 밝힌
동기 — 이 프레이밍을 문서 전체가 유지해야 함.

**작업 스타일 관련 교훈**: 리서치를 서브에이전트에 위임할 때 DOI/arXiv ID가
붙은 학술 인용은 검증 없이도 신뢰할 만했지만, 블로그·마케팅 페이지발 수치
(예: 특정 프레임워크 벤치마크, 특정 기업 도입 사례명)는 실제로 몇 개나
근거 없이 지어진 것으로 드러났음 — 이후 항상 원문 대조 검증을 거침. 이
경험칙을 이 프로젝트 안에서는 계속 적용 중.

**진행 상태(마지막 확인 시점 기준)**: 실행 기반 결정(언어=Java25+virtual
thread, 프로세스 격리, 정책 주입 방식)은 거의 다 확정. 판단 기준(Reviewer의
pass/fail 기준, Verifier·AC 판정 기준)은 본인 PKM 완성 대기 중이라 의도적
으로 비워둠 — 추측으로 채우지 않기로 함. 다음 실질적 단계는 12절에 명시된
"walking skeleton"(Implementer 1개만 스폰→토큰집계→`/clear`→회수).
