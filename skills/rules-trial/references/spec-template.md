# Spec template

One spec, identical for every writer. Its job is to make every disputed rule bite: a requirement that every rule set satisfies the same way measures nothing.

## What a good trial spec has

- **Real shape.** Mirror code your team actually writes: a client for an external vendor, a small store, a parser at the boundary, a handler that maps outcomes to user-facing codes. Synthetic puzzles reward cleverness, not conventions.
- **Every disputed point forced.** For each rule under dispute, at least one requirement that cannot be met without taking a position. Disputing absence handling? Include a field that can be absent, deliberately cleared, or never set, and an update that can keep, clear or set it. Disputing error style? Include expected failures (vendor down, not found, invalid input) and genuine bugs.
- **Hidden invariants.** A few requirements that are easy to miss and that a convention should make hard to miss: "report every problem at once, never echo values", "a stored value that fails parsing must be handled explicitly", "the caller's cancel signal and our own timeout are combined", "stop reading after the size cap". These separate rule sets more than the happy path does.
- **Explicit outage decisions.** "Store unavailable must be handled by each caller-facing function; decide and state the behaviour." Writers must choose; judges can compare choices.
- **Small.** Two parts, each a few hundred lines when written. Larger specs spend writer runs on volume, not on the rules.
- **A compile gate.** Strict type-check (or your language's equivalent) with zero errors. A writer that cannot compile has not produced a comparable artefact.
- **Stub the infrastructure.** Give minimal interfaces for databases or caches and say any method may fail; do not ask writers to implement them.

## Template

````markdown
# Module spec (identical for every writer)

Write <language, version, strictness> for two small modules that mirror real usage. Plain code, no framework.
Use <parsing library> for input parsing. Use the platform's HTTP client.
For the store, code against this minimal interface (do not implement it):

```ts
interface KeyValueStore {
  get(key: string): Promise<string | null>;
  set(key: string, value: string, ttlMs: number): Promise<void>;
  del(key: string): Promise<number>;
}
```
Any store method may reject (connection refused, timeout).
The `null` above and the optional fields below are raw input shapes (a library's interface, environment, call arguments), allowed at the boundary; writers narrow them under their own rule set.

## Part 1: Vendor integration
- `parseSettings(env)`: needs <URL (http/https)>, <token>, <account id>; optional <timeout ms> (default 10000; 0 is invalid).
  Report every problem at once; never echo values.
- `VendorClient` with `listItems` and `getItem`:
  - Takes the caller's cancel signal and combines it with its own timeout.
  - Classifies vendor outcomes: network error / timeout / 5xx / 429 -> unavailable; 401/403 -> unauthorized;
    404 -> not found; other 4xx -> rejected; body that fails the schema -> unexpected;
    body larger than 1 MiB -> too large (stop reading).
  - Never logs the token or vendor body text. Logs through `logger: { warn(msg, fields) }`.
- Two handlers, each `(args: unknown, signal) => Promise<Result>` where `Result` is a success `{ result, next_cursor }`
  or a failure `{ error: { code, message } }` with codes `<closed list>`:
  - `list_items` args: `<required id>`, `<optional filter; absent means all>`, `limit` (optional, 1-100, default 25),
    `cursor` (optional; absent means first page; an invalid cursor is a user error).
  - `get_item` args: `<id>`. Two vendor fields may be absent with distinct meanings
    (e.g. "unassigned", "never seen"); the result must make both states clear to the caller.
  - User-facing messages say what happened and how to narrow the request.

## Part 2: Per-user store
Per-user settings stored as JSON under `<prefix>:<subject>` (TTL 30 days):
- `<field A>`: a value, or the user chose none, or never set (treat never set as "none" for behaviour,
  but keep the distinction for display).
- `<field B>`: a positive integer, or unlimited.
- `get(subject)`.
- `update(subject, patch)`: for each field the caller can leave it unchanged, clear it back to "never set",
  or set a new value. Validate the patch.
- `<decision>(subject)`: the value to act on now, or a clear reason there is none.
- Store unavailable must be handled explicitly by each caller-facing function; decide and state the behaviour.
- A stored value that fails parsing (old format, corruption) must be handled explicitly.

## Deliverables (in your module folder only)
- Source files for both parts, plus one short `NOTES.md` (max 15 lines) listing the decisions the rules forced.
- Type-check with <command> using a config you write in your folder (strict, plus any options your rule set requires).
  It must compile with zero errors.
- No tests needed. Write production-quality code as if it will be reviewed.
  Follow your rule set exactly; where it is silent, use good judgment.
````

## For a test-strategy trial

Reuse the same spec as the behaviour contract the suites test against, and add:
- The public entry file (`index.ts` or equivalent) is the only import a suite may rely on; say so in the writer brief, not in the spec, if importing internals is itself one of the strategies under trial.
- A cap on suite size (for example, 60 scenarios or 250 tests) so strategies are compared at similar effort.
- Ask each suite's `NOTES.md` for: what is covered, what is deliberately not covered, coupling the spec forced (shapes the spec leaves open but the suite asserts), and spec ambiguities found.

## Lesson from real runs

Writers and suite authors surface spec ambiguity in their notes ("tests accept either of two codes because the spec leaves it open"). Collect these: an ambiguous requirement makes candidates differ for reasons unrelated to the rules, and should be closed before the next trial.
