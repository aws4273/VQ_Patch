# VQ_Patch — How It Works

A plain-language guide to what each part of VQ_Patch does. For how to apply and tune it,
see the [README](README.md). **Off-road and competition use only.**

---

## The big picture

The stock ECU runs a fixed to-do list about **98 times a second** (once every ~10 ms —
each pass is a "tick"). On every tick it reads the sensors, decides how much torque the
engine should make, turns that into a throttle opening, and sends status messages to the
gauge cluster.

VQ_Patch does **not** replace any of that. It adds a handful of small **detours** to the
list. At each detour the ECU steps into the patch's code for a moment, then hands control
straight back. If the patch has nothing to say on a given tick, the ECU behaves exactly as
stock. The patch's programs never drive the throttle, injectors, or lamp directly — they
only leave **requests on a shared notepad** (a small unused region of ECU memory), and the
detours read that notepad and nudge the stock torque, fuel, spark, or lamp values. Everything
downstream (the torque-to-throttle maths, the throttle motor control, the safety monitors)
stays 100% stock.

VQ_Patch hosts **four independent programs**:

| Program | In one line |
|---|---|
| **High idle** | Cruise buttons raise and hold the idle speed while parked. |
| **Coolant warning + rev limiter** | Blinks the check-engine lamp when hot; limits revs if it gets too hot. |
| **Rev-match** | Blips or eases the engine to the right speed for the next gear during a shift. |
| **Cruise shift-resume** | Brings cruise control back by itself after a clutch gear change. |

All four ship **switched on**, and each has its own on/off switch at the top of its category
in the definition. A program runs only if its switch reads exactly 1. (Rev-match is switched on
too, but it also ships **disarmed** — see [Rev-match](#rev-match) below — so it stays idle until
you arm it.)

---

## The speed holder (shared by High idle and Rev-match)

Two programs need to hold the engine at a target rpm. They share one controller — think of
it as cruise control for engine speed instead of road speed. Each tick it:

1. Measures the error (target rpm − actual rpm).
2. Starts from a rough feed-forward torque.
3. Adds torque in proportion to the error (**P**), nudges further if the error lingers (**I**,
   with a ceiling so it can't wind up), and pushes against how fast the revs are moving (**D**).
4. Clamps the total between that program's minimum and maximum torque (the maximum is a hard
   safety bound on how far it can ever open the throttle).
5. Leaves the result on the notepad as a torque request.

---

## High idle

**What you do:** parked, engine running, feet off the pedals, press **RES** — idle rises to
1000 rpm. Each further **RES** adds 100 rpm; each **SET** takes 100 rpm off (up to a settable
maximum, shipped at **1700 rpm**). **CANCEL**, the brake, or the clutch bring it gently back
to normal idle; touching the gas or rolling away switch it off at once.

**How it behaves:**

- It turns on only on a *fresh* RES press with nothing blocking it (not just holding RES).
- A "stop now" reason (gas pedal, road speed ≥ 5 km/h, engine stalled/cranking) hands control
  back to the stock idle instantly. A "stop softly" reason (brake, clutch, CANCEL) starts a
  gentle **soft exit** that slides the target back down to the stock idle without a dip.
- While holding, it keeps the fuel on (so the coast fuel-cut never triggers on a parked engine)
  and uses the normal spark maps plus a small spark trim to steer the last few rpm quickly.
- While High idle is holding, it also feeds its own target to the ECU's idle-speed self-check,
  so it won't set false P0506/P0507 idle codes — but a target it genuinely can't hold is still
  reported.

**Main settings:** enable, maximum rpm, and (under *Nerd Settings*) the speed-holder gains,
the small torque/spark reserve, and the soft-exit ramp rate.

---

## Coolant warning + rev limiter

**What you see:** at **108 °C** the check-engine lamp starts blinking (half a second on, half
off) — a warning only, nothing is limited. If coolant reaches **112 °C**, the engine won't rev
past about **2200 rpm**, and that limit holds until coolant drops **below 110 °C**. The blink
stops as soon as coolant is below 108 °C.

**How it behaves:** the limiter works by **closing the throttle** (not by cutting fuel or
spark), scaling the allowed torque down as revs approach 2200 rpm. It applies at once when it
engages — if you're at 4000 rpm when it trips, the throttle closes until revs fall to ~2200,
and you can still drive off the trail. A built-in floor prevents the rev limit from ever being
set below 1500 rpm, so a bad setting can't strangle the engine at idle.

**Main settings:** enable, blink temperature, limiter on/off temperatures, and the rev limit.

---

## Rev-match

**What it's for:** during a gear change, bring the engine to the speed the next gear needs so
the clutch comes back up smoothly. Works in both high range and **4LO**.

**Arming it:** Rev-match does nothing until armed. **Hold CANCEL for ~2 seconds** — two lamp
flashes mean armed, one flash means disarmed. It remembers across key-off, but **every freshly
flashed image starts disarmed**, so arm it once after a reflash. (A battery disconnect also
disarms it.)

**How it decides what to do**, each tick:

1. It watches the neutral switch — you can't move the shifter out of gear without the clutch
   down, so the neutral switch tells it a shift is happening.
2. It learns your current gear by comparing engine speed to road speed against a six-row gear
   table (with a short deadband so a bump doesn't lose the gear).
3. When the shifter passes through neutral, it decides direction:
   - **Brake pressed during the shift → downshift** (above a minimum road speed).
   - **No brake, but a quick gas stab → downshift.**
   - **Otherwise → upshift.**
4. It then uses the speed holder to **blip up** (downshift) or **ease down** (upshift) toward
   the target rpm for the new gear, holding through the shift, and hands back to stock once the
   clutch is out. In 4LO it scales road speed by the transfer-case ratio so the same gear table
   and targets work with nothing extra to tune.

**Main settings:** enable, the CANCEL arm-hold time, the gear table, the gas-stab sensitivity
and timing windows, minimum/maximum road and engine speeds, the 4LO transfer-case ratio, and
(under *Nerd Settings*) the hold gains and downshift look-ahead.

---

## Cruise shift-resume

**What it's for:** on the stock vehicle, pressing the clutch drops cruise control (it keeps the
set speed, so RES brings it back). With this on, a normal gear change — up or down — no longer
needs that RES press: the patch presses it for you once the new gear is engaged.

**How it behaves:** it recognizes the start of a gear change (cruise dropped out with the
clutch circuit open, no brake, no button held), waits for the shifter to pass through neutral
and the clutch to come back out in gear, then puts **one short RES press** into the stock
cruise control's own button snapshot — just long enough to resume, never long enough to count
as "accelerate." The stock cruise does the rest with all its own checks (minimum speed, set
speed, MAIN). It gives up and leaves cruise off if you touch the brake, press any cruise
button, or the shift takes longer than the **longest-shift** setting (shipped 4 s).

**Main settings:** enable, longest shift.

---

## What it changes in the ECU

- The patch's code is added in **unused flash space**; a few stock pointer words are redirected
  to it (the "detours"). When a program is idle, the stock routines run on the stock numbers.
- A clean-image rule means an update never leaves bytes of an older version behind — anything a
  previous revision used that this one doesn't is blanked back to the stock `0xFF`.
- Every ECU checksum is recomputed when the image is built, and again by VQ_Flasher when it
  writes the image, and the build self-checks that **only** the intended bytes differ from the
  base.
- Because program code changes, a patched image must be written as a **full image**
  (`Write full` in VQ_Flasher), not a calibration-only write.

---

## Settings

All adjustable values live in the TunerPro definition (`Definitions/<CalID>_VQ_Patch.xdf`),
grouped by program, with a `Nerd Settings` subgroup for the finer parameters and a read-only
`Status` group that shows what the patch is doing. The checksum values shown in the definition
are fixed automatically by the flasher — don't edit them by hand.
