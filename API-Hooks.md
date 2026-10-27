# Scripted Hooks API

`betamoon.hooks` lets a packaged Lua mod observe or edit an exact Minecraft or installed-mod method.
Use the [native catalog](API-Native-Discovery) and [VS Code tools](VS-Code-and-LuaLS) to find its declaring
class, method name and complete JVM descriptor. Minecraft names follow the [native name policies](API-Native-Access).

## Package and hook files

Create a [directory or ZIP package](Packaged-Lua-Mods) with this layout:

```text
block_updates/
    betamoon.mod.json
    betamoon.hooks.json
    main.lua
    state.lua
    hooks/world.lua
```

`betamoon.mod.json`:

```json
{
  "name": "Block Update Observer",
  "entrypoint": "main.lua"
}
```

`betamoon.hooks.json` contains only the hook-file paths, in loading order:

```json
[
  "hooks/world.lua"
]
```

Paths are relative to the package root, case-sensitive and use `/`. Each path must identify a distinct
`.lua` file inside the package. Standalone Lua mods need a directory or ZIP package to use companion hooks.
Do not also import listed hook files from the entrypoint.

`hooks/world.lua`:

```lua
local hooks = betamoon.hooks:createRegistry()
local World = betamoon.native:type("net.minecraft.src.World")

hooks:register({
    id = "block_update",
    target = World:method("markBlockNeedsUpdate", "(III)V"),
    at = "before",
    required = true,
}, function(call)
    local state = require("state")
    state.updates = state.updates + 1
    state.lastPosition = {
        x = call.arguments:get(0),
        y = call.arguments:get(1),
        z = call.arguments:get(2),
    }
end)
```

`state.lua`:

```lua
return { updates = 0, lastPosition = nil }
```

`main.lua`:

```lua
local state = require("state")

function modInit()
    state.updates = 0
    state.lastPosition = nil
end
```

Each listed file creates exactly one registry, which can contain multiple hooks or be explicitly empty.
BetaMoon captures it automatically; the file does not need to return it. IDs must be unique across the owner's
listed files. Neither JSON nor Lua declarations need an author-supplied format version.

Hook files are declaration-only at top level. Use pure local constants/helpers and symbolic native references
there. Put `require` and other runtime work inside callbacks. Hooks become active after the owning mod's
entrypoint and initialization succeed. Hook callbacks can then use the owner's ordinary module cache and state.
Listed files do not have separate lifecycle functions.

## Registry API

| Function | Behavior |
| --- | --- |
| `betamoon.hooks:createRegistry()` | Creates the current listed file's registry; unavailable in ordinary entrypoints and callbacks. |
| `registry:register(definition, callback)` | Snapshots a complete declaration and callback; returns an immutable token containing `id`. Registration does not invoke or activate the callback. |

Definitions are plain tables. Unknown fields, missing required fields, duplicate IDs and invalid descriptors
fail the owner's hook declarations. Mutating the supplied table afterwards cannot change the declaration.
The registry closes when its listed file finishes.

| Definition field | Values and behavior |
| --- | --- |
| `id` | Required stable owner-local identifier, up to 128 letters, digits or `_.:/-`. |
| `target` | Required exact native `MethodRef`, or the selector table below. Name the actual declaring class. |
| `at` | Required `"before"`, `"after"` or `"error"`. |
| `effects` | `"observe"` by default; `"edit"` enables supported operations in `before` or `after`. |
| `priority` | Signed 32-bit integer, default `0`. |
| `required` | Boolean, default `false`; unavailable required targets prevent owner initialization. |
| `thread` | Currently `"client"`, also the default. This checks the calling thread and does not schedule work. |
| `side` | Currently `"client"`, also the default. |

The equivalent selector-table target is:

```lua
local hooks = betamoon.hooks:createRegistry()
hooks:register({
    id = "block_update",
    target = {
        class = "net.minecraft.src.World",
        method = "markBlockNeedsUpdate",
        descriptor = "(III)V",
        names = "mapped",
    },
    at = "before",
}, function(call)
    local x = call.arguments:get(0)
end)
```

`class`, `method` and `descriptor` are required. `names` and `descriptorNames` accept `"auto"`, `"mapped"`
or `"runtime"` and default to `"auto"`. Unobfuscated installed-mod names can use `"runtime"`.
Hook targets cannot use session `loaderId`/`originId` selectors, overload wildcards or implicit inherited owners.

## Callback data

Every callback receives a fresh scoped `call`:

| Field | Meaning |
| --- | --- |
| `id`, `owner`, `site` | Hook ID, package owner ID and exact runtime method selector. |
| `mode` | `"before"`, `"after"` or `"error"`. |
| `receiver` | Borrowed native instance view; absent for static methods. |
| `arguments.count` | Number of Java parameters, excluding the receiver. |
| `arguments:get(index)` | Reads a zero-based Java parameter position; long/double still each occupy one position. |
| `native` | Fresh [Native Interop API](API-Native-Access), read-only and subject to enclosing restrictions. |
| `result` | Normal-return value in `after`; absent for void. Reflects this callback's staged result. |
| `exception` | In `error`, a detached diagnostic with `type` and bounded `message`. |

Java null is `betamoon.native.NULL`. Longs use the existing exact-long value and `:decimal()`/`:toNumber()`
conversions. Native objects and the complete call/argument views expire after the callback. Keep copied scalars
or detached diagnostics when retaining data. See [Native Interop API](API-Native-Access) for conversion and lifetime rules.

Observing or editing a call does not grant general world-write, attachment or unknown-call authority.
Native binding retains its existing preparation/effect restrictions; `:direct()` cannot promote a read-only callback.

## Typed edits

Declare `effects = "edit"` explicitly. Each callback stages its edits; BetaMoon validates and commits them
together only when that callback succeeds.

| Operation | Allowed phase |
| --- | --- |
| `call.arguments:set(index, value)` | `before`; exact conversion to the selected Java parameter type. |
| `call:cancel()` | `before` on a void method; skips the remaining entry callbacks and native body. |
| `call:returnValue(value)` | `before` on a non-void method; supplies an exact typed early result. |
| `call:setResult(value)` | `after` on a non-void method; transforms the normal result. |

Use explicit native null/long/exact values where required by [native conversions](API-Native-Access).
Fractional integers, overflow, incompatible objects and invalid nulls fail validation. An enclosing read-only
phase can also prohibit call edits.

Entry callbacks run from higher to lower priority. Each sees earlier committed argument changes.
The first successful early result/cancellation wins, and ordinary `after` callbacks do not run for that short circuit.
True native normal returns run `after` callbacks in reverse priority order, so higher-priority transforms see
lower-priority results. Entry/error ties use ascending canonical owner, then hook ID. After callbacks reverse
that complete ordering, including ties. `error` observes exceptional exits without
consuming or replacing the original exception.

## Failure and reload behavior

An observation callback failure disables that subscription for its current owner generation and preserves
native execution. An editing callback failure or invalid edit propagates a callback exception; it never fabricates
a successful default return. Error-observer failures cannot replace the original native exception.
`required` controls availability and does not change these callback-error rules.

Worker threads cannot enter the Lua callback or queue synchronous edits. Self-reentrant observation skips and
counts the nested call; unsupported editing recursion fails explicitly. Unloading an owner removes its callbacks
and invalidates its borrowed views.

Callback bodies, ordinary state modules, priorities, supported modes/effects and listed-file moves can reload
when the owner's exact target methods were prepared at startup. Another hook on one of that owner's prepared
methods can reload too. A new target or newly added package with targets requires a restart. Invalid or
restart-required hook preflight retains the active generation. See [reload and compatibility](Hot-Reload-and-Compatibility).

Exact declared private/protected methods are supported. Constructors, class initializers, abstract/native or
synchronized methods, bootstrap/JDK targets and BetaMoon's own dispatch internals are unavailable. Arbitrary
locals, instruction ordinals, class merging and new fields are outside this API. Callbacks cannot observe
initialization that occurred before their owner became active.

## Status and diagnostics

```lua
local page = betamoon.native:query({ kind = "hooks", owner = "block_updates", limit = 50 })
for _, item in ipairs(page.items) do
    betamoon.log:info(item.id .. ": " .. item.status)
end
```

Use `betamoon.native:status().hooks` for the current hook status and bounded diagnostics. Query records distinguish
prepared declarations, target sites, subscriptions and diagnostics; subscription records include phase order,
calls, failures, reentry skips, short circuits and callback time in nanoseconds. Source hashes identify evaluated
hook text separately from structural compatibility. `status` can filter an exact state/reason. Changing hook
subscriptions invalidates a paginated hook cursor; restart the query without its cursor.

Relevant reasons include `agent_unavailable`, `target_pending_load`, `target_loaded_too_early`, `match_failed`,
`dispatcher_not_visible`, `restart_required`, `declaration_mismatch`, `preparation_budget_exceeded` and
`callback_disabled`. Registry errors identify a missing/second/closed or mismatched registry context.
See [debug exports](Debugging-and-Reports) for `native_hooks.json`; the large native-catalog checkbox is separate.
An unavailable or incompatible hook agent leaves native discovery usable and reports its hook diagnostic.
Use the matching BetaMoon JAR for the installed mod and launcher agent, then restart after correcting a mismatch.

A package may list at most 32 files (256 KiB each, 1 MiB combined), with at most 64 definitions per package
and 512 per session. Top-level declaration work has instruction, recursion, helper-size and time limits;
keep expensive work in runtime callbacks. Failed declaration evaluation publishes no partial hook set.

For launchers whose working directory differs from the Minecraft instance, set
`-Dbetamoon.instanceDir=<absolute instance directory>` before startup. A root mismatch prevents hook activation
and reports the corrective path.

## Inspect failures and installed sites

`call.exception` in an error callback contains `type`, a bounded copied `message` and `nativeCauses`.
The cause evidence is detached and can be retained after the callback. It includes at most eight stored
causes and 2 KiB of UTF-8 per message, with cycle/truncation/unavailable markers. Native exception getters
and formatters are not executed to collect it. The original exception continues through the native call.

Use [hook-site queries](API-Native-Discovery#inspect-a-hook-site) for exact resolved targets, observed match
counts, installed capabilities and actionable refusals. In VS Code, **BetaMoon: Inspect Native Hook** displays
the same evidence from your imported catalog. Export again to update that evidence; editor inspection does
not check whether the hook is currently active in a running game.
