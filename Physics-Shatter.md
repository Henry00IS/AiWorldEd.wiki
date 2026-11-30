# Physics Shatter

Breaks brushes into pieces and blasts them apart with real physics. **Simulate** keeps the pieces where they land.

![Shattering a brick wall](images/physics-shatter.gif)

**Where:** select a brush or group → **Modifiers → Add Modifier → Physics Shatter**, or **Add → Brushes → Physics Shatter Volume** and place it over your brushes.

1. Add Physics Shatter and pick a **Material**.
2. Aim the blast: **Impact** and **Direction** (the red arrow shows them), **Strength** and **Radius**.
3. Click **Simulate**. The pieces fly, settle and stay there, for everyone in the room. **Reset** puts the wall back together.

| Option | What it does |
|---|---|
| **Shatter** | On breaks the brushes. Off keeps each brush whole and just knocks it over, to collapse what you built |
| **Material** | **Glass**, **Tempered Glass**, **Stone**, **Concrete**, **Wood**, **Ceramic**, **Plaster**, **Brick** or **Custom**. Sets how cracks run and how pieces bounce |
| **Crack Size** | Typical piece size in metres. Smaller = more pieces |
| **Cracks** | **Pattern Default** (as the material cracks), **2D Through Thickness** (flat pieces, like a pane) or **3D Chunks** |
| **Brick Length / Height** (Brick) | Size of each brick |
| **Inside Texture** | Texture of the newly opened crack faces. Default uses the brush's texture |
| **Strength / Radius** | How hard the blast throws, and how far it reaches. With bricks, those farther away stay in the wall |
| **Impact X/Y/Z** | Where the blast hits, from the volume centre |
| **Direction X/Y/Z** | Which way it pushes |
| **Duration** | Longest the simulation runs (0.5–10 s). It stops early once everything rests |
| **Seed** | A different crack pattern. Same seed, same pieces |
| **Impact Detail / Spokes** | Smaller shards near the impact; number of radial cracks (glass) |
| **Thickness Axis / Grain Axis / Grain Stretch** | Which way flat cracks run through, and how much pieces stretch along a grain (wood, stone) |
| **Mortar Gap / Joint Jitter** (Brick) | Gap between bricks; random shift of the joints |
| **Max Pieces** | Most pieces made in total. Lower = fewer, bigger pieces |
| **Crack Faces** | **Projection** (**World Aligned** or **Box**), scale, offset and rotation of the crack texture |
| **Solver Iterations** | Physics passes per step. Higher stops pieces sinking into each other, but is slower |

Only the rows that matter for the chosen material show. **Custom** adds **Pattern** (any material's crack pattern) and the physics: **Density**, **Friction**, **Bounciness**, **Air Drag**, **Spin Drag**, **Blast Scale** and **Tumble**.

> **Tip:** Cut a [Blast Hole](Blast-Hole) with **Fill Back** on, then shatter the filled pieces to blow out a hole.
