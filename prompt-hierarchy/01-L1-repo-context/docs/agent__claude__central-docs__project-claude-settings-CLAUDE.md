
<!-- BACKLOG.MD GUIDELINES START -->
<!-- backlog.md-instructions-version: 1.50.1 -->
<CRITICAL_INSTRUCTION>

## Backlog.md Workflow

This project uses Backlog.md for task and project management.

**For every user request in this project, run `backlog instructions overview` before answering or taking action.**

Use the overview to decide whether to search, read, create, or update Backlog tasks.

Before task lifecycle actions, read the matching detailed guide:
- `backlog instructions task-creation` before creating or splitting tasks
- `backlog instructions task-execution` before planning, changing status or assignee, adding a plan or implementation notes, or implementing task work
- `backlog instructions task-finalization` before checking acceptance criteria, writing final summaries, or moving tasks to terminal statuses

Use `backlog <command> --help` before running unfamiliar commands. Help shows options, fields, and examples.

Do not edit Backlog task, draft, document, decision, or milestone markdown files directly. Use the `backlog` CLI so metadata, relationships, and history stay consistent.

</CRITICAL_INSTRUCTION>
<!-- BACKLOG.MD GUIDELINES END -->

## Context Hub (chub) — Claude Code 문서 조회용

`chub`(Context Hub, https://github.com/andrewyng/context-hub)를 전역 설치했고
(`npm install -g @aisuite/chub`), `claude-code`라는 로컬 소스를 등록해뒀습니다
(문서 원본은 `~/.claude/chub-content/`, 빌드 결과는 `~/.claude/chub-output/`,
`~/.chub/config.yaml`에 등록). 이 소스엔 Claude Code 공식문서를 요약 없이 원문 그대로
큐레이션해서 넣어뒀습니다.

**Claude Code 자체에 대한 질문**(settings.json 키, `/config` 옵션, 슬래시 커맨드,
터미널 설정 등)에 답할 땐 이 소스를 먼저 확인하세요:

```bash
chub search "<주제>"
chub get claude-code/<doc-id> --lang cli
```

아직 안 들어있는 내용이면, 원본을 직접 받아서(요약 모델을 거치지 않고
`curl "<url>.md"`로 code.claude.com 문서의 raw 마크다운을 바로 받을 수 있음)
의역 대신 원문 그대로 인용하세요. 새로 확인한 내용 중 재사용 가치가 있으면
`~/.claude/chub-content/claude-code/<doc-id>/DOC.md`에 추가하고
(`chub build ~/.claude/chub-content -o ~/.claude/chub-output`로 재빌드) 다음 세션도
덕을 보게 남겨두는 걸 고려하세요.

일반적인(Claude Code와 무관한) 문서 조회에는 이 규칙이 적용되지 않습니다 — chub의
`default` 소스는 코딩 작업용 서드파티 API/패키지 문서(OpenAI, Stripe, pydantic 등)를
다루는 것이라 이 규칙과 무관합니다.

**프로그램으로 강제됨**: 전역 `PreToolUse` 훅
(`~/.claude/hooks/chub-guard/guard.py`, `~/.claude/settings.json`에
`WebFetch|WebSearch` 매처로 등록)이 URL/prompt/query가 Claude Code 관련 패턴에
매치되는 WebFetch/WebSearch 호출을 이 CLAUDE.md 지침과 무관하게 exit code 2로
차단합니다. Claude Code 주제일 때만 발동하고, 일반적인 웹 조회는 영향받지 않습니다.
