---
name: ask-ambiguous-acronyms
description: "유저가 쓴 약어 · 형식 이름(SOAP, PRG 등)의 뜻이 확실하지 않으면 추측해서 문서에 넣지 말고 먼저 묻는다"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 0dd95e0d-8341-444f-a4d3-3cff44bc3661
  modified: 2026-10-12T05:42:21.810Z
---

유저가 꺼낸 약어나 형식 이름(예: SOAP, PRG)이 여러 뜻을 가질 수 있으면, 내가 짐작한 뜻으로 draft · 문서에 반영하지 말고 먼저 뜻을 확인한다.

**Why:** 2026-10-12에 "SOAP + AC + DoD 형식"을 의료 SOAP 노트(Subjective · Objective · Assessment · Plan)로 짐작하고 묻지 않은 채 DRAFT-8 · DRAFT-1에 넣었다. 유저는 "SOAP 형식이 무엇인지 물어봤어야지"라고 지적했다. 같은 날 PRG는 물어서 맞게 처리했다.
**How to apply:** 약어 하나에 그럴듯한 해석이 둘 이상이면 AskUserQuestion으로 후보를 보여 주고 확인한 뒤에 반영한다. 다이어그램 · 설계 세부를 매번 묻지 말라는 [[design-doc-iterative-drafting]]와는 별개로, 용어의 뜻은 묻는다.
