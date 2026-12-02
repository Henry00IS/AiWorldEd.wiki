# Outliner

Lists every object in the scene. Click to select, hide, lock, rename or reorganize.

![Selecting, hiding and renaming in the Outliner](images/outliner.gif)

**Where:** the **OUTLINER** pane on the right, next to the **INSPECTOR**. Any view can become an Outliner through its name menu ([Viewport Layouts](Viewport-Layouts)).

| Action | Input |
|---|---|
| Select | **Click** a name. `Shift+Click` adds, `Ctrl+Click` toggles |
| Select or deselect several | `Shift`+drag / `Ctrl`+drag over the names |
| Rename | **Double-click** a name |
| Parent or reorder | **Drag** onto or between items |
| Move to another [Solid Model](Solid-Model) | **Drag** brushes, CSG groups, generators or modifier volumes into the other model, or **right-click** → **Move To Model** → the model |
| Hide / show | 👁 |
| Lock (no edits, moves or deletes) | 🔒 |
| Filter | Type in **Search…** |
| More | **Right-click**: **Duplicate**, **Delete**, **Group**, **Ungroup** (groups only), **Move To Model** (solid content, when another solid model exists), **Toggle Visibility** |

`Shift+G` groups the selection, `Shift+U` ungroups it.

### Move To Model

Moved content stays where it is in the world and keeps its textures, but now combines with the other model. One **Undo** moves it back.

![Moving a subtractive brush into another solid model with Move To Model](images/outliner-move-to-model.gif)
