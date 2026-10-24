# Player and entity transforms

[Lua API](API-Documentation) / [Entity access](API-Entity-Access-and-Movement) / Transforms

Use these operations on scoped player, native entity or BetaMoon entity handles. Mutations require a mutable
singleplayer callback on the game thread. Keep snapshots for later use; live handles expire when their callback
returns. Collision and physical bounds are independent of [visual transforms](API-Entity-Presentation-and-Sounds).

Use [entity modifiers and motion](API-Entity-Modifiers-and-Motion) for continuous gravity/jump rules,
player-rebinding sources, per-step locomotion, additive forces and toggleable flight.

## Access the local player

`betamoon.players:withLocal(callback)` invokes the function with a fresh player handle and returns `true`.
When unavailable it returns `false, reason`: `no_player`, `player_not_ready`, or `unsupported_environment`.
The callback's return value is ignored; its errors propagate normally. Calling from a read-only callback
allows inspection but does not grant gameplay writes.

```lua
local nudge = betamoon.input:hotkey({
    key = "example:hotkey/nudge",
    label = "Nudge upward",
    default = "key.g"
})

nudge:on(function()
    betamoon.players:withLocal(function(player)
        player:addVelocity(0, 0.2, 0)
    end)
end)
```

## Transform and bounds snapshots

| Method | Snapshot |
| --- | --- |
| `entity:getTransform()` | `{ position = {x,y,z}, rotation = {yaw,pitch} }` |
| `entity:getBounds()` | World-space `min`/`max` vectors and actual body `width`, `height`, `depth` |
| `entity:getMovementState()` | Position, velocity, fall distance, collision flags, `inWater`, `burning`, `mounted`, `sleeping`, optional `support` or `supportReason` |
| `entity:isMounted()` | Whether the entity is riding another entity |
| `entity:isSleeping()` | Whether a player is sleeping; false for other entities |

Coordinates/displacements are in blocks, angles in degrees and velocity in blocks per game tick. Snapshots
are detached: changing a returned table does not modify the entity.

## entity:setTransform(request)

Atomically changes position and/or orientation. Returns `true`, or `false, reason` for an expected refusal.
Invalid values raise an error and apply nothing. A position or rotation component is required.

| Field | Meaning |
| --- | --- |
| `position` | Optional `{x?, y?, z?}`; omitted components keep their current values |
| `rotation` | Optional `{yaw?, pitch?}`; finite angles, with player pitch restricted to -90..90 |
| `resetVelocity` | Clear motion after applying the request; default false |
| `resetFallDistance` | Clear accumulated descent; default false |
| `interpolation` | `"snap"` (default) updates previous position/angles; `"preserve"` retains their interpolation history |

```lua
local ok, reason = ctx.entity:setTransform({
    position = { y = 70 },
    rotation = { yaw = 90 },
    resetFallDistance = true
})
```

Positional relocation requires a loaded, unoccupied complete destination body. Rotation alone does not require
destination checks. X/Z are within ±30,000,000 and Y within -64..4096, subject to the body/query envelope.
This is a checked relocation within the same world. `setPosition(x,y,z)` and `setPosition(position)` retain direct movement behavior.

## entity:addVelocity(dx, dy, dz)

Adds to current motion. Every delta and resulting component must be finite and within -16..16. Returns
`true`, or `false, reason` when the target/environment does not permit mutation. Invalid vectors raise an
error without applying any component. Pass `addVelocity({x=dx,y=dy,z=dz})` or a float position object as one vector. Native movement can change velocity on subsequent ticks.

## entity:moveBy(dx, dy, dz)

Moves through the native collision solver; components are finite and within -16..16. Returns `true, result`
on an accepted request, including when a wall permits zero displacement. Result fields are `requestedDelta`,
`appliedDelta`, `onGround`, `collidedHorizontally`, and `collidedVertically`.
`moveBy(position)` accepts a named table or position object containing the requested delta.

An unavailable request returns `false, reason`. No additional simulation tick runs. The swept area must be
loaded and within bounded collision work; chunks are not generated. Native no-clip bodies, mounted bodies,
bodies carrying passengers, sleeping players and multipart proxies are not eligible for this collision action.

## entity:getSupport()

Returns `{ supported = boolean, probeDistance = 0.001 }`, or `nil, reason` when the loaded-only query is
unavailable. It probes immediately below the actual body without moving it or changing native collision flags.

Native `onGround` records a downward collision. A body resting on a floor after zero vertical motion may have
`onGround = false`; use this probe when actual support is the relevant question.

## Expected refusal reasons

Mutation/refusal results use `entity_unavailable`, `unsupported_environment`, `unsupported_entity`,
`unloaded_chunk`, `work_limit`, `out_of_bounds`, or `blocked` as applicable. Expired handles, forbidden writes,
wrong-thread use and invalid argument shapes raise errors. Collision checks include the body's native query
margins, so requests near an unloaded boundary can be refused even if its center is loaded.
