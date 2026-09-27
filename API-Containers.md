# Containers

[Lua API](API-Documentation) / Containers

## betamoon.containers:add(definition)

Registers the interactive slot layout connecting a tile inventory to a player inventory. Returns a handle with qualified `name`. Requires the same owner script as the tile definition. Retained across reload; changes require restart.

`get/getRequired(name)` and `find/first/one { name = ..., owner = ..., tileEntity = ... }` return live handles.
`container:override(...)` can replace `onClose` and callbacks of existing controls through
`changes.controls.<controlName>`. Callback layers can call `ctx:base()` once. Slots, session fields, bindings, and
control types remain structural.

| Field | Type | Requirement / default |
| --- | --- | --- |
| `name` | string | Required; qualified like tile names. |
| `tileEntity` | tile handle | Required tile definition. |
| `slots` | list of slot tables | Required visible tile slots. |
| `playerInventory` | table | Required player inventory placement. |
| `session` | named field table | Optional typed values that last until this container closes. |
| `controls` | named control table | Optional gameplay behavior for interactive GUI elements. |
| `onClose` | function | Optional callback before the session expires. |
| `playerInventory.x`, `playerInventory.y` | integers | Required GUI coordinates. |
| `playerInventory.includeHotbar` | boolean | Default true. |

## slots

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

```lua
local container = betamoon.containers:add {
    name = "example:block/storage", tileEntity = tile,
    slots = {
        { slot = "input", x = 44, y = 17 },
        { slot = "fuel", x = 44, y = 53, acceptsFuel = betamoon.mc.fuels.furnace },
        { slot = "output", x = 116, y = 35, outputOnly = true }
    },
    playerInventory = { x = 8, y = 84, includeHotbar = true }
}
```

## Session state

Use tile data for saved machine state and `session` for temporary screen state such as tabs, searches, and drafts. Session fields support `integer`, `number`, `boolean`, and `string`, with `default`; strings also accept `maxLength` from 1 to 1024. Callbacks use `ctx.session:get(name)` and `ctx.session:set(name, value)`. Stored session handles expire when the screen closes.

```lua
session = {
    selectedTab = { type = "integer", default = 1 },
    search = { type = "string", default = "", maxLength = 40 }
}
```

## Controls

A control owns behavior while its matching [GUI element](API-Container-GUIs#interactive-controls) owns position and visuals. A value control binds to exactly one tile or session field with `bind = { data = "name" }` or `bind = { session = "name" }`.

| Type | Binding and behavior |
| --- | --- |
| `action` | No binding; `onActivate(ctx)`. |
| `toggle` | Boolean binding; toggles on activation. |
| `number` | Integer/number binding; requires `minimum`, `maximum`; optional positive `step`, `pageStep`. |
| `text` | String binding; optional `maxLength`; `onEdit` receives drafts and `onCommit` accepted values. |
| `choice` | Binding plus 2–64 typed `values`; optional `wrap`, default true. |
| `custom` | No built-in value; `onInput(ctx, input)` receives bounded pointer, scroll, and keyboard input. |

Value controls accept `beforeChange(ctx, proposed, current)`. Return `betamoon.callbackResults.deny` to keep the current value, `betamoon.callbackResults.pass` to accept it, or `{ result = betamoon.callbackResults.handled, value = replacement }` to replace it after validation. `onChange(ctx, value, previous)` runs after an accepted value is applied. `enabledWhen` uses the same condition format as GUI visibility.

Callbacks receive scoped `player`, `tile`, `data`, `inventory`, `session`, `control`, and `input` fields. The context and its access objects expire after the callback. A callback error cancels that action and disables the failing callback while leaving other controls usable.

```lua
controls = {
    enabled = { type = "toggle", bind = { data = "enabled" } },
    speed = {
        type = "number", bind = { data = "speed" },
        minimum = 0, maximum = 100, step = 5
    },
    tab = {
        type = "choice", bind = { session = "selectedTab" },
        values = { 1, 2, 3 }
    }
}
```

## Attaching a screen

A block may attach only a tile, or attach the tile together with both `container` and `gui`. Supplying just one of container/gui is invalid. The container must reference the attached tile, and the GUI must reference that container. Register all structural handles under the same script owner.

See [Container GUIs](API-Container-GUIs).
