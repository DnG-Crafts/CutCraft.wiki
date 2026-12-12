# Supported machines

Pick your machine in the **Machine** tab (on the rail at the right; Page setup shows which one is chosen, with a link there). The machine decides the command language CutCraft sends, the maximum cutting width and the number of tool carriages.

> **Always do a test cut.** Many of these machines haven't been tested with CutCraft. Their command languages are public standards, but settings and quirks vary - try **Test cut** on scrap before cutting good material.

## Silhouette and Graphtec (GPGL)

Silhouette Cameo 3, Cameo 4, Cameo 4 Plus, Cameo 4 Pro / Pro Mk2, Cameo 5, Cameo 5 Plus, Portrait 3, Portrait 4, Curio / Curio 2, and Graphtec (GPGL) cutters.

CutCraft recognises Silhouette machines plugged in over USB and labels them by model. Two-carriage machines (Cameo 4 and 5) can hold a pen and a blade at once.

## Brother ScanNCut (.fcm)

CM300, CM350, CM550DX, CM650W, SDX85, SDX125, SDX135, SDX225, SDX230D, SDX325, SDX330D, SDX1000, SDX1200, SDX2200D, or *any model*. These are sent a design file rather than cut commands - see [Brother ScanNCut](Brother-ScanNCut).

## HP-GL vinyl cutters

Roland CAMM-1 GS-24 and GX-24, USCutter MH-721 and Titan 3, Siser Juliet, Romeo and Momento, and a long list of other HP-GL cutters, including: AnaGraph, APD, ArcSign, Arthur, Art Creation, ArtSign, ASC365, Bascocut, B-Cut, BDF, Black Cat, Blacksail, Boyi, Bren, Bridge, Calortrans, Copam, Cotek, CrocCut, CutOk, Cuyi, DGI, Dika, Dragon, EastSign, eCut, FlyCut, Focus Binding, Galaxy, GCC i-Craft and RX II, Gerber, GerCutter, Goldcut, Gota de Tinta, Hefei Kaxing, Helo, HighLight, HobbyCut, HP, Ioline, JiaChen, Jinka, Kasa, Katana, KingCut, LikCut, Liyu, LokLik, Magic Transfer, Marsh, Master Vinyl Cutter, Mimaki, MoMo, Monoprice, Moritzu, Muse, MyCut, MyDigiDi, OmniSign Plus, PCut, PixMax, Polaris, PowerCut, Rabbit, Ramtin, Redsail, Refine, Rheinstern, Rohs, Saga, Seiki, SignKey, SignMax, Singer Momento, SSK, StarCraft, STM Robotics, Transmax, UKCutter, Vevor, Vevor Smart, VicSign, Vinyl Express Panther and Rogue, Vinyl4, Vinyl Systems, Workhorse, YingHe and Yow.

The cutting widths listed for these are nominal - set your real media size in Page setup.

## Summa and others (DMPL)

Summa S Class and SummaCut D60, AmCoZa, Tenneth and Tenneth Craft.

## GRBL machines (G-code)

Hobby CNC drag knives, pen plotters and diode lasers with a GRBL controller (GRBL 1.1, grblHAL, FluidNC). Pick **GRBL machine (CNC / plotter / laser)** in the Machine tab and set the media size to your bed. They connect over a USB serial port - see [GRBL machines](Cutting-and-Make-It#grbl-machines).

## Cricut Maker 3 (cutcutgo firmware)

A Maker 3 running a port of the cutcutgo firmware, which speaks a version of GRBL. Pick **Cricut Maker 3 (cutcutgo firmware)** in the Machine tab. See [the Maker 3 steps](Cutting-and-Make-It#cricut-maker-3-cutcutgo). A Maker 3 on Cricut's own firmware won't work.

## Cricut Explore 3 (cutcutgo firmware)

An Explore 3 running the same cutcutgo firmware. Pick **Cricut Explore 3 (cutcutgo firmware)** in the Machine tab. It works like the Maker 3 (see [the Maker 3 steps](Cutting-and-Make-It#cricut-maker-3-cutcutgo)), with these differences:

- It has two clamps, the pen (A) and the fine-point blade (B), and no drive housing: no rotary, knife, scoring or other drive-housing tools, and no Detect tool.
- It homes itself when it's switched on (firmware Explore v45 and later), and CutCraft homes it again at the start of every job, because its clamps can lose steps without an alarm.
- The clamps only go down to Z-8.5. The starting heights are the measured ones (pen Z-4.5, fine-point blade Z-8 on copy paper); check yours with **Find a tool height**, since they change whenever a tool is re-seated.
- X runs to 335 with the pen and to 297.4 with the blade (the firmware lines the blade up with the pen, so a drawing and a cut at the same place line up).
- Print & Cut works the same way as on the Maker 3. The Explore's sensor sits in a different place, which CutCraft allows for, and each side is scanned both ways and averaged, which cancels its 0.8 mm lag.

## Cricut Maker (cutcutgo firmware)

The original Cricut Maker running the servo build of the same firmware. Pick **Cricut Maker (cutcutgo firmware)** in the Machine tab. It works like the Maker 3 (see [the Maker 3 steps](Cutting-and-Make-It#cricut-maker-3-cutcutgo)): the pen in holder A, the fine-point blade or a drive-housing tool in holder B, **Load tool** and **Detect tool**, and Print & Cut. The differences:

- The pen sits lower: it touches at about Z-8 and draws at Z-9, which is CutCraft's starting height for it. Check yours with **Find a tool height**.
- The blade reaches X 300.5 (the pen 340), because holder B is 39.5 mm from the pen.
- It has no mat sensor: the feed button always feeds the same 45 mm, so push the mat against the rollers before pressing it.
- Its light sensor sits in a different place and its sheet can land a few mm further from where it should, so CutCraft looks 20 mm either side of each line of the printed box. Use 3 to 5 mm thick box lines.
- The Maker, Maker 3 and Explore 3 look the same over USB. CutCraft asks the machine for its settings when it connects, and warns you (with a button to switch) if the machine chosen doesn't match the one connected. The Explore Air 2 is told apart the same way.

## Cricut Explore Air 2 (cutcutgo firmware)

An Explore Air 2 running the same cutcutgo firmware (it needs the project's own firmware in its second chip too). Pick **Cricut Explore Air 2 (cutcutgo firmware)** in the Machine tab. It works like the Explore 3, with the pen in clamp A and the fine-point blade in clamp B, and these differences:

- Bluetooth needs a cutcutgo build from 12 December 2026 (20:52) or later, and Windows asks for a PIN when you pair it: see below.
- Hold Power for 1 s to switch it on, and let it home.
- It has no mat sensor and the feed button doesn't flash: push the mat against the rollers and press it. Press again to eject, then load again before the next job.
- The starting heights are the measured ones: pen Z-4, fine-point blade Z-5 on copy paper. Check yours with **Find a tool height**.
- The pen covers the whole mat, but the blade can't reach the 6 mm nearest the mat's left edge. CutCraft says so before the job starts.
- The pen can run at up to 3000 mm/min.
- Print & Cut works with the printed box, placed at least 15 mm from the page's left edge. CutCraft homes the machine before the scan and not again before the cut. Don't home it, eject the mat or switch it off in between.

## Cricuts over Bluetooth

The Cricuts on cutcutgo also connect over Bluetooth, with everything working as over USB, Print & Cut included (Print & Cut over Bluetooth hasn't been tried on the Explore Air 2 yet):

1. Pair the machine once in Windows' Bluetooth settings, with the machine switched on. It shows as **Maker3-xxxx**, **Explore3-xxxx**, **Maker-xxxx** or **CricutAIR2-xxxx**. Only the Explore Air 2 asks for a PIN: Cricut's is **0000**. If Windows 11 doesn't find it, set **Bluetooth devices discovery** to **Advanced** in those settings.
2. In the Machine tab, choose **Bluetooth** (instead of USB or Wi-Fi gateway) and pick the machine by its name, e.g. **Explore3-ED2F (COM15)**. Only paired machines are listed: Windows' own "incoming" Bluetooth ports, which never reach a machine, are left out.
3. Connect. It takes a second or two longer than USB, or about five seconds on the Explore Air 2. **Connect automatically** keeps trying every 15 s while the machine is off.

Use one connection at a time: the machine answers whichever link sent the last command, so don't use USB and Bluetooth together. Firmware updates still go over USB.

## Not supported

Cricut and KNK machines use their own closed formats and can't be driven by CutCraft. You can still design in CutCraft and export SVG or DXF for their software.

## Connecting

| Connection | Notes |
|---|---|
| USB | Works on Windows, macOS and Linux. Click **⟳ Scan** in the *Machine* tab. On Windows the cutter may need the WinUSB driver - see [Troubleshooting](Troubleshooting). |
| Bluetooth | For cutters with Bluetooth. |
| Network | Network cutters and print servers, by address and port. |
| File | Writes the cut job to a file (GPGL) instead of a machine. |
| Serial (GRBL) | For GRBL machines: pick the port and speed in the *Machine* tab. Works on Windows, macOS and Linux; on Linux your user needs to be in the `dialout` group (or `uucp` on Arch) to open the port. |
