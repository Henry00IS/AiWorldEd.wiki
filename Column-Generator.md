# Column Generator

Fills a box with a turned column, post or pillar.

![Adding a column](images/column-generator.gif)

**Where:** select the solid model (or a brush) → Inspector → **Solid Model → Add Shape → Column**.

1. Click **Column**. A column volume appears.
2. Resize the box with the [Bounds Tool](Bounds-Tool). The column refits to it.
3. Click **Profile** to open the [Curve Editor](Curve-Editor). Pick from **Presets…** (Doric, Tuscan, Solomonic, bedposts, bottles and 100+ more) or drag the points to draw your own.

| Option | What it does |
|---|---|
| **Profile** | The outline from bottom (left) to top (right). Click it to open the [Curve Editor](Curve-Editor). **Base** / **Top** under it switch the fixed-height markers |
| **Sides** | Number of sides on round sections (4 to 32) |
| **Depth / Width** | Squashes the column front to back. Round becomes oval |
| **Fixed Base Height** / **Fixed Top Height** | Height in metres of the part below the **Base** marker / above the **Top** marker. It stays the same when you resize. Shown only when the profile has that marker |
| **Wrap** | **Tile Per Metre** (whole repeats about once per metre, seam closes), **Stretch** once around, or **Tile** a set number of times |
| **Repeat Around** | How often the texture repeats around |
| **Along** | **Match texel density** (square tiles) or **Repeat count** |
| **Repeat Along** | How often the texture repeats bottom to top |
| **Texture, Scale, Offset, Rotation** | How the texture sits on the column |
| **Cap Textures** | Own textures for flat **Top Faces** and **Bottom Faces**, with their own scale, offset and rotation |
| **Smooth Shading** | Curved faces below this angle look smooth |
| **Keep Input** | Also pass the brushes it captures on to the modifiers below |

Add, subtract or intersect: use the **Additive**, **Subtractive** and **Intersecting** buttons in **Solid Model**, or press `A`. **Convert to Brush** turns it into plain brushes.

**In the profile editor:** sections, twist, presets, markers and more: see **[Curve Editor](Curve-Editor)**.
