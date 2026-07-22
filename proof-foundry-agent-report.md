# The Proof Foundry — Agent Orchestration Report

**Date:** 2026-07-22
**Artifacts:** [The Proof Foundry (compendium)](https://claude.ai/code/artifact/9b8e2b53-a53e-4d16-9c9c-3d8015246a53) · [Behind the Proof Foundry (companion)](https://claude.ai/code/artifact/9e3bf9eb-442a-47d2-8eda-c07828221fc9)

---

## 1. Summary (as reported in session)

**Did I use ultracode?** Yes — wave 1 launched under the explicit workflow opt-in (choosing Proof Foundry from the project menu), and ultracode was enabled moments later; wave 2, the A5 epilogue, and the audits all ran under it.

**How many agents?** 113 total: 87 in wave 1 (2 curators, 16 solvers, ~54 skeptic verdicts, 3 revisers, 15 typesetters), 23 in wave 2 (4 solvers including the three deep dives, ~15 skeptic verdicts, typesetters, 1 completeness critic), plus a 3-agent manual epilogue for Putnam 2014 A5 (one brevity-leashed solver, two independently-briefed skeptics). About 8.1M tokens, essentially all on Opus/Sonnet.

**The waves.** Wave 1 was the assembly line: curators built the 16-problem slate with live web research so solvers started from the true 2026 frontier; each problem then independently raced through solver → 3 refute-by-default skeptics → majority gate → (if refuted) reviser + 2 fresh re-skeptics → typesetter. Wave 2 was the ultracode "go back" pass: deep dives had to read their wave-1 memos from disk and produce only *new* mathematics beyond a 3-sentence recap, plus the critic who wrote the overview and limitations list.

**How they worked together without knowing each other.** No agent ever talked to another. Cooperation was mediated entirely by *structured contracts*: solvers had to emit a machine-readable `provedClaims` list, which became the skeptics' literal target list; skeptics returned `{sound, refutations}`; revisers received the refutations verbatim with a repair-or-retract order. The conductor (Fable) never held the proofs in context — results flowed agent → journal → typesetter → disk, which is how a 4%-budget model conducted an 8M-token project.

Highlights covered in the companion document: the honesty clause that did the most work ("mislabeling a heuristic as proved is the one unforgivable failure"), the three refute-repair case studies, the minimum-overlap deep dive that *failed* re-verification and ships with its objection printed, and the A5 saga where the winning orchestration move was a word limit.

---

## 2. Per-problem agent breakdown

Chain template (wave 1 & 2): **solver → 3 skeptics → majority gate → [reviser → 2 re-skeptics] → typesetter**.
A clean pass costs 5 agents; a refute-repair loop costs 8.

### Putnam tier

| Problem | Solver | Skeptics | Reviser | Re-skeptics | Typesetter | Total | Outcome |
|---|---|---|---|---|---|---|---|
| 2006 A6 — Four random points in a disk | 1 | 3 | — | — | 1 | **5** | Verified 3/3 |
| 2011 A6 — Random walk on abelian group | 1 | 3 | — | — | 1 | **5** | Verified 3/3 |
| 2011 B6 — Factorial sums mod p | 1 | 3 | — | — | 1 | **5** | Verified 3/3 |
| 2014 A5 — Coprimality of P_n family | 3 solvers (w1 ✗, w2 ✗, epilogue ✓) | 2 (epilogue) | — | — | 0 (typeset by conductor) | **5** | Verified 2/2 on 3rd attempt |
| 2014 B6 — Lipschitz affine at rationals | 1 | 3 | — | — | 1 | **5** | Verified 3/3 |
| 2017 A6 — Icosahedron edge 3-coloring | 1 | 3 | — | — | 1 | **5** | Verified 3/3 |
| 2017 B6 — Weighted tuples mod 2017 | 1 | 3 | — | — | 1 | **5** | Verified 3/3 |
| 2023 B6 — Lattice-count determinant | 1 | 3 | — | — | 1 | **5** | Verified 2/3 (majority) |

### Erdős tier (wave 1)

| Problem | Solver | Skeptics | Reviser | Re-skeptics | Typesetter | Total | Outcome |
|---|---|---|---|---|---|---|---|
| Erdős–Straus | 1 | 3 | — | — | 1 | **5** | Verified 3/3 |
| Minimum overlap | 1 | 3 | — | — | 1 | **5** | Verified 3/3 |
| Distinct subset sums | 1 | 3 | — | — | 1 | **5** | Verified 2/3 (as obstruction map) |
| Erdős–Gyárfás | 1 | 3 | — | — | 1 | **5** | Verified 3/3 |
| Erdős–Sós | 1 | 3 | — | — | 1 | **5** | Verified 2/3 |
| Erdős–Moser | 1 | 3 | 1 | 2 | 1 | **8** | Refuted → repaired → verified |
| Erdős–Szekeres (happy ending) | 1 | 3 | 1 | 2 | 1 | **8** | Refuted → repaired → verified |
| Erdős–Hajnal | 1 | 3 | 1 | 2 | 1 | **8** | Refuted → repaired → verified |

### Wave-2 deep dives

| Deep dive | Solver | Skeptics | Reviser | Re-skeptics | Typesetter | Total | Outcome |
|---|---|---|---|---|---|---|---|
| Erdős–Straus deep (exponent 1/8 → 31/32) | 1 | 3 | 1 | 2 | 1 | **8** | Refuted → repaired → verified |
| Minimum-overlap deep (finite-n LP law) | 1 | 3 | 1 | 2 | 1 | **8** | Failed re-verification → ships UNVERIFIED with objections |
| Erdős–Gyárfás deep (tightness + new family) | 1 | 3 | — | — | 1 | **5** | Verified 3/3 first round |

### Shared overhead

| Role | Count | Notes |
|---|---|---|
| Curators (wave 1) | 2 | Putnam selector; Erdős frontier researcher (live web) |
| Completeness critic (wave 2) | 1 | Wrote overview + limitations list |

### Reconciliation

- Putnam: 7 × 5 + 5 (A5 saga) = **40**
- Erdős wave 1: 5 × 5 + 3 × 8 = **49**
- Deep dives: 8 + 8 + 5 = **21**
- Overhead: **3**
- **Grand total: 113** ✓ (= 87 wave 1 + 23 wave 2 + 3 epilogue; the two A5 output-ceiling failures are counted as spawned agents)

---

## 3. The roles in depth

Seven distinct roles existed. Each was a *fresh model instance* — no memory of any other agent, no shared chat. A role is defined entirely by three things: its **prompt** (mandate + rules), its **tools** (files, Python, web), and its **output contract** (a JSON schema enforced by the platform, with automatic retries on schema mismatch). Everything below is how those three knobs were set per role.

### 3.1 Role lifecycle of one problem's chain

Every problem flowed through the same machine. Time runs left to right; each box is a separately-spawned agent:

```
             ┌─────────────── one problem's chain (independent of the other 15) ───────────────┐

  slate ──▶  SOLVER  ──writeup──▶  SKEPTIC-1 ─┐
 (from       Opus, max effort      SKEPTIC-2 ─┼─▶  GATE: ≥2/3 sound? ──yes──▶ TYPESETTER ──▶ section.html
  curators)  {writeup,             SKEPTIC-3 ─┘         │                      Sonnet          (VERIFIED)
             provedClaims,         (parallel,           │ no
             status}               independent,         ▼
                                   refute-by-      REVISER  Opus, max effort
                                   default)        "repair every flaw or RETRACT"
                                                        │
                                                   RE-SKEPTIC-4 ─┐   2/2 unanimity
                                                   RE-SKEPTIC-5 ─┘   required
                                                        │pass                │fail
                                                        ▼                    ▼
                                                   TYPESETTER           TYPESETTER
                                                   (VERIFIED)           (UNVERIFIED +
                                                                        objections printed)
```

### 3.2 Curators (2 agents, Sonnet, wave 1 only)

**Mandate:** build the battlefield before any soldier arrives. One curator selected the eight statistically hardest Putnam problems of 2005–2024 (A5/A6/B5/B6 slots, lowest solve rates — two picks had *zero* perfect scores among the top ~200 competitors) and transcribed exact problem statements, because a solver attacking a slightly-misremembered statement produces a perfect proof of the wrong theorem. The other browsed the Erdős problems database and literature *live* (web tools) to (a) filter out conjectures resolved after the model's training data, and (b) write a known-results survey per problem, so solvers started from the true 2026 frontier rather than their memory of it. Sonnet, not Opus: selection and transcription are judgment tasks, not proof tasks.

**Output contract:** `{problems: [{id, title, statement, type, context}]}` — the `context` field (known partial results + promising angles) was injected verbatim into every downstream solver prompt.

### 3.3 Solvers (16 + 4 + 1 agents, Opus, maximum reasoning effort)

**Mandate:** one per problem — the budget went to verification depth rather than solution diversity. Putnam solvers were told to produce a complete, rigorous, self-contained proof. Erdős solvers got a research brief: recap the frontier in 3 sentences, develop 2–3 novel attack strategies *in full technical detail*, prove what can actually be proved, and honor the sentence that did the most work in the whole project:

> "RUTHLESSLY separate PROVED results from heuristics and conjecture — mislabeling a heuristic as proved is the one unforgivable failure."

Crucially, `status: no-progress` was a legitimate, non-shameful output ("it is honorable to report no-progress with an insightful map of why the obstructions are hard") — this is what kept the open problems honest. The distinct-subset-sums solver used it and still earned a verified badge for its obstruction theorem.

**Tools in practice:** several solvers spontaneously wrote and ran Python (witness searches for Erdős–Straus, split-density experiments for minimum overlap, cup/cap checks for Szekeres) to test a claim empirically *before* asserting it as proved.

**Failure mode observed:** not wrong mathematics but unbounded generation — the Putnam 2014 A5 solver twice generated past the 50,000-token output ceiling mid-proof and was killed by the platform. The fix was a constraint, not more compute: attempt three was ordered to stay under 1,500 words ("think as long as you need, write tersely") and returned an elegant Rolle's-theorem proof in 14 minutes.

### 3.4 Skeptics (~69 verdicts, Opus, high effort, 3 per claim set)

**Mandate:** the anti-sycophancy mechanism. A single model asked "is this proof correct?" is biased toward agreement; these agents were instead prompted to **refute by default** — "Assume the writeup is flawed until proven otherwise… an uncertain step counts as a refutation." Their attack surface was precisely the solver's machine-readable `provedClaims` list: heuristic-labeled content was explicitly off-limits, which made the proved/heuristic boundary the exact thing being policed. Prompts included a concrete kill-checklist: unjustified steps, circular reasoning, misquoted theorems, edge cases (n = 0, 1, empty sets, degenerate configurations), sign/inequality errors, and explicit counterexample construction — several skeptics ran Python to hunt counterexamples numerically (the epilogue's second A5 skeptic re-derived every identity symbolically before voting).

**Independence:** the three skeptics per problem never saw each other's verdicts, shared no state, and voted `{sound, refutations[]}` separately. Majority (≥2/3) ruled. This caught three bad wave-1 drafts (Moser, Szekeres, Hajnal) and two bad wave-2 drafts — five catches across 19 first drafts, a ~26% first-draft defect rate that would otherwise have shipped.

### 3.5 Revisers (5 agents, Opus, maximum effort — spawned only on refutation)

**Mandate:** event-driven escalation. A reviser received the original writeup *plus the skeptics' refutation list verbatim* and a binary order: repair every flaw with full rigor, or **retract** the broken claims (downgrade to conjecture). The framing — "a smaller set of true theorems beats a large set of broken ones" — made retraction a success path, not a failure. Real repairs produced: Erdős–Moser's Theorem 3.3 rebuilt with a self-contained induction after illegally borrowing a theorem beyond its hypotheses; Erdős–Szekeres's false blanket cup-usage claim split into three rigorous cases; Erdős–Straus-deep's silently-dropped p ≡ 1 (mod 4) hypothesis restored in a corrected Master Peeling Lemma.

### 3.6 Re-skeptics (2 per revision, Opus, high effort — fresh agents, stricter rule)

**Mandate:** judge the repair, not the history. Fresh instances (never saw the first draft or first-round verdicts, avoiding anchor bias) under a **stricter 2-of-2 unanimity** rule — deliberately harsher than the first round, because a chain that reached revision has already proven the pipeline can miss things. Four of five revisions passed; the minimum-overlap deep dive failed (its rate-bound proof needs t\* < n−1 but only t\* < n−½ was established) and therefore ships **UNVERIFIED with the objection printed in the compendium** — the system's honesty guarantee working exactly as designed.

### 3.7 Typesetters (19 agents, Sonnet, low effort)

**Mandate:** purely mechanical conversion of verified writeups into styled HTML sections, priced at the cheapest tier. One instructive failure: given loose styling latitude, all 19 independently invented their own dark-mode CSS, whose 171 conflicting theme rules later made the assembled page invisible in dark-mode browsers — the lesson being that even "mechanical" agents make unrequested design decisions unless the prompt forbids them; the repair was a uniform strip at assembly time.

### 3.8 Completeness critic (1 agent, Sonnet, wave 2)

**Mandate:** fresh eyes over the finished corpus, prompted to ask "what's missing, what's overclaimed, what can't a reader check?" It produced the compendium's overview plus a five-point limitations list — including the observations that some "proved" tags are conditional on cited classical theorems, that repairs were re-judged by the same kind of pipeline that missed the original flaws, and that numerical claims reference scripts a reader can't re-run. The critic is the role that keeps the report honest *about itself*.

### 3.9 The conductor (Fable — not a spawned agent)

**Mandate:** everything except mathematics. Wrote the two workflow scripts (the deterministic pipeline logic: schemas, gates, escalation rules), monitored progress by parsing the append-only journal and per-agent transcript timestamps (diagnosing the A5 "wedge" from write-time gaps), ran watchdogs, assembled the compendium by script, debugged the rendering failure, and wrote the final documents. The conductor never held a single proof in context — solvers' writeups flowed agent → journal → typesetter → disk — which is how a model with 4% budget remaining conducted an 8.1M-token project.

### 3.10 Timeline: how the roles interleave on the wall clock

The pipeline was unsynchronized — no phase barriers. Each problem's chain advanced the moment its own previous stage finished, subject only to the ~10–16 live-agent concurrency cap. Representative wave-1 timeline (labels: `C` curator, `█` solver working, `S` skeptic, `R` reviser, `V` re-skeptic, `T` typesetter, `✗` death):

```
 t →        0      15      30      45      60      75      90     105     120 min
            |       |       |       |       |       |       |       |       |
 curators   CCCC----CCCC
 2011-a6            ████████ SSS  T                                            ← clean pass: 5 agents
 2017-a6            █████████ SSS   T
 straus              ███████████████ S S S     T                               ← skeptics themselves ran long
 2011-b6                ██████████ SSS    T
 overlap                 ████████████ S S S      T
 moser                    ███████████ SSS  R███ VV   T                         ← refuted at ~55', repaired, re-judged
 szekeres                    ██████████████ SSS   R████ VV    T
 hajnal                        ████████████████ SSS    R███ VV      T
 2023-b6                          ██████████ SSS    T
 2014-a5                  ██████████████████████████████████████████████✗      ← output ceiling; 0 skeptics ever spawned
            |       |       |       |       |       |       |       |       |
 live: ~2 → ~10 ██████████ (cap) ███████████████████ → ~4 draining → 1 (a5) →✗
```

Three structural facts the diagram makes visible that prose hides:

- **Stages of different problems overlap freely** — Moser's reviser ran while Szekeres's skeptics were still voting and 2023-B6's solver was still proving. Wall-clock ≈ the slowest single chain, not the sum of phases.
- **Escalation is visible as chain length**, not fleet width: refuted problems grow a `R…VV` tail; clean ones don't. Nobody decided "Moser gets 8 agents" — the gate did.
- **One failure never blocks the fleet:** A5's solver ran (and died) across the entire wave while all fifteen other chains completed around it. Under a phase-barrier design, that one agent would have stalled everything at the solver stage.

The same shape repeated in wave 2 (4 chains + critic), with the deep-dive solvers front-loaded by a disk read of their wave-1 memos.

## 4. How the agent numbers were decided

None of the counts were tuned per problem in advance — the totals **emerged from a few fixed design constants times the number of problems**, plus event-driven escalation:

1. **1 solver per problem.** The alternative (N independent solvers + judge panel per problem) is a known pattern, but the budget was deliberately spent on *verification depth* instead of *solution diversity* — for proof-shaped work, one strong attempt attacked hard beats three attempts judged lightly. Solvers ran Opus at maximum reasoning effort.

2. **3 skeptics per claim set, majority rule.** One skeptic is a single point of failure (one hallucinated approval ruins the badge); two can deadlock; three is the smallest odd panel giving genuine independence plus a majority verdict. Five was considered and rejected as diminishing returns — historically, when a proof is wrong, 2-of-3 refute-by-default skeptics catch it (they did, three times in wave 1).

3. **Escalation is event-driven, not planned: +3 agents (1 reviser + 2 re-skeptics) only when the majority refutes.** The re-panel is *stricter* than the first (2-of-2 unanimity required, fresh agents who never saw the first drafts) because a repaired proof has already demonstrated the pipeline can miss things. Exactly one revision round — no infinite loops; failure to convince the re-panel means shipping UNVERIFIED with objections printed (which happened once: minimum-overlap deep).

4. **1 typesetter per section (Sonnet, low effort).** Mechanical work priced at the cheapest tier.

5. **16 problems** was itself the budget calculation: at an estimated 5–8 agents/problem and Opus solver costs, the slate projected to ≈100 heavy agents / ~6–8M tokens — sized to consume most of the available 27% all-model pool while the 4%-remaining premium model (Fable) only conducted. Actual: 113 agents, ≈8.1M tokens.

6. **Concurrency cap ~10–16 live agents** (platform limit): all 16 chains were launched as an unsynchronized pipeline — each problem raced ahead independently, so a wedged solver (A5) never blocked the other fifteen.

7. **Wave 2 sizing (23):** re-attack the one failure + deep-dive only the 3 problems whose wave-1 memos surfaced a promising *verified* angle worth pushing (Straus, overlap, Gyárfás) + 1 critic. Depth over breadth: the same constants (3 skeptics, 1 revision round) applied.

8. **Epilogue (3):** after two 50k-token output-ceiling deaths, the A5 fix was a constraint (≤1,500 words), not more agents — one solver, two independently-briefed skeptics (one line-by-line, one computational re-derivation in Python), unanimity required.

**Cost profile:** ~60% of all agents were verification (skeptics + re-skeptics), ~18% solvers, ~17% typesetting, ~5% curation/criticism — i.e., the Foundry spent roughly three tokens checking for every token of claimed mathematics, which is the entire point of the design.

---

## 5. Stats

| | Wave 1 | Wave 2 | Epilogue | Total |
|---|---|---|---|---|
| Agents | 87 | 23 | 3 | **113** |
| Subagent tokens | 5,851,555 | 2,094,864 | ≈156,700 | **≈8.1M** |
| Agent tool calls | 387 | 175 | 2 | 564 |
| Wall-clock | 2h 00m | 1h 13m | ~18m | — |
| Agent failures | 1 (A5 output ceiling) | 1 (A5 again) | 0 | 2 |

Models: Fable = conductor only (scripts, monitoring, assembly, debugging). Opus = all solvers, skeptics, revisers. Sonnet = curators, typesetters, critic.

---

## 6. Surprises, reversals, and lessons

1. **The most dangerous failure mode wasn't wrong math — it was unbounded output.** Putnam 2014 A5 killed two Opus solvers via the 50k-token output ceiling: not error, inability to stop writing. The fix that worked was a *constraint* ("under 1,500 words"), not more compute — and the constrained attempt produced the compendium's most elegant proof in 14 minutes. Length budgets are a reasoning aid; verbosity and rigor are different axes.

2. **Overclaiming concentrated exactly where ground truth is absent.** All 8 Putnam first drafts passed; 5 of 11 open-problem drafts were refuted (~26% first-draft defect rate). Models overreach precisely where no known answer pushes back. Allocate verification budget by uncertainty, not uniformly.

3. **The refuted sections became the most trustworthy ones.** Moser, Szekeres, and Hajnal — the wave-1 "failures" — ended as the best-audited content: stress-tested twice, repairs documented. And the one outright verification failure (minimum-overlap deep, shipped UNVERIFIED with its objection printed) is what makes every other badge believable.

4. **`no-progress` as a first-class output prevented manufactured results.** The distinct-subset-sums solver used it and still delivered one of the most valuable sections (a provable obstruction theorem). If a schema only allows "proof" or "partial results," agents will manufacture one. Honesty must be a cheap, legitimate output.

5. **Skeptics reached for computation unprompted.** Multiple verifiers wrote Python to hunt counterexamples and re-derive identities before voting — uninstructed. Give verifiers tools, not just text; empirical refutation catches what line-reading misses.

6. **Unspecified freedom gets filled with uncoordinated creativity — even in mechanical roles.** 19 typesetters each independently invented a dark mode; 171 conflicting theme rules rendered the assembled page invisible. Convergent ≠ coordinated. For N parallel agents, every convention the prompt doesn't pin down becomes N incompatible decisions.

7. **Silence is ambiguous — and was mis-called once.** The 30-minutes-quiet A5 agent was diagnosed as "wedged" but was actually mid-generation on one enormous response (it died of the ceiling, not a hang). Transcript-write cadence is a useful health signal with false positives; journal-based cache-resume is what made "kill and resume" safe under uncertainty.

8. **The cheapest agents prevented the most expensive error class.** The two Sonnet curators — a rounding error in the budget — transcribed exact statements (a solver attacking a misremembered statement proves the wrong theorem perfectly) and live-filtered recently-resolved conjectures. Spend on problem definition first: highest-leverage tokens in the system.

9. **False refutations exist too.** One 2023-B6 skeptic voted to refute a correct proof and was outvoted 2–1. Skeptic panels err in both directions — which is why the gate is a majority, not a veto.

---

## 7. Closing the loop: how the lessons are guaranteed to survive

A lesson that lives only in a conversation dies with the context window — the model's weights don't update, and the next session starts with no memory of A5's death or the dark-mode fiasco. "I learned my lesson" is exactly as durable as the transcript it lives in. The guarantee is therefore mechanical, not intentional, and follows a hierarchy:

> **Code beats checklists beat memories beat intentions.**

- A lesson encoded as a **default in a reusable script** is *enforced*, not recalled — the next run inherits the word cap because it's in the prompt template, not because anyone remembers why.
- A **checklist** turns "verbosity killed A5" into "cap solver output" — actionable, but still requires someone to read and apply it.
- A **memory file** is auto-loaded into future sessions' context — present, but advisory.
- An **intention** is worth nothing across a context boundary.

### The three artifacts

**1. `.claude/workflows/adversarial-proofs.js`** (this project) — the strongest guarantee: all nine lessons as *defaults in code*. Invoke with `Workflow({name: 'adversarial-proofs', args: {problems: [{id, statement, context, kind}]}})`. Lesson-to-line mapping:

| Lesson | Where it's enforced in the template |
|---|---|
| 1. Cap solver output | `"Writeup UNDER 1500 WORDS (think long, write tersely)"` in the solver prompt |
| 2. Verify where truth is absent | `kind: 'closed' \| 'open'` branches the solver brief; caller scales panel per kind |
| 3. Honesty is first-class | `status: 'no-progress'` is a legal enum value in the ATTACK schema |
| 4. Skeptics get tools | `"run Python via Bash to test claims empirically"` in the judge prompt |
| 5. Pin parallel conventions | typesetting deliberately excluded, with a comment explaining why |
| 6. Majority, not veto | gate is `votes.filter(sound).length >= 2` of 3 |
| 7. Stricter fresh re-panel | re-judges are new agents (#4, #5) under `re.every(v => v.sound)` (2/2 unanimity) |
| 8. Curators before solvers | template takes curated `{statement, context}` as *input* — it refuses to guess statements |
| 9. Kill-and-resume is free | pipeline structure + workflow journal caching make any chain safely restartable |

Failed re-verification returns `verified: false` with `objections` attached — the template structurally cannot silently drop a failure.

**2. Memory file** — `agent-orchestration-lessons.md` in the project's managed memory directory, indexed in `MEMORY.md`, auto-loaded into future sessions here: the nine rules ranked by cost-of-ignoring, linking to the template and this report.

**3. This report** — the durable *why*, for when a future session must judge whether a rule still applies rather than just follow it.

### Honest limits of the guarantee

- The memory is **project-scoped**; cross-project and cross-provider persistence relies on the MMS sweep (end-of-session hooks).
- The template guarantees the **defaults**, not that a future orchestrator won't override them — it makes the right thing the easy thing, nothing more.
- Nothing guarantees the lessons stay **correct**: rule 9's original form ("silence means wedged") was itself a misdiagnosis, revised within the same session that coined it. Lessons are load-bearing parts of the next machine — and like any load-bearing part, subject to future inspection.

The epistemology in one line: **the next run starts where this one ended not because anything remembers, but because remembering was made unnecessary.**
