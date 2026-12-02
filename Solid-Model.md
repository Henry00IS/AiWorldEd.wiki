# Solid Model (Brushes)

Build levels from brushes. **Additive** brushes add solid space; **Subtractive** brushes carve it away.

![Carving with a subtractive brush](images/solid-model-subtract.gif)

**Where:** select a brush or the solid model, then use **Solid Model** in the Inspector.

![Solid Model properties](images/solid-model-props.png)

1. Click a shape under **Add Shape**, e.g. the box.
2. Size it with the [Bounds Tool](Bounds-Tool).
3. Pick **Subtractive** (or press `A`) to carve with it.

| Control | What it does |
|---|---|
| **Inverted World** | Starts the model solid, so subtractive brushes carve out rooms. Pair it with a **Subtractive** brush: either one alone shows nothing |
| **Additive / Subtractive / Intersecting** (the three icons) | How the brush combines. `A` toggles additive and subtractive |
| **Pass-Through** (groups only) | The group acts like a folder: its brushes combine as if they weren't grouped |
| **To First / To Last** | Brushes apply in order. Move this one to the start or end |
| **Add Shape** | Adds a brush or a shape generator (hover an icon for its name) |

### Add Shape

| Icon | Adds |
|---|---|
| **Box Brush** / **Wedge Brush** | A plain box or ramp brush |
| **Cylinder, Cone, Sphere, Capsule, Torus, Pipe, Pyramid, Prism, Rhombicuboctahedron, Icosphere, Hollow Box** | [Shape Generators](Shape-Generators) |
| **Column** | [Column Generator](Column-Generator) |
| **Stairs** / **Curved Stairs** | [Stairs Generator](Stairs-Generator) |
| **Arch** | [Arch Generator](Arch-Generator) |
| **Blast Hole** | [Blast Hole](Blast-Hole) |
| **Solid Script** | A shape built by a [Solid Script](Solid-Script) |
| **Path** | A [Path](Path) object that Solid Script shapes can follow |

Generators stay editable: resize the box and the shape refits. **Convert to Brush** (in the Inspector) replaces it with the plain brushes it builds, so you can edit each by hand. Undo brings the generator back.

**Groups:** select brushes and press `Shift+G`. Select the group to set how it combines as a whole.

**Several models:** **Add → Brushes → Solid Model** adds another one. Brushes only combine with brushes of their own model; move them between models in the [Outliner](Outliner#move-to-model).

The level updates live while you move brushes.

> **Tip:** **Overlap** shading (`6`) shows every brush volume: cyan adds, orange subtracts, violet intersects.
