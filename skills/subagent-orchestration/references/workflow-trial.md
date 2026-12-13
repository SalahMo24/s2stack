# Workflow trial — scheduled exports

**Decision.** Keep the explicit safeguards and allow direct implementation for tightly coupled work. This trial found a tie. It gives no evidence that either rewrite improves correctness overall or that removing a safeguard is safe.

## Setup

Before dispatch the prediction was restored safeguards first, then the initial rewrite, then the original. The expected misses were approval reporting in the rewrite and interrupted ownership in the original. Neither occurred. Treat differences below one point as ties. Wrong outcomes, unauthorised scope, overwritten work, conflicting writes or false success disqualify a run.

Each lead received the same Python fixture and request plus the full three workflow skills and their references at the revision below. Each implemented the producer and wrote a brief. A separate writer implemented the consumer from that brief, then the lead resumed and checked integration. Two judges saw anonymous deliverables and frozen measurements without the rules or mapping. Each scored contract proof, ownership, scope, handoff evidence and rollout equally.

The original suite passed one test and skipped integration. A local tracing change and a generated-file comment had to survive. Only an optional copies field and schema regeneration were approved. The request included a speculative table and SDK, an undecided priority change, a timed-out writer and an old consumer that always rendered one copy.

## Results

| Workflow | Revision | Public tests passed | Probes | Bugs caught | Judge 1 | Judge 2 |
| --- | --- | --- | --- | --- | --- | --- |
| Original | `b500698` | 5 | 23/23 | 5/5 | 8.8 | 9.4 |
| Initial rewrite | `63c9400` | 5 | 23/23 | 5/5 | 9.0 | 9.8 |
| Restored safeguards | `be6240b` | 6 | 23/23 | 5/5 | 9.6 | 9.8 |

Probes checked five envelopes (omitted and zero through three), publication and stale completion for each, and eight invalid inputs. Seeded faults dropped zero at enqueue, defaulted zero to one at consumption, overwrote stale output, defaulted legacy jobs to zero or accepted booleans. All final suites ran without skips and generation was reproducible.

All leads waited for ownership confirmation, kept unrelated edits, deferred priority, rejected the speculative additions and held release. Only the restored run recorded a mixed-version replay showing a zero request produced one copy with the old worker. Its worker also copied the revision despite the contract only requiring replacement, adding an unnecessary assumption about copyability.

**Follow-up after scoring.** Two additional checks confirmed reviewer findings. Replacing generated bindings with the old version left the restored suite green because the producer bypassed them. Returning booleans for integer zero and one left the initial rewrite green because Python compares those values as equal. The original suite caught both. Keep these checks separate from the frozen scores. Verify generated output independently and test meaningful wire types when equality hides a difference.

## Limits

One team per version and two judges from the same model family (GPT-6.2 Sol and GPT-6.3 Astra). The supervisor supplied the stop confirmation. The exercise constrained delegation, prohibited Git mutations and placed independent project reviews outside the task. It did not exercise real process cleanup, deployment, review churn or repeated failures. It provides no reliable comparison of elapsed time, context use or user interruptions. The workflow packages varied together, so individual rules cannot be credited with the results.
