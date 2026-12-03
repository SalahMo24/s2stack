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
- One small shared `Result<T, F>` type, with one closed, flat failure union `F` per port.

## Second trial: against a project's own conventions

One spec (a vendor client with timeout, cancel and size cap; a per-work store with keep/clear/set and optimistic concurrency; a transport) was implemented four times, under four rule sets. The rule sets crossed this skill's rules with a project's own on four points: the failure shape, how an absent state is spelled, option objects, and where `throw` is allowed. Three blind judges scored them, on three models from one model family, the same family as the writers; shared taste between writers and judges is not ruled out. There was one writer per rule set, so a difference of under a point is noise. The rule sets were condensed by the trial lead and left out some rules (the corrupt-data, log-once and single-call `try` rules), so findings on those say nothing about the skill.

Demonstrated by the code, not only by the scores:

- **Two writers, two failure shapes.** The rule allowed "a payload field beside `reason`", but the shared `Result<T, R extends string>` had no slot for one. One writer added a second result type for failures with data; another hand-rolled four extended shapes. The shared type now carries payload members in the same union.
- **Flatness, not the field name, separated the failure shapes.** Neither rule set forbade nesting. One writer, under the `error: { kind }` shape, nested one port's failure union inside another's as a field. That duplicated reasons across unions and needed two mapping switches at the transport, and it scored lowest on failure shape (7/6/7). Another writer under the same `error: { kind }` rule stayed flat and scored 8/8/7. So `error` versus `reason` did not cause the gap; nesting did. Hence the flat-union rule.
- **The options-object rule broke a fixed signature.** Both writers who had it turned the spec's `recordSpend(workId, usd, expectSeq)` into `recordSpend(workId, { usd, expectSeq })`, and all three judges flagged the departure in both implementations. Hence the exception for signatures fixed by a spec or contract.
- **A literal on a branded string collided with a valid value.** `'none'` was a legal model name, so both writers refused `ModelName | 'none'` and used a tagged union. Hence "a literal only when the base's parser rejects it". The trial lead added that example while condensing the rule; the skill's own examples do not contain it.
- **Judges preferred tagged unions to literals on a number, without a bug.** All three judges independently called `Cents | 'unlimited'`, `number | 'none'` and `number | 'no-hint'` string sentinels in numeric slots. They scored the tagged-union sets 9/9/9 on absence, against 7/6/7 and 7/6/8 for the two sets using literals. None cited a concrete misuse, so by the `rules-trial` standard (a deduction needs a misuse path) this is a recorded preference, and `number | 'unlimited'` stays allowed.
- **Startup abort as a throw site held up, narrowly.** Three rule sets lacked a sanctioned startup abort. One of their three writers raised a bug fault for invalid config, which judges called misuse. The set with startup abort scored highest on startup: 9/9/8, against 8/8/8 for two of the others and 7/7/7 for the misuse. That gap is within the noise for one writer per set. The same set's "log only the error type" gave the least diagnosable fault logs, hence the authored fault message.

Found by judges in several implementations, and absent from every rule set:

- Retry hints and problem lists reached HTTP callers only as prose.
- Input was validated after the store reads it should guard.
- A base URL carrying a query string was accepted and built malformed requests.

Each became a rule.
