---
name: code-style-review
description: >
  Review a diff against ten coding-style rules adapted from TigerStyle and
  NASA's Power of Ten: cohesive functions, deterministic decisions, meaningful
  types and outcomes, boundary validation, invariants at the state owner,
  failures as values, bounded work, retry and partial-failure safety,
  identifiable evidence, and tests that prove the guarantee. Runs a fresh
  reviewer subagent over the changed lines only and returns file:line findings
  with a rule ID and severity. Use after writing code and before opening or
  merging a PR, or when asked to style-review a branch or PR. Do NOT use to
  rewrite legacy files, to check behavior or caller impact (use
  verify-behavior-change), or as the guide for writing new code (use
  coding-conventions).
---

# Code style review

Review the **diff**, not the codebase. The goal is fewer review comments on the resulting PR, not more changes. "No findings" is a valid, expected result.

## Procedure

1. **Pick the diff.** Default: everything since the merge base with the default branch (for example `origin/main`), committed and uncommitted (`git diff --merge-base <default branch>`). For a PR, the PR diff (`gh pr diff <n>`). Exclude generated files, lockfiles, schema migrations and snapshots.
2. **Spawn a fresh reviewer.** Start a new subagent with the [reviewer prompt](references/reviewer-prompt.md), the diff command, a line of project context, and any known decisions. Never review in the author's context: it confirms what it meant to write. The reviewer reads the [rule cards](references/rules.md) and only the files it needs.
3. **Triage the report.** Fix every `must-fix` you accept. Keep each rejected one in the report with a one-line reason. Apply a `consider` item only when the fix is small and inside the diff.
4. **Re-run once** if fixing changed more than a few lines. One re-run, no loop until zero findings.
5. **Log the run.** Keep a short log of each run (diff ref, findings, accepted/rejected with reason) wherever your project keeps working notes. The rejection rate is the main signal of the rules' precision: a rule that is mostly rejected needs a sharper must-fix pattern or a new not-a-violation case.

A correct rule hit can still be rejected when an explicit product decision overrides it (for example, a deliberately unbounded admin export). Record the decision as the reason, and list it under **Known decisions** in the reviewer prompt on later runs so it is not re-reported.

## Rules

| ID | Rule | Lint-enforceable |
| --- | --- | --- |
| CS-01 | Functions are cohesive; one owner controls mutation | partly (size, nesting) |
| CS-02 | Decisions are deterministic from explicit inputs | no |
| CS-03 | Types, names and outcomes carry meaning | partly (exhaustiveness, `any`) |
| CS-04 | External input is validated and normalized once, at the boundary | partly (unsafe casts) |
| CS-05 | Named invariants are enforced at the state owner, at commit | no |
| CS-06 | Failures are values with closed reasons; nothing is swallowed or misclassified | partly (floating promises) |
| CS-07 | Input-driven work is bounded | no |
| CS-08 | Code is safe under retry, repetition and partial failure | no |
| CS-09 | Behavior leaves identifiable evidence | no |
| CS-10 | Tests prove the guarantee and its violation | no |

Each card in [rules.md](references/rules.md) lists its `must-fix` patterns, `consider` heuristics, a bad/good example, notes for other languages where the rule reads differently, and **not-a-violation** cases. When a pattern is already an error in the project's linter config, the reviewer skips it: lint owns it.

CS-03 and CS-06 apply the error and absence conventions of `coding-conventions`; CS-10 applies the expectation rules of `golden-tests`. Those skills are the source of truth; the cards only name the patterns a reviewer can spot in a diff.

## Severity

- **must-fix**: only a concrete pattern a card lists as must-fix, on a changed line, with evidence (the line and why it matches).
- **consider**: heuristics (size, nesting, naming, parameter count). At most 5 per review; drop the weakest.
- **pre-existing**: an issue on an unchanged line of a touched function. Reported separately; never must-fix; never a reason to widen the diff.

## Output

```text
<file>:<line> · CS-0N <rule-slug> · must-fix|consider|pre-existing
  evidence: <the code fragment and why it matches the card>
  change:   <smallest fix inside the diff>
```

End with one summary line: `must-fix N · consider N · pre-existing N · files reviewed N`.
