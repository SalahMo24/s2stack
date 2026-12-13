---
name: plan-behavior-change
description: Plan a feature, fix, migration or shared refactor when the affected callers, required outcomes or safe rollout are unclear. Identify the smallest sufficient change and a case that would disprove the plan. Use before implementation or for planning alone.
---

# Plan a behaviour change

Leave the implementer able to reject a plausible wrong solution **before** writing it. Use the [behaviour contract](../verify-behavior-change/references/behavior-contract.md) as the single handoff. Reuse an adequate existing plan. A local fix can fit in one case and a sentence about scope.

## 1. Find the decision that changes

Start with a real caller and follow one concrete input through validation, decisions, waits, writes, effects and response. Locate the first decision where the required result diverges from today's result. For a refactor, identify what must remain observable across the replacement. For a new operation, identify what existing paths could change.

Separate observed behaviour from agreed policy, suspected defects and unknowns. Check the project's instructions and latest decisions. Distinguish source, installed artefacts, deployed versions and in-flight work. Use [bounded read-only production evidence](references/production-evidence.md) only when authorised and a specific answer would change the design.

## 2. Find the smallest sufficient scope

Compare changing the decision at its owner with changing the shared mechanism underneath. Pick the narrowest place that covers every required caller. A local patch is too narrow if another writer can still break the guarantee. A shared default is too broad if a preserved caller would change.

When two callers need different outcomes, show the reliable distinction available at the decision point. If both requests look identical there, trace where the distinction was lost. Preserve it upstream or surface the contract decision before planning a branch that cannot work.

- Trace other readers and writers, including full-object saves, raw SQL, workers and versioned clients. Classify affected callers as changed, preserved, historical exception or unverified. Use `sheep-fence` for journeys coupled through shared surfaces outside the call graph.
- For each proposed flag, state, setting, port or new input, identify who needs the choice and what breaks without it. Remove speculative flexibility. Check whether a fixed policy or an existing owner suffices.
- Resolve technical uncertainties from evidence. Ask about unresolved policy or genuine scope expansion, grouping decisions with their consequences. Continue independent work. Follow existing authorisation for routine implementation choices.

## 3. Try to disprove the design

Choose a realistic wrong implementation. Give it an input or ordering where it and the proposed design produce different observable results. Specify the expected return, persisted state and external effects that matter. If both pass, sharpen the case or reconsider whether the extra design is necessary.

| When the risk is | Make the difference visible |
| --- | --- |
| Shared default | Use the same omitted field through two callers with different policies |
| Stale work | Pause after the read, replace the owner via another command, then resume |
| Partial success | Lose the reply after the effect succeeds, then retry the same logical request |
| Mixed versions | Run the old reader against the first new write and check the rollback path |

Use only applicable cases. For each material uncertainty, identify the cheapest observation that settles it and what depends on it. A missing observation stays unknown.

## 4. Hand off

Use [plan output](references/plan-output.md) for shared, stateful or multi-stage work. Give a substantive plan an independent challenge against the code where available. Record any unreviewed risk. For a planning-only request, deliver the plan and verification commands and stop before harness or product edits.

Implementation can start on an authorised part when its owner, affected callers, expected outcomes and means of proof are clear. Pass the case IDs and baseline readiness to `verify-behavior-change` for capture before editing and `implement-behavior-change` for delivery.
