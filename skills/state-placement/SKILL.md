---
name: state-placement
description: Decide where each piece of entity state lives in a Postgres schema (status value, guard, child table, derived view, cache, work columns, history) and how transitions and decisions stay consistent. Use when designing tables with a lifecycle, adding a status value or flag, or reviewing state-machine SQL and its write paths.
---

# State placement

Settled by two blind trial rounds; evidence, open gaps and how to re-test: [references/evidence.md](references/evidence.md).

**Design:** work through §1–§6 below; done when every §6 deliverable exists and every §5 attack has a named mechanism or labelled promise.

**Review of existing code:** classify every stored piece of state with §2 (table: state → kind → where it lives → keep / move / delete / derive / add mechanism), then run each §5 attack against the real SQL and write paths. A finding needs `file:line` and a concrete misuse path (interleaving, retry, bypassing write, edge); without one it is a preference. Tag each fix ADDS / REMOVES / NEUTRAL code with a line estimate. Done when every piece of state is classified and every attack has been run.

Where a repo rule says the aggregate decides, settle §4 row 1 as a refusing backstop: a trigger or CHECK that rejects illegal moves and never chooses the next state.

For any entity with a lifecycle. Classify each piece of state (§2), meet the standards (§1), settle the trade-offs (§3–4), attack your design (§5), deliver (§6).

## 1. Standards every design meets

**S1. One writable home per fact.** Any other copy is a cache kept by a mechanism (S2). "Finished" counts as a fact: if a work row and the item row can both say it, they will disagree. Prevents: two answers to "what state is it in?".

**S2. Every rule is a mechanism or a labelled promise.** A mechanism holds whoever writes: a constraint (CHECK, FK, unique or exclusion), a generated column, a trigger, or a DB function that is the only write path (direct writes revoked). A promise holds only while every writer remembers: "the app checks", "updated in the same transaction". Prevents: a rule that lasts until the first script, second service or backfill.

**S3. Every way a row enters a state is a transition.** INSERT (allowed initial states only), UPDATE, DELETE (forbid it, or say what it means) and terminal moves all appear in the transition map. Prevents: rows born in a late state; children deleted from under a total.

**S4. A decision sees a consistent view of every input it reads** (§3).

**S5. Children cannot cross parents.** When a row references two things that must share a parent, carry the parent key down and use composite FKs (a seat assignment cannot name a seat on another flight).

**S6. An outbound effect that can be attempted twice is claimed and keyed** (§4, row 5). An inbound event that can arrive twice is deduplicated by its source key (unique constraint).

**S7. Every derived definition (done, full, ready, closed) is one written expression, tested at its edges**: zero children, all children cancelled or reversed, some of many, re-opened. Prevents: entities that never finish, or finish while empty.

**S8. Proportionality.** Every table, column, trigger and index names its reader or its requirement. No name → delete it.

**S9. One value, one meaning; unknowns are asked.** NULL and each enum value mean exactly one thing (not run ≠ not required ≠ waived). When the domain meaning or a cardinality is unknown, choose the conservative named value, and list it under Open questions. Never guess silently.

## 2. Classify each piece of state

List everything someone will ask "is it X?", "where is it?" or "what blocks it?" about. Classify by the test, not the name. An item that passes two tests is two items (a course section's status: the registrar cancelled it = position; it is full = conclusion).

| Kind | Test | Default home |
|---|---|---|
| Lifecycle position | Exactly one at a time, and being there changes which moves are legal | One `status` column, NOT NULL, on the entity's own row. Never derived from history. Two axes that advance independently (ticketing, check-in) get two columns plus a CHECK on impossible pairs |
| Guard | When it clears, the entity is exactly where it was; it can apply in several positions | Not a status value. Column group on the row (`frozen_at, frozen_by, freeze_reason`, all-or-none CHECK) or a child table of open/closed rows. Say in which positions it may be opened |
| Fact owned elsewhere | Another entity's or module's command changes it | Stays with its owner. The transition reads it and records what it relied on (id, version, time) |
| Conclusion | Recomputable now from stored values with no new input | Not stored. One view or function returning named reasons, not a boolean |
| Cache | A stored copy of a conclusion | Only per §4 row 2; kept by a mechanism; a recount query written down |
| Processing mechanics | A business user never sees or acts on it (attempts, lease, next run time) | Work columns or work table, outside `status`, holding no copy of the outcome (S1). "Retries exhausted, a person must act" is a position |
| State-scoped data | Meaningful only in some positions | Column on the same row + CHECK naming those positions |
| History | Who, when, why, in the past | `_at/_by/_reason` columns (reason code from a named set, plus a free-text note); a history table only per §4 row 4 |

## 3. Making a decision see consistent inputs

Under READ COMMITTED each statement reads a snapshot taken when it starts. `UPDATE bed SET status='OCCUPIED' WHERE status='FREE' AND NOT EXISTS (open cleaning hold)` is unsafe when holds live in another table. A concurrent transaction can insert a hold and commit; the update does not see it. Even when the update waits on the row lock, Postgres re-reads only that row's own columns, and the subquery keeps its old snapshot.

This applies to every decision that reads rows it does not update: guards in a child table, "all children done", a fact owned by another module. Name one option per decision:

- **A. Put the fact on the row the decision updates.** Guard columns on the row, or a trigger-kept `open_guard_count` / `version` column that every input write changes; the transition tests that column in its WHERE. Cost: every input write also writes the parent (contention, one more trigger).
- **B. Lock first, check in a later statement.** Every transaction that makes the decision *or changes its inputs* starts with `SELECT … FOR UPDATE` on the parent, then checks. Cost: work on one parent runs one at a time; a promise unless those writers are DB functions or triggers; lock order must be fixed.
- **C. SERIALIZABLE** for every participating transaction, with retry on serialization failure. Cost: retries in every caller; one writer at a lower level breaks it.

Default A when the input reduces to a column ("no open guard", "remaining = 0"). Use B when the decision needs the contents of many rows. Use C only where the codebase already runs serializable with retries.

## 4. Trade-offs and how to settle them

| # | Choice | Default | Override when | Cost of the non-default |
|---|---|---|---|---|
| 1 | DB enforces vs app enforces | DB mechanism for value sets, state-scoped columns, legal from → to, initial state, caches | Both hold: exactly one write path exists and is named (no ops scripts, admin consoles, other services, backfills), and a wrong row is cheap to detect and repair. Then label the promise and give the detection query | DB: hidden logic, slower bulk writes. App: holds only while the override stays true |
| 2 | Compute vs store a conclusion | Compute | A list filters, sorts or counts by it over an unbounded set, or a decision needs it on the row (§3 A). Then store by mechanism, index it, write the recount query. A lazily refreshed copy is for display only, never a decision input | Extra writes, parent contention, drift if bypassed |
| 3 | Guard as columns vs child table | Columns | Several can be open at once (ask whether two of the same kind can) or past ones must be kept | The guard leaves the row: §3 applies |
| 4 | `_at/_by` columns vs history table | Columns | A position can be re-entered, durations or past actors are queried, or audit is required. Append-only, written by mechanism | A table to keep and index |
| 5 | Outbound effect | Before the call, insert a claim row with a unique key per logical effect; send the key; record the outcome on that row | Receiver cannot deduplicate, so a crash leaves the outcome unknown: pick retry (may repeat) or stop for a person (may omit) by which is worse; if unstated, stop and add an Open question | Retry repeats the action; stop needs a person |
| 6 | Terminal move with open guards or unfinished work | Forbid the move; forbid opening guards or adding work afterwards | The business requires the move to always succeed (cancel): the same mechanism closes them, recording the move as closer | Auto-close can hide why something was blocked |

## 5. Attack your design before delivering

For each, write what stops it: a mechanism or a labelled promise. "Nothing" means redesign.

1. **Two at once.** Interleave every pair: transition × transition, transition × guard write, transition × input change. Which statement blocks or fails?
2. **Again.** Run each command and worker step twice. Crash between an outbound effect and recording it.
3. **Bypass.** From a SQL console: set `status` to anything; INSERT in a late state; DELETE a child; edit a cached total.
4. **Terminal.** Enter each terminal position with a guard open, work in flight, a child pending. Then open a guard or add a child afterwards.
5. **Edges.** Evaluate each derived definition at the S7 edges.
6. **Map against constraints.** Walk every transition row through every CHECK; a contradiction is a bug in one of them.
7. **Cross-parent.** Insert a child that references a sibling parent's row.
8. **Readers.** For each list or queue, name the index serving its filter. For each table, column and trigger, name its reader.
9. **Guesses.** Any assumed meaning missing from Open questions.

## 6. Deliver

DDL; transition map including inserts, deletes and terminal moves; enforcement table (rule → mechanism or labelled promise; decision → §3 option); one query answering "where is it and what blocks it" with named reasons; Open questions.
