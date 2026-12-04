---
name: directory-reorg-plan
description: "Agreed plan for reorganizing this repo's study materials into a knowledge-tree (stats + ML), not an exam-prep tree, for ADP 실기 prep"
metadata: 
  node_type: memory
  type: project
  originSessionId: 6fbf5161-cc5b-4470-be52-0b52af37e051
  modified: 2026-08-23T16:09:09.925Z
---

User is preparing for the ADP 실기 (practical) exam, drawing on four books: ADP 필기 데이터에듀, ADP 실기 데이터에듀 (a.k.a. "빅분기 한권으로 끝내기"), 통계와 머신러닝 파이썬 코드북, and 김우철 수리통계학. The repo currently holds this material scattered under `빅분기시험/` (1/2/3유형 exam-style folders), `big-data-quiz/` (past-exam PDFs), `pandas/` docs, and a loose `codebook.ipynb`.

**Agreed reorg direction** (converged over a multi-turn design discussion on 2026-08-22):

- Stop organizing around "exam" categories (no `기출모의고사` bucket, no `문제/exam` naming). Instead structure the directory as the underlying **statistics + ML knowledge graph** that all four books jointly require — the reasoning being that fully understanding this knowledge graph is what makes the ADP 실기 pass, not exam-shaped drilling.
- Backbone/ordering follows the ADP 필기 (데이터에듀) table of contents, since the user's existing knowledge-graph index already follows that style.
- Two top branches: `01_통계학/` and `02_머신러닝/`, with `03_전처리/` and `04_시각화/` split out as **standalone reference chapters** (not duplicated per-topic), plus a `_sources/` archive for the raw book/PDF material.
- Inside `01_통계학/`: `가정확인` (정규성·등분산성 검정) is its own chapter placed as a routing step *before* `모수검정`, because assumption checks decide which test to run — this matches the user's college-taught classical hypothesis-testing pipeline (raw data → minimal cleaning → assumption check → test/transform choice), which is different from the ML/regression track where preprocessing must precede modeling and assumption diagnostics (residuals, VIF) are often post-hoc.
- `비모수검정` gets its own chapter but each leaf doc must cross-link to its parametric counterpart (Wilcoxon↔대응표본t, Mann-Whitney↔독립표본t, Kruskal-Wallis↔ANOVA, Spearman↔Pearson) so the pairing isn't lost by separating them.
- Leaf topic folders (e.g. `t검정_독립표본/`) hold exactly two files: `concept.md` (a hand-typed, complete report per topic: 정의 → 수리적 근거 via 김우철 수리통계학 → 가정 → ADP필기 이론 요약 → 파이썬 구현 via 코드북/실기서 → 해석) and `practice.ipynb` (exercises pulled from any of the four books, typed by hand for retention — not framed as exam drilling).
- 빅분기 content that duplicates ADP material can be dropped/merged rather than kept separately.

**Status as of 2026-08-24**: plan was partially executed via `git mv` — working tree shows `빅분기시험/2.csv파일/...` and `빅분기시험/2유형-템플릿/...` already renamed/moved into `knowledge/02_머신러닝/...` (regression, binary/multiclass classification, model eval docs), still staged/uncommitted. However, the user then said they want to **reconsider the plan** and asked to **pause/hold (보류)** — do not continue the migration or assume the moved layout is final. Confirm the user's updated direction before doing any further `git mv` or treating `knowledge/` as settled.

**How to apply**: when this project's directory structure comes up again, treat this plan as the current target layout unless the user has since changed it — check the actual current tree first since it may already have been (partially) executed.
