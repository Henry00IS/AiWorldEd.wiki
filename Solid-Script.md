# Solid Script

Build geometry from a list of command lines, no code typing needed. Every line turns into solids in the viewport, and the script's **Input** lines become sliders in the Inspector.

![Open the Spiral Staircase example and change its inputs](images/solid-script.gif)

**Where:** select the solid model (or a brush) → Inspector → **Solid Model → Add Shape → Solid Script**.

1. Click **Solid Script**. A box with a sample script (a cube with a sphere cut out) appears.
2. Click **Edit Script** to open the script editor.
3. **Double-click** a command in the palette (or drag it in) to add it below the current line. **Double-click** a line to change its values.
4. Close the editor (`Escape` or its close button). Resize the box with the [Bounds Tool](Bounds-Tool) and tweak the script's inputs in the Inspector.

> **Tip:** **Examples…** opens ready-made scripts such as **Spiral Staircase**. Undo brings your own script back.

### Options

| Option | What it does |
|---|---|
| **Script** | The script's name and size. **Edit Script** opens the editor, **Load…** uses a saved `.aiscript` file. You can also drop an `.aiscript` file from the [Project Folder](Project-Folder) on this row |
| **Inputs** | One setting per **Input** line of the script, such as **Steps** or **Turn** |
| **Placement** | **Script Units**: metres from the center of the box · **Fit Box**: scaled evenly to fit the box · **Stretch to Box**: fills the box |
| **Texture, U/V Scale, U/V Offset, Rotation** | Texture of every face the script builds, and how it sits |
| **Keep Input** | Also pass the brushes it captures on to the modifiers below |

Add, subtract or intersect: use the **Additive**, **Subtractive** and **Intersecting** buttons in **Solid Model**, or press `A`. **Convert to Brush** turns it into plain brushes.

### The script editor

![Solid Script editor](images/solid-script-editor.png)

- **Left:** the command palette. Type in **Search Commands** (`Ctrl+F`) to filter it. Right-click a command to **Add to Favorites**.
- **Middle:** your script, one command per line.
- **Right:** help for the selected command and each of its values.
- **Bottom:** **Output** (what was built, errors and warnings), **Variables**, **Settings** and **Resources** (textures, curves, paths and texts kept inside the script).

| Button | What it does |
|---|---|
| **Start** | Build the whole script now (`Ctrl+F5`) |
| **Debug** | Build one solid at a time (`F5`). Becomes **Pause** / **Continue** |
| **Step** | Build the next solid (`F10`). `Ctrl+F10` builds up to the current line |
| **Stop** | Stop debugging and show the whole script (`Shift+F5`) |
| **Trace** | Mark every line the run passed; unmarked lines did not run |
| **Off / On** | Turn the selected lines off or on: they stay but do not run (`F4` or `Ctrl+/`) |
| **New** | Start a new script (Undo brings the old one back) |
| **Examples…** | Open a built-in example as a new script |
| **Save…** / **Load…** | Save the script as an `.aiscript` file / replace it with a saved one |

| Key (in the script) | Action |
|---|---|
| `Enter` or `F2` | Change the current line |
| `Shift+Enter` or `Insert` | Insert a blank line |
| `Delete` / `Backspace` | Remove the selected lines |
| `Ctrl+D` | Duplicate the selected lines |
| `Ctrl+Shift+Up` / `Down` | Move the selected lines up / down |
| `Ctrl+C` / `Ctrl+X` / `Ctrl+V` | Copy, cut, paste lines |
| `Ctrl+Z` / `Ctrl+Y` | Undo / redo script edits (not the level) |
| `F9` | Set or clear a breakpoint on the current line |

Right-click a line for **Cut**, **Copy**, **Paste**, **Change…**, **Turn Off** / **Turn On**, **Duplicate**, **Delete** and **Toggle Breakpoint**.

**Settings tab:**

| Setting | What it does |
|---|---|
| **Version** | Which Solid Script language the script uses |
| **Can Be Used As Generator** | The script can make geometry from nothing, as a shape in **Add Shape** |
| **Can Be Used As Modifier** | The script can work on the object or group it is added to |
| **Has Edit Mode** | Objects running this script get an **Edit** button to drag its widgets in the scene |
| **Author** | Who wrote the script; saved with it |
| **Code View** | How this editor shows code (kept on this computer) |
| **Debug Speed** | How fast **Debug** builds one solid after another: Slow, Normal, Fast or Fastest |

### As a modifier

Select a brush, mesh or group → **Add Modifier → Solid Script**. The script works on what the object holds; its **Operation** adds, cuts or intersects the shapes it builds. The script must have **Can Be Used As Modifier** on.

### Edit in the scene

When a script has **Has Edit Mode** on, select its object and click **Edit** at its center (Bounds tool). Drag its handles, or click one without moving to type an exact value. A script with a **Path** input lets you draw that path in the scene: see [Path](Path).
