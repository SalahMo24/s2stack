# Evidence

The rules in this skill were settled by one measured trial. Use this when someone asks why, or proposes going back to unit specs, tables of internals, or a scenario-count cap.

## Setup

One fixed implementation of a service with vendor integrations and a store. Three test suites were written for it under three rule sets. Each suite was run against 15 seeded realistic bugs and one rename-only, behaviour-preserving refactor, then judged blind on quality. The suites were written under a cap of 60 scenarios to compare strategies at similar effort; that cap is itself behind the "budget by run time" lesson below.

## Results

| Suite | Tests / lines | Bugs caught | Refactor | Judged |
|-------|---------------|-------------|----------|--------|
| Conventional: unit + vendor-contract + integration specs | 240 / ~1,100 | 15/15 | 4 of 5 test files broke | 5/10 |
| Golden only: black box at the public entry point, real local HTTP server as fake vendor, scenarios as data | 59 / ~330 | 14/15 | 0 failures | 7/10 |
| Golden + decision tables | 137 / ~550 | 15/15 | 1 break (one table imported an internal function) | 8/10 |

- **Conventional** lost points for pinned log wording, call counts and limits the spec never stated. Its perfect bug score came with a broken refactor: it caught bugs by pinning the implementation.
- **Golden only** missed one bug because its fake store had one global on/off switch, so a write-path failure after a successful read was never exercised. Its weak assertions ("A or B", "is defined", "does not contain") each traced back to an ambiguous spec.
- **Golden + tables**: its scenarios alone caught 12/15; the tables caught the rest. The scenarios missed boundaries and one field × action cell, which the golden-only suite did catch as plain scenarios. The single refactor break was the one table that imported an internal function.

## Lessons

- **Black box is enough as a form.** Misses came from scenario selection and fake fidelity, not from testing through the public entry point.
- **Fakes fail per operation** (rule 11): a global switch hides "read succeeds, write fails".
- **Tables are fine only when every row goes through the public entry point** (rule 5).
- **Budget by run time, not count** (rule 14): a cap on scenario count squeezed out boundary rows and per-operation faults.
- **Weak assertions point at the spec** (rule 6): narrow the spec, then pin one outcome.
- **A perfect bug-catch score with a failed refactor is a false signal** (rule 15): always run both halves of the strength gate.
