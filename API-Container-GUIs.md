# Container GUIs

[Lua API](API-Documentation) / Container GUIs

<!-- page-contents -->
<details>
<summary>On this page</summary>

- [betamoon.containerGuis:add(definition)](#betamooncontainerguisadddefinition)
- [layout](#layout)
- [Labels](#labels)
- [background](#background)
- [Common element fields](#common-element-fields)
- [Image sources](#image-sources)
- [type = "image"](#type--image)
- [type = "text"](#type--text)
- [type = "progress"](#type--progress)
- [type = "state_image"](#type--state_image)
- [type = "rectangle"](#type--rectangle)
- [type = "tooltip"](#type--tooltip)
- [type = "item"](#type--item)
- [type = "group"](#type--group)
- [visibleWhen](#visiblewhen)
- [Colors](#colors)
- [Synchronized presentation](#synchronized-presentation)

</details>

## betamoon.containerGuis:add(definition)

Registers a declarative screen for a container. Returns a handle with qualified `name`. Required `name` and `container` handle; the container must belong to the same script. Changes require restart.

```lua
local gui = betamoon.containerGuis:add {
    name = "example:block/storage", container = container,
    layout = { title = "Storage" },
    elements = { { type = "text", text = "Input", x = 40, y = 24 } }
}
```

## layout

| Field | Type | Default / meaning |
| --- | --- | --- |
| `preset` | string | `minecraft:container`; selects built-in background defaults. |
| `rows` | integer 1–6 | 3; chest row count. |
| `width` | integer 1–256 | Texture width when supplied, otherwise 176. |
| `height` | integer 1–256 | Texture height or default 166; chest uses 114 + rows × 18. |
| `title` | label | Inventory name at x=8,y=6. |
| `playerInventoryLabel` | label | `Inventory` at x=8,y=height−94. |
| `pauseGame` | boolean | Default false. |

### Labels

A label can be a string, false to hide it, or a table: `text`, `x`, `y`, `width`, `color`, `align`, `shadow`. Omitted coordinates/text use the defaults above; width defaults to GUI width−16; color defaults 0x404040; align defaults left and shadow false.

## background

Optional table.

| Field | Type | Default / meaning |
| --- | --- | --- |
| `style` | string | Optional `minecraft` generated panel or `chest` style. |
| `image` | texture reference/key or PNG path | Optional custom background. |
| `builtin` | string | Optional named built-in background. |
| `drawSlotFrames` | boolean | Default false; draws frames at container slot positions. |

Without an explicit image/builtin/style, layout preset selects the background. Built-ins: minecraft:container, minecraft:chest, minecraft:dispenser, minecraft:furnace, minecraft:crafting, minecraft:inventory. Custom image takes precedence over builtin.

## Common element fields

`elements` is a list of declarations. Non-group elements accept:

| Field | Default / meaning |
| --- | --- |
| `type` | Required element type below. |
| `x`, `y` | 0; local pixel offsets, including parent group offsets. |
| `anchor` | top_left; other values listed below. |
| `layer` | content; background/content/foreground drawing order. |
| `visibleWhen` | Optional condition. |
| `tooltip` | Optional text or list of lines. |

Fixed-size elements must fit the canvas. Item previews occupy 16×16 pixels. Anchors: top_left, top_center, top_right, center, bottom_left, bottom_center, bottom_right.

## Image sources

Image/progress elements choose `image` (texture reference/key or relative PNG path) or `builtin`, not both. Progress backgrounds choose `background` (texture reference/key or PNG path) or `backgroundBuiltin`, not both. Absolute engine texture paths are rejected for element images.

| Built-in sprite | Dimensions |
| --- | --- |
| minecraft:furnace_flame | 14×14 |
| minecraft:furnace_arrow | 24×16 |
| minecraft:crafting_arrow | 24×17 |
| minecraft:slot | 18×18 |
| minecraft:output_slot | 26×26 |

## type = "image"

Draws an image. Required image/builtin source. Optional positive `width`, `height` default to source dimensions.

```lua
{ type = "image", builtin = "minecraft:slot", x = 20, y = 20 }
```

## type = "text"

Draws text or a synchronized field value. Requires `text` or `value`. `value` is a synchronized tile field name; `format` formats that one value: for example, `"Progress: %d"` for an integer or `"Active: %s"` for a boolean. An invalid format falls back to the plain value. Optional `align` (left/center/right), `width` (default 0), `color` (default 0x404040), `shadow` (false).

```lua
{ type = "text", value = "progress", x = 8, y = 60 }
```

## type = "progress"

Draws a clipped progress image. Required `value` (synced field), `maximum` (positive integer or synced field name), and image/builtin source.

Optional `direction`: left_to_right (default), right_to_left, top_to_bottom, bottom_to_top. `minimumPixels` defaults 0 and is clamped nonnegative. `hideWhenEmpty` defaults false. Optional background/backgroundBuiltin draws behind the fill.

```lua
{ type = "progress", value = "progress", maximum = 100,
  builtin = "minecraft:furnace_arrow", x = 76, y = 35 }
```

## type = "state_image"

Selects an image by synchronized `value` field. Supply `states` mapping stringified field values to texture references/keys or PNG paths, or `whenTrue` / `whenFalse` texture references/keys or PNG paths. Those boolean shortcuts override corresponding state entries. Optional `default` texture reference/key or PNG is used when no state matches; otherwise nothing is drawn.

```lua
{ type = "state_image", value = "active",
  whenTrue = "on.png", whenFalse = "off.png", x = 8, y = 20 }
```

## type = "rectangle"

Draws a solid rectangle. Requires positive `width`, `height`, and `color`.

```lua
{ type = "rectangle", width = 40, height = 2, color = "gray", x = 8, y = 20 }
```

## type = "tooltip"

Adds a hover region. Requires positive `width` and `height`; provide `tooltip` or fallback `text` as text/list.

```lua
{ type = "tooltip", width = 24, height = 16, text = "Progress", x = 76, y = 35 }
```

## type = "item"

Draws a non-interactive item preview. Exactly one of `slot` (declared inventory slot name) and `item` (fixed stack) is required. `showCount` defaults true.

```lua
{ type = "item", slot = "input", showCount = true, x = 8, y = 30 }
```

Interactive slots belong to the container declaration, not this preview element.

## type = "group"

Groups child `elements` with inherited `x`, `y` offsets and `visibleWhen`. Child conditions are ANDed with the group condition.

```lua
{ type = "group", x = 8, y = 20,
  elements = { { type = "text", text = "Status" } } }
```

## visibleWhen

Single comparison: required `field` (synced tile field) and exactly one of `equals`, `notEquals`, `greaterThan`, `greaterOrEqual`, `lessThan`, `lessOrEqual`. Ordered comparisons require an integer field and numeric operand.

Compound conditions use either `all = { ... }` or `any = { ... }`, never both. Groups must be nonempty.

```lua
visibleWhen = { field = "progress", greaterThan = 0 }
```

## Colors

Accept an integer color or named Minecraft color: black, dark_blue, dark_green, dark_aqua, dark_red, dark_purple, gold, gray, dark_gray, blue, green, aqua, red, light_purple, yellow, white.

## Synchronized presentation

Field-based elements and conditions require declared data with `sync = true`; only integer/boolean tile data can synchronize. Tooltip text substitutes `{fieldName}` with the synchronized value, for example `"Heat: {heat}"`; see the [showcase](https://github.com/OWeinert/BetaMoon/blob/main/examples/03_adv_06_gui_showcase.lua) for presentation combinations.

**Example assets:** [GUI showcase assets and installation](https://github.com/OWeinert/BetaMoon/blob/main/examples/gui_showcase/README.md).

The showcase PNG assets are available under the [MIT License](https://github.com/OWeinert/BetaMoon/blob/main/examples/gui_showcase/LICENSE.md).
