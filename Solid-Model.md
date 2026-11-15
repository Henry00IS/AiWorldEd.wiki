# Solid Model (Brushes)

Build levels from box brushes. **Additive** brushes add solid space; **Subtractive** brushes carve it away.

![Carving with a subtractive brush](images/solid-model-subtract.gif)

**Where:** select a brush or the solid model, then use **Solid Model** in Properties.

![Solid Model properties](images/solid-model-props.png)

1. Click **+ Box Brush**.
2. Size it with the [Bounds Tool](Bounds-Tool).
3. Pick **Subtractive** (or press `A`) to carve with it.

| Button | What it does |
|---|---|
| **Additive / Subtractive / Intersecting** | How the brush combines. `A` toggles additive and subtractive |
| **To First / To Last** | Brushes apply in order. Move this one to the start or end |
| **+ Box Brush** | Adds a new box brush |
| **+Column / +Stairs / +Arch** | Adds a [Column](Column-Generator), [Stairs](Stairs-Generator) or [Arch](Arch-Generator) |
| **Inverted World** | Starts the model solid, so subtractive brushes carve out rooms. Pair it with a **Subtractive** brush: either one alone shows nothing |

The level updates live while you move brushes.

> **Tip:** **Overlap** shading (`6`) shows every brush volume: cyan adds, orange subtracts, violet intersects.
