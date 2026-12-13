---
title: "The setup wizard (desktop app)"
weight: 2
date: 2026-12-11
cardTag: "Desktop app"
cardTitle: "Setup wizard"
description: "Each wizard step, with screenshots"
thumbnail: "img/wizard/02_rough_north.png"
---

The setup wizard walks you through setting up your OpenAstroTracker one step at
a time. It starts with pointing the mount north and ends with a mount that
knows where it points, ready for your first GOTO.

This guide takes you through each step. For each one, it says:

- **Why**: what the step is for;
- **What you do**: the buttons to press and what to do at the mount;
- **What happens**: what the app does and what you see when the step is done;
- **If something is wrong**: the usual problems and what to do about them.

> **About these screenshots.** They were taken with the app's simulated mount
> ("Mock") and simulated camera, so the positions and numbers in them are
> examples. Some steps are marked *Not yet tested on a real mount* in the
> app. On those steps, keep a hand near **STOP**.

## Contents

- [Before you start](#before-you-start)
- [Opening the wizard](#opening-the-wizard)
- [The wizard window](#the-wizard-window)
- [Step 1: Point the mount north](#step-1-point-the-mount-north)
- [Step 2: Level side to side](#step-2-level-side-to-side)
- [Step 3: Connect](#step-3-connect)
- [Step 4: Check the motor directions (optional)](#step-4-check-the-motor-directions-optional)
- [Step 5: Time & location](#step-5-time--location)
- [Step 6: Set Home](#step-6-set-home)
- [Step 7: Calibrate the steppers (optional)](#step-7-calibrate-the-steppers-optional)
- [Step 8: DEC limits (optional)](#step-8-dec-limits-optional)
- [Step 9: Polar align, 3-point run (optional)](#step-9-polar-align-3-point-run-optional)
- [Step 10: Refine the calibration (optional)](#step-10-refine-the-calibration-optional)
- [Step 11: Check the tracking (optional)](#step-11-check-the-tracking-optional)
- [Step 12: Summary](#step-12-summary)
- [Leaving and coming back](#leaving-and-coming-back)
- [If the connection is lost](#if-the-connection-is-lost)

## Before you start

Have these ready:

- the mount on its tripod, outside, with a clear view of the pole;
- a compass, or a compass app on your phone, and a phone inclinometer app
  (optional);
- the mount's power supply and its USB cable to the computer;
- for steps 9 to 11 only: the guide camera (OAG) or a DSLR on the mount, the
  plate-solving index files (a 624 MB download, best done at home), and a
  clear sky.

Save your location before your first night: on the dashboard, press **Edit**
in the **Location** panel. Step 1 uses it to tell you which way to point the
mount and how far to tilt it.

## Opening the wizard

![The dashboard, with the Setup wizard button at the bottom left](img/wizard/00_dashboard.png)

**What you do:** press **Setup wizard** at the bottom of the dashboard.

At startup, the app also offers to open the wizard:

![The startup offer: Not now, Start setup](img/wizard/01_offer.png)

- **Start setup ▶** opens the wizard at step 1.
- **Resume where I left** (shown only if you left the wizard part way) opens it
  at the step you were on.
- **Not now** closes the offer. Tick **Don't show at startup** to stop the
  offer; the **Setup wizard** button still works.

**What happens:** the **Mount setup** window opens over the dashboard. The
dashboard can't be used while the wizard is open.

> The wizard needs a direct USB connection to the mount. If the app is
> connected through INDI, the wizard doesn't open, and the status bar says why.

## The wizard window

![The wizard window at step 1](img/wizard/02_rough_north.png)

The window has the same parts on every step:

| Part | Where | What it does |
|---|---|---|
| **■ STOP** | top right | Stops every motion of the mount at once. **Space** presses it too. |
| The steps | middle | All 12 steps, in order. The open step (▶) shows its instructions and controls. A done step (✓) folds into one line that says what was done. A skipped step shows a ◠. Steps marked *optional* can be skipped. |
| **edit** | right of a done step | Opens that step again. |
| **Skip this step** | next to an optional step's title | Moves on without doing it. On the camera steps it reads **Skip (no camera)**. |
| **◀ Back** | bottom of the open step | Goes back one step. |
| Status line | bottom left | The connection, whether the mount is moving, tracking, whether Home is set, and the mount's RA and Dec. |
| **Exit to app** | bottom right | Closes the wizard and keeps your place. |
| **Details ▾** | bottom right | Shows the step counts and the last lines of the app log. |

On the steps that move the mount, the **arrow keys** move it too, like the
arrows on screen. The mount moves only while you hold the key or button.

---

## Step 1: Point the mount north

**Why:** a rough alignment by compass, so that polar alignment later on only
needs small corrections.

![Step 1: Point the mount north](img/wizard/02_rough_north.png)

**What you do:**

1. Put the mount down with its single rear foot toward the **south** and its
   two front feet toward the **north**.
2. Turn it until it points at the heading the card shows. The card gives two
   values: one for a needle compass (magnetic north) and one for a compass app
   set to true north. The magnetic declination for your location is already
   included. Hold the compass away from the mount, the tripod and any metal.
3. Set the tilt to about your latitude (shown on the card) with the rear M14
   screw. A phone inclinometer app is precise enough.
4. Press **I've done this ▶**.

**What happens:** step 1 gets a ✓ and step 2 opens.

**If something is wrong:**

- *The card shows no heading:* no location is saved. Close the wizard
  (**Exit to app**), press **Edit** in the dashboard's **Location** panel, save
  your location, and open the wizard again.
- *In the southern hemisphere* the step reads "Point the mount south", with
  the feet the other way round.

## Step 2: Level side to side

**Why:** a mount that leans to one side makes polar alignment harder.

![Step 2: Level side to side](img/wizard/03_level.png)

**What you do:**

1. Level the mount from side to side only, with the two front screws, until
   the front extrusion is level.
2. Keep both screws near the **middle** of their travel, so that polar
   alignment can still move them either way.
3. Don't level front to back: that tilt is set by the rear screw (step 1).
4. If leveling moved the mount, check that it still points north.
5. Press **I've done this ▶**.

**What happens:** step 2 gets a ✓ and step 3 opens.

## Step 3: Connect

**Why:** the following steps all need the app to talk to the mount.

![Step 3: Connect, with the list of available connections](img/wizard/04_connect.png)

**What you do:**

1. Turn on the mount's power, then plug in the USB cable.
2. In **Available Connections**, pick the mount's port (for example
   `Serial: COM3` on Windows, `/dev/ttyUSB0` or `/dev/ttyACM0` on Linux). If
   it isn't listed, press **Rescan**. **Mock (no hardware)** is the simulated
   mount, for practice.
3. Press **Connect**.

**What happens:** connecting restarts the mount's board, so it takes a few
seconds before it answers. Then the status line reads **Connected**, step 3
gets a ✓ with the port and the firmware version (for example
`Serial: COM3 · OpenAstroTracker V1.13.9`), and step 4 opens.

**If something is wrong:**

- *The port isn't listed:* check the cable and the mount's power, then press
  **Rescan**. On Linux, your user needs to be in the `dialout` group.
- *The connection fails:* another program (OATControl, a planetarium program,
  an INDI server) may have the port open. Close it and try again.

## Step 4: Check the motor directions (optional)

**Why:** depending on its wiring and on the firmware's configuration, a motor
can turn the wrong way. Every GOTO would then go the wrong way. Check both axes
once, and again after changing the wiring or the firmware.

![Step 4: both answers given, Both correct button](img/wizard/05b_motor_directions_answered.png)

**What you do:**

1. Stand **behind** the mount, looking toward the pole.
2. Hold **▲** (or the Up arrow key) for a few seconds and watch the DEC axis.
   Under **DEC**, answer **Yes** if the front of the DEC profile (the camera
   lens) went **up**, or **No, it went down**.
3. Hold **▶** (or the Right arrow key) for a few seconds and watch the RA ring.
   Under **RA**, answer **Yes** if it turned **clockwise** seen from behind
   (counterclockwise in the southern hemisphere), or **No, the other way**.
4. Pick a faster or slower **Rate** if the movement is hard to see.
5. Press **Both correct ▶**.

**What happens:** the mount moves only while you hold an arrow. With two
**Yes** answers, step 4 reads "RA and DEC turn the right way" and step 5 opens.

**If something is wrong:**

- *An answer is No:* the card shows the fix. Either change `DEC_INVERT_DIR` or
  `RA_INVERT_DIR` in the firmware's configuration and upload the firmware
  again, or reverse the motor's wiring. Then do this step again (**edit**).
- *Nothing moves:* check the motor power supply and the stepper drivers.

## Step 5: Time & location

**Why:** the board has no clock that survives a reconnection: it restarts
with a default date and time every time the app connects. It needs the time
and your location to know where the stars are.

![Step 5: Time & location, comparing the board and the computer](img/wizard/06_site_time.png)

**What you do:**

1. Under **Your location**, check that the latitude, longitude and altitude
   are yours. If you change them, press **Save location**.
2. Under **Board and computer**, the app lists each value on which the board
   and this computer disagree: **Local time**, **Site location**, **Polaris HA**.
   For each one, keep **Keep this computer's value** (the usual choice).
3. Check this computer's clock and time zone: the time comes from it.
4. Press **Apply to the board**.

**What happens:** the app sends the time, the location and the Polaris hour
angle to the board, then checks them again. Step 5 reads "applied this
computer's values" and step 6 opens. If the board already agreed, you get a
**Continue** button instead.

**If something is wrong:**

- *The local time differs by thousands of days:* this is normal at every
  connection (the board's default date is in 2000).
- *The computer's clock is wrong:* fix it in the operating system first, then
  press **Check again**.

## Step 6: Set Home

**Why:** Home tells the board where its axes really are. Every GOTO is counted
from it. It is needed after **every** connection.

Home is a position of the mount's mechanics, not of the sky:

- **RA:** the home mark in the middle of the RA ring lines up with the
  indicator on the RA motor mount;
- **DEC:** the two sprockets of the DEC wheel line up with the RA ring, so the
  DEC assembly sits at 90° to it.

![Step 6: Set Home, with the jog pad, the Set Home button and the rate](img/wizard/07_set_home.png)

**What you do:**

1. Pick a **Rate**: 4 or 5 to get close, 1 or 2 for the last few millimetres.
2. Hold the arrows (or the arrow keys) until both marks line up. The mount
   moves only while you hold. **Stop** in the middle of the pad, or **Space**,
   stops it.
3. Hold **Set Home** for **3 seconds**. A single click does nothing, so that
   you can't set Home by accident.

**What happens:** the status line reads **Home set**, step 6 reads "set at"
and the time, and step 7 opens.

**If something is wrong:**

- *You released Set Home too early:* hold it again for the full 3 seconds.
- *You set Home at the wrong place:* line the marks up again and hold **Set
  Home** again. The last one counts.

## Step 7: Calibrate the steppers (optional)

**Why:** checks the steps per degree with the marks on the mount. You only
need this once, or when GOTOs keep falling short or going too far.

![Step 7: an RA measurement, with Apply, Skip this axis and Return to Home](img/wizard/08b_calibrate_measured.png)

**What you do**, for **RA** first (from Home to the **+1 h** mark on the RA
ring, 15°), then for **DEC** (from Home to the next strut, down, 45°):

1. With the axis at Home, press **Start here**.
2. Choose **Speed: Fast** and hold **Move +** (or **Move −**) to get close to
   the mark. Switch to **Slow** to stop exactly on it.
3. Read **Measured**: the steps per degree measured, how far it is from the
   board's current value (in %), and that current value.
4. Press **Apply** to write the measured value to the board, or **Skip this
   axis** to keep the current one.
5. Press **Return to Home**: the axis moves back by the steps it counted.

**What happens:** **Apply** asks for confirmation first, because the value is
written to the board's memory and kept after power-off. When both axes are
applied or skipped, step 7 shows the outcome (for example "RA applied, DEC
skipped") and step 8 opens.

**If something is wrong:**

- *An amber note says "More than 1% off":* the difference comes from a
  configuration problem (pulley teeth, microstepping, stepper driver) rather
  than something to calibrate. Don't apply it: check the firmware
  configuration instead. (The screenshot shows this note, because the
  simulated mount was not moved to a real mark.)

## Step 8: DEC limits (optional)

**Why:** the DEC limits stop the mount from turning so far that the camera
hits it. They are kept on the board: once they are right, you only need to
check them, with the camera mounted the way you will use it.

![Step 8: DEC limits, with the DEC-only pad and the limit buttons](img/wizard/09_dec_limits.png)

**What you do:**

1. Jog DEC slowly with **▲** / **▼** (rate 1 or 2) until the camera is close
   to touching anything, then back off a little.
2. Press **Set the upper limit here** or **Set the lower limit here**. Only
   the button for the side you are on is available.
3. Do the same the other way.
4. Press **Return to Home**, then **Limits are right ▶**.

**What happens:** **DEC from Home** shows how far DEC has moved, and **Limits
on the board** shows the current limits and which Dec range they leave
reachable. Setting a limit asks for confirmation first, because it is written
to the board's memory. **Reset upper to default** and **Reset lower to
default** undo a limit. Step 8 then shows the limits (for example
"−40.0° / 40.0°").

## Step 9: Polar align, 3-point run (optional)

**Why:** lines the mount's RA axis up with the pole. Better polar alignment
means less drift in long exposures. You need the guide camera (OAG) or a DSLR,
the index files and a clear sky. Without them, press **Skip (no camera)**.

![Step 9: the camera connected, with its preview](img/wizard/10b_polar_camera.png)

**What you do:**

1. If the card says the index files are missing, press **Download index files
   (624 MB)**. Better to do this at home, before the night.
2. Pick the **Camera** and press **Connect**. Set **Exposure** and **Gain**
   until the preview shows stars.
3. Press **Point DEC 30° away from the pole**. Near the pole, the three
   pictures would be too close together.
4. Check that this part of the sky is clear, and that the mount can turn 60°
   in RA without catching a cable.
5. Press **Start 3-point run**.
6. Make the corrections shown with the mount's azimuth and altitude knobs.
7. Run again until the error is small. With **Go back to the start position
   after the run** checked (the default), the mount goes back on its own at
   the end of each run. Otherwise press **Back to 3-point run start
   position** first.
8. Press **Aligned ▶**.

**What happens:** the mount takes a picture, turns in RA, takes another, and
turns again for the third. The track under the preview follows the run, from
**Pole** to **Point 1**, **Point 2** and **Point 3**. Each picture is
plate-solved. From the three solves, the app works out where the RA axis
really points, and shows how far, and which way, to turn each knob. **Abort**
stops the run. **■ STOP** stops it and every motion.

**If something is wrong:**

- *"no astrometric solution found for this frame":* the picture couldn't be
  solved. Check that the preview shows stars (no clouds, lens cap off, focus),
  try a longer **Exposure**, and run again.
- *The Start button stays greyed out:* the line under the title says what is
  missing (camera, index files, Home).
- *"The mount is still where the last 3-point run ended":* you pressed
  **Start 3-point run** with the mount still at point 3. Starting there would
  turn RA another 60°. **Go back to the start position and start** (the
  default) goes back first; **Start here** runs from where the mount is;
  **Cancel** does nothing.
- *One of the three points never solves* (a tree, a cloud, too few stars
  there): press **Start position +5° RA**. The mount moves 5° along RA from
  the start, the way the run turns, and the next run starts there. Press it
  again for 5° more.

## Step 10: Refine the calibration (optional)

**Why:** measures the steps per degree on the sky, much more precisely than
the marks of step 7. The board sets its tracking speed from the RA value, so
0.1 % off makes the stars drift about 50″ an hour. Needs the camera and a
clear sky.

![Step 10: Refine the calibration, with the camera preview and the Calibrate RA / DEC buttons](img/wizard/11_refine_calibration.png)

**What you do:**

1. Press **GOTO the calibration position**. It is low on the meridian: RA
   can't be measured above Dec 60°.
2. Check that the preview shows stars.
3. Press **Calibrate RA**. The app solves a picture, moves the axis by the
   **Jog steps** count, solves again, and divides. A larger count measures more
   precisely.
4. Read **Measured** under **Result**, then press **Apply**, or **Skip RA**.
5. Do the same with **Calibrate DEC**, then **Apply** or **Skip DEC**.

**What happens:** **Apply** asks for confirmation before it writes the value
to the board's memory. Tracking stays on during the run. When both axes are
done or skipped, step 11 opens.

**If something is wrong:**

- *A change above 1 % from the board's value:* it comes from a configuration
  problem (pulley teeth, microstepping, stepper driver), not something to
  calibrate. Don't apply it.

## Step 11: Check the tracking (optional)

**Why:** measures how well the mount is polar aligned, and how accurately the
RA axis tracks, from how the stars drift. It also syncs the mount on its first
picture, so that your first GOTO lands where it should. Needs the guide
camera. Northern hemisphere only, for now.

![Step 11: Check the tracking, with the position, duration and drift chart](img/wizard/12_tracking_test.png)

**What you do:**

1. Check that the sky toward the south is clear.
2. Under **Position**, keep **On the meridian** for the first run.
3. Press **GOTO test position**.
4. Pick a **Duration**. Each choice shows how precise the result will be:
   3 min (±1.4′) to 15 min (±0.1′).
5. Press **Run**. **Stop** ends it early.
6. Press **Done ▶**.

**What happens:** the mount points just east of the meridian, takes a picture,
and syncs on it. Then it tracks while the app solves a picture every 10
seconds. The drift appears in the chart as the run goes. At the end, the
result says how far the RA axis is from the pole, how accurately RA tracks,
and how far the GOTO from Home landed. Nothing is written to the board.

To measure the altitude error too, without a 3-point run, choose **Low in the
east** after the first run and run again. The result suggests it if you
skipped step 9.

**If something is wrong:**

- *In the southern hemisphere:* skip this step, and sync on a star from the
  dashboard (**Calibrate**) before your first GOTO.

## Step 12: Summary

**Why:** a review of what was done, and of what the board keeps.

![Step 12: Summary, with each step's outcome and what was sent to the board](img/wizard/13_summary.png)

**What you see:**

- each step, with ✓ for done or ◠ for skipped, and its outcome;
- **Sent to the board:** every value the wizard sent (location, Polaris HA,
  time, and any steps per degree or DEC limits you applied);
- what lasts: the board keeps the location, the steps per degree and the DEC
  limits in its memory. **Set Home, the time and tracking last only until you
  disconnect**: reconnecting restarts the board.

**What you do:** press **Finish ▶**.

**What happens:** the wizard closes, and the dashboard is ready. Next time,
the wizard starts again at step 1.

> **Do not disconnect** while you take pictures. Reconnecting restarts the
> board, and you would need to set Home again.

---

## Leaving and coming back

- **Exit to app** (or the window's close button, or **Escape**) closes the
  wizard and remembers the step you were on, even after you close the app.
  The next time you open it, it reopens at that step.
- If the mount was disconnected in between, the wizard goes back to
  **Connect** first, since reconnecting restarts the board.
- **Details ▾** shows the step counts and the app log, each line tagged with
  the wizard step it belongs to. It is useful if something goes wrong:

![The Details panel open under the steps](img/wizard/14_details_open.png)

## If the connection is lost

If the USB cable comes loose or the mount loses power, the app shows a
**Connection lost** message over the wizard, and the wizard goes back to
**Connect**. The step you were on gets an amber note.

1. Fix the cable or the power.
2. Press **Connect** in step 3 again.

The wizard then returns to the step you were on. Reconnecting restarts the
board, so check that **Time & location** and **Set Home** still show a ✓;
if not, do them again before you go on.
