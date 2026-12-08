---
name: public-release-2026-11-12
description: "2026-11-12 coralstay 개인 계정의 11개 저장소를 원본 그대로 공개(Public) 전환했다; 복사본(-public)·조직 방식은 폐기, 보안 설정은 일부러 안 켬"
metadata:
  node_type: memory
  type: project
  originSessionId: 41fe8e1b-243b-46de-b62f-e4d11454d6a5
  modified: 2026-12-08T09:44:51.240Z
---

2026-11-12 공개 전환 완료. 개인 계정 `coralstay`의 원본 저장소 11개가 PUBLIC이다: central-docs-collector, omnivim, source-header, dev-toolchain,
coralstay-software-factory, agent-orchestrator, claude-code-agile-hooks, coding-agent-git-commit-tool, doctree, upkeep, troubleshooting.
나머지 9개는 비공개: freeride 계열 7개(freeride, handcrafted-cpp·java·python, coding-style-refactoring-principles, databases, devOps-LifeCycle),
react-next-spring-postgresql-terraform-aws(toy-project), coralstay(프로필).

**2026-12-08 변경: upkeep 은 다시 PRIVATE.** 내용 점검(비밀값 0, 대신 아직 안 고친 보안 약점 기록 — DRAFT-18 같은 gh 토큰 · SSH 키 공유, DRAFT-6 · 10 — 과 키 구성 · 과거 민감정보 위치 표)을 본 유저가 직접 `gh repo edit --visibility private` 했다. README 의 'Private 전용'과 맞춘 것. 지금 공개 저장소는 10개. troubleshooting 은 공개 유지(업스트림용 분석).
같은 날 유저는 upkeep 을 지우려다 남기기로 했고, 이름(upkeep)이 무슨 뜻인지 와닿지 않아 다른 이름을 검토 중이다(후보 workspace-ops 등, 미정).
(참고: source-header TASK-28 은 2026-11-30 유저 결정으로 상태만 To Do 로 바뀌었다 — 내용은 그대로.)

**Why:** 사용자 목표는 "주석을 모두 달고 그 레포를 공개"다. 처음엔 이력 없는 `-public` 복사본 11개를 만들어 올렸으나(검사·서명 검증 완료) 사용자가
"조직·복사본 말고 그냥 개인 레포에 공개"로 바꿔 복사본 11개를 삭제하고 원본을 공개로 전환했다. 복사본 삭제는 훅이 `gh repo delete`를 막아 사용자가 직접 했다.

**How to apply:**
- 공개 전 검사는 현재 파일(gitleaks 0건)과 원격 이력 전체(gitleaks 0건, 옛 계정·이메일 0줄)를 했다. dev-toolchain 의 gitleaks 2건은 커밋 해시가 든 문장 오탐이다.
- 사용자가 알고 그대로 공개한 것: upkeep 의 `scripts/identity/`(키 이름, AI 키 Touch ID 없음, rocky-dev VM), source-header backlog 카드의 VM·사설 IP·`~`,
  doctree 의 드라이브 링크·책 내용, omnivim `practice/`(책 예제 파생 저작권 정리는 upkeep TASK-16 에서 이미 했음 — 다시 문제 삼지 말 것).
- 비밀값 push 보호·스캔·main 보호 규칙은 **일부러 켜지 않았다**("제품이 아니니 열어 둬도 된다"). 다시 제안하지 말고 사용자가 요청할 때만 한다.
- 훅 확대(`.githooks` 설치, source-header TASK-28)와 CI 검사(DRAFT-14)는 사용자가 "토끼굴"이라며 접었다. 로컬 흔적은 정리했다(hooksPath 해제, task/SH-28 브랜치 삭제,
  원격 troubleshooting task/TASK-28 삭제). 카드(TASK-28, DRAFT-14)는 source-header 백로그에 기록으로 남아 있다.
- **CI·훅 얘기는 사용자가 먼저 꺼낼 때까지 하지 않는다.** 사용자가 "CI는 나중에"를 두 번 말했다(2026-11-12). TASK-28·DRAFT-14는 제안·보관 권유 없이 그대로 둔다.
- 사용자는 방향이 갈래로 퍼지면(훅·CI·카드) 바로 접으라고 한다. 목표 직선(주석→공개)을 먼저 지킨다.

**2차 라운드(나머지 9개 저장소 헤더·표식, 2026-11-12 지시)**: 계획 ~/.claude/plans/shimmering-spinning-cherny.md 승인됨. 카드 source-header TASK-29~36 승격 완료(freeride 루트, cpp, java, devOps, databases, coding-style, python, ebpf=맨 마지막), toy-project는 TASK-68(VM 필요).
적용 규칙: README.md(LLM이 만든 것)·학습자 main.*·.skeleton·backlog/** 제외, 다른 md는 헤더 대상, 생성기(cpp·python·coding-style의 apply_file_frontmatter)는 배너 대신 헤더를 내보내게 고친다.
**진행(2026-11-12 밤)**: 6개 저장소(freeride, devOps-LifeCycle, databases, handcrafted-java, handcrafted-cpp, coding-style; TASK-29~34)와 후속 TASK-37~39(재생성 스크립트가 헤더를 보존하는 keep_header; databases·cpp·coding-style) 모두 병합·정리 완료. worktree 는 ~/githubs-work 에 하나도 남기지 않음.
**남음**: handcrafted-python(TASK-35, 서명 없음·사용자가 폴더 작업 중이라 "기다려야 해" — 시작 신호 전까지 worktree 도 만들지 않음), toy-project(TASK-68, VM 필요), ebpf(TASK-36 맨 마지막, 서명 필요, GPL-2.0-only 커널 C).
미결정: snippets.py 가 Jekyll 프론트매터로 시작하는 파일을 내보내는 곳은 재생성 결과가 [source-header][Jekyll] 두 블록이 됨(권고: 그대로 둠).
선행: handcrafted-python LICENSE PR coralstay/handcrafted-python#1(사용자 병합).

Related: [[source-note-format]], [[fresh-start-2026-11]], [[license-agpl]]

**보관 조직도 전부 공개(2026-11-17)**: `coralstay-archive`의 옛 이력 보관본 18개를 모두 PUBLIC으로 바꿨다(Archived 유지; 비공개였던 12개는 보관 해제→공개→재보관). 사용자가 옛 이력에 gmail([REDACTED_EMAIL] 24줄, source-header)·coralstay·coralstay·coralstay·로컬 경로·사설 IP가 있다는 걸 듣고 "그냥 모두 공개하자. 귀찮다."로 결정 — 다시 문제 삼지 말 것. 개인 계정 20개는 11-01 재초기화본(새 이력)이고, 비공개 9개는 그대로다.
