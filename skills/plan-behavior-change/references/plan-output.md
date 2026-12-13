# A plan another engineer can challenge

## Plan folder

Use the project's convention, otherwise `docs/plans/<feature>/`. Keep the folder with the change. For substantive work, `plan.md` holds or links the behaviour contract, scope approvals, review decisions and commands. Keep baseline and candidate observations, comparisons and reproducible capture scripts under `evidence/` when collected. These are records outside CI. Exclude secrets, machine-specific paths and development tests.

Use `progress.md` for multiple slices or sessions and `subagent-brief.md` for delegated implementation. Supply absolute checkout paths at dispatch. Move old detail to history only when it obscures current work. A local fix can keep its compact plan with the evidence in an existing record.

## Small fix

> C1. The invoice preview drops a valid zero discount. With a configured default of 15%, explicit zero must show 0% and omission must still show 15% (P1). Check the preview response for both before and after the fix. Change the preview defaulting decision only. A truthiness check fails C1 and removing defaulting fails P1.

Add the real entry point, fixture and runnable command from the project. No separate work breakdown is needed.

## Shared change

Record the source revision and relevant local changes, contract revision, agreed outcome, exclusions and the evidence behind the choice of owner. Link each affected caller to its case. Describe the strongest alternative and the case that rules it out when the choice is contested.

Example requirement — replacing an image must prevent an older render from becoming current. Existing completed renders remain readable.

| Case | Execution | Required observation |
| --- | --- | --- |
| C1 | Pause render A, replace the source with B, finish A before B renders | A never becomes current, even briefly |
| P1 | Finish B normally | The public reader selects B |
| P2 | Read a previously completed render by immutable ID | The same content remains available |
| F1 | Redeliver A after B completes | B remains current and no new publication event for A appears |

A check at job start misses C1. Comparing only the latest completed render misses the window before B completes. Identify which operation changes the source identity and where publication can still be refused. Check every path that can replace the source. Observe the reader between completions and the event receiver throughout. A final read alone misses transient publication.

For each risky step, give the prerequisite, case IDs, affected files or modules, cheap check and failure response. Include release order and the last safe rollback point for mixed versions. Name any unknown that changes that order. Keep unapproved changes separate.

## Review and handoff

Give a fresh reviewer the plan and relevant code. Ask for a concrete caller, interleaving, deployed version or simpler design that invalidates a decision. Record accepted corrections and reasons for declining material findings. Update the contract revision when expectations change.

Hand off baseline revision, capture status, case IDs, commands, scope, decisions and remaining blockers. Label projected outcomes separately from observations. An implementer should be able to start the first safe step without reconstructing a conversation.
