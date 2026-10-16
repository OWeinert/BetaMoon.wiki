# Terrain and generator profiles

[World generation](API-World-Generation) / Terrain

A generator profile selects terrain, biomes, surfaces, carvers and population for an Overworld. Register it during
initialization. New worlds can select a default; an existing world retains its saved profile and generation signature.
Worlds without a saved profile continue using their existing generator.

## Registration and lookup

| Registry | Typed key |
| --- | --- |
| `betamoon.worldgen.terrain.sources` | `namespace:terrain_source/path` |
| `betamoon.worldgen.terrain.profiles` | `namespace:terrain/path` |
| `betamoon.worldgen.generatorProfiles` | `namespace:generator/path` |
| `betamoon.worldgen.populationPolicies` | `namespace:population/path` |

Each registry has `:add(definition)`, `:get(key)` and `:getRequired(key)`. Add returns a reference; get returns nil
for an absent key; getRequired raises an error. References expose `key` and `:getKey()`. Packaged JSON input uses
`:add {path="assets/...json",key?}`; paths are relative to the script package.

## Generator profiles

```lua
local flat = betamoon.worldgen.terrain.sources:add {
    key = "myworld:terrain_source/flat", type = "flat",
    layers = {
        {block="minecraft:block/bedrock", depth=1},
        {block="minecraft:block/dirt", depth=3},
        {block="minecraft:block/grass", depth=1}
    }
}
betamoon.worldgen.generatorProfiles:add {
    key = "myworld:generator/flat", defaultForNewWorlds = true,
    dimensions = {overworld = {
        terrain = flat, surfaces = "none",
        population = {native="none", betamoon={undergroundFeatures=false}}
    }}
}
```

| Profile field | Behavior |
| --- | --- |
| `key` | Required stable generator key. |
| `defaultForNewWorlds` | New-world default candidate; false by default. |
| `priority` | Highest candidate wins; a tie at the highest default priority is an error. |
| `dimensions.overworld` | Required generation settings; this terrain API supports the Overworld. |

| Overworld setting | Behavior |
| --- | --- |
| `terrain` | Source reference/key or inline source declaration. |
| `biomeSource` | Optional [biome source](API-Worldgen-Biomes) reference/key or inline declaration. |
| `surfaces` | `inherit` (default) or `none`. |
| `carvers` | Ordered [carver](API-Worldgen-Materials-and-Carvers) references/inline declarations, at most 32. |
| `population` | Policy reference/key or inline policy; defaults to all native and owned stages. |
| `spawn` | Defaults to `{mode="surface",requireSafeGround=true}`. |
| `heightOutputs` | Up to 32 named authored X/Z [fields](API-Worldgen-Spatial-Fields). |
| `placementHeightmap` | `world_surface`, `solid_surface`, `ocean_floor` or `fluid_surface`. |
| `features`, `structures` | Optional `{include,exclude,includeTags,excludeTags}` string arrays. Exclusions win; keys are canonical feature/placement/structure keys. |

An open world retains its generation definition. An incompatible edit is rejected when reopening its save;
restore matching definitions or a consistent world backup. Changing a default candidate's priority does not
change its terrain definition. Script refreshes do not rewrite existing chunks.

Safe spawn selection has a fixed search bound. A void world needs an explicit platform, suitable terrain, or a
deliberate `spawn.requireSafeGround=false`. The [original-spawn anchor](API-Worldgen-Spatial-Fields#anchors) remains
fixed when the current spawn changes. Original-spawn-dependent biome selection requires an owned source.

## Raw block states

Block values accept numeric IDs, canonical custom keys, native names such as `minecraft:block/stone`, block
references, or `{block,metadata?,state?}`. Metadata is 0..15; custom state properties use the block's declared
state schema. Air uses metadata zero. Raw terrain cannot create blocks requiring tile entities.

## Source types

Owned sources use Y=0..127. `minY`/`maxY` narrow the range.

| Type | Fields |
| --- | --- |
| `native` | Retains native terrain, native surface replacement and native caves. Population is independent. |
| `void` | Air; optional `spawnPlatform={block,size,y}`. |
| `flat` | Required `layers={{block,depth,metadata?,state?},...}` stacked upward from minY; optional `above`. |
| `heightmap` | Required X/Z `height`; optional `solid`/`material`, `seaLevel`, `fluid`, `air` and floor settings. |
| `density` | Required `density`; `solidWhen="positive"`; optional `cell`, `material`, `fluid`, `air`, `preliminarySurface` and floor settings. |
| `beta_compatible` | Optional `preset="vanilla_beta"`, `baseHeight`, `heightScale`, `detailScale`, `seaLevel`, materials and preliminary surface. |
| `profile_map` | Required `entries`; optional `fallback`, `blendWidth`, materials, sea level and floor settings. |
| `compose` | Required `children={{source,operation?,mask?,min?,max?},...}`, at most 8. |

Height values remain fractional through evaluation and are floored once for inclusive solid filling. Empty cells
fill through inclusive sea level. Fluid levels are numbers or X/Z expressions bounded in -1..127; -1 means no fill.
Default solid is stone, fluid is still water, air is air. `floorHeight=-1` disables the floor; otherwise inclusive
floor Y is 0..127 and `floorMaterial` defaults to bedrock.

Positive density is solid; exact zero is empty. `cell={x=4,y=8,z=4}` is the default interpolation grid; sizes are
powers of two in 1..16. Fluid can use `{level=expression,material=blockState}`. Supply X/Z `preliminarySurface`
when material rules require surface depth or slope. Occupancy conditions see the complete source shape before
carvers and profile surfaces.

The Beta basis defaults to base height 68, height scale 1, detail scale 1 and sea level 63. Height scale is (0,8],
detail scale 0..8. Its fixed default raw basis matches Beta terrain before surfaces and caves. Parameter changes
produce customized Beta-shaped terrain. The profile selects the intended surfaces and carvers afterward.

Composition operations are `replace`, `union`, `intersection` and `subtract`. The first defaults to replace;
following layers to union. Union takes non-air child cells, intersection retains existing cells where the child
is occupied, and subtraction clears matching cells. An optional scalar mask selects cells within min/max bounds.
Child metadata is retained.

## Height-envelope profiles

`terrain.profiles:add {key,dimension?,baseHeight,layers?,heightClamp?,surfaceSlopeLimit?}`

Base height and integer clamp bounds are in 1..126. Dimension defaults to overworld. Up to eight ordered layers
preserve fractional height until filling:

| Layer | Fields |
| --- | --- |
| `noise` | Unique `key`, `scale` ≥16 blocks, `amplitude` with magnitude ≤64, optional `salt`; adds noise. |
| `ridge` | Same settings; adds a ridge-shaped contribution. |
| `valley` | Same settings; subtracts a ridge-shaped contribution. |
| `terrace` | Unique `key`, `stepHeight` 1..32, `blend` 0..1 toward the unquantized envelope. |

Noise/ridge/valley layers can add a `fieldCurve` X/Z expression bounded within -4..4 to multiply their contribution.
`surfaceSlopeLimit` is a positive diagnostic threshold.

A profile-map entry is `{profile,biomes?,spatial?,weight?}`. Biome filters have include/exclude keys and tags.
Weight is (0,1024]. Fallback is a height-profile key or `vanilla` for a Beta envelope. Blend width is 0..256;
positive widths smoothly blend envelopes on a stable grid independent of chunk boundaries. Zero allows sharp edges.

## Population and stages

`populationPolicies:add {key,native?,betamoon?}`

Native population is `all` (default), `none`, or boolean flags: `lakes`, `dungeons`, `clay`, `ores`, `trees`,
`vegetation`, `springs`, `snow`, `animals`. Unspecified flags are enabled. Granular flags require the native Beta chunk provider; replacement providers can use `all` or `none`. Animals controls native natural spawning;
none skips native population and native natural spawning.

The betamoon table independently enables `undergroundStructures`, `undergroundFeatures`, `surfaceStructures`,
`surfaceFeatures`, `vegetation`, `entities`, `postProcess`, all true by default. Placements execute in that order.
Entities controls custom natural spawning. Regional structures explicitly select their structure stage.
Other installed mods retain their population callbacks.

## Sampling and diagnostics

| Call | Detached result |
| --- | --- |
| `source:sample(world,x,z)` | `{height,sourceKey,signature}`; profile maps add `profiles={{key,weight},...}`. |
| `heightProfile:sample(world,x,z)` | `{height,profileKey,signature}`. |
| `generatorProfiles:getSelected(world)` | Saved generator reference, or nil for a world without one. |
| `generator:describe()` | `{key,owner,signature,nativeTerrain,surfaces,carvers,stages,stagePolicy,nativeCategories,contentFilters,dependencies}`. |
| `generator:sampleHeightOutput(world,name,x,z)` | Authored value; `nil,"unknown_output"` when absent. |
| `generator:previewChunk(world,chunkX,chunkZ)` | Raw chunk report without loading or publishing a chunk. |

Source previews expose an authored envelope where available. Density without a preliminary surface and the Beta basis derive a solid height; composition derives its highest non-air height. Generator previews include carvers/surfaces, material counts by
`ID:metadata`, timings and a raw block/metadata hash. Heightmaps are Z-major arrays of 256 entries named
world_surface, ocean_floor, fluid_surface and motion_blocking; empty height is -1. Reports are before population.

Native delegation returns `nil,"native_preview_unavailable"` for a raw preview. Queries require a scoped world
from an action/event callback, integer world/chunk coordinates, and the Overworld. Placements select an authored
height output with `{type="authored",output="name",offset=0}`.

### Bounded bands and Beta overrides

A `heightmap` source may specify `ceiling` alongside `height`: with `inside = "between"` (default), blocks between the lower envelope (rounded up) and upper envelope (rounded down) use `solid`/`material`. With `inside = "outside"`, the solid material fills below the lower envelope and above the upper envelope. The unoccupied region uses the configured fluid or air. Crossing envelopes produce an empty interior band. Both envelopes must be X/Z-only.

A `beta_compatible` source may provide `noise = {continental = field, erosion = field}`. Each override must be X/Z-only and bounded in -1..1. Omitting these fields preserves the native Beta basis.

### CSV exports

`profile:exportChunk(world, chunkX, chunkZ)` exports the raw preview's heightmaps, hash and signature to BetaMoon's debug directory and returns its file path. It has the same preview limitations as `previewChunk`.

Generator profiles currently apply to the Overworld in local gameplay. Existing worlds without a saved generator choice retain native generation. A saved profile with missing or changed dependencies prevents opening the world; restore matching definitions or a consistent backup. Reloaded generation declarations apply to subsequently opened worlds; an open world retains its selected terrain and population catalogs.

Height-profile `sample` results include `slope` and `slopeLimitExceeded`. The optional `surfaceSlopeLimit` is a diagnostic threshold; it does not reshape terrain.

Nested source layers, profile-map profiles/fallbacks, carvers and generator biome sources may be inline declaration tables or registered references. Inline declarations do not need a key. Material rules allow up to 256 expanded nodes and 2,048 estimated operations per occupied cell.

Generation compatibility includes the population catalog (feature/placement/structure declarations, structure contents, legacy ore settings, and referenced structure-loot definitions). Changes to these definitions require matching saved-world generation settings before reopening the world. Atmosphere profiles remain independent of this compatibility check.

Procedural Lua features should use their provided seeded random source and avoid mutable external state. Their callback-owning package code participates in generation compatibility, so edits to that package may require restoring matching code before reopening a generated world.
