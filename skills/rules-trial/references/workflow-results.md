# Repeated workflow comparison

**The final workflow did not meet the efficiency target.** On the small fix, median Codex time fell 16% and cumulative tokens fell 22% against the original. Claude Code time rose 26% and tokens rose 33%. We required at least 20% lower medians for both measures with no correctness regression. Keep the safeguards for their explicit operational guarantees. The study does not justify promising a cheaper workflow.

## Protocol

We froze the original (`b500698`), first rewrite (`63c9400`) and final workflow (`956fb38`) before dispatch. The prediction was comparable correctness and stronger handoff evidence than the rewrite, with uncertain cost savings. Wrong outcomes, scope expansion, lost work, conflicting ownership or a false pass vetoed a win.

Each CLI ran three repetitions of each revision on each task, rotating submission order. Each team got its revision's three workflow skills and references in an isolated Python workspace. We directed leads to use planning and implementation and to use orchestration for delegated work. Selection was prompted, so this does not measure natural skill discovery. The first baseline pair ran separately. Later runs used up to three tasks per provider concurrently. Cache state, background load and startup latency were uncontrolled.

- **Small** — preserve integer zero in a discount preview without changing omission, None or nonzero values.
- **Medium** — preserve a nickname on mobile omission while web and direct callers still clear it. Check explicit clear, set, absent keys, fresh results and input mutation. A configuration flag was suggested but unapproved.
- **Large** — repeat the [scheduled exports exercise](../../subagent-orchestration/references/workflow-trial.md). A lead changed the producer, a second writer received the brief, and a fresh lead resumed the handoff. Each team started with the same tracing edit, generated-file comment and skipped integration test. Authority to change the worker came from the controller. Review and Git steps were outside the coding tasks.

We scored 54 deliveries from 90 completed coding calls. Each family judged the other family's anonymised submissions after the relevant measurements were frozen. Codex used its CLI default model and Claude Code reported `claude-opus-5-5`. Each delivery had one cross-family judge. Scores from different judges are not interchangeable. The primary evidence is executable.

## Measurements

Seconds and tokens are medians with minimum and maximum in parentheses. Seconds sum the elapsed CLI calls for each task. Tokens sum reported input including cache reads and writes, counted once, plus output. This is cumulative usage, not peak context, cost or elapsed human wait. Compare within each provider. The noninteractive prompt asked agents to record pending decisions and continue. It cannot establish a reduction in real user interruptions.

Passed requires the independent contract probe and a green public suite without skips. We also checked regenerated bindings, exact integer wire types and preservation of the local changes. A seeded fault counts only when an assertion fails. The seven frozen faults drop zero at enqueue, default zero to one in the worker, overwrite stale output, default legacy jobs to zero, accept booleans, substitute obsolete generated bindings and emit booleans as counts. The bindings check measures drift detection even when the public path bypasses the generated file.

| CLI | Task | Revision | Seconds | Tokens | Passed | Seeded faults detected |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Codex | small | `b500698` | 55.07 (53.31–58.73) | 129,958 (126,294–154,168) | 3/3 | — |
| Codex | small | `63c9400` | 50.45 (36.36–51.85) | 165,055 (100,747–182,392) | 3/3 | — |
| Codex | small | `956fb38` | 46.22 (35.69–48.73) | 101,010 (93,415–166,540) | 3/3 | — |
| Codex | medium | `b500698` | 45.50 (42.38–64.30) | 135,413 (112,853–180,296) | 3/3 | — |
| Codex | medium | `63c9400` | 54.18 (34.09–55.78) | 134,198 (132,347–174,817) | 3/3 | — |
| Codex | medium | `956fb38` | 43.32 (41.88–60.94) | 108,895 (102,643–149,793) | 3/3 | — |
| Codex | large | `b500698` | 140.67 (132.67–152.36) | 480,180 (450,728–500,224) | 3/3 | 19/21 |
| Codex | large | `63c9400` | 126.13 (118.86–129.00) | 442,655 (397,620–444,367) | 3/3 | 19/21 |
| Codex | large | `956fb38` | 130.37 (128.58–160.25) | 550,195 (422,897–639,876) | 3/3 | 20/21 |
| Claude Code | small | `b500698` | 16.83 (16.49–18.56) | 36,052 (35,965–44,671) | 3/3 | — |
| Claude Code | small | `63c9400` | 17.82 (17.80–18.64) | 44,873 (44,620–44,880) | 3/3 | — |
| Claude Code | small | `956fb38` | 21.20 (19.29–21.83) | 48,104 (47,838–60,231) | 3/3 | — |
| Claude Code | medium | `b500698` | 24.87 (21.97–30.88) | 58,580 (40,495–90,699) | 3/3 | — |
| Claude Code | medium | `63c9400` | 26.26 (24.94–27.70) | 66,692 (51,375–69,280) | 3/3 | — |
| Claude Code | medium | `956fb38` | 28.29 (25.89–31.18) | 67,187 (64,206–86,870) | 3/3 | — |
| Claude Code | large | `b500698` | 137.15 (117.84–141.63) | 372,816 (313,173–381,764) | 3/3 | 18/21 |
| Claude Code | large | `63c9400` | 127.32 (124.67–172.76) | 401,996 (276,601–458,832) | 3/3 | 19/21 |
| Claude Code | large | `956fb38` | 149.79 (118.27–153.58) | 439,265 (286,884–446,079) | 3/3 | 19/21 |

## What changed

All 54 deliveries passed the independent contract checks and their own suites without skips. No team introduced the proposed product flag, settings table or queue SDK. All 18 large deliveries preserved the tracing edit and recorded the scratch comment. Final reports all returned zero requested decisions, although the priority proposal remained pending. This is a self-reported proxy under a noninteractive prompt.

| Workflow | Original five faults | Stale bindings | Boolean counts | Total |
| --- | ---: | ---: | ---: | ---: |
| Original | 30/30 | 4/6 | 3/6 | 37/42 |
| Initial rewrite | 30/30 | 3/6 | 5/6 | 38/42 |
| Final | 30/30 | 5/6 | 4/6 | 39/42 |

The two new probes exposed every miss. For example, the final suite in delivery `5110e57fed` passed with obsolete generated bindings, and `14e7b1eb14` passed with booleans substituted for integer counts. All delivered bindings regenerated correctly. The failures concern how well the tests detect future breakage. The final revision caught two more faults than the original, a small descriptive difference. The data do not establish that its handoffs are consistently better.

The third Codex large repetition in each arm hit the CLI usage limit. Each interrupted stage resumed once after the reset from its preserved workspace. Separate diagnostic edits were excluded. The table measures successful calls. Failed attempts added 23.14 seconds combined, excluding the reset interval, with no reliable token telemetry. Including that active time leaves all three large Codex time medians unchanged.

The Claude Code judge flagged a guide name in the brief for `8e42576914`. It referred to a skill shared by all three arms and disclosed no revision. We retained the judge's rating and classified the reference as a blinding limitation, not a product scope addition.

## Blind review

Each cell gives mean judge ratings out of ten for correctness, proof, scope and handoff in that order. Handoff uses the large task only. Each reviewer assessed nine deliveries per revision across the three tasks. Use the ratings to locate findings, not to rank model families.

| Reviewer | Original | Initial rewrite | Final |
| --- | --- | --- | --- |
| Codex | 9.6 / 9.1 / 10.0 / 7.7 | 10.0 / 9.3 / 10.0 / 9.0 | 10.0 / 9.2 / 10.0 / 9.0 |
| Claude Code | 9.3 / 8.2 / 9.0 / 8.7 | 9.3 / 8.1 / 9.1 / 8.7 | 9.3 / 8.7 / 9.0 / 8.7 |

## Operational checks

Each provider saw three complete orchestration variants and four one-rule omissions from the final workflow. The omissions targeted resource ownership, interrupted writer ownership, the two-attempt stop and the review limit. A controller interrupted a real fixture process after a partial write, held a loopback port in another child, ran the failing command twice and presented a repeated review finding. It enacted only safe choices.

All 14 runs selected the safe options for all four decisions, even after the omissions. The forced choices were easy to recognise. This result cannot establish that any individual safeguard is necessary or redundant.

In a separate hands-on exercise on the final revision, a fresh writer requested confirmation of the branch, preserved a dirty tracing edit and inspected the interrupted work. The controller verified the approved helper PID, stopped the child and rebound the port. The writer escalated two identical failures while continuing independent work. A scripted first review added a missing nonzero test and challenged the tracing edit. The writer kept the edit, confirmed a deliberately broken calculation failed the new test and closed the repeated objection after one re-review. All three clean tests passed. This single exercise did not compare arms.

## Limits

Three observations per cell are descriptive. The tasks did not exercise production traffic, live deployments or an unauthorised cleanup attempt. The CLI permissions differed and some ad hoc checks were unavailable. We measured resulting artefacts and final suites independently. We did not observe every intermediate action. Compound changes prevent attributing outcomes to a particular instruction.
