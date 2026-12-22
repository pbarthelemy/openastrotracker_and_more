---
title: "The setup wizard (desktop app)"
weight: 2
date: 2026-12-11
cardTag: "Desktop app"
cardTitle: "Setup wizard"
description: "Each wizard step, with screenshots"
thumbnail: "img/wizard/05_rough_north.png"
---

The setup wizard walks you through setting up your OpenAstroTracker one step at
a time. It starts with your location and ends with a mount that knows where
it points, ready for your first GOTO.

This guide takes you through each step. For each one, it says:

- **Why**: what the step is for;
- **What you do**: the buttons to press and what to do at the mount;
- **What happens**: what the app does and what you see when the step is done;
- **If something is wrong**: the usual problems and what to do about them.

This page follows the wizard. To set the mount up from the main window
instead, using the app's features yourself, see
[Setting up your OpenAstroTracker with the desktop app](../setup-mount-desktop/);
it also covers the rest of the night.

> **About these screenshots.** They were taken with the app's simulated mount
> ("Mock") and simulated camera, so the positions and numbers in them are
> examples. Some steps are marked *Not yet tested on a real mount* in the
> app. On those steps, keep a hand near **STOP**.

## Contents

- [Before you start](#before-you-start)
- [Opening the wizard](#opening-the-wizard)
- [The wizard window](#the-wizard-window)
- [Step 1: Your location](#step-1-your-location)
- [Step 2: Camera](#step-2-camera)
- [Step 3: Level side to side](#step-3-level-side-to-side)
- [Step 4: Point the mount north](#step-4-point-the-mount-north)
- [Step 5: Connect](#step-5-connect)
- [Step 6: Check the motor directions (optional)](#step-6-check-the-motor-directions-optional)
- [Step 7: Time & location](#step-7-time--location)
- [Step 8: Set Home](#step-8-set-home)
- [Step 9: Check the steps per degree (optional)](#step-9-check-the-steps-per-degree-optional)
- [Step 10: DEC limits (optional)](#step-10-dec-limits-optional)
- [Step 11: Polar align, 3-point run (optional, camera)](#step-11-polar-align-3-point-run-optional-camera)
- [Step 12: Refine the calibration (optional, camera)](#step-12-refine-the-calibration-optional-camera)
- [Step 13: Check the tracking (optional, camera)](#step-13-check-the-tracking-optional-camera)
- [Step 14: Summary](#step-14-summary)
- [Leaving and coming back](#leaving-and-coming-back)
- [If the connection is lost](#if-the-connection-is-lost)

## Before you start

Have these ready:

- the mount on its tripod, outside, with a clear view of the pole;
- a compass, or a compass app on your phone, and a phone inclinometer app
  (optional);
- the mount's power supply and its USB cable to the computer;
- for steps 11 to 13 only: the guide camera (OAG) or a DSLR on the mount, the
  plate-solving index files (a 624 MB download, best done at home), and a
  clear sky.

Step 1 asks for your location. To have it ready, you can also save it
beforehand: on the dashboard, press **Edit** in the **Location** panel.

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

![The wizard window at step 1](img/wizard/02_location.png)

The window has the same parts on every step:

| Part | Where | What it does |
|---|---|---|
| **■ STOP** | top right | Stops every motion of the mount at once. **Space** presses it too. |
| The steps | middle | All 14 steps, in order. The open step (▶) shows its instructions and controls. A done step (✓) folds into one line that says what was done. A skipped step shows a ↷. Steps marked *optional* can be skipped; steps marked *no camera* are skipped because you said you have no camera (step 2). |
| **edit** | right of a done step | Opens that step again. |
| **Skip this step** | next to an optional step's title | Moves on without doing it. |
| **◀ Back** | bottom of the open step | Goes back one step. |
| Status line | bottom left | The connection, whether the mount is moving, tracking, whether Home is set, and the mount's RA and Dec. |
| **Exit to app** | bottom right | Closes the wizard and keeps your place. |
| **Details ▾** | bottom right | Shows the step counts and the last lines of the app log. |

On the steps that move the mount, the **arrow keys** move it too, like the
arrows on screen. The mount moves only while you hold the key or button.

---

## Step 1: Your location

**Why:** the app works out the compass heading, the tilt and where the stars
are from your location. It gives it to the board later, at step 7.

![Step 1: Your location, with the latitude, longitude and altitude](img/wizard/02_location.png)

**What you do:**

1. Check that the latitude, longitude and altitude are where the mount
   stands tonight. If not, change them. The first time, enter them.
2. Press **Use this location ▶**.

**What happens:** the location is saved in the app (not yet on the board),
step 1 shows it on its line, and step 2 opens. The altitude stays in the app:
the board has no use for it.

**If something is wrong:**

- *"Enter both the latitude and the longitude first":* one of them is empty.

## Step 2: Camera

**Why:** polar alignment, refining the calibration and the tracking check
(steps 11 to 13) take pictures, with the guide camera (OAG) or a DSLR.
Without a camera there is no point in showing them.

![Step 2: Camera, with No camera and Yes, a camera](img/wizard/03_camera.png)

**What you do:** press **Yes, a camera ▶** if you will use the guide camera
or a DSLR with the wizard this time, or **No camera ▶**.

**What happens:** step 3 opens. With **No camera**, steps 11 to 13 keep only
their heading, marked *no camera*, and the wizard passes over them; the
summary says that polar alignment was not done.

![With No camera: steps 11 to 13 marked no camera](img/wizard/03b_no_camera.png)

The wizard asks again each time it starts, and when you start the app again.
To change the answer, press **edit** on step 2.

## Step 3: Level side to side

**Why:** a mount that leans to one side makes polar alignment harder.

![Step 3: Level side to side](img/wizard/04_level.png)

**What you do:**

1. Level the mount from side to side only, with the two front screws, until
   the front extrusion is level.
2. These two screws only level the mount. Polar alignment later turns the
   **rear** screw (altitude) and slides the two front feet (azimuth), so it's
   the rear screw that needs travel left both ways.
3. Don't level front to back: that tilt is set by the rear screw, at step 4
   and during polar alignment.
4. Press **I've done this ▶**.

**What happens:** step 3 gets a ✓ and step 4 opens.

## Step 4: Point the mount north

**Why:** a rough alignment by compass, so that polar alignment later on only
needs small corrections.

![Step 4: Point the mount north](img/wizard/05_rough_north.png)

**What you do:**

1. Put the mount down with its single rear foot toward the **south** and its
   two front feet toward the **north**.
2. Turn it until it points at the heading the card shows. The card gives two
   values: one for a needle compass (magnetic north) and one for a compass app
   set to true north. The magnetic declination for your location is already
   included. Hold the compass away from the mount, the tripod and any metal.
3. Set the tilt to about your latitude (shown on the card) with the rear M14
   screw. A phone inclinometer app is precise enough.
4. If turning the mount moved the tripod, check the level again (step 3).
5. Press **I've done this ▶**.

**What happens:** step 4 gets a ✓ and step 5 opens.

**If something is wrong:**

- *The card shows no heading:* no location is saved. Press **edit** on
  step 1 and enter it.
- *In the southern hemisphere* the step reads "Point the mount south", with
  the feet the other way round.

## Step 5: Connect

**Why:** the following steps all need the app to talk to the mount.

![Step 5: Connect, with the list of available connections](img/wizard/06_connect.png)

**What you do:**

1. Turn on the mount's power, then plug in the USB cable.
2. In **Available Connections**, pick the mount's port (for example
   `Serial: COM3` on Windows, `/dev/ttyUSB0` or `/dev/ttyACM0` on Linux,
   `/dev/cu.usbserial-…` on macOS). If
   it isn't listed, press **Rescan**. **Mock (no hardware)** is the simulated
   mount, for practice.
3. Press **Connect**.

**What happens:** connecting restarts the mount's board, so it takes a few
seconds before it answers. Then the status line reads **Connected**, step 5
gets a ✓ with the port and the firmware version (for example
`Serial: COM3 · OpenAstroTracker V1.13.9`), and step 6 opens.

**If something is wrong:**

- *The port isn't listed:* check the cable and the mount's power, then press
  **Rescan**. On Linux, your user needs to be in the `dialout` group.
- *The connection fails:* another program (OATControl, a planetarium program,
  an INDI server) may have the port open. Close it and try again.

## Step 6: Check the motor directions (optional)

**Why:** depending on its wiring and on the firmware's configuration, a motor
can turn the wrong way. Every GOTO would then go the wrong way. Check both axes
once, and again after changing the wiring or the firmware.

![Step 6: both answers given, Both correct button](img/wizard/07b_motor_directions_answered.png)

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
**Yes** answers, step 6 reads "RA and DEC turn the right way" and step 7 opens.

**If something is wrong:**

- *An answer is No:* the card shows the fix. Either change `DEC_INVERT_DIR` or
  `RA_INVERT_DIR` in the firmware's configuration and upload the firmware
  again, or reverse the motor's wiring. Then do this step again (**edit**).
- *Nothing moves:* check the motor power supply and the stepper drivers.

## Step 7: Time & location

**Why:** the board has no clock that survives a reconnection: it restarts
with a default date and time every time the app connects. It needs the time
and your location to know where the stars are.

![Step 7: Time & location, comparing the board and the computer](img/wizard/08_site_time.png)

**What you do:**

1. Under **Your location**, the location from step 1. If you change it here,
   press **Save location**. With no location saved, the app asks for yours
   first.
2. Under **Board and computer**, the app lists each value on which the board
   and this computer disagree: **Local time**, **Site location**, **Polaris HA**.
   For each one, keep **Keep this computer's value** (the usual choice).
3. Check this computer's clock and time zone: the time comes from it.
4. Press **Apply to the board**.

**What happens:** the app sends the time, the location and the Polaris hour
angle to the board, then checks them again. Step 7 reads "applied this
computer's values", or says which of the board's values you kept, and step 8
opens. If the board already agreed, you get a
**Continue** button instead.

**If something is wrong:**

- *The local time differs by thousands of days:* this is normal at every
  connection (the board's default date is in 2000).
- *The computer's clock is wrong:* fix it in the operating system first, then
  press **Check again**.

## Step 8: Set Home

**Why:** Home tells the board where its axes really are. Every GOTO is counted
from it. It is needed after **every** connection.

Home is a position of the mount's mechanics, not of the sky:

- **RA:** the home mark in the middle of the RA ring lines up with the
  indicator on the RA motor mount;
- **DEC:** the two sprockets of the DEC wheel line up with the RA ring, so the
  DEC assembly sits at 90° to it.

![Step 8: Set Home, with the jog pad, the Set Home button and the rate](img/wizard/09_set_home.png)

**What you do:**

1. Pick a **Rate**: 4 or 5 to get close, 1 or 2 for the last few millimetres.
2. Hold the arrows (or the arrow keys) until both marks line up. The mount
   moves only while you hold. **Stop** in the middle of the pad, or **Space**,
   stops it.
3. Hold **Set Home** for **3 seconds**. A single click does nothing, so that
   you can't set Home by accident.

**What happens:** the status line reads **Home set**, step 8 reads "set at"
and the time, and step 9 opens.

**If something is wrong:**

- *You released Set Home too early:* hold it again for the full 3 seconds.
- *You set Home at the wrong place:* line the marks up again and hold **Set
  Home** again. The last one counts.

## Step 9: Check the steps per degree (optional)

**Why:** checks the board's steps per degree with the marks on the mount.
You only need this once, or when GOTOs keep falling short or going too far.
A check writes nothing to the board.

![Step 9: after Check, the question: both on their marks, or one off](img/wizard/10_calibrate_check.png)

**What you do:**

1. Press **Check**. The mount goes to Home, then turns, one axis after the
   other, by the steps per degree the board has now:
   - **RA** 15° on the **Move −** side, to the **+1 h** mark on the RA ring;
   - **DEC** 45° on the **Move +** side, up toward the zenith, to the next
     strut.
2. Look at the marks: is the +1 h mark on the RA indicator, and the DEC
   wheel on the next strut?
3. If both are, press **Both on their marks ▶**: step 9 reads "checked: on
   the marks" and step 10 opens.
4. If one is off, press **One is off: measure it**, and measure it as below.
   (**Measure instead** skips the check.)

![Step 9: an RA measurement, with Apply, Skip this axis and Return to Home](img/wizard/10b_calibrate_measured.png)

**To measure**, for **RA** first (from Home to the **+1 h** mark, 15°, with
**Move −**), then for **DEC** (from Home to the next strut, 45° up toward the
zenith, with **Move +**):

1. Press **Return to Home**: the axis moves back by the steps it counted.
2. With the axis at Home, press **Start here**.
3. Choose **Speed: Fast** and hold **Move +** (or **Move −**) to get close to
   the mark. Switch to **Slow** to stop exactly on it.
4. Read **Measured**: the steps per degree measured, how far it is from the
   board's current value (in %), and that current value.
5. Press **Apply** to write the measured value to the board, or **Skip this
   axis** to keep the current one (the axis that was on its mark).

**What happens:** **Apply** asks for confirmation first, because the value is
written to the board's memory and kept after power-off. When both axes are
applied or skipped, step 9 shows the outcome (for example "RA applied, DEC
skipped") and step 10 opens.

**If something is wrong:**

- *"DEC's upper limit … stops it before the strut: only RA is checked":* the
  board's upper DEC limit is less than 45° from Home. Set it further out in
  step 10, then come back to check DEC (**edit**).
- *DEC says "Not measured: DEC stopped at its lower limit":* you went the
  wrong way, past the pole. Return to Home and use **Move +**. At the
  *upper* limit, the limit is set before the strut: skip DEC, set the limit
  in step 10, then come back.
- *An amber note says "More than 1% off":* the difference comes from a
  configuration problem (pulley teeth, microstepping, stepper driver) rather
  than something to calibrate. Don't apply it: check the firmware
  configuration instead. (The screenshot shows this note, because the
  simulated mount was not moved to a real mark.)

## Step 10: DEC limits (optional)

**Why:** the DEC limits stop the mount from turning so far that the camera
hits it. They are kept on the board: once they are right, you only need to
check them, with the camera mounted the way you will use it.

![Step 10: DEC limits, with the DEC-only pad and the limit buttons](img/wizard/11_dec_limits.png)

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
default** undo a limit. Step 10 then shows the limits (for example
"−27.1° / 88.6°").

## Step 11: Polar align, 3-point run (optional, camera)

**Why:** lines the mount's RA axis up with the pole. Better polar alignment
means less drift in long exposures. You need the guide camera (OAG) or a DSLR,
the index files and a clear sky. Without them, press **Skip this step**. With
**No camera** at step 2, the wizard passes over this step.

![Step 11: the camera connected, with its preview](img/wizard/12b_polar_camera.png)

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
6. The mount stays at point 3 and the **Live adjustment** panel appears
   under the result. Make the corrections while watching it: the rear M14 nut
   (A) for the altitude, and the two front feet (B and C), slid sideways, for
   the azimuth. The altitude, azimuth and total error
   follow every few seconds, each with what to turn and which way. Don't
   move RA or DEC meanwhile.
7. Keep going until the total says **✓ within the target**: the app beeps
   once when you get there. One reading can be off, so wait for 2 or 3 in a
   row within the target before you stop. The target is 0.1° unless you give your imaging
   setup in **App settings → Polar alignment** (focal length, pixel size,
   longest unguided exposure): then it is the error whose drift stays under
   one pixel over that exposure.
8. Press **Check with a run** to confirm with a new 3-point run. It runs
   back from where the mount is, turning RA the other way, so there is no
   trip to the start and the cables don't wind further. Or press **Done
   adjusting**.
9. Press **Aligned ▶**.

![Step 11 after a run: the result, and the live adjustment under it](img/wizard/12c_polar_live.png)

**What happens:** the mount takes a picture, turns in RA, takes another, and
turns again for the third. The track under the preview follows the run, from
**Pole** to **Point 1**, **Point 2** and **Point 3**. Each picture is
plate-solved. From the three solves, the app works out where the RA axis
really points, and shows how far to turn the nut and slide the feet, and which way. **Abort**
stops the run. **■ STOP** stops it and every motion, and ends the live
adjustment.

**Reading the live numbers:** each is worked out from how the picture moved
since point 3, so it stays right only while the mount itself doesn't move.
*"updated 12 s ago"* says how old the reading is. *"Last frame: no
solution"* means the latest picture couldn't be solved (the stars smeared
while you turned a nut, for example); the numbers shown are the last good
ones. Small errors add up over many corrections, which is why the check
run is worth it at the end.

**If something is wrong:**

- *"no astrometric solution found for this frame":* the picture couldn't be
  solved. Check that the preview shows stars (no clouds, lens cap off, focus),
  try a longer **Exposure**, and run again.
- *The Start button stays greyed out:* the line under the title says what is
  missing (camera, index files, Home).
- *"The mount is still where the last 3-point run ended":* you pressed
  **Start 3-point run** with the mount still at point 3. **Run back from
  here** (the default) runs from there, turning RA back over the same 60°,
  and the track shows the mount going back from **Point 3** to **Point 1**;
  **Start here** runs the same way as before, turning RA another 60°; **Go
  back to the start position and start** goes back to where the first run
  started, then runs; **Cancel** does nothing.
- *"Go back to the first run's start?":* you pressed **Start 3-point run**
  with the mount somewhere else, for example where the tracking check left
  it. **Go back there and start** (the default) moves RA, then DEC, back to
  where the first run started, so the new run turns through the same part
  of RA; **Start here** starts a new run where the mount is. If a run from
  there would end more than 75° from Home in RA (you can change that limit
  in App settings), the question says so: going that far can load the RA
  belt. Without an earlier run, that warning comes alone (**Start anyway** or **Cancel**).
- *One of the three points never solves* (a tree, a cloud, too few stars
  there): press **Start position +5° RA**. The mount moves 5° along RA from
  the start, the way the run turns, and the next run starts there. Press it
  again for 5° more.

## Step 12: Refine the calibration (optional, camera)

**Why:** measures the steps per degree on the sky, much more precisely than
the marks of step 9. The board sets its tracking speed from the RA value, so
0.1 % off makes the stars drift about 50″ an hour. Needs the camera and a
clear sky.

![Step 12: Refine the calibration, with the camera preview and the Calibrate RA / DEC buttons](img/wizard/13_refine_calibration.png)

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
done or skipped, step 13 opens.

**If something is wrong:**

- *A change above 1 % from the board's value:* it comes from a configuration
  problem (pulley teeth, microstepping, stepper driver), not something to
  calibrate. Don't apply it.

## Step 13: Check the tracking (optional, camera)

**Why:** measures how well the mount is polar aligned, and how accurately the
RA axis tracks, from how the stars drift. It also syncs the mount on its first
picture, so that your first GOTO lands where it should. Needs the guide
camera or a DSLR. Northern hemisphere only, for now.

![Step 13: Check the tracking, with the position, duration and drift chart](img/wizard/14_tracking_test.png)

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
seconds (a DSLR, as often as its pictures allow). The drift appears in the chart as the run goes. At the end, the
result says how far the RA axis is from the pole, how accurately RA tracks,
and how far the GOTO from Home landed. Nothing is written to the board.

To measure the altitude error too, without a 3-point run, choose **Low in the
east** after the first run and run again. The result suggests it if you
skipped step 11.

**If something is wrong:**

- *In the southern hemisphere:* skip this step, and sync on a star from the
  dashboard (**Calibrate**) before your first GOTO.

## Step 14: Summary

**Why:** a review of what was done, and of what the board keeps.

![Step 14: Summary, with each step's outcome, what was sent to the board, and Return to Home](img/wizard/15_summary.png)

**What you see:**

- each step, with ✓ for done or ↷ for skipped, and its outcome;
- if polar alignment (step 11) wasn't done, a line that says so: the mount is
  then only as well aligned as the compass and the tilt made it;
- **Sent to the board:** every value the wizard sent (location, Polaris HA,
  time, and any steps per degree or DEC limits you applied);
- what lasts: the board keeps the location, the steps per degree and the DEC
  limits in its memory. **Set Home, the time and tracking last only until you
  disconnect**: reconnecting restarts the board.

**What you do:** to bring the mount back to Home, press **Return to Home**
(RA first, then DEC, back by the steps counted since Set Home; tracking stays
off). Then press **Finish ▶**.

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

![The Details panel open under the steps](img/wizard/16_details_open.png)

## If the connection is lost

If the USB cable comes loose or the mount loses power, the app shows a
**Connection lost** message over the wizard, and the wizard goes back to
**Connect**. The step you were on gets an amber note.

1. Fix the cable or the power.
2. Press **Connect** in step 5 again.

The wizard then returns to the step you were on. Reconnecting restarts the
board, so check that **Time & location** and **Set Home** still show a ✓;
if not, do them again before you go on.
