# Dimensions

[Lua API](API-Documentation) / Dimensions

Register persistent worlds inside the current singleplayer save. Each dimension has its own terrain, seed,
time, weather, spawn and world-service data. Inventory, player identity, maps and [teleport return history](API-Teleportation)
belong to the shared save. Only the active dimension simulates; inactive dimensions do not tick.

Custom dimensions and teleportation require the BetaMoon Java agent. Remote multiplayer worlds are unsupported.

For a complete superflat dimension with item activation and a generated return anchor, see
[Advanced 21: Flat Dimension](Examples#trying-flat-dimension).

## Registration and lookup

```lua
local moon

function modInit()
    moon = betamoon.dimensions:add {
        key = "example:moon",
        displayName = "Moon",
        generator = {type = "builtin", name = "sky"},
        environment = {weather = "disabled", beds = "sleep"},
        respawn = {type = "return", fallbackDimension = "minecraft:overworld"}
    }
end
```

| Method | Behavior |
| --- | --- |
| `betamoon.dimensions:add(definition)` | Register during `modInit`/`modReload`; returns a dimension reference. Registration does not generate terrain. |
| `betamoon.dimensions:get(key)` | Reference, or nil for an unregistered custom dimension. |
| `betamoon.dimensions:getRequired(key)` | Reference; raises an error when missing. |
| `betamoon.dimensions:list()` | Detached descriptors in key order, including Overworld and Nether. |
| `dimension:getKey()` | Canonical key. |
| `dimension:describe()` | Detached effective declaration and `native` flag; nil and `definition_unavailable` if removed. Native descriptors contain key, label and scale. |
| `dimension:getState(world)` | `{key,state,reason?,signature?}` for this save; state is `uninitialized`, `ready` or `unavailable`. Does not initialize it. |

Custom keys use `namespace:dimension/path`; `namespace:path` expands to that form. Keep keys stable after publishing
a script. Native keys are `minecraft:overworld` and `minecraft:nether`; `overworld`, `nether` and `hell` are accepted
aliases. Native dimensions cannot be replaced. References may be supplied wherever a dimension key is accepted.
Numeric IDs are save-local: use keys for persistent identity and selectors.

## Declaration

| Field | Values / default |
| --- | --- |
| `key` | Required custom key. |
| `displayName` | Optional plain-text label, 1–128 characters; defaults to key. `name` is an alias; `displayName` wins. |
| `generator` | Required generator selection below. |
| `seed` | `{type="derived",salt=""}` by default; independent deterministic seed from root seed and key. |
| `coordinateScale` | `1/1024`–`1024`, default `1`. Used by explicit scaled teleportation only. |
| `initialTime` | Nonnegative exact ticks, default `0`, applied on first initialization. Decimal strings support the full 64-bit range. |
| `environment` | Independent world rules below; defaults to surface rules. |
| `spawn` | Initial entry configuration below. |
| `respawn` | Death destination below; defaults to Overworld. |
| `loading` | Optional [loading appearance](API-Teleportation#loading-appearance) for entry and saved-dimension loading. Cosmetic edits do not change generation compatibility. |

Loading appearance follows the current registered declaration, including from a saved world. Saved generation
settings do not pin old artwork. `dimension:describe().loading` reports the current default when present.

Seed modes are `derived` (optional string `salt`, at most 256 characters), `shared` (root seed), and `fixed`
(required `value`). For fixed seeds, decimal strings preserve all signed 64-bit values. Numeric values must be
exact integers within Lua's exact integer range. Seed values are returned as decimal strings in descriptions.

### Generators

Use `{type="builtin",name="overworld"}`, `nether`, or `sky` for native terrain families. The builtin name defaults
to `overworld`. Optional `population` accepts a registered [population policy](API-Worldgen-Materials-and-Carvers).
Hell/Sky native population must be enabled as a whole or disabled as a whole.

Use `{type="profile",profile=profileReferenceOrKey}` for a registered [generator profile](API-Worldgen-Terrain).
Its `dimensions.overworld` settings act as the reusable terrain recipe for this custom dimension, including
terrain sources, biome sources, materials, carvers, height outputs and content filters. `nativeBase` selects
the native generator family where needed; it does not choose environment rules.

Choosing Nether terrain alone does not make beds explode, evaporate water or multiply teleport coordinates.
Set those behaviors explicitly using `environment` and `coordinateScale`.

### Environment

`preset="surface"` is the default; `preset="nether"` supplies the alternate defaults below. Individual fields override
either preset. Presets do not select a generator.

| Field | Surface / Nether default | Supported values |
| --- | --- | --- |
| `skylight` | true / false | Boolean. |
| `sky` | true / false | Boolean sky rendering. |
| `clouds` | true / false | Boolean. |
| `cloudHeight` | 108 / 108 | `0`–`256`. |
| `celestial` | cycle / fixed | `{type="cycle"}` or `{type="fixed",angle=0.5}`, angle `0`–`1`. |
| `ambientLight` | 0.05 / 0.1 | `0`–`1`. |
| `weather` | normal / disabled | `normal`, `disabled`. |
| `beds` | sleep / explode | `sleep`, `explode`, `disabled`. Disabled beds are harmless and cannot set a respawn point. |
| `waterEvaporates` | false / true | Boolean. |
| `lavaFlow` | normal / nether | `normal`, `nether`. |
| `compass` | spawn / random | `spawn`, `random`. |
| `clock` | normal / random | `normal`, `random`. |

[Atmospheres](API-Atmospheres) can further customize presentation using a keyed dimension scope.

### Initial spawn

Default: `{type="search",x=0,z=0,radius=64,yaw=0,pitch=0,fallback={type="fail"}}`.
Search radius is `0`–`256`. Initialization searches bounded terrain for safe ground. Fixed spawn uses
`{type="fixed",x=8.5,y=65,z=8.5}`; `y` is required, and optional yaw/pitch default to zero. Coordinates are feet
positions. X/Z must stay within the world border; fixed-spawn Y is `0`–`127`, pitch is `-90`–`90`.

Failed safe initialization refuses entry unless `fallback` explicitly declares a [platform](API-Teleportation#platforms).
For example:

```lua
spawn = {
    type = "search", radius = 64,
    fallback = {type = "platform", block = 1, width = 5, y = 64}
}
```

An explicit `exact` arrival with `safety="unchecked"` may initialize an otherwise unsafe or void dimension without
support or a platform. Use this only when the script provides its own safety behavior. Later safe arrivals still
validate actual terrain. The original generation anchor stays fixed after initialization, even if world spawn changes.

### Death and beds

| `respawn` | Behavior |
| --- | --- |
| `{type="local"}` | Respawn in this dimension, using a valid local bed when available, then its spawn. |
| `{type="dimension",dimension="minecraft:overworld"}` | Respawn in the named destination. |
| `{type="return",fallbackDimension="minecraft:overworld"}` | Use the remembered departure for the current arrival; fall back to the named dimension. |

Beds are remembered per dimension. The target's own respawn policy is not followed recursively. An unavailable or
unsafe destination falls back to a safe Overworld entry, with a visible explanation. Respawn keeps native death drops
and creates a fresh player; it does not restore the dead player's inventory. Living teleportation preserves inventory.

## Queries and generation selectors

| Method | Result |
| --- | --- |
| `dimension:previewChunk(world,chunkX,chunkZ)` | Detached [chunk preview](API-Worldgen-Terrain), or nil and a reason. |
| `dimension:sampleHeightOutput(world,name,x,z)` | Named height-output number, or nil and a reason. |

Both queries accept one `{x,z}` or `{x,y,z}` position table in place of X/Z; Y is ignored. `previewChunk` uses chunk indices, while `sampleHeightOutput` uses block coordinates. Exact integers are required.

The scoped `world` identifies the save; the dimension reference selects the queried target. Queries do not activate
worlds, allocate dimension IDs or generate population. Builtin raw previews return `native_preview_unavailable`.
An uninitialized original-spawn-dependent query returns `anchor_unavailable`; fixed declared spawns can supply their
anchor before initialization. Unknown output names return `unknown_output`.

Placements, ores, regional structures and natural spawns accept canonical dimension key/reference selections.
Use `{type="any_dimension"}` to opt into all dimensions. Omitted selections use each API's native-world default;
`both`/`all` mean Overworld and Nether. Fixed [anchors](API-Worldgen-Spatial-Fields) accept a
dimension key/reference. Atmosphere scopes use `{type="dimension",key=moon}`.

## Reloading and missing scripts

Initialized terrain must retain compatible world-shaping definitions. Changing a required generator, biome,
population input, seed or environment can make that dimension unavailable until its matching definitions are restored.
Cosmetic names can change. An already active world keeps its effective generation settings until it is left.
`world:getDimensionReference()` describes those effective settings, including coordinate scale.

Reopening a world restores its saved dimension before terrain loads. If that dimension or a required dependency is
missing or incompatible, a recovery screen offers retry/back and an explicit backup-and-rescue option. Rescue
preserves the save/player backup and relocates the player to Overworld. Missing unused dimensions do not prevent
loading a valid current world. Dimension data is retained when scripts are removed; there is no automatic replacement
with Minecraft terrain.

Native Nether portals keep their normal Overworld/Nether behavior. In custom dimensions they do not choose a destination;
scripts should call the separate [teleport API](API-Teleportation). Maps distinguish custom dimensions; compatibility
with other mods depends on their custom-dimension support.
