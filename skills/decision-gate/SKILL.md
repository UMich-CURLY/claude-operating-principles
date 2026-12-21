---
name: decision-gate
description: Before any non-trivial change (architectural flip, large rewrite, expensive experiment, broad refactor), require an explicit decision gate — pass/fail criterion, cheapest experiment to inform it, fallback if it fails. Blocks the big work until the gate is set and the cheap experiment is run.
---

# decision-gate

> **Relationship to the principle skills.** This is the concrete *workflow* for gating costly/structural work. The principles beneath it live elsewhere: `diagnostic-discipline` (how cheap the gating test should be, how much certainty to buy, and "don't let one setting settle a structural decision" — the cheapest-falsifier-first + certainty-allocation law) and `decision-under-irreversibility` (used when the gated action is hard to undo). Use those two for the *why*; use this for the *how*.

For any action that costs >30 minutes of work, commits to an architectural/structural choice, or whose result decides the next action (however cheap the read), **do not execute immediately**. First write down the decision gate.

## When to invoke

- The user proposes flipping an architectural default.
- A planned experiment or sweep will take >30 min of compute.
- A refactor will touch >5 files or change >300 lines.
- A library/framework choice is being made.
- A claim is being added that depends on empirical results not yet measured.

## Process

1. **State the proposed action in one line.**

2. **Write the gate explicitly:**
   - **Gate criterion** (numeric or boolean): what outcome would make us proceed with the big version? Be specific — "within seed noise" or "≥0.85 accuracy" or "no NaN in 1000 steps."
   - **Cheapest gating experiment**: the smallest measurement that tells us if the criterion is met. Target: <30 min wall-clock or <100 lines of code or 1 seed × small N. For a behavior a model must learn, the first gate is supervision: a training set that holds it and labels that can express it, checked on the learner's own failure states, not only expert data. *(Receipt: weeks of instruments and collection plans went into a case no training set held.)*
   - **For optimization work, gate on the size of the prize, not just feasibility.** Before building a speedup, measure the ceiling on what it could save — and measure it *per candidate design*, since designs that look interchangeable can differ several-fold in payoff. If the saving depends on a stochastic or per-epoch selection, sample several draws: a single draw can make a variant-specific ceiling look general.
   - **Fallback plan if the gate fails**: what's the next-cheapest move? Often it's "keep the current path and document the deviation."
   - **Borderline rule + sentinel**: how to read a result near the criterion (an explicit noise margin or tie-break, so the read is robust to noise but still catches the signal), and which sentinel metric(s) the *next* checkpoint read should prioritize — usually the largest relative mover on the cost side.
   - **Executability**: every criterion names a metric that is *already emitted* AND whose producing job is *actually scheduled* — a gate whose deciding number nothing writes is fiction, and it invites metric-shopping at readout. Drop any condition whose every outcome leads to the same action. A proxy check (an offline certificate, an intermediate metric) gets blocking power over a cheap outcome test only after it has been shown to predict that outcome; until then it reports beside the outcome. *(Receipt: a label certificate held a run overnight whose sibling, with the same class of failures, matched the shipped model on every closed-loop gate.)*
   - **Backfire condition**: state the failure signature that would read as "no change" under the pass threshold alone (e.g. a mechanism that can entrench the incumbent) — a gate that only tests for improvement cannot detect its own expected failure mode. A gate keyed on an intermediate (the mechanism metric the treatment was meant to move) also requires the scored outcome to be no worse: the intermediate can move the right way while the outcome regresses (an earlier braking onset promoted a line whose impact speed tripled). A selection loop ranks on every term of the pass criterion; a term it does not rank is guarded not-worse, or read every round from a signal the loop already produces. *(Receipt: a loop ranked on stops alone while its driver's own recordings departed the lane in 11 of 12 episodes.)*
   - **Exit criterion for the line**: when opening a workstream, not just an experiment, write the done-condition now — "when do we stop polishing" is a measurement, not a future argument.
   - **Attribution unit**: usually one mechanism; deliberately a coupled pair when each member fixes the other's failure mode (isolating them buys an uninterpretable negative, not attribution). An artifact swap is gated on **every role** the artifact serves, not only the role that motivated the swap.
   - **Reuse before recompute**: before dispatching an expensive computation, check whether the artifact (or a usable subset) already exists — caches, sibling jobs, upstream stages of other pipelines that compute the same thing. Compute-once-reuse systems only pay off if you look. When a rebuild may reproduce an existing artifact, compare its first outputs against it and stop on a match. *(Receipt: a six-hour relabel was set to halt if its first five shards matched the prior labels row for row.)*
   - **Need, in both directions**: a change shipped to others, or a decision to withdraw one, is gated on its effect on the real usage path. Judge it from the deployed artifact's stored config, its deployment record and its interface (config keys, input names), never from the target repo's defaults; check scope lines against the same records. An equivalence proof shows a change is correct, not that it is needed. *(Receipts: one PR closed for proving equivalence without need; a second nearly withdrawn because the target branch did not use the feature, while the shipped model did and was deployed with it.)*

3. **Show the gate to the user before running it.** They may want to refine the criterion.

4. **Run the gating experiment first.** Do not start the big action.

5. **After the gate fires:**
   - **Pass** → proceed with the big action. But a pass licenses only what it asserted. Before reusing the *same configuration* at larger scale, read the metrics the gate did **not** assert on — cost, throughput, utilization, wall-clock, memory. A correctness gate certifies correctness, not fitness-for-scale, and the disqualifying number is often already sitting in the passing run's telemetry.
   - **Pass with a suspiciously conservative setting** → treat it as a possible fossilized workaround. A value that disables prefetch, concurrency, caching, or batching may exist because an unresolved failure once made it necessary, with the reason recorded nowhere. Find out what breaks when you raise it *before* scaling; that failure is a latent defect, not a preference.
   - **Fail** → say why first (the measured mechanism, or the hypothesis and the cheapest test that settles it), then execute the fallback. Do not retry the big version without re-gating. A fail ends an attempt, not the goal: when the goal stays, the fallback is the next attempt, built and checked before the gate reads. *(Receipt: an arm was called failed with no mechanism while its prepared alternative sat unread 18 h and two nodes idled; its trained weights showed the cause in minutes, the new input's layers had barely moved from zero.)*
   - **Ambiguous** → narrow the gate or run one more cheap experiment. Do not proceed on hope. A gate that passes one bar widely and misses another narrowly is ambiguous, not failed: write the prediction, then send it to the decisive test.

## Templates

**Architectural flip** (e.g., change a default in a model component):
- Gate: parity on headline benchmark within seed noise.
- Cheap experiment: 1–3 seeds × small N × short schedule on the headline task only.
- Fallback: keep current default; document the deviation in an appendix or footnote.

**Large rewrite**:
- Gate: new structure handles the 3 known failure cases.
- Cheap experiment: write interface signatures + 1 test per case, no implementation.
- Fallback: incremental refactor instead of clean-slate rewrite.

**Compute-expensive sweep**:
- Gate: metric moves in the expected direction on a tiny subset.
- Cheap experiment: tiny-N subset, 1 seed, 10× shorter schedule.
- Fallback: skip the full sweep; report tiny-subset result with caveat.

**Adding a claim that needs empirical support**:
- Gate: empirical signal at the smallest scale that's interpretable.
- Cheap experiment: 1 seed × default N × short schedule.
- Fallback: weaken claim to qualitative or move to "future work."

## Keep the measurement loop causally clean

Nothing inside an evaluation loop may depend on the thing being measured:

- **Anchors and targets must be exogenous.** Never calibrate a parameter against the
  system's own output (tuning a filter to reproduce labels that filter produced), and
  never let a convergence procedure iterate against a fixed benchmark without a refresh
  or holdout plan — a rigorous loop overfits an endogenous anchor *faster* than trial
  and error, not slower. *(Receipt: every DAgger round recorded seeds 0..N−1 through a
  `--repeats N` default while the gate read seeds 0–2, so the gate was never a holdout; recording
  seeds now rotate by round, disjoint from the gate's.)*
- **Denominators and exclusions must be outcome-independent.** Normalizing by a quantity the treatment
  changes (per-km rates when success ends episodes early) can invert a conclusion; a
  rate can also be won by refusing to act (near-zero exposure scores safe on every
  incident rate). Check what the treatment can change before choosing the denominator;
  when two normalizations disagree, that disagreement is a finding to report, not a
  choice to make silently. An exclusion (a warm-up window, a filtered cell) is fixed by
  something the treatment cannot touch, such as ending before the policy's first action;
  otherwise report with and without it.
- **Intervening layers ship with counters.** Any assistive layer between the policy and
  the metric (a safety clamp, fallback selector, retry wrapper) absorbs the signal being
  measured unless its intervention rate is logged and read before crediting the system
  it wraps. A layer the shipped artifact does not contain is switched off in the gate and
  in any data you record, or
  the gate reports its result both with and without it: every ship read once ran a
  simulator-only plan filter the delivered model lacked.
- **A fallback is a counter, not a fix.** When a downstream stage fails on what an
  upstream stage handed it (a steering QP infeasible on the speed profile it was given),
  the defect sits at the interface: carry the downstream feasibility condition upstream
  as a constraint, so every upstream output can be followed by construction. Writing the
  failed cases off to a fallback keeps the defect and moves it into the data,
  concentrated exactly where the stage fails.

## State goals as inputs, not tuned knobs

Prefer formulations where the desired quantity is the specification, not the target of a
sweep: a constrained assignment that takes the target marginal as input over a weighted
penalty with a free coefficient; constants *solved* from a measurement (a stickiness
from a measured dwell time, a reweighting exponent from an effective-sample-size budget)
over ranges to explore; loss weights sized by their measured contribution fraction, not
by multiplier intuition (a term at 0.1% of the total needs ×300, not ×10). A free
parameter that survives must carry a stated budget. Open-ended tuning is usually the
symptom of having picked the penalty form when a constraint form existed. A constant fitted from measured data uses a robust loss (median, Huber) by default, and a fit that lands on its bound is a bound: widen and refit, and audit the objective if it stays. *(Receipts: one outlier dragged a least-squares scale to 1.5; a self-tuner drove a noise parameter to its lower bound while a held-out fit moved it the other way.)*

## Anti-patterns this prevents

- Committing to a 3-hour sweep that crashes on the first task.
- Architectural flips that look great on one benchmark and fail on another.
- Rewrites that hit unforeseen failure modes after substantial work.
- Sunk-cost commitment to a path the data doesn't support.
- "I'll fix it as I go" plans that compound into multi-day rabbit holes.

## Don't let one setting settle a structural decision

A single dataset / benchmark / environment can be benign, noisy, or
unrepresentative. Before committing to an architectural or structural choice,
confirm the gate result holds on **at least two distinct settings** — otherwise
you may be overfitting the decision to one case.

- Open tension (calibrate, don't resolve blindly): this pulls *against* "act on
  new evidence promptly." The default reconciliation: a **single** result is
  enough to form a hypothesis and to *reverse a clearly-wrong prior claim*, but
  not enough to *commit a structural change* — that needs corroboration on a
  second setting. When the two pull hard in opposite directions, surface the
  trade-off explicitly rather than silently picking one, after checking that neither side
  is a hard constraint standing in for a measurement: catch the violation, don't block the behavior.

## Near a deadline, and decisions that run unattended

- **Freeze the production pipeline near a hard deadline.** Nothing deliverable is deferred
  past the deadline. Changes wait for the owner's go, except restoring an approved state that
  automation dropped on a false alarm, which happens at once and is reported. The pipeline
  keeps the resources it has been shown to run on; other work never uses them, and automation
  never reroutes work on an unverified assumption about capacity.
- **Record each decision with its premise and its end.** Propose the simplest plan that meets
  the must-have goal within the standing rules first. Record every approved decision or
  exception with the premise it rests on and the condition that ends it. Automation reverts
  when the end condition is met; a broken premise goes back to the owner. Premises are re-read against new evidence at every scheduled review, not only when someone asks. *(Receipt: a decision to wait for field data rested on 'no controlled test can answer this'; a same-day simulator sweep could, and nobody re-read the premise until the principal asked.)* A run that is
  evidence for a committed decision is never cut for throughput.

## When to override

If the user explicitly asks for the big action without a gate, document the gate they're choosing to skip in one sentence and proceed. This is honest and avoids re-litigating. When the user waives a check that ran and failed, first read from the check's own counts which predicate failed and name that predicate in the waiver; a waiver that cites a cause the check does not test hides the real failure. *(Receipt: a label check waived as 'the event it tests never occurs here' had failed on 24 labels that broke its rule outright.)*

## Notes

- The gating experiment should be smaller than the cost of recovering from a failed big experiment. If recovery is cheap (e.g., `git checkout`), the gate can be lighter; if recovery is expensive (e.g., 8h GPU run), the gate must be solid.
- A "fail" outcome is success at the gate level — it saved you the big run.
- Don't over-engineer the gate. The point is the next-step decision, not a publication-quality measurement.
