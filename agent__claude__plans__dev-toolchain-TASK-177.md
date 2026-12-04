# DRAFT-16 → 카드: workspace 링크 정리·정규화 (+ 셸 PATH 중복 정리)

## Context
TASK-176(PR #3)이 `~/githubs`의 링크 114개를 있는 그대로 `workspace/links.tsv`에 담았다. 담고 보니 홈 쪽 링크의 규칙이 제각각이다.
- `~/.local/bin` 54개: 12개는 `~/githubs/bin/<cmd>`를 거치고, 39개는 `opensource/in-use/<x>/current/bin/<x>`를 직접 가리키며, 3개는 저장소 파일을 직접 가리킨다(dev-toolchain, dev-toolchain-uninstall, krayctl).
- 두 집합이 어긋난다: `krayctl`은 `~/.local/bin`에만 있고, `source-header`는 `~/githubs/bin`에만 있다.
- oh-my-zsh 플러그인 2개가 `current`가 아니라 버전 폴더(`v0.7.1`, `0.8.0`)를 가리킨다.
- `~/.zshrc`에서 `~/.local/bin`을 PATH에 넣는 줄이 41·42·57행에 중복돼 있다(57행이 `~/githubs/bin:~/.local/bin`을 맨 앞에 다시 넣는다).
- 이 Claude 세션의 PATH 맨 앞에 있는 `~/githubs/omnivim/bin`은 존재하지 않는 경로다. rc·설정 파일 어디에도 없다. 세션을 띄운 부모 프로세스(오래된 터미널·tmux)가 가진 옛 환경으로 보인다.
- 이 세션의 PATH에는 `~/githubs/bin`이 없고 `~/.local/bin`만 있다. 훅과 에이전트는 `~/.local/bin`에 의존한다.

유저 결정(2026-11-17):
- `~/githubs/bin`을 유일한 허브(SSOT)로 두고, `~/.local/bin`은 전부 `~/githubs/bin/<cmd>`를 가리키게 한다.
- oh-my-zsh 플러그인은 `current`를 가리키게 한다.
- 워크스페이스 별칭 2개는 유지한다.
- 셸 rc의 PATH 정리도 이 카드에 넣는다.

## 선행 조건
dev-toolchain PR #3(TASK-176)이 병합돼야 한다. `workspace/links.tsv`와 `scripts/workspace.py`가 아직 그 브랜치에만 있기 때문이다.
병합되면 원격 브랜치를 지우고 main을 받은 다음 `task/TASK-177`을 판다.

## 변경
1. **`workspace/links.tsv`(데이터)**
   - `home .local/bin/<cmd>` 54개 → 대상을 `~/githubs/bin/<cmd>`로 바꾼다.
   - `githubs bin/krayctl`(→ `../dev-tools/ebpf-wire-to-code-tracer/krayctl`)을 추가하고, `home .local/bin/source-header`(→ `~/githubs/bin/source-header`)를 추가한다.
   - 나머지 `.local/bin`도 `bin`을 거치게 한다. 결과적으로 `bin/*`과 `.local/bin/*`의 이름 집합이 같아진다.
   - oh-my-zsh 2개 → `~/githubs/opensource/in-use/<x>/current`로 바꾼다.
   - 파일 머리 주석에 정규화 규칙을 적는다.
2. **규칙을 지키는 테스트** — `tests/test_workspace.py`에 추가하고, 커밋된 목록 파일 자체를 검사한다.
   - R1: 모든 `home .local/bin/<cmd>`는 대상이 `~/githubs/bin/<cmd>`다(이름 일치).
   - R2: `githubs bin/*`과 `home .local/bin/*`의 이름 집합이 같다.
   - R3: `opensource`를 가리키는 링크는 `/current`로 끝나거나 `/current/` 아래를 가리킨다.
3. **실제 머신 적용**
   - 먼저 `dev-toolchain workspace link --dry-run --force`로 바뀔 목록을 확인한다. WRONG-TARGET과 MISSING만 바뀌어야 한다.
   - 그다음 `link --force`로 적용한다. B1이 그대로 지켜지므로 실제 파일은 건드리지 않는다.
   - 적용 전 상태는 git에 있는 옛 `links.tsv`와 별도 백업 목록(`ls -l` 출력)으로 되돌릴 수 있다.
4. **`~/.zshrc`**
   - 41·42행의 `~/.local/bin` 중복 PATH 줄을 지운다. 57행이 같은 일을 하므로 최종 PATH 순서는 바뀌지 않는다.
   - 고치기 전에 `~/.zshrc.bak-2026-11-17`로 백업한다.
   - `.zprofile` 13행은 로그인 셸(비대화형) 경로라 남긴다.
5. **`~/githubs/omnivim/bin` 출처**: rc에 없고 부모 프로세스의 옛 환경이라는 결론과 근거를 Notes에 기록한다. 새 터미널에서 다시 확인해 없어지면 그것으로 해결로 본다. 이 경로를 만들지는 않는다.

## 카드 (dev-toolchain, DRAFT-16 → TASK-177 예정)
비즈니스 규칙
- B1 (AC #2) 정규화 적용은 심볼릭 링크만 바꾼다. 실제 파일·폴더는 건드리지 않는다(TASK-176 B1 재사용).
- B2 (AC #1) `~/.local/bin`의 githubs 링크는 반드시 `~/githubs/bin/<같은 이름>`을 가리킨다.
- B3 (AC #3) rc 파일은 고치기 전에 백업하고, 최종 PATH 순서를 바꾸지 않는다.

AC
1. `links.tsv`가 R1~R3을 지키고, 그 규칙을 검사하는 테스트가 있다(B2).
2. 실제 머신에 적용한 뒤 `workspace status`가 0이고, `~/.local/bin`의 모든 명령이 실제 파일로 풀린다(B1).
3. `~/.zshrc` 중복 PATH 줄을 지웠다. 백업이 있고, 새 대화형 zsh의 PATH에 `~/.local/bin`이 한 번만 있으며, 순서가 이전과 같다(B3).
4. `~/githubs/omnivim/bin`의 출처 조사 결과가 Notes에 있다.
5. `capture`를 다시 돌리면 목록 diff가 0이다(목록 = 머신).

DoD: pytest 전체 통과, 적용 전후 `status` 출력, `link --dry-run` 출력, 새 zsh PATH 비교를 Notes에 첨부.

## 진행
1. 승인되면 DRAFT-16에 SOAP·AC·DoD를 채워 커밋 → 유저 확인 → 승격(TASK-177) → Plan-Approved 서명(유저, 별도 터미널).
2. PR #3이 병합된 뒤 `task/TASK-177`을 만들고 In Progress로 바꾼다.
3. 테스트(R1~R3)를 먼저 써서 지금 목록에서 실패하는 걸 확인 → 목록을 고친다 → 통과를 확인한다.
4. 실제 머신에 적용한다. dry-run 출력을 유저에게 보여 주고 확인을 받은 다음 `link --force`를 실행한다.
5. `.zshrc`는 백업 후 Edit 도구로 고친다.
6. 검증하고 커밋, 푸시, PR을 연다. 병합 후 원격 브랜치를 지운다.

## 이번에 하지 않는 것
별칭 링크 변경(유지로 결정됨), `opensource/` 내부 구조, `.zprofile`, 저장소 커밋 고정(DRAFT-17).

## 다음 순서(참고)
DRAFT-16이 끝나면 agent-orchestrator 최소 run(에이전트 1개 실제 실행)을 별도 계획으로 세운다. 그다음 DRAFT-17 → 18 → 19 순서로 간다.
