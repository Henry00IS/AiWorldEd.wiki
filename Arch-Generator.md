# Arch Generator

Fills a box with an arch, a wall with an arched opening, or a tunnel.

![Adding an arch](images/arch-generator.gif)

**Where:** select the solid model (or a brush) → Properties → **Solid Model → +Arch**.

1. Click **+Arch**. An arch volume appears.
2. Resize the box with the [Bounds Tool](Bounds-Tool). The arch refits to it.
3. Choose a **Style** and adjust the options.

| Option | What it does |
|---|---|
| **Style** | **Voussoir ring** (arch of stones), **Wall with opening** or **Tunnel** |
| **Span Along** | Which way the arch spans: X or Z |
| **Shape** | **Round** half circle, or **Stretch to top** for a tall ellipse |
| **Segments** | Smoothness of the curve. 32 = 64 per full circle |
| **Sweep °** | How much of the half circle to build. 180 = full arch |
| **Start From** | Where a partial sweep sits: **Centre**, **Left** or **Right** |
| **Thickness** | Depth of the ring, or pier width for a wall |
| **Cap Textures** | Own textures for flat **Top Faces** and **Bottom Faces** |
| **Smooth Shading** | Curved faces below this angle look smooth. 0 = faceted |
| **Operation** | **Add**, **Subtract** or **Intersect** (also `A`) |

> **Tip:** Pick **Tunnel** and set it to **Subtract** to cut an arched doorway through a wall.
