# Absence and errors: rules with examples

Examples are TypeScript. A note for other languages closes each part.

## Absence

### Narrow at the source

`undefined` or `null` from the language or a library is turned into a named state in the statement that produces it.

```ts
// Map lookup
const entry = cache.get(key);
const lookup: CacheLookup = entry === undefined ? { kind: 'miss' } : { kind: 'hit', entry };

// Environment: parsed once, at startup, into a settings object with every field present
const raw = process.env.EXPORT_LIMIT;
const exportLimit: ExportLimit = raw === undefined ? 'unlimited' : parseLimit(raw);
```

JSON you emit may contain `null` where its published contract says so; only the wire mapper writes it.

### Optional only on raw input

```ts
// Raw wire shape: optional is honest here
const UpdateUserInput = z.object({ email: z.string().optional(), nickname: z.string().nullable().optional() });

// Parsed shape: every field present, every state named
type FieldUpdate<T> = { kind: 'keep' } | { kind: 'clear' } | { kind: 'set'; value: T };
type UpdateUser = { email: FieldUpdate<EmailAddress>; nickname: FieldUpdate<Nickname> };
```

The parser maps "field absent" to `keep`, explicit `null` to `clear` (only where the contract allows clearing) and a value to `set`.

### Name every state

```ts
type EmailAddress = string & { readonly __brand: 'EmailAddress' };
type ContactEmail = EmailAddress | 'not_provided';      // literal on a branded base: stays distinct
type DailyLimit = number | 'unlimited';                 // literal on a non-string base
type Owner = { kind: 'unassigned' } | { kind: 'assigned'; name: string };
```

Not `string | 'not_provided'`: the union collapses to `string`, and the compiler stops checking the state.

### No magic values

| Instead of | Write |
|---|---|
| `limit: -1` or `0` for "no limit" | `limit: number \| 'unlimited'` |
| `country: 'NA'` | `country: CountryCode \| 'unknown'` |
| `nextCursor: ''` on the last page | `next: { kind: 'end' } \| { kind: 'more'; cursor: Cursor }` |
| `parseCursor(s): Cursor \| 'invalid'` | `parseCursor(s): Result<Cursor, { reason: 'malformed' }>` |

Validation that accepts the range accepts the magic value too; a reader who does not know the convention treats `-1` or `0` as a real limit.

### Defaults

A default is allowed only when it is indistinguishable from the caller sending it: `[]` for "no items", `0` for a count, `false` for a flag that is off. Apply it once, in the parser. `0` for a limit is not such a default: it blocks everything.

### No truthiness

```ts
if (owner.kind === 'unassigned') { ... }   // yes
if (limit === 'unlimited') { ... }          // yes
if (!user.nickname) { ... }                 // no: '' and 'not set' merge
```

### Checks over every field

```ts
// Which fields an audit entry must record: one entry per key of UpdateUser
const auditLabel: { [K in keyof UpdateUser]: string } = {
  email: 'email address',
  nickname: 'nickname',
};
const changed = (Object.keys(auditLabel) as (keyof UpdateUser)[])
  .filter((field) => update[field].kind !== 'keep');
```

Adding a field to `UpdateUser` fails compilation until `auditLabel` covers it. A hand-written list of field names does not.

### Stored data that does not parse

When a stored record fails to parse (corrupt, or written by an older format), a partial update over it is refused with a named reason (`stored_record_unreadable`); only a full replace, which does not depend on the old content, may overwrite it. An implicit merge over unreadable data silently destroys whatever the parser could not see.

### Other languages

- **Rust, Swift, Kotlin, Scala:** use the native sum types (`enum`, `sealed class`); an `Option` is allowed only where "absent" has exactly one meaning, and is replaced by a named enum when it has two.
- **Go:** no sum types; return a struct with an explicit state field (a typed string or int constant set) and keep zero values out of the meaningful range, or make the zero value the named "not set" state on purpose.
- **Python:** `Literal` plus tagged `TypedDict`/dataclasses checked by a strict type checker; `None` follows the same "narrow at the source" rule.
- **Java/C#:** sealed hierarchies or records with a state enum; nullable reference types (C#) or a null-checker (Java) turned on.

## Errors as values

### The shared type

```ts
export type Failure = { reason: string };
export type Result<T, F extends Failure> = { ok: true; value: T } | ({ ok: false } & F);
export const ok = <T>(value: T): { ok: true; value: T } => ({ ok: true, value });
export const fail = <R extends string>(reason: R): { ok: false; reason: R } => ({ ok: false, reason });
export const failWith = <R extends string, P extends Record<string, unknown>>(
  reason: R,
  payload: P,
): { ok: false; reason: R } & P => ({ ok: false, reason, ...payload });
```

One small type, shared. Each port declares one closed union of failures, discriminated by `reason`. Most members are a bare reason (`fail('not_found')`); a member carries a payload only when the caller acts on it: `retryAfter` on `rate_limited` (`failWith('rate_limited', { retryAfter })`), `expected` and `actual` on a sequence conflict. Payload members belong to the same union: never a second result type for "failures with data".

### A port and its adapter

```ts
export type RetryHint = { kind: 'none' } | { kind: 'after'; ms: number };

export type FetchInvoiceFailure =
  | { reason: 'not_found' }
  | { reason: 'unavailable' }
  | { reason: 'rate_limited'; retryAfter: RetryHint }
  | { reason: 'cancelled' };

export interface InvoiceSource {
  fetch(id: InvoiceId, signal: AbortSignal): Promise<Result<Invoice, FetchInvoiceFailure>>;
}

// Adapter: the try holds exactly one call into the external dependency and none of our code,
// so its catch maps every error to a closed reason, logs the error's type once, and never rethrows
async fetch(id: InvoiceId, signal: AbortSignal): Promise<Result<Invoice, FetchInvoiceFailure>> {
  let response: Response;
  try {
    response = await fetch(`${this.baseUrl}/invoices/${id}`, { signal });
  } catch (error) {
    if (signal.aborted) return fail('cancelled');
    this.log.warn('invoice fetch failed', { invoiceId: id, 'exception.type': errorName(error) });
    return fail('unavailable');
  }
  if (response.status === 404) return fail('not_found');
  if (response.status === 429) return failWith('rate_limited', { retryAfter: parseRetryAfter(response.headers) });
  if (!response.ok) return fail('unavailable');
  return this.readBody(response, id);   // body read and parse: same pattern, own single-call try
}
```

Without `cancelled`, a caller that gives up looks like a vendor outage in logs and alerts.

### Translate where the vocabulary changes

```ts
type ToolFailure =
  | { reason: 'invoice_not_found' }
  | { reason: 'upstream_unavailable' }
  | { reason: 'upstream_busy'; retryAfter: RetryHint }   // the hint survives the translation
  | { reason: 'cancelled' };

function toToolFailure(failure: FetchInvoiceFailure): ToolFailure {
  switch (failure.reason) {
    case 'not_found': return { reason: 'invoice_not_found' };
    case 'unavailable': return { reason: 'upstream_unavailable' };
    case 'rate_limited': return { reason: 'upstream_busy', retryAfter: failure.retryAfter };
    case 'cancelled': return { reason: 'cancelled' };
    default: return assertNever(failure);
  }
}
```

A layer with nothing to decide returns the `Result` unchanged. Translating keeps the union flat: the caller's union lists `upstream_busy` itself rather than wrapping `FetchInvoiceFailure` in a field, so every boundary needs one `switch`, not two. Data the caller acts on survives every translation, including the last one into a protocol response: `retryAfter` becomes a `Retry-After` header or a body field, never words in a message.

### Honest writes

A write that may be refused as a normal result returns that: `markFailedIfPending(id): Promise<Result<void, { reason: 'state_moved' }>>`. A write that must succeed and matched no row is a broken invariant and throws.

### Where `throw` is allowed

1. Bug assertions: `assertNever`, a broken invariant on your own data. They raise the codebase's one fault class, with an authored constant message the last-resort handler can log:

   ```ts
   export class Fault extends Error { override name = 'Fault'; }   // bugs only; never an expected failure
   export function invariant(cond: boolean, message: string): asserts cond {
     if (!cond) throw new Fault(message);   // message: authored constant text, never data
   }
   export function assertNever(x: never): never { throw new Fault('unreachable variant'); }
   ```

2. Startup: the config parser returns a `Result`; the composition root throws on failure so the process does not start.
3. Transport: the adapter that turns an outcome into an HTTP (or other protocol) status.

Everything else that escapes reaches a last-resort handler and is a bug.

### Validation messages

```ts
// Yes
'limit must be a whole number between 1 and 500'
// No
'too_big: Number must be less than or equal to 500 at path [limit]'
```

### Other languages

- **Rust:** `Result<T, E>` with a closed `enum E` per port (payload variants inside the same enum); `panic!` only for the three throw places. `?` is the pass-through.
- **Go:** `(T, error)` is the norm; the error is a closed set of codes per port, compared with `errors.Is`. A code is a typed string whose `Error()` returns the code itself (`type ErrorCode string`; `ErrProviderDown ErrorCode = "provider_down"`), snake_case and easy to parse, never a prose message: no `errors.New("…")` or `fmt.Errorf` text for an expected failure. Data the caller acts on (a retry-after, a problem list) travels in a typed error whose `Is` matches its code, and each item of a problem list is a code too, with any text rendered only in `Error()`. `panic` only for the three places.
- **Kotlin/Swift:** a sealed result type per port; exceptions only for the three places.
- **Python/Java/C#:** a small generic result type (or a library one) with a closed enum of reasons; keep exceptions for bugs, startup and transport, and wrap a throwing library call in the adapter only.
