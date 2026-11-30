# Arch Generator

Fills a box with an arch, a wall with an arched opening, or a tunnel.

![Adding an arch](images/arch-generator.gif)

**Where:** select the solid model (or a brush) → Properties → **Solid Model → Add Shape → Arch**.

1. Click **Arch**. An arch volume appears.
2. Resize the box with the [Bounds Tool](Bounds-Tool). The arch refits to it.
3. Choose a **Style** and adjust the options.

| Option | What it does |
|---|---|
| **Style** | **Voussoir Ring** (arch of stones), **Wall With Opening** or **Tunnel** |
| **Span Along** | Which way the arch spans: **Along X** or **Along Z** |
| **Shape** | **Round** half circle, or **Stretch To Top** for a tall ellipse |
| **Segments** | Smoothness of the curve. 32 = 64 per full circle |
| **Sweep °** | Voussoir Ring only: how much of the half circle to build. 180 = full arch |
| **Start From** | Where a partial sweep sits: **Center**, **Left (on the ground)** or **Right (on the ground)** |
| **Thickness** | Depth of the ring, or pier width for a wall |
| **Texture, Scale, Offset, Rotation** | How the texture sits on the arch |
| **Smooth Shading** | Curved faces below this angle look smooth. 0 = faceted |
| **Keep Input** | Also pass the brushes it captures on to the modifiers below |

Add, subtract or intersect: use the **Additive**, **Subtractive** and **Intersecting** buttons in **Solid Model**, or press `A`. **Convert to Brush** turns it into plain brushes.

> **Tip:** Pick **Tunnel** and make it **Subtractive** to cut an arched doorway through a wall.
