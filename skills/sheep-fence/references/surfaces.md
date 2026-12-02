# Shared surfaces

Walk every dimension against the target revision. In git, `git grep <pattern> <rev>` searches a
revision without checking it out. Record each hit as a fence candidate with its `file:line`, and
each miss as `searched: <how>, nothing found`. Use the project map for the variant list, the config
locations and the out-of-repo clients.

| # | Dimension | Question | How to search | Typical miss |
| --- | --- | --- | --- | --- |
| 1 | Decision branches and populations | Which populations reach each changed condition, and which side do they land on before and after? | Read every changed condition, router, guard and early return. Give each variant in the project map a row. | A branch that returns early for everyone once a flag is on, including a variant the feature never meant to touch |
| 2 | Identifier and value shape | Does the change classify input by its shape, and do other sources produce the same shape? | Search for format checks (UUID, phone, email, prefix, length, null checks) around the change. For each shape, list every table, service or client that issues it. | Two tables issuing ids of the same shape; identifiers stored with a prefix while clients send them bare |
| 3 | Entry points | Which other clients call the same route, RPC, query, queue or job? | Search the route path, operation or topic name across the repository, tests and infrastructure definitions; check API usage analytics when available. | A support tool, partner or second app calling an endpoint everyone thinks of as "the app's" |
| 4 | Response fields and wire format | Who reads a field whose meaning, nullability or shape changes? | Search the field name across services; name readers in other repositories as unverified journeys. Check job outputs and event payloads. | A client in another repository that parses the old shape |
| 5 | Flags and config | What else is gated by the same key, and what is its value in each environment? | Search the key and its env var across the repository and the deployment config location from the project map. | Two features sharing one switch; a default that differs between staging and production |
| 6 | Data | Who else reads or writes the touched tables, columns, documents or keys? | Search table and column names across services, migrations, scripts, triggers and functions. | An ops script or trigger writing the same row; a report reading it |
| 7 | Paths switched off or moved | Does the change disable, freeze, deprecate or move ownership of a path (read-only mode, write freeze, endpoint removal, traffic moved to a new service)? Who still lands on the old path? | For each disabled path, list every flow that reaches it today, including flows another change routes there. | A write freeze in the old service while some variant is still sent to the old service |
| 8 | Session and auth steps | Which flows pass through the same verification, credential or session step? | Follow the step, not the feature: list every flow that calls it. | A variant that reaches the same step from a different sign-up path |
| 9 | Lookup and reference data | Does the change swap where ids, codes or lists come from? | List every consumer of the old source and check each reads the new values correctly. | Several forms and partner requests all consuming the swapped list |
| 10 | Shared code and packages | Is a shared helper, mapper or package version changed? | Search the import across the repository; check version pins. | A mapper fix that changes output for a second caller |
| 11 | Async and orchestration | What runs later because of this change? | Workflow and job definitions, event consumers, scheduled tasks. | A retry or downstream step reading a value now written differently |
| 12 | In-flight state across a rollout | What happens to a session that started under the old behavior and finishes under the new one? | For each multi-step flow through the change, ask which steps can land on each side of the rollout. | A token issued by one service and verified by another |
| 13 | Concurrent changes | What else is rolling out in the same window that touches these surfaces or journeys? | Recent and open PRs touching the same files or services, config change history, release notes, migration trackers from the project map. | Two migrations, each tested alone, that break a journey together |

## Population table

For each changed decision, one row per variant in the project map, split further where client
version, headers or input source change the outcome. A variant that cannot reach the decision still
gets a row saying why.

| Population | How it reaches the decision | Input shape and source | Client version / headers | Before | After | Journey end reached? | Intended? |
| --- | --- | --- | --- | --- | --- | --- | --- |

"Journey end reached?" is about the user's outcome, not the routing: a request sent to the right
service that then fails there is a "no".

A row with an unintended after-side is either a fence journey (keep the behavior, add a check) or a
design bug (change the plan before coding).
