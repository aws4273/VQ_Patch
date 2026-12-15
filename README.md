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

> **New to this?** Three repos work together for the Nissan VQ40DE V6 ECU — use them in order:
> 1. **[VQ_Flasher](https://github.com/aws4273/VQ_Flasher)** — connect to the ECU and **back up your stock tune**. *Start here.*
> 2. **[VQ_Definitions](https://github.com/aws4273/VQ_Definitions)** — open that backup in TunerPro to view and edit the tune.
> 3. **VQ_Patch** (you are here) — add extra features to your image, then write it back with VQ_Flasher.
>
> You always work on **your own** backup, read from **your own** ECU, first. VQ_Flasher's README
> has a short [glossary](https://github.com/aws4273/VQ_Flasher#jargon-briefly) if the terms are new.

> **Support this work.** Developing and maintaining these tools isn't fast, free, or easy. If you
> find them useful, donations are appreciated — **[paypal.me/AL3C4273](https://www.paypal.me/AL3C4273)**.
> Donations support development only; they do **not** grant any commercial rights or license (see
> [LICENSE](LICENSE)).

## How you can help

I can build definitions for you from a **full `.bin` read**. The best way to help is to send one
from an ECU that doesn't have a definition yet. To get your ECU added:

1. In **[VQ_Flasher](https://github.com/aws4273/VQ_Flasher)**, run **ECU Info** on the **ECU**
   page, then do a **full 1 MB read** — it saves a backup `.bin` automatically.
2. Click **Save…** under the Output panel to save that session's log to a file.
3. **Zip both files** — the backup `.bin` and the saved log — and email them to
   **aws427301@gmail.com**.

Only send a read of **your own** vehicle, and don't post it publicly — a stock `.bin` contains
your **VIN**, which is why it goes by email rather than an Issue.

For questions or problems, open an [Issue](../../issues) and include your **Cal ID** — but please
don't attach `.bin` files there.

No warranty and no guaranteed response — this is a hobby project shared as is.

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
| **19BE2A** (VQ40DE, manual) | `Patches/19BE2A_v21.vqpatch` (v21, CAL layout 9) | `Definitions/19BE2A_VQ_Patch.xdf` (XDF 4.7) | High idle, Rev-match, Cruise shift-resume, Coolant warning + rev limiter |

More calibrations will be added here as they are built and proven.

## How to apply it

Use the patch and definition that match **your ECU's calibration**. You need your own ECU
backup and the companion tools (see [Related projects](#related-projects)).

1. **Back up your ECU** with VQ_Flasher (full 1 MB read) and keep the stock file safe.
2. **Apply the patch** on VQ_Flasher's **Patch** page: pick your backup as the base and the
   `.vqpatch` for your calibration (e.g. `Patches/19BE2A_v21.vqpatch`) as the patch. It
   writes a new file, `<name>_Patched.bin`, next to the base — your base is never changed.
3. **(Optional) Adjust settings** by opening the patched `.bin` in TunerPro with the matching
   definition (e.g. `Definitions/19BE2A_VQ_Patch.xdf`). In TunerPro: **File → Open Bin**, then
   **XDF → Load Definition File**. Change values, save. Use **this repo's `_VQ_Patch.xdf`**, *not*
   the stock definition from VQ_Definitions — they are different files for different jobs.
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
