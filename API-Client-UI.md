# Client screens

[Lua API](API-Documentation) / [Components and themes](API-UI-Components) / [Prepared and raw drawing](API-UI-Drawing)

`betamoon.client.ui` provides registered screens, reusable components and themes. Screens work from the main
menu as well as in a local single-player world. Registration does not open a screen.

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

## Screen definition

| Field | Values/default |
| --- | --- |
| `key`, `root` | Required canonical key and [node declaration](API-UI-Components#nodes-and-layout). |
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
values and initialize new fields. Invalid refresh keeps the prior usable revision. Owner unload, player/world
replacement or root callback failure closes the owned activation. Closing releases resources and input.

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

Queues are fair by owner: 128 total pending requests, 32 per owner, 16 per activation. Each boundary admits
up to eight callbacks with a 2 ms scheduling budget. An individual trusted Lua callback cannot be preempted;
keep handlers bounded. Navigation holds at most 16 pending operations and 16 history entries, with at most
32 pending/active dialog documents.

Examples: [First screen](https://github.com/OWeinert/BetaMoon/blob/feature/shared-ui-screens/examples/01_beg_33_first_screen.lua), [Reactive form and dialog](https://github.com/OWeinert/BetaMoon/blob/feature/shared-ui-screens/examples/02_int_36_reactive_screen.lua).
