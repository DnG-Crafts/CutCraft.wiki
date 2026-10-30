# Editing shapes

## Edit menu

| Command | Shortcut | |
|---|---|---|
| Undo / Redo | `Ctrl+Z` / `Ctrl+Y` | Every step is listed by name in *Design ▸ History*. |
| Cut / Copy / Paste | `Ctrl+X` / `Ctrl+C` / `Ctrl+V` | Pasted copies land a little offset (set in *Prefs*). |
| Paste in place | `Ctrl+Shift+V` | Pastes exactly where the copy came from - also onto another page. |
| Duplicate | `Ctrl+D` | |
| Delete | `Del` | |
| Select all / Deselect | `Ctrl+A` / `Esc` | |

## Transform (Edit ▸ Transform)

- **Position & size** - X, Y, W, H, with **Lock aspect ratio**.
- **Rotate** - quick buttons (-90°, -45°, 45°, 90°, 180°, 15°) or any angle; **Each** rotates every selected shape about its own centre instead of the selection's.
- **Scale** - 50%, 75%, 150%, 200% or any percentage.
- **Shear** - horizontal and vertical slant.
- **Flip, align & arrange** - flip horizontally/vertically; align left, centre, right, top, middle, bottom or centre both; distribute horizontally or vertically; bring to front, forward, backward, to back; group and ungroup. With one shape selected, aligning is relative to the page.

The same commands are in the **Object** menu and on the toolbar.

## Grouping

- **Group** (`Ctrl+G`) / **Ungroup** (`Ctrl+Shift+G`).
- **Make compound path** (`Ctrl+8`) joins shapes into one path without merging them, so inner shapes become holes; **Release** (`Ctrl+Shift+8`) splits it again.
- **Convert to path** turns text, live shapes and warped shapes into plain editable paths.

## Combining shapes

On the toolbar, in **Object** and in the right-click menu:

| Command | What it does |
|---|---|
| **Weld** (`Ctrl+E`) | Joins overlapping shapes into one outline. |
| **Subtract** | The bottom shape minus every shape above it. |
| **Subtract all** | The shapes on top cut through every shape below them that they overlap, and are removed. Works both for many holes on one shape and for one shape cutting through several. |
| **Intersect** | Keeps only the area where all the shapes overlap. |
| **Exclude** | Every shape loses the areas where it overlaps the others, keeping its own colour. |
| **Unite (keep parts)** | Cuts as one welded outline, but the parts stay separate underneath - ungroup to get them back. It's a live effect, so you can change your mind later. |
| **Divide (slice)** | Splits the shapes into every separate area, however many of them overlap there. Each piece takes the colour of the topmost shape over it. |
| **Fit into box** | Scales the rest of the selection, as one unit, to fit inside the largest selected shape. |

These all work on the curves themselves, so the result is exact and stays smooth: welding two circles gives a handful of curves, not hundreds of tiny straight cuts.

### Shape builder

For picking exactly which areas to keep, use the **Shape builder** tool (`Shift+M`, in the tool strip next to Trim):

1. Select the overlapping shapes.
2. Pick the Shape builder. Every separate area of the selection is outlined with a dashed line, and the area under the pointer lights up.
3. **Drag across the areas you want to merge** - they light up as you pass over them - and let go: they become one shape.
4. **Alt-drag** (or **Alt-click**) to delete areas instead. A plain click on one area makes it a shape of its own.

What's left of each original shape stays a shape of its own in its own colour, and everything that came out of it stays selected so you can keep building. `Ctrl+Z` undoes each step.

## Replicate (Edit ▸ Replicate)

- Quick buttons, using the **Spacing** you set: duplicate left, right, above or below; a row or column of 3 or 4; 2, 4 or 6 copies rotated round the centre; a mirrored copy left, right or above/below; and **Fill page**.
- **Advanced** - any number of **Copies** with an X and Y offset and a rotation for each step.
- **Blend** - select exactly two shapes, set the number of **Steps** and click **Blend**: the steps in between are added as one group, between the two shapes. The outline morphs from one to the other (a circle into a star works), and the fill colour, line colour and line width change gradually. Good for graduated paper layers and shadow boxes. Ungroup to work on single steps.
- **Fill sheet / batch** - nests as many copies as fit on the page (**Allow rotation** to fit more); **Calculate per sheet** tells you how many fit, and **Target quantity** works out how many sheets you need. **Fill sheet with copies** does it.

## Modify (Edit ▸ Modify)

- **Offset** - draws an outline a set **Distance** outside (or, with **Internal offset**, inside) the shape, with **Round** or **Sharp** corners. **Keep original** keeps the shape you started from. Good for sticker borders and layered designs.
- **Simplify / smooth** - removes unneeded points within a **Tolerance**; **Smooth** turns jagged outlines into flowing curves.
- **Point editing** - with the Edit points tool (`A`) and a point selected: **Line ⇄ curve** and **Delete point**.

## Path tools (Edit ▸ Path tools)

| Tool | |
|---|---|
| **Convex hull** | The tightest outline around the shapes, like a rubber band. |
| **Lattice** | Fills a shape with a grid of cells, keeping walls of a set width - for light boxes and decorative panels. |
| **Knockout** | The bottom shape gets a recess, with a **Gap**, for the shapes above it - for inlays. |
| **Stencil bridges** | Breaks closed outlines with bridges of a set **width** and **count**, so the middle of letters like O and A stays attached. |
| **Line fill / engrave** | Fills a shape with parallel lines at a **Spacing** and **Angle** - for pens and engraving tips. |
| **Symmetrical mirror** | Mirrors across the right edge and welds into one symmetrical design. |
| **Clean up** | **Remove double lines** (lines on top of each other cut twice) and **Join open paths** that end close together. |
| **Pierce points** | Adds a tiny dot at the start of each outline - plunge holes for thick materials. |
| **Object on path** | Repeats shapes along a path (the topmost selected shape); optionally **Rotate to follow path** and **Keep the path**. |

## Warp (Edit ▸ Warp)

- **Envelope warp** - puts a grid over the artwork; drag the grid's points with the Edit points tool. Choose the grid size and strength, or start from a **preset**.
- **Conical warp (tumblers & cups)** - enter the cup's **top** and **bottom diameter**, **slant height** and how far below the rim the design sits. The design is curved so it sits straight on the tapered cup.
- **Release** turns a warp into plain paths; **Revert to original** undoes it.

## Distort (Edit ▸ Distort)

These bake the result into new paths (undoable):

- **Envelope** - Arch, Bulge, Bridge, Wave, Flag, Perspective, Barrel, Tuna can, Title crawl, Rays and 3D rotate, with an **Amount**.
- **Drop shadow** - an offset copy behind.
- **Cast shadow** - a shadow lying on the ground, with **Lean** and **Squash**.
- **3D extrude** - depth in X and Y.
- **Round corners** - rounds every sharp corner to a **Radius**.

With one shape selected, the Distort tab also shows its **live effects** - a version you can keep tweaking. See [Style and colour](Style-and-Colour#live-effects).

## Flatten (print then cut)

**Object ▸ Flatten** makes the selection one printed picture with a single cut line round its outer edge - for [Print and Cut](Print-and-Cut). The original shapes are kept inside, so **Unflatten** brings them back.
