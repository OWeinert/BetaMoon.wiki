# Terrain and generator profiles

[World generation](API-World-Generation) / Terrain

A generator profile selects terrain, biomes, surfaces, carvers and population for an Overworld or custom
[dimension](API-Dimensions). Register it during initialization. Players choose an Overworld profile in Create World;
an existing world retains its saved selection.
Worlds without a saved profile continue using their existing generator.

## Registration and lookup

| Registry | Typed key |
| --- | --- |
| `betamoon.worldgen.terrain.sources` | `namespace:terrain_source/path` |
| `betamoon.worldgen.terrain.profiles` | `namespace:terrain/path` |
| `betamoon.worldgen.terrain.overrides` | `namespace:terrain_override/path` |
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
    key = "myworld:generator/flat", displayName = "Flat grassland",
    dimensions = {overworld = {
        terrain = flat, surfaces = "none",
        population = {native="none", betamoon={undergroundFeatures=false}}
    }}
}
```

| Profile field | Behavior |
| --- | --- |
| `key` | Required stable generator key. |
| `displayName` | Optional name shown in Create World; defaults to the canonical key. |
| `dimensions.overworld` | Required reusable generation recipe; selects Overworld generation or a custom [dimension](API-Dimensions) recipe. |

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
restore matching definitions or a consistent world backup. Script refreshes do not rewrite existing chunks.

Safe spawn selection has a fixed search bound. A void world needs an explicit platform, suitable terrain, or a
deliberate `spawn.requireSafeGround=false`. The [original-spawn anchor](API-Worldgen-Spatial-Fields#anchors) remains
fixed when the current spawn changes. Original-spawn-dependent biome selection requires an owned source.

## Choosing generation for a world

Create World starts with **World Generation: Minecraft**. Left-click the button to cycle forward through registered profiles;
right-click to cycle backward. Both directions wrap around the list.
Minecraft uses the native base generator with the ordinary defaults of installed generation content.

**Generation Settings...** opens a searchable list of native categories, generation stages, registered ore/feature
placements, regional structures and eligible biomes for the Overworld. Click category or parent names to
expand or collapse their children; the right-hand chevron points down when open and up when closed. Click
the separate checkbox on the left to toggle an entry. Search reveals matching entries inside closed sections.
Native ores are one aggregate choice; registered ore placements have individual choices.
Reusable feature templates and structure pieces are not separate generation switches.

Nether- and Sky-based presets offer a single **Minecraft population** switch because their native generation
supports all or none of its decoration. Their custom ore/structure switches affect registered BetaMoon content.
Without an explicit biome source, these presets retain their native Hell/Sky biome.

- **Done** retains this visit's edits. **Cancel** or Escape discards them.
- **Reset to Preset** restores the selected preset's baseline; choose Done to retain the reset.
- A yellow `*` marks a preset whose choices differ from its baseline. Cycling away and back preserves each draft.
- Disabling a parent greys out its children and preserves their checkmarks. A disabled parent always disables
  generation of its children, including checked ones.
- Fixed biomes and explicit fallback biomes are locked when required by the profile. Keep at least one eligible
  biome enabled. Disabled climate biomes are replaced deterministically by the nearest enabled climate choice;
  the same selection is used for terrain generation and later biome queries.

Tab/Shift+Tab moves between controls. In the settings list, Up/Down, Page Up/Page Down and Home/End navigate;
Space toggles available checkboxes; Enter expands or collapses parent rows; Left/Right closes or opens them.
The mouse wheel scrolls the list.

Returning to world selection discards all drafts. Creating the world saves only its selected preset and resolved
choices. Later loads restore these choices before generation; newly registered placements do not automatically
join that save. Changes affect generation in new worlds, not existing chunks. Existing saves retain their saved
profile or native generator. A missing generator opens a warning listing missing content. Cancel returns to
world selection. **Load Anyway** opens a confirmation: Cancel closes it; Yes loads with Minecraft generation
for that session. The saved profile and settings remain unchanged. Restore the missing definitions and reopen
the world to resume the selected generator. Newly generated Minecraft chunks remain saved and may meet the
original terrain at visible boundaries. Consider backing up the world first. Corrupt records and incompatible
content still require matching definitions or a consistent backup.

Custom generator profiles and eligible declarations accept optional `displayName`. If omitted, the UI uses their
canonical key; native entries use Minecraft's names. Changing a display label does not change generation identity.

Independent [biome and region overrides](API-Worldgen-Biome-Region-Overrides) appear as optional Generation
Settings packages for compatible presets, including Minecraft. They can alter selected raw terrain, materials,
caves, surfaces and population without changing the biome identity or requiring a generator profile.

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
`vegetation`, `springs`, `snow`, `animals`. Unspecified flags are enabled. Per-feature native flags require Minecraft's
Overworld generator; other native families and replacement generators accept `all` or `none`. Animals controls native natural spawning;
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
| `generatorProfiles:getSelected(world)` | Active generator reference, or nil without one or during confirmed Minecraft fallback. |
| `generator:describe()` | `{key,owner,signature,nativeTerrain,surfaces,carvers,stages,stagePolicy,nativeCategories,contentFilters,dependencies}`. |
| `generator:sampleHeightOutput(world,name,x,z)` | Authored value; `nil,"unknown_output"` when absent. |
| `generator:previewChunk(world,chunkX,chunkZ)` | Raw chunk report without loading or publishing a chunk. |
| `terrain.overrides:inspect(world,x,z)` | Selected packages, base biome, influence and reasons at a block position. |
| `terrain.overrides:inspectChunk(world,chunkX,chunkZ)` | Package order and influence/selected counts for a chunk. |

Each X/Z query also accepts one named `{x,z}` or full `{x,y,z}` position table in place of the separate coordinates; Y is ignored. For `previewChunk` and `exportChunk`, X/Z are chunk indices. For `sample` and `sampleHeightOutput`, they are block coordinates. All remain exact integers.

Source previews expose an authored envelope where available. Density without a preliminary surface and the Beta basis derive a solid height; composition derives its highest non-air height. Generator previews include carvers/surfaces, material counts by
`ID:metadata`, timings and a raw block/metadata hash. Heightmaps are Z-major arrays of 256 entries named
world_surface, ocean_floor, fluid_surface and motion_blocking; empty height is -1. Reports are before population.

Native delegation returns `nil,"native_preview_unavailable"` for a raw preview. Queries require a scoped world
from an action/event callback and integer world/chunk coordinates. Placements select an authored
height output with `{type="authored",output="name",offset=0}`.

### Bounded bands and Beta overrides

A `heightmap` source may specify `ceiling` alongside `height`: with `inside = "between"` (default), blocks between the lower envelope (rounded up) and upper envelope (rounded down) use `solid`/`material`. With `inside = "outside"`, the solid material fills below the lower envelope and above the upper envelope. The unoccupied region uses the configured fluid or air. Crossing envelopes produce an empty interior band. Both envelopes must be X/Z-only.

A `beta_compatible` source may provide `noise = {continental = field, erosion = field}`. Each override must be X/Z-only and bounded in -1..1. Omitting these fields preserves the native Beta basis.

### CSV exports

`profile:exportChunk(world, chunkX, chunkZ)` exports the raw preview's heightmaps, hash and signature to BetaMoon's debug directory and returns its file path. It has the same preview limitations as `previewChunk`.

Reloaded generation declarations apply when a world is next opened. An open world retains its selected terrain,
biomes and population settings.

Height-profile `sample` results include `slope` and `slopeLimitExceeded`. The optional `surfaceSlopeLimit` is a diagnostic threshold; it does not reshape terrain.

Nested source layers, profile-map profiles/fallbacks, carvers and generator biome sources may be inline declaration tables or registered references. Inline declarations do not need a key. Material rules allow up to 256 expanded nodes and 2,048 estimated operations per occupied cell.

Generation compatibility includes feature, placement and structure declarations, structure contents, ore settings
and referenced structure-loot definitions. Changes to these definitions require matching saved-world generation
settings before reopening the world. Atmosphere profiles remain independent of this compatibility check.

**Examples:** [Rolling Meadows](https://github.com/OWeinert/BetaMoon/tree/feature/0.11-pre-1.0/examples/03_adv_17_rolling_meadows) introduces an owned JSON terrain preset; [Hollow Marches](https://github.com/OWeinert/BetaMoon/tree/feature/0.11-pre-1.0/examples/03_adv_20_hollow_marches) combines blended height profiles, material strata, spatial biomes, cave sheets, authored heights and raw preview exports.

## Generator families for dimensions

`dimensions.overworld.nativeBase` accepts `overworld` (default), `nether` or `sky`. It selects the native terrain/
population family used by native-backed sources in that recipe. Hell/Sky native population supports all or none,
and its climate remains the corresponding native family climate. Other custom terrain stages remain available.
Environment rules are chosen separately in the [dimension declaration](API-Dimensions#environment).

Use `{type="profile",profile=referenceOrKey}` in a dimension's `generator` field to reuse a registered profile.
`generatorProfiles:getSelected(world)` reports that world's authored profile, or nil for builtins/temporary Minecraft fallback.
