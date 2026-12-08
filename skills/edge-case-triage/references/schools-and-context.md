# Schools and their context

Reference for [edge-case-triage](../SKILL.md). Each well-known rule about failure handling was
written for one environment and is safe because of guarantees that environment gives. Read the
row before citing the rule for or against handling a case.

"Target environment" below means a typical stateless web backend: HTTP services, a relational
database as the source of truth, event consumers with retries and a dead-letter queue, possibly a
workflow engine that retries tasks.

Confidence marks how well the claim was checked against primary sources: **high**, or **medium**
(secondary sources, or primary not read in full).

## Summary

| Rule | Assumes | Holds in the target environment | Fails in the target environment |
| --- | --- | --- | --- |
| Let it crash | Isolated process, outside supervisor, capped restarts, state kept elsewhere | Inside one DB transaction; idempotent consumers with retry caps | After a non-transactional external effect; deterministic bugs; poison messages |
| Assert in production, crash on violation | Durable log, replicas, deterministic replay, simulator exercising the assertions | As a thrown invariant error failing one request and rolling back | As a process exit; without tests that inject faults |
| Error budget | High volume, transient, interchangeable failures | Availability and latency of request serving | Data integrity, money, security, privacy, low-volume flows |
| Make illegal states unrepresentable; parse, don't validate | A sound type system, or a parser at every untyped edge; one process | Field combinations, missed variants, repeated checks | Concurrency, ordering, duplicates, other writers, old rows |
| Adversary chooses the input | — (a threat model, not an environment) | Everywhere input crosses a trust boundary | Never skipped on rarity |
| Barricade; one owner per obligation | A defined trust boundary | Directly | When no boundary is defined and every layer half-checks |
| Be liberal in what you accept | A counterpart that cannot be fixed | Documented tolerance for one named counterpart | As a default: hides and entrenches others' bugs |
| YAGNI | The thing is a presumptive feature | Speculative flags, hooks, states, guards | Real reachable failure modes; code health |

## Let it crash (Erlang/OTP)

- **Origin.** Telephone switches that had to keep running through software faults. Premise:
  software bugs are inevitable, and replicating the software does not help because the replicas
  fail identically; so structure the system to survive a failed part.
- **What makes it safe there.** Processes share no memory; a supervisor outside the failing unit
  restarts it; restart intensity is capped and escalates upward; durable state lives outside the
  process; a small, carefully correct "error kernel" holds what must not be lost. Untrusted input
  is still validated, and expected errors are still return values — only the unexpected crashes.
- **Known limits.** Restart loops on persistent faults, poison messages, loss of in-memory state,
  and side effects already performed are not undone.
- **Transfers as.** Request-scoped failure + database transaction rollback + platform restart +
  retry with caps and a dead-letter queue.
- **Breaks when.** The crash lands after an external effect (money moved, vendor called) and
  before the database records it; a deterministic bug is retried; and note that the database is
  now the error kernel, so it must be correct for every writer.
- **Confidence.** Medium (the thesis was not read directly).
- **Sources.** Armstrong, *Making reliable distributed systems in the presence of software errors*
  (2003 thesis); mailing-list discussion:
  https://erlang.org/pipermail/erlang-questions/2003-November/010649.html

## Assertions on in production (TigerStyle, Power of Ten)

- **Origin.** TigerStyle: a financial-transactions database that assumes disks, networks and
  processes all fail. Power of Ten: rules for flight software in C, chosen so that static
  analysers can check them.
- **What makes it safe there.** A crash on a violated assertion turns a correctness bug into an
  availability bug, and availability is covered: write-ahead log, a quorum of replicas,
  deterministic replay. The assertions are also the oracle for a deterministic simulator that
  runs very large numbers of fault scenarios, so they are exercised, not decorative.
- **Transfers as.** An invariant-violation error that fails the one request or task, rolls back
  the transaction, is logged and alerted, and is never swallowed. Bounded work becomes pagination
  caps, timeouts, retry caps and concurrency limits. Explicitly sized types become decimal or
  big-integer or branded types for money.
- **Does not transfer.** Process exit (it kills every concurrent request and gains nothing over a
  rollback); static allocation; pointer and preprocessor rules; a fixed assertion density per
  function.
- **Lesson.** A rule set moved into code review loses its enforcement oracle. The equivalent
  oracle here is tests that inject faults: duplicates, partial failure, retries, out-of-order
  delivery.
- **Confidence.** High.
- **Sources.** https://github.com/tigerbeetle/tigerbeetle/blob/main/docs/TIGER_STYLE.md ·
  https://docs.tigerbeetle.com/concepts/safety/ ·
  https://en.wikipedia.org/wiki/The_Power_of_10:_Rules_for_Developing_Safety-Critical_Code
  (Holzmann, 2006)

## Error budgets (site reliability engineering)

- **Origin.** The conflict between shipping features and keeping a service up. Each additional
  nine of availability costs roughly an order of magnitude more, past the point users can
  perceive. The budget is 1 − the service-level objective, spent on change.
- **What makes it safe there.** Failures are numerous, transient, retryable and interchangeable:
  one failed request is like another, and the user retries.
- **Transfers as.** A lens for availability and latency failures only: timeouts, 5xx rates,
  transient dependency errors.
- **Does not transfer.** Wrong balances, double charges, security and privacy events, and
  low-volume flows where one failure is a visible event. The same book treats data integrity
  separately — detection, repair, tested restores, no budget — and treats data exposure as worse
  than downtime.
- **Confidence.** High.
- **Sources.** https://sre.google/sre-book/embracing-risk/ ·
  https://sre.google/sre-book/data-integrity/

## Type-driven design

- **Origin.** "Make illegal states unrepresentable" (Minsky; popularised for F# by Wlaschin);
  "Parse, don't validate" (King, 2019); language-theoretic security's warning against "shotgun
  parsing", where validation is scattered through processing and leaves half-processed input.
- **Eliminates cheaply.** Impossible field combinations, a forgotten case when a variant is
  added, repeated null and format checks, half-processed input.
- **Cannot reach.** Concurrency, time and ordering, duplicate or out-of-order events, the
  behaviour of external systems, invariants spanning services, data written before the types
  existed.
- **Conditions in an unsound language** (TypeScript and similar): valid only when a runtime
  parser runs at every untyped edge (HTTP, database read, event, vendor response) and casts and
  escape-hatch types are kept out of the core.
- **Scope.** Types protect one process. Constraints and transactions in the database protect
  against every writer: other services, operational scripts, migrations. Wire and storage formats
  stay wider than the domain model, with the parser between them.
- **Confidence.** High on the mechanism.
- **Sources.** https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/ ·
  https://fsharpforfunandprofit.com/posts/designing-with-types-making-illegal-states-unrepresentable/

## Security engineering

- **Origin.** Protocols and systems that face an opponent. The adversary selects the input, so
  likelihood taken from honest traffic frequency is invalid; likelihood is reachability and
  exposure.
- **Principles that transfer directly** (Saltzer and Schroeder, 1975): fail-safe defaults (deny
  unless allowed), complete mediation (check every access), least privilege, economy of mechanism.
- **Method.** Threat modelling's four questions: what are we working on, what can go wrong, what
  are we going to do about it, did we do a good job. STRIDE is a prompt list for the second.
  Each threat gets one of mitigate, eliminate, transfer, accept; acceptance is recorded with an
  owner and a rationale.
- **Scoring.** A CVSS base score measures severity, not risk; add context (exposure, asset value,
  existing controls), as the OWASP risk rating or NIST SP 800-30 do.
- **Layering.** Object-level authorization is decided in the service: a gateway or web
  application firewall cannot know who owns an object, and supplements the check. Economy of
  mechanism and defence in depth are reconciled by one test: a layer repeats a check only when it
  knows something the other layer cannot.
- **Always handled, never traded on cost.** Object-level authorization, injection, secrets,
  personal-data exposure, correctness and idempotency of money movement.
- **Confidence.** High for the frameworks; medium for any specific regulatory consequence, which
  belongs to the project's compliance owner.
- **Sources.** https://www.cl.cam.ac.uk/archive/rja14/Papers/satan.pdf (Anderson and Needham) ·
  https://web.mit.edu/saltzer/www/publications/protection/Basic.html ·
  https://shostack.org/resources/threat-modeling · https://www.first.org/cvss/v4.0/user-guide ·
  https://owasp.org/www-community/OWASP_Risk_Rating_Methodology ·
  https://api-security.owasp.org/editions/2023/en/0xa1-broken-object-level-authorization

## Defensive programming, contracts and failure analysis

- **Barricades** (McConnell, *Code Complete*, ch. 8): validate at the trust boundary; inside it,
  assertions for programmer errors; outside it, error handling for expected bad input. Prefer
  correctness over robustness where a wrong answer is worse than none (finance, medical).
  Confidence medium (secondary source).
- **Design by Contract** (Meyer): each obligation has one owner, caller or callee, and is checked
  once. It argues against checking everywhere: redundant checks add code that itself can be
  wrong and blur who is responsible. Confidence medium.
- **FMEA.** The risk priority number (severity × occurrence × detection) multiplies ordinal
  scales, so severity 10 / occurrence 6 / detection 2 and severity 2 / occurrence 6 /
  detection 10 both score 120. The AIAG-VDA handbook (2019) replaced it with action-priority
  tables read severity first, then occurrence, then detection. [grading.md](grading.md) follows
  that shape. Confidence high on the critique, medium on handbook details.
- **Robustness principle** (RFC 9413): tolerating malformed input hides bugs and entrenches them
  as de facto protocol. Reject loudly with useful errors; tolerate only a counterpart that cannot
  be fixed, for a named deviation, and document it. Confidence high.
  https://www.rfc-editor.org/rfc/rfc9413.html
- **YAGNI** (Jeffries; Fowler): aimed at presumptive features built for a need that has not
  arrived. It covers speculative flags, hooks, states and guards. It gives no licence to skip a
  real, reachable failure mode, and does not apply to keeping code easy to change. Confidence
  high. https://www.martinfowler.com/bliki/Yagni.html

## What no school supplies

The gap between an external effect and its local record. Crash-and-restart assumes the effect is
undone or repeatable; error budgets assume the failure is interchangeable; types do not see time.
In a system that moves money this is the highest-risk kind, and the answer is built per effect:
record intent before acting, send an idempotency key, record the outcome, reconcile the unknowns.
