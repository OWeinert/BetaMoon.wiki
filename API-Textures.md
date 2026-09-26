# Textures

[Lua API](API-Documentation) / Textures

<!-- page-contents -->
<details>
<summary>On this page</summary>

- [Resource paths](#resource-paths)
- [Block texture](#block-texture)
- [Block textures](#block-textures)
- [Item icon](#item-icon)
- [Item texture](#item-texture)
- [Model appearance textures](#model-appearance-textures)
- [Armor model textures](#armor-model-textures)
- [GUI images](#gui-images)

</details>

## Resource paths

Custom textures are PNG files relative to `lua_scripts` for a single-file mod or relative to a
[packaged mod](Packaged-Lua-Mods) `assets/` directory. Keep required asset subdirectories when installing a mod. Texture fields also
accept [registered texture assets](API-Assets) or their exact namespaced keys. Direct paths and registered assets use
their logical mod-relative file path beneath `bm_assets/` for [texture-pack overrides](Asset-Texture-Packs).

## Block texture

`texture` accepts an integer atlas index, texture asset reference/key, or PNG path and sets the base texture.

```lua
texture = "textures/slate.png"
```

## Block textures

`textures` maps face names to atlas indices, texture asset references/keys, or PNG paths. Assignments are applied from broad to specific: all, sides/side, top, bottom, north, south, west, east, front, back.

| Key | Meaning |
| --- | --- |
| `all` | All six faces. |
| `sides` / `side` | Four horizontal faces; `sides` takes precedence when both exist. |
| `top`, `bottom` | Up and down. |
| `north`, `south`, `west`, `east` | Physical horizontal faces. |
| `front`, `back` | Static aliases for south and north, respectively. |

```lua
textures = { all = 1, top = 2, north = "textures/front.png" }
```

Use metadata [render variants](API-Block-Shapes-and-Rendering#rendervariants) to select oriented textures.

## Item icon

`icon = { x = column, y = row }` uses zero-based atlas coordinates. Both fields are required; index is x + y × 16.

```lua
icon = { x = 7, y = 3 }
```

## Item texture

`texture = "path.png"` supplies the inventory/held item image instead of a native icon. Item declarations accept a texture reference, registered texture key, or PNG path here; item overrides also accept atlas indices. Block/item images are scaled to 16×16.

## Model appearance textures

`appearance.texture` and material `texture` fields accept texture references, keys, or PNG paths and retain the image's dimensions. See [model material fields](API-Model-Appearances#material-fields) for slots, UV transforms, and blending.

## Armor model textures

`modelTexture` accepts a texture reference/key or PNG path and supplies a worn armor layer, separate from `texture`. Conventional item images are 16×16 and worn layers 64×32. See [Armor](API-Tools-and-Armor#modeltexture).

## GUI images

Container GUI background and element images accept texture references/keys or PNG paths and use their own pixel dimensions. See [Container GUIs](API-Container-GUIs).

**Example:** [Custom textures](https://github.com/OWeinert/BetaMoon/blob/main/examples/01_beg_08_textures.lua).
