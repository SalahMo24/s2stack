# Using production evidence read-only

Use when a design choice depends on deployed callers, actual outcomes, which versions are in use, payload shape, latency, volume or failure patterns. Production behaviour is an observation, not proof of the correct business rule.

## Ask a bounded question first

Write down the assumption, the affected operation, the time window and what answer would change the design. Examples: which released client versions call this endpoint; whether a failure ever reaches the fallback path; typical and peak request size; how a provider's timeouts are distributed. Start from that question, never from "all logs for all services".

Use the access you already have, read-only. Load credentials without printing them, putting them in command text or saving them in artifacts, and do not go looking in unrelated credential stores. Missing access is a named evidence gap: record it and continue the work that does not depend on it.

## Scope, sample, protect

- **Scope by time.** Default to a short recent window (days, not months) and widen only with a reason. Validate a cheap query before an expensive one. Stop or narrow a query that times out.
- **Prefer aggregates.** Counts, rates, percentiles and distributions answer most design questions without touching individual records. Discover real metric, label and field names first; names in old notes go stale.
- **Sample individual records.** When you need examples, take a small bounded sample of successful, rejected and failed cases, including the versions and modes that matter to shared callers.
- **Never select personal data.** Select only the fields the question needs: identifiers, states, codes, timings. Raw request or response bodies, names, contact details and documents stay out of your queries and notes.
- **Read state from a read replica** when a state question needs it, with bounded queries, and allow for replica lag and schema differences.

Record per query: time range and timezone, filters, units, denominator, sample size or limit, and whether it succeeded. Keep empty, truncated and failed results distinct from a verified zero. A retry count is not a unique-subject count. When correctness depends on a business outcome, correlate beyond an HTTP status or a generic "completed" log line.

## Read-only means read-only

This evidence never authorises production writes, flipping flags, moving jobs, replaying requests, calling providers or load testing. Reproduce mutations locally with isolated databases and wire-level stubs.

## Record what the evidence cannot establish

State each claim with its limit: "these two client versions were observed in this route's sampled week", not "these are the only callers". No observed traffic does not prove an endpoint can be removed; a quiet window is not a concurrency guarantee. Record budgets as measured values or as hypotheses to test locally.

Turn representative observations into deterministic fixtures with no personal data or credentials, keeping vendor codes, absent-versus-present distinctions and relevant timing. Note where each fixture came from; never invent a vendor's success response to fill a gap.

The plan names which observations shaped the contract, fixtures or bounds. Local tests then verify the behaviour: production evidence cannot certify unobserved branches, future deployments or recovery.
