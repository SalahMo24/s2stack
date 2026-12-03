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

## Second trial: against a project that already tests only at interfaces

A TypeScript project with in-process ports, an injected clock and a 30-second test lane trialled this skill against its own rules. One implementation of a vendor client, a per-work store and a transport had 15 seeded bugs and a rename-and-move refactor. Three suites, all importing only the public entry, were judged blind by two judges with the measurements. The judges shared a model family with the suite writers. They were shown 14/15 for the checklist suite; its 15th kill was found afterwards, when a re-run showed the matrix had recorded a crash as a pass.

| Suite | Kills | Refactor | Tests / lines | Judged (two judges) |
|-------|-------|----------|---------------|---------------------|
| Golden, condensed (rule 7 omitted by the trial lead) | 14/15 | 0 failures | 314 / 686 | 6.5 / 6 |
| Few tests, plus a mandatory walk of `coverage-checklist.md` with skipped items recorded | 14/15 by assertion, plus 1 by crash | 0 failures | 53 / 666 | 7.5 / 8 |
| Few tests, no checklist | 12/15 | 0 failures | 26 / 411 | 5 / 6 |

What it showed:

- **Golden against the checklist walk is unsettled.** Kills tied by assertion; the checklist used a sixth of the tests at about the same line count; golden had more redundancy, with one single-kill bug against eight. The judges' preference for the checklist rests mostly on precision, and that score is confounded by the missing rule 7 (next point). Rules 8–10 (every outcome, limit and field × action) stay as they are until a trial with the full rule set separates them.
- **The rename refactor separated nothing.** All three suites passed it. Yet both judges scored the golden suite 4/10 on precision: every row compared a whole object, pinning problem order, statuses and a stored format the spec left open. The trial's condensation had dropped rule 7, which forbids exactly that, so this is evidence for rule 7 and for a spec-valid rewrite in the strength gate, not against the skill.
- **The suite without the checklist missed a fail-open bug:** "decide allows while the store is down". Its store fake failed every read at once, so the flow stopped at the first read and never reached the second. Hence rule 11's per-call clause.
- **Short timeouts masked a bug in two suites.** A 20–40 ms harness timeout aborted the call whether or not the caller's cancel was wired through. Hence rule 14's clause.
- **An endless stream fake turned a kill into a hang** (97 s) and, in another suite, an out-of-memory crash that the run loop recorded as a pass. Hence the finite-observer clause in rule 12 and the run-validity check in the strength gate.
