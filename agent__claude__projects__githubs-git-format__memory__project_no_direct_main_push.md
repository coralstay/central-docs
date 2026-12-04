---
name: project-no-direct-main-push
description: Pushing main directly is blocked by the user's local claude-rails PreToolUse hook, not by GitHub; always go branch -> PR -> merge commit (repo renamed to coralstay/git-logbook on 2026-10-03).
metadata:
  type: project
---

`~/.claude/hooks/claude-rails/pre_git_safety_check.py` (PreToolUse on Bash) refuses any command that
pushes the `main` branch directly, with `[git-safety] 'main' 브랜치로 직접 push하는 것은 금지됩니다`.

**The direct-push block is the local hook, not GitHub.** Since 2026-09-26 GitHub does have a ruleset
(`main-protection`: no force push, no deletion) and merge-commit-only settings (decision-24, doc-20),
but it does not require PRs, so a direct push to main is stopped only by the local hook.

**Why:** the user installed these claude-rails guards deliberately and has said this kind of
blocking hook is intentional — do not disable or edit it to get past it.

**How to apply:** commit locally, create a branch at that commit, reset `main` back to `origin/main`
(`git branch -f main origin/main` — safe once the commit lives on the branch), push the branch,
open a PR, and merge it with a merge commit (`gh pr merge --merge`) per [[feedback-rebase-merge]] (append-only policy). See also
[[project-ssh-signing-agent]] for why the commit step itself may appear to hang.
