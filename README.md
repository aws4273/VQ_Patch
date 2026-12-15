# VQ_Patch

Custom-feature patches for **Nissan VQ40DE engine ECUs (Renesas SH7058)**. VQ_Patch adds
new engine-control programs on top of the stock firmware; you apply the patch for your
ECU's calibration to your own image and adjust its settings in TunerPro.

This repository is organized **per calibration** — a TunerPro definition and one or more
patch files for each supported ECU. It holds the **patch files** and **definitions** only;
the build pipeline that produces them is not included.

> **Initial availability:** patches are currently provided for **manual-transmission
> vehicles only**. Support for additional calibrations and vehicles will be added over time.

> ⚠️ **Off-road and competition use only.** VQ_Patch changes engine, idle, throttle,
> spark/fuel, and rev-matching behavior. A bad write or an unsafe setting can damage the
> vehicle or make it unsafe, and may be illegal on public roads. Keep a verified backup
> and use entirely at your own risk — see [LICENSE](LICENSE).

## What it adds

Each patch hosts up to four independent programs. Each can be enabled or disabled, and all
are tunable from the matching definition.

| Program | What it does |
|---|---|
| **High idle** | A settable elevated idle target (for accessories, warm-up, winching, etc.), with anti-stall and an over-temperature idle limiter. |
| **Rev-match** | On a manual-transmission downshift, blips the throttle to match engine speed to the next gear; holds torque through upshifts. Works in 4LO. *(manual transmission)* |
| **Cruise shift-resume** | After a clutch shift cancels cruise control, automatically resumes the set speed. *(manual transmission)* |
| **Coolant warning + rev limiter** | An over-temperature warning and a configurable rev limiter. |

Settings live in **`Shared settings`** and a **`Nerd Settings`** group for the finer
parameters. Rev-match ships **disarmed** on every freshly written image — hold the
CANCEL input to arm or disarm it.

For a plain-language guide to how each program works, see
[VQ_Patch_explained.md](VQ_Patch_explained.md).

## Supported ECUs

| Calibration | Patch | Definition | Programs |
|---|---|---|---|
| **19BE2A** (VQ40DE, manual) | `Patches/19BE2A_v21.vqpatch` (v21, CAL layout 9) | `Definitions/19BE2A_VQ_Patch.xdf` (XDF 4.7) | All four |

More calibrations will be added here as they are built and proven.

## What's in this repo

```
VQ_Patch/
  Definitions/
    <CalID>_VQ_Patch.xdf       TunerPro definition (settings) for each supported ECU
  Patches/
    <CalID>_v<version>.vqpatch the patch for each supported ECU / version
  README.md
  LICENSE
```

ECU `.bin` images are **not** included (they are Nissan-derived firmware) and are kept out
by `.gitignore`.

## How to apply it

Use the patch and definition that match **your ECU's calibration**. You need your own ECU
backup and the companion tools (see [Related projects](#related-projects)).

1. **Back up your ECU** with VQ_Flasher (full 1 MB read) and keep the stock file safe.
2. **Apply the patch** on VQ_Flasher's **Patch** page: pick your backup as the base and the
   `.vqpatch` for your calibration (e.g. `Patches/19BE2A_v21.vqpatch`) as the patch. It
   writes a new file, `<name>_Patched.bin`, next to the base — your base is never changed.
3. **(Optional) Adjust settings** by opening the patched `.bin` in TunerPro with the matching
   definition (e.g. `Definitions/19BE2A_VQ_Patch.xdf`). Change values, save.
4. **Write it** to the ECU with VQ_Flasher. VQ_Patch changes program code, so it must be
   written with **Write full**, not a calibration-only write.

> The checksum values shown in the definition are fixed automatically by the flasher when
> it writes the image — do not edit them by hand.

## Compatibility

- A patch applies only to the **calibration it is built for** — use the files that match
  your ECU's Cal ID.
- Patches are initially for **manual-transmission vehicles**. Rev-match and cruise
  shift-resume are manual-transmission features; High idle and the coolant warning / rev
  limiter apply regardless.
- Must be written as a **full image** (`Write full` in VQ_Flasher).

## Related projects

Part of the VQ40DE tuning toolset:

- **VQ_Flasher** — reads, logs, backs up, and writes the ECU; applies these `.vqpatch`
  files. <https://github.com/aws4273/VQ_Flasher>
- **VQ_Definitions** — TunerPro XDF definitions and the calibration catalog for VQ40 ECUs.
  <https://github.com/aws4273/VQ_Definitions>

## License & legal

Released under a **custom non-commercial license** (MIT-based) — see [LICENSE](LICENSE).
You may use, modify and share it for **non-commercial** purposes; it may not be sold,
used commercially (including charging to flash/tune vehicles), or used as the basis for a
commercial tool. Provided **as is, with no warranty**, for **off-road and competition use
only**, and **not affiliated with Nissan or Renesas** — those names identify only the
compatible vehicles and hardware.
