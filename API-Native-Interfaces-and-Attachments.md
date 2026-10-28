# Native interfaces and attachments

Use a Lua-backed Java interface implementation when a native Minecraft/mod API expects a listener or another
interface object. An attachment registers that implementation with a consumer and manages its removal.
These operations are separate: creating an implementation does not register it anywhere.

See [Native class hosts](API-Native-Class-Hosts) when the consumer requires a class instead of an interface.

See [Native Interop API](API-Native-Access) for type references, exact descriptors, scoped views and direct access.

## Creating an implementation

`access:direct():implement(options)` returns an owned implementation handle. Create it in a permitted mutable
callback; declarations, bindings and queries cannot create proxies or initialize interface dependencies.

| Option | Meaning |
| --- | --- |
| `interfaces` | Dense list of one to eight public interface names/type references. One existing classloader must see every exact interface identity. |
| `methods` | Dense list of `{method = exactMethod, callback = function(ctx, ...) ... end, policy? = ...}` entries. |
| `policy` | `"query"` by default, or `"gameplay"`. See callback policies below. |
| `lifetime` | `"owner"` by default, or `"world"` for the current world/local-player identity. |

Each `method` accepts an exact method reference, method information or a validated serialized method record.
Use the canonical Minecraft name/descriptor for mapped interfaces and literal names for ordinary mods.
Supply every abstract and Java default instance method. Default bodies are not called implicitly. Static
interface methods do not need callbacks. Marker interfaces can use an empty methods list.

```lua
local Calculator = betamoon.native:type("example.mod.Calculator")
-- Inside a permitted mutable callback; replace this illustrative interface with an installed API:
local implementation = ctx.native:direct():implement({
    interfaces = {Calculator},
    methods = {
        {
            method = Calculator:method("sum", "(II)I"),
            callback = function(call, left, right)
                return left + right
            end
        }
    }
})
```

Overloads use separate exact descriptors. Compatible inherited duplicates share a callback for the same
runtime name/descriptor; conflicting returns or duplicate callback entries are refused. Public interfaces
from different loaders work only when a single existing loader sees them by exact Class identity. No new
classloader is invented to join incompatible mod loaders. Nonpublic interfaces are refused.

`implementation.interfaces` contains the selected type references. `implementation.type` describes the actual
generated proxy type. `implementation:describe()` returns `{interfaces, policy, ownership}`; `ownership`
contains `type`, `lifetime` and `state`. This detached record carries no callback or native consumer.

`access:use(implementation)` borrows the real proxy into the current callback for passing to native methods.
`access:direct():release(implementation)` disables it and expires its borrowed views. An implementation can be
retained between callbacks, but its borrowed views cannot. Java `equals`, `hashCode` and `toString` use stable
identity behavior and never enter Lua, including after close.

## Callback arguments, returns and policy

Callbacks receive `ctx` followed by the native arguments. `ctx.native` is fresh invocation-scoped access;
`ctx.method` is the selected exact interface method reference. Argument objects and descendants expire on
callback return. Keep scalar data or deliberately supported copies instead of saving a borrowed view.

| Policy | Callback behavior |
| --- | --- |
| `query` | Client thread, read-only native and high-level context. Fresh current roots are supplied when available. No initialization, unknown direct calls or gameplay writes. |
| `gameplay` | Requires an already audited enclosing native callback and inherits all of its restrictions. An enclosing query stays read-only. A standalone native caller cannot grant gameplay authority. |

Neither policy enters Lua from a worker thread or queues borrowed arguments for later Lua execution.
Each exact method entry can override the implementation's default with `policy = "query"` or `"gameplay"`.
This supports interfaces that combine read-only queries and mutable operations. The inherited restrictions
still apply per invocation. The world observer accepts only query policies.
Recursion is bounded by the native callback depth limit of 16. A metadata-only enclosing callback cannot
promote itself through an implementation. Callback execution has the declaring script's attribution.

Return exactly one native-compatible value for a non-void method. Numeric ranges, exact longs, typed nulls,
arrays and reference assignability use the normal [native conversion rules](API-Native-Access#exact-values-and-overload-selection).
Return `betamoon.native.NULL` for Java null; Lua nil is not a native object. Void callbacks return no value.
No invented successful boolean, number or object is returned after a failure.

A generic callback error, invalid return, unexpected worker call or unsupported entry disables the whole
implementation and reports a typed failure to its native caller. Its attachment then requests removal.
Expired owner/world/session callbacks cannot enter the old Lua generation. Closing clears Lua dispatch
references even when foreign native code retains the proxy.

## Reusable direct attachments

`access:direct():attach(options)` returns an attachment token. The implementation may belong to at most one
managed attachment. Both must belong to the executing owner and current native session.

| Option | Meaning |
| --- | --- |
| `implementation` | Owned handle returned by `implement` or [`newHost`](API-Native-Class-Hosts). |
| `receiver` | Current native consumer view; omit for static registration/removal. |
| `add` | Exact registration method reference/information/record. |
| `remove` | Exact matching removal method reference/information/record. |
| `lifetime` | Required `"owner"` or `"world"`. Known live client/world/entity/tile/screen roots require world lifetime. |

The contract supports methods with one argument of the same reference type and a void return:
`(ReferenceType)V`. The parameter may be an interface or class and must accept the generated instance. Both methods must agree on static versus instance invocation; an instance receiver must
implement both declaring types. Both operations and the lifetime are validated before installation.

```lua
local Listener = betamoon.native:type("example.mod.Listener")
local Consumer = betamoon.native:type("example.mod.Consumer")
-- In a mutable callback, with the installed mod's consumer view and implementation:
local token = ctx.native:direct():attach({
    implementation = implementation,
    receiver = consumer,
    add = Consumer:method("addListener", "(Lexample/mod/Listener;)V"),
    remove = Consumer:method("removeListener", "(Lexample/mod/Listener;)V"),
    lifetime = "world"
})
```

This direct descriptor asserts that removal accepts the same installed identity and can clean a partial
registration, including when its proxy is already disabled. A registration exception disables dispatch and
schedules that removal. Names do not establish
purity or reversibility. Registration keys, extra registration arguments and consumers with no correct removal
operation need their own direct lifecycle integration; they are outside this descriptor's supported contract.

`token.implementation` is the owned implementation handle. `token:close()` immediately disables its callbacks
and requests removal. It is idempotent in the current owner generation and may be called from an integrated
read-only callback: it runs no native consumer code there. Physical removal waits for a permitted client
lifecycle boundary, preserving other listeners while a native list is being iterated.

`token:describe()` returns `{state, implementation}` with detached implementation information. States are
`prepared`, `installing`, `active`, `pending_removal`, `closed` and `detach_failed`. A removal failure is
reported and does not prevent other cleanup; it does not reactivate callbacks or undo unrelated side effects.
Native removal is not retried automatically. The token retains status without retaining the consumer.

Owner unload/reload, implementation release/fault, world/player replacement for world lifetimes, owned-host
invalidation and session close use the same cleanup path. A closing session preserves deferred removal work
until the next client lifecycle boundary. Arbitrary direct consumers may keep their own references or effects;
this API does not restore a whole native collection or prove that an arbitrary mod object is detached.

## Observing the current world

`access:observeWorld({methods = {...}})` creates and registers an `IWorldAccess` observer on the current local
world. It uses world lifetime and read-only callbacks. Supply exact method/callback entries as above; omitted
void methods receive audited no-op implementations based on the actual interface contract.

```lua
local WorldAccess = betamoon.native:type("net.minecraft.src.IWorldAccess")
local observer
local updates = 0

betamoon.events:on("world_tick", function(ctx)
    local access = ctx.native
    if not access then return end
    if observer and observer:describe().state == "active" then return end

    observer = access:observeWorld({
        methods = {
            {
                method = WorldAccess:method("markBlockAndNeighborsNeedsUpdate", "(III)V"),
                callback = function(call, x, y, z)
                    updates = updates + 1
                    -- Keep coordinates/scalars for later update logic or display.
                end
            }
        }
    })
end)
```

These notifications concern rendering, sounds, particles and world observation. They are not a complete
authoritative block-change journal. The callback cannot mutate the world, initialize new bindings or call an
unknown mod getter through direct access. Prepare selectors/data during a permitted update callback.

The world adapter disables/no-ops on observer failure, closed state or unexpected off-thread invocation;
it never supplies a fake synchronous result because its methods are void. Other native listeners remain
installed and continue receiving notifications. Overridden world registration/removal methods require an
explicit direct attachment instead of this managed adapter.

Interface contracts are limited to 256 distinct methods. Lifecycle registries allow at most 256 queued/active
implementations per owner and 2,048 per session; active/deferred attachments share a process limit of 2,048.
See [Native discovery status](API-Native-Discovery#queries) for detached diagnostic counts.
