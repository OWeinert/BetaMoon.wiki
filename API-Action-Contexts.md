# Action contexts

[Lua API](API-Documentation) / Action contexts

Live helpers below are valid only during their callback. Queries cannot mutate gameplay. Methods marked mutable raise an error in a read-only context or after expiration. Gameplay tick and tile callbacks share the world actions below while retaining their own context fields: [ticks](API-Block-Ticks-and-Redstone), [events](API-Events), [tiles](API-Tile-Entities).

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
- [ctx.world:notifyNeighbors(x, y, z)](#ctxworldnotifyneighborsx-y-z)
- [ctx.world:playSound(name, volume, pitch)](#ctxworldplaysoundname-volume-pitch)
- [ctx.world:spawnParticle(name)](#ctxworldspawnparticlename)
- [ctx.world:spawnEntity(type, options)](#ctxworldspawnentitytype-options)
- [ctx.world:createExplosion(options)](#ctxworldcreateexplosionoptions)
- [Entity access](#entity-access)
- [entity:isPlayer()](#entityisplayer)
- [entity:isSneaking()](#entityissneaking)
- [entity:heal(amount)](#entityhealamount)
- [entity:damage(amount)](#entitydamageamount)
- [entity:kill(attacker)](#entitykillattacker)
- [entity:dropLoot()](#entitydroploot)
- [entity:dropItem(item)](#entitydropitemitem)
- [entity:getVelocity()](#entitygetvelocity)
- [entity:setVelocity(x, y, z)](#entitysetvelocityx-y-z)
- [entity:getPosition()](#entitygetposition)
- [entity:getType()](#entitygettype)
- [entity.data:get(name) / set(name, value)](#entitydatagetname--setname-value)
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

The world handle is scoped to the current callback's world. These read methods are available in entity AI and other action callbacks:

| Method | Result |
| --- | --- |
| `getTime()` | Total world ticks. |
| `getDayTime()` | Time of day, 0–23999. |
| `isDaytime()` | Current sky daylight state. |
| `getDifficulty()` | Native difficulty setting, 0–3. |
| `getSpawnPoint()` | Detached `{ x, y, z }` world spawn coordinates. |
| `getDimension()` | Native dimension ID. |
| `getWeather()` | `{ raining, thundering, rainStrength, thunderStrength }`. |
| `isLoaded(x, z)` | Whether the chunk containing the integer coordinates is loaded; does not load it. |
| `getBiome(x, z)` | Biome display name at integer coordinates. |
| `getHeight(x, z)` | Terrain height, or `nil` if the chunk is unloaded. |
| `getLight(x, y, z)` | `{ combined, sky, block, brightness }`, or `nil` if unloaded; Y 0–127. |
| `isSolid(x, y, z)` | Whether the loaded block is a normal solid cube; false if unloaded. |
| `canSeeSky(x, y, z)` | Whether the loaded block position sees the sky; false if unloaded. |
| `isRainingAt(x, y, z)` | Whether rain reaches this position in its biome; false if unloaded. |
| `isLiquid(x, y, z)` | Whether the block material is liquid; false if unloaded. |
| `isPowered(x, y, z)` | Whether the position receives indirect redstone power; coordinates default to the callback origin. Explicit unloaded coordinates return false. |
| `getClosestPlayer(radius)` | Closest player within 64 blocks of the callback origin, or `nil`. |
| `getNearbyEntities(radius)` | Up to 256 live entity handles within a true radius of at most 32 around the callback block center. |
| `getInfo()` | Detached current world information. |
| `getBlockView(...)`, `getTile(...)`, `getBiomeData(...)`, `getChunk(...)` | Rich detached [world data views](API-World-Services-and-Data#block-tile-biome-and-chunk-views). |
| `getPlayers(options)` | Bounded nearest-first loaded players. |
| `getSystemData(system)` | Detached [world-service data](API-World-Services-and-Data#ctxworldgetsystemdatasystem). |
| `getCapability(...)` | Operation-only [external capability proxy](API-Capabilities#external-access). |

X/Z coordinates are integers in -30000000–30000000. `getHeight`, `getLight`, and `getBlock` return `nil` for unloaded chunks so AI can check availability without loading terrain. Both nearby queries use spherical distance. The world form measures from the callback block center; an entity handle measures from its exact position and excludes itself.

Gameplay block ticks and tile callbacks expose this same world action interface. Client display ticks expose only safe block reads, particles, and sounds.

### ctx.world:getBlock(x, y, z)

Returns a detached `{ id, damage }` snapshot, or `nil` when the chunk is unloaded. X/Z coordinates are integers in -30000000–30000000 and Y must be 0–127. The lookup does not load terrain.

```lua
local above = ctx.world:getBlock(ctx.x, ctx.y + 1, ctx.z)
if above then
    print("Block ID above this entity: " .. above.id)
end
```

### ctx.world:setBlock(x, y, z, block, damage)

Mutable. Replaces a block and notifies the world. X/Z range -30000000–30000000; Y 0–127. Block is a registered ID or ID-bearing reference, or zero for air. Damage defaults to zero, range 0–15. Returns the engine change boolean.

```lua
local changed = ctx.world:setBlock(ctx.x, ctx.y + 1, ctx.z, 0)
```

### ctx.world:notifyNeighbors(x, y, z)

Mutable. Notifies adjacent blocks about the block at the supplied integer coordinates. Omit all three coordinates to use the callback origin. Explicit unloaded coordinates return false; a performed notification returns true.

```lua
ctx.world:notifyNeighbors()
ctx.world:notifyNeighbors(12, 64, -4)
```

### ctx.world:playSound(name, volume, pitch)

Mutable. Plays a sound at the context origin's block center. Name is required; volume/pitch default to 1. The second argument may instead be `{ x, y, z, volume, pitch }`; every field is optional and omitted coordinates use the origin.

```lua
ctx.world:playSound(betamoon.mc.sounds.random.pop, 0.6, 1.2)
ctx.world:playSound("random.pop", { x = 12.5, y = 65, z = -3.5 })
```

### ctx.world:spawnParticle(name)

Mutable. Spawns a particle at the context origin's block center with zero velocity. An optional table accepts `x`, `y`, `z`, `velocityX`, `velocityY`, and `velocityZ`; every field has the origin/zero default.

```lua
ctx.world:spawnParticle(betamoon.mc.particles.smoke)
ctx.world:spawnParticle("smoke", { y = ctx.y + 1, velocityY = 0.02 })
```

### ctx.world:spawnEntity(type, options)

Mutable. Spawns a [registered entity type](API-Entities#entity-type-lookup) in a loaded chunk. `type` is a type reference or namespaced key. `options.position` requires numeric `x`, `y`, `z`; `options.rotation` may provide numeric `yaw` and `pitch`. Projectile types also accept a live same-world entity handle as `options.owner`. Supplying `owner` for another kind raises an error. Returns live entity access on success, or `nil, reason` when placement fails or `onSpawn` removes the entity. Unknown types and invalid arguments raise errors.

```lua
local entity, reason = ctx.world:spawnEntity("example:entity/lantern", {
    position = { x = 10.5, y = 65, z = 20.5 }
})
```

An AI or entity callback can attribute a projectile to its entity:

```lua
local projectile, reason = ctx.world:spawnEntity("example:entity/bolt", {
    position = ctx.entity:getPosition(),
    rotation = ctx.entity:getRotation(),
    owner = ctx.entity
})
```

The owner is used for impact attribution and `ownerGraceTicks`. Player and BetaMoon-entity owners retain stable
identity through save/load. Other native or modded entities work as owners while the original object remains loaded,
but currently have no stable identity to restore after reload.

### ctx.world:createExplosion(options)

Mutable. Creates a configurable explosion and returns a detached result snapshot. `strength` is required. Block destruction, entity damage, knockback, drops, fire, sound, particles, source attribution, and affected-position output can be selected independently.

```lua
local result = ctx.world:createExplosion {
    position = ctx.entity:getPosition(),
    strength = 2.5,
    source = ctx.entity,
    blocks = "none"
}
```

See [Explosions](API-Explosions) for all options, defaults, results, callback fields, and limits.

## Entity access

The following methods apply to `ctx.player`, `ctx.entity` and `ctx.target.entity` when present.

Handles are live only for the current callback. State queries return detached snapshots where noted; storing a handle for a later tick is invalid. AI routines receive the same methods as other entity callbacks.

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

Mutable. Amount is integer 0–32767. Heals a living entity or a nonliving BetaMoon entity with `health = { max = ... }`. Returns false if the target has no supported health or is dead; true does not report the exact health gained.

```lua
ctx.player:heal(2)
```

### entity:damage(amount)

Mutable. Amount is integer 0–32767; applies attack damage attributed to the context player when available. On a BetaMoon entity this runs its damage callbacks with `cause = "script"`. Returns whether the damage handler accepted the hit; this does not necessarily mean health was lost.

```lua
local accepted = ctx.target.entity:damage(2)
```

### entity:kill(attacker)

Mutable. Enters a BetaMoon entity's death lifecycle immediately. The optional attacker must be a loaded entity in the same world. Returns `false` for native entities, multipart proxies, missing definitions, dead entities, or an entity already in its death lifecycle. Declared death drops and enabled inventory/equipment drops run once before `onDeath`. Healthless props can use this method to distinguish destruction from plain removal.

```lua
ctx.entity:kill(ctx.attacker)
```

### entity:dropLoot()

Mutable. Samples the BetaMoon entity's declared `drops` and drops and clears current inventory or equipment
contents whose capability has `dropOnDeath = true`. Every call runs independently, including repeated calls on
the same entity. A rolled count is a total and is split into legal native stacks for the selected item. It does not
enter the death lifecycle or call `onDeath`. Returns `false` for native entities,
multipart proxies, missing definitions, or when server-side item emission is unavailable.

```lua
ctx.entity:dropLoot()
ctx.entity:remove()
```

### entity:dropItem(item)

Mutable. Drops one validated item stack at the entity. Accepts an item reference, numeric item ID, or
`{ id, count, damage }` stack table. The count defaults to 1 and cannot exceed the item's stack limit. Returns
whether the item was emitted on the server.

```lua
ctx.entity:dropItem({ id = 331, count = 3 })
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

### entity:getPosition()

Returns a detached numeric `{ x, y, z }` position snapshot.

### entity:getType()

Available for BetaMoon typed entities. Returns the current type reference.

### Additional entity queries

| Method | Result |
| --- | --- |
| `isAlive()` | Whether the entity remains alive. |
| `getNativeType()` | Registered native save type, or `nil`. |
| `getName()` | Player name, BetaMoon display name, or native type. |
| `getIdentity()` | Stable saved ID on BetaMoon typed entities. |
| `getAge()` | Ticks since this instance began updating. |
| `getRotation()` | Detached `{ yaw, pitch }` in degrees. |
| `getEnvironment()` | Detached `{ onGround, inWater, burning, collidedHorizontally, collidedVertically }`. |
| `getHealth()` | Current integer health for living entities and nonliving BetaMoon entities with `health`; otherwise `nil`. |
| `getMaxHealth()` | Declared maximum for BetaMoon living entities and nonliving BetaMoon entities with `health`; otherwise `nil`. |
| `getTarget()` | Current target of a creature, otherwise `nil`. |
| `getOwner()` | Launch owner on a BetaMoon projectile, or loaded saved owner for an ownership-capable entity. |
| `getOwnerIdentity()` | Saved `player:<name>` or `entity:<identity>` projectile/relationship owner token, or `nil`. |
| `getTeam()` | Current namespaced team key, or `nil`. |
| `isAlliedWith(other)` | Whether ownership or team relationships mark another entity as allied. |
| `getInventorySize()` | Container slot count on a capable entity, or `nil`; slot methods use one-based indices. |
| `getInventoryStack(slot)` | Detached `{ id, count, damage }`, or `nil`. |
| `getEquipmentStack(slot)` | Detached logical equipment stack, or `nil`. |
| `getPassenger()` | Current native passenger, or `nil`. |
| `getVehicle()` | Current native vehicle, or `nil`. |
| `getBehaviorState()` | Saved named behavior state, or `nil`. |
| `getTimer(name)` | Remaining simulation ticks for a named timer, or `nil`. |
| `getPickupStack()` | Detached `{ id, count, damage }` on a BetaMoon pickup, or `nil` if empty. |
| `getPartName()` | Name on a multipart shape handle. |
| `getPartRole()` | `"hit"` or `"interaction"` on a multipart shape handle. |
| `getParent()` | Parent handle on a multipart shape. |
| `getNearbyEntities(radius)` | Up to 256 live handles within a true radius at most 32 around this entity. |
| `canSee(target)` | Living entity's block line-of-sight to another live handle. |
| `getDistanceTo(target)` | Distance in blocks, or `nil` if the target is unavailable. |

### Additional entity actions

| Method | Effect |
| --- | --- |
| `attack(target, damage)` | Attribute integer damage to this entity; BetaMoon targets receive `cause = "script"`. Returns whether the target accepted the hit. |
| `setFacing(yaw, pitch)` | Set finite facing angles in degrees. |
| `facePosition(x, y, z, maxYaw, maxPitch)` | Turn toward world coordinates, with optional per-call angular limits (0–180 degrees); returns false when already at that point. |
| `setPosition(x, y, z)` | Move an entity to a loaded position; returns false for unloaded or out-of-bounds destinations and multipart hitbox proxies. |
| `faceToward(target, maxYaw, maxPitch)` | Turn a living entity toward a target by at most the supplied degrees (defaults 30 and 30); returns false if unavailable. |
| `setMovement(forward, strafe, jump)` | Supply movement inputs in -1–1 and a boolean jump for whole-manual AI or a composed manual movement stage; otherwise returns false. |
| `navigateTo(x, y, z, range)` | Request a ground path for a path-following creature; returns whether one was found. Integer Y 0–127, range at most 32 (default 16). Composed AI tracks the route's status. |
| `getNavigationStatus()` | Current composed ground route status: `idle`, `moving`, `reached`, `blocked`, `unavailable`, or `cancelled`; otherwise `nil`. |
| `getNavigationWaypoint()` | Detached `{ x, y, z }` for the current composed ground waypoint, or `nil`. |
| `cancelNavigation()` | Stop a composed ground route; returns false when composed AI is unavailable. |
| `getPathTo(x, y, z, range)` | Get detached native path waypoints, or `nil` if no path or required chunks are unloaded. Integer Y 0–127, range at most 32 (default 16). Manual AI may follow or replace this route. |
| `setTarget(target)` | Set a creature's target; pass `nil` to clear target and path. Returns false if unavailable. |
| `setOwner(owner)` | Save a player or BetaMoon entity owner; pass `nil` to clear. |
| `setTeam(team)` | Set a namespaced per-instance team override; pass `nil` to restore the default. |
| `setInventoryStack(slot, stack)` | Set a one-based container slot; `nil` clears it. Returns false without the capability. |
| `removeInventoryStack(slot, count)` | Remove up to 64 items and return a detached stack, or `nil`. |
| `openInventory(player)` | Open the capable entity's native container for a nearby player. |
| `setEquipmentStack(slot, stack)` | Set or clear an enabled logical hand/head/chest/legs/feet slot. |
| `addPassenger(passenger)` | Mount one allowed passenger on a single-seat capable entity. |
| `removePassenger()` | Dismount the current passenger from a capable entity. |
| `dismount()` | Dismount this entity from its current vehicle. |
| `setBehaviorState(state)` | Change saved state, running exit then enter callbacks. |
| `startTimer(name, ticks, repeatTicks)` | Start or replace a saved simulation-time timer. |
| `cancelTimer(name)` | Cancel an active named timer. |
| `collect(player)` | On a BetaMoon pickup, try native inventory collection and return whether items transferred. |
| `setPartOffset(name, x, y, z)` | Move a multipart damage shape center, components -16–16 blocks; returns false if absent. |
| `setInteractionOffset(name, x, y, z)` | Move a multipart interaction shape center, components -16–16 blocks; returns false if absent. |
| `setSensorOffset(name, x, y, z)` | Move a named sensor center on a BetaMoon entity, components -16–16 blocks; returns false if absent. |
| `playAnimation(clip, options)` | Select a clip for this BetaMoon instance; returns false without an appearance animation asset. Options: `speed`, `startTime`, and `restart`. |
| `stopAnimation()` | Clear this instance's animation selection and return whether one was active. |
| `getAnimation()` | Get a detached `{ clip, speed, time }` snapshot of the transient selection, or `nil`. |
| `setVisible(visible)` | Override this BetaMoon instance's visibility. |
| `setVisualOffset(x, y, z)` | Set a local visual-only offset, components -16–16 blocks. |
| `setVisualRotation(yaw, pitch, roll)` | Add visual-only rotation in degrees after entity facing. |
| `setVisualScale(x, y, z)` | Set visual-only scale, components 0–64. |
| `resetVisuals()` | Restore declared visibility and the identity visual transform. |
| `playSound(event, options)` | Emit a registered sound event at this entity; works for BetaMoon and native entities. Options: `volume`, `pitch`, and `range`. |
| `remove()` | Remove this entity without death callbacks or death drops. |

`getPosition()`, `getVelocity()`, and `setVelocity(x, y, z)` provide position and motion access for every entity kind. Each velocity component must be within -16-16 blocks per tick. `setFacing` controls yaw and pitch for props as well as living entities. [Entity capabilities](API-Entities#inventories-and-logical-equipment) documents inventory, ownership, riding, states, and timers. [Entity presentation](API-Entities#presentation-animation-and-sounds) documents animation, render controls, and sound behavior. [Living AI](API-Entities#living-entities-and-ai) explains how predefined and Lua-controlled behavior use movement methods.

### entity.data:get(name) / set(name, value)

Available for BetaMoon typed entities with [declared persistent fields](API-Entities#persistent-data-and-general-callbacks). `get` returns a field's current value. `set` is mutable and validates the field type. Both require an active callback.

### entity.memory:get(name) / set(name, value)

Available for BetaMoon typed entities. Holds unsaved, per-instance AI state. Values are copied on read and write; `nil` clears a field. See [entity memory](API-Entities#persistent-data-and-general-callbacks) for limits and supported values.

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
