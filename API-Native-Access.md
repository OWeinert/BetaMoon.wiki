# Native Interop API

Access Minecraft and installed-mod Java classes from Lua, inspect and query their data, invoke methods,
and provide Lua-backed implementations.

`betamoon.native` provides retainable type/member references and exact values. Integrated event callbacks
expose `ctx.native` for scoped native operations. Minecraft names map to the running game; ordinary mod
classes can be used by their literal names without a dedicated BetaMoon adapter.

See [Discovery and Reflection](API-Native-Discovery) for class/member searches, attached source files and scan status.
See [Native interfaces and attachments](API-Native-Interfaces-and-Attachments) for Lua-backed Java interfaces,
reusable registration/removal contracts and world observers.
For native completion, exact member selection and source navigation,
[import your instance catalog into VS Code](VS-Code-and-LuaLS#add-your-instances-native-catalog).

See [Native class hosts](API-Native-Class-Hosts) for generated subclasses, exact override callbacks and owned class instances.

See [Bulk Native Data Queries](API-Native-Data-Queries) for reusable field/call selections and detached snapshots.

## Type references and reflection

`betamoon.native:type(name, options?)` creates an immutable reference. Names support Java primitives, `void`,
class names and readable arrays such as `int[]` and `net.minecraft.src.World[][]`. Creating references and
describing signatures does not initialize classes or allocate native arrays.

`options` accepts `names = "auto" | "mapped" | "runtime"`, `loaderId`, and `originId`. The default `auto` policy
maps known Minecraft names and preserves other names. `runtime` requests literal names. Discovery IDs select
a session's loader/origin; do not save them for later game launches.

| Reference operation | Result |
| --- | --- |
| `type:method(name, descriptor, options?)` | Exact immutable method reference. |
| `type:field(name, descriptor?, options?)` | Immutable field reference; omit the descriptor only when unambiguous. |
| `type:constructor(descriptor)` | Constructor reference; its descriptor must return `V`. |
| `reference:describe(options?)` | Read-only metadata, or `nil, reason, detail`. Member descriptions take no options. |

Member options accept `names`, `descriptorNames`, and `declaringType` as a class name/type reference. Descriptor
components map known Minecraft types even inside an otherwise literal mod signature. Use
`descriptorNames = "runtime"` for an already obfuscated descriptor. Fields also accept the options table as
their second argument when omitting the descriptor.

Type references expose `name`, `descriptor`, `names`, optional `loaderId`/`originId`, `dimensions`, and an
array's immediate `componentType`. Method references expose `lookupType`, optional `declaringType`, `name`,
`descriptor`, `names`, `descriptorNames`, `parameterTypes`, and `returnType`. Field references expose
`valueType` when a descriptor was supplied. These are reusable references, not bound receivers.

```lua
local native = betamoon.native
local World = native:type("net.minecraft.src.World")
local GetBlockId = World:method("getBlockId", "(III)I")
local resultType = GetBlockId.returnType
local arrayInfo = native:describe(native:type("int[][]"))
assert(resultType.name == "int")
assert(arrayInfo.componentType.name == "int[]")
```

`betamoon.native:describe(referenceOrName, options?)` inspects types or exact members. Type information includes
`ref`, `name`, `kind`, `descriptor`, generation/coverage and available source/origin information. Classes have
`superType`, `interfaceTypes`, modifiers and a `members` query filter. Enums include constant metadata without
initializing their values. Primitive information includes numeric kind, width and signedness where applicable;
arrays include immediate component, leaf `elementType`, and dimensions.

Field information has `ref`, `lookupType`, `declaringTypeRef`, `valueType` and flags. Method/constructor
information has ordered `parameters`; each entry contains a zero-based native `index`, a type reference and
an optional name. The parameter list itself is one-based Lua data. Methods also have `returnType`, static,
bridge, synthetic and varargs flags. Generic signatures remain optional; erased JVM descriptors select calls.
Inherited descriptions retain the actual declaration owner. Select `declaringType` to resolve field hiding.

Metadata reports class-file evidence, which can differ from a transformed live class. Binding checks the live
member again. An incomplete catalog returns `index_incomplete`; it does not establish runtime absence.

## Scoped access and roots

Use `ctx.native` inside an eligible event, action, entity, tile, system, input or container callback.
[Scripted method hooks](API-Hooks) expose read-only prepared native access through `call.native`; their explicit
argument/result edits have separate checked permissions and do not grant general native writes.
Native effects require a permitted current local-world scope; callbacks without a current local world and
read-only callbacks do not grant unknown effects or first-time binding. References,
metadata queries and detached exact values remain usable without an executable scope.

| Access operation | Behavior |
| --- | --- |
| `native:bind(typeOrName, options?)` | Bound class view, or `nil, reason, detail` for an unavailable target; does not request class initialization. |
| `native:bind(methodRefOrInfoOrRecord)` | Scoped exact method view; no receiver is captured. Also accepts constructor references. |
| `native:call(typeOrName, methodName, receiver, ...)` | One name-based method-call form with deterministic overload selection. |
| `native:direct()` | Explicit broader policy view with the same scope and inherited restrictions. |
| `native:client()`, `:world()`, `:player()`, `:screen()`, `:subject()` | Current scoped object view, or `nil, reason` when that root is unavailable. |
| `native:array(componentType, lengthOrValues)` | Typed zero-based native array from a bounded length or dense one-based Lua sequence. |
| `native:describe()` | Read-only phase, side, lifetime and current effect permissions. |
| `native:copy(object, options?)` | Independent owned primitive-array or native ItemStack copy; a mutable callback is required. |
| `native:retain(object, options)` | Explicit direct retention with a named lifetime and optional native disposer. |
| `native:use(handle)` | Borrow the same owned object into this callback. |
| `native:release(handle)` | Direct release/disposal; repeated release in the same owner generation is harmless. |

`ctx.native` is optional when the native runtime is unavailable. Available contexts include public events;
block/item actions and queries; block ticks; entity lifecycle, interaction, damage, AI, timers, states,
parts, sensors and impacts; tile callbacks; multiblocks; world services; logical networks; capability
operations; particle updates; hotkeys; input actions/controllers; and container controls/presentation.
The callback's existing restrictions apply. Input actions/controllers, entity modifiers, capability queries,
GUI bindings and presentation events remain read-only for gameplay. Hotkeys preserve their existing local
gameplay authority. Client callbacks without a world expose current client/screen roots for prepared reads.
An entity/tile callback's `subject()` is that actual object; `player()` is the current local player.

`players:withLocal` supports `betamoon.native:withContext` inside its callback; the player argument itself
does not gain a `native` field. Nested calls inherit enclosing restrictions. Declaration, initialization,
unload, config changes/migrations, resource predicates, recipe matchers and unintegrated callbacks permit
native metadata only. Rendering does not add an executable native entry.

`betamoon.native:withContext(function(native) ... end)` derives a fresh scope from an already integrated native
callback. It does not make an unrelated function or read-only binding mutable. Returned views from that inner
scope expire when it ends.

```lua
local World = betamoon.native:type("net.minecraft.src.World")
local GetBlockId = World:method("getBlockId", "(III)I")

function modInit()
    betamoon.events:on("world_tick", function(ctx)
        if not ctx.native then return end
        local native = ctx.native:direct()
        local world = native:world()
        if not world then return end

        local method = assert(native:bind(GetBlockId))
        local blockId = method:call(world, 10, 64, 10)
        -- Retain copied blockId data for later display.
    end)
end
```

Bound class/object/method/field/constructor views expire when the callback ends. Owner unload, another
thread, and changed world/player/screen identities also invalidate access. Construction does not create
permanent ownership. Keep type/member references and copied data across callbacks; reacquire live objects.

## Calls, fields and constructors

Bound objects support readable public fields and ordinary colon method calls. Class views expose public
static fields/methods and `class:new(...)`. Use exact selectors for overloaded, hidden or reserved names:

| Bound operation | Contract |
| --- | --- |
| `view:method(name, descriptor, options?)` | Exact scoped method view. |
| `view:field(name, descriptor?, options?)` | Field view bound to this object or static class. |
| `class:constructor(descriptor)` | Exact constructor view. |
| `method:call(receiver, ...)` | Explicit native instance receiver, or explicit `nil` for static methods. |
| `field:get()` / `field:set(value)` | Validated read/write; final fields cannot be written. |
| `constructor:new(...)` | Scoped constructed result. |
| `view:describe()` | Read-only type/identity/policy diagnostics without calling native `toString()`. |
| `object:sameObject(other)` | Native reference identity without calling Java `equals()`. |
| `class:enum(name)` | Typed scoped enum value; initialization requires direct mutable access. |

`MethodRef:call(receiver, ...)` and `MethodInfo:call(receiver, ...)` acquire the current **managed** context.
They do not inherit another local variable's direct policy. Bind the reference/information through
`ctx.native:direct():bind(...)` when direct behavior is needed. Query results for methods include typed
`ref`, `parameters`, `returnType` and the same call convenience. Serialized method records must identify the
method kind, declaring class, name, exact descriptor and applicable name/origin/loader information.
For editor typing, bind a described method's `info.ref`, or call `info:call(...)` directly. Exact bound calls use
the descriptor's parameter and result types; ambiguous cross-origin reference types keep conservative bridge types.

The distributed [reflection lesson](https://github.com/OWeinert/BetaMoon/blob/main/examples/03_adv_24_native_reflection.lua)
and [world observer lesson](https://github.com/OWeinert/BetaMoon/blob/main/examples/03_adv_25_native_world_observer.lua)
demonstrate scoped receivers, loader selection and automatic listener cleanup.

Static selected/generic calls require an explicit `nil` receiver placeholder. A successful Java `void` call
returns no Lua values. A successful reference-null result returns `betamoon.native.NULL`, which differs from
the `nil, reason` used for lookup failure.

Native helpers reserve their names on the applicable views: `describe`, `method`, `field`, `sameObject`,
`new`, `constructor`, `enum`, and container helpers below. A native field/method collision raises an error.
Exact `field(...)`/`method(...)` selection accesses the intended native member.

### Nonpublic and deeper fields

Exact selections through a direct view support private, protected and package-private members, including
public members of nonpublic declaring classes. There is no separate configuration toggle. Ordinary property
access stays public. Use the declaring owner to distinguish hidden superclass/subclass fields.

The following uses fictional mod classes and fields:

```lua
function inspectMenu(native, menu)
    -- menu was obtained through this callback's direct access view.
    local panel = menu:field("panel"):get()
    if panel == betamoon.native.NULL then return end
    local width = panel:field("width", "I", {
        declaringType = "example.mod.PanelBase"
    })
    local previous = width:get()
    width:set(previous + 10)
end
```

Each intermediate object stays scoped. Null traversal, denied JVM access, final writes, wrong receivers and
expired views produce distinct failures. Direct writes follow the native API's notification/save behavior;
BetaMoon does not add arbitrary mod bookkeeping automatically.

## Exact values and overload selection

| Operation/value | Behavior |
| --- | --- |
| `native:long(decimalTextOrSafeNumber)` | Exact signed 64-bit value; decimal text supports both extrema. |
| `native:value(type, value)` | Explicit primitive/string type; `long` delegates to the exact long rules. |
| `native.NULL` | Explicit Java null argument/result. |
| `native:null(type)` | Typed null for overload selection; `.type` retains its declaration. |
| `native:typeOf(viewOrExactValue)` | Actual native runtime type, or an exact scalar's represented type. |

Bare Lua numbers, strings, booleans and tables have no unique Java type for `typeOf`; use explicit factories.
Java null has no actual runtime type. A field's declared `valueType` can differ from the runtime type of its
non-null value.

Bare integral numbers prefer `int`, then applicable widening; finite fractional numbers prefer `double`.
Narrow overloads are range checked and can require explicit byte/short/char/float values to resolve ties.
Equal best matches raise `ambiguous_overload`; BetaMoon does not execute candidates to choose one. Booleans
require actual booleans. Fractions never silently become integers, arbitrary Lua tables never become Java
objects, and Java varargs require an explicit typed array.

```lua
local native = betamoon.native
local maximum = native:long("9223372036854775807")
assert(maximum:decimal() == "9223372036854775807")
assert(maximum:compare(native:long("9223372036854775806")) == 1)
local codeUnit = native:value("char", 55296)
assert(codeUnit:toNumber() == 55296)
```

Long results remain exact wrappers. `:decimal()` returns decimal text; `:compare(otherLong)` returns -1/0/1.
`:toNumber()` refuses unsafe long conversion, nonfinite values and signed-zero loss unless `{lossy=true}` is explicit.
Char values preserve UTF-16 code units. Invalid UTF-8 input is refused. Native strings containing unpaired
UTF-16 surrogates return exact wrappers that round-trip to Java; `:escaped()`, `:length()` and `:unit(index)`
inspect their escaped text, UTF-16 length and zero-based code units. Float/double factories accept explicit
`"NaN"`, `"Infinity"`, `"-Infinity"`, and `"-0.0"`. Nonfinite values and negative zero returned by Java retain
exact wrappers; nonfinite bare numeric arguments are refused.

## Arrays and collections

`native:array("int", {1, 2, 3})` uses a one-based Lua input sequence. The resulting Java view uses zero-based
indices: `array[0]`, `array[0] = value`, `:getAt(index)` and `:setAt(index, value)`. Lengths/input sequences are
limited to 16,384 elements. Arrays support primitive/reference components and preserve null positions with
`native.NULL`.

| Container operation | Behavior |
| --- | --- |
| `:length()` | Array/list length or map size. |
| `:getAt(key)` | Zero-based array/list index or map key. |
| `:setAt(key, value)` | Validated element/value mutation. |
| `:setAll(start, values)` | Arrays only; validates the whole batch before writing any element. |
| `:add(value)` | Append to a Java List. |
| `:removeAt(key)` | Remove a list element/map entry and return its converted value. |
| `:snapshot(limit?)` | `{items, detached, truncated, total}`; default 128, maximum 1,000 entries. |

Snapshots also stop at a 1 MiB payload estimate. Items use one-based Lua lists; map items are `{key, value}` pairs. Object elements remain scoped and
set `detached=false`; a shallow snapshot does not detach an arbitrary object graph. Array and exact standard
ArrayList/LinkedList reads have known behavior. Custom collection access and map operations can execute mod code and
require direct mutable access. No native iterator/getter is called just to describe an object.

Native `ItemStack.copy()` is verified and returns a separate scoped stack. Its lifetime still ends with the
callback. Use `access:copy(stack)` for an owned copy. Beta 1.7.3's NBT base has no native copy method; there is no generic recursive object/NBT copying
operation in this API.

A callback scope supports up to 16,384 distinct native values and 16,384 distinct prepared class/member
identities. Reuse selected handles within the callback; exceeding a scope limit reports `native_value_limit`.
Saved bound handles expire with their scope. Retainable type/member references remain reusable.

## Owned values and disposal

An owned handle can be saved between callbacks. `access:use(handle)` returns a fresh borrowed view of the
same object, with this access service's managed/direct policy. That view and objects traversed through it
expire with the callback or handle; releasing a handle does not grant another view access to a disposed object.
Handle status is detached: `handle:describe()` returns `type`, `lifetime` and `state`; `handle.type` is a type reference.

`access:copy(object, {lifetime = "owner" | "world"})` supports primitive arrays of at most 16,384 elements
and exact native ItemStack instances. The default lifetime is `owner`. Copies do not share array contents
or stack count/damage with the original. Mod subclasses, object arrays and arbitrary graphs need a specific
copy contract and are refused by this helper.

```lua
local counters
betamoon.events:on("world_tick", function(ctx)
    local access = ctx.native
    if not access then return end
    if not counters or counters:describe().state ~= "active" then
        counters = access:copy(access:array("int", {0, 0}), {lifetime = "world"})
    end
    local values = access:use(counters)
    values[0] = values[0] + 1
end)
```

`access:direct():retain(object, options)` requires `options.lifetime` explicitly. `owner` ends on script
unload/reload or session close; `world` also ends when the current world or local player is replaced.
Optional `dispose` is an exact instance method reference/information record with descriptor `()V`.
The method must accept that object; static methods, arguments and non-void returns are refused. A handle
stores no Lua disposer callback. Known client/world/entity/tile/screen objects cannot be retained this way.

```lua
local Resource = betamoon.native:type("example.mod.Resource")
-- Inside a permitted mutable callback:
betamoon.native:withContext(function(access)
    local direct = access:direct()
    local object = assert(direct:bind(Resource)):new()
    local handle = direct:retain(object, {
        lifetime = "world",
        dispose = Resource:method("close", "()V")
    })
    direct:release(handle)
end)
```

Arbitrary mod objects can contain hidden world references, registrations or resources. Direct retention
does not prove detachment, serialize objects, remove foreign registrations or reverse native effects.
Choose the lifetime and disposer required by that mod's API. Native references stored elsewhere by native
code remain that API's responsibility; retention is not automatic ownership of an entire object graph.

Cleanup invalidates handles immediately. Physical disposal waits for a permitted client lifecycle boundary.
Ordinary disposal runs in bounded slices, so a large unload can take several boundaries to finish. A failing
disposer is reported and does not stop the remaining cleanup. Screen navigation and required screen cleanup
finish at their allowed boundary. Session shutdown completes eligible remaining disposal.
Limits are 256 active handles per owner and 2,048 per session, with at most 16 owned dependencies in one
operation. Status values include `active`, `released`, `stale_owner`, `stale_world` and `session_closed`.

## Managed/direct behavior and failures

Managed access permits classified operations. Current coverage includes ordinary instance field reads,
arrays/standard ArrayList and LinkedList operations, verified String `length`/`charAt`/`substring`, native ItemStack copying,
and World block-ID/metadata reads in a mutable gameplay scope. World reads can load chunks and therefore are
not treated as pure UI queries. A mod override loses the base method's effect classification.
Curated Minecraft effects and copy adapters also require the actual game class identity; another loader's
class with the same name does not acquire that classification.

Unknown methods/constructors/static initialization require `direct()` and a permitted mutable context.
Direct access retains owner, thread, lifetime, read-only, local-world and teleport restrictions. First binding
and reflection preparation require an allowed gameplay or client preparation entry. A prepared private field read does not
make a later read-only callback writable.

`access:describe()` reports `phase` (`client`, `gameplay`, `query`, `binding`, `interface`, `hook`, `client_preparation` or `client_action`), `side`, `lifetime`,
`reads`, `gameplayWrites`, `directInitialization` and `directUnknownCalls`. The latter permissions describe
what explicit direct access could do in this context; they do not change a managed view's policy.
`bindingPreparation` reports whether exact executable bindings may be prepared. `clientResources` and
`clientActions` report curated resource preparation and authorized screen commands supplied by a host entry.
These permissions do not authorize arbitrary native methods, constructors, static initialization or gameplay
writes. Read-only paint/query callbacks cannot gain them through `withContext()`, `direct()` or saved views.
Normal gameplay entries retain their existing permissions. `attachments` reports whether the context can
install attachments; `hookEdits` is false.
Bound method/constructor `:describe()` includes the exact
identity/descriptor, effect, `effectConfidence` (`curated` or `unknown`), policy, nonpublic status and context.
Virtual receiver overrides are rechecked when calling; a base plan's classification does not approve an override.

Unavailable optional binds return `nil` with `class_not_found`, `member_not_found`, `side_absent`, or
`missing_dependency`. Ambiguous origins/loaders/overloads, invalid conversions, missing receiver placeholders,
`nonpublic_requires_direct`, `access_denied`, `final_field`, `null_receiver`, `expired_scope`, `stale_owner`,
`wrong_thread`, and `stale_environment` are errors. Native exceptions retain their member identity and cause
information for diagnostics. Catalog discovery and executable binding have separate availability guarantees.
Ownership also reports `borrowed_root`, `wrong_owner`, `owned_value_closed`, `stale_world`,
`native_owner_required` and explicit copy/ownership/depth limits. Session close invalidates existing executable
views with `native_session_closed`. Native execution failure counts and ownership totals appear in native status
and debug summaries without live object values.

Native execution status includes `client` counts for active sessions/resources, pending disposal/actions,
completed disposal, failures, cancelled actions and `oldestPendingMillis` for the oldest queued disposer. Replacing a screen, world or player, or unloading its
script, invalidates its prepared resources and queued commands. Disposal waits for an allowed client boundary.
Failure records include copied `capabilities` when an execution scope is available.
