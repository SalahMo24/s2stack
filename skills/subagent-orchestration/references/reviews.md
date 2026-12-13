# Independent review across handoffs

Reuse reviews already required by the project or sibling skills. Give a fresh reviewer the evidence and the question, without the author's conclusions.

- **Plan** — which missed consumer, ordering or assumption would defeat the proposed change? Feed findings into `plan-behavior-change`.
- **Integrated diff** — examine the join between owners. Does a real request, event or stored value survive both sides? Check registration, wire defaults, error translation and deployment order where relevant. Include uncommitted work. Use `code-style-review` for changed-line conventions.
- **Passing suite** — use the independent design review in `golden-tests` rule 16. Do not commission a duplicate review for orchestration.

For each material finding, record the affected case, decision and evidence. Give overlapping fixes one owner. Recheck the fix and the downstream cases it can invalidate. Reopen broader review only if scope or risk changed. Report any unavailable independent review and the resulting limit.
