# Trees and local structures

[Lua API](API-Documentation) / [World generation](API-World-Generation) / Trees and local structures

This former combined reference is now split into focused pages:

- [Trees](API-Worldgen-Trees) covers vanilla-style, procedural, and structure-backed trees.
- [Local structures](API-Worldgen-Local-Structures) covers registration, placement processors, metadata transforms,
  and export.
- [Structure documents](API-Worldgen-Structure-Format) begins the detailed document-format reference.
- [Structure terrain placement](API-Worldgen-Structure-Terrain) covers fitting, foundations, terraces, conforming,
  excavation, and site profiles.

Trees and local structures both return reusable feature references. Schedule them with
[placements](API-Worldgen-Features-and-Placements), use local structures as
[regional pieces](API-Worldgen-Regional-Structures), or call `preview`/`place` from an authoritative callback.
