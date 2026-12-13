# Independent review across handoffs

Reuse reviews already required by the project or sibling skills. Give a fresh reviewer the evidence and the question, with known decisions and prior triage. Omit the author’s argument for the solution.

- **Plan** — which missed consumer, ordering or assumption would defeat the proposed change? Feed findings into `plan-behavior-change`.
- **Integrated diff** — examine the join between owners. Does a real request, event or stored value survive both sides? Check registration, wire defaults, error translation and deployment order where relevant. Include uncommitted work. Use `code-style-review` for changed-line conventions.
- **Passing suite** — use the [independent design review](../../golden-tests/references/design-review.md). Do not commission a duplicate review for orchestration.

Report each finding as `file:line | defect | consequence | suggested fix | severity`. Use a case ID or command when the evidence has no source line.

Accept or reject every finding with the affected case and a reason grounded in evidence. Ask for a decision if acceptance would expand scope. Give overlapping fixes one owner. Recheck the fix and the downstream cases it can invalidate. Run one re-review of the fixes with earlier decisions supplied, then stop the review loop. Escalate unresolved blockers explicitly. A changed scope needs its own review. Report any unavailable independent review and the resulting limit.
