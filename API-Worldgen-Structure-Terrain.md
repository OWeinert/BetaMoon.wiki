# Structure terrain placement

[Lua API](API-Documentation) / [World generation](API-World-Generation) / Structure terrain placement

Terrain placement controls how a local structure relates to the world below it. It is opt-in: a structure with no `terrain` field uses `exact`, preserving its supplied Y coordinate and the behavior of existing scripts.

Site profiles answer a separate question: whether the environment is suitable. For example, a foundation can geometrically reach an ocean floor, while `site = { type = "land_surface" }` still rejects that submerged location.

## Fitting a supported surface structure

Declare the terrain behavior on the local structure and the environment requirement on its placement.

```lua
local shrine = betamoon.worldgen.structures:add {
    key = "mymod:shrine",
    rotation = "random_horizontal",
    terrain = {
        mode = "foundation",
        surface = "solid_surface",
        anchor = "median",
        maxSlope = 3,
        maxStep = 2,
        maxFoundationDepth = 6,
        foundationBlock = "minecraft:cobblestone"
    }
}

betamoon.worldgen.placements:add {
    key = "mymod:shrine",
    feature = shrine,
    position = { height = { type = "solid_surface" } },
    conditions = {
        site = {
            type = "land_surface",
            scope = "support_footprint"
        }
    }
}
```

The height provider proposes an initial location. The site profile checks the transformed footprint, then the terrain policy resolves the final structure height and prepares any terrain changes. A failed check rejects the complete atomic plan without leaving partial foundations or cuts.

## Terrain modes

| Mode | Behavior |
| --- | --- |
| `exact` | Uses the supplied Y without footprint fitting or terrain changes. This is the default. |
| `fit` | Chooses one rigid vertical anchor from the support footprint and rejects excessive slope, steps, or insufficient direct support. |
| `foundation` | Performs a rigid fit, then fills gaps below support cells down to valid terrain. |
| `terrace` | Performs a rigid fit and creates a bounded cut-and-fill pad, with optional padding and blending. |
| `conform` | Moves only columns marked `terrain_conform` to their sampled heights. It is intended for paths, fences, and low decorations rather than buildings. |

Adaptive modes use these common fields:

| Field | Default / behavior |
| --- | --- |
| `surface` | `solid_surface`; see surface samplers below. |
| `anchor` | `median`; also `minimum`, `maximum`, `mean`, `center`, or `percentile`. |
| `percentile` | `0.5`, from 0 through 1 when `anchor = "percentile"`. |
| `maxSlope` | `2`, from 0 through 32; maximum height range across support cells. |
| `maxStep` | `maxSlope`, from 0 through 32; maximum difference between neighboring support cells. |
| `requireSupportRatio` | `0.5` for `fit`, otherwise `0`; required directly supported fraction. |
| `verticalOffset` | `0`, from -32 through 32; applied after fitting. |

`foundation` additionally accepts `foundationBlock` (cobblestone by default), `foundationMeta`, and `maxFoundationDepth` from 1 through 32. Every required fill column must fit the depth limit. Existing tile entities and bedrock reject terrain preparation.

`terrace` accepts `maxCutDepth` and `maxFillDepth` from 0 through 16, `padding` from 0 through 8, `blendRadius` from 0 through 8, and `maxBlendStep` from 1 through 8. When `foundationBlock` is omitted, fill columns reuse a suitable local surface material. Every cut, fill, and transition is charged to the structure's normal block and radius limits.

`conform` accepts `maxConformDisplacement` from 1 through 16 and uses `maxStep` between neighboring marked columns. Regional structures persist every resolved conform offset. Connectors and entity or loot markers in those columns move with them, so authored path segments can follow terrain without being resampled during chunk recovery.

## Surface and underground height providers

| Type | Result |
| --- | --- |
| `surface` / `world_surface` | The first cell above the world's height-map obstruction, including fluid and foliage. |
| `solid_surface` | The first cell above structurally solid ground, ignoring air, fluid, plants, leaves, and snow layers. |
| `ocean_floor` | The first cell above the solid floor below a water column; on dry land it resolves to the solid surface. |
| `fluid_surface` | The first cell above the top fluid block, or no candidate when the column has no exposed fluid. |
| `underground` | A random depth below `solid_surface`; configure `minDepth` and `maxDepth`. |
| `cave_floor` | The floor of an existing open cavity between `min` and `max`; `minimumClearance` defaults to 3. |

Surface providers accept `offset`. `exact` is a terrain-policy surface only and is not a height provider.

## Site profiles

Use `conditions.site` on a placement and `site` on a regional structure. A string such as `site = "land_surface"` selects preset defaults; a table adds thresholds and scope.

| Type | Default meaning |
| --- | --- |
| `any` | No footprint-aware environment restriction. |
| `land_surface` | Support cells meet dry solid terrain; any water-covered support rejects the site. |
| `underwater` | Every support cell is on a water-covered floor with at least one block of water. |
| `underground` | The selected volume is below the solid surface. |
| `cave` | The clearance volume is an existing air cavity below solid cover; it is not carved to pass validation. |
| `fluid_surface` | Support cells meet the top of an exposed fluid column. |

`scope` may be `origin`, `support_footprint`, `clearance_mask`, or `full_bounds`. `medium` may be `any`, `air`, `water`, `lava`, `any_fluid`, or `solid`. Advanced thresholds are `minDepthBelowSurface`, `maxDepthBelowSurface`, `minFluidDepth`, `maxFluidDepth`, `minFluidCoverage`, `maxFluidCoverage`, `minExistingAirRatio`, `minSolidCover`, and `maxSolidCover`. Coverage and ratios range from 0 through 1. `requireSky = true` requires every scoped cell to see the sky; `false` requires every scoped cell not to see it.

## Template terrain markers

Terrain markers use ordinary template marker records and place no visible block.

```json
[
  { "pos": [1, 0, 1], "name": "terrain_support" },
  { "pos": [2, 1, 1], "name": "terrain_clearance" },
  { "pos": [4, 0, 1], "name": "terrain_ignore" },
  { "pos": [3, 0, 1], "name": "terrain_conform" },
  { "pos": [0, 0, 1], "name": "terrain_blend" }
]
```

| Marker | Meaning |
| --- | --- |
| `terrain_support` | Declares a cell that should contact terrain or receive support. If any are present, they replace the automatic support mask. |
| `terrain_clearance` | Declares a cell used by clearance-scoped cave or medium checks. |
| `terrain_ignore` | Removes its X/Z column from an automatically derived support mask. |
| `terrain_conform` | Allows that complete template column to move vertically in `conform` mode. |
| `terrain_blend` | Adds its X/Z column to the bounded terrace transition area. |

Without `terrain_support` markers, BetaMoon conservatively uses the lowest non-air template block in each non-ignored X/Z column. All masks follow the structure's rotation and mirror.

## Regional terrain placement

Rigid regional pieces reuse their local structure's `fit`, `foundation`, or `terrace` policy. The regional start's `site` profile applies to the root and candidate child pieces. `connectorVerticalTolerance` controls how far a child may move vertically after terrain fitting; it defaults to 0 so connected floors remain aligned.

`siteSearch = { attempts = 8, radius = 7 }` lets an invalid root try a bounded deterministic set of positions inside its selected chunk. It never searches or loads neighboring chunks. The chosen origin, terrain mutations, and placement-policy signature are saved with the regional plan, so later chunk recovery replays the same decision instead of resampling changed terrain.

Preview and direct placement use the same local planner. Their result's optional `details` table reports the values reached by planning, including `requestedAnchorY`, `resolvedAnchorY`, `sampledMinimumY`, `sampledMaximumY`, `supportRatio`, `fluidCoverage`, `existingAirRatio`, `terrainBlocksPlanned`, `terrainMode`, `terrainSurface`, and `siteType`. Terrain-specific rejection reasons include `terrain_slope`, `terrain_step`, `terrain_support`, `foundation_too_deep`, `terrace_cut_limit`, `terrace_fill_limit`, `terrain_protected_block`, and `terrain_tile_collision`. Site rejections distinguish surface, medium, fluid coverage/depth, underground depth, cave clearance/cover, and sky mismatches.
