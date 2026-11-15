# Edit Mode

Edit the vertices, edges and faces of one object.

![Moving a face in Edit Mode](images/edit-mode.gif)

**Where:** viewport tool bar, **Object Mode ▾** → **Edit Mode**. **Shortcut:** `Tab`

1. Select an object and press `Tab`.
2. Pick **Vertex**, **Edge** or **Face** (`1` `2` `3`).
3. Click a part (`Shift+Click` adds, `Ctrl+Click` toggles). Move it with the **Move**, **Rotate** or **Scale** buttons, or press `G` / `R` / `S`.
4. Press `Tab` to return to Object Mode.

### Select menu

![Select menu](images/menu-edit-select.png)

| Command | Key | What it does |
|---|---|---|
| **Select All** / **Select None** | `Ctrl+A` / `Alt+A` | Select every part / clear the selection |
| **Invert Selection** | `Ctrl+I` | Select what is not selected |
| **Select More** / **Select Less** | `Ctrl+]` / `Ctrl+[` | Grow by the neighbours / shrink from the outer ring |
| **Select Linked** | `Ctrl+L` | Add everything connected to the selection |
| **Select Loop** | `Alt+L` | Follow the edge loop from a selected edge, or a strip from two neighbouring faces |
| **Select Ring** | `Alt+R` | Step from selected edges across the faces into a ring, or a strip from two neighbouring faces |

### Mesh, Vertex, Edge and Face menus

| Command | Key | What it does |
|---|---|---|
| **Knife Topology Tool** | `K` | Click an edge to add a vertex on it. With snapping on it stops on grid lines; hold `Shift` to flip snapping |
| **Loop Cut** | `Ctrl+R` | Cut a ring of edges around the shape and slide it |
| **Merge Vertices** | `M` opens the menu | Join vertices **At Center**, **At First**, **At Last** or **By Distance** (weld close ones) |
| **Delete** | `Backspace` or `X` | Remove the selection and the faces that use it |
| **Dissolve** | `Delete` | Remove the selection but keep the surface closed (faces join up) |
| **Inset Faces** (Face menu) | `I` | Shrink the selected faces with a ring of new faces around them, then move them on. Meshes only, in Face mode |

![Inset a face, then move it](images/inset-faces.gif)

The **Align** menu snaps vertices **To Grid** or flattens them on X, Y or Z. See [Align](Align).

> **Tip:** Brushes must stay convex. Moving whole faces keeps them valid.
