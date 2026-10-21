# Sound events and local playback

[Lua API](API-Documentation) / Audio

Use sound assets for clips, sound events for reusable choices/defaults, and `betamoon.audio:play` for local one-shot effects.

## betamoon.stepSounds:add(definition)

Register a sound-event-backed step sound during script initialization, after its sound event. Pass the returned
reference, its key, or a [vanilla step-sound name](API-Minecraft-Constants#betamoonmcstepsounds) to a block's
`stepSound` field. The registered event is used for native walking, placement, hit, and break sound calls; this
API uses one event for all four calls. Positional playback requires mono OGG or WAV clips.

```lua
local crunchClip = betamoon.assets.sounds:add {
    key = "mymod:block/crystal/crunch",
    path = "sounds/crystal_crunch.wav"
}
local crunchEvent = betamoon.soundEvents:add {
    key = "mymod:block/crystal/crunch",
    sound = crunchClip
}
local crunch = betamoon.stepSounds:add {
    key = "mymod:step_sound/crystal",
    event = crunchEvent,
    volume = 1,
    pitch = 1
}
betamoon.blocks:add {
    id = 200, key = "mymod:block/crystal", material = "glass", stepSound = crunch
}
```

| Field | Meaning |
| --- | --- |
| `key` | Required namespaced step-sound key; the declaring script owns it. |
| `event` | Required registered sound-event reference or key. |
| `volume` | Optional step-sound volume above 0 and at most 4, default 1. Walking, placement, hit and break apply their own scaling; event gain also applies. |
| `pitch` | Optional step-sound pitch above 0.01 and at most 4, default 1; event pitch also applies. |

`betamoon.stepSounds:get(key)` returns a custom reference or a vanilla name, or `nil` when missing.
`getRequired(key)` raises an error when missing. Custom references expose read-only `key` and `owner` fields.
Repeated lookups of one custom step sound return the same reference, including after a compatible script reload,
so those references compare equal with `==`. Vanilla lookups return their native name string.
Changing a step sound's `volume` or `pitch` requires a restart. Its sound event, clips and playback settings can
change through the sound asset and event APIs during reload. Step-sound registration requires the
[BetaMoon Java agent](Install-Instructions#java-agent).
The [material and step sound example](https://github.com/OWeinert/BetaMoon/tree/feature/0.11-pre-1.0/examples/02_int_35_material_and_step_sound)
packages a sound clip and compares a custom step sound with a vanilla one.

## Register a sound event

`betamoon.soundEvents:add(definition)` → sound event reference

Declare events in `modInit()` or `modReload()` after their sound assets.

```lua
local tap = betamoon.soundEvents:add {
    key = "mymod:block/machine/tap",
    clips = {
        { sound = "mymod:block/machine/click", weight = 2 },
        { sound = "mymod/sounds/alternate.wav", weight = 1 }
    },
    volume = 0.6,
    pitch = { min = 0.95, max = 1.05 },
    range = 24
}
```

### Field definitions

| Field | Type | Meaning |
| --- | --- | --- |
| `key` | string | Required exact lowercase `namespace:path` key. |
| `sound` | sound reference/key/path | Single clip. Supply exactly one of `sound` or `clips`. |
| `clips` | list of tables | 1–256 alternatives, each containing `sound` and optional `weight`. |
| `volume` | number | Gain in 0–1, default 1. |
| `pitch` | number or `{ min, max }` | Fixed pitch or uniform random range, 0.01–4; defaults to 1. Missing range endpoints default to 1. |
| `range` | number | Positional fade distance in blocks, 0.01–1024; default 16. |

A clip's `sound` accepts a [sound asset](API-Assets), its exact key, or a relative OGG/WAV path. Weights default to 1 and must be in 0.000001–1,000,000. Each play selects one clip by its relative weight. A pitch range requires `min <= max`.

The first clip above must already be registered as a sound asset. For one clip, use `sound = click` instead of `clips`. Packs replace clip files; event selection and defaults stay in the script.

## Sound-event lookup

- `betamoon.soundEvents:get(key)` returns a reference or `nil` when absent.
- `betamoon.soundEvents:getRequired(key)` returns a reference or raises an error when absent.
`find(query)`, `first(query)`, and `one(query)` accept `key`, `owner`, and `enabled`; `find` returns the normal result
list with `overrideAll`.

## Sound-event reference

References are live views with `key`, `owner`, `exists`, `enabled`, `clips`, `volume`, `pitch`, and `range`.
`event:getKey()` returns the exact namespaced key.

Add and repeated get/query lookups return the same read-only reference while it is held, including across a compatible reload. `==` compares that live key handle; save `getKey()` for a durable identifier. After unloading, `exists` is false and operations needing the event fail until it is registered again.

### event:override(definition)

Overrides `clips` (or `sound`), `volume`, `pitch`, `range`, or `enabled`. The complete candidate is validated and its
clips are acquired before it becomes visible. Removing the handle restores the next layer.

```lua
local muted = betamoon.soundEvents:getRequired("mymod:block/machine/tap"):override {
    priority = 20,
    changes = { enabled = false }
}
```

Keys are unique within the event registry and owned by the declaring script. Events are removed with reloadable script cleanup and must be re-registered during initialization.

## Play a sound

`betamoon.audio:play(sound, options?)`

`sound` accepts a sound event reference, sound asset reference, exact registered key, or relative OGG/WAV path. For string keys shared by an event and clip, the event takes precedence; pass the sound asset reference to select the clip explicitly.

```lua
-- Inside a script callback:
betamoon.audio:play("mymod:block/machine/tap", {
    position = { x = 12.5, y = 65, z = -3.5 }
})

-- Nonpositional sound:
betamoon.audio:play("mymod/sounds/click.ogg", { volume = 0.4 })
```

| Option | Meaning |
| --- | --- |
| `position = { x, y, z }` | World coordinates for positional playback. All three coordinates are required and finite, within ±32,000,000. Requires a mono clip. Omit for nonpositional playback. |
| `volume` | Replaces the event gain; 0–1. Default: event value or 1. |
| `pitch` | Replaces the event pitch; 0.01–4. Default: event choice or 1. |
| `range` | Replaces the event fade distance; 0.01–1024 blocks. Default: event value or 16. |

Playback respects the player's sound-volume setting. Gain and range are independent: increasing range does not increase volume. Muted or unavailable sound output produces no sound. Clips are one-shot effects; playback is local to this client and does not broadcast to other players.

Inside an entity callback, `ctx.entity:playSound(event, options?)` plays a registered sound event at that entity's current position. It accepts the same `volume`, `pitch`, and `range` overrides. Entity declarations can also bind events to ambient, hurt, death, step, impact, and pickup behavior; see [entity presentation and sounds](API-Entity-Presentation-and-Sounds).

The [Clicker example](https://github.com/OWeinert/BetaMoon/blob/feature/0.11-pre-1.0/examples/01_beg_29_click_sound.lua) registers a WAV and plays it from item use.

Already playing sounds finish with their current clip when a pack changes; subsequent plays use the replacement. Script unload and leaving/changing worlds stop that script's active sounds. At most 64 custom voices and 64 MiB of active decoded clip data are retained for playback; older voices are stopped when needed. The number audible at once also depends on the game's audio output.

Use [asset refresh](API-Assets#refresh-and-reload) after editing files. See [texture-pack overrides](Asset-Texture-Packs) for sound override locations.
