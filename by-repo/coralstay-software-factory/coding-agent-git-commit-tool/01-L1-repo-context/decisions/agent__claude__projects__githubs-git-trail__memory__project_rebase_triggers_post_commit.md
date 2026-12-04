---
name: project-rebase-triggers-post-commit
description: Local `git rebase` in git-format fires post-commit on every replayed commit, which fails with git exit 128; disable hooks for local rebases.
metadata:
  type: project
---

A local `git rebase` in this repo prints a Python traceback for every replayed commit. Confirmed by
reproduction on 2026-09-25; recorded in the repo as **DRAFT-18**.

`git rebase` replays commits as cherry-picks, so `post-commit` fires on each one. `pre-commit` does
not run during replay, so there is no `.gitformat-verified` marker, so `detect_verify_bypass()`
(decision-3) judges it a `--no-verify` bypass and queues `Verify-Bypassed: true`. `post-commit` then
tries `git commit --amend --no-verify`, and git refuses:

```
fatal: You are in the middle of a cherry-pick -- cannot amend.
```

That is the `exit 128` — git's own fatal exit code, surfaced as a `CalledProcessError` traceback
because the call uses `check=True`. git ignores post-commit's exit status, so the rebase completes
and the commit message keeps its original trailers.

**How to apply:** when rebasing a `task/<ID>` branch onto `origin/main` locally, run
`git -c core.hooksPath=/dev/null rebase origin/main` (and the same for `rebase --continue`). This
keeps the output readable. It is not a policy bypass — nothing should be amended during replay
anyway, since replayed commits already carry their trailers.

**Do not conclude the current behavior is safe by design.** It is safe only because git happens to
refuse the amend. If that amend ever succeeded it would stamp `Verify-Bypassed: true` onto properly
verified commits — a false record in the history this project exists to produce. `post-commit` has
only the `_GITFORMAT_AMEND_GUARD` recursion guard; it has no rebase/cherry-pick detection.

This is why it went unnoticed: PRs here land via GitHub's rebase-merge, which runs server-side and
never touches local hooks (see [[feedback-rebase-merge]]).
