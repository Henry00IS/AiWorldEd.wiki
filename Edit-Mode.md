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
| **Knife Topology Tool** (Mesh) | `K` | Click an edge to add a vertex on it. With snapping on it stops on grid lines; hold `Shift` to flip snapping |
| **Delete** (Mesh) | `Backspace` or `X` | Remove the selection and the faces that use it |
| **Dissolve** (Mesh) | `Delete` | Remove the selection but keep the surface closed (faces join up) |
| **Merge Vertices** (Vertex) | `M` opens the menu | Join vertices **At Center**, **At First**, **At Last** or **By Distance** (weld close ones) |
| **Loop Cut** (Edge) | `Ctrl+R` | Cut a ring of edges around the shape and slide it |

### Modelling tools (meshes only)

These work on meshes ([Primitives](Primitives) or imported models). Brushes are left alone, since they must stay convex.

![Edge menu](images/menu-edit-edge.png)

![Face menu](images/menu-edit-face.png)

| Command | Key | What it does |
|---|---|---|
| **Make Face** (Mesh) | | Fill a new face through the selected vertices or edges, e.g. to close a hole |
| **Fill Holes** (Mesh) | | Close every hole whose rim touches the selection |
| **Connect Vertices** (Vertex) | `J` | Cut the faces between the selected vertices with new edges |
| **Smooth Vertices** (Vertex) | | Relax the selected vertices toward their neighbours. Repeat to smooth more |
| **Subdivide Edges** (Edge) | | Split each selected edge in half |
| **Bevel Edges** (Edge) | `Ctrl+B` | Chamfer the selected edges. Move the mouse away or type a width |
| **Extrude Edges** (Edge) | `E` in Edge mode | Pull open border edges out into a new strip |
| **Bridge Edge Loops** (Edge) | | Join two selected edge loops (or two open runs of the same length) with faces |
| **Rotate Edges** (Edge) | | Turn each edge between two faces to the next corners, e.g. the other diagonal of a quad |
| **Collapse Edges** (Edge) | | Merge each run of selected edges into one vertex at its middle |
| **Extrude Faces** (Face) | `E` | Pull the selected faces out along their normal, or push them in to cut a pocket. Touching faces move together |
| **Extrude Faces Individually** (Face) | | Pull each face out on its own, with walls between neighbours |
| **Inset Faces** (Face) | `I` | Shrink the faces inside their outline with a ring of new faces. `Tab` switches to depth, `I` toggles one region / each face |
| **Solidify** (Face) | | Give loose faces, such as a single panel, a thickness |
| **Shrink / Fatten** (Face) | | Move the faces in or out along their normals, no new faces |
| **Duplicate Faces** (Face) | `Shift+D` | Copy the selected faces and select the copy, ready to move |
| **Split Faces** (Face) | `Y` | Detach the selected faces so they move on their own |
| **Flip Faces** (Face) | | Turn the faces to face the other way |
| **Triangulate Faces** / **Poke Faces** (Face) | | Split faces into triangles along their outline / around a new centre vertex |
| **Join Triangles** (Face) | | Join flat pairs of triangles into quads |
| **Assign Texture** (Face, meshes) | | Paint the selected mesh faces with the texture last picked in the [Texture Browser](Texture-Browser). Clicking a texture while in Face select on a mesh does the same |

**Interactive tools** (Extrude, Inset, Bevel): move the mouse to size, or type a number. A minus flips an extrude, `Shift` inverts grid snapping while extruding. Click or `Enter` confirms; `Escape` or right click cancels.

![Inset a face, then move it](images/inset-faces.gif)

The **Align** menu snaps vertices **To Grid** or flattens them on X, Y or Z. See [Align](Align).

> **Tip:** Brushes must stay convex. Moving whole faces keeps them valid.
