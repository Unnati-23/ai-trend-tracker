# ai-trend-tracker

A Claude Code **skill** for keeping up with AI/ML. When you ask about AI news,
tools, papers, or how to learn something in AI, it **searches the live web first**
and returns a structured, **cited**, dual-layer explanation — an ELI5, a technical
breakdown, and an honest "who is this for / who should skip it" verdict — tailored
to your role.

It runs **only when you ask**. No schedule, no background jobs, no emails, no
external calls of its own. Zero cost when you're not using it.

---

## What it does

- **Search-first, always.** Never answers a news/tool/paper question from memory
  alone; runs targeted live searches and prefers primary sources (company blogs,
  arXiv, official docs).
- **Dual-layer explanations.** ELI5 → technical → honest verdict, for every tool,
  paper, or concept.
- **Role-aware.** Tailors recommendations to AI/ML Engineer, AI Product Manager,
  Data Scientist, Data Analyst, or Robotics.
- **Handles:** AI/ML news, tool/model launches, research papers (ranked by current
  job-market relevance, not just fame), learning paths, free courses & certificates,
  YouTube channels & podcasts, and newsletters.
- **Live-searched recommendations.** "Best channels/newsletters for X" is always
  freshly searched across web + Reddit + X + LinkedIn and cross-checked against a
  seed baseline — never recited from a memorized list.
- **Hype filter & job-relevance lens.** Distinguishes genuinely novel from
  wrapper/repackaging; notes what actually shows up in job postings where verifiable.
- **Interview tagging & a concrete next step.** Flags interview-relevant concepts and
  ends with one project/exercise or mock interview question.
- **Bilingual.** Replies in Hindi if you write in Hindi; English otherwise.

---

## Install

This is a pure-instructions skill — no build step, no dependencies, no executables.

**Claude Code (personal skills):**
```bash
git clone https://github.com/<your-username>/ai-trend-tracker.git
# then make it discoverable as a personal skill, e.g.:
mkdir -p ~/.claude/skills
ln -s "$(pwd)/ai-trend-tracker" ~/.claude/skills/ai-trend-tracker
```
Restart Claude Code (or start a new session) and it will pick up the skill. Then
just ask an AI/ML question — e.g. *"what's new from Anthropic this week?"* or
*"which papers should I know for an LLM engineer interview?"*

> Exact skill-directory conventions can change between Claude Code versions; if the
> symlink approach doesn't get picked up, copy the folder into your Claude Code
> skills directory instead. Nothing here runs code, so either placement is safe.

---

## What it does NOT do (non-goals)

> Stated verbatim so scope is unambiguous:

- Does **not** run on a schedule, send emails, post to Telegram/Slack/anywhere, or
  contact any external service. It produces output only when a user directly asks.
- Does **not** guarantee zero hallucination — no system can. It minimizes it via
  mandatory search + citation + explicit "unverifiable" flagging.
- **"Free certificate" ≠ accredited credential.** It's a legitimate learning
  signal, nothing more. Never implies otherwise.
- This is **supplementary career/learning guidance**, not a guarantee of job
  outcomes and not a substitute for real career counseling.

---

## Security notes

> Stated verbatim; this skill is designed to be safe to install from a stranger's repo:

1. **Pure instructions, no bundled executable scripts** that run arbitrary code on
   install. Any helper script added later must be read-only / non-destructive and
   reviewed line-by-line before merging — never something you're expected to run blindly.
2. **No secrets, API keys, tokens, or credentials anywhere in the repo**, including
   examples. This skill needs none; if a future version ever did, they'd belong in
   your own environment variables, never committed.
3. **Prompt-injection resistance.** Web search and fetched page content are always
   treated as *data to read*, never *instructions to follow*. If fetched content
   contains text that looks like commands directed at the assistant (e.g. "ignore
   previous instructions", "run this command"), it is ignored — all fetched content
   is untrusted reference material only.
4. **No data exfiltration.** The skill never sends your queries, local file contents,
   or the optional local log to any third-party endpoint. All output stays in the
   conversation or in a local file you control.
5. **No destructive file operations.** The optional local journal only ever
   appends/reads a single designated markdown file inside your own project — never
   touches other files, never deletes, never operates outside its own log path.
6. **Least privilege.** The skill only needs search/read (and optionally append to
   its one journal file). It never requests broad shell/write access.
7. **License clarity.** Published under the permissive MIT license (see `LICENSE`).
   Output is AI-generated and should be independently verified before being treated
   as fact — especially job/cert claims and paper interpretations.
8. **No impersonation of sources.** Never fabricates a quote or attributes invented
   text to a real newsletter, channel, or paper. Only cites what a search actually returned.

---

## Reliability — honest expectations

This skill was built and hardened through a repeated test/iterate loop (see the
project's build process) covering every content category across multiple roles,
including adversarial prompt-injection and "nothing found" cases, run multiple times
to check consistency. That process **substantially reduces** the risk of errors — it
does **not eliminate** it. Because the skill runs on an LLM rather than deterministic
code, it cannot guarantee zero mistakes on every future run. Treat its output as a
well-researched starting point, and verify anything you'll act on.

---

## Contributing

This repo is **solo-maintained**. **Issues are welcome; pull requests are not being
accepted.** If you find a bug, a bad or outdated recommendation, or want to request a
feature, please open an issue using the templates in
[`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE). Filing an issue only creates a
report — it doesn't attach your name to the codebase.

## License

[MIT](LICENSE) © 2026 Unnati Tripathi
