# Print and Cut

Print and Cut prints your design on a home printer, then the cutter finds the printed **registration marks** with its optical sensor and cuts round the artwork. It's how you make stickers, labels and printed cut-outs. It works with machines that read registration marks - Silhouette, Graphtec and similar. (Brother ScanNCut scans the sheet itself instead; see [Brother ScanNCut](Brother-ScanNCut).)

## Making a Print and Cut design

1. **Turn on registration marks** in **Make ▸ Print & Cut**: tick **Enable registration marks**. Set the **Mark length**, **Thickness** and **Inset from edge** to match what your machine expects (the defaults suit Silhouette machines).
2. **Keep your artwork inside the dashed orange safe area** on the page - the marks need clear space round them.
3. **Give the artwork a cut line.** The easy ways:
   - Upload a picture as a **Print Then Cut image** (the upload wizard adds the cut line round it);
   - **Object ▸ Flatten** turns a selection into one printed picture with one cut line round its outer edge;
   - or add an outline with **Style ▸ Effects ▸ Contour / sticker outline**.
4. **Print it: File ▸ Print… (`Ctrl+P`)** sends the page straight to your printer at its true size. On Windows you get the usual print dialog (pick the printer, copies and its settings - CutCraft turns it to landscape for a landscape page); on macOS and Linux CutCraft lists your printers. The page is lined up with the paper's corner, so it isn't shifted by the printer's margins. Check the printer's own settings aren't set to scale or *fit to page*, and that its paper size matches the page. Or **File ▸ Export Print & Cut PDF…** and print that at **100% scale**.
5. Load the printed sheet into the cutter and **Send** (or cut from the Make it screen). The cutter finds the marks first, then cuts.

What's printed: every shape's fill and pictures, plus the marks. Shapes marked **Don't print** (*Style ▸ Fill & Line*) and cut-only lines are left out.

## Calibration

If cuts land a little off the print every time, calibrate. CutCraft measures how far off they are and corrects every Print and Cut job on that machine from then on. Open it with **Make ▸ Print & Cut ▸ Calibrate Print & Cut…**.

![The calibration wizard](images/calibration.png)

### 1. Make the test sheet

**Add the test sheet** adds a page with registration marks, five black dots (near each corner and in the middle), a 20 mm square to cut round each dot, and small grey rulers across each square's left and top edges, with ticks every 0.5 mm.

### 2. Print it and cut it

**Export print PDF…**, print at 100%, load it and send the page with registration marks as usual. To measure from a photo, give the squares a **pen** action (Sketch) so they show up in ink - cut lines barely show in a photo.

### 3. Measure

- **From a photo:** **Load a photo or scan…** - a photo from straight above with the whole sheet in view, or a flatbed scan. CutCraft finds the dots and squares, allows for the camera angle, and fills in how far each square landed from its dot.
- **By eye:** read where each square's left edge crosses its ruler (**Right**, + to the right) and where its top edge crosses the other ruler (**Down**, + lower), and type the numbers in.

Untick any square that didn't come out. The wizard shows the correction - for example *cuts were 0.40 mm right, 0.20 mm low, turned 0.05°, +0.10% in size* - and warns if a number is large enough that the sheet probably wasn't printed at 100%.

### 4. Save

**Save for *your machine***. The Print & Cut panel then shows the saved calibration, and it's applied automatically whenever you send with registration marks. **Remove saved calibration** clears it.

The test sheet is always cut without the saved correction, so you can redo the calibration whenever cuts start to drift - after changing printer, for example.

## Tips

- Print at 100% scale every time - check the printer dialog's scaling.
- Good, even lighting helps the cutter's sensor find the marks; glossy or dark paper can confuse it.
- Do a test print and cut on plain paper before using sticker sheets.
