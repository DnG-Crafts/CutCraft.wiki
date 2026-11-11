# Supported machines

Pick your machine in **Design ▸ Page ▸ Machine**. The machine decides the command language CutCraft sends, the maximum cutting width and the number of tool carriages.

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

Hobby CNC drag knives, pen plotters and diode lasers with a GRBL controller (GRBL 1.1, grblHAL, FluidNC). Pick **GRBL machine (CNC / plotter / laser)** in Page setup and set the media size to your bed. They connect over a USB serial port - see [GRBL machines](Cutting-and-Make-It#grbl-machines).

## Cricut Maker 3 (cutcutgo firmware)

A Maker 3 running a port of the cutcutgo firmware, which speaks a version of GRBL. Pick **Cricut Maker 3 (cutcutgo firmware)** in Page setup. See [the Maker 3 steps](Cutting-and-Make-It#cricut-maker-3-cutcutgo). A Maker 3 on Cricut's own firmware won't work.

## Not supported

Cricut and KNK machines use their own closed formats and can't be driven by CutCraft. You can still design in CutCraft and export SVG or DXF for their software.

## Connecting

| Connection | Notes |
|---|---|
| USB | Works on Windows, macOS and Linux. Click **⟳ Scan** in *Make ▸ Send ▸ Connection*. On Windows the cutter may need the WinUSB driver - see [Troubleshooting](Troubleshooting). |
| Bluetooth | For cutters with Bluetooth. |
| Network | Network cutters and print servers, by address and port. |
| File | Writes the cut job to a file (GPGL) instead of a machine. |
| Serial (GRBL) | For GRBL machines: pick the port and speed in *Make ▸ Send ▸ GRBL connection*. Works on Windows, macOS and Linux; on Linux your user needs to be in the `dialout` group (or `uucp` on Arch) to open the port. |
