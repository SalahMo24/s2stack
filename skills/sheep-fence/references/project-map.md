# Project map

The fence needs a few facts about the project that no generic rule can supply. Fill them from the
repository's own docs and code. If the project keeps this map in its docs, reuse and update it;
otherwise suggest saving it there so the next plan starts from it.

| Fact | Why the fence needs it | Where to look |
| --- | --- | --- |
| Product variants and user populations | One population row per variant | Product docs, sign-up and onboarding docs, feature flags named after products, separate tables per product or channel |
| Deployables and their config location | Reading the real flag and env values | Deployment manifests, infrastructure-as-code, settings or config modules, your flag service |
| Clients outside this repository | Readers that stay in the fence as unverified | API docs, client identifiers in logs or analytics, mobile, partner and integration repositories |
| Critical journeys | Always inside the fence when they share a surface | Product docs, SLO definitions, end-to-end suites, on-call runbooks |
| Where in-flight changes are tracked | The concurrent-changes dimension | Open PR list, release trains, config change history, migration trackers |
| Existing check assets per journey | Reusing a check before writing one | End-to-end and smoke suites, integration tests, golden scenarios, QA case libraries |

Record unknowns as unknowns. An unknown variant list makes every population table suspect, so say
so in the output.
