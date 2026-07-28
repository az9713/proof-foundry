# Development journey — Proof Foundry Wave 3

**What this is.** A record of how the Wave 3 batch of the Proof Foundry site got
built, in the order it happened, with the choices that were open at each point and
the reason one branch got taken. Everything here is traceable to a file in this
directory, a git commit, or a workflow journal on disk; where I could not verify
something I say so.

Companion document: `NEW-PROBLEMS.md` — the problems that had never come up before
and what happened to each.

Session: 2026-07-27 08:28 → 2026-07-28 04:14 (about 20 hours wall-clock, mostly
unattended). Output: commit `92a0cf5` on `az9713/proof-foundry`, live at
https://az9713.github.io/proof-foundry/.

---

## 1. The starting position

This was not a fresh start. Waves 1 and 2 had already shipped 19 problems as a
single self-contained `index.html`, and — more importantly — had left behind a
*machine* rather than just output:

- `.claude/workflows/adversarial-proofs.js` — a reusable workflow script encoding
  nine lessons as defaults in code.
- `proof-foundry/proof-foundry-agent-report.md` — the durable *why* behind those
  nine lessons (§6 and §7 of that file).

The governing idea from the earlier report, which I inherited and kept:

> **Code beats checklists beat memories beat intentions.**

A lesson written in a conversation dies when the context window closes. A lesson
written into the prompt template of a reusable script is enforced on the next run
whether or not anybody remembers why. So the first question for Wave 3 was not
"what problems should we attack" but "what changes to the machine does this wave
require" — because anything I learn and don't write into the script is lost.

**The other constraint that shaped everything:** the point of the exercise was to
burn the weekly Opus pool, not the Fable credit that pays for the conducting
session. That is a resource-routing constraint, and it turned into a code
constraint (see fork 2).

---

## 2. What actually got built, in order

| Time (2026-07-27/28) | Stage | Run ID | Agents |
|---|---|---|---|
| 08:31 – 08:45 | Curate the slate | `wf_171d4f0c-b9a` | 3 (2 Sonnet, 1 Opus) |
| 08:46 | `wave3-slate.json` written — 34 problems | — | — |
| 08:47:31 / 08:47:39 | **Two dead launches** (args bug) | `wf_c429e044-8c3`, `wf_828b499d-570` | 1 each, both returned nothing |
| 08:49 – 09:07 | Attack batch putnam-A (8 problems) | `wf_846d96ec-112` | 33 |
| 08:49 → next day 04:01 | Attack batch hunts (6 problems) | `wf_3bdb004f-7bd` | 36 |
| 09:10 – 23:49 | Attack batch putnam-B (8 problems) | `wf_3ecabf71-5df` | 107 |
| 13:52 → 01:19 | Attack batch erdos-A (6 problems) | `wf_a6570b13-732` | 70 |
| 23:42 → 02:38 | Attack batch erdos-B (6 problems) | `wf_a54aa5a2-000` | 37 |
| 02:48 – 03:10 | Typeset 28 problems | `wf_45708d3a-04f` | 28 Sonnet |
| 03:00 – 04:05 | Hand-repair the two hunt sections | — | conductor only |
| 04:08 – 04:10 | Typeset 2 hunt problems | `wf_b05e4e53-dd8` | 2 Sonnet |
| 04:12:03 | Commit `92a0cf5` — 7,298 insertions, 5 deletions | — | — |
| 04:14 | Memory + handoff written | — | — |

Total subagent processes recorded on disk: **318** — 279 Opus, 39 Sonnet (counted
from the `agent-*.meta.json` files in each workflow directory).

### 2.1 Curation first, solving second

Three curator agents built `wave3-slate.json` before a single solver ran: one for
16 Putnam A6/B6 problems (2000–2022), one for 12 open Erdős problems, one for 6
"certificate hunts". Each slate entry carries an exact `statement` and a
`context` field — for the Erdős problems the context records a live check that
the problem is still open (e.g. erdos-052's context reads "Confirmed OPEN for the
integer case, with a $250 prize, on erdosproblems.com/52 (checked live 27 Jul
2026)", and names the current record exponent 1962/1469 ≈ 1.3356 due to Cushman
2025).

This is lesson 8 from the earlier waves made concrete: a solver attacking a
misremembered statement will prove the wrong theorem perfectly. Curation is the
cheapest step in the system and prevents the most expensive error class, so it
runs on Sonnet and it runs first. The attack workflow refuses to guess statements
— it takes `{statement, context}` as input, by design.

### 2.2 The attack machine (v2)

`.claude/workflows/adversarial-proofs-v2.js`, 93 lines. Per problem:

1. **Solve** — one Opus agent at `effort: 'xhigh'`, output capped at 1,500 words,
   required to return `provedClaims` as a separate list from the prose, and
   allowed to answer `no-progress`.
2. **Judge** — three fresh Opus skeptics at `effort: 'high'`, briefed to *refute
   by default* and told to run Python to test claims empirically.
3. **Gate** — 2-of-3 majority says sound → done.
4. **Repair or retract** — otherwise one revise agent receives every refutation
   and must fix it *or* downgrade the claim to a conjecture.
5. **Re-panel** — two brand-new skeptics, and now the bar is 2-of-2 unanimity.
6. **Ship regardless** — a failure returns `verified: false` with the objections
   attached. The template structurally cannot drop a failure silently.

Wave 3 added two things to v1: explicit model pins per call, and a third problem
`kind` called `hunt`.

### 2.3 The hunt track (new in v2)

A hunt is not "prove this". It is "find the object, and hand me something a
machine can check". The brief tells the solver to work like the July 2026
Jacobian-conjecture disproof: propose constructions from structural insight,
implement them, run them, and let failed candidates teach structure. Deliverables
are a `certificate` (the object as plain data) and `verifierCode` (a standalone
stdlib+sympy Python script that checks the certificate from first principles and
prints exactly `VERDICT: PASS` or `VERDICT: FAIL`). The solver must actually run
it and see PASS before claiming anything.

Skeptics on a hunt get a harder job than reading: they must (1) run the supplied
verifier, (2) write their **own independent** checker — explicitly told not to
trust that the delivered verifier checks the right property — and (3) confirm the
claimed result actually beats the frontier stated in the problem context.

### 2.4 Typesetting, assembly, publication

Typesetting is deliberately *not* part of the attack workflow, and there is a
comment in the script saying why. In wave 1, 19 typesetters each invented their
own dark mode; the 171 conflicting rules made the assembled page invisible.
Convergent is not the same as coordinated: every convention a prompt leaves open
becomes N incompatible decisions when N agents run in parallel.

So Wave 3 pinned the conventions in a separate file, `typeset-conventions.md`,
nine numbered rules, and every typesetter agent was told to read it first. Rule 7
is the scar tissue: no `<style>` tag unless truly necessary, and if used, every
selector must be scoped under the section's own id — never touch `:root`, `body`,
`html`, and never invent dark mode.

Assembly was a Python script (`assemble.py`, session-transient) that spliced the
30 fragments into the existing `index.html` at four points: the table of contents
before `</ol></nav>`, the scoreboard before `</table>`, the sections before
`<footer`, and the overview stat counters. It required every fragment to exist or
it aborted, and finished with a sanitation regex sweep.

Verification of the published artifact (re-run while writing this document, on
`proof-foundry/index.html` as committed):

- `C:\Users`, `/Users/`, `AppData` — **0 hits**
- `<script` — **0 hits**; MathJax/KaTeX — **0 hits** (the page is entirely
  self-contained, math hand-set in Unicode and HTML)
- "simon" — **5 hits, all "Simonovits"**, the mathematician in erdos-571
  (Erdős–Simonovits), not the username
- 50 `<section id=` blocks, 30 of them carrying the `Wave 3` badge
- Live page returned HTTP 200 at 1.15 MB with the new section ids present

---

## 3. The decision forks

Each one is a place where a different branch was available and would have
produced a different project.

### Fork 1 — Rebuild the workflow, or extend it?

**Chosen:** extend v1 into v2, keeping every one of the nine lessons in place and
adding exactly two things (model pins, hunt track).

**Why:** the nine lessons were paid for with real failures in earlier waves — a
solver killed by an unbounded 50k-token output, a 26% first-draft defect rate on
open problems, one skeptic who voted to refute a *correct* proof and was outvoted
2–1. Rewriting would have quietly dropped some of them. The v2 file keeps the
lesson comments inline (`// lesson 3: honesty is first-class`) precisely so a
future edit has to look the lesson in the eye before removing it.

**Cost:** v2 inherits v1's shape, including the binary `verified` flag that turned
out to be a bad fit for hunts (see `NEW-PROBLEMS.md` §5).

### Fork 2 — Which model runs which role?

**Chosen:** solvers, skeptics, revisers and re-panels pinned to Opus
(`model: 'opus'`, effort `xhigh` for solving, `high` for judging); slate loaders
and typesetters pinned to Sonnet; the conducting session stays on Fable and never
does the math itself.

**Why:** the whole exercise is meant to consume the weekly Opus pool while
preserving Fable credit for conducting. Without explicit pins, subagents inherit
the session model — which would have burnt the wrong budget and done the math on
the wrong tier.

**Result:** 279 of 318 agent processes ran on Opus. The 39 Sonnet agents were
curation, slate loading and typesetting — all mechanical.

### Fork 3 — One big fan-out, or batches?

**Chosen:** five batches (putnam-A, putnam-B, erdos-A, erdos-B, hunts), 6–8
problems each, each a separate workflow run with its own run ID recorded in
`wave3-batches.md`.

**Why:** a workflow run is the unit of resumption. One 34-problem run that dies at
hour 12 is one blast radius; five smaller runs mean a death is contained and the
survivors are already harvested to `wave3-results/*.json`.

**Vindicated by:** the spend limit hit late in the session and killed agents in
three of the five runs. Because the batches were separate, the two Putnam batches
were already complete and untouched, and the failures could be listed precisely
per run ID rather than as "the big run broke".

### Fork 4 — What counts as a passing grade?

**Chosen:** 2-of-3 majority on the first panel; if that fails, one repair pass,
then 2-of-2 unanimity from two *fresh* skeptics.

**Why not a veto (1 refutation kills it):** because skeptics err in both
directions — a wave-1 skeptic refuted a correct proof and was outvoted. A veto
gate converts every false refutation into a lost result.

**Why stricter on the second pass:** the second panel is judging a writeup that
has already been caught once. Raising the bar after a repair is how you avoid
"revise until the panel gets tired".

**Observed:** on putnam-A, the workflow spawned exactly 33 agents for 8 problems —
1 loader + 8 solvers + 24 skeptics, and no revisions. Every Putnam first draft
cleared the first panel. That matches the wave-1/2 finding that overclaiming
concentrates where ground truth is absent: the Putnam problems have known answers
pushing back; the open problems don't.

### Fork 5 — What happens to work that fails verification?

**Chosen:** ship it, badged UNVERIFIED, with the surviving objections printed
verbatim in the section.

**Why:** this is what makes the other 35 badges mean anything. A site where
everything is green is a site nobody should believe. The strongest example is
hunt-1: the published section contains the solver's control claim ("admits 8
level-3 vectors") *and*, a few paragraphs later, the skeptic's refutation showing
the correct number is 4 — computed by running the solver's own delivered
verifier. Both are on the live page.

**Cost:** an honest failure and a *missing* verification look identical in the
data model. Two Erdős sections shipped UNVERIFIED with zero objections attached,
not because nothing was wrong but because their judges died mid-run. See
`NEW-PROBLEMS.md` §5.

### Fork 6 — Keep typesetting inside the attack workflow?

**Chosen:** no. Separate workflow, separate model tier, conventions pinned in
`typeset-conventions.md`, and a comment in the attack script explaining the
exclusion.

**Why:** wave 1's dark-mode fiasco. The general rule that came out of it is worth
stating plainly: **unspecified freedom gets filled with uncoordinated creativity,
even in roles you think of as mechanical.**

**Result:** 30 sections, zero style collisions, and the page renders as one
document. The typesetting stage did produce its own new failure modes, but they
were conversion bugs, not design anarchy (`NEW-PROBLEMS.md` §6 and §7).

### Fork 7 — Wait for the spend limit to lift, or publish what exists?

**Chosen:** publish 30 sections and record the residue precisely.

**Why:** the killed agents were all resumable from the workflow journal cache —
unchanged agents replay for free, only the dead ones re-run — so waiting bought
nothing that resuming later wouldn't buy. Meanwhile 30 finished sections sitting
unpublished are 30 sections at risk from the next context wipe.

**How the residue was recorded** (`wave3-batches.md`): per run ID, exactly which
agents died and what re-running them would produce — 4 hunt solvers never ran
(Ramsey R(3,10), Costas order 32, cap-sets in dimensions 7–8, kissing numbers in
dimensions 10–14), re-panels for erdos-018/028, revisions for erdos-020/052/077/571,
judges for erdos-151.

### Fork 8 — How does any of this survive the session ending?

**Chosen:** three artifacts, deliberately ranked by strength.

1. **Code** — the v2 workflow script, in the repo, with lessons as inline defaults.
2. **Pinned convention files** — `typeset-conventions.md`, `wave3-batches.md`,
   `HANDOFF.md` at the project root.
3. **Memory files** — `proof-foundry-wave3.md` (project state + resume pointers)
   and `workflow-args-json-string.md` (the args bug, with the fix as a one-liner),
   both indexed in `MEMORY.md` and auto-loaded next session.

**Why the ranking matters:** the model's weights do not update. A future session
knows what is in code and in loaded files, and nothing else. This document exists
for the same reason: the *why* has to outlive the transcript, or the next session
can only follow the rules, never judge whether they still apply.

---

## 4. Results, stated honestly

| Track | Attempted | Verified | Notes |
|---|---|---|---|
| Putnam A6/B6 2000–2022 | 16 | **16** | all `full-proof`, zero surviving objections |
| Open Erdős problems | 12 | **1** | erdos-014, a verified *partial* result |
| Certificate hunts | 6 | 0 completed as records | 2 shipped, 4 solvers never ran |

Site totals after the merge: **49 problems, 35 verified.** Every Putnam problem on
the site is now verified.

Across the 30 shipped records the skeptic panels produced **115 surviving
objections**. The distribution is the interesting part: 0 across all 16 Putnam
problems, 103 across the 12 Erdős problems, 12 across the 2 hunts. Models
overreach exactly where no known answer pushes back.

**The one genuinely new mathematical result** came out of hunt-1 (Hadamard matrix
of order 668 / Legendre pair of length 333). The requested object was not found —
the section says so in its first line. What was found is a new machine-checked
exclusion: subgroup IDs 9 = ⟨73,85⟩ and 10 = ⟨73,121⟩ are impossible, closing two
of the nine cases left open by arXiv:2607.20765 and reducing the open list to
{0,1,2,3,4,5,7}. The delivered verifier runs 5,663 checks on the standard library
in about 16 seconds and prints PASS; the solver reproduced all 30 rows of the
paper's Table A1 inside the verifier so that its case numbering provably matches
the paper's. The proof was reproduced independently by a skeptic, by a route that
does not need the Loeschian-number argument at all.

Note what that means for the badge: hunt-1 is on the site as **UNVERIFIED**,
because the panel judged it against the thing that was asked for (a Hadamard
matrix of order 668) and it isn't that. The new theorem lives inside an unverified
section. That is a real modelling failure, not a presentational one, and it is
written up as such.

Solver output discipline: the 1,500-word cap is a prompt instruction, not an
enforced limit, and 2 of 30 writeups exceeded it — erdos-005 at 1,558 words and
erdos-018 at 1,713. Both overshoots are on open problems. The cap still did its
main job; nothing died of unbounded output this wave, which was the failure that
killed two solvers in wave 1.

---

## 5. What I would tell the next session

- **The machine is the deliverable.** 30 sections are this wave's output; the v2
  workflow plus the pinned conventions are what makes wave 4 cheap.
- **Spend the first 15 minutes on problem statements.** Three Sonnet curators cost
  a rounding error and prevent the one error class no amount of verification
  catches: a perfect proof of the wrong theorem.
- **Assume the run will be interrupted.** It was — by a session restart and by a
  monthly spend limit. Batches, run IDs written down as they launch, and journal
  cache-resume are what turned both into inconvenience rather than loss.
- **Print the objections.** The refuted sections are the most trustworthy content
  on the site, and they are what makes the verified badge worth reading.
- **Re-check the rules, don't just follow them.** One earlier lesson ("30 minutes
  of silence means the agent is wedged") was itself a misdiagnosis — the silent
  agent was mid-generation on one enormous response. Rules here are load-bearing
  parts of the next machine, and load-bearing parts get inspected.
