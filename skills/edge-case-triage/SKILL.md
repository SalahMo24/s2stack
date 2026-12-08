---
name: edge-case-triage
description: >
  Triage an edge case, failure mode, guardrail or bug report: decide whether code should handle it
  at all, which response fits and which layer owns it, and for a reported bug measure and grade it
  (occurrence, impact, detectability, reversibility, affected population) to set priority and the
  fix. Works in any repository or stack. Use before adding a check, validation, retry, fallback,
  flag or guard nobody asked for; when asked "should I handle this case", "is this guardrail worth
  it", "what if X happens"; when asked to "grade this bug" or "prioritise this bug report"; and
  when a review comment asks for more defensive code. Do NOT use to find the root cause of a
  reported issue (use the project's debugging skill), to plan or verify
  the change that follows (plan-behavior-change, verify-behavior-change), to style-review a diff
  (code-style-review), or for a live outage (the project's incident skill).
argument-hint: "<edge case, proposed guardrail, or bug report>"
---

# Edge-case triage

Every handling of a failure costs code, states, tests and review attention, and every unhandled
real failure costs someone something. This skill decides which side a case falls on, with
evidence, and leaves a short decision record.

Two entries, one procedure:

- **Proposed handling** (a check, guard, retry, fallback, flag, extra state — yours or a
  reviewer's): run steps 1–8. When reviewing a proposed fix for an existing issue, grade the
  underlying issue once, state in one line why the proposal is worse or unnecessary, and recommend
  the replacement — write one record, not two.
- **Bug report** (the failure already happened): load the
  [measurement procedure](references/grading.md#measurement-procedure-for-a-bug-report) first, then
  run steps 4–8. The fix has three parts (step 6).

## Procedure

1. **Name the failure.** One sentence: "When `<trigger>`, `<component>` does `<wrong thing>`, so
   `<who>` gets `<harm>`." A guard whose sentence cannot be completed with a concrete trigger and
   harm is **speculative**: go to step 8 and record it as not added.
2. **Show it is reachable.** Give the path from a real entry point to the failure: `file:line`
   (only when line numbers are visible in opened code; otherwise `file` + symbol/function name),
   an observed event, or a failing test. Three outcomes: *reachable today*, *reachable only
   after a change nobody has asked for* (speculative), *unreachable* (speculative). For input an
   outside caller controls, reachable means "any caller can send it", however rare honest traffic
   makes it.
3. **Look for existing cover.** Check, in this order, whether something already prevents or
   contains it: a type or parser at the boundary, upstream validation, a database constraint, the
   transaction the code runs in, a lock, an idempotency key, the retry/dead-letter policy of the
   runner. Cite the cover (`file:line` if visible, otherwise `file` + symbol, or constraint name).
   Covered for every writer → add nothing. Covered only for this code path while other writers
   exist → the cover is a promise; note it.
4. **Classify the kind.** The kind selects the response; a rule borrowed from the wrong kind is
   the usual mistake. Take the kind whose Test a stated or observed fact meets, and name that
   fact. Ground every claim in the code or report: if no second writer or crash path is observed,
   leave it out.

   | Kind | Test | Default response |
   | --- | --- | --- |
   | Broken invariant | Only a bug in our own code or data can produce it | Throw an invariant error that fails this one request or task, rolls back, is logged and alerted. Never swallowed, never a default value |
   | Expected outcome | A correct system produces it in normal use (bad input, decline, rule not met, not found) | A value in the return type with explicit handling and a useful message; no crash, no alert |
   | Adversarial input | Someone can choose the input to cause it | Check on every access, at the layer that knows the object and the actor. Fail closed. Rarity is not an argument |
   | Concurrent or duplicate delivery | Two requests, retries or callbacks can race or repeat on the same entity or effect | Idempotency key plus atomic conditional update or DB unique constraint; return duplicate as an expected outcome |
   | Transient infrastructure | Retrying the same call later can succeed | Timeout, bounded retry with backoff, then dead-letter or escalate. Count it against availability targets |
   | Effect-then-crash | A crash between an external effect (payment, message, vendor call) and its local record can separate them | Record intent before acting, idempotency key sent to the receiver, outcome recorded, reconciliation for unknown outcomes. No framework supplies this |
   | Speculative | Steps 1–3 found no trigger, no path, or full cover | Add nothing. Mention it to the user as an option when the harm would be severe |

5. **Grade it.** Severity first, then occurrence, then detection, read off the
   [action-priority table](references/grading.md#action-priority-table) — a lookup, never a
   product of scores. Silent, about money and hard to reverse outranks frequent, loud and
   harmless. Occurrence is a count at real volume over a stated window, or exposure for
   adversarial input; an unmeasured occurrence is written `unknown`, with how to measure it.
   Quote the cell you read, e.g. `S2/O1/D1 → P4`, and use that priority; if you disagree with
   the cell, say so and why rather than quoting a different result.
6. **Choose the response and its owner.** Take the first rung of the ladder that is adequate:

   1. **Eliminate by design**: a type, a database constraint, a state machine that cannot express
      the bad state.
   2. **Reject at the boundary**: parse untrusted input once, where it enters; reject loudly with a
      useful error.
   3. **Assert and fail closed** inside the boundary, for broken invariants.
   4. **Handle and recover**: idempotency, bounded retries, compensation.
   5. **Detect and repair**: metric, alert or reconciliation query, plus a manual or scripted
      correction.
   6. **Accept and record**: owner, rationale, the trigger that reopens the decision.

   One owner per check:

   | What | Owner |
   | --- | --- |
   | Shape and format of outside input | The trust boundary (HTTP handler, event consumer, DB read of legacy rows, vendor response) |
   | A state-transition or business rule of one entity | The code that owns that entity's state |
   | An invariant that concurrent requests or multiple writers can break | The database |
   | "May this actor touch this object?" | The service that knows object ownership, even behind a gateway |
   | A repeat of a check in a second layer | Only across a security boundary, where the second layer knows something the first cannot |

   A bug report gets three parts, each with its own owner and done-condition: **stop** new cases
   (code), **repair** existing cases, **detect** recurrence (metric, alert or reconciliation).
   Repair starts as a count from the affected predicate; while zero or unmeasured, the measurement
   is the repair (see [repair checklist](references/grading.md#repair-checklist) once non-zero).
7. **Weigh the cost.** List what the response adds: lines, new states or statuses, new failure
   paths of its own, tests, coupling, what a reader must now understand. When the cost exceeds the
   graded harm, move down the ladder to rung 5 or 6. The **always-handle list** is exempt from
   this trade: object-level authorization, injection, secrets and personal-data exposure,
   correctness and idempotency of money movement.
8. **Write the decision record** in the [form the outcome selects](#decision-record). Anything
   beyond the task's agreed scope — a new flag, table, state, port, guard or hook for a later
   phase — goes to the user as an option with its record, and is built after they agree.

Done when every field of the chosen form rests on a fact you can cite (code, a figure you were
given, an observation) or reads `unknown` with the measurement that would settle it. A kind,
another writer, an existing cover or a count that you inferred is labelled as an assumption.

## Check the environment before borrowing a rule

"Let it crash", "assert in production", "spend the error budget", "make illegal states
unrepresentable", "be liberal in what you accept", "you aren't gonna need it" each mean "in
environment X, do Y". Before applying one, name the recovery it assumes and point to where this
system provides it:

- Crash or throw assumes **rollback and a clean restart**. A request inside one database
  transaction has that. It stops at the first external call: an effect already sent is not undone.
- Retry assumes the operation is **idempotent** and the fault is **transient**. A deterministic
  bug retried is the same failure N times; a non-idempotent effect retried is a duplicate.
- An error budget assumes failures are **many, small, alike and retryable**. A wrong balance, a
  double charge or a data exposure is none of those.
- Types assume **every writer passes through them**. Other services, scripts, old rows and
  concurrent requests do not.

Origins, enabling assumptions and what transfers:
[schools and their context](references/schools-and-context.md). Read it when a rule is being cited
for or against handling a case.

## Decision record

State each fact once. Output either the decision record alone, or — when asked to reply to a
person or PR — the short reply alone (carrying decision, key numbers and reopen trigger), never
both. Omit extra Severity/Priority summaries.

The outcome selects the form. Keep short forms flat: 1–2 short sentences per bullet, no
paragraphs, no sub-bullets:

| Outcome | Form |
| --- | --- |
| Speculative, or removing speculative code | **3-line form** (~60 words max) |
| No code to build at P3–P4 (accepted, declined proposal, or rejecting a bad PR with no replacement — even if the rejected PR carried P1–P2 risk) | **5-line form** (~150 words max) |
| Unconfirmed bug report (no predicate matched yet) | **Measure-first form** |
| Code built, or confirmed P1–P2 | **Compact full record** |

**3-line form** (speculative):

```markdown
### Edge-case decision: <short name>
- Failure: <one sentence, or "none reachable today — imagined: …">
- Searched: <writers/paths checked and existing cover found>
- Decision: not added (reopen when <concrete trigger>)
```

**5-line form** (no code at P3–P4, accepted, or rejected proposal):

```markdown
### Edge-case decision: <short name>
- Failure: When <trigger>, <component> does <wrong thing>, so <who> gets <harm>.
- Existing cover: <what already bounds, catches or prevents it; note if unverified>
- Grade: <S#/O#/D# → P#> — <one-line justification of severity, rate/exposure, detection>
- Decision: <not added | accepted | remove> — <one-line cost-vs-harm reason; owner>
- Reopen when: <concrete measurable trigger(s) in one line>
```

**Measure-first form** (unconfirmed bug report):

```markdown
### Edge-case decision: <short name>
- Reported symptom & path checked: <what was reported; shared or checked paths, naming file + symbol>
- Grade: measure first (no table cell until a predicate matches the reported case)
- Hypotheses & predicates: <H1..Hn, each with a read-only predicate on stored data to test on the reported case first, then population>
- Action now: run the measurements above; no code fix or repair until a hypothesis is confirmed (unless a change is free and harmless)
```

**Compact full record** (built, or confirmed P1–P2):

```markdown
### Edge-case decision: <short name>
- Failure: When <trigger>, <component> does <wrong thing>, so <who> gets <harm>.
- Reachable & cover: <today | only after <change>> (<path/event>); cover: <mechanism + ref, or none (searched: …)>
- Kind: <kind> — <stated/observed fact meeting its Test>
- Grade: <S#/O#/D# → P#> — <harm/money/blast radius; count/window/source or exposure; how noticed; reversibility>
- Decision & owner: <ladder rung + what is built> — owned by <layer and file>
- Cost: <lines, states, tests, coupling>
- Bug report only — Stop: <…> · Repair: <count or predicate; method once non-zero> · Detect: <…>
```

## Examples

[Worked examples](references/worked-examples.md): a 3-line speculative guardrail, a 5-line P4
accept, a silent money bug graded and fixed in three parts, an object-level authorization gap,
and a transient vendor failure.

Why the record forms, the measure-first rule and the kind table look the way they do:
[evidence](references/evidence.md).
