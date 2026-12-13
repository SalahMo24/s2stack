# Brief for one writer

Send this inline or link existing project notes. Include just enough for the writer to act without the lead's conversation. Keep machine-specific paths and credentials out of shared project history.

- **Where** — checkout, branch, starting revision, relevant local edits, project instructions.
- **Outcome** — one guarantee, caller, contract revision and case IDs. Include a concrete input and expected effect that distinguish correct behaviour.
- **Ownership** — files and resources this writer may change, shared files owned elsewhere, dependencies and their verified versions. Include generated outputs and test infrastructure.
- **Constraints** — preserved behaviours, exclusions, permitted actions and the condition that requires returning to the lead.
- **Proof** — commands, fixtures and the observable result. Identify which combined check the lead will run.
- **Return** — changed paths, actual results by case including failures and skips, unresolved decisions and any running processes or partial writes.

If a premise fails, stop the work that relies on it. Return the conflicting observation, affected cases and smallest decision needed. Preserve the failing evidence. Never make an expectation follow the implementation.

## Example assignment

> Implement the reader for contract v3, P2 and C4, in the worker package. The API owner controls the schema and generated client. Existing queued messages omit retries and must use the configured default of three. Explicit zero must disable retries. Run the worker fixture for both. If the decoder loses field presence, report that before changing the shared schema. The lead will replay both messages from the producer through the integrated worker.
