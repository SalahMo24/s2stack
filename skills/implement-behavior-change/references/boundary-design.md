# Design where contracts meet

Use the sections that apply to the operation. These are decision criteria, not a mandate for new abstractions or a shared state framework.

## Meaning and valid combinations

Keep the evidence you requested apart from the business assessment you derive from it. "Completed with no results", "not requested", "malformed response" and "search service unavailable" mean different things even when a caller ends up taking the same documented fallback. Give alternatives that carry different data a discriminated union, put failures in a `Result` with a closed reason union (see `coding-conventions`), and handle both exhaustively:

```ts
type Search =
  | { kind: "not_requested" }
  | { kind: "completed"; results: SearchResult[] };     // an empty list is a real "no results"
type SearchFailure = { reason: "malformed_response" } | { reason: "unavailable" } | { reason: "cancelled" };
type SearchCheck = Result<Search, SearchFailure>;
```

Other languages: a sealed class, enum with payloads or tagged variant does the same job.

Validate structure and operation-specific completeness at the boundary; a type annotation does not validate vendor JSON. Normalise vendor statuses once, downstream code consumes the canonical value, and provenance is kept separately. An internal defect must not be swallowed as "vendor unavailable".

## Shared patches

Before changing a shared patch, trace each changed field from load through serialisation in every writer, including unrelated operations and full-object saves. An operation that did not decide a field must not write back its stale value. Record ownership in the plan or contract; a separate ledger is unnecessary.

Distinguish "leave as is", "clear" (where allowed) and "set". Make the three explicit rather than encoding them as absent versus empty:

```ts
type FieldUpdate<T> = { kind: "keep" } | { kind: "clear" } | { kind: "set"; value: T };
```

Resolve associated fields from the same authoritative facts. Do not fill missing metadata from a discarded source unless the contract permits that fallback. Return the persisted identifiers and status, not an object saved before a later update.

## Freshness and concurrency

Name the stable owner and the serialisation point. For read → external wait → write, the original model may no longer be current: use an expected revision, a conditional update or current locked state. Test the freshness predicate against different competing operations, not only repeats of one kind; a counter that does not advance on every competing path is not a sufficient revision.

Check subject, workflow and attempt identity in the write itself. Loading by a natural key or "the latest one" can select a replacement subject. A lock taken at save time does not repair an object merged from an old snapshot: apply an owned patch to current state, or reject or reconcile the stale work. Terminal decisions stay terminal unless an authorised transition changes them.

Keep transactions short: capture inputs, do external work, commit only if the evidence still applies. If external work needs different sequencing, state its ownership and recovery contract instead of applying this pattern blindly.

## Atomicity and delivery

Write history, projections and related records atomically where the contract requires it. Keep the caller's transaction through the whole persistence path; a helper that opens its own transaction can break the caller's lock or check.

State which effects are transactional, recoverably deferred or best effort. Publishing before rollback leaks a change that never happened; publishing after commit can still be lost on a crash. Durable intent, retries and deduplication solve different parts of delivery. Add an outbox or new storage only when the agreed guarantee and approved scope require it.

A remote success whose response was lost is an unknown outcome, not proof nothing happened. Retrying needs an idempotency key, a read-and-reconcile operation or an explicit safe-repeat contract.

## Callers and executable processes

Trace input defaults, response fields, error codes and side effects for the changed path and every other caller. Shared serialisation or persistence reaches operations outside the feature; trace them rather than assuming the changed entry point is the only user. Old callers that omit a new input keep their behaviour unless the change is agreed.

Inspect each executable root built from the code: API server, background worker, scheduled job, serverless function, CLI. A dependency wired in one root may be missing in another; when moving integrations between deployables, check each root's wiring, configuration and secrets. Test the real wiring without starting destructive polling. A source edit to a published library reaches applications only when its version and lockfile are adopted; keep clear which artifact a test loads.

For job or workflow definitions, check starter versions, registered definitions, failure handlers and executions already in flight. Keep removal and version retirement conditional on current evidence and explicit policy.

## Clarity and bounds

Pass time, configuration and evidence into decisions explicitly. Keep meaningful names and units. The owning function controls mutation; helpers compute coherent results. Review large or deeply nested functions without splitting an atomic responsibility to meet a line count.

Bound input-driven work and define what happens when the budget runs out. Per-request timeouts do not bound authentication, retries, fallback and queue waits together. Cancellation reaches ongoing work, or the caller is told what may still complete. On shutdown, stop accepting new work everywhere before draining outstanding work under one shared deadline.
