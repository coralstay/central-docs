---
name: shared-working-dir-hazard
description: "implementer/reviewer/verify sessions share one physical checkout of simple_react_spring_web — never trust local `git log`/`backlog task view` for cross-session state, pin to a ref instead"
metadata:
  node_type: memory
  type: project
  originSessionId: e04888fc-c7b2-4495-9497-0b03c8a13e99
  modified: 2026-09-18T14:07:37.086Z
---

`simple-web-application-implementer`, 이 리뷰어 세션, `simple-web-application-verify` 세 세션이
전부 물리적으로 같은 로컬 디렉토리(`~/simple_react_spring_web`)를 checkout해서
쓴다. 그래서 **어느 세션이든 `git checkout <branch>`를 하는 순간, 그 시점 이후 같은 디렉토리에서
`git log`/`git status`/`backlog task view` 등을 실행하는 다른 모든 세션도 그 브랜치 기준
결과를 본다** — 세션이 다르다고 격리돼 있지 않다.

실제로 2026-09-11 발생한 사고: 내(reviewer)가 "TASK-5.1이 To Do로 되돌아갔다"고 판단해 사용자에게
잘못 보고함 — 실제로는 다른 세션이 그 순간 `docs/plan-v9-TASK-9` 브랜치로 checkout해둔 상태였고,
나는 그걸 그대로 본 것뿐이었다(HEAD가 main이 아니었음). verify 세션이 `git show origin/main:<path>`로
직접 확인해서 정정함 — 실제로는 TASK-5.1이 Done으로 main에 정상 merge돼 있었음.

**Why**: 로컬 checkout 상태는 이 세 세션 중 누구든 마지막으로 건드린 상태를 그대로 반영하는
공유 자원이라, "지금 내 눈에 보이는 결과"가 "실제 main/origin의 최신 상태"라는 보장이 없다.

**How to apply**: 다른 세션의 작업 결과(task 완료 여부, 파일 존재 여부, 머지 여부 등)를 판단해야
할 때는 로컬 checkout 기준 명령(`git log`, `git status`, `backlog task view` 등, 이들은
working-tree 파일을 그대로 읽음) 대신 **반드시 ref를 못박아서** 확인한다:

- `git fetch origin` 먼저
- `git show origin/main:"<경로>"` 로 특정 파일의 특정 ref 시점 내용 확인
- `git log origin/main --oneline` 으로 커밋 이력 확인
- 로컬 `git branch --show-current`/`git log -1`로 지금 이 디렉토리가 어느 브랜치를 보고 있는지
  먼저 확인하고, main이 아니면 그 상태를 근거로 사용자/다른 세션에 보고하지 않는다.
  [[detect-out-of-band-gate-bypass]]와 함께 적용 — 게이트 우회 여부를 판단할 때 특히 이 오판
  위험이 크다(이번 사고가 정확히 그 사례).

**해결 조치(2026-09-12)**: 사용자 승인 하에 이 리뷰어 세션은 `EnterWorktree`로
`.claude/worktrees/reviewer-workspace`(브랜치 `worktree-reviewer-workspace`, origin/main 기준)
로 격리됨. 앞으로 이 세션은 공유 메인 디렉토리(`~/simple_react_spring_web`)를
직접 건드리지 않는다 — PR diff 확인은 `gh pr diff <n>`/`git show origin/<ref>:<path>`처럼
원격 fetch 기반으로, backlog doc/task 쓰기는 이 격리된 worktree 안에서 수행한다. 세션이
재시작되면 다시 이 worktree로 EnterWorktree(path 지정)해서 들어가야 한다. 구현자/verify
세션에도 같은 분리를 권장해뒀음(각자 판단에 맡김).

**주의(2026-09-18)**: 이 메인 체크아웃에서 작업 중 branch가 내가 안 한 `checkout: moving from
task/TASK-63 to main`이 reflog에 찍혀서 "다른 세션/크론이 동시에 건드리고 있다"고 판단해
EnterWorktree로 격리하려 했으나, 실제로는 **사용자 본인이 터미널에서 직접 그 디렉토리에 들어가
브랜치를 바꾼 것**이었다(자동화가 아니었음). 즉 이 위험 자체는 여전히 유효하지만, 이상 징후를
발견하면 곧바로 "동시 세션 충돌"로 단정하지 말고 먼저 사용자에게 확인하는 편이 낫다 — 특히
사람이 그 디렉토리를 직접 열어보는 경우(VSCode, 터미널 등)도 똑같은 reflog 흔적을 남긴다.
