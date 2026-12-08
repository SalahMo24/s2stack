# Grading and measurement

Reference for [edge-case-triage](../SKILL.md): the three scales, the action-priority table, the
measurement procedure for a bug report, and the repair checklist.

The table follows the shape of the 2019 AIAG-VDA action-priority tables, which replaced the older
risk priority number (severity × occurrence × detection). Multiplying ordinal scales lets a
catastrophic, well-detected failure and a trivial, undetected one reach the same score. A lookup
ordered severity → occurrence → detection keeps severity in charge. The levels and cells below are
this skill's own; adjust them to the project and keep the ordering.

## Scales

### Severity (worst credible outcome of one case, then widened by blast radius)

| Level | Meaning | Typical signs |
| --- | --- | --- |
| S4 Critical | Harm that cannot be taken back, or that the organisation must answer for externally | Money moved or charged wrongly outside the system; personal data or secrets exposed; another user's data readable or writable; a regulatory or contractual obligation breached; source-of-truth data lost |
| S3 High | Wrong state about a person's money, entitlement or access that can still be corrected | Wrong balance, limit, fee or status inside the system; a person blocked from the product's core action; many people affected at once |
| S2 Medium | Degraded but recoverable without a correction | A retry or workaround succeeds; a non-core flow fails for one person; delay without wrong data; a configuration value set wrongly but within enforced bounds and visible in an audit trail |
| S1 Low | Cosmetic or internal inconvenience | Wording, layout, a noisy log, an internal tool needing a second click |

Take the highest level any factor reaches. Raise one level (to at most S4) when the blast radius is
a whole population, tenant or product rather than single cases.

### Occurrence

| Level | Counted failures (bug, transient, expected) | Exposure (adversarial input) |
| --- | --- | --- |
| O3 Frequent | Happens at normal volume in every period, or is still ongoing and growing | Any unauthenticated or any ordinary authenticated caller can trigger it |
| O2 Occasional | Observed in the window; needs specific but real conditions | Needs a privileged role or a specific partner integration |
| O1 Rare | Reachable, not observed in the window, or needs an unusual combination | Needs internal network or operator access |

Unreachable is not O1: it is speculative and leaves the table. A count needs a window, a source
and a date; an estimate is labelled as one.

### Detection (how the failure is noticed today, before any fix)

| Level | Meaning |
| --- | --- |
| D3 Silent | No error, no alert; the affected person may never notice or cannot tell it is wrong |
| D2 Late | Found by a complaint, a support ticket or a periodic reconciliation, after harm accrued |
| D1 Loud | Fails visibly at once: an error to the caller, an alert, a dead-lettered message someone watches |

## Action-priority table

| Severity | Occurrence | D3 Silent | D2 Late | D1 Loud |
| --- | --- | --- | --- | --- |
| S4 | O3 | P1 | P1 | P1 |
| S4 | O2 | P1 | P1 | P1 |
| S4 | O1 | P1 | P1 | P2 |
| S3 | O3 | P1 | P1 | P2 |
| S3 | O2 | P1 | P2 | P2 |
| S3 | O1 | P2 | P2 | P3 |
| S2 | O3 | P2 | P2 | P3 |
| S2 | O2 | P2 | P3 | P3 |
| S2 | O1 | P3 | P3 | P4 |
| S1 | O3 | P3 | P3 | P4 |
| S1 | O2 | P4 | P4 | P4 |
| S1 | O1 | P4 | P4 | P4 |

| Priority | Meaning | Minimum response |
| --- | --- | --- |
| P1 | Act now | Stop new cases first (a fix, or a containment such as disabling the path), then repair and detection. Tell the user at once |
| P2 | Fix in the current cycle | Full response from the ladder; repair and detection planned with it |
| P3 | Schedule | Cheapest adequate rung; detection alone can be enough |
| P4 | Accept and record | Owner, rationale, reopen trigger. No code |

Overrides:

- A case on the always-handle list ([SKILL.md](../SKILL.md) step 7) is handled whatever its cell
  says; the table only sets how fast.
- A bug report is not graded until a predicate matches the reported case. Until then its priority
  is "measure first", not a table cell: defaulting unknowns makes every unconfirmed report P1.
- For a proposed handling, `unknown` occurrence is graded as O2 until measured, and the
  measurement becomes the first task.
- Blast radius that depends on an unmeasured figure is written `unknown` with its measurement,
  like occurrence; do not raise severity on a guess.
- A D3 case with unknown affected population is measured before it is graded below P2.

## Measurement procedure for a bug report

Follow the project's data-access rules throughout: which stores may be read, through which
replica or tool, with what sampling and time limits, and whether to ask before each connection.
Measurement only reads. A query that would be heavy on a large table is sampled or bounded by
time first.

1. **Locate the path.** Reproduce the failure or trace it in code to the exact branch. Output: the
   failure sentence from step 1 of the skill, with `file:line` (only when line numbers are visible
   in opened code; otherwise `file` + symbol), and the date the faulty behaviour began (commit,
   deploy, config change, or "since the feature exists").
   Check first whether the reported path shares code with a path that works; often it does. If
   tracing finds no faulty branch, do not invent one: list candidate mechanisms H1..Hn (races,
   a mismatch with another writer, a stale copy, an expected outcome misread as a bug), each with
   its own predicate, and let measurement pick. "No bug found, here is why the report can arise"
   is a valid outcome.
2. **Write the affected predicate.** A condition, in terms of stored data, that is true for a
   record exactly when it was hit: "records where the stored value differs from the value
   recomputed from its inputs". Test it on the reported case (must match) and on a known-good case
   (must not match). Without a predicate the population cannot be counted or repaired.
   When the predicate spans two stores or services, say which store holds each side and how the
   join is carried (ids from the first query passed into the second).
3. **Occurrence.** For a stated window:
   - denominator: how many times the triggering event happened;
   - numerator: how many of those satisfy the predicate;
   - share = numerator ÷ denominator, and rate = numerator per day or week;
   - trend: is it still happening after the most recent deploy? Is the rate flat, growing, ended?
   When 100 % of trigger events are hit, say so: the bug is the path, not an edge of it.
   Filter large tables by an indexed key first and name the index; bound everything by time.
4. **Affected population.** Count distinct people or accounts and distinct records satisfying the
   predicate since the start date, not only within the window. Note cases that have since
   self-corrected, and cases where later activity was built on the wrong value.
5. **Impact per case.** Quantify the delta: amount of money or entitlement wrong (minimum, median,
   maximum, total), direction (who is disadvantaged), and what it blocked (an action refused, a
   purchase declined, a fee charged). Add the unquantified parts by name: trust, support load,
   regulatory or contractual exposure. Mark regulatory exposure as a question for the right person
   unless the rule is cited.
6. **Detectability.** How was this instance found? Would an existing alert, test or reconciliation
   have caught it? How long did it run unnoticed? Assign D1–D3.
7. **Reversibility.** Can the correct value be recomputed from data that still exists? Has anything
   irreversible been derived from the wrong value (a decline, a charge, a report sent out)? Assign
   recomputable / repairable by hand / irreversible, per part.
8. **Evidence table.** One row per figure: what was measured, the query or log search (text, not
   output dumps), window, source, date run, result, confidence. Figures not measured are listed as
   `unknown` with the query that would produce them.

Then grade (skill step 5) and choose the three-part fix (skill step 6).

## Repair checklist

A correction of existing data is a change with its own failure modes; triage it like one.

- **Population matches.** A dry run selects the same count the measurement found; a difference is
  explained before anything is written.
- **Recompute, do not patch.** Derive the correct value from the source of truth at run time. A
  stored delta applied later is wrong for any record that changed in between.
- **Idempotent.** A second run changes nothing. A partial run can be resumed.
- **Concurrency.** The correction takes the same lock or goes through the same write path as live
  traffic, so it cannot overwrite a concurrent legitimate change.
- **Order.** The code fix ships first, or the repair is repeated after it; otherwise new cases
  appear behind the repair.
- **Bounded.** Batched, rate-limited, with a stop condition and a row-count check per batch.
- **Traceable.** Before and after values kept per record, with the reason, so the repair can be
  audited and reversed.
- **Downstream.** Events, notifications, caches and reports that the correction should or should
  not trigger are listed and decided.
- **Irreversible remainder.** Cases where harm already happened beyond the data (a refused action,
  a charge) are listed for a human decision: communication, compensation, reporting.
- **Authorised.** The user or data owner approves the run; production writes follow the project's
  own procedure.
