# Plan output and implementation handoff

Use the project's existing plan location and format. These are content requirements for a substantive change, not a demand for one document per item; a narrow fix may need a few paragraphs and cases.

## Required decisions

1. **Objective and delta.** Concrete trigger, current observed outcome, desired outcome, preserved behaviour and explicit exclusions. Mark which apparent defects are agreed fixes and which are open policy questions.
2. **Evidence and unknowns.** Source revision and local changes; relevant installed and deployed versions; code, doc or production references for material claims. Status per claim: observed, agreed, hypothesis or unknown. Each unknown carries its design consequence and the cheapest action that resolves it.
3. **Path and caller impact.** Entry point → decision → persistence and effects → response, plus every other caller of shared code and every executable root. Justify each changed / preserved / historical-exception classification. External usage you cannot enumerate stays a compatibility consideration.
4. **Invariants and boundary design.** State owner, valid inputs and outcomes, owner and revision, concurrency point, transaction and effect timing, limits. For changed shared patch fields, name their owner and other writers, including operations that merely save a loaded object, and explain why every competing path invalidates stale work at commit.
5. **Verification before coding.** Link the behaviour contract. Name assets to reuse, missing baseline cases, intended red-then-green cases, negative controls, fixtures and commands. Prioritise witnesses for target and preserved callers: non-default prior values, conflicting sources, omitted inputs, cross-path interleavings. For each, state the assertion and why a plausible wrong implementation fails it. Keep policy-blocked cases apart from executable acceptance. Baseline capture is the first implementation step.
6. **Scope additions.** Each flag, setting, port, abstraction, table, schedule or hook with its live caller and approval status. No caller, no addition.
7. **Implementation slices.** Files and modules per slice, the technical approach, the cases it touches and its cheap checks (build, lint, development tests). The golden suite runs once after the last slice, not per slice. Each slice leaves a complete invariant checkable and is small enough for one fresh agent with a written brief. Justify shared APIs, types and dependencies and the compatibility strategy.
8. **Delivery.** Final checks, package, schema and process deployment order, rollout and rollback where relevant, development-only assets, unresolved decisions, and what passing evidence entitles you to claim.

## Compact contract example

| ID | Class | Baseline observation | Candidate requirement | Proof boundary |
| --- | --- | --- | --- | --- |
| P1 Ordinary operation | Preserve | Record the existing outcome | Same outcome, errors and effects | Owning entry point and persistence |
| C1 Delayed work after ownership changes | Intended change (agreed) | Capture whether stale work can still commit | Only work authorised by the current owner or revision commits | Controlled ordering at the write |
| P2 Other shared caller | Preserve | Record its behaviour on the same helper | Same result, persistence and effects | Its own real entry point |
| F1 Wrong execution attempts a write | Forbidden | Record the existing guard | No write to the current execution | Real job envelope and transaction |

Rows are examples of shape, not required scenarios.

## Design challenge

Ask which fact would make the plan wrong: another process lacks a dependency the API has; the published package differs from source; a job definition is not registered; a result arrives after replacement; the remote call succeeds but its response is lost; a preserved caller omits the new field. Investigate the relevant ones; an irrelevant risk is no reason to grow scope.

Before adopting a reference pattern, check that it fits the project's style, package versions, data ownership and the caller's transaction. "The example compiles" establishes none of those.

## Independent review and revisions

For a substantive plan, give the plan and the code to a reviewer that did not write it (a different model, or a fresh agent) and ask for blockers: missed callers, unsafe orderings, unjustified scope, untestable cases. Give it the plan, never the author's reasoning about why the plan is right. Record the outcome as a plan revision (v2, v3) listing which findings were taken and which were declined with a reason.

## Handoff

The handoff carries the plan revision, behaviour contract revision, baseline revision and capture status, approved scope additions, material blockers and permitted scope. A plan whose central mechanism rests on an unstated material assumption is not ready. Existing approval rules and the user's authorisation decide when coding starts.
