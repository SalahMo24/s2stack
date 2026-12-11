# Subagent brief template

Copy into `<plan folder>/subagent-brief.md` and fill every `<...>`. Every subagent reads this file first; the dispatch prompt only adds the slice number. Keep it under ~60 lines: it is read once per slice, so every line costs once per subagent.

## Why each section exists

- **Where you work, absolute paths.** A subagent's shell may start in a different checkout or worktree than the one you mean, and may reset between commands. A relative path then writes into the wrong tree, silently. Absolute paths and a `cd <root> && ...` prefix on every command prevent it.
- **One distilled engineering guide, not many skills.** Loading many generic skills into each subagent costs a large share of its context for little gain: most of each skill does not apply to the slice. Give the project's one engineering guide (code rules, test rules, review checklist) and name it as the replacement for the rest. If the project has no guide of its own, use the s2stack skills `coding-conventions` and `golden-tests` as that guide, read as files.
- **Rules as stop signals.** Each rule below exists because a subagent, unconstrained, did the opposite to reach green. The fixed exit (stop and report) is what makes a rule hold.
- **Fixed report format.** The lead verifies against the report; a fixed shape makes gaps visible (a guarantee with no proving test, a missing count).

## Template

```markdown
# Brief for every subagent on <feature>

You implement one slice of `plan.md` in this folder. The lead gives you the slice number. Everything below applies to every slice.

## Where you work

- Checkout: `<absolute repo path>`, branch `<branch>`. Root for this change: `<absolute path>`.
- Your shell may start elsewhere and may reset between commands. Start every command with `cd <absolute root> && ...`. Every file you write uses an absolute path under `<absolute root>/`.
- You are the only writer. Edit only the files your slice in `plan.md` names; anything else needs the lead's OK.
- <Environment state: which local services are up, which ports are free for the test run, "do not start long-running servers yourself".>

## Read first, in order

1. `<abs path>/plan.md`: <design section>, <behaviour contract section>, your slice. The plan is your spec. Decisions already taken: <list, so you do not reopen them>.
2. `<abs path>/<project agent instructions file>`.
3. `<abs path>/<engineering guide>`: every code and test rule, and the review checklist you finish against.
4. The code your slice touches and the nearest finished code of the same kind; match it.

Load no other skills: the engineering guide (or, without one, `coding-conventions` and `golden-tests`) replaces them for this work.

## Rules

- **No new dependencies.** If one seems needed, stop and report the package and why before installing anything.
- **No git operations** except moving files with history (`git mv`). No commit, branch, stash, reset or checkout. The lead commits after verifying.
- **Behaviour contract:** every contract case your slice touches must hold. Keep every assertion as strong as you found it; a case that cannot hold is a stop-and-report.
- **No speculative scope:** add only the flags, settings, interfaces, abstractions or hooks the plan lists.
- **Tests prove guarantees:** each guarantee in your slice gets a test that fails if the guarantee breaks.
- **Test budget:** run build, lint and your development tests for what you touched. Do not run the golden suite: the lead runs it once when every slice is in.
- **Local only:** never touch a remote system, a production credential or a shared environment.
- **Two failed attempts** at the same problem: stop and report what you tried and learned.

## Done means

From `<absolute root>`: `<build command>` and `<lint command>` pass; `<development test commands>` pass for everything you touched. Every item of the engineering guide's review checklist holds for the files you changed.

## Report back (your final message)

1. Files created, moved, changed or deleted (paths relative to the root).
2. Each contract case and guarantee your slice covers, the test that proves it, and command results with counts (passed / failed / skipped).
3. Deviations from the plan and why; anything you could not do.
4. Dependency or contract change requests, if any.
5. What the next slice or the lead must know.
```

## Dispatch prompt

The prompt that starts each subagent stays short, so the brief stays the single source of truth:

> Read `<abs path>/subagent-brief.md` and follow it. Do slice <N> of `<abs path>/plan.md`. <Carry-overs from earlier slices, from `progress.md`.>

When briefing a fix subagent, add the numbered list of accepted findings (see `reviews.md`) in place of the slice number.
