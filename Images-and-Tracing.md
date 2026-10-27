# Images and tracing

## Adding a picture

Use **File ▸ Import** (`Ctrl+I`) or drag a picture (PNG, JPEG, GIF, BMP, TIFF, WebP) onto the window. The **upload wizard** asks how you'll use it:

| Choice | |
|---|---|
| **Print Then Cut image** | The picture is printed, then cut round (red line). See [Print and Cut](Print-and-Cut). |
| **Cut image** | Just the outer shape, cut from material. |
| **Flat graphic** | The picture is printed; nothing is cut. |

**Remove background** clears the colour round the edges (a white or plain backdrop), with a **Tolerance** for how close a colour must be. The wizard shows the size it will be placed at - resize it afterwards as you like. **Add to design** places it.

## Image tools (Image ▸ Image)

Select a picture to use these.

### Adjust

**Brightness**, **Contrast**, **Gamma**, **Sharpen**, **Remove background**, an **Effect** (None, Sketch, Line art or Edges), **Auto levels** and **Invert**. These feed *Photo → lines* and *Shadow box* below without changing the picture; **Bake into image (grayscale)** rewrites the picture with them (useful before tracing). **Reset** clears them.

### Photo → lines (for pens)

Turns a photo into lines a pen can draw: **Sketch**, **Line art**, **Edges**, **Spiral**, **Waves** or **Stipple**, with **Spacing**, **Strength** and (for stipple) **Dot size** and **Shuffle dots**. **Create lines**, then give the lines a Sketch (pen) action when cutting.

### Shadow box (layered papercut)

Splits the picture into stacked **Plates** by brightness - the front plate has the biggest opening, the back one is solid. Set a **Frame border** and **Smoothing**, **Create shadow box**, cut the plates from card and stack them with spacers, lit from behind.

### Editing the picture itself

With a picture selected, the edit bar shows:

- **Crop** - drag a box over the picture to keep only that part.
- **Erase** / **Restore** - brush parts of the picture away, or back.
- **Select & erase** - click an area of one colour to clear it (a white background, say), with a **Tolerance**; **Everywhere** clears that colour across the whole picture, not just the area you click.

The **Image eraser** tool on the left rubs out parts of a picture, with the brush size in *Edit ▸ Drawing tools*.

## Trace (Image ▸ Trace)

Turns a picture into cut lines. Select the picture, then pick a mode:

| Mode | |
|---|---|
| **Brightness** | Everything darker than the **Threshold** (or **Auto threshold**). |
| **Colour** | Areas close to a chosen colour, within a **Tolerance**. |
| **Subject** | Isolates an object from a plain background - for a photo of a real item. |

Options: **Low-pass (blur)**, **Despeckle** (ignore tiny specks), **Smoothness**, **Fit curves**, **Centre-line** (a single stroke down the middle of lines - for pens, foil and engraving), **Invert**, and **Live preview** to see the result on the picture as you adjust.

Then **Trace** (all edges), **Trace outer edge** (just the outside) or **Trace & detach** (removes the picture afterwards). Right-click ▸ **Trace to cut lines…** also opens this.

## PixScan (Image ▸ PixScan)

Places a photo at its true size, so you can cut round or trace something real - a drawing, a fabric piece, a stencil.

1. **Export marker sheet PDF…** and print it at 100% (set the **Marker size** and **inset** first if you like). Any mat whose corner positions you know works too.
2. Put the item on the sheet and photograph it from above.
3. **Load photo…** - the four markers are found automatically. If they aren't, the **alignment window** lets you drag the numbered corners onto the marker centres (1 top-left, 2 top-right, 3 bottom-right, 4 bottom-left); **Auto-detect markers** tries again.
4. Check the rectangle the corners map to on the page and the **Resolution**, then **Place on page**. The photo goes to the back, at true size, ready to trace or draw round.

For seeing your material on the mat when cutting, see **PixMat** in [Cutting and Make it](Cutting-and-Make-It#pixmat).
