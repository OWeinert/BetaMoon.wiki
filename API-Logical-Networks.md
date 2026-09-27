# Logical networks

[Lua API](API-Documentation) / Logical networks

Logical networks group loaded tile capabilities and schedule one callback per connected component. BetaMoon handles membership and topology; Lua defines transfer, signal, priority, loss, security, or other game rules.
Network declarations are structural and require a restart after changes.

## betamoon.logicalNetworks:add(definition)

| Field | Meaning |
| --- | --- |
| `key` | Required `namespace:network/name`. |
| `capability` | Required capability reference or key implemented by every node. |
| `topology` | Required topology definition below. |
| `tick.interval` | Optional component callback interval, 1–1200 ticks. Required with `onTick`. |
| `signal` | Optional typed state/pulse definition. |
| `canConnect(ctx)` | Optional read-only connection filter. Must return boolean. |
| `onTick(ctx)` | Optional mutable component callback. |
| `onPulse(ctx)` | Optional mutable pulse callback. Requires pulse/both signal mode. |

`get(key)` and `getRequired(key)` look up registered network references. References expose `key`, `owner`, `exists`,
`topology`, and `tickInterval`. `find/first/one` accept those identity fields.

`network:override(...)` can replace `canConnect`, `onTick`, `onPulse`, and `tickInterval`. Callback layers can call
`ctx:base()` once. Capability, topology, compatibility, and signal schemas remain structural.

## Topologies

| Type | Connections |
| --- | --- |
| `adjacent` | Compatible ports on the six neighboring block faces. |
| `wireless` | Same dimension, channel and compatibility values, within optional transmitter range. |
| `explicit` | Persistent endpoint IDs joined through `link`/`unlink`. |
| `hybrid` | Union of adjacent, wireless and explicit edges. Use distinct local channels so only intended gateways bridge wirelessly. |

Wireless/hybrid topology requires `channelField`. Optional fields are `roleField` (default `role`), `rangeField`, `enabledField`, `endpointField`, and up to eight `compatibilityFields`. These names must refer to scalar capability config/state fields. Roles `transmitter`, `receiver`, and `transceiver` participate wirelessly; another string remains local to adjacent/explicit edges. Range defaults to unlimited or may be greater than 0 and at most 1024.

Explicit topology requires a string or content-key `endpointField` from immutable capability config. Links use endpoint IDs and never load offline chunks. Destroying an endpoint removes its links; unloading its chunk keeps them for later reload.

## Component callback

`ctx.network` contains `key`, `topology`, ephemeral component `id`, and `size`. `ctx.nodes` is a deterministic position-ordered array. Each node exposes the capability proxy plus `network`, position, and optional endpoint.

```lua
onTick = function(ctx)
    local producers = ctx.nodes:find { config = { role = "producer" } }
    local consumers = ctx.nodes:find { config = { role = "consumer" } }

    for _, consumer in ipairs(consumers) do
        consumer:call("receive", { amount = 10 })
    end
end
```

`ctx.nodes:find { config = {...}, endpoint = ... }` returns matching nodes. `ctx.world` provides the normal scoped world API. Component IDs may change after split/merge and must not be saved as identity.

## Node handle

Tile callbacks obtain the current node through `ctx.entity.networks:get(network)` or `getRequired(network)`.

| Method | Behavior |
| --- | --- |
| `markDirty()` | Re-evaluates topology after script-controlled membership facts change. Capability state changes already do this. |
| `publish(value)` | Stores typed state for `state`/`both` signal mode. |
| `pulse(value)` | Queues one typed event for `pulse`/`both` mode. |
| `link(endpoint)` | Adds a persistent explicit/hybrid link; returns whether changed. |
| `unlink(endpoint)` | Removes that link; returns whether changed. |

## Signals

`signal.value` is a [structured field](API-Structured-Data). Mode is `state`, `pulse`, or `both`. State aggregation is `latest`, `any`, `all`, `maximum`, `minimum`, or `sum`; boolean and numeric aggregators require matching value types.

`ctx.signal` is the component's aggregated state. A pulse callback additionally receives `ctx.pulse` and its source position. Pulse queues and lifetime are bounded. `retainWithoutTransmitters = true` preserves a wireless transmitter's last publication in world data and lets compatible loaded receivers continue seeing it while that transmitter is unloaded.

Only loaded nodes receive callbacks. Removing/unloading a node invalidates membership; adjacent components split, wireless receivers go offline, and no operation force-loads terrain. Oversized networks or callback errors disable that network with an actionable error.

**Examples:** [energy network](https://github.com/OWeinert/BetaMoon/blob/main/examples/03_adv_15_energy_network.lua), [wireless trigger](https://github.com/OWeinert/BetaMoon/blob/main/examples/03_adv_16_wireless_trigger.lua), [hybrid gateways](https://github.com/OWeinert/BetaMoon/blob/main/examples/03_adv_17_hybrid_network.lua).
