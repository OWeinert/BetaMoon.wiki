# Surfaces

[Lua API](API-Documentation) / [World generation](API-World-Generation) / Surfaces

Surfaces are reusable top-to-bottom layer stacks applied directly to raw overworld chunks.

## betamoon.worldgen.surfaces:add(definition)

Compiles a surface and returns a reference. Surface keys normalize to `namespace:surface/path`; `get` returns `nil` when absent and `getRequired` raises an error.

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

### Field definitions

| Field | Default / behavior |
| --- | --- |
| `key` | Required stable key. |
| `layers` | Required list of 1–16 `{ block = ..., depth = ... }` entries. Depth is an integer or 1–32 range; combined maximum depth is 64. |
| `replace` | Stone, dirt, grass, sand, and gravel. A block or list of existing base blocks that may be replaced. |
| `underwaterBlock` | Optional replacement for the first layer when its surface is below `seaLevel`. |
| `seaLevel` | `64`, from 0 through 127. |

Layer depths are sampled deterministically for each column from the world seed, chunk, column, and surface key. The compiled pass writes directly to the current raw overworld chunk; it does not call Lua per block or load neighboring chunks. Surface block metadata is currently zero.
