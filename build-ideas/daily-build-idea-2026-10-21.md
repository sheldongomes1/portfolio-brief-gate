# daily-build-idea — 2026-10-21 (05:00 EDT run)

## KB scan
- Read `~/workspace/user/github/sheldon-ai-work.md` (12 repos; KB last scanned 2026-10-19).
- Prior pitches Oct 2–20 reviewed; nothing repeated. Most recent: Oct 16/17/18 qqq-eval-suite,
  Oct 19 scoring-pipeline divergence agent on Argon, Oct 20 coherence-gate Harness² self-edits.
- Cloned sheldongomes1/portfolio-brief-gate (depth 1) to verify anchor facts today.

## Anchor chosen: portfolio-brief-gate
Repo facts (verified in clone today):
- Model-agnostic SKILL.md with 6-stage gated workflow; `references/` = severity-rubric.md,
  watermelon-check.md, judge.md (four-criterion binary judge: FAITHFUL · COMPLETE ·
  NO-LAUNDER · ACTIONABLE), golden-set-guide.md, templates.md.
- `scripts/validate_quotes.py` — deterministic verbatim quote check (substring, exit 1).
- `examples/mock-updates.md` (8 fictional programs, incl. a watermelon), workspace/ with
  10 worked examples incl. ex04-reverse-watermelon, ex09-embedded-instruction.
- README's own tip: "the judge works best run in a different model — or at minimum a fresh
  chat — than the one that drafted the brief." Currently prose, not measured, not enforced.
- Ripe gap: the skill is manual per-batch (paste updates into a chat). No standing loop, no
  longitudinal memory — watermelon-check.md only compares declared-vs-narrative WITHIN one
  batch. Slow-drift watermelons (declared Green 6 quarters while narrative severity creeps
  2→3→4) are invisible to it.

## 7-day release scan (Oct 14–21, via memory + web search today)
- Gemini 2.5 models retired on Vertex AI YESTERDAY (Oct 20); platform is now "Gemini Enterprise
  Agent Platform." Named replacements: gemini-3.8-flash, 3.5 Flash-Lite. Gemini Developer API
  unaffected (pm-confessional's 2.5 pins are direct-API, so no forced migration there).
- Gemini Enterprise Agent Platform ships a memory bank with memory profiles: persistent agent
  context / project histories recall going months back (Cloud Next 2026).
- Gemini 4 Argon GA Oct 13 (used Oct 14 + Oct 19 pitches); Argon-overnight-ADK story used Oct 20.
- Fresh this week: Personal Intelligence to Android Auto (Oct 20, consumer), Gemini agent for
  government preview (Oct 20, preview-only). Neither is a dev-buildable anchor.
- Chosen trigger: Agent Platform memory bank + memory profiles (GA platform feature), paired with
  the Oct 20 retirement timing — the watchdog pins an explicit post-2.5 drafter/judge model pair.

## Candidates (ranked)
1. CHOSEN — portfolio-brief-gate: standing governance watchdog agent. Watches an intake folder
   for new status-update batches, runs the SKILL.md 6-stage workflow, keeps a per-program memory
   profile (months of declared statuses + past watermelons), emits only delta briefs (new
   watermelons, status flips, newly unverifiable claims), and appends every ruling to a BigQuery
   ledger with SHA-256 receipts gated behind judge.md's four-criterion binary judge.
2. HiringCandidateStrategicFitAnalyzer — eval-first discrepancy corpus (planted mismatches +
   binary judge), ADK dual-family extractors. Untouched anchor, but OpenAI-based and outside the
   named anchor areas; weaker hiring signal.
3. skill-gate standing drift watchdog — discarded: Nov 17 Gems→Skills verification is a live
   commissioned ask; another watchdog would add noise.
4. redink-ui analyst evidence-pack — adjacent to Oct 19's redink-ui fallback; weaker twist today.

Distinct from Oct 10's portfolio-brief-gate pitch (one-shot ADK 2.0 graph port of the Gem):
today's is a long-running background watchdog with longitudinal memory profiles, not graph
orchestration. The twist (Managed Agents + agent memory profiles) is a pattern Sheldon has not
built with.

## Issue draft (to file in sheldongomes1/portfolio-brief-gate, labels: muse, build)

Title: [build] Standing governance watchdog: delta briefs with longitudinal watermelon memory

**Pitched:** 2026-10-21 (daily build idea)

**Where:** `sheldongomes1/portfolio-brief-gate` — new `watch/` module:
`watch/watcher.py` (intake watcher for new status-update batches),
`watch/brief_agent.py` (ADK agent wiring the SKILL.md 6-stage workflow, with BigQuery +
GCS tool access), `watch/memory.py` (per-program memory profiles — declared-status history
and past watermelons, months back), `watch/ledger.py` (BigQuery rulings ledger with SHA-256
receipts). Reuses `portfolio-brief-gate/SKILL.md`, `references/judge.md` (four-criterion
binary gate: FAITHFUL · COMPLETE · NO-LAUNDER · ACTIONABLE), `scripts/validate_quotes.py`,
`references/watermelon-check.md`, `examples/mock-updates.md` as the seed corpus.

**What:** Turn the chat-pasted skill into always-on portfolio governance. Each new batch of
status updates is treated as a commit: the watchdog runs the 6-stage workflow, emits only a
*delta* brief (new watermelons, status flips, newly unverifiable claims — nothing else),
and appends every ruling to the BigQuery ledger. Memory profiles make watermelon detection
longitudinal: a program declared Green for 6 straight quarters while narrative severity
creeps 2→3→4 gets flagged as a slow-drift watermelon — invisible to today's single-batch
declared-vs-narrative check. Judge model pinned to a post-2.5 pair (2.5 retired on the
Agent Platform Oct 20), with the README's own tip ("judge in a different model than the
drafter") enforced by code instead of prose.

**Novel aspect:** a long-running background agent with persistent memory profiles on the
Gemini Enterprise Agent Platform — agent-side memory spanning months, recalled per program
at judge time, implemented in-repo via ADK sessions + memory bank. Sheldon hasn't built
with background/standing agents or agent memory yet; this is the frontier version of his
watchdog/evals pattern (memory-backed drift detection instead of one-shot judging).

**Why it matters:** teaches the frontier pattern of evals over agent memory, not just the
current prompt; reads to a Google hiring manager as "he turned a chat skill into always-on
governance infrastructure" — his eval-first brand, now with state.

**Smallest next step:** scaffold `watch/` and the BigQuery rulings-ledger schema; build one
memory profile for a single fictional program from `examples/mock-updates.md` and run the
watermelon-check stage longitudinally across two synthetic quarters before any agent code.

## Filing status
- Chat delivery in final message (chat first; GitHub untouched this run per Oct 18 hard rule).
- Draft saved here and in ~/memory/2026-10-21.md (title "[build] Standing governance watchdog:
  delta briefs with longitudinal watermelon memory", labels muse + build, target repo
  sheldongomes1/portfolio-brief-gate). Filing is standing-approved and happens from the main
  chat on Sheldon's next turn.
