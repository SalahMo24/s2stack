---
name: verify-behavior-change
description: Capture what the unchanged code does before product edits, then re-run the same capture on the candidate and give every behaviour contract case a verdict (same, intended difference, unexpected difference). Owns the behaviour contract format and picks the cheapest evidence per guarantee. Use for behaviour changes, refactors and verification audits. Not a request to run every test tier; for which tests get merged use golden-tests; for planning the change use plan-behavior-change.
---

# Verify a behaviour change

Verification starts before coding, checks each slice cheaply, and proves the whole change once at the end. This skill owns the [behaviour contract](references/behavior-contract.md) shared by planning and implementation. Read [baseline and differential verification](references/baseline-and-differential.md) when building a harness, comparing revisions or qualifying an oracle.

## 1. Capture the baseline on the unchanged revision

1. Select essential cases from the contract's invariants and affected callers. Each uses a **failure witness**: values that expose the risk. Default or empty fixtures hide accidental clearing and source mixing.
2. Inventory existing tests, smoke runners, fixtures and harnesses. Reuse those whose inputs, build and exercised boundary match; an old report is not current evidence.
3. Run the capture on the unchanged revision in isolated infrastructure with deterministic inputs. Record revision, inputs, configuration, observations and run metadata. Capture business outcomes, persisted state and effects, not only a success status.
4. Where the baseline contradicts the plan's description of a case (what it actually does, or what proves it), fix the contract as a **contract revision** with the reason. Expected outcomes never change silently. For example, the baseline may show that a case the plan calls "rejected" is in fact accepted and logged.
5. For an intended change, add a focused acceptance check that fails on the baseline for the intended reason. A broken harness or missing fixture is not a useful red.
6. For a new or untrusted harness or oracle, prove it detects a relevant wrong outcome once (a **detection control**), then restore the source.

Done when every essential case has a recorded baseline observation on a named revision.

## 2. Pick the cheapest evidence that proves each guarantee

| Asset | Proves |
| --- | --- |
| Unit | Pure decisions, normalisation, precedence, arithmetic, boundary values |
| Integration | Real persistence, constraints, transactions and locks, routing, wiring, wire contracts |
| End-to-end | An important multi-component journey, async progression, compatibility, recovery |
| Smoke | A bounded set of critical entry-point outcomes with decisive assertions |
| Harness | Repeatable setup, controlled inputs, faults and interleavings over the real code |
| Oracle | Expected outcomes derived from the business contract, never a copy of candidate logic |

This table selects **development evidence**. Which tests get merged follows `golden-tests`: contract cases become golden scenarios; baseline and candidate captures stay development evidence. Internal call counts alone never establish a regression.

## 3. Verdict per case

After each slice, give a verdict only to the cases that slice touches, using the cheapest development evidence (unit, integration, a focused capture). The full capture and the golden suite run once, on the finished candidate (section 4). Re-run the capture on the candidate with reset, equivalent inputs. Give each case exactly one **verdict**:

- `same`: the candidate matches the baseline.
- `intended difference (ID)`: the difference is the one the named intended-change case specifies, and matches its expected outcome.
- `unexpected difference`: anything else. **Stop and report** it with both observations; diagnose source, fixture, environment, code or contract before touching an expectation.

A case that did not run, was skipped or was interrupted is `blocked` or `unknown`, never a pass. If code changed during a run, the run is stale; re-run the affected cases. Await async results with a bounded observable condition, never a fixed sleep. Exercise locks with real concurrent connections.

## 4. Final evidence

Run the full capture and the golden suite once, on the final build; this is the black-box proof of the change. Report baseline and candidate revisions, contract revision, per-case verdicts, coverage limits, detection-control evidence, commands and blockers. Pass means the right case ran against the right artifact and its assertion held; a documented unverified case is not a pass and not a production sign-off.

Keep observations, comparisons and the capture scripts that produced them in the [plan folder](../plan-behavior-change/references/plan-output.md#plan-folder): it is merged with the feature as evidence, and CI never runs it. Development test code lives only on the feature branch and is deleted before merge (`golden-tests` rule 2). Remove a test only when its invariant has a demonstrated surviving home or the behaviour is explicitly retired.
