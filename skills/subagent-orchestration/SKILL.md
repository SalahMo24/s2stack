---
name: subagent-orchestration
description: Coordinate authorised delegation or resume a multi-session change. Use when writers share contracts, resources or generated outputs, or when earlier results may be stale. Skip for a self-contained implementation or a standalone review.
---

# Coordinate handoffs and integration

The lead owns the integrated result. Use direct implementation for tightly coupled changes. A fresh reviewer can challenge a design without taking over implementation. Respect the user's and project's permissions for delegation, external actions and git operations.

## Decide what can run together

For each proposed handoff identify the guarantee, input revision, prerequisites, write scope and shared resources. Choose the least coordination that protects the result.

| Situation | Decision |
| --- | --- |
| Two steps must change together to keep the system valid | Keep one owner and verify together |
| Producer and consumer need an unsettled interface | Agree on examples and compatibility first. Assign one owner for the shared definition |
| Independent edits share a lockfile, generator, migration sequence, database or port | Isolate the resource or serialise that part. Give shared outputs one writer |
| Independent work with stable inputs and isolated outputs | Delegate in parallel when authorised |
| Work spans sessions without multiple writers | Use the [resume record](references/progress-template.md) and skip dispatch |

Separate directories alone cannot establish independence. For example, an API writer and a worker writer can edit separate files while disagreeing on whether omitted retries mean zero or the default. Give both the same wire examples, then run a message from the actual producer through the actual consumer.

## Dispatch and accept

1. Capture the starting revision and existing local edits. Establish the behaviour baseline before writers change it. Use the existing plan and contract. Give each writer a [bounded brief](references/brief-template.md) with the same contract revision. Assign golden expectations from requirements independently of implementation where possible.
2. Track who can write each shared resource. Before reassigning interrupted work confirm the prior writer has stopped, inspect partial changes and preserve unrelated edits. An unanswered message does not release ownership. While waiting, use a stable snapshot for read-only investigation and label its revision.
3. Accept work only after the lead [checks the actual result](references/slice-verification.md). If an upstream assumption changes, pause affected dependants, update the contract or brief and repeat invalidated checks. Continue independent work.
4. Test the join between steps on the combined build. Two passing checks against separate fakes cannot establish compatibility. Record which inputs and integrated revision the evidence covers.

## Close or resume

Use the [review guide](references/reviews.md) to reuse independent reviews and handle findings. Share one integrated run with `implement-behavior-change` and `verify-behavior-change`. Include the full golden suite, applicable strength gate and [rule 16 design review](../golden-tests/references/design-review.md). Recheck the final candidate after changes.

At an interruption or handoff, update the resume record in the project's existing notes. A new lead must be able to identify unfinished writes, recover the last trustworthy result and choose the next safe action. At completion report verified cases, unresolved risks and the actual repository state. Commit or publish only as authorised.
