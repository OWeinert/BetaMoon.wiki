# Tile entities

[Lua API](API-Documentation) / Tile entities

<!-- page-contents -->
<details>
<summary>On this page</summary>

- [betamoon.tileEntities:add(definition)](#betamoontileentitiesadddefinition)
- [data fields](#data-fields)
- [onTick](#ontick)
- [onInventoryChanged](#oninventorychanged)
- [Tile context](#tile-context)
- [Data access](#data-access)
- [data:get(name)](#datagetname)
- [data:set(name, value)](#datasetname-value)
- [data:snapshot()](#datasnapshot)
- [Inventory access](#inventory-access)
- [inventory:get(slot)](#inventorygetslot)
- [inventory:set(slot, stack)](#inventorysetslot-stack)
- [inventory:remove(slot, count)](#inventoryremoveslot-count)
- [inventory:canAdd(slot, stack)](#inventorycanaddslot-stack)
- [inventory:add(slot, stack)](#inventoryaddslot-stack)
- [inventory:consumeFuel(slot)](#inventoryconsumefuelslot)
- [ctx.entity:markDirty()](#ctxentitymarkdirty)
- [ctx.world:isPowered()](#ctxworldispowered)
- [ctx.world:notifyNeighbors()](#ctxworldnotifyneighbors)
- [ctx.recipes:getSmeltingResult(stack)](#ctxrecipesgetsmeltingresultstack)
- [ctx.recipes:match(query)](#ctxrecipesmatchquery)
- [ctx.fuels:getBurnTime(stack)](#ctxfuelsgetburntimestack)

</details>

## betamoon.tileEntities:add(definition)

Registers a persistent tile definition and returns a tile handle with `name`. Attach it through a block's `tileEntity` field. Register from `modInit()`; the owning script is retained on hot reload and changes require restart.

| Field | Type | Requirement / default |
| --- | --- | --- |
| `name` | string | Required. Unqualified names receive a namespace derived from the script filename; qualified names are lowercased. |
| `inventory` | table | Optional. Omit for a data/capability-only tile with no slots. |
| `inventory.name` | string | Defaults to qualified tile name; inventory display label. |
| `inventory.slots` | map of names to tables | Optional slot definitions. |
| `inventory.slots.<name>.index` | integer | Optional explicit persistent index, 0 through slot count minus one. Must be unique. |
| `data` | map of names to field definitions | Optional persistent fields. |
| `capabilities` | array of attachments | Optional reusable [capability implementations](API-Capabilities#tile-attachment). |
| `onTick` | table | Optional tile ticking configuration. |
| `onInventoryChanged` | table | Optional notification callback. |

Explicit slot indices preserve saved inventory layout. Missing indices receive free indices in sorted slot-name order. Re-registering an existing qualified name returns its retained definition.

```lua
local tile = betamoon.tileEntities:add {
    name = "example:block/storage",
    inventory = { slots = { input = { index = 0 }, output = { index = 1 } } },
    data = { progress = { type = "integer", default = 0, sync = true } }
}
```

## data fields

| Field | Meaning |
| --- | --- |
| `type` | Required [structured-data type](API-Structured-Data). |
| `default` | Optional type-appropriate initial value. |
| `sync` | Default false. Only integer and boolean fields may synchronize to container GUIs. |

Values are saved per placed tile. Lists, records, vectors, block positions, item stacks, and content keys are supported. GUI-bound fields must use sync=true. Schema changes require restart and a saved-world compatibility review.

## onTick

Required `action = function(ctx) ... end` and `mode`.

| Mode | Behavior / options |
| --- | --- |
| `continuous` or `default` | One update per active tile tick. |
| `scheduled` | Required `schedule.delay` > 0; optional `schedule.repeatEvery` ≥ 0, default 0 (no repeat). |
| `random` | Per-tile tick probability `chance`, default 0.05; range 0–1. |

Tile random mode evaluates its configured chance each tile tick.

```lua
onTick = {
    mode = "continuous",
    action = function(ctx)
        ctx.entity.data:set("progress", ctx.entity.data:get("progress") + 1)
    end
}
```

## onInventoryChanged

Optional `{ action = function(ctx) ... end }`. Notifies inventory changes with a tile context. Avoid recursively modifying inventory from its own notification. Failed tile callbacks are reported and disabled.

## Tile context

| Field | Meaning |
| --- | --- |
| `x`, `y`, `z` | Tile block coordinates. |
| `entity.data` | Persistent data access. |
| `entity.inventory` | Named inventory access below. |
| `entity.capabilities` | Local [capability access](API-Capabilities#local-access). |
| `entity.networks` | Local [logical-network node access](API-Logical-Networks#node-handle). |
| `entity.markDirty` | Save-dirty notification method. |
| `world` | Tile-specific power/neighbor access. |
| `recipes` | Smelting lookup and bound recipe matching. |
| `fuels` | Burn-time lookup. |
| `state` | Scoped block-state access when the attached block has a callback definition. |

Use this context for the current callback. It is not interchangeable with an ordinary block/item action context.

## Data access

### data:get(name)

Returns the saved field value. Used as `ctx.entity.data:get(name)` in tile callbacks, or `ctx.tileEntity.data:get(name)` through scoped block access. Structured values are detached.

```lua
local progress = ctx.entity.data:get("progress")
```

### data:set(name, value)

Validates against the declared field type, updates the value and marks changed data dirty. Unknown fields or incompatible values raise an error. Scoped block access also enforces callback lifetime and mutation permissions.

```lua
ctx.entity.data:set("progress", 0)
```

### data:snapshot()

Returns a detached table of all declared values. Changing the table does not mutate the tile.

```lua
local saved = ctx.entity.data:snapshot()
```

## Inventory access

All methods use declared slot-name strings. Unknown names raise an error. Returned stacks are detached `{ id, count, damage }` descriptions. Inventory, data, recipe, fuel, capability, and network handles expire when the callback returns.

### inventory:get(slot)

Returns the slot's stack snapshot or nil when empty.

```lua
local input = ctx.entity.inventory:get("input")
```

### inventory:set(slot, stack)

Replaces the slot; nil clears it. Accepts a stack input as described in [References and stacks](API-References-and-Stacks). Native inventory limits may clamp assigned counts.

```lua
ctx.entity.inventory:set("input", nil)
```

### inventory:remove(slot, count)

Removes up to count items and returns the removed stack or nil. Count defaults to 1; use a positive integer.

```lua
local taken = ctx.entity.inventory:remove("input", 1)
```

### inventory:canAdd(slot, stack)

Returns whether a non-nil incoming stack can be added. For occupied slots, identity/damage must match and combined count must fit both the inventory limit and item limit. The current empty-slot check does not enforce those limits; supply valid bounded counts.

```lua
local fits = ctx.entity.inventory:canAdd("output", betamoon.stack(265))
```

### inventory:add(slot, stack)

Adds to one slot and returns true, or false if incompatible/full/nil. Empty-slot insertion uses normal slot assignment, which may clamp counts. This is not a multi-slot atomic recipe operation.

```lua
local added = ctx.entity.inventory:add("output", betamoon.stack(265))
```

### inventory:consumeFuel(slot)

Consumes one usable fuel and returns its burn duration in ticks, or 0 if unusable. A container-item fuel leaves its container in the fuel slot.

```lua
local burnTime = ctx.entity.inventory:consumeFuel("input")
```

## ctx.entity:markDirty()

Marks the tile for saving. Data/inventory mutators already mark their own changes.

```lua
ctx.entity:markDirty()
```

## ctx.world:isPowered()

Returns aggregate indirect power at the tile position. This method has no directional argument.

```lua
local powered = ctx.world:isPowered()
```

## ctx.world:notifyNeighbors()

Notifies neighboring blocks of a change at the tile.

```lua
ctx.world:notifyNeighbors()
```

## ctx.recipes:getSmeltingResult(stack)

Returns a detached vanilla smelting output or nil. Looks up by input ID, not custom recipe types.

```lua
local output = ctx.recipes:getSmeltingResult(ctx.entity.inventory:get("input"))
```

## ctx.recipes:match(query)

Matches against this tile's bound inventory. Returns a match object with `canApply` and `apply`, or nil. See [Recipe matching](API-Recipe-Matching).

## ctx.fuels:getBurnTime(stack)

Returns fuel duration in ticks without consuming anything; 0 for nil/non-fuel. Recognizes wood blocks (300), sticks (100), coal (1600), lava buckets (20000), saplings (100), and additional registered ModLoader fuel.

```lua
local ticks = ctx.fuels:getBurnTime(ctx.entity.inventory:get("input"))
```

**Examples:** [Storage declarations](https://github.com/OWeinert/BetaMoon/blob/main/examples/03_adv_03c_basic_storage_block.lua), [custom furnace](https://github.com/OWeinert/BetaMoon/blob/main/examples/03_adv_04_custom_furnace.lua).
