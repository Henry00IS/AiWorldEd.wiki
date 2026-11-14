# Align

Line objects up with the origin, the grid or each other.

**Where:** viewport tool bar, **Align ▾**.

![Align menu](images/menu-align.png)

| Command | What it does |
|---|---|
| **Face Align** | Click a face on the object, then a face on another. The object turns until the faces look at each other |
| **Hinge** | Click the hinge edge, then the edge that should meet the target, then the target edge. The object swings into place |
| **Seat** | Click a face, then the face to land on. The object slides onto it without turning |
| **Origin** | Moves the selection to world 0, 0, 0 (`Alt+G`) |
| **Grid Center** | Snaps the selection's centre onto the nearest grid cell |
| **To Object** | Lines the selection up with the **last** selected object |

Press `Escape` to cancel a pick.

**In [Edit Mode](Edit-Mode)** the menu changes:

| Command | What it does |
|---|---|
| **To Grid** | Snaps every selected vertex to the nearest grid point |
| **Align X / Y / Z → Min / Center / Max** | Flattens the selection onto its lowest, middle or highest point on that axis |
