---
name: gcp-setup-guidance-style
description: "GCP 콘솔 안내는 영문 UI 라벨 + 화면 메뉴 경로로; OAuth는 테스트 유저 방식(초기엔 프로덕션 원했다가 변경), 프로그래밍(서비스 계정/gcloud) 방식은 추후 예정"
metadata:
  node_type: memory
  type: feedback
  originSessionId: a774a6ad-d6ba-4ead-9e49-2e994b69f181
  modified: 2026-10-21T05:24:02.170Z
---

Google Cloud 콘솔 설정을 안내할 때는 영문 콘솔 기준 라벨을 쓰고, URL 직링크보다 화면 메뉴 경로(☰ → APIs & Services → …)로 안내한다.

**Why:** 유저가 영문 콘솔을 쓰고 있고 "화면 메뉴로 안내해봐"라고 명시함. 2026-10-21 OAuth 설정 중 요청.

**How to apply:**
- Drive 인증은 OAuth 데스크톱 클라이언트. 처음엔 "In production" 게시를 원했으나 2026-10-21 테스트 유저 방식으로 변경(7일 토큰 만료 감수). Claude 전용 커넥터 경로는 거부됨.
- 앱 이름에 gdrive/Google 같은 상표 단어 금지(BookNotes 사용). Developer contact 이메일은 Enter로 칩을 만들어야 저장됨.
- 유저는 나중에 프로그래밍 방식(gcloud/서비스 계정)으로도 할 예정 — 그때 이 맥락 참고.
