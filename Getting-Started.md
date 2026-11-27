# Getting started

## The window

![The CutCraft window](images/window.png)

| Area | What it's for |
|---|---|
| **Menu bar** (top) | File, Edit, View, Object, Tools, Page, Send and Help menus. |
| **Toolbar** | New, open, save, import and export; undo and redo; cut, copy, paste and delete; zoom; group and ungroup; flip; align and distribute; Weld, Subtract, Intersect, Exclude, Unite and Flatten. The blue **Make it** button on the right opens the [Make it screen](Cutting-and-Make-It). |
| **Edit bar** | The selection's X, Y, width and height (in your units or %), the aspect-ratio lock, the rotation angle and the 9-dot **anchor** that sets which point of the selection X/Y, resizing and rotation use. It changes with the selection - for text it shows font and size, for a picture the image tools. |
| **Tools** (left) | Drawing and editing tools. See [Drawing and selecting](Drawing-and-Selecting). |
| **Canvas** | The page (your material), on its cutting mat, with rulers and the grid. |
| **Side panel** (right) | Settings for whatever you're doing, in tabs. |
| **Category rail** (far right) | Picks which tabs the side panel shows: **Design**, **Edit**, **Style**, **Text**, **Image**, **Make** and **More**. |
| **Page tabs** (bottom) | Switch between pages; **+** adds one. |
| **Status bar** | Pointer position, zoom, what's selected, and messages from the last action. |

### The side panel tabs

| Category | Tabs |
|---|---|
| Design | Page, Layers, History, Parameters |
| Edit | Transform, Replicate, Modify, Path tools, Warp, Distort, Drawing tools |
| Style | Fill & Line, Colours, Effects, Art, Dieline |
| Text | Text, Fonts, Barcode, Mail merge |
| Image | Image, Trace, PixScan |
| Make | Send, Print & Cut |
| More | Script, Prefs |

## Your first cut

1. **Pick your machine.** In **Design ▸ Page**, choose the machine, the media size and the cutting mat.
2. **Draw something.** Pick the Rectangle tool (`R`) and drag on the page, or type with the Text tool (`T`). New shapes get a red cut line.
3. **Check the cut style.** With the shape selected, open **Style ▸ Fill & Line**; under *Cut style* choose **Cut**.
4. **Click Make it.** The Make it screen shows your design on its mat(s). Pick the material, the action (Cut, Sketch, Score…) and the tool.
5. **Pick and connect the machine** in the **Machine** tab (USB, Bluetooth or network) and click **Scan**.
6. **Test cut first**, then **Cut this mat**.

## The Home screen

When you start CutCraft and you have recent designs, the Home screen shows them as a gallery with thumbnails. From there you can start a **New design**, **Open…** a file or **Browse a folder…** of designs. **File ▸ Home (recent designs)** brings it back.

## Opening, importing and saving

- **File ▸ Open** opens a CutCraft design (`.cutcraft`) or any supported file as a new design.
- **File ▸ Import / Merge** (`Ctrl+I`) adds a file's contents to the current design. You can also drag files onto the window.
- Pictures go through the **upload wizard**, which asks how you'll use them - see [Images and tracing](Images-and-Tracing).
- **File ▸ Save** (`Ctrl+S`) and **Save As** save as `.cutcraft`.
- See [File formats](File-Formats) for everything CutCraft reads and writes.

## Unsaved work and crash recovery

CutCraft backs up unsaved work every few minutes (set the interval in **More ▸ Prefs**). If it didn't close properly last time, it asks on start whether to **Restore** the backup, **Discard** it, or decide **Later**. Closing with unsaved changes asks whether to save first.

CutCraft remembers its window's position and size, and where you last moved each popup window.

## Preferences

**More ▸ Prefs** (or **File ▸ Preferences**):

| Setting | |
|---|---|
| Units | mm, cm or inches throughout |
| Dark theme | Dark or light colours |
| Show rulers | Rulers along the canvas |
| Nudge distance | How far the arrow keys move a selection (Shift moves 10×) |
| Paste / duplicate offset | How far a pasted or duplicated copy is moved from the original |
| Back up unsaved work every | The crash-recovery interval |
| Default font, default text size | What the Text tool starts with |
| My materials | Materials you've saved from the Send panel (delete with ✖) |

## The sample design

**Help ▸ Load sample design** opens a small design with a few shapes and some text - handy for trying things out. **Help ▸ Keyboard shortcuts** lists the shortcuts; there's also a [shortcuts page](Keyboard-Shortcuts).

## Language

CutCraft's interface comes in 41 languages: English, Español, Français, Deutsch, Português, Italiano, 日本語, 한국어, 简体中文, Русский, Nederlands, Polski, Türkçe, Svenska, Українська, Tiếng Việt, ไทย, Bahasa Indonesia, Čeština, Ελληνικά, Magyar, Română, Dansk, Norsk bokmål, Suomi, 繁體中文, Slovenčina, Filipino, Bahasa Melayu, Български, Hrvatski, Српски, Català, Lietuvių, Latviešu, Eesti, Slovenščina, ქართული, Հայերեն, Монгол and Kiswahili. Choose one from the **🌐 Language** menu at the top of the window, or in **Preferences**. It changes at once and is remembered. Messages with numbers or names in them (such as status and error messages) are still in English.

