# Changelog

All notable changes to `ai-trend-tracker` are recorded here. This repo is
solo-maintained; this log lets version-to-version changes (seed-list refreshes,
behavior fixes, new features) be traced without diffing the whole repo from memory.

Format loosely follows [Keep a Changelog](https://keepachangelog.com/).

## [1.2.0] — 2026-07-13

### Added
- **Slash command** `/ai-trend-tracker` (`plugins/ai-trend-tracker/commands/ai-trend-tracker.md`)
  to invoke the skill explicitly with a question, in addition to its automatic
  activation. Markdown only — no code. Component inventory is now Skills (1) +
  Commands (1); still no hooks/agents/MCP servers.

### Changed
- README: documented both invocation paths (auto-trigger + `/ai-trend-tracker`),
  updated the trust note to "skill + one command", version badge → 1.2.0.

## [1.1.0] — 2026-07-13

### Added
- **Plugin packaging (spec §9).** Restructured for one-line install: added
  `.claude-plugin/marketplace.json` and `plugins/ai-trend-tracker/.claude-plugin/plugin.json`,
  and moved the skill to `plugins/ai-trend-tracker/skills/ai-trend-tracker/` (via
  `git mv`, history preserved). Installs now with
  `/plugin marketplace add Unnati-23/ai-trend-tracker` then
  `/plugin install ai-trend-tracker@ai-trend-tracker-marketplace`.
- **Python test harness (spec §5.6):** `scripts/run_tests.py` (standard library only).
  Free deterministic static checks by default; opt-in `--runner claude` drives the
  behavioral cases with heuristic graders and repeat-run consistency checks.
- **Opt-in daily digest (spec §8):** `.github/workflows/daily-digest.yml` +
  `digest/config.example.env`. Headless run delivers a prioritised digest to email or
  Telegram on a schedule the installer sets. Fully off by default; billed to the
  installer's own API key with a `--max-budget-usd` cap; loud cost warning in README.

### Changed
- README: new plugin-install instructions, plugin-trust note, the §8 opt-in section,
  a dev-tooling note; non-goals clarified so "core never sends" is not contradicted by
  the opt-in automation. Version bumped to 1.1.0.

### Migration note
- The manual install path changed: the skill now lives under
  `plugins/ai-trend-tracker/skills/ai-trend-tracker/` rather than the repo root.

## [1.0.0] — 2026-07-13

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
