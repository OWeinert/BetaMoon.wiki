# Biomes

[Lua API](API-Documentation) / [World generation](API-World-Generation) / Biomes

Biome declarations configure surfaces, climate selection, weather, trees, and spawn lists for newly generated terrain.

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

### Biome field definitions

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

**Example:** [Biome from scratch](https://github.com/OWeinert/BetaMoon/blob/main/examples/02_int_05_biome_from_scratch.lua)
