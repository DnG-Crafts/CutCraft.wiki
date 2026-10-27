# Troubleshooting

## The cutter isn't found

- Check the cable, that the machine is switched on, and that media is loaded.
- Close the machine maker's own software (Silhouette Studio, CanvasWorkspace…) - only one program can use the machine at a time.
- In **Make ▸ Send ▸ Connection**, choose **USB** and click **⟳ Scan** again.
- **Query status & firmware** shows whether CutCraft can talk to the machine and what it reports.
- On Windows, CutCraft reaches cutters through their USB printer driver or through the WinUSB driver. If a machine shows up in Device Manager but not in CutCraft, it may need the WinUSB driver.
- For network cutters, check the **Address** (for example `192.168.1.50:9100`) and that the computer and cutter are on the same network.

For Brother ScanNCut machines see [Brother ScanNCut](Brother-ScanNCut#if-something-goes-wrong).

## Cuts are in the wrong place

- **Print and Cut** cuts consistently off the print: run the [calibration wizard](Print-and-Cut#calibration).
- Check the **media size** and **cutting mat** in *Design ▸ Page* match what's loaded.
- **Only cut inside media** (Send panel) skips anything off the page - turn it off if part of the design should be cut there.
- Heat-transfer vinyl must be cut **mirrored** - check *Cut mirror-image*.

## Cuts don't go through, or cut the backing

Adjust **Force**, **Speed**, **Passes** and **Blade depth** in the Send panel, and always use **Test cut** on scrap first. Save settings that work with **Save current settings as a material…**.

## The window is blank, slow, or uses a lot of CPU

CutCraft draws with your graphics chip. At start-up it tries DirectX 12 (Vulkan on other systems), then OpenGL, and only if both fail the slow software renderer.

- Each start writes `startup.log` to the settings folder (`%APPDATA%\CutCraft` on Windows). Its `graphics:` line names the chip and renderer in use. *Basic Render Driver* or `Cpu` means software drawing - install the graphics driver from Intel, AMD or NVIDIA (not Windows Update).
- If the graphics renderer crashes at start-up, the next start switches to OpenGL by itself. Delete the `use-opengl` file in the settings folder to try the graphics chip again.
- Set the environment variable `CUTCRAFT_RENDERER=gl` to force OpenGL - useful on older chips, virtual machines and remote desktop.
- CutCraft only redraws when something changes. If the log mentions it *redrawing while idle*, that's worth reporting.

## I lost my work

If CutCraft closed unexpectedly, it offers to **Restore** your last backup the next time it starts. Backups are made every few minutes (set in *More ▸ Prefs*). Choosing **Later** keeps the backup and asks again next time.

## Where CutCraft keeps its files

The settings folder (`%APPDATA%\CutCraft` on Windows) holds:

| File | |
|---|---|
| `prefs.json` | Your preferences, saved materials, window and popup positions, Print and Cut calibrations |
| `recovery\` | Backups of unsaved work |
| `startup.log` | The start-up log |
| `brother_usb.log` | A note of each send to a Brother ScanNCut |
