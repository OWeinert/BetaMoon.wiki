# Built-in Minecraft textures

Use Minecraft's images and atlas cells through `betamoon.assets.textures:get(key)` or `getRequired(key)`. These keys need no registration or copied PNG files. The `minecraft` texture namespace is reserved for these references. They follow the selected texture pack, including Minecraft's default image when the pack omits that entry.

```lua
local sand = betamoon.assets.textures:getRequired("minecraft:block/sand")
local appearance = {
    model = "minecraft:block/full_block",
    texture = sand
}
```

## Atlas cells

| Key | Selected texture |
| --- | --- |
| `minecraft:atlas/terrain/<index>` | Cell 0–255 of `terrain.png`. |
| `minecraft:atlas/items/<index>` | Cell 0–255 of `gui/items.png`. |
| `minecraft:block/sand` | Alias for `minecraft:atlas/terrain/18`. |

Both atlases contain **16 columns and 16 rows**. Indices are zero-based: `column + row * 16`. The default 256 × 256 atlas has 16 × 16 pixel cells; a compatible 512 × 512 replacement has 32 × 32 pixel cells. Higher resolution packs retain the client's limitations for animated cells.

These references select image pixels. Face variants, placement rules, and biome-dependent tint are selected separately by the script and its model materials.

In a block, item, or entity [model material](API-Model-Appearances#material-fields), local UV coordinates 0–1 cover the selected cell. Material offsets/scales must keep every transformed UV within 0–1. A native cell stays live when Minecraft updates its pixels, including native animated cells. It does not force static block geometry to render dynamically.

Ordinary block `texture`/`textures` fields accept terrain-cell references. Ordinary item texture fields accept item-cell references. These use the existing native slot. A whole image or a cell from the other atlas is unsuitable for those fields and produces a texture warning and the field's fallback texture.

```lua
local blockTexture = betamoon.assets.textures:getRequired("minecraft:atlas/terrain/18")
local itemTexture = betamoon.assets.textures:getRequired("minecraft:atlas/items/7")
```

## Whole images

`minecraft:image/<native path without .png>` selects the entire PNG as one texture. For example, `minecraft:image/terrain` covers all of `terrain.png`, and `minecraft:image/mob/cow` covers the complete cow texture sheet. These references provide textures; they do not expose PNG bytes or automatically select a sprite from a sheet.

Use whole images in model materials, container-GUI image fields, and armor `modelTexture` fields. Model UVs address the whole image. GUI layout uses the whole image's dimensions. Particle fields use their own [atlas descriptors](API-Particles#particle-type-fields) or script PNG assets.

The catalog contains these native paths. Combine the directory and image name beneath `minecraft:image/`:

| Directory | Image names without `.png` |
| --- | --- |
| Root | `pack`, `particles`, `terrain` |
| `achievement` | `bg`, `icons` |
| `armor` | `chain_1`, `chain_2`, `cloth_1`, `cloth_2`, `diamond_1`, `diamond_2`, `gold_1`, `gold_2`, `iron_1`, `iron_2`, `power` |
| `art` | `kz` |
| `environment` | `clouds`, `rain`, `snow` |
| `font` | `default` |
| `gui` | `background`, `container`, `crafting`, `furnace`, `gui`, `icons`, `inventory`, `items`, `logo`, `particles`, `slot`, `trap`, `unknown_pack` |
| `item` | `arrows`, `boat`, `cart`, `door`, `sign` |
| `misc` | `dial`, `foliagecolor`, `footprint`, `grasscolor`, `mapbg`, `mapicons`, `pumpkinblur`, `shadow`, `vignette`, `water`, `watercolor` |
| `mob` | `char`, `chicken`, `cow`, `creeper`, `ghast`, `ghast_fire`, `pig`, `pigman`, `pigzombie`, `saddle`, `sheep`, `sheep_fur`, `silverfish`, `skeleton`, `slime`, `spider`, `spider_eyes`, `squid`, `wolf`, `wolf_angry`, `wolf_tame`, `zombie` |
| `terrain` | `moon`, `sun` |
| `title` | `black`, `mclogo`, `mojang` |

Images are limited to 8 MiB and 262,144 pixels. Atlas images must be square with dimensions divisible by 16. Native references use Minecraft's animation playback; a texture descriptor's `animation` override is unsupported for them.

## Texture packs and inspection

Native references use vanilla texture-pack paths. Replace `terrain.png` at the ZIP root to change terrain cells, or `gui/icons.png` to change that whole image. `bm_assets/` applies to BetaMoon assets; it does not override these native references. See [texture-pack paths](Asset-Texture-Packs#minecraft-texture-references).

`getPath()` and `getOverridePath()` return the native relative path, such as `terrain.png`. A sand alias retains its requested `getKey()` while sharing its underlying cell and path with `minecraft:atlas/terrain/18`.

For native textures, `getSource()` returns `kind="minecraft"`, the selected pack's `name`, the native `path`, and full-image `width`/`height` in pixels. `origin` is `"jar"` for Default and `"unknown"` when a custom pack can supply the image or fall back internally. An atlas cell also has a `region` table with `atlas`, `index`, zero-based `column`/`row`, and `columns=16`, `rows=16`.

```lua
local source = sand:getSource()
local cellWidth = source.width / source.region.columns
```

Changing packs or requesting `betamoon.assets:refresh()` updates the visual source while retaining references and gameplay state. A missing native pack entry uses Minecraft's built-in image. An invalid PNG reports an error; a failed refresh may leave the previous rendered contents visible.
