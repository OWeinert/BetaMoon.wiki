# Action contexts

[Lua API](API-Documentation) / Action contexts

Live helpers below are valid only during their callback. Queries cannot mutate gameplay. Methods marked mutable raise an error in a read-only context or after expiration. Tick, event and tile callbacks have separate interfaces: [ticks](API-Block-Ticks-and-Redstone), [events](API-Events), [tiles](API-Tile-Entities).

<!-- page-contents -->
<details>
<summary>On this page</summary>

- [Block context](#block-context)
- [Item context](#item-context)
- [ctx:rayTrace(options)](#ctxraytraceoptions)
- [ctx:schedule(delay)](#ctxscheduledelay)
- [ctx:random()](#ctxrandom)
- [State access](#state-access)
- [ctx.state:get(name)](#ctxstategetname)
- [ctx.state:set(name, value)](#ctxstatesetname-value)
- [Block target access](#block-target-access)
- [ctx.target.block:rotate(direction)](#ctxtargetblockrotatedirection)
- [Redstone access](#redstone-access)
- [ctx.redstone:isPowered(side)](#ctxredstoneispoweredside)
- [ctx.redstone:notifyNeighbors()](#ctxredstonenotifyneighbors)
- [World action access](#world-action-access)
- [ctx.world:getBlock(x, y, z)](#ctxworldgetblockx-y-z)
- [ctx.world:setBlock(x, y, z, block, damage)](#ctxworldsetblockx-y-z-block-damage)
- [ctx.world:playSound(name, volume, pitch)](#ctxworldplaysoundname-volume-pitch)
- [ctx.world:spawnParticle(name)](#ctxworldspawnparticlename)
- [Entity access](#entity-access)
- [entity:isPlayer()](#entityisplayer)
- [entity:isSneaking()](#entityissneaking)
- [entity:heal(amount)](#entityhealamount)
- [entity:damage(amount)](#entitydamageamount)
- [entity:getVelocity()](#entitygetvelocity)
- [entity:setVelocity(x, y, z)](#entitysetvelocityx-y-z)
- [Stack access](#stack-access)
- [stack:getCount()](#stackgetcount)
- [stack:getDamage()](#stackgetdamage)
- [stack:consume(count)](#stackconsumecount)
- [stack:damage(amount)](#stackdamageamount)

</details>

## Block context

| Field | Meaning |
| --- | --- |
| `x`, `y`, `z` | Integer block coordinates. |
| `position` | Coordinate snapshot with x/y/z. |
| `id`, `damage` | Block ID and initial metadata snapshot. |
| `face` | Physical face string when the operation supplies one; otherwise nil. |
| `target` | `{ kind = "block", block = blockAccess }`. |
| `state` | State access for this block. |
| `redstone` | Input inspection and neighbor notification. |
| `world` | World action access. |
| `player` | Entity access when a player is supplied; otherwise nil. |
| `stack` | Held stack access when supplied; otherwise nil. |
| `tileEntity.data` | Scoped [tile data access](API-Tile-Entities#data-access) when the block has a Lua tile. |

Callback-specific fields are documented with [each callback](API-Block-Callbacks).

## Item context

| Field | Meaning |
| --- | --- |
| `world` | World action access, with effect origin at the supplied interaction position. |
| `stack` | Live item stack access. |
| `player` | Entity access when a player exists. |
| `target.kind` | `block`, `entity`, or `miss`. |
| `target.block` | Block access for a block target. |
| `target.entity` | Entity access for an entity target. |
| `position`, `face` | Present for a direct block target. |

Query-only tool callbacks use their smaller [query context](API-Item-Callbacks#canharvest).

## ctx:rayTrace(options)

Item-context method. Required options table accepts `distance` (number greater than 0 and at most 64; default 5) and `liquids` (boolean, default false).

Returns `{ kind = "miss" }` or `{ kind = "block", block, position, face }`. Traces blocks from the player's view; requires a player. Returned live block methods share the callback lifetime.

```lua
local hit = ctx:rayTrace { distance = 6, liquids = false }
```

## ctx:schedule(delay)

Block-context method. Schedules a block gameplay tick after a positive delay (1–1000000). Requires mutable context and an appropriate registered block tick handler.

```lua
ctx:schedule(20)
```

## ctx:random()

Block-context method. Returns a random number in [0, 1). Requires an active context.

```lua
local roll = ctx:random()
```

## State access

### ctx.state:get(name)

Returns the declared boolean/enum value. Unknown fields or missing schemas raise an error. Reads current metadata when the same block remains, otherwise uses captured metadata.

```lua
local active = ctx.state:get("active")
```

### ctx.state:set(name, value)

Mutable. Writes a declared value to metadata and notifies the world when changed. Requires the original block to remain at the position. Invalid values/fields raise an error.

```lua
ctx.state:set("active", true)
```

## Block target access

`ctx.target.block.id` is the block ID; `ctx.target.block.state` exposes the state methods above.

### ctx.target.block:rotate(direction)

Mutable. Direction is `clockwise` or `counterclockwise`. Rotates a compatible facing state through north/east/south/west. Returns true on rotation, false if no supported facing state; invalid direction raises an error when facing exists.

```lua
local rotated = ctx.target.block:rotate("clockwise")
```

## Redstone access

### ctx.redstone:isPowered(side)

Returns whether input power is present. Optional face string restricts inspection to one neighbor; omitted checks aggregate indirect power. Relative faces require horizontal orientation.

```lua
local powered = ctx.redstone:isPowered("north")
```

### ctx.redstone:notifyNeighbors()

Mutable. Notifies adjacent blocks of a change at this block. Requires the original block at the position.

```lua
ctx.redstone:notifyNeighbors()
```

## World action access

### ctx.world:getBlock(x, y, z)

Returns a detached `{ id, damage }` snapshot. Coordinates are integers in -30000000–30000000.

```lua
local above = ctx.world:getBlock(ctx.x, ctx.y + 1, ctx.z)
```

### ctx.world:setBlock(x, y, z, block, damage)

Mutable. Replaces a block and notifies the world. X/Z range -30000000–30000000; Y 0–127. Block is a registered ID or ID-bearing reference, or zero for air. Damage defaults to zero, range 0–15. Returns the engine change boolean.

```lua
local changed = ctx.world:setBlock(ctx.x, ctx.y + 1, ctx.z, 0)
```

### ctx.world:playSound(name, volume, pitch)

Mutable. Plays a sound at the context origin's block center. Name is required; volume/pitch default to 1. Tick callbacks use a different [table signature](API-Block-Ticks-and-Redstone#ctxworldplaysoundname-options).

```lua
ctx.world:playSound(betamoon.mc.sounds.random.pop, 0.6, 1.2)
```

### ctx.world:spawnParticle(name)

Mutable. Spawns a particle at the context origin's block center with zero velocity.

```lua
ctx.world:spawnParticle(betamoon.mc.particles.smoke)
```

## Entity access

The following methods apply to `ctx.player`, `ctx.entity` and `ctx.target.entity` when present.

### entity:isPlayer()

Returns whether the entity is a player.

```lua
local player = ctx.entity:isPlayer()
```

### entity:isSneaking()

Returns whether the entity is sneaking.

```lua
local sneaking = ctx.player:isSneaking()
```

### entity:heal(amount)

Mutable. Amount is integer 0–32767. Returns false for a non-living entity, otherwise calls healing and returns true. True does not report the exact health gained.

```lua
ctx.player:heal(2)
```

### entity:damage(amount)

Mutable. Amount is integer 0–32767; applies attack damage attributed to the context player when available. Returns the engine's accepted-damage boolean.

```lua
local accepted = ctx.target.entity:damage(2)
```

### entity:getVelocity()

Returns a detached numeric `{ x, y, z }` velocity snapshot.

```lua
local velocity = ctx.entity:getVelocity()
```

### entity:setVelocity(x, y, z)

Mutable. Replaces all three motion components with finite numbers.

```lua
local velocity = ctx.entity:getVelocity()
ctx.entity:setVelocity(velocity.x, 0.8, velocity.z)
```

## Stack access

`stack.id` identifies the item. These methods operate on the live stack.

### stack:getCount()

Returns current integer stack size.

```lua
local count = ctx.stack:getCount()
```

### stack:getDamage()

Returns current integer damage/metadata.

```lua
local damage = ctx.stack:getDamage()
```

### stack:consume(count)

Mutable. Count is integer 1–32767. Returns false without change if insufficient; otherwise subtracts count and returns true.

```lua
local consumed = ctx.stack:consume(1)
```

### stack:damage(amount)

Mutable; requires a player. Amount is integer 0–32767. Applies normal durability damage, including break behavior.

```lua
ctx.stack:damage(1)
```
