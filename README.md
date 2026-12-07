<div align="center">

# THL W8 Photo Frame

**A 2013 Android phone, a 3D printer and an Immich server walk into a wall.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Android 4.x](https://img.shields.io/badge/Android-4.2.1%20%C2%B7%20API%2017-3DDC84?logo=android&logoColor=white)](#software)
[![Immich](https://img.shields.io/badge/Immich-slideshow-4250AF)](#software)
[![PETG](https://img.shields.io/badge/Print-PETG%20%C2%B7%200.3%20mm-F97316)](#3d-printing)
[![Printer](https://img.shields.io/badge/Printer-Kingroon%20KP3S%20Pro%20S1-6B7280)](#3d-printing)

<img src="photos/front-slideshow.jpg" alt="THL W8 photo frame on the wall, showing a slideshow" width="820">

*The finished frame: a THL W8 (5", 720p) in a printed PETG housing, pulling random photos from a self-hosted Immich album.*

</div>

---

## Why

The THL W8 was a $250 Chinese quad-core phone from 2013 — MediaTek MT6589, 1 GB RAM, 720×1280 IPS. Its screen is still perfectly good, its Wi-Fi still works, and its battery is long dead anyway. That makes it an ideal always-on wall frame: no cell to swell, nothing to lose, and a display that costs nothing to burn through.

This repo contains everything needed to rebuild one:

| | |
|---|---|
| 🖨️ **[`stl/`](stl)** | print-ready meshes + a sliced `Assembly.3mf` project |
| 📐 **[`cad/`](cad)** | parametric source (Siemens NX `.prt`) |
| 📱 **[`apk/`](apk)** | the two Android apps the frame runs |
| 🖼️ **[`photos/`](photos)** | build photos |

## Bill of materials

| Part | Notes |
|---|---|
| THL W8 phone | 144 × 74 × 12.1 mm, 5" 1280×720 IPS, MT6589, Android 4.2.1 (API 17) |
| Printed frame | ≈ 40 cm³ of solid PETG at 100 % infill (all parts below) |
| DC-DC converter | **Mini360** module (MP2307DN), 4.75–23 V in → set to **4.20 V** out, 17 × 11 × 3.8 mm |
| USB-C socket | [2-pin panel socket with screw holes and pigtail](https://www.aliexpress.us/item/3256810346896786.html), charge-only; the printed `type-c-case` clamps it |
| USB-C power supply | 5 V, ≥ 2 A — the phone's boot peaks reach ~1.5–2 A |
| M3 × 25 screws | 3 pcs — 2 pull the upper half down onto the lower half, 1 is the leg pivot |
| Nut, 5 × 2.5 mm | 1 pc — locks the leg pivot |

The original 2000 mAh cell is **removed**. The frame runs from the converter soldered straight onto the battery pads, so there is nothing inside that can swell or vent.

## Gallery

<table>
<tr>
<td width="33%"><img src="photos/back-stand.jpg" alt="Rear view with the printed stand leg"><br><sub><b>Rear side</b> — the printed stand leg props the frame up at a slight backward tilt.</sub></td>
<td width="33%"><img src="photos/back-hinge-plug.jpg" alt="Hinge and USB-C power plug detail"><br><sub><b>Hinge and power plug</b> — the phone hangs on a printed hinge; the USB-C lead enters through the printed plug holder.</sub></td>
<td width="33%"><img src="photos/inside-power.jpg" alt="Internals: converter wired to the battery pads"><br><sub><b>Inside</b> — the Mini360 wired to the battery pads (red/black), where the cell used to be.</sub></td>
</tr>
</table>

## 3D printing

Everything is designed to print without supports on a 0.4 mm nozzle. [`stl/Assembly.3mf`](stl/Assembly.3mf) is a ready BambuStudio/OrcaSlicer project with both plates laid out.

| Setting | Value |
|---|---|
| Printer | Kingroon KP3S Pro S1, 0.4 mm nozzle |
| Material | PETG, black |
| Layer height | 0.3 mm (first layer 0.3 mm) |
| Walls | 3 |
| Infill | 100 % |
| Brim | 3 mm |
| Supports | none |
| Build plate | high-temperature plate |

100 % infill and 3 walls are deliberate: these are thin structural parts that carry a phone's weight on a hinge, and they sit near a warm power converter. The upper and lower halves close with **2 × M3 × 25 screws**, so nothing is glued and the frame can be opened again; the leg hangs on a third screw, locked by a single **5 × 2.5 mm nut**.

### Print-ready meshes — [`stl/`](stl)

| File | Size | Bounding box (mm) | Triangles | Volume |
|---|---:|---|---:|---:|
| `1.stl` | 261 KB | 38.6 × 110.0 × 74.9 | 5 342 | 25.9 cm³ |
| `2.stl` | 50 KB | 22.1 × 60.0 × 12.9 | 1 030 | 4.8 cm³ |
| `3.stl` | 86 KB | 48.1 × 15.0 × 73.1 | 1 752 | 6.5 cm³ |
| `4.stl` | 1.6 MB | 12.1 × 24.5 × 23.4 | 34 558 | 3.1 cm³ |
| `Assembly.3mf` | 654 KB | — | — | 2-plate slicer project |

The numbered files are an export of the assembly; for named parts and the mates between them, use the CAD source below.

### CAD source — [`cad/`](cad)

Siemens NX parts, one per printed component:

| Part | Role |
|---|---|
| `thl8 frame.prt` | main housing / frame body |
| `leg.prt` | rear stand leg |
| `hinge.prt`, `hinge2.prt` | tilt hinge between frame and leg |
| `clamp.prt` | phone retaining clamp |
| `type-c-case.prt` | USB-C socket housing |
| `power plug.prt` | cable entry / strain relief |
| `accumilator.prt` | battery-bay block (the converter sits here) |
| `assembly.prt` | full assembly with all parts mated |

## Software

The frame is a stock Android 4.2.1 phone running two tiny apps. Both APKs are in [`apk/`](apk); the sources live in their own repositories.

### [immich-retro-frame](https://github.com/vgdh/immich-retro-frame) — `immich-frame-1.27.apk`

A chrome-less slideshow that pulls album-scoped random photos straight from your own Immich server. No launcher, no status bar, no navigation — just photos, a crossfade, and a tap-to-step gesture.

```bash
adb install -r apk/immich-frame-1.27.apk
```

In settings enter your Immich URL, an API key and pick an album. Both `http://` and `https://` work — HTTPS is served from bundled ISRG Root X1/X2 anchors, because this ROM's own trust store is from 2012. Plain HTTP sends the API key in the clear, so keep it on the LAN or use HTTPS.

### [android4-adb-on-off](https://github.com/vgdh/android4-adb-on-off) — `adb-toggle-1.2.apk`

Android 4.2 has no "adb over network" setting anywhere, and `adb tcpip 5555` does not survive a reboot. This three-button app flips the underlying system properties, so ADB-over-TCP can be switched on from the phone itself and stays on across reboots.

```bash
adb install -r -f apk/adb-toggle-1.2.apk   # -f: this ROM installs to external storage
```

> [!WARNING]
> Android 4.2.1 predates ADB key authentication. With root adbd on port 5555, **anyone who can reach that port has an unauthenticated root shell.** Scope `tcp/5555` to your admin host at the router, never expose it to the WAN, and give the phone a DHCP reservation.

### Kill the "battery low" dialog

There is no battery — only a 4.2 V rail — so the MediaTek fuel gauge counts down from its last learned full and parks at 14 %. It will never shut down, but it pops a warning every ~14 hours. The warning comes from a stock MediaTek package:

```bash
adb shell pm disable com.mediatek.batterywarning   # undo: pm enable
```

`enabled=2` in `dumpsys package` confirms it survived a reboot. Trade-off: if the rail ever really sags, nothing will tell you.

## Power

The cell is replaced by a **Mini360** buck module (MP2307DN, 4.75–23 V in, 1–17 V out, 3 A peak / 1.8 A continuous) set to 4.20 V and soldered straight onto the battery pads.

<div align="center">
<img src="photos/mini360-pinout.jpg" alt="Mini360 module pinout: IN+/IN-, OUT+/OUT-, MP2307 IC, output voltage potentiometer" width="560">
<br><sub>Mini360 pinout — <code>IN+</code> from the 5 V supply, <code>OUT+</code> to the phone's battery <code>+</code> pad; the blue trimmer sets the output.</sub>
</div>

| Module pad | Goes to |
|---|---|
| `IN +` | USB-C 5 V |
| `IN −` | USB-C GND |
| `OUT +` | phone battery `+` pad |
| `OUT −` | phone battery `−` pad |

**Setting the output:** power the module from 5 V on the bench, measure `OUT+`/`OUT−` with no load, and turn the blue trimmer until the meter reads **4.20 V** (clockwise raises the output). Do this *before* the module is soldered to the phone — the phone's PMIC trips its over-voltage protection a few tens of mV above 4.25 V and the frame dies on turn-on overshoot.

Notes from running this build:

- **Headroom is tight.** 5 V in → 4.2 V out is ~84 % duty, well inside what the MP2307 can do, but the module's datasheet asks for ≥ 2 V between input and output. It works here, but the 5 V supply has to actually hold 5 V under load: if it sags, the rail sags with it and the phone sees a falling battery voltage. Feeding the module 9 V instead buys real margin if your supply allows it.
- **1.8 A continuous is the honest rating**, and boot peaks on this phone reach ~1.5–2 A. This build runs without any bulk capacitor across the battery pads and has been stable; if yours browns out or reboots on power-up, 220–470 µF low-ESR across the battery pads is the first thing to add.
- A rail rise alone does **not** boot the SoC: the power key still has to be pulsed. After a power cut the frame stays dark until someone presses it.
- A converter-only build has no thermal cutoff. Keep the module away from the panel and give it airflow; the phone cannot protect itself.

<div align="center">
<img src="photos/usb-c-socket.jpg" alt="2-pin USB-C panel socket with screw holes and pigtail" width="420">
<br><sub><b>The socket:</b> 2-pin charge-only USB-C panel mount — screw-hole flanges, 5.1 × 11.5 mm body, ~19 mm pigtail. Red → <code>IN+</code>, black → <code>IN−</code>.</sub>
</div>

Two things that follow from a 2-pin socket: there are **no data lines**, so nothing charges or talks over it beyond 5 V, and there are no CC pulldowns of its own — a plain 5 V supply or an A-to-C cable always works, while a USB-C PD charger may refuse to output anything at all. If the frame is dead but the converter measures fine on the bench, check that first.

<sub>Images: [Makers Electronics](https://makerselectronics.com/) pinout and the AliExpress listing photo — reproduced here because both hosts block hotlinking.</sub>

## Repo layout

```
thl8-photo-frame/
├── apk/        immich-frame-1.27.apk, adb-toggle-1.2.apk
├── cad/        Siemens NX parts + assembly
├── photos/     build photos + Mini360 and USB-C socket product shots
├── stl/        1..4.stl + sliced Assembly.3mf
├── LICENSE     MIT
└── README.md
```

## License

MIT — see [LICENSE](LICENSE). The CAD was modelled from scratch for this phone; the Immich and ADB-toggle apps are MIT too.
