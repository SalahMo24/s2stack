# Rule-set template

Each candidate is one short file, inlined verbatim into its writer's prompt. Short matters: a rule set the writer cannot hold in mind is measured on recall, not on the rule.

## Which rule sets to write

- **Status quo.** Your current guide, condensed to the rules that bear on the spec. Without it you cannot tell whether the proposal is an improvement or only different.
- **The proposal.** The rule set someone wants to adopt.
- **One or two isolating variants.** Each changes exactly one disputed point and keeps everything else equal to the proposal; with several disputes in one trial, a variant that changes two of them cannot say which one mattered. Typical variants: the extreme form of the proposal (ban the thing entirely), and the form people reach for when told to ban it (a cheap workaround such as magic values). An isolating variant tells you *which* rule caused the difference; without it a win could come from any line.

Four rule sets is a good ceiling: each adds one writer run and one more implementation for every judge to read.

## Shape

```markdown
# Rule set
<Topic 1, e.g. Absence and emptiness>
- <rule, one line, imperative, with a tiny inline example where the wording could be read two ways>
- ...
<Topic 2, e.g. Errors>
- <rule>
- ...
- <tool or config the rule needs, e.g. compiler flags it requires>
```

Guidelines:
- 7–15 lines. Put identical shared rules (logging policy, error classification) in every set word for word, so they cancel out.
- State each rule as the target behaviour. Give the concrete type shape where the dispute is about shape (`T | null`, `T | 'unlimited'`, `{kind:'keep'} | {kind:'clear'} | {kind:'set', value}`).
- Name config switches the rule needs (stricter compiler flags, linter rules); writers add them to their config.
- No rationale, no comparisons with other sets, no hint that a trial is running. Writers who know the stakes write to the stakes.
- **Condensing a published skill:** keep its rule wording and its own examples; do not add examples (an added `ModelName | 'none'` collided with a model actually named "none" and was then read as a flaw of the rule). When the skill is already concise, inline its relevant sections verbatim instead of compressing them to 7–15 lines; compression is where rules get dropped (one trial lost an assertion rule, a corrupt-data rule, log-once and single-call `try` this way). Whatever you leave out, record it in the lead's notes, not in the writer's file; findings on omitted rules are not evidence about the skill.

## Example: an absence-handling trial (four sets)

Only the disputed block differs; the errors block is shared.

- **A, status quo:** optional properties and `undefined` are fine where a value may be absent; keep absent, `null`, `false`, `0`, `''` distinct; infrastructure failures throw with an error code.
- **B, typed explicit:** `undefined` never carries meaning in declared types; optional properties only on raw input shapes parsed once at the boundary; absence is `T | null` when it has one obvious meaning, a named literal state (`number | 'unlimited'`) when the reason matters, a tagged union for updates; no in-range magic values.
- **C, sentinels:** ban `undefined` and `null`; absence is a sentinel of the field's own type (`"NA"` for an email, `-1` for a limit), documented per field.
- **D, no-null named states:** ban both `undefined` and `null` in declared types; every absent state is a named literal or tagged union; never an in-range magic value.

C isolates "ban null" from "name the state"; D isolates "named states only" from B's "null allowed when obvious". The results are in [worked-examples.md](worked-examples.md).

## Private mapping file

```text
module-1=C-sentinels
module-2=A-status-quo
module-3=D-no-null
module-4=B-typed-explicit
```

Shuffle the order; never let `module-1` be the status quo by habit. Keep this file outside every folder an agent reads.

## Writer prompt

```text
You write code for a spec under a fixed rule set. Write only inside <abs path>/modules/module-N/.
Every write uses an absolute path under that folder.

SPEC:
<spec inlined verbatim>

RULE SET (follow exactly; where it is silent, use good judgment):
<this candidate's rule file inlined verbatim>

Done when: the type-check command in the spec passes with zero errors, and NOTES.md
(max 15 lines) lists the decisions the rules forced. Report the files written and the
type-check output.
```

Leave the rule set's name out of the folder, the prompt header and the notes request; judges later read the notes only after unblinding.
