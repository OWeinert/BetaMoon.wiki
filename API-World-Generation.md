# World generation

[Lua API](API-Documentation) / World generation

Generation changes affect newly generated terrain, not existing chunks.
Feature and placement declarations currently run after vanilla population. The named stages establish deterministic
ordering now and are reserved for precise provider hooks in later releases.

<!-- page-contents -->
<details>
<summary>On this page</summary>

- [Features](#features)
- [Placements](#placements)
- [Direct placement](#direct-placement)
- [Ore compatibility API](#ore-compatibility-api)
- [betamoon.worldgen.biomes:add(definition)](#betamoonworldgenbiomesadddefinition)
- [Climate ranges](#climate-ranges)
- [weather.rain and weather.snow](#weatherrain-and-weathersnow)
- [spawns](#spawns)

</details>

## Features

`betamoon.worldgen.features:add(definition)` compiles a reusable feature and returns a reference. Keys normalize to
`namespace:feature/path`. `get(key)` returns a reference or nil; `getRequired(key)` raises an error when absent.

Common fields are `key` and `type`. Block inputs accept a block ID, block reference, or vanilla block name. Metadata
is 0 by default.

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

References expose `getKey()` and can be reused by placements, weighted/sequence features, and safe direct actions.

## Placements

`betamoon.worldgen.placements:add(definition)` schedules a feature and returns a placement reference. Keys normalize
to `namespace:placement/path`. Placement references expose `getKey()` and `getFeature()`. The registry also provides
`get` and `getRequired`.

| Field | Default / behavior |
| --- | --- |
| `key` | Required stable key. |
| `feature` | Required feature reference or key. Tree and structure references are also accepted where available. |
| `stage` | `surface_features`; accepted names: `underground_features`, `surface_features`, `vegetation`, `structures`, `entities`, `post_process`. |
| `dimensions` | `{ "minecraft:overworld" }`; Nether and the short aliases `overworld`, `nether`, `hell`, `both`, `all` are accepted. |
| `attempts` | `1`; integer, range, or `{ perChunk = ..., extraChance = ..., probability = ... }`. `rarity = n` is shorthand for probability `1/n`. |
| `position.height` | Uniform 0–127. See height providers below. |
| `position.horizontal` | `chunk`, or `grid` with `gridSpacing` 1–16. |
| `conditions` | Optional ground, sky, air/fluid and light filters. |
| `biomes` | Optional list, or `{ include = {...}, exclude = {...} }`. |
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

## Direct placement

Inside an active authoritative callback, `feature:place(world, x, y, z, options)` plans and validates the complete
feature before changing blocks. The world must be the callback's live action-world handle. Coordinates are separate
integers; `y` must be 0–127. `options.seed` supplies an extra deterministic salt.

The result contains `placed`, `blocksChanged`, optional `reason`, and optional `bounds = { min, max }`. Stable
rejection reasons include `blocked`, `out_of_bounds`, `unloaded_chunk`, `invalid_ground`, `protected`,
`budget_exceeded`, and `no_changes`. A failed plan makes no block changes and does not load neighboring chunks.

## Ore compatibility API

### betamoon.worldgen.ores:add(definition)

`betamoon.worldgen.ores:add(definition)` remains the simple ore-generation facade. It now returns the generated
placement reference and uses the same deterministic feature/placement engine.

| Field | Type | Default / requirement |
| --- | --- | --- |
| `block` | block ID or ID-bearing reference/table | Required placed block. |
| `key` | string | Optional stable placement key. |
| `veinsPerChunk` | integer | Required number of attempts per chunk. |
| `veinSize` | integer | Required vein-generation size parameter; actual shape/count depends on terrain. |
| `height.min` | integer | Required nonnegative lower height. |
| `height.max` | integer | Required upper height, at least min; inclusive. |
| `dimension` | string | `overworld` default; also nether/hell, both/all. |
| `replace` | block ID/reference/table | Optional replacement target; defaults to stone in overworld and netherrack in Nether. |
| `biomes` | list of biome names | Omitted or empty allows all biomes. |
| `salt` | integer | Optional deterministic seed salt. |

```lua
betamoon.worldgen.ores:add {
    block = ore, veinsPerChunk = 8, veinSize = 6,
    height = { min = 0, max = 60 }
}
```

Use valid world heights and positive attempt/size values. Invalid height ordering, unknown replacement blocks and invalid biome lists raise errors. No finish/commit method is needed.

## betamoon.worldgen.biomes:add(definition)

Registers a custom biome configuration. Required table.

| Field | Type | Default / requirement |
| --- | --- | --- |
| `name` | string | Required custom biome name. |
| `basedOn` | string | Optional known vanilla biome to copy. |
| `color` | integer RGB | Optional biome tint. |
| `foliageColor` | integer RGB | Optional foliage tint. |
| `surface.top` | block ID/reference/table | Optional registered surface block. |
| `surface.filler` | block ID/reference/table | Optional registered filler block. |
| `range.temperature` | range table | Defaults 0–1. |
| `range.humidity` | range table | Defaults 0–1. |
| `trees.type` | string | Optional default/normal/big/none tree policy. |
| `trees.bigTreeChance` | integer | Optional value at least 1; lower means more frequent large-tree selection in default policy. |
| `weather` | table | Omitted inherits initial weather. |
| `spawns` | map of spawn-group names to lists | Omitted groups retain initial lists; supplied groups replace their lists. |

### Climate ranges

Each range accepts `{ min = a, max = b }` or `{ a, b }`, with 0 ≤ min ≤ max ≤ 1. These are selection ranges, not copied vanilla climate-selection boundaries.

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

### spawns

Each supplied group is a list of `{ entity = ..., weight = ... }`. Empty list clears that group. Entity must resolve to a living entity; prefer a named [entity constant](API-Minecraft-Constants). Weight is a positive integer.

Groups: monsters (monster alias), creatures (creature/animal/animals aliases), water (watercreature/watercreatures aliases).

```lua
spawns = {
    monsters = {},
    creatures = { { entity = betamoon.mc.entities.sheep, weight = 8 } }
}
```

**Examples:** [Ores](https://github.com/OWeinert/BetaMoon/blob/main/examples/01_beg_18_ore_generation.lua), [biomes](https://github.com/OWeinert/BetaMoon/blob/main/examples/02_int_05_biome_from_scratch.lua).
