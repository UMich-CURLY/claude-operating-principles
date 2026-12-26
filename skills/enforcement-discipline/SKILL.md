---
name: enforcement-discipline
description: How an operating rule is made to hold when nobody is watching — the rule lives in the code the work passes through, as a refusal, with provenance on every artifact, so that neither the assistant's nor an agent's discipline is load-bearing. Use when setting up or auditing the loop of a long-running project (reads, recordings, training dispatches, handoffs), after a "what ran was not what we thought ran" incident, and before delegating operations to agents.
---

# enforcement-discipline

Every serious incident in a long loop has the same root: a mismatch between what was thought to
run and what ran. Data listed where the cloud never read it; an evaluation running an aid the
shipped artifact lacked; a default nobody set (a scenario file with no localization type loading
as the wrong one); a run skipping a quarter of its steps and counting as healthy; a README
claiming a check made on a different graph. None of these were caught by a rule that existed as
text, because text is read by people who are busy. A rule holds only where it can refuse.

`operating-modes` says what the principal expects by default; `unattended-ops` gives the mechanics
of waiters and monitors; `ground-truth-discipline` says how to verify; `decision-gate` says what
to write before a costly step. This skill says *where the rule has to live* so that no one's
discipline, the assistant's included, is load-bearing.

## The rules

- **A rule lives in the code the work passes through, as a refusal.** The simulator entry point,
  the checkpoint loader, the dispatch gate: each refuses a deviation from the standard configuration
  unless an explicit `--allow_<deviation>` flag is present, with abbreviations disabled. An ad hoc
  command from a person or an agent hits the same refusal as the launcher. A rule that exists only
  in a script's grep, a checklist or a memory is a hope. *(Receipt: three shell guards accepted
  `--flag=value` and abbreviated flags; the entry point behind them accepted everything.)*
  Each refusal is classed when it is written: an integrity failure halts; any other names its
  default path (proceed with what is valid, stamp what was left out, report after), so a rule the
  principal never set cannot idle a stage. *(Receipt: a labeling refusal on two voided groups, the
  assistant's own rule, held a fine-tune about 4 h.)* A standing approval is recorded where and as the gate reads it (scope, end condition); one the gate cannot match costs a decision per run. *(Receipt: a standing go that named no tag cost about 220 per-run decisions in ten days.)* The gate reads an approval at the moment of action, not when the plan was built, so a withdrawal also stops work already built under it. *(Receipt: an override withdrawn minutes after a build still rode the built plan to dispatch three hours later.)* The reverse holds too: an explicit reset, authorized and recorded, lifts a hold that an earlier pass imposed, because the gate reads the newest valid transition in that record's chain, not any file that still says pass; the earlier evidence is kept, and restrictions unrelated to the reset stand. *(Receipt: after the principal reset a passed review for one more round, a message gate kept refusing because the old verdict file still read PASS.)* After adding a cap or a priority, or
  inserting an item, read the resulting order and confirm the item the next decision needs goes
  first. *(Receipt: a lower-priority run holding a lower queue number took the slot the day's
  deciding run needed.)* A workflow gap, or a lesson that recurs, is closed in the loop, not in a
  note: find the step that still allows or requires the old behavior (a guard, a default, a
  template, an alert nobody acts on) and make it refuse or act. A refusal keys on content (bytes,
  ids, a source its writer cannot create), never on a reusable name or a field the same writer
  filled; when a check gets through, the fix closes the whole class, and the builder tests the
  class's other members before resubmitting. *(Receipts: a data-format rule recurred because the
  dispatch guard itself required the old side file; an upload judge failed seven check rounds,
  each trusting a different thing the writer controlled; two training nodes sat idle ten hours
  while the idle alarm only reached a status page.)*
- **One entry point per action.** Read, record, dispatch, deliver: one script each, and nothing
  else launches, not cron, not an armer, not a session. The script embeds the contract, and the code
  beneath it refuses anyway (defense in depth, because the script is the layer people edit). Make the expensive or irreversible action opt-in: run with no explicit mode, the entry point does nothing or a dry run, so reading or testing it cannot trigger it. *(Receipt: a script was run to inspect it and its default was the real launch.)* A test of code with live effects records the live files before and after and fails on any change; code that writes or deletes under a given root refuses an empty, relative or out-of-sandbox root first; and a standing test (a suite, a pre-commit check) takes its cases and expected values only from its own fixtures, apart from that before-and-after check and a guard's sweep of work in flight, never from live records that grow under it. *(Receipts: a test's root resolved to the empty string and setup truncated live records; a pre-commit test assumed an id was unused until the live ledger reached it, then refused every commit to the code it guarded.)*
- **A guard is watched refusing once before it is trusted.** At install, run the case it must
  reject and see the refusal; a guard that has only been seen passing is untested
  (`ground-truth-discipline`, positive case). *(Receipt: a filter guard was inert for a night; the
  probe that caught it took a minute.)* Watch it refuse through every entry point that carries the same check, with each earlier condition satisfied so every later one is seen to judge (a guard that returns at its first refusal hides the rest). A case the guard cannot measure counts as refused, never skipped. *(Receipts: weakening a check shared by three launchers in one of them passed the whole suite twice; an upload judge stopped at a missing table row, and adding the row exposed two refusals no row could fix.)* Construct pass and fail cases at each changed boundary, beyond replay. Test valid overrides through every creation path.
  A check that fails on every run for a reason other than the defect it guards is repaired, or quarantined with the coverage it carried named and held by another check, the day it goes stale: a suite that is never green cannot report a new failure, and a safeguard that keeps failing is never removed only because it is inconvenient. *(Receipt: an install's check file ended FAILED 1 on a pin to a two-week-old copy of a tool; telling it from a regression took a git log.)*
  Before a guard switches from warning to refusing, it is run over everything already queued or in
  flight; what it would refuse is fixed or registered first, or the switch stops the work it was meant
  to guard. *(Receipt: a run-name guard switched from warn to enforce refused two queued training
  dispatches whose tags were not yet registered.)* A new automated actor that changes shared state (a sweeper, an auto-parker, a cleaner) likewise only logs what it would do until one log has been reviewed. *(Receipt: a new queue sweep parked four evaluations the principal had decided to keep, and parked them again three minutes after they were restored.)* After every edit to a guard or to the data it reads, rerun both checks: its known-bad case, and everything queued or in flight. *(Receipt: a one-run exception entered in the wrong column of a rules file disabled that rule for every run overnight.)*
- **Provenance travels with the artifact, never beside it.** Each run writes one contract line into
  its own stamp and its stored configuration: commit, rig or environment marker, every setting that
  changes what the model sees or how the system moves, and the data members actually consumed.
  Result tables are generated from those lines, never typed, so a table cannot say something the run
  did not do. A result without its contract line is not quoted. A guard is keyed to what it
  protects: the provenance check compares the content that made the artifact (the labeling code),
  not a pointer that also moves for unrelated reasons. *(Receipt: a ledger-only commit moved HEAD
  during a label, and the provenance check voided a good shard.)*
  A key that identifies a result (an evaluation tag, a cache or dedupe key) is built from every setting
  that changes the result, so two different results never share one; a readable run name stays readable,
  and the settings appear as explicit suffixes. *(Receipt: evaluations of one checkpoint with an input
  on and off got the same tag; the second was refused as "already running" and would otherwise have
  reused the first's numbers.)* Skip only on independently verified, unaltered proof covering all consumer input versions and the originally checked index; otherwise redo if safe. A read of a switch (an input on or off, a flag) records what the subject actually received under each arm, and the grader refuses a pair whose recorded inputs are identical; before its first comparison, a new input is shown to move the output (`ground-truth-discipline`, positive case). *(Receipt: on and off reads of a new input were fed the same frame for days, and 'the model ignores the input' reached the principal before anyone checked the instrument.)*
  The same key binds deferred and named things: a waiter executes only the content it
  verified and refuses if its pointer moved, and an artifact a configuration names is
  write-once (conditional write, content-hash check; a rebuild takes a new name). A reprocess
  of a stored record resolves each external input at the version its contract line names,
  never the newest available. *(Receipt: a relabel read the newest cached map after the source
  environment had changed it.)*
  A success record is written from the verification's result, never alongside the action: the
  log line that says 'uploaded' is computed from the verified count, and a failure writes its own
  line. *(Receipt: an upload loop stamped UPLOADED with n=0 after every write was refused; the
  stamp had to be corrected by a second line.)*
- **The expectation is written before the run, in the ledger.** Purpose, the exact configuration,
  the expected number, the decision rule and the stop condition go into the state document before
  the launch (`decision-gate` supplies the form). A run without that entry is not cited afterwards;
  a run that produced a surprise is compared against what was written, not against what is now
  remembered.
- **The first check is fixed, and nothing follows a run before it.** At a set time after start
  (minutes, not hours): the run exists in the tracker, its stored configuration matches the intent
  member by member, and its health counters (skipped or non-finite steps, step rate) are normal.
  Any miss stops the run, and the cause enters the ledger before any re-dispatch. Nothing is armed
  on the run's result until this check has passed. *(Receipt: two runs skipping 16 and 24 percent of
  their steps read as healthy for an hour because the watcher checked only that steps advanced.)* Every other action (a push, a queue entry, a read, a handoff) likewise writes its expected effect and a deadline, and a checker on its own cadence compares them with reality and escalates a miss at the stage that failed; a read whose input held none of the cases it measures reports NOT ANSWERED, never done. Whoever runs the loop reports each hand fix, correction from the principal and incident at once as a gap with its smallest enforcement in code; a gap fixed by hand twice becomes a build item. *(Receipt: in one afternoon a push request went unseen for an hour, a dry run died silently, two nodes idled 2.5 h because a floor check counted per node type instead of per free node, and a run ran 7x slow; the principal found each, the system none.)*
- **Agents build; they do not operate.** An agent never launches, cancels, commits, pushes or
  writes to a shared store; it produces files under a scratch directory, with the forbidden list in
  its brief. Each output is verified by a check that fails without it before it is applied. The
  apply step is conditional on that check's exit status in the same command; a result printed and
  not consumed gates nothing. *(Receipt: a helper's failing test scrolled past while the install
  ran anyway.)* An agent that needs an approval-gated command to finish hangs instead; write the
  brief so it never needs one, and route each gated step, in a brief or a handoff, to whoever holds that gate now, never to a queue for someone away while a present actor holds it; the operator who clears a stopped worker's precondition, or applies the agent output that clears it, restarts that worker in the same step. *(Receipt: about thirty gated acts, some needed by three ready runs, waited overnight for an absent principal while a session that held the gate was live, and a verifier stopped on a missing push stayed stopped after the push.)* A brief states the goal and its acceptance test, not a mechanism to
  keep: a 'keep X' line makes the agent and its reviewers defend X instead of testing it.
  *(Receipt: a rework brief said 'keep that correction'; the agent built on a sampler whose weights
  changed meaning with node count, and its reviewer flagged the right fix as blocking because it
  broke parity with the kept one.)*
- **The surface is small and visible.** One status command lists every running watcher, armer and
  loop with its arguments and the version of the file it executes; one queue writer under a lock;
  a watcher is restarted whenever its file changes (a shell keeps executing the old text); an agent
  likewise keeps the brief it read at start, so a change of scope (drop a dispatch, a push) means
  stop it and relaunch with the edited brief, never an appended line; cron is
  limited to resource holds, pushes and status. Anything else that can launch, cancel or queue is
  retired, not paused. *(Receipt: a loop stopped by a flag file was one cron guard away from
  relaunching a closed round.)* *(Receipt: a census step appended to a running agent's brief was
  never read; a later scope change was applied by stop-and-relaunch two minutes in, before the agent
  reached its push or smoke.)* An automatic restart tells a deliberate stop (a marker the supervisor reads) from a death, and acts only on records young enough to matter. *(Receipts: a liveness check relaunched a job the operator had stopped; a new relaunch rule reached for agents that had ended three days earlier.)*
- **Two independent routes before anything crosses the team boundary.** A bundle: the harness on
  the delivered files, with every input engaged, plus a diff against the last delivery. A number:
  the stamp plus the tracker's record. A document: generated from the artifact's manifest, then read
  by the principal. One route is a claim; two are a receipt. A defect claim against another team's
  code: the recorded failure reproduced exactly from the recorded inputs, and one counterfactual
  that removes it without merely silencing the check. *(Receipt: a replay reproduced a vehicle
  model's divergence to the tick and value; a steering limit removed it, while a finer integration
  step only hid the assert.)*
- **Sessions have bookends.** Start: merge the canonical branch, run the status command, read the
  ledger's resume section. End, and at every re-plan: a cold-restart card in the ledger that a fresh
  session, on any machine or account, can act on without this session's context. The enforcement
  above lives in the repository, the box and the ledger, none of which depend on the session. Between bookends, an actor reads every record a line's decisions land in (its owner's latest status, the decision log, each channel the principal answers through) before acting on that line or asking about it, and asks again only with evidence the answer did not weigh or to pin down what the answer refers to. *(Receipt: two sessions recorded competing fixes for one blocker a minute apart, each unaware of the other's.)*

## When to invoke

- Standing up or auditing the loop of a long-running project: what can launch, what refuses, what
  is stamped.
- After any incident of the form "what ran was not what we thought ran".
- Before delegating operations to agents, and when writing their briefs.
- Before a handoff to another team.

## Relationship to the other skills

Where `unattended-ops` makes a waiter or a monitor correct, this skill decides that the check is a
refusal in the code and not a step in a checklist. Where `ground-truth-discipline` verifies a claim,
this skill makes the claim carry its receipt from the moment it is produced. Where `operating-modes`
lists the principal's defaults (preflight stamp, status, act versus ask), this skill is the reason
those defaults survive a change of assistant, agent, session or account.
