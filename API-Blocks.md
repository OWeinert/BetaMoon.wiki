# Blocks

[Lua API](API-Documentation) / Blocks

<!-- page-contents -->
<details>
<summary>On this page</summary>

- [betamoon.blocks:add(definition)](#betamoonblocksadddefinition)
- [Field definitions](#field-definitions)
  - [Identity and physical properties](#identity-and-physical-properties)
  - [Presentation](#presentation)
  - [displayNames](#displaynames)
  - [subtypes and preserveDropMetadata](#subtypes-and-preservedropmetadata)
  - [drops](#drops)
  - [Structural attachments](#structural-attachments)
  - [Callbacks](#callbacks)
- [Block lookup](#block-lookup)
- [Block references and overrides](#block-references-and-overrides)
- [Errors and reload](#errors-and-reload)

</details>

## betamoon.blocks:add(definition)

Creates and registers a block from a required declaration table. Returns a [block reference](API-References-and-Stacks).
Use `type = "fluid"` only with an unpublished token from the [advanced fluid API](API-Fluids#advanced-block-and-bucket-registration);
fluid-owned fields follow that specialized contract instead of the ordinary fields below.

```lua
local slate = betamoon.blocks:add {
    id = 200, key = "mymod:block/slate", displayName = "Slate",
    material = betamoon.mc.blockMaterials.rock,
    hardness = 1.5, texture = 1
}
```

## Field definitions

### Identity and physical properties

| Field | Type | Default / behavior |
| --- | --- | --- |
| `id` | integer | Required. Use an unused ID 1–255; zero is air. |
| `key` | string | Recommended internal identity field; one of `internalName`, `name`, `key` required. |
| `internalName` | string | Takes precedence over `name` and `key`. |
| `name` | string | Identity alias, preferred over `key` when both are supplied. |
| `displayName` | string | Defaults to resolved internal name. |
| `displayNames` | map of metadata to strings | [Variant labels](#displaynames), falling back to `displayName`. |
| `subtypes` | boolean or table | [Inventory subtype identity](#subtypes-and-preservedropmetadata); omitted/false disables it. |
| `preserveDropMetadata` | boolean | Default false, including blocks with subtypes. Opt in to preserve subtype bits in ordinary self-drops. |
| `material` | string or material reference | Required [vanilla or custom block material](API-Materials#betamoonmaterialsblocksadddefinition). |
| `hardness` | number | Mining resistance; omitted leaves the block default. |
| `resistance` | number | Explosion resistance passed to the block setter; omitted leaves default. |
| `unbreakable` | boolean | Default false; makes the block unbreakable through ordinary mining. |
| `light` | integer | Emitted light setting; use 0–15. Omitted leaves default. |
| `lightOpacity` | integer | Light blocking; omitted leaves native default. |
| `stepSound` | string or step-sound reference | [Vanilla or sound-event-backed step sound](API-Audio#betamoonstepsoundsadddefinition); omitted leaves native default. |
| `harvest` | map of tool-class strings to integers | Required harvest levels, e.g. `{ pickaxe = 2 }`. |
| `replaceable` | boolean | Default false; permits replacement by placement. |
| `climbable` | boolean | Default false; provides ladder-like climbing behavior. |
| `opaque` | boolean | Omitted uses normal block behavior; set explicitly when needed. |
| `normalCube` | boolean | Defaults from collision and ordinary rendering settings; model appearances do not change it. |
| `slipperiness` | number | Default 0.6; range 0–1. |
| `piston.reaction` | string | `move` (ordinary default), `destroy`, or `block`. Tile blocks require `block`. |
| `fire.spread` | integer | Required when `fire` exists; 0–300. Fire encouragement. |
| `fire.burn` | integer | Required when `fire` exists; 0–300. Burn susceptibility. |

`state` and `placement` are in [State and placement](API-Block-State-and-Placement).

### Presentation

| Field | Meaning |
| --- | --- |
| `texture`, `textures` | Base and per-face [textures](API-Textures). |
| `render` | [Rendering presets, bounds, and variants](API-Block-Shapes-and-Rendering). |
| `appearance` | Optional [model appearance](API-Model-Appearances) with textures, clips, and pose callbacks. May be replaced by [`render.variants[metadata].appearance`](API-Block-Shapes-and-Rendering#rendervariantsmetadataappearance). |

### displayNames

Optional table of non-empty labels keyed by integer metadata 0–15. Unlisted values use `displayName`.
Names apply to inventory tooltips and the `displayName` of [block references](API-References-and-Stacks).
They are independent of textures and models. With `subtypes`, keys contain only the selected subtype bits.

```lua
displayName = "Fabric",
displayNames = { [0] = "White Fabric", [1] = "Red Fabric" },
subtypes = true
```

### subtypes and preserveDropMetadata

Inventory subtypes let one block ID represent several variants. Different subtype metadata stack separately,
and placement retains the selected variant. Enable them with one of:

| Declaration | Meaning |
| --- | --- |
| `subtypes = true` | Use all metadata bits not occupied by named `state` fields; all four bits when no state is declared. |
| `subtypes = { fields = { "color" } }` | Use the complete named state fields listed. |
| `subtypes = { mask = 3 }` | Use this raw metadata bit mask (1–15). |

Use exactly one of `fields` or `mask`. Masks cannot split a state field or include placement-managed facing
or attachment bits. Placement initializes the remaining state fields from their declared defaults, then applies
normal facing/attachment behavior. Invalid subtype stack metadata refuses placement without consuming the item.

Metadata values keep their original bit positions; they are not repacked. Named fields use
[sorted allocation](API-Block-State-and-Placement#state). For example, a two-bit `color` field allocated first
uses item metadata 0, 1, 2 and 3. A later field may require values 0, 4, 8 and 12 instead.

Every block's ordinary self-drop uses metadata **0** by default. Set `preserveDropMetadata = true` together with
`subtypes` to preserve only the subtype bits. Facing and other unselected gameplay state are discarded.
Explicit `drops` and non-nil `getDrops` results retain their own metadata and take precedence.
If saved metadata contains an unused enum encoding, preserved drops use that field's declared default.

```lua
-- Fields inside a block declaration:
state = {
    color = { type = "enum", values = { "red", "green", "blue" } },
    facing = { type = "enum", values = { "north", "east", "south", "west" } }
},
placement = { facing = "horizontal", facingFrom = "player" },
subtypes = { fields = { "color" } },
preserveDropMetadata = true,
displayNames = { [0] = "Red Panel", [1] = "Green Panel", [2] = "Blue Panel" },
render = { variantBy = "subtype", variants = {
    [0] = { texture = 1 }, [1] = { texture = 4 }, [2] = { texture = 5 }
} }
```

Changing the subtype layout requires restarting Minecraft and keeping existing saves compatible.
Changing labels, appearances or the drop-preservation option during reload keeps the block/item identity,
placed metadata and tile data.

### drops

`drops` replaces normal block drops. It accepts a shorthand entry list, one registered loot table, or inline loot
pools. An empty shorthand list means no drops.

```lua
-- Inside a block declaration:
drops = {
    { item = 4, min = 1, max = 3, chance = 0.5 }
}

-- Reuse a loot table registered from Lua or a JSON asset:
drops = { table = "mymod:common_drops" }

-- Or use the same pool format inline:
drops = {
    pools = {
        {
            key = "main",
            rolls = 1,
            entries = {
                { type = "item", weight = 3, stack = { item = 4 } },
                { type = "empty", weight = 1 }
            }
        }
    }
}
```

| Field | Type | Default / restriction |
| --- | --- | --- |
| `item` | integer or reference | Required registered item/block identity; a block may reference itself. |
| `min` | integer | 1; range 0–64. For a static block declaration, explicitly supplying `min` also requires `max`. |
| `max` | integer | Dynamic drop entries default to min; 0–64 and at least min. Supply both bounds in static declarations. |
| `chance` | number | 1; range 0–1, multiplied by engine drop chance. |
| `damage` | integer | 0; range 0–32767. |

Shorthand counts and chances are sampled independently when drops are requested. Loot-table and inline-pool forms use
the complete [loot-table pool syntax](API-Loot-Tables) and take a fresh sample from the world's runtime RNG for every
request. An explosion's engine drop chance is applied independently to each stack emitted by the table. See
[getDrops](API-Block-Callbacks#getdrops) for dynamic drops; it accepts the same three forms.

### Structural attachments

| Field | Type | Meaning |
| --- | --- | --- |
| `tileEntity` | tile handle | Adds saved per-position data and inventory. |
| `container` | container handle | Connects the tile inventory to a player-facing container. |
| `gui` | GUI handle | Container screen definition. |
| `redstone` | table | [Redstone](API-Block-Ticks-and-Redstone) input/output configuration. |

Structural handles must have compatible relationships and ownership. See [Tile entities](API-Tile-Entities) and [Containers](API-Containers). Structural content requires restart after changes.

### Callbacks

The complete callback catalogue is in [Block callbacks](API-Block-Callbacks);\
`onTick` and `onDisplayTick` have their own [tick reference](API-Block-Ticks-and-Redstone).

## Block lookup

Use `betamoon.blocks:get`, `getRequired`, `find`, `first`, or `one` to retrieve block references. See
[References and stacks](API-References-and-Stacks#registry-methods) for the method contracts and query fields.

## Block references and overrides

Block references expose the block's live properties and support layered changes through
`reference:override(definition)`. See [References and stacks](API-References-and-Stacks#resource-references) for the
reference properties and override behavior.

## Errors and reload

Missing identity/material, unknown material or sound, occupied IDs and invalid nested definitions fail registration. Compatible owned block identities can be retained during reload; changing the material or saved state schema may require restart. Retained identity is not permission to reuse another script's ID.

**Example:** [Simple block](https://github.com/OWeinert/BetaMoon/blob/feature/0.11-pre-1.0/examples/01_beg_03_simple_block.lua).

## Teleport arrival hazards

Set `teleportHazard=true` in a block declaration to reject that block during safe [teleport arrival](API-Teleportation)
checks. It defaults to false. Collision geometry remains authoritative independently of this flag.
