# Column Generator

Fills a box with a turned column, post or pillar.

![Adding a column](images/column-generator.gif)

**Where:** select the solid model (or a brush) → Properties → **Solid Model → +Column**.

1. Click **+Column**. A column volume appears.
2. Resize the box with the [Bounds Tool](Bounds-Tool). The column refits to it.
3. Click **Profile** to open the curve editor. Pick from **Presets…** (Doric, Tuscan, Solomonic, bedposts, bottles and 100+ more) or drag the points to draw your own.

| Option | What it does |
|---|---|
| **Profile** | The outline from bottom (left) to top (right). Click it to edit the curve |
| **Sides** | Number of sides on round sections (4 to 32) |
| **Depth / width** | Squashes the column front to back. Round becomes oval |
| **Fixed Base / Top Height** | Keeps the base or capital the same height when you resize |
| **Wrap** | **Stretch** the texture once around, or **Tile** it |
| **Repeat Around** | How often the texture repeats around |
| **Along** | **Match texel density** (square tiles) or **Repeat count** |
| **Repeat Along** | How often the texture repeats bottom to top |
| **Texture, Scale, Offset, Rotation** | How the texture sits on the column |
| **Cap Textures** | Own textures for flat **Top Faces** and **Bottom Faces** |
| **Smooth Shading** | Curved faces below this angle look smooth |
| **Keep Input** | Also pass the brushes it captures on to the modifiers below |

Add, subtract or intersect: use the **Additive**, **Subtractive** and **Intersecting** buttons in **Solid Model**, or press `A`.

**In the profile editor:** each segment can be **Round**, **Square**, **Polygon**, **Cross**, **Bar** or **Stadium**, with its own **Rotation °** and **Twist °** (twisted columns). Use **Mirror**, **Flip**, **Straighten**, **Flatten**, **Snap** and **Save / Load** (`.aicurve`) from its toolbar.
