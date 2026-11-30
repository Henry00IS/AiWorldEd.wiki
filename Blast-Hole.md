# Blast Hole

Punches a ragged, broken hole through a wall. Change the **Seed** for a new shape.

![Blast holes with different seeds, then Bricks](images/blast-hole.gif)

**Where:** select the solid model (or a brush) → Properties → **Solid Model → Add Shape → Blast Hole**.

1. Click **Blast Hole** and place its box over a wall. The hole runs through the box's **Z** depth.
2. Press `A` (or click **Subtractive**) to cut it into the wall.
3. Pick a **Style** and change the **Seed** until you like the shape.

| Option | What it does |
|---|---|
| **Style** | **Jagged**: a ragged hole that fills the box · **Bricks**: knocks out whole bricks inside a star-shaped outline |
| **Seed** | Picks a different hole. The same seed always gives the same hole |
| **Fill Back** (Subtractive only) | Cuts the hole, then fills it with the same pieces, ready for [Physics Shatter](Physics-Shatter) to blow out |
| **Shape** (Jagged) | 0 = round outline, 1 = rectangle |
| **Jag Size** (Jagged) | Size of the broken chunks along the edge, in metres |
| **Bites** (Jagged) | Deep notches where big chunks of wall stay standing |
| **Spikes / Spike Length** (Bricks) | Number of spikes around the hole, and how deep the notches between them cut |
| **Roughness** | How deep the jags cut in (Bricks: how uneven the spikes are) |
| **Edge Detail** | Finer teeth and chips on the edge |
| **Brick Length / Brick Height / Bond** (Bricks) | Brick size and row pattern (**Running (half brick)**, **Third Bond**, **Stack Bond**). Match Physics Shatter to line up |
| **Jut Chance** (Bricks) | Chance an edge brick only loses its front, so its back juts into the hole |
| **Texture, Scale, Offset, Rotation** | Texture of the pieces and how it sits |
| **Use Wall Texture** | Copies the texture of the wall the box sits in |
| **Keep Input** | Also pass the brushes it captures on to the modifiers below |

> **Tip:** Turn on **Fill Back**, then add a **Physics Shatter** modifier to blow the hole out with physics.
