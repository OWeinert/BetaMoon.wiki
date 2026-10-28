# Native class hosts

Create a Lua-backed instance when a Minecraft or installed-mod consumer requires a Java class rather than an
interface. A host is an owned subclass of one public, non-final base. Creating it does not open a screen,
register a renderer or attach it to a consumer.

See [Native Interop API](API-Native-Access) for exact references, conversion, direct access and callback scopes;
see [attachments](API-Native-Interfaces-and-Attachments#reusable-direct-attachments) for reversible registration.

## Declare a reusable shape

`betamoon.native:hostType(definition)` returns immutable metadata. Declaration does not load or initialize a
native class, create an instance, or retain a callback or receiver.

| Field | Meaning |
| --- | --- |
| `base` | Class name or type reference for a public, non-final class. |
| `constructor` | Exact ConstructorRef or constructor information for a public/protected constructor declared by that base. |
| `overrides` | One to 128 distinct exact MethodRef/method-information entries. Include every required abstract method. |

```lua
local Screen = betamoon.native:type("net.minecraft.src.GuiScreen")
local Pause = Screen:method("doesGuiPauseGame", "()Z")
local screenType = betamoon.native:hostType({
    base = Screen,
    constructor = Screen:constructor("()V"),
    overrides = {Pause},
})

-- Call from an eligible native entry. Creating the host does not display it.
local function createScreen(ctx)
    return ctx.native:direct():newHost(screenType, {
        arguments = {},
        methods = {{
            method = Pause,
            callback = function(call)
                return false
            end,
            policy = "query",
            onClosed = "super",
        }},
        lifetime = "owner",
    })
end
```

Minecraft names and descriptors follow normal mapping policies. Literal installed-mod classes use their own
names; explicit loader/origin selectors distinguish duplicate definitions within the current game session.

## Create and configure an instance

`access:direct():newHost(hostType, options)` returns an owned class-host handle. Creation needs binding
preparation and native initialization/unknown-effect authority. The actual native `GuiScreen()` constructor
also supports an audited client-preparation entry. This does not grant arbitrary worldless initialization or
give ordinary callbacks a new scheduling API.

| Option | Meaning |
| --- | --- |
| `arguments` | Required dense constructor-argument array in exact descriptor order. Use `betamoon.native.NULL` for Java null entries. |
| `methods` | Required array containing exactly one callback entry for each selected override. |
| `lifetime` | Optional `"owner"` (default) or `"world"`. Live world/player/entity/tile/screen constructor inputs require world lifetime. |
| `setup` | Optional `function(ctx)` after native construction and ownership registration, before Lua overrides activate. |
| `dispose` | Optional exact instance MethodRef/information with descriptor `()V`. Curated client screens support only native `onGuiClosed`. |

Each `methods` entry has required `method` and `callback`, plus optional `policy` and `onClosed`:

| Field | Meaning |
| --- | --- |
| `method` | One exact method selected by the immutable shape. |
| `callback` | `function(ctx, ...nativeArguments)`; return one native-compatible value, or no value for void. |
| `policy` | `"query"` (default) or `"gameplay"`. Gameplay additionally requires an audited mutable enclosing caller. |
| `onClosed` | `"super"`, `"error"`, or void-only `"noop"`. Defaults to super for concrete methods and error for abstract methods. |

`setup` receives scoped `ctx.native` and `ctx.receiver`. Its permissions come from creation; use direct access
for unknown native effects. Saved views expire when setup returns. A setup failure prevents activation and
closes the owned lease; arbitrary native side effects performed during setup are not automatically undone.

The handle exposes `type` (the actual generated subclass), `base` and `host:describe()`. Description returns
`base`, an immutable `shape` fingerprint, and `ownership` with `type`, `lifetime` and `state`. It contains no
live instance. Use `access:use(host)` to borrow that instance into the current callback, and
`access:direct():release(host)` to invalidate it. Ordinary retention still refuses borrowed game roots.

## Override callbacks and exact super calls

Each callback receives a fresh context with `native`, `receiver` and the selected `method` reference. Native
arguments follow it in descriptor order. Normal native conversion validates arguments and results, including
primitive widths, arrays and explicit null. All live views and callback helpers expire on exit.

`ctx:callSuper(...)` invokes the concrete native implementation of this exact override, with an explicit full
argument list. It bypasses the scripted override. An abstract method has no super body. Super calls have
unknown native effects: a query callback cannot use them, and gameplay policy still inherits its caller's
restrictions. A super call may return a scoped native view; it does not extend that view's lifetime.

```lua
-- For an installed mod's concrete calculation method, selected in hostType.overrides:
local override = {
    method = Calculate,
    policy = "gameplay",
    callback = function(ctx, amount)
        local nativeResult = ctx:callSuper(amount)
        return nativeResult + 1
    end,
}
```

Same-host reentry into its active override is refused; nested host callbacks are limited to 16. A thread,
callback or return-conversion failure disables that instance and reports the failure. Subsequent native calls
follow its closed policy. Other owners and instances keep their callbacks. `Object` methods retain normal
native behavior unless explicitly selected; selected methods use the same callback rules.

## Construction and closed instances

A native constructor may call virtual methods before the host is ready. Concrete overrides use the native
super body during construction/setup and while the owning script is still initializing. Required abstract
calls before activation fail with `unsupported_native_host_construction` (or `owner_not_ready` during owner
initialization). Lua never receives a partially initialized `this`; no replacement return value is invented.
Throwing constructors and failed setup never activate escaped instances.

Owner unload/fault, release, native-session closure and world/player replacement for world lifetime invalidate
callbacks before deferred native cleanup. A foreign consumer retaining an old Java instance cannot acquire
callbacks from a reloaded script. Concrete `super` fallback retains native behavior; `noop` is allowed only
for void methods; `error` refuses the call. Choose cleanup and closed behavior for the consumer's real contract.

## Attach to a class consumer

The existing `access:direct():attach(options)` accepts class-host handles as well as interface implementations.
Both exact add/remove methods must take the same reference type, accept the generated instance, and return
void. Their static/instance modes must agree. The supplied removal contract must remove the same installed
identity and clean a partial registration; it is called with that exact instance, deferred outside dispatch.

```lua
local Consumer = betamoon.native:type("example.mod.RendererRegistry")
local attachment = ctx.native:direct():attach({
    implementation = host,
    receiver = registry,
    add = Consumer:method("add", "(Lexample/mod/Renderer;)V"),
    remove = Consumer:method("remove", "(Lexample/mod/Renderer;)V"),
    lifetime = "world",
})
local state = attachment:describe() -- implementation contains the host's base/shape/ownership metadata
attachment:close()
```

Use this only when the consumer actually provides that matching reversible contract. A partially failing
registration disables callbacks before deferred removal; detach/disposal failures are reported. Managed
cleanup does not restore an entire collection or remove unrelated registrations.

## Supported boundaries

Overrides must be inherited public/protected virtual methods. Private, final, static, native and synchronized
overrides are refused. Constructors and all exposed signature/enclosing types must be accessible from the
base's actual loader. Inaccessible runtime-package abstract requirements are refused. Public/protected native
access does not make every base safely subclassable.

Exact descriptors distinguish overloads. For covariant returns, select the most-specific return descriptor
once; compatible required abstract descriptors receive bridges. Inherited concrete/default behavior stays
native unless selected. Shape preparation is bounded to 256 distinct shapes per native session and 64
generation attempts per actual base definition before restart. Existing shapes remain reusable at the limit.
Callback reload reuses the class; it never transfers callbacks to old instances.

Actual `GuiScreen` and `TileEntitySpecialRenderer` contracts are supported, subject to these rules and prepared
consumer setup. A renderer class is not a Lua drawing API. Screen controls, prepared drawing, entity creation,
inventory transactions and persistence have their own APIs and contracts.
