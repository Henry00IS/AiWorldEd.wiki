# Curve Editor

Draw the outline of a turned shape. The [Column Generator](Column-Generator) spins this curve around its axis, so one curve can make a pillar, a bottle, a syringe or a screwdriver.

![Browsing presets](images/curve-editor-presets.gif)

**Where:** select a column → Properties → **Column → Profile**. Click the preview strip (or focus it and press `Enter` / `Space`). The editor opens beside the inspector.

**How to read the graph:** left (`x0`) is the bottom of the column, right (`x1`) is the top. Height is the radius: `y1` is half the box width.

The window closes with `Escape`, the **×** button, a click outside it, or when you select something else. Drag the title bar to move it and the bottom-right corner to resize it. Every change shows on the column right away.

## Presets

Pick a ready-made curve from **Presets…** in the toolbar. Hover an entry to see what it is and how big to make the box.

- **New Curve**: **Reset to 1.0 / 0.5 / 0.0** start over with one flat line.
- Then by category: Columns, Column Shafts, Bases & Capitals, Piers & Buttresses, Walls, Beams & Trim, Brackets & Corbels, Towers & Monuments, Furniture Legs & Feet, Posts & Newels, Spindles & Balusters, Finials & Ornaments, Lighting, Bottles & Containers, Medical, Tools & Hardware, Blades & Paddles, Antennas, Misc Props.
- With the list focused, `↑` / `↓` step through the presets and apply each one.
- The list shows the preset's name until you edit the curve.

## Points and segments

![Adding, moving and bending points](images/curve-editor-points.gif)

| Action | How |
|---|---|
| Add a point | **Double-click** the graph |
| Select | Click a point or a segment |
| Select several | Drag a box on empty space. `Shift` adds, `Ctrl` toggles. `Ctrl+A` selects all |
| Move | Drag a point. With several selected, they move together |
| Scale several | Drag an edge or corner of the box around the selected points |
| Exact position | Type **Point X** and **Y** under the graph |
| Delete | `Delete` / `Backspace` or **Delete**. The two end points (diamonds) always stay and only move up and down |
| Bend | Pick a mode, then drag the handles that appear |
| Zoom / pan | Mouse wheel / drag with the middle or right mouse, or `Alt` + drag |

| Button | Key | What it does |
|---|---|---|
| **Linear** | `1` | Straight segment |
| **Quadratic** | `2` | Bent by one control |
| **Bezier** | `3` | Bent by two handles |
| **Detail** | | How many steps a bent segment uses (1 to 64). More is smoother |
| **Straighten** | | Makes the segment a straight line |
| **Flatten** | | Levels the segment at its average height |
| **Mirror** | | Mirrors the curve left to right (turns the column upside down) |
| **Flip** | | Flips the curve upside down (thin becomes thick) |
| **Undo / Redo** | `Ctrl+Z` / `Ctrl+Y`, `Ctrl+Shift+Z` | Steps through your changes |
| **Snap** + step | Hold `Shift` while dragging to swap | Snaps points and handles to the grid. The field sets the step (up to 1) |
| **Frame** | `F` | Fits the whole curve into view |
| **Rotate** | `R` | Turns the view 90°: bottom of the column at the bottom |

Mode, Detail, Straighten and Flatten act on the selected segment, or on the segment after the selected point.

## Cross-sections

Each segment has its own shape across. Select a segment (or the points around it) and pick a **Section**, or press `S` to cycle through them.

![Cycling sections and twisting](images/curve-editor-sections.gif)

| Section | Shape | Extra options |
|---|---|---|
| **Round** | Circle, using the column's **Sides** | |
| **Square** | Square | **Corner**, **Corner Sides**, **Side**, **Fixed depth** |
| **Polygon** | Regular polygon | **Sides** (3, 4, 5, 6, 8 or 12), **Corner**, **Corner Sides** |
| **Cross** | Plus shape | **Arm Width** |
| **Bar** | Flat bar or blade | **Thickness**, **End**, **Side** |
| **Stadium** | Rounded oblong | **Straight**, **Side**, **Fixed depth** |

| Option | What it does |
|---|---|
| **Corner** | Cuts the corners. 0 is sharp, 1 is the biggest cut |
| **Corner Sides** | Faces across each cut corner (1 to 8). 1 is a straight bevel, more is rounder |
| **Arm Width** | Thickness of each cross arm, as part of the width. Stays even when **Depth / width** stretches the cross |
| **Thickness** | Thickness of the bar at the bottom of the segment |
| **End** | Thickness of the bar at the top. The bar tapers between the two; 0 is a sharp edge, like a chisel or blade |
| **Straight** | Length of the flat sides of a stadium, as part of the width. The round ends use the column's **Sides** |
| **Side** | Which side follows the curve. **Mirror**: both. **−X only** / **+X only**: the other side stays straight. **Custom**: the −X side gets its own line |
| **Fixed depth** | Keeps the front and back flat while the width follows the curve, like a brick pier |
| **Blend** | Shows when the next segment has a different section. Morphs smoothly from it across this segment instead of stepping. Add a point to make the change shorter |
| **Rotation °** | Turns the whole segment around the column axis, like a block on a pole. Only this segment |
| **Twist °** | Turns the section gradually along the segment. Twist adds up: later segments start where this one ends |

Coloured bands on the graph show which segments have a special section; a blended segment fades between colours.

### Custom side: a second line

Set **Side** to **Custom** and a second line appears for the −X side. Switch lines with **Line → Main / −X side** or `Tab`. The other line fades and cannot be picked.

![Chef's Knife: the −X line keeps the spine straight](images/curve-custom-side.png)

## Base and Top markers

![Base and Top markers on the Doric Column](images/curve-editor-window.png)

**Base** and **Top** add dashed markers. The part below Base and above Top keeps a fixed height when you stretch the column, so a base or capital never gets squashed.

- Click **Base** or **Top** (in the editor or under the Profile strip) to switch a marker on or off. It comes back where it was.
- Drag the marker line to move it. Right-click it to switch it off.
- The fixed heights are the column's **Fixed Base / Top Height**.

## Worked examples

Pick these presets to see what the editor can do.

**Syringe** (set the box to about 0.03 × 0.14 m)

![Syringe preset](images/curve-syringe.png)

- Straight **Linear** segments with vertical steps make the barrel, flange and plunger.
- A thin **Stadium** segment makes the oval finger grip.
- A **Cross** segment (**Arm Width** 0.16) makes the plunger rod.

**Phillips Screwdriver** (about 0.032 × 0.25 m)

![Phillips Screwdriver preset](images/curve-phillips-screwdriver.png)

- A **Polygon** with 8 **Sides** makes the octagonal handle; **Quadratic** segments round its ends.
- The shaft stays **Round**.
- Two short **Cross** segments with **Blend** on morph the round shaft into the cross tip, which tapers to a point.

**More to try:** **Flathead Screwdriver** (a **Bar** whose **End** is thinner than its **Thickness**), **Chef's Knife** (**Custom** side), **Twisted Octagonal Column** and **Solomonic Column** (**Twist**), **Block Stack** (**Rotation**).

## Save and share curves

| Control | What it does |
|---|---|
| Name field + **Save** | Saves the curve as a `.aicurve` file. With a [project](Project-Folder) open, it goes to the project's **Curves**; otherwise it downloads |
| **Load** | Loads a saved curve, or **From Disk…** |
| Drag and drop | Drop a `.aicurve` from the [project panel](Project-Folder) or your desktop onto the Profile strip. Drag the strip onto another curve field or into the [chat](Collaborate) to share it |

In a [room](Collaborate), the **Save Curve** / **Load Curve** dialog also shows **Local** (your own curves) and **Remote** (the owner's curves, read-only).
