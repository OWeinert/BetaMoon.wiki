# Block state and placement

[Lua API](API-Documentation) / [Blocks](API-Blocks) / State and placement

<!-- page-contents -->
<details>
<summary>On this page</summary>

- [state](#state)
- [placement.facing](#placementfacing)
- [placement.facingFrom](#placementfacingfrom)
- [placement.attachTo](#placementattachto)
- [placement.requiresSolidSupport](#placementrequiressolidsupport)
- [placement.dropWhenUnsupported](#placementdropwhenunsupported)
- [Face names](#face-names)

</details>

## state

Maps field names to saved metadata definitions. Fields are allocated in sorted name order. Their encoded widths must fit in four metadata bits; enum widths round up to a whole number of bits.

```lua
state = {
    active = { type = "boolean", default = false }
}
```

| Field | Type | Default / requirement |
| --- | --- | --- |
| `state.<name>.type` | string | Required: `boolean` or `enum`. |
| `state.<name>.values` | list of strings | Required for enums; 2–16 distinct values. Not permitted for booleans. |
| `state.<name>.default` | boolean or enum string | False for booleans; first enum value for enums. Must belong to the field. |

Use `ctx.state:get(name)` and `ctx.state:set(name, value)` from an eligible [action context](API-Action-Contexts). Unknown fields and incompatible values are errors. Use [tile data](API-Tile-Entities) for larger persistent values.

Changing field names or enum order can change saved metadata interpretation. Keep the schema stable for existing worlds.

Use [block subtypes](API-Blocks#subtypes-and-preservedropmetadata) to retain selected state fields when a block is
placed from an inventory variant. Other fields use their declared defaults and normal placement behavior.

## placement.facing

Optional string `"horizontal"`. Requires a `state.facing` enum containing exactly north, east, south and west. Sets orientation when a living entity places the block. Declared collision and selection boxes use the enum's default facing and rotate with the saved facing.

```lua
state = {
    facing = { type = "enum", values = { "north", "east", "south", "west" } }
},
placement = { facing = "horizontal", facingFrom = "player" }
```

## placement.facingFrom

Optional string; the only supported value is `"player"`. The block's front faces the placer, like a vanilla furnace.

## placement.attachTo

Optional list selecting permitted support categories: `"floor"`, `"wall"`, `"ceiling"`. Defaults to all categories. An empty list allows none.

```lua
placement = { attachTo = { "floor" }, requiresSolidSupport = true }
```

## placement.requiresSolidSupport

Boolean, default false. Requires the supporting block face to be solid before placement succeeds.

## placement.dropWhenUnsupported

Boolean, default false. Drops the attached block when its support no longer satisfies the support check.

When either support option is enabled for anything beyond floor-only attachment, declare `state.attachedFace` as an enum containing every allowed clicked face. Floor uses `up`, ceiling uses `down`, walls use north/east/south/west. Its metadata records the attachment face.

## Face names

Physical faces are `down`, `up`, `north`, `south`, `west`, `east`, corresponding to native sides 0–5. Directional redstone can additionally use relative faces when horizontal facing is configured; see [Redstone](API-Block-Ticks-and-Redstone).

**Example:** [Attached blocks](https://github.com/OWeinert/BetaMoon/blob/feature/0.11-pre-1.0/examples/02_int_09_attached_blocks.lua).
