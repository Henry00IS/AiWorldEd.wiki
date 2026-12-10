# Modifier Volumes

Boxes that change the brushes inside them: bevel, repeat, mirror, lean, smooth or shatter. Your brushes stay as they are; **Bake to Brushes** makes the result permanent.

**Where:** **Add → Brushes**.

![Add Brushes menu](images/menu-add-brushes.png)

1. Add a volume and place it over your brushes.
2. Select the volume. Its **stack** shows in the Inspector.
3. Click **Add Modifier** to stack more, e.g. Bevel, then Mirror. They run top to bottom. The menu lists **Duplicate** modifiers (Linear Array, Radial Array, Transform Array, Path Array, Mirror) and **Finish** modifiers (Shear, Bevel, Smooth Shading, Physics Shatter), then **Solid Script** (runs a [Solid Script](Solid-Script) on the content).

![Bevel volume](images/bevel-volume.png)

| Volume | What it does |
|---|---|
| **Bevel** | Chamfers or rounds outer edges |
| **Array** | Repeats content in a line |
| **Radial Array** | Repeats content around an axis: colonnades, spiral stairs |
| **Transform Array** | Repeats the same move and turn: spirals, fans |
| **Mirror** | Adds a mirrored copy |
| **Shear** | Leans content along one axis |
| **Smooth Shading** | Smooths curved surfaces without changing shape |
| **Physics Shatter** | Breaks content into pieces and blasts them apart: see [Physics Shatter](Physics-Shatter) |
| **Modifier Volume** | Empty stack: build your own |

![Array volume](images/array-volume.png)

### Modifiers on one brush or group

No volume needed: select a single brush or CSG group and use **Add Modifier** in its **Modifiers** section. The modifiers work on that object only. **⋯ → Bake to Brushes** makes it real and clears the stack.

![Adding a Bevel to a brush](images/brush-modifiers.gif)

### Stack controls

| Control | What it does |
|---|---|
| **Capture** | **Whole Groups** copies a group with all its brushes; **Single Brushes** works brush by brush |
| **⋯ menu** | **Bake to Brushes** (make it real geometry), **Copy All Modifiers**, **Paste Modifiers**, **Unfold All**, **Fold All** |
| **Card menu** | **Move up**, **Move down**, **Move to top**, **Move to bottom**, **Duplicate**, **Delete**, **Copy**, **Paste Settings** |
| **Card header** | Drag it to reorder, click it to fold. 👁 shows or mutes the modifier |

### Common options

| Modifier | Key options |
|---|---|
| **Bevel** | **Distance** and **Width Mode** (how it is measured: **Offset**, **Width**, **Depth**, **Percent**, **Absolute**), **Segments** (more = rounder), **Profile** (0.25 = straight chamfer, 0.5 = round), **Limit Method** (**Angle**: only edges sharper than **Max Angle**), **Clamp Overlap** (stops bevels crossing), **Corner** (**Simple** or **Planar Patch**), **Strip Normals** (**Smooth** for soft shading), **Texture** layout |
| **Array** | **Count** (includes the original), **Spacing** (**Fixed Step**, **Relative To Size**, **Fit Distance**, **Size × Plus Step**), **Axes** (**Volume** or **World**), **Start / End Cap**, **Randomize** (offset, rotation, scale from a **Seed**) |
| **Radial Array** | **Distribution** (**Full Ring**, **Arc**, **Angle Step**), **Axis**, **Radius**, **Rise per Step** (helix), **Rotate Copies** |
| **Transform Array** | **Move** and **Turn °** applied again per copy |
| **Path Array** | Spreads copies evenly along a path: **Count** (includes the original), **Path** (**Own Path**, drawn with **Edit**, or a Path object picked by name), **Align** (copies turn and roll with the path). See [Path](Path#repeat-an-object-along-a-path) |
| **Mirror** | **Axis**, **Plane** (**Volume Center**, **Negative Side** or **Positive Side**), **Bisect** (cut at the plane so halves meet), **Flip**, **Readable Text** |
| **Shear** | **Shear Axis**, **Along**, **Angle °** or **Factor**, **Pivot** |
| **Smooth Shading** | **Max Angle**: faces meeting below it look smooth. 0 = flat |
