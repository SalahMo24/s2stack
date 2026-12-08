# Evidence

The guidance in this skill was settled by two rounds of the `rules-trial` method. Use this file when someone asks why, proposes going back to an ordered flowchart, or wants to add a rule.

## Setup

Writers on a cheaper model each designed a Postgres schema for one flow, with or without a rule set, from an identical spec. Each spec forced the state-placement questions:
- an exclusive lifecycle;
- interruptions that must return the entity to where it was;
- results arriving from outside, sometimes twice or revised;
- a decision gated on several inputs;
- repeatable outbound effects;
- paged work queues with counts;
- history of who did what and why.

Every design's DDL was applied to a fresh Postgres before judging. Two blind judges on different models graded every design on a neutral rubric of eight outcomes: impossible combinations, illegal transitions, one home per fact, information kept, races on the key decision, readability, list fitness and proportionality. The rubric's hard fails cap the score. Every deduction needed a concrete counterexample.

Flows:
- **A:** a back-office approval workflow with officer holds and vendor check results.
- **B:** a bulk batch that plans, applies and notifies per item, with stop and resume.
- **C:** an e-commerce order with payment, fulfilment, holds and refunds.
- **D (held out in round 2):** an insurance claim with document requests, revised external estimates, a freeze, multi-payee payouts and appeals. It is a domain the guide's examples don't use.

## Results (judge 1 / judge 2, 1–10)

| Round | Rule set | A | B | C | D |
|---|---|---|---|---|---|
| 1 | v1: ordered flowchart, "first YES decides" | 6 / 7 | 6 / 6 | 7 / 9 | — |
| 1 | No rules | 8 / 9 | 6 / 5 | 9 / 8 | — |
| 2 | v2: this skill | 9 / 9 | 9 / 8 | 9 / 9 | 9 / 9 |
| 2 | No rules | 6 / 7 | 2 / 4 | 6 / 7 | 4 / 7 |

- **Round 2 reused round 1's no-rule designs for A–C.** The judges scored those identical files about two points lower than in round 1, which reflects drift and anchoring on stronger neighbours. Flow D has a fresh control judged in the same pass, so it is the cleanest comparison: +2.5 to +3.5 for v2. A gain as large on the held-out flow as on the known ones is the evidence that v2 is not fitted to the trial specs.
- Limits: one writer per cell; both judges from one model family; races were reasoned from READ COMMITTED semantics, not executed.

## What the trials showed

- **v1 lost because its own advice was the defect.** It recommended `UPDATE … WHERE … AND NOT EXISTS (open block)` as the single conditional transition. When the guard lives in another table, a concurrent guard insert is never re-checked, so the transition commits while blocked. §3 now names the options and what each costs.
- **"Same transaction" is not a mechanism.** v1 designs left counters and transitions to application code and lost points to designs that used triggers or a single DB function as the write path (S2, §4 row 1).
- **"Trigger only if outside writers exist" was the wrong default.** Real systems have scripts, consoles and backfills. v2 makes DB enforcement the default and states the override.
- **The ordered flowchart hid cross-cutting rules.** Inserts as transitions, cross-parent children, idempotent outbound effects and derived-definition edges belong to no single node. v2 states them as standards (§1) and attacks (§5).
- **What carried over from v1 and scored well:** the named-reason "where is it and what blocks it" query; open questions instead of silent guesses; guard ≠ state; processing mechanics kept out of the lifecycle.
- **Review mode on a real, nearly finished feature** found that it already met most standards. Must-fixes came to about +15/−3 lines (a counter with two meanings, a "done" that was never written as one expression, a stale state-scoped reason), and complexity went flat to down. Refusing triggers paid off only where outside writers touch the tables.

## Open gaps (candidates for v3; trial before adding)

Each is a general failure class that judges still found in v2 designs.

1. Counts over unbounded sets (`GROUP BY` over every row per filter). §4 row 2 covers filters, not counts.
2. A claim must itself be a guarded conditional write that excludes a live lease and an open stop, not just "claim before send".
3. Every non-terminal state needs a reachable exit by some actor. An unfixable blocker looped a batch forever.
4. Per-change history inputs (actor, reason) are supplied on every change, never inherited from `last_change_*` columns.
5. A business rule the spec does not state is an Open question, not a constraint. Two designs invented one.

## Re-testing

Follow `rules-trial`, with these choices:
- Write a dated prediction and a private mapping before any writer runs.
- Writers read only their spec and the rule set.
- Gate each design by applying its SQL to a throwaway Postgres, stubbing external tables the spec doesn't provide.
- Judges get the specs, the rubric, the designs and the frozen gate results.
- Include at least one held-out flow from a domain the skill's examples don't use.
