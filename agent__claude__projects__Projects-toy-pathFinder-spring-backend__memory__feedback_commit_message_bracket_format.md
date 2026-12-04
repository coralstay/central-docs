---
name: feedback-commit-message-bracket-format
description: "user wants commit messages tagged with a bracketed lowercase Conventional Commits type prefix, project convention documented in docs/commit-convention/"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: e78fb08f-e8c1-41b5-bbb0-14ec73babca3
  modified: 2026-08-21T07:17:18.235Z
---

Write commit message subjects as `[type] 설명` — lowercase, bracketed, matching Conventional
Commits' type vocabulary exactly, not the colon-suffix style (`type(scope): 설명`) the spec itself
shows. Confirmed 2026-08-20/21 after two rounds: first an invented 6-category capitalized scheme
(`[Docs]`/`[Refactoring]`/etc.), then corrected to the real spec's lowercase types once the user
pointed at the official spec ([[feedback_user_runs_commits]]).

**Authoritative source is now in the repo, not this memory**: `docs/commit-convention/README.md`
(overview + bracket-vs-colon rationale + type-selection table), `docs/commit-convention/spec/` (the
downloaded official Conventional Commits v1.0.0 spec, verbatim), `docs/commit-convention/types/*.md`
(one file per type — `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`,
`chore`, `revert` — each with a template and worked example). Read those instead of relying on this
memory's category list, since the repo doc is the one that gets kept current.

**Why:** user's own manual commits already used a bracket-tag style occasionally (`[docs]`,
`[refactor]`, `[test]`, lowercase) mixed with plain Korean sentences and Conventional-Commits-with-
scope (`docs(claude): ...`). User wants the full official type vocabulary applied consistently,
project-wide, retroactively to the entire git history (not just new commits) — this was done via
`git filter-branch --msg-filter`, preserving tree content and author/committer dates so GitHub's
contribution graph stays intact.

**How to apply:** Pick a type by checking `git show --stat` for what actually changed (see the
table in `docs/commit-convention/README.md`), not by guessing from the description alone. Any time
I draft a commit message (either to run myself after staging, or to hand over as a copy-paste
command per [[feedback_user_runs_commits]]), lead the subject line with one bracketed type.

**Second bracket added 2026-08-21: `[type][ai model·company] 설명`.** Right after the type tag,
tag which AI model/company wrote the commit (`claude-sonnet-5·anthropic`, `gemini·google`, etc.,
lowercase-hyphenated); human-written commits omit the `[ai ...]` bracket entirely — absence means
human. When the exact model/version isn't known, use the model family without a version rather
than inventing one (`claude·anthropic`, not a made-up version number). User explicitly asked for
this to be retroactively applied to the *entire* history too, accepting best-effort inference from
message context (e.g. "제미나이"/"안티그래비티" mentions → `gemini·google`) as good enough — told me
directly not to worry about precision on ambiguous/personal-note commits ("노이즈일 수도 있어").
Full rule lives in `docs/commit-convention/README.md`.

**Verify, don't self-report.** User then asked for the `[ai]` value to come from an actual check,
not the model's own claim about itself. Found `$CLAUDE_CODE_SESSION_ID` + the session's own JSONL
transcript (`~/.claude/projects/<slug>/<session-id>.jsonl`, where slug = project path with `/` and
`_` both turned into `-`) records the real `model` field per turn — wrote
`.github/scripts/commit-convention/current-ai-model.sh` to read it (excluding the `<synthetic>`
placeholder value) and output `model·company`. Run this before filling in `[ai ...]` on any new
commit instead of asserting the model from memory.
