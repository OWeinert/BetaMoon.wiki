# Trees and local structures

[Lua API](API-Documentation) / [World generation](API-World-Generation) / Trees and local structures

Trees and local structures are reusable features that can be scheduled by placements or placed directly from an authoritative callback.

## betamoon.worldgen.trees:add(definition)

Returns a feature reference. Tree keys normalize to `namespace:tree/path`; `get` and `getRequired` look them up. A tree can be scheduled by an ordinary placement or placed directly by a sapling callback, so both paths use the same validation and atomic commit.

Vanilla-adapter trees use `generator = "normal"`, `"big"`, or `"taiga"`. Optional `trunk`, `leaves`, `trunkMetadata`, and `leavesMetadata` substitute their blocks without changing global Minecraft block values.

```lua
local paleTree = betamoon.worldgen.trees:add {
    key = "mymod:pale_tree",
    generator = "normal",
    trunk = paleLog,
    leaves = paleLeaves,
    ground = { 2, 3 }
}
```

Procedural trees use bounded trunk, branch, and canopy definitions:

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

Canopy shapes are `sphere`, `layered_disk`, `cone`, and `clustered_sphere`. Trunk height is 1–24, trunk radius is 1–2, canopy radius is 1–8, and all probabilities are validated. A blocked trunk, branch, or canopy rejects the whole tree before any block changes.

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

Structure references must publish successfully with the tree. `mirror` is also accepted. A direct placement's explicit rotation or mirror overrides the tree defaults.

## betamoon.worldgen.structures:add(definition)

Loads and validates a local gameplay template, then returns a feature reference. Structure keys normalize to `namespace:structure/path`. `get` returns `nil` when absent and `getRequired` raises an error.

```lua
local shrine = betamoon.worldgen.structures:add {
    key = "mymod:shrine",
    rotation = "random_horizontal",
    terrain = {
        mode = "foundation",
        surface = "solid_surface",
        maxSlope = 3,
        maxFoundationDepth = 6
    },
    processors = {
        decay = 0.08,
        tileCollision = "preserve",
        replaceOnly = { 0, 2, 3, 12, 13 }
    }
}
```

### Field definitions

| Field | Default / behavior |
| --- | --- |
| `key` | Required stable key. |
| `path` | `assets/<namespace>/worldgen/structures/<key-path>.json`. A custom path must remain below the package `assets/` root. |
| `rotation` | `none`; also `clockwise_90`, `clockwise_180`, `counterclockwise_90`, `random_horizontal`/`random`. |
| `mirror` | `none`; also `left_right`, `front_back`, or `random`. |
| `processors` | Optional fixed-order placement policies described below. |
| `terrain` | Optional terrain fitting and preparation policy. Omit it for exact placement; see [structure terrain placement](API-Worldgen-Structure-Terrain). |

Structure files are gameplay data inside a directory or ZIP mod. They are separate from visual model assets and are not resolved through texture-pack `bm_assets/` overrides. Input is strict UTF-8 JSON, limited to 4 MiB. Local templates can plan at most 8192 block changes within radius 32 and never load chunks.

## Structure template JSON

The initial format uses readable coordinate records. `size`, `origin`, palette indexes, and every block position are zero-based. `origin` is the pivot placed at the target coordinates.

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
    { "pos": [3, 1, 4], "name": "tile_data", "value": { "loot": "mymod:ruin" } },
    { "pos": [1, 0, 1], "name": "terrain_support" }
  ]
}
```

Palette `block` values may be numeric IDs or registered lookup names; `meta` is 0–15. A palette entry may instead contain weighted `variants`, chosen deterministically for each placement. `data` initializes declared fields on a BetaMoon tile after its block exists. The `tile_data` and `data` marker names merge object values into tile data at that block. Terrain markers define transformed support, clearance, ignored, and conforming cells; see [template terrain markers](API-Worldgen-Structure-Terrain#template-terrain-markers). Duplicate block positions, unknown blocks, invalid palette indexes, or out-of-size coordinates reject the template at publication.

## Structure processors and transforms

Processors run in a stable order: choose a palette variant, ignore or include air, apply deterministic decay, replace declared block types, enforce `replaceOnly` and tile-collision policy, transform metadata, then initialize tile data.

| Processor field | Behavior |
| --- | --- |
| `includeAir` | False by default. When true, template air clears allowed existing blocks. |
| `replace` | List of `{ from = block, to = block }` substitutions. |
| `decay` | Deterministic skip probability from 0 through 1. |
| `replaceOnly` | Existing blocks allowed to be changed; any other target rejects the whole plan. |
| `tileCollision` | `reject` by default, or `preserve` to skip existing tile positions. |
| `unknownMetadata` | `reject` by default, or `preserve` for blocks with nonzero metadata and no adapter. |
| `metadataTransforms` | Custom block metadata maps; see below. |

Built-in horizontal metadata adapters cover stairs, doors, rails, torches, ladders, levers, buttons, beds, furnaces, wall and standing signs, dispensers, and pumpkins. A custom adapter entry names a block and may supply `clockwise`, `leftRight`, and `frontBack`; each supplied list must contain exactly 16 output values for input metadata 0–15. Omitted lists preserve metadata for that operation. Mirroring is applied before quarter-turn rotation.

Coordinate rotation without a safe metadata result never happens silently under the default policy. Tile data is installed only for a registered BetaMoon tile block; invalid fields reject and roll back the placement.

## betamoon.worldgen.structures:export(world, minX, minY, minZ, maxX, maxY, maxZ, options)

Captures a loaded cuboid from an authoritative callback and returns readable `betamoon_structure` JSON. It does not write files. Save the returned text under the package's structure-data path during development.

`options.origin` selects the pivot and must be inside the cuboid; it defaults to the minimum corner. `options.includeAir` is false by default. The exporter deduplicates block, metadata, and tile-data palette entries; includes typed BetaMoon tile snapshots; and emits an empty marker list. The cuboid must satisfy local-template size and block budgets, and every intersecting chunk must already be loaded.

**Examples:** [simple tree placement](https://github.com/OWeinert/BetaMoon/blob/main/examples/01_beg_30_simple_tree_placement.lua), [local structure package](https://github.com/OWeinert/BetaMoon/tree/main/examples/03_adv_18_local_structure), and [complete modular worldgen pack](https://github.com/OWeinert/BetaMoon/tree/main/examples/03_adv_20_complete_worldgen_pack).
