# daily-build-idea — 2026-10-31 (05:00 EDT run)

## KB scan
- Read `~/workspace/user/github/sheldon-ai-work.md` (12 public repos + 3 private;
  KB last scanned 2026-10-26).
- Prior pitches Oct 2–30 reviewed; nothing repeated. Most recent anchors:
  Oct 26 qqq-eval-suite, Oct 27 skill-gate, Oct 28 coherence-gate,
  Oct 29 redink-ui, Oct 30 ProductMangementOS. portfolio-brief-gate last
  chosen anchor Oct 21 (rested 10 days) — ripest anchor. Its Oct 21 pitch
  was the standing watchdog (longitudinal memory, delta briefs, BigQuery
  ledger); today's idea is a different slice of the same repo — the
  one-shot brief path's judge — and deliberately does NOT reuse the
  watchdog, memory profiles, or delta briefs.
- Cloned `sheldongomes1/portfolio-brief-gate` (depth 1) to verify anchor facts today.

## Anchor chosen: portfolio-brief-gate (eval-gated executive portfolio briefs)
Repo facts (verified in clone today):
- `portfolio-brief-gate/SKILL.md` Stage 4 — judge the draft, then the
  prose recommendation: "When the user's setup allows a second model
  (e.g. they can paste the judge prompt into a different model),
  recommend it: a judge from the same model family shares the writer's
  blind spots. Single-model self-judging is the accepted fallback."
- `portfolio-brief-gate/references/judge.md` — same, as protocol:
  "Cross-model when possible. A judge from the writer's own model
  family shares its blind spots and rubber-stamps its plausible
  hallucinations. If the user can run this judge prompt in a *different*
  model (paste the draft + inventory + this file), recommend it.
  Same-model self-judging in a separate pass is the fallback."
- `portfolio-brief-gate/scripts/validate_quotes.py` — the one
  deterministic check in the repo (verbatim substring, exit 1). The
  judge's four criteria (FAITHFUL · COMPLETE · NO-LAUNDER · ACTIONABLE)
  and the cross-model recommendation are all prompt prose — nothing in
  code enforces that drafter and judge differ, and nothing measures
  whether they did.
- `workspace/examples/ex09-embedded-instruction.md` + `examples/mock-updates.md`
  are the ready-made test corpus for a judge-independence measurement
  (a brief that launders a contradicted Green is exactly what a
  same-family judge is likeliest to rubber-stamp).
- Ripe gap confirmed: the repo's most important judge rule is a
  suggestion the user must carry out by hand (paste into another
  model). In the shipped skill, the default path is the fallback the
  docs themselves call second-best — and no number anywhere says how
  much that fallback costs.

## 7-day release scan (Oct 24–31, via web search today)
- Honest window note: no brand-new GA feature landed Oct 24–31 that
  fits this repo. The week's Google items were re-coverage or
  not-yet-usable: Gemini 4 Carbon (announced Oct 28) is Fairwind
  cyber-defenders only, no public model ID or date — named below as a
  future swap only, never the dependency; Jules wind-down (announced
  Oct 29, read-only Nov 11, shutdown Dec 31) consolidates Google
  around Antigravity multi-agent orchestration — a signal, not a
  buildable feature; Gemini Robotics ER 2 public preview (Oct 27) is
  irrelevant to a brief gate.
- Usable, GA, and fresh enough: the Gemini agent's multi-model routing
  (launched Oct 8; re-covered Oct 28, 2026) — a workplace agent that
  runs Gemini and Claude, automatically selecting the model best
  suited to each task, with financial-services/legal industry versions
  in preview. Today's idea borrows the routing machinery but inverts
  the policy: for a judge, "best suited" is the wrong objective —
  different-family is.
- Supporting GA pieces: Gemini 4 Argon GA since Oct 13
  (`gemini-4-argon`, $2/$10 introductory per 1M tokens through Nov 30,
  2026, then $4/$20); Claude Opus 5.5 / Sonnet 5.5 available through
  Google Cloud (Antigravity Oct 20; Anthropic-managed and
  Google-managed Model Garden deployment Oct 23); Vertex AI Agent
  Engine (Agent Runtime) managed sessions + IAM-authenticated
  endpoints, GA.
- Agent Compute Engine governance (Oct 22, used Oct 28–30) and A2A
  (Oct 30) deliberately not repeated.

## Candidates (ranked)
1. CHOSEN — portfolio-brief-gate: enforce the cross-model judge with a
   routing agent on Agent Engine + a measured independence report.
   Depends on actual repo code: SKILL.md Stage 4 and judge.md's
   cross-model paragraph are the exact extension points,
   validate_quotes.py is the deterministic check the routed judge
   keeps, and ex09/mock-updates are the measurement corpus.
2. scoring-pipeline: provenance receipt per conviction score (filing
   SHA, model id, prompt hash in BigQuery). Passed over: coherence-gate
   already has a provenance graph and skill-gate already issues
   SHA-256 receipts — the pattern is proven elsewhere in his stack,
   so the delta here is thinner than an unenforced judge rule.
3. pm-confessional: stateful coach sessions (Memory Bank recall of past
   recommendations + follow-ups). Passed over: Oct 25 pitch recent,
   and Oct 21's PBG watchdog already used memory profiles — the twist
   would read as a repeat with a new repo.
4. qqq-anomaly-lab: new-filing ingestion quality gate. Passed over:
   Oct 24 pitch recent; a watcher is the watchdog pattern again.

## Chosen idea (ranked #1 of 4 candidates)
Title: [build] Enforce the cross-model judge: a routing agent that never lets the judge share the drafter's family

## Issue draft (saved, NOT filed — hard rule 2026-10-18)
- Title: `[build] Enforce the cross-model judge: a routing agent that never lets the judge share the drafter's family`
- Labels: muse + build
- Target repo: sheldongomes1/portfolio-brief-gate (the idea's own repo)
- Body sections: Pitched (2026-10-31), Where, What, Novel aspect,
  Why it matters, Smallest next step — full text in the chat message below.

## Chat message delivered (via run result; filing NOT attempted)
**Build idea for today** — Enforce the cross-model judge: a routing agent that never lets the judge share the drafter's family.
- Where: portfolio-brief-gate — new `portfolio-brief-gate/agents/` module: `router.py` (the enforcement point: it assigns drafter and judge model families and refuses a same-family pair), `drafter_agent.py` + `judge_agent.py` (ADK agents running SKILL.md Stage 3 and Stage 4 / `references/judge.md` unchanged), `deploy_agent_engine.py` (both agents on Vertex AI Agent Engine, managed sessions carrying the draft → judge handoff as the audit trail), and `independence_report.py` (the measurement). `scripts/validate_quotes.py` stays the deterministic Check 0 inside the judge path. No change to the rubric or the four criteria — only to who runs them.
- What: Today the repo's most important judge rule is a suggestion: SKILL.md Stage 4 and judge.md both say "cross-model when possible" and otherwise accept same-model self-judging as the fallback — which means the default path is the one the docs call second-best, carried out by the user pasting a prompt into another model by hand. Build the enforcement: the router assigns the drafter to one family (Gemini 4 Argon) and the judge to the other (Claude via Model Garden), and a same-family assignment is a hard error, not a warning — the same way a failed quote check downgrades a row instead of shipping it. Then measure what the enforcement buys: run the worked examples (including ex09's embedded-instruction case and the mock-updates watermelons) through both configurations — same-family judge vs routed cross-family judge — and report the rubber-stamp delta: how often each configuration PASSES a brief the other FAILs, per criterion, with the laundered-Green cases broken out. Gemini 4 Carbon is not the model here: announced Oct 28 but Fairwind-only with no public model ID, so it is a future swap note, not a dependency.
- Novel aspect: Multi-model routing as a governance control — the agentic pattern he hasn't built with yet. His stack already runs two families side by side (coherence-gate's dual-family extraction), but there the second family is a second opinion on data; here routing is the enforcement mechanism for judge independence, borrowed from the Gemini agent's Oct 8 / Oct 28 multi-model routing (Gemini + Claude, auto-selected per task) and inverted on purpose: for a drafter, pick the best model for the task; for a judge, pick a different family from the drafter, deliberately. Managed Agent Engine sessions are the second new piece: the drafter → judge handoff lives in a session with an IAM-authenticated endpoint, so the brief, the judge's per-criterion critiques, and the routing assignment are one auditable trail instead of two pasted chats.
- Why it matters: The frontier lesson is that judge independence is a routing decision, not a recommendation — a gate whose judge shares the writer's blind spots is a gate that rubber-stamps fluent hallucinations, and the repo's own docs already say so. To a Google hiring manager it reads as: he found the one rule in his own skill that was still prose, turned it into enforced code on Google's agent runtime with Claude and Gemini routed against each other, and shipped the measurement proving what the enforcement is worth.
- Smallest next step: Don't deploy yet — write the router stub and the measurement first. Make `router.py` reject a same-family drafter/judge pair, then run one worked example (ex01's watermelon) through same-family vs cross-family judging and record whether the verdicts differ. One differing verdict is the red test the whole enforcement is built to catch.
GitHub issue draft saved — it'll be filed on your next tap.
