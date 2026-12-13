# Baseline and differential verification

Read when creating or reusing a baseline harness, comparing revisions or qualifying an oracle. After each slice, run only the cases that slice touches; the full capture runs once, on the finished candidate.

## 1. Useful coverage before editing

Map each relevant invariant and caller to the cheapest sufficient check. A harness is orchestration and fault control, not another test tier; a smoke suite is a focused selection, not proof of every journey. An oracle models expected results, not transactions or remote delivery unless those are actually observed.

Reuse fixtures, schema provisioning and the real entry points. Add a case only for a distinct outcome, boundary or known failure mechanism; test count is not a goal. Keep independent false / zero / empty cases that other filters could mask. Choose inputs or schedules where a plausible wrong implementation produces a different meaningful result. Follow normalised values through comparison, serialisation and persistence when those boundaries matter. Avoid Cartesian matrices of unrelated values.

Capture the baseline before product edits, on the unchanged revision, with isolated deterministic data. For a planning-only request, write the specification and commands without running them. Before reusing an earlier capture, check its revision and inputs still match.

## 2. A trustworthy runner

Record source revision and dirty patch, fixture, schema and config fingerprints, selected case IDs, start and end time, commands, results and runner limits. If code changes while evidence is collected, mark the run stale and re-run the affected cases. Helper files must exist in the reported checkout; a file only on your machine is not reproducible evidence.

Required cases must be discovered, execute as intended and pass. Fail the aggregate on a failed child, an absent case, an invalid report, an interrupted run or a skipped prerequisite. Report optional cases separately. Infrastructure failure is never green, and a test that fails to load is not evidence of a product bug.

**Detection control:** when a new runner or oracle, or a critical assertion of uncertain sensitivity, needs qualifying, inject a representative wrong outcome (remove an ownership check, return the wrong state, drop a transactional effect, supply a stale build, skip a required case, force a child to exit non-zero) and prove the check fails. Do it in an isolated checkout or a reversible patch, restore the source, and label the result separately.

## 3. Independent expectations

Write expected outcomes from requirements before the candidate exists. Prefer a small reviewed decision or transition table with explicit expected fields. Implementing the same algorithm twice and comparing is not independent correctness. Assert outcomes and effects; a harmless internal retry or call-count difference is not a defect.

Equality between baseline and candidate can preserve a shared bug, so intended changes are checked against their independently specified outcomes too. Property checks help pure normalisation, ordering and transition logic with deterministic seeds and minimal failing examples; add a property-testing dependency only when justified.

## 4. The comparison loop

1. Reset equivalent isolated inputs before each run; account for state changes, expiry, clocks and provider assignment. An earlier run's writes never define the next run's expectation.
2. Run baseline and candidate through the same real boundary, with the same capture.
3. For async work, wait on the resulting state, job or event within a bound. For races, use barriers or locks and independent connections, not repeated sleeps.
4. Compare business result, returned fields, persisted state, history, actors and relevant effects. Normalise only named incidental fields (generated IDs, timestamps).
5. Give each case its verdict: `same`, `intended difference (ID)` or `unexpected difference`. On an unexpected difference, stop and report both observations; diagnose before editing any expectation. A changed environment, wrong fixture or stale artifact can invalidate the comparison; re-run only what that discovery made uncertain.

Worked shape of a verdict table:

| ID | Baseline | Candidate | Verdict |
| --- | --- | --- | --- |
| P1 | 200, record v3, 1 event | 200, record v3, 1 event | `same` |
| C2 | stale write committed | rejected as stale, record unchanged | `intended difference (C2)` |
| P4 | field `note` kept | field `note` cleared | `unexpected difference`: stop |

## 5. Keep assets, finalise evidence

Baseline and candidate observations, comparisons, oracle tables and the capture scripts that produced them are **evidence**. Keep them in the [plan folder](../../plan-behavior-change/references/plan-output.md#plan-folder) with commands and metadata, not in a temp directory that gets wiped. The plan folder is merged with the feature; say plainly that nothing in it runs in CI. It holds no test code: development tests (assertion-bearing specs written to build or check the change) live only on the feature branch and are deleted before merge. Tests that get merged follow `golden-tests`: each essential contract case becomes a black-box golden scenario.

For final validation, rebuild and type-check the affected code and tests and run the required suites. Check CI discovery when you add or change test projects, selectors or runners. A larger end-to-end or provider rehearsal is outstanding until executed. Production readiness never follows from a stubbed provider, a schema-only test, sampled logs or an overall green count.

Before deleting or consolidating a test, record its unique invariant and the surviving assertion. If that assertion is new, show it detects the relevant wrong outcome. Removing a scenario because its behaviour is retired needs that retirement decision, not just a passing replacement suite.
