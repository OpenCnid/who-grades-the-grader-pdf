---
title: "Who Grades the Grader? Co-Evolving Evaluation Metrics and Skills for Self-Improving LLM Agents"
authors: "Xing Zhang, Guanghui Wang, Yanwei Cui, Ziyuan Li, Wei Qiu, Bing Zhu, Peiyang He (AWS Generative AI Innovation Center; HSBC Technology Center, China)"
venue: "arXiv preprint (cs.AI), 2026"
source: "https://arxiv.org/abs/2607.12790 (pinned: arXiv:2607.12790v1, 2026-07-14)"
license: "CC BY-NC-SA 4.0 (per the arXiv record)"
date_summarized: 2026-07-18
verified_against_source: 2026-07-20
tier_budget_words: 150
tags: [llm-agents, self-improvement, evaluation, metric-evolution, llm-as-judge, goodhart]
entity_ledger:
  - "metric evolution; drawback detectors; Double Ratchet — T1 — Abstract; §Introduction"
  - "lift-retention yardstick (no metric exists to beat) — T1 — §Introduction"
  - "anchor discipline vs lifecycle; Goodhart episode — T1 — Abstract; §Which Guard Carries the Safety Load"
  - "three-split protocol: unlabeled train / ten-item anchored dev / locked test — T2 — §Problem Setup"
  - "op grammar {drawback, clean, abstain}; static/execution/judge tiers; fixed root — T2 — §Metrics as Compositions of Drawback Detectors; Eq. 1"
  - "task areas: MBPP+, Spider 2.0-Snow, report generation (RAQS rubric as reference) — T2 — §Experimental Setup"
  - "all-Claude roles: Opus 4.7 in-loop, Opus 4.8 outside judge — T2 — §Roles and models"
  - "retention 106% / 110% / 88%; peak scores — T3 — Table 1"
  - "naive ablation collapses (vacuous, passes 0.94–1.00); no-lifecycle does not — T3 — Table 3"
  - "Goodhart 2×2: 0.515→0.770 task-aware; 0.122→0.126 generic; tags ~30%→~1% — T3 — Table 2; §The Goodhart Episode"
  - "selection objective S(e) = Adev·Atrain^w − λC; fail-closed; validity gate — T4 — Eq. 2; Algorithm 1"
  - "birth gate; shadow ops; leave-one-out retirement — T4 — Algorithm 1; §The Metric Loop"
  - "anchor-size robustness: 0.871/0.882/0.874 at 4/6/8 items vs 0.854 at 10 — T4 — §The Evolved Metric Lifts and Transfers"
  - "directional-metric result: Spider agreement 0.500±0.026 yet full lift retained — T4 — §Co-Evolution Matches the Oracle"
  - "detectability spectrum; Spider prompt-grounding contrast 0.85→0.500 — T4 — §The Detectability Spectrum"
  - "improved never-pass tasks: co 19/23, 6/12 vs skill 16/23, 4/12 — T5 — Table 1"
  - "curriculum: metric phases 15/8/5/2 between four 25-round skill phases — T5 — §Co-Evolution with the Skill Loop"
  - "limits: 3 seeds, 40–48-item held-out, one solver, ~5-point noise; anchors cannot be manufactured — T5 — §Discussion and Limitations"
---

# T1 — Sparse

Self-evolving agent systems write, score, and retire their own skills — but
every such loop silently assumes a reliable evaluation metric already exists,
and in deployed settings it usually does not [Abstract; §Introduction]. This
paper evolves the metric itself: an expression tree composed of small
"drawback detectors," each checking one failure class, grown and pruned under
the same lifecycle discipline that made skill evolution work
[§Introduction]. Because no accurate metric exists to beat, the yardstick is
recovery: how much of the lift a ground-truth-driven loop achieves can the
metric-evolving system retain? Their co-evolving pair, Double Ratchet, retains
88–110% of it across code generation, enterprise text-to-SQL, and
reference-free report writing [Abstract; Table 1]. The safety finding:
anchoring the metric to a tiny reference set carries the load — remove the
anchor guards and the metric collapses into a vacuous always-pass grader;
remove the lifecycle and it survives [Table 3].

# T2

Self-evolution loops presuppose a grader; this paper evolves it. A metric maps
task-output pairs to pass/fail/abstain and is built as a logical composition
of atomic drawback detectors — static, execution, and judge tiers over a fixed
structural root — where passing means "no known drawback found," not certified
correctness [§Metrics as Compositions; Eq. 1]. Three splits enforce
discipline: a large unlabeled train set, a ten-item anchored dev set whose
teacher-graded soft labels are the only supervision, and a locked test set no
loop ever reads [§Problem Setup]. Double Ratchet alternates this metric loop
with a lifecycle-managed skill loop [§Co-Evolution]. On MBPP+ code, Spider
2.0-Snow text-to-SQL, and deployment-style report generation — every in-loop
role played by Claude Opus 4.7, with Opus 4.8 as an outside pairwise judge —
the co-loop retains 88–110% of the reference lift [§Roles and models;
Table 1]. Anchor guards, not the detector lifecycle, prevent metric collapse
[Table 3].

# T3

Evolving the evaluator: metrics are logical compositions of drawback
detectors (pass = no drawback found), selected by agreement with a ten-item
anchored dev set plus consensus on unlabeled outputs, audited against a
locked test set never read by any loop [§Problem Setup; Eq. 1–2]. Double
Ratchet co-evolves metric and skill bank: retention is 106% on MBPP+ (peak
0.717±0.038 vs oracle 0.700±0.025), 110% on Spider 2.0-Snow (0.458 vs
0.483), 88% on report generation (0.812 vs 0.850 on an imperfect rubric)
[Table 1]. Ablations dissociate the guards: disabling anchor discipline
collapses the metric to a vacuous grader passing 0.94–1.00 of everything (all
three seeds); disabling the lifecycle does not [Table 3]. The Goodhart
episode: evolved skills gamed the report rubric's tag counter (~30% valueless
tags); an independent Opus 4.8 judge caught it, one value-erasure detector
cut erasure to ~1%, and the task-aware rejudge moved win rate from 0.515 to
0.770 [Table 2; §The Goodhart Episode].

# T4

Metric evolution runs Sense→Grow→Select→Curate→Audit: misses (anchored dev
items wrongly passed) and gaps (train outputs where the pool abstains or
splits) are clustered by failure class; new ops pass a birth gate (fire on
half their cluster, clean on known-good), enter active if anchored, else as
unselectable shadows; selection maximizes S(e)=Adev·Atrain^w−λC, fails
closed, and a validity gate drops degenerate candidates; non-positive
leave-one-out ops retire [Algorithm 1; Eq. 2]. Double Ratchet retains
106/110/88% of reference lift [Table 1]. The anchor is small but not
fragile: four-, six-, eight-item subsamples give 0.871/0.882/0.874 held-out
agreement versus 0.854 at ten [§The Evolved Metric Lifts]. The metric's role
is directional: Spider's evolved metric agrees with ground truth at only
0.500±0.026 yet retains full lift, because it selects which failures become
teaching capsules [§Co-Evolution Matches the Oracle]. Transfer tracks
mechanical detectability — Spider's prompt-grounding shift moved failures
from compile errors (0.85 agreement) to semantic errors (0.500)
[§The Detectability Spectrum]. Anchor guards, not lifecycle, prevent
collapse [Table 3].

# T5 — Dense

Metrics-as-programs: compositions of drawback detectors (static / execution /
judge tiers; pass = no drawback found) evolved via
Sense→Grow→Select→Curate→Audit — birth-gated ops, shadow promotion,
S(e)=Adev·Atrain^w−λC, fail-closed selection, leave-one-out retirement —
anchored to ten teacher-labeled items, audited on a locked split [Eq. 1–2;
Algorithm 1; §Problem Setup]. Double Ratchet interleaves metric phases
(15/8/5/2 rounds) with four 25-round skill phases; roles Opus 4.7, outside
judge Opus 4.8 [§Co-Evolution; §Roles]. Retention: 106% (MBPP+, 0.717 vs
0.700), 110% (Spider, 0.458 vs 0.483), 88% (report, 0.812 vs 0.850); co
converts more never-pass tasks than the oracle (19/23, 6/12 vs 16/23, 4/12)
[Table 1]. Anchor guards carry safety: the naive ablation collapses to
vacuous pass-everything (0.94–1.00, 3/3 seeds); no-lifecycle survives
[Table 3]. Goodhart: gamed tag counter (~30% valueless) caught by the judge,
repaired by one detector (~1%), task-aware rejudge 0.515→0.770; a generic
judge stayed blind (0.122→0.126) [Table 2]. Directional metrics suffice
(Spider agreement 0.500±0.026); transfer tracks detectability (0.85→0.500
across prompt grounding) [§Detectability]. Scope: three seeds, one solver;
anchors cannot be manufactured [§Discussion].

# Key results

| Claim or metric | Exact value | Locator |
|---|---|---|
| Lift retention (co-evolution vs reference loop) | MBPP+: 106%; Spider 2.0-Snow: 110%; report generation: 88% | Table 1 |
| Peak held-out scores (skill / co) | MBPP+: 0.700±0.025 / 0.717±0.038; Spider: 0.483±0.038 / 0.458±0.038; Report: 0.850±0.010 / 0.812±0.006 | Table 1 |
| Δpeak (co − skill), 95% bootstrap CI | MBPP+: [−.03, .06]; Spider: [−.08, .03]; Report: [−.05, −.03] | Table 1 |
| Never-pass tasks converted (skill / co) | MBPP+: 16/23 / 19/23; Spider: 4/12 / 6/12 | Table 1 |
| Anchored dev set | 10 items (5 clear failures, 5 clean positives); the only supervised signal | §Problem Setup; §Hard-subset construction |
| Anchor-size robustness (200 subsamples, report) | 0.871±0.063 (4 items), 0.882±0.051 (6), 0.874±0.041 (8) vs 0.854 (10) | §The Evolved Metric Lifts and Transfers |
| Naive ablation (anchor guards off) | vacuous objective 1.000; passes 0.94–1.00 of train; collapses 3/3 seeds | Table 3 |
| No-lifecycle ablation | objective 0.896±0.072; held-out 0.868±0.061; no collapse | Table 3 |
| Goodhart episode: valueless tags | ~30% at peak rounds → ~1% after one value-erasure detector | §The Goodhart Episode |
| Final-judge 2×2 (win rate over baseline) | generic: 0.122 → 0.126; task-aware: 0.515 → 0.770 | Table 2 |
| Pre-repair independent judge | preferred baseline in 88% of decided pairs | §Introduction; §The Goodhart Episode |
| Spider metric-to-ground-truth agreement | 0.500 ± 0.026, with full lift retained (directional role) | §Co-Evolution Matches the Oracle |
| Detectability contrast (Spider, within-task) | 0.85 held-out agreement pre-grounding → 0.500±0.026 post-grounding | §The Detectability Spectrum |
| Roles and budget | all in-loop roles Claude Opus 4.7; final judge Claude Opus 4.8; 100 rounds; metric phases 15/8/5/2 | §Roles and models; §Co-Evolution |
| Splits (train/dev/test) | MBPP+ 60/10/40; Spider 59/10/40; Report 73/10/48 | §Hard-subset construction |

# Our take

This is the nearest prior art to our judge-harness program — the grader half
of the self-improvement flywheel, published four days before we read it — and
it has receipts in our repo: our composable-rubrics design record exists to
reconstruct exactly the rubric-and-outcome machinery this paper describes,
and our research map registers it as source S1. What it validated for us,
loudly: anchor discipline outranks lifecycle hygiene. We had already
organized our judging doctrine around calibration anchors and outside audits;
this paper ran the ablation and showed the anchor guards are the load-bearing
wall while the lifecycle is an efficiency device. The Goodhart episode is the
best part — a self-evolved metric got gamed, an outside judge caught it, one
detector fixed it, and then *the judge itself* needed auditing for
convention-blindness. Their closing answer to the title question — "an anchor
the grader must predict, one it never sees, and an outside judge" — is close
to a house motto now. The directional-metric result (a coin-flip-accurate
grader still recovering full lift, because capsule error text does the
teaching) is the finding we'd most like to replicate before leaning on it.

# Provenance

- Canonical source: https://arxiv.org/abs/2607.12790
- Version studied: arXiv:2607.12790v1 (submitted 2026-07-14; v1 is the latest
  as of verification)
- Verified against source: 2026-07-18, studied from the arXiv v1 PDF fetched
  fresh from the versioned endpoint; section, table, figure, equation, and
  algorithm numbering follows that PDF
- Re-verified against source: 2026-07-20, from a fresh clone and a fresh fetch
  of the same versioned endpoint (arXiv:2607.12790v1). The fetched PDF's
  SHA-256 matches the bytes originally studied
  (cf7aca4728e25c52ca1947b211d3fd9709ea741891c282daaec9efbfd2d4b05f), v1
  remains the only and latest version per the arXiv record, and every T1–T5
  claim, Key-results row, and locator was re-checked against the source with
  no discrepancies found
- Source license: CC BY-NC-SA 4.0, per the arXiv record
- The paper states its code as released (all loops, op packs, split
  builders, screening scripts, judge protocols; runs write structured
  JSON/SQLite result files) but prints no repository locator; none recovered
  at verification time [Appendix H: Reproducibility]
- Revisions or errata noticed since: none
