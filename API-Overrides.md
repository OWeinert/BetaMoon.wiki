# Overrides

[Lua API](API-Documentation) / Overrides

<!-- page-contents -->
<details>
<summary>On this page</summary>

- [reference:override(definition)](#referenceoverridedefinition)
- [betamoon.overrides:add(definition)](#betamoonoverridesadddefinition)
- [Block properties](#block-properties)
- [Item properties](#item-properties)
- [Callback overrides](#callback-overrides)
- [ctx:base()](#ctxbase)
- [Override handle](#override-handle)
- [handle:remove()](#handleremove)

</details>

## reference:override(definition)

Applies supported property or callback changes to an existing resource. Returns a handle. Use a direct change table for simple changes, or an envelope with `changes`, `when`, and `priority`.

```lua
local handle = betamoon.blocks:getRequired(3):override {
    changes = { displayName = "Garden Dirt" },
    when = { owner = "minecraft" },
    priority = 10
}
```

| Field | Type | Default / meaning |
| --- | --- | --- |
| `changes` | table | Supported property values; if omitted, the block/item definition itself is treated as the change table. |
| `when` | table | Optional registration-time conditions, not a continuously evaluated predicate. |
| `when.owner` | string | Exact owner required. |
| `when.properties` | table | Expected current inspectable values. A mismatch produces an inactive handle. |
| `priority` | integer | 0; higher-priority layers win, later layers break equal-priority ties. |

For block/item overrides, always use explicit `changes` when including `when` or `priority`; their direct shorthand is only for property changes. Recipe overrides support envelope metadata in their shorthand.

## betamoon.overrides:add(definition)

Applies an override and returns its handle. Requires `target` as a resource/recipe reference; remaining fields follow its override contract.

```lua
local handle = betamoon.overrides:add {
    target = betamoon.blocks:getRequired(3),
    changes = { hardness = 0.8 }
}
```

## Block properties

Supported changes: `displayName` (string), `hardness` and `resistance` (numbers), `texture` (index, texture asset reference/key, or PNG path), `light` and `lightOpacity` (integers). Resistance overrides write the stored native value; do not assume declaration setter scaling applies.

All [BlockCallback entries](API-Block-Callbacks), including `onTick` and `onInputChanged`, and `onDisplayTick` may be overridden. Here `onInputChanged` is a top-level change name; block declarations put it inside `redstone`.

## Item properties

Supported changes: `displayName`, `maxStackSize`, `maxDamage`, `hasSubtypes`, `icon` and `texture`. Icon accepts an integer or `{ x, y }`; texture accepts an index, texture asset reference/key, or PNG path. See [Assets](API-Assets). Food additionally accepts `healing` and `wolfFood`.

Every [item callback](API-Item-Callbacks) can be overridden. These are override capabilities, not the same as declaration field support.

## Callback overrides

Use `{ action = function(ctx) ... end }`. Inventory tick overrides also accept `interval` (1–1000000, default 1) and `when` (`always`/ `selected`, default always).

Tick/display overrides follow the engine's existing cadence. Engine callback interception on existing content requires the Java agent.

### ctx:base()

Calls the original behavior at most once during the override callback. For query and interaction callbacks, returns the original result. Calling twice or after the callback raises an error.

```lua
local handle = betamoon.blocks:getRequired(3):override {
    onClick = { action = function(ctx)
        ctx:base()
        betamoon.chat:send("Clicked dirt")
    end }
}
```

For notification overrides, call base explicitly to preserve the original notification. Query nil results and interaction pass/nil results fall back to original behavior automatically. If base has already run, its cached result is reused by fallback. Failed generic callback overrides are disabled and fall back to original behavior.

## Override handle

| Field | Meaning |
| --- | --- |
| `target` | Target reference. |
| `active` | Whether the layer remains active. This is not a guarantee it wins over higher-priority layers. |
| `reason` | Explanation when a conditional override is inactive, when provided. |
| `remove` | Removal method on active resource handles and recipe handles. |

### handle:remove()

Removes the layer and restores the next effective value. Repeated removal is harmless. Inactive block/item condition handles may not expose this method; check `active` first.

```lua
if handle.active then handle:remove() end
```

Reload cleans up tracked owned overrides automatically. Removing one layer does not remove other scripts' layers. See [bulk overrides](API-Queries#resultsoverridealldefinition) and [recipe overrides](API-Recipes#recipeoverridedefinition).

**Example:** [Conditional and prioritized overrides](https://github.com/OWeinert/BetaMoon/blob/main/examples/02_int_02_overrides.lua).
