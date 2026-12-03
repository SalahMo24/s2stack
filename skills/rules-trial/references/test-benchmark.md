# Test-strategy benchmark

For a trial between test strategies (unit-heavy layers, black-box scenarios, golden scenarios plus decision tables, …) the judge's opinion is not enough. Measure what a suite is for: does it fail on real bugs, and does it keep passing when behaviour is preserved?

## Harness layout

```text
trial/
  SPEC.md                 the behaviour contract (see spec-template.md)
  impl/src/               ONE implementation, fixed for the whole trial
    index.ts              public entry: the only names a caller outside the module may rely on
  variants/
    MUTANTS.md            private key: id, file:line, change, requirement broken (lead only)
    mutant-01/ ...        full copy of impl/src with one change each
    refactor/             full copy, rename/move only, same public entry
    rewrite/              full copy, every choice the spec leaves open made differently
    check.sh              type-checks one variant in isolation
  suites/
    suite-1/ ...          one per strategy, anonymised; each with NOTES.md
  test-runner.config      selects the implementation by environment variable
  matrix.tsv              results, one row per (suite, variant)
  MAPPING.private         suite-N -> strategy (lead only)
```

Write the implementation first (or take a writer's module from a conventions trial). It must pass the spec as you understand it; the suites are measured against it.

## Implementation selected by an environment variable

Suites import the module under test through an alias, never a relative path. The runner config resolves the alias to `IMPL_ROOT`, defaulting to the base. Example for Jest:

```js
// IMPL_ROOT selects the implementation under test (base, a mutant, or the refactor).
const path = require('path');
const impl = process.env.IMPL_ROOT
  ? path.resolve(process.env.IMPL_ROOT)
  : path.join(__dirname, 'impl/src');

module.exports = {
  rootDir: __dirname,
  testEnvironment: 'node',
  testMatch: ['<rootDir>/suites/**/*.test.ts'],
  transform: { '^.+\\.ts$': ['ts-jest', { isolatedModules: true, diagnostics: false }] },
  moduleNameMapper: {
    '^@impl/(.*)\\.js$': impl + '/$1',
    '^@impl/(.*)$': impl + '/$1',
  },
  testTimeout: 20000,
};
```

Other stacks: a path override in the test runner (pytest `PYTHONPATH`/`conftest.py`, Go build tags or a `replace` directive, a Gradle source-set property) does the same job. What matters is that a suite cannot tell which variant it is running against.

Tell suite writers: import from `@impl/index` for the public API. Whether a suite also imports internal files is part of what the refactor measures; do not forbid it unless "public API only" is itself the strategy under trial.

## Mutant and refactor author

An independent agent that never sees the suites (and the suite writers never see the mutants). Run it before or in parallel with the suite writers.

```text
You create a private benchmark for test suites. Read SPEC.md and impl/src/ under <abs path>.
Do not read or list <abs path>/suites/.

1. Seed 10-15 realistic bugs. Each is a full copy of impl/src/ in variants/mutant-NN/
   with exactly one change that breaks a requirement stated in SPEC.md. Prefer the bugs a
   careful developer actually ships: an off-by-one bound, a status code moved to the wrong
   class, a timeout no longer combined with the caller's cancel, a size check that only
   trusts the declared length, an unguarded call to a store that can fail, a unit mix-up
   (seconds vs milliseconds), a secret added to a log line, an absent field made required
   in the schema, a "clear" that sets a different state. Cover every part of the spec;
   at most two mutants per requirement.
2. Write one spec-valid rewrite in variants/rewrite/: change every choice SPEC.md leaves open
   (field order in lists, extra response fields, a stored format with a migration, statuses the
   spec does not fix). Same public entry and exported names.
3. Write one behaviour-preserving refactor in variants/refactor/: same public entry file,
   same exported names; move code into new files and folders, rename every internal
   function, type and file, split large functions. Keep log messages, error messages and
   stored formats byte-identical.
4. Verify each variant: it type-checks (variants/check.sh <dir>), and a private
   differential scenario run (written outside suites/, deleted or kept outside suites/
   after) shows each mutant's observable output differs from base and the refactor's
   output is identical to base, and the rewrite differs only in choices the spec leaves open.
   Replace any mutant that is not observable.
5. Write variants/MUTANTS.md: a table of id, base file:line, change, spec requirement
   broken; then a section listing every rename and move in the refactor; then a section
   listing every open choice the rewrite made differently, with the spec line that leaves
   it open.

Done when every mutant compiles and is observable, the refactor is observably identical,
the rewrite differs only in choices the spec leaves open, and MUTANTS.md is complete. Report the table.
```

A mutant that no spec requirement forbids measures the suite's coupling, not its strength; drop it. A mutant that compiles but cannot be observed through the public entry is unkillable by any black-box suite; drop it too.

## Suite writers

One agent per strategy, same as the conventions writers: spec plus that strategy's rules inlined, anonymised folder `suites/suite-N/`, a size cap shared by all, and a `NOTES.md` stating covered, not covered, coupling forced by the spec, and spec ambiguities. Done when the suite passes against base with zero failures.

## Run loop

Run every suite against base, each mutant, the refactor and the rewrite. Record killed (any test failed), failing test files on the refactor and the rewrite, test count, run time and exit code. Shell snippet for Jest; adapt the command and JSON fields to your runner:

```sh
#!/bin/sh
set -u
T=/abs/path/to/trial
cd "$T" && mkdir -p .runs || exit 1
printf 'suite\tvariant\tfailed_tests\ttotal_tests\tfailed_files\ttotal_files\tsecs\texit\n' > matrix.tsv
for s in suites/suite-*; do
  suite=$(basename "$s")
  for v in base variants/mutant-* variants/refactor variants/rewrite; do
    if [ "$v" = base ]; then root="$T/impl/src"; name=base; else root="$T/$v"; name=$(basename "$v"); fi
    start=$(date +%s)
    rm -f "$T/.runs/$suite-$name.json"   # never read a previous run's numbers
    IMPL_ROOT="$root" npx jest "$s" --json --outputFile="$T/.runs/$suite-$name.json" >"$T/.runs/$suite-$name.log" 2>&1
    rc=$?   # classify with the rules below the snippet; rc alone does not decide
    secs=$(( $(date +%s) - start ))
    node -e '
      const r = require(process.argv[1]);
      console.log([process.argv[2], process.argv[3], r.numFailedTests, r.numTotalTests,
                   r.numFailedTestSuites, r.numTotalTestSuites, process.argv[4], process.argv[5]].join("\t"));
    ' "$T/.runs/$suite-$name.json" "$suite" "$name" "$secs" "$rc" >> matrix.tsv \
      || printf '%s\t%s\tNO-RESULT\t-\t-\t-\t%s\t%s\n' "$suite" "$name" "$secs" "$rc" >> matrix.tsv
  done
done
```

Classify each row before reading the matrix:

- **Suite failure** (counts as a kill, or as a refactor or rewrite break): `numFailedTests > 0`, or `numFailedTestSuites > 0` with a load or import error for that file in the `.log`. A refactor that moves an internal import a suite relies on looks like this: the file fails to load, reports no tests, and the exit code is non-zero. That is a real break, not a crash.
- **INVALID** (re-run alone, find the cause, then classify): no JSON written; `numTotalTestSuites` below base; a non-zero exit with `numFailedTests === 0` and `numFailedTestSuites === 0`; a worker crash or out-of-memory message in the `.log`; or a run over ten times base.

 A test that hangs on an endless fake can exhaust a worker's memory; the runner then drops that file's results, and a loop that reads only `numFailedTests` records the crash as a pass. Tell suite writers that every fake stream must end.

Record failing files separately from failing tests: a file that cannot load (an import the refactor moved) reports zero tests, which hides the break in a test count. Then add per suite: lines of test code (`wc -l`), mutants killed out of K, how many mutants only one test killed, and failing files on the rewrite.

## Reading the matrix

| measure | what it says |
|---|---|
| kills / K | strength against realistic bugs |
| which mutants survive | the requirement no test pins; name it in the record |
| refactor failing files | coupling to internals; every failure is a false alarm a real refactor would raise |
| rewrite failing files | coupling to choices the spec leaves open; a suite can pass the refactor and still fail here |
| single-kill mutants | redundancy; a suite that kills as many with fewer single kills is sturdier |
| tests, lines, seconds | cost to read and to run |

A suite must pass on base with zero failures before any other number counts. Then hand the table to the blind suite judge ([judge-prompts.md](judge-prompts.md)). Strength and rewrite resistance usually trade against each other; the trial is worth running because it shows how much of one you buy with the other.
