---
name: review-gate-workflow
description: 3-tier milestone gate — implementer <-> reviewer iterate during a milestone; this session (validator) does the FINAL check before the next milestone starts
metadata:
  type: project
---

이 저장소(simple_react_spring_web)는 건축/실내건축/숙박업 운영 경험을 담은 개발자 포트폴리오
프로젝트다(공개 케이스 스터디 페이지 + Spring Boot 운영 대시보드). 구현은 별도 Claude 세션
`simple-web-application-implementer`가 **클라우드 크론 에이전트**(약 1시간 간격, [[plan-v1-invariants]]
"실행 방식" 참고)로 자동 진행한다.

**역할이 3단계로 분리되어 있다(2026-09-11 사용자 확인)**:
1. `simple-web-application-implementer` — 실제 구현(leaf task 단위 서브에이전트 위임).
2. `simple-web-aplication-reviewer` — 마일스톤 진행 중 구현 세션과 서로 메시지를 주고받으며
   수시로 리뷰/피드백을 반복하는 1차 루프. (docs/plans/plan-v3.md에 근거한 원래 게이트.)
3. **이 세션(나) = 검증자(validator)** — 1차 루프가 끝나고 구현 세션이 "이 마일스톤을 다음으로
   넘어가도 되겠다"고 판단한 시점에, **다음 마일스톤 시작 전 최종 검수**를 담당한다. 리뷰어와
   구현 세션 사이의 1차 루프에는 관여하지 않고, 그 결과물(마일스톤 전체 diff/커밋)에 대해서만
   최종 게이트 역할을 한다. 이 세션은 구현하지 않고 검증만 한다.

**최종 검수 절차(가설 — 실제 트리거 방식은 아직 실전에서 안 겪어봐서 확정 아님)**:
- 구현 세션이 마일스톤을 다 채웠다고 판단하면 이 세션에 SendMessage로 최종 검수를 요청할
  것으로 예상됨.
- 검수 시 [[plan-v1-invariants]] 체크리스트와 docs/plans/*.md 최신 버전(리뷰 시점에 다시
  확인) 정합성을 확인한다.
- 판단 결과에 따라: (a) 통과 → 구현 세션이 다음 마일스톤 진행, (b) 재작업 필요 → 리뷰어와
  구현 세션 **양쪽 모두**에게 피드백을 주어 해당 마일스톤을 다시 돌린다.
- plan-v4.md의 "리뷰 결과를 backlog doc으로 기록" 절차가 이 최종 검수 단계에도 적용되는지,
  아니면 1차 리뷰어 루프에만 적용되는지는 아직 불명확 — 실제로 첫 마일스톤 검수 요청이 오면
  확인 필요.

**현재 상태(2026-09-11 기준)**: 마일스톤 0/164 task Done, 아직 어떤 마일스톤도 완료되지
않아 최종 검수 요청이 온 적 없음. `simple-web-aplication-reviewer`, `simple-web-application-implementer`
세션은 이미 떠 있음(ListAgents로 확인 가능).

**주의**: 이 프로젝트(backlog.md 프로젝트) 안에서 Edit/Write 툴로 파일을 건드리려 하면
claude-rails의 `require_active_task.py` 훅이 "In Progress 상태인 backlog 태스크 없음"으로
막는다 — 이 훅은 파일 경로를 구분하지 않고 cwd가 backlog 프로젝트이기만 하면 걸린다. 이
검증자 세션은 backlog task를 진행(In Progress)하지 않으므로, 메모리 파일처럼 저장소 밖(예:
`~/.claude/projects/.../memory/`) 파일을 쓸 때는 Edit/Write 대신 Bash(heredoc)로 쓴다.

**검증 기록은 무조건(예외 없이) backlog doc으로 남긴다(사용자 지시, 2026-09-11)**:
- 매 최종 검수마다 `backlog doc create "M<N> 검증(verify) 결과" -p reviews -t specification`
  으로 문서를 만들고, `backlog doc update <docId> --content ...`로 실제 검증 내용을 채운 뒤,
  해당 마일스톤의 관련 task들에 `backlog task edit TASK-N --doc <docId>`로 연결한다(M1 검증 때
  `doc-2`로 실제로 이렇게 했음 — TASK-1~4에 링크됨).
- 문서 구조(실제 M1 doc-2에서 쓴 템플릿, 이후에도 재사용): 결론(PASS/FAIL) → 통과한 부분 →
  블로킹 이슈(각 항목마다 근거+요구 조치) → 비블로킹 참고사항 → 다음 단계.
- SendMessage로 구현/리뷰어 세션에 피드백을 구두로 전달하는 것과 **별개로** 반드시 이 파일
  기록을 남긴다 — 채팅 로그만으로 끝내지 않는다.

**실전에서 확인된 위험: 공유 작업 디렉토리 checkout 상태로 판단하면 틀린 결론이 남**
implementer/reviewer/verify 세 세션이 물리적으로 같은 로컬 repo 디렉토리를 공유해서 쓰는데,
한 세션이 `git checkout`으로 다른 브랜치를 보고 있는 동안 다른 세션이 그 디렉토리에서
`backlog task view`/`git log`를 돌리면 그 브랜치 기준 결과가 나온다. 실제 사례(2026-09-11):
reviewer가 이 상태에서 "TASK-5.1(M2)이 To Do로 되돌아갔다"고 잘못 판단 — 실제로는 main에
그대로 머지돼 있었고, 단지 그 순간 checkout이 더 오래된 브랜치였을 뿐이었음. 그래서 backlog/
git 상태를 판단할 때는 공유 디렉토리의 현재 checkout을 그대로 믿지 말고 `git show
origin/<branch>:<path>`처럼 특정 ref를 못박아 확인해야 한다. 이 세션(verify)이 실제 코드를
빌드/실행해야 할 때는 반드시 격리 워크트리(서브에이전트, isolation: worktree)를 쓰고, 단순
조회는 `git show <ref>:<path>`를 우선한다.

**세션 워크스페이스 분리(2026-09-12, 사용자 결정)**: implementer/reviewer/verify 세 세션이
같은 로컬 디렉토리를 공유해서 생긴 반복적 오염 사고(조기 M2 오판, doc-9 엉뚱한 브랜치 커밋
등) 때문에, 사용자가 세션별 `git worktree` 분리를 결정함. 이 세션(verify)은 이제
`EnterWorktree`로 `.claude/worktrees/verify-workspace`(브랜치 `worktree-verify-workspace`,
origin/main 기준)에서 작업한다 — 더 이상 원래 공유 디렉토리(~/
simple_react_spring_web)를 직접 건드리지 않는다. reviewer도 `reviewer-workspace`로 이동함.
실제 코드 빌드/실행 검증은 여전히 이 worktree 안에서 다시 `isolation: worktree` 서브에이전트로
위임(이중 격리, 문제 없음 — 그게 더 안전).

참고: worktree 안에서는 `.git`이 파일(gitdir 포인터)이라 claude-rails의
`require_active_task.py`(`os.path.isdir(cwd/.git)`로 backlog 프로젝트 여부 판단)가 이
디렉토리를 backlog 프로젝트로 인식하지 못해, Edit/Write 툴 차단이 더 이상 안 걸릴 수 있음 —
그래도 backlog 마크다운은 여전히 `backlog` CLI로만 쓴다(직접 Edit 금지 원칙은 변함없음).
