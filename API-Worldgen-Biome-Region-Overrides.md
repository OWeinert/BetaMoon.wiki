# Biome and region generation overrides

[World generation](API-World-Generation) / [Terrain](API-Worldgen-Terrain) / Biome and region overrides

`betamoon.worldgen.terrain.overrides` registers optional packages that players can enable in **Generation Settings...**
while keeping **Minecraft** as the base generator. A package can target an existing biome, a coordinate region,
or both. It does not change the biome's identity, weather, colors, or spawns. Registration belongs in mod
initialization. The same API can target a compatible custom Overworld generator preset.

## Registration

```lua
local mountains = betamoon.worldgen.terrain.sources:add {
    key = "example:terrain_source/mountain_plains", type = "heightmap",
    height = 94, seaLevel = 63, solid = "minecraft:block/stone"
}
local caves = betamoon.worldgen.carvers:add {
    key = "example:carver/mountain_caves", type = "tunnel",
    probability = 0.8, count = 2, minY = 12, maxY = 100,
    radius = 3, verticalRadius = 3, length = 48, avoidFluids = true
}
betamoon.worldgen.terrain.overrides:add {
    key = "example:terrain_override/mountain_plains",
    displayName = "Mountain Plains",
    bases = {"minecraft"},
    biomes = {include = {"Plains"}},
    blend = {width = 48, side = "inside"},
    terrain = {mode = "replace", source = mountains},
    carvers = {mode = "add", entries = {caves}}
}
```

The new world starts with this package disabled. Enabling it in Generation Settings changes matching newly
generated columns; Plains remains Plains. An existing world's selected packages and their order are saved. Newly
registered packages stay disabled in that world, and editing or removing an enabled package requires restoring
the matching declaration before opening the world. Existing chunks are not regenerated.

`overrides:add(definition)` returns a reference with `key` and `:getKey()`. `overrides:get(key)` returns the
reference or nil; `:getRequired(key)` raises an error for an absent key. Keys use
`namespace:terrain_override/path`. Packaged JSON can be added with `{path="assets/...json",key?}`.

| Field | Behavior |
| --- | --- |
| `key` | Required stable key. |
| `displayName` | Optional Generation Settings label; defaults to `key`. |
| `bases` | Required list of 1–32 values: `"minecraft"` and/or registered `namespace:generator/path` keys with an Overworld base. |
| `biomes` | Optional `include`, `exclude`, `includeTags`, `excludeTags` arrays. Names such as `"Plains"` and canonical biome keys are accepted; exclusions win. |
| `region` | Optional inclusive `minX`, `maxX`, `minZ`, `maxZ` bounds and/or `selector` using a [spatial selector](API-Worldgen-Spatial-Fields). Bounds default to the world limit. Original-spawn-dependent selectors are unavailable here. |
| `blend` | Optional `{width=0..256,side="inside"|"both"}`; defaults to zero width and `inside`. |
| `priority`, `before`, `after` | Optional integer priority in -1000..1000 and arrays of canonical override keys for explicit ordering. Lower priority runs first unless an explicit dependency changes the order. |

Biome and region restrictions intersect. At zero blend width the target edge is sharp. With `inside`, the
transition stays within the matching region; with `both`, it can affect columns outside that region within the
chosen width. The influence is sampled from saved biome selection and seed-based fields without loading neighbor
chunks. At intermediate influence, deterministic 4×4 column cells select the package; block states are never
fractional. Caves and materials can therefore have a stepped transition. At zero influence the base raw output
is unchanged; at full influence the package applies. Use `:inspect` or `:inspectChunk` to see narrow targets and
transition coverage.

## Generation channels

Every channel is optional; omitted channels inherit the base. At least one channel must do something.

| Channel | Fields | Behavior |
| --- | --- | --- |
| Terrain | `terrain={mode="replace",source=source}` | Replaces selected raw columns with a registered, owned [source](API-Worldgen-Terrain#source-types). The source can provide height, density, materials and fluid level/material. |
| Materials | `materials={mode="add"|"replace",rule=rule}` | Applies a [material rule](API-Worldgen-Materials-and-Carvers) before carvers/surfaces. `add` targets stone; `replace` targets non-air except bedrock. A nil rule result keeps the current cell. Rules needing a slope envelope are unavailable. |
| Carvers | `carvers={mode="add"|"replace"|"none",entries={...}}` | Adds registered [carvers](API-Worldgen-Materials-and-Carvers), replaces inherited caves, or disables them in selected columns. `add`/`replace` require at least one entry. |
| Surfaces | `surfaces={mode="replace",surface=rule}` or `{mode="none"}` | Replaces the inherited surface with a registered [surface](API-Worldgen-Surfaces), or leaves raw terrain unsurfaced in selected columns. Replacement surfaces run after carving. |
| Population | `population={disableNative={...},disablePlacements={...}}` | Suppresses listed native categories or keyed placements/regional structures when their origin is selected. |

The population categories are `lakes`, `dungeons`, `clay`, `ores`, `trees`, `vegetation`, `springs`, and `snow`.
Native animal spawning cannot be region filtered by this API. Placement keys use `namespace:placement/path` and
regional structure keys use `namespace:structure/path`. A world-level disabled category, stage, parent switch,
or placement cannot be enabled by a package. A feature whose origin is inside the target may extend beyond it.

Overlapping packages compose in saved order. Equal-priority packages that may overlap and both edit terrain or
materials, both edit surfaces, or combine cave replacement/disabling with another cave operation need distinct
priority or explicit `before`/`after` ordering. Cyclic
ordering is rejected. Positive blend widths may extend the area where packages overlap. Definitions have bounded
channel and work limits; invalid or unsupported declarations fail during registration or world activation.

## Read-only diagnostics

`overrides:inspect(world,x,z)` returns `{preset,biome,x,z,packages}`. Each package entry includes its key,
label, enabled state, reason, influence in 0..1, deterministic selected state, one-based order, channels, and
signature. Reasons include `not_in_save`, `disabled_by_player`, `disabled_by_parent`, `outside_target`, and
`active`. `active` with `selected=false` means that this transition cell did not receive the package.

`overrides:inspectChunk(world,chunkX,chunkZ)` returns `{preset,chunkX,chunkZ,packages}`. Each package entry
includes the order and signature, minimum/maximum influence, and counts of influenced and selected columns.
Both calls are detached reports; they do not generate or publish chunks. X/Z arguments are exact integers.
Each call also accepts a named `{x,z}` position table in place of the separate coordinates. `inspectChunk`
uses chunk indices; `inspect` uses block coordinates.
