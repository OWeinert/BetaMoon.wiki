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

Built-ins are `text`, `image`, `panel`, `row`, `column`, `grid`, `scroll`, `list`, `tree`, `table`, `overlay`, `spacer`, `divider`, `button`, `checkbox`,
`choice`, `radio`, `dropdown`, `contextmenu`, `tabs`, `slider`, `stepper`, `textbox`, `textarea`, `numberbox`, `progress`, `dialog`, `tooltip`. `dialog` is a styled node; open a modal using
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
| `columns`, `minimumCellWidth` | Grid settings below; tables use keyed column declarations. |
| `clip` | Clip descendants and their input. |
| `visible`, `visibility` | Boolean visibility plus visible/hidden/collapsed; collapsed removes layout space. |
| `enabled`, `opacity` | Input eligibility; opacity 0..1, zero is ineligible. |
| `text`, `image` | Text for text-bearing controls; image is a packaged/native path; use drawable styling or prepared paint for named resources. |
| `selected` | Checkbox boolean. |
| `options`, `value` | Choice labels and 1-based selected index; radio/tabs/dropdown/contextmenu use keyed options and `selectedKey`. |
| `value`, `minimum`, `maximum`, `step` | Slider/stepper/numberbox/progress numeric settings. |
| `orientation` | Slider/progress/radio: horizontal or vertical; radio defaults vertical. |
| `optionHeight` | Radio: option row height 1..1024, default 20. |
| `maximumLength` | Textbox/textarea limit in UTF-16 units, 0..65536, default 4096. |
| `presentation`, `indeterminate`, `segments` | Progress presentations described below. |
| `wrap` | Textarea: wrap to viewport width (default true); false enables horizontal scrolling. |
| `records`, `row`, `rowState`, `rowHeight`, `overscan`, `selectedKey`, `expandedKeys` | Keyed collection controls below. |
| `headerHeight`, `sortColumn`, `sortDirection`, `filter`, `scrollX` | Table header, projection and horizontal position settings below. |
| `direction`, `contentWidth`, `contentHeight`, `scrollX`, `scrollY` | Scroll viewport settings below. |
| `scrollbars` | Scroll/list/tree/table/textarea: show default tracks/thumbs (default true); false keeps wheel/keyboard behavior. |
| `on` | Named semantic handlers `(ctx, event)`, returning boolean or nil. |
| `bind`, `transition` | Reactive partial targets and [animation policy](API-GUI-Presentation). |
| `theme`, `template`, `styleRef`, `variant`, `style` | Appearance below. |

Buttons emit `activate`; checkboxes/choices/radios/sliders/steppers/textboxes/textareas emit `change` with `event.value`.
Numberboxes emit numeric `change` on a valid Enter/blur commit, as described below.
A bound value is controlled: update its state/data source in the change handler. Unbound controls keep their
local value/draft through compatible refresh. Keyboard focus, Tab/Shift-Tab, activation keys, slider stepping,
textbox selection/clipboard and pointer capture use the same control behavior across themes.

### Multiline text area

`textarea` edits plain text in a viewport, defaulting to 160x60 GUI pixels. `text` supplies its initial or
controlled value. CRLF and CR line endings normalize to LF before checking `maximumLength`; tabs display
as four spaces. Text is literal, including Minecraft formatting characters. The node accepts no children.

Enter and Shift+Enter insert a newline. Tab/Shift+Tab move focus; leaving an edited field emits `commit`
with its draft as `event.value`. This commits the field draft; use a separate button/action to save or submit
a form. Arrow keys move the caret, Home/End move within a visual line, Ctrl+Home/End move to document
boundaries, and Page Up/Down move by the visible height. Hold Shift to select, or drag with the pointer.
Ctrl+A/C/X/V select all, copy, cut and paste. Escape cancels the unacknowledged draft.

`on.change` receives the proposed text. Returning false preserves the previous draft and marks the field
invalid. `on.commit` may return false to retain an invalid draft for correction. Bind `text` for controlled
editing and acknowledge changes in its source. Source acknowledgement preserves the caret/selection;
a different external value while editing preserves the draft and marks a conflict. Local drafts, selection
and scroll positions survive compatible refresh, including when a keyed collection row leaves the viewport.
Changes must fit the containing row's [local-state budgets](#lists-and-trees) before handlers run.

`wrap = true` reflows at the viewport width. With `wrap = false`, use the horizontal bar or Shift+wheel
to scroll long lines. Ordinary wheel input scrolls vertically; keyboard editing reveals the caret.
`scrollbars = false` hides the bars while preserving wheel and keyboard input.

```lua
local notes = {
  type = "textarea", key = "notes", width = 240, height = 100,
  text = "First line\nSecond line", maximumLength = 8192,
  on = {
    commit = function(ctx, event) ctx.state:set("notes", event.value) end
  }
}
```

Declare a string state field named `notes` when using this commit handler. A custom template promises
`content`, `caret`, `selection` and `focus` parts. `view.props.text` contains the current draft.
`view.metrics.textarea` contains control-local `viewport` and clipped `caret` rectangles
(`x`, `y`, `width`, `height`), accepted `scrollX`/`scrollY`, visible `lines` text runs (`text`, `x`, `y`), and
clipped `selection` rectangles. A visual line may contain multiple runs. Paint each run separately and
clip text commands to `viewport`; offsets are already applied. A caret outside the viewport has zero size.

### Numeric text entry

`numberbox` edits a numeric value in a single-line field, defaulting to 120x20 GUI pixels. `value`, `minimum`
and `maximum` default to 0, 0 and 100. Declarations require finite values within -1e12..1e12 and
`minimum <= value <= maximum`. Values are discrete and do not support numeric transitions.

The text draft holds at most 128 UTF-16 units and accepts digits, `+`, `-`, `.`, `e` and `E`. Incomplete
drafts such as `-` or `1e-` stay editable. Enter or leaving the field validates decimal/scientific notation
and proposes `on.change` with a number as `event.value`. Unchanged numbers emit no change. Invalid,
nonfinite, underflowing or out-of-range input keeps its draft and marks the field invalid. A handler returning
false also keeps the raw draft for correction. Escape restores the latest accepted numeric value and emits
`cancel` with that number. Tab/Shift+Tab traverse focus; selection and Ctrl+A/C/X/V use shared editor input.

`step` defaults to 0, which preserves fractional values without rounding. An explicit positive step accepts
0.000001..1e12 and snaps a valid number to the nearest step from `minimum`, choosing the higher step at a
decimal midpoint. Range validation happens first. Bind `value` for controlled editing and acknowledge the
proposed number in its source. The draft waits for acknowledgement; a different source value preserves a
dirty draft and marks a conflict. Repeated Enter while awaiting acknowledgement emits no duplicate change.
Unbound accepted numbers and drafts survive compatible refresh and keyed row retirement. Narrowing a
range clamps the retained accepted number to the new bounds and preserves a dirty draft for correction.

```lua
local amount = {
  type = "numberbox", value = 0.125, minimum = 0, maximum = 10,
  on = { change = function(ctx, event) ctx.state:set("amount", event.value) end }
}
```

Declare a numeric state field named `amount` when using this handler. Custom templates promise
`content`, `caret`, `selection` and `focus`. `view.props.text` is the current draft, `view.props.value` is
the accepted number, and `caretX`/`selectionLeft`/`selectionRight` use the same metrics as textboxes.
Complete containing-row state is admitted before change handlers or clipboard writes.

### Keyed radio selection

`radio` offers a single selection from 0..256 options. Each option has a unique nonempty `key` (at most
255 UTF-16 units), optional `label` (default key, at most 8192 units), and optional `enabled` (default true).
Labels may repeat. Options follow declaration order and use the normal detached-data budgets.

`selectedKey` defaults to `""` (no selection). Unbound selection follows the key through reorder, relabeling
and compatible refresh. Removing or disabling the selected option clears effective selection. Bind
`selectedKey` for controlled selection and acknowledge `on.change`, whose `event.value` is the proposed
key. Returning false rejects it. Unchanged selection emits no change. A containing custom row must admit
the complete selected-key state before the handler runs.

The group is one Tab stop; empty/all-disabled groups are skipped. Arrows select the next/previous enabled
option with wrapping, Home/End select the first/last enabled option, and Enter/Space selects the current
focus target. When selection is empty, its focus target is the first enabled option. Keyboard selection and
controlled acknowledgement reveal that option through surrounding scroll viewports. Pointer release must
match the pressed option; model/layout changes and cancelled gestures cannot activate a stale choice.

Vertical layout uses `optionHeight` (default 20) plus `gap` between rows. Horizontal layout gives each option
an equal share of the available width, with the same gaps. `padding` applies around the group. Allow enough
height for vertical choices; wrap a radio with automatic height in a `scroll` node for a longer group.

```lua
betamoon.client.ui.screens:add {
  key = "mymod:settings",
  state = { mode = { type = "string", default = "normal" } },
  root = {
    type = "radio", width = 200,
    options = {
      { key = "normal", label = "Normal" },
      { key = "hard", label = "Hard" }
    },
    bind = function(view) return { selectedKey = view.state:get("mode") } end,
    on = { change = function(ctx, event) ctx.state:set("mode", event.value) end }
  }
}
```

Radio templates promise `options` and `focus` parts. `view.metrics.radioOptions` contains the options'
`key`, local `x`/`y`/`width`/`height`, and `focusTarget` in declaration order. Paint labels, selected markers
and a focused alternative using these bounds and `view.props.options`/`selectedKey`; the hit protocol stays
with the control.

### Dropdowns, context menus and tabs

`dropdown`, `contextmenu` and `tabs` use the same keyed option records, limits and `selectedKey` contract as
radio groups. Selection emits `change` with the option key; returning false refuses it. Bound selection
requires source acknowledgement. Local selection survives compatible refresh and keyed row retirement.

A dropdown opens with a left click, Enter, Space or an arrow key. Pointer hover highlights enabled popup rows
without committing a choice; the popup prevents underlying UI controls from receiving hover. Arrows/Home/End move the menu highlight,
skipping disabled entries; Enter/Space or a click commits the highlighted choice. Highlighting alone emits
no change. Context menus open with right click, the Menu key or Shift+F10; Enter/Space/arrows also open a
focused context-menu control. Their popup is fitted around the pointer or keyboard anchor and scrolls when
more than six options are present. Escape/outside click dismiss without choosing; Tab dismisses and moves
focus onward. Background gestures stay consumed through dismissal. A still-eligible opener regains focus.
Changing options or retiring the opener dismisses the menu. Trigger controls default to 120x20 and accept
no children. `text` supplies the caption when selection is empty. Trigger templates promise `content`/`focus`;
the menu inherits the trigger's colors and font.

Tabs form one keyboard focus stop. Left/Right or Up/Down select the next enabled tab, Home/End choose the
first/last, and Tab moves into the surrounding interface. Their default orientation is horizontal; `gap`,
`padding` and `optionHeight` work as for radio groups. A tab header uses `options`/`focus` template parts and
`view.metrics.radioOptions`. Compose content with ordinary sibling nodes: bind each section's `visibility`
to `"visible"` or `"collapsed"` from the selected key. This retains section state through tab changes.

```lua
local displayMode = {
  type = "dropdown", text = "Choose a mode", selectedKey = "normal",
  options = { { key = "normal", label = "Normal" }, { key = "compact", label = "Compact" } },
  on = { change = function(ctx, event) ctx.state:set("mode", event.value) end }
}
```

Declare a string state field named `mode` when using this handler. For arbitrary anchored content rather
than options, use [registered-screen popovers](API-Client-UI#navigation-and-dialogs).

### Progress and status presentations

`progress` accepts `minimum`, `maximum` and `value`; values clamp to the range. A reversed range fails and
equal endpoints produce zero fill. `presentation` selects `linear` (default), `segmented`, `radial` or `label`.
Segmented fill uses `segments = 1..256` (default 10), including partial segments. Linear/segmented controls
support horizontal or vertical `orientation`. Radial gauges fill clockwise from the top and default to 64x64.
Labels display `text` as a prefix followed by the accepted value and maximum. Ordinary bars default to
100x8 (8x100 vertically); labels use the font's line height.

`indeterminate = true` replaces measured fill with a repeating Java-clock indicator: a moving bar, segment
or rotating quarter-circle; labels show the prefix followed by `...`. The default period is 1.2 seconds.
These passive controls acquire no input. Custom templates receive `props.presentation`, `indeterminate`,
`segments` and normalized `fraction` alongside the numeric range and can replace their appearance.

```lua
local charge = { type = "progress", presentation = "radial", minimum = 0, maximum = 100, value = 62.5 }
```

### Numeric stepper

`stepper` shows a numeric value between decrement/increment targets. `text` is an optional prefix, such as
`"Amount "`. It uses one Tab stop. Click the left/right target, use Left/Down or Right/Up (also numpad -/+),
or use Page Up/Down to move ten steps. Home/End select the first/final available step. Clicking the center
focuses the control. Releasing on another region, cancellation, or intervening value/range changes cancels
the pressed operation. Reaching an unchanged endpoint emits no `change`.

`minimum`/`maximum` default to 0/100 and accept finite values from -1e12 to 1e12 in ascending order.
`step` defaults to 1 and accepts 0.000001..1e12. Values clamp to the bounds and snap to the nearest step
from `minimum`, with decimal midpoints choosing the higher step. Decimal formatting avoids accumulated
binary rounding digits. The value is discrete; it does not support a numeric transition.

`on.change` receives the proposed number as `event.value` and may return false to reject it. Bind `value`
for controlled positioning and acknowledge the proposal in its source. Unbound values survive compatible
refresh. Complete local-state admission runs before the handler, including inside collection rows.

```lua
local quantity = {
  type = "stepper", width = 160, text = "Amount ",
  minimum = 0, maximum = 64, step = 0.5, value = 1,
  on = { change = function(ctx, event) ctx.state:set("amount", event.value) end }
}
```

A custom stepper template promises `content`, `focus`, `decrement` and `increment` parts. The target width
is `view.metrics.stepperButtonWidth` on each side; center content fills the remainder. `view.props.value`
contains the accepted snapped value, including controlled values.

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

### Scroll viewports

`scroll` clips one concrete child tree. Use a `column`, `row` or `grid` as that child to group content.
The child remains the same control tree while scrolling, so editors retain drafts and selection.
Set a viewport `height` or size it through its parent layout. The viewport supports:

| Field | Contract |
| --- | --- |
| `direction` | `vertical` (default), `horizontal`, or `both`. |
| `contentWidth`, `contentHeight` | 0 measures the child; 1..16384 sets an explicit bounded content extent. Content fills at least the viewport. |
| `scrollX`, `scrollY` | Initial or controlled integer offsets, 0..16384; clamped to available content and enabled axes. |
| `scrollbars` | Show default tracks/thumbs (default true). False keeps wheel and keyboard behavior. |

Measured scrolling axes are bounded to 16384 pixels. Oversized measured content rejects a reactive update
and retains accepted geometry; use [virtual collection controls](#lists-and-trees) for larger data sets.
Non-scrolling axes use the viewport constraints. A responsive grid in a vertical viewport reflows at its
available width; give a horizontally scrolling responsive grid an explicit content width when appropriate.

```lua
betamoon.client.ui.screens:add {
  key = "mymod:scrolling_settings",
  state = { offset = { type = "integer", default = 0, min = 0, max = 16384 } },
  root = {
    type = "scroll", id = "viewport", width = 240, height = 100,
    bind = function(view) return { scrollY = view.state:get("offset") } end,
    on = { change = function(ctx, event) ctx.state:set("offset", event.value.scrollY) end },
    children = {{ type = "column", gap = 6, children = {
      { type = "button", text = "Audio", height = 28 },
      { type = "button", text = "Video", height = 28 },
      { type = "button", text = "Controls", height = 28 },
      { type = "button", text = "Accessibility", height = 28 }
    }}}
  }
}
```

`on.change` proposes `{scrollX = ..., scrollY = ...}` and may return false to reject movement. Bound axes
require source acknowledgement, as in the example. Unbound positions are retained after interaction across
compatible refresh and dormant row restoration, including a return to zero. Publication/restoration and
resize clamping do not emit change callbacks. Programmatic element targets such as
`instance:element("viewport"):set { scrollY = 40 }` use the same validated properties.

Wheel scrolling uses the eligible axis; Shift-wheel selects horizontal scrolling. Exhausted or unmoving
inner viewports let an eligible ancestor handle the gesture. Arrow keys, Page Up/Down and Home/End operate
when the viewport has focus or a child leaves the key unhandled. Shift selects the horizontal axis for
page/boundary keys; a sole overflowing horizontal axis is also selected automatically. Track clicks page;
thumb dragging uses displayed geometry and cancels on replacement/reset/viewport changes.

Tab and programmatic focus reveal controls through nested viewports and transforms. Pointer focus keeps
the displayed click position stable. Scrolling cancels gestures on moving child controls. Fully clipped
collections release realized rows and wait to run factories until their viewport becomes visible again.
Nested scroll positions also count toward their containing row's state budget; refused changes keep the
accepted viewport and can recover when capacity is freed.

Themes/templates style the viewport; a custom scroll template declares the `focus` part. Its props include
actual accepted `scrollX`/`scrollY`, including unbound local positions. Hide the default bars when composing
your own scrollbar presentation with controlled offsets and custom drawing/input components.

### Lists and trees

`list` displays flat records; `tree` also accepts `parent` keys. Give the control a viewport height through
`height` or its parent layout. Both accept a dense `records` list with at most 4096 entries:

| Record field | Contract |
| --- | --- |
| `key` | Required unique, nonempty stable key; at most 255 UTF-16 units. |
| `parent` | Tree parent key; omit for root records and lists. |
| `label` | Display text, default key; at most 8192 UTF-16 units. |
| `enabled` | Defaults to true; disabled rows cannot receive input or selection. |
| `data` | Detached record of row data, default empty. |

Order follows the records, including sibling order in trees. Missing parents, cycles, more than 32 levels,
invalid payloads and models beyond the 4 MiB/131072-value metadata limit reject the complete update.
The accepted rows remain usable. Ordinary state/data field limits still apply when storing records there;
a `records` binding may return a separately held Lua record list.

`rowHeight` is fixed at 1..1024 GUI pixels (default 20); `overscan` adds 0..8 rows on either side (default 1).
Overflowing collections show a vertical track/thumb. Dragging and track paging retain the bounded row window;
`scrollbars = false` hides the bars while preserving wheel and keyboard input.
Only the visible/overscan window runs row factories. A window supports at most 512 rows; choose a suitable
row height for the viewport. A screen and its dialogs share limits of 1024 live rows and 8192 row elements.

`selectedKey` uses a stable key, with `""` for no selection. `expandedKeys` is a tree's list of unique branch
keys. Initial unbound values become local selection/expansion state. Bound fields remain controlled: update
their source in `on.change` or `on.expand` to acknowledge a proposal. `change` carries the proposed key;
`expand` carries `{key = ..., expanded = ...}`. Removing or disabling a selected key clears selection.
Collapsing a branch retains hidden descendant selection and drafts. Removing a record discards its cached state.

Without `row`, the default rows show labels and a selected marker. Clicking selects and emits `activate`
with the key; a tree branch click also toggles expansion. Up/Down, Home/End and Page Up/Down select and reveal
eligible records. Tree Right expands; Left collapses or selects the parent. Enter/Space activates. Tab uses
the shared focus order. A custom row's controls keep their own keyboard behavior; focus the collection
itself to use collection navigation.

For custom content, `row` receives read-only `key`, optional `parent`, `label`, `enabled`, `data`, zero-based
`depth`, `selected` and `expanded`, and returns one ordinary node/component tree. It runs during realization
or record/selection/expansion/definition refresh, outside painting. Row-local `rowState` uses the same typed
schema as [component state](#reusable-components); bindings and handlers access it through `view.state` and
`ctx.state`. IDs belong to the row's scope. Collection appearance styles the viewport; custom row declarations
can select their own themes/templates.

```lua
local entries = {
  { key = "ore", label = "Collect ore", data = { target = 12 } },
  { key = "wood", label = "Collect wood", data = { target = 8 } }
}
local quests = {
  type = "list", width = 240, height = 120, rowHeight = 24,
  records = entries,
  rowState = { done = { type = "boolean", default = false } },
  row = function(entry)
    return {
      type = "checkbox", text = entry.label,
      bind = function(view) return { selected = view.state:get("done") } end,
      on = { change = function(ctx, event) ctx.state:set("done", event.value) end }
    }
  end
}
```

Typed state and compatible editor/control drafts follow the key through scrolling, reorder and visual refresh.
Offscreen rows release controls/resources and keep detached state: per row, at most 64 KiB estimated size,
16 KiB UTF-8 text and 2048 values; all cached row state totals at most 4 MiB. Nested collections must also fit
the containing row's state limits. Failed state proposals keep the accepted draft and can recover after space
is freed. Scrolling/reorder cancels gestures when their row moves or retires.

### Tables

`table` shares the list's flat `records`, selection, custom `row`/`rowState`, fixed-height window and limits.
Set a viewport height that includes its header (`headerHeight = 1..1024`, default 20). Declare 1..64 columns:

| Column field | Contract |
| --- | --- |
| `key` | Unique nonempty column key, at most 255 UTF-16 units. |
| `label` | Header text, default key; at most 8192 UTF-16 units. |
| `field` | Top-level primitive `record.data` field, default key; at most 255 UTF-16 units. |
| `width` | Integer fixed width 1..16384, or 0 for an equal flexible share (default). |

Headers and default row cells share column widths. Fixed widths plus at least one pixel per flexible column
must fit within 16384 content pixels. Wider content has a horizontal scrollbar: header and body move together,
while the header stays pinned vertically. Default cells show primitive values, with empty
text for missing values. Declared fields cannot contain records/lists. Custom rows may use other structured
record data and provide their own controls.

```lua
local scores = {
  type = "table", width = 240, height = 120,
  columns = {
    { key = "name", label = "Player" },
    { key = "score", label = "Score", width = 64 }
  },
  records = {
    { key = "alex", data = { name = "Alex", score = 30 } },
    { key = "sam", data = { name = "Sam", score = 15 } }
  }
}
```

`scrollX` is the initial horizontal offset (integer 0..16384), clamped to available content. Unbound movement
is local and survives compatible refresh. Bind it for controlled positioning and acknowledge `on.scroll`
proposals, whose `event.value` is `{scrollX = ...}`; returning false rejects movement. Selection still uses
`on.change`. Position changes must fit a containing custom row's state budget before the handler runs.

Shift-wheel scrolls the nearest eligible horizontal viewport. With table focus, Left/Right scroll horizontally;
Shift-Page Up/Down pages and Shift-Home/End reaches the horizontal boundaries. Up/Down and unmodified
page/boundary keys retain row navigation. Custom row controls keep their own key handling. Track clicks page
and thumbs drag; `scrollbars = false` hides both axes. Template `scrollX` values reflect the accepted position.
Column/viewport changes clamp offsets and cancel outdated thumb gestures. Failed row replacements keep the
accepted columns and content width until the replacement succeeds.

Collection wrappers count toward the document's 8192-element allowance. A table reserves its header's full
64-column capacity up front, including inside a custom row, so reactive column growth stays within the
admitted element budget. The authored-node limit remains 4096.

Header activation cycles `ascending`, `descending`, then `none` (source order). Tab and Enter/Space operate
headers as ordinary buttons. `on.sort` receives `{column = ..., direction = ...}` and can return false to
reject the proposal. Unbound sorting is local and survives compatible refresh. For controlled sorting, bind
`sortColumn` and `sortDirection` together and acknowledge both in the handler. Initial `sortColumn` defaults
to `""`; active sorting requires a declared column key.

Sorting is stable: equal values retain source order. Missing values precede booleans, numbers and strings in
ascending order; booleans sort false before true, numbers numerically, and strings without case distinctions.
Descending reverses comparisons while preserving equal-value order. Sorting and filtering use no Lua comparator.
`filter` matches labels and declared cell text by case-insensitive substring. Changing these settings starts
the window at the beginning; subsequent record changes preserve the visible-key anchor.

The full model remains present while filtered rows release their controls/resources. Hidden selection and
row-local drafts return when the filter clears. Actual record removal still discards cached state. Invalid
column/model settings keep the accepted table. Headers wait for successful row replacement before showing
new columns, and a failed factory can recover through a valid visual refresh.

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
content/focus for button, checkbox and choice; content/focus/decrement/increment for stepper;
options/focus for radio/tabs; content/focus for dropdown/contextmenu; track/thumb/focus for slider; content/caret/selection/focus for
textbox, textarea and numberbox. The declaration promises these parts are drawn by the replacement.

The read-only template view contains kind, width, height, props, font, resolved scalar styles and text/editor
metrics. `props.fraction` is the normalized slider/progress fraction. Metrics contain lineHeight, textWidth,
padding, stepperButtonWidth for steppers, radioOptions for radios, caretX/selectionLeft/selectionRight for
textboxes/numberboxes, and textarea viewport/text-run metrics described above. Return one prepared command list or a map
with a required `default` list and up to 64 complete alternatives. Alternatives use interaction selectors and
optional `caret`. Java selects hover/press/focus/selection/caret states without invoking Lua during paint.
Templates cannot replace hit regions; use custom leaf components for custom geometry and input.

Examples: [Prepared components and templates](https://github.com/OWeinert/BetaMoon/blob/feature/shared-ui-screens/examples/03_adv_26_prepared_ui_components.lua).
