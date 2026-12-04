---
name: commit-provenance-2026-10-31
description: 커밋 출처 설계 결정(도구별 서명 키 + 모델 목록 + 로컬 출처 로그) · 2026-10-30 Antigravity 일괄 commit/push 사건
metadata:
  node_type: memory
  type: project
  originSessionId: ad962924-e130-465f-92f0-3de18f911fac
  modified: 2026-10-30T16:17:19.034Z
---

**사건(2026-10-30 21:51~22:04 KST):** Antigravity CLI(agy) 세션이 ~/githubs 아래 저장소를 돌며 `git add -A` → commit → push. 최상위 task/task-20 3f7ed86, AO 2c989a2, commit-tool 79c6bd9, hooks 9244103(README). 이어서 hooks · AO · commit-tool 작업 브랜치를 main에 합쳐 push(AO PR #20, commit-tool GF-147, hooks drafts 브랜치 소멸) → hooks main CI 실패(README 굵은 글씨 ↔ test_require_stage_committed.py:238). 모두 `G human` 서명 + commit-tool이 사람 커밋(Signed-off-by)으로 판정 — Antigravity는 AI_AGENT를 주입하지 않고, 사람 키(~/.ssh/github_signature.pub)가 전역 기본 서명 키 + ssh-agent.

**유저 결정(2026-10-31):** 설계 문서에 반영. 서명 단위는 도구 표면별 키(claude-code-cli · claude-desktop · antigravity-cli · antigravity-ide · orchestrator · human) + 도구별 허용 모델 목록(모델별 키는 검증 불가라 기각). 터미널 세션 · 유저명은 로컬 출처 로그에 원문, 커밋엔 해시 트레일러(가칭 Provenance)만(공개 AGPL 저장소). 계획: ~/.claude/plans/starry-greeting-curry.md.

임시 설정(2026-10-30): ~/.ssh/allowed_signers에 github_signature 키를 principal `human`, 전역 gpg.ssh.allowedSignersFile, 최상위 .claude-code-agile-hooks.json humanSigners ["human"] — 사람 · AI 구분은 안 됨.

**How to apply:** 순서는 TASK-21 · 22 마무리 → 출처 설계 draft(TASK-22 위에 쌓음). 범위 밖 제기 사항: 사람 키 보호(전제), GitHub main ruleset, hooks main CI 복구, AO-29 등 PR 없이 main에 들어간 것 확인. 관련: [[conflict-decisions-2026-10-22]]
