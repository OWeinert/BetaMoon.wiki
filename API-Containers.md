# Containers

[Lua API](API-Documentation) / Containers

## betamoon.containers:add(definition)

Registers the interactive slot layout connecting a tile inventory to a player inventory. Returns a handle with qualified `name`. Requires the same owner script as the tile definition. Retained across reload; changes require restart.

| Field | Type | Requirement / default |
| --- | --- | --- |
| `name` | string | Required; qualified like tile names. |
| `tileEntity` | tile handle | Required tile definition. |
| `slots` | list of slot tables | Required visible tile slots. |
| `playerInventory` | table | Required player inventory placement. |
| `playerInventory.x`, `playerInventory.y` | integers | Required GUI coordinates. |
| `playerInventory.includeHotbar` | boolean | Default true. |

## slots

| Field | Type | Requirement / default |
| --- | --- | --- |
| `slot` | string | Required declared tile slot name. |
| `name` | string | Defaults to slot name; player-facing label. |
| `x`, `y` | integers | Required position on the container GUI. |
| `outputOnly` | boolean | Default false; disallows player insertion while allowing machine output. |

A physical tile slot cannot appear twice. Unknown slot names are errors. The container establishes interaction; a GUI definition establishes presentation.

```lua
local container = betamoon.containers:add {
    name = "example:block/storage", tileEntity = tile,
    slots = {
        { slot = "input", x = 44, y = 35 },
        { slot = "output", x = 116, y = 35, outputOnly = true }
    },
    playerInventory = { x = 8, y = 84, includeHotbar = true }
}
```

## Attaching a screen

A block may attach only a tile, or attach the tile together with both `container` and `gui`. Supplying just one of container/gui is invalid. The container must reference the attached tile, and the GUI must reference that container. Register all structural handles under the same script owner.

See [Container GUIs](API-Container-GUIs).
