# Teleportation

[Lua API](API-Documentation) / Teleportation

Queue movement within one world or between [dimensions](API-Dimensions), independently of portal blocks.
Use the actual local player supplied by a current gameplay, GUI or input callback. Main-menu callbacks have no player;
declarations, generation queries and expired handles cannot request teleportation. Requires singleplayer and the Java agent.

## Requests

```lua
-- Inside an item/block/input callback with a current player:
local ticket, reason = betamoon.teleport:request(ctx.player, moon, {
    arrival = {type = "spawn"},
    channel = "moon_trip",
    onComplete = function(result)
        if not result.success then
            betamoon.chat:send("Teleport failed: %s", result.reason)
        end
    end
})
```

`betamoon.teleport:request(player,dimension,options?)` returns a retainable ticket, or `nil,reason` for an immediate
refusal. Dimension is a canonical key/reference or native alias. Options are copied at acceptance; execution starts
after the requesting callback returns. Only one request can prepare at a time. No terminal event/callback is emitted for an
immediate refusal. Structural mistakes, unknown option fields and expired access raise Lua errors.

### Arrival

| `arrival.type` | Meaning |
| --- | --- |
| `spawn` | Destination spawn; default. |
| `exact` | Required `x,y,z`; validates exactly that feet position. |
| `near` | Required `x,y,z`; searches nearby positions with bounded work. |
| `scaled` | Departure X/Z multiplied by source scale / target scale; then safe nearby search. Y is preserved as the preferred height. |

Optional `arrival.yaw`/`pitch` override departure orientation. Pitch is `-90`–`90`; yaw normalizes. X/Z must stay
within ±30 million blocks and Y in `-64`–`4096`. Scaling is never applied to exact, near or spawn requests.

### Request options

| Field | Default / behavior |
| --- | --- |
| `arrival` | `{type="spawn"}`. |
| `rememberReturn` | True between dimensions; false within one dimension. |
| `channel` | `default`; 1–64 letters, digits, `_`, `.`, `:`, `-`. History is isolated by owning script and channel. |
| `safety` | `safe`: collision clearance, support and hazard/fluid checks. `collision`: clearance/support, without hazard checks. `unchecked`: exact arrival only, no platform. |
| `searchRadius` | `16`, integer `0`–`64`. |
| `verticalRange` | `32`, integer `0`–`127`. |
| `loadChunks` | True; false requires loaded terrain. |
| `maxChunks` | `25`, integer `1`–`81`, including neighbors needed for population. |
| `timeoutTicks` | `200`, integer `20`–`1200` logical client ticks. |
| `velocity` | `reset`, `preserve`, or explicit `{x,y,z}` components in `-10`–`10`. |
| `fallDistance` | `reset` or `preserve`. |
| `dismount` | False; mounted requests refuse unless explicitly true. Dismount happens at commit. |
| `cooldownTicks` | `10`, integer `0`–`1200`, after success. |
| `platform` | Optional explicit non-destructive fallback below. |
| `loading` | Optional [loading appearance](#loading-appearance), overriding the destination's default for this request. |
| `onComplete` | Once-only completion for accepted requests, while the requesting script remains loaded. |

Safe checks use the player's actual collision box, including slabs/custom shapes, and recheck after population.
Fire, cactus and unsafe fluids are refused. Blocks can declare `teleportHazard=true`; fluids are unsafe unless
they explicitly declare `safeTeleportArrival=true`. Collision mode still requires supporting ground; unchecked mode
accepts the script's position without collision, support or hazard checks.

Terrain preparation is spread over logical ticks and freezes ordinary gameplay. A full-screen Minecraft-style loading
screen reports terrain preparation and saving progress. It has no cancellation control; scripts can use
[`ticket:cancel()`](#tickets-and-completion) before commit. Large searches can refuse with a budget reason even when
a suitable point exists elsewhere; reduce the search or deliberately raise the relevant bounded options.

### Loading appearance

Set `loading` on a dimension declaration for its default appearance, or in request/return options for one
transfer. Selection is the per-transfer appearance, then the current destination default, then Minecraft.
Missing artwork or an unloaded appearance/asset owner selects the next prepared fallback. Styling never
changes arrival, cancellation, saving or recovery behavior. A custom loading renderer supplied by another mod
keeps its presentation.

```lua
loading = {
    background = "example:loading/moon",
    mode = "cover",
    tint = "#FFCCDDEE",
    titleColor = "#FFFFFFFF",
    barColor = "#FF80C0FF"
}
```

| Field | Values / default |
| --- | --- |
| `background` | Optional registered texture key or texture reference from `betamoon.assets.textures`; see [assets](API-Assets). Without it, use Minecraft's loading background. |
| `mode` | `cover` with a background, `tile` otherwise. `cover` fills the viewport with centered cropping and preserves aspect ratio; `stretch` fills without preserving aspect ratio. |
| `tileSize` | Tile width in logical pixels, integer `8`–`1024`, default `32`. Valid only for `tile`; tile height follows image aspect ratio. |
| `tint` | Background tint, default `#FFFFFFFF` with an image or `#FF404040` otherwise. |
| `titleColor`, `textColor` | Default `#FFFFFFFF`. |
| `barColor`, `barBackgroundColor` | Default `#FF80FF80` and `#FF808080`. |

Colors accept an ARGB integer, `#RRGGBB` or `#AARRGGBB`. Six-digit strings are opaque; numeric values retain
their packed alpha. Backgrounds use prepared images; custom animated textures retain the prepared frame
during the transfer. Staged preparation and blocking save/load progress share the appearance and adjust to
the viewport and GUI scale. Loading has no Lua drawing callbacks, actions or Escape dismissal; recovery and
rescue consent remain separate screens.

### Platforms

Platforms are opt-in. Neither teleportation nor an empty dimension creates one implicitly.

```lua
platform = {block = 1, width = 5, depth = 1, clearHeight = 3, y = 64}
```

`block` uses a [raw block state](API-Worldgen-Materials-and-Carvers), must be safe solid full-cube support, and cannot
contain a tile entity. Width is odd `3`–`9`, depth `1`–`3`, clearance `2`–`4`; the total support and clearance volume
is at most 512 cells. `y` is the top support layer, default `64`, within native build height with room for clearance.
The arrival stands above it. Platforms cannot overwrite tiles, bedrock, fluids, entities or protected structures/
multiblocks, including explicitly protected structure air. A failed/cancelled operation restores only cells still
matching its own edits; unrelated later changes are preserved.

## Tickets and completion

| Ticket member | Meaning |
| --- | --- |
| `ticket.id` | Transfer identifier. |
| `ticket:getState()` | State plus detached progress table. States: `queued`, `preparing`, `committing`, `succeeded`, `failed`, `cancelled`. |
| `ticket:getResult()` | Nil until terminal, then a detached result. |
| `ticket:cancel()` | True if cancellation is accepted or already cancelled; false once committing/terminal. |

Progress contains `id,state,stage,elapsedTicks,preparedChunks,candidateChecks`. A result contains
`id,success,state,reason?,source?,destination?,usedFallback,returnRemembered,operation,fallbackReason?`.
Locations contain `dimensionKey,x,y,z,yaw,pitch`. `operation` is `teleport` or `respawn`.

The result passed to `onComplete` additionally contains fresh `world`/`player` access when the current world and player are available.
These handles expire on callback return. They can be absent after recovery or session replacement. Ticket results retain
only detached values and remain readable later. If the script unloads, pending work cancels and its callback is not called.

Successful cross-world notification order is `world_leave`, `world_join`, `dimension_changed`, `teleport_completed`, then
the requester callback. Same-world movement emits no dimension/world transition. Living teleportation retains inventory
and health. At commit, open containers close normally: any cursor stack is dropped in the source
world before transfer. Cancelled preparation restores the open screen and cursor. Respawn follows native death drops
and creates a replacement player.

## Return history

[Advanced 21: Flat Dimension](Examples#trying-flat-dimension) demonstrates a reusable key used on an anchor
block, saved return history, and an explicit Overworld fallback when that history is empty.

| Method | Meaning |
| --- | --- |
| `betamoon.teleport:returnToPrevious(player,options?)` | Queue return to the newest departure in this script/channel; ticket or `nil,reason`. |
| `betamoon.teleport:getReturnPoint(player,channel?)` | Detached `{id,channel,dimensionKey,x,y,z,yaw,pitch}`, or nil when empty. |
| `betamoon.teleport:clearReturnPoints(player,channel?)` | Clear this script/channel; refuses with `nil,"busy"` during a transfer. |

History persists across saves, death and reloads. Successful remembered trips push exact departure coordinates and
orientation; successful returns pop only their matched entry. Failure leaves history intact. Nested A → B → C trips can
return C → B → A. Limits are 32 entries/channel, 16 channels/script, 256 total entries; full history refuses new remembered trips.

Return options share request settings except `arrival` and `rememberReturn`, which are invalid. Returns search near the
recorded point; optional top-level `yaw,pitch` override recorded orientation. `fallback="fail"` is the default;
`fallback="dimension_spawn"` explicitly permits the target's spawn if the recorded point is unsafe.

```lua
local ticket, reason = betamoon.teleport:returnToPrevious(ctx.player, {
    channel = "moon_trip", fallback = "dimension_spawn"
})
```

## Pure mapping and loaded inspection

`betamoon.teleport:mapCoordinates(source,target,x,y,z)` or `mapCoordinates(source,target,position)` returns a detached location or `nil,reason`. It applies only the
scale ratio to X/Z, preserves Y and uses zero yaw/pitch. It does not load worlds or check safety. A reference obtained
from `world:getDimensionReference()` retains that world's effective scale across reloads.

`betamoon.teleport:inspectArrival(world,x,y,z,options?)` or `inspectArrival(world,position,options?)` returns a candidate location or `nil,reason`. The position may be a named `{x,y,z}` table or either position object. It is read-only and
never loads/populates chunks or creates a platform. Options are only `type` (`exact` default or `near`), `safety`,
`searchRadius` and `verticalRange`, with the same bounds as requests. A complete nearby search may exhaust its query
budget; a failed inspection never moves the player.

## Refusals and failures

| Reason | Meaning |
| --- | --- |
| `no_world`, `invalid_player`, `dead`, `sleeping`, `mounted` | Player is unavailable or cannot start this operation. |
| `unsupported_environment` | Required singleplayer/native capabilities are unavailable. |
| `busy`, `cooldown` | Another operation/recovery or a recent transfer blocks acceptance. |
| `unknown_dimension`, `dimension_unavailable`, `generation_mismatch` | Required target definition or compatible generation input is missing. |
| `no_return_point`, `return_history_full` | History is empty or its limits were reached. |
| `unsafe_destination`, `chunks_unavailable`, `out_of_bounds` | Arrival cannot be safely prepared under the requested rules. |
| `budget_exhausted`, `timeout` | Bounded terrain/search work could not finish. |
| `cancelled`, `owner_unloaded`, `session_changed` | Accepted work was cancelled before committing. |
| `save_locked`, `save_failed`, `recovery_required`, `internal_error` | Transfer/save cannot safely continue; inspect the recovery screen/log. |

`teleport_completed` and `teleport_failed` [events](API-Events) report accepted terminal operations. During an uncertain
save/commit failure, gameplay stays frozen and saved player data is retained for recovery. Do not retry blindly from a
failed event; restore the required scripts/consistent save or use the offered explicit backup-and-rescue flow.
