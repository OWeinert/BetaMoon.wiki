# Materials

[Lua API](API-Documentation) / Materials

Block materials control native solidity, liquid checks, burning, harvestability, ground cover, map color, and piston
mobility. Tool and armor materials use separate registries.

<!-- page-contents -->
<details>
<summary>On this page</summary>

- [betamoon.materials.blocks:add(definition)](#betamoonmaterialsblocksadddefinition)
- [Block material lookup](#block-material-lookup)
- [betamoon.materials.tools:add(definition)](#betamoonmaterialstoolsadddefinition)
- [betamoon.materials.armor:add(definition)](#betamoonmaterialsarmoradddefinition)
- [Material lookup](#material-lookup)
  - [betamoon.materials.tools:get(key)](#betamoonmaterialstoolsgetkey)
  - [betamoon.materials.tools:getRequired(key)](#betamoonmaterialstoolsgetrequiredkey)
  - [betamoon.materials.armor:get(key)](#betamoonmaterialsarmorgetkey)
  - [betamoon.materials.armor:getRequired(key)](#betamoonmaterialsarmorgetrequiredkey)
- [Material handles and lifetime](#material-handles-and-lifetime)

</details>

## betamoon.materials.blocks:add(definition)

Registers a script-owned native block material and returns a reference accepted by ordinary block declarations and
custom fluid declarations. Declare it before the blocks or fluids that use it.

```lua
local acidMaterial = betamoon.materials.blocks:add {
    key = "mymod:material/acid",
    kind = "liquid",
    mapColor = "water",
    mobility = "noPush"
}

betamoon.fluids:add {
    key = "mymod:fluid/acid",
    material = acidMaterial,
    appearance = { still = "blocks/acid_still.png", flowing = "blocks/acid_flowing.png" },
    blocks = {
        flowing = { id = 180, key = "mymod:block/acid_flowing" },
        still = { id = 181, key = "mymod:block/acid_still" }
    }
}
```

| Field | Values and behavior |
| --- | --- |
| `key` | Required `namespace:material/name` identity. Another script cannot redeclare it. |
| `kind` | Required `solid`, `transparent`, `logic`, or `liquid`. Only `solid` blocks native solidity and grass by default; `liquid` answers native liquid queries. |
| `mapColor` | Required native palette name: `air`, `grass`, `sand`, `cloth`, `tnt`, `ice`, `iron`, `foliage`, `snow`, `clay`, `dirt`, `stone`, `water`, or `wood`. |
| `burning` | Boolean, default false. |
| `harvestable` | Boolean, default true. |
| `groundCover` | Boolean, default true for `transparent` and `liquid`, false otherwise. |
| `blocksGrass` | Boolean, solid materials only, default true. |
| `translucent` | Boolean, solid materials only, default false. |
| `mobility` | `normal`, `noPush`, or `immovable`; defaults to `noPush` for `logic`/`liquid`, `normal` otherwise. Liquids cannot use `normal`. |

Material properties are fixed while Minecraft is running. Changing them requires a restart with worlds closed.
Visual textures, models, tint, and animation remain properties of the block or fluid appearance. The world save
records material and fluid carrier signatures and refuses a later load when a recorded definition is missing or
changed. This protects block IDs and metadata; it does not remap them.

## Block material lookup

`betamoon.materials.blocks:get(key)` returns a material reference for a registered custom key or a
[vanilla material name](API-Minecraft-Constants#betamoonmcblockmaterials), or `nil` when neither exists.
`getRequired(key)` accepts the same names and raises an error when missing. References expose read-only `key`,
`owner` (custom only), `isVanilla`, `liquid`, and `solid` fields. Blocks and fluids also accept the key string.
Repeated lookups of the same native material return the same reference, including after a compatible script reload,
so references to that material compare equal with `==`.

```lua
local rock = betamoon.materials.blocks:getRequired("rock")
local acid = betamoon.materials.blocks:get("mymod:material/acid")
```

The [material and step sound example](https://github.com/OWeinert/BetaMoon/tree/feature/custom-materials/examples/02_int_35_material_and_step_sound)
uses custom and vanilla material references in two blocks.

## betamoon.materials.tools:add(definition)

Registers a reusable tool material and returns an opaque material handle accepted by tool declarations.

```lua
local alloy = betamoon.materials.tools:add {
    key = "mymod:tool_material/alloy", harvestLevel = 2,
    durability = 600, efficiency = 6, damage = 2
}
```

| Field | Type | Requirement |
| --- | --- | --- |
| `key` | string | Required material name. |
| `harvestLevel` | integer | Required harvest level. |
| `durability` | integer | Required maximum uses. |
| `efficiency` | number | Required mining efficiency. |
| `damage` | integer | Required attack-damage contribution. |

## betamoon.materials.armor:add(definition)

Registers a reusable armor material and returns an opaque material handle accepted by armor declarations.

```lua
local alloy = betamoon.materials.armor:add { key = "mymod:armor_material/alloy_armor", protection = 2 }
```

| Field | Type | Requirement |
| --- | --- | --- |
| `key` | string | Required material name. |
| `protection` | integer | Required nonnegative armor material value. |

## Material lookup

### betamoon.materials.tools:get(key)

Returns a material previously declared in this script environment, using case-insensitive, trimmed lookup. If not declared locally, returns the supplied key string so a native material name can be passed onward.

```lua
local iron = betamoon.materials.tools:get("iron")
```

An unknown string is not validated by this lookup; a consuming tool declaration can reject it.

### betamoon.materials.tools:getRequired(key)

Returns the locally declared material handle or raises a Lua error if missing. It does not resolve undeclared native material names.

```lua
local alloy = betamoon.materials.tools:getRequired("ALLOY")
```

### betamoon.materials.armor:get(key)

Same local lookup/fallback-string behavior as tool material `get`, for armor materials.

```lua
local iron = betamoon.materials.armor:get("iron")
```

### betamoon.materials.armor:getRequired(key)

Returns a locally declared armor material handle; missing declarations raise a Lua error.

```lua
local alloy = betamoon.materials.armor:getRequired("ALLOY_ARMOR")
```

## Material handles and lifetime

Native material identities are retained across reload. Redeclaring an existing material with different defining properties requires restart. Export/import handles when another script needs a custom material.
