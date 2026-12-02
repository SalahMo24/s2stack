# Evidence behind the absence and error rules

The absence rules were settled by a blind trial (method: `rules-trial`), not by taste.

## Setup

One specification was implemented four times, each under a different rule set for absence and errors. Two reviewers scored each implementation blind on a 1-10 scale for correctness and clarity, and recorded the bugs they found.

## Results

| Rule set | Score | What went wrong |
|---|---|---|
| Sentinel or magic values (`'NA'`, `-1`) | 4 | Real bugs: validation accepted the sentinels as ordinary values; a `-1` or `0` limit silently blocked users; a next-cursor that was never empty made paging loops run forever. |
| Absent and optional allowed freely; infrastructure failures thrown | 6 | An outage was invisible in every signature: nothing told a caller a store could be down, so callers did not handle it. |
| `T \| null` with "null has one meaning" | about 7.25 | Writers still used `null` for three different meanings; `string \| 'literal'` collapsed to `string` and lost the compiler check. |
| No `null`; named states everywhere | about 7.5 | Tied with the row above on score (0.25 apart, within the noise between judges); chosen on the concrete findings, since the `null` set's writers mixed meanings and this one's did not. Its remaining findings became the extra rules below. |

## Lessons

- Name every absent state in the type. A convention that relies on the writer to keep one meaning per `null` does not hold.
- Never an in-range magic value: validation, limits and loops all treat it as real.
- Literal states only on branded or non-string bases, or the union collapses.
- Put infrastructure failure in the signature, or callers do not handle it.

## Rules added from reviewer findings

Bugs reviewers found in the trial implementations produced these rules:

- A call accepting an abort signal has a distinct `cancelled` reason (otherwise a caller abort is logged and alerted as an outage).
- Corrupt or old-format stored data is never overwritten implicitly: partial updates are refused, a full replace is allowed.
- Data dropped from a vendor is logged with identifiers and sizes.
- Checks over "every field" are tied to the type with a mapped type over its keys.
- Numeric config is bounded to what the runtime accepts (for example, JavaScript timers overflow above 2^31 - 1 ms and fire immediately).
- User-facing validation messages name the field and the rule in plain words, never schema-library codes.
- One small shared `Result<T, R>` type, with a closed `R` per port.
