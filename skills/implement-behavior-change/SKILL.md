---
name: implement-behavior-change
description: Implement an agreed behaviour change in slices against its behaviour contract, keeping other callers' contracts and verifying each slice against the baseline. Use for stateful features, shared refactors, integrations, background jobs and migrations once a plan exists. Not for planning (use plan-behavior-change), capturing or comparing evidence (use verify-behavior-change), or deciding which tests to merge (use golden-tests).
---

# Implement a behaviour change

Implement against an explicit before / after contract, verifying as you go. Without an adequate plan, run `plan-behavior-change` first; all baseline and candidate evidence goes through `verify-behavior-change`.

## 1. Before the first product edit

1. Confirm the agreed scope, revision, caller map and [behaviour contract](../verify-behavior-change/references/behavior-contract.md) revision. A large merge or changed requirement can invalidate the handoff; re-check the affected assumptions rather than trusting an old green report.
2. Confirm every **scope addition** in the diff-to-be (flag, setting, port, abstraction, table, hook) is on the approved list with its live caller. An addition you discover mid-slice goes back to the user before you build on it; one without a caller is cut.
3. Read [boundary design](references/boundary-design.md) for state, async or shared-contract changes. Follow the project's architecture and `coding-conventions`.
4. Make sure the baseline is captured on the unchanged revision. If a material preserved contract cannot be captured, report the gap and its consequence before dependent coding; continue independent work.

Done when the baseline exists and the slice list matches approved scope.

## 2. Write code where the guarantee belongs

- Parse and normalise external input at the boundary; decisions consume canonical values. Distinct outcomes, including invalid, unavailable and uncertain remote results, are distinct named states.
- Enforce invariants at the state owner. After an external wait, decide on current locked state or a conditional write, and check ownership (subject, workflow, attempt) in the operation that commits.
- Before adding a field to a shared patch or serialiser, find its owner and every operation that emits it. Patch only owned fields; keep "leave as is" distinct from "clear".
- Keep atomic changes in one transaction; state which effects are transactional, deferred or best effort.
- Change shared contracts deliberately: inspect each affected caller, payload, process and package consumer. Callers outside the agreed delta keep their contract.
- Bound externally driven collections, retries, concurrency and total duration.

## 3. Slice, verify, commit

Each slice leaves a complete invariant checkable (normalisation, decision, persistence and wiring as needed) and is small enough for one agent.

1. **Hand off** each slice to a fresh agent with a written brief per `subagent-orchestration`: the plan and contract revision, the case IDs the slice must satisfy, files in scope, approved scope additions, the commands to run. The brief, not your conversation, is its whole context.
2. **Verify** as the orchestrator, never on the agent's word: build and type-check, run the slice's development tests and give its cases a verdict through `verify-behavior-change`, and check the lockfile and dependency changes match the brief.
3. **Judge verdicts.** Preserve cases come back `same`; intended changes come back `intended difference (ID)`. An `unexpected difference` stops the slice: diagnose source, fixture, environment, code or contract. Never bless the candidate by regenerating a capture; a genuinely wrong expectation changes only through a contract revision with independent evidence.
4. **Commit** the slice yourself once it verifies, referencing its case IDs, and record it in the plan folder's progress notes.

When every slice is in, run the golden suite once against the built system (and the strength gate for larger changes); it is not run per slice.

If a slice needs a broader schema, policy or interface change, surface the concrete delta before dependent work.

## 4. Output

Code and project docs; updated caller and contract evidence; baseline and candidate revisions; per-slice verdicts; final required checks; remaining limits. Merged tests are the contract's golden scenarios per `golden-tests`; captures and harnesses stay development evidence and are named as such. A build, a success status or a test count alone never establishes business correctness.

This skill does not authorise pushing, publishing pull requests, deploying, replaying production traffic or infrastructure changes beyond the user's request.
