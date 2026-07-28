# New problems in Wave 3 — what broke, what I planned, what actually happened

Companion to `DEVELOPMENT-JOURNEY.md`. Each entry covers something that had not
come up in earlier waves of this project: where the difficulty actually sat, the
plan going in, what was really done, and — where it isn't fixed — what the
remaining gap is and how the attempt narrowed it.

Nothing here is reconstructed from memory. Every claim points at a file, a
workflow journal, or the published page.

---

## 1. The workflow received its arguments as a *string*, and died silently

**Where the difficulty is.** A workflow script gets its inputs through a global
called `args`. The natural assumption is that whatever JSON object you pass in
arrives as an object. Sometimes it arrives as a JSON-encoded **string** instead.
The failure is nasty because nothing errors: `A.ids` is `undefined`, so
`JSON.stringify(A.ids)` renders the literal text `undefined` into the loader
agent's prompt, the loader dutifully returns an empty list, and the fan-out loop
has nothing to iterate over. The run "succeeds" in seconds having done nothing.

**Plan going in.** There wasn't one — this was not a known failure mode. The plan
was simply to launch the first batch.

**What actually happened.** Two launches, 8 seconds apart, are on disk:
`wf_c429e044-8c3` at 08:47:31 and `wf_828b499d-570` at 08:47:39. Both journals are
274 bytes and contain exactly one agent whose result is `{"problems": []}`. Both
share the same cache key (`v2:788617ab…`) — proof that both received the identical
degenerate prompt. Roughly 80k tokens went into those two no-op launches before
the cause was found.

**How it was solved.** Two lines at the top of the script body, now line 55–56 of
`.claude/workflows/adversarial-proofs-v2.js`:

```js
const A = typeof args === 'string' ? JSON.parse(args) : args
if (!A || !A.slatePath || !A.tier || !Array.isArray(A.ids)) throw new Error('bad args: need {slatePath, tier, ids[]}')
```

The parse handles the string case; the explicit `throw` is the more important
half. It converts a silent empty success into a loud failure in the first
agent-less second. The same two lines open both typeset scripts.

**Status: solved.** The first real batch launched 82 seconds after the second dead
one (`wf_846d96ec-112` at 08:49:01) and ran clean. The lesson is saved as a memory
file, `workflow-args-json-string.md`, so the next script starts with the guard
rather than earning it again.

---

## 2. A *billing* limit killed agents mid-run — a new class of death

**Where the difficulty is.** Earlier waves lost agents to things inside the work:
an output-token ceiling, a wedged generation. Wave 3 hit something outside the
work entirely — `You've hit your monthly spend limit · raise it at
claude.ai/settings/usage`. It arrives with no warning, it does not correlate with
what any particular agent was doing, and it is not fixable by prompting, retrying,
or making the task smaller. It is also *sticky*: once you are over, every
subsequent Opus call fails the same way.

**Plan going in.** None. The wave was budgeted in agents, not dollars.

**What actually happened.** The message appears in **12** agent transcript files
across three of the five attack runs: 5 in `wf_a6570b13-732` (erdos-A), 4 in
`wf_3bdb004f-7bd` (hunts), 3 in `wf_a54aa5a2-000` (erdos-B). The two Putnam
batches had already finished and were untouched. It shows up in two different
shapes: as the agent's own API call failing, and as a `tool_result` error inside
an agent that was itself trying to spawn work.

The concrete casualties: 4 hunt solvers that never ran at all (Ramsey R(3,10)
40-vertex graph, Costas array order 32, cap sets in dimensions 7–8, kissing
numbers in dimensions 10–14), re-panels for erdos-018 and erdos-028, revisions for
erdos-020, erdos-052, erdos-077, erdos-571, and judges for erdos-151.

**How it was handled.** Not by fixing it — it isn't fixable from inside the
session. By making it *cheap to recover from*:

1. Harvest what completed to `wave3-results/*.json` immediately, so finished work
   is on disk rather than living in a workflow's return value.
2. Record, per run ID, exactly which agents died and what re-running them would
   produce (`wave3-batches.md`).
3. Publish the 30 completed sections rather than blocking on the incomplete ones.

**Status: worked around, not solved.** The gap: 4 of 6 hunts were never attempted,
and those are the highest-upside items in the whole slate — a found certificate in
any of them is a genuine record. Two Erdős problems ship UNVERIFIED purely because
their *judges* died, not because anyone found a flaw.

**How the attempt gets us closer.** Because every batch ran as a journaled
workflow, resuming is nearly free: unchanged agents replay from cache, only the
dead ones re-run. The exact resume commands — script path, `resumeFromRunId`, and
args — are written down in `wave3-batches.md` for all three affected runs. So the
residual work is not "redo the wave", it is "raise the limit and re-run about nine
agents". That is the difference between a setback and a loss.

---

## 3. A session restart in the middle of a 14-hour run

**Where the difficulty is.** Two attack batches ran far longer than a session
comfortably lives: putnam-B from 09:10 to 23:49, erdos-A from 13:52 to 01:19 the
next morning. A restart kills the running processes. If the workflow's state lived
only in memory, that is 14 hours gone.

**Plan going in.** Rely on the journal cache — this was the one interruption mode
anticipated, from wave 1's lesson that "kill and resume is free".

**What actually happened.** The session did restart (`wave3-batches.md` records
"after restart 14:0x", with putnam-B resumed as task `wddxp2qhm` and erdos-A as
`w7e0srsv8`, both keeping their original run IDs). Both runs completed and both
produced 8/8 verified Putnam proofs and full Erdős results respectively.

**The unexpected cost.** Resumption is free in *tokens* for work already done, but
it is not free in *process count*. putnam-B has **107** agent processes on disk for
8 problems, where the script's nominal maximum is 57 (1 loader + 8 solvers + 24
first-panel skeptics + 8 revisions + 16 re-panel skeptics). Classifying those 107
by the opening text of their prompts gives 14 solver-shaped and 92 skeptic-shaped
agents. Skeptic re-spawns account for essentially all of the surplus: a retried or
resumed agent gets a fresh process id, so the file count measures *attempts*, not
*distinct work*. The journal's deduplicated key count for that run is 67 started /
63 completed.

**Status: solved, with a caveat to carry forward.** Resume worked exactly as
designed. But agent-file counts overstate real work by roughly 2× on interrupted
runs, which matters if you are trying to measure cost or progress by counting
files. Count unique journal keys, not files.

---

## 4. How do you tell a real construction from a plausible story? (the hunt track)

**Where the difficulty is.** For a Putnam problem there is ground truth: the panel
can check a proof line by line and there is a known answer pushing back. For
"find a Hadamard matrix of order 668", the failure mode is different and worse — a
model can produce a fluent, confident, *entirely fictional* record. Reading the
prose more carefully does not catch this, because the prose is not where the lie
lives.

**Plan going in.** Make the deliverable mechanical rather than rhetorical. A new
problem `kind: 'hunt'` in the schema, with two extra required fields when
anything is claimed: `certificate` (the explicit object as plain data) and
`verifierCode` (a standalone stdlib+sympy Python script that takes no input,
checks the certificate from first principles, and prints exactly `VERDICT: PASS`
or `VERDICT: FAIL`). The solver must actually run it and see PASS. Skeptics must
run it too — *and* write their own independent checker, because the delivered
verifier might faithfully verify the wrong property.

**What actually happened.** The design held, and it caught something. On hunt-1 a
skeptic ran the delivered `verify.py` and found that the writeup's control claim
("the argument run at m = 63 admits 8 level-3 vectors") contradicted the
submission's own code, which computes **4** — and then re-derived the four vectors
independently: [((−5,3,3),16), ((1,−3,3),7), ((1,3,−3),7), ((7,−3,−3),25)]. A
text-only reviewer would have had no reason to doubt "8". Both numbers are on the
live page: the claim in the writeup, the refutation in the objections block below
it.

The same discipline also produced the wave's one new result. hunt-1 found no
Hadamard matrix and no Legendre pair, but delivered a machine-checked exclusion of
two open subgroup cases from arXiv:2607.20765 — with the paper's entire Table A1
reproduced inside the verifier so the case numbering provably matches, 5,663
checks running in about 16 seconds on the standard library, printing PASS. hunt-3
(covering system with minimum modulus ≥ 43) likewise found no record but repaired
two mis-transcribed decimals caught by skeptics — its verifier now asserts
Σ 1/j from 43 to 115 = 0.99974651155… digit-for-digit — and hardened a minimality
proof by adding a "tripwire" exception that fires if a lookup table is exhausted.
The tripwire is not decorative: it fired during development at a cap of 10¹², which
is how the table was sized.

**Status: the mechanism is solved; the objective is not.** Zero of six hunts
produced the requested record object. Two were attempted, four never ran (§2).

**How the attempts get us closer.** In hunt-1, the open case list for the fixed
common multiplier problem genuinely shrank from nine cases to seven, and the two
that closed were the two with the fewest multiplication orbits — the natural next
targets for anyone searching. In hunt-3 the frontier (Owens' minimum modulus 42)
still stands, but the obstruction is now mapped with a reproducible, byte-identical
verifier rather than an argument. Negative results with runnable evidence are
worth more than optimistic ones without.

---

## 5. "Verified" is one bit, and one bit is not enough

**Where the difficulty is.** The workflow returns a single boolean per problem. In
waves 1–2 that was fine, because every problem asked for a proof and the panel was
judging that proof. Wave 3 broke the assumption in two directions at once.

**Direction one — the hunt mismatch.** hunt-1 is badged **UNVERIFIED** on the live
site. The panel was right to say so: the section does not contain a Hadamard
matrix of order 668, which is what was asked for. But the same section contains a
new theorem that a skeptic independently reproduced — one skeptic's own objection
says it verified the paper exists, confirmed its open list is exactly
{0,1,2,3,4,5,7,9,10}, and reproduced Theorem N three independent ways, "including
a route that needs no Loeschian argument at all". So a verified result sits inside
an unverified section, and the badge points at the wrong thing.

**Direction two — the silent gap.** Two Erdős problems, erdos-018 and erdos-028,
ship UNVERIFIED with **zero** objections attached. That is not the honest failure
the design intends; it is the *absence of a judgement*, because their re-panel
agents were killed by the spend limit. In the shipped JSON, "we found flaws and
here they are" and "nobody got to look" are the same record: `verified: false`,
`objections: []`. Checked across all 30 records, 19 have zero objections — 17 of
those are genuine clean passes (16 Putnam + erdos-014), and 2 are this gap.

**Plan going in.** None — neither case was anticipated. The v2 schema inherited
v1's boolean.

**What was actually done.** A workaround at publication time rather than a fix in
the model. hunt sections state in their opening lines exactly what was and was not
found ("No Hadamard matrix of order 668 and no Legendre pair of length 333. What I
do have is…"), so a reader is not misled by the badge. And `wave3-batches.md`
records which unverified sections are unverified *because judges died*, so the
distinction survives even though the data model loses it.

**Status: unsolved.** The gap is a data-model one: verification is tracked per
*section* when the thing being verified is a *claim*. The workflow already collects
`provedClaims` as a separate list — the piece that is missing is carrying a verdict
per claim rather than per problem, plus a third state distinguishing "refuted" from
"never judged".

**How the attempt gets us closer.** The raw material for that fix already exists in
the shipped data: `provedClaims` is a structured list, objections are structured as
`{claim, flaw}` pairs, and the objection text already quotes the specific claim it
attacks. Joining objections to claims is a schema change, not new machinery. And
the failure has been made visible — 115 objections across 30 sections, with the
two silent gaps identified by name — which is what makes the change worth making.

---

## 6. Converting math-flavoured Markdown to HTML mangles the math

**Where the difficulty is.** Solvers write Markdown with mathematical notation
embedded in it. The site forbids MathJax and LaTeX — everything is hand-set
Unicode and HTML entities (rule 2 of `typeset-conventions.md`). Converting one to
the other with pattern rules looks trivial and is not. Two specific traps:

- **Over-eager symbol substitution.** A rule that turns `R` into `ℝ` and `N` into
  `ℕ` also hits the plain letters in labels and names. The intermediate file
  `wave3-results/converted.txt` contains `**ℝ1.**`, `**ℝ2.**` for what should be
  refutation labels R1, R2 — and, worse, `Erdős–ℝényi` for Erdős–Rényi.
- **Greedy subscripts.** `ε_kλ_k` became `ε<sub>kλ_k</sub>` — one subscript
  swallowing the next variable — and `N_kε_k` became `N<sub>kε_k</sub>`. The
  rendered formula is then quietly wrong, not obviously broken.

**Plan going in.** Convert once with a script and move on.

**What actually happened.** Three passes, all three preserved on disk, which is
what makes the sequence legible:

- `converted.txt` — the naive pass, with `ℝ1`, `ℕ<sub>k`, `Erdős–ℝényi`.
- `converted2.txt` — symbol substitution restricted so that labels and proper
  names survive: `R1`, `Erdős–Rényi`, `N<sub>k</sub>`. Subscript runs still wrong.
- `converted3.txt` — explicit separators inserted so each subscript closes:
  `4ε<sub>k</sub>·λ<sub>k</sub>`, `Σ<sub>k</sub> N<sub>k</sub>·ε<sub>k</sub> = 1/100`.

**Status: solved for what shipped.** Re-checked against the committed
`proof-foundry/index.html`: zero occurrences of `ℝényi`, `ℝ1.`, or `ℕ<sub>k`, and
`Erdős–Rényi` appears correctly. None of the intermediate corruption reached the
site.

**The honest caveat.** This was fixed by inspection on the sections that were
looked at, not by a check that runs over every section. A rule like "no ℝ or ℕ
immediately followed by a lowercase letter" would catch this class automatically
and does not exist yet.

---

## 7. One record too big for one typesetter

**Where the difficulty is.** The typeset stage is one Sonnet agent per problem,
returning `{id, html}` in a single structured response. That works when a section
is 10–40 KB. hunt-1 is not: its record carries a 1,278-word writeup, 13+ proved
claims, 8 objections quoted verbatim, a certificate, and a full verifier program
that must appear in a `<pre>` block in its entirety. The finished section is
**63.5 KB** — about four and a half times the median Putnam section (~14 KB) and the
largest thing on the site.

**Plan going in.** Run the hunts through the same per-problem typesetter as
everything else.

**What actually happened.** The hunt sections were built in pieces and assembled
by hand, which the leftover files record precisely: `wave3-results/writeup.html`
(11.7 KB), `proved.html` (14.0 KB), `objections.html` (10.3 KB), `vcode.txt`
(6.0 KB, the verifier source), `cert_clean.txt` (1.1 KB, the certificate). Those
were composed into the final fragment, and only then did a two-agent typeset
workflow run (`wf_b05e4e53-dd8`, 04:08–04:10) — an hour after the main 28-problem
typeset batch had finished at 03:10. The gap between those two timestamps is the
hand-assembly.

**Status: solved for this wave, by hand.** Both hunt sections are on the site with
certificate and verifier intact.

**The remaining gap.** The fix was manual, so it did not generalise: the next
oversized record will hit the same wall. What the episode establishes is the right
shape for a fix — split a large record into typed parts (writeup / claims /
objections / certificate / verifier), typeset each independently, and concatenate.
That is exactly what was done by hand; it just isn't in a script.

---

## 8. Windows made two ordinary Python steps fail

**Where the difficulty is.** Both failures are environment-specific and both
produce error messages that point away from the real cause.

**(a) Backslash paths inside `python -c`.** A Windows path like
`C:\Users\simon\…` embedded in a `python -c` one-liner contains `\U`, which Python
reads as the start of a Unicode escape. The result is a `SyntaxError` about
escapes in a command that has no string literal problem — the path was just
data. `pk7.log` in this directory is a trace of the era when scripts were being
written out to files instead: it records the *next* failure over, a script file
that had already been cleaned up (`can't open file '…/pack2.py'`).

**(b) Console encoding.** Windows Python defaults its stdout to cp1252. Printing
any of this project's ordinary content — "Erdős", a Unicode minus sign `−`,
`ℝ`, `Σ` — throws `UnicodeEncodeError: 'charmap' codec can't encode character`.
The failure is at *print* time, so the data was read and processed correctly and
the traceback still points at the print statement.

**Plan going in.** For (a), a rule inherited from earlier work: put Python in a
script file rather than a `-c` one-liner. For (b), nothing — this was learned the
hard way.

**What actually happened.** Both rules are now written into `HANDOFF.md`, and both
were exercised while writing these documents: reading `hunts.json` and printing the
hunt-1 writeup threw the cp1252 error on the first attempt, at character `\u2212`
(the Unicode minus), and succeeded immediately with `PYTHONIOENCODING=utf-8` set.

**Status: solved, mechanically.** Two rules, both cheap: run Python from a script
file, and set `PYTHONIOENCODING=utf-8` before any run that might print
mathematics. Neither is clever; both are the kind of thing that costs twenty
minutes every time it is rediscovered, which is why they are written down.

---

## 9. The sanitation regex flagged a mathematician as a username

**Where the difficulty is.** Every push is gated on a scan for leaked local
identifiers: absolute paths, the machine username, API keys, session ids. The
username here is `simon`. One of the twelve Erdős problems is **erdos-571,
Rational Turán Exponents (Erdős–Simonovits)**. A case-insensitive search for
`simon` hits `Simonovits` — five times in the finished page.

If you take the hit at face value you either strip a mathematician's name out of a
mathematics site, or you start ignoring the sanitation warning. Both are bad, and
the second is the one that eventually leaks something real.

**Plan going in.** Grep for the username, treat any hit as a blocker.

**What actually happened.** The rule was refined rather than relaxed: the check
excludes `Simonovits` specifically, and the exclusion is written into `HANDOFF.md`
with the reason ("Simonovits is a mathematician, not a username — the regex must
exclude it") so a future session does not re-widen it by accident.

**Status: solved.** Verified against the committed page: 5 matches for `simon`,
all `Simonovits`; 0 matches for `C:\Users`, `/Users/`, or `AppData`; 0 `<script`
tags.

**The general point.** A security check with a false positive gets disabled by the
next person in a hurry. Keeping it credible means writing the exception down *with
its justification*, not just adding a `-v` flag to the grep.

---

## 10. What does silence from a running agent mean?

**Where the difficulty is.** A background workflow that has printed nothing for 30
minutes is either wedged or thinking hard, and from outside they look identical.
Call it wedged and kill it, and you throw away real work. Call it healthy and wait,
and you burn hours on a dead run. Wave 1 got this wrong in the informative
direction: an agent diagnosed as wedged after 30 quiet minutes was actually
mid-generation on one enormous response, and died of an output ceiling rather than
a hang.

**Plan going in.** Monitor by counting `"type":"started"` and `"type":"result"`
lines in each run's `journal.jsonl` and tracking the newest file's age.

**What actually happened.** Counting alone turned out to be a bad signal — a run
with 8 problems in flight can sit at the same counts for a long time while every
agent is legitimately working. The rule that ended up being used, recorded in
`HANDOFF.md`, is: **intervene at about 30 minutes of journal silence, not on flat
counts** — and intervene by stopping and resuming from the run ID, never by
starting over.

**Status: partially solved.** The intervention is safe because resume is cheap, so
a wrong call costs a replay rather than the run. But the underlying ambiguity is
untouched: there is still no way from outside to distinguish a thinking agent from
a stuck one. The threshold is a heuristic with a known false-positive history, and
this document is the place that says so, so that the next session treats it as a
rule of thumb rather than a measurement.
