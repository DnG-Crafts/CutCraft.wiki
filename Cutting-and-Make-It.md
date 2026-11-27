# Cutting and Make it

There are two ways to cut:

- The **Make it** screen (the blue button top right) - your design laid out on mats, one material per mat, cut mat by mat. This is the easy way and the one most people use.
- The **Send** panel (**Make ▸ Send**, `Ctrl+Enter`) - the whole page in one go, with every machine setting to hand.

Both use the machine and connection set up in the **Machine** tab (the rail on the right).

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

## The Machine tab

Everything about the machine is in one place, the **Machine** tab on the rail at the right:

- **Which machine** you're cutting with (Page setup and the Send panel show it, with a link here).
- The **Language** it speaks (for machines where there's a choice).
- **How it's connected**: USB, Bluetooth, network or file, or the serial connection for GRBL machines and the Cricuts, with their jog, tool and height controls and **Machine settings**.

For the Cricuts and GRBL machines, tick **Connect automatically** and CutCraft connects with the last settings by itself: 2 s after it opens, and whenever the machine is switched on later. It stops after you click **Disconnect**, until you connect again, and only the first CutCraft window does it. When it's not connected, you can also click the red **● not connected** in Page setup or Send to connect.

**Over Wi-Fi:** a machine with only a USB cable can be reached over Wi-Fi through the CutCraft Wi-Fi gateway, an ESP32-S3 board the machine is plugged into (the firmware and set-up steps are in the `esp32/CutCraftGateway` folder). For GRBL machines and the Cricuts, choose **Wi-Fi gateway** instead of **USB** and enter its address (`cutgw.local`). For Silhouette, Graphtec and other USB cutters, choose **Network** and enter the same address.

Then go to **Make ▸ Send** to choose what each group does and send the job.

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

The **Language** the machine speaks: **GPGL** (Silhouette / Graphtec), **HP-GL** (Roland, GCC, USCutter and most vinyl cutters) **DMPL** (Summa and others) or **G-code to GRBL** (hobby CNC cutters, pen plotters and lasers, over a serial port). It's set by the machine you pick in the Machine tab. GPGL has two dialects: **Community** (the default, well tested) and **Graphtec** (experimental - do a test cut first).

### Connection

| | |
|---|---|
| **USB** | **⟳ Scan** lists the cutters plugged in; pick yours. |
| **Bluetooth** | For cutters with Bluetooth. |
| **Network** | An **Address** like `192.168.1.50:9100` - for network cutters and print servers. |
| **File** | Writes the cut job to a file instead of a machine. |

**Query status & firmware** checks the connection and shows what the machine reports.

### GRBL machines

With the **G-code to GRBL** language the Connection section becomes **GRBL connection**:

1. Plug the machine in by USB, pick its **Port** (⟳ looks again; or type a name like `COM5` or `/dev/ttyACM0`) and **Speed** (most GRBL boards use 115200), then **Connect**.
2. The status shows what the machine is doing (Idle, Run, Hold, Alarm…) and where the tool is, measured from your origin.
3. If it's in **Alarm**, **⌂ Home** it (needs limit switches) or **Unlock** it.
4. **Jog** it with the arrows (0.1, 1, 10 or 50 mm a click; ■ stops a jog) to where the page's corner should be, then **Set origin here**. With a Z axis, touch the tip on the material and **Set Z0 here**.
5. **Frame the job** moves round the job's outer box with the tool up (laser off) so you can check where it lands.
6. **✂ Send**. The progress bar counts the lines the machine has accepted. **Cancel** holds the machine, then resets it, so it stops without losing its position.

**⏸ Hold**, **▶ Resume** and **Reset** work at any time. **Go to origin** and **Tool up** do what they say. The **Console** shows the conversation and sends your own commands (`$$` lists the machine's settings). If the machine refuses a line, the job stops and the message says which line and why.

**Machine settings** (kept between sessions):

| | |
|---|---|
| **Tool** | **Z axis** (knife or pen on a Z axis: up and down heights, plunge speed), **Servo pen lift** (`M3 S…` up and down values and a wait for the servo) or **Laser** (`M4`, full-power S value - each group's **Force** is its power; turn on GRBL's laser mode, `$32=1`). |
| **Feed** | From each group's **Speed** (Speed × 300 mm/min by default) or one fixed feed. |
| **Origin** | Front-left with Y going away from you (most machines), or back-left like the page. |
| **Go back to the origin when done** | |

**Export G-code…** saves the job as an `.nc` file for another G-code sender.

Keep a hand near the machine's stop, and never leave a laser running unattended.

### Cricut Maker 3 (cutcutgo)

With **Cricut Maker 3 (cutcutgo firmware)** chosen in the Machine tab, its section becomes **Cricut Maker 3 connection**. Each group's **Tool** picks what does the work:

| Tool | Holder | Default height and speed (copy paper) |
|---|---|---|
| **Sketch pen** (or the Sketch action) | A | Z-4, 600 mm/min |
| **AutoBlade / Ratchet / Deep-cut blade** (the fine-point blade) | B | Z-9, 450 mm/min |
| **Rotary blade** (fabric) | B | Z-10, 300 mm/min |
| **Knife blade** | B | Z-9.5, 300 mm/min |
| **Scoring wheel (01 / 02)** | B | Z-9.5, 300 mm/min |
| **Perforation blade (11)**, **Wavy blade (31)**, **Fine debossing tip (21)**, **Engraving tip (41)** | B | Z-9, 300 mm/min (not yet tried on material) |

Change these under **Machine settings**, or find them with **Find a tool height**: every tool sits a little differently each time it's fitted.

**Holder B's drive-housing tools** (the ones with a gear on top: everything in the table except the pen and the fine-point blade) are recognised by the machine:

- **Load tool** lifts both holders and moves the carriage to the middle so you can reach holder B. Fit or change the tool.
- **Detect tool** homes, scans the tool (30-40 seconds) and sets **In holder B** to what it found, with a green "detected" beside it. **In holder B** is the tool **Find a tool height** saves to; if you change it by hand, the "detected" mark goes. Both buttons leave **Holder B** as the active tool (the position numbers then read 39 mm lower in X, because the machine reports where holder B's tip is). The fine-point blade has no marks, so a scan with it fitted says "no drive-housing tool found": that's expected.
- Every job using one of these tools scans it again at the start. If it isn't the tool the group asks for, the job stops before anything is lowered. The single (01) and double (02) scoring wheels look the same to the machine, so CutCraft treats them as one tool, **Scoring wheel (01 / 02)**.
- The **knife blade**'s tip trails its turning point by 3 mm, so CutCraft runs each cut 3 mm further along and lifts at corners. The machine turns the knife to face each new cut as it goes down.

A job with a pen and a holder B tool changes between them by itself. A job with two different holder B tools pauses between them, with the carriage parked, and asks you to swap. Every Maker 3 job ends parked in the middle at the mat's top edge, ready to eject or change a tool, with the holder it last used still selected. CutCraft remembers the active holder and what's in holder B between sessions, and selects that holder again when it connects. Depth and speed are set per tool, not per group.

1. Hold Power for 3 seconds and let the machine home itself. Its USB port only exists once it's on. Click ⟳ (the port is found automatically), then **Connect**. It can take up to a minute to answer.
2. Fit the tool, then click **Home tools**: fitting pushes the holder.
3. Push the mat against the rollers until the feed button flashes, then press it to load. CutCraft can't do this or see whether a mat is in, so it asks you before each job.
4. **Find a tool height** walks you through lowering the tool until it touches, then saves it. Heights change every time a tool is re-seated.
5. Pick the **12 x 12** or **12 x 24** mat in Page setup, and **Frame the job** (it uses the job's first tool). The page's top-left corner is the top-left of the mat's work area, which is 301 mm wide. Both tools use the same coordinates: the firmware allows for where each holder sits, so a pen drawing and a blade cut land on the same spot. If **Go to mat centre** doesn't land on the middle of the mat, jog there and click **Make this the mat centre** (or set **Shift plain cuts** in Machine settings).
6. Use **Test cut** the first time. It makes a letter F at the page centre: if it isn't upright and readable, tick **Turn the design half a turn** in Machine settings.
7. **✂ Send**. When it finishes, press the feed button to eject the mat.

| | |
|---|---|
| **Pause / Resume** | Slows to a stop part-way along the line and carries on from there. The tool stays where it is. |
| **Cancel / Reset** | Stops every motor at once and clears the queue. The position may be off afterwards, so CutCraft won't start another job until you **Home**. |
| **Steering on / off** | With **Rotary** as the Active tool: turns blade steering on or off by hand. Turning it on takes about 25 seconds and needs a rotary blade fitted. Jobs do this for you. |
| **Alarms** | After a stall the machine stops answering until you click **Reset**. Then **Home**. |

In a real emergency use the mains switch: these are commands over USB, and the Power button only works when the machine is idle.

The machine has no limits of its own, so CutCraft keeps every move on the mat's work area (X 0 to 301, and the mat's length). The pen (holder A) is on the left of the carriage and the blade (holder B) on the right, about 39 mm apart. The pen reaches the mat's left edge at about X301; the blade only gets there with the carriage further left, at X340 in the pen's numbers (where the pen hangs off the mat). With the blade selected the machine takes the 39 mm off for you, so either tool's numbers run from 0 to 301 across the mat and a pen drawing and a blade cut land on the same spot. Jogging can take the carriage anywhere from X0 to X340, and a tool is only lowered while its own tip is over the mat. and the mat can back out as far as the eject position (`Y-50`). This needs cutcutgo bringup v78 or later.

#### Print & Cut on the Maker 3

The Maker 3 finds the printed sheet with a light sensor on the carriage, by looking for a black box printed round the artwork.

1. In **Page ▸ Registration marks**, turn on the marks. For this machine they're a 3 mm black box. Keep your artwork inside the dashed safe area, and nothing else dark within 15 mm outside the box.
2. Print at **100% / actual size** on white matt paper: **🖨 Print…** in the Registration marks panel sends it straight to a printer at exact size.
3. Put the sheet in the mat's **top-left corner** and load the mat.
4. **✂ Send**. The machine scans the box, works out where the sheet is, then cuts. **Find the printed sheet** does just the scanning, to check. In the Registration marks panel, choose how much to scan:

   | Scan | Scans | Time | Finds |
   |---|---|---|---|
   | **One corner** | 4 | under a minute | where the sheet is (assumes it's straight and printed at 100%) |
   | **Three corners** | 12 | about 2 minutes | also how it's turned, and its printed size across and down |
   | **The whole box** | 16 | about 3 minutes | also any skew, and checks the scans agree (the most accurate) |
5. It won't cut if a side isn't found, if the box's corners don't line up within 0.5 mm, or if the print isn't within 3% of its true size.

CutCraft already moves Print & Cut cuts 0.35 mm left and 0.45 mm down, measured on a real machine, so they land on the print. If yours still land off the same way every time, fine-tune with **Move Print & Cut cuts** in Machine settings (0 / 0 is the built-in offset): if they cut too high, move them down by that much; if they're too far left, move them right.

The console only sends `$$`, `$G`, `$#`, `$I`, `$H`, `$HZ`, `$HX` and `$X`, so that every move goes through those checks.

### Sending

- **✂ Send** cuts the page.
- **Test cut** cuts a small square with a triangle in it at the origin. Always try new settings on scrap first.
- **Cancel** stops a send.
- **Export GPGL…** / **Export PLT…** save the cut job as a file (and **Export G-code…** for a GRBL machine).
