# s2stack

Reusable skills for AI coding agents (Claude Code and compatible tools): how to plan, implement, test and review changes so that the code stays explicit and the tests stay a real contract. Each skill is a folder with a `SKILL.md` and `references/`, and works in any project; examples use TypeScript, with notes for other languages.

The conventions here were not picked by taste. The disputed ones were settled with small blind trials, one trial each, scored by language-model judges (several implementations or test suites written under competing rules and, for tests, measured against seeded bugs and a rename-only refactor); trial artefacts are not published. The evidence is in the `coding-conventions` and `golden-tests` evidence references and the `rules-trial` worked examples, and `rules-trial` describes the method so you can rerun it for your own disputes.

## Skills

| Skill | Use it to |
|---|---|
| [`plan-behavior-change`](skills/plan-behavior-change/SKILL.md) | Plan a change to behaviour or a shared contract: trace callers, write a behaviour contract (preserve / intended change / forbidden), list scope additions for approval |
| [`verify-behavior-change`](skills/verify-behavior-change/SKILL.md) | Capture today's behaviour before editing and compare the candidate case by case |
| [`implement-behavior-change`](skills/implement-behavior-change/SKILL.md) | Implement against that contract in slices, verifying after each |
| [`sheep-fence`](skills/sheep-fence/SKILL.md) | Find the neighbouring flows, users and consumers a change can hit without calling the new code, and give each a cheap check |
| [`edge-case-triage`](skills/edge-case-triage/SKILL.md) | Decide whether an edge case, guardrail or bug is worth code, which response fits and which layer owns it; grade a bug report (severity, occurrence, detection) and measure it before fixing |
| [`coding-conventions`](skills/coding-conventions/SKILL.md) | Write code with no hidden absence (no `null`/`undefined`, named states), errors as values, one deployable by default |
| [`golden-tests`](skills/golden-tests/SKILL.md) | Merge only black-box behaviour tests that would survive a rewrite in another language; keep development tests off the main branch |
| [`code-style-review`](skills/code-style-review/SKILL.md) | Review a diff against ten style rules with a fresh reviewer agent, and triage the findings |
| [`subagent-orchestration`](skills/subagent-orchestration/SKILL.md) | Run a multi-slice change through subagents: plan folder, brief, verify and commit each slice, independent reviews |
| [`state-placement`](skills/state-placement/SKILL.md) | Decide where each piece of entity state lives in a Postgres schema (status, guard, child table, derived, cache, history) and keep transitions and decisions consistent under concurrency |
| [`rules-trial`](skills/rules-trial/SKILL.md) | Settle a disputed convention with a blind, measured experiment instead of opinion |

## How they fit

1. **Plan:** `plan-behavior-change`, with `sheep-fence` for the neighbours of the change and `edge-case-triage` for which failure cases earn code (and for grading a bug report before it is planned).
2. **Baseline:** `verify-behavior-change` captures what the system does today.
3. **Build:** `implement-behavior-change`, run slice by slice through `subagent-orchestration`, writing code to `coding-conventions` and placing lifecycle state with `state-placement`.
4. **Prove:** the behaviour contract becomes scenarios in `golden-tests`; `verify-behavior-change` compares the candidate with the baseline. Once the suite passes, [review the scenarios for unnecessary design constraints](skills/golden-tests/references/design-review.md).
5. **Review:** `code-style-review` and an independent checklist review, then one fix pass.
6. **Disagree productively:** when the team disputes a convention, run `rules-trial`.

Agents commit locally per slice; nothing is pushed and no pull request is opened without the user's go-ahead.

## Install

Clone once, then link the skills into each project (or into your user-level skills folder to use them everywhere):

```bash
git clone https://github.com/SalahMo24/s2stack.git ~/s2stack
```

```bash
mkdir -p .claude/skills && ln -s ~/s2stack/skills/* .claude/skills/
```

For every project at once, link into `~/.claude/skills/` instead. Tools that read skills from another folder take the same links.

Adopting `coding-conventions` or `golden-tests` in an existing codebase is incremental: each has a `migration` reference.
