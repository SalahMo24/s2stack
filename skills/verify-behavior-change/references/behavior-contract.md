# Behaviour contract

One small, versioned contract is the handoff among planning, implementation and verification. Keep it in the plan's folder. A compact table is enough; add machine-readable cases only when a harness needs them.

## Header

Objective and scope, **contract revision**, baseline revision and relevant local patch, candidate revision, relevant build, schema, config and package identities, fixture provenance, approval status. A deployed version is recorded separately from a source revision. Credentials and raw personal data never belong here.

## Cases

| Field | Carries |
| --- | --- |
| ID | Stable identifier (`P1`, `C1`, `F1`) that never changes meaning; verdicts and commits refer to it |
| Invariant | The observable guarantee and the requirement or evidence that justifies it |
| Class | **Preserve**, **intended change** or **forbidden** |
| Caller and boundary | Target or other caller; API, job, domain, process or persistence boundary exercised |
| Input | Deterministic data, time, config, subject and values that tell the right result from the plausible wrong one |
| Execution | Real caller, any pause / competing operation / resume sequence, injected fault, completion condition and bound |
| Baseline | Actual observation on the unchanged revision; whether it is a known defect |
| Candidate expectation | Required result, exact persisted state and effects, explicitly permitted differences |
| Asset and command | Test, smoke, harness or oracle; development-only or merged; reproducible command |
| Verdict | `same`, `intended difference (ID)`, `unexpected difference`, `blocked` or `unknown`, with run identity |

Record only the fields that matter and rank essential cases above diagnostics. For preservation, make important prior values non-default so accidental clearing shows. For competing sources, pick inconsistent records that expose wrong selection or field mixing, and follow the result through any later write. Cover only value distinctions the contract treats differently. Reuse one case for several assertions only when each can fail independently.

## The three classes

- **Preserve:** the candidate meets the existing agreed outcome on equivalent input. A known defect is not automatically preserved; its fix is a separate intended-change case.
- **Intended change:** keep the original observation and specify the new required result separately. Its acceptance check fails on the baseline for the agreed reason and passes on the candidate. The rest of the baseline stays green.
- **Forbidden:** an invariant violation that must not occur in the candidate. If the baseline already violates it, record that defect and the corrective case explicitly.

Expectations come from the business contract, an approved correction or an independently derived example, never copied from baseline or candidate output. History shows what happened; requirements decide what should happen. An unresolved policy question is `blocked`, not a new forbidden case inferred from a review comment.

## Contract revisions

Change the contract only by a new revision with a reason: "rev 2: baseline showed C3 already rejects empty input at the API; expectation moved from the store to the API boundary". Typical causes: the baseline capture corrected what a case does or what proves it; an independent review added a case; an approved scope decision moved a preserve case to intended change. Before changing a preserve expectation, name its callers and get the scope decision.

## Freeze the comparison, not a known bug

Keep the original baseline evidence and fixtures recoverable. Never overwrite baseline captures with candidate output, delete inconvenient cases or widen tolerances to get green. Where nondeterminism is unavoidable, name the dynamic fields and check their relationship or bounds instead of dropping the whole object.

## Minimum evidence per phase

Planning provides cases and baseline readiness. Verification adds baseline observations, harness qualification and intended red evidence. Implementation adds slice revisions. Final verification ties every required case to the final build with a verdict. Missing data, a failed query, an unrun case or an interrupted runner stays `blocked` or `unknown`. A baseline reproduction or detection control is diagnostic evidence, not a test to keep permanently; merged tests follow `golden-tests`.
