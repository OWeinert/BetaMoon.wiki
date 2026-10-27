# Block callbacks

[Lua API](API-Documentation) / [Blocks](API-Blocks) / Callbacks

Each declaration below is an optional table with a required `action = function(ctx) ... end`. The argument is a [block action context](API-Action-Contexts#block-context). Queries cannot mutate gameplay. Handler errors are reported and disable that handler for its current registration; query fallbacks preserve engine behavior, and failed interactions are denied.

Custom blocks dispatch their own callbacks. Callback overrides on existing Minecraft or mod content require the Java agent. Overrides additionally expose [ctx:base()](API-Overrides#ctxbase).

<!-- page-contents -->
<details>
<summary>On this page</summary>

- [onActivate](#onactivate)
- [onClick](#onclick)
- [canPlace](#canplace)
- [onPlaced](#onplaced)
- [onAdded](#onadded)
- [onRemoved](#onremoved)
- [onNeighborChanged](#onneighborchanged)
- [canBreak](#canbreak)
- [onBroken](#onbroken)
- [onExploded](#onexploded)
- [onEntityWalk](#onentitywalk)
- [onEntityCollide](#onentitycollide)
- [getDrops](#getdrops)
- [onTick and onDisplayTick](#ontick-and-ondisplaytick)
- [redstone.onInputChanged](#redstoneoninputchanged)

</details>

## onActivate

Runs when a player activates the block. Mutable context with player and possibly held stack. Return `betamoon.callbackResults.handled` to consume the interaction, `callbackResults.pass`/`nil` to continue, or `callbackResults.deny` to refuse and suppress fallback item use. The equivalent strings remain accepted.

```lua
onActivate = {
    action = function(ctx)
        return betamoon.callbackResults.handled
    end
}
```

## onClick

Runs when a player clicks the block to begin mining. Mutable context with player. Use `canBreak` to control mining permission.

```lua
onClick = {
    action = function(ctx)
        betamoon.chat:send("Clicked block %d", ctx.id)
    end
}
```

## canPlace

Queries whether placement at this location/face is permitted after static placement checks. Return boolean, or `nil` for the default result. Context is read-only; `face` is the clicked face.

```lua
canPlace = {
    action = function(ctx)
        return ctx.y < 100
    end
}
```

## onPlaced

Notifies after placement by a living entity and orientation setup. Mutable context; `entity` identifies the placer and `player` is available for a player placer.

```lua
onPlaced = {
    action = function(ctx)
        betamoon.chat:send("Placed at %d", ctx.y)
    end
}
```

## onAdded

Notifies when the block is added to the world. Mutable context; no player is implied.

```lua
onAdded = {
    action = function(ctx)
        betamoon.chat:send("Added block %d", ctx.id)
    end
}
```

## onRemoved

Notifies removal/replacement. Identity and metadata may describe the old block. State reads can use captured metadata; writes requiring the original block fail after replacement.

```lua
onRemoved = {
    action = function(ctx)
        betamoon.chat:send("Removed block %d", ctx.id)
    end
}
```

## onNeighborChanged

Notifies a neighboring change. Adds integer `neighborId`; mutable context.

```lua
onNeighborChanged = {
    action = function(ctx)
        local powered = ctx.redstone:isPowered()
    end
}
```

## canBreak

Queries whether a player may break the block. Read-only context; return boolean or `nil` for default. This is a mining permission check, not the post-break notification.

```lua
canBreak = {
    action = function(ctx)
        return not ctx.player:isSneaking()
    end
}
```

## onBroken

Notifies player destruction; describes the broken block and its captured metadata. Mutable context, but writes to a replaced block are invalid.

```lua
onBroken = {
    action = function(ctx)
        betamoon.chat:send("Broken block %d", ctx.id)
    end
}
```

## onExploded

Notifies destruction by an explosion. No player is implied. Use `getDrops` for queried drops. A [BetaMoon-created explosion](API-Explosions) adds `ctx.explosion`, a detached request snapshot with `position`, `strength`, resolved option values, and `source` when a live native source exists. Native Minecraft explosions leave this field nil.

```lua
onExploded = {
    action = function(ctx)
        local strength = ctx.explosion and ctx.explosion.strength or 0
        betamoon.chat:send("Exploded block %d at strength %.1f", ctx.id, strength)
    end
}
```

## onEntityWalk

Notifies an entity walking over the block. Adds `entity` access; a player entity also supplies player access. Mutable.

```lua
onEntityWalk = {
    action = function(ctx)
        if ctx.entity:isPlayer() then
                ctx.entity:setVelocity(0, 0.4, 0)
            end
    end
}
```

## onEntityCollide

Notifies an entity intersecting the block. Adds `entity` access. Mutable. Can run repeatedly while collision continues.

```lua
onEntityCollide = {
    action = function(ctx)
        local velocity = ctx.entity:getVelocity()
    end
}
```

## getDrops

Queries replacement drops. Read-only context. Return any [supported block-drop declaration](API-Blocks#drops), `{}`
for no drops, or `nil` for declared/vanilla drops. This includes shorthand entries, `{ table = ... }`, and
`{ pools = ... }`. Do not spawn items from this query.

```lua
getDrops = {
    action = function(ctx)
        return { { item = 4, min = 1, max = 2 } }
    end
}
```

## onTick and onDisplayTick

See [Block ticks](API-Block-Ticks-and-Redstone) for declarations and their distinct world-access methods.

## redstone.onInputChanged

See [Input changes](API-Block-Ticks-and-Redstone#redstoneoninputchanged) for per-face input snapshots.

**Examples:** [Lifecycle callbacks](https://github.com/OWeinert/BetaMoon/blob/main/examples/02_int_10_block_lifecycle.lua), [interactions and queries](https://github.com/OWeinert/BetaMoon/blob/main/examples/02_int_08_block_interactions.lua).

## Native access in callbacks

Action and query contexts optionally expose `ctx.native`. Native calls inherit the callback's mutation/query restrictions; borrowed views expire when it returns.
See [Native Interop API](API-Native-Access) for available roots, calls, copies and owned lifetimes.
