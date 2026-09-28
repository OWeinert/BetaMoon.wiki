# Entities

[Lua API](API-Documentation) / Entities

`betamoon.entities:add(definition)` declares a custom entity type during `modInit()` or `modReload()` and returns a type reference. `kind` chooses `"prop"` (default), `"projectile"`, `"living"`, or `"pickup"`. These types work in local singleplayer worlds and are not synchronized in multiplayer. Entity instances and declared data are saved with the world.

## Declare an entity

All kinds require a lowercase namespaced `key`. `displayName` is optional. Props, projectiles, and living entities require an [appearance](API-Model-Appearances) with a model and its material textures. A pickup may omit `appearance` to use its item's native dropped-item rendering, or provide one for a custom model. `width` and `height` set the native movement and collision body in blocks (greater than zero, at most 16). Defaults are 0.6 × 1 for props and living entities, and 0.25 × 0.25 for projectiles and pickups. Set `body = { targetable = false }` to keep this body out of ray and projectile targeting while retaining it for movement and collision. Targeting defaults to true except on pickups.

```lua
local lantern = betamoon.entities:add {
    key = "example:entity/lantern",
    appearance = {
        model = "example:entity/lantern",
        texture = "example:entity/lantern"
    },
    onInteract = function(ctx)
        return betamoon.callbackResults.handled
    end
}
```

Register referenced assets before the entity. Its model, textures, and animation use the same [texture-pack override paths](Asset-Texture-Packs) as block and item appearances. The appearance accepts clips and `onPose` for visual animation. See [First Entity](https://github.com/OWeinert/BetaMoon/blob/main/examples/02_int_23_first_entity.lua) for a runnable prop.

## Field definitions

### Motion and direct control

Every kind accepts `physics.mode = "static"` or `"dynamic"`. Props default to static; projectiles, living entities, and pickups default to dynamic. Static mode stops automatic movement while preserving that kind's health, lifetime, pickup, and callback behavior. For example, a stationary living creature can have health and interactions while Lua changes its position and facing. Static pickups remain collectible.

Dynamic props use collision-aware movement, gravity, drag, and optional bouncing. Prop-only `gravity` defaults to 0.04, `drag` to 0.98, `groundFriction` to 0.6, and `bounce` to 0; each accepts 0–1. Prop-only `pushable` defaults to false. Other kinds retain their native or declared movement rules in dynamic mode.

```lua
physics = { mode = "dynamic", gravity = 0.04, bounce = 0.3, pushable = true }
```

Every kind exposes `getPosition`, `setPosition`, `getRotation`, `setFacing`, `getVelocity`, and `setVelocity` through its [entity handle](API-Action-Contexts#entity-access). A static entity can still be moved and rotated by Lua; dynamic mode adds automatic motion between callbacks.

### Lifecycle control

`lifecycle = "native"` (default) retains the kind's normal tick behavior. Set `lifecycle = "manual"` and provide `onTick` to take over ticking entirely. Manual lifecycle skips native movement, native living AI and environmental updates, projectile flight and expiry, and pickup movement, expiry, and automatic collection. Declared AI routines run before `onTick`; other callbacks and external interactions still run. Lua can move, rotate, damage, heal, or remove the entity through its handle. `physics.mode` affects native ticking; Manual lifecycle controls movement directly with `setPosition` or by switching back to native lifecycle in a later declaration reload. A manually controlled pickup can call `entity:collect(player)` when its own collection condition is met.

```lua
local turret = betamoon.entities:add {
    key = "example:entity/turret",
    kind = "living",
    lifecycle = "manual",
    appearance = { model = "example:entity/turret", texture = "example:entity/turret" },
    onTick = function(ctx)
        local player = ctx.world:getClosestPlayer(12)
        if player then
            ctx.entity:faceToward(player, 8, 8)
        end
    end
}
```

### Natural spawning

A living entity can add `spawning` to participate in the normal hostile or passive world spawn pass. BetaMoon checks only already-loaded chunks near players and never loads terrain for a spawn attempt.

```lua
spawning = {
    category = "passive",
    weight = 10,
    group = { min = 2, max = 4 },
    cap = 24,
    light = { min = 9, max = 15 },
    height = { min = 50, max = 100 },
    dimensions = { 0 },
    biomes = { "Forest", "mymod:biome/moon_grove", "#mymod:forest" },
    substrates = { grassBlock },
    despawn = "persistent"
}
```

| Field | Default | Meaning |
| --- | --- | --- |
| `category` | `"passive"` | `"hostile"` or `"passive"`; the corresponding vanilla spawn pass must be enabled. |
| `weight` | 10 | Relative selection weight among matching custom types, 1-10000. |
| `group` | `{ min = 1, max = 1 }` | Attempted group size; both values are 1-16. |
| `cap` | 32 | Maximum loaded instances of this type in the world, 1-1024. |
| `light` | 0-15 | Accepted combined light range. |
| `height` | 1-126 | Accepted block Y range. |
| `dimensions` | Any | Up to 64 dimension IDs in -128-127. |
| `biomes` | Any | Up to 64 biome display names, keyed biome IDs, or `#tag` selectors; matching is case-insensitive. |
| `substrates` | Any solid block | Up to 64 registered block references or IDs directly beneath the entity. |
| `despawn` | `living.despawn` | `"native"` uses vanilla distance despawning; `"persistent"` prevents it. |

The position also needs solid support, clear body space, and no water or lava in the spawn block. Key and tag
selectors resolve against [keyed biome definitions](API-World-Generation#keyed-biomes) through the existing natural
spawn pass. The per-type cap counts loaded parent entities, including instances created explicitly. `onSpawn`
receives `reason = "natural"` for a natural spawn and `"script"` for `spawnEntity` or an item-launched custom
projectile. Native despawning requires `lifecycle = "native"`.

### Persistent data and general callbacks

The optional `data` table declares up to 64 fields by lowercase identifier of at most 64 characters. Primitive types are `boolean`, `integer`, `number`, and `string`; their defaults are `false`, `0`, `0`, and `""`. Strings are limited to 1,024 characters. `vector` stores a finite `{x, y, z}` value and defaults to zero. All fields are saved. `save = true` may be explicit.

`list` requires an `element` field definition. `maxLength` defaults to 64 and accepts 1-256. `record` requires a `fields` table with at most 64 nested definitions. Lists and records may nest up to four levels. A field schema may allow at most 4,096 stored values and one entity declaration at most 16,384, based on declared list bounds. Values returned by `get` are detached; edit them and call `set` to save the changes.

```lua
data = {
    patrol = {
        type = "list",
        maxLength = 8,
        element = { type = "vector" }
    },
    status = {
        type = "record",
        fields = {
            mode = { type = "string", default = "idle" },
            attempts = { type = "integer" }
        }
    }
}
```

`item_stack` stores an item, count, and damage and defaults to `nil` when omitted. Its declaration may provide a registered stack as `default`. Set it with an item reference, ID, or stack table; `nil` clears it. Its returned table has `id`, `count`, `damage`, and `available`. A temporarily missing item ID remains saved and inspectable with `available = false`.

`entity_reference` stores a stable reference to a player or BetaMoon entity. Set it from a live entity handle or clear it with `nil`. `get` returns `kind`, `identity`, and `token`, plus `isLoaded()` and `resolve()`. `resolve()` returns a scoped entity handle only while the target is loaded, so cross-chunk references retain identity without loading terrain. Native or modded entities without a BetaMoon saved identity cannot be stored by this field.

Use `ctx.entity.data:get(name)` and `:set(name, value)` within callbacks. The methods validate types and expire after the callback. If a definition is temporarily missing, saved instances stay dormant with their complete data and reactivate when a compatible definition returns. Unknown top-level saved fields remain intact for later recovery. Changing a field type, a nested incompatible type, or reducing a list bound on reload is rejected atomically. See [Entity Data](https://github.com/OWeinert/BetaMoon/blob/main/examples/03_adv_12_entity_data.lua).

`ctx.entity.memory:get(name)` and `:set(name, value)` hold transient values for one entity instance, such as a chosen route or a short-lived AI state. Memory is never saved. Names are lowercase identifiers of at most 64 characters; up to 64 fields are allowed. Values may be booleans, finite numbers, strings up to 1,024 characters, or tables up to four levels deep and 256 total entries. Tables are copied on read and write, so editing a returned table requires another `set` call. Passing `nil` clears a field. Callback handles, functions, and userdata cannot be stored.

`onInteract(ctx)` receives `entity`, `player` when available, and `world` when available. Return `betamoon.callbackResults.handled` to consume the interaction, `.deny` to suppress it, or `.pass`/`nil` for normal item fallback. The equivalent strings remain accepted. `onTick(ctx)` runs gameplay logic every `tickInterval` ticks (default 1, range 1–1200); it receives `entity`, `world`, and `age`. Errors disable the failing callback and are reported. [Action contexts](API-Action-Contexts#entity-access) list live queries and actions.

`onSpawn(ctx)` runs once after a new instance joins the world; `onActivate(ctx)` follows with `reason = "spawn"`. A saved instance calls `onLoad(ctx)` once when a compatible definition is available, followed by `onActivate(ctx)` with `reason = "chunk_load"` or `"definition_restored"`. An active instance calls `onDeactivate(ctx)` when its chunk unloads (`"chunk_unload"`), simulation pauses because nearby chunks are unavailable (`"simulation_paused"`), or it is removed. Simulation resumption calls `onActivate(ctx)` with `"simulation_resumed"`. These activation callbacks run once per transition, independently of `onTick` and `lifecycle` mode. A missing definition cannot run its old callback; the instance keeps its saved data until the definition returns.

`onDeath(ctx)` runs once after fatal damage or `entity:kill()`. It includes `attacker` when known. `onRemove(ctx)` runs once when the entity is marked dead, after `onDeactivate` if active. Its `reason` can be `"explicit"`, `"death"`, `"impact"`, `"expired"`, `"collected"`, `"destroyed"`, `"despawned"`, `"void"`, `"invalid_motion"`, `"unloaded_chunk"`, or `"removed"`. All lifecycle callbacks receive `entity`, `world`, and `age`; activation, deactivation, and removal callbacks also receive `reason`. Full pickup collection calls `onPickup` before removal callbacks. Chunk unload alone does not call `onRemove`.

#### Health and damage

Living entities use `living.maxHealth`. Props, projectiles, and pickups can opt into destructible health with `health = { max = 12 }`, where `max` is an integer from 1 to 32767. Their current health is saved and cannot exceed the declared maximum after a reload. Without this field, these kinds retain their normal native hit behavior. They can still call `entity:kill()` from a hit or interaction callback to enter the death lifecycle. `entity:getHealth()`, `:getMaxHealth()`, and `:heal(amount)` work with either kind of health.

`onBeforeDamage(ctx)` receives `entity`, `world`, `amount`, optional `health`, `attacker`, and `directSource`, plus a best-known `cause`. Return `nil` to keep the amount, `0` to cancel, or an integer from 1 to 32767 to replace it. It runs before native armor, knockback, death, and drops. `onAfterDamage(ctx)` runs after damage handling and receives `requestedAmount`, the submitted `amount`, `accepted`, and, when health is available, `healthBefore`, `healthAfter`, and `healthLost`. The two callbacks fail independently: an error in `onBeforeDamage` cancels that hit and disables that callback; an error in `onAfterDamage` disables only that callback.

`cause` is `"explosion"` for [BetaMoon-created explosions](API-Explosions), `"projectile"` for BetaMoon projectile hits, `"script"` for handle-based attacks, and otherwise `"entity"` or `"environment"` based on whether a native attacker is known. Explosion damage also supplies `ctx.explosion`, a detached request snapshot. `attacker` is the entity credited with damage when known; `directSource` is the immediate source when known. For a BetaMoon projectile, the owner is the attacker and the projectile is the direct source. `accepted` can be true even when armor or native invulnerability prevents health loss; inspect `healthLost` when that distinction matters. Vanilla does not supply a precise cause for every hit.

```lua
health = { max = 12 },
onBeforeDamage = function(ctx)
    if ctx.cause == "projectile" then
        return 0 -- Ignore BetaMoon projectile hits.
    end
    return nil
end,
onDeath = function(ctx)
    -- Award loot or trigger another scripted effect.
end
```

For fatal hits, `onDeath` runs before `onAfterDamage`; `onDeactivate` and `onRemove` follow when the entity is marked dead. A living entity with native lifecycle can remain briefly as a death corpse before removal. With manual lifecycle, Lua must call `entity:remove()` to finish removal after death; `onTick` continues so it can do so, while AI routines stop. Calling `kill()` inside `onBeforeDamage` completes the death transition and stops the remaining damage pipeline, including `onAfterDamage`. An entity with zero health cannot be healed or revived. Repeated fatal calls do not replay death callbacks or death drops. Damage callbacks cannot start another damage call on the same entity while handling a hit.

#### Loot and item drops

`drops` is a list of item choices sampled when an entity enters its death lifecycle or Lua calls `entity:dropLoot()`. Each entry requires `item` as an item reference or registered item/block stack ID. `min` and `max` describe the total item count, default to 1, and accept 0–64. BetaMoon splits that total into legal native stacks, so a result of three nonstackable tools creates three dropped stacks of one. `chance` defaults to 1 and accepts 0–1, and `damage` defaults to 0. Explicit `remove()` calls, projectile expiry, pickup collection, and despawning do not produce loot by themselves.

```lua
drops = {
    { item = 5035, min = 1, max = 1 },
    { item = betamoon.items:getRequired(331), min = 0, max = 2, chance = 0.4 }
},
onBeforeDamage = function(ctx)
    if ctx.attacker and ctx.attacker:isPlayer() then
        ctx.entity:kill(ctx.attacker)
    end
    return 0
end
```

Saved inventory and logical equipment use their own `dropOnDeath = true` options. Those contents and declared `drops` are emitted before `onDeath`. The death lifecycle runs this logic once. Each explicit `dropLoot()` call runs it again, resampling declared drops and dropping and clearing any eligible contents currently present. This permits removal with loot without reporting a death:

```lua
ctx.entity:dropLoot()
ctx.entity:remove()
```

Use `entity:dropItem(item)` to emit one specific stack without consulting the declaration. It accepts an item reference, numeric item ID, or `{ id, count, damage }` table. These methods create native dropped-item entities; no separate pickup entity type is required.

### Inventories and logical equipment

Props and living entities can declare a saved native container. `size` is required and must be 9-54 slots in rows of nine. `title` defaults to `displayName`; `openOnInteract` defaults to true. When interaction returns `"pass"` or `nil`, an enabled container opens for the player. Returning `"handled"` or `"deny"` suppresses that automatic opening.

```lua
inventory = {
    size = 27,
    title = "Supply Drone",
    openOnInteract = true,
    dropOnDeath = true
}
```

Inventory slots are one-based. `getInventoryStack(slot)` returns a detached `{ id, count, damage }` or `nil`. `setInventoryStack(slot, stack)` accepts an item reference, item ID, or stack table and accepts `nil` to clear. `removeInventoryStack(slot, count)` returns the removed detached stack. `getInventorySize()` returns the declared size. `openInventory(player)` explicitly opens the container for a player in the same world and within 8 blocks. Capability methods return `nil` or `false` when unavailable. Changing an existing type's inventory size on reload is rejected so saved slots cannot be silently reassigned.

`equipment` supplies saved logical slots: `"hand"`, `"head"`, `"chest"`, `"legs"`, and `"feet"`. Omit `slots` to enable all five. Use `getEquipmentStack(slot)` and `setEquipmentStack(slot, stack)`; passing `nil` clears a slot. These stacks do not automatically render, add armor, or change attacks. Scripts can inspect them from gameplay callbacks and decide their effects. Changing the enabled slot set on reload is rejected.

Both capabilities accept `dropOnDeath = true`. Configured contents are dropped and cleared before `onDeath` or by an explicit `dropLoot()` call; other content remains saved. Repeated `dropLoot()` calls can drop contents added since the previous call.

### Ownership and teams

Props and living entities can declare `relations = { ownership = true }`, a default namespaced `team`, or both. Owners and per-instance team overrides are saved.

| Method | Result |
| --- | --- |
| `getOwner()` | Loaded owner handle, or `nil`. On projectiles this remains the launch owner. |
| `getOwnerIdentity()` | Stable `player:<name>` or `entity:<identity>` token, even when the owner is unloaded. |
| `setOwner(owner)` | Save a player or BetaMoon entity owner; pass `nil` to clear. |
| `getTeam()` | Current namespaced team key, or `nil`. |
| `setTeam(team)` | Set an instance override; pass `nil` to restore the declaration default. |
| `isAlliedWith(other)` | True for self, the direct owner, matching non-empty teams, or two entities with the same owner. |

Persistent `relations.ownership` accepts players and BetaMoon entities. Native and modded non-player entities cannot be stored as persistent relationship owners. A BetaMoon entity owner resolves only while that instance is loaded; use `getOwnerIdentity()` when the stable relationship matters across chunks. Projectile launch attribution can separately use any loaded entity for that projectile's lifetime, as described below.

### Mounts and passengers

`mount` enables a native single seat on a prop or living entity. `passengerOffset` defaults to 75 percent of entity height and accepts -16-16 blocks. `allowPlayers` defaults to true and `allowEntities` to false; at least one must be enabled.

`addPassenger(passenger)` mounts one allowed, live passenger when both entities are in the same world and neither is already involved in an incompatible riding relationship. Cycles are rejected. `removePassenger()` clears the seat. Every entity handle can inspect `getPassenger()` and `getVehicle()` and call `dismount()`.

Riding supports one passenger and is transient across save/load.

### States and simulation-time timers

Any entity kind can declare `behavior` with named states, timer callbacks, or both. States are lowercase identifiers. Up to 64 states may be listed; `initialState` defaults to the first. The current state and as many as 32 active timers are saved.

```lua
behavior = {
    states = { "idle", "opening", "open" },
    initialState = "idle",
    onStateExit = function(ctx)
        -- ctx.previous is the state being left; ctx.state is the destination.
    end,
    onStateEnter = function(ctx)
        if ctx.state == "open" then
            ctx.entity:startTimer("close", 100)
        end
    end,
    onTimer = function(ctx)
        if ctx.name == "close" then
            ctx.entity:setBehaviorState("idle")
        end
    end
}
```

`getBehaviorState()` returns the current state. `setBehaviorState(state)` calls `onStateExit` before changing the saved state and `onStateEnter` afterward; it returns false when the state was already selected. Transition callback failures are isolated and do not leave the state half-changed.

`startTimer(name, ticks, repeatTicks?)` starts or replaces a timer using 1-120000 simulation ticks. With `repeatTicks`, BetaMoon reschedules it before calling `onTimer`; otherwise it removes the timer first. `getTimer(name)` returns remaining ticks and `cancelTimer(name)` removes it. Timers advance only while the entity simulates, so chunk unload and simulation suspension pause them. Each behavior callback receives `entity`, `world`, and `age`; timer contexts add `name` and `repeating`. A failure disables only that callback for the current declaration.

After a definition reload, a current state that no longer exists resets to the new `initialState` without transition callbacks. Removing `onTimer` clears active timers when the instance next simulates; compatible state and timer values otherwise continue.

### Projectiles

Use `kind = "projectile"` with an optional `projectile` table:

```lua
local bolt = betamoon.entities:add {
    key = "example:entity/bolt",
    kind = "projectile",
    appearance = { model = "example:entity/bolt", texture = "example:entity/bolt" },
    projectile = { speed = 2, gravity = 0.01, damage = 4, lifetimeTicks = 100 },
    onImpact = function(ctx)
        return "default"
    end
}
```

| Field | Default | Meaning |
| --- | --- | --- |
| `speed` | 1.5 | Initial blocks per tick, greater than zero and at most 16. |
| `gravity` | 0.03 | Downward acceleration per tick, 0–1. |
| `drag` | 0.99 | Motion multiplier per tick, 0–1. |
| `lifetimeTicks` | 80 | Maximum life, 1–1000000 ticks. |
| `damage` | 0 | Default integer damage on an entity hit. |
| `ownerGraceTicks` | 5 | Ticks before the projectile can hit its launching entity. |
| `alignToVelocity` | `true` | Set `false` to keep Lua-controlled yaw and pitch instead of turning toward motion. |

`onImpact(ctx)` receives `entity`, `owner` when known, `position`, `world`, and either `target` or `block` (`x`, `y`, `z`, `face`). Return `"default"`/`nil` for default damage and removal, `"remove"`, `"bounce"`, `"stick"`, or `"continue"`. A custom projectile can be fired by an item with `use.projectile = projectileType` or its namespaced key; the item can also declare `use.ammunition` and `use.cooldown`.

Lua can launch the same projectile from an entity callback and preserve attribution:

```lua
local bolt, reason = ctx.world:spawnEntity(boltType, {
    position = ctx.entity:getPosition(),
    rotation = ctx.entity:getRotation(),
    owner = ctx.entity
})
```

`ownerGraceTicks`, `onImpact(ctx).owner`, `projectile:getOwner()`, and damage attribution use that owner. Players and
BetaMoon entities also expose a stable `player:<name>` or `entity:<identity>` value through `getOwnerIdentity()` and
resolve again after save/load when loaded in the same world. A loaded native or modded entity can provide transient
projectile attribution, but that relationship is not persisted across reloads.

### Pickups

Use `kind = "pickup"` and `pickup = { item = itemReferenceOrId }`. Optional `count` defaults to 1 (1–64), `damage` to 0, and `delayTicks` to 0 (0–1200). Pickups move, bob, and enter player inventories like dropped items. Partial inventory acceptance leaves the remainder in the world. `onPickup(ctx)` runs once after the entire remaining stack has been collected; it receives `entity`, `player`, and `world` for a post-collection reaction.

A pickup needs no model appearance: without one, BetaMoon uses the native dropped-item renderer. Supplying `appearance` uses the same custom model system as other entities. For a custom pickup model, `render.pickupBobbing` and `render.pickupSpin` default to true and may be disabled independently. They do not change native item rendering.

`entity:getPickupStack()` returns a detached `{ id, count, damage }` snapshot. `entity:collect(player)` tries native inventory collection and returns whether any items transferred. This action is useful when `lifecycle = "manual"` disables automatic pickup.

```lua
betamoon.entities:add {
    key = "example:entity/coin_drop",
    kind = "pickup",
    pickup = { item = 264, count = 2, delayTicks = 20 }
}
```

### Presentation, animation, and sounds

The optional `render` table sets presentation defaults without changing collision, targeting, health, or saved entity data.

| Field | Default | Meaning |
| --- | --- | --- |
| `visible` | `true` | Initial model and native-pickup visibility. |
| `shadowRadius` | 0, or 0.15 for pickups | Vanilla shadow radius in blocks, 0–16. |
| `fireOverlay` | `true` | Whether a burning entity draws the vanilla fire overlay. |
| `pickupBobbing` | `true` | Bob a custom pickup model; valid only for pickups. |
| `pickupSpin` | `true` | Spin a custom pickup model; valid only for pickups. |

Entity handles expose transient, per-instance presentation controls:

| Method | Effect |
| --- | --- |
| `playAnimation(clip, options?)` | Select a clip from the appearance's animation asset. Options are `speed` (0–100, default 1), `startTime` in seconds (0–3600, default 0), and `restart` (default false). Returns false when the entity has no animation asset. |
| `stopAnimation()` | Clear the per-instance selection and return whether one was active. The appearance's declared default clip applies again. |
| `getAnimation()` | Return a detached `{ clip, speed, time }` snapshot, or `nil`. |
| `setVisible(visible)` | Override visibility for this instance. |
| `setVisualOffset(x, y, z)` | Set a local render offset in blocks; each component is -16–16. |
| `setVisualRotation(yaw, pitch, roll)` | Add visual rotation in degrees after the entity's facing. |
| `setVisualScale(x, y, z)` | Set visual-only scale; each component is 0–64. |
| `resetVisuals()` | Restore declared visibility and the identity offset, rotation, and scale. |

Calling `playAnimation` again with the same clip and speed keeps its current clock unless `restart = true`. Clip names must exactly match the registered [animation asset](API-Models-and-Animations). An unavailable clip is reported by the renderer and the appearance's default clip is used. The clip's authored loop mode still controls whether it loops, stops contributing after one play, or holds its last frame. `onPose` runs after the selected clip. Animation selection and visual overrides are not saved; each loaded instance starts from its declaration defaults.

```lua
onInteract = function(ctx)
    ctx.entity:playAnimation("animation.machine.open", { restart = true })
    ctx.entity:setVisualRotation(0, 0, 8)
    return betamoon.callbackResults.handled
end
```

Use `sounds` to bind registered [sound events](API-Audio) to entity behavior. A binding can be a sound-event reference or key, `false`, or a table with `event` and optional `volume` (0–1), `pitch` (0.01–4), and `range` (0.01–1024 blocks) overrides. Register the sound event before the entity. Entity sounds are positional and require mono OGG or WAV clips.

```lua
local machineHum = betamoon.soundEvents:add {
    key = "example:entity/machine/hum",
    sound = "example:entity/machine/hum",
    volume = 0.35,
    range = 12
}
local machineClang = betamoon.soundEvents:add {
    key = "example:entity/machine/clang",
    sound = "example:entity/machine/clang"
}

betamoon.entities:add {
    key = "example:entity/machine",
    appearance = { model = "example:entity/machine", texture = "example:entity/machine" },
    sounds = {
        ambient = { event = machineHum, intervalTicks = { min = 80, max = 140 } },
        hurt = machineClang
    }
}
```

| Binding | Trigger | Additional options |
| --- | --- | --- |
| `ambient` | Repeated while the entity simulates. | `intervalTicks`: fixed integer or `{ min, max }`, default 80–160, bounds 1–72000. |
| `hurt` | Accepted nonfatal damage that loses health, or accepted nonfatal native damage when health is unavailable. | — |
| `death` | Fatal damage, once. | — |
| `step` | Grounded horizontal travel. | `distance`: blocks between sounds, default 1, range 0.1–16. |
| `impact` | Each projectile collision before `onImpact`. | — |
| `pickup` | Full pickup collection before `onPickup`. | — |

`entity:playSound(event, options?)` emits a registered sound event once at the entity's current position. Its optional `volume`, `pitch`, and `range` fields replace event defaults. It works on any entity handle and returns false if the entity is already dead or detached from its world. A true result means the presentation request was accepted; it does not guarantee audible output. Playback is client-local, so unavailable or muted audio does not prevent gameplay callbacks from running and the sound is not sent to remote players.

### Living entities and AI

Use `kind = "living"` with optional `living` settings. The living simulation handles health, collision, gravity, water, and ground movement. `maxHealth` defaults to 20 (1–32767), `movementSpeed` to 0.7 (0–4), and `despawn` to `false`. `attackDamage` defaults to 2, `attackCooldownTicks` to 20, and `targetRange` to 16 (greater than zero, at most 32). `aggression` can be `"none"` (default), `"retaliate"`, or `"players"`; the latter two require native `wander` or `directed` AI.

`living.ai` accepts a simple native preset string (`"idle"`, `"wander"`, or `"directed"`) or `{ mode = "native" | "manual", preset, routine, intervalTicks, stages }`. A table defaults to native mode with the `directed` preset. `intervalTicks` defaults to 1. The routine receives `entity`, `world`, and `age` before movement each time it runs. The `preset` field is only for native mode.

| Native preset | Behavior |
| --- | --- |
| `idle` | No autonomous movement. |
| `wander` | Ground path selection and movement. |
| `directed` | Target/path following without random wandering; Lua can choose targets or destinations. |

```lua
living = {
    ai = {
        mode = "native",
        preset = "directed",
        intervalTicks = 20,
        routine = function(ctx)
            local player = ctx.world:getClosestPlayer(12)
            ctx.entity:setTarget(player)
        end
    },
    attackDamage = 3
}
```

#### Compose AI decisions

For a creature that needs only some decisions in Lua, use `living.ai.stages` with native AI mode. Its optional `target`, `path`, `attack`, and `movement` entries each default to `{ mode = "native" }`; set one to `{ mode = "manual", routine = function(ctx) ... end }` to replace that decision. Manual stages accept `intervalTicks` from 1 to 1200 (default 1) and require their own routine. `living.ai.routine` runs before these stages, so it can maintain shared state. `living.ai.mode = "manual"` remains the whole-AI option and cannot be combined with `stages`.

```lua
living = {
    ai = {
        preset = "directed",
        stages = {
            target = {
                mode = "manual",
                intervalTicks = 10,
                routine = function(ctx)
                    return ctx.world:getClosestPlayer(12)
                end
            }
        }
    }
}
```

This creature chooses a player in Lua and lets BetaMoon plan and follow a native ground path, time melee attacks, and move. Stage callbacks receive `entity`, `world`, `age`, optional current `target`, and `navigationStatus`.

| Manual stage | Return value |
| --- | --- |
| `target` | Entity handle selects a live target in the same world; `false` clears it; `nil` keeps it. |
| `path` | `{ x, y, z, range? }` requests a ground route; `false` cancels; `nil` keeps the current route. Coordinates are integers, Y is 0–127, and range defaults to 16 with a maximum of 32. |
| `attack` | Integer 1–32767 requests a melee hit against the current target when in reach and visible, respecting `attackCooldownTicks`; `0`, `false`, or `nil` skips. Lua can instead call `entity:attack(target, damage)` for its own attack rules. |
| `movement` | `{ forward, strafe, jump }` supplies movement inputs (`forward` and `strafe` in -1–1; `jump` boolean); `false` stops; `nil` uses the latest `entity:setMovement(...)` inputs. |

Native target acquisition uses `aggression` and retains targets set by Lua. Native path choice follows a target with `directed` or `wander`; `wander` also chooses short roaming routes. `idle` does not choose paths on its own. A Lua path decision can still request one. Native movement follows the selected route. The composed controller is a **ground** controller; flying and swimming navigation are not provided by these stages. Composed stages require `lifecycle = "native"`; the wholly manual lifecycle skips this controller.

`entity:getNavigationStatus()` returns `"idle"`, `"moving"`, `"reached"`, `"blocked"`, `"unavailable"`, or `"cancelled"` for composed AI. The current status is also in each stage context. `entity:getNavigationWaypoint()` returns a detached position or `nil`; `entity:cancelNavigation()` stops the current route. These methods return `nil` or `false` for the simple presets and whole-manual AI. Paths are bounded by `range`, checked against loaded chunks, and retried at most once every 20 ticks for a persistent blocked destination; no path request loads a chunk. A route becomes `blocked` when no path is found or progress stalls, `unavailable` when the required chunks are absent, and `reached` at its last waypoint. Changing or removing a target clears its route.

For full AI decision control, choose `mode = "manual"` and use the routine's entity handle to read position, rotation, health, environment, nearby entities, visibility, and persistent or transient data. Lua can select targets with `setTarget`, request detached native route waypoints with `getPathTo`, or choose its own route; it then uses `setMovement(forward, strafe, jump)`, `facePosition(x, y, z)`, and `attack(target, amount)` to act. Store selected routes in `entity.memory` between ticks. Native collision and living physics remain active unless `lifecycle = "manual"` takes over the entire tick. `ctx.world` exposes time, weather, biome, light, terrain, and nearby-player queries. See [action contexts](API-Action-Contexts#entity-access) for signatures.

### Body, multipart shapes, and sensors

#### Multipart damage and interaction shapes

`parts` names bones in the model. A part with no gameplay shape remains visual only. `hitbox` is its damage shape; `interactionBox` can provide a separate right-click shape. Both use `offset = { x, y, z }` for the center relative to the entity base and positive `size = { x, y, z }`, in blocks. If `interactionBox` is omitted, an existing `hitbox` also handles interaction for compatibility.

`onDamage(ctx)` requires `hitbox`. It receives `ctx.amount` and optional `ctx.attacker`; return a new integer 0–32767 to change damage, or `nil` to keep it. `onInteract(ctx)` requires either shape and uses the normal pass/handled/deny results. Both contexts provide the part name in `ctx.part`, the parent in `ctx.entity`, and the selected proxy in `ctx.hitbox`. Call `ctx.hitbox:getPartRole()` to distinguish `"hit"` from `"interaction"` when needed.

If a part callback errors, BetaMoon cancels that interaction or hit and disables only the failing callback for the current declaration. Later interactions pass to the parent, and later hits use the original damage amount. Removing the parent during a part callback stops further parent handling for that event.

```lua
parts = {
    head = {
        hitbox = {
            offset = { x = 0, y = 1.5, z = 0 },
            size = { x = 0.5, y = 0.5, z = 0.5 }
        },
        interactionBox = {
            offset = { x = 0, y = 1.5, z = 0 },
            size = { x = 0.8, y = 0.8, z = 0.8 }
        },
        onDamage = function(ctx)
            return ctx.amount * 2
        end
    },
    tail = {} -- Visual only.
}
```

`entity:setPartOffset(name, x, y, z)` moves a damage shape. `entity:setInteractionOffset(name, x, y, z)` moves an interaction shape. Each returns `false` if that shape is absent. These offsets are runtime state, so recalculate them after load from saved `data` when needed.

Gameplay shapes do not automatically follow animated bones. Move them from server-side callbacks when a changing pose affects gameplay; use the appearance's `onPose` or an animation clip for visuals. Shapes remain axis-aligned: entity yaw rotates their center offset, but does not rotate the box itself. Visual model rotation and scale never change gameplay collision.

#### Overlap sensors

`sensors` defines up to 16 named, non-colliding server-side areas. Each requires a `shape` and at least one of `onEnter`, `onStay`, or `onLeave`. `filter` accepts `"all"` (default), `"players"`, or `"living"`. `intervalTicks` controls scan frequency from 1 to 1200 ticks and defaults to 5. A scan tracks at most 64 occupants per sensor.

```lua
sensors = {
    nearby_player = {
        shape = {
            offset = { x = 0, y = 1, z = 0 },
            size = { x = 8, y = 3, z = 8 }
        },
        filter = "players",
        intervalTicks = 5,
        onEnter = function(ctx)
            ctx.entity:faceToward(ctx.other, 20, 20)
        end,
        onLeave = function(ctx)
            -- ctx.reason explains whether it left, was removed, or unloaded.
        end
    }
}
```

Sensor contexts contain `entity`, `other`, `sensor`, and `world`. `onLeave` also receives `reason`: `"left"`, `"removed"`, or `"unloaded"` for an occupant transition, or the owner's deactivation/removal reason such as `"chunk_unload"`, `"simulation_paused"`, `"definition_missing"`, `"definition_changed"`, `"explicit"`, or `"death"`. `entity:setSensorOffset(name, x, y, z)` moves a sensor center and returns `false` when the sensor does not exist. Sensor offsets are transient and follow the same reload and rotation rules as part offsets.

## Entity-type lookup

| Method | Result |
| --- | --- |
| `betamoon.entities:get(key)` | Type reference, or `nil` if absent. |
| `betamoon.entities:getRequired(key)` | Type reference, or an error if absent. |
| `betamoon.entities:find/first/one(query)` | Query by `key`, `owner`, and/or `kind`. |

## Entity-type reference

References retain their key across script reloads. A removed type cannot be spawned until it is declared again.
References also expose live `key`, `owner`, `exists`, `kind`, `displayName`, `width`, `height`, and `tickInterval`.
`type:getKey()` returns the exact namespaced key.

### type:override(definition)

Overrides non-structural type settings and supported top-level callbacks. Supported definition groups include body,
render, sounds, physics, behavior, drops, and the applicable projectile/living/spawning/pickup/health group. Scalar
fields include `displayName`, `width`, `height`, and `tickInterval`. Callback layers use `ctx:base()`.

The entity key/kind, persistent data schemas, inventory/equipment layout, lifecycle ownership, and behavior-state
schemas remain structural. Existing instances refresh the effective definition without changing their saved identity.

## Explicit spawning

Call `ctx.world:spawnEntity(type, options)` from a mutable callback. `type` is a reference or key.
`options.position` is `{ x, y, z }`; optional `rotation` supplies `yaw` and `pitch` in degrees. Projectile types may
also receive a live same-world `owner` handle for owner grace and damage attribution. Supplying `owner` for another
kind raises an error. On success it returns an entity handle valid for the current callback. On placement failure it
returns `nil, reason` (`"blocked"`, `"chunk_unloaded"`, `"outside_world"`, `"client_world"`, or
`"removed_on_spawn"` when `onSpawn` removes it). Invalid arguments or an unknown type raise an error. Spawning does
not load chunks.

```lua
local entity, reason = ctx.world:spawnEntity(lantern, {
    position = { x = 10.5, y = 65, z = 20.5 },
    rotation = { yaw = 90 }
})
```
