# Bounds Tool

Resize an object by dragging its sides. The opposite side stays put.

![Bounds resize](images/bounds-tool.gif)

**Where:** viewport tool bar, first transform button. **Shortcut:** `T`

1. Select an object.
2. Press `T`.
3. Drag a handle on a side. Numbers show the size as you drag.

- The box follows the object's own rotation, so it works on turned objects too.
- Works on brushes, meshes and generator volumes ([Stairs](Stairs-Generator), [Arch](Arch-Generator), [Column](Column-Generator)).
- Objects with handles in the scene ([Stairs](Stairs-Generator), [Path](Path), some [Solid Scripts](Solid-Script)) show an **Edit** button at their center. Click it without moving the mouse to edit them; the status bar shows **Generator**. `Escape` comes back to Bounds.

> **Tip:** Turn on [Snapping](Snapping) for clean, grid-aligned sizes.
