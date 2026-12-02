# Fence output

Keep it in the task's plan document or PR description. Compress for a small change, but keep the
population tables, the concurrent changes and the searched-and-empty list.

```markdown
## Sheep fence — <change>

**Project map:** <link to the saved map, or the variants, config locations and external clients used>
**Ring 0:** <what changes, including config, data source, paths switched off and branch conditions>
**Ring 1:** <direct callers, or a link to the plan's caller map>

### Population tables
<one table per changed decision; see surfaces.md>

### Concurrent changes
| Change | Shared surface or journey | Live when? | Folded into the checks? |
| --- | --- | --- | --- |

### Fence journeys
| ID | Journey | Shared surface | Why it could break | End-to-end check + command | Baseline | Candidate |
| --- | --- | --- | --- | --- | --- | --- |
| F1 | | | | | pass / fail / blocked / unverified / not run | |

### Searched, nothing found
- <dimension>: <search run>

### Accepted risk (outside the fence)
- <journey>: <weak surface, why it is not checked>

### Pre-existing defects found
- <fence check that failed on the baseline, raised separately>
```

A check that did not run is `blocked`, `unverified` or `not run`, never a pass.
