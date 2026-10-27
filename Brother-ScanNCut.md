# Brother ScanNCut

Brother ScanNCut machines (CM and SDX models) don't take cut commands like other cutters. Instead they take a design file - an `.fcm` file - and you cut it from the machine's own screen. CutCraft makes that file and can send it straight to the machine over USB.

## Setting up

In **Design ▸ Page**, pick your ScanNCut model as the **Machine** (or *Brother ScanNCut (any model)*). The Send panel and Make it screen then change to suit it: force, speed and blade settings are hidden, because the ScanNCut sets those itself.

## Sending over USB

1. Connect the ScanNCut to the computer with its USB cable and turn it on.
2. **Close CanvasWorkspace** if it's open - only one program can use the machine at a time.
3. Put the machine on its **home screen**.
4. Click **✂ Send to ScanNCut** (Send panel) or **✂ Send this mat to ScanNCut** (Make it screen). **Test cut** sends a small test square.
5. When it says *Sent*, pick the design on the machine's screen and cut it.

If the machine isn't on its home screen it refuses the file, and CutCraft says: *The ScanNCut didn't accept the file - go to the home screen on the machine and send again.*

## Saving an .fcm file

**💾 Save .fcm…** (Send panel, or the Make it screen) - or **File ▸ Export for Brother ScanNCut (.fcm)** - saves the design as a file to open in CanvasWorkspace or copy to a USB stick for the machine.

## How the design is converted

- Each shape becomes a piece on the machine.
- Lines with a **Cut** action are cut; **Sketch**, **Score** and pen lines are drawn; **Emboss** uses the emboss tool; **Perforate** becomes dashed cuts. **Stipple** isn't supported on the ScanNCut and is left out (CutCraft tells you).
- The 12×12 and 12×24 in mats are supported. CutCraft warns you if part of the design is outside the mat's cut area.
- The file includes a thumbnail picture of the design, shown on the machine's screen.

## Opening .fcm files

**File ▸ Open** or **Import** reads `.fcm` files from CanvasWorkspace or the machine: cut lines come in as red cut lines, drawn lines as black lines that aren't cut.

## If something goes wrong

- *No ScanNCut found* - check the cable and that the machine is on.
- *Couldn't open / claim the ScanNCut* - CanvasWorkspace or another program is using it; close it.
- *The ScanNCut isn't reading* - the machine may be asleep or busy. Wake it, go to the home screen, and if it still won't take the file, turn it off and on.

Every send is noted in `brother_usb.log` in CutCraft's settings folder (`%APPDATA%\CutCraft` on Windows), which helps if you need to report a problem.
