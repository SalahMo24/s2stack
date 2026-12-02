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
| `parseCursor(s): Cursor \| 'invalid'` | `parseCursor(s): Result<Cursor, 'malformed'>` |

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
export type Result<T, R extends string> = { ok: true; value: T } | { ok: false; reason: R };
export const ok = <T>(value: T): { ok: true; value: T } => ({ ok: true, value });
export const fail = <R extends string>(reason: R): { ok: false; reason: R } => ({ ok: false, reason });
```

One small type, shared. `R` stays specific to each port. Add a payload field to the failure only when the caller needs it (for example `retryAfterMs` on `rate_limited`).

### A port and its adapter

```ts
export type FetchInvoiceReason = 'not_found' | 'unavailable' | 'rate_limited' | 'cancelled';

export interface InvoiceSource {
  fetch(id: InvoiceId, signal: AbortSignal): Promise<Result<Invoice, FetchInvoiceReason>>;
}

// Adapter: the try holds exactly one call into the external dependency and none of our code,
// so its catch maps every error to a closed reason, logs the error's type once, and never rethrows
async fetch(id: InvoiceId, signal: AbortSignal): Promise<Result<Invoice, FetchInvoiceReason>> {
  let response: Response;
  try {
    response = await fetch(`${this.baseUrl}/invoices/${id}`, { signal });
  } catch (error) {
    if (signal.aborted) return fail('cancelled');
    this.log.warn('invoice fetch failed', { invoiceId: id, 'exception.type': errorName(error) });
    return fail('unavailable');
  }
  if (response.status === 404) return fail('not_found');
  if (response.status === 429) return fail('rate_limited');
  if (!response.ok) return fail('unavailable');
  return this.readBody(response, id);   // body read and parse: same pattern, own single-call try
}
```

Without `cancelled`, a caller that gives up looks like a vendor outage in logs and alerts.

### Translate where the vocabulary changes

```ts
function toOutcome(reason: FetchInvoiceReason): ToolOutcome {
  switch (reason) {
    case 'not_found': return 'invoice_not_found';
    case 'rate_limited':
    case 'unavailable': return 'upstream_unavailable';
    case 'cancelled': return 'cancelled';
    default: return assertNever(reason);
  }
}
```

A layer with nothing to decide returns the `Result` unchanged.

### Honest writes

A write that may be refused as a normal result returns that: `markFailedIfPending(id): Promise<Result<void, 'state_moved'>>`. A write that must succeed and matched no row is a broken invariant and throws.

### Where `throw` is allowed

1. Bug assertions: `assertNever`, a broken invariant on your own data.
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

- **Rust:** `Result<T, E>` with a closed `enum E` per port; `panic!` only for the three throw places. `?` is the pass-through.
- **Go:** `(T, error)` is the norm; make the error a closed set of sentinel values or a typed reason per port, compared with `errors.Is`; `panic` only for the three places.
- **Kotlin/Swift:** a sealed result type per port; exceptions only for the three places.
- **Python/Java/C#:** a small generic result type (or a library one) with a closed enum of reasons; keep exceptions for bugs, startup and transport, and wrap a throwing library call in the adapter only.
