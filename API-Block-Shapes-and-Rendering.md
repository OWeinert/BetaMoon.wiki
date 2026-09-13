# Block shapes and rendering

[Lua API](API-Documentation) / [Blocks](API-Blocks) / Shapes and rendering

<!-- page-contents -->
<details>
<summary>On this page</summary>

- [Box definition](#box-definition)
- [collision.boxes](#collisionboxes)
- [selection](#selection)
- [render.preset](#renderpreset)
- [render.bounds](#renderbounds)
- [render.pass](#renderpass)
- [render.variants](#rendervariants)

</details>

## Box definition

A box is `{ min = { x, y, z }, max = { x, y, z } }`. Coordinates are local to the block, range 0–1. Every minimum must be strictly less than its matching maximum.

```lua
local post = { min = { 0.25, 0, 0.25 }, max = { 0.75, 1, 0.75 } }
```

## collision.boxes

List of zero to sixteen boxes. Omitted collision uses normal full-block collision; an empty list has no collision boxes. Multiple boxes describe disjoint or overlapping collision volumes.

```lua
collision = { boxes = { post } }
```

## selection

One box controlling the outline and selection bounds. Omitted uses normal selection behavior.

```lua
selection = post
```

## render.preset

String, default `"cube"`. Accepted values: `cube`, `cuboid` (cube renderer with bounds), `cross` (crossed planes).

## render.bounds

Optional box for drawing bounds. Rendering bounds do not automatically define collision or selection; configure each purpose separately.

```lua
render = { preset = "cuboid", bounds = post }
```

## render.pass

Integer 0 or 1, default 0. Selects the rendering pass. Pass 1 is useful for translucent content; opacity and collision remain separate properties.

## render.variants

Table keyed by metadata integers 0–15. Each entry supplies texture and tint overrides for that exact metadata.

| Variant field | Type | Default / meaning |
| --- | --- | --- |
| `texture` | integer 0–255 | All-face atlas index; omitted uses base textures. |
| `textures` | map of face names to integers 0–255 | Overrides individual physical faces. |
| `color` | integer 0–0xFFFFFF | RGB tint; default 0xFFFFFF. |

```lua
render = {
    variants = {
        [0] = { texture = 1 },
        [1] = { texture = 4, color = 0x88CC88 }
    }
}
```

Variant texture values are atlas indices, not PNG paths. Base [texture declarations](API-Textures) accept custom paths. Variant face maps use individual faces, not the broad `all`/ `sides` assignments of the base map.

**Example:** [Block shapes](https://github.com/OWeinert/BetaMoon/blob/main/examples/02_int_15_block_shapes.lua).
