# VQ_Patch — How It Works

A plain-language guide to what each part of VQ_Patch v26 does. For how to apply and tune it,
see the [README](README.md). **Off-road and competition use only.**

---

## The big picture

The stock ECU runs a fixed to-do list about **98 times a second** (once every ~10 ms —
each pass is a "tick"). On every tick it reads the sensors, decides how much torque the
engine should make, turns that into a throttle opening, works out fuel and spark, and sends
status messages to the gauge cluster.

VQ_Patch does **not** replace any of that. It adds a handful of small **detours** to the
list. At each detour the ECU steps into the patch's code for a moment, then hands control
back to the stock code. The patch's programs never drive the throttle, injectors, coils, or
lamp directly. They leave **requests on a shared notepad** (a small unused region of ECU
memory), and the detours read that notepad and adjust the stock numbers. If nothing is
requested, the stock numbers pass through untouched.

VQ_Patch hosts **four programs**, each with its own on/off switch:

| Program | In one line |
|---|---|
| **High idle** | Cruise buttons raise and hold the idle speed while parked. |
| **Coolant warning + rev limiter** | Blinks the check-engine lamp when hot; limits revs if it gets too hot. |
| **Rev-match** | Brings the engine to the right speed for the next gear during a shift. |
| **Cruise shift-resume** | Brings cruise control back by itself after a clutch gear change. |

All four ship **switched on**. Rev-match also has to be **armed** before it does anything.
There is also an [immobilizer switch](#immobilizer-nats-switch), which ships in its stock position.

---

## The detours

| Detour | What it does |
|---|---|
| **Planner** | Runs first on every tick and lets each program decide what it wants. |
| **Torque** | Replaces, raises, or caps the stock torque request before it becomes a throttle opening. |
| **Torque monitor** | Makes the same change to the ECU's second, safety-check copy of that request. |
| **Fuel** | Keeps the fuel on while a program needs the engine running with your foot off the gas. |
| **Cylinder cut** | Lets Rev-match switch off 0–6 cylinders to bring the revs down. |
| **Spark** | Lets a program use the normal spark maps with your foot off the gas, and blends the spark back to stock after a Rev-match. |
| **Spark trim** | Trims engine torque quickly with spark timing. |
| **Lamp** | Blinks the check-engine lamp. |
| **Cruise** | Runs Cruise shift-resume, and tells the stock idle check about High idle. |
| **Immobilizer** | Does nothing unless its switch is set to bypass. |

### Planner

On every tick the planner:

1. Checks whether the ECU has just started. If so, it clears the notepad, so every drive starts
   with all programs idle. Only the Rev-match armed state is kept.
2. Erases the previous tick's torque, spark, and lamp requests. A program must ask again on every
   tick, so a request never outlives the program that made it.
3. Reads the engine speed for all programs, and times how long CANCEL has been held.
4. Runs High idle, the coolant program, and Rev-match, if they are switched on.
5. Updates the lamp blink, then lets the stock ECU carry on with its tick.

### Torque and torque monitor

A program can ask for torque in three ways:

- **Replace** (High idle): the program's number is used instead of the stock one. Below the stock
  idle speed it can only add torque, so it can't pull the engine into a stall.
- **At least this much** (Rev-match): the engine gets the larger of the program's request and your
  gas pedal's. Your pedal always stays live.
- **No more than this** (rev limiter): applied last, so it limits the other programs and your pedal.

The stock ECU calculates its torque request twice and sets a fault if the two copies disagree.
The monitor detour applies the same change to the second copy, so they stay matched and the
stock safety check keeps working.

### Fuel

The stock ECU cuts fuel on a coast by looking only at the gas pedal. Without help, a blip with
your foot off the gas would get air but no fuel. While a program is asking for engine torque,
this detour answers the stock "should fuel be on?" test with "yes". When the program stops
asking, the stock fuel cut works normally again.

### Cylinder cut

The throttle can only do so much to bring revs down, so Rev-match can also switch off cylinders,
using the same stock balanced patterns traction control uses. The cylinders still firing keep
the engine smooth and ready to pull. If traction control wants more cylinders off, the larger
number is used. If your gas pedal asks for more torque than Rev-match needs to hold its target,
the patch stops cutting and the stock ECU decides.

### Spark and spark trim

With your foot off the gas, the stock ECU uses a weak, fixed spark schedule. While a program is
holding engine speed, the **spark** detour lets the stock spark calculation see the pedal as
pressed, so the normal spark maps are used. The rest of the ECU still sees the real pedal.

The throttle takes a few tenths of a second to change engine torque; spark is almost instant.
The **spark trim** uses that. The program opens the throttle slightly more than needed and holds
the extra torque back with later spark. If the revs sag, spark timing comes forward; if they run
high or rise too fast, it goes later. This works through the ECU's own torque-reduction function
and stays inside its limits.

### Lamp

After the stock ECU builds its messages to the gauge cluster, this detour sets the check-engine
lamp on or off in them while the patch is blinking it. Otherwise the message is left alone. A
**blinking** lamp from the patch is a coolant warning or a Rev-match confirmation; a **steady**
lamp is a stock fault code.

---

## The speed holder (shared by High idle and Rev-match)

Both programs need to hold the engine at a target rpm. They share one controller — think of
it as cruise control for engine speed instead of road speed. Each tick it:

1. Measures the error (target rpm − actual rpm).
2. Starts from an estimate of the torque needed.
3. Adds torque in proportion to the error (**P**), nudges further if the error lingers (**I**,
   with a ceiling so it can't wind up), and pushes against how fast the revs are moving (**D**).
4. Clamps the total between that program's minimum and maximum torque.
5. Leaves the result on the notepad as a torque request.

The throttle does the slow, steady work; the spark trim handles the quick corrections.

---

## High idle

**What you do:** parked, engine running, feet off the pedals, press **RES** — idle rises to
1000 rpm. Each further **RES** adds 100 rpm (up to 1700); each **SET** takes 100 rpm off (down
to 800). **CANCEL**, the brake, or the clutch bring it gently back to normal idle.

**How it behaves:**

1. It turns on only with a *fresh* RES press and nothing blocking it.
2. While on, it holds the target with the speed holder and spark trim, and keeps the fuel on.
3. Pressing the gas, reaching 5 km/h, or a stall hands control back to the stock idle at once.
4. CANCEL, the brake, or the clutch start a **soft exit**. The target slides down to the stock idle
   speed, then the patch fades out its remaining extra torque while the stock idle control takes over.
   This prevents a dip. A fresh RES press with your feet off the pedals turns it back on.
5. While it is on, the stock idle-speed check is given High idle's target, so it doesn't set false
   P0506/P0507 codes. If the engine truly can't hold the target, the code can still set.

---

## Coolant warning + rev limiter

**What you see:** at **108 °C** the check-engine lamp starts blinking (half a second on, half
off). This is a warning only. At **112 °C** the engine is also limited to about **2200 rpm**,
until coolant drops **below 110 °C**. The blink stops below 108 °C.

**How it behaves:** the limiter works by **closing the throttle**, not by cutting fuel or spark.
The torque it allows shrinks as the revs approach the limit and reaches zero at 2200 rpm. It
applies at once: if you're at 4000 rpm when it trips, the throttle closes until the revs fall to
about 2200. The limit can't be set below 1500 rpm.

---

## Rev-match

**What it's for:** during a gear change, bring the engine to the speed the next gear needs so
the clutch comes back up smoothly. Works in both high range and **4LO**.

**Arming it:** **hold CANCEL for 1 second** — two lamp flashes mean armed, one flash means
disarmed. It remembers across key-off. Flashing a different file or disconnecting the battery
disarms it.

### Deciding what to do

1. **Current gear.** With both pedals up and the shifter in gear, it compares engine speed to road
   speed against a six-gear table. It remembers the gear for about a second if the match is briefly
   lost.
2. **Shift detected.** Nothing happens until the shifter reaches neutral with a pedal down.
3. **Direction.**
   - **Brake pressed during the shift → downshift** (at 25 km/h or more).
   - **No brake, but a quick stab of gas within about 0.3 s of pressing the clutch → downshift.**
   - **Otherwise → upshift.** If the shifter reaches neutral inside that 0.3 s, it waits for the
     time to run out first, in case a stab is coming.
4. **Checks.** It sits the shift out if it isn't armed, the gear is unknown, road speed is outside
   20–160 km/h, the engine is below 1100 rpm, or the downshift would need more than 6000 rpm.
   Downshifts into 1st are off in high range and on in 4LO; each has its own switch.

The target is one gear up or down from the current gear, and it keeps following road speed for the
whole shift. In 4LO, road speed is multiplied by the transfer-case ratio so the same gear table
works, and the minimum road speeds are ignored.

### Upshift

1. The throttle is held where the new gear's speed will need it, and the fuel stays on.
2. Cylinders are cut to bring the revs down: more when far above the target, fewer when close.
3. Near the target the cut ends, and the speed holder and spark trim hold the revs there.

### Downshift

1. The throttle opens and the revs climb to the target along a planned ramp, with the fuel on and
   the normal spark maps in use.
2. Just before the target, the added torque is taken away and the spark trim catches the revs. If
   they overshoot, cylinders are cut.
3. The speed holder and spark trim hold the target. While the vehicle is slowing, the target is set
   slightly ahead of the falling road speed so the revs don't lag behind.

### Downshift while braking

The clutch and brake share a switch, so with the brake on the ECU can't see the clutch come up.
Rev-match handles this by feel:

1. It aims 75 rpm **below** the new gear's speed. Once the shifter is in gear, it stops the revs
   falling below that floor but doesn't pull them down to it.
2. As the clutch comes up, the wheels lift the revs off the floor. Rev-match sees that and lets the
   engine go.
3. If the revs drop back to the floor, it holds them again. If they stay well above the new gear's
   speed, it cuts cylinders until they come down.
4. Moving the shifter to neutral again starts the next downshift, so 4th → 3rd → 2nd works under one
   press of the brake.

### Your gas pedal

Pressing the gas never cancels Rev-match. The engine follows whichever asks for more torque. When
your pedal asks for more, the spark returns to normal and the cylinder cut stops.

### How it ends

- **Normally:** both pedals are up.
- **Different gear:** the revs settle at another gear's speed for about a quarter of a second.
- **Braking backstop:** it has held the revs in the new gear for about 1 second with the brake on.
- **Cancelled:** the shifter stays in neutral for 1 second, the shift takes longer than 2 seconds,
  road speed leaves its range, you brake down to very low revs, or you disarm it.

Every ending is the same: the throttle, fuel, and cylinders go back to stock at once. Only the spark
is blended back, so there is no sudden push as the clutch engages. If the stock coast fuel cut is
coming, the spark moves down toward the stock coast value. If the fuel is staying on, it rises
smoothly to the stock value.

---

## Cruise shift-resume

**What it's for:** on the stock vehicle, pressing the clutch drops cruise control but keeps the
set speed, so you have to press RES to bring it back. This program presses it for you after a gear
change, up or down.

**How it behaves:**

1. It notices cruise dropping out because of the clutch, with no brake and no cruise button pressed.
2. It waits for the shifter to pass through neutral, then for the clutch to be up with the shifter
   in gear.
3. It puts **one short RES press** (0.1 s at most) into the stock cruise control's button reading. That is
   long enough to resume, but too short to count as "accelerate".
4. The stock cruise resumes with all of its own checks.

It gives up and leaves cruise off if you touch the brake, press a cruise button, turn cruise off,
let the clutch up without changing gear, or take longer than 4 seconds.

---

## Immobilizer (NATS) switch

The stock ECU only lets the engine run after a security handshake with the body control module.

- **1 (shipped):** stock behavior.
- **0 (bypass):** the patch runs the handshake but skips the step that locks the engine, so it starts
  whatever the body control module answers. This is for bench use or a vehicle without a
  matching body control module. **With it at 0 the ECU no longer provides any theft protection.**

---

## Settings

The numbers above are the shipped values. They can be changed in the TunerPro definition, where
settings are grouped by program, with a `Nerd Settings` subgroup for the finer ones.
