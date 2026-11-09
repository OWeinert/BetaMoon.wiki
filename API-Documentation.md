# Lua API reference

Technical reference for the BetaMoon Lua API. Each page covers a related API area, with function signatures, declaration fields, defaults and short examples. Start with [API conventions](API-Conventions) or [your first script](Getting-Started).

For issue reports, runtime logs, and registered-content exports, see [Debug tools and reports](Debugging-and-Reports).

## Scripts and shared values

| Reference | Covers |
| --- | --- |
| [Script lifecycle](API-Script-Lifecycle) | Metadata, initialization and reload hooks. |
| [Modules](API-Modules) | Publish and import shared script tables. |
| [Logging](API-Logging) | Runtime messages, severity thresholds, log files, and diagnostic reports. |
| [References and stacks](API-References-and-Stacks) | Lookups, reference properties and stack creation. |
| [Queries](API-Queries) | Resource filters and result-list methods. |
| [Discovery and Reflection](API-Native-Discovery) | Minecraft/mod class and member queries, origin information, source attachments and refresh tickets. |
| [Native Interop API](API-Native-Access) | Type reflection, scoped Minecraft/mod calls, private fields, exact values and native containers. |
| [Bulk Native Data Queries](API-Native-Data-Queries) | Reusable field/call/array/collection plans, runtime inputs and detached batches. |
| [Native interfaces and attachments](API-Native-Interfaces-and-Attachments) | Lua-backed interfaces, reusable owned registration/removal and current-world observers. |
| [Native class hosts](API-Native-Class-Hosts) | Exact native subclass/abstract-class callbacks, setup, native super calls and owned lifetime. |
| [Overrides](API-Overrides) | Conditional property and callback layers across supported registries. |
| [Minecraft constants](API-Minecraft-Constants) | Named Minecraft values. |
| [Chat and positions](API-Chat-and-Positions) | Message formatting and position values. |
| [Structured data](API-Structured-Data) | Shared declared types, bounds, persistence and compatibility. |
| [Script configuration](API-Configuration) | Local JSON settings, in-game editing and live change callbacks. |

## Client UI

| Reference | Covers |
| --- | --- |
| [Client screens](API-Client-UI) | Owned screens, menus, inventory presentation, HUDs, notifications, cursor regions and declared actions. |
| [UI components and themes](API-UI-Components) | Shared controls, layout, reusable components, styles and templates. |
| [Prepared and raw drawing](API-UI-Drawing) | Command grammar, hit regions, fonts/images and explicit raw graphics. |

## Blocks and items

| Reference | Covers |
| --- | --- |
| [Multiblocks](API-Multiblocks) | Pattern declarations, controller completion, lifecycle, reports and persistent data. |
| [Blocks](API-Blocks) | Registration, properties, harvest rules and drops. |
| [Block state and placement](API-Block-State-and-Placement) | Saved metadata, orientation and support. |
| [Block shapes and rendering](API-Block-Shapes-and-Rendering) | Collision, selection, physics and render variants. |
| [Block callbacks](API-Block-Callbacks) | Interactions, lifecycle and block queries. |
| [Block ticks and redstone](API-Block-Ticks-and-Redstone) | Gameplay/display ticks and directional power. |
| [Items](API-Items) | Registration, food, item use and tool policies. |
| [Fluids](API-Fluids) | Paired fluid blocks, flow, buckets, interactions, entity contact, and camera effects. |
| [Item callbacks](API-Item-Callbacks) | Use, combat, crafting, mining and inventory ticks. |
| [Tools and armor](API-Tools-and-Armor) | Tool types, materials and armor pieces. |
| [Materials](API-Materials) | Native block and fluid materials, plus tool and armor materials. |
| [Textures](API-Textures) | Asset paths, atlas indices and face textures. |

## Entities


| Reference | Covers |
| --- | --- |
| [Entities](API-Entities) | Type registration, common fields, lookups, references, overrides and spawning. |
| [Entity access and movement](API-Entity-Access-and-Movement) | Scoped handles, queries, movement, targeting, navigation and actions. |
| [Player and entity transforms](API-Player-and-Entity-Transforms) | Scoped local-player access, atomic transforms, impulses, collision movement and support probes. |
| [Entity modifiers and motion](API-Entity-Modifiers-and-Motion) | Owned rules, shared player/mob motion, forces, input observations and source lifetimes. |
| [Entity lifecycle and data](API-Entity-Lifecycle-and-Data) | Lifecycle callbacks, persistent data, memory, states and timers. |
| [Entity health and loot](API-Entity-Health-and-Loot) | Health, damage callbacks, death behavior and item drops. |
| [Entity inventories and relationships](API-Entity-Inventories-and-Relationships) | Inventories, equipment, ownership, teams and passengers. |
| [Projectiles and pickups](API-Entity-Projectiles-and-Pickups) | Specialized projectile and collectible entity kinds. |
| [Entity presentation and sounds](API-Entity-Presentation-and-Sounds) | Models, animation, render controls and sound bindings. |
| [Living entities and AI](API-Living-Entities-and-AI) | Natural spawning, living properties, AI modes and navigation. |
| [Entity parts and sensors](API-Entity-Parts-and-Sensors) | Multipart hit/interaction shapes and overlap sensors. |

## Assets, models, and audio

| Reference | Covers |
| --- | --- |
| [Assets](API-Assets) | Texture/sound registration, references, lookup, source inspection and refresh. |
| [Built-in Minecraft textures](Built-in-Minecraft-Textures) | Native whole images, terrain/item atlas cells, texture-pack paths and supported fields. |
| [Particles](API-Particles) | Custom sprite types, independent animation, Lua tick updates, bursts and emitters. |
| [Models and animations](API-Models-and-Animations) | Geometry/clip registration, pose operations, and blending. |
| [Model appearances](API-Model-Appearances) | Block/item models, materials, layers, display transforms, and procedural poses. |
| [Model workflow](Models-and-Animations) | Supported exports and Blockbench-to-BetaMoon setup. |
| [Audio](API-Audio) | Weighted sound events, custom block step sounds, and local one-shot playback. |
| [Texture-pack overrides](Asset-Texture-Packs) | Registered/direct override paths, fallback and troubleshooting. |

## Events and actions

| Reference | Covers |
| --- | --- |
| [Events](API-Events) | Subscriptions and global event contexts. |
| [Input and controls](API-Input-and-Controls) | Controls-screen hotkeys, named actions, transitions, priority, capture and rebinding. |
| [Action contexts](API-Action-Contexts) | Scoped world, block, item, stack and target helpers. |
| [Explosions](API-Explosions) | Explosion creation, options, results and callbacks. |

## Worlds and dimensions

| Reference | Covers |
| --- | --- |
| [Dimensions](API-Dimensions) | Persistent keyed worlds, generators, environment, spawn and respawn. |
| [Teleportation](API-Teleportation) | Queued movement, safe arrival, tickets and persistent return history. |
| [Scoped atmospheres](API-Atmospheres) | Scoped profiles, fog, sky tint, color tone, ambient audio, and blending. |
| [World services and data views](API-World-Services-and-Data) | Persistent world coordination and bounded read-only views. |

## World generation

| Reference | Covers |
| --- | --- |
| [World generation](API-World-Generation) | Overview of APIs that affect newly generated terrain. |
| [Terrain and generator profiles](API-Worldgen-Terrain) | Terrain sources, generator profiles, and generation settings. |
| [Spatial fields](API-Worldgen-Spatial-Fields) | Reusable noise and spatial field definitions, sampling, and inspection. |
| [Materials and carvers](API-Worldgen-Materials-and-Carvers) | Material rules, caves, and terrain carving. |
| [Features and placements](API-Worldgen-Features-and-Placements) | Reusable terrain features, deterministic placement rules and direct placement. |
| [Trees](API-Worldgen-Trees) | Procedural, vanilla-adapter, and structure-backed tree features. |
| [Local structures](API-Worldgen-Local-Structures) | Structure registration, placement behavior, transforms, and export. |
| [Structure documents](API-Worldgen-Structure-Format) | Structure basics and links to geometry, composition, processors, Lua authoring, loot, and terrain placement. |
| [Regional structures](API-Worldgen-Regional-Structures) | Deterministic multi-chunk structures assembled from local templates. |
| [Surfaces](API-Worldgen-Surfaces) | Reusable deterministic top-to-bottom surface layer stacks. |
| [Biomes](API-Worldgen-Biomes) | Surfaces, climate, weather, trees, spawn lists and overrides. |
| [Ores](API-Worldgen-Ores) | Compact ore rules, placement limits, lookup, and overrides. |

## Tile entities, containers and networks

| Reference | Covers |
| --- | --- |
| [Tile entities](API-Tile-Entities) | Persistent data, slots, callbacks and inventory helpers. |
| [Containers](API-Containers) | Interactive slot layouts. |
| [Capabilities](API-Capabilities) | Reusable typed behavior contracts on tile entities. |
| [Logical networks](API-Logical-Networks) | Adjacent, wireless, explicit and hybrid loaded-node topology. |

## User interfaces

| Reference | Covers |
| --- | --- |
| [Container GUIs](API-Container-GUIs) | Screen layout, elements and synced presentation. |
| [GUI presentation](API-GUI-Presentation) | State bindings, transitions, element handles and events. |

## Recipes, fuels and loot

| Reference | Covers |
| --- | --- |
| [Recipes](API-Recipes) | Native/custom registration, queries and overrides. |
| [Recipe types](API-Recipe-Types) | Roles, data, conditions and ingredient descriptors. |
| [Recipe matching](API-Recipe-Matching) | Matching, atomic application, bindings and custom matchers. |
| [Fuels](API-Fuels) | Furnace fuels, named sets, composition, queries and machine consumption. |
| [Loot tables](API-Loot-Tables) | Reusable weighted item pools for structures and runtime drops. |

See [Scripted Hooks API](API-Hooks) for exact native observation and typed interception.
