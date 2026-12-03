# Worked examples

Three real trials run with this method. Domain detail is removed; the spec in the first two was the two-part shape in [spec-template.md](spec-template.md): a vendor client with timeout, cancel and size cap, and a per-user store with keep/clear/set updates and outage handling. The third added a transport part.

## 1. Conventions trial: absence and error handling

**Question.** How should code represent absent, cleared and never-set values, and where do expected failures become values?

**Rule sets** (the four in [rule-set-template.md](rule-set-template.md)): A status quo (optional properties and `undefined` allowed; infrastructure failures throw), B typed explicit (`T | null` when obvious, named states when the reason matters, tagged unions for updates), C sentinels (no `null`/`undefined`; in-type magic values such as `-1` and `"NA"`), D no-null named states (no `null`/`undefined`; every absent state a named literal or tagged union).

**Runs.** 4 writers on a fast model in parallel, 2 blind judges on different models: 6 agent runs.

**Result** (mean overall score of the two judges, 1-10):

| rule set | score |
|---|---|
| C sentinels / magic values | 4 |
| A status quo | 6 |
| B typed, `null` allowed | 7.25 |
| D no-null named states | 7.5 |

**What the writers' notes showed.** The sentinel set forced values like "`-1` unlimited, `0` never set" and string markers for missing vendor fields: in-range values a later reader can mistake for data. The status quo threw on a store outage from every function, so the "outage must be handled explicitly by each caller" requirement moved to a global handler the spec did not have. B and D both produced closed reason unions, tagged keep/clear/set patches and distinct "opted out" vs "never set" states; they differed mainly in whether a single-meaning absence was `null` or a named literal.

**Lessons.**
- The lead's prediction, written before the run, got the ordering partly wrong. Without the written prediction that would have been rationalised away; with it, the surprise became a finding. Always write the prediction first.
- The isolating variant earned its run: C showed that "ban `null`" without "name the state" makes things worse than the status quo. The gain comes from naming states, not from banning a keyword.
- The top two were 0.25 apart, below the noise between two judges. A near-tie is decided on the concrete `file:line` findings and on cost, not on the overall number.
- Bugs the judges found in the top implementations are the next rules to write: the winner's rules still allowed them.

## 2. Test-strategy trial

**Question.** Which test strategy should the team adopt for modules like this: layered unit, wire and integration tests; black-box scenarios only; or black-box golden scenarios plus a few decision tables?

**Setup.** One fixed implementation behind a public entry file. An independent agent seeded 15 mutants (bound off-by-one, 429 classed as rejected, timeout not combined with cancel, size check trusting only the declared length, invalid cursor silently accepted, 401 classed as not found, absent vendor field made required, wrong not-found code, limit lower bound, "clear" setting the wrong state, a timeout of 0 accepted instead of reported invalid, unguarded store write, corrupt value read as never set, TTL seconds passed as milliseconds, token added to a log line) and one rename-and-move refactor. Three suite writers, one blind judge with the measurements: 5 agent runs plus the shell loop.

**Result:**

| strategy | mutants killed | refactor: test files failing | tests | judge |
|---|---|---|---|---|
| layered unit + wire + integration | 15/15 | 4 of 5 | 240 | 5 |
| black-box scenarios only | 14/15 | 0 | 59 | 7 |
| golden scenarios + decision tables | 15/15 | 1 | 137 | 8 |

**What the numbers showed.**
- The layered suite killed everything but broke on four of five files under a refactor that changed no behaviour: every one of those failures is a false alarm a real refactor would raise. Its strength came from importing internals.
- The black-box suite survived the refactor untouched and missed one mutant: an unguarded store write whose failure rejected the caller's promise. No scenario made the store fail on write. The surviving mutant names the missing scenario exactly.
- The golden suite killed everything; its one refactor break was a decision table importing an internal parser instead of going through the public entry. Routing that table through the public entry removes the break.
- Run times were similar (a few seconds per variant); size and coupling, not speed, separated the strategies.

**Lessons.**
- Kills alone would have picked the layered suite; the refactor run is what exposed its cost. Always measure both directions.
- The judge, given the measurements, ranked the strategies the same way the matrix does; a judge reading code alone tends to reward the suite that looks most thorough.
- The adopted strategy is in sibling skill `golden-tests`: black-box golden scenarios through the public entry.

## 3. Conventions and test strategy against a project's own rules

**Question.** A project with its own charter (closed tagged error unions, no optional fields, faults only through an invariant helper, few tests at interfaces) disputed five points with `coding-conventions` and `golden-tests`. A conventions trial took disputes 1–4, with four rule sets and three blind judges on three models of one family, the same family as the writers. A test trial took dispute 5, with three suites, 15 mutants, a rename refactor and two blind judges.

**What the code showed, beyond the scores.** Writers under `coding-conventions` changed a signature the spec fixed, to satisfy the options-object rule. They invented a second result type because the shared `Result` had no payload slot. Both writers refused a literal state that collided with a valid value. Each finding is now a rule fix in `coding-conventions`.

**What the test trial showed.** Golden and "few tests plus the coverage checklist" tied on kills. "Few tests" without the checklist missed a fail-open bug. The rename refactor broke none of the three suites, but the judges found one suite pinning shapes the spec left open. That suite's condensation had dropped `golden-tests` rule 7. Two harness defects hid real results: short timeouts masked a cancel bug, and an endless fake crashed a worker that the run loop recorded as a pass.

**Lessons.**
- **The lead's condensation is an unblinded step.** Here it dropped rules and added an example that became a finding. List every omission, add nothing, and discount findings on omitted rules.
- **A rename refactor cannot catch over-specification.** Add a spec-valid rewrite to the benchmark.
- **Check every run is complete before reading kills,** and re-run anomalies before the judges see the numbers.
- **One writer per rule set leaves differences under a point within the noise.** The artefacts (a changed signature, an invented type, a crash) carried the verdicts; the averages did not.

## Cost

| trial | agent runs |
|---|---|
| conventions, 4 rule sets, 2 judges | 6 |
| test strategies, 3 suites, mutant author, 1 judge | 5, plus the run loop |
| either, with a re-run after fixing a spec ambiguity | up to 9 |
| both together: 4 writers, 3 judges; 3 suites, mutant author, 2 judges | 15, plus the run loop |
