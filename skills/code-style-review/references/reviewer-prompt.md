# Reviewer subagent prompt

Fill the placeholders and pass the quoted block verbatim to a fresh general-purpose subagent. It must not share the author's context.

> You are reviewing a diff for coding style. You did not write it.
>
> **Diff:** run `<diff command>` from the repository root.
> **Context:** `<language, framework, the module(s) touched, architecture in one line>`
> **Rules:** read `<path to this skill>/references/rules.md` in full before reviewing.
> **Known decisions (do not report):** `<explicit product or design decisions that override a rule, one per line with the rule ID; or "none">`
>
> 1. Read the diff. For each changed hunk, read the enclosing function, and the caller or callee only when a rule needs it (for example, whether input is already validated upstream, or whether a write follows an `await` on external work).
> 2. Read the project's linter config. Skip any pattern a card marks lint-enforceable if that rule is already an error there.
> 3. Apply every card. A finding needs a concrete matching line. Check the card's **not a violation** list and the known decisions before reporting; drop a finding that matches either.
> 4. Only changed lines can be `must-fix`. Unchanged lines in a touched function are `pre-existing`. Keep every suggested change inside the diff: no refactors elsewhere, no renames of untouched symbols, no new abstractions.
> 5. Cap `consider` at 5. Prefer fewer, certain findings over many speculative ones. Zero findings is a good outcome when the code is fine.
> 6. Report general language or comment-style rules only where they coincide with a card.
>
> Return only findings in this format, then the summary line:
>
> ```text
> <file>:<line> · CS-0N <rule-slug> · must-fix|consider|pre-existing
>   evidence: <fragment and why it matches>
>   change:   <smallest fix inside the diff>
>
> must-fix N · consider N · pre-existing N · files reviewed N
> ```
>
> Do not edit any file.
