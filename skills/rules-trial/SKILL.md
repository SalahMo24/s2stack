---
name: rules-trial
description: Decide between candidate coding, testing or agent workflow rules with a small blind, measured experiment instead of opinion. Writers implement one realistic spec under each rule set in anonymised folders; blind judges score the code, or seeded bugs and a behaviour-preserving refactor score the test suites; the lead unblinds against a prediction written in advance. For workflows compare repeated runs, handoffs, safety and cost. Use when a team disputes a convention that has real cost (absence and null handling, error style, test strategy, layering) and the argument has stalled. Do NOT use for taste-only questions (naming style, formatting) or to apply an agreed convention (use coding-conventions or golden-tests).
---

# Rules trial

A rules trial turns "which convention is better" into an experiment: same spec, one rule set per writer, blind scoring, and a prediction written before the results. A full trial costs about 6–9 agent runs (writers plus judges, or writers plus a mutant author plus a judge); a conventions trial and a test trial together, with three judges, took 15.

## When it earns its cost

Run a trial when all three hold:
- The disputed rule changes code or tests in many places, so a wrong choice is paid repeatedly.
- The candidates differ in something observable (bugs, missed states, kills, refactor breakage), not only in looks.
- Reasonable people disagree, or the status quo has never been tested against an alternative.

For taste questions, pick one and move on.

## Workflow trials

For a change to how agents plan, delegate, resume or verify work, use the [workflow benchmark](references/workflow-benchmark.md) in place of steps 2–5. Keep the prediction, blindness and decision record below. To isolate a specific safeguard, follow [safeguard mutation](references/safeguard-mutation.md). See the [repeated comparison](references/workflow-results.md) for an example with mixed results. Estimate the number of calls before starting. Repeated team trials can cost much more than a convention trial.

## Steps

1. **Write the prediction file first.** Before any agent runs, write down which candidate you expect to win, the expected ranking, and why. Keep it with the lead; it is the control for your own bias. Done when the file exists and is dated before the first writer starts.
2. **Write one spec.** A realistic task mirroring real usage that forces every disputed rule to bite, with deliverables and a compile or type-check gate. See [references/spec-template.md](references/spec-template.md). Done when every disputed point has at least one requirement that cannot be satisfied without taking a position on it, and a cheap agent that reads only the spec has listed the places it would have to guess, and you have closed them (wire forms, status codes, edge values).
3. **Write the rule sets.** One short file per candidate: the status quo, the proposal, and one or two variants that isolate the disputed point. See [references/rule-set-template.md](references/rule-set-template.md). Done when each pair of rule sets differs only in the rules under dispute, each isolating variant changes exactly one disputed point, and, where a candidate condenses a published skill, the lead's notes (never the writer's file) list the rules the condensation left out.
4. **Run the writers.** One agent per rule set (a cheaper, faster model is fine), each given only the spec and its own rules inlined, writing to an anonymised folder (`module-1`, `module-2`, …). The folder-to-rule mapping lives only in the lead's private mapping file. Run them in parallel. Done when every folder compiles with zero errors and holds a short notes file of the decisions its rules forced.
5. **Score.** Pick the branch that matches what is on trial:
   - **Conventions (code style, error handling, absence):** two blind judges on different models score every implementation; prefer models from different families (or vendors), since judges from the writers' family may share their taste. Prompt in [references/judge-prompts.md](references/judge-prompts.md).
   - **Test strategies:** fix one implementation behind a public entry file, have an independent agent seed bugs, one rename-only refactor and one spec-valid rewrite, run every suite against every variant, then one blind judge grades with the measurements alongside. Harness, prompts and run loop in [references/test-benchmark.md](references/test-benchmark.md).
   Give the judges one dimension per disputed rule, beside the general ones. Freeze the measurements before judging: re-run any anomalous row (a run far slower than base, a missing test count) first, so judges and the record see the same numbers. Done when every implementation or suite has a score on every dimension and every finding carries `file:line`.
6. **Unblind and synthesise.** Apply the mapping, then compare with the prediction. Where the judges agree, adopt. Where they disagree, settle it on the concrete findings (`file:line` bugs, kills, refactor failures), never on the overall number. A deduction on a disputed shape counts only with a concrete misuse path; otherwise record it as preference. With one writer per rule set, overall scores under a point apart, and kill counts one apart, are ties. Turn every bug a judge found in the best candidates into a rule or a rule example: the winner's own bugs show what its rules still leave open. Done when the record below is written.

## The record

Write one short decision record next to the rule sets:
- The winning rule set as adopted, with the rules added from judge findings.
- The scores table (per judge, per dimension) or the kill/refactor matrix.
- The prediction and where it was wrong.
- Each rejected alternative and the specific evidence against it.
- Spec ambiguities the trial exposed (writers or suites that had to guess), so the next trial's spec closes them.
- What the trial demonstrated (traceable artefacts: a signature changed, a second type invented, a crash) apart from what it only suggests (scores), and the rules each condensed candidate left out.

## Blindness rules

- Writers see the spec and their own rules, never the other rule sets or the purpose of the trial.
- Judges see folder names and code only: no rule files, no mapping, no notes files that name a rule set.
- The mutant author never sees the test suites; the suite writers never see the mutants.
- The lead keeps the mapping and the prediction out of every agent prompt.
- Condensing a published skill into a rule set is the one step the lead does unblinded, with a prediction in hand. Keep its wording and examples, list every omission, and add no examples of your own.

## Worked examples

Three real trials, their numbers and what they taught: [references/worked-examples.md](references/worked-examples.md). Read them before your first trial; they show why the prediction comes first and why measurements beat a single judge's grade.
