# Shape Generators

Round and angled shapes that fill a box: cylinder, cone, sphere, capsule, torus, pipe, pyramid, prism, rhombicuboctahedron, icosphere and hollow box. They stay editable until you convert them.

![Shape generators](images/shape-generators.png)

**Where:** select the solid model (or a brush) → Properties → **Solid Model → Add Shape**.

1. Click a shape icon. A volume with the shape appears.
2. Resize the box with the [Bounds Tool](Bounds-Tool). The shape refits to it.
3. Adjust its options. **Convert to Brush** turns it into plain brushes.

| Shape | Options |
|---|---|
| **Cylinder** | **Sides**: faces around (more = rounder) |
| **Cone** | **Sides** · **Top Radius**: 0 = pointed, higher cuts it flat (lampshade, tapered pillar) |
| **Sphere** | **Sides** · **Shape**: **Full Sphere** or **Dome** (top half, flat base) · **Rings**: bands bottom to top |
| **Capsule** | **Sides** · **Cap Rings**: bands on each rounded end |
| **Torus** | **Ring Sides** · **Tube Sides** (even = flat top to walk on) · **Tube Thickness** (0.5 closes the hole) · **Sweep Angle**: below 360 makes an open bend, like a pipe elbow |
| **Pipe** | **Sides** · **Wall Thickness** in metres · **Sweep Angle**: below 360 makes a curved wall or tunnel lining |
| **Pyramid** | **Top Size**: 0 = pointed, higher cuts it flat, 1 = box |
| **Prism** | **Sides**: 3 = gable roof, 6 = hexagon · **Axis**: **Along Z**, **Along X** or **Upright** |
| **Rhombicuboctahedron** | A cube with its edges and corners cut off at 45° · **Precision**: **Grid Aligned** keeps every corner on the grid, **Precise** is the true shape with square faces |
| **Icosphere** | A sphere of even triangles · **Subdivisions** 1 to 4: 1 = 20 triangles, each step splits every triangle into four |
| **Hollow Box** | **Wall Thickness** for walls, floor and ceiling · **Open Top** leaves the ceiling out |

![Icosphere and rhombicuboctahedron](images/shape-polyhedra.png)

### Texture and shading options

| Option | What it does |
|---|---|
| **Texture, U/V Scale, U/V Offset, Rotation** | Which texture and how it sits |
| **Wrap** (cylinder, cone, sphere, capsule) | **Tile Per Metre** (whole repeats about once per metre, seam closes), **Stretch** (once around and once bottom to top) or **Tile** (**Repeat Around** times; **Along**: **Match Texel Density** for square tiles or **Repeat Count**) |
| **Cap Textures** | Own textures for flat **Top Faces** and **Bottom Faces**, with their own scale, offset and rotation |
| **Smooth Shading** (curved shapes) | Faces meeting below this angle look smooth. 0 = faceted |
| **Keep Input** | Also pass the brushes it captures on to the modifiers below |

Add, subtract or intersect: use the **Additive**, **Subtractive** and **Intersecting** buttons in **Solid Model**, or press `A`.

> **Tip:** A **Subtractive** cylinder cuts round holes and tunnels.
