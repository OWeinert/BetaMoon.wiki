# World services and data views

[Lua API](API-Documentation) / World services and data views

World services hold declared data once per saved world and run scheduled coordination outside individual blocks. World data views expose bounded, detached information through callback `ctx.world`.
Service declarations are structural and require a restart after changes.

## betamoon.systems:add(definition)

| Field | Meaning |
| --- | --- |
| `key` | Required `namespace:system/name`. |
| `data` | Optional persistent [structured fields](API-Structured-Data). |
| `tick.interval` | Optional interval from 1–1200 ticks; required with `onTick`. |
| `onLoad(ctx)` | Called when the gameplay world runtime loads. |
| `onTick(ctx)` | Called on matching world ticks. |
| `onUnload(ctx)` | Called before the runtime releases the world. |

The returned reference exposes `key`, `owner`, `exists`, and `tickInterval`; `betamoon.systems:get(key)` and
`getRequired(key)` perform lookup. `find/first/one` accept `key` and `owner`.

`service:override(...)` can change `onLoad`, `onTick`, `onUnload`, and `tickInterval`. Callback layers can call
`ctx:base()` once to invoke the next lower layer. The persistent data schema remains structural.

```lua
local clock = betamoon.systems:add {
    key = "mymod:system/clock",
    data = { seconds = { type = "integer", default = 0 } },
    tick = { interval = 20 },
    onTick = function(ctx)
        ctx.data:set("seconds", ctx.data:get("seconds") + 1)
    end
}
```

Service context contains `key`, `world`, and persistent `data:get/set/snapshot`. A callback failure disables that service runtime and reports one error. World services and logical-network gameplay callbacks run in integrated singleplayer worlds and do not run on dedicated servers.

## ctx.world:getSystemData(system)

Returns a detached table containing a registered service's current declared data, or nil when unavailable. It is read-only; service callbacks own mutations.

## World information

`ctx.world:getInfo()` returns ordinary world information plus `day`, `timeOfDay`, `celestialAngle`, `daytime`, `difficulty`, and build `height`.

## Block, tile, biome, and chunk views

These calls accept a position table where shown; numeric forms remain available.

| Method | Result |
| --- | --- |
| `getBlockView(position)` / `(x,y,z)` | Rich block/material/light/power snapshot, or nil when unloaded. |
| `getTile(position)` / `(x,y,z)` | Tile class/validity, detached BetaMoon data and up to 256 inventory slots, plus `getNbt`; nil when absent/unloaded. `inventoryTruncated` marks larger inventories. |
| `getBiomeData(position)` / `(x,z)` | Name, colors, surface IDs, weather flags, temperature, humidity. |
| `getChunk(position)` / `(x,z)` | Loaded chunk coordinates/bounds and bounded counts; nil when unloaded. Inputs are block coordinates. |

These methods do not load terrain.

## ctx.world:getPlayers(options)

Returns up to `limit` loaded players within `radius`, sorted nearest-first. Coordinates default to the callback origin. Radius is greater than zero and at most 128; limit is 1–128. Returned live entity handles expire with the callback.

## NBT view

`tile:getNbt()` captures bounded detached NBT while the callback remains active. The view supports:

- `has(key)`, `keys()`, `getType(key)`, and generic `get(key)`;
- `getString`, `getNumber`, `getBoolean`, `getCompound`, and `getList` with type checks.

NBT views are read-only and bounded by depth, node count, list length, string length, and byte-array length. They are intended for inspection and interoperability, while a stable mod API should prefer declared data and capability operations.

**Example:** [World service and data views](https://github.com/OWeinert/BetaMoon/blob/main/examples/03_adv_18_world_service_and_data.lua).
