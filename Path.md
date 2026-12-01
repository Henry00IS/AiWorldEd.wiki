# Path

A line of points you draw in the scene, such as the bottom corners of a room or the run of a wall. [Solid Script](Solid-Script) shapes follow it, so one script fits any shape you trace.

![Drag a corner of a baseboard path, then close the loop](images/path-edit.gif)

**Two kinds:**

- **Path input:** a script with an `Input` line of **Type** `Path` keeps its own path. Try the **Baseboard** example (**Examples… → Basics**).
- **Path object:** **Solid Model → Add Shape → Path** adds a path that stands on its own. Name it in the [Outliner](Outliner); any script's Path input can follow it.

### Draw and edit

Select the object and click **Edit** at its center (Bounds tool). The status bar shows **Generator**.

| Action | Input |
|---|---|
| Select a point or stretch | **Click** it |
| Add to / toggle the selection | `Shift+Click` / `Ctrl+Click` |
| Box-select points | **Drag** on empty space (`Shift` adds, `Ctrl` toggles) |
| Move the selected points | **Drag** one. Snaps to the grid; hold `Shift` to flip snapping |
| Lock the drag to one axis | `X`, `Y` or `Z` while dragging (same key frees it) |
| Add a point | `Ctrl+Click` empty space: goes after the last selected point |
| Remove points | `Delete`, or **Delete Point** in the Inspector (a path keeps at least two points) |
| Cancel a drag, clear the selection, back to Bounds | `Escape` |

Each drag is one undo step.

### Options

| Option | What it does |
|---|---|
| Choice beside a Path input's name | **Own Path** keeps the input's own path, or pick a Path object by name to follow it. Moving or editing that object rebuilds the script |
| **Closed** | Join the last point back to the first |
| **Point X / Y / Z** | Exact position of the selected point |
| **Stretch** | How the path runs to the next point: **Straight**, **Quadratic** (bends toward one **Control** handle), **Bezier** (**Out** and **In** handles), **Smooth** (runs through its neighbours, no handles) or **Arc** (a true circular arc of **Arc Degrees**, turning about **Arc Axis**) |
| **Save Path** / **Open Path** | Save the path as an `.aipath` file / read one in. You can also drop an `.aipath` file on the row |

Curved stretches show their handles while selected; drag them like points.
