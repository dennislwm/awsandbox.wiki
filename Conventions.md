# Conventions

| Convention | Description | Rationale |
|---|---|---|
| List→map dedup by natural key | `{ for x in list : x.name => x }` before feeding a `dynamic` block | Collapses duplicate names (last wins) before AWS rejects a resource with a real duplicate-name error |
| `dynamic` blocks iterate maps/sets, not raw lists | Key `for_each` by a stable field (e.g. rule `name`), never bare list index | List reordering doesn't recreate resources when keyed by content instead of position |
| Locals filter out empty-collection entries | `{ for k, v in map : k => v if length(v) != 0 }` | Keeps placeholder/empty entries out of a map before it drives a resource block |
| Feature-flag locals resolve to empty, not null | `local.enable_x ? {...} : {}` | Downstream `for_each` always gets a valid map/set, no null-check needed |
| Workspace→addon gating | `workspace_addons` map + `contains()` + `for_each = toset(contains(...) ? [terraform.workspace] : [])` | Single source of truth for the many-to-many workspace↔addon relationship; `sandbox_addon.tf`'s existing mechanism, reused by every new addon |
| Two-phase apply when an addon's `data` source targets another addon's resource | Enable the producing addon (e.g. `alb`) alone, `apply`, then enable the dependent addon (e.g. `waf`) and `apply` again | Terraform evaluates `data` sources during `plan` regardless of what else is only planned (not yet applied) in the same run; a `data` lookup for a resource created earlier in the same `plan` fails with "couldn't find resource" until that resource is actually applied |
