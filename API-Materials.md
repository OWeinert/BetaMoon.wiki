# Materials

[Lua API](API-Documentation) / Materials

Block materials are [named constants](API-Minecraft-Constants#betamoonmcblockmaterials). This page covers custom tool and armor materials.

<!-- page-contents -->
<details>
<summary>On this page</summary>

- [betamoon.materials.tools:add(definition)](#betamoonmaterialstoolsadddefinition)
- [betamoon.materials.armor:add(definition)](#betamoonmaterialsarmoradddefinition)
- [Material lookup](#material-lookup)
  - [betamoon.materials.tools:get(key)](#betamoonmaterialstoolsgetkey)
  - [betamoon.materials.tools:getRequired(key)](#betamoonmaterialstoolsgetrequiredkey)
  - [betamoon.materials.armor:get(key)](#betamoonmaterialsarmorgetkey)
  - [betamoon.materials.armor:getRequired(key)](#betamoonmaterialsarmorgetrequiredkey)
- [Material handles and lifetime](#material-handles-and-lifetime)

</details>

## betamoon.materials.tools:add(definition)

Registers a reusable tool material and returns an opaque material handle accepted by tool declarations.

| Field | Type | Requirement |
| --- | --- | --- |
| `key` | string | Required material name. |
| `harvestLevel` | integer | Required harvest level. |
| `durability` | integer | Required maximum uses. |
| `efficiency` | number | Required mining efficiency. |
| `damage` | integer | Required attack-damage contribution. |

```lua
local alloy = betamoon.materials.tools:add {
    key = "example:tool_material/alloy", harvestLevel = 2,
    durability = 600, efficiency = 6, damage = 2
}
```

## betamoon.materials.armor:add(definition)

Registers a reusable armor material and returns an opaque material handle accepted by armor declarations.

| Field | Type | Requirement |
| --- | --- | --- |
| `key` | string | Required material name. |
| `protection` | integer | Required nonnegative armor material value. |

```lua
local alloy = betamoon.materials.armor:add { key = "example:armor_material/alloy_armor", protection = 2 }
```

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
