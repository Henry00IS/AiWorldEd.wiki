# Edit Mode

Edit the vertices, edges and faces of one object.

![Moving a face in Edit Mode](images/edit-mode.gif)

**Where:** viewport tool bar, **Object Mode ▾** → **Edit Mode**. **Shortcut:** `Tab`

1. Select an object and press `Tab`.
2. Pick **Vertex**, **Edge** or **Face** (`1` `2` `3`).
3. Click a part (`Shift+Click` adds, `Ctrl+Click` toggles). Move it with the **Move**, **Rotate** or **Scale** buttons, or press `G` / `R` / `S`.
4. Press `Tab` to return to Object Mode.

The tool bar gets **Mesh**, **Vertex**, **Edge** and **Face** menus:

| Command | Key | What it does |
|---|---|---|
| **Knife Topology Tool** | `K` | Click an edge to add a vertex on it |
| **Loop Cut** | `Ctrl+R` | Cut a ring of edges around the shape and slide it |
| **Merge Vertices** | `M` opens the menu | Join vertices **At Center**, **At First**, **At Last** or **By Distance** (weld close ones) |
| **Delete** | `Backspace` or `X` | Remove the selection and the faces that use it |
| **Dissolve** | `Delete` | Remove the selection but keep the surface closed (faces join up) |

The **Align** menu snaps vertices **To Grid** or flattens them on X, Y or Z. See [Align](Align).

> **Tip:** Brushes must stay convex. Moving whole faces keeps them valid.
