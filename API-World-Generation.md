# World generation

[Lua API](API-Documentation) / World generation

Generation changes affect newly generated terrain, not existing chunks.
Feature and placement declarations currently run after vanilla population. The named stages establish deterministic
ordering now and are reserved for more precise population hooks in later releases. Compiled surfaces are the
exception: they run against the raw overworld chunk buffer immediately after vanilla builds its surface. Regional
structures apply only the part of a saved structure plan that intersects the chunk being generated or loaded.

<!-- page-contents -->
<details>
<summary>On this page</summary>

- [Features](#features)
  - [Feature field definitions](#feature-field-definitions)
- [Placements](#placements)
  - [Placement field definitions](#placement-field-definitions)
- [Direct placement](#direct-placement)
- [Trees](#trees)
- [Local structures](#local-structures)
  - [Local structure field definitions](#local-structure-field-definitions)
- [Structure template JSON](#structure-template-json)
- [Structure processors and transforms](#structure-processors-and-transforms)
- [Regional structures](#regional-structures)
  - [Regional structure field definitions](#regional-structure-field-definitions)
- [Structure export](#structure-export)
- [Ore compatibility API](#ore-compatibility-api)
  - [Ore field definitions](#ore-field-definitions)
  - [Ore lookup](#ore-lookup)
  - [Ore reference and overrides](#ore-reference-and-overrides)
- [Surfaces](#surfaces)
  - [Surface field definitions](#surface-field-definitions)
- [Keyed biomes](#keyed-biomes)
  - [Biome field definitions](#biome-field-definitions)
  - [Biome lookup](#biome-lookup)
  - [Biome reference and overrides](#biome-reference-and-overrides)
- [Biome decorators](#biome-decorators)
- [Biome sources](#biome-sources)
- [Legacy biome compatibility](#legacy-biome-compatibility)
- [weather.rain and weather.snow](#weatherrain-and-weathersnow)
- [Vanilla spawn lists](#vanilla-spawn-lists)

</details>

## Features

`betamoon.worldgen.features:add(definition)` compiles a reusable feature and returns a reference. Keys normalize to
`namespace:feature/path`. `get(key)` returns a reference or nil; `getRequired(key)` raises an error when absent.

Common fields are `key` and `type`. Block inputs accept a block ID, block reference, or vanilla block name. Metadata
is 0 by default.

```lua
local clayPatch = betamoon.worldgen.features:add {
    key = "mymod:clay_patch",
    type = "block_patch",
    block = 82,
    radius = 4,
    tries = 32,
    replace = { 12, 13 }
}
```

### Feature field definitions

| Type | Fields |
| --- | --- |
| `ore_vein` | `block`, `size` (1–128), `replace`, optional `metadata` |
| `block_patch` | `block`, optional `radius`, `tries`, `replace`, `metadata` |
| `column` | `block`, `height` integer/range, optional `direction = "down"`, `replace`, `metadata` |
| `disk` | `block`, `radius` integer/range, `replace`, optional `halfHeight`, `metadata` |
| `weighted` | `features = { { feature = ref, weight = n }, ... }`, optional `maxBlocks`, `maxRadius` |
| `sequence` | `features = { ref, ... }`, optional `maxBlocks`, `maxRadius` |
| `no_op` | No additional fields; useful as an explicit disabled target. |

Ranges accept an integer or `{ min = n, max = n }`. A local feature may change at most 8192 blocks within radius 32.
Composite references are validated when a script publishes; unknown references and cycles reject the complete script
publication while the previously active definitions remain in use.

References expose `getKey()` and can be reused by placements, weighted/sequence features, and safe direct actions.

## Placements

`betamoon.worldgen.placements:add(definition)` schedules a feature and returns a placement reference. Keys normalize
to `namespace:placement/path`. Placement references expose `getKey()` and `getFeature()`. The registry also provides
`get` and `getRequired`.

```lua
betamoon.worldgen.placements:add {
    key = "mymod:clay_patch",
    feature = clayPatch,
    stage = "underground_features",
    attempts = { perChunk = 2, extraChance = 0.25 },
    position = { height = { type = "triangular", min = 20, max = 70 } },
    conditions = { ground = { 12, 13 } }
}
```

### Placement field definitions

| Field | Default / behavior |
| --- | --- |
| `key` | Required stable key. |
| `feature` | Required feature reference or key. Tree and structure references are also accepted where available. |
| `stage` | `surface_features`; accepted names: `underground_features`, `surface_features`, `entities`, `post_process`. All currently execute after vanilla population. |
| `dimensions` | `{ "minecraft:overworld" }`; Nether and the short aliases `overworld`, `nether`, `hell`, `both`, `all` are accepted. |
| `attempts` | `1`; integer, range, or `{ perChunk = ..., extraChance = ..., probability = ... }`. `rarity = n` is shorthand for probability `1/n`. |
| `position.height` | Uniform 0–127. See height providers below. |
| `position.horizontal` | `chunk`, or `grid` with `gridSpacing` 1–16. |
| `conditions` | Optional ground, sky, air/fluid and light filters. |
| `biomes` | Optional list, or `{ include = {...}, exclude = {...}, includeTags = {...}, excludeTags = {...} }`. Lists accept display names and keyed biome IDs; tag fields omit the leading `#`. |
| `before`, `after` | Placement references/keys in the same stage. Cycles and cross-stage ordering are rejected. |
| `priority` | `0`; lower values run first after explicit dependencies. |
| `salt` | `0`; additional deterministic seed input. |
| `successLimit` | At most 256 successful attempts. |

Height providers may be a fixed integer or a table with `type`: `uniform`, `triangular`/`normal`, `fixed`, `surface`/
`ocean_floor`, or `ceiling`. Uniform, triangular and ceiling accept `min` and `max`; fixed accepts `value`; surface
accepts `offset`.

Conditions support `ground`, `requireSky`, `air`, `water`, `lava`, `minLight`, and `maxLight`. Each placement receives
an independent deterministic random stream derived from world seed, dimension, stage, chunk, key, and salt. Adding an
unrelated placement does not move existing features.

## Direct placement

Inside an active authoritative callback, `feature:place(world, x, y, z, options)` plans and validates the complete
feature before changing blocks. The world must be the callback's live action-world handle. Coordinates are separate
integers; `y` must be 0–127. `options.seed` supplies an extra deterministic salt.

The result contains `placed`, `blocksChanged`, optional `reason`, and optional `bounds = { min, max }`. Stable
rejection reasons include `blocked`, `out_of_bounds`, `unloaded_chunk`, `invalid_ground`, `protected`,
`budget_exceeded`, and `no_changes`. A failed plan makes no block changes and does not load neighboring chunks.

`feature:preview(world, x, y, z, options)` runs the same compiled generator, random stream, processors and bounds
checks but does not commit its plan. It returns the same result shape. Structure options may set `rotation` and
`mirror`; both place and preview honor them.

## Trees

`betamoon.worldgen.trees:add(definition)` returns a feature reference. Tree keys normalize to
`namespace:tree/path`; `get` and `getRequired` look them up. A tree can be scheduled by an ordinary placement or
placed directly by a sapling callback, so both paths use the same validation and atomic commit.

Vanilla-adapter trees use `generator = "normal"`, `"big"`, or `"taiga"`. Optional `trunk`, `leaves`,
`trunkMetadata`, and `leavesMetadata` substitute their blocks without changing global Minecraft block values.

```lua
local paleTree = betamoon.worldgen.trees:add {
    key = "mymod:pale_tree",
    generator = "normal",
    trunk = paleLog,
    leaves = paleLeaves,
    ground = { 2, 3 }
}
```

Procedural trees use bounded trunk, branch and canopy definitions:

```lua
local silverwood = betamoon.worldgen.trees:add {
    key = "mymod:silverwood",
    trunk = { block = silverLog, height = { min = 6, max = 10 }, radius = 1, bend = 0.12 },
    branches = {
        start = 0.55,
        count = { min = 3, max = 7 },
        length = { min = 2, max = 4 },
        upwardBias = 0.35
    },
    canopy = {
        block = silverLeaves,
        shape = "clustered_sphere",
        radius = { min = 2, max = 4 },
        density = 0.82
    },
    ground = { 2, 3 },
    replace = { 0, 18 }
}
```

Canopy shapes are `sphere`, `layered_disk`, `cone`, and `clustered_sphere`. Trunk height is 1–24, trunk radius is
1–2, canopy radius is 1–8, and all probabilities are validated. A blocked trunk, branch, or canopy rejects the whole
tree before any block changes.

Authored trees reuse structure templates:

```lua
local ancientTree = betamoon.worldgen.trees:add {
    key = "mymod:ancient_tree",
    templates = {
        { structure = "mymod:ancient_tree_a", weight = 3 },
        { structure = "mymod:ancient_tree_b", weight = 1 }
    },
    rotation = "random_horizontal",
    ground = { enchantedSoil }
}
```

Structure references must publish successfully with the tree. `mirror` is also accepted. A direct placement's
explicit rotation/mirror overrides the tree defaults.

## Local structures

`betamoon.worldgen.structures:add(definition)` loads and validates a local gameplay template, then returns a feature
reference. Structure keys normalize to `namespace:structure/path`. `get` returns nil when absent and `getRequired`
raises an error.

```lua
local shrine = betamoon.worldgen.structures:add {
    key = "mymod:shrine",
    rotation = "random_horizontal",
    processors = {
        decay = 0.08,
        tileCollision = "preserve",
        replaceOnly = { 0, 2, 3, 12, 13 }
    }
}
```

### Local structure field definitions

| Field | Default / behavior |
| --- | --- |
| `key` | Required stable key. |
| `path` | `assets/<namespace>/worldgen/structures/<key-path>.json`. A custom path must remain below the package `assets/` root. |
| `rotation` | `none`; also `clockwise_90`, `clockwise_180`, `counterclockwise_90`, `random_horizontal`/`random`. |
| `mirror` | `none`; also `left_right`, `front_back`, or `random`. |
| `processors` | Optional fixed-order placement policies described below. |

Structure files are gameplay data inside a directory or ZIP mod. They are deliberately separate from visual model
assets and are never resolved through texture-pack `bm_assets/` overrides. Input is strict UTF-8 JSON, limited to
4 MiB. Local templates can plan at most 8192 block changes within radius 32 and never load chunks.

## Structure template JSON

The initial format uses readable coordinate records. `size`, `origin`, palette indexes and every block position are
zero-based. `origin` is the pivot placed at the target coordinates.

```json
{
  "format": "betamoon_structure",
  "size": [7, 6, 9],
  "origin": [3, 0, 4],
  "palette": [
    { "block": "minecraft:cobblestone", "meta": 0 },
    { "block": "mymod:locked_chest", "data": { "loot": "mymod:ruin" } },
    {
      "variants": [
        { "block": "minecraft:cobblestone", "weight": 3 },
        { "block": "minecraft:cobblestoneMossy", "weight": 1 }
      ]
    }
  ],
  "blocks": [
    { "pos": [0, 0, 0], "state": 0 },
    { "pos": [3, 1, 4], "state": 1 }
  ],
  "markers": [
    { "pos": [3, 1, 4], "name": "tile_data", "value": { "loot": "mymod:ruin" } }
  ]
}
```

Palette `block` values may be numeric IDs or registered lookup names; `meta` is 0–15. A palette entry may instead
contain weighted `variants`, chosen deterministically for each placement. `data` initializes declared fields on a
BetaMoon tile after its block exists. The `tile_data` and `data` marker names merge object values into tile data at
that block. Regional structures also use `connector`, `entity`, and `loot` markers as described below. Other marker
names are retained but have no effect. Duplicate block positions, unknown blocks, invalid palette indexes, or
out-of-size coordinates reject the template at publication.

## Structure processors and transforms

Processors run in a stable order: choose a palette variant, ignore/include air, apply deterministic decay, replace
declared block types, enforce `replaceOnly` and tile-collision policy, transform metadata, then initialize tile data.

| Processor field | Behavior |
| --- | --- |
| `includeAir` | False by default. When true, template air clears allowed existing blocks. |
| `replace` | List of `{ from = block, to = block }` substitutions. |
| `decay` | Deterministic skip probability from 0 through 1. |
| `replaceOnly` | Existing blocks allowed to be changed; any other target rejects the whole plan. |
| `tileCollision` | `reject` by default, or `preserve` to skip existing tile positions. |
| `unknownMetadata` | `reject` by default, or `preserve` for blocks with nonzero metadata and no adapter. |
| `metadataTransforms` | Custom block metadata maps; see below. |

Built-in horizontal metadata adapters cover stairs, doors, rails, torches, ladders, levers, buttons, beds, furnaces,
wall/standing signs, dispensers, and pumpkins. A custom adapter entry names a block and may supply `clockwise`,
`leftRight`, and `frontBack`; each supplied list must contain exactly 16 output values for input metadata 0–15.
Omitted lists preserve metadata for that operation. Mirroring is applied before quarter-turn rotation.

Coordinate rotation without a safe metadata result never happens silently under the default policy. Tile data is
installed only for a registered BetaMoon tile block; invalid fields reject and roll back the placement.

## Regional structures

`betamoon.worldgen.structures:addRegional(definition)` combines local structure templates into a deterministic
multi-chunk structure and returns a regional structure reference. Keys normalize to `namespace:structure/path`.
`getRegional` returns nil when absent; `getRegionalRequired` raises an error.

```lua
local structures = betamoon.worldgen.structures

local gate = structures:add { key = "mymod:ruins/gate" }
local road = structures:add { key = "mymod:ruins/road" }
local house = structures:add { key = "mymod:ruins/house" }

local ruins = structures:addRegional {
    key = "mymod:ruined_village",
    start = gate,
    spacing = 32,
    separation = 8,
    height = { type = "surface", offset = 0 },
    pieces = {
        { pool = "road", structure = road, weight = 4 },
        { pool = "road", structure = house, weight = 2 }
    },
    maxDepth = 5,
    maxPieces = 40,
    maxDistance = 160,
    terminationChance = 0.2,
    markers = { entities = true, loot = true }
}
```

A `connector` marker names a pool and an outward horizontal direction. A candidate connector must use the same pool
and face the opposite direction after rotation. BetaMoon tries weighted candidates and rotations, rejecting pieces
whose template bounds overlap an existing piece or exceed the declared distance, depth, or piece limits.

```json
{ "pos": [6, 0, 4], "name": "connector", "value": { "pool": "road", "facing": "east" } }
```

Optional `entity` markers spawn registered BetaMoon entity types. A string is the entity key; an object may also set
`yaw` and `pitch`. Piece transforms rotate/mirror the yaw. Optional `loot` markers target an inventory tile at their
position. They accept one item entry or an `items` list; occupied slots are preserved.

```json
[
  { "pos": [3, 1, 4], "name": "entity", "value": { "type": "mymod:guard", "yaw": 90 } },
  { "pos": [2, 1, 2], "name": "loot", "value": {
    "items": [
      { "slot": 0, "item": "minecraft:apple", "count": 2 },
      { "slot": 1, "item": 265, "count": 1, "damage": 0 }
    ]
  } }
]
```

Each intersecting chunk slice validates before its blocks commit. A failed block slice makes no block changes and is
eligible for recovery when the chunk loads again. Entity and loot markers run afterward; marker errors appear in
diagnostics and are not retried automatically. Generation never loads neighboring chunks.

The world saves each chosen start, piece layout, transform, seed, and completed chunk slice. Existing plans therefore
keep their layout across restarts. Their templates and processors are signature-locked: changing a referenced local
template pauses unfinished slices with a `definition_changed` rejection instead of mixing two definitions. Restore
the matching template to resume the saved plan; new starts use the current definitions.

`regional:locate(world, x, z, maxRegions)` is available on an authoritative action-world handle. It returns the
nearest candidate within the requested region radius (`32` by default, maximum `128`) as
`{ x, y, z, chunkX, chunkZ, generated }`. `y` is nil until that start has been planned, and `generated` reports
whether the plan is already saved. It does not generate or load terrain.

The World content debug export includes `worldgen_regional_structures.txt` with distribution settings, limits,
completed/recovered chunk counts, block totals, rejection reasons, and disabled state.

## Structure export

`betamoon.worldgen.structures:export(world, minX, minY, minZ, maxX, maxY, maxZ, options)` captures a loaded cuboid
from an authoritative callback and returns readable `betamoon_structure` JSON. It does not write files. This keeps
package writes explicit: save the returned text under your package's structure-data path during development.

`options.origin` selects the pivot and must be inside the cuboid; it defaults to the minimum corner.
`options.includeAir` is false by default. The exporter deduplicates block/metadata/tile-data palette entries, includes
typed BetaMoon tile snapshots, and emits an empty marker list. The cuboid must satisfy local-template size and block
budgets and every intersecting chunk must already be loaded.

## Ore compatibility API

### betamoon.worldgen.ores:add(definition)

`betamoon.worldgen.ores:add(definition)` remains the simple ore-generation facade. It now returns the generated
placement reference and uses the same deterministic feature/placement engine. The returned reference also supports
lookup, queries, and reversible override layers.

```lua
local copper = betamoon.worldgen.ores:add {
    key = "example:copper_ore",
    block = ore,
    veinsPerChunk = 8,
    veinSize = 6,
    height = { min = 0, max = 60 }
}

local layer = copper:override {
    veinsPerChunk = 5,
    height = { min = 8, max = 48 }
}
```

### Regional structure field definitions

| Field | Default / behavior |
| --- | --- |
| `key` | Required stable key. |
| `start` | Required local structure reference/key used as the root piece. |
| `dimensions` | `overworld`; accepts one dimension or a list containing `overworld`/`minecraft:overworld` and `nether`/`minecraft:nether`. |
| `spacing` | `32`; random-spread region size in chunks, from 2 through 512. |
| `separation` | `8` or `spacing - 1`, whichever is smaller; from 0 through `spacing - 1`. |
| `salt` | `0`; stable extra seed input. |
| `height` | `{ type = "surface", offset = 0 }`; also a fixed integer or `{ type = "fixed", value = y }`. |
| `pieces` | Weighted `{ pool, structure, weight = 1 }` entries selected for matching open connectors. May be omitted for a root-only structure. |
| `maxDepth` | `4`, from 0 through 16. |
| `maxPieces` | `32`, from 1 through 128, including the root. |
| `maxDistance` | `128` blocks, from 16 through 512 and no greater than `spacing * 16`. |
| `terminationChance` | `0.2`; independent chance from 0 through 1 to close each connector. |
| `markers` | Optional `{ entities = boolean, loot = boolean }` post-placement passes. Both are false by default. |

#### Ore field definitions

| Field | Type | Default / requirement |
| --- | --- | --- |
| `block` | block ID or ID-bearing reference/table | Required placed block. |
| `key` | string | Optional stable placement key. Omitted keys receive a private deterministic key. |
| `veinsPerChunk` | integer | Required number of attempts per chunk. |
| `veinSize` | integer | Required vein-generation size parameter; actual shape/count depends on terrain. |
| `height.min` | integer | Required nonnegative lower height. |
| `height.max` | integer | Required upper height, at least min; inclusive. |
| `dimension` | string | `overworld` default; also nether/hell, both/all. |
| `replace` | block ID/reference/table | Optional replacement target; defaults to stone in overworld and netherrack in Nether. |
| `biomes` | list of biome names | Omitted or empty allows all biomes. |
| `salt` | integer | Optional deterministic seed salt. |

Use valid world heights and positive attempt/size values. Invalid height ordering, unknown replacement blocks and invalid biome lists raise errors. No finish/commit method is needed.

### Ore lookup

| Method | Result |
| --- | --- |
| `betamoon.worldgen.ores:get(key)` | Ore reference, or `nil` when the placement key is absent. |
| `betamoon.worldgen.ores:getRequired(key)` | Ore reference; raises an error when absent. |
| `betamoon.worldgen.ores:find(query)` | Result list filtered by optional `key`, `owner`, `enabled`, `block`, and `dimension`. |
| `betamoon.worldgen.ores:first(query)` | First match, or `nil`. |
| `betamoon.worldgen.ores:one(query)` | Sole match, `nil` for none, or an error for multiple matches. |

### Ore reference and overrides

An ore reference is also a placement reference: `getKey()` returns its placement key and `getFeature()` returns the
generated ore feature. Its live fields are `id`, `key`, `owner`, `exists`, `enabled`, `block`, `veinsPerChunk`,
`veinSize`, `height`, `dimension`, `replace`, and `biomes`.

`rule:override(definition)` changes `enabled`, `block`, `veinsPerChunk`, `veinSize`, `height`, `dimension`, `replace`,
or `biomes`. The generated feature and placement are rebuilt together, so changes affect chunks generated afterward.
Calling `remove()` on the returned handle restores the next lower values.

## Surfaces

`betamoon.worldgen.surfaces:add(definition)` compiles a reusable top-to-bottom layer stack and returns a reference.
Surface keys normalize to `namespace:surface/path`; `get` returns nil when absent and `getRequired` raises an error.

```lua
local moonSoil = betamoon.worldgen.surfaces:add {
    key = "mymod:moon_soil",
    replace = { 1, 2, 3, 12, 13 },
    layers = {
        { block = moonGrass, depth = 1 },
        { block = moonDirt, depth = { min = 2, max = 4 } }
    },
    underwaterBlock = moonSand,
    seaLevel = 64
}
```

### Surface field definitions

| Field | Default / behavior |
| --- | --- |
| `key` | Required stable key. |
| `layers` | Required list of 1–16 `{ block = ..., depth = ... }` entries. Depth is an integer or 1–32 range; combined maximum depth is 64. |
| `replace` | Stone, dirt, grass, sand and gravel. A block or list of existing base blocks that may be replaced. |
| `underwaterBlock` | Optional replacement for the first layer when its surface is below `seaLevel`. |
| `seaLevel` | `64`, from 0 through 127. |

Layer depths are sampled deterministically for each column from the world seed, chunk, column and surface key. The
compiled pass writes directly to the current raw overworld chunk; it does not call Lua per block or load neighboring
chunks. Surface block metadata is currently zero. Conditional slope/noise surface pipelines remain future work.

## Keyed biomes

`betamoon.worldgen.biomes:add(definition)` now returns a stable biome reference. A supplied `key` normalizes to
`namespace:biome/path`; `get` and `getRequired` perform keyed lookup. `name` remains the display name and is separate
from identity.

```lua
local moonGrove = betamoon.worldgen.biomes:add {
    key = "mymod:moon_grove",
    name = "Moon Grove",
    basedOn = betamoon.mc.world.biomes.forest,
    tags = { "mymod:forest", "mymod:moon" },
    surface = moonSoil,
    weather = { rain = true }
}

assert(moonGrove:getKey() == "mymod:biome/moon_grove")
```

### Biome field definitions

| Field | Default / behavior |
| --- | --- |
| `key` | Recommended stable key. Omit only for the legacy climate-range facade below. |
| `name` | Required display name. |
| `basedOn` | Optional vanilla biome name to copy before applying overrides. |
| `color`, `foliageColor` | Optional integer colors. |
| `tags` | Up to 64 case-insensitive tags. A leading `#` is optional in the declaration. |
| `surface` | Surface reference/key, or the legacy `{ top, filler, rule }` table. |
| `surfaceRule` | Surface reference/key alias, useful beside legacy `surface.top`/`surface.filler`. |
| `decorator.placements` | Placement references/keys and/or inline placement definitions. See below. |
| `decorators` | Compact alias for `decorator.placements`. |
| `weather` | Omitted inherits initial weather. |
| `spawns` | Vanilla spawn-list overrides; BetaMoon entities use their own `spawning` definition. |

Tags are accepted by placements through `biomes.includeTags`/`excludeTags`. String selectors in `include` and
`exclude` may use a biome display name, a full keyed ID, or `#tag`. BetaMoon natural entity spawn definitions accept
the same three string forms in their `biomes` list.

### Biome lookup

`get` and `getRequired` accept a keyed biome ID. For compatibility, they also accept a biome display name and can
return native biome references. `find`, `first`, and `one` filter references by optional `name`, `owner`, and
`vanilla` fields. `find` returns a result list, `first` returns the first match or `nil`, and `one` raises an error
when more than one biome matches.

### Biome reference and overrides

`getKey()` returns a BetaMoon biome's stable key. A native biome reference returns its display name because native
Beta 1.7.3 biomes do not have BetaMoon keys. Live reference fields include `key`, `name`, `displayName`, `owner`,
`isVanilla`, `isBetaMoon`, `exists`, `color`, `foliageColor`, `surface`, `weather`, `range`, `trees`, and `spawns`.

```lua
local layer = moonGrove:override {
    displayName = "Moonlit Grove",
    weather = { rain = false, snow = true }
}

-- Restore the next lower layer or the original declaration.
layer:remove()
```

`biome:override(definition)` can change the display name, colors, top/filler blocks, weather, spawn lists, and—where
available—BetaMoon climate ranges and legacy tree settings. Identity, tags, compiled surface rules, decorators, and
biome-source membership remain structural. Generation settings affect future chunks; colors and weather may be
visible immediately.

## Biome decorators

A keyed biome uses compiled placement lists for custom tree density. Its native custom-biome tree selector is
disabled even when the decorator list is empty; add tree feature references through placements instead. This avoids
the old hardcoded one-tree-per-chunk behavior.

An inline entry has the same fields as `worldgen.placements:add`, except `key` and `stage` may be omitted. BetaMoon
derives a stable key from the biome and list position, defaults the stage to `surface_features`, and forces the biome
filter to that biome. A referenced placement becomes a decorator template: its feature, sampling, conditions,
ordering and salt are copied into a biome-scoped placement, and the template itself is not generated globally.
This allows one authored placement to be attached to more than one biome without duplicate global generation.

```lua
local groveTrees = betamoon.worldgen.placements:add {
    key = "mymod:grove_trees",
    feature = silverwood,
    attempts = { perChunk = 3, extraChance = 0.25 },
    position = { height = { type = "surface" } },
    conditions = { ground = { 2, 3 }, requireSky = true }
}

local moonGrove = betamoon.worldgen.biomes:add {
    key = "mymod:moon_grove",
    name = "Moon Grove",
    surface = moonSoil,
    tags = { "mymod:forest" },
    decorator = {
        placements = {
            groveTrees,
            { feature = blueFlowerPatch, attempts = 2 }
        }
    }
}
```

Decorator list positions are encoded into their derived keys, so unrelated entries retain list order. As with
ordinary placements, explicit `before`/`after` edges take precedence.

## Biome sources

Biome sources decide where keyed biomes appear, independently of biome identity. `biomeSources:add` returns a
reference; `get` returns nil when absent and `getRequired` raises an error. Set `active = true` to select a source.
When several active sources exist, the highest source `priority` wins; equal winning priorities are rejected instead
of depending on script load order.

### Fixed source

```lua
betamoon.worldgen.biomeSources:add {
    key = "mymod:moon_everywhere",
    type = "fixed",
    biome = moonGrove,
    active = true
}
```

A fixed source selects one registered keyed biome for every vanilla climate-table cell.

### Vanilla-climate source

```lua
betamoon.worldgen.biomeSources:add {
    key = "mymod:moon_climate",
    type = "vanilla_climate",
    active = true,
    entries = {
        {
            biome = moonGrove,
            temperature = { min = 0.35, max = 0.75 },
            humidity = { min = 0.55, max = 1 },
            priority = 10
        }
    }
}
```

`entries` accepts 1–256 records. Temperature and humidity ranges are inclusive and constrained to 0–1. Entry
priority resolves overlaps; equal entry priorities use canonical biome-key order, so output remains deterministic.
Uncovered cells retain vanilla selection. The World content debug export writes `worldgen_biome_sources.txt` with
the selected source plus 64×64 overlap and uncovered-cell counts. It also writes `worldgen_surfaces.txt`; `biomes.txt`
includes keyed identity, tags, surface and decorator counts.

Beta 1.7.3 recomputes biomes instead of storing a biome array in each chunk. Changing an active source can therefore
change future weather, colors, spawn filtering and decoration decisions over existing terrain; it does not rewrite
already generated blocks. Reopen a world after changing structural source assignments.

## Legacy biome compatibility

An unkeyed biome declaration still receives a deterministic private key internally and keeps the existing `range`,
`trees`, top/filler and vanilla spawn-list behavior. Each range accepts `{ min = a, max = b }` or `{ a, b }`, with
0 ≤ min ≤ max ≤ 1. A keyed declaration may temporarily include `range` as a migration aid, but new scripts should
put climate selection in `biomeSources`.

```lua
betamoon.worldgen.biomes:add {
    name = "Gravel Desert",
    basedOn = betamoon.mc.world.biomes.desert,
    surface = { top = 13 },
    range = {
        temperature = { min = 0.95, max = 1 },
        humidity = { min = 0, max = 0.2 }
    },
    trees = { type = betamoon.worldgen.treeModes.none }
}
```

### weather.rain and weather.snow

Boolean flags. Snow wins if both true. A supplied table with neither true creates dry weather. An omitted weather table inherits the initial biome weather.

### Vanilla spawn lists

Each supplied group is a list of `{ entity = ..., weight = ... }`. Empty list clears that group. Entity must resolve to a living entity; prefer a named [entity constant](API-Minecraft-Constants). Weight is a positive integer.

Groups: monsters (monster alias), creatures (creature/animal/animals aliases), water (watercreature/watercreatures aliases).

```lua
spawns = {
    monsters = {},
    creatures = { { entity = betamoon.mc.entities.sheep, weight = 8 } }
}
```

**Existing compatibility examples:** [ores](https://github.com/OWeinert/BetaMoon/blob/main/examples/01_beg_19_ore_generation.lua), [legacy biomes](https://github.com/OWeinert/BetaMoon/blob/main/examples/02_int_05_biome_from_scratch.lua).
