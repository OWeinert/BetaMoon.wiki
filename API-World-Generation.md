# World generation

[Lua API](API-Documentation) / World generation

BetaMoon world generation uses declarations: scripts register reusable content during initialization, and Minecraft
generates chunks using those declarations. Lua callbacks do not run once per block or placement. The world seed,
stable registration keys, chunk position, and local element keys provide deterministic random choices.

Worlds created with generation settings retain their resolved content choices; incompatible changes to required
generation definitions are rejected on reopening. Existing chunks are not rewritten. Regional
structures are the exception in one useful sense: BetaMoon saves their chosen multi-chunk plan and completes its
remaining parts as the relevant chunks become available.

Players choose a base generator and per-world content in Create World's **World Generation** and
**Generation Settings...** controls. See [choosing generation for a world](API-Worldgen-Terrain#choosing-generation-for-a-world).

## How the pieces fit together

1. A **feature** describes what may be placed, such as a tree, ore vein, or local structure.
2. A **placement** decides where and how often a feature is attempted and which conditions must pass.
3. A **biome source** decides where keyed biomes occur. Biomes can provide a surface and biome-scoped placements.
4. A **surface** replaces the top layers of terrain for a biome before ordinary feature placement.
5. A **regional structure** assembles registered local structures into a persistent multi-chunk layout.

Use stable keys for declarations whose generated results should remain reproducible. Put registrations in mod
initialization code, not in action callbacks.

## API guides

| Reference | Covers |
| --- | --- |
| [Terrain and generator profiles](API-Worldgen-Terrain) | Saved profiles, raw sources, height envelopes, population and previews. |
| [Biome and region overrides](API-Worldgen-Biome-Region-Overrides) | Optional packages that target native or custom Overworld generation. |
| [Spatial fields and anchors](API-Worldgen-Spatial-Fields) | Shared deterministic geographic values and content selectors. |
| [Materials and carvers](API-Worldgen-Materials-and-Carvers) | Block-state rules, cave shapes and composition. |
| [Features and placements](API-Worldgen-Features-and-Placements) | Reusable features, scheduled placement rules, direct placement, previews, and rejection reasons. |
| [Trees](API-Worldgen-Trees) | Procedural, vanilla-adapter, and structure-backed tree features. |
| [Local structures](API-Worldgen-Local-Structures) | Registering, transforming, exporting, and placing a structure. |
| [Structure documents](API-Worldgen-Structure-Format) | Palettes, blocks, markers, processing order, validation, and links to the detailed format guides. |
| [Structure geometry](API-Worldgen-Structure-Geometry) | Compact primitives such as fills, shells, lines, cylinders, and voxel maps. |
| [Structure composition](API-Worldgen-Structure-Composition) | Templates, transforms, repeats, choices, and conflict policies. |
| [Structure processors](API-Worldgen-Structure-Processors) | Deterministic replacement, decay, erosion, deposit, selectors, and protected cells. |
| [Lua structures](API-Worldgen-Structure-Lua) | Authoring the same structure model with Lua tables or the builder API. |
| [Structure inventory loot](API-Worldgen-Structure-Loot) | Fixed and randomized inventory contents in structures. |
| [Structure terrain placement](API-Worldgen-Structure-Terrain) | Surface sampling, rigid fitting, foundations, terraces, conforming paths, excavation, and site checks. |
| [Regional structures](API-Worldgen-Regional-Structures) | Deterministic multi-chunk structures assembled from local templates. |
| [Surfaces](API-Worldgen-Surfaces) | Reusable deterministic top-to-bottom surface layer stacks. |
| [Biomes and biome sources](API-Worldgen-Biomes) | Biome identity, decorators, weather, spawns, surfaces, and climate selection. |
| [Ores](API-Worldgen-Ores) | Ore generation rules, placement limits, lookup, and overrides. |

The World content debug export lists declarations, ordering, selected biome sources, and generation
diagnostics. It is useful when a declaration loads successfully but does not appear where expected.
