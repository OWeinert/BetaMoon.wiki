# UI components and themes

[Lua API](API-Documentation) / [Client screens](API-Client-UI) / [Prepared and raw drawing](API-UI-Drawing)

## Registries

`betamoon.client.ui.components` and `.themes` each expose `:add(definition)`, `:get(key)` and
`:getRequired(key)`. Adding returns metadata; `get` returns nil for missing definitions and `getRequired`
fails. Component metadata contains `key` and `label`; theme metadata contains `key`, `base` and optional
`builtIn`. Each script owns its declarations and may replace them. Unloading removes them and invalidates
consuming documents. Theme lookups also recognize `menu`, `minimal` and `container_legacy`.

## Typed fields

Schemas are records such as `{count = {type = "integer", default = 0, min = 0, max = 100}}`.
Types are `number`, `integer`, `boolean`, `string`, `color`, `string_list`, `data`. Numeric bounds default
to -1000000..1000000; fractions do not satisfy integer fields. Fields support `default`, `optional`,
`required`; numeric component props additionally support `animated`. State/data fields cannot be animated.
Defaults and supplied values must satisfy the same schema. Unknown fields fail. Omitted state/data fields
require usable defaults or optional declarations. Nested data is detached and bounded; it cannot contain
callbacks, cycles or native object views.

Schemas have at most 64 fields. Detached models are limited to 16 levels, 16384 values and 1 MiB of UTF-8 text.
A declaration tree has at most 32 levels and 4096 nodes, including expanded components.

## Nodes and layout

Choose exactly one node form:

- `{type = "button", ...}` for a shared control.
- `{component = "mymod:counter", props = {...}, slots = {...}}` for a reusable instance.
- `{slot = "body"}` inside a component builder for supplied content; optional 1-based `index` selects a child.

Built-ins are `text`, `image`, `panel`, `row`, `column`, `grid`, `overlay`, `spacer`, `divider`, `button`, `checkbox`,
`choice`, `slider`, `textbox`, `progress`, `dialog`, `tooltip`. `dialog` is a styled node; open a modal using
`instance:dialog(...)`. Children use declaration order. Component instances accept named slots instead of
`children`. Slots retain the supplying caller's state, IDs and event ownership.

| Fields | Contract |
| --- | --- |
| `id`, `key` | Local lookup ID and stable sibling identity; repeated keyed instances keep separate state. |
| `children` | Ordered built-in child declarations. |
| `width`, `height`, `minWidth`, `minHeight` | 0..16384; zero preferred size uses intrinsic measurement. |
| `x`, `y` | Layout offsets, -65536..65536. |
| `anchorX`, `anchorY` | Root viewport anchor in 0..1; default center (0.5). |
| `translateX`, `translateY`, `scaleX`, `scaleY` | Visual/input transform; positive scale 0.001..1000. |
| `grow`, `fill`, `align`, `justify` | Flow sizing; align start/center/end/stretch, justify start/center/end. |
| `padding`, `gap` | Layout spacing 0..1024. |
| `columns`, `minimumCellWidth` | Grid columns below. |
| `clip` | Clip descendants and their input. |
| `visible`, `visibility` | Boolean visibility plus visible/hidden/collapsed; collapsed removes layout space. |
| `enabled`, `opacity` | Input eligibility; opacity 0..1, zero is ineligible. |
| `text`, `image` | Text for text-bearing controls; image is a prepared drawable name. |
| `selected` | Checkbox boolean. |
| `options`, `value` | Choice labels and 1-based selected index. |
| `value`, `minimum`, `maximum`, `step`, `orientation` | Slider/progress values; horizontal/vertical. |
| `maximumLength` | Textbox character limit 0..65536, default 4096. |
| `on` | Named semantic handlers `(ctx, event)`, returning boolean or nil. |
| `bind`, `transition` | Reactive partial targets and [animation policy](API-GUI-Presentation). |
| `theme`, `template`, `styleRef`, `variant`, `style` | Appearance below. |

Buttons emit `activate`; checkboxes/choices/sliders/textboxes emit `change` with `event.value`.
A bound value is controlled: update its state/data source in the change handler. Unbound controls keep their
local value/draft through compatible refresh. Keyboard focus, Tab/Shift-Tab, activation keys, slider stepping,
textbox selection/clipboard and pointer capture use the same control behavior across themes.

### Grid

A grid fills its available width; set `width` to bound it. Fixed mode uses `columns = 1..64` (default 1)
and `minimumCellWidth = 0`. Responsive mode uses `columns = 0` and `minimumCellWidth = 1..16384`:

```lua
local settingsGrid = {
  type = "grid", width = 240, columns = 0, minimumCellWidth = 96, gap = 6,
  children = {
    { type = "button", text = "Audio", height = 24 },
    { type = "button", text = "Video", height = 24 },
    { type = "button", text = "Controls", height = 24 }
  }
}
```

Children follow declaration order, fill their cell width and use the tallest participating child as each
row's height. Remainder pixels go to the first columns. Hidden children keep their cells; collapsed children
are omitted. Grids with `grow` share a row's remaining width with other growing children.

Column settings can be bound and change without replacing the control tree. Conflicting modes, gaps that
do not fit the available width, and content taller than 16384 GUI pixels are rejected. Responsive columns
suit changing viewport widths. A rejected reactive layout retains the accepted geometry and focus.

## Reusable components

```lua
local ui = betamoon.client.ui
ui.components:add {
  key = "mymod:caption",
  props = { text = { type = "string", default = "Caption" } },
  slots = { body = { min = 0, max = 1 } },
  exports = { label = "label" },
  build = function(props, content)
    return { type = "column", gap = 4, children = {
      { type = "text", id = "label", text = props.text },
      { slot = "body" }
    } }
  end
}
```

| Component field | Contract |
| --- | --- |
| `key`, `label` | Required key; label defaults to key. |
| `props`, `state` | Typed schemas; each keyed instance owns its local state. |
| `events` | Named typed payload schemas; at most 64. Emit with `ctx:emit(name, payload)`. |
| `slots` | Named content contracts, up to 32; min/max children in 0..256. |
| `exports` | Up to 64 explicit public names mapped to local IDs. Parent IDs use `instanceId.exportName`. |
| `requires` | Host capability requirements. |
| `dependencies` | Declared component dependencies, up to 128; cycles are rejected. |
| `build` | Read-only `(props, content)` expansion to a node; runs outside paint. |
| `paint` | [Prepared drawing builder](API-UI-Drawing), exclusive with build/rawDraw. |
| `rawDraw`, `hit` | Explicit raw callback and optional prepared hit-region builder. |
| `input`, `focusable` | Custom leaf input callback and keyboard eligibility. |
| `size` | width/height/minWidth/minHeight hints in 0..16384; custom leaves default to 16x16. |

Exactly one of build/paint/rawDraw is required. Composite builders use content slots; leaf components cannot
accept slots. `hit` belongs to raw leaves; prepared leaves put hit commands in `paint`. A custom input callback
receives routed pointer/key information and may return boolean or `{consume, capture, release, focus}`.
Capture applies to the triggering mouse button. Read the named hit region from routed input when available.
Private component IDs remain private unless exported. Stable keys and compatible schemas preserve instance
state through refresh; removing an instance disposes its state and resources.

## Themes and templates

```lua
betamoon.client.ui.themes:add {
  key = "mymod:night", base = "minimal",
  variants = {
    default = { values = { foreground = "#EEEEEE", shadow = false } },
    primary = { extends = "default", values = { background = "#204060" },
      states = { hovered = { background = "#306090" } } }
  }
}
```

Apply `theme = "mymod:night"` at screen or node level. Descendants inherit the theme. `styleRef` selects a
variant; the older `variant` field is also supported. A nonempty styleRef takes precedence. Literal inline
`style` overrides the selected variant and its interaction styles, including explicit false, zero and transparent
colors. Variant inheritance is checked for unknown parents and cycles before consuming the theme.

Style fields are ARGB `background`, `foreground`, `border`, `accent`, `focus`, `selection`; integer
`padding` and `borderWidth` (0..256); boolean `shadow`, `nativeButton`; named `font`, `backgroundDrawable`,
`contentDrawable` resources. Colors accept integers, `#RRGGBB` and `#AARRGGBB`. Interaction selectors use
hovered/pressed/selected/focused/invalid/disabled, with `+` for combinations. Disabled suppresses hover/press.
Interaction overrides cannot change font or padding metrics. A theme has at most 128 variants and 64 templates.

`templates[name] = {parts = {...}, paint = function(view) ... end}` replaces appearance while retaining the
control's behavior and hit protocol. The node's `template` defaults to its control kind. Required parts are
content/focus for button, checkbox and choice; track/thumb/focus for slider; content/caret/selection/focus for
textbox. The declaration promises these parts are drawn by the replacement.

The read-only template view contains kind, width, height, props, font, resolved scalar styles and text/editor
metrics. `props.fraction` is the normalized slider/progress fraction. Metrics contain lineHeight, textWidth,
padding and, for editors, caretX/selectionLeft/selectionRight. Return one prepared command list or a map
with a required `default` list and up to 64 complete alternatives. Alternatives use interaction selectors and
optional `caret`. Java selects hover/press/focus/selection/caret states without invoking Lua during paint.
Templates cannot replace hit regions; use custom leaf components for custom geometry and input.

Examples: [Prepared components and templates](https://github.com/OWeinert/BetaMoon/blob/feature/shared-ui-screens/examples/03_adv_26_prepared_ui_components.lua).
