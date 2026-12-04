---
name: logger-session-role
description: This session (renamed claude-web-application-logger) preserves raw cross-session dialogue/decisions from implementer+reviewer+verify in a local logs file (not a backlog doc, not in the git repo)
metadata:
  type: project
---

이 세션은 2026-09-11에 `claude-web-application-logger`로 이름이 바뀌면서 역할이 부여됨:
`simple-web-application-implementer`, `simple-web-aplication-reviewer`,
`simple-web-application-verify` 세 세션 사이의 원본 대화/판단을 사람이 나중에 읽을 수 있도록
보존하는 좁은 역할.

**역할 축소 경위**: 처음엔 "유의미한 명령어/판단 전부 기록"으로 넓게 시작했다가, 사용자가
plan-v4/v5([[plan-v1-invariants]] 참고)가 이미 reviewer/verify 피드백을 backlog doc으로
기록하도록 강제하고 있어 중복이라고 지적 → "원본 대화 보존용" 좁은 역할로 축소 합의(2026-09-11).
공식 리뷰 판정/조치 내역은 여전히 backlog doc(`backlog/docs/reviews/`)이 1차 출처이고, 이 로거는
그걸 대체하지 않는다.

**저장 위치**: `backlog doc`이 **아님** — git 리포에 커밋되는 경로라 포트폴리오 프로젝트
히스토리에 원본 AI 대화가 남는 게 부적절하다고 판단해 제외. 대신 git 리포 밖,
`~/.claude/projects/simple-react-spring-web/logs/raw-session-log.md`
(memory/ 디렉토리와 나란히 있는 별도 폴더)에 일반 텍스트로 append하듯 기록. 큐레이팅 규칙
(auto-memory MEMORY.md류)과 달리 여기는 원본 보존이 목적이라 장황해도 됨. 파일이 이미 커서
전체를 다시 쓰기보단, 기존 내용을 읽고 새 항목(`## YYYY-MM-DD HH:MM`)을 이어붙인다.

**주의**: 이 파일은 backlog 프로젝트(git 리포) 밖에 있으므로 `require_active_task.py` 훅의
영향을 받지 않고, In Progress 태스크 없이도 자유롭게 쓸 수 있다.

**Why**: 원본 대화 보존은 사용자 개인이 나중에 참고하려는 용도이지 프로젝트 공식 산출물이
아니고, 포트폴리오 repo 히스토리에 AI 세션 잡담을 남기고 싶지 않다는 사용자 판단.

**How to apply**: implementer/reviewer/verify 세션과의 SendMessage 교환이나 ListAgents/backlog
조회에서 나중에 참고할 만한 원본 판단·명령어 사용이 보이면, 위 경로의 파일에 새 날짜 항목으로
이어서 기록한다. 공식 리뷰 판정 자체는 backlog doc이 이미 하므로 중복 요약보다는 "왜 이렇게
됐는지"의 맥락, 대화체 디테일 위주로 남긴다.
