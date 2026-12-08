# Worked examples

Reference for [edge-case-triage](../SKILL.md). Five cases in a lending app, one per branch of the
procedure. Every figure is hypothetical and marked `(hyp.)`; in a real triage each comes from the
evidence table.

## 1. Speculative guardrail — not added

**Setting.** A task adds an operation that raises or lowers a customer's credit limit from an
approved plan. While implementing, the agent considers storing a hash of the plan and refusing to
apply it when the hash differs at apply time, "in case the plan changed".

1. **Name the failure.** Attempt: "When the plan is modified between approval and apply, the
   operation applies a limit nobody approved." Trigger needed: something that modifies an approved
   plan.
2. **Reachable.** Search for writers of an approved plan: none; plans are immutable once
   approved, and apply reads the plan row inside its own transaction. The trigger exists only if
   a plan-editing feature is added later. Outcome: reachable only after a change nobody has asked
   for.
3. **Existing cover.** The apply step locks the customer row and reads the plan in the same
   transaction; a unique key on (plan, customer) stops a second apply. The realistic neighbours of
   the imagined failure — double apply, concurrent apply — are already covered for every writer.
4. **Kind.** Speculative.
7. **Cost, had it been built.** A new column, a hash function whose input format must stay
   stable, a new refusal state with its own error path and tests, and a reader who must work out
   what the hash protects against.

```markdown
### Edge-case decision: plan hash check on limit change
- Failure: none reachable today — imagined: an approved plan edited before apply.
- Searched: all writes to the plan store (plans are immutable after approval); apply already uses a row lock, same-transaction read, and unique key on (plan, customer).
- Decision: not added (reopen when approved plans become editable).
```

**What the user hears.** One line: "I considered a plan-hash check; nothing can modify an
approved plan today, so I left it out. Worth revisiting if plans become editable." The option is
offered; the code is not written.

**The general signal.** A guard justified by "in case" or "to be safe", with no writer, caller or
event that produces the trigger, is speculative however sensible it sounds.

## 2. Accepted risk / declined proposal — 5-line form (P4)

**Setting.** A status-polling endpoint returns 503 on 0.05 % of polls during pod restarts. The
mobile client retries every 2 s for 2 min, no outcome has been lost, and the 99.9 % SLO has 50 %
error budget left. An engineer proposes a 2-week retry queue, circuit breaker and Redis cache.

```markdown
### Edge-case decision: checkout status polling 503s
- Failure: When a pod restarts, GET /checkouts/:id/status returns 503 on 0.05 % of polls, delaying status display by 2 s.
- Existing cover: Mobile client re-polls every 2 s for 2 min; 99.9 % SLO and burn-rate alert are active with ~50 % budget left (assumes mobile app is the sole client).
- Grade: S1/O3/D1 → P4 — no wrong data or lost outcome, daily blip during deploys, loud in Grafana and SLO.
- Decision: accepted, not built — 2 weeks plus Redis outweighs a harmless 2 s retry; cache risks stale status (owner: checkout service).
- Reopen when: burn-rate alert fires, 503 rate rises materially above 0.05 %, a lost/wrong outcome occurs, or a non-retrying client is added.
```

**If asked for a stakeholder reply instead of the record:** "Closing as accepted at P4 — 0.05 %
of polls 503 during restarts, the client re-polls 2 s later with no lost outcomes, and 50 % of
our 99.9 % SLO budget remains. A 2-week Redis/queue build costs more than it solves and risks
stale status; we will reopen if the burn-rate alert fires, the rate rises, or any outcome is lost."
(Send the record OR the reply, not both.)

**The general signal.** Five flat lines, 1–2 short sentences per bullet, no sub-bullets, no
duplicate recap.

## 3. Silent money bug — graded, fixed in three parts

**Report.** "After a customer settles a loan early, their available credit is lower than it
should be."

### Measure

1. **Path.** (Hypothetical mechanism. In a real codebase the two paths often share code; check
   that first and say so, and fall back to candidate mechanisms when no branch differs.) Early
   settlement closes the loan through a different branch than scheduled
   repayment. The scheduled branch restores the limit by the principal repaid; the early branch
   restores by the amount of the final instalment only. Present since the early-settlement
   feature shipped.
2. **Affected predicate.** Customers whose stored available limit differs from *approved limit −
   outstanding principal of open loans*, and who have at least one early-settled loan. Checked
   against the reported customer (matches) and a customer with only scheduled repayments (does
   not).
3. **Occurrence.** Early settlements in the last 30 days: `N` (hyp. 400). Of those satisfying the
   predicate: `n` (hyp. 380, 95 %; the rest settled on the final instalment, where both branches
   agree). Still happening after the latest deploy: yes. Rate: about 13 a day (hyp.).
4. **Population.** Since the feature shipped: `P` customers (hyp. 2,900), of whom `p` (hyp. 600)
   were later brought back to the right value by a full recalculation elsewhere. Remaining wrong
   today: hyp. 2,300.
5. **Impact per case.** Available credit understated by the unrestored principal: median hyp. 150
   currency units, maximum hyp. 2,000. Direction: always against the customer. Consequence:
   purchases declined that should have been approved — count the declines for affected customers
   after their settlement date (hyp. 210). Unquantified: trust (the customers who paid early are
   the ones penalised), support contacts, and whether showing a wrong available limit has
   regulatory weight — a question for the compliance owner, not asserted here.
6. **Detectability.** Found by one customer complaint. No alert, no reconciliation between stored
   limit and recomputed limit. Most affected customers see a plausible number. D3.
7. **Reversibility.** The limit is recomputable from loans and the approved limit. The declined
   purchases are not reversible.

### Grade

- Severity S3: wrong entitlement about money, correctable; a person blocked from the core action.
  Not S4: no money left the system wrongly. Blast radius is every early settler, a population, but
  the level is already S3 with clear per-case harm; raising to S4 is a judgement to put to the
  user.
- Occurrence O3: almost every trigger event, ongoing.
- Detection D3.
- Table: S3 / O3 / D3 → **P1**.

### Decide

- **Kind.** Broken invariant: available limit must equal approved limit minus outstanding
  principal.
- **Stop.** Ladder rung 1 where possible: both closing branches call one function that computes
  the restored amount from principal, so the two cannot differ. Owner: the module that owns the
  limit. Test: early settlement at each instalment position restores the full principal.
- **Repair.** Recompute the limit from the source of truth for every customer matching the
  predicate; run under the same customer lock the live path uses; dry-run count must equal the
  measured remainder; before and after values kept. The irreversible remainder — customers
  declined because of the wrong limit — goes to the user as a list for a business decision.
- **Detect.** A scheduled reconciliation that counts customers where stored limit ≠ recomputed
  limit and alerts above zero. This also catches the next bug of the same shape from any writer.

```markdown
### Edge-case decision: limit not fully restored on early settlement
- Failure: When a loan is settled early, the closing branch restores only the last instalment, so the customer has less available credit than they are entitled to.
- Reachable & cover: today — early-settlement vs scheduled branch (file:line each, reproduced by test); cover: none (no constraint or reconciliation ties limit to loans)
- Kind: broken invariant — stored available limit diverges from approved limit minus outstanding principal
- Grade: S3/O3/D3 → P1 — money entitlement wrong and core action blocked; n of N early settlements in 30d (query, source, date, ongoing); D3 (one complaint, no alert); limit recomputable, past declines irreversible
- Decision & owner: rung 1 (single restore computation) + repair + reconciliation — owned by limit-owning module
- Cost: one function merged, one test group, one scheduled query and alert
- Bug report only — Stop: shared computation · Repair: ~P−p customers, recompute under lock, dry-run count first, approved by data owner · Detect: daily stored-vs-recomputed count alerting above zero
```

**The general signal.** Rare-sounding trigger ("early settlement") says nothing about priority.
The trigger's own volume, the share hit, silence and the direction of the money decide it.

## 4. Adversarial — object-level authorization

**Setting.** A new endpoint returns a loan's repayment schedule by loan id. A reviewer notes that
the gateway already authenticates the caller and asks whether an ownership check in the service
is redundant.

1. **Failure.** When an authenticated customer requests a loan id that belongs to someone else,
   the service returns that person's schedule, so personal financial data is disclosed.
2. **Reachable.** Any authenticated caller can send any id. Honest clients only send their own;
   that is irrelevant — the adversary chooses the input.
3. **Existing cover.** The gateway verifies the token and the route. It does not know which loan
   belongs to which customer. Not covered.
4. **Kind.** Adversarial.
5. **Grade.** S4 (another person's financial data) / O3 by exposure (any ordinary authenticated
   caller) / D3 (a successful response, no error) → P1, and on the always-handle list regardless.
6. **Response and owner.** Rung 1 or 3 in the service: the query is scoped by the authenticated
   customer (`where id = :id and customer = :caller`), so a foreign id yields "not found". The
   check lives where ownership is known. It is a legitimate second layer: the service knows
   something the gateway cannot.
7. **Cost.** One predicate and one test with a foreign id. Not weighed against likelihood.

**The general signal.** "Nobody would send that" and "the gateway handles auth" are frequency
and layering arguments applied to a case where neither holds.

## 5. Transient failure — vendor timeout

**Setting.** During an application, the service calls an external identity-verification vendor.
The call occasionally times out. Proposal A: wrap it in an unlimited retry loop. Proposal B: on
failure, treat the applicant as verified so the flow is not blocked.

1. **Failure.** When the vendor call times out, the application step fails and the applicant
   sees an error.
2. **Reachable.** Observed: timeouts in logs (count them over a window; hyp. 0.4 % of calls).
3. **Existing cover.** The workflow runner retries the task three times with backoff, then parks
   it. Partly covered already.
4. **Kind.** Transient infrastructure. Check the environment before borrowing "just retry": is
   the vendor call idempotent? A verification lookup is; a call that creates a billable session
   or sends a one-time code is not, and needs an idempotency key or a "check status before
   retrying" step.
5. **Grade.** S2 (the applicant can retry; no wrong data) / O2 / D1 (fails visibly, counted) →
   P3. This is an availability failure: an error-budget lens is the right one here.
6. **Response.** Rung 4: a timeout on the call, the runner's bounded retry, then a clear
   "try again later" outcome as a value, and the failure counted in the availability metric.
   Proposal A is rejected: unbounded work, and a vendor outage becomes a pile-up. Proposal B is
   rejected: it converts an availability failure into a broken invariant (an unverified applicant
   marked verified) — fail closed.
7. **Cost.** A timeout value and an outcome variant. No new state.

**The general signal.** A transient failure is handled by bounding it and making it visible.
A fallback that invents a successful result moves the case from the kind the error budget covers
to the kind it does not.
