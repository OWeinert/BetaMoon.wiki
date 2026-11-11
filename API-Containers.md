# Containers

[Lua API](API-Documentation) / Containers

## betamoon.containers:add(definition)

Registers the interactive slot layout connecting a tile inventory to a player inventory. Returns a handle with qualified `name`. Requires the same owner script as the tile definition. Retained across reload; changes require restart.

```lua
local container = betamoon.containers:add {
    name = "mymod:block/storage", tileEntity = tile,
    slots = {
        { slot = "input", x = 44, y = 17 },
        { slot = "fuel", x = 44, y = 53, acceptsFuel = betamoon.mc.fuels.furnace },
        { slot = "output", x = 116, y = 35, outputOnly = true }
    },
    playerInventory = { x = 8, y = 84, includeHotbar = true }
}
```

## Field definitions

| Field | Type | Requirement / default |
| --- | --- | --- |
| `name` | string | Required; qualified like tile names. |
| `tileEntity` | tile handle | Required tile definition. |
| `slots` | list of slot tables | Required visible tile slots. |
| `playerInventory` | table | Required player inventory placement. |
| `state` | named field table | Optional typed values that last until this container closes. |
| `controls` | named control table | Optional gameplay behavior for interactive GUI elements. |
| `onClose` | function | Optional callback before the state expires. |
| `playerInventory.x`, `playerInventory.y` | integers | Required GUI coordinates. |
| `playerInventory.includeHotbar` | boolean | Default true. |

### slots

| Field | Type | Requirement / default |
| --- | --- | --- |
| `slot` | string | Required declared tile slot name. |
| `name` | string | Defaults to slot name; player-facing label. |
| `x`, `y` | integers | Required position on the container GUI. |
| `outputOnly` | boolean | Default false; disallows player insertion while allowing machine output. |
| `acceptsFuel` | fuel-set reference or key | Optional; accepts only stacks in that set for manual and shift-click insertion. Cannot be combined with `outputOnly`. |

A physical tile slot cannot appear twice. Unknown slot names are errors. `acceptsFuel` assists player interaction, but
machine logic must still validate through `consumeFuel` because scripts, saved inventories and other mods can bypass a
GUI slot. The container establishes interaction; a GUI definition establishes presentation. See [Fuels](API-Fuels).

### Temporary state

Use tile data for saved machine values and `state` for temporary choices such as tabs, searches and drafts. State belongs to one open container and is discarded on close. State fields support `integer`, `number`, `boolean`, and `string`, with `default`; strings also accept `maxLength` from 1 to 1024. Callbacks use `ctx.state:get(name)` and `ctx.state:set(name, value)`. Callback accessors expire when their callback returns; state itself lasts until the container closes.

```lua
state = {
    selectedTab = { type = "integer", default = 1 },
    search = { type = "string", default = "", maxLength = 40 }
}
```

### Controls

A control owns behavior while its matching [GUI element](API-Container-GUIs#interactive-controls) owns position and visuals. A value control binds to exactly one tile or state field with `bind = { data = "name" }` or `bind = { state = "name" }`.

```lua
controls = {
    enabled = { type = "toggle", bind = { data = "enabled" } },
    speed = {
        type = "number", bind = { data = "speed" },
        minimum = 0, maximum = 100, step = 5
    },
    tab = {
        type = "choice", bind = { state = "selectedTab" },
        values = { 1, 2, 3 }
    }
}
```

| Type | Binding and behavior |
| --- | --- |
| `action` | No binding; `onActivate(ctx)`. |
| `toggle` | Boolean binding; toggles on activation. |
| `number` | Integer/number binding; requires `minimum`, `maximum`; optional positive `step`, `pageStep`. |
| `text` | String binding; optional `maxLength`; `onEdit` receives drafts and `onCommit` accepted values. |
| `choice` | Binding plus 2–64 typed `values`; optional `wrap`, default true. |
| `custom` | No built-in value; `onInput(ctx, input)` receives bounded pointer, scroll, and keyboard input. |

Value controls accept `beforeChange(ctx, proposed, current)`. Return `betamoon.callbackResults.deny` to keep the current value, `betamoon.callbackResults.pass` to accept it, or `{ result = betamoon.callbackResults.handled, value = replacement }` to replace it after validation. `onChange(ctx, value, previous)` runs after an accepted value is applied. `enabledWhen` uses the same condition format as GUI visibility.

Callbacks receive the following scoped context. The context and its access objects expire after the callback.

| Field | Meaning |
| --- | --- |
| `player` | Current player view, including `name`. |
| `tile` | `{ x, y, z, data }` for the open tile. |
| `data` | Direct alias for the tile's declared data access. |
| `inventory` | Named tile inventory access. |
| `state` | Temporary temporary container state access. |
| `control` | `{ key, type, enabled }` for the invoked control. |
| `input` | Input description below. |

`ctx.input` and the second `input` argument passed to a custom control's `onInput(ctx, input)` expose the same
detached values:

| Field | Present for / meaning |
| --- | --- |
| `source` | `"mouse"`, `"keyboard"`, `"focus"`, `"script"`, or `"ui"` for a retained named-control request. |
| `phase` | `"press"`, `"drag"`, `"release"`, `"scroll"`, `"focus"`, `"blur"`, `"request"`, or an authored UI input phase when applicable. |
| `button` | Native mouse button for pointer input. |
| `wheel` | Mouse-wheel delta for a scroll phase. |
| `x`, `y` | Element-local pointer coordinates. |
| `deltaX`, `deltaY` | Movement since the previous captured pointer event. |
| `key` | Native key code for keyboard input. |
| `character` | Typed character when the key event supplies one. |
| `shift`, `control` | Modifier-key state. |
| `conflicted` | True when externally synchronized tile text changed while a text editor was focused. |

Fields that do not apply to the current source/phase are absent. A callback error cancels that action and disables the
failing callback while leaving other controls usable. Deferred UI work from a throwing/denied callback is cancelled; a custom `onInput` returning `pass` also cancels its nested deferred UI requests. See [retained container requests](API-Container-GUIs#named-control-requests).

### Attaching a screen

A block may attach only a tile, or attach the tile together with both `container` and `gui`. Supplying just one of container/gui is invalid. The container must reference the attached tile, and the GUI must reference that container. Register all structural handles under the same script owner.

See [Container GUIs](API-Container-GUIs).

## Container lookup

| Method | Result |
| --- | --- |
| `betamoon.containers:get(name)` | Container handle, or `nil` when absent. |
| `betamoon.containers:getRequired(name)` | Container handle; raises an error when absent. |
| `betamoon.containers:find(query)` | Result list filtered by optional `name`, `owner`, and `tileEntity`. |
| `betamoon.containers:first(query)` | First match, or `nil`. |
| `betamoon.containers:one(query)` | Sole match, `nil` for none, or an error for multiple matches. |

## Container handle

A live handle exposes `name`, `owner`, `exists`, and `tileEntity` (the qualified attached tile type name).

### container:override(definition)

Overrides `onClose` and callbacks of already declared controls through `changes.controls.<controlName>`. Callback
layers can call `ctx:base()` once. Slots, state fields, bindings, and control types remain structural. Removing the
returned override handle restores the next lower behavior.

### Presentation events and temporary state

Container callbacks and [GUI event callbacks](API-GUI-Presentation#events) use the same typed
`ctx.state:get(key)` / `ctx.state:set(key, value)` store. A direct state write does not activate
a control or invoke its validation/action callbacks. Machine actions must validate temporary
choices when using them to affect inventory or the world. GUI events can write temporary state
and presentation; their tile data and inventory access is read-only. Bindings and final close
events cannot write state.

Pointer `x`/`y` use the control's current transformed local coordinates. Captured `deltaX` and
`deltaY` describe actual pointer movement in current local units; moving/scaling the control
does not create pointer movement. Sliders update values on input rather than as a consequence
of animation. If capture becomes unavailable, its remaining release is consumed.

## Native access in callbacks

Container control contexts optionally expose `ctx.native`. Native effects require the control callback's current mutable local-world authority.
See [Native Interop API](API-Native-Access) for available roots, calls, copies and owned lifetimes.
