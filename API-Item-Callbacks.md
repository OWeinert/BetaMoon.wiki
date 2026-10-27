# Item callbacks

[Lua API](API-Documentation) / [Items](API-Items) / Callbacks

Each callback is an optional table with `action = function(ctx) ... end`. Use the [item action context](API-Action-Contexts#item-context), except harvest and mining-speed queries, which use the small query context documented below. Overrides expose [ctx:base()](API-Overrides#ctxbase) and require the Java agent on existing Minecraft or mod content.

<!-- page-contents -->
<details>
<summary>On this page</summary>

- [Interaction outcomes](#interaction-outcomes)
- [onUseFirst](#onusefirst)
- [onUseOnBlock](#onuseonblock)
- [onUse](#onuse)
- [onUseOnEntity](#onuseonentity)
- [onHitEntity](#onhitentity)
- [onBlockDestroyed](#onblockdestroyed)
- [onCrafted](#oncrafted)
- [canHarvest](#canharvest)
- [getMiningSpeed](#getminingspeed)
- [onInventoryTick](#oninventorytick)

</details>

## Interaction outcomes

| Return | Effect |
| --- | --- |
| `"pass"` or `nil` | Continue normal handling/fallback. |
| `"handled"` | Complete the interaction successfully. |
| `"deny"` | Refuse the interaction and suppress applicable fallback use. |

Booleans are invalid interaction results. Handler exceptions or invalid results are reported and disable the handler for the current registration.

Prefer the read-only `betamoon.callbackResults.pass`, `.handled`, and `.deny` constants in callback code. The literal strings in the table remain accepted.

## onUseFirst

Runs before the targeted block's normal activation. Receives a block target. Mutable context; return an interaction outcome. A handled result intercepts activation.

```lua
onUseFirst = { action = function(ctx)
    return betamoon.callbackResults.pass
end }
```

## onUseOnBlock

Handles use against a block after earlier first-use/block handling permits item use. `ctx.target.kind` is `"block"`; position and face identify the clicked target. Return an interaction outcome.

```lua
onUseOnBlock = { action = function(ctx)
    return ctx.target.block:rotate("clockwise")
        and betamoon.callbackResults.handled
        or betamoon.callbackResults.pass
end }
```

## onUse

Handles ordinary/fallback right-click use. Target is normally `"miss"`; use `ctx:rayTrace()` to explicitly inspect a block ahead. Return an interaction outcome.

```lua
onUse = { action = function(ctx)
    return betamoon.callbackResults.handled
end }
```

## onUseOnEntity

Handles interaction with an entity. `ctx.target.kind` is `"entity"`, `ctx.target.entity` and `ctx.entity` expose it. Mutable context; return an interaction outcome.

```lua
onUseOnEntity = { action = function(ctx)
    return betamoon.callbackResults.pass
end }
```

## onHitEntity

Notifies a successful hit using this item. Adds target entity access. Mutable context.

```lua
onHitEntity = { action = function(ctx)
    local isPlayer = ctx.entity:isPlayer()
end }
```

## onBlockDestroyed

Notifies destruction of a block using this item. Includes integer `blockId` for the destroyed block. Mutable context.

```lua
onBlockDestroyed = { action = function(ctx)
    betamoon.chat:send("Destroyed %d", ctx.blockId)
end }
```

## onCrafted

Notifies crafting this item. Uses item context with player/stack where available. Mutable context.

```lua
onCrafted = { action = function(ctx)
    betamoon.chat:send("Crafted item %d", ctx.stack.id)
end }
```

## canHarvest

Queries whether the item can harvest a block. Return boolean or `nil` for the material/tool fallback. Context fields are `itemId` and `block = { id, damage }`; no world/player/stack live access is provided.

```lua
canHarvest = { action = function(ctx)
    if ctx.block.id == 49 then return true end
    return nil
end }
```

## getMiningSpeed

Queries mining speed for a block. Same query context as `canHarvest`. Return a finite number 0–100000, or `nil` for normal speed. Invalid results fall back and disable the handler.

```lua
getMiningSpeed = { action = function(ctx)
    if ctx.block.id == 1 then return 8 end
    return nil
end }
```

## onInventoryTick

Runs for stacks in an inventory at the configured interval.

```lua
onInventoryTick = {
    interval = 20, when = "selected",
    action = function(ctx)
        local count = ctx.stack:getCount()
    end
}
```

| Field | Type | Default / meaning |
| --- | --- | --- |
| `action` | function(ctx) | Required callback. |
| `interval` | integer 1–1000000 | 1 tick; filters world tick cadence. |
| `when` | string | `always` or `selected`; default `always`. |

Adds `slot` (native inventory slot index), `selected` (boolean), and `entity` (inventory holder). Player access exists only for a player holder.

**Examples:** [Item interactions](https://github.com/OWeinert/BetaMoon/blob/main/examples/02_int_11_item_interactions.lua), [targeted actions](https://github.com/OWeinert/BetaMoon/blob/main/examples/02_int_13_targeted_item_actions.lua), [tool queries](https://github.com/OWeinert/BetaMoon/blob/main/examples/02_int_15_dynamic_tool_callbacks.lua).

## Native access in callbacks

Live item action contexts optionally expose `ctx.native`. Metadata-only mining queries do not gain live roots or mutation authority.
See [Native Interop API](API-Native-Access) for available roots, calls, copies and owned lifetimes.
