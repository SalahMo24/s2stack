---
name: golden-tests
description: Write, review or migrate a service's or module's merged tests as a golden suite, a black-box behavioural contract driven only through the public entry point, as data-row scenarios with given/when/then, one exact outcome each, faults per dependency operation, and a strength gate of seeded bugs, a rename refactor and a spec-valid rewrite. Use when adding tests for a behaviour change, deciding what tests to merge, reviewing a test diff, faking a vendor or store, or replacing unit/integration/contract specs. Do NOT use for throwaway prototypes, for the tests you write to build or check a change (verify-behavior-change), or to compare whole rule sets (rules-trial).
---

# Golden tests

**Principle.** Merged tests are the system's behavioural contract. They say what the service or module under test promises, and they stay valid if it were rewritten in another language with the same behaviour. A test that has to change when the implementation changes restates the code, and it is not merged.

Two kinds of test exist:

- **Golden scenarios**: the merged suite. Black box, through the **public entry point** (whatever outside callers use: an HTTP or RPC API, a CLI, a package's index), and nothing else.
- **Development tests**: anything written to build or check a change (unit specs of internals, call-level fakes, captures, comparisons). They live only on the feature branch and are deleted before merge (rule 2).

Where code has hundreds of possible outcomes, narrow the interface instead of testing them all. With closed outcome unions (an enum or tagged union of results and reasons), "one scenario per outcome and reason" becomes a mechanical check.

These rules come from a measured trial; read [`references/evidence.md`](references/evidence.md) when someone asks why, or proposes unit specs, tables of internals, or a scenario-count cap.

## Rules

### What is merged

1. **Merge only the golden suite.** It drives the system through its public entry points (through its real authentication path, with test credentials the harness issues, and its real configuration and environment) and imports nothing else. Make lint reject imports of internal paths from golden test files. CI runs only the golden suite.
2. **Delete development tests before merge.** They live only on the feature branch while they help. The [plan folder](../plan-behavior-change/references/plan-output.md#plan-folder) is merged with the feature and may hold **evidence** (plans, observations, comparisons, capture scripts that CI never runs), but no test code.
3. **Fake only the boundaries the spec names.** A vendor is a real local HTTP server scripted per scenario: status, body, headers, delay, oversized or truncated body, connection drop. Infrastructure (database, cache, queue, stream) is a container or a fake behind its port that fails **per operation**. Inject faults at the network or the dependency; the system under test carries no test hooks, fault-injection endpoints or settable clock, no class of your own is faked, and no HTTP interception library stands in for the server. Decision code takes an injected clock wired to the real clock at the composition root, and the running system exposes no way to set it from outside, so scenarios use real time (rule 14). Reach a row's given state through the public entry point too; write it straight into the store only when the entry point cannot reach it without waiting (an hour-old record, a thousand rows toward a daily cap), and then change as little as possible (move a timestamp on a record the API created rather than insert a whole row), since every direct write couples the row to the schema.
4. **Recorded vendor payloads are scenario inputs**: captured from the real system, typed, and listed in a provenance file (vendor, operation, scenario, captured from, date, redactions). Detecting vendor format drift is a scheduled re-record-and-diff job, not a test.

### How a scenario is written

5. **Every scenario has a stable ID, a plain-language name, given / when / then, and the requirement it proves.** Scenarios are data rows run by a small runner per area, so a reviewer reads the table and can state exactly what the system promises. A table of rows is fine when every row goes through the public entry point; state that rule above the table.
6. **One exact expected outcome per scenario.** Write the precise outcome code, shape or record. "A or B", "is defined" and "does not contain" as the only proof each mean the spec allows too much: narrow the spec, then write the scenario.
7. **Assert only what the spec promises:** outcome codes, public result shapes, audit records, what the vendor received, required hints in a user-facing message. Log wording, sentences that are not contract, call counts, internal state (cache keys, table rows behind the port) and limits the spec does not state stay out. Where the spec leaves a shape, a field order or a status open, compare only the fields it promises; whole-object equality on an open shape pins the implementation's choices and breaks on a valid rewrite. Compare decoded fields, never serialised bytes: a byte match pins the encoder's key order, spacing and trailing newline. Process and CLI output is asserted the same way: the variable name, code or version number the spec promises, not the sentence around it.

### What must be covered

Checklist with examples: [`references/coverage-checklist.md`](references/coverage-checklist.md).

8. **Every outcome of every public operation,** including every reason in a public outcome union. A reason with no scenario is an untested promise or dead code: add the scenario or delete the reason.
9. **Every stated limit:** lowest and highest valid value, and one step outside on each side.
10. **Every field × action** (set, clear, keep) on every field whose states differ.
11. **Faults per dependency operation,** never one global switch: read fails, write fails, slow past the timeout, fails partway through a multi-step flow, recovers. When a flow calls one operation more than once (two reads of different keys), fail each call on its own: a fake that fails every read stops the flow at the first one and never exercises the second.
12. **Prove negative promises with an observer that would see the violation:** a vendor request counter for "never called", a second server for "redirect not followed", the server seeing the client stop for "stops reading". Every observer is finite: a body or stream fake ends after a bounded number of chunks and the row asserts how many were pulled, so a regression fails the row instead of hanging or exhausting memory. Run a secret-leak check (tokens, credentials, caller arguments) on every scenario.
13. **Narrow before you multiply:** when an operation needs more than a few scenarios per outcome, narrow its interface (enums over free values, fewer knobs) instead of adding scenarios.

### Budget and strength

14. **Budget by run time, not by count:** about 5 minutes on a warm local stack, zero tolerance for flakiness (fix or quarantine within a day). Scenarios run in real time: make timeouts, windows and flush intervals configurable and set them short, since the system's clock cannot be set from outside. Short, but never short enough to cause the outcome a row is about: a row that proves "the caller's cancel stops the call" sets the timeout well above the step, or the timeout fires anyway and hides the bug. Observe the cancel where the boundary sees it: a scripted vendor server records the client closing the connection before the timeout could fire; where the public entry takes a dependency as a parameter, its fake checks the signal right after the cancel. Test data must never accumulate against the product's own limits: rows sharing one running system spread their identities across the limit's keys (countries, tenants, accounts), or the harness counts them and fails loudly before a limit is reached, so a growing suite never starts failing on a quota.
15. **Strength gate for larger changes:** run a seeded-bug set, a rename-only refactor and a spec-valid rewrite (every choice the spec leaves open made differently). Every seeded bug turns a scenario red, the refactor and the rewrite produce zero failures, and a bug caught by only one scenario gets a second look. Method: [`references/strength-gate.md`](references/strength-gate.md).

### Final design review

16. **Review what the design forced the suite to prove.** Rule 13 narrows the interface up front. Once the tests pass, have a fresh reviewer use the scenarios to find unnecessary inputs, states, outcomes or ordering constraints. Remove an obligation only when the design eliminates its cause and all required guarantees remain covered. Fewer rows are a possible consequence, never a target. Follow the [design review](references/design-review.md).

## Steps

1. List the public operations the change touches and each one's closed outcome set. Open outcomes or free-form inputs: narrow first (rule 13).
2. Write the scenario table from the behaviour contract before the implementation, ideally by someone who does not write the code, then the runner: [`references/scenario-format.md`](references/scenario-format.md) has the template, a runner sketch, a scripted vendor server and a per-operation store fake.
3. Walk the coverage checklist for what changed; each unchecked item becomes a row or a recorded reason it does not apply.
4. Run the suite once the whole change is built, not after each slice or module: it is the black-box check of the finished system, and slices are checked with build, lint and development tests. Confirm it is within budget and stable across repeated runs.
5. For a larger change, run the strength gate.
6. Run the [final design review](references/design-review.md). Record findings or a clean result. After any accepted simplification, repeat steps 3–5 on the revised build.
7. Before merge, delete development tests. Migrating an existing suite: [`references/migrating-existing-tests.md`](references/migrating-existing-tests.md).

**Done when** every rule above holds for what changed: every changed behaviour has rows with ID, name, given/when/then and requirement; every coverage item is a row or a stated non-applicability; no merged test imports an internal path; the final design review is recorded and the final build passes the suite within its time budget.

## When not to use

Throwaway prototypes and spikes whose behaviour is not yet a promise: test them however helps, and write the golden suite once the interface settles.
