# Files and Export

Save, load, import and export your level.

![File menu](images/menu-file.png)

**Where:** **File** menu.

| Command | Shortcut | What it does |
|---|---|---|
| **New** | | Start a new scene with the starter brush (asks first) |
| **Save / Save As…** | `Ctrl+S` | Save the level as a scene file |
| **Load…** | `Ctrl+O` | Open a saved level |
| **Recent** | | Reopen a recent level |
| **Level History…** | | Restore an earlier save |
| **Import** | | Bring in Valve maps (`.vmf`), OBJ, GLB and FBX |
| **Export…** | `Ctrl+Shift+E` | Write the level as FBX, glTF, GLB or OBJ |

You can also drop an `.aiworld` level file onto the editor to open it.

![Import submenu](images/menu-file-import.png)

### Export options

| Option | What it does |
|---|---|
| **Target Program** | **Godot**, **Unity**, **Blender** or **Unreal Engine**. Sets axes and units so the level arrives the right way up and size |
| **Format** | FBX, glTF, GLB or OBJ |
| **Encoding** (FBX) | **Binary** (recommended, smaller) or **ASCII** |
| **Textures** | **Embedded** in the file, or **Copy Into Directory** next to it. GLB always embeds |
| **Include Materials (.mtl)** (OBJ) | Writes the materials file so textures come along |
| **Textures Folder** | Sub-folder for copied textures. Blank = next to the model |
| **File Name / Folder** | Where it is saved |

### Level History

Needs an open [Project Folder](Project-Folder) (or a [room](Collaborate)). Your level is saved as you work. **Autosaves** protect you from a crash; snapshots are kept for 14 days. Click **Restore** (or double-click a save) to go back; leave a [room](Collaborate) first. **Star** a save to keep it forever.
