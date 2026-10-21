# Scoped atmospheres

[Lua API](API-Documentation) / Atmospheres

`betamoon.client.visuals.atmospheres` controls client fog, sky tint, color tone and ambient audio. It does not change
biome identity, weather simulation, gameplay light, spawning or saved blocks.

## Profiles

`:add(definition)` registers an owner-scoped profile during initialization. `:get(key)` returns a reference or nil;
`:getRequired(key)` raises an error for an absent key. References expose `key` and `:getKey()`.

| Definition field | Values |
| --- | --- |
| `key` | Namespaced atmosphere key. |
| `fog` | `{color?,near?,far?,density?}`; 1 ≤ near < far ≤256, density 0..1. Defaults 1,128,0. |
| `sky` | Optional `{color}` tint. |
| `lightTone` | Optional normalized color multiplier, applied only while rendering the world. |
| `ambientSound` | Sound-event reference/key or sound settings. |
| `weatherSound` | Sound-event reference/key or sound settings, weighted by rain strength. |

Colors accept an RGB integer or normalized `{r,g,b}` / `{r,g,b,a}` array. Alpha controls effect strength. Zero
density selects linear fog; positive density selects exponential fog. Fluid and cloud fog retain priority.
Color tone requires OpenGL 1.3 multitexture support; the other channels are independent.

Sound settings are `{event,volume?,loopIntervalTicks?,fadeTicks?}`. Volume is 0..4 (default 1), interval 1..24000
client ticks (default 200), fade 0..1200 ticks (default 20). Events use existing [audio resources](API-Audio).
Atmosphere audio follows the listener and does not consume world random values. Fades reach a stable target in the declared number of client ticks, independently of volume; zero ticks changes it immediately. Profile and sound-event gain multiply, capped at 4. Muted layers do not start voices.

## Structural bindings

`atmospheres:bind {profile,scope,priority?,blendBlocks?}` links a profile during initialization. Priority defaults
to zero within ±1000000; blend distance is 0..256 blocks.

| Scope | Fields |
| --- | --- |
| `dimension` | `{type="dimension",key="example:moon"}` or a dimension reference. `id=0`/`-1` selects Overworld/Nether; do not combine `key` and `id`. |
| `biome` | `{type="biome",keys={...},tags={...}}`; at least one namespaced biome key/tag. |
| `region_tag` | `{type="region_tag",tag="myworld:region"}`; registered regional-structure tag. |

Each presentation channel uses the highest active priority group that defines it; equal priorities blend in canonical key order. A fog-only profile preserves lower-priority sky, color tone and audio channels. A partly faded higher
group reveals lower groups, with native presentation underneath. Biome blending samples a fixed neighborhood;
region scopes use structure-piece bounds. Scope queries do not request chunks.

## Temporary layers

`profile:activate {world,scope,priority?,blendBlocks?,durationTicks?,fadeTicks?}` returns a handle. Use a scoped
world from an action/event callback. Temporary scopes are:

- `{type="sphere",center={x=...,y=...,z=...},radius=...}`; positive radius ≤4096.
- `{type="box",min={x=...,y=...,z=...},max={x=...,y=...,z=...}}`; ordered extents ≤8192 per axis.

Optional duration is 1..24000 client ticks; omitted means until closed or the owner/world changes. Fade is 0..1200
ticks, default 20. Client ticks continue while the world is paused.

`handle:close()` is idempotent and fades to the lower layer. `handle:isActive()` reports whether it remains open
and within duration. World changes and owner removal release temporary layers and atmosphere voices. At most 64
temporary layers are active. Dedicated-server activation returns `nil,"no_client"`.

## Query

`atmospheres:getActive(world,x,y,z)` or `getActive(world,position)` returns `{profiles={{key,weight,priority},...}}`, detached from the active
layers. It also returns `channels`, with separate contributor arrays for `fog`, `sky`, `lightTone`, `ambientSound` and `weatherSound`. Coordinates may be fractional. Profiles, bindings and scopes have bounded registration budgets.
