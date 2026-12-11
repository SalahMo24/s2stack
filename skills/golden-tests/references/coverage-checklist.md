# Coverage checklist

Walk this for everything a change touches. Each item ends as one or more scenario rows, or one line saying why it does not apply.

## Outcomes (rule 8)

- [ ] Every public operation the change touches is listed with its closed outcome set (success shapes, error codes, every reason in each outcome union).
- [ ] Every outcome and every reason has at least one row.
- [ ] A reason no input can reach is deleted from the union, not left untested.
- [ ] An operation whose outcomes are open (free text, arbitrary numbers, "any error") is narrowed before rows are written (rule 13).

## Limits (rule 9)

For every limit the spec states (sizes, counts, lengths, ranges, rates, timeouts, retry counts):

- [ ] lowest valid value
- [ ] highest valid value
- [ ] one step below the lowest
- [ ] one step above the highest
- [ ] for money and other decimals: a valid value binary floating point cannot represent exactly (`0.29`, `19.99`), with the stored or returned amount asserted

A limit the code enforces but the spec does not state: add it to the spec or remove it from the code. Do not assert it either way until then.

## Field × action (rule 10)

For every field whose states differ in behaviour (for example optional, nullable, defaulted, or cleared-means-something):

| Field | set | clear | keep (omit) |
|-------|-----|-------|-------------|
| `email` | row | row | row |
| `nickname` | row | row | row |

- [ ] Each cell with different behaviour has a row. Cells that behave identically by spec may share one row; say so above the table.

## Faults per dependency operation (rule 11)

For each dependency (vendor, database, cache, queue) and **each operation** the change calls on it:

- [ ] read fails
- [ ] write fails (including after a successful read)
- [ ] slow past the configured timeout
- [ ] fails partway through a multi-step flow (what state is left, what the caller sees)
- [ ] recovers (fault clears; next call succeeds; nothing is stuck)
- [ ] each call fails on its own when a flow calls one operation more than once (the second of two reads)
- [ ] vendor-specific: error status, malformed or truncated body, oversized body, connection drop

## Negative promises (rule 12)

For every "never", "not", "only" in the spec, name the observer that would see a violation:

| Promise | Observer |
|---------|----------|
| Vendor is never called on invalid input | vendor request counter stays at zero |
| Redirects are not followed | a second server records no request |
| Stops reading an oversized body | the vendor server sees the client close |
| No secret leaks | leak scan over logs, responses and vendor requests, on every row |

- [ ] Every negative promise has an observer row; "does not contain" alone is not proof.
- [ ] The secret-leak check runs on every scenario, not on a dedicated row.
- [ ] Every observer is finite: a stream fake ends after a bounded number of chunks, so a regression fails the row rather than hanging the run.

## Assertion hygiene (rules 6, 7)

- [ ] Each row asserts one exact outcome.
- [ ] No row asserts log wording, call counts, internal state or an unstated limit.
- [ ] No row compares a whole object whose shape, field order or status the spec leaves open, or compares serialised bytes instead of decoded fields.
- [ ] Process and CLI output is asserted by the promised name, code or number, not by sentence.
- [ ] Given state comes through the public entry point; direct store writes are limited to states only waiting or high volume can reach (changing as little as possible).
- [ ] Rows sharing a running system cannot together reach one of the product's limits (caps, quotas, rate limits).
- [ ] A row that proves cancellation cannot pass because a short timeout fired instead.
- [ ] Every row names its requirement.
