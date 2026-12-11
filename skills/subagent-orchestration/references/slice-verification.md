# Slice verification: the lead's checklist

Run after every slice, before committing it. A subagent's report is a claim: it can be right about what it did and wrong about what is true. Every item below is cheap next to finding the gap three slices later.

## Checklist

1. **Re-run the checks yourself.** Build, lint, type-check and the slice's development tests, from the root, in your own shell. Do **not** run the golden suite here: it is the black-box contract of the whole change and runs once, after the last slice (`SKILL.md` step 7). Compare development-test counts with the report.
2. **Read the diff scope.** `git status` and the diff stat: every touched file is inside the slice's file scope, or the report explains it. Untracked files that should be tracked (or the reverse) are caught here.
3. **Regenerate generated files and diff.** If the slice hand-edited a lockfile, a generated schema or a snapshot, regenerate it with the real tool and diff against the edit. A hand edit may match exactly, but the check is cheap and a mismatch breaks every later install.
4. **Grep for leftovers.** Search for every name the slice removed or renamed: old symbols, old paths, old config keys, old environment variables, in code, tests, docs, deployment config and scripts. Search for debug output, skipped or focused tests, and TODOs the slice introduced.
5. **Check the assertions.** In the diff of every test file: no assertion deleted or weakened, no expected value changed to match new output without the plan saying the behaviour changes. A changed expectation needs a reason in the report.
6. **Read the core new files.** Not every line of the diff, but every new file that carries the slice's logic, end to end, against the plan's design and the engineering guide. Report claims ("timeout races the call", "cap applied at read") are checked in the code here.
7. **Confirm each guarantee has a proving test.** For each guarantee in the report, the named development test exists, runs, and would fail if the guarantee broke (spot-check one by breaking it locally when the test looks like it only checks a mock), and the golden row that will prove it at the end exists in the table.
8. **Confirm no stop-signal was crossed.** No new dependency, no git operation beyond moves, no scope the plan does not list. A crossed signal is reverted or brought to the user, not absorbed.

## Then commit

- One commit per slice. The message says what changed and why, in the project's commit convention. Include deviations the report listed.
- Update `progress.md`: the slice row with evidence and commit id, Resume here, carry-overs for later slices.
- When verification found a problem: fix it yourself if it is small and mechanical, or send it back to a subagent with the specific finding. Record it in the history file either way.

## When the slice failed

- A stop-and-report (two failed attempts, a contract case that cannot hold, a needed dependency) is information, not a failure of the subagent. Decide: re-scope the slice, change the plan (a deviation: ask the user), or approve the dependency (ask the user).
- Do not dispatch the next slice on top of an unverified or uncommitted one.
