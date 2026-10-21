# Materials and carvers

[World generation](API-World-Generation) / [Terrain](API-Worldgen-Terrain) / Materials and carvers

## Material registry

`betamoon.worldgen.materialRules:add {key,rule}` registers `namespace:material/path`. `:get(key)` returns a
reference or nil; `:getRequired(key)` raises an error for an absent key. References expose `key` and `:getKey()`.
Packaged JSON uses `:add {path="assets/...json",key?}`. Rules can also be embedded in a source's material field.

Rules choose [raw block states](API-Worldgen-Terrain#raw-block-states) where the source says terrain is occupied.

| Rule | Other fields |
| --- | --- |
| Block shorthand | Block ID/key/reference or `{block,metadata?,state?}`. |
| `type="block"` | `block`, optional `metadata`, `state`. |
| `type="reference"` | `material` reference/key; a typed material key is also shorthand. |
| `type="sequence"` | `rules`, in first-match order. |
| `type="when"` | `condition`, `thenRule`, optional `elseRule`. |
| `type="weighted"` | `choices={{block,metadata?,state?,weight?},...}`, optional `salt`; integer weights 1..1024. |

Weighted choices are stable for a world seed, rule identity and position. Make a sequence's final rule an
unconditional fallback. A sequence whose rules all fail has no material. Expanded rule/condition graphs are bounded.

## Conditions

Each condition has `type` and the fields below. Range bounds are inclusive.

| Type | Meaning |
| --- | --- |
| `below_y` | `y`; current Y is strictly lower. |
| `y_range` | `min`, `max`; absolute Y range. |
| `surface_depth` | `min`, `max`; preliminary height minus current Y. Requires an authored envelope. |
| `derived_surface_depth` | Optional `min`, `max`; highest non-air source cell minus current Y. |
| `stone_depth` | Optional `min`, `max`; occupied non-fluid cells directly above, stopping at air/fluid. |
| `liquid_depth` | Optional `min`, `max`; adjacent fluid cells directly above. |
| `slope` | Optional `min`, `max`; preliminary-envelope slope magnitude. Requires an authored envelope. |
| `exposure` | `to="air"` (default) or `"fluid"`; checks immediately above the cell. |
| `biome` | `selector`, a biome key/name or `#namespaced:tag`. |
| `field` | `field` expression/reference/key, optional `min`, `max`. |
| `all`, `any` | `conditions`, 1..8 child conditions. |
| `not` | `condition`. |

Occupancy conditions see a complete source-shape snapshot. Material writes do not change what later conditions
see. Carvers and profile surfaces run afterward.

## Carver registry

`betamoon.worldgen.carvers:add(definition)` declares `namespace:carver/path`. Lookup, key access and packaged
JSON input work as on the material registry. Put references in a generator profile's ordered carvers list.

| Type | Shape settings |
| --- | --- |
| `field` | `field` expression and inclusive `min`/`max`; default minimum zero. |
| `tunnel` | Swept ellipsoids along a deterministic path. |
| `room` | Ellipsoidal chamber. |
| `ravine` | Long path with a taller default vertical radius. |
| `compose` | `children` references/inline declarations and `operation="union"` or `"intersection"`, combining masks. |

Path origins use `probability` 0..1 (default 0.15), `count` 1..4, `minY`/`maxY` within 0..127 (defaults 8/80),
`radius` in (0,16], `verticalRadius` in (0,48], optional `salt`, and `length` 1..96 for tunnels/ravines. Rooms default to radius 8;
other shapes to radius 3. Ravines default to vertical radius 20. Neighboring starts contribute to a chunk,
keeping paths continuous and independent of generation order.

| Common setting | Behavior |
| --- | --- |
| `replaceable` | Block-state array; defaults to stone, grass and dirt. Bare blocks match every metadata value; explicit states match exactly. |
| `protected` | Skipped block states. Bedrock remains protected. |
| `avoidFluids` | True by default; checks base fluid cells and immediate neighbors, including across chunk borders. |
| `carveBlock` | Replacement state; defaults to air. |
| `belowLevel` | Inclusive replacement Y -1..127; -1 disables it. |
| `belowBlock` | State through belowLevel; defaults to still lava. |

Composition applies its own replacement/protection policy to the combined mask. Carvers cannot create tile
entities. Native delegated terrain retains native caves; choose an owned source to use this carver list.

`native_caves` runs the native Beta cave algorithm against the owned raw chunk. Its declaration accepts only `key` and `type`; it cannot be used as a composed mask. Other carvers support exact metadata/state filters; bare block references match every metadata value. Field carvers honor inclusive `minY`/`maxY`. Room carvers have no `length` setting. Nested compositions are limited to 32 expanded masks; terrain compositions likewise permit at most 32 expanded sources.

Carver declarations are checked against a conservative mask-work estimate: at most 32 million operations per carver or composition, and 64 million across a generator profile's carvers. Reduce radii, length, count or composed children if validation reports a budget error. These checks happen when definitions load.

Carvers may restrict columns with `biomes = {include, exclude, includeTags, excludeTags}` and `profiles = {heightProfileReference, ...}`. Exclusions win. A profile filter matches a positive blend contribution from a profile-map source (including one inside a composed source). Sources without height profiles do not match this filter. Child biome/profile filters also apply inside composed masks.

Inside composed terrain, the profile must contribute blocks that survive the layers at that column. A fully
masked-out, replaced or removed child does not match. Intersection and subtraction only filter earlier
contributions; they do not add their own height-profile membership.

**Examples:** [Rolling Meadows](https://github.com/OWeinert/BetaMoon/tree/feature/0.11-pre-1.0/examples/03_adv_17_rolling_meadows) uses a tunnel carver; [Hollow Marches](https://github.com/OWeinert/BetaMoon/tree/feature/0.11-pre-1.0/examples/03_adv_20_hollow_marches) demonstrates stratified material rules and a field carver filtered by height-profile contributions.
