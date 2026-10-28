# Bulk Native Data Queries

The [Native Interop API](API-Native-Access) can copy selected data from Minecraft and installed-mod objects
through reusable query plans. Results contain detached tables and scalars. Keep a result after the callback
ends, edit it, or use it to update your own UI state without retaining the sampled Java objects.

## Create a plan

`betamoon.native:dataPlan(definition)` creates an immutable plan without loading or initializing its target
classes. Create plans in regular scripts/modules, then reuse them in callbacks:

```lua
local Entity = betamoon.native:type("net.minecraft.src.Entity")
local positionPlan = betamoon.native:dataPlan({
    type = Entity,
    fields = {
        x = Entity:field("posX", "D"),
        y = Entity:field("posY", "D"),
        z = Entity:field("posZ", "D"),
    },
    maxBytes = 4096,
})

local lastPosition
function modInit()
    betamoon.events:on("world_tick", function(ctx)
        local player = ctx.native:player()
        if player then
            local value, reason = ctx.native:sample(positionPlan, player)
            if value then
                lastPosition = value
            else
                betamoon.log:info(reason)
            end
        end
    end)
end
```

| Definition field | Behavior |
| --- | --- |
| `type` | Required expected root type name or TypeRef, using normal name/origin/loader policies. |
| `fields` | Optional alias-to-FieldRef/FieldInfo map. A field projection uses `{field = ref, slice = ..., select = ...}`. Aliases run in canonical string order. |
| `calls` | Optional dense list of `{key, method, arguments?, slice?, select?}` using exact MethodRefs/MethodInfo and non-void results. Calls run after fields in list order. |
| `maxBytes` | Optional detached payload budget, 1–262144; defaults to 262144. |

Aliases are nonempty UTF-8 strings of at most 128 bytes and must be unique across fields and calls.
Definitions use plain tables, detached literal arguments and BetaMoon references/plans. Their contents are
copied when the plan is created. Plans retain no receiver, callback context or borrowed argument.
Metadata is limited to 256 KiB, 4096 nodes/arguments and eight nested plan levels. Each call accepts at most
255 arguments. Literal UTF-8 strings are limited to 16 KiB; exact-string literals to 8192 UTF-16 units.

## Sample one or many receivers

`access:sample(plan, receiver, inputs?)` returns `result`, or `nil, reason, detail` for a controlled refusal.
`access:sampleMany(plan, requests)` returns detached results in request order, or one refusal for the whole
batch. Requests are dense `{receiver = object, inputs = {...}}` records; an empty batch returns an empty table.
Use the current scoped native object as the receiver. For an owned object, first obtain a current view with
`access:use(handle)`. Static-only selections can use nil. Each selected static member uses its normal nil
receiver internally.

```lua
local World = betamoon.native:type("net.minecraft.src.World")
local blockPlan = betamoon.native:dataPlan({
    type = World,
    calls = {{
        key = "blockId",
        method = World:method("getBlockId", "(III)I"),
        arguments = {{input = "x"}, {input = "y"}, {input = "z"}},
    }},
    maxBytes = 4096,
})

-- Inside a world_tick callback; both positions belong to the same chunk.
if ctx.world:isLoaded(10, 10) then
    local access = ctx.native:direct()
    local values, reason, detail = access:sampleMany(blockPlan, {
        {receiver = access:world(), inputs = {x = 10, y = 64, z = 10}},
        {receiver = access:world(), inputs = {x = 11, y = 64, z = 10}},
    })
    if values then
        firstBlock = values[1].blockId
        secondBlock = values[2].blockId
    elseif detail then
        betamoon.log:info(reason .. ": " .. (detail.dataPath or "$"))
    end
end
```

Method arguments are immutable literal scalars/exact values or `{input = name}` references. Named inputs
can also supply current native views. Missing inputs and invalid numeric conversions are refused; fractions
are never rounded to integer coordinates. Java null uses `betamoon.native.NULL`.
`World.getBlockId` can load chunks: the script's loaded-chunk guard is still needed when that matters.
The query API does not infer method purity or domain policies from names.

## Select the receiver's exact runtime type

When discovery reports multiple definitions of the same class, an unqualified symbolic type can return
`ambiguous_loader`. Use `betamoon.native:typeOf(receiver)` to obtain a retainable TypeRef selecting that
object's actual class, loader and origin. Its member references can select inherited fields/methods too:

```lua
local positionType
local positionPlan

-- Inside a callback with a current player view.
local Player = betamoon.native:typeOf(player)
if positionType ~= Player then
    positionType = Player
    positionPlan = betamoon.native:dataPlan({
        type = Player,
        fields = {
            x = Player:field("posX", "D"),
            y = Player:field("posY", "D"),
            z = Player:field("posZ", "D"),
        },
    })
end
local position, reason = ctx.native:sample(positionPlan, player)
```

Keep `positionType` and `positionPlan` in the module's scope so later callbacks reuse them. Only the current
borrowed `player` is passed to sampling. Alternatively, select an explicit `originId`/`loaderId` in an ordinary
TypeRef, as described under [type references](API-Native-Access#type-references-and-reflection).
References/loader IDs describe the current instance session; create fresh selections after a game restart.

## Select nested objects, arrays, lists and maps

| Selection | Result |
| --- | --- |
| `select = anotherPlan` | Detached object record. The actual object must match the nested plan's expected type. |
| `select = {each = anotherPlan}` | Dense sequence of selected array/List element records. |
| `select = {each = true}` | Dense sequence of scalar array/List elements. Unprojected object elements are refused. |
| `select = {keys = keyPlan, values = valuePlan}` | Dense map entry records `{key, value}` in native iteration order. Either side can be omitted or `true` to copy scalars. `select = {}` selects scalar keys and values. |
| `slice = {start = 0, count = n}` | Zero-based range on an array/List selection; its full range must exist. Results start at Lua index 1. |

Primitive arrays can be copied directly, optionally with a slice. Object arrays and Lists use `each`;
object fields/results use a nested plan. Arrays and Lists preserve null positions. Map keys/values that are
objects need their own nested plans; map iteration order depends on the native implementation.
Maps do not accept slices. Null selections produce `native.NULL`, including null objects and collections.

```lua
local Chunk = betamoon.native:type("net.minecraft.src.Chunk")
local storagePlan = betamoon.native:dataPlan({
    type = Chunk,
    fields = {
        heights = {field = Chunk:field("heightMap", "[B"), slice = {start = 0, count = 256}},
        blocks = {field = Chunk:field("blocks", "[B"), slice = {start = 0, count = 512}},
    },
    maxBytes = 16384,
})
local copied, reason = access:sample(storagePlan, scopedChunk)
```

The example expects an already acquired scoped Chunk. Bytes remain signed Java bytes; block-byte unsigned
interpretation and light-nibble decoding belong to your script. Longs, UTF-16 characters, malformed UTF-16
strings and non-finite/negative-zero numbers retain the existing [exact-value representations](API-Native-Access).
Repeated shared objects can be selected on separate paths. Revisiting an ancestor during traversal is refused
as a cycle. There is no implicit deep object-graph copy.

## Permissions and preparation

First runtime preparation requires an eligible mutable callback. Reuse the same plan/access policy in later
callbacks to reuse prepared bindings. Prepared reads can run in read-only callbacks when every selected
operation permits them; a cold or evicted preparation is refused there. Runtime preparation belongs to the
current game session. Direct and managed selections preserve their own visibility checks.

Private/protected access requires explicit `:direct()`. Static access, initialization and unknown methods
retain the normal direct/mutable restrictions, even after preparation. Actual method overrides are checked
again. Exact ArrayList/LinkedList and array reads use the existing read policy; custom Lists and Maps retain normal
unknown-effect restrictions. A query does not make arbitrary collection methods pure.

Known receiver/input/selector/shape checks run before batch calls. Native return values still need validation
when acquired. State is checked after native calls and before publication, including owner/root replacement
and owned-handle release. A failure publishes no partial result sequence. Native effects that already occurred
are not rolled back. Native execution exceptions remain errors with their original causes; controlled failures
include `requestIndex` (one-based) and `dataPath` where applicable, plus diagnostic guidance.

## Bounds and consistency

Queries share limits across repeated sampling and nested native scopes in one callback: 4096 selected
values/operations, eight traversed native-object levels, 256 KiB of detached output and 256 KiB of runtime
input payload. Batches also allow at most 256 requests. The work budget includes preparation preflight and
collection operations, so fewer than 4096 output values can fit. Each plan's smaller `maxBytes` also applies.
Payload accounting includes scalar/container overhead and text bytes; it is not a measurement of Java/Lua heap
allocation. Exceeding a limit returns a refusal and does not reset the callback's consumed budget.

Queries run on the client thread. They do not freeze native state or provide a transaction across threads.
Detected structural collection changes are refused. An arbitrary native method can still block or take a long
time; work limits do not preempt it. Existing slow-callback reporting includes that native work.

## Sampling frequency

Reuse immutable plans and type/member references. Bind or sample through the current callback's `access`;
borrowed objects and selected handles expire with that callback. Detached results can be kept for later display.
Sample when data changes or at the cadence the feature needs, then redraw from the saved result.

Bulk sampling provides whole-request preflight, detached output and work/size limits. It can reduce repeated
crossings for larger selections; a few simple individual calls may cost less. Keep batches small enough for
their callback budget. A native method can still load or generate a chunk, perform I/O, or run other mod code;
work limits cannot interrupt that method. Use existing world/chunk APIs where they already supply the data,
and avoid repeatedly querying unloaded terrain just to refresh a display.
