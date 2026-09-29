# Features and placements

[Lua API](API-Documentation) / [World generation](API-World-Generation) / Features and placements

Feature declarations describe reusable terrain changes. Placement declarations schedule those features with deterministic positions, conditions, and ordering. They currently run after vanilla population; the named stages establish deterministic ordering and are reserved for more precise provider hooks in later releases.

## betamoon.worldgen.features:add(definition)

Compiles a reusable feature and returns a reference. Keys normalize to `namespace:feature/path`. `get(key)` returns a reference or `nil`; `getRequired(key)` raises an error when absent.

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

### Field definitions

Common fields are `key` and `type`. Block inputs accept a block ID, block reference, or vanilla block name. Metadata defaults to 0.

| Type | Fields |
| --- | --- |
| `ore_vein` | `block`, `size` (1–128), `replace`, optional `metadata` |
| `block_patch` | `block`, optional `radius`, `tries`, `replace`, `metadata` |
| `column` | `block`, `height` integer/range, optional `direction = "down"`, `replace`, `metadata` |
| `disk` | `block`, `radius` integer/range, `replace`, optional `halfHeight`, `metadata` |
| `weighted` | `features = { { feature = ref, weight = n }, ... }`, optional `maxBlocks`, `maxRadius` |
| `sequence` | `features = { ref, ... }`, optional `maxBlocks`, `maxRadius` |
| `no_op` | No additional fields; useful as an explicit disabled target. |

Ranges accept an integer or `{ min = n, max = n }`. A local feature may change at most 8192 blocks within radius 32. Composite references are validated when a script publishes; unknown references and cycles reject the complete script publication while previously active definitions remain in use.

References expose `getKey()` and can be reused by placements, weighted or sequence features, and safe direct actions.

## betamoon.worldgen.placements:add(definition)

Schedules a feature and returns a placement reference. Keys normalize to `namespace:placement/path`. Placement references expose `getKey()` and `getFeature()`. The registry also provides `get` and `getRequired`.

```lua
betamoon.worldgen.placements:add {
    key = "mymod:clay_patch",
    feature = clayPatch,
    stage = "underground_features",
    attempts = { perChunk = 2, extraChance = 0.25 },
    position = { height = { type = "solid_surface" } },
    conditions = {
        ground = { 12, 13 },
        site = { type = "land_surface", scope = "support_footprint" }
    }
}
```

### Field definitions

| Field | Default / behavior |
| --- | --- |
| `key` | Required stable key. |
| `feature` | Required feature reference or key. Tree and structure references are also accepted where available. |
| `stage` | `surface_features`; accepted names: `underground_features`, `surface_features`, `entities`, `post_process`. |
| `dimensions` | `{ "minecraft:overworld" }`; Nether and short aliases `overworld`, `nether`, `hell`, `both`, and `all` are accepted. |
| `attempts` | `1`; integer, range, or `{ perChunk = ..., extraChance = ..., probability = ... }`. `rarity = n` is shorthand for probability `1/n`. |
| `position.height` | Uniform 0–127. See height providers below. |
| `position.horizontal` | `chunk`, or `grid` with `gridSpacing` 1–16. |
| `conditions` | Optional ground, sky, air/fluid, light, and structure-site filters. |
| `biomes` | Optional list, or `{ include = {...}, exclude = {...} }`. |
| `before`, `after` | Placement references or keys in the same stage. Cycles and cross-stage ordering are rejected. |
| `priority` | `0`; lower values run first after explicit dependencies. |
| `salt` | `0`; additional deterministic seed input. |
| `successLimit` | At most 256 successful attempts. |

Height providers may be a fixed integer or a table with `type`: `uniform`, `triangular`/`normal`, `fixed`, `surface`/`world_surface`, `solid_surface`, `ocean_floor`, `fluid_surface`, `underground`, `cave_floor`, or `ceiling`. Uniform, triangular, cave-floor, and ceiling providers accept `min` and `max`; fixed accepts `value`; surface samplers accept `offset`. Underground sampling accepts `minDepth` and `maxDepth`; cave-floor sampling accepts `minimumClearance`.

Conditions support `ground`, `requireSky`, `air`, `water`, `lava`, `minLight`, `maxLight`, and `site`. The original fields inspect the sampled origin and remain unchanged. `site` adds opt-in footprint-aware land, underwater, underground, cave, or fluid-surface validation for structures; see [structure terrain placement](API-Worldgen-Structure-Terrain). Each placement receives an independent deterministic random stream derived from the world seed, dimension, stage, chunk, key, and salt. Adding an unrelated placement does not move existing features.

## placement:locateCandidate(world, x, z, maxChunks)

Returns the nearest chunk whose deterministic probability or `rarity` roll permits this placement, or `nil` when no candidate is found within the search radius. It performs a read-only search and does not load or generate chunks.

```lua
local candidate = shrinePlacement:locateCandidate(ctx.world, ctx.position.x, ctx.position.z, 64)
if candidate then
    betamoon.chat:send("Eligible chunk center: %i, %i", candidate.x, candidate.z)
end
```

### Result fields

| Field | Meaning |
| --- | --- |
| `x`, `z` | Block coordinates at the candidate chunk's center. |
| `chunkX`, `chunkZ` | Candidate chunk coordinates. |
| `loaded` | Whether that chunk is currently loaded. This does not indicate whether the feature was placed. |

`maxChunks` defaults to 32 and accepts 0–128. The lookup reproduces only the chunk-level probability decision. Height sampling, biome and block conditions, individual attempts, feature planning, and collisions are evaluated during generation, so a candidate does not guarantee successful placement. Local placements are not saved or indexed like regional structures; use [regional `locate`](API-Worldgen-Regional-Structures#regionallocateworld-x-z-maxregions) when exact saved regional-start state is required. Decorator-template placements and placements disabled after a runtime error do not return candidates.

## feature:preview(world, x, y, z, options)

Inside an authoritative callback, `preview` builds and validates the same deterministic plan as `place` but does not mutate the world. It returns the same result shape, including planned `blocksChanged`, `bounds`, or a stable rejection `reason`. Structure terrain results also include `details` such as requested and resolved anchor Y, sampled height range, support and fluid coverage, terrain changes, mode, surface, and site type when those values were reached. Reuse the same coordinates and `options.seed` for a matching subsequent placement; world changes between the calls can still alter or reject the new plan.

## feature:place(world, x, y, z, options)

Inside an active authoritative callback, this method plans and validates the complete feature before changing blocks. After the complete plan commits successfully, BetaMoon publishes the render and neighbor updates for its changed blocks; translucent blocks and other update-sensitive content therefore appear and react immediately. The world must be the callback's live action-world handle. Coordinates are separate integers; `y` must be 0–127. `options.seed` supplies an extra deterministic salt.

The result contains `placed`, `blocksChanged`, optional `reason`, and optional `bounds = { min, max }`. Stable rejection reasons include `blocked`, `out_of_bounds`, `unloaded_chunk`, `invalid_ground`, `protected`, `budget_exceeded`, and `no_changes`; structure terrain and site checks add the focused reasons listed on [structure terrain placement](API-Worldgen-Structure-Terrain). A failed plan makes no block changes and does not load neighboring chunks.

**Examples:** [simple feature placement](https://github.com/OWeinert/BetaMoon/blob/main/examples/01_beg_29_simple_feature_placement.lua), [direct feature placement](https://github.com/OWeinert/BetaMoon/blob/main/examples/02_int_27_direct_feature_placement.lua), and [composite and ordered features](https://github.com/OWeinert/BetaMoon/blob/main/examples/02_int_28_composite_and_ordered_features.lua).
