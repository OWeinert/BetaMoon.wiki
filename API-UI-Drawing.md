# UI prepared and raw drawing

[Lua API](API-Documentation) / [Client screens](API-Client-UI) / [Components and themes](API-UI-Components)

## Prepared drawing

Register a leaf component with `paint(view)` and explicit `size` hints. The read-only view contains width,
height, detached props and observed state/data access. Return a dense list of commands. The builder runs on
relevant changes or resize, outside paint. Drawing and supported property animations replay without Lua.
Invalid initial paint rejects the candidate; invalid later rebuild retains the last usable program and matching
hit geometry. Invalid intermediate animation samples retain the last valid frame and can recover.

```lua
betamoon.client.ui.components:add {
  key = "mymod:ring", size = { width = 80, height = 80 },
  paint = function(view)
    return {
      { op = "ring", x = 40, y = 40, inner = 22, outer = 32,
        start = -90, sweep = 270, color = "#55AAFF" },
      { op = "hitCircle", name = "ring", x = 40, y = 40, radius = 32 }
    }
  end
}
```

Coordinates are element-local. Numeric expressions accept constants or
`{source = "width"|"height"|"property", property = "value", factor = 1, offset = 0}`. The property name is
required only for property sources and must identify a declared numeric property. Expressions are affine;
there is no per-vertex/per-pixel Lua callback. Use normalized template `fraction` for slider/progress geometry.

| `op` | Fields (besides op) |
| --- | --- |
| `rect` | x/y default 0; required width/height; color default white. |
| `line` | x1/y1 default 0, required x2/y2; width default 1; color. |
| `mesh` | mode triangles/lines/quads (default triangles), dense flat x/y vertices, color. |
| `ring` | x/y/inner/start default 0; required outer; sweep default 360 degrees; segments 3..512 (default 64); color. |
| `text` | Required text; font default native; x/y default 0; color; shadow default true. |
| `image` | Required prepared image/drawable name and width/height; x/y default 0. |
| `pushTransform` | x/y default 0, scaleX/scaleY default 1, rotation default 0 degrees. |
| `popTransform` | No additional fields. |
| `pushClip` | x/y default 0; required width/height. |
| `popClip` | No additional fields. |
| `hitRect` | Required name/width/height; x/y default 0. |
| `hitCircle` | Required name/radius; x/y default 0. |
| `hitPolygon` | Required name and dense flat x/y vertices of a simple polygon. |

Push/pop operations must balance. Clip/transform samples apply to both painting and named hit regions.
Polygon edges are included; self-intersections and degenerate shapes fail validation. Zero-radius circles
are empty. A leaf is also clipped to its arranged bounds. Optional custom `input(ctx, event)` handles routed
interaction; return boolean or consume/capture/release/focus flags. Raw leaves can supply `hit(view)` using
the same prepared command grammar.

Per leaf: 1024 drawing commands, 65536 vertices, 8192 expressions, 256 named hit regions, 8192 hit vertices,
65536 text units. Per document, the maximum selected drawing cost is 4096 commands, 65536 vertices, 32768 expressions,
16384 hit vertices and 131072 text units. Stored template alternatives additionally have aggregate limits
of 16384 commands, 262144 vertices, 131072 expressions and 524288 text units. Exceeding limits rejects
the candidate.

## Resources

Declare `resources` on the consuming screen. Names are unique across its resource groups; at most 128 names
and 4 MiB metadata. Preparation resolves resources outside paint. Resource revisions close with their screen
or owner. In compatible refresh, resources are prepared before the old revision is retired.

| Group | Declaration |
| --- | --- |
| `images` | `{name = {source = textureInput, nearest = true}}`; asset reference/key/path/descriptor or native whole image. |
| `meshes` | `{name = {mode = "triangles", vertices = {x1,y1,...}}}`; modes triangles/lines/quads. |
| `buffers` | Same geometry plus stride 2 (xy, default) or 4 (xyuv); complete primitives required. |
| `programs` | `{name = {vertex = "GLSL source", fragment = "GLSL source", uniforms = {tint = 4}}}`. |
| `targets` | `{name = {width = 128, height = 128, depth = false}}`; each axis 1..4096, at most 4194304 pixels. |
| `drawables` | Solid `{color = "#203040"}` or `{image = "atlas", x = 0, y = 0, width = 16, height = 16, border = 4}`. |
| `fonts` | `{name = {image = "atlas", lineHeight = 8, fallback = 63, glyphs = {...}}}`. |

Image regions use drawables rather than native atlas-cell references as image sources. `border` enables
nine-slice drawing. Font glyphs contain codepoint (Unicode integer or one-character string), optional x/y,
width/height/offsetX/offsetY, and required advance. A font has 1..4096 unique glyphs and must contain its
fallback glyph; lineHeight is 1..512. Atlas coordinates are validated against the prepared image.

GLSL sources are limited to 262144 characters each. Uniforms declare float vector sizes 1..4, integer -1,
or a 16-value matrix. There are at most 64 declared uniforms. Mesh arrays contain at most 32768 coordinate
values; buffer arrays at most 65536. Owned graphics resources use conservative budgets of 64 MiB per script
and 256 MiB globally, including resources awaiting actual disposal. Unsupported shaders/targets or missing
assets reject preparation rather than silently changing the requested graphics.

Asset images follow [asset reload and texture-pack overrides](Asset-Texture-Packs). Same-sized animation
frames upload outside Lua paint; dimension changes require a prepared revision. Native images retain engine
ownership and filtering. Bitmap fonts and image commands use prepared names rather than native object views.

## Explicit raw graphics

A component may choose `rawDraw(frame)` instead of paint/build. This is an explicit per-frame Lua callback,
with the corresponding Lua/Java crossing cost. Keep ordinary controls and prepared drawing on the prepared
path. At most 32 raw contributions are allowed per document.

Raw method colors use ARGB integers (default white); prepared command colors also accept hex strings.

The callback receives an expiring `frame.gl` facade, detached props/data, local bounds, viewport dimensions,
logical/pixel clip, transform/inverse, elapsed time, delta, partialTick and opacity. Its native entry is read-only.
It cannot publish UI state, request gameplay actions, open/close screens or acquire resources. Prepare resources
in the screen declaration. Its graphics authority exists only during this render callback; retaining the facade
or calling GL operations from arbitrary callbacks is unsupported.

| Graphics method | Purpose |
| --- | --- |
| `:color(argb)` | Set current vertex color. |
| `:mesh(name, color?)`, `:buffer(name)` | Draw prepared geometry. |
| `:vertices(mode, xyValues, color?)` | Bounded immediate batch, at most 32768 numeric coordinate values. |
| `:texture(unit, name?)` | Bind a prepared image; nil unbinds. |
| `:program(name?)` | Bind a prepared GLSL program; nil disables it. |
| `:uniform(name, ...)` | Assign the declared float vector, 1..4 values. |
| `:uniformInt(name, value)` | Assign a declared integer uniform. |
| `:uniformMatrix(name, values)` | Assign 16 column-major values. |
| `:target(name?)` | Bind an owned target; nil restores the host target/viewport/clip. |
| `:clear(color?, depth?)` | Clear the current target inside the applicable clip. |
| `:enable(capability, enabled)` | blend/depth/lighting/cull/texture/alpha/stencil. |
| `:blend(source, destination)` | zero/one/src_alpha/one_minus_src_alpha/dst_alpha/one_minus_dst_alpha/src_color/one_minus_src_color/dst_color/one_minus_dst_color. |
| `:push()`, `:pop()` | Balanced model transform stack. |
| `:translate(x,y,z?)`, `:scale(x,y,z?)`, `:rotate(degrees)` | Local transforms; z defaults to 0/1 respectively. |
| `:ortho(left,right,bottom,top,near?,far?)` | Multiply an orthographic transform; default near/far -1/1. |

Incoming state uses the host target/viewport, element-local transform and clip, alpha blending and white
color; the host restores its graphics state afterward, including matrices, fixed state, client arrays,
texture units, program/buffer/target bindings. Failure disables the contribution, restores host state and
reports the error at a subsequent update. Direct unrestricted native GL can still corrupt/delete shared
resources, violate the state contract or crash the driver; the raw pass is an advanced trusted escape hatch,
not a complete graphics sandbox.

Examples: [Prepared components](https://github.com/OWeinert/BetaMoon/blob/feature/shared-ui-screens/examples/03_adv_26_prepared_ui_components.lua), [Raw graphics](https://github.com/OWeinert/BetaMoon/blob/feature/shared-ui-screens/examples/03_adv_27_raw_ui_graphics.lua).
