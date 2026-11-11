# File formats

## CutCraft designs

`.cutcraft` - CutCraft's own format. It keeps everything: pages, layers, text (still editable), live effects, cut settings and parameters. **File ▸ Save** / **Save As**.

## Opening and importing

**File ▸ Open** opens a file as a new design; **File ▸ Import / Merge** (`Ctrl+I`) adds it to the current one. You can also drag files onto the window.

| Format | Extensions | Notes |
|---|---|---|
| SVG | `.svg`, `.svgz` | Paths, shapes, colours and text. |
| DXF | `.dxf` | Lines, arcs, circles and polylines. |
| PDF / Illustrator | `.pdf`, `.ai` | Vector artwork. Text in a PDF is left out (CutCraft tells you) - convert text to outlines before saving the PDF. Old `.ai` files (Illustrator 8 and earlier) are read like EPS. |
| EPS / PostScript | `.eps`, `.epsf`, `.epsi`, `.ps` | Vector artwork from Illustrator, Inkscape, CorelDRAW and others, with its fill and line colours. Pictures inside the EPS come in as images (trace them for cut lines); text is left out. |
| HP-GL | `.plt`, `.hpgl`, `.hgl` | Cut files from other programs; pen colours become line colours. |
| Brother ScanNCut | `.fcm` | Cut lines come in as cut lines, drawn lines as lines that aren't cut. |
| Pictures | `.png`, `.jpg`, `.jpeg`, `.gif`, `.bmp`, `.tif`, `.tiff`, `.webp` | Through the upload wizard - see [Images and tracing](Images-and-Tracing). |

**Silhouette Studio** `.studio3` files (Studio 3 and later) open with their outlines and pictures, where they were on the mat - a Print & Cut design comes in with its picture and its cut line. Text, colours and cut settings aren't brought over yet: check the design, or export SVG/DXF from Silhouette Studio for those.

## Exporting

All in the **File** menu:

| Export | |
|---|---|
| **SVG** | The design for other programs. Colours keep their transparency. |
| **SVG (cut lines only)** | Just what will be cut, with no fills. |
| **DXF** | For CAD and laser software. |
| **G-code** | For pen plotters and CNC drag-knife machines. |
| **Print & Cut PDF** | The printable sheet with registration marks - print at 100%. See [Print and Cut](Print-and-Cut). |
| **Cut job (GPGL)** | Silhouette / Graphtec commands, ready to send to a machine. |
| **Cut job (PLT / HP-GL)** | HP-GL commands for vinyl cutters. |
| **Cut job (DMPL)** | For Summa and other DMPL cutters. |
| **Brother ScanNCut (.fcm)** | A design file for CanvasWorkspace or the machine. |

## Fonts

Fonts you make in **Text ▸ Fonts** can be exported as `.ttf` files for other programs.
