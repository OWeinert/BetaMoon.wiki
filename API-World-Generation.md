# World generation

[Lua API](API-Documentation) / World generation

Generation changes affect newly generated terrain, not existing chunks. Feature and placement declarations currently run after vanilla population. The named stages establish deterministic ordering and are reserved for more precise population hooks in later releases. Compiled surfaces run against the raw overworld chunk buffer immediately after vanilla builds its surface. Regional structures apply only the part of a saved structure plan that intersects the chunk being generated or loaded.

## APIs

<a id="betamoonworldgenoresadddefinition"></a>
<a id="ore-field-definitions"></a>
<a id="ore-lookup"></a>
<a id="ore-reference"></a>
<a id="ruleoverridedefinition"></a>
<a id="betamoonworldgenbiomesadddefinition"></a>
<a id="biome-field-definitions"></a>
<a id="climate-ranges"></a>
<a id="weatherrain-and-weathersnow"></a>
<a id="spawns"></a>
<a id="biome-lookup"></a>
<a id="biome-reference"></a>
<a id="biomeoverridedefinition"></a>

| Reference | Covers |
| --- | --- |
| [Features and placements](API-Worldgen-Features-and-Placements) | Reusable terrain features, scheduled placement rules, and direct placement. |
| [Trees and local structures](API-Worldgen-Trees-and-Structures) | Reusable trees, structure templates, processors, transforms, and export. |
| [Structure terrain placement](API-Worldgen-Structure-Terrain) | Surface sampling, footprint fitting, foundations, terraces, site profiles, and terrain markers. |
| [Regional structures](API-Worldgen-Regional-Structures) | Deterministic multi-chunk structures assembled from local templates. |
| [Ore generation](API-Worldgen-Ores) | Ore rules, placement limits, lookup, references, and overrides. |
| [Surfaces](API-Worldgen-Surfaces) | Reusable deterministic top-to-bottom surface layer stacks. |
| [Biomes](API-Worldgen-Biomes) | Biome surfaces, climate, weather, trees, spawn lists, lookup, and overrides. |
