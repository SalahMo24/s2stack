---
name: coding-conventions
description: >
  Coding conventions for writing and reviewing product code: every absent state
  named in the type (no null, undefined or magic values), expected failures as
  Result values with closed per-port reasons, logging identifiers and sizes only,
  one deployable with in-process module contracts and bulkheads, ports and
  adapters, and small type rules. Use when writing or changing code, designing a
  port, module or service split, or reviewing code against conventions; also when
  adopting these rules in an existing codebase. Do NOT use for a fresh-eyes style
  review of a diff (use code-style-review), for what tests to merge (use
  golden-tests), or to settle a disputed convention (use rules-trial).
---

# Coding conventions

The goal: no reader guesses whether a value is missing by accident or by design, every failure a caller must handle is in the signature, and the compiler forces every caller through every state. The disputed rules were settled by a blind trial; the lesson behind each is in [`references/evidence.md`](references/evidence.md).

Apply the rules to the code you write or change. Older code is converted one port at a time ([`references/migration.md`](references/migration.md)); do not widen a change to fix it.

## Absence

Detail and examples: [`references/absence-and-errors.md`](references/absence-and-errors.md).

- Declare no `null` and no `undefined` in your own types. Narrow what the language or a library produces (map lookup, indexing, environment, optional schema fields, vendor JSON) in the statement that produces it; never return, store or pass it on.
- Optional properties only on raw input shapes (wire schemas, option bags), parsed once at the boundary into a type where every field is present.
- Name every absent or empty state in the type: a literal on a branded or non-string base (`number | 'unlimited'`), or a tagged union (`{ kind: 'unassigned' } | { kind: 'assigned'; name }`). A literal is allowed only when the base's own parser rejects it; if `'none'` is a valid model name, `ModelName | 'none'` is ambiguous, so use a tagged union. An update field is `keep | clear | set(value)`.
- Never an in-range magic value (`'NA'`, `-1`, `''`, `0` for "not set"), never `string | 'literal'`, never a parse failure mixed into a value (`Cursor | 'invalid'`): a parser returns a result.
- Default only when the default behaves exactly as if the caller had sent it (`[]`, `0` for a count, `false` for a flag off), applied once at the parse.
- Compare with the named state; never test a value by truthiness.
- Tie a check over "every field" to the type (a mapped type over the keys), so a new field fails compilation instead of being skipped.
- Refuse a partial update over stored data that fails to parse (corrupt or old format); only a full replace overwrites it.

## Errors as values

- Classify with one question: can this happen in production with correct code and valid config? **Yes** (network, vendor status or body, caller input, clock, concurrency, quota, a store being down) is an expected failure, returned. **No** (unreachable branch, broken invariant on your own data) is a bug, thrown.
- Return expected failures as `{ ok: false; reason }` with one small shared `Result` type and a closed set of reasons per port, named for what the caller can do. A failure that carries data the caller acts on (`retryAfterMs`, `expected`/`actual`, a problem list) is a member of the same union, not a second result type. No error classes for expected failures; the one fault class is for bug assertions. An async function never rejects on purpose.
- One condition, one channel: a method reports a condition by value or by throw, never both; sibling methods on a port agree.
- Convert throw to value once, in the adapter. A `try` wraps exactly one call into an external dependency and none of your own code (no parsing, mapping, logging or branching inside it). Because nothing of yours is inside, its `catch` maps every error to the port's closed reasons (`cancelled` when the caller's signal aborted, else for example `unavailable`) and logs the error's type once. No rethrow.
- Translate a reason only where the vocabulary changes, in one exhaustive `switch`; a layer that cannot decide passes the result through.
- A caller's reason union is flat: list the dependency's reasons it passes on, translated. Never nest a dependency's union as a field (`{ reason: 'quote_failed'; cause: QuoteReason }`); nesting duplicates reasons across unions and forces a second `switch` at every boundary.
- Validate the caller's input before the reads and calls it guards, so a store outage never hides a bad request.
- Data a caller acts on stays a field through every layer, including the transport: a retry hint or a list of problems goes into the response body as data, never only into the message text.
- A call that accepts an abort signal has a distinct `cancelled` reason.
- `throw` in three places only: bug assertions (`assertNever`, broken invariant), aborting startup on invalid config, and a transport adapter turning a value into a protocol status. Bug assertions throw the one fault class with an authored constant message; invalid config is never a bug assertion: the parser returns a result, and the composition root aborts startup for config the whole process needs, or marks an isolated module unavailable for config only that module needs (see startup isolation below).
- One last-resort handler per process boundary (request, task, unhandled rejection). Everything it catches is a bug to fix; it is counted and alerted on, and logged with its type and, for your own fault class, its authored message.

## Logging

- Log structured objects, never interpolated strings.
- Log identifiers and sizes: correlation id, operation, outcome, latency, error code, byte and item counts. Never content: tokens, credentials, arguments, request or vendor bodies, user-supplied text.
- Log a caught failure's type (`exception.type: error.name`); add a message only when its text is known to be safe, never a library's or vendor's message.
- Convert once, log once: the adapter logs the cause; the boundary that ends the request logs the outcome; no layer re-logs.
- Log data you drop: a vendor value you cannot use (an unparseable cursor, a skipped item) leaves a warn line with identifiers and sizes.
- A failing observer (metrics, logging, audit delivery) never turns a successful result into a failure.
- A user-facing validation message names the field and the rule in plain words, never a schema library's codes; stack traces stay in logs.

## Modules and deployment

Detail: [`references/modules-and-deployment.md`](references/modules-and-deployment.md).

- One deployable by default: modules behind strict in-process contracts, isolated by per-module bulkheads (timeouts, concurrency limits, abort signals, startup isolation so one misconfigured module is unavailable while the service starts).
- A separate deployment needs a stated, concrete reason (unboundable CPU or memory, a native dependency, a credential that must not share a process, a different scaling profile). Keep the in-process contract so a split is a deployment change, not a rewrite.
- Enforce module separation by imports: a lint allow-list per module.
- Module contracts are shaped by callers: when other modules call into a module, expose its interfaces, value types and error codes in a small contract package; callers import that, never the implementation, and only the composition root builds concrete types. Split a module's contract into separate interfaces when two callers use it with little or no overlap—not speculatively per feature or method. In structurally typed languages (Go, TypeScript), a single caller that needs a narrow slice may define its own small interface locally instead of adding one to the contract package.
- Derive dependent deadlines from their parts: when one timeout must outlast others (a stale-work window, a shutdown drain), compute it from the parts it covers plus a margin and assert the relation at startup. Work detached from the caller's cancellation still gets its own deadline.
- Ports and adapters: no storage mechanics in an application handler; format and vendor adapters know nothing of the domain; expected outcomes are in every port's return type.
- A lifecycle is one transition map owned by the model; every status change asks it.
- `create` validates; rehydrating a stored record does not, so a tightened rule never makes old rows unloadable.
- Parse, then decide: code that reads a format returns typed values and what it could not read; separate code decides what they mean.

## Small type and naming rules

- `unknown`, then narrow; named types over `object`; `const` before `let`.
- Derive a shape from its first declaration (`Pick`, `Omit`, intersection); a response type `implements`/`satisfies` its result so a new field fails the build until mapped.
- Durations carry units in the name or type; numeric config is bounded to what the runtime accepts; config is validated for how it is used (a base URL carrying a query or fragment, which would build a malformed request, is refused). Decision code takes an injected clock, wired to the real clock once at the composition root; the running system exposes no way to set its clock from outside, so golden scenarios use real time with short configurable windows and timeouts.
- Export a symbol only when another file imports it.
- Honest names: `validate*`/`assert*` throw or return nothing, `is*`/`has*`/`can*` return a boolean and change nothing; a conditional write says so and returns whether it applied. Rename when behaviour changes.
- One name per concept through every layer.
- Helpers return what they found; they do not push into a caller's array.
- More than five parameters, or adjacent swappable parameters of one primitive type, become an options object, unless the signature is fixed by a spec or a published contract. Branded parameter types (`Usd`, `Seq`) also make swaps a compile error; where outside callers supply such a value, export the parser or constructor that mints it.
- Money and other exact decimals use integer minor units (or a decimal type), converted once at the boundary; never a float compared with a tolerance.
- A bare offset (`+ 1`) gets a named constant; an invisible or look-alike character is written as an escape.

Compiler and lint settings that enforce most of this, and what stays review-only: [`references/enforcement.md`](references/enforcement.md).

## Review checklist

Every item holds for the lines you changed:

- [ ] No `null`, `undefined`, optional property (outside raw input shapes) or magic value in declared types; every absent state named; no truthiness tests.
- [ ] Expected failures are `Result` values with closed, flat per-port reasons (payload as members, no nested unions, no second result type), converted in an adapter `try` that holds one external call and none of your code, handled at one boundary; signal-taking calls have `cancelled`; `throw` only in the three places.
- [ ] No content, token or library message in a log or user message; dropped data logged; user messages name field and rule; actionable failure data reaches the caller as fields.
- [ ] New module or deployment follows the one-deployable rule; imports stay inside the module's allow-list; cross-module callers depend on contract-package interfaces (split where callers have little overlap), never an implementation.
- [ ] Every timeout that must outlast others is derived from them and asserted at startup; detached work has its own deadline.
- [ ] Lifecycle in one map; parse separate from decide; names honest; no unused export.
