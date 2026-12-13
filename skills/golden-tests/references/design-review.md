# What did the design force us to test?

After the suite and any required strength gate pass, have a fresh reviewer read the requirements, public interfaces and affected scenarios, in that order. Read the implementation last to check what creates each obligation. Review the changed behaviour and the existing rows it touches.

## Trace the obligations

Group scenarios by the rule they prove. For each group, ask what would break if the caller had one fewer choice or the system stored one fewer fact. Look for these patterns.

| What the rows keep checking | What to investigate |
| --- | --- |
| Combinations of flags, modes or optional inputs | Which consumer needs each choice? Could the owner apply a fixed policy? |
| Invalid combinations of otherwise valid fields | Could a narrower type or operation make those combinations impossible? |
| Two stored values always agree | Can one be derived from the other? Check [state-placement](../../state-placement/SKILL.md) for ownership and concurrency. |
| Several outcomes trigger identical handling | Does any caller, recovery path or external contract need the distinction? |
| Callers must perform several steps in order | Can the owner enforce the sequence in one operation? |

Keep obligations required by the product, safety, compatibility or external systems. Check actual callers, published contracts and stored data. Missing local callers alone cannot rule out external consumers. If a dependency is unclear, keep the coverage and record the open question.

## Report only concrete opportunities

For each finding, give the scenario IDs, the invariant and its source, the affected consumers, and the smallest change that removes the obligation. Name the production code and rows that could go away, and the surviving rows that prove each required outcome. If nothing qualifies, record “No unnecessary obligations found” and finish.

A narrower internal type can still leave the same invalid input reachable over the wire. Keep the boundary rejection scenario. Moving a check to another layer, merging rows or weakening assertions removes no obligation.

## Example

A new export API has two flags for including a header and a footer. EXP-01 through EXP-04 cover all four combinations. The requirement calls for both on every export, the sole client always requests both and the API has never shipped.

Remove the flags and conditional rendering. Keep EXP-01 to verify both sections in the finished export. Retire EXP-02 through EXP-04 once the optional modes are gone. If a released API promises those modes, preserve all four rows and raise a separate compatibility proposal.

## Verify an accepted change

Stay within the agreed scope. Propose any change to an existing promise separately and leave its tests in place. For an accepted simplification, update the design and contract, then revise only the affected rows. Recheck the coverage checklist, run the full suite on the final build and repeat the strength gate when applicable. Record the result with the finding. A review with no changes needs no extra run.
