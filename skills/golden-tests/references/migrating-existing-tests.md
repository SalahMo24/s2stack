# Migrating existing tests

For a codebase whose merged tests are unit, integration, conformance or vendor-contract specs written before these rules.

## Status of existing specs

Existing specs become **development tests** the day the golden suite is adopted. They stay while they help, and are removed as golden scenarios replace them. Nothing is rewritten in place to "look golden"; a unit spec of an internal function has no golden equivalent, only the promise it was indirectly protecting does.

## Order

1. **Pick one area** (one public operation or a small group). List its promises from the spec and from what callers rely on; where the spec is silent, decide and write it down before writing rows.
2. **Write the golden table** for the area, walking `coverage-checklist.md`.
3. **Map old specs to rows.** For each existing test in the area, name the row that now covers its promise, or mark it as testing the implementation (log wording, call counts, internal state, unstated limits). Implementation-only tests need no replacement.
4. **Prove the replacement** with the strength gate (`strength-gate.md`) on the area: seeded bugs killed by the golden rows alone, refactor clean.
5. **Delete the replaced specs** in the same change. Point CI at the golden suite for the area.
6. Repeat per area until CI runs only the golden suite. Then add the lint rule rejecting internal imports from golden test files.

## Recorded vendor payloads

Payloads that existing contract specs replay (fixtures, cassettes, interception recordings) become **scenario inputs**:

- Move each one to a fixtures folder, typed (a schema or type per vendor operation), and served by the scripted vendor server (`scenario-format.md`) instead of an interception library.
- List each in a provenance file: vendor, operation, scenario, captured from, date, redactions.
- Drop payloads that were invented rather than captured; capture real ones (redacted) for the rows that need them.

## Vendor drift

A contract spec that fails when the vendor changes its format is not a test of your system. Replace it with a **scheduled re-record-and-diff job**: on a schedule, call the vendor's sandbox (or a canary account) for each recorded operation, re-record, redact, and diff against the committed payload by shape. A diff opens a task; the golden scenarios then get new inputs once the change is understood.
