---
name: subagent-orchestration
description: Run a multi-slice code change through subagents as the lead agent, and keep quality while you do. Sets up a per-feature plan folder (plan, progress, subagent brief), dispatches one slice at a time, re-verifies and commits each slice yourself, and runs independent reviews of the plan and the code. Use when a feature, refactor or migration is too large for one context or will span sessions, or when you are about to hand implementation work to subagents. Do NOT use to plan the behavior change itself (use plan-behavior-change), to implement a single small change (use implement-behavior-change), or for a diff-level style review alone (use code-style-review).
---

# Subagent orchestration

You are the **lead**: you plan, brief, verify, commit, triage and decide. Subagents read and write code inside one slice. The lead's job is to keep the change correct across slices and sessions; a subagent's report is a claim, and the lead turns claims into evidence.

## The plan folder

One folder per feature, inside the repository, beside the code it changes (for example `docs/plans/<feature>/`). It is merged with the feature and may hold evidence (plans, observations, comparisons, capture scripts that CI never runs), but no test code: development tests live only on the feature branch and are deleted before merge (`golden-tests` rule 2). It holds:

- `plan.md`: the approved plan, with numbered **slices** (each one an independently verifiable, committable step) and a review log.
- `progress.md`: opens with a **Resume here** block; template in [references/progress-template.md](references/progress-template.md).
- `subagent-brief.md`: what every subagent reads first; template in [references/brief-template.md](references/brief-template.md).

Scratchpads, session notes and agent memories get wiped. This folder is how the next session, or a fresh lead, resumes. Write state there, not in your head.

## The loop

1. **Plan.** Write `plan.md` with slices (use `plan-behavior-change` for the content). Each slice names the files it may touch and the cheap checks that end it (build, lint, type-check, the slice's development tests); the golden suite is not a slice check, it runs once in step 7. Size slices to fit one agent's context: a slice that both switches callers to new code and deletes the old path is two slices ("switch", then "delete"), with a commit between. Done when every slice has a file scope and a completion check.
   Golden rows are written once, from the behaviour contract, before or beside the first slice, by an agent that does not implement the change, so they restate the spec and not the code. They are not run until step 7.
2. **Review the plan.** Independent reviewer, fresh context, given the plan and the code, not your conclusions; see [references/reviews.md](references/reviews.md). Record accepted and rejected findings in the plan's review log. Get the user's approval of the plan. Done when the user has approved the revised plan.
3. **Brief.** Write `subagent-brief.md` from the template. Done when a subagent with nothing but the brief and its slice number could start work in the right folder.
4. **Slice.** Dispatch one subagent per slice with: "read `<abs path>/subagent-brief.md`, then do slice N". **One writer at a time** on any overlapping files. Independent slices may run in parallel only when their file scopes are disjoint folders.
5. **Verify.** Re-run the slice's checks yourself and inspect the diff; checklist in [references/slice-verification.md](references/slice-verification.md). Done when every checklist item holds.
6. **Commit.** One commit per slice, message saying what changed and why. Then update `progress.md` (slice row, Resume here, carry-overs for the next slice). Return to step 4 until all slices are done.
7. **Run the golden suite once.** With every slice committed, run the full golden suite against the built system, then the strength gate (`golden-tests`) for larger changes. A failing row is a finding: diagnose code, row or contract, and send code fixes to one fix subagent. Once the suite is green and every seeded bug turns a row red, have a fresh reviewer run the [golden suite design review](../golden-tests/references/design-review.md) and record the result. Recheck any accepted simplification under rule 16.
8. **Review the code.** Two fresh reviewers in parallel (style, and project checklist), then triage every finding; see [references/reviews.md](references/reviews.md).
9. **Fix.** One fix subagent with the numbered list of accepted findings. Verify and commit as in steps 5–6, then run the golden suite once more.
10. **Re-review once.** Re-run the reviewers over the fix commit only; triage, fix what is accepted, and re-run the golden suite if any code changed.
11. **Close.** Delete development tests (`golden-tests` rule 2) and confirm build, lint and the golden suite pass without them. `progress.md` says done, lists anything left for the user, and moves finished slice detail to the history file. Local commits per slice are fine; nothing is pushed and no pull request is opened without the user's go-ahead. Done when a new session reading only `progress.md` knows the state and the next step.

## Background agents

- Never predict, summarise or report a subagent's result before its notification arrives. If the user asks, say it is still running.
- Process notifications in arrival order; verify each slice before dispatching work that depends on it.
- Long-running servers go in a user-visible terminal tab, not a background shell that dies with the session.
- Before a heavy test run (full end-to-end suite, a baseline capture): free the ports the run needs, and check the machine for leaked processes, containers and volumes from earlier runs. A slow or flaky run on a loaded machine is a machine problem first; ask before clearing what you find.

## Asking the user

Ask only for real decisions: a product or behaviour choice, a scope addition, a deviation from the approved plan, a destructive cleanup, and every push or pull request (local commits need no go-ahead). Present each with the options and your recommendation. Everything else (which subagent, which order, how to fix an accepted finding) you decide and record.
