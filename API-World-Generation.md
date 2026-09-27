# World generation

[Lua API](API-Documentation) / World generation

Generation changes affect newly generated terrain, not existing chunks.

<!-- page-contents -->
<details>
<summary>On this page</summary>

- [betamoon.worldgen.ores:add(definition)](#betamoonworldgenoresadddefinition)
- [betamoon.worldgen.biomes:add(definition)](#betamoonworldgenbiomesadddefinition)
- [Climate ranges](#climate-ranges)
- [weather.rain and weather.snow](#weatherrain-and-weathersnow)
- [spawns](#spawns)

</details>

## betamoon.worldgen.ores:add(definition)

Adds an ore-generation rule. Required table.

| Field | Type | Default / requirement |
| --- | --- | --- |
| `key` | namespaced string | Optional stable lookup key. Use one for rules intended to be targeted by other mods. |
| `block` | block ID or ID-bearing reference/table | Required placed block. |
| `veinsPerChunk` | integer | Required number of attempts per chunk. |
| `veinSize` | integer | Required vein-generation size parameter; actual shape/count depends on terrain. |
| `height.min` | integer | Required nonnegative lower height. |
| `height.max` | integer | Required upper height, at least min; inclusive. |
| `dimension` | string | `overworld` default; also nether/hell, both/all. |
| `replace` | block ID/reference/table | Optional replacement target; defaults to stone in overworld and netherrack in Nether. |
| `biomes` | list of biome names | Omitted or empty allows all biomes. |

```lua
local rule = betamoon.worldgen.ores:add {
    key = "example:worldgen/copper_ore",
    block = ore, veinsPerChunk = 8, veinSize = 6,
    height = { min = 0, max = 60 }
}
```

Use valid world heights and positive attempt/size values. Invalid height ordering, unknown replacement blocks and invalid biome lists raise errors. No finish/commit method is needed.

The returned live reference exposes `key`, `owner`, `enabled`, `block`, `veinsPerChunk`, `veinSize`, `height`,
`dimension`, `replace`, and `biomes`. `get/getRequired` use explicit keys. `find/first/one` accept `key`, `owner`,
`enabled`, `block`, and `dimension`. `rule:override(...)` can change every exposed generation setting except identity;
changes affect only chunks generated afterward.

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
local biome = betamoon.worldgen.biomes:add {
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

The returned reference is a live view. `get/getRequired` accept the biome display name, while `find/first/one` accept
`name`, `owner`, and `vanilla`. `biome:override(...)` supports name/color/foliage, surface blocks, weather, spawn
lists, and—where available—BetaMoon climate ranges and tree settings. Generation settings affect future chunks;
colors and weather behavior can be visible immediately.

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
