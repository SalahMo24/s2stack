# Brief for one writer

Keep a reusable brief in the plan folder. Include the safeguards and required return format in each dispatch so the writer can act without the lead’s conversation. Keep machine-specific paths and credentials out of shared project history.

- **Where** — checkout, branch, starting revision, relevant local edits, project instructions.
- **Outcome** — one guarantee, caller, contract revision and case IDs. Include a concrete input and expected effect that distinguish correct behaviour.
- **Ownership** — files and resources this writer may change, shared files owned elsewhere, dependencies and their verified versions. Include generated outputs and test infrastructure.
- **Constraints** — preserved behaviours, exclusions, permitted actions and the condition that requires returning to the lead.
- **Proof** — commands, fixtures and the observable result. Identify which combined check the lead will run.
- **Return** — changed paths, actual results by case including failures and skips, unresolved decisions and any running processes or partial writes.

If a premise fails, stop the work that relies on it. Return the conflicting observation, affected cases and smallest decision needed. Preserve the failing evidence. Never make an expectation follow the implementation.

## Writer safeguards

- Shells can start in a different worktree. Supply the absolute checkout and expected branch in the live dispatch. Verify both before edits. Use absolute paths for writes and `cd <absolute-root> && …` for shell commands. Stop on a mismatch.
- Load only the guidance named in the brief and mandatory project instructions. Keep unrelated workflows out of the writer's context.
- To prevent silent scope growth, add no unapproved dependency and make no Git mutations unless specifically authorised. Read-only inspection is fine. Keep checks local unless explicitly authorised otherwise.
- If a case cannot hold, an assertion would need weakening or scope must expand, pause that part and return the evidence to the lead. After two unsuccessful attempts at the same failure without new evidence, report both attempts and the smallest decision needed. Continue independent work.

## Required return format

1. Changed paths and any pending writes or processes.
2. Case IDs, command, revision and observed result. Give passed / failed / skipped counts per run. Identify unrun checks separately.
3. Deviations, blockers, scope requests and unresolved risks.
4. Carry-over for the next writer and the integration check still needed.

## Example assignment

> Implement the reader for contract v3, P2 and C4, in the worker package. The API owner controls the schema and generated client. Existing queued messages omit retries and must use the configured default of three. Explicit zero must disable retries. Run the worker fixture for both. If the decoder loses field presence, report that before changing the shared schema. The lead will replay both messages from the producer through the integrated worker.
