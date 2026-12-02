# Strength gate

Run for larger changes (a new area, a rewrite, a migration of an existing suite). It answers two questions: does the suite catch realistic bugs, and does it survive a behaviour-preserving refactor? Both must pass; a perfect bug score with a failed refactor is a false signal, because a suite that pins the implementation catches every bug by breaking on every change.

For comparing whole rule sets (several suites written under different rules, judged blind), use the sibling skill `rules-trial`; this is the single-suite version.

## Setup

1. **Independent seeder.** A separate agent or person who has not seen the tests reads the implementation and the spec and writes:
   - 10–15 **seeded bugs**, each a small realistic diff of the kind that ships: off-by-one on a limit, wrong reason code, missing fault handling on one operation, write skipped after a read, field cleared instead of kept, secret written to a log, redirect followed, timeout ignored. Each bug gets an ID and one line saying which promise it breaks.
   - one **rename-only refactor**: rename internal functions, types, files and log messages, reorder internal modules, split or merge internal helpers; public behaviour identical.
   The seeder never sees the tests, so bugs are not chosen to match them.
2. **Variants side by side.** Keep each variant as a full copy or a patch: `impl/original`, `impl/bug-01` … `impl/bug-15`, `impl/refactor`.
3. **Select by environment variable.** The golden harness starts whichever implementation `IMPL` names (for example `IMPL=bug-07`), defaulting to the original. The suite itself never changes between runs.

## Run

```sh
for v in original refactor bug-01 bug-02 ...; do
  IMPL=$v <your golden test command> --reporter=json > results/$v.json
done
```

Then tabulate:

| Variant | Failing scenarios | Verdict |
|---------|-------------------|---------|
| original | 0 | must be 0 |
| refactor | 0 | must be 0 |
| bug-01 | ORD-002, ORD-003 | killed |
| bug-07 | ORD-005 | killed by one: review |
| bug-11 | (none) | survived |

## Pass criteria

- `original`: zero failures.
- `refactor`: **zero failures.** Every refactor failure names a test that restates the code: fix the test (it asserts wording, internals, call counts or imports an internal path), never the refactor.
- Every seeded bug turns at least one scenario red.
- **Single-kill bugs get a second look:** is the one row asserting the real promise, or catching the bug by accident (for example through an unrelated field)? Add a row that targets the promise directly when the kill was incidental.

## When a bug survives

Classify the miss; each class has a different fix:

- **Scenario selection**: no row exercises that input (a boundary, a field × action cell, one operation's fault). Add the row; walk `coverage-checklist.md` again for the same class.
- **Fake fidelity**: the fake cannot produce the condition (a global on/off switch where the bug needs "read succeeds, write fails"). Make the fake fail per operation.
- **Spec ambiguity**: the row asserts "A or B" or "is defined", so the bug's output still passes. Narrow the spec, then pin one outcome.

Record kills, refactor failures and fixes with the change, so the next run can compare.
