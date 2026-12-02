# Adopting the conventions in an existing codebase

Adopt incrementally. A big-bang conversion produces a diff nobody can review and mixes behaviour changes with type changes.

## Steps

1. **Guide first.** Add the rules (or a link to this skill) to the project's agent and contributor docs, scoped to the folders that adopt them. New and changed code follows them from that day; old code is left alone until its port is converted. Done when the docs name the scope and the start date.
2. **Add the shared `Result<T, R>` type** with the first port you convert, not before (no type without a caller).
3. **Turn on lint rules as warnings** for the adopting scope ([`enforcement.md`](enforcement.md)). Record the warning count per rule as the baseline. Compiler options that touch every file (`noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`) go on per project or package once its count is manageable.
4. **Convert one port at a time.** For each port: name its absent states, give it a closed reason union, move the throw-to-value conversion into its adapter, update every caller to handle every reason, and delete the now-dead `try`/`catch` blocks upstream. One port per change, so each diff is reviewable and each behaviour change (a failure that used to throw now returns) is visible. Capture behaviour before and compare after (`verify-behavior-change`), because converting a throw to a value changes what callers and last-resort handlers see.
5. **Flip warnings to errors** per folder once its count is zero, so it cannot regress. Done when every rule is an error across the adopting scope.

## Ordering

- Start with ports whose failures are most often mishandled today: the ones behind outages or silent data loss.
- Convert storage data shapes with care: old records may not parse under the new types. Apply the "never overwrite unreadable stored data implicitly" rule, and add a read path that names the old-format state instead of guessing.
- Leave generated code and vendored code outside the scope; narrow at the boundary where you import it.
- A behaviour change found during conversion (a magic value that was blocking users) is its own change with its own test, not hidden inside a type refactor.
