# Capabilities

[Lua API](API-Documentation) / Capabilities

Capabilities define reusable typed behavior contracts for BetaMoon tile entities. A contract declares persistent per-tile state, immutable attachment configuration, and operations. Different tile types can implement the same operations differently, so a network or neighboring machine can use them through one interface.

## betamoon.capabilities:add(definition)

Registers during `modInit()` and returns a capability reference with `key`.
Capability contracts and attachments are structural registrations; changes require a restart.

| Field | Meaning |
| --- | --- |
| `key` | Required `namespace:capability/name`. |
| `state` | Optional [structured fields](API-Structured-Data), saved separately on every attached tile. |
| `config` | Optional structured fields supplied by each attachment. Fields without declared defaults are required. |
| `operations` | Optional map of operation names to typed definitions. |

An operation accepts optional `request` and `response` field maps. `mode = "query"` is the default and prevents gameplay mutation. `mode = "action"` permits mutation when its caller is also in a mutable callback.

```lua
local energy = betamoon.capabilities:add {
    key = "mymod:capability/energy",
    state = { stored = { type = "integer", default = 0 } },
    config = { capacity = { type = "integer" } },
    operations = {
        status = {
            mode = "query",
            response = { stored = { type = "integer" } }
        },
        receive = {
            mode = "action",
            request = { amount = { type = "integer" } },
            response = { accepted = { type = "integer" } }
        }
    }
}
```

`betamoon.capabilities:get(key)` returns a reference or nil. `getRequired(key)` returns one or raises an error.
References expose `key`, `owner`, and `exists`. `find/first/one` accept `key` and `owner`.

### capability:override(definition)

Overrides implementations of already declared operations through `changes.operations`. Schemas and attachment
configuration remain unchanged. An override receives the normal `(ctx, request)` arguments and can call
`ctx:base()` to invoke the next lower implementation once.

```lua
local patch = energy:override {
    changes = { operations = {
        status = function(ctx, request)
            local result = ctx:base()
            result.stored = math.min(result.stored, 1000)
            return result
        end
    } }
}
```

## Tile attachment

Add an array entry to `tileEntities:add { capabilities = ... }`.

```lua
capabilities = {{
    capability = energy,
    config = { capacity = 4000 },
    ports = { north = "energy", south = "energy", east = false },
    operations = {
        status = function(ctx)
            return { stored = ctx.capability.data:get("stored") }
        end,
        receive = function(ctx, request)
            local stored = ctx.capability.data:get("stored")
            local accepted = math.min(request.amount, ctx.capability.config.capacity - stored)
            ctx.capability.data:set("stored", stored + accepted)
            return { accepted = accepted }
        end
    }
}}
```

Every declared operation needs an implementation. `ports` accepts the six absolute faces and `front`, `back`, `left`, `right` on horizontally facing blocks. Values may be a port name or `false` to close that face. Omitted ports use the default port.

Operation callbacks receive `ctx.capability.data`, detached `ctx.capability.config`, `ctx.world`, position fields, and `ctx.entity.data/capabilities`. Requests and responses must exactly match their schemas. A callback error, illegal query mutation, or invalid response rolls state back and disables that operation for the instance to prevent repeated corruption.

## Local access

Tile callbacks expose `ctx.entity.capabilities`:

```lua
local value = ctx.entity.capabilities:get(energy)
local required = ctx.entity.capabilities:getRequired("mymod:capability/energy")
required.data:set("stored", 20)
local response = required:call("status", {})
```

Local proxies expose `key`, `position`, `config`, `data`, and `call(operation, request)`. `data:get`, `data:set`, and `data:snapshot` operate on persistent capability state.

## External access

`ctx.world:getCapability(position, capability, face)` or `getCapability(x, y, z, capability, face)` returns an operation-only proxy, or nil if the chunk/tile/capability/face is unavailable. It never loads a chunk.

```lua
local target = ctx.world:getCapability(ctx.x + 1, ctx.y, ctx.z, energy, "west")
if target then
    local result = target:call("receive", { amount = 10 })
end
```

External callers cannot read or write capability state directly. Proxies and callback contexts expire when the callback returns, and stale proxies reject calls after a tile is removed or replaced. Calls are bounded by nesting depth and a per-world tick budget.

**Example:** [Energy network](https://github.com/OWeinert/BetaMoon/blob/main/examples/03_adv_15_energy_network.lua).
