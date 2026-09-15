# Texture and sound assets

[Lua API](API-Documentation) / Assets

**Target: BetaMoon 0.6.1 development (`dev`).**

Register reusable textures and sound clips in `modInit()` or `modReload()`. Use their references or exact namespaced keys in supported texture and sound fields. Put default files beneath the instance's `lua_scripts` directory.

## Register a texture

`betamoon.assets.textures:add(definition)` → texture reference

| Field | Type | Meaning |
| --- | --- | --- |
| `key` | string | Required lowercase `namespace:path` identifier, such as `mymod:blocks/slate`. |
| `path` | string | Required PNG path relative to `lua_scripts`. |

```lua
local slate = betamoon.assets.textures:add {
    key = "mymod:blocks/slate",
    path = "mymod/textures/slate.png"
}

betamoon.blocks:add {
    id = 231, key = "slate", material = "rock",
    texture = slate
}
```

Declare the texture before using it. Block `texture`/`textures`, item `texture`, armor `modelTexture`, texture overrides, and container GUI image fields accept texture references, registered texture keys, or relative PNG paths. Numeric atlas options keep their documented meanings. See [Textures](API-Textures).

PNG files may contain up to 262,144 pixels and occupy up to 8 MiB. Block/item atlas images are scaled to 16×16; worn armor and GUI images retain their dimensions.

## Register a sound clip

`betamoon.assets.sounds:add(definition)` → sound reference

Uses the same required `key` and `path` fields. `path` must end in `.ogg` or `.wav`.

```lua
local click = betamoon.assets.sounds:add {
    key = "mymod:machine/click",
    path = "mymod/sounds/click.ogg"
}
```

Clips support mono or stereo, with 8-bit or 16-bit decoded samples. Positional playback requires mono; stereo clips can play without a position. Encoded files are limited to 8 MiB and decoded samples to 32 MiB per clip. Use short clips for one-shot effects. See [Sound events and playback](API-Audio).

## Look up an asset

| Function | Result |
| --- | --- |
| `betamoon.assets.textures:get(key)` | Texture reference, or `nil` when absent. |
| `betamoon.assets.textures:getRequired(key)` | Texture reference; raises an error when absent. |
| `betamoon.assets.sounds:get(key)` | Sound reference, or `nil` when absent. |
| `betamoon.assets.sounds:getRequired(key)` | Sound reference; raises an error when absent. |

Keys are exact and namespaced. Texture and sound registries have separate key spaces, so the same key can identify one texture and one sound. Duplicate declarations in one initialization and attempts to claim another script's key raise errors. Other scripts can use successfully initialized dependencies' assets; use [script dependencies and modules](API-Modules) when sharing content.

```lua
local slate = betamoon.assets.textures:getRequired("mymod:blocks/slate")
```

## Inspect a reference

Texture and sound references expose these methods:

| Method | Result |
| --- | --- |
| `asset:getKey()` | Exact namespaced key. |
| `asset:getKind()` | `"textures"` or `"sounds"`. |
| `asset:getPath()` | Declared script-relative default path. |
| `asset:getOverridePath()` | Expected texture-pack override path, including `betamoon/`. |
| `asset:getSource()` | Table with `kind`, `name`, and `path` for the currently usable content. |

`getSource().kind` is `"pack"` or `"script"`; `name` is the pack name or script root directory, and `path` is the selected entry or relative default path. After a failed refresh, this may describe the previous usable content. References identify keys across compatible reloads; looking up source/path information raises an error if the asset is no longer registered.

```lua
local source = slate:getSource()
betamoon.chat:send("Texture source: %s / %s", source.kind, source.path)
betamoon.chat:send("Pack override: %s", slate:getOverridePath())
```

## Refresh and reload

`betamoon.assets:refresh()` requests a refresh at the next client tick. Use it after editing texture or sound files. Selecting a texture pack also refreshes assets. See [texture-pack overrides](Asset-Texture-Packs) for lookup paths and fallback behavior.

```lua
betamoon.assets:refresh()
```

An invalid override falls back to a usable script default and reports a warning. If neither replacement is usable, an already loaded asset keeps its previous content. Initial asset registration fails when no usable source exists.

Re-register assets and sound events during initialization. Reloadable scripts release their registrations on unload; retained scripts keep them. Existing retained block/item visuals can continue displaying their last usable textures. A failed script initialization does not publish its new asset registrations. See [reload and compatibility](Hot-Reload-and-Compatibility).
