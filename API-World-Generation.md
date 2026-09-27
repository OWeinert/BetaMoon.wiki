# World generation

[Lua API](API-Documentation) / World generation

Generation changes affect newly generated terrain, not existing chunks.

<!-- page-contents -->
<details>
<summary>On this page</summary>

- [betamoon.worldgen.ores:add(definition)](#betamoonworldgenoresadddefinition)
  - [Ore definition fields](#ore-definition-fields)
- [Ore lookup](#ore-lookup)
- [Ore reference](#ore-reference)
  - [rule:override(definition)](#ruleoverridedefinition)
- [betamoon.worldgen.biomes:add(definition)](#betamoonworldgenbiomesadddefinition)
  - [Biome definition fields](#biome-definition-fields)
  - [Climate ranges](#climate-ranges)
  - [weather.rain and weather.snow](#weatherrain-and-weathersnow)
  - [spawns](#spawns)
- [Biome lookup](#biome-lookup)
- [Biome reference](#biome-reference)
  - [biome:override(definition)](#biomeoverridedefinition)

</details>

## betamoon.worldgen.ores:add(definition)

Adds an ore-generation rule. Required table.

```lua
local rule = betamoon.worldgen.ores:add {
    key = "example:worldgen/copper_ore",
    block = ore, veinsPerChunk = 8, veinSize = 6,
    height = { min = 0, max = 60 }
}
```

### Ore definition fields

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

Use valid world heights and positive attempt/size values. Invalid height ordering, unknown replacement blocks and invalid biome lists raise errors. No finish/commit method is needed.

## Ore lookup

| Method | Result |
| --- | --- |
| `betamoon.worldgen.ores:get(key)` | Ore reference, or `nil` when the explicit key is absent. |
| `betamoon.worldgen.ores:getRequired(key)` | Ore reference; raises an error when absent. |
| `betamoon.worldgen.ores:find(query)` | Result list filtered by optional `key`, `owner`, `enabled`, `block`, and `dimension`. |
| `betamoon.worldgen.ores:first(query)` | First match, or `nil`. |
| `betamoon.worldgen.ores:one(query)` | Sole match, `nil` for none, or an error for multiple matches. |

Direct lookup requires an explicitly declared key.

## Ore reference

A live ore reference exposes:

| Property | Meaning |
| --- | --- |
| `id` | Runtime numeric identity for this rule. |
| `key` | Explicit stable lookup key, or `nil` when none was declared. |
| `owner` | Declaring script filename. |
| `exists` | Whether the registration still exists. |
| `enabled` | Whether the rule currently participates in generation. |
| `block` | Numeric generated block ID. |
| `veinsPerChunk`, `veinSize` | Effective attempt count and vein-size setting. |
| `height` | Detached `{ min, max }` range. |
| `dimension` | Normalized dimension selector. |
| `replace` | Numeric replacement block ID, or `nil` when no explicit replacement was supplied. |
| `biomes` | Detached biome-name list; empty means unrestricted. |

### rule:override(definition)

Changes `enabled`, `block`, `veinsPerChunk`, `veinSize`, `height`, `dimension`, `replace`, or `biomes`. Identity cannot
change. Changes affect only chunks generated afterward. Removing the returned handle restores the next lower values.

## betamoon.worldgen.biomes:add(definition)

Registers a custom biome configuration. Required table.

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

### Biome definition fields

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

## Biome lookup

| Method | Result |
| --- | --- |
| `betamoon.worldgen.biomes:get(name)` | Biome reference by display name, or `nil`. |
| `betamoon.worldgen.biomes:getRequired(name)` | Biome reference; raises an error when absent. |
| `betamoon.worldgen.biomes:find(query)` | Result list filtered by optional `name`, `owner`, and `vanilla`. |
| `betamoon.worldgen.biomes:first(query)` | First match, or `nil`. |
| `betamoon.worldgen.biomes:one(query)` | Sole match, `nil` for none, or an error for multiple matches. |

## Biome reference

A live biome reference exposes:

| Property | Meaning |
| --- | --- |
| `key` | Biome display name in this compatibility API. |
| `name`, `displayName` | Current biome display name. |
| `owner` | Declaring script filename, or `minecraft` for an untracked biome. |
| `isVanilla` | True for untracked Minecraft-owned biomes. |
| `isBetaMoon` | True when BetaMoon tracks a declaring script. |
| `exists` | Whether the reference currently represents a registered biome. |
| `color`, `foliageColor` | Effective integer RGB colors. |
| `surface` | Detached `{ top, filler }` numeric block IDs. |
| `weather` | Detached `{ snow, rain }` booleans. |
| `range` | Detached temperature/humidity ranges when BetaMoon tracks them; otherwise `nil`. |
| `trees` | Detached `{ type, bigTreeChance }` settings when available; otherwise `nil`. |
| `spawns` | Detached map of spawn groups to `{ entity, weight }` lists. |

### biome:override(definition)

Changes name/color/foliage, surface blocks, weather, spawn lists, and—where available—BetaMoon climate ranges and tree
settings. Generation settings affect future chunks; colors and weather behavior can be visible immediately. Removing
the returned handle restores the next lower values.

**Examples:** [Ores](https://github.com/OWeinert/BetaMoon/blob/main/examples/01_beg_19_ore_generation.lua), [biomes](https://github.com/OWeinert/BetaMoon/blob/main/examples/02_int_05_biome_from_scratch.lua).
