# Reviews: plan, code, triage, fix pass

Independent review at three points: the plan before any code, the code once the golden suite is green, and once more over the fix commit. The value of a review is independence: a reviewer handed your conclusions tends to return them confirmed.

## Independence

- Use a **fresh context** every time: a new agent, ideally a different model from the one that wrote the work.
- Give the reviewer the **artefact and the code**, not your reasoning: the plan file and the repository, or the diff and the repository. Leave out your summaries of why it is right.
- **Pre-declare what is already decided** in the reviewer prompt: approved user decisions, findings already rejected with reasons, known deferred items. Otherwise they come back as findings every round and drown the new ones.
- Ask for a fixed finding shape: location (`file:line` or plan section), what is wrong, why it matters, suggested fix, severity.

## 1. Plan review

Before the user approves the plan. The reviewer gets `plan.md` and the code it changes, and is asked to challenge:

- Whether the evidence supports each claim about current behaviour (callers, deployed behaviour, baselines).
- Whether each behaviour-contract case is testable, and which guarantees have no planned test.
- Missing failure modes: startup, cancellation, isolation between components, process-level errors.
- Speculative scope: anything with no live caller.
- Slice sizing: any slice that will not fit one agent's context or cannot be verified on its own.

Record every finding in the plan's review log as accepted or kept-against-review, with the reason, then revise the plan.

## 2. Code review

After all slices are committed and the golden suite (and strength gate, if run) is green. Run **two reviewers in parallel**, each in a fresh context, over the whole feature diff (baseline commit to head):

- **Style reviewer**: the project's coding-style rules over changed lines only (see `code-style-review`).
- **Checklist reviewer**: the project's engineering guide and review checklist, plus the plan's behaviour contract: every contract case has a test, every checklist item holds for every changed file.

## 3. Triage

Every finding gets a decision; none is silently dropped.

- **Accept**: it is real and in scope. Add it to the fix list.
- **Reject with a reason**: wrong (cite the code that shows it), already decided (cite the decision), or out of scope (record it as a follow-up if it is real).
- **Ask the user** only when accepting would change approved behaviour or scope.

Record the triage in the history file: finding, decision, reason.

## 4. Fix pass

- **One fix subagent** gets the brief plus a **numbered list** of accepted findings, each with location, the change wanted and the test that should prove it. One writer, one list: parallel fixers collide on shared files.
- The fix subagent reports per number: done (with test) or not done (with reason).
- Verify with the slice checklist (`slice-verification.md`) and commit.

## 5. Re-review

Run the reviewers once more, scoped to the fix commit, with the earlier triage pre-declared. Triage and fix again. Stop after this round unless it found something severe; a review loop with no end converges on churn, not quality.
