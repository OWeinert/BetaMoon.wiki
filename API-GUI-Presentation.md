# GUI presentation

[Lua API](API-Documentation) / [Container GUIs](API-Container-GUIs) / GUI presentation

Use `bind(view)` to derive an element's presentation from temporary container state,
synchronized tile data and interactions. Use `transition` to specify how numeric/color
properties reach their targets. The same mechanism applies to explicit elements and groups;
real inventory slots keep their container-defined positions and behavior.

## Binding an element

This fragment assumes a declared boolean container state `expanded`:

```lua
local details = {
    type = "panel", id = "details",
    x = 176, y = 12, width = 24, height = 24,
    bind = function(view)
        local open = view.state:get("expanded")
        return {
            width = open and 72 or 24,
            height = open and 100 or 24
        }
    end,
    transition = {
        default = { duration = 0.25, easing = "ease_out" },
        width = { easing = "ease_in" },
        height = { duration = 0.45, easing = "bounce_out" }
    }
}
```

One read subscribes both dimensions. The binding runs initially, then when a source it read
changes. Conditional/helper-function reads are tracked. Unchanged writes do not rerun it.
Several accepted writes in one callback are observed together. Animation frames require no
repeated Lua calls, and animations continue while the world is paused.

### Binding view

| Method | Behavior |
| --- | --- |
| `view.state:get(key)` | Read a declared temporary field of this open container. |
| `view.data:get(key)` | Read synchronized integer/boolean tile data; requires `sync = true`. |
| `view:interaction(name)` | Observe this element's supported interaction state. |
| `view:interaction(name, elementId)` | Observe another identified element. |

Interaction names are `hovered`, `pressed`, `focused`, `disabled`, `selected` and `invalid`.
Decoration and bounded groups can observe hover without consuming input. Other states require
the corresponding control capability; selection is available for toggles/choices. Unknown
fields, IDs and unsupported interaction names raise errors.

Bindings are read-only and scoped to one call. They cannot write state/gameplay, animate,
yield or read animated element values. Keep the calculation deterministic for its observed
inputs. Ordinary Lua globals/tables are not observable; after changing one, call the element's
`refresh()` from a GUI event. Accessors retained from a completed binding call expire.

### Targets and baselines

Return one complete property table. `{}` uses the current baseline; `nil` is not a valid
result. Omitted properties return to their declared/native-derived baseline. For example,
omitting `text` restores the current formatted tile value, rather than an older text snapshot.
`false`, zero and empty strings retain their normal meanings. Tables are copied; sharing an
appearance table between elements does not share their live values.

An optional second return selects a complete policy for that evaluation:

```lua
local function appearance(view)
    if view.state:get("expanded") then
        return { width = 72 }, { width = { duration = 0.4, easing = "bounce_out" } }
    end
    return { width = 24 }, { width = { duration = 0.12, easing = "ease_in" } }
end
```

A missing/nil second result uses the static policy. `false` snaps changed targets; a table
replaces the static policy. A policy-only change never restarts a running track, including
when a compatible presentation refresh changes the policy.

## Transition policies

| Entry | Meaning |
| --- | --- |
| `default = options` | Explicit policy for eligible properties without their own entry. |
| `property = options` | Enable that property, inheriting missing options from `default`, then built-in defaults. |
| `property = false` | Update that property immediately. |
| Missing/false `default` | Unspecified properties update immediately. |

Options are `duration` (nonnegative seconds, default 0.2), `delay` (nonnegative seconds,
default 0) and `easing` (default `ease_out`). Timing fields belong inside `default` or a named
property's options, never at the root. Empty policy/options tables and unsupported names are
errors. `transition = false` disables transitions. A zero duration with positive delay holds
the start value until the delay expires, then applies the endpoint.

Presets: `linear`, `ease_in`, `ease_out`, `ease_in_out`, `bounce_in`, `bounce_out`,
`bounce_in_out`. A custom curve is `{ bezier = { x1, y1, x2, y2 } }`; all coordinates must be
finite and x coordinates must be in 0..1. Bounce is a finite-duration curve.

Each property has its own duration/delay/easing. Retargeting samples its current value and
uses the newly requested duration. Unrelated properties keep running. An equal derived
target does not restart a track. Strings and booleans change discretely; the default policy
skips them, and named policies for them are errors. Source state/data is never interpolated.

## Supported properties

All explicit elements/groups support `x`, `y`, `translateX`, `translateY`, `scaleX`, `scaleY`,
`originX`, `originY` and `visible`. Translation defaults to 0, scale to 1 and visibility to
true. Scale is nonnegative; origins are normalized 0..1, defaulting to 0.5 for leaves and 0
for groups. An offset-only group requires zero origins unless it declares paired bounds.

| Type | Additional targets |
| --- | --- |
| `panel` | Outer `width`/`height` 9..256, `tint`, `opacity`; `color` aliases tint. |
| `slot` | Inner `width`/`height` 1..254, `tint`, `opacity`. |
| `image` | Positive display `width`/`height`, `tint`, `opacity`. |
| `progress` | Positive display `width`/`height`, `tint`, `backgroundTint`, `opacity`. |
| `state_image` | Positive display `width`/`height`, `tint`, `opacity`. |
| `text` | `text`, `width`, `align`, RGB/ARGB `color`, `shadow`, `opacity`. |
| `rectangle` | Positive `width`/`height`, RGB/ARGB `color`, `opacity`. |
| `tooltip` | Positive region `width`/`height`; popup text retains normal styling/size. |
| `item` | Common movement/scale/visibility; preview and count transform together. |
| Buttons/checkboxes/toggles/choice/custom controls | Control `width`/`height`, `tint` on configured artwork, `opacity`, display-label `text`; icon buttons also have `iconTint`. |
| `slider`, `text_box` | Control `width`/`height`, skin `tint`, `opacity`; accepted values/editor drafts stay control-owned. |
| `group` | Paired bounds `width`/`height`, `clip`, inherited `tint` and supported-subtree `opacity`. |

Static sizes retain integer declaration validation. Runtime dimensions may be fractional
inside their valid ranges, with a consistent displayed pixel size. Resizing preserves the
slot/panel border; scaling transforms the whole result. Progress dimensions size its fill; the background uses the same scale while retaining its native relative extent. Text width is an alignment box,
with 0 meaning intrinsic width; glyphs do not stretch, wrap or truncate. Font height remains
intrinsic; use scale or a bounded clipping group for vertical presentation.

Checkboxes require at least 12x12; their check sprite stays 12x12 when bounds resize. Choice
requires at least 32x12. Horizontal sliders require 8x12 and vertical sliders 12x8. Other
control minimums remain in force. Group size targets require declared paired bounds; those bounds do not resize children or replace their
canvas anchors. `clip = true` requires explicit bounds and clips both drawing and input.

Item previews have fixed local 16x16 bounds and support shared scale, without width/height,
opacity or tint targets. A group containing an item preview cannot fade. Unsupported targets
raise an error; they are not ignored. See [tint/color composition](API-Container-GUIs#colors).

`visible = false` or a false `visibleWhen` condition suppresses drawing/input immediately.
Opacity zero, zero scale and fully clipped bounds also suppress pointer input and focus.
For an exit fade, keep visibility true until the current request completes, then hide it;
check that its request ID and source condition are still current before hiding.

## Events

Add `onEvent(ctx, event)` and optionally `events = { "control", "animation" }` to the GUI
definition. Omitting `events` subscribes to ordinary families; an empty array subscribes to
none. Detailed `animation_property` events always require explicit opt-in. Filtering does not
change bindings, native input or cleanup. Without `onEvent`, no notifications enter Lua.

| `event.type` | Payload |
| --- | --- |
| `open` | Initial state and targets are ready; opening initially snaps to current targets. |
| `change` | `source` (`state`/`data`), `key`, `value`, `previous`. |
| `interaction` | `elementId` when identified, `name`, `value`, `previous`. |
| `control` | `control`, `phase` (`activate`/`change`/`commit`), `accepted`, applicable `proposed`, `value`, `previous`, and an `input` snapshot. |
| `animation` | `elementId`, `requestId`, ordered `properties`, `phase` (`complete`/`cancel`), `status`, optional `reason`. |
| `animation_property` | Same request identity plus `property` and `phase`; detailed opt-in results. |
| `reload` | A compatible visual revision was installed with container state retained. |
| `close` | Final read-only notification; no new state/presentation writes. |

Control events include the original input phase/source and transformed pointer values in
`event.input`. Text-draft notifications use `phase = "change"` with a proposed draft; the
committed value changes on `commit`. For value edits, `proposed` retains the attempted normalized value; `value` reports the accepted value, including validation replacements. Custom-control input uses `phase = "activate"` and
retains its detailed press/drag/scroll/focus phase in `input.phase`.

After bindings resolve, source changes are delivered first, then control/interaction actions
in action order, then queued animation results. Effects created during delivery wait for the
next boundary. Callbacks never run recursively from a state setter or animation command.

Active GUI callbacks can write typed `ctx.state` and presentation. Tile data and inventory
are read-only. Direct state setters do not impersonate control actions; use validated
container actions for gameplay. Accessors expire at callback return. Element/request handles
last only through the current open screen revision; close or refresh makes old handles stale.

## Runtime elements

Use `ctx.gui:element(id)` inside a GUI event. IDs are unique and case-sensitive; unknown IDs
raise an error. A screen accepts up to 4096 nodes and 64 nested group levels. Node commands are staged in callback order, then validated at callback return.

| Method | Behavior |
| --- | --- |
| `node:set(properties)` | Immediate ordinary override. |
| `node:animate(properties, transition?)` | Ordinary override with a request; defaults to static policy, or shared 0.2-second ease_out if no policy exists. |
| `node:override(properties, transition?)` | Explicit held override; omitted/false policy is immediate, an animated policy returns a request. |
| `node:clearOverride(properties?)` | Release selected overrides to the latest derived targets using their current policy; omit selection to release all. |
| `node:cancel(properties?)` | Stop active selected tracks and hold their sampled values. |
| `node:finish(properties?)` | Finish active selected tracks immediately without changing their ownership. |
| `node:refresh()` | Queue one binding reevaluation, including a retry after a script error. |
| `node:get(property)` | Current displayed value, including earlier staged immediate sets. |
| `node:target(property)` | Last committed requested target; excludes rejected/uncommitted candidates. |

Selections are arrays such as `{ "width", "height" }`. Ordinary overrides yield when a
successful binding evaluation changes that property's derived target. Unrelated reevaluations
with unchanged targets do not interrupt them. Held overrides stay until explicitly cleared or
replaced. Clearing an override does not change state/tile data. For an unbound property, the
manual value remains until replaced/cleared; completion does not automatically reverse it.

Canceling a held property retains held ownership; other cancellations establish ordinary
ownership. Finishing does not change ownership. Commands for unrelated properties remain
independent. Geometry changes validate together across the screen; a final-layout conflict
rejects those geometry batches together while independent appearance-only nodes can update.
Accepted source/gameplay values are not rolled back because of a presentation error.

### Request handles

`animate` and animated `override` return a handle with `id`, `status()`, `cancel()` and
`finish()`. Status is `pending`, `running`, `completed`, `interrupted` or `canceled`. Pending
means staged; a delay counts as running. Methods affect only tracks still owned by that
request, so an older handle cannot cancel a newer replacement.

One aggregate `animation` result reports success after every requested property finishes,
or reports cancellation/interruption if success becomes impossible. Replacing one property
can interrupt the aggregate while other tracks continue. Their later finish does not create
a second aggregate success. Reasons include `replaced`, `binding_changed`, `explicit_cancel`,
`invalid_layout` and `callback_error`.

No-op and zero-duration requests still complete after commit, with a queued result. Repeating
an active target adopts its existing trajectory without restarting/retiming it, and interrupts
the earlier request. Property notifications are separate from this aggregate completion.

### Intro example

Assume `status` is an identified rectangle with a static transition for opacity/translation:

```lua
local function onEvent(ctx, event)
    if event.type == "open" then
        local status = ctx.gui:element("status")
        status:set({ opacity = 0, translateY = -8 })
        status:clearOverride({ "opacity", "translateY" })
    end
end
```

The ordered commands establish an intro start before transitioning to resolved targets.
Closing the real container never waits for an animation.

## Errors and refresh

Invalid computed values retain the last valid presentation and retry when their observed
inputs change. Final-layout conflicts retry current derived targets after relevant source or
layout changes. Neither retries every animation frame. A script exception, unsupported field,
invalid source name or prohibited mutation suspends that binding until `refresh()`, compatible
reload or reopening. Other nodes and inventory keep working.

A failed presentation refresh retains the previous valid revision. Compatible IDs/types keep
container state and supported manual overrides. Unchanged targets retain their current
numeric trajectory even when only timing changes; changed targets retarget from the current
value. Old handles become stale; the new callback receives `reload`, not another `open`. Unloading a callback's declaring script also invalidates its callbacks and handles; retaining a previous presentation does not keep invoking that script.

## Calculation helpers

`betamoon.gui:lerp(from, to, t)` returns linear interpolation; finite `t` may extrapolate beyond
0..1. All arguments and the result must be finite. `betamoon.gui:ease(nameOrCurve, t)` samples
the same easing presets/custom Bezier syntax, with finite progress in 0..1.

```lua
local halfway = betamoon.gui:lerp(10, 30, 0.5)
local eased = betamoon.gui:ease("bounce_out", 0.6)
```

## Native access in callbacks

Binding views and GUI event contexts optionally expose `native`. Bindings allow prepared native reads; neither direct access nor `players:withLocal` grants gameplay writes here.
See [Native Interop API](API-Native-Access) for available roots, calls, copies and owned lifetimes.
