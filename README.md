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
| DC-DC buck converter | **4.15–4.20 V**, ≥ 2 A continuous (3 A comfortable) |
| Electrolytic capacitor | 220–470 µF low-ESR, across the battery pads |
| USB-C socket | soldered to the converter input; printed `type-c-case` holds it |
| USB-C power supply | 5 V, ≥ 2 A — the phone's boot peaks reach ~1.5–2 A |

The original 2000 mAh cell is **removed**. The frame runs from the converter soldered straight onto the battery pads, so there is nothing inside that can swell or vent.

## Gallery

<table>
<tr>
<td width="33%"><img src="photos/back-stand.jpg" alt="Rear view with the printed stand leg"><br><sub><b>Rear side</b> — the printed stand leg props the frame up at a slight backward tilt.</sub></td>
<td width="33%"><img src="photos/back-hinge-plug.jpg" alt="Hinge and USB-C power plug detail"><br><sub><b>Hinge and power plug</b> — the phone hangs on a printed hinge; the USB-C lead enters through the printed plug holder.</sub></td>
<td width="33%"><img src="photos/inside-power.jpg" alt="Internals: converter wired to the battery pads"><br><sub><b>Inside</b> — converter wired to the battery pads (red/black), where the cell used to be.</sub></td>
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

100 % infill and 3 walls are deliberate: these are thin structural parts that carry a phone's weight on a hinge, and they sit near a warm power converter.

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

## Power notes

- Set the converter to **4.15–4.20 V** and never above ~4.25 V: the PMIC's over-voltage protection trips a few tens of mV higher and the phone dies on turn-on overshoot.
- A rail rise alone does **not** boot the SoC — the power key still has to be pulsed. After a power cut the frame stays dark until someone presses it.
- A converter-only build has no thermal cutoff. Keep the converter away from the panel and give it airflow; the phone cannot protect itself.

## Repo layout

```
thl8-photo-frame/
├── apk/        immich-frame-1.27.apk, adb-toggle-1.2.apk
├── cad/        Siemens NX parts + assembly
├── photos/     build photos (downscaled from 4624×3472 originals)
├── stl/        1..4.stl + sliced Assembly.3mf
├── LICENSE     MIT
└── README.md
```

## License

MIT — see [LICENSE](LICENSE). The CAD was modelled from scratch for this phone; the Immich and ADB-toggle apps are MIT too.
