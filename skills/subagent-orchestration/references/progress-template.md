# Progress template

Copy into `<plan folder>/progress.md`. Update it after **every** slice, before dispatching the next one. It is the only file a new session reads to resume, so it stays short: the Resume here block under ~60 lines, the slice table one row per slice.

## Rules

- **Resume here comes first** and holds current state only: replace lines, do not append. A line that has stopped being true is deleted, not struck through.
- **Finished slice detail moves to `progress-history.md`** beside it once the slice is committed and nothing carries over. The table row keeps a one-line summary; the history file keeps the narrative. Resuming reads one short file.
- **Carry-overs are explicit.** Anything a slice deferred or discovered for a later slice goes under "Carry to slice N" until that slice picks it up.
- **User decisions are dated** and quoted in the user's terms, so a later session does not reopen them.
- **Evidence, not adjectives:** test counts, commit ids, comparison results ("baseline comparison: N same, M intended, 0 unexpected"), not "tests pass".

## Template

```markdown
# Progress: <feature>

## Resume here

- **State:** <one or two lines: plan status, which slice is next or running, what is committed>.
- **Baseline:** <commit the work started from>; branch <branch>, <pushed / local only>.
- **Open PRs / unpushed commits:** <list or "none">.
- **Next step:** <the single next action>.
- **Decided (<date>, user):** <decision in the user's terms>.
- **Open for the user:** <decisions waiting, each with the lead's recommendation>.
- **Carry to slice <N>:** <item deferred or discovered for a later slice>.
- **Open issues:** <known problems not yet assigned, or "none">.

## Slices

| Slice | Status | Evidence | Commit |
|---|---|---|---|
| S0 Baseline | done | <suite counts; where observations are stored> | <id> |
| S1 <name> | done | <what landed; test counts> | <id> |
| S2 <name> | running | | |
| S3 <name> | pending | | |
```

## progress-history.md

Append one section per finished slice: what was built, what the verification found and how it was resolved, review findings and their triage. Nothing in it is needed to resume.
