# Scripted Hooks API

`betamoon.hooks` lets a packaged Lua mod observe or edit an exact Minecraft or installed-mod method,
or observe a declaring constructor returning successfully.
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
| `target` | Required exact native `MethodRef`, `ConstructorRef` for `constructed`, or the corresponding selector table. Name the actual declaring class. |
| `at` | Required `"before"`, `"after"`, `"error"`, `"around"`, `"constructed"` or an operation selector below. |
| `effects` | `"observe"` by default; `"edit"` enables supported operations in `before`/`after` and is required for `around`. |
| `nativeErrors` | Around only: `"propagate"` (default) or explicit `"recover"`. |
| `reentry` | Around only: `"native"` (default) or `"error"`. |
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
Name the exact class declaring an override; its public/protected virtual ancestor's mapped method name is
resolved when matching class bytes are available. Private and static methods do not inherit those names.

## Callback data

Every callback receives a fresh scoped `call`:

| Field | Meaning |
| --- | --- |
| `id`, `owner`, `site` | Hook ID, package owner ID and exact runtime method selector. |
| `mode` | `"before"`, `"after"`, `"error"` or `"around"`. |
| `receiver` | Borrowed native instance view; absent for static methods. |
| `arguments.count` | Number of Java parameters, excluding the receiver. |
| `arguments:get(index)` | Reads a zero-based Java parameter position; long/double still each occupy one position. |
| `native` | Fresh [Native Interop API](API-Native-Access), read-only and subject to enclosing restrictions. |
| `result` | Normal-return value in `after`; absent for void. Reflects this callback's staged result. |
| `exception` | In `error`, a detached diagnostic with `type` and bounded `message`. |
| `failure` | After a failed around continuation: scoped opaque evidence with `type`, `message` and copied `nativeCauses`; no live Throwable. |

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
| `call.arguments:set(index, value)` | `before`, or `around` before continuing; exact conversion to the selected Java parameter type. |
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

## Selected call and field operations

Use a structured `at` to select one instruction **inside** `target`. The referenced member has its own
exact operand owner, name, descriptor and name policies; it need not belong to the containing class.

```lua
local hooks = betamoon.hooks:createRegistry()
local Controller = betamoon.native:type("net.minecraft.src.PlayerControllerSP")
local Block = betamoon.native:type("net.minecraft.src.Block")
hooks:register({
    id = "mining_strength",
    target = Controller:method("sendBlockRemoving", "(IIII)V"),
    at = {
        kind = "invoke_after",
        method = Block:method("blockStrength",
            "(Lnet/minecraft/src/World;Lnet/minecraft/src/EntityPlayer;III)F"),
        ordinal = 0,
        matches = { exact = 1 },
    },
    effects = "edit",
    required = true,
}, function(call)
    call:setResult(call.result * 1.5)
end)
```

This changes mining strength at that use site; other calls to `Block.blockStrength` retain their results.
All four `at` fields are required. `ordinal` is zero-based; `matches.exact` is the total number of matching
instructions, from 1 to 65535. It must exceed the selected ordinal. A count mismatch makes the site unavailable.
The count covers exact owner/name/descriptor matches, including supported mapped aliases, before hook edits.
It does not count executions of a loop. Select overloads by complete descriptors.

| `kind` | Referenced member | Observation and supported edits |
| --- | --- | --- |
| `invoke_before` | `method`: exact `MethodRef` or method selector table | Runs after receiver/arguments have been evaluated. `arguments:get(index)` reads actual call operands; `arguments:set(index, value)` stages typed replacements. |
| `invoke_after` | `method`: exact `MethodRef` or method selector table | Runs only after native success. `result` and `setResult(value)` expose/transform a non-void return. Void calls can be observed. |
| `field_read` | `field`: exact `FieldRef` or field selector table | Runs after the original field read. `result` and `setResult(value)` expose/transform the typed read value. |
| `field_write` | `field`: exact `FieldRef` or field selector table | Runs before the original store. `value` and `setValue(value)` expose/transform its typed incoming value. |

A field selector table requires `class`, `field`, `descriptor`, and optionally `names`/`descriptorNames`.
An invocation uses the method selector table described above. These selectors require class operand owners;
array-owned instructions, constructors, class initializers, final-field stores and monitor operations are unavailable.
The containing target retains the ordinary method restrictions below. Native virtual/interface/static/special
dispatch, receiver null checks, exceptions, evaluation order and volatile accesses still run. Operations cannot
be skipped, continued manually or replaced wholesale, and their exceptions cannot be recovered by these points.

Operation callbacks have separate data from whole-method callbacks:

| Field or method | Meaning |
| --- | --- |
| `id`, `owner`, `site`, `mode`, `native` | Declaration identity, containing runtime selector, operation kind and read-only native access. |
| `point` | Immutable actual `id`, `kind`, numeric `opcode`, lowercase `opcodeName`, `opcodeIndex`, operand `owner`, `name`, `descriptor`, requested `ordinal` and matching count `matches`. Instruction indexes exclude labels/debug metadata. |
| `receiver` | Actual callee or field receiver; `native.NULL` for a null instance receiver, absent for static operations. |
| `arguments` | Invocation's actual argument buffer; field operations expose an empty argument list. After callbacks see committed before edits. |
| `enclosing.receiver`, `enclosing.site` | Separate containing method receiver and selector. |
| `enclosing.arguments` | Read-only containing entry arguments, even if method locals have since changed. |
| `result`, `setResult(value)` | Available for non-void `invoke_after` and `field_read`. |
| `value`, `setValue(value)` | Available for `field_write`. |

There is no `cancel`, `returnValue` or `proceed` on an operation call. Every live view expires on callback exit.
Edits require `effects="edit"` and an eligible enclosing entry; each callback commits atomically. A failed edit
before a call/store prevents that selected instruction; already evaluated arguments keep their effects. A failed
after/read edit cannot undo completed native effects. A failing observer is disabled and preserves native behavior.

Before-call/write callbacks run by descending priority, then owner/ID; after-call/read callbacks reverse that
complete order. Subscriptions are captured before the native instruction: callbacks activated while it executes
wait for the next operation; closed callbacks are skipped. Reentered observations skip the entered owner/site;
reentered edits fail. Operation edits do not grant general native mutation authority. If a completed native
operation invalidates the inherited context, its result is preserved and stale callback edits are discarded.

Inspection includes the requested point, actual count, selected instruction and bounded matching records
(at most 128, retaining the selected record). A new ordinal/member/count shape needs restart if it was not
installed at startup. Compatible callback reloads use the installed point.

## Constructor observations

`at="constructed"` observes a successful normal return of an exact declaring constructor. Use a native
`ConstructorRef` or `{class="package.Class", constructor="(descriptor)V", names="auto", descriptorNames="auto"}`.
The complete constructor descriptor must return void. Only `effects="observe"` is supported.

```lua
local hooks = betamoon.hooks:createRegistry()
local Item = betamoon.native:type("net.minecraft.src.EntityItem")
hooks:register({
    id = "item_constructed",
    target = Item:constructor("(Lnet/minecraft/src/World;DDDLnet/minecraft/src/ItemStack;)V"),
    at = "constructed",
    required = true,
}, function(call)
    local state = require("state")
    state.lastCreation = {
        x = call.arguments:get(1),
        y = call.arguments:get(2),
        z = call.arguments:get(3),
    }
end)
```

The callback exposes `id`, `owner`, `site`, `mode="constructed"`, a scoped `receiver`, read-only
`arguments.count`/`arguments:get(index)` and read-only `native` access. Arguments are saved entry values,
including synthetic parameters present in the exact descriptor. There is no `result`, `exception`, argument
setter, cancellation, continuation or object replacement. Native receiver/call views expire on exit; copy
scalars needed later. An observer failure disables that subscription and preserves native construction.

This event means **that declaring constructor returned**. It does not mean a most-derived object finished
initializing: a subclass's fields may still have their default values. Avoid calling subclass overrides or
publishing the receiver as a completed object. Delegation through `this(...)` or `super(...)` produces separate
events for each registered exact constructor, in native return order; instances are not deduplicated.
Callbacks use reverse priority/owner/ID return ordering. Throwing constructors produce no completion event,
although a completed base constructor may already have produced its own event.

Construction is separate from successful spawning, world insertion or chunk loading. For example,
`Chunk:constructor("(Lnet/minecraft/src/World;[BII)V")` observes creating the chunk, including constructions
that are never installed into the world. Calls before the owner activates remain dormant and are not replayed.
Inspection labels these sites `executableKind="constructor"`, `completion="declaring_constructor_return"`.
The installed `constructed` capability permits observation only; required/optional availability and callback
reload follow the normal hook rules. Changing to a constructor absent at startup requires restart.

## Around hooks and continuation

An around callback wraps one invocation in a single Lua frame. Declare `at = "around", effects = "edit"`.
Call `call:proceed()` to enter the next around callback or the original method using the current argument buffer.
`call:proceedWith(...)` instead validates the complete Java parameter list before continuing. Each callback may
continue zero or one times. Return exactly one correctly typed final value for a non-void method; return no
value for void. Omitting continuation replaces that invocation and does not run its before/body/after/error hooks.

```lua
local hooks = betamoon.hooks:createRegistry()
local Living = betamoon.native:type("net.minecraft.src.EntityLiving")
hooks:register({
    id = "observe_damage",
    target = Living:method("attackEntityFrom", "(Lnet/minecraft/src/Entity;I)Z"),
    at = "around",
    effects = "edit",
}, function(call)
    local amount = call.arguments:get(1)
    local accepted = call:proceed()
    -- Save copied data in the owner's state module when needed.
    return accepted
end)
```

Higher priority is the outer wrapper; ties use canonical owner then ID. Continuation composes the remaining
wrappers and the existing before/body/after-or-error behavior exactly once. Native effects cannot be rolled
back if later Lua code fails. Calling the original selector again is an ordinary recursive call, not continuation.
Native recursion normally bypasses this owner's already entered around wrappers; `reentry = "error"` refuses it.

`call.native` remains read-only. Continuation restores the original caller's restrictions and attribution while
native code executes. Native views acquired before continuation expire, including saved `call.receiver`, argument
objects and `call.native`. Reacquire them through `call` afterwards. An inherited stale world/player/screen scope
remains stale; an unloaded wrapper cannot publish a replacement result. The call and continuation expire on exit.

By default, native errors propagate with original identity even if Lua catches `call:proceed()` with `pcall`.
Declare `nativeErrors = "recover"` to permit a typed fallback after a failed continuation. `call.failure` then
provides scoped copied evidence; its `nativeCauses` data can be retained separately. Recovery is recorded in
hook diagnostics. Wrapper failures, invalid return values, and fatal VM/thread errors cannot be recovered by
this policy. If both the body and wrapper fail, the native error remains primary and secondary failure evidence
is bounded. Error observers run once for the native failure.

Adding around support to an ordinary prepared method requires a restart. Once the around-capable site is
installed, callback, priority, reentry and native-error policy changes can reload. Around support currently
covers ordinary non-synchronized class methods, including exact private/protected methods; it excludes Java
interface default methods. Native reflection or stack inspection can observe additional generated call frames.

## Failure and reload behavior

An observation callback failure disables that subscription for its current owner generation and preserves
native execution. An editing callback failure or invalid edit propagates a callback exception; it never fabricates
a successful default return. Error-observer failures cannot replace the original native exception.
`required` controls availability and does not change these callback-error rules.

Worker threads cannot enter the Lua callback or queue synchronous edits. Self-reentrant observation skips and
counts the nested call; unsupported editing recursion fails explicitly. Unloading an owner removes its callbacks
and invalidates its borrowed views.

Callback bodies, ordinary state modules, priorities, supported modes/effects and listed-file moves can reload
when the owner's exact target executables were prepared at startup. Another hook on one of that owner's prepared
executables can reload too. A new target or newly added package with targets requires a restart. Invalid or
restart-required hook preflight retains the active generation. See [reload and compatibility](Hot-Reload-and-Compatibility).

Exact declared private/protected methods are supported. Class initializers, abstract/native or
synchronized methods, bootstrap/JDK targets and BetaMoon's own dispatch internals are unavailable. Arbitrary
locals, unrestricted bytecode changes, class merging and new fields are outside this API. Callbacks cannot observe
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
successful `calls`, admitted `attempts`, `failures`, reentry skips, short circuits and recovered errors.
Source hashes identify evaluated hook text separately from structural compatibility. `status` can filter an exact state/reason. Changing hook
subscriptions invalidates a paginated hook cursor; restart the query without its cursor.

Hook timing defaults to `diagnostics.hookTimingMode=counts` in `betamoon.cfg`: counts remain exact and timing
is disabled. Use `sampled` with `diagnostics.hookTimingSampleEvery=64` (1–65536) to time every Nth admitted
callback per subscription, or `full` to time every attempt. Apply configuration changes by restarting the game.
These settings change diagnostics only; every eligible callback still runs synchronously.

Subscription rows report `timingMode`, effective `timingSampleEvery` (0 for counts, 1 for full), `timingAttempts`
and `timedCalls`. Nanosecond totals cover only those `timedCalls`; sampled totals are never estimates of all calls.
`callbackNanos` includes an around callback's continuation; `continuationNanos` contains that downstream work,
and `callbackOwnNanos` excludes it. Other native calls made inside the callback remain part of its own time.
Avoid adding nested inclusive times together. Timing totals reset when the mode or effective interval changes;
lifetime call/failure counts persist until the subscription closes.

Repeated hook diagnostics group by owner, hook and reason. They keep the first message and a fresh `count`;
`reported` counts log messages, limited to one per group per minute. Up to 128 diagnostic groups are retained.
Diagnostic aggregation does not suppress native or callback exceptions.

Relevant reasons include `agent_unavailable`, `target_pending_load`, `target_loaded_too_early`, `match_failed`,
`dispatcher_not_visible`, `restart_required`, `declaration_mismatch`, `preparation_budget_exceeded` and
`callback_disabled`. Registry errors identify a missing/second/closed or mismatched registry context.
See [debug exports](Debugging-and-Reports) for `native_hooks.json`; the large native-catalog checkbox is separate.
An unavailable or incompatible hook agent leaves native discovery usable and reports its hook diagnostic.
Use the matching BetaMoon JAR for the installed mod and launcher agent, then restart after correcting a mismatch.

A package may list at most 32 files (256 KiB each, 1 MiB combined), with at most 64 definitions per package
and 512 per session. A method supports at most 16 around subscriptions, with at most 16 nested active
around callbacks across methods. Top-level declaration work has instruction, recursion, helper-size and time limits;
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
counts, installed capabilities (including around/continuation where present) and actionable refusals. In VS Code, **BetaMoon: Inspect Native Hook** displays
the same evidence from your imported catalog. Export again to update that evidence; editor inspection does
not check whether the hook is currently active in a running game.

## Choosing hook frequency

Cost depends on how often the selected site is reached, active subscriptions and callback work. A hook inside
a tight loop or on a frequently constructed class can run many times per tick. Choose the narrowest correct
site and keep callbacks small; prepare reusable metadata/plans outside repeated work. Reuse detached data for
display where its age is acceptable. Sampled timing helps identify expensive subscriptions without timing every
call. Synchronous edits and continuations always run at the native call; BetaMoon does not defer or drop them
to meet a time budget.
