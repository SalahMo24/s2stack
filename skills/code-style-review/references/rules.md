# Rule cards

Adapted from TigerStyle and The Power of Ten for application code. Low-level rules are translated, not imported: memory limits become bounded batches, queues and payloads; assertions become explicit outcomes at the state owner; there are no assertion quotas and no crash-the-process behavior. Examples are plain TypeScript with invented domain names. A **Other languages** line appears only where a rule reads differently outside TypeScript.

---

## CS-01 Cohesive functions

**Why:** a function that both decides and mutates in several places hides which step owns the state.

**must-fix**
- A helper mutates an argument or shared object that its caller also mutates (two owners of one mutation).

**consider**
- More than 70 non-blank, non-comment lines, more than 3 nesting levels, or more than 5 independent parameters in a changed function.
- A boolean parameter that switches the function between two behaviors.
- A `let` declared before a `try` and assigned inside it only so the value outlives the block, outside the one-call adapter shape of CS-06. Move the `try` into the adapter, which returns a `Result`, and narrow that result with a `const`.

**Bad → good**
```ts
// bad: helper silently mutates the caller's object
function applyFee(order: Order, fee: Money): void {
  order.total = order.total.add(fee);
  order.feeApplied = true;
}

// good: helper computes, owner mutates
function feeFor(order: Order, policy: FeePolicy): Money {
  return policy.rate.of(order.subtotal);
}
order.applyFee(feeFor(order, policy));

// bad: let exists only to escape the try scope; the catch logs and rethrows
let sheet: Sheet;
try { sheet = await reader.read(file); } catch (error) { report(error); throw error; }

// good: the read is an adapter call that returns a Result; narrow it with a const
const read = await sheets.read(file, signal);   // Promise<Result<Sheet, { reason: 'unreadable' } | { reason: 'cancelled' }>>
if (!read.ok) return fail(read.reason);
const sheet = read.value;
```

**Other languages:** the `let`-before-`try` heuristic is TypeScript/JavaScript-specific (block-scoped bindings); skip it where `try` does not open a scope (Python) or errors are returned (Go, Rust).

**Not a violation**
- A long function that is one transaction or one ordered business procedure; splitting it would scatter the atomic step.
- Fluent builders and query builders that mutate `this` by design.
- Many parameters passed as one typed options object.
- A `let` reassigned for a real reason (an accumulator, a retry loop's last error).

---

## CS-02 Deterministic decisions

**Why:** a decision that reads the clock, config or randomness internally cannot be reproduced or tested at its boundaries.

**must-fix**
- `new Date()`, `Date.now()`, `Math.random()`, `process.env` or a config-service read **inside** a domain policy, value object or pure decision function.

**consider**
- A decision depending on an unlisted input (a module-level cache, a singleton) that a caller cannot supply in a test.

**Bad → good**
```ts
// bad
isExpired(): boolean { return this.expiresAt < new Date(); }

// good
isExpired(now: Date): boolean { return this.expiresAt <= now; }
```

**Other languages:** the same reads by other names: `time.time()`, `datetime.now()`, `random`, `os.environ` (Python); `time.Now()`, `rand`, `os.Getenv` (Go).

**Not a violation**
- Handlers, adapters and repositories reading the clock or config and passing it in: that is the boundary.
- Generating ids at creation in a factory or repository.

---

## CS-03 Meaningful types, names and outcomes

**Why:** a value that can mean several things (null = not requested / failed / empty) forces every reader to guess. The absence and outcome conventions are defined in `coding-conventions`; this card lists what a reviewer can spot.

**must-fix**
- A `switch` or `if/else` chain over a union or enum on a changed line with no exhaustive `never` check.
- One return value encoding distinct outcomes indistinguishably (`[]` for both "no results" and "search service unavailable").
- `null`, `undefined` or an optional property introduced in a declared domain type (field, parameter, return type) on a changed line. Name each absent state instead (`{ kind: 'not_requested' }`, `{ kind: 'draft' }`).
- `any` introduced on a changed line where the shape is known.
- A field added in the diff that nothing reads, that always holds the same value, or whose type is a single literal with no sibling variant.
- A possibly-absent value assigned to a field or parameter that claims presence, with no guard, where the compiler will not catch it (strict null checks off, or a language without null safety).

**consider**
- Numeric names without units (`timeout`, `amount`) where units vary (`timeoutMs`, `amountCents`).
- Generic names (`data`, `result`, `info`) for values with a domain meaning.
- A `!`, `as`, or "should never happen" throw on a changed line whose type still allows the empty or contradictory state (`sessions[0]!`, `loading` together with `error`). Strengthen only that use site (`NonEmpty<T>`, a discriminant).
- Two same-shaped primitives that can be swapped on a changed signature (customer id vs order id, dollars vs cents) left as plain `string` or `number`. Brand them (`type OrderId = string & { readonly __brand: 'OrderId' }`) with a verifying parser; never brand through `as`.
- A second discriminator name (`ok`, `kind`, `outcome`, `status`) or a second name for one concept introduced into a module that already has one.

**Bad → good**
```ts
// bad: empty list hides an outage
async function fetchFlags(id: string): Promise<Flag[]> {
  try { return await vendor.flags(id); } catch { return []; }
}

// good: the failure is in the signature with closed reasons, and handled exhaustively
type FlagCheckFailure = { reason: 'unavailable' } | { reason: 'cancelled' };
// fetchFlags(id, signal): Promise<Result<Flag[], FlagCheckFailure>>

const check = await fetchFlags(id, signal);
if (check.ok) return decide(check.value);
switch (check.reason) {
  case 'unavailable': return fallback();
  case 'cancelled': return fail('cancelled');
  default: return assertNever(check);
}

// bad: the type still allows empty, so the assertion hides it
function newest(sessions: Session[]): Session { return sessions[0]!; }

// good: empty cannot be passed here
type NonEmpty<T> = [T, ...T[]];
function newest(sessions: NonEmpty<Session>): Session { return sessions[0]; }

// bad: id is string | null; nothing stops null reaching the response
type Order = { id: string | null; createdAt: Date };

// good: the absent state has a name, and only a saved order has an id
type Order =
  | { kind: 'draft'; createdAt: Date }
  | { kind: 'saved'; id: OrderId; createdAt: Date };
```

**Other languages:** exhaustiveness is built in for Rust `match` and Kotlin `when` over sealed types; in Python use `typing.assert_never`; in Go, which has no sum types, use a closed set of constants plus an exhaustiveness linter. "No null in declared types" reads as no `Optional[...]` / `None` sentinel (Python), no nil pointer as a meaning (Go), no `Option` where the `None` case has more than one meaning (Rust).

**Not a violation**
- A wire, database or library type mirrored exactly at the boundary, before it is parsed into a domain type with named states.
- A `default` branch in a switch over an open, external string set, with explicit handling.
- `T[]` where empty is a valid result of a total operation.
- A brand, `NonEmpty` or new discriminant on symbols the diff does not change.
- A field required by an interface the type implements, or read only by a test double's assertion that is the point of the test.
- A different discriminator on a type owned by another module or a library.

---

## CS-04 Validate and normalize at the boundary

**Why:** a type declaration does not validate external JSON; casts move the failure deep into business logic.

**must-fix**
- `as SomeType`, `<SomeType>` or `!` applied to external HTTP responses, message payloads, job inputs or JSON columns without runtime validation on the same path.
- A user-defined guard (`isX` / `hasX`) that types that same external data as a full domain type after checking fewer fields than the type requires (`'id' in data`).
- The same raw vendor field or status normalized in more than one place, or raw vendor strings compared in domain code.

**consider**
- Normalization (trim, case, blank to absent) that differs between a reader and a writer of the same field.
- `as SomeType` on an object literal where `satisfies SomeType` would check the value and keep the literal types.

**Bad → good**
```ts
// bad
const body = (await http.get(url)).data as VendorReport;
if (body.status === 'APPROVED_V2') { /* ... */ }

// bad: one field checked, whole type claimed
function isReport(data: unknown): data is VendorReport {
  return typeof data === 'object' && data !== null && 'id' in data;
}

// good: parse once, carry the canonical value
const parsed = parseVendorReport(rawBody); // rawBody: unknown; the project's schema parser returns Result<VendorReport, { reason: 'malformed' }>
if (!parsed.ok) return fail('malformed_report');
if (parsed.value.status === ReportStatus.Approved) { /* ... */ }

// good: object literal keeps its literal types
const policy = { status: ReportStatus.Approved, limitCents: 50_000 } satisfies FeePolicy;
```

**Other languages:** the cast is `typing.cast` or an unvalidated `TypedDict` (Python), an unchecked type assertion on decoded `any` / `interface{}` (Go), `serde_json::from_value` into a type with no validation of its invariants (Rust). Parse with the project's schema library (pydantic, a validating decoder) at the boundary.

**Not a violation**
- Casts on data already validated upstream on the same path; check the caller.
- A guard that checks every field it claims, or that delegates to the schema already used on that boundary. Do not add a schema library for one guard.
- `as const`, `satisfies`, casts in tests, and narrowing casts annotated `// safe: <reason>`.

---

## CS-05 Invariants enforced at the state owner, at commit

**Why:** a check done before an `await` can be stale by the time the write happens; a write that matched no row is silent.

**must-fix**
- A narrow update or conditional write whose affected-row count is ignored.
- A read → `await` external call → write sequence where the write neither re-reads under lock nor uses a conditional predicate (revision, status, owning id).
- Saving a full object loaded before an external wait when the operation owns only some fields.
- An invariant violation returned as a silent no-op instead of an explicit outcome value (or a throw, when it can only be a bug).

**Bad → good**
```ts
// bad: stale check, unchecked write
const attempt = await attempts.get(id);
if (attempt.status !== 'pending') return;
const result = await vendor.submit(attempt);
await attempts.update(id, { status: 'submitted', ref: result.ref });

// good: the commit carries the precondition and its result is checked
const written = await attempts.updateWhere(
  { id, status: 'pending', revision: attempt.revision },
  { status: 'submitted', ref: result.ref, revision: attempt.revision + 1 },
);
if (written.affected === 0) return fail('stale_attempt');
```

**Not a violation**
- An unchecked affected count where zero rows is an explicit, documented and logged outcome (idempotent cleanup).
- A write inside the same transaction and lock that performed the check, with no `await` on external work in between.

---

## CS-06 Failures as values, never swallowed or misclassified

**Why:** swallowed or misclassified errors turn defects into wrong business decisions. The convention is defined in `coding-conventions`: an expected failure is a returned `Result` with a closed set of reasons; a `try` wraps exactly one call into an external dependency and none of our own code, so its `catch` may map every error to the port's closed reasons (`cancelled` when the caller's signal aborted, else for example `unavailable`), logging the error's type once, with no rethrow; `throw` is only for bug assertions, aborting startup, and mapping to a transport response at the edge. This card lists the patterns a reviewer can spot.

**must-fix**
- An expected failure (one the caller must decide on: not found, rejected, unavailable, invalid input) thrown instead of returned as a value with a closed reason.
- A `throw` outside the three allowed uses (bug assertion, startup abort, transport mapping at the edge), including a rethrow from an adapter `catch`.
- A catch-all whose `try` also contains our own code (parsing, mapping, logging, branching), so our bugs are reported as vendor outcomes.
- A promise on a changed line that is neither awaited, returned, nor given a `.catch`.
- `return promise` inside a `try` whose local `catch` is meant to handle its rejection (needs `return await`).
- `catch {}`, or a `catch` that only logs and continues where the caller reads success as "the work happened".
- An adapter `catch` that maps a caller's abort to the same reason as a dependency failure (no distinct `cancelled`).
- A function that reports the same condition both by return value and by throwing, so a caller handles it twice.
- Sibling methods on one interface or class that surface the same condition differently (one returns `false`, one throws, one returns an empty value).
- A converted error whose type is not logged, or one logged again by a caller after the adapter logged it. The cause is recorded exactly once.

**Bad → good**
```ts
// bad: our own map() is inside the try, so a bug in it is reported as "vendor down"
try { return ok(map(await vendor.call(req, { signal }))); } catch { return fail('unavailable'); }

// good: the try holds only the vendor call; every error maps to a closed reason; our code runs outside
let raw: VendorResponse;
try {
  raw = await vendor.call(req, { signal });
} catch (error) {
  if (signal.aborted) return fail('cancelled');
  this.log.warn('vendor call failed', { requestId: req.id, 'exception.type': errorName(error) });
  return fail('unavailable');
}
return map(raw);   // map returns a Result; a bug in it reaches the last-resort handler as a bug

// bad: an expected outcome thrown; every caller needs try/catch to decide
if (!customer) throw new Error('customer not found');

// good: a value with a closed reason
if (customer.kind === 'missing') return fail('customer_not_found');
```

**Other languages:** Go and Rust already return errors as values; the patterns become an ignored error (`_ =`, `.ok()` dropping it), `panic` / `unwrap` / `expect` on an expected failure, and a wrapped error without its cause (`%w`, `source`). In Python and Java, read "throw" as `raise` / `throw` and keep the same allowed uses.

**Not a violation**
- Deliberate fire-and-forget with `void` plus an explicit `.catch` that logs with a correlation id.
- A `throw` for an impossible state (a bug), or a transport adapter at the edge mapping a value to an HTTP status or exception the framework needs.
- A boundary (request handler, job wrapper) that logs the request's outcome (the reason code) after the adapter logged the cause.
- A `catch` that maps every error to a closed reason when its `try` holds exactly one call into an external dependency: nothing of ours is inside, so nothing of ours is misclassified.
- A method pair whose names state the difference (`markFailedIfPending` returns a result, `markFailed` treats a non-pending state as a bug).
- The `let` before the adapter `try` in the good example above: it is the one-call `try` shape, not a CS-01 hit.

---

## CS-07 Bounded work

**Why:** input-driven size, retries and waits without limits become outages under real traffic.

**must-fix**
- `Promise.all`, a loop or recursion over a collection whose size comes from input, a vendor or an unpaginated query, with no cap or batching.
- A retry loop without a maximum attempt count or total deadline.
- A query without a limit on a table that grows with users or traffic, on a request path.

**consider**
- Per-call timeouts with no overall budget across auth, retries and fallback.
- No defined behavior when the budget is exhausted.

**Bad → good**
```ts
// bad
await Promise.all(ids.map((id) => vendor.fetch(id)));

// good
for (const batch of chunk(ids, MAX_VENDOR_BATCH)) {
  await Promise.all(batch.map((id) => vendor.fetch(id)));
}
```

**Not a violation**
- Collections with a structural bound (enum members, a fixed config list, a page already limited upstream).
- Existing shared helpers that already batch or limit (check before reporting).

---

## CS-08 Safe under retry, repetition and partial failure

**Why:** job runners, queue consumers, workflow engines and HTTP clients retry; "after commit" is not "eventually delivered".

**must-fix**
- A job, queue or workflow handler on a changed path that creates a record or calls a mutating remote API with no idempotency key, natural-key upsert or existence check.
- An event published or remote mutation issued before the transaction that records it commits, with no recovery path.
- A lost remote response treated as "nothing happened" and retried without an idempotency key or a reconciling read.

**consider**
- Several side effects in sequence with no statement of what has committed if the second fails.

**Bad → good**
```ts
// bad: a retried job creates a second transfer
await ledger.createTransfer({ amount, to });

// good: retries converge on one transfer
await ledger.createTransfer({ amount, to, idempotencyKey: `${jobId}:${attempt.revision}` });
```

**Not a violation**
- Read-only handlers.
- A side effect explicitly documented as best effort, with a log carrying a correlation id.

---

## CS-09 Identifiable evidence

**Why:** an operation whose outcome cannot be found in logs or metrics cannot be debugged or measured.

**must-fix**
- A password-reset token, session token, passcode or other authorization value, or personal data such as an email address, in a log line, error message or metric label.
- Printing to stdout/stderr (`console.log`, `print`, `fmt.Println`) instead of the project's structured logger.
- A new failure branch with neither a stable reason code nor a structured log identifying the subject (the order, account or job id).

**consider**
- Log messages built by string interpolation instead of structured fields (`{ message, step, orderId }`).
- Changing an existing reason code or message that dashboards or alerts may match on, without noting it.

**Bad → good**
```ts
// bad: the token grants access, the address is personal data, and the line is interpolated
logger.info(`reset token ${resetToken} sent to ${email}`);

// good
logger.info({ message: 'password reset sent', step: 'reset.send', accountId, correlationId });
```

**Not a violation**
- Logging an internal entity id that grants nothing on its own.
- Printing in a CLI whose output is its interface.

---

## CS-10 Tests prove the guarantee and its violation

**Why:** a test that only exercises the happy path, or mirrors the implementation, passes when the guarantee breaks. The expectation rules are defined in `golden-tests`.

**Scope:** the must-fix and consider lists apply to merged golden scenarios (black-box rows driven through the public entry point; see `golden-tests`). Development tests on the feature branch are deleted before merge; check them for one thing only: the test fails if the guarantee breaks.

**must-fix**
- An expectation computed by running the code under test: importing it, calling a copy of its algorithm, or pasting its current output into the row unreviewed (a **self-referential assertion**). The expected value comes from the specification, a hand-worked example, or an independent oracle.
- New or changed decision logic (guard, policy, transition, normalization) with scenarios covering only accepting cases: no rejecting or violating row.
- A skipped or to-do scenario (`it.skip`, `xit`, `it.todo`) or a commented-out assertion added on a required case.
- A weakened expectation ("is defined", "was called", "A or B" replacing an exact outcome) in the diff without a stated reason.

**consider**
- Givens that use only default or empty values where the system distinguishes them (accidental clearing stays invisible).
- Sleeps used to wait for async completion instead of a bounded observable condition.

**Bad → good** (rows in the shape of `golden-tests` [scenario format](../../golden-tests/references/scenario-format.md))
```ts
// bad: self-referential; the expected total comes from the implementation, so it passes whatever it returns
import { cartTotal } from '../../src/pricing';
const prices = { A: 1250, B: 499 };
const lines = [{ item: 'A', qty: 2 }, { item: 'B', qty: 1 }];
{ id: 'ORD-020', name: 'Totals a two-line order', requirement: 'R-2.1',
  given: { prices },
  when: { method: 'POST', path: '/orders', body: { lines } },
  then: { status: 201, body: { status: 'placed', totalCents: cartTotal(lines, prices) } } }

// good: hand-worked from the spec (2 × 1250 + 1 × 499), no internal import
  then: { status: 201, body: { status: 'placed', totalCents: 2999 } }

// bad: only the accepting row; passes even if the minimum-total guard is removed
{ id: 'ORD-030', name: 'Places an order at the minimum total', requirement: 'R-2.4 (minimum 1000)',
  given: { prices: { A: 1000 } }, when: { method: 'POST', path: '/orders', body: { lines: [{ item: 'A', qty: 1 }] } },
  then: { status: 201, body: { status: 'placed', totalCents: 1000 } } }

// good: add the violating row; it fails if the guard is removed
{ id: 'ORD-031', name: 'Rejects an order below the minimum total', requirement: 'R-2.4 (minimum 1000)',
  given: { prices: { A: 999 } }, when: { method: 'POST', path: '/orders', body: { lines: [{ item: 'A', qty: 1 }] } },
  then: { status: 422, body: { reason: 'below_minimum_total' } } }
```

**Other languages:** the same patterns under other names: `@pytest.mark.skip`, `t.Skip()`, `#[ignore]`; an assertion that only checks "no error" or "not nil".

**Not a violation**
- An approval file (a recorded expected output) whose values were checked against the spec or an independent source when recorded (see `golden-tests`).
- A property test comparing against a simpler, independently written reference implementation.
- The shape, tier or imports of development tests on the branch: flag only a missing guarantee.
- Pure wiring changes covered by an existing golden scenario.
