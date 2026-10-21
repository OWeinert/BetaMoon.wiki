# Spatial fields and anchors

[World generation](API-World-Generation) / Spatial fields

Use `betamoon.worldgen.spatial` to describe deterministic values at world coordinates. Fields can select terrain,
biomes, placements, regional structures, natural spawns and loot. Register them during initialization. Queries
return detached values without loading chunks or advancing the world's random stream.

## Registration and lookup

Each of `spatial.noises`, `spatial.fields` and `spatial.anchors` provides:

| Call | Result |
| --- | --- |
| `registry:add(definition)` | Resource reference. |
| `registry:get(key)` | Reference, or nil for an absent key. |
| `registry:getRequired(key)` | Reference; an absent key raises an error. |
| `reference:getKey()` | Canonical key, also exposed as `key`. |

Keys use `namespace:noise/path`, `namespace:field/path` and `namespace:anchor/path`. References work wherever
their keys are accepted. Packaged JSON input uses `registry:add {path = "assets/...json", key?}`. Paths are
relative to the script package; a supplied Lua key must agree with the document key.

## Noises

`noises:add {key, algorithm?, seedSalt?, firstOctave?, amplitudes?, normalization?}`

| Field | Values |
| --- | --- |
| `algorithm` | `value_noise_v1` (default), `perlin_v1`, `simplex_2d_v1`, `beta_octaves_v1`. |
| `seedSalt` | Number or string for an independent random stream. |
| `firstOctave` | Integer -24..16; successive octaves double frequency. |
| `amplitudes` | 1..16 finite numbers; absolute sum in (0,1024]. Default `{1}`. |
| `normalization` | `bounded` divides by the absolute amplitude sum; `none` retains the sum. |

A noise node's `scale = {x,y,z}` specifies frequencies: `x=1/256, z=1/256` produces a broad horizontal field.
Y frequency defaults to zero. Simplex is 2D. Keep keys, salts and algorithm revisions stable for reproducibility.

## Anchors

`anchors:add {key, type="fixed", dimension="overworld", x, z}` defines a fixed integer X/Z point.
Coordinates are within ±30000000; type and dimension can be omitted. Dimension also accepts a canonical [dimension](API-Dimensions) key/reference; the default remains native Overworld.

`anchors:getOriginalSpawn(world)` returns `{x,y,z,dimension,dimensionKey,source="original_spawn"}`, or
`nil,"anchor_unavailable"`. A [generator profile](API-Worldgen-Terrain) establishes this saved anchor when creating
a world. Moving the current spawn does not move it. Distance nodes use `"minecraft:anchor/original_spawn"`.

## Fields and expressions

`fields:add {key, node, range?}` defines a scalar field. A number is a constant; a field reference/key is a
reference expression. Optional `range={min,max}` must contain every possible expression value. Graphs have at
most 256 expanded nodes and depth 32. Values and ranges must remain finite.

Every node has `type` and the fields below.

| Nodes | Other fields and behavior |
| --- | --- |
| `constant` | `value`. |
| `reference` | `field`. |
| `x`, `y`, `z` | Coordinate value. |
| `noise` | `noise` reference/key/inline noise declaration; optional `scale={x,y,z}`, frequencies with magnitude ≤1024. |
| `random_hash` | Optional `salt`; position-stable value in [0,1). |
| `biome_value` | `property="temperature"` or `"humidity"`; native positional climate in 0..1. |
| `distance` | `anchor`, positive `blocksPerUnit` (default 1), `metric="euclidean"`, `"manhattan"` or `"chebyshev"`. |
| `spots` | `cellSize` 64..30000000, `chance` 0..1, positive `radius={min,max}` no greater than cell size, `amplitude`; optional `salt`, `excludeRadius` around original spawn. |
| `add`, `multiply`, `min`, `max` | `inputs`, 2..8 expressions. |
| `subtract`, `divide` | `left`, `right`; a divisor's range must exclude zero. |
| `abs`, `negate`, `square`, `cube`, `sqrt`, `floor`, `ceil`, `round` | `input`; square root requires a nonnegative range. Round uses `floor(value+0.5)`. |
| `power` | `input`, integer `exponent` 0..16. |
| `clamp`, `smoothstep` | `input`, `min<max`; smoothstep maps the interval into 0..1. |
| `map_range` | `input`, `fromMin`, `fromMax`, `toMin`, `toMax`, optional `clamp`. |
| `curve`, `spline` | `input`, increasing `points={{at,value},...}`; linear or smooth interpolation. |
| `terrace` | `input`, positive `stepHeight` ≤128, optional `blend` 0..1. |
| `lerp` | `alpha` bounded in 0..1, `from`, `to`. |
| `select`, `range_choice` | `input`, inclusive `min`/`max`, `whenTrue`, `whenFalse`. |
| `y_gradient` | `fromY<toY`, `fromValue`, `toValue`; values outside the interval stay at its ends. |
| `shift` | `input`, optional offset expressions `x`, `y`, `z`. |
| `scale_coordinates` | `input`, optional coordinate multipliers `x`, `y`, `z` (default 1). |
| `rotate_2d` | `input`, `degrees`, around the Y axis. |
| `cache_2d`, `cache_cell`, `cache_once` | `input`; sampling hints with unchanged values. Cache 2D requires independence from Y. |
| `find_top_surface` | `input`, `threshold` (default 0), `minY`/`maxY` within 0..127; highest Y strictly above threshold, or `minY-1`. |

Coordinate transforms are bounded to ±1e12; climate sampling stays within world X/Z bounds.

```lua
local distance = betamoon.worldgen.spatial.fields:add {
    key = "myworld:field/distance",
    node = {type="distance", anchor="minecraft:anchor/original_spawn", blocksPerUnit=256}
}
```

## Sampling

- `field:sample(world,x,z)` or `field:sample(world,x,y,z)` returns `{value,signature}`.
- `field:sample(world,position)` and `field:inspect(world,position)` accept `{x,z}` or `{x,y,z}` tables and position objects. A Y-dependent field still requires Y.
- `field:inspect(...)` adds `min`, `max`, `nodes`, `sampleWork`, `dependencies`, `trace` and `traceTruncated`.
  Trace entries contain `{node,x,y,z,value}` for evaluated graph nodes in completion order, including transformed coordinates.
  The trace contains at most 512 entries.

Coordinates may be fractional, within ±30000000. Supply Y for a Y-dependent field. Expected unavailable results
are `nil,"dimension"`, `nil,"requires_y"`, `nil,"anchor_unavailable"` and `nil,"definition_unavailable"`.
Dependency flags are X=1, Y=2, Z=4, seed=8, original anchor=16 and climate=32. Open custom worlds retain their
saved generation samplers across script refreshes.

## Shared spatial selectors

A selector is `{field,min?,max?,weight?}`. Bounds are inclusive and default to the field's possible range.
The field must be independent of Y. Declare shared fields before registering their consumers. A weight curve contains increasing `{at,value}` points with weights in 0..4;
interpolation is linear, and values beyond the curve use its nearest endpoint.

| Consumer | Selector location |
| --- | --- |
| [Terrain entries](API-Worldgen-Terrain) | `entry.spatial`. |
| [Spatial biome entries](API-Worldgen-Biomes) | `entry.spatial`. |
| [Placements](API-Worldgen-Features-and-Placements) | `placement.spatial`; multiplies candidate probability, capped at 1, retaining authored attempts. |
| [Regional structures](API-Worldgen-Regional-Structures) | `definition.spatial`; checks the root before site planning. |
| [Natural spawns](API-Living-Entities-and-AI) | `spawning.spatial`; multiplies candidate weight and rechecks group-member eligibility. |
| [Loot pools](API-Worldgen-Structure-Loot) | `when={spatial=selector}`; a failed condition or missing location emits nothing. |

Regional starts retain the sampled value and selector signature, preventing an incompatible selector edit from
silently finishing a partially placed start. Spatial biome sources are selected through saved generator profiles.

## CSV slices

`field:exportSlice(world, options)` returns the path of a CSV written to BetaMoon's debug directory. Options: `axis` (`"xz"`, `"xy"`, `"yz"`; default `"xz"`), `startX`, `startY`, `startZ` (default 0), `width`, `height` (1..256, default 16), and `step` ((0,1024], default 1). Sampling is bounded to eight million estimated sampling operations. Missing debug storage returns `nil, "debug_directory_unavailable"`.

Original-spawn anchors are recorded for newly created local Overworlds, including native terrain worlds. Moving the respawn point does not move this anchor. Worlds created without an original-spawn record return `nil, "anchor_unavailable"`.

`inspect` includes `sampleWork`, a conservative estimate for one graph evaluation. Graphs allow at most 256 expanded nodes, depth 32, and 32,768 estimated operations per sample. Noise octaves and surface scans count toward work estimates. Density sampling, carver masks and exports impose their own combined work limits. Dynamic `shift` offsets can be fields, allowing domain warping through the same graph system.

**Example:** [Hollow Marches](https://github.com/OWeinert/BetaMoon/tree/feature/0.11-pre-1.0/examples/03_adv_20_hollow_marches) shares a domain-warped, original-spawn-relative field across terrain, biomes and placements, and samples it from an item callback.

## Dimension-aware sampling

Fields sample the queried world's seed, canonical dimension and saved original spawn anchor. The
optional `dimension` field on a field declaration accepts a canonical key/reference (or native alias) and restricts
sampling to that world; querying it directly elsewhere fails. Spatial selectors using the field instead have zero
weight outside its dimension, including references through composed expressions. Use `world:getDimensionKey()` for persistent identity.
Dimension-bound [preview queries](API-Dimensions#queries-and-generation-selectors) never initialize another world.
