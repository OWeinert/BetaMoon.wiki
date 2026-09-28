# Lua API reference

Technical reference for the BetaMoon Lua API. Each page covers a related API area, with function signatures, declaration fields, defaults and short examples. Start with [API conventions](API-Conventions) or [your first script](Getting-Started).

## Scripts and shared values

| Reference | Covers |
| --- | --- |
| [Script lifecycle](API-Script-Lifecycle) | Metadata, initialization and reload hooks. |
| [Modules](API-Modules) | Publish and import shared script tables. |
| [References and stacks](API-References-and-Stacks) | Lookups, reference properties and stack creation. |
| [Queries](API-Queries) | Resource filters and result-list methods. |
| [Minecraft constants](API-Minecraft-Constants) | Named Minecraft values. |
| [Chat and positions](API-Chat-and-Positions) | Message formatting and position values. |
| [Structured data](API-Structured-Data) | Shared declared types, bounds, persistence and compatibility. |

## Blocks and items

| Reference | Covers |
| --- | --- |
| [Blocks](API-Blocks) | Registration, properties, harvest rules and drops. |
| [Block state and placement](API-Block-State-and-Placement) | Saved metadata, orientation and support. |
| [Block shapes and rendering](API-Block-Shapes-and-Rendering) | Collision, selection, physics and render variants. |
| [Items](API-Items) | Registration, food, item use and tool policies. |
| [Tools and armor](API-Tools-and-Armor) | Tool types, materials and armor pieces. |
| [Materials](API-Materials) | Custom tool and armor materials. |
| [Textures](API-Textures) | Asset paths, atlas indices and face textures. |

## Assets, models, and audio

| Reference | Covers |
| --- | --- |
| [Assets](API-Assets) | Texture/sound registration, references, lookup, source inspection and refresh. |
| [Models and animations](API-Models-and-Animations) | Geometry/clip registration, pose operations, and blending. |
| [Model appearances](API-Model-Appearances) | Block/item models, materials, layers, display transforms, and procedural poses. |
| [Model workflow](Models-and-Animations) | Supported exports and Blockbench-to-BetaMoon setup. |
| [Audio](API-Audio) | Weighted sound events and local one-shot playback. |
| [Texture-pack overrides](Asset-Texture-Packs) | Registered/direct override paths, fallback and troubleshooting. |

## Runtime behavior

| Reference | Covers |
| --- | --- |
| [Block callbacks](API-Block-Callbacks) | Interactions, lifecycle and block queries. |
| [Item callbacks](API-Item-Callbacks) | Use, combat, crafting, mining and inventory ticks. |
| [Action contexts](API-Action-Contexts) | World, state, entity, stack and target helpers. |
| [Entities](API-Entities) | Props, projectiles, pickups, living AI, multipart hitboxes, saved data and spawning. |
| [Block ticks and redstone](API-Block-Ticks-and-Redstone) | Gameplay/display ticks and directional power. |
| [Overrides](API-Overrides) | Conditional property and callback layers. |
| [Events](API-Events) | Subscriptions and global event contexts. |
| [World generation](API-World-Generation) | Reusable features, placements, trees, local and regional structures, surfaces, keyed biomes and biome sources. |
| [Capabilities](API-Capabilities) | Reusable typed behavior contracts on tile entities. |
| [Logical networks](API-Logical-Networks) | Adjacent, wireless, explicit and hybrid loaded-node topology. |
| [World services and data views](API-World-Services-and-Data) | Persistent world coordination and bounded read-only views. |

## Inventories and screens

| Reference | Covers |
| --- | --- |
| [Fuels](API-Fuels) | Furnace fuels, named sets, composition, queries and machine consumption. |
| [Tile entities](API-Tile-Entities) | Persistent data, slots, callbacks and inventory helpers. |
| [Containers](API-Containers) | Interactive slot layouts. |
| [Container GUIs](API-Container-GUIs) | Screen layout, elements and synced presentation. |

## Recipes

| Reference | Covers |
| --- | --- |
| [Recipes](API-Recipes) | Native/custom registration, queries and overrides. |
| [Recipe types](API-Recipe-Types) | Roles, data, conditions and ingredient descriptors. |
| [Recipe matching](API-Recipe-Matching) | Matching, atomic application, bindings and custom matchers. |
