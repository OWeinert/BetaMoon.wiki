# Ore generation

[Lua API](API-Documentation) / [World generation](API-World-Generation) / Ore generation

Ore rules add configurable deposits to newly generated chunks.

## betamoon.worldgen.ores:add(definition)

Adds an ore-generation rule. Required table.

```lua
local rule = betamoon.worldgen.ores:add {
    key = "example:worldgen/copper_ore",
    block = ore, veinsPerChunk = 8, veinSize = 6,
    height = { min = 0, max = 60 }
}
```

### Ore field definitions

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

**Example:** [Ore generation](https://github.com/OWeinert/BetaMoon/blob/main/examples/01_beg_19_ore_generation.lua)
