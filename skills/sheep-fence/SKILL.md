---
name: sheep-fence
description: >
  Plan a deliberate safety margin around a change before coding. List the neighbouring journeys,
  user populations and consumers that share a surface with the change without calling the new code
  (a decision branch, an identifier shape, an endpoint, a response field, a flag or config value, a
  table, an auth step, a lookup source, a path being switched off, another change rolling out at
  the same time), and give each one a cheap end-to-end check that runs on the baseline and again
  on the candidate. Works in any repository or stack. Use while planning a feature, a flag or
  config rollout, a migration or a shared refactor, or when asked "what else should we test",
  "what's around this change", "regression scope for X". Do NOT use to trace direct callers only
  (use plan-behavior-change), to check a finished diff (run the fence checks through
  verify-behavior-change), or for copy and formatting edits.
---

# Sheep fence

A farmer does not build the fence tight around the flock. As a rule of thumb it encloses 1.5 to 2
times the ground the sheep need, so they can move without hitting it. Plan a change the same way: the checks enclose the
change **and the ground next to it**.

Direct-impact planning follows the call graph out from the code you change. Collateral breakage
arrives through things the call graph does not show: another population sending same-shaped input
to a branch you changed, another client reading a field you reshaped, another flow gated by a flag
you flipped, a flow that still lands on a path someone else is switching off, a second change
rolling out in the same week. This skill finds those neighbours before coding and fences them with
checks.

The skill assumes nothing about the project. Step 1 builds the project map it needs.

## Rings

| Ring | Contents |
| --- | --- |
| 0 | The change itself, including config, flags, data and infrastructure values |
| 1 | Direct callers and consumers of the changed symbols (usually already in the plan) |
| 2 | **The fence**: journeys that share a surface with ring 0 but do not reference it by name |

Spend the effort on ring 2. Name rings 0 and 1, do not re-derive them.

## Rules

- **Every fence entry names its shared surface** with a `file:line`, config key, table, field,
  route or change reference. "Might be affected" without a surface stays out.
- **Search every dimension in [surfaces](references/surfaces.md).** A dimension with no hit is
  recorded as `searched: <how>, nothing found`. A dimension skipped without a note is a gap.
- **One population row per variant in the project map,** for every changed decision, even when the
  row says "does not reach: <why>". Split rows further by client version, headers or input source
  where those change the outcome. Splitting only by version or only by shape is how a whole product
  disappears from the table.
- **Shape predicates are the first suspect.** For a condition on input shape (id format, field
  present or null, prefixed code or bare), list every source that issues values of that shape and
  give each its own row.
- **Check the journey to its end, not to the decision you changed.** A request routed to the right
  place can still fail there. The fence check asserts the business outcome the user needs (account
  created, order recorded, payment captured), through every system the journey touches.
- **A fence check uses input from the population it protects.** A check for variant B uses an id
  that variant B actually issues.
- **Config is a change.** A flag flip, a default, an env var, a rollout percentage, a lookup-data
  source swap or a write freeze gets a fence exactly like code. The code may have shipped weeks
  earlier; the flip is when the neighbours meet it. Read the deployed value where it lives, or
  record it as unverified on the rollout checklist.
- **Fence the combined state, not the change alone.** List other changes rolling out in the same
  window that touch the same surfaces or the same journeys. The checks run against the state where
  all of them are live.
- **Critical journeys go inside whenever they share any surface.** The project map names them
  (typically sign-up, login, payment, and the product's core transaction).
- **One decisive check per fence journey.** Reuse an existing test, end-to-end flow, smoke runner
  or scripted request before writing anything new.
- **Baseline before product edits.** A fence check that never ran on the unchanged state cannot
  show that the change broke it. If it cannot run locally, record why and what replaces it: a
  staging run with the value off then on, a QA case, a post-deploy metric. For a config-only change
  the checks are a rollout runbook.
- **A reader you cannot inspect stays in the fence.** A client in another repository or an
  external consumer you cannot search is a fence journey marked `unverified`, with a QA or staging
  check. It is not accepted risk.
- **Keep the margin proportional.** Rules of thumb, not measured limits: a fence adds about half to
  the same again of the ring 0–1 check count (for a config-only change, count the decisions the
  flip changes), and more than three times that count is padding: keep the strongest surfaces. An empty fence on a non-trivial change means the
  search stopped early; say which dimensions were searched.
- **Record the neighbours' own defects; leave them out of scope.** A fence check that fails on the
  baseline is a pre-existing defect. Record it and raise it separately.

## Workflow

1. **Project map.** Read the repository's own docs (README, architecture and agent notes, service
   docs) and fill the [project map](references/project-map.md): product variants and user
   populations, deployables and where their config lives, clients outside the repository, critical
   journeys, and where in-flight changes are tracked. If the repository already keeps a map, read
   it and update what changed.
2. **Ring 0.** State in a few lines what changes, including what the diff will not show: changed
   branch conditions, config values, data sources, paths switched off, response shapes.
3. **Ring 1.** Take the caller map from the plan, or list callers in a few lines.
4. **Walk the surfaces.** For each dimension in [surfaces](references/surfaces.md), search the
   target revision and record hits and misses.
5. **Population tables** for each changed decision. Any row whose after-side is not an intended
   change is a fence journey or a design bug. Include sessions in flight across the rollout.
6. **Concurrent changes.** List changes live or rolling out in the same window that share a
   surface or journey, and fold them into the combined state the checks run against.
7. **Rank the fence.** Critical journey with a strong shared surface first; weak surfaces on
   non-critical journeys are dropped or listed as accepted risk.
8. **Pick one end-to-end check per journey,** existing asset first, with the exact command.
9. **Baseline.** When implementation is authorized, run the fence checks on the unchanged state and
   keep the results. For a planning-only request, hand over the commands.
10. **Hand off.** Fence journeys become preserve cases in the plan's test section, and the fence
    list goes into the change description (for example the PR, when one is opened) so reviewers
    can check the fence held.

Done when every surface dimension is recorded as a hit or a searched miss, every changed decision
has a population table, and every fence journey has a check with its baseline result or a reason
it has none.

## Output

Use [fence output](references/fence-output.md). Compress it for a small change; never drop the
population tables, the concurrent-changes list or the searched-and-empty dimensions.

## Example

[Order routing and a read-only freeze](references/example-order-routing-freeze.md): a flag that
changed routing for one population, a migration that froze the old path in the same window, and
the rows that catch both.

## How it fits with the sibling skills

The fence runs during planning, inside `plan-behavior-change`: its journeys become that plan's
preserve cases. `verify-behavior-change` runs the fence checks on the baseline and the candidate,
and they run again once on the finished candidate, beside the golden suite. A fence check that states product
behaviour (a user population reaching a business outcome, not "request routed to service X") is a
candidate golden scenario: propose it to `golden-tests` so it outlives this change.
