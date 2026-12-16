# Resume a change

Keep a short current record where the project already tracks progress. Link durable evidence. Do not duplicate the plan or store secrets. Update at handoffs and when a decision invalidates earlier work. Date user decisions and quote the relevant words, omitting sensitive details. Record the commit or working diff identity, pass/fail/skip counts and verdict tallies for each run. “Tests pass” cannot identify what ran.

| Record | Example |
| --- | --- |
| Starting point and current state | Base R1, candidate R3 plus uncommitted reader patch, contract v3. Existing user edits in docs excluded |
| Last verified result | P2 passed on R2 with schema v2. No integrated run yet |
| In flight | Worker patch incomplete. Confirm writer stopped before editing. API owner controls schema |
| Decision and consequence | v3 distinguishes absent from zero. P2 and C4 need a fresh run against regenerated bindings |
| Next safe action | Inspect partial decoder changes, regenerate with the project command, replay both messages |

## Before trusting the record

Compare the checkout, branch, revision, tracked and untracked edits, contract, generated inputs and relevant environment with the recorded state. Check for active writers. A matching commit alone cannot establish that a dirty tree or built artefact is the same.

If the state differs, trace the changed input to cases and downstream results. Recheck those before relying on them. If provenance is lost, rebuild the affected evidence from the recorded baseline. Preserve local work and report any baseline that cannot be recovered. Never reset the checkout to make it match the notes.
