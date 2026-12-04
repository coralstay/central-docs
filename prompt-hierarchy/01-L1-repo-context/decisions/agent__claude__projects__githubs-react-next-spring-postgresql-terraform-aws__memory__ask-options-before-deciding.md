---
name: ask-options-before-deciding
description: "설계 계획 시 기본값을 혼자 정하지 말고 선택지를 물어보고, 장단점은 논의 형태로 먼저 제시할 것"
metadata:
  node_type: memory
  type: feedback
  originSessionId: eee95e9c-cf54-4043-8f2d-0c5b1d381f7d
  modified: 2026-10-11T13:04:29.101Z
---

계획을 세울 때 인증 방식·DB 위치·도메인·UI 등 설계 선택지를 내가 "Recommended"로 정해 계획에 박아두면 유저가 거절하고 "여러가지 선택지들 물어봐"라고 했다. 장단점이 있는 구조 결정(예: 통합 계정 + 세션/JWT 공존)은 "이걸 논의하자"며 트레이드오프 설명을 먼저 원했다.

**Why:** 유저는 범위를 크게 잡는 편(인증 수단 전부 + 휴대폰 OTP 등)이라, 내가 최소안으로 좁혀 결정하면 의도와 어긋난다.
**How to apply:** plan mode에서 계획 파일을 쓰기 전에 열린 설계 결정을 AskUserQuestion으로 여러 라운드 묻고, 트레이드오프가 큰 항목은 장단점을 텍스트로 정리한 뒤 선택하게 한다.
