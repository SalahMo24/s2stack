---
name: implement-behavior-change
description: Implement an agreed behaviour change while preserving other callers. Use for fixes, integrations, workers, migrations and shared refactors, especially when writes, external effects or rollout steps can partially succeed. Works with a single implementer.
---

# Implement a behaviour change

Work from the current behaviour contract. If the owner, intended change or preserved callers are unclear, resolve that gap with `plan-behavior-change`. Reuse existing evidence only when the revision, local changes, fixtures and exercised boundary match. Use `verify-behavior-change` to capture the unchanged baseline and demonstrate the intended failure before product edits. If a material case is blocked, isolate the work that depends on it and report the gap.

## Choose a safe unit of work

A local fix is one step. For a larger change, split where a guarantee can be checked independently. For each step name what can now happen, what must still be impossible and the cheapest check that distinguishes them. Keep a single writer by default. Use `subagent-orchestration` for actual handoffs or work that must resume across sessions.

For a mixed-version rollout, reason about each **reachable combination** of readers, writers, stored data and queued work. Start with the oldest supported consumer. Introduce compatibility before producing data it needs. Switch writers only when the installed readers can cope. Retire the old path only with evidence that remaining consumers and rollback no longer need it. If no safe intermediate state exists, keep the change atomic or surface the rollout decision.

If incompatible writes have already landed, check whether rollback can still read them. Identify affected records, queued work and downstream effects by trustworthy version or source evidence. For example, the number 1250 alone cannot tell you whether the writer meant dollars or cents. Flag ambiguous records, identify how to contain further misreads and test reconciliation on isolated examples, including a repeated repair. Report any live risk promptly. Production containment and repair require their own authority.

## Put the guarantee at the last point that can enforce it

Read [boundary design](references/boundary-design.md) for shared data, async work or multiple executable roots. Apply the project's coding conventions. Follow the actual call through the adapter and persistence layer.

| If execution stops here | What must the next attempt know? |
| --- | --- |
| After a read or external wait | Which owner, attempt and revision are still valid at the write? Which competing paths invalidate them? |
| During a multi-record change | Which writes must roll back together? Does each helper use the same transaction? |
| After a remote effect but before its reply | Can the receiver deduplicate or can the caller reconcile? An unknown result alone cannot justify a retry. |
| After local commit but before notification | Is loss permitted? If delivery is required, where can pending work be recovered? |

For example, a render worker that checks the source revision, waits, then saves the whole object can overwrite a replacement. Try replacing the source between check and save. Make publication conditional on the current source in the write, patch only owned fields and check the affected result before emitting a success event. Exercise both a rejected stale completion and a valid completion. A worker that drops every result passes the rejection check alone.

## Verify the actual change

1. Check affected cases after each step with focused development evidence. Inspect unexpected files, generated changes and changes to assertions. Treat skipped checks as unverified. Diagnose unexpected differences before continuing dependent work.
2. If a discovery changes an assumption, trace which cases and dependent steps relied on it. Reopen those cases, preserve the original baseline and revise expectations only with independent evidence and authority. Keep unrelated verified work.
3. On the integrated build run the full comparison and `golden-tests`, including the applicable strength gate and rule 16 review. Share the same run across skills. After fixes rerun affected checks and establish a passing final build. Follow project review and development-test cleanup rules.

Report the final revision or working diff, case verdicts, remaining limits and any rollout condition. Follow user and project permissions for commits, pushes, pull requests and deployment. A verified step requires no automatic commit.
