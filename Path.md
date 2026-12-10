# Path

A line of points you draw in the scene, such as the bottom corners of a room or the run of a wall. [Solid Script](Solid-Script) shapes follow it, so one script fits any shape you trace.

![Drag a corner of a baseboard path, then close the loop](images/path-edit.gif)

**Three ways to use one:**

- **Path input:** a script with an `Input` line of **Type** `Path` keeps its own path. Try the **Baseboard** example (**Examples… → Basics**).
- **Path object:** **Solid Model → Add Shape → Path** adds a path that stands on its own. Name it in the [Outliner](Outliner); any script's Path input can follow it.
- **Path Array:** a modifier that repeats an object along a path (see below).

### Draw and edit

Select the object and click **Edit** at its center (Bounds tool). The status bar shows **Path** (or **Generator** for a script or Path Array) and the path tools appear.

| Action | Input |
|---|---|
| Select a point or stretch | **Click** it |
| Add to / toggle the selection | `Shift+Click` / `Ctrl+Click` |
| Box-select points | **Drag** on empty space (`Shift` adds, `Ctrl` toggles) |
| Move the selected points | **Drag** one. Snaps to the grid, or onto corners, edges and faces with **Vertex** / **Edge** / **Face** snapping on; hold `Shift` to flip snapping |
| Lock the drag to one axis | `X`, `Y` or `Z` while dragging (same key frees it) |
| Add a point | `Ctrl+Click` empty space: goes after the last selected point |
| Insert a point on a stretch | **Double-click** its line; the shape stays the same |
| Remove points | `Delete`, or **Delete Point** in the Inspector (a path keeps at least two points) |
| Cancel a drag, clear the selection, back to Bounds | `Escape` |

Each drag is one undo step.

### Path tools

![Tracing a loop, closing it, making it smooth, then twisting one point](images/path-tools.gif)

A bar at the bottom of the view while you edit a path. Tools act on the selected points and stretches, or on the whole path when nothing is selected. Each click is one undo step; a faded tool can't act right now.

![The path tools bar](images/path-tools-bar.png)

| Tool | Key | What it does |
|---|---|---|
| **Add Point** | `E` | Adds a point after the selected point, or at the end of the path |
| **Subdivide** | `K` | Adds a point halfway along stretches, keeping the shape |
| **Delete Points** | `Del` | Removes the selected points |
| **Straight** / **Smooth** / **Bezier** / **Arc** / **Quadratic** | `Shift+1` … `Shift+5` | Sets how stretches bend: sharp corners, smooth curves, two handles, part of a circle, one handle. The lit one is the kind they share |
| **Closed** | `C` | Joins the last point back to the first, or opens the path (needs three points) |
| **Reverse** | `Shift+R` | Runs the path the other way |
| **Twist −45°** / **+45°** | `[` / `]` | Turns whatever follows the path (such as a sweep) about the path. `Shift` for 15° steps |
| **Twist** readout | `Alt+T` | Shows the twist; click to take it off |
| Select all / none | `Ctrl+A` / `Alt+A` | Selects every point of the path, or none |

A twisted path shows violet lines and coils. Drag the diamond on a selected point's line to twist it by hand (snaps while grid snapping is on, `Shift` flips it, `Escape` takes it back).

### Repeat an object along a path

![Add a Path Array to the cube, set Count, then drag and add path points](images/path-array.gif)

Select the object, click **Add Modifier → Path Array**, then **Edit** to shape its path. Copies spread evenly from the path's start to its end, the original at the start.

| Option | What it does |
|---|---|
| **Count** | Number of copies, including the original |
| **Path** | **Own Path** (draw it with **Edit**) or a Path object picked by name to follow |
| **Align** | On: each copy turns as the path turns and rolls with its twist. Off: copies keep the object's facing |

### Options

| Option | What it does |
|---|---|
| Choice beside a Path input's name | **Own Path** keeps the input's own path, or pick a Path object by name to follow it. Moving or editing that object rebuilds the script |
| **Closed** | Join the last point back to the first |
| **Point X / Y / Z** | Exact position of the selected point |
| **Twist** | Twist of the selected points in degrees (a dash where they differ) |
| **Stretch** | How the path runs to the next point: **Straight**, **Quadratic** (bends toward one **Control** handle), **Bezier** (**Out** and **In** handles), **Smooth** (runs through its neighbours, no handles) or **Arc** (a true circular arc of **Arc Degrees**, turning about **Arc Axis**) |
| **Save Path** / **Open Path** | Save the path as an `.aipath` file / read one in. You can also drop an `.aipath` file on the row |

Curved stretches show their handles while selected; drag them like points.
