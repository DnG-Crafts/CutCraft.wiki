# Cutting and Make it

There are two ways to cut:

- The **Make it** screen (the blue button top right) - your design laid out on mats, one material per mat, cut mat by mat. This is the easy way and the one most people use.
- The **Send** panel (**Make ▸ Send**, `Ctrl+Enter`) - the whole page in one go, with every machine setting to hand.

Both use the connection set up in the Send panel.

## The Make it screen

![The Make it screen](images/make-it.png)

### Top bar

- **← Back to design** returns to the canvas.
- **Mats by** - how the design is split onto mats:
  - **One material** - everything on the same material;
  - **Line colour** - one material per line colour;
  - **Fill colour** - one per fill colour (shapes with no fill share a "No fill" mat);
  - **Layer** - one per layer.
- **Copies** - lays out that many copies onto as many mats as they need.
- **Pack mats** - arranges everything tightly to use as few mats as possible. Packing uses the pieces each mat really cuts, so a grouped design split by colour packs each colour's pieces by their own size. **Back to design layout** puts shapes back where they are in your design.

### The mat list (left)

Every mat, with a preview, its material and its colour swatch. **Right-click** a mat to **Pack this mat** (only that mat is packed tightly; anything that doesn't fit goes onto a new mat of the same material right after it) or put it **Back to design layout** - so some mats can be packed while others keep your design's layout. Pages with several pages show which page each mat comes from. Mats you've cut are ticked **✔ done**. Click one to work on it.

### The mat (centre)

The selected mat, large, showing the cutting mat, its grid, your material and each shape's fill and cut line, **as it will be cut** - mirrored mats are shown mirrored.

- **Drag** a shape to move it on the mat.
- **Select several:** drag a box on an empty part of the mat - left to right selects shapes wholly inside it, right to left anything it touches - or **Shift-click** shapes. Dragging any selected shape moves them all, and **Hide** / **Move to mat…** work on the whole selection.
- **Click** a shape to select it, then in the right panel **Hide** it (it isn't cut on this mat) or **Move to mat…** another mat of the same material. Click an empty spot to deselect.

### This mat's settings (right)

- **Material** - from the built-in list (paper, cardstocks, adhesive and heat-transfer vinyl, sticker papers, kraft paper, chipboard, felt, bonded fabric, stencil film, magnet sheet, and pen, score, emboss and stipple settings) or your own saved materials. Choosing one fills in the force, speed and blade.
- **Action** - **Cut**, **Sketch** (pen), **Score**, **Emboss**, **Perforate**, **Stipple (dots)** or **No action**.
- **Tool** - AutoBlade, ratchet, deep-cut, kraft or rotary blade, sketch pen, emboss / score tool, punch tool, or stipple / etching tool.
- **Mirror** - **Cut mirror-image**, for heat-transfer vinyl and infusible ink, which are cut from the back. It's ticked automatically for those materials.
- Force, speed and passes are in the Send panel.

### PixMat

PixMat shows a photo of your actual mat, so you can place shapes on the material you've loaded - scraps, an odd-shaped offcut, or a printed sheet.

1. Load your material onto the mat and photograph it from straight above.
2. **📷 Photo of this mat…** and pick the photo.
3. In the window that opens, drag the numbered corners onto the corners of the mat's grid (the cutting area): 1 top left, 2 top right, 3 bottom right, 4 bottom left, with the top being the end that goes into the machine. A magnifier appears while you drag, so you can place them exactly.
4. **Use this photo.** The photo, straightened, becomes the mat. The grid is drawn over it and fills become see-through, so you can see the material through your shapes.
5. Drag shapes onto the material, then cut.

Each mat keeps its own photo (it shows in the mat list too). **Show** hides or shows it, **Remove** clears it, and **New photo…** replaces it. Photos last while the Make it screen is open and aren't saved with the design.

### Cutting

**✂ Cut this mat** sends the mat. A progress bar shows how it's going. **Next mat →** moves on.

If a mat needs two tools on one carriage (a pen, then a blade), CutCraft pauses between them: a **Change tool** prompt tells you which tool to load in which carriage. Don't unload the mat - the next part cuts in the same place. **Continue** carries on; **Stop here** stops.

For a Brother ScanNCut the button is **Send this mat to ScanNCut** - see [Brother ScanNCut](Brother-ScanNCut).

If **Make it** finds nothing to cut, it tells you so: give shapes a cut style (*Style ▸ Fill & Line*) and enable a group.

## The production queue (Make ▸ Queue)

The queue cuts several designs in one run - an order of coasters, tags and a sign, say - each with its own number of copies.

- **➕ Add files…** adds designs from disk; pick several at once. CutCraft designs keep all their pages; SVG, DXF, PDF, FCM and the other files CutCraft imports go on one page the size of your current page, with its mat.
- **➕ Add this design** adds a snapshot of the design open now. Later changes to it don't change the queued copy; add it again to queue the new version (the second one is numbered, like "Coasters (2)").
- Each job's **Copies** sets how many of it to cut. **↑** and **↓** change the order the jobs are cut in, and **✕** takes a job out. Hover a job's name to see how many shapes and pages it has.
- **✂ Cut the queue** opens every job on the [Make it screen](#the-make-it-screen) as one production run: a page per job, named after it, so each mat in the list shows which job it belongs to. If any job has more than one copy, the mats start out packed. Everything on the Make it screen works as usual - move shapes, pack or reset single mats, then cut one mat at a time.
- **Clear** empties the queue.

The run opens as a new, unsaved design in place of the one on screen (CutCraft asks first if that one has unsaved changes), so your design files stay as they are. Save the run if you want to cut the same batch again. The queue itself lasts until you close CutCraft.

## The Send panel (Make ▸ Send)

### Groups

**Simple**, **By line colour**, **By fill colour** or **By layer** - like *Mats by*. Each group can be switched on or off and has its own:

| Setting | |
|---|---|
| Material, Action, Tool, Mirror | As on the Make it screen |
| **Carriage** | 1 or 2, on machines with two tool holders |
| **Force**, **Speed** | Blade pressure and speed |
| **Blade depth** | For blades with a depth setting |
| **Passes** | How many times each line is cut - for thick materials |
| **Overcut (mm)** | Cuts a little past the start of closed shapes so they come away cleanly |
| **Software blade-offset compensation** | Most machines handle this themselves; only tick it for generic plotters |

**Save current settings as a material…** saves them to *My materials*.

### Job options

- **Copies**
- **Only cut inside media** - skips anything off the page.
- **Feed media out when done**
- **Track enhancing** - the rollers run the media back and forth before cutting, so it feeds straighter.

### Estimates and preview

- A summary line: how many paths, the cut and travel distance, and roughly how long it takes.
- **Cost estimate** - material price per m², labour per hour, number of pieces and waste %, giving the material used and the cost.
- **▶ Preview cut order** plays the cut in order on the canvas; the slider scrubs through it.

### Protocol

The **Language** the machine speaks: **GPGL** (Silhouette / Graphtec), **HP-GL** (Roland, GCC, USCutter and most vinyl cutters) or **DMPL** (Summa and others). It's set by the machine you pick in Page setup. GPGL has two dialects: **Community** (the default, well tested) and **Graphtec** (experimental - do a test cut first).

### Connection

| | |
|---|---|
| **USB** | **⟳ Scan** lists the cutters plugged in; pick yours. |
| **Bluetooth** | For cutters with Bluetooth. |
| **Network** | An **Address** like `192.168.1.50:9100` - for network cutters and print servers. |
| **File** | Writes the cut job to a file instead of a machine. |

**Query status & firmware** checks the connection and shows what the machine reports.

### Sending

- **✂ Send** cuts the page.
- **Test cut** cuts a small square with a triangle in it at the origin. Always try new settings on scrap first.
- **Cancel** stops a send.
- **Export GPGL…** / **Export PLT…** save the cut job as a file.
