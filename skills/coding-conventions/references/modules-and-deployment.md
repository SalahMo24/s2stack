# Modules and deployment

## One deployable by default

Design a system as one service made of modules, each behind a strict in-process contract (a typed interface or port, data in and `Result` out, no shared mutable state). Most of what a separate deployment promises (failure isolation, independent change) is obtainable in-process at a fraction of the operating cost.

### Bulkheads per module

Failure isolation comes from bulkheads, applied per module:

- **Timeouts** on every outbound call and on each module call as a whole.
- **Concurrency limits** per module, so a slow dependency cannot take all workers.
- **Abort signals** passed down every call, so a caller giving up stops the work (and is reported as `cancelled`).
- **Startup isolation:** each module's config is parsed separately; a module with invalid config is marked unavailable (and reports so, with its name and the problem variable names, never values) while the service starts and the other modules serve. Only config the whole service needs aborts startup.

### When a separate deployment is justified

Split only with a stated, concrete reason, written down with the decision:

- CPU or memory use that cannot be bounded in-process (a parser or model that can exhaust the host).
- A native dependency with its own crash surface or build chain.
- A credential that must not share a process with other code.
- A scaling profile that differs enough to cost real money or latency when shared.

"Cleaner", "more independent" or "future scale" are not reasons. When you do split, keep the in-process contract unchanged and put a transport adapter on each side, so a split (or a merge back) is a deployment change, not a rewrite.

### Enforce separation by imports

Declare per module which modules and libraries it may import, as a lint allow-list (for example `no-restricted-imports` or an import-boundary plugin scoped per folder). A package manifest's dependency list does not enforce this: with hoisted dependencies, an undeclared import still resolves. A new library a module adopts is added to its list in review.

## Ports and adapters

- **No storage mechanics in an application handler.** The handler opens the transaction and passes its handle on. It never writes a query, sets a lock mode or tunes session settings. A repository method is named for the business step (`lockForUpdate(id, tx)`), not the mechanism (`setTransactionTimeout(tx)`), and owns every statement the step needs.
- **Format and vendor adapters know nothing about the domain.** An adapter for a file format, a storage service or a vendor API receives its limits and field names through the port's input. It does not import domain constants, policies or error codes, and does not re-implement a domain predicate under another name. What it could not read is a neutral outcome; the domain decides what it means.
- **Expected outcomes are in every port's signature**, not only repositories: not found, already done, refused because the state moved, upstream unavailable.
- **Decision code is plain code:** no framework, no I/O, no logging, no clock read. Facts in, decision out. A rule guarding one aggregate's own transition is a model method.
- **Build only what has a caller now.** One implementation needs no interface beyond its port. A closed tagged union with an exhaustive `switch` beats a registry or a class hierarchy.
- **Wiring is bound once,** in one composition root. A circular import between modules means the design is wrong; restructure.

## Domain model

- **A lifecycle is one transition map:** one `from -> allowed to[]` map owned by the model; every path that changes status asks it. A handler, a repository helper and a query predicate do not each carry a copy. The query predicate (`WHERE status = 'pending'`) stays as the concurrency guard, and its affected-row count is checked.
- **Every status is reachable** from the initial one through the map. A status for a later change is added with the change that makes it reachable.
- **The aggregate is the consistency boundary:** one transaction changes one aggregate through its root; another aggregate is referenced by id.
- **`create` validates, rehydration does not.** The constructor that rebuilds a stored record does no business validation, so tightening a rule never makes existing records unloadable.

## Parse, then decide

Code that reads a format (a file, a payload, a row) turns it into typed values and reports what it could not read. Code that decides what those values mean is separate. The reader has no business error codes; the rule has no byte or cell handling.

## Multi-step work

- State the partial failures of every multi-step flow: what holds if step 2 of 3 fails.
- Release what you acquired in `finally` (locks, leases), and emit the completion event there. That event records the operation's outcome (success or failure) for observability; it is not a domain event, which is published only once the transaction that records it has committed (`code-style-review` CS-08).
- Shutdown drains: stop taking work, finish in-flight calls, then close clients.
