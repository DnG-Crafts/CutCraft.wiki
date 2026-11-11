# Pages, layers and history

## Page setup (Design ▸ Page)

| Setting | |
|---|---|
| **Machine** | Your cutter. It sets the command language, the maximum cutting width and how many tool carriages it has (shown under it). See [Supported machines](Supported-Machines). |
| **Media size** | A preset (Letter, Legal, A4, A3, 12×12, 12×24, 15×15, 24×24 in) or **Custom**, with **Width** and **Height**. **↻ Swap orientation** turns it sideways. |
| **Cutting mat** | **None (roll / matless)**, or an 8.5×12, 12×12, 12×24, 15×15 or 24×24 in mat. If the media is bigger than the mat, CutCraft warns you; **Fit media to mat** trims it. |
| **Media colour** | The colour of your material, so the design looks right on screen. |
| **Cut border** | A margin round the media edge, shown as a red line, that's kept clear. |
| **Fit page in view** | Zooms to show the whole page. |

### Grid

**Show grid**, **Snap to grid**, the **Spacing** of the main lines and how many **Divisions** between them. The grid also appears on the mats on the [Make it screen](Cutting-and-Make-It).

### Pages

A design can have several pages - for example one per material, or tiles of a big sign. Each page has its own size, mat, grid and registration marks.

- The **Pages** list: click a number to go to that page, and type in the box to rename it.
- **Add page** / **Delete page** (also in the **Page** menu); the **+** beside the page tabs at the bottom adds one too.
- **Edit ▸ Paste in place** copies shapes onto another page in the same spot.
- The Make it screen puts every page's shapes on their own mats.

## Layers (Design ▸ Layers)

Layers keep parts of a design apart - for example one layer per vinyl colour.

The list runs from the top layer down: everything on a higher layer is drawn - and printed and cut - on top of everything on a lower one. **Drag a layer by its ☰ grip** to move it up or down, or right-click the grip for **Bring to top**, **Move up**, **Move down**, **Send to bottom** and **Select everything on this layer**. New layers go on top.

- The round button picks the **current layer**: new shapes go on it, and the Objects list below shows its objects. Selecting something on the canvas makes its layer the current one.
- Each layer has an eye (**visible / hidden**), a lock (**locked / unlocked**), a **colour**, a name and the number of objects on it. ✖ deletes it (its objects move to the bottom layer).
- Shapes on a layer use the layer's colour, so changing the layer colour recolours them. **Apply layer colours** gives every outlined shape its layer's colour.
- **Add layer** adds one. To move objects to another layer, drag them from the Objects list onto it, or right-click them ▸ **Move to layer**.
- Hidden layers aren't shown, cut or printed; shapes on locked layers can't be moved or edited.
- With **Mats by layer** on the Make it screen, each layer becomes its own material.

### Objects

Under the layers, **Objects** lists the current layer's objects, the top of the stack first (tick **Show all layers** to list every layer's). Click one to select it (Shift- or Ctrl-click to add to the selection), and use its eye and lock to hide or lock just that object. To rename an object, **double-click its name** (or right-click ▸ **Rename**), type, and press Enter - Esc cancels.

- **Drag an object up or down** the list to change what's on top within its layer - a line shows where it'll go. Dragging several selected objects moves them together. Dropping an object among another layer's objects (with **Show all layers** on) moves it to that layer.
- **Drag an object onto a layer** above to move it to that layer.
- **Right-click** an object for **Rename**, **Bring to front**, **Bring forward**, **Send backward**, **Send to back**, **Move to layer ▸**, **Select everything on this layer**, **Hide/Show**, **Lock/Unlock**, **Duplicate** and **Delete**. With several objects selected, these apply to all of them.

When an object moves to another layer, it takes that layer's colour if it was still in its old layer's colour.

## History (Design ▸ History)

Every change is listed by name (for example *Weld*, *Move*, *Add calibration sheet*). Click a step to go back to it; greyed steps after it can be redone until you make a new edit. Undo and redo (`Ctrl+Z` / `Ctrl+Y`) step through the same list.
