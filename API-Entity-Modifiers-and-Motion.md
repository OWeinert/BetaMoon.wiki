# Entity modifiers and motion

[Lua API](API-Documentation) / [Entity access](API-Entity-Access-and-Movement) / Modifiers and motion

Use owned modifier sources for gravity, drag, jumping, fall handling, forces and scripted locomotion.
These APIs work in local singleplayer on the local player, native-lifecycle dynamic BetaMoon living entities,
and supported vanilla walking mobs. Minecraft still handles body collision and block contacts.

Supported vanilla targets are pigs, cows, sheep, chickens, wolves, creepers, zombies, pig zombies, skeletons,
spiders, slimes and giant zombies. Flying/swimming subclasses, foreign movement overrides, static or manual
BetaMoon lifecycles, other entity kinds and collision-bypassing bodies do not support this movement contract.
Check the specific target with `supportsModification`.

## Register and inspect sources

| Method | Behavior |
| --- | --- |
| `entity:modify(definition)` | Return a source handle bound to this entity and world generation. Requires a mutable callback. |
| `betamoon.players:modifyLocal(definition)` | Return a source handle that awaits an eligible local player and rebinds after replacement. |
| `entity:supportsModification(path)` | Return support for a known rule leaf or callback on this target. Unknown paths raise an error. |
| `entity:getModifications(options?)` | Return detached `{supported, rules, capped}`; `{sources=true}` also includes source details. |

```lua
local gravity = betamoon.players:modifyLocal {
    key = "example:modifier/light_gravity",
    physics = { gravityMultiplier = 0.5 }
}
gravity:setEnabled(false)
```

Declare a source once and retain its handle. Definitions accept `key`, optional `priority` (-10000..10000,
default 0), `enabled` (default true), the rule groups below, and the five callbacks. Keys use
`namespace:modifier/path`; an owner/key pair must be unique for each target or local registration.
Registration and updates validate the complete declaration before changing it. Missing required native
support raises an error. Known unsupported targets are rejected rather than receiving ineffective sources.

`getModifications().rules` contains contributed leaves; absent leaves use the current native behavior.
`capped` lists multiplied leaves capped at 8. Each optional `sources` entry contains its status, priority and
persistent contributed rules, including disabled and failed sources. Returned tables can be edited freely.

For a particular entity, check support and register from a mutable entity callback. Retain `jumping` if you
want to update or close this source later:

```lua
local jumping
if ctx.entity:supportsModification("movement.jumpMultiplier") then
    jumping = ctx.entity:modify {
        key = "example:modifier/high_jump",
        movement = { jumpMultiplier = 1.5 }
    }
end
```

## Handle methods and lifetime

| Method | Behavior |
| --- | --- |
| `source:update(patch)` | Atomically patch fields; omitted leaves/callbacks remain unchanged. The key cannot change. |
| `source:clear(path)` | Remove this source's rule leaf or callback. Use full paths such as `physics.airDrag.horizontal`. |
| `source:setEnabled(boolean)` | Enable/disable contributions while preserving binding state and recorded faults. |
| `source:isEnabled()` | Return requested enablement. |
| `source:isValid()` | Return whether the source registration/generation remains valid. |
| `source:getStatus()` | Return a detached status table. |
| `source:retry()` | Recover faults; a failed binding starts with fresh transient state. |
| `source:close()` | Idempotently release the source. |

Only the declaring script may mutate a source, from a mutable game-thread callback. Queries also require the
game thread. Motion callbacks are read-only: change `ctx.state` or return commands there. Nested
`players:withLocal` calls do not grant mutation permission.

Using the `gravity` handle above, update and re-enable it from a mutable callback. Clearing its gravity leaf
then removes that contribution:

```lua
gravity:update({ physics = { gravityMultiplier = 0.25 } })
gravity:setEnabled(true)

-- Later, remove only this source's gravity contribution.
gravity:clear("physics.gravityMultiplier")
```

Status fields are `state` (`awaiting_player`, `attached`, `unsupported_environment`, `failed`, `closed`),
`enabled`, `applied`, `suspended`, `observerFailed`, `key`, `owner`, optional `generation`, optional `reason`
for suspension and optional `error`. `applied` means the source can contribute; it does not mean its motion
producer won. Riding or carrying a passenger and player sleeping suspend independent locomotion.

Direct sources end with their entity/world generation. Local registrations survive player/world replacement
and bind with fresh `ctx.state` and `generation`. Death, closure and world replacement detach bindings.
Script unload/reload releases owned registrations; unloaded owners receive no further Lua callbacks.
Modifier registrations, callbacks and state are transient and are not saved with entities or players.
Limits are 64 sources per entity, 256 local registrations and 4096 attached sources per world.

## Rules and composition

| Rule leaf | Values | Composition |
| --- | --- | --- |
| `physics.gravityMultiplier` | Finite 0..8 | Product; final cap 8. Scales the native downward contribution. |
| `physics.airDrag.horizontal` | Finite 0..1 | Highest-priority retention in the airborne land branch. |
| `physics.airDrag.vertical` | Finite 0..1 | Highest-priority retention in the airborne land branch. |
| `physics.fluidDrag.horizontal` | Finite 0..1 | Highest-priority retention in the native water/lava branch. |
| `physics.fluidDrag.vertical` | Finite 0..1 | Highest-priority retention in the native water/lava branch. |
| `physics.trackFallDistance` | Boolean | Highest-priority override; false clears accumulated descent before collision and stops tracking. |
| `movement.accelerationMultiplier` | Finite 0..8 | Product; final cap 8. Scales native heading acceleration. |
| `movement.jumpMultiplier` | Finite 0..8 | Product; final cap 8. Scales the ground jump once. |
| `movement.jumpEnabled` | Boolean | Any explicit false vetoes a native ground jump. |
| `movement.swimLiftEnabled` | Boolean | Any explicit false vetoes native jump-held fluid lift. |
| `movement.sneakSlowdown` | Finite 0..1 | Highest-priority horizontal input factor; native default is 0.3. |
| `movement.sneakEdgeGuard` | Boolean | Highest-priority override of native sneak edge protection. |
| `movement.sneakBodyAdjustment` | Boolean | Highest-priority override of the local player's sneak body adjustment; player-only. |
| `damage.fallMultiplier` | Finite 0..8 | Product capped at 8; scales computed fall damage once, then rounds upward. |

Absolute priority ties use lexical script owner and key order. Multipliers use lexical owner/key order and
cap only the final product; any explicit zero wins. Native defaults are not competing sources.
Clearing, disabling or closing a source reveals the remaining contributions and current native baseline.
Explicit `true` cannot defeat a jump/lift veto or manufacture jump intent. A permitted jump with multiplier 0
still performs its normal jump bookkeeping. Grounded block friction and unrelated damage remain native.
Fall tracking and fall damage are separate controls.

This source increases native jump impulse and prevents fall damage without changing fall tracking:

```lua
local softLanding = betamoon.players:modifyLocal {
    key = "example:modifier/soft_landing",
    movement = { jumpMultiplier = 1.5 },
    damage = { fallMultiplier = 0 }
}
```

## Callbacks and context

| Callback | Contract |
| --- | --- |
| `onAttach(ctx)` | Initialize binding state. Failure disables the binding. |
| `onDetach(ctx, event)` | Best-effort cleanup with `event.reason`; no live `ctx.entity` or `ctx.world`. |
| `onMotion(ctx)` | Return nil to yield, or a complete motion command to claim this step. |
| `onForces(ctx)` | Return nil or `{velocityDelta={x,y,z}}`, independent of motion ownership. |
| `onAfterMotion(ctx, result)` | Observe a completed step with fresh movement/collision data. |

Contexts contain `tick`, fixed `dt=0.05`, opaque `generation`, source-local transient `state`, detached
`movement`, `nativeIntent`, and `ownsMotion`. All callbacks except detach receive fresh read-only scoped
`entity` and `world` facades. Live facades expire when that callback returns. Detach receives the last
movement snapshot when available. Attach/producer selection reports `ownsMotion=false`.
Attach and detach have no `input` and an empty `nativeIntent`; movement callbacks receive resolved intent.

`movement` contains `position`, `velocity`, `rotation`, `fallDistance`, `onGround`, `collidedHorizontally`,
`collidedVertically`, `inWater`, `inLava`, `mounted`, and `sleeping`. `nativeIntent` contains processed
`forward`, `strafe`, `jump` and `sneak`; mobs retain their native or composed AI intent.

The local player's `input` contains `available`, logical `forward`/`strafe` before sneak reduction, logical
held `jump`/`sneak`, `actions`, and ordered `transitions`. Other entities have no `input`.
The six action names are `forward`, `back`, `left`, `right`, `jump`, `sneak`; each has `held`, `pressed` and
`released`. Transitions contain `action`, `phase` (`pressed`/`released`) and an ordered `sequence`.
Routed physical edges are consumed by one movement snapshot; controllers can synthesize logical intent
without inventing physical edges. Captures, key rebinding, screens and focus remain authoritative.
Unavailable input is neutral. Pausing runs no movement callbacks and creates no catch-up steps.
See [Input and controls](API-Input-and-Controls) for capture and controller APIs.

Add this callback to a source definition to remember a routed jump press without claiming motion. It yields
by returning no command; non-player entities have no `input`:

```lua
onMotion = function(ctx)
    local input = ctx.input
    if input and input.available and input.actions.jump.pressed then
        ctx.state.lastJumpPress = ctx.tick
    end
end
```

## Motion commands and forces

Producers are tried by descending priority, then lexical owner/key. The first valid non-nil command wins;
lower producers are not called after a claim. All eligible sources retain their static rules.

| Command field | Meaning |
| --- | --- |
| `mode` | Required `native` or `manual`. |
| `velocity` | Optional complete finite `{x,y,z}`, each -16..16 blocks/tick; otherwise retain incoming motion. |
| `rotation` | Optional `{yaw?,pitch?}` in finite degrees; player pitch -90..90. |
| `fallDistance` | Optional finite accumulated distance, 0..65535. |
| `rules` | Optional rule groups replacing this source's corresponding leaves for this step only. |

Native mode runs normal movement with the selected inputs. Manual mode selects velocity while skipping
native heading acceleration, jumping/fluid lift, gravity, drag, ground friction and ladder adjustments.
Native collision executes once, preserving contacts, collision flags, animation and player movement statistics.
Environmental effects, drowning, fire, portals, damage and aging continue. Manual motion grants no fall immunity.
An active player look controller makes a command containing rotation yield with `look_owned`.

This producer boosts native acceleration only while forward intent is positive. Its rule override lasts one
step; returning nil yields to other producers:

```lua
onMotion = function(ctx)
    if ctx.nativeIntent.forward <= 0 then
        return nil
    end
    return {
        mode = "native",
        rules = { movement = { accelerationMultiplier = 1.3 } }
    }
end
```

A manual producer can request zero velocity each step. Other sources can still add forces, and damage
handling continues:

```lua
onMotion = function(ctx)
    return { mode = "manual", velocity = { x = 0, y = 0, z = 0 } }
end
```

Force callbacks share a prepared post-jump/pre-heading `ctx.movement` snapshot, including commanded rotation
and fall rebasing. Live facade queries still inspect the uncommitted native body. Use `ctx.movement` to base
forces on the prepared step. Individually valid vectors add in lexical owner/key order. If the aggregate or
resulting velocity exceeds -16..16 on any component, discard the whole force batch with `limit_exceeded`.
Failed sources are removed before commit and the remaining decision is recomputed; callbacks should therefore
avoid unrelated side effects during force preparation.

For a small continuous push along positive X, add a force callback. It contributes even when another source
owns motion:

```lua
onForces = function(ctx)
    return { velocityDelta = { x = 0.01, y = 0, z = 0 } }
end
```

Invalid commands or producer/force errors disable the whole failed source, including its rules. Other sources
can take over that same step. Observer errors disable only that observer. A fault is not retried every tick;
use `retry()` or replace/clear the failed callback. Invalid updates leave the old definition intact.
Contact-time edits take effect on the following step. Removed owners receive no remaining observations.

`result` contains the movement fields plus optional winning `sourceKey`/`sourceOwner`, `mode`, `requestedDelta`,
`appliedDelta`, applied force `velocityDelta`, `forceStatus` (`none`, `applied`, `limit_exceeded`), optional
`blockedReason`, and `support` or `supportReason`. Support is a separate 0.001-block foot probe and need not
equal the native `onGround` flag. Script-selected movement refuses unloaded chunks, out-of-bounds paths or
excessive collision work explicitly; it does not retry the unsafe displacement through a fallback.

Observe the actual collision result and retain only the values needed for a later callback:

```lua
onAfterMotion = function(ctx, result)
    ctx.state.lastMove = {
        requested = result.requestedDelta,
        applied = result.appliedDelta,
        blockedReason = result.blockedReason
    }
end
```

## Native access in callbacks

Modifier callbacks optionally expose `ctx.native` for prepared native reads. Direct access and nested `players:withLocal` do not grant gameplay writes in these callbacks.
See [Native Interop API](API-Native-Access) for available roots, calls, copies and owned lifetimes.
