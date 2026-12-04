# Claude Code 훅 (이 컴퓨터 전용)

`~/.claude/settings.json`에 등록된 로컬 훅들입니다. backlog.md 기반 워크플로를 강제하는
`claude-rails`와, Claude Code 문서 조회 정책을 강제하는 `chub-guard` 두 그룹으로 나뉩니다.

여기 있는 모든 스크립트는 **완전히 독립적**입니다: 순수 Python 3 표준 라이브러리만 쓰고
(`json`, `os`, `shutil`, `subprocess`, `sys`, `re`, `shlex`), 이 디렉토리 안에서 서로를
import하지 않습니다. 한 훅이 망가져도 다른 훅엔 영향이 없습니다. 공유 패키지(`hookkit`)
방식을 시도해봤다가, 단일 장애점 문제 때문에 되돌린 결과로 나온 의도적인 선택입니다.

## 왜 bash/Node가 아니라 Python인가

claude-rails는 원래 bash+jq였다가 전부 Python으로 포팅했습니다. 언어 선택은 "느낌"이
아니라 실측과 배포 상황을 따져서 정했고, 근거를 여기 남겨둡니다 (나중에 다시 흔들리지
않기 위해).

### 실측: 프로세스 시작 비용 (`hyperfine`, 이 Mac 기준)

```
bash -c 'exit 0'      7.3 ms ± 4.5 ms   (481회)
python3 -c 'pass'    24.9 ms ± 1.6 ms   (119회)
node -e ''           42.1 ms ± 8.1 ms   ( 66회)
```

bash가 제일 빠르고, Node가 Python보다 약 1.7배 느립니다. `Edit|Write`처럼 세션당
수백 번 도는 훅에서는 이 차이가 누적되므로, **고빈도 훅은 언어와 무관하게 bash가
유리**하고 — 그 다음 후보(더 복잡한 로직이 필요할 때)로는 Python이 Node보다 낫습니다.

### 그럼 Node는 왜 고려했나 — karanb192/claude-code-hooks 사례

커뮤니티에서 실제로 많이 쓰이는 Claude Code 훅 저장소들(`disler/claude-code-hooks-mastery`
3.9k★, `karanb192/claude-code-hooks` 498★·테스트 1570개)은 전부 Node로 작성돼 있고,
테스트도 Jest 대신 Node 내장 `node --test`를 씁니다(`devDependencies` 완전히 0개).
이유를 커뮤니티 자료에서 찾아보면: *"a package whose test suite adds zero to its own
supply chain surface is worth something"* — **남에게 배포되는 도구**는 테스트 스택까지
포함해서 0 의존성이어야 한다는 게 실무 컨센서스입니다. 이건 karanb192 저장소가 방어하는
위협모델(2026년 8월 CHAINDROP npm 웜이 `.claude/settings.json`에 페이로드를 숨긴 사건)과도
정확히 맞아떨어집니다 — npm 의존성을 늘리는 게 스스로 막으려는 공격 표면을 넓히는 셈이니까요.

### 배포 관점에서 Python이 불리한 점 (공정하게)

"배포"라는 조건을 넣으면 Python도 단점이 있습니다:
- 실행파일 이름이 플랫폼마다 다름(Windows는 보통 `python`, 일부 리눅스는 `python3`만) —
  Node는 어디서나 `node`
- 최신 Debian/Ubuntu는 PEP 668로 시스템 전역 `pip install`을 막아서 venv/pipx가 필요함
- Python엔 Claude Code 플러그인 마켓플레이스(`/plugin install`)에 준하는 확립된 배포
  관례가 없음 — Node 쪽엔 이미 실제 성공 사례가 있음
- 저희가 쓰는 `pytest`는 Jest와 똑같이 "배포 시 공급망 표면을 늘리는" 외부 의존성. 배포할
  거면 `unittest`(표준 라이브러리, 0 의존성)로 바꿔야 같은 원칙이 성립함

### 결론

이 저장소의 훅은 **이 컴퓨터 한 대에서만 도는 개인용**이라, "배포 시 이점"은 지금
적용되지 않고 실측된 시작 속도 차이만 유효합니다 — 그래서 Python을 그대로 씁니다.
**나중에 이 훅들을 다른 사람도 쓰게 배포할 구체적 계획이 생기면, 이 결정을 다시 열고
Node + `node --test`(또는 Python + `unittest`, 즉 pytest 제거)로 전환하는 걸 검토할 것.**

## 구조

```
claude-rails/       backlog.md 워크플로 강제
  session_start.py           SessionStart  - `backlog instructions overview`로 세션 브리핑
  require_active_task.py     PreToolUse(Edit|Write) - 활성 태스크 없으면 편집 차단
  pre_commit_check.py        PreToolUse(Bash, commit) - 태스크 브랜치 + 선택적 테스트 게이트
  pre_push_check.py          PreToolUse(Bash, push)   - 태스크가 Done + final summary 있어야 함
  pre_push_coverage_check.py PreToolUse(Bash, push)   - 선택적 커버리지 게이트 + 영구 로그
  pre_merge_check.py         PreToolUse(Bash, merge)  - fast-forward 전용 정책
  test_*.py                  스크립트당 하나씩 있는 pytest 스위트

chub-guard/
  guard.py            PreToolUse(WebFetch|WebSearch) - Claude Code 문서 질문을 chub로 유도
  test_guard.py
```

## 테스트 실행

```bash
cd ~/.claude/hooks
python3 -m pip install --user pytest pytest-cov   # 최초 1회
python3 -m pytest claude-rails chub-guard \
  --cov=claude-rails --cov=chub-guard --cov-report=term-missing \
  --cov-config=<(echo -e "[run]\nomit = */test_*.py")
```

마지막 전체 실행 기준: **테스트 123개, 라인 커버리지 98%**. 안 잡힌 몇 줄은 전부
`if __name__ == "__main__": main()` 진입점뿐입니다(테스트가 모듈을 import만 해서 스크립트로
실행되는 경로는 안 도니까요) — 나머지는 전부 실행됩니다.

## `if` 필터만으로는 부족한 이유

git 관련 훅들은 settings.json에 `"if": "Bash(git push *)"`가 아니라
`"if": "Bash(git *)"`로 등록돼 있습니다. Claude Code의 `if` 매처는 `git` 바로 다음에 오는
서브커맨드를 보기 때문에, `git -C <path> push`처럼 **서브커맨드보다 앞에 플래그가 오면**
좁은 필터는 조용히 못 잡습니다(실제로 이렇게 뚫려서, 해당 태스크가 아직 "In Progress"인데도
push가 그냥 통과된 적이 있습니다). 그래서 각 스크립트가 자체적으로 서브커맨드를 판별합니다
(`command_invokes_git_subcommand()` — `shlex`로 토큰화하고 알려진 플래그를 건너뜀). 이렇게
하면 플래그 위치와 무관하게 정확히 잡힙니다. `settings.json`의 `if`는 어디까지나 대략적인,
best-effort 사전 필터일 뿐입니다 — [공식 문서의 `if` 매칭 설명](https://code.claude.com/docs/en/hooks#bash-if-matching) 참고.

## 프로젝트별 설정 (`.claude-rails.json`)

프로젝트 루트에 이 파일을 두면 선택적 게이트를 켤 수 있습니다:

```json
{
  "testCommand": "python3 -m pytest",
  "coverageCommand": "python3 -m pytest --cov=. --cov-fail-under=100 --cov-report=term-missing"
}
```

- `testCommand` — `git commit`마다 실행(`pre_commit_check.py`). 실패(exit≠0)하면 커밋 차단.
- `coverageCommand` — `git push`마다 실행(`pre_push_coverage_check.py`). 실패하면(예:
  coverage.py 자체의 `--cov-fail-under` 미달) push 차단. 실제로 측정된 결과는 성공/실패
  관계없이 항상 `systemMessage`로 보여줍니다 — 지어낸 숫자는 절대 없습니다. 모든 시도는
  `<프로젝트>/.claude-rails/coverage-log.jsonl`에도 한 줄씩(JSON Lines) 기록됩니다: `timestamp`,
  `session_id`, `project`, `branch`, `task_id`(`task/TASK-N` 브랜치명에서 파싱, 아니면
  `null`), `command`, `exit_code`, `passed`, `output`. **어떤 Claude 모델이 이 훅을 실행했는지는
  신뢰성 있게 기록할 방법이 없습니다** — Claude Code는 `SessionStart`에만 `model` 필드를
  주고, 그마저도 항상 오는 건 아니라서, 실제 세션과 다를 수 있는 settings.json 기본값을
  추측해서 넣는 대신 이 필드는 의도적으로 뺐습니다.

두 키 다 필수 아니며, `.claude-rails.json`이 없는 프로젝트는 게이트도 로그 파일도 생기지
않습니다.

## Fast-forward 전용 병합 정책

`pre_merge_check.py`는 `--ff-only`가 아닌 모든 `git merge` 호출을 차단합니다(`--no-ff`,
`--squash`, `--strategy=...`도 명시적으로 거부). 이건 `claude-settings` 저장소에서 같은
정책을 강제하는 3중 장치 중 하나이고, 나머지 둘은 로컬 `git config merge.ff only`와 GitHub
저장소에서 merge-commit/squash-merge를 꺼서 rebase-merge만 PR 병합 방법으로 남긴 것입니다.
이유: squash는 커밋별 이력을 지우고, merge commit은 이력은 남기지만 읽으려면 `--graph`가
필요하고, rebase 후 fast-forward는 커밋을 전부 남기면서도 `git log`가 그냥 일직선으로
읽힙니다.
