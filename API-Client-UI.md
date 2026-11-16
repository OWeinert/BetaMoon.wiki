# Client screens

[Lua API](API-Documentation) / [Components and themes](API-UI-Components) / [Prepared and raw drawing](API-UI-Drawing)

`betamoon.client.ui` provides registered screens, reusable components and themes. Screens work from the main
menu as well as in a local single-player world. Registration does not open a screen.

For transfer progress backgrounds and colors, use [loading appearance](API-Teleportation#loading-appearance)
on dimension declarations or teleport options.

## Register and open

```lua
local ui = betamoon.client.ui
ui.screens:add {
  key = "mymod:hello",
  root = {
    type = "column", width = 180, gap = 6,
    children = {
      { type = "text", text = "Hello" },
      { type = "button", text = "Close", on = {
        activate = function(ctx) ctx.screen:close() end
      } }
    }
  }
}
local instance, reason = ui.screens:open("mymod:hello")
```

Call opening from a permitted UI event or hotkey. It returns a **queued** instance or `nil, reason`.
Complete layout, resources and custom paint are validated at the next logical client boundary before the
screen acquires input. Check `instance:status()` and `instance:reason()` for asynchronous preparation failure.
An invalid replacement leaves the usable previous screen in place.

| Function | Behavior |
| --- | --- |
| `ui.screens:add(definition)` | Register or replace a definition owned by this script; returns key/context/pauseGame metadata. |
| `ui.screens:get(key)` | Metadata, or nil when unregistered. |
| `ui.screens:getRequired(key)` | Metadata; fails when unregistered. |
| `ui.screens:open(key, options?)` | Queue a new owned root; options contain typed initial `state` and `data`. |
| `ui.screens:current()` | Current root owned by the caller, or nil. |

Unknown fields and invalid values raise errors. Another owner's definition cannot be replaced or opened.
An unsupported native screen, inventory, recovery screen or already managed root refuses a new root with
`screen_busy`. A world-context screen without a healthy local single-player world returns `world_unavailable`.

## Native menu contributions

`ui.menus` attaches an owned registered screen to a supported native menu. Registration alone changes
nothing; keep the handle returned by `activate` and close it when the contribution is no longer needed.
Activation requires the BetaMoon Java agent; engine recovery controls remain available without it.
A page opened from a supported menu returns there when closed, provided its world/player environment is still valid.

```lua
local ui = betamoon.client.ui
ui.screens:add {
  key = "mymod:menu_button",
  root = { type = "button", height = 20, text = "Options",
    on = { activate = function(ctx)
      if ctx.menu:enabled("options") then ctx.menu:action("options") end
    end }
  }
}
ui.menus:add {
  key = "mymod:main_button", target = "minecraft:main",
  screen = "mymod:menu_button", region = "actions"
}
local menu = ui.menus:activate("mymod:main_button")
```

| Function | Behavior |
| --- | --- |
| `ui.menus:add(definition)` | Register/replace owned metadata referencing an owned screen. Returns metadata. |
| `ui.menus:get(key)` | Metadata, or nil when unregistered. |
| `ui.menus:getRequired(key)` | Metadata; fails when unregistered. |
| `ui.menus:activate(key)` | Explicit owned claim; duplicate active claims for the same key are refused. |
| `claim:status()`, `claim:reason()` | `queued`, `active`, `suspended`, `refused`, or `closed`; optional reason. |
| `claim:instance()` | Prepared active attached screen instance, or nil. |
| `claim:close()` | Immediately releases input/replacement eligibility, then disposes at the logical boundary. |

Definitions require `key`, `target`, and `screen`. Additive `region` is `actions` (default) or `footer`.
`before`/`after` contain up to 32 contribution keys in the same target/region. Unconstrained entries sort by
canonical key; unknown anchors refuse the affected contribution. Regions avoid native controls and reserve
engine recovery content. Multiple entries divide the region in order; insufficient space gives `region_capacity`.
Use a shared scroll node inside a region for longer content.

`replace = true` selects `content`, with optional integer `priority` from -10000 to 10000 (default zero).
Replacements support main/pause menus. Higher priority wins; ties sort by canonical key. A replacement
suppresses native controls only after a usable rendered frame. Failure, close or unload restores native UI
or the next eligible replacement. Covered replacements retain bounded local state while this native menu
instance exists; their transient dialogs/actions are dismissed. Leaving the menu disposes attached instances;
requested claims return to `queued` and can attach on the next visit. Changing contribution metadata rebuilds
its attached instance. After fixing a refused document, close/reactivate its claim to retry. Shared host limits include retained documents and virtual rows.

| Target | Typed `ctx.menu:action(name)` commands |
| --- | --- |
| `minecraft:main` | `options`, `worlds`, `multiplayer`, `texture_packs`, `quit` |
| `minecraft:pause` | `options`, `disconnect`, `resume`, `achievements`, `statistics` |
| `minecraft:options` | `back`, `controls`, `video` |
| `minecraft:world_select` | `back`, `play`, `delete`, `create`, `rename` |
| `betamoon:world_create` | `back`, `create` |

Commands use the native button flow and recheck availability at dispatch. `ctx.menu:enabled(name)` reads
current availability; `ctx.menu:action(name)` returns an action ticket or nil/reason through the same deferred
client-action rules as screen requests. The menu context expires with its callback. Contributions may open
ordinary full pages with `ui.screens:open`; attached `push`/`replace` navigation returns
`attached_navigation_unavailable`. Dialogs/popovers remain in the native menu's shared scene.
Unsupported modded subclasses and protected recovery/binding screens retain their native interface.
Engine Scripts/update recovery content remains above custom replacements.

## Player inventory presentation

`ui.inventories` customizes the native player inventory in a local single-player world. The Java agent is
required for activation. Registration alone changes nothing. Native container identities, recipes, armor
rules, left/right/shift clicks, cursor stacks, outside drops and close behavior stay with Minecraft.
Inventory subclasses supplied by other mods retain their own presentation.

```lua
local ui = betamoon.client.ui
ui.inventories:add {
  key = "mymod:inventory",
  panel = { width = 200, height = 200 },
  groups = { hotbar = { x = 12, y = 178 } },
  background = "panel", preview = { visible = false }
}
local claim = ui.inventories:activate("mymod:inventory")
```

| Function | Behavior |
| --- | --- |
| `ui.inventories:add(definition)` | Register/replace owned metadata; returns key, priority and optional screen. |
| `ui.inventories:get(key)` | Metadata or nil when unregistered. |
| `ui.inventories:getRequired(key)` | Metadata; errors when unregistered. |
| `ui.inventories:activate(key)` | Request an owned presentation claim. |
| `claim:status()` | queued, active, suspended, refused or closed. |
| `claim:reason()` | Optional suspension/refusal reason. |
| `claim:instance()` | Attached registered-screen instance, or nil for a layout-only profile. |
| `claim:close()` | Revoke eligibility immediately; restore owned geometry at the next paint boundary. |

| Definition field | Values and defaults |
| --- | --- |
| `key` | Required canonical owned key. |
| `screen` | Optional owned registered screen for controls, state, resources, dialogs and declared actions. |
| `priority` | Integer -10000..10000; default zero. Higher wins, then canonical key. |
| `panel` | Optional integer width/height, 36..4096; omitted dimensions retain native size. Centered by Minecraft. |
| `groups` | Panel-local first item `{x,y}` for output, crafting, armor, storage or hotbar. Native spacing is 18 pixels. |
| `positions` | Individual panel-local item positions keyed by semantic ID, such as `hotbar/1`; override groups. |
| `background` | panel (default), native or none. Native artwork requires the original 176x166 panel and slot positions. |
| `backgroundImage` | Optional prepared image/drawable resource name from screen. |
| `slotFrames` | Default true, or false with native artwork. |
| `craftingLabel` | Default true; follows the crafting group. |
| `preview` | visible (default true), x/y (21/15), width/height (60/60, range 1..256). |

Semantic IDs use one-based indices: `output/1`, `crafting/1`..`4` (two columns), `armor/1`..`4` (top to bottom),
`storage/1`..`27` (nine columns), `hotbar/1`..`9`. Item rectangles are 16x16; native hit regions are 18x18 and
include a one-pixel margin. Coordinates must be integers, at least one, and all hit regions must fit the panel
without overlap. An invalid layout refuses without changing items. A panel that does not fit the viewport
suspends with `viewport_capacity` and can resume after resize.

An attached screen's callbacks and bindings receive `ctx.inventory:layout()`: a read-only detached snapshot containing
global `panel`, panel-local `preview`, `slots` and `displayed`. Each rectangle has x/y/width/height; each slot
also has id/group/index. Reusable component callbacks can read this snapshot too. The method expires with
its callback; its detached result stays readable. Unchanged layout publications are shared across bindings.
Bindings that read the layout refresh when its published geometry/displayed state changes, including resize.
Authored content uses the screen viewport;
use the published panel geometry to position it. Content paints below native items, dialogs above items and
below the native cursor stack. Inventory hosts support `native_inventory` and `native_items` requirements.

The first complete displayed frame makes a claim active. Covered claims retain bounded document state;
their dialogs/actions are dismissed. Fault, close or unload revokes custom input immediately. Geometry is
restored before the next native frame; slot clicks wait for matching displayed geometry. Escape exits through
Minecraft unless a modal layer closes first. Focused text controls may consume the inventory hotkey.
Leaving the native inventory releases attached documents and returns requested claims to queued. Reopening
creates fresh document state. Foreign geometry edits produce `geometry_conflict`; only still-owned values
are restored. Close/reactivate a refused claim after correcting its definition.

Limits: 128 registered profiles; 32 requested claims globally and eight per owner. Attached documents share
the host's element/row limits. Native slot scaling, rotation and inventory-rule changes are outside this API.

## HUDs and crosshairs

`ui.huds` composes registered screens over gameplay or explicitly selected menu contexts. A HUD can add
content, hide native parts, replace native parts, or combine those choices. Register the owned screens first;
registration alone acquires no rendering or input. Activation requires the BetaMoon Java agent.

```lua
local ui = betamoon.client.ui
ui.screens:add {
  key = "mymod:status",
  root = { type = "text", anchorX = 0, anchorY = 0, x = 8, y = 8,
    bind = function(view)
      local snapshot = view.hud:snapshot()
      return { text = "Health " .. tostring(snapshot.player.health) }
    end
  }
}
ui.components:add {
  key = "mymod:dot", size = { width = 8, height = 8 },
  paint = function(view)
    return {{ op = "rect", x = 3, y = 3, width = 2, height = 2, color = "#FFFFFF" }}
  end
}
ui.screens:add { key = "mymod:reticle", root = { component = "mymod:dot" } }
ui.huds:add {
  key = "mymod:status_hud", screen = "mymod:status", safeArea = false,
  nativeParts = { crosshair = { replace = "mymod:reticle" } }
}
local claim = ui.huds:activate("mymod:status_hud")
```

Call activation from an allowed owner event/UI callback. Keep the returned claim to inspect or close it.

| Function | Behavior |
| --- | --- |
| `ui.huds:add(definition)` | Register/replace owned metadata; returns key, optional screen, priority and interactive flag. |
| `ui.huds:get(key)` | Metadata, or nil when unregistered. |
| `ui.huds:getRequired(key)` | Metadata; fails when unregistered. |
| `ui.huds:activate(key)` | Request an owned HUD; only one activation per definition. |
| `ui.huds:partCapabilities()` | Detached per-part hide/replace/modify/layout support and per-operation refusal reasons. |
| `ui.huds:capabilities()` | Read-only table of current native-hook support for each part. Unsupported shapes preserve native presentation. |
| `claim:status()`, `claim:reason()` | Overall queued/active/suspended/refused/closed status and optional explanation. Active can mean additive content while a native claim is unavailable. |
| `claim:parts()` | Read-only detached per-part status: queued, hidden, replaced, covered, unavailable, suspended, failed or closed. Unavailable explains `native_hook_unavailable` or `not_rendered`. |
| `claim:instance(part?)` | Owned screen instance; omit part for additive content. Nil when that document is unavailable or covered. Use ordinary instance data/actions. |
| `claim:close()` | Revoke its native/additive contributions and cursor immediately; presentation resources are disposed at the next logical boundary. |

Definitions accept `key`, optional additive `screen`, `priority` (-10000..10000, default zero), `nativeParts`,
`visibility`, `layer`, `safeArea`, `interactive` and `regions`. At least an additive screen or native claim is required.
Each native entry chooses exactly `{hide=true}` or `{replace="owned:screen"}`. Parts are `crosshair`, `hotbar`,
`health`, `armor`, `breath` and `chat`. Replacements are passive full-viewport documents. Additive content
paints by ascending priority then activation order; replacements select highest priority then latest
activation. Hides combine independently. A selected replacement must prepare and paint successfully before
native presentation is suppressed. Closing its owner or a drawing failure restores native fallback.

Visibility defaults to `{contexts={"gameplay"}, debug=true, hideGui=false, behindMenus=true}`.
Player HUDs remain behind ordinary in-world menus, including pause, so native menu backgrounds dim them.
Set `behindMenus=false` for exact context-only visibility. `layer="auto"` (default) uses this world layer
in a world and foreground for explicitly requested worldless menus. `layer="world"` requires a world;
`layer="overlay"` explicitly paints additive content above supported menus. Native replacements always
paint with the native HUD. Background HUDs receive no menu input; protected controls remain protected. Contexts also include `chat`,
`inventory`, `pause` and `menu`. Gameplay contexts require a healthy local single-player world/player.
Explicit menu visibility supports the main/world-selection/world-creation menus and managed script screens;
protected controls, options, recovery and unsupported screens stay ineligible. `debug=false` hides the HUD
with the debug display; `hideGui=true` permits additive content when Minecraft's Hide GUI is enabled.
Native replacements run only when the corresponding native part is rendered. Breath follows the active
fluid air-display policy; crosshair presentation does not change targeting. Native visual effects and
achievement notifications retain their behavior.

With `safeArea=true` (default), additive content uses the largest available rectangle after reserving native
chat/hotbar, achievement/notification and recovery areas. It suspends if no space remains. Set false for
full-viewport layout. HUD callbacks and bindings receive `ctx.hud.key` and
`ctx.hud:snapshot()`: read-only detached `context`, `worldAvailable`, `hideGui`, `debug`, logical `viewport`,
`safeArea`, and optional `player` observations. Player fields are `health`, `armor`, `air`, one-based
`selectedSlot`, `onGround`, `x/y/z` and `motionX/motionY/motionZ`. Snapshot methods expire with the callback;
copied values remain readable. Bindings and prepared painting observe logical snapshot changes. Gameplay
mutation still requires a declared action with fresh authority.

Player snapshots also include native display capacities (health/armor 20, air 300), previous health,
damage-flash ticks, survival-stat/breath visibility and nine explicit hotbar summaries. Capacities describe
presentation; they do not change gameplay maximum health. Item summaries contain slot, presence and,
when occupied, ID, damage, count, maximum damage and pickup ticks; no native stack is exposed.

Use focused `ctx.hud:stats()`, `:hotbar()` and `:layout()` reads when unrelated player movement should not
refresh a binding. Stats are empty without a healthy player; hotbar slots remain explicit. `layout()`
returns revision, viewport, reservations and named native part body/ink/effective bounds in logical pixels.
`available` and native visibility conditions are separate; chat presence is not inferred from its bounds.
Snapshot `layer` and `behindMenu` report the resolved additive placement. Scoped methods expire after the
callback; detached returned records stay readable.

### Interactive HUD regions

Set `interactive=true` and supply 1..32 local/exported element IDs in `regions` on an additive screen.
Only those regions receive pointer input or keyboard traversal, using displayed transforms and clipping.
Compatible native cursor screens enable eligible regions automatically; unhandled input continues to that
native screen. Multiple HUDs receive input in reverse paint order. Passive content never captures input.

| Claim method | Behavior |
| --- | --- |
| `claim:inputAvailable()` | Whether its painted regions can currently receive input. |
| `claim:enterCursorMode()` | Explicit gameplay request; returns true or false plus a reason. Call from an input action or permitted UI event. |
| `claim:leaveCursorMode()` | Release the gameplay cursor token owned by this claim. |
| `claim:isCursorMode()` | Whether this claim owns that token. |

One claim owns gameplay cursor mode at a time; other eligible interactive HUD regions can participate.
It captures look, world actions, movement and inventory shortcuts, reconciles held inputs, and preserves
unrelated input contexts. Escape dismisses an owned modal before leaving cursor mode. Focus loss, screen,
world/player replacement, claim close, definition replacement, failure and owner unload release ownership.
Cursor refusal reasons are `not_ready`, `not_interactive`, `native_cursor_available`, `cursor_busy`,
`mouse_unavailable`, `client_unfocused` and `capture_capacity`. Native cursor screens need no gameplay token.
There are 128 HUD definitions, 16 active claims globally and four active claims per owner.

## Client notifications

`ui.notifications` shows registered screen content in corner stacks, in supported menus and gameplay.
Register the owned screen and its notification template, then show detached data from an allowed owner
event/UI callback. The BetaMoon Java agent and a ready logical client boundary are required.

```lua
local ui = betamoon.client.ui
ui.screens:add {
  key = "mymod:notice_content",
  data = { message = { type = "string", default = "" } },
  root = { type = "text", width = 140,
    bind = function(view) return { text = view.data:get("message") } end
  }
}
ui.notifications:add { key = "mymod:notice", screen = "mymod:notice_content" }
local notice, reason = ui.notifications:show("mymod:notice", {
  data = { message = "Settings saved" }, duration = 5, dedupKey = "settings_saved"
})
if notice then notice:update { data = { message = "Settings updated" } } end
```

| Function | Behavior |
| --- | --- |
| `ui.notifications:add(definition)` | Register/replace an owned template; returns key, screen, dimensions, corner and interactive flag. |
| `ui.notifications:get(key)` | Template metadata, or nil when unregistered. |
| `ui.notifications:getRequired(key)` | Metadata; fails when unregistered. |
| `ui.notifications:show(key, options?)` | Return a queued owned handle or nil plus an admission reason. Matching live owner/template/dedup keys reuse the notification ID. |
| `notice:status()`, `notice:reason()` | queued/visible/exiting/dismissed/expired/cancelled/failed, and optional explanation. Queued includes preparation before its first successful paint. |
| `notice:update(options?)` | Validate and apply an atomic typed patch; return true or false plus an admission reason. Omitted options preserve current values. |
| `notice:dismiss()` | Revoke input and pending intents immediately; a displayed notification finishes a short exit transition. |
| `notice:instance()` | Prepared owned screen instance, including while awaiting its first paint; nil when unavailable, exiting or terminal. |
| `notice:inputAvailable()` | Whether its declared regions can currently receive input. |
| `notice:enterCursorMode()`, `notice:leaveCursorMode()`, `notice:isCursorMode()` | The same explicit gameplay cursor ownership as HUD claims; ended notifications return `inactive` when entering. |

Definitions accept `key`, owned registered `screen`, `width` (80..512, default 160), `height` (20..256,
default 40), `corner` (default `top_right`), optional `interactive` and `regions`. Corners are `top_left`,
`top_right`, `bottom_left` and `bottom_right`. Content uses ordinary components, themes and prepared/raw
drawing. Columns narrow to fit the viewport; entries without enough room wait. Native achievements, chat,
hotbar, debug and recovery areas retain their space. Notifications paint above additive HUD content without
using a public HUD activation quota.

| Show/update option | Behavior |
| --- | --- |
| `data` | Fields from the registered screen's typed data schema. A handle update merges a patch into its detached show/update data. |
| `duration` | 0.5..60 seconds, default five; rounded to milliseconds. Visible lifetime starts after successful presentation. |
| `corner` | Override the template/current corner. Moving an allocated entry checks waiting capacity before changing its old placement. |
| `urgency` | `low`, `normal` (default), `high`; available as presentation metadata and does not bypass fair admission. |
| `lifetime` | `client` (default) or `world`. Immutable after showing; world-bound entries require a healthy local world/player and cancel on world/player replacement. |
| `dedupKey` | Optional 1..160-character key scoped to this owner/template. Immutable after showing. |
| `restartDuration` | Defaults true for show/dedup and false for handle updates. Choose whether an update restarts visible lifetime. |
| `pauseOnHover`, `pauseOnFocus` | Default false. Pause expiry while hovered/focused in an available interaction host. |

There are 128 templates and at most 128 waiting entries globally/32 per owner, plus 12 allocated presentation
slots: three per corner and six per owner. An allocated slot can still report queued until it can paint.
Admission preserves each owner's FIFO order and rotates contending owners. Existing placements stay stable.
Detached data is bounded to 16 KiB of text/1024 values per entry, 512 KiB estimated storage per owner and
4 MiB overall. Invalid options/data raise errors without changing an existing notification. Ordinary
show refusals include `client_unavailable`, `client_resources_unavailable`, `render_hook_unavailable`,
`world_unavailable`, `queue_capacity`, `data_capacity`,
`owner_expired`, `definition_changed` and `identity_changed`. Updates can also return `inactive`.
Replacing template metadata affects future shows; an existing live dedup entry retains its template snapshot
and returns `definition_changed` for a new registration. Dismiss it or choose a new dedup key.

Client-scoped show/update data survives entering/leaving worlds by rebuilding its presentation. Screen
instance state/data remains transient; use the notification handle's update operation for values that must
survive those rebuilds. Owner unload cancels queued/displayed entries and their actions/transitions.
Hidden or unavailable presentation pauses expiry. Protected/unsupported screens suspend script notifications;
engine recovery messages use their own presentation and capacity. Native achievement behavior is preserved.

Notification callbacks, bindings and prepared painting expose `ctx.notification:snapshot()`: read-only,
detached `id`, template `key`, `corner` and `urgency`. Snapshot methods expire with their callback; copied
values remain readable. Bindings observe metadata changes; animation/expiry needs no per-frame Lua callback.

Templates are passive by default. Interactive templates declare 1..32 local/exported `regions`. Actions work
in supported native cursor screens or explicit owned gameplay cursor mode; ordinary gameplay notifications
do not capture look/attack input. The shared region, focus, modal dismissal and held-input rules described
for HUDs apply. Exit/dismissal/failure and unload release input and cancel pending intents before disposal.

## Screen definition

| Field | Values/default |
| --- | --- |
| `key`, `root` | Required canonical key and [node declaration](API-UI-Components#nodes-and-layout). |
| `displayName` | Optional plain-text label, 1–128 characters; defaults to the canonical key. Returned by screen registration/lookup metadata. |
| `worldTransition` | `"close"` (default), or `{replace="owned:screen",state={...},data={...}}` for a fresh standalone replacement after a healthy local world/player change. |
| `context` | `client` (default) or `world`; world roots close when their environment becomes unavailable. |
| `pauseGame` | Boolean, false by default; root screen pause policy when a world exists. |
| `state`, `data` | [Typed field schemas](API-UI-Components#typed-fields). Detached local state and published data. |
| `theme` | `menu` (default), `minimal`, `container_legacy`, or a registered theme key. |
| `resources` | [Prepared images, fonts and graphics resources](API-UI-Drawing#resources). |
| `actions` | Named action declarations below; at most 32. |
| `on` | Optional `open`, `refresh`, `update`, `close` callbacks, each `(ctx, event)`. |
| `updateInterval` | Logical ticks between explicit update callbacks, 1..1200; default 1. |
| `requires` | Required capabilities; a requirement never grants execution authority. |

`on.open` runs once on activation. Compatible refresh preserves state, local component state, eligible focus,
textbox drafts and animation tracks; it emits `refresh` rather than `open`. Changed schemas retain compatible
values and initialize new fields. Invalid refresh keeps the prior usable revision. Owner unload and root
callback failure close the activation. World/player replacement closes it by default; `worldTransition`
can request the fresh replacement below. Closing releases resources and input.

### World transitions

Use `worldTransition={replace="example:game_screen",state={...},data={...}}` to choose a fresh standalone page
after entry into a healthy local world, world change or player replacement. The target belongs to the same
script; it can be declared later. Initial values are detached at declaration and validated against the
target's current schemas. Omitted fields use target defaults. The old page's models, widget drafts, history,
dialogs, native views and pending actions do not transfer.

The old activation closes first. Replacement prepares at the next logical boundary and receives current
world/player access. Self-key replacement is permitted and runs once per observed environment change.
Explicit close, owner unload, disconnect/death and native/protected screen replacement take precedence.
Missing, foreign-owned or invalid targets leave native fallback and report a UI diagnostic.

This policy applies to owned standalone handoffs; attached menu/inventory/container/HUD/notification content
keeps its host's lifetime. It does not reopen a page previously closed by unrelated native navigation.
Registration/lookup metadata exposes `worldTransition`; replacement state/data records are read-only.

## State, data and bindings

`instance.state` and `instance.data` expose `:get(name)`, `:snapshot()`, `:set(name, value)` and `:set(changes)`.
Values are detached; snapshots are read-only. Queued and closed instances cannot read or publish model values.
Initial options are applied before the first component build and prepared frame.

In a binding, use `view.state:get(name)` and `view.data:get(name)`. Return a partial property record;
component bindings may return `{props = {...}}`. Reads establish dependencies. Bindings run on changes,
never during ordinary painting. [Animation methods](API-GUI-Presentation) use the existing element
handle operations; `instance:element(id)` expires on visual revision replacement. Callback-local `ctx.gui:element(id)`
uses local component IDs and explicit exports. Visibility and transforms affect painting and hit testing together.

UI events receive `ctx.screen`, local `ctx.state`, root `ctx.data`, `ctx.props`, `ctx.gui` and scoped `ctx.native`.
`ctx.state:get/set` accesses the current component's state; root/caller-owned nodes access screen state.
`ctx.data` also supports `snapshot()` and record publication. Foreign component owners can read root data;
only its owner can publish it. UI handlers may change local UI state and request declared actions. They do not
gain gameplay mutation. Binding/build/paint/template callbacks are read-only. Failed semantic handlers roll back
local state and queued element changes, disable the failed scope and report the failure.

World/player facades are available when the current environment supports them. Read native data in permitted
update/query contexts and publish detached data. Do not keep scoped native objects in state or data.
[Native Interop API](API-Native-Access) restrictions remain in effect.

## Navigation and dialogs

| Instance operation | Behavior |
| --- | --- |
| `:status()` | `queued`, `prepared`, `active`, `closed`, `failed`, or `cancelled`. |
| `:reason()` | Optional terminal reason. |
| `:close()` | Boolean: first close accepted; immediately revokes input/actions, then disposes at the boundary. |
| `:push(key, options?)` | Queue an owned successor and save compatible detached history; returns instance or nil/reason. |
| `:replace(key, options?)` | Queue an owned successor without adding history. |
| `:back()` | Boolean: restore an eligible predecessor; close when no predecessor remains. |
| `:dialog(key, options?)` | Queue an owned modal document in the same native screen; returns instance or nil/reason. |
| `:popover(key, anchor, options?)` | Queue an owned document beside a visible local/exported element ID; returns instance or nil/reason. |
| `:element(id)` | Local/exported element handle with set/animate/override/clearOverride/cancel/finish/refresh/get/target. |

History contains detached values and eligible focus IDs. It is discarded across environment/owner changes.
Dialogs have independent state, data, actions and resource lifetimes. Modal focus stays in the top layer;
Escape closes it and restores an eligible opener. Closing a parent closes its descendants. Dialogs can open
nested dialogs and close/back; push/replace returns `dialog_navigation_unavailable`. They share the root's
pause policy. Native screen replacement always wins over queued scripted navigation.

Popovers share dialog ownership, action authority and the 32-document limit. Their content fits the viewport,
appearing below the anchor when space permits and above it otherwise. They trap focus without dimming the
screen. Escape, an outside click or Tab dismisses them; Tab continues to the next control. Closing restores
an eligible opener. Hiding, removing or retiring the anchor closes its popover. A missing anchor raises an
error; an anchor that becomes unavailable during activation cannot acquire input.

## Declared actions

```lua
-- Field inside a screen definition:
actions = {
  apply = {
    scope = "client", payload = { enabled = { type = "boolean", default = false } },
    handler = function(ctx, payload)
      ctx.data:set("enabled", payload.enabled)
      return { applied = true }
    end
  }
}
```

Use `instance:request(name, payload?)` or `ctx.screen:request(...)`. Payloads are strictly normalized and
copied on submission. A declared action returns a ticket, or `nil, reason` at admission. Unknown actions and
invalid payloads raise errors. The example assumes a boolean `enabled` field in the screen's data schema.

- `client`: fresh client action context at the logical client boundary, including worldless screens; no gameplay writes.
- `world`: fresh current world/player context at a logical world tick; refuses `world_unavailable` or `world_paused`.
- `player_data`: reserved; requests return `player_data_unavailable`.

Tickets expose numeric `id`, `:status()`, `:reason()`, `:result()`. Status is `queued`, `running`, `succeeded`,
`refused`, `failed`, or `cancelled`. Results are detached/read-only and nil until success. Close, reload,
environment change and stale activation revisions cancel pending work. Requests from a failed callback or
an unloaded component owner are cancelled with `origin_expired`. A callback's requests become eligible only
after that callback and its GUI command batch complete validation. A rejected command batch cancels its
callback's requests too. Requests made by an action callback wait for a later dispatch
boundary; if that action fails, its follow-up requests are cancelled too.

Queues are shared across standalone screens, menu/inventory content, HUDs and notifications, and are fair by
owner: 128 total pending requests, 32 per owner, 16 per activation. Each logical client/world boundary admits
up to eight callbacks with a 2 ms scheduling budget. An individual trusted Lua callback cannot be preempted;
keep handlers bounded. Navigation holds at most 16 pending operations and 16 history entries, with at most
32 pending/active dialog documents.

Unavailable or failed attached presentations refuse actions with `presentation_unavailable`. Exiting
notifications cannot submit or dispatch actions; closing one host releases only its pending requests.

Examples: [First screen](https://github.com/OWeinert/BetaMoon/blob/feature/shared-ui-screens/examples/01_beg_33_first_screen.lua), [Reactive form and dialog](https://github.com/OWeinert/BetaMoon/blob/feature/shared-ui-screens/examples/02_int_36_reactive_screen.lua).

## Icon meters

`type="iconmeter"` is a passive shared control for repeated heart, shield, bubble or custom icons.
Use `value`, `minimum` (0), `maximum` (10), positive `unitsPerIcon` (1), and `maxIcons` (1..256, default 256).
Capacity is rounded up; display clamps values without changing the domain maximum. An odd final capacity
uses a partial icon. `columns=0`/omitted makes one row; positive columns wrap. `fillOrder` selects
left_to_right/right_to_left/top_to_bottom/bottom_to_top. `iconWidth/iconHeight/pitchX/pitchY=0` use skin
metrics; explicit dimensions are 1..256 and pitch 1..512, allowing nine-pixel icons at eight-pixel pitch.

`skin` is required: `minecraft:hearts`, `minecraft:armor`, `minecraft:air`, or a local `resources.iconSkins`
name. Native skins borrow the current pack atlas without color-keying pixels. `partialMode="clip"` (default)
clips full artwork; `"steps"` selects the greatest prepared fraction no greater than the current fill.
`referenceValue` optionally draws a comparison layer. Value-driven meters are portable; the explicit live source described below requires HUD observations.

```lua
return {type="iconmeter", skin="minecraft:hearts", minimum=0, maximum=20,
 value=7, unitsPerIcon=2, maxIcons=10, partialMode="steps"}
```

Custom `resources.iconSkins` records accept iconWidth/iconHeight/pitchX/pitchY, optional empty, required
full, ordered partials `{{fraction=0.5,drawable="half"}}`, optional reference `{full="previous",partials={...}}`,
flashEmpty and tints `{empty=...,fill=...,reference=...}`. Artwork names refer to prepared drawables/images
in that resource set. At most 32 unique increasing fractions in (0,1) are allowed. Bad resources/ranges
reject the candidate before replacing usable content. Themes/templates and shared transforms/clips apply;
portable icon meters also work inside retained containers.


## Passive item displays

`type="item"` renders a cosmetic item through the native item renderer. It requires a host with
`native_items`. Use `item={id=267,damage=80,count=12}` with a registered item ID; damage defaults to 0
and count to 1. Omitting both item and source paints an empty display. Descriptor damage/count are
integers in 0..32767 and 1..32767. Native item models and the active texture pack are respected.

In HUD documents, `source={hotbarSlot=1}` reads one of the nine observed slots instead. This requires
`hud_observation`; source and item are mutually exclusive. `showCount`, `showDurability` and
`pickupAnimation` default to true. Pickup motion affects the item illustration, while overlays remain
stable. Shared bounds, transforms, clipping and opacity apply (fractional item opacity requires native
texture-combine support). This passive control cannot transfer items or change selected slots.

```lua
return {type="item", width=16, height=16, source={hotbarSlot=1}, showCount=true}
```


## Move and scale native HUD parts

Each nativeParts entry chooses exactly one of hide, replace or modify. Geometry modification supports
crosshair, hotbar, health, armor and breath; chat reports unsupported_operation. Native artwork, health
flash/jitter, fluid policy, selected-slot frame and hotbar item/count/animation behavior are preserved.

```lua
nativeParts={
  health={modify={offsetX=8, offsetY=-20, scale=1.5}},
  hotbar={modify={mode="anchor", anchorX=0, anchorY=1, x=8, y=-8, scale=0.75}}
}
```

Offset mode is the default, with offsetX/offsetY=0. Anchor mode uses
left=round((viewportWidth-scaledBodyWidth)*anchorX+x), and similarly for top. It accepts x/y and
anchorX/anchorY (default 0). Fields belonging to the other mode are rejected. Scale is finite 0.25..4;
offsets/x/y are finite -16384..16384, anchors 0..1. One highest-priority/latest modify-or-replace request
wins; transforms never accumulate across profiles. Independent hides still suppress native drawing.
Closing the winner restores the next eligible presentation; closing the final claim restores native output.
Use partCapabilities() for independent hide/replace/modify support and reasons; parts() reports modified
only when a native draw actually used the modifier. Missing modifier support leaves native output intact.


## Built-in player HUD components

Five engine-owned components are available through ordinary component nodes. All require the
hud_observation service provided by HUD documents; the hotbar also requires native_items. They only
read player presentation data and never change health, inventory or aim. Each exports bounds.

| Component | Props and behavior |
| --- | --- |
| betamoon:hud/health | presentation="icons" or "bar" (default icons), optional skin, nativeEffects=true; health and native previous-health flash/jitter. |
| betamoon:hud/armor | Same stat props; native armor visibility and right-to-left icons. |
| betamoon:hud/breath | Same stat props; effective fluid visibility, full/popping bubbles. |
| betamoon:hud/hotbar | layout="horizontal" (default), "vertical" or "grid"; columns=3 (1..9, grid), showFrame/showCount/showDurability/pickupAnimation=true. Nine stable passive item views and observed selection. |
| betamoon:hud/crosshair | image="" selects the native inverted reticle; size=16 (1..1024). An explicit packaged image uses ordinary image painting. |

Stat icon props also accept columns (0 for one row), iconWidth/iconHeight (0 for skin dimensions),
pitchX/pitchY (0 for skin pitch). Bar width/height default to 81/9. A custom skin name resolves in the
consuming screen's resources.iconSkins. Native effects use native ten-cell capacity/units but permit
alternate art and cell geometry; nativeEffects=false uses the ordinary bound value display.
Health/player HUDs suspend on death and restore native fallback through the existing host policy.

```lua
-- A replacement screen; reference it from nativeParts.health.replace.
betamoon.client.ui.screens:add{key="my:hud-health", root={
  component="betamoon:hud/health", id="health", anchorX=0, anchorY=1, x=8, y=-32,
  props={presentation="icons", nativeEffects=true}
}}
```

The shared iconmeter can opt into hudSource="health"/"armor"/"breath" in a HUD host. Native effects
require minimum=0, ten cells, maximum=20 and unitsPerIcon=2 (health/armor), or maximum=300 and
unitsPerIcon=30 (breath). Generic value-driven meters remain portable. Ordinary image controls accept
nativeSprite="minecraft:crosshair", "minecraft:hotbar", "minecraft:hotbar-cell" or
"minecraft:hotbar-selection", exclusively with image; explicit width/height control their display size.
These sprite aliases borrow the active pack and are also usable outside live HUD components.


## Effective HUD bounds and shared work limits

A replacement may name a local or exported bounds element:

```lua
nativeParts={hotbar={replace="my:grid-hotbar", bounds="bar.bounds"}}
```

For a root component id="bar", the built-in bounds export is bar.bounds. Missing IDs reject candidate
preparation. Without bounds, the original native footprint remains the conservative reference.
ctx.hud:layout().parts.hotbar.body/ink always retain native reference geometry; effective.body/ink
reflect the selected native modifier or prepared replacement, and source identifies its origin. Known
native overhang is included. Independent hides remove the native reservation. Replacement documents
use viewport coordinates, so they do not reserve their own safe area. Completed geometry is published
at the next logical binding boundary; layout publication never re-enters bindings to chase a fixed point.
Anchor a replacement to the stable body reference and companions to effective geometry.

```lua
bind=function(ctx)
  local body=ctx.hud:layout().parts.hotbar.effective.body
  return {x=body.x+body.width+4, y=body.y}
end
```

HUD documents share 4096 admitted icon quads, 64 item views and 32 item views per consuming script owner,
including native replacements, notifications and realized collection rows. Icon admission reserves the
authored maxIcons times three possible skin layers; value/maximum changes must stay within that bound.
Bindings/overrides cannot raise maxIcons beyond its authored value; refresh the definition to raise the
reservation. Empty item views reserve one item because their source may later become occupied.
Candidate refreshes share their document's reservation envelope, rather than acquiring a fresh host quota.
Failed or closed candidates release reservations; existing usable content remains available on refusal.
