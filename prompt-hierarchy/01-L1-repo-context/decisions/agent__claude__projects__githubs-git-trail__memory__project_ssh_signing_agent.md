---
name: project-ssh-signing-agent
description: Commits hang forever on ssh signing unless ~/.ssh/github_signature is loaded in ssh-agent; also %G? shows N for a false reason.
metadata:
  type: project
---

This machine signs every commit (`commit.gpgsign true`, `gpg.format ssh`,
`user.signingkey ~/.ssh/github_signature.pub`), and that private key is passphrase-protected.

**Symptom:** `git commit` appears to hang indefinitely (5+ min, no hook output). `ps` shows a child
`ssh-keygen -Y sign` with no further children — it is blocked waiting for a passphrase it cannot
prompt for in a non-interactive shell. No lock files, no hook is actually running.

**Fix (the user must do it — one time, persisted via Keychain):**
`ssh-add --apple-use-keychain ~/.ssh/github_signature`. My Bash shell already sees the same
launchd ssh-agent (`SSH_AUTH_SOCK` is set), so once the key is in the agent, my commits sign
instantly with no prompt. Never work around this by disabling signing.

**Why:** the user asked whether signing could be delegated to me (2026-09-24). It can, but only
through the agent — the passphrase itself is theirs to enter.

**Don't misread this as unsigned commits:** `git log --format=%G?` reports `N` for every commit in
this repo and prints `gpg.ssh.allowedSignersFile needs to be configured` — that only means local
*verification* is unconfigured. Check `git cat-file commit <sha>` for a `gpgsig` header to see the
signature is actually present. The post-commit hook's `--amend` re-signs correctly too.

See also [[feedback-rebase-merge]] for the push/merge flow.
