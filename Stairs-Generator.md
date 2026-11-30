# Stairs Generator

Fills a box with a straight flight of steps.

![Adding stairs](images/stairs-generator.gif)

**Where:** select the solid model (or a brush) → Properties → **Solid Model → Add Shape → Stairs**.

1. Click **Stairs**. A stairs volume appears.
2. Resize the box with the [Bounds Tool](Bounds-Tool). The steps refit to it.
3. Pick a **preset**, then fine-tune the options below.

| Preset | Looks like |
|---|---|
| **Plain Flight** | Box steps over a sloped slab (default) |
| **Solid with Landing** | Filled to the floor, 1 m landing on top |
| **Floating Treads** | Separate treads, nothing underneath |
| **Concrete Nosed** | Treads overhang a recessed riser |
| **Raked Riser** | Risers lean back under a small nose |
| **Stone Steps** | Solid blocks with a thick overhang |
| **Thin Slab** | Slim, modern folded look |
| **Steep Attic Stair** | Thin open treads for lofts |

| Option | What it does |
|---|---|
| **Ascend** | Direction the stairs climb: **Right**, **Left**, **Front** or **Back** |
| **Steps By** | **Target Rise** (step height) or **Step Count** |
| **Target Rise / Steps** | Step height in metres, or number of steps |
| **Landing** | Extra depth of the top step |
| **Nosing** | How far each tread overhangs the step below. 0 = plain |
| **Nose Height / Nose Bevel / Edge Chamfer** | Shape of the tread's front edge |
| **Underside** | **Sloped Slab**, **Solid To Floor** or **Floating Treads** |
| **Thickness / Tread Depth** | Slab thickness, or tread thickness when floating |
| **Face Textures** | Own textures for **Top**, **Sides** and **Bottom** |
| **Texture, Scale, Offset, Rotation** | How the texture sits on the steps |
| **Keep Input** | Also pass the brushes it captures on to the modifiers below |

Add, subtract or intersect: use the **Additive**, **Subtractive** and **Intersecting** buttons in **Solid Model**, or press `A`. **Convert to Brush** turns it into plain brushes.

> **Tip:** Make it **Subtractive** to cut a stairwell into solid ground.

### Edit handles

Select the stairs and click **Edit** at their center (Bounds tool). Drag the **Landing** handle to deepen the top step, or the **Target Rise** handle (when **Steps By** is **Target Rise**) to change the step height. Handles snap to the grid (`Shift` flips snapping); click one without moving to type a value, then `Enter`. `Escape` returns to Bounds.

![Dragging the Landing and Target Rise handles](images/stairs-edit.gif)

### Curved Stairs

**Add Shape → Curved Stairs** builds a curved or spiral staircase that fills the box.

| Option | What it does |
|---|---|
| **Steps** | Number of steps; the last one reaches the top of the box |
| **Sweep Angle** | How far the flight turns, in degrees. Over 360 winds into a spiral |
| **Inner Radius** | Inner edge relative to the outer. 0 = steps meet in the middle, around a pole |
| **Direction** | **Counter Clockwise** or **Clockwise** going up, seen from above |
| **Step Detail** | Pieces along each step's curve. More = rounder outer wall |
| **Fill To Floor** | On fills each step down to the floor (or the turn below). Off makes floating steps of **Step Thickness** |
| **Texture** options | As for [Shape Generators](Shape-Generators): texture, scale, offset, rotation, **Cap Textures**, **Smooth Shading** |
