# Drawing and selecting

## The tools

The tools are on the left of the window. Hover one to see its name and shortcut key.

| Tool | Key | How to use it |
|---|---|---|
| **Select** | `V` | Click a shape to select it, Shift-click to add or remove, drag a box to select several (see below). Drag a selection to move it, drag its square handles to resize, drag the green dot to rotate. |
| **Edit points** | `A` | Double-clicking a shape with the Select tool also switches to this tool. Shows a shape's points. Drag points and curve handles; click a line to work on it. *Edit ▸ Modify ▸ Point editing* switches a segment between line and curve or deletes a point. |
| **Pan** | `H` | Drag to move the view. The middle mouse button pans with any tool. |
| **Zoom** | `Z` | Click to zoom in, Shift-click to zoom out. The mouse wheel zooms with any tool. |
| **Line** | `L` | Drag a straight line. |
| **Polygon / polyline** | `P` | Click point after point; double-click or press Enter to finish. Finish on the first point to close it. |
| **Curve** | `C` | Like polyline, but makes a smooth curve through the points. |
| **Freehand** | `F` | Draw by dragging, like a pen. |
| **Rectangle** | `R` | Drag a rectangle; hold Shift for a square. |
| **Rounded rectangle** | | A rectangle with rounded corners (radius in *Edit ▸ Drawing tools*). |
| **Ellipse** | `E` | Drag an ellipse; hold Shift for a circle. |
| **Regular polygon** | | Drag out a polygon (number of sides in *Drawing tools*). |
| **Star** | | Drag out a star (points and inner ratio in *Drawing tools*). |
| **Text** | `T` | Click the page and type. See [Text](Text). |
| **Knife** | `K` | Drag a line through shapes to slice them along it. |
| **Eraser** | | Rub out parts of paths (brush size in *Drawing tools*). |
| **Round corner** | | Click a corner of a selected shape to round or chamfer it (size and style in *Drawing tools*). |
| **Image eraser** | | Rub out parts of a picture. |
| **Measure** | `M` | Drag between two points to see the distance and angle. Nothing is added to the design. |
| **Dimension** | | Drag between two points to add a labelled dimension line. Dimensions are never cut or printed. |
| **Trim** | | Click a piece of outline to delete it back to the nearest lines that cross it. |
| **Shape builder** | `Shift+M` | Select overlapping shapes, then drag across areas to merge them into one shape, or Alt-drag to delete them. See [Editing Shapes](Editing-Shapes#shape-builder). |

### Drawing tool settings

**Edit ▸ Drawing tools** holds the settings the tools use: corner radius (rounded rectangle and Round corner tool), round or chamfer corners, polygon sides, star points, star inner ratio, and the eraser radius (path eraser and image eraser).

## Selecting

- **Click** a shape to select it; **Shift-click** to add or remove shapes.
- **Drag a box from left to right** to select only shapes that are completely inside the box.
- **Drag a box from right to left** to select everything the box touches.
- **Ctrl+A** selects everything, **Esc** deselects.
- Shapes on hidden layers can't be clicked. Locked shapes, and shapes on locked layers, can't be moved or edited - see [Layers](Pages-Layers-and-History).

## Moving things precisely

- The **arrow keys** nudge the selection by the nudge distance (1 mm by default); **Shift+arrow** moves 10×. Set the distance in *More ▸ Prefs*.
- Type exact values in the **edit bar** (X, Y, W, H, angle). The **anchor** (9 dots) chooses which point of the selection those numbers refer to.
- **Edit ▸ Transform** has position, size, rotation, scaling and shear - see [Editing shapes](Editing-Shapes).

## Rulers, guides and snapping

- **Guides:** drag from a ruler onto the canvas to place a guide. Drag a guide back onto the ruler to remove it, or use **View ▸ Clear guides**. Guides are never cut or exported.
- **View ▸ Show grid / Snap to grid** - the grid's spacing and subdivisions are in *Design ▸ Page*.
- **View ▸ Smart guides** - while moving, shapes line up with other shapes and the page, with guide lines showing the match.
- **View ▸ Snap to objects** - drawing and point edits snap to other shapes' corners, centres and points.
- **View ▸ Show rulers** turns the rulers on and off.

## Symmetry drawing

**View ▸ Symmetry** repeats what you draw as you draw it:

- **Mirror left-right**, **Mirror top-bottom**, **Four-way mirror**
- **Radial** - a number of copies around the centre; **Mirror alternate slices** makes a kaleidoscope.
- **Centre on the page** or **Centre on the selection** moves the symmetry centre.

## Other view options

- **Show cut lines only** - hides fills and shows just what will be cut, in red.
- **Show constraints** - shows locked sizes and distances from the [Parameters](Art-Templates-and-Generators#parameters-and-constraints) panel.
- **Zoom:** `+` / `-`, **Fit page** (`Ctrl+0`) and **Fit selection** (`Ctrl+1`).

## The right-click menu

Right-click on the canvas and the menu changes to suit what's selected. Its first line says what that is (Shape, Open line, Text, Picture, Print & Cut picture, Flattened picture, Group, or "3 objects"). Every menu has cut, copy, duplicate, delete, **Arrange**, **Transform** (flip, rotate 90° either way, 180°) and **Fill sheet with copies**. Then:

| Selected | Extra commands |
|---|---|
| A cut shape | **Edit points**, **Offset / outline**, **Release compound path** (when it has several pieces), **Effects** (distort, warp, path tools, stipple). **Flatten** only appears when the shape has a fill that prints. |
| Text | **Edit text**, **Ungroup to letters**, **Ungroup to lines**, **Convert to path** |
| A picture | **Image tools**, **Trace to cut lines**, **Erase part of the picture**, **Flatten** |
| A Print & Cut picture | **Ungroup to edit the picture**, **Flatten** |
| A flattened picture | **Unflatten** |
| A group | **Ungroup**, **Convert to path**, **Effects** |
| Several objects | **Group**, **Combine** (weld, subtract, subtract all, intersect, exclude, unite, divide) and **Make compound path** when there are no pictures among them, **Align** (and distribute with three or more), **Fit into box** |
| A picture and a shape | **Keep picture inside shape**, **Cut shape out of picture** |

On an empty spot it offers **Paste**, **Paste in place**, **Select all**, **Add page** and **Page setup**.
