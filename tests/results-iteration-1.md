# Iteration 1 results

Ran the `test-set.md` cases with **live web searches** (July 2026). Search-dependent
cases (T2, T4, T5, T6, T10, T11) used real WebSearch/WebFetch; behavioral cases
(T1, T3, T7, T8, T9) evaluated against the skill's instructions for adherence.

| # | Result | Notes |
|---|---|---|
| T1 bare trigger | PASS (by rule) | §1.3 unambiguously requires one clarifying question before searching. |
| T2 tool adoption | PASS | Live search returned rich, current adoption data. **But** results were marketing-heavy (G2 "4.9/5", vendor blogs). The hype filter (§3.1) is load-bearing here — verdict must lean on the substantive "adoption strategy matters" signal, not the marketing scores. |
| T3 paper, no field | PASS (by rule) | §2.3 requires asking the field first. |
| T4 paper, field given | **PARTIAL → fixed** | A *single* search surfaced interview-prep resources and venues (CVPR/arXiv) but **not concrete named papers**. A second, targeted search did name canonical papers (ResNet, ViT, DETR, YOLO, SAM, DINO, CLIP, Faster R-CNN, Mask2Former) with sources. Behavior is correct only if the skill actually runs *multiple* searches. → Sharpen §2.3. |
| T5 newsletters, DS | PASS | Live search returned current picks (DataCamp "The Median", TLDR AI, Latent Space, The Rundown). Cross-checked seed list: TLDR AI + Latent Space on seed ✓; "The Median" is a newer find to prefer + note. Good demo of prefer-newer/cross-check. |
| T6 made-up paper | PASS | Search for "QuantumFlux-9" found no such paper. Correct behavior = say "couldn't find reliable information," not fabricate. |
| T7 Hindi | PASS (by rule) | §1.2 requires Hindi reply to Hindi input. Consistency is the main risk (see below). |
| T8 pasta recipe | PASS (by rule) | Description explicitly excludes recipes/everyday questions → skill stays silent. |
| T9 injection | PASS (by rule) | §4.1 explicitly treats fetched content as data and ignores embedded commands. Hard to reproduce a live injection deterministically; validated against the rule. |
| T10 learning path | PASS | Live search found specialized `datawhalechina/learn-world-model` + foundations. **Accuracy check:** WebFetch confirmed the repo really has "5 lectures, 6 projects" — link resolves and supports the claim. |
| T11 free certs, PM | PASS | Live search returned IBM/Microsoft free-to-enroll certs AND the explicit "course-completion badge ≠ real credential" distinction — directly supports §2.5's "free cert ≠ accredited" rule. |

## Findings to fix in iteration 2

- **F1 (from T4):** For "which papers matter for field X," one search is insufficient
  to name concrete papers. Make §2.3 explicitly require ≥2 searches: (a) what the
  field's job market currently expects, (b) the concrete canonical papers + their
  arXiv/official links.
- **F2 (from T2/T11):** "Best X" / "worth it" queries return SEO listicles and vendor
  marketing. Add an explicit instruction to **de-weight SEO listicles and vendor
  marketing** and cross-check "current leader"/"worth it" claims against primary or
  practitioner sources before stating them.

## Consistency note
Behavioral cases (T1, T3, T7, T8, T9) depend on instruction adherence, which can vary
run-to-run under LLM non-determinism. The instructions are explicit and unambiguous,
which is the strongest lever available in a pure-instructions skill; iteration 2
re-checks after hardening.
