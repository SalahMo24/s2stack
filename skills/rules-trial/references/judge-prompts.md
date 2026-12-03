# Judge prompts

Two reusable prompts: one for judging implementations written under competing conventions, one for judging test suites written under competing strategies. Both judges are blind: they see anonymised folders, never rule files, the mapping, or the lead's prediction.

## Conventions judge

Add one dimension per disputed rule (for example "failure shape" or "startup and faults" in a trial about error handling), worded neutrally: in practice those dimensions decide the verdicts, and general dimensions blur them. Run it twice, on two different models, in parallel. Different models disagree in useful places; one model twice mostly agrees with itself.

```text
You are reviewing N implementations of the same spec, written independently.
Folders: <abs path>/modules/module-1 ... module-N (read src/ and the config; skip NOTES.md).

SPEC:
<spec inlined verbatim>

Score every implementation 1-10 on each dimension. Score against the spec and against
what a careful senior reviewer would accept in production, not against each other.

1. Hidden invariants: the easy-to-miss requirements (all problems at once, no echoed
   values, size cap stops reading, cancel combined with timeout, unreadable stored value,
   outage behaviour stated and consistent). Name each one missed.
2. Control-flow clarity: can a reader follow each outcome from input to result without
   jumping around? Are decisions made once?
3. Error handling: expected failures vs bugs, where errors are converted, whether a
   failure can escape as an unhandled rejection, whether anything is logged twice or
   leaks a secret or body.
4. Absence handling: are absent, cleared, never-set and empty states distinct where the
   spec needs them distinct, and visible to the caller? Any magic values?
5. Type safety: can the types represent an invalid state? Unchecked casts, `any`,
   truthiness tests on values where 0 or '' is valid?
6. Ergonomics and size: would a caller find the API pleasant and hard to misuse?
   Is the code proportionate to the spec?
7. Concrete bugs: every defect you can point to, as `file:line - what goes wrong - which
   spec requirement`. Only real defects, not style preferences.

For each implementation give: the seven scores, an overall score (1-10, your judgment,
not an average), and the single change that would most improve it.
When you mark a shape down, name the concrete misuse it allows; a deduction without one is a preference, and say so.
Then give a ranking, best first, with one sentence per place saying what decided it.

Output: a table (module x dimension + overall), then per module the bug list and the
single change, then the ranking. Every claim about code cites file:line.
```

Use a stronger model for at least one of the two judges; the judge reads every implementation in full and catches what a skim misses.

## Test-suite judge

One judge is enough because the measurements carry most of the weight; the judge adds what numbers cannot see (reviewability, whether a passing test proves the requirement).

```text
You are grading N test suites written independently against the same spec and the same
implementation. Folders: <abs path>/suites/suite-1 ... suite-N. Implementation:
<abs path>/impl/src (public entry: index file).

SPEC:
<spec inlined verbatim>

MEASUREMENTS (from running every suite against the base implementation, K seeded bugs
and one behaviour-preserving refactor):
<table: suite, bugs killed / K, which bugs survived, single-kill bugs, suite files failing on
the refactor and on the spec-valid rewrite / total files, test count, lines of test code, run time>

Grade each suite 1-10 on:
1. Reviewability: could a reviewer read the suite and know which requirements are
   covered, without reading the implementation? Is each test's intent obvious?
2. Coverage: which spec requirements have a test that would fail if the requirement
   broke? List the requirements with no such test.
3. Precision: do assertions pin the required behaviour, or also incidental detail
   (message wording, call order, internal names) the spec leaves open?
4. Rewrite resistance: would the suite survive a rewrite that keeps behaviour? Use the
   refactor measurement and name the coupling that caused each failure, as file:line.

For each suite give the four grades, an overall grade, the single change that would most
improve it, and for each surviving bug the test that should have caught it.
Then rank the suites with one sentence per place.
Every claim about a suite cites file:line.
```

Give the measurements to the judge; a judge grading from reading alone overrates suites that look thorough and underrates suites that are short but precise.

## Reading the two conventions judges together

- **Agreement on rank and on the bug lists:** adopt.
- **Disagreement on an overall score:** ignore the overall; go to the dimension where they split and check each cited `file:line` yourself. A bug that is real counts regardless of which judge found it.
- **One judge finds a bug the other missed:** verify it. Real ones become rule examples for the winning set.
- **Close overall scores (within about 0.5):** treat as a tie on the numbers and decide on the concrete findings and on cost (size, ergonomics).
