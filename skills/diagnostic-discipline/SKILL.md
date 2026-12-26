---
name: diagnostic-discipline
description: Structure an inquiry so its result is trustworthy and informative — decide what kind of problem you actually have, design tests/experiments/ablations that pin cause to a single mechanism, and allocate verification effort by the cost of being wrong. Use when choosing which experiment or ablation to run, when asking "how much should I test/prove/verify this," when a result is ambiguous about *what* caused it, when separating "figure out what's true" from "decide what to build," or when reviewing a paper, proof, or design for whether its evidence actually supports its claim. Trigger for research methodology and review as much as for code — anytime someone is deciding how much certainty to buy or how to make a result attributable, even if they don't say "experiment design." Do NOT use for chasing a specific live bug from a stack trace (that is a focused debugging loop) or for the commit decision on a hard-to-undo action (use `decision-under-irreversibility`); this skill is about designing the inquiry and spending evidence well.
---

# Diagnostic Discipline

Two failures waste more effort than wrong answers: running the wrong *kind* of investigation, and running the right kind in a way whose result can't be attributed to anything. This skill installs three habits — route the problem, design for attributability, and allocate certainty by cost — that apply equally to debugging a system, designing an ablation, and refereeing a proof.

## Habit 1 — Route the problem before working it: diagnosis vs synthesis

Decide first which problem you have, because they have opposite disciplines and conflating them is the most common methodological error.

- **Diagnosis** — resolving uncertainty about a system that already exists ("why does this happen," "is this claim true," "which component is responsible"). The discipline is *hypothesis testing against the fewest uncertain assumptions* (Habits 2–3 below).
- **Synthesis** — building something where the uncertainty is about your own design choices ("what should we build," "which architecture," "how should this be structured"). The discipline is **not** hypothesis-minimization. It is the opposite: **make assumptions explicit rather than minimal, enumerate options, impose constraints deliberately, and attach revisit-triggers.**

In synthesis, do not strip assumptions to a minimum — that is a diagnostic move and it paralyzes design. Instead:
- State assumptions explicitly so they can be challenged, rather than hiding or minimizing them.
- Impose invariants on purpose (scope boundaries, safety checks, identifiability constraints). These are deliberately *more* than the nominal task requires, and that is correct — their job is to constrain the space and prevent failure modes, not to be falsified. (Example: forbidding mode embeddings from conditioning per-mode dynamics weights is not a minimal assumption; it is an imposed invariant that protects identifiability.)
- Attach a **revisit-trigger** to each provisional choice — the observable condition (a scale threshold, a new requirement, a measured regression) that should make you reopen the decision. A provisional choice without a revisit-trigger is just an unexamined permanent one. These triggers are your explicit go/no-go gates.
- **Locate the layer before you build.** A rule belongs where the fact it needs is authoritative; re-deriving an upstream fact downstream buys a second, weaker copy of it that drifts. And a change is priced by the interfaces it crosses, not by the size of the component it touches — a small boundary between two large systems is a small change. *(Receipt: a guard re-deriving upstream state geometrically drew reviewer pushback; a 69k-parameter boundary made an encoder swap a one-node job.)*

When a task blends both (debugging a system you're also redesigning), sequence them: finish the diagnosis and let it set the invariants *before* synthesis is allowed to touch them.

**Exception: fund the fix that works under every candidate cause.** When a forward change is expected to remove a performance gap whichever candidate cause is true, spend expensive capacity on that change (after its cheap falsifier, Habit 2); diagnosis that would not change the next build step runs only on cheap measurements of what already exists. Run failures still follow `operating-modes` #1. *(Receipt: a night of training capacity went to single-factor arms explaining a behavior gap, none of which closed it; the forward change closed it.)*

## Habit 2 — Design every test for attributability, not just information

A test that tells you a lot but can't say *what* caused the result is often worse than a narrower test that cleanly localizes blame. Prefer the experiment, ablation, or check whose outcome most sharply **partitions the hypothesis space per unit cost** — not the one that merely yields the most data.

This is the operational form of the Duhem–Quine problem: any result lands on a *bundle* of the hypothesis plus every auxiliary assumption needed to derive the prediction. When the result is surprising you cannot tell which member of the bundle failed. So:

- **Minimize the *uncertain auxiliary* assumptions a test depends on** — not all assumptions (imposed invariants are exempt; see Habit 1), and not for elegance, but so a failure attributes to the hypothesis rather than the scaffolding.
- **Run the cheap falsifier first.** Before investing in an expensive or hard-to-reverse confirmation (a full proof, a long training run, a costly experiment), run the cheapest check that could *kill* the claim. A numerical spot-check on a generic case that disproves an invariance claim is worth more, sooner, than a careful derivation that assumes it. Order checks by their power to falsify per unit cost. This governs building as much as testing: before writing a tool that assumes access, spend one call proving that access exists where the tool will run.
- **Two settings of a lever that read the same close the lever, not the question.** A
  null response across a lever's range means it is disconnected from the outcome; stop
  turning it and look for the connected one. *(Receipt: braking bounds of -8 and -12 read
  the same; the decoder seed, not the bound, was the lever.)*
- **Find a recurring failure's trigger by its tightest band.** With no in-code cause,
  tabulate every candidate clock at each failure (wall time, age, steps, requests, bytes
  served, load). The trigger is the one whose values collapse into the narrowest band,
  with no failures below it. A cohort started together crosses that band together, so its
  failures cluster in time and attach to whatever changed that hour. *(Receipt: simulator
  errors blamed on a scheduler change all fell at 346-382 GB served since restart, a 2.6%
  spread against 18-36% in age, none in 241 h below the band.)*
- **For ablations and A/Bs:** change one mechanism at a time, or use a design that makes effects separable, so a measured difference attributes to a single cause. An ablation that moves three things at once produces information you cannot assign. A mechanism includes every input defined in terms of it (its time base, frame or units); swap them together.
- **To move a working system onto a new base, reproduce first, then prune.** Read the record
  of past arms first: start from the smallest variant already shown to tie, and do not re-test
  rows earlier arms settled. A row holds on the base it was settled on: a decision that
  changes the base, recipe or reference lists every settled setting as kept, dropped or
  to re-test, and none is carried over or restored unnamed. *(Receipt: four settings
  from one recipe, restored untested on another, lost 8 of 45 test cases.)* Port
  everything it had and show one run that ties; then remove one
  piece per run (same seed) and drop a piece only when its removal ties within read noise; run
  the removals on the original base when it is cheaper, so only pieces that matter get ported.
  Adding pieces one at a time to the bare base misses interactions and invites redesigning what
  worked. Then confirm the final set in one run with every dropped piece removed together: single
  removals can each be neutral and still fail together; if it fails, add the removed groups back into
  the final set one at a time to find the one that carries the result. *(Receipts: the stock base scored 54/87 against 82/87 and lost a whole scenario
  family; four removal runs were first briefed against the shipped model, until the owner
  pointed out an earlier minimal line had already dropped three loss terms and tied it.)*
- **A fixture you authored tests the code against your model, not against the world.**
  Synthetic inputs are built from the same understanding as the code they exercise, so
  they cannot reveal that the understanding is wrong: construct a trace to overshoot 2x
  and assert 2.0, and the pair stays self-consistent while the real extraction is off by
  60x. They are the right tool for plumbing — missing inputs, degradation paths, shapes,
  absence handling — and no evidence at all about a measurement's semantics. Before a
  measurement decides anything, run it once on recorded input and reconcile against
  whatever previously measured that quantity; where nothing did, bound the result
  physically. Then keep the real-data case as a regression test. "The suite is green" is a
  statement about the fixtures. Likewise a fixture cannot show that an optimization (cache, skip, fast path) works: count its hits once on the real inputs it targets before calling it done. *(Receipt: a check cache passed its fixture and missed on every real input, whose shape its guard refused; once fixed it hit 7 of 7 and cut an 85-minute pass to 4.)*
- **Decompose aggregates before comparing or optimizing them.** An aggregate metric (a benchmark average, a headline rate) is a bundle of members; never quote it head-to-head or aim a fix at it without breaking it down by category/member first. Check for degenerate members that move all systems equally (they deflate every comparison without ranking anything) and for effects concentrated in a subset (the fix then targets that subset, not the aggregate). And when a training-side target is set, state the specific downstream observables it should move — that is what makes the later result attributable. The same holds for a **constraint set**: only some constraints are active, so measure which budgets are actually consumed before loosening "the envelope" — a set spending 97% of one budget and 50% of another is limited by the first, and raising the second is a no-op. Count **upstream supply** too: a filter returns only what entered it, so a rare case's base rate caps any threshold change, and a ceiling nothing reaches means synthesising rather than mining. A perturbation that leaves the training distribution establishes robustness to that departure, not the mechanism; ground the mechanism in-distribution and label which claim each number supports. A gate on a pooled share also runs per member, since a defect confined to one member passes by dilution. When a rule that derives data changes (a labeler, a filter, a scorer), diff old output against new on every unit, the units it must not change included. *(Receipts: a data check refused two groups alone but passed all groups pooled, 2.8 against an 8 percent limit; a relabel aimed at stop labels passed its gates while an old-against-new diff showed one member's go labels turned into a crawl.)*
- **Verdicts come from the whole table.** Before calling a question settled or a system better, put every
  relevant result side by side (each run, each condition, each measure, and the same-config rerun as noise floor),
  each row under one protocol (`pin-and-trace`), and say which way each points; a new result updates the table, it
  does not replace it. When one objective proves misleading, do not swap in another single one (GTD, 'A gate is not
  a decision'): read all measures together, and disqualify a candidate only for a failure the table shows, not one
  predicted. *(Receipts: an effect asserted, reversed and re-asserted four times
  from the newest single result sat within noise when tabled; a model that doubled its predecessor's simulated pass
  count was worse in the field.)*
- **Check that a learner reads the cause, not its correlate.** When a target should respond to
  input X and X travels with Y in the data, measure the trained model's response to X with Y held
  fixed (a slope against the target's own slope). A wrong-sign or flat slope means the model
  satisfied the loss through Y (shortcut learning, Geirhos et al. 2020); the fix is in how the
  data is generated (cover X across Y, e.g. perturbed starts on both sides), not in weights;
  reweighting existing samples is a treatment, useful only as a diagnostic of the cause.
  *(Receipt: a planner's curvature fell with lateral offset in its targets but rose with it in the
  model, because nearly every off-center training start was also on a bend.)*
- **Settle the comparison before running it.** *Headroom*: a baseline at ceiling or
  floor can only show harm — grade where it demonstrably fails. A spread that collapses across seeds or
  variants may be a ceiling or floor, not robustness: confirm the metric still separates systems known to
  differ. *(Receipt: on a new simulated vehicle, two seeds that had differed by 13 points and a third model
  all scored the same low value, while a genuinely different model scored far higher: the three sat at the
  metric's floor.)* *Bracket*: a results table carries the incumbent run through its own entry point and a ceiling built through the same stage as the candidates; a candidate above its ceiling halts the comparison until the ceiling is checked. A swapped component has every constant tuned under the old one re-tuned before comparison. *(Receipts: a ceiling that skipped an integrator delay ruled out the cause it was; an integrator change lost until a constant tuned for the old one was re-tuned.)* *Position*: measure
  what the baseline imitates against the same reference you grade against; it may sit
  off its own training distribution, and that gap gets charged to your intervention.
  *Two-sided*: an intervention aimed at a rare event competes with the common one, so
  state what must improve AND what must not regress. A dose chosen to *limit damage*
  is evidence of that trade — a design fact, not a hyperparameter.
  *Dose*: before running a lower-dose arm, compute the share it actually delivers; one that nearly
  removes the factor re-measures the reference. A dose-response says how much a source hurts, not
  why: harm that scales with its share fits both "the content conflicts" and "the source is
  corrupted", so audit the source (alignment, inputs, label coverage) before blaming the content.
  *(Receipts: a "lower dose" arm specified as a repeat count cut the share from ~6% to under 1%,
  near the reference, and became a half dose; halving a new source halved its damage, and a
  label-timing and input audit was started instead of blaming the behaviors.)*
  *Matched reference*: the reference differs from the arm only in the tested variable; check
  both from each run's own logged config, not the recipe name, and when a reference turns out to
  carry an extra treatment, re-read every verdict made against it. When the shipped
  configuration differs from the ablation base, read each arm against both: the same base
  (isolates the piece) and what will ship (what the result must match). *(Receipt: a week of arms read
  "worse than the shipped model" tied it once both sides were compared without the shipped
  model's hidden label offset.)* *(Receipt: against a shifted base two rows looked tied, against
  the unshifted reference one lost past the noise bar.)*
  *Size*: estimate the expected difference against the measured noise floor before
  spending compute; arms that differ on too few inputs cannot show an effect — enlarge the
  difference or don't run. Measure that floor by retraining the baseline with a new seed, not only by
  re-scoring one checkpoint: training variance can dwarf evaluation variance. *(Receipts: arms
  differing on ~2% of draws, resized to ~12%; a reseeded baseline moved more than most of the changes
  being tested.)*
  *Graded beside binary*: when a pass/fail count moves between two conditions, read the graded quantity it thresholds (margin, distance, time) in each, and check that the outcome depended on the cue under test at all, by the same case with that cue absent, before calling a capability gained or lost. *(Receipt: a model's stops at red lights fell from 4 to 0 while its red-minus-green speed gap stayed 3-8 m/s; 3 of the 4 lost stops were in a scene where red and green drove alike.)*
  *Same answer space*: compare scores only in a shared answer space. Accuracy over coarser classes is
  higher by construction, so score a fine-grained model at the coarse level (its marginal) rather than
  raw accuracy against raw accuracy. *(Receipt: a coarser label set "won" on raw accuracy and tied once
  both were scored at the same level.)*
  *Structure*: a method built to model a structure (modes, a cause, positives) cannot beat its
  simpler baseline on data or evaluations that lack it; census the structure first, calibrated on
  a case where it is known to exist. *(Receipt: four multi-mode runs were tuned before a census
  showed near-identical situations had one future in 97% of training draws.)*
  *Range*: the instrument too — a statistic monotone by construction cannot express
  the refuting direction, so its agreement is nearly free. `max_memory_allocated`
  with no `reset_peak_memory_stats` rises under a leak and also rises-then-plateaus
  when healthy, so "it rose" is weak and "it never fell" is nothing; confirm
  against an instrument with the opposite failure mode.
  *Independent reference*: a new instrument is judged against evidence independent of the one it
  replaces, never against a target written from the incumbent's outputs, which the incumbent matches by
  construction (`decision-gate`: anchors are exogenous). *(Receipt: an evaluation redesign "failed" a
  model-order criterion at Spearman 0.75 against the old suite's 0.99, but the order had been written
  from the old suite's pass counts; on the one independent reference, the car, the two suites ranked the
  same.)*
  *Units*: count independent units (scenarios, subjects, time blocks), not rows or the replicates inside them; repeats a subject passes all or none of together are one unit. Intervals are clustered by that unit, power comes from adding units rather than replicates, and the decision rule names its unit before the run. Below about ten units, test by exact sign-flip or permutation over units and say how many moved each way. *(Receipt: a gain over 7 runs read p 0.03 by t-test and 0.25 by exact sign-flip, one run carrying it.)* *(Receipt: an 87-episode suite was 15 scenarios; seeds moved a model's score 0.4 cm within a scenario against 6.5 cm between scenarios, so per-episode intervals overstated the precision and more seeds bought nothing.)* *Scorer*:
  reproduce the evaluator exactly, then report each gap beside the same gap with the
  evaluator's known weak spots removed (edge samples, warm-up, such cells); when the
  evaluator is corrected, re-score every standing decision it supported and report each as
  held or flipped. *(Receipt: a 20-2 paired margin was 11-1 with two scorer weak spots
  removed and a tie without one all-or-nothing cell; no decision flipped.)* A scorer found defective before an expensive measurement holds the scoring, not the collection: raw collection continues while the scorer is fixed against its own failure cases, provided the defect touches neither data generation, the validity of what collection records, the evidence the question requires, nor what a later rescoring needs; nothing is scored until the fix passes. *(Receipt: an evaluation package failed review on 16 scorer defects and none in the job; its 10 evaluation runs went ahead while the scorer went to fix rounds, and none had to be rerun.)*
  *Readout*: check the readout can see what the removed piece touches, and that the removal
  changes only that piece. *Bound each arm*: a removal landing far below a base that never had
  the piece points first at a broken arm; check its training sanity before believing it.
  *(Receipts: one arm removed weights on data the suite never reads and another also moved a
  second path, both caught before dispatch; an arm at 21/87 below a 54/87 stock base passed its
  sanity check (clean training, equal open-loop error) and stood as a real closed-loop failure.)*
- **Continuations compare only at matched progress, with an untreated control.** When a
  treatment adds training/time on top of a base artifact, either the baseline receives the
  same additional progress or the comparison is made against the base's own curve at the
  matched point — a treated late point vs an untreated early point conflates the treatment
  with elapsed progress (whose sign may be negative: curves degrade). And the
  **artifact-selection rule is part of the design**: ":latest"/"final" is a default, not a
  decision — an unexamined selection policy can both hide better artifacts and manufacture
  false beliefs about metric relationships (finals-only comparisons made a within-run
  monotonic correlation look like "no correlation"). Likewise, compare only numbers from
  the same evaluator build: every scoring pass re-scores a fixed reference (the init)
  beside the treatment, and a reference that differs between passes means the evaluator
  drifted and those passes do not compare. *(Receipts: a scorer importing a synced
  checkout moved the init from 0.932 to 0.920 overnight, and a prior-off 0.878 scored
  before the shift against a control scored after it inflated an effect to 68%; a baseline
  read on an older gate tree started a scenario 60 m earlier and doubled its departures.)*
- **When the proximal metric moves and the distal one doesn't, revise the causal model —
  not the dose.** A confirmed proximal effect with a null distal effect falsifies the
  assumed link between them; re-dosing the same mechanism buys nothing. Two failed
  same-level fixes to one recurring symptom are the signal to change mechanism.
- **Scope a repair to the defect's whole class.** When a fix lands on some members of a
  family, list every sibling it does not reach and why each is exempt, before calling the
  family fixed. *(Receipt: a constrained solver repaired three of four supervised frames;
  the fourth, the one the car executes, kept an unconstrained target over the limit on 87%
  of rows while the report called the whole set constrained.)* When the error is signed by the
  situation (outside of the bend, toward the slower side, ahead of the event), a constant
  correction is a mask: it cancels the error where the test happens to have one sign and doubles
  it where the sign flips. Check a fix on both signs before accepting it, at matched conditions
  (the same place both ways), or the 'sign' is a place. *(Receipt: a constant label offset passed
  a left-bend test cell, while the same models ran wide to the other side on right bends; a
  loss-weighting change predicted to cure the lean passed the same cell for the same reason, which
  only the split by bend sign showed.)*
- **Prove what reached the model before explaining a result.** Count the data actually
  seen (distinct, not drawn), trace the inputs into frozen parts (frozen weights are not
  frozen outputs), and confirm the random stream and floating-point settings (thread count, math backend) when a change claims equivalence. Test purported twins on identical inputs and random streams; investigate failed parity before widening the noise floor. *(Receipt: an unchecked third build differed in 744 output windows.)*
  *(Receipt: runs believed to train on thousands of hours saw ~90 h distinct.)* That includes
  the target: check the quantity the loss fits after every encode, decode and augmentation, not
  the label as written; a correct label can become a biased target. *(Receipt: labels centered on
  the lane on both bend directions decoded into targets 2-7 cm inside left bends and 10-23 cm
  inside right bends.)* Before calling a change inert, check every path by which it reaches the loss,
  on every data slice training uses, not one representative sample. *(Receipt: a label shift judged inert from one frame type reached the trained
  targets through a slice that check skipped.)* A benchmark that stubs an input cannot clear that input: read the
  production run's own timing breakdown before calling a suspect refuted. *(Receipt: a
  benchmark with images stubbed refuted the suspect and found the loader fast enough; the run's
  own timings showed 1.8 s/step outside compute, at the stubbed fetch.)*
- **A root cause names the mechanism at the resolution of the fix.** Name it at file and
  function level, quantify each candidate's share, and confirm it two ways
  (ground-truth-discipline, Principle 4). "Training" or "the data" is a category, not a
  cause. A cause is defined independently of the failure it explains, and a fitted constant is not named as a physical quantity until that quantity is measured. *(Receipt: '80% of failures are drift' was withdrawn when its largest cause proved to be defined from the error itself.)*
- **Record a model's internal decisions next to its outcomes.** An evaluation of a model
  with internal decisions (modes, selections, gates) logs those decisions per tick beside
  the outcome metrics, so a failure can be attributed without another run. *(Receipt: a
  three-mode head's car-following failures could not be tied to mode switches because the
  reads logged only outcomes; attributing them cost one more simulator read.)*
- **There is a severity floor.** A hypothesis that assumes almost nothing also predicts almost nothing and cannot be tested sharply. Strip uncertain auxiliaries for attributability, but keep enough structure that the test would very probably have *caught* the hypothesis if it were false. Under-assuming is as much a failure as over-assuming; minimality is in service of a severe, attributable test, not an end in itself.

For uncertain assumptions you cannot remove, the Bayesian move beats hand-minimization: make them explicit and **marginalize** over them. Model comparison's Occam factor then penalizes unnecessary complexity automatically — you get parsimony by integration instead of imposing it by fiat, and more safely.

## Habit 3 — Allocate certainty by the cost of being wrong

Decide how much verification effort to spend with one law, not by feel:

> **Invest in certainty in proportion to the cost of being wrong, and inversely to the cost and irreversibility of the action that certainty gates.**

This single law generates the allocation rules each domain reinvents:
- The testing pyramid (many cheap unit tests, few expensive E2E tests) is this law applied to test types.
- Incident severity tiers (SEV1 immediate, SEV4 next business day) are this law applied to response.
- Tech-debt scoring `(Impact + Risk) × inverse-Effort` is this law applied to remediation.

Use it to build the allocation rule wherever a domain doesn't already have one. Concretely:
- **Proof vs. numerical check.** Spend proof effort in proportion to the cost of the claim being false (a published universality theorem: high) over the cost of the check (a script on the generic chart: low). High-cost-of-error claims earn a proof; cheap-to-check ones earn a falsifier first (Habit 2).
- **Coverage.** Concentrate tests on business-critical paths, error handling, security boundaries, and data integrity; skip trivial accessors and framework code. Coverage is not uniform — it follows cost-of-error.
- **Review depth.** Read the parts of a change where a defect is expensive (auth, money, data loss, irreversible side effects) far more carefully than cosmetic or easily-reverted parts.

When the action a result gates is hard to undo, this law hands off to the companion `decision-under-irreversibility` skill — there, the cost of being wrong is dominated by reversibility, and certainty must be bought before commitment.

## Quick procedure

1. **Route:** diagnosis or synthesis? In synthesis, switch to explicit-assumptions + imposed-invariants + revisit-triggers and stop reading here.
2. **For diagnosis, pick the test that most sharply attributes cause per unit cost;** run the cheapest falsifier first; minimize *uncertain auxiliaries*, keep the severity floor.
3. **Set verification effort by cost-of-error over cost-and-irreversibility-of-the-gated-action.**
4. If the gated action is hard to undo, hand off to `decision-under-irreversibility`.

## Worked examples

**Example 1 — ambiguous ablation.**
Input: "We removed the auxiliary loss and the mode embedding together and performance dropped — so the auxiliary loss matters, right?"
Response: Two mechanisms moved, so the drop attributes to neither cleanly (Habit 2). Re-run with each removed alone; prefer the design that separates them. Until then the claim "auxiliary loss matters" rests on an unattributable result.

**Example 2 — proof vs. check.**
Input: "I derived that this quantity is GL(n)-invariant; should I write up the full proof?"
Response: First run the cheapest falsifier (Habit 2) — evaluate it on a generic group element numerically. A counterexample kills it in minutes; investing the proof first risks an expensive, hard-to-reverse confirmation of a false claim. Spend the proof only after the cheap check survives, and in proportion to the cost of the claim being wrong (Habit 3).

**Example 3 — routing.**
Input: "Should we minimize our assumptions about the data distribution when designing the new pipeline?"
Response: That's synthesis, not diagnosis (Habit 1). Don't minimize — make the distributional assumptions explicit, impose the invariants you need for correctness, and attach revisit-triggers (e.g., "reopen if input volume crosses X or a new source is added"). Minimization is the discipline for *testing* a claim about the data, not for *building* the pipeline.

## Provenance and relationship to existing skills

It consolidates principles that recur, unnamed, across our work: the diagnosis-vs-synthesis split, explicit-assumptions-with-revisit-triggers, the attributability discipline, and the certainty-allocation law (which shows up in three disguises — a testing pyramid, incident severity tiers, tech-debt scoring — but is never stated as one generator).

**Boundary with `ground-truth-discipline`.** GTD owns *trust the artifact, not its representation*: keep spec/impl/prose in parity, verify claims (and guards) against the deployed system, and don't trust a value from a config file or a metric's name (config≠effective, metric-name≠definition, inherited-blocker, read-the-full-traceback). This skill owns *how to design the inquiry and how much certainty to buy*. The two meet at "run the cheapest discriminating measurement / falsifier first" — that move lives **here** (experiment design), and GTD cross-references it rather than restating it. Use GTD to decide *what is true about the running system*; use this to decide *how to find out, and how hard to look*.

**Companions:** `triage-against-history` is this skill's attributability discipline applied to one recurring confound (harness-vs-target, false-GREEN). When the inquiry gates a hard-to-undo action, hand off to `decision-under-irreversibility`. Triggering boundary: chasing a specific live failure from a stack trace is its own diagnosis loop; this skill decides *how to investigate* and *how much certainty to buy* in research, review, and design — not just bug-hunting.
