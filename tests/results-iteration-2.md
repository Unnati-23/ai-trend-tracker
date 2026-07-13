# Iteration 2 results

After applying the two fixes from iteration 1:
- **F1 →** §2.3 now requires **≥2 searches** (job-market signal, then concrete
  papers + arXiv/official links).
- **F2 →** §1.1 now has a **source-quality weighting** rule: de-weight SEO listicles
  and vendor marketing; cross-check "best / worth it / current leader" claims against
  primary or practitioner sources; never repeat a marketing score as a verdict.

## Re-evaluation

| # | Result | Notes |
|---|---|---|
| T4 paper, field given | PASS | With the two-search rule explicit, the concrete-papers search reliably names canonical papers (ResNet, ViT, DETR, YOLO, SAM, DINO, CLIP, Faster R-CNN, Mask2Former) with source links. |
| T2 tool adoption | PASS | §1.1 source-weighting now directs the skill away from parroting "4.9/5" marketing and toward the substantive adoption-strategy signal. |
| T11 free certs | PASS | Same weighting rule reinforces the existing "free cert ≠ accredited" handling; search already surfaces the badge-vs-credential distinction. |

## Consistency checks (repeat runs, per spec §3a)

| Check | Result | Notes |
|---|---|---|
| T5 newsletters, re-run with different phrasing | STABLE | Seed-overlapping core (TLDR AI, Latent Space, AlphaSignal, The Batch) appears in **both** runs; newer finds (Ahead of AI, The Neuron, The Median) surface as prefer-newer. Cross-check behavior is stable across runs. |
| "Nothing found," 2nd made-up name w/ distractor | PASS | "HyperNova-12 diffusion (OpenAI)" returned a **real but unrelated** "HyperNova 60B" compression model. Correct behavior = do not stretch the name-collision into a fake answer (validates §3.4 + §3.5). Stronger than the first made-up-name case. |

## Status
No failures remain across the re-run. All 11 categories exercised; roles covered:
AI/ML Engineer, Data Scientist, Data Analyst, AI Product Manager (≥3 of 5). The
behavioral/triggering cases (T1, T3, T7, T8, T9) rest on explicit, unambiguous
instructions — the strongest available lever for a pure-instructions skill.

## Honest scope of this loop
Search-dependent behaviors were verified with **live** searches, and the two
highest-variance behaviors (live recommendations, and honest "nothing found") were
**repeated** to check consistency. This is a bounded loop, not an exhaustive
N×3 sweep of every case; it substantially de-risks the skill without proving
determinism (impossible for an LLM-driven skill — see README "Reliability").
