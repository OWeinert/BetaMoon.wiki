# Queries

[Lua API](API-Documentation) / Queries

Resource registry search methods are documented in [References](API-References-and-Stacks). Recipe searches have their own [criteria](API-Recipes#recipe-query-criteria).

<!-- page-contents -->
<details>
<summary>On this page</summary>

- [Resource criteria](#resource-criteria)
- [Result lists](#result-lists)
- [results:first()](#resultsfirst)
- [results:last()](#resultslast)
- [results:one()](#resultsone)
- [results:isEmpty()](#resultsisempty)
- [results:overrideAll(definition)](#resultsoverridealldefinition)

</details>

## Resource criteria

All specified filters must match. Missing criteria mean no filter.

Custom block subtypes are separate results even when their labels match. For ordinary custom items and food with
`hasSubtypes = true`, results include metadata zero plus the keys declared in `displayNames` and `render.variants`,
including keys above 15. Use [direct lookup with metadata](API-References-and-Stacks#getidentifier-metadata) for
other damage values.

```lua
local matches = betamoon.items:find {
    nameContains = "pickaxe",
    ignoreCase = true,
    where = function(item) return item.maxDamage > 100 end
}
```

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | integer | Exact numeric ID. |
| `damage` | integer or table | Exact metadata, or inclusive `{ min = a, max = b }` / `{ a, b }` range. Omitted endpoints are unbounded. |
| `name` | string | Exact internal name comparison. |
| `displayName` | string | Exact translated display-name comparison. |
| `nameContains` | string | Substring in internal name. |
| `ignoreCase` | boolean | Case-insensitive text comparisons; default false. |
| `type` | string | Item type, compared case-insensitively. |
| `owner` | string | Owner comparison, case-insensitive. |
| `where` | function(reference) | Additional predicate; a truthy result includes the reference. |

## Result lists

Results contain references in numeric order, alongside the helper methods below.

### results:first()

Returns the first element, or `nil` when empty.

```lua
local first = matches:first()
```

### results:last()

Returns the last element, or `nil` when empty.

```lua
local last = matches:last()
```

### results:one()

Returns the only element. Empty lists return `nil`; more than one element raises a Lua error.

```lua
local only = betamoon.blocks:find { id = 1 }:one()
```

### results:isEmpty()

Returns a boolean indicating whether the list contains zero results.

```lua
if matches:isEmpty() then return end
```

### results:overrideAll(definition)

Applies one override definition to each reference and returns a one-based list of individual override handles. Each target is processed separately; this is not an atomic transaction. A non-table definition is an error.

```lua
local handles = betamoon.blocks:find { id = 3 }:overrideAll {
    displayName = "Garden Dirt"
}
```

See [Overrides](API-Overrides) for conditions and handle removal.

**Examples:** [Block queries](https://github.com/OWeinert/BetaMoon/blob/feature/0.11-pre-1.0/examples/01_beg_06_block_query.lua), [item queries](https://github.com/OWeinert/BetaMoon/blob/feature/0.11-pre-1.0/examples/01_beg_07_item_query.lua).
