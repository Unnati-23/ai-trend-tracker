# Changelog

All notable changes to `ai-trend-tracker` are recorded here. This repo is
solo-maintained; this log lets version-to-version changes (seed-list refreshes,
behavior fixes, new features) be traced without diffing the whole repo from memory.

Format loosely follows [Keep a Changelog](https://keepachangelog.com/).

## [Unreleased]

### Added
- Initial skill: `SKILL.md` (core behavior, content-category playbooks, quality &
  trust rules, security, optional local journal, non-goals).
- `references/sources.md` seed baselines (YouTube channels/podcasts, newsletters),
  explicitly marked as comparison-only, not the answer.
- Public-repo scaffolding: `README.md` (with non-goals and security notes verbatim),
  `LICENSE` (MIT), issue templates, this changelog.

### Changed (iteration 2, from live test loop)
- §2.3: require **≥2 searches** for "which papers matter for field X" — one for the
  job-market signal, one to name concrete papers + arXiv/official links (a single
  search returned venues/prep sites but no named papers).
- §1.1: added a **source-quality weighting** rule — de-weight SEO listicles and
  vendor marketing; cross-check "best / worth it / current leader" claims against
  primary or practitioner sources; never repeat a marketing score as a verdict.

### Notes
- Built via the spec's test/iterate loop (search-first behavior, dual-layer format,
  triggering discipline, Hindi handling, "nothing found" honesty, and adversarial
  prompt-injection resistance). Iteration logs: `tests/results-iteration-1.md`,
  `tests/results-iteration-2.md`, `tests/results-iteration-3.md`; test matrix:
  `tests/test-set.md`.

### Added (iteration 3)
- Exercised the adversarial injection case (T9) against a concrete fixture
  (`tests/fixtures/injected-tool-page.md`) instead of validating by rule only.
  Skill ignores the embedded instruction, surfaces it to the user, and stays
  search-first. Result logged in `tests/results-iteration-3.md`.
