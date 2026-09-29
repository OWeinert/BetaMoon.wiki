# Regional structures

[Lua API](API-Documentation) / [World generation](API-World-Generation) / Regional structures

Regional structures combine local templates into deterministic multi-chunk structures whose selected layouts persist with the world.

## betamoon.worldgen.structures:addRegional(definition)

Returns a regional structure reference. Keys normalize to `namespace:structure/path`. `getRegional` returns `nil` when absent; `getRegionalRequired` raises an error.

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
    site = "land_surface",
    siteSearch = { attempts = 8, radius = 7 },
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

### Field definitions

| Field | Default / behavior |
| --- | --- |
| `key` | Required stable key. |
| `start` | Required local structure reference/key used as the root piece. |
| `dimensions` | `overworld`; accepts one dimension or a list containing `overworld`/`minecraft:overworld` and `nether`/`minecraft:nether`. |
| `spacing` | `32`; random-spread region size in chunks, from 2 through 512. |
| `separation` | `8` or `spacing - 1`, whichever is smaller; from 0 through `spacing - 1`. |
| `salt` | `0`; stable extra seed input. |
| `height` | `{ type = "surface", offset = 0 }`; also a fixed integer or `{ type = "fixed", value = y }`. |
| `site` | Optional footprint-aware profile applied to the root and child pieces; see [structure terrain placement](API-Worldgen-Structure-Terrain). |
| `siteSearch` | Optional bounded same-chunk fallback `{ attempts = 1..32, radius = 0..7 }`. Omitted by default. |
| `connectorVerticalTolerance` | `0`, from 0 through 16; allowed vertical terrain-fit shift for child pieces. |
| `pieces` | Weighted `{ pool, structure, weight = 1 }` entries selected for matching open connectors. May be omitted for a root-only structure. |
| `maxDepth` | `4`, from 0 through 16. |
| `maxPieces` | `32`, from 1 through 128, including the root. |
| `maxDistance` | `128` blocks, from 16 through 512 and no greater than `spacing * 16`. |
| `terminationChance` | `0.2`; independent chance from 0 through 1 to close each connector. |
| `markers` | Optional `{ entities = boolean, loot = boolean }` post-placement passes. Both are false by default. |

A `connector` marker names a pool and an outward horizontal direction. A candidate connector must use the same pool and face the opposite direction after rotation. BetaMoon tries weighted candidates and rotations, rejecting pieces whose template bounds overlap an existing piece, fail their terrain/site policy, exceed connector vertical tolerance, or exceed the declared distance, depth, or piece limits.

```json
{ "pos": [6, 0, 4], "name": "connector", "value": { "pool": "road", "facing": "east" } }
```

Optional `entity` markers spawn registered BetaMoon entity types. A string is the entity key; an object may also set `yaw` and `pitch`. Piece transforms rotate or mirror the yaw. Optional `loot` markers target an inventory tile at their position. They accept one item entry or an `items` list; occupied slots are preserved.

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

Each intersecting chunk slice validates before its blocks commit. A failed block slice makes no block changes and is eligible for recovery when the chunk loads again. Entity and loot markers run afterward; marker errors appear in diagnostics and are not retried automatically. Generation never loads neighboring chunks.

The world saves each chosen start, piece layout, resolved terrain origin and mutations, transform, seed, placement-policy signature, and completed chunk slice. Existing plans therefore keep their layout and terrain preparation across restarts. Their templates, processors, terrain policy, and regional placement policy are signature-locked: changing one pauses unfinished slices with a `definition_changed` rejection instead of mixing two definitions. Restore the matching definition to resume the saved plan; new starts use the current definitions.

## regional:locate(world, x, z, maxRegions)

Available on an authoritative action-world handle. It returns the nearest candidate within the requested region radius (`32` by default, maximum `128`) as `{ x, y, z, chunkX, chunkZ, generated }`. `y` is `nil` until that start has been planned, and `generated` reports whether the plan is already saved. It does not generate or load terrain.

The World content debug export includes `worldgen_regional_structures.txt` with distribution settings, limits, completed or recovered chunk counts, block totals, rejection reasons, and disabled state.

**Example:** [regional structures package](https://github.com/OWeinert/BetaMoon/tree/main/examples/03_adv_19_regional_structures).
