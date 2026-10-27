# Art, templates and generators

## Art (Style ▸ Art)

### Shapes

About 100 ready-made shapes in groups, added at the centre of the page with their longer side at the **Size** you set:

| Group | Shapes |
|---|---|
| Square, Rectangle | Plain, rounded corners (three sizes), cushion, scalloped, fine scallop, wavy, zigzag, pinked, postage stamp, ticket; rectangles also come as pills, a rounded strip and a bookmark |
| Polygon | Parallelogram, trapezoids, rhombus, kite, pentagon, shield, hexagons, octagon, decagon |
| Triangle | Triangle, rounded, very rounded, curved sides, right angle, tall, wide |
| Circle | Circle, bursts, scalloped, wavy, stamp, bites, half, quarter, slice, segment |
| Ellipse | Ellipse, burst, scalloped, wavy, flat |
| Heart | Heart, scalloped, wavy, zigzag, plump, outline |
| Star | Star, fat, thin, rounded, four, six and eight points, sparkle |
| Arrow | Arrow, notched, slim, double, turn, play, chevron, tag |
| Others | Spade, club, diamond, crescent, arch, fan, ring, open ring, drop, leaf, egg, bow tie, crosses, trefoil, quatrefoil, flower, daisy, L shape, pennant, ribbon, lightning, keyhole, cloud, speech bubble, house, gift tag, corner pieces |

### Borders

Strips for card edges, frames and shelf trims. Set the **Length** and **Height**; the pattern repeats to fill the length: scallops, hanging scallops, wave, zigzag, pinked strip, wavy ribbon, torn paper, grass, ocean waves, picket fence, castle, bead chain, heart chain, star chain, diamond lattice, bunting, lace scallops and a flower row. Each cuts as one piece.

### Templates

Blanks at true size: round coaster Ø90, square coaster 90, hexagon coaster 95, ornament Ø75, keychain 50×25, dog tag 50×28, luggage tag 100×55, bookmark 50×150 and name plate 200×60 (mm).

### Product templates

A product outline to size your design on: **T-shirt**, **Baby bodysuit**, **Mug wrap**, **Tote bag**, **Greeting card (open)** and **Cushion**, each in several sizes. The outline goes on a locked **Template** layer and is never cut or printed. **Remove templates** takes them away.

### Sign / plaque

A sign blank - **Rectangle**, **Rounded**, **Oval** or **Plaque** - at a **Width** and **Height** (with a **Corner** radius), optionally with **Mounting holes** of a set diameter and inset. **Add sign**.

### Monogram

A classic three-letter monogram: the large surname initial in the middle, first and middle initials either side. Choose the **Font**, **Size** and a **Frame** (none, circle, ring or diamond), then **Add monogram**.

## Icons and SVGs from the web (Style ▸ Icons)

- **Search open icon sets:** type a word (heart, cat, star…) and **Search**. Results come from [Iconify](https://iconify.design)'s open icon sets - about 200,000 icons. Hover an icon to see its set and licence; some licences (CC BY, for example) ask you to credit the author. Click an icon to add it.
- **Browse SVG Repo:** **🌐 Browse SVG Repo** opens the site in a browser inside CutCraft. Find a design and click its **Download** button - it comes straight into your design (strokes made into outlines, at the Size you set). Drag the browser by its title bar and resize it from its edges or bottom-right corner. Its toolbar has back, forward, reload and buttons for SVG Repo and FONT Repo. **Block ads** (on by default) refuses requests to about 130 advertising and tracking networks (on Windows it also turns on strict tracking prevention); hover it to see how many requests it has blocked. To block more, list domains in `adblock.txt` in CutCraft's settings folder, one per line (`example.com`, hosts-file lines like `0.0.0.0 example.com`, or `||example.com^` all work). Pictures, PDFs and other files you download in it go through the normal import. On Linux, building CutCraft with the browser needs the WebKitGTK development packages (see the README), and on a Wayland desktop CutCraft opens through XWayland so the browser can sit in its window. If your copy was built without it, the button is greyed out (hover it to see why) - use your own web browser and drop the file on CutCraft's window.
- **Any SVG from the web:** paste an SVG's link and **Import** - for SVG Repo you can paste the icon's page link. Or use a site's "Copy SVG" button and click **📋 Paste SVG**, or just press **Ctrl+V** on the canvas.
- Everything is added at the **Size** you set (its longer side), grouped, at the centre of the page.
- **Outline icons cut properly:** lines drawn with a stroke are turned into solid outlines the width of the stroke, so an outline-style icon cuts as shapes rather than as single lines down the middle of each stroke.

Check each design's licence before selling what you make with it.

## Dieline / packaging (Style ▸ Dieline)

Builds a foldable net: red lines are cut, blue lines are fold/score lines.

| Type | Settings |
|---|---|
| **Tuck-end box** | Width, length, height, glue tab, tuck flap |
| **Pillow box** | Width, length, depth |
| **Envelope** | Pocket width and height, seal flap |

Give the blue lines a **Score** action (or a scoring tool) when cutting.

## Barcodes and QR codes (Text ▸ Barcode)

**Code 39**, **Code 128** or **QR code**. Type the content, set the **Bar height**, optionally **Add human-readable text**, and **Add to page**. **Cut the bars (stencil)** makes the bars cut lines instead of printed shapes.

## Script (More ▸ Script)

Generates artwork with a small [Rhai](https://rhai.rs) script - loops, maths and shapes. **▶ Run** adds the result to the design; **Reset example** brings back the starting example.

| Function | Draws |
|---|---|
| `rect(x, y, w, h)` | A rectangle with its top-left corner at x, y |
| `circle(cx, cy, r)` | A circle |
| `ellipse(cx, cy, rx, ry)` | An ellipse |
| `line(x1, y1, x2, y2)` | A line |
| `polygon(cx, cy, r, sides)` | A regular polygon |
| `star(cx, cy, outer, inner, points)` | A star |
| `poly([x0, y0, x1, y1, …])` | A closed shape through the points |
| `polyline([x0, y0, x1, y1, …])` | An open line through the points |
| `page_w()`, `page_h()` | The page size |
| `pi()`, `rad(degrees)` | π, and degrees to radians |

All sizes are in mm. Rhai's own maths (`sin`, `cos`, `sqrt`…) and loops work as usual. For example, a ring of 12 circles:

```rust
let n = 12;
for i in 0..n {
    let a = i * 2.0 * pi() / n;
    circle(page_w()/2.0 + cos(a)*40.0, page_h()/2.0 + sin(a)*40.0, 8.0);
}
```

## Parameters and constraints

**Design ▸ Parameters** lets you lock sizes and distances so the design keeps to them as you edit - handy for boxes and joints that must fit a material thickness.

- **Parameters** are named values, such as `thickness = 3`. A value can be a formula using the parameters above it: `thickness * 2 + 0.2`.
- **Constraints** - select one shape and **Lock width** or **Lock height**; select two and **Lock distance across** or **down** (the larger shape stays put and the smaller one moves). Type a number or a formula, in mm or with units (`2in`, `5cm`).
- **Show constraints on the canvas** draws them as blue dimensions. Change a parameter and everything that uses it updates.
