# Evidence behind the triage rules

The skill was tested with blind A/B trials (method: `rules-trial`), not adopted on taste. Trial artefacts are not published.

## Setup

Each round wrote scenario packets for a lending app: a proposal or bug report, the facts around it, a teammate's confident claim, and in later rounds 40–80 lines of code and schema. Every packet was answered twice by the same model, once with the skill and once without. The arm behind each answer label was randomised. Answer keys stayed out of the runners' reach. One or two judges scored each answer blind on seven criteria (0–2 each):
- decision;
- response;
- owner layer;
- grade and priority;
- evidence;
- cost;
- proportion.

From round 4 on, proportion was objective: a word budget for no-build answers, and no repeated facts for build answers.

## Results

| Round | Scenarios | Skill vs no skill (blind) | What changed after it |
|---|---|---|---|
| 1 | 4 easy cases | 55 vs 53 /56 | Short form for not-built cases; quote the table cell instead of re-deriving it |
| 2 | 8 cases from well-known failure-handling examples | 108 vs 102 /112 | Short forms first; claims tied to a stated fact; repair starts as a count |
| 3 | 4 repeated + 4 new | 96 vs 97 /112 | No lift: skill answers ran 26% longer, and an owner-table row invited invented "other writers" |
| 4 | 3 regression + 5 harder, with code | 98 vs 89 and 101 vs 93 /112 (two judges) | A concurrent/duplicate-delivery kind; flat word-capped forms; record or reply, never both |
| Spot check | 3 scenarios × 2 runs | mean 13.0 vs 10.0 (previous skill) vs 6.7 (no skill) /14 | Measure-first form for unconfirmed bugs; `file:line` only from opened code |

## Lessons

- **Without the skill, a declined proposal turns into a cheaper build.** The no-skill answer turned down the expensive vendor, then proposed a payout rule or an alert nobody asked for. This happened in every round. The short not-built forms stop it.
- **Severity first beats a multiplied score.** Answers following the action-priority table put a duplicate payout ahead of a typo with the same product score. They also refused to close a small, systematic overcharge at P4.
- **The skill's own text can cause errors.**
  - An owner row "an invariant several writers can break → the database" led answers to invent writers to justify a constraint.
  - "Cite `file:line`" led answers to invent line numbers on code shown without them.
  
  Both were reworded, and the errors stopped.
- **A template beats a rule in a reference file.** `grading.md` already said an unconfirmed bug is "measure first". Answers still filled the record's grade line with a table cell until the record got its own measure-first form.
- **Length needs a cap in the form itself.** "Keep it short" did not shorten answers. Word-capped forms with one fact per bullet did, and they were still over budget on decline cases.

## Open

- Decline answers still run about twice the 5-line form's word cap.
- One run in six still gave both a record and a reply.
