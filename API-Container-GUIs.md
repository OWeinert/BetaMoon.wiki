# Container GUIs

[Lua API](API-Documentation) / [User interfaces](API-Documentation#user-interfaces) / Container GUIs

<!-- page-contents -->
<details>
<summary>On this page</summary>

- [betamoon.containerGuis:add(definition)](#betamooncontainerguisadddefinition)
- [Field definitions](#field-definitions)
  - [Retained document](#retained-document)
    - [Container context](#container-context)
    - [Named control requests](#named-control-requests)
  - [layout](#layout)
    - [Labels](#labels)
  - [background](#background)
  - [Common element fields](#common-element-fields)
  - [Image sources](#image-sources)
  - [type = "image"](#type--image)
  - [type = "slot"](#type--slot)
  - [type = "panel"](#type--panel)
    - [Composing side tabs](#composing-side-tabs)
  - [type = "text"](#type--text)
  - [type = "progress"](#type--progress)
  - [type = "state_image"](#type--state_image)
  - [type = "rectangle"](#type--rectangle)
  - [type = "tooltip"](#type--tooltip)
  - [type = "item"](#type--item)
  - [type = "group"](#type--group)
  - [Interactive controls](#interactive-controls)
  - [Control visuals](#control-visuals)
  - [visibleWhen](#visiblewhen)
  - [Colors](#colors)
  - [Synchronized presentation](#synchronized-presentation)
- [GUI lookup](#gui-lookup)
- [GUI handle](#gui-handle)
  - [gui:override(definition)](#guioverridedefinition)

</details>

## betamoon.containerGuis:add(definition)

Registers a declarative screen for a container. Returns a handle with qualified `name`. Required `name` and `container` handle; the container must belong to the same script. Use `gui:override` for a compatible presentation refresh.

```lua
local gui = betamoon.containerGuis:add {
    name = "mymod:block/storage", container = container,
    layout = { title = "Storage" },
    elements = { { type = "text", text = "Input", x = 40, y = 24 } }
}
```

## Field definitions

### Retained document

Optional `root` accepts the same [UI node and component declarations](API-UI-Components) used by
[client screens](API-Client-UI). It uses panel-local coordinates and the panel's current width/height for
automatic layout. Legacy `elements` and real container slots can coexist with the retained document.

| Field | Type | Meaning |
| --- | --- | --- |
| `root` | UI node | Optional retained document root, including registered components. |
| `state` | state schema | Local document state; separate from the container's session state. |
| `data` | data schema | Typed published document data. |
| `actions` | action declarations | Shared queued client/world actions and detached tickets. |
| `on` | lifecycle callbacks | `open`, `update`, `refresh`, `close`; same scoped document context as client screens. |
| `theme` | string | Shared built-in or owned registered theme; default `menu`. |
| `resources` | resource declarations | Owned prepared/raw graphics resources; see [UI drawing](API-UI-Drawing). |
| `requires` | capability names | Explicit host requirements, checked before the document becomes active. |
| `updateInterval` | integer 1–1200 | Default 1; interval for the retained `update` callback. |

The document fields require `root`. Retained controls, collection rows, themes, templates, popovers and
prepared/raw drawing use their ordinary UI contracts. Retained content paints above the legacy background
and content elements, below native slots/items and legacy foreground elements. Portal layers paint above
the native container. Controls receive input before native slots; uncovered slot input keeps the native
inventory behavior. Slot positions remain integer native coordinates and do not inherit retained transforms.

`layout.pauseGame` controls the native container's pause behavior. Container, world, player and window
identity determine the document's lifetime. Standalone screen navigation and world-transition policies do
not extend it. Closing the attached document through `ctx.screen:close()` removes its retained content;
the native container keeps its normal close behavior. A compatible `gui:override` refresh retains compatible
local state and rejects invalid replacement content before changing the current panel/document. Removing
`root` removes its retained content and owned resources. Reopening the native container creates fresh state.

If retained drawing fails, its input and queued requests stop and its resources are released at update boundaries.
The native inventory remains usable; reopening the container creates a fresh document. A world/player change,
dead or distant player, missing tile or replaced window ends both retained and legacy controls. Expiration does
not commit an old editor draft or call old-world close handlers. Ordinary closing keeps the existing commit
and native cursor-item cleanup behavior.

#### Container context

Retained callbacks receive `ctx.container`; bindings and templates receive its read-only methods.
The facade expires after the callback. Returned snapshots stay usable as detached read-only values.

| Method | Result / behavior |
| --- | --- |
| `ctx.container:schema()` | Qualified container `name`, declared `session` fields, synchronized `data` fields and `controls` metadata. |
| `ctx.container:session(name)` | Current declared native-container session value; independent of `ctx.state` document state. |
| `ctx.container:data(name)` | Current synchronized integer/boolean tile field. Unknown and unsynchronized fields fail. |
| `ctx.container:control(name)` | `{type, enabled, value?}` for a declared control. Unsynchronized tile values and valueless controls omit `value`. |
| `ctx.container:layout()` | `{windowId, panel, slots}` from the current native container. |

`schema.session` maps names to `{type, maximumLength}`. `schema.data` maps readable names to `integer` or
`boolean`. `schema.controls` maps names to `{type, source, field?}`, plus number `minimum`/`maximum`/`step`,
text `maximumLength`, or choice `choices` where applicable. It exposes no callback functions.

Layout `panel` has screen-local `x`, `y`, `width`, `height`. Each slot has `id`, zero-based `nativeIndex`,
panel-local integer `x`/`y`, and `width`/`height` of 16. IDs are `tile/<declared slot name>`,
`player/inventory/1` through `player/inventory/27`, and `player/hotbar/1` through `player/hotbar/9` when present.
The snapshot describes the actual native slot order and positions; editing it cannot move items or slots.

Bindings observe only the methods/fields they read. Equal writes and changes to unread fields leave them
quiet; conditional reads replace their dependencies on the next successful evaluation.

#### Named control requests

`ctx.container:request(name, options?)` returns a ticket, or `nil, reason` when admission is unavailable.
It targets an existing control declared on the container and uses its existing validation and callbacks.

| Control type | Options |
| --- | --- |
| `action`, `toggle` | Omit options; activates the action or toggles its value. |
| `number` | `{value = number}`; existing finite range/step normalization applies. |
| `text` | `{value = string}`; commits through existing length and change validation. |
| `choice` | `{direction = -1}` or `{direction = 1}`; default 1, using existing cycling/wrap behavior. |
| `custom` | Optional `{input = {...}}`; bounded primitive input fields below. |

Custom `input` accepts `phase`, `button`, `wheel`, `x`, `y`, `deltaX`, `deltaY`, `key`, `character`, `shift`
and `control`. `source` is always `ui`; phase defaults to `request`. Button/wheel/key values are integers,
coordinates/deltas are finite numbers, phase/character are strings and modifiers are booleans. Other fields
and non-detached values fail validation. The shared request payload limit is 64 KiB text/4096 values.

Requests dispatch at a later client action boundary, including while the native container pauses the world.
They share admission limits, fairness and callback-outcome cancellation with `ctx.screen:request`; declared
world actions keep their ordinary pause restrictions. The actual GUI, backend, window, player, world, tile,
owner and control availability must still match at execution. Close, refresh and unload cancel stale work.
Bindings, builders and raw drawing cannot submit requests.

Use the ordinary ticket `status()`, `reason()` and `result()` methods. Successful dispatch returns
`{control, accepted, value?}`: `accepted` is the existing control operation's acceptance/handling result;
value-validation denial produces false. `value` is the current session/synchronized value when available.
It is omitted for unsynchronized tile values and valueless controls. Queue success describes completed
dispatch; inspect `accepted` to distinguish a rejected control change. Admission reasons include
`unknown_control`, `control_disabled`, `container_unavailable` and shared queue/lifetime refusal codes.

```lua
root = {
    type = "button", text = "Start",
    on = { activate = function(ctx)
        local ticket, reason = ctx.container:request("start")
        -- Retain the detached ticket to inspect completion in a later callback.
    end }
}
```

### layout

| Field | Type | Default / meaning |
| --- | --- | --- |
| `preset` | string | `minecraft:container`; selects built-in background defaults. |
| `rows` | integer 1–6 | 3; chest row count. |
| `width` | integer 1–256 | Texture width when supplied, otherwise 176. |
| `height` | integer 1–256 | Texture height or default 166; chest uses 114 + rows × 18. |
| `title` | label | Inventory name at x=8,y=6. |
| `playerInventoryLabel` | label | `Inventory` at x=8,y=height−94. |
| `pauseGame` | boolean | Default false. |

#### Labels

A label can be a string, false to hide it, or a table: `text`, `x`, `y`, `width`, `color`, `align`, `shadow`. Omitted coordinates/text use the defaults above; width defaults to GUI width−16; color defaults 0x404040; align defaults left and shadow false.

### background

Optional table.

| Field | Type | Default / meaning |
| --- | --- | --- |
| `style` | string | Optional `minecraft` generated panel or `chest` style. |
| `image` | texture reference/key or PNG path | Optional custom background. |
| `builtin` | string | Optional named built-in background. |
| `drawSlotFrames` | boolean | Default false; draws frames at container slot positions. |
| `tint` | RGB color | White; multiplies background artwork. |
| `slotTint` | RGB color | Defaults to background tint; overrides automatic slot-frame tint. |

Without an explicit image/builtin/style, layout preset selects the background. Built-ins: minecraft:container, minecraft:chest, minecraft:dispenser, minecraft:furnace, minecraft:crafting, minecraft:inventory. Custom image takes precedence over builtin.

### Common element fields

`elements` is a list of declarations. Non-group elements accept the fields below. Groups support offsets, conditions and the shared presentation fields described below; children retain their canvas anchors.

| Field | Default / meaning |
| --- | --- |
| `type` | Required element type below. |
| `x`, `y` | 0; local pixel offsets, including parent group offsets. |
| `anchor` | top_left; other values listed below. |
| `layer` | content, except panel defaults to background; background/content/foreground drawing order. |
| `visibleWhen` | Optional condition. |
| `tooltip` | Optional text or list of lines. |

Fixed-size elements must fit the main canvas or the area covered by declared panels. Panels may extend beyond the main canvas. Item previews occupy 16×16 pixels. Anchors: top_left, top_center, top_right, center, bottom_left, bottom_center, bottom_right.

Each explicit element/group can have a unique `id`, a pure `bind(view)` function and a
`transition` policy. Common presentation fields include `translateX`, `translateY`, `scaleX`,
`scaleY`, `originX`, `originY` and `visible`. Applicable artwork/text elements also support
`opacity`. See [GUI presentation](API-GUI-Presentation) for per-type support, subscriptions,
independent property easing, runtime handles and events.

### Image sources

Image/progress elements choose `image` (texture reference/key or relative PNG path) or `builtin`, not both. Progress backgrounds choose `background` (texture reference/key or PNG path) or `backgroundBuiltin`, not both. Absolute engine texture paths are rejected for element images.

| Built-in sprite | Dimensions |
| --- | --- |
| minecraft:furnace_flame | 14×14 |
| minecraft:furnace_flame_background | 14×14; unlit flame, placed behind flame progress |
| minecraft:furnace_arrow | 24×16 |
| minecraft:furnace_arrow_background | 24×16; empty arrow, placed behind arrow progress |
| minecraft:crafting_arrow | 24×17 |
| minecraft:slot | 18×18 |
| minecraft:output_slot | 26×26 |

Flame and arrow sprites have transparent padding, including their background-shadow variants.
Tinting colors their artwork without painting a rectangle over the panel beneath it.

### type = "image"

Draws an image. Required image/builtin source. Optional positive `width`, `height` default to source dimensions.

```lua
{ type = "image", builtin = "minecraft:slot", x = 20, y = 20 }
```

### type = "slot"

Draws a purely visual Minecraft slot frame at any position. Optional integer `width` and `height` describe
the **inner area**, each defaulting to 16. The frame adds a fixed one-pixel border on every side, so the default
outer size is 18×18. `x` and `y` locate the outer upper-left corner; anchors and layout bounds use the outer size.

```lua
elements = {
    { type = "slot", x = 20, y = 20 },
    { type = "slot", x = 60, y = 20, width = 32, height = 24 }
}
```

Dimensions must be 1–254, and the complete frame must fit inside the GUI layout. The corners and border retain
their size when the inner area changes. The frame follows the active Minecraft container texture and accepts
the common group, anchor, layer, visibility and tooltip fields.

Interactive inventory slots are configured separately in the [container definition](API-Containers).
The `image` form with `builtin = "minecraft:slot"` remains supported; its dimensions describe the complete image
and resizing stretches the sprite.

### type = "panel"

Draws a resizable Minecraft-style visual panel, using the furnace GUI frame with an empty center.
Corners and the four-pixel border keep their size. The active Minecraft texture pack supplies the frame's appearance.

| Field | Meaning |
| --- | --- |
| `width`, `height` | Required integers 9–256. Full outer size, including the border. |
| `color` | Optional RGB tint or named GUI color. Default white preserves the original frame colors. |
| `layer` | Defaults to `background`, behind ordinary content and controls. |

```lua
{ type = "panel", x = 176, y = 12, width = 64, height = 100, color = "dark_green" }
```

Panels can extend to the sides, above or below the main layout. Other elements can occupy that additional area,
including across the join between the main layout and a panel. Main layout coordinates, background size and
centering stay based on `layout.width` and `layout.height`; leave enough screen space for the chosen panel size.

Use a group to share positioning and visibility between a panel and its contents. An empty visible side-panel
surface behaves as GUI background when clicked. Controls placed on it retain their declared behavior.

#### Composing side tabs

Combine panels with [container controls and state fields](API-Containers#controls). For a toggleable tab,
include these fields in the container declaration:

```lua
state = { tabOpen = { type = "boolean", default = false } },
controls = { tab = { type = "toggle", bind = { state = "tabOpen" } } }
```

For a main layout width of 176, the GUI can place its tab and expanded content to the right:

```lua
elements = {
    { type = "panel", x = 176, y = 12, width = 24, height = 24, color = "dark_green" },
    { type = "toggle_button", control = "tab", x = 178, y = 14, width = 20, height = 20, text = "+" },
    { type = "group", x = 176, y = 40,
      visibleWhen = { state = "tabOpen", equals = true },
      elements = {
          { type = "panel", width = 64, height = 100, color = "dark_green" },
          { type = "text", text = "Settings", x = 8, y = 8 },
          { type = "slot", x = 12, y = 30 }
      }
    }
}
```

Use an integer state field and equality conditions for several selectable tabs. The panel supplies the visual
surface; the container's controls define the actions and values.

### type = "text"

Draws text or a synchronized field value. Requires `text` or `value`. `value` is a synchronized tile field name; `format` formats that one value: for example, `"Progress: %d"` for an integer or `"Active: %s"` for a boolean. An invalid format falls back to the plain value. Optional `align` (left/center/right), `width` (default 0), `color` (default 0x404040), `shadow` (false).

```lua
{ type = "text", value = "progress", x = 8, y = 60 }
```

### type = "progress"

Optional display `width` and `height` default to the fill sprite. Fill and background use the same size scale, preserving each source's native proportions and origin. `tint` colors both by default; `backgroundTint` can color the configured background independently.

Draws a clipped progress image. Required `value` (synced field), `maximum` (positive integer or synced field name), and image/builtin source.

Optional `direction`: left_to_right (default), right_to_left, top_to_bottom, bottom_to_top. `minimumPixels` defaults 0 and is clamped nonnegative. `hideWhenEmpty` defaults false. Optional background/backgroundBuiltin draws behind the fill.

```lua
{ type = "progress", value = "progress", maximum = 100,
  builtin = "minecraft:furnace_arrow", x = 76, y = 35 }
```

### type = "state_image"

Optional display `width` and `height` default to the currently selected/fallback source. `tint` and `opacity` apply consistently across states.

Selects an image by synchronized `value` field. Supply `states` mapping stringified field values to texture references/keys or PNG paths, or `whenTrue` / `whenFalse` texture references/keys or PNG paths. Those boolean shortcuts override corresponding state entries. Optional `default` texture reference/key or PNG is used when no state matches; otherwise nothing is drawn.

```lua
{ type = "state_image", value = "active",
  whenTrue = "on.png", whenFalse = "off.png", x = 8, y = 20 }
```

### type = "rectangle"

Draws a solid rectangle. Requires positive `width`, `height`, and `color`.

```lua
{ type = "rectangle", width = 40, height = 2, color = "gray", x = 8, y = 20 }
```

### type = "tooltip"

Adds a hover region. Requires positive `width` and `height`; provide `tooltip` or fallback `text` as text/list. Its region can move/resize/scale; the popup keeps its normal screen-space text size and styling.

```lua
{ type = "tooltip", width = 24, height = 16, text = "Progress", x = 76, y = 35 }
```

### type = "item"

Draws a non-interactive item preview. Exactly one of `slot` (declared inventory slot name) and `item` (fixed stack) is required. `showCount` defaults true.

```lua
{ type = "item", slot = "input", showCount = true, x = 8, y = 30 }
```

Interactive slots belong to the container declaration, not this preview element.

### type = "group"

Groups child `elements` with inherited offsets, visibility, opacity and artwork tint. Child conditions are ANDed with the group condition. Optional paired `width`/`height` establish bounds; `clip = true` clips children to those bounds. Bounds do not resize children. Children keep their existing canvas anchors. Use `id` to address the group and `bind`/`transition` to animate it; see [GUI presentation](API-GUI-Presentation).

```lua
{ type = "group", x = 8, y = 20,
  elements = { { type = "text", text = "Status" } } }
```

### Interactive controls

Interactive elements reference behavior declared in the container's `controls` table. The seven built-in elements are:

| GUI element | Container control | Purpose and default size |
| --- | --- | --- |
| `button` | `action` | Text action button, 100 x 20. |
| `icon_button` | `action` | Compact icon action button, 20 x 20. |
| `checkbox` | `toggle` | 12 x 12 checkbox, optionally followed by `text`. |
| `toggle_button` | `toggle` | Text button with selected and unselected states, 100 x 20. |
| `slider` | `number` | Horizontal or vertical numeric control, 100 x 20. |
| `text_box` | `text` | Editable text field, 100 x 16. |
| `choice` | `choice` | Previous/value/next selector, 100 x 20. |

`toggle` is also accepted as an alias for `toggle_button`. The advanced `interactive` element binds to a `custom` control and provides a blank surface for custom pointer logic.

All require `control`, accept positive `width` and `height`, and accept `text`, `focusable`, `style`, and `visuals`. The
default style is `betamoon:classic`. Slider supports `orientation = "horizontal"|"vertical"`. Slider and custom
interactive elements accept `captureDrag`; it defaults to true. Set it to false when the control should receive the
normal press and release without receiving captured drag updates while the primary button is held. Interactive elements
consume their mouse action before Minecraft slot handling, so a slot underneath is not clicked.

- Buttons, icon buttons, checkboxes, and toggle buttons activate after a primary press and release inside the element.
- Choice selectors move backward or forward through their left and right arrow regions. Keyboard arrows also change the value; secondary click remains a backward shortcut.
- Sliders clamp and snap while dragging; arrows change one step and Page Up/Down use `pageStep`.
- Text boxes accept mouse caret placement, horizontally scroll long values, and support keyboard selection, copy/cut/paste, editing, navigation, Enter commit, Escape revert, and commit on focus loss. Holding a character, Backspace, Delete, or navigation key uses the platform's normal delayed key repeat. If tile text changed while focused, the external value wins and `ctx.input.conflicted` is true.
- Tab and Shift+Tab move focus through visible, enabled, focusable controls.
- Custom controls receive `press`, `drag`, `release`, `scroll`, `focus`, and `blur` phases through `onInput`. Pointer input provides element-local `x`/`y`; captured drag and release input also provides `deltaX`/`deltaY`. The complete callback input table is documented under [container controls](API-Containers#controls).

```lua
elements = {
    { type = "button", control = "reset", x = 8, y = 18, text = "Reset" },
    { type = "icon_button", control = "reset", x = 112, y = 18, iconBuiltin = "confirm" },
    { type = "checkbox", control = "enabled", x = 8, y = 44, text = "Enabled" },
    { type = "toggle_button", control = "enabled", x = 8, y = 62, text = "Power" },
    { type = "slider", control = "speed", x = 8, y = 88, width = 120 },
    { type = "text_box", control = "label", x = 8, y = 114, width = 120 }
}
```

An icon button requires either `icon`, using a texture asset/key/path, or `iconBuiltin`. Built-in icon names are `close`, `confirm`, `plus`, and `minus`.

Final interactive layouts in the same layer may not overlap. During an animation, the last drawn control receives input in a crossing region; existing capture is retained. Hidden, disabled, fully clipped, zero-scale or zero-opacity controls release input ownership.

### Control visuals

Every control uses bundled Minecraft-style sprites from `style = "betamoon:classic"`. The sprites support normal, hovered, pressed, focused, disabled, and invalid interaction states; checkboxes and toggle buttons also show their selected state. Rejected value changes briefly use the invalid state.

Override individual states with `visuals`: `normal`, `hovered`, `pressed`, `focused`, `disabled`, `selected`, `invalid`, or a selected interaction state such as `selected_hovered`. A state accepts a texture asset/key/path, or `{ texture = asset, border = pixels, tint = 0xFFFFFF }` for nine-slice scaling and an optional per-source RGB multiplier. Omitted states keep the built-in style. Asset overrides follow the normal [`bm_assets/` texture-pack rules](Asset-Texture-Packs).

```lua
visuals = {
    normal = { texture = "mymod:gui/button", border = 3 },
    hovered = { texture = "mymod:gui/button_hovered", border = 3 }
}
```

Texture packs can restyle the built-in controls under `bm_assets/betamoon/textures/gui/controls/`. For example, the normal button frame is `bm_assets/betamoon/textures/gui/controls/button/normal.png`. Keep each replacement image's dimensions and nine-slice border layout compatible with the original.

### visibleWhen

Single comparison: exactly one of `field` (synced tile field) or `state` (temporary container state field), plus exactly one of `equals`, `notEquals`, `greaterThan`, `greaterOrEqual`, `lessThan`, `lessOrEqual`. Ordered comparisons require numeric data and a numeric operand.

Compound conditions use either `all = { ... }` or `any = { ... }`, never both. Groups must be nonempty.

```lua
visibleWhen = { field = "progress", greaterThan = 0 }
```

### Colors

`tint` is a multiplicative RGB color for image, slot, panel, progress, state-image and control
artwork. White preserves the source; source transparency is retained. Group tint multiplies
descendant artwork without recoloring text or item previews. Progress `backgroundTint` and
icon-button `iconTint` replace that surface's local tint before inherited/per-source tint is
applied. A separate tint requires its corresponding background or icon to exist.

Panel `color` is an alias of `tint`; explicit `tint` takes precedence. Text and rectangle
`color` retain their RGB/ARGB meaning. `opacity` multiplies source alpha independently of RGB.
Item previews support movement and scaling, without tint or opacity. A group containing an
item preview cannot fade.

Accept an integer color or one of these named colors: black, dark_gray, gray, white, red, dark_red, green, dark_green, yellow, gold, blue, aqua.

### Synchronized presentation

Field-based elements and conditions require declared data with `sync = true`; only integer/boolean tile data can synchronize. Tooltip text substitutes `{fieldName}` with the synchronized value, for example `"Heat: {heat}"`; see the [showcase](https://github.com/OWeinert/BetaMoon/blob/main/examples/03_adv_07_gui_showcase.lua) for presentation combinations.

**Example assets:** [GUI showcase assets and installation](https://github.com/OWeinert/BetaMoon/blob/main/examples/gui_showcase/README.md).

The showcase PNG assets are available under the [MIT License](https://github.com/OWeinert/BetaMoon/blob/main/examples/gui_showcase/LICENSE.md).

## GUI lookup

| Method | Result |
| --- | --- |
| `betamoon.containerGuis:get(name)` | GUI handle, or `nil` when absent. |
| `betamoon.containerGuis:getRequired(name)` | GUI handle; raises an error when absent. |
| `betamoon.containerGuis:find(query)` | Result list filtered by optional `name`, `owner`, and `container`. |
| `betamoon.containerGuis:first(query)` | First match, or `nil`. |
| `betamoon.containerGuis:one(query)` | Sole match, `nil` for none, or an error for multiple matches. |

## GUI handle

A live handle exposes `name`, `owner`, `exists`, `container`, effective `width` and `height`, `pauseGame`, and
`elementCount`.

### gui:override(definition)

Replaces the complete validated presentation while retaining the original container and its slots/control schema. Open screens install a valid compatible refresh while retaining their container state. New
screens also use the effective definition. Removing the returned override handle restores the previous presentation.
