---
description: git-trail 저장소 전체를 다시 읽고 종합 리뷰 리포트를 HTML Artifact로 발행한다
---

# /review-full

이 명령은 git-trail 저장소 **전체를 처음부터 다시 읽어** 아래 9개 섹션 구조의
종합 리뷰 리포트를 작성하고, HTML Artifact로 발행한다. 이전 실행 결과를 재사용하거나
요약하지 말고, 매번 현재 저장소 상태를 직접 읽어서 작성할 것 — 코드/decision/backlog는
이 명령이 마지막으로 실행된 뒤에도 계속 바뀌었을 수 있다.

## 절차

1. **전체 재정독**. 다음을 전부 다시 읽는다(이전 실행에서 읽었더라도 다시 읽을 것):
   - `hooks/*`(commit-msg, pre-commit, post-commit, gitformat.conf 전체), `hooks/checks/*.sh`, `install.sh`, `.gitmessage`
   - `tests/*.bats`, `tests/helpers/*.bash` (전체 목록과 각 파일의 `@test` 제목)
   - `docs/references/` 전체
   - `backlog/decisions/*.md` 전체 본문(상태 필드가 아니라 본문에서 "대체함/superseded" 언급을 직접 확인 — CLAUDE.md 관례 참고), `backlog task list --plain`, `backlog milestone list --plain`
   - `.github/workflows/*.yml`
   - `README.md`, `README.en.md`, `LICENSE`, `.gitignore`, `template/`
   - `git log --oneline | wc -l`, 최근 커밋 몇 개
   - 이전 리뷰가 `docs/reviews/`에 있다면 가장 최근 것을 참고해 "지난번과 달라진 점"을 알 수 있게 하되, 이번 리포트는 여전히 현재 상태 기준으로 처음부터 완전하게 작성한다(차이점만 적는 diff 리포트가 아니다).

2. **9개 섹션으로 리포트 작성**(각 섹션 제목/취지는 고정, 내용은 매번 실측 기반으로 새로 작성):
   1. 프로그램 개요 — 이 프로젝트가 존재하는 이유, 정체성(현재 시점 기준)
   2. 기능 상세 — 커밋 파이프라인을 시간순으로, 각 훅/체크 스크립트가 정확히 뭘 하는지
   3. 비기능 요구사항 · 설계 원칙 — 런타임 의존성, 로직 비공유, 도구 부재 시 동작, 로케일/인젝션 강건성, 라이선스, 범위 등
   4. 아키텍처 · 파일 관계도 — 파일별 역할과 호출/참조 관계 표
   5. 데이터 흐름 — 커밋 생성 시점 전체 흐름, post-commit 트레일러 누적 흐름, install.sh 흐름을 mermaid 다이어그램으로
   6. 설계 결정의 역사 — decision 파일을 실제로 다 읽어서 대체 계보(A → B → C)를 재구성. `backlog decision list`의 상태 표시만 보지 말 것
   7. 테스트 커버리지 — 파일별 테스트 수/초점을 표로
   8. 발견 사항 — 코드를 실제로 실행/grep해서 검증한 것만 심각도(critical/high/medium/low)와 함께. 확인 안 된 추측은 쓰지 않는다
   9. 권고 사항 — 우선순위순, 실행 여부는 사용자 확인 후 결정한다고 명시

3. **아티팩트로 발행**. `artifact-design` 스킬을 로드한 뒤, 기존에 이 리포트가 써온 시각 정체성을 유지한다(팔레트: git 오렌지 accent `#d1490f`(라이트)/`#ff8257`(다크) + 쿨뉴트럴 페이퍼 배경, 타이포: IBM Plex Sans KR(제목)+IBM Plex Serif(본문)+IBM Plex Mono(코드), 좌측 sticky 목차, 발견사항은 severity chip, 데이터 흐름은 `<pre class="mermaid">`). 완전히 새 디자인으로 갈아엎지 말고, 이 리포트임을 알아볼 수 있게 일관성을 유지할 것.

4. **같은 Artifact를 갱신**한다 — 새 Artifact를 만들지 말고 아래 URL을 `url` 파라미터로 넘겨 기존 링크를 그대로 갱신한다:
   ```
   https://claude.ai/code/artifact/34f4da7c-60f7-42e4-bbdd-3f0b2ce89acf
   ```
   (이 URL을 찾을 수 없거나 사용자가 다른 링크를 알려주면 그쪽을 갱신한다. `action: "list"`로 소유 Artifact 목록에서 "git-trail 전체 리뷰"(예전 제목 "git-format 전체 리뷰")를 찾아도 된다.)

5. 발행 후, 채팅에 짧게 요약(가장 중요한 발견 1~2개 + 링크)을 남긴다. 발견 사항 중 즉시 수정이 명백한 것이 있으면 고칠지 물어보고, 사용자 확인 전에는 코드를 고치지 않는다.
