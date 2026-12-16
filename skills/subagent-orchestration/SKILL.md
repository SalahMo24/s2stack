---
name: subagent-orchestration
description: Coordinate authorised delegation or resume a multi-session change. Use when writers share contracts, resources or generated outputs, or when earlier results may be stale. Do NOT use for planning (plan-behavior-change), a self-contained change (implement-behavior-change) or diff review alone (code-style-review).
---

# Coordinate handoffs and integration

The lead owns the integrated result. Use direct implementation for tightly coupled changes. A fresh reviewer can challenge a design without taking over implementation. Respect the user's and project's permissions for delegation, external actions and git operations.

When revising safeguards, retain the failure each one prevents. Remove a safeguard only with evidence of equivalent protection or an explicit decision to accept the risk. See the [workflow trial](references/workflow-trial.md) for what was exercised and what remains untested.

## Decide what can run together

For each proposed handoff identify the guarantee, input revision, prerequisites, write scope and shared resources. Record ownership in the [plan folder](../plan-behavior-change/references/plan-output.md#plan-folder).

| Situation | Decision |
| --- | --- |
| Two steps must change together to keep the system valid | Keep one owner and verify together |
| Producer and consumer need an unsettled interface | Agree on examples and compatibility first. Assign one owner for the shared definition |
| Independent edits share a lockfile, generator, migration sequence, database or port | Isolate the resource or serialise that part. Give shared outputs one writer |
| Independent work with stable inputs and isolated outputs | Delegate in parallel when authorised |
| Work spans sessions without multiple writers | Use the [resume record](references/progress-template.md) and skip dispatch |

Separate directories alone cannot establish independence. For example, an API writer and a worker writer can edit separate files while disagreeing on whether omitted retries mean zero or the default. Give both the same wire examples, then run a message from the actual producer through the actual consumer.

**Done when** every step has an owner, prerequisites, exclusive write scope, resource allocation and a decisive check.

## Dispatch and accept

1. Capture the starting revision and existing local edits. Establish the behaviour baseline before writers change it. Use the existing plan and contract. Give each writer a [bounded brief](references/brief-template.md) with the same contract revision and the [writer safeguards](references/brief-template.md#writer-safeguards). Assign golden expectations from requirements independently of implementation where possible.
2. Track who can write each shared resource. Before reassigning interrupted work confirm the prior writer has stopped, inspect partial changes and preserve unrelated edits. An unanswered message does not release ownership. While waiting, use a stable snapshot for read-only investigation and label its revision.
3. Accept work only after the lead [checks the actual result](references/slice-verification.md). If an upstream assumption changes, pause affected dependants, update the contract or brief and repeat invalidated checks. Continue independent work.
4. Test the join between steps on the combined build. Two passing checks against separate fakes cannot establish compatibility. Record which inputs and integrated revision the evidence covers.

**Done when** the lead has reconciled each writer report with the actual diff, checks and integrated behaviour. Do not start dependent work on an unverified result.

## Background work

- Process notifications in arrival order and match each to its assignment and revision. Until a result arrives report only the known status. Late results cannot supersede a newer assignment.
- Run long-lived servers in a user-visible terminal when supported. Otherwise give the user a visible process handle and stop instructions. Before heavy runs check relevant ports, processes, containers and volumes for conflicts. Identify ownership and obtain permission before clearing unfamiliar resources.

## Close or resume

Use the [review guide](references/reviews.md) to reuse independent reviews and handle findings. Share one integrated run with `implement-behavior-change` and `verify-behavior-change`. Include the full golden suite, applicable strength gate and [final design review](../golden-tests/references/design-review.md). Recheck the final candidate after changes.

At an interruption or handoff, update the resume record in the project's existing notes. A new lead must be able to identify unfinished writes, recover the last trustworthy result and choose the next safe action. At completion report verified cases, unresolved risks and the actual repository state. Commit or publish only as authorised.

**Done when** the integrated revision has passing evidence and resolved reviews, or a handoff records the last verified state, remaining risks and next safe action. An interrupted handoff is incomplete work.
