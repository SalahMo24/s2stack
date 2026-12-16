# Accept a handoff

Use the writer's starting state and the live diff. Verify the following before another step depends on the result.

1. **Scope.** Compare tracked and untracked changes with the brief. Separate pre-existing work, other writers' edits and the claimed change. Investigate unexplained changes without discarding them. Search the diff for new debug output, skipped or focused tests and TODOs.
2. **Proof.** Read the deciding code and assertions. Rerun the decisive focused check yourself on the actual artefact. Confirm it ran, the assertion can distinguish a plausible wrong result and skipped cases remain visible. Reconcile conflicting counts or results. In an isolated copy, break one decisive guarantee and confirm its test fails for the expected reason. If it stays green, inspect the fixture, path, fake and assertion before accepting. Discard the fault and confirm the clean test passes.
3. **Shared outputs.** Check dependency and lockfile changes together. When a schema or generator changes, regenerate in isolation and compare with the delivered files. A passing API test may bypass the generated bindings. Search for stale readers, configuration keys and registrations after renames.
4. **Integration.** Exercise the real boundary the pieces share. For a schema change, try old persisted input through the new reader and new output through each supported reader. Check the encoded types when equality hides a contract difference (for example, Python treats False and 0 as equal). Include failure handling where the contract changed.

Accept when scope and evidence match. If a check fails, record the failing input, owner and dependent cases. Return a bounded correction or fix locally. Mark dependent evidence stale until rerun. A partial result can unblock only the cases it independently establishes.
