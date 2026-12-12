# daily-build-idea — 2026-11-19 (05:00 EST run)

## KB scan
- Read `~/workspace/user/github/sheldon-ai-work.md` (KB last scanned
  2026-11-16; no changes Nov 9–16 on any of the 16 repos; latest
  commit anywhere still surface-ledger f4f8ba2, Nov 9).
- Prior pitches Oct 2–Nov 18 reviewed; nothing repeated. Most recent
  anchors: Nov 12 portfolio-brief-gate, Nov 13 redink-ui, Nov 14
  pm-confessional, Nov 15 surface-ledger, Nov 16 coherence-gate,
  Nov 17 skill-gate, Nov 18 qqq-eval-suite. **portfolio-brief-gate
  rested 7 days** — and its Nov 12 pitch was judge-side (Decisions
  API); today's idea is draft-side, a different capability on the
  same repo.

## Anchor chosen: portfolio-brief-gate (eval-gated exec briefs)
Repo facts (verified TODAY in a fresh read-only clone;
`git clone --depth 1`, no writes):
- Latest commit still 2026-09-25 (`336e82e`, "Add the Google
  Workspace edition under workspace/") — no repo changes since the
  Nov 12 verification.
- `portfolio-brief-gate/SKILL.md`: Stage 3 — Draft the brief (one
  model writes the whole brief in a single pass); Stage 4 — Judge
  the draft. README: "the orchestration order" refers to the
  workflow-section order, not agent orchestration.
- `workspace/reference/output-format.md`: the layout is FIXED —
  Title → gate line → Flags → Portfolio summary → By program (one
  bullet per program) → Open questions → Coverage → Evidence ledger
  → Self-check record → footer. Every factual claim ends with its
  [U-ids]; every quote verbatim, character for character.
- `references/judge.md`: four binary criteria (FAITHFUL / COMPLETE
  / NO-LAUNDER / ACTIONABLE), gate = AND computed by arithmetic;
  "Cross-model when possible": judge in a different model family
  than the drafter.
- `scripts/validate_quotes.py`: Check 0 mechanical quote check —
  untouched by this idea. README documents the failure mode: the
  model wrote its own "supporting quotes" in 14 of 22 cases until
  the deterministic check landed.
- Grep confirms ZERO mentions of orchestrator / subagent / parallel
  drafting anywhere in the repo. The draft step is monolithic: one
  model, whole inventory, whole brief, one pass — and the judge
  only catches failures after the fact.

## 7-day release scan (Nov 12–19, memory + web search today)
- **Gemini 4 Neon (Nov 18, blog.google — verified on the primary
  source by the Nov 18 17:03 monitor run)** — THE hook, still
  unused in any pitch. Fourth Gemini 4 model, between Hydrogen and
  Carbon: $3/$15 per 1M input/output tokens ($0.15 cached),
  1M-token context, four thinking levels (low/medium/high/xhigh).
  Built as an orchestrator: in Antigravity, Neon plans and reviews
  while parallel Hydrogen subagents do the implementation; if a
  Hydrogen worker gets stuck it hands control back to Neon to
  inspect state, fix the plan, and continue. Google claims Neon's
  lowest fabrication rate yet in Antigravity testing, and at
  default high thinking it costs 32% less per task than Carbon.
  Available now in the Gemini API (AI Studio), Gemini for business,
  Antigravity (Pro/Ultra), and the Gemini app (Pro/Ultra, "Deeper
  analysis" slot). 25% cheaper than Carbon/Argon at the Dec 1
  standard rates ($4/$20).
- **Sashiko production data + Carbon benchmark (Nov 18, Cloud
  blog)** — noted as secondary support: find-vs-verify separation,
  per-finding verification agents, code proof required for
  dismissals; 75.8% of human-missed bugs caught on a ~1,000-bug
  benchmark. Reinforces the review-side discipline, but Neon is
  the fresher, directly implementable hook.
- Nothing else new overnight: Nov 18 23:03 monitor run's other
  item (AI Mode temporary threads) is a privacy feature with no
  repo fit; Stitch Loop (Nov 18) is waitlist-only; Genie 4 is
  consumer. Tasks (Nov 17) used Nov 18; shareable skills (Nov 16)
  used Nov 17; self-hosted Managed Agents envs (Nov 11) used
  Nov 16.

## Candidates (ranked)
1. CHOSEN — portfolio-brief-gate: a Neon orchestrator that plans
   the brief, farms each section to a parallel Hydrogen drafter,
   and reviews each section against its citations before the Stage
   4 judge runs. Depends on actual repo facts: the single-pass
   Stage 3 draft, the fixed multi-section layout with per-program
   bullets, the cross-model judge principle, the invented-quote
   failure mode, and the mechanical Check 0 that stays untouched.
   No other repo has a monolithic single-model draft step with a
   fixed section layout that maps one-to-one onto
   planner + parallel workers + reviewer.
2. surface-ledger: Neon orchestrator for the Month in review (six
   sections over the 34-field period record). Passed over: used
   Nov 15; the Month in review already works (5/5 shown, all
   verified, 80% first-pass) — an optimization of a working
   feature, weaker gap.
3. scoring-pipeline: Neon orchestrator over the three scoring
   pillars. Passed over: divergence code uncommitted, exact-file
   grounding weaker; used Nov 5 and Nov 8.
4. signal-intelligence-system: Decision 1.1 / Decider bakeoff
   entrants. Still blocked on the Nov 4 Jev promotion-gate draft
   landing + the Jev identity question — and Decision 1.1 was
   already offered to Sheldon directly on Nov 18 and awaits his
   answer; do not re-pitch as a build idea.
5. pm-confessional Dec 1 threshold re-derivation (HIGH 0.70 /
   LOW 0.45). Still owed before Dec 1 (12 days out); folded into
   the Nov 14 draft (ADK harness sweep on Hydrogen). Not a
   standalone pitch.
6. qqq-anomaly-lab: Neon orchestrator for anomaly triage. Passed
   over: Nov 9 draft already puts an agent on Agent Engine there;
   RedInk was the anchor yesterday (qqq-eval-suite).

## Chosen idea (ranked #1 of 6 candidates)
Title: [build] Stop drafting the brief in one pass: a Neon orchestrator with parallel Hydrogen drafters

## Issue draft (saved, NOT filed — hard rule 2026-10-18)
- Title: `[build] Stop drafting the brief in one pass: a Neon orchestrator with parallel Hydrogen drafters`
- Labels: muse + build
- Target repo: sheldongomes1/portfolio-brief-gate (the idea's own repo)
- Body sections: Pitched (2026-11-19), Where, What, Novel aspect,
  Why it matters, Smallest next step — full text in the chat message below.

## Chat message delivered (via run result; filing NOT attempted)
**Build idea for today** — Stop drafting the brief in one pass: a Neon orchestrator with parallel Hydrogen drafters.
- Where: portfolio-brief-gate — new `scripts/orchestrate_brief.py` (google-genai SDK, `gemini-4-neon` as planner/reviewer, `gemini-4-hydrogen` as section drafters), wired into Stage 3 of `portfolio-brief-gate/SKILL.md` and `workspace/skill.md` so the draft step becomes plan → parallel draft → review instead of one model writing the whole brief in a single pass. Stage 4 (`references/judge.md`, the four binary criteria, gate computed by arithmetic) and Check 0 (`scripts/validate_quotes.py`, mechanical quote check) stay exactly as they are — this is draft-side, complementary to the Nov 12 Decisions-API judge draft, which is judge-side.
- What: Yesterday Google shipped Gemini 4 Neon as an orchestrator: Neon plans and reviews while parallel Hydrogen subagents do the implementation, and a stuck worker hands control back to Neon to fix the plan. Sheldon's brief is built for exactly that shape and has never used it: Stage 3 is one model writing the entire brief — Flags, Portfolio summary, one bullet per program, Open questions, Coverage, Evidence ledger — in a single pass over the whole inventory, and the judge only catches failures after the fact. Split it: Neon plans the brief (allocates each program's updates to sections, assigns each section its citation set), a Hydrogen drafter writes each section against only its own updates, and Neon reviews each section against its [U-ids] before the draft reaches Stage 4. Each drafter works from a clean context — its section's updates, never the whole inventory — so a watermelon in one program can't bleed into another program's bullet, and a fabrication in one section is caught by the reviewer that owns that section, not by a judge reading the finished brief. Neon's claimed lowest-fabrication-rate-yet is the right reviewer for a brief where every factual claim must end with a citation — and at $3/$15 it's 25% cheaper than Carbon at the Dec 1 standard rates, with Hydrogen doing the bulk drafting at $1.50/$7.50.
- Novel aspect: Planner + parallel executors + reviewer, the orchestration pattern Google shipped yesterday — the first multi-agent shape in Sheldon's inventory that isn't a pipeline or a judge. It's the frontier version of his own cross-model rule: the repo already says judge in a different model than the drafter, and this extends the separation down into the draft itself — planner, drafters, and reviewer never share a context, each seeing only what its job needs. That's the clean-context separation from the Nov 15 falsifier idea and the Nov 18 filter/judge split, applied to generation instead of verification — and the eval already exists to measure it: run the orchestrated draft through the golden-set guide's blind-label calibration and compare FAITHFUL / NO-LAUNDER pass rates against the single-pass draft on the same inventory.
- Why it matters: A brief drafted in one pass fails as a whole or not at all — and the failure his own README documents is the model writing its own supporting quotes. To a Google hiring manager it reads as: he took the orchestrator Google shipped yesterday, aimed it at the exact step his gate only inspects after the fact, and measured whether the draft got more faithful when no single model saw the whole brief.
- Smallest next step: Don't wire the orchestrator yet — prove the split helps first. Take the worked example (`examples/mock-updates.md` + `examples/example-run.md`), draft the By program section as one Hydrogen call per program with only that program's updates, and have Neon review one drafted bullet against its [U-ids] before Stage 4. One program, one drafter, one review — and you know whether the section survives on its own citations before you build the planner.
GitHub issue draft saved — it'll be filed on your next tap.

## Open follow-ups carried forward
- signal-intelligence-system Decisions bakeoff: still blocked on
  the Nov 4 Jev promotion-gate draft landing + the Jev identity
  question (TypeSafe Jev 1.14 vs Sheldon's Jev). Decision 1.1 was
  offered directly Nov 18; awaits Sheldon's answer. Do not pitch
  until both resolve.
- pm-confessional Dec 1 threshold re-derivation — folded into the
  Nov 14 draft (ADK harness sweep on Hydrogen). Closes when that
  draft is filed; Dec 1 is 12 days out.
- surface-ledger + Neon orchestrator for the Month in review kept
  as a candidate for a later run.
- "psis" anchor still unconfirmed with Sheldon (ProductMangementOS
  assumed, last pitched Oct 30; repo verified Nov 18 to be a fork
  of amanaiproduct/product-os).
- Nov 12's Decisions-API judge draft and today's orchestrator
  draft are complementary (judge-side vs draft-side) on the same
  repo; if both land, the gate gets numbers in and a reviewed
  draft out.
