---
name: plan-behavior-change
description: Plan a feature, refactor, migration or bug fix that changes business behaviour or a shared contract. Traces callers and deployed behaviour, writes a behaviour contract (preserve / intended change / forbidden) with stable case IDs, lists scope additions for approval and designs verification before any code changes. Use during discovery and planning. Not for trivial edits or incident response; for neighbours that never call the changed code use sheep-fence; for capturing the baseline use verify-behavior-change.
---

# Plan a behaviour change

Produce a plan whose critical assumptions can be checked before product code changes. Scale discovery to the affected contract: a narrow fix needs a narrow trace.

This skill owns discovery and the implementation handoff. `verify-behavior-change` owns the behaviour contract, baseline capture and comparisons; `implement-behavior-change` owns coding against that evidence. Your project's architecture and test conventions stay authoritative for technical detail.

## 1. Establish the baseline and authority

- Record the task, the source revision and relevant local changes. Keep apart the source you inspect, installed package versions, deployed versions and in-flight workflow or job definitions; one is never evidence for another.
- Read the project's instructions and the business, API and state docs that apply. Examples in docs are not permission to add endpoints, tables, migrations or abstractions.
- Separate **observed** behaviour, **agreed** requirements, **suspected defects** and **proposed** decisions. Check review threads for later corrections, retractions and accepted drift before treating them as authority. Observed behaviour alone is not policy; intentional exceptions are preserved.
- When production evidence can settle a material assumption, gather it read-only per [production evidence](references/production-evidence.md). Skip it when correctness can be established locally.

Done when every claim that shapes the design carries its status and its evidence.

## 2. Trace the contract

Follow the real entry point through validation, decisions, reads, external waits, writes, transaction boundaries, events and returned values. Find every shared caller: other features, raw SQL, scheduled jobs, workers and separately deployed processes built from the same code. For neighbours that share a surface without calling the changed code, run `sheep-fence`. Classify each caller **changed**, **preserved**, **historical exception** or **unverified**; a text search cannot prove an external or dynamic caller absent.

For a stateful or externally coupled operation, establish: the invariant and its owner (subject, workflow, attempt, revision); what absent, empty, unavailable, invalid and completed mean; which fields each operation may write, including fields a shared save emits indirectly; what can change during a wait and which check belongs at commit; what has committed when the next step fails; retries, cancellation, work bounds and deployment ordering.

Settle technical questions by reading or a narrow authorised probe. Ask the user only about policy, ownership or scope; continue independent work meanwhile.

## 3. Design the change and its verification together

1. Write the behaviour contract per `verify-behavior-change` ([format](../verify-behavior-change/references/behavior-contract.md)): **preserve**, **intended change** and **forbidden** cases, each with a stable ID and an expected outcome stated independently of the candidate algorithm. For each critical risk, give a **failure witness**: distinguishing initial values, the actual caller, ordering across any wait, exact returned and persisted effects. Combine interacting risks into one schedule.
2. Propose the smallest coherent implementation: what changes at each boundary, why it reaches the target callers, why the others keep their contract, and one interleaving that could falsify it.
3. List every **scope addition** beyond the stated requirement (flag, setting, environment variable, table, column, port, abstraction, file format, schedule, hook for a later phase) with the live caller that needs it in this change. Cut each one without a caller; send the rest to the user as one list to approve before implementation.
4. Treat a pre-existing issue found on the way as a risk or a separate proposal until its inclusion is agreed.

A planning-only request yields the baseline specification and commands, not new harnesses or product edits.

## 4. Review and hand off

Write the plan per [plan output](references/plan-output.md), compressed for a small fix. Challenge it against a missed caller, a delayed response, partial success and an environment mismatch.

For a substantive plan, get an **independent review** before implementation: a different model or a fresh agent given the plan and the code, never your conclusions, asked for blockers. Take its blockers into a new plan revision. For example, a fresh reviewer can spot a caller or an interleaving the author stopped seeing.

The handoff carries the plan, the contract, the baseline revision and readiness, approved scope additions, slices and blockers. Implementation in slices runs through `implement-behavior-change`, with `subagent-orchestration` when slices go to separate agents.
