# daily-build-idea — 2026-11-12 (05:00 EST run)

## KB scan
- Read `~/workspace/user/github/sheldon-ai-work.md` (KB last scanned
  2026-11-09; surface-ledger ADRs to 0026, 220 tests, Vertex AI notes
  90% first-pass, 18/18 verified).
- Prior pitches Oct 2–Nov 11 reviewed; nothing repeated. Most recent
  anchors: Nov 3 surface-ledger, Nov 4 signal-intelligence-system,
  Nov 5 + Nov 8 scoring-pipeline, Nov 6 skill-gate, Nov 7
  pm-confessional, Nov 9 qqq-anomaly-lab, Nov 10 coherence-gate,
  Nov 11 qqq-eval-suite. **portfolio-brief-gate rested 12 days**
  (last used Oct 31) — longest rest among the judging repos.

## Anchor chosen: portfolio-brief-gate (eval-gated exec briefs)
Repo facts (verified in a fresh read-only clone today):
- `portfolio-brief-gate/references/judge.md`: four binary criteria —
  FAITHFUL / COMPLETE / NO-LAUNDER / ACTIONABLE — each PASS/FAIL/
  ABSTAIN, gate = AND computed by arithmetic ("the gate is computed,
  not felt"). Judge output today is a JSON object of verdicts +
  critiques, i.e. verdicts arrive as **generated text that must be
  parsed**. "Cross-model when possible": judge in a different model
  family than the drafter; same-model self-judging is "the accepted
  fallback, not the ideal." No judge model is pinned anywhere — the
  repo is a skill (Claude skill + Gemini Gem instructions),
  model-agnostic by design.
- `references/severity-rubric.md`: tone-blind 1–5 anchored rubric,
  severity→status mapping 1–2 Green / 3 Amber / 4–5 Red, evidence
  quote required for grades ≥4.
- `references/watermelon-check.md`: three-way verdict
  CONTRADICTS / CORROBORATES / NEUTRAL + tone classification,
  evidence-based not tone-based.
- `references/golden-set-guide.md`: golden-set calibration method —
  collect 20–30 historical updates with operator labels written
  first, run the skill blind, tabulate agreement per dimension,
  adjudicate every disagreement. The autorater-validation discipline
  is already the repo's method; it is the test bed for any new judge.
- Check 0 (quotes-verbatim) is mechanical via
  `scripts/validate_quotes.py` — deterministic, stays out of the
  model. The idea deliberately does NOT move it.
- README documents the failure mode this fixes: in the source system
  the model *wrote its own* "supporting quotes" in 14 of 22 cases
  until the deterministic check landed.

## 7-day release scan (Nov 5–12, via Nov 11 memory + web search today)
- **Gemini Decisions API + Gemini Decision 1 (Nov 11)** — THE hook.
  Verified against the Nov 11 17:03 monitor entry (blog.google) and
  today's search: new endpoint/model scoring up to 1,000 bounded
  yes/no, choice (2–255 options), or rubric questions in ONE forward
  pass over a shared multimodal input (up to 256K tokens), returning
  probabilities + a 0–1 confidence per answer; 150–250 ms end-to-end;
  $0.10/1M input tokens, zero output tokens billed; free tier in AI
  Studio; Gemini Developer API v1beta, google-genai SDK ≥3.2.
  Google's guidance: route low-confidence answers to a fallback
  model or a human reviewer. Google's benchmark table pits Decision 1
  against TypeSafe's Jev 1.14 and OpenAI's GPT-6 Luna, claiming the
  lowest calibration error — Google's figures, not independently
  verified. Caution recorded: whether TypeSafe's Jev 1.14 relates to
  Sheldon's own labeler "Jev" in signal-intelligence-system is
  UNVERIFIED — do not assert identity; the name overlap is a flag,
  not a fact.
- Carbon GA (Nov 10) already used Nov 11 (qqq-eval-suite judge leg).
  A2UI 1.0 (Nov 11) noted — see candidate #2. AlphaGenome 2 (Nov 11)
  not applicable to any repo. Nothing new on the Gemini API changelog
  beyond Nov 11 per the 23:03 monitor sweep.

## Candidates (ranked)
1. CHOSEN — portfolio-brief-gate: Decisions API as the calibrated
   gate. Depends on actual repo facts: the four binary criteria as
   yes/no questions, the 1–5 rubric as a score-type question, the
   watermelon verdict as a choice question, the computed-AND gate,
   the golden-set calibration method, and the documented invented-
   quote failure mode. No other repo has a judge whose verdicts are
   parsed out of generated text while ALSO shipping a blind-label
   calibration method to test a new judge against.
2. redink-ui: A2UI 1.0 generative-UI panel ("why is this filing
   flagged?" answered as structured components instead of prose).
   Passed over: rested 11 days (close second), but A2UI's
   implement-today bar is higher than a free-tier API call, and the
   Decisions API maps onto Sheldon's core thesis (binary judging,
   calibration, confidence computed not claimed) more directly.
   Kept for a later run.
3. signal-intelligence-system: Decision 1 as a third bakeoff entrant
   under ADR-024 (Google's table literally benchmarks it against
   Jev 1.14). Passed over: stacks on the unlanded Nov 4 Jev
   promotion-gate draft — same reason the Nov 11 run passed over
   the Carbon entrant — and the Jev identity question is unverified.
   Becomes live once the Nov 4 draft lands.
4. skill-gate: Decisions API scoring all golden-case checks for a
   skill in one pass. Passed over: used Nov 6 (6 days), and the
   judge-family theme was just used Nov 11 (qqq-eval-suite).
5. scoring-pipeline: Decisions API for narrative-divergence
   judgments across filings. Passed over: used Nov 5 and Nov 8
   (twice in a week); the divergence code is not committed, so the
   exact-file grounding is weaker.
6. pm-confessional Dec 1 threshold re-derivation (HIGH 0.70 / LOW
   0.45) via `scripts/src/eval-thresholds.ts`. Deferred a 7th time
   as a re-measurement, not a new capability. Still owed before Dec 1.

## Chosen idea (ranked #1 of 6 candidates)
Title: [build] Numbers, not prose: a Decisions API judge for portfolio-brief-gate

## Issue draft (saved, NOT filed — hard rule 2026-10-18)
- Title: `[build] Numbers, not prose: a Decisions API judge for portfolio-brief-gate`
- Labels: muse + build
- Target repo: sheldongomes1/portfolio-brief-gate (the idea's own repo)
- Body sections: Pitched (2026-11-12), Where, What, Novel aspect,
  Why it matters, Smallest next step — full text in the chat message below.

## Chat message delivered (via run result; filing NOT attempted)
**Build idea for today** — Numbers, not prose: a Decisions API judge for portfolio-brief-gate.
- Where: portfolio-brief-gate — new `scripts/decisions_judge.py` calling `gemini-decision-1` via the Gemini Decisions API (v1beta, google-genai SDK ≥3.2), fed the same artifacts the generative judge reads today: the draft brief + graded inventory + the criteria in `references/judge.md`. Check 0 stays mechanical in `scripts/validate_quotes.py` — untouched. Decision record written next to `examples/example-run.md`.
- What: The gate's four binary criteria (FAITHFUL / COMPLETE / NO-LAUNDER / ACTIONABLE) become four yes/no questions, the tone-blind 1–5 severity rubric becomes a score-type question, and the watermelon verdict becomes a choice question (CONTRADICTS / CORROBORATES / NEUTRAL) — all scored in one forward pass over the shared brief + inventory, returning probabilities and a 0–1 confidence per answer instead of JSON text to parse. The gate is still computed by code (AND of the four verdicts), but now each verdict carries a calibrated confidence, and anything below threshold escalates to a Carbon reasoning agent for adjudication — Google's own routing guidance. The generative judge still writes critiques, but only for failing or low-confidence criteria. The golden-set guide already ships the calibration test: run Decision 1 blind over the labeled set and measure agreement + calibration error against the generative judge, testing Google's "lowest calibration error" claim on his own blind labels. Cost is $0.10/1M input with zero output tokens (free tier in AI Studio); 150–250 ms instead of seconds per judge pass.
- Novel aspect: the first judge in Sheldon's inventory that returns numbers instead of prose — a non-generative decision agent. Probabilities in, code branches: no JSON to parse, and no room for the failure his own README documents, the model writing its own "supporting quotes" in 14 of 22 cases. Confidence-routed escalation is the frontier pattern: a cheap calibrated gate handles the certain cases, the expensive reasoning agent only sees the ones the numbers flag as unsure. And the severity grade stops being a single asserted digit — the score-type question returns a probability distribution over the rubric levels, which is "confidence computed, not claimed" applied to the grade itself.
- Why it matters: A gate whose verdicts arrive as calibrated probabilities with a measured error rate is a gate a governance forum can trust — and to a Google hiring manager it reads as: he took the decision model Google shipped yesterday, tested its calibration claim against his own blind human labels, and made the gate cheaper, faster, and harder to fool.
- Smallest next step: In AI Studio's free tier, send one brief + inventory through `gemini-decision-1` with a single yes/no question — "FAITHFUL: is every factual claim in this brief grounded in a cited update?" — and compare the returned probability and confidence against the generative judge's verdict on the same brief. One agreeing number proves the leg; the four-criteria batch and the golden-set calibration run wrap it.
GitHub issue draft saved — it'll be filed on your next tap.

## Open follow-ups carried forward
- pm-confessional Dec 1 threshold re-derivation (HIGH 0.70 / LOW 0.45
  + confidence bands) via `scripts/src/eval-thresholds.ts` — still
  owed before Dec 1; deferred as a pitch seven times (Nov 4, 5, 6, 7,
  8, 11, 12) as a re-measurement, not a new capability.
- signal-intelligence-system: Decision 1 as a third ADR-024 bakeoff
  entrant becomes live once the Nov 4 Jev promotion-gate draft lands;
  verify first whether TypeSafe's Jev 1.14 (Google's benchmark
  comparator) relates to Sheldon's own labeler "Jev" — unverified,
  do not assert identity.
- redink-ui + A2UI 1.0 generative-UI panel kept as a candidate for a
  later run (rested 11 days; A2UI went stable Nov 11).
- Nov 11's qqq-eval-suite Carbon judge leg and Nov 2's Gemini
  generator leg remain drafts, not landed code.
