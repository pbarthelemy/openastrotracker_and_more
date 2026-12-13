---
title: "The setup wizard (Android phone)"
weight: 4
date: 2026-12-12
cardTag: "Android phone"
cardTitle: "Setup wizard"
description: "Each wizard step, with screenshots"
thumbnail: "img/wizard-phone/02_rough_north.png"
---

The setup wizard walks you through setting up your OpenAstroTracker one step at
a time, on your phone. It starts with pointing the mount north and ends with a
mount that knows where it points and is tracking, ready for your first GOTO.

This guide takes you through each step. For each one, it says:

- **Why**: what the step is for;
- **What you do**: what to tap and what to do at the mount;
- **What happens**: what the app does and what you see when the step is done;
- **If something is wrong**: the usual problems and what to do about them.

There is a [tablet version](../setup-wizard-android-tablet/) of this guide, and a
[desktop version](../setup-wizard-desktop/). For the whole night, from carrying
the mount outside to the end of the session, see
[Setting up your OpenAstroTracker with the Android app](../setup-mount-android/).

> **About these screenshots.** They were taken on an emulated Pixel 8 Pro, with
> the app's simulated mount ("Simulator") and simulated camera ("Mock"), so the
> positions and numbers in them are examples. They use the **Dark** theme; the
> app starts in the **Night** theme, which shows the same screens in red only.
> The Android app has not run on a real mount yet, and some steps say *Not yet
> tried on a real mount*. Keep a finger near **STOP**.

## Contents

- [Before you start](#before-you-start)
- [Opening the wizard](#opening-the-wizard)
- [The wizard screen](#the-wizard-screen)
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
- [Step 11: Sync on a star, start tracking (optional)](#step-11-sync-on-a-star-start-tracking-optional)
- [Step 12: Summary](#step-12-summary)
- [Leaving and coming back](#leaving-and-coming-back)
- [If the connection is lost](#if-the-connection-is-lost)

## Before you start

Have these ready:

- the mount on its tripod, outside, with a clear view of the pole;
- the mount's power supply, and a USB-OTG cable (or adapter) from the phone to
  the mount's USB port;
- for steps 9 and 10 only: the guide camera (OAG) on the mount, the
  plate-solving index files (a 624 MB download, best done at home), a second
  OTG port or a powered hub if the camera and the mount share the phone, and a
  clear sky.

Save your location before your first night: on the **Sky** tab, tap **Edit
location**, then **Use phone location** (or type it), and **Save**. Step 1
uses it to tell you which way to point the mount and how far to tilt it.

## Opening the wizard

![The Control tab, with Setup at the top right](img/wizard-phone/00_main.png){width=270}

**What you do:** tap **Setup** at the top right of the screen.

When the app starts, it also offers to open the wizard:

![The startup offer: Not now, Start setup](img/wizard-phone/01_offer.png){width=270}

- **Start setup** opens the wizard at step 1.
- **Resume** (shown only if you left the wizard part way) opens it at the step
  you were on.
- **Not now** closes the offer. Tick **Don't show at startup** to stop the
  offer; **Setup** still works. **Board → App settings** has the same choice
  (**Offer the setup wizard at startup**), and an **Open the setup wizard**
  button.

**What happens:** the wizard covers the whole screen, one step at a time.

## The wizard screen

![The wizard at step 1](img/wizard-phone/02_rough_north.png){width=270}

Every step has the same parts:

| Part | Where | What it does |
|---|---|---|
| **✕ Close** | top left | Closes the wizard and keeps your place. Android's Back gesture does the same. |
| **Guide** | top | Opens the [mount setup guide](../setup-mount-android/) in the app's Help. |
| **Step n of 12 ▾** | top | Tap it for the list of steps (see below). |
| **STOP** | top right | Stops every motion of the mount at once. Shown on the steps that move the mount, while connected. |
| Progress bar | under the top row | How far along you are. |
| Status line | under the progress bar | The connection, whether the mount is moving, tracking, whether Home is set, and the mount's RA and Dec. It turns amber when DEC is at a limit: tap it to see why. |
| **‹ Back** | bottom left | Goes back one step. |
| **Skip** | bottom | Moves on without doing an optional step. On the camera steps it reads **Skip (no camera)**. |
| **Next ›** | bottom right | Goes to the next step. It is available once the step is done or skipped. |

Tap **Step n of 12 ▾** for the list of steps. A done step shows ✓ and what it
came to, a skipped one ↷, the open one ▶. Tap a step to go back to it. Steps
after the first unfinished one can't be opened yet.

![The list of steps, all done](img/wizard-phone/14_step_list.png){width=270}

On the steps that move the mount, the mount moves only while your finger is on
an arrow. Lifting it, sliding off the arrow, or leaving the app stops the axis.
Entering a step that moves the mount also sets a suitable speed (rate), and on
the steps that need it switches tracking off. Leaving the step puts the rate
back.

A step that needs something done first (connecting, Time & location, Set Home)
says so at the top, for example "This step needs Set Home first."

---

## Step 1: Point the mount north

**Why:** a rough alignment by compass, so that polar alignment later on only
needs small corrections.

![Step 1: the headings and the tilt for your location](img/wizard-phone/02_rough_north.png){width=270}

**What you do:**

1. Put the mount down with its single rear foot toward the **south** and its
   two front feet toward the **north**.
2. Turn it until it points at the heading the card shows. The card gives two
   values: one for a needle compass (magnetic north) and one for a compass app
   set to true north. The magnetic declination for your location is already
   included.
3. Set the tilt to about your latitude (shown on the card) with the rear M14
   screw.
4. Tick **I've done this**, then tap **Next ›**.

The phone can be the compass and the level. Scroll down for two more cards:

![The phone as a compass and as a level](img/wizard-phone/02b_phone_compass_level.png){width=270}

- **This phone as a compass:** hold the phone flat, its top edge along the
  mount, away from the mount, the tripod and other metal. The card says where
  the top edge points (true heading) and which way to turn, for example "Turn
  3° to the right". A phone compass can be off by several degrees: polar
  alignment corrects the rest.
- **This phone as a level:** lay the phone along the RA axis (the rear M14
  screw side), screen up. **Along** reads the tilt: aim for your latitude.

**What happens:** step 1 gets a ✓ and step 2 opens.

**If something is wrong:**

- *The card says no location is saved:* enter it at step 5 (**Edit**), or on
  the **Sky** tab, then come back with **‹ Back**.
- *The compass cards don't appear:* the phone has no compass or no
  accelerometer. Use a separate compass and an inclinometer app.
- *In the southern hemisphere* the step reads "Point the mount south", with
  the feet the other way round.

## Step 2: Level side to side

**Why:** a mount that leans to one side makes polar alignment harder.

![Step 2: Level side to side, with the phone as a level](img/wizard-phone/03_level.png){width=270}

**What you do:**

1. Level the mount from side to side only, with the two front screws, until
   the front extrusion is level. Lay the phone on the front extrusion, along
   it: **Along** should read 0°.
2. Keep both screws near the **middle** of their travel, so that polar
   alignment can still move them either way.
3. Don't level front to back: that tilt is set by the rear screw (step 1).
4. If leveling moved the mount, check that it still points north.
5. Tick **I've done this**, then tap **Next ›**.

**What happens:** step 2 gets a ✓ and step 3 opens.

## Step 3: Connect

**Why:** the following steps all need the app to talk to the mount.

![Step 3: OAT board over USB, or the simulator](img/wizard-phone/04_connect.png){width=270}

**What you do:**

1. Turn on the mount's power, then plug the phone into the mount with the OTG
   cable.
2. Tap **OAT board over USB**. The first time, Android asks whether the app
   may use the USB device: allow it. **Simulator (no hardware)** is the
   simulated mount, for practice.
3. When the step reads **Connected**, tap **Next ›**.

**What happens:** connecting restarts the mount's board, so it takes a few
seconds before it answers ("Connecting to…"). Then the step reads, for
example, "Connected: OpenAstroTracker V1.13.9", the status line reads
**● Connected**, and step 3 gets a ✓ with the connection and the firmware
version.

**If something is wrong:**

- *Nothing happens, or the connection fails:* check the OTG cable and the
  mount's power, and that you allowed Android's permission request. Unplug and
  plug the cable back in, then tap **OAT board over USB** again.

## Step 4: Check the motor directions (optional)

**Why:** depending on its wiring and on the firmware's configuration, a motor
can turn the wrong way. Every GOTO would then go the wrong way. Check both axes
once, and again after changing the wiring or the firmware.

*Not yet tried on a real mount.*

![Step 4: holding E, the RA axis moving](img/wizard-phone/05a_jogging.png){width=270}

**What you do:**

1. Stand **behind** the mount, looking toward the pole.
2. Hold **N** for a few seconds and watch the DEC axis. Under **DEC**, answer
   **Yes** if the front of the DEC profile (the camera lens) went **up**, or
   **No, it went down**.
3. Hold **E** for a few seconds and watch the RA ring. Under **RA**, answer
   **Yes** if it turned **clockwise** seen from behind (counterclockwise in the
   southern hemisphere), or **No, the other way**.
4. Pick a faster or slower rate (**1 Guide** to **5 Max**) if the movement is
   hard to see. The step starts at **4 Find**.
5. Tap **Both turn the right way**, then **Next ›**.

![Step 4: both answers given](img/wizard-phone/05b_motor_directions_answered.png){width=270}

**What happens:** the mount moves only while you hold an arrow; the status
line reads **moving**. With two **Yes** answers, step 4 reads "RA and DEC turn
the right way". Nothing is written to the board.

**If something is wrong:**

- *An answer is No:* the step shows the fix in red. Either set
  `DEC_INVERT_DIR` or `RA_INVERT_DIR` to 1 in the firmware's
  `Configuration_local.h` and upload the firmware again, or swap that
  stepper's wiring. Then reconnect and check again.
- *Nothing moves:* check the motor power supply and the stepper drivers.

## Step 5: Time & location

**Why:** the board has no clock that survives a reconnection: it restarts
with a default date and time every time the app connects. It needs the time
and your location to know where the stars are.

![Step 5: the board and the phone side by side, Apply](img/wizard-phone/06_site_time.png){width=270}

**What you do:**

1. Under **Your location**, check that the latitude and longitude are yours.
   **Edit** changes them (**Use phone location**, or type them, then **Save
   and Update**).
2. Under **Board and phone**, the app lists each value on which the board and
   this phone disagree: **Local time** and **Site location**. For each one,
   keep **Keep this phone's** (the usual choice).
3. Check this phone's clock and time zone: the time comes from it.
4. Tap **Apply**, then **Next ›**.

**What happens:** the app sends the time and the location to the board, then
checks them again. The step reads "The board and this phone agree on the time
and the location", and step 5 reads "applied this phone's values". If the
board already agreed, there is nothing to apply.

**If something is wrong:**

- *The local time differs by thousands of days:* this is normal at every
  connection: the board wakes up with its default date.
- *You want to keep what the board has:* tap **Continue anyway**.
- *The phone's clock was wrong:* fix it in Android's settings, then tap
  **Check again**.

## Step 6: Set Home

**Why:** Home tells the board where its axes really are. Every GOTO is counted
from it, and so are the DEC limits. It is needed after **every** connection.

Home is a position of the mount's mechanics, not of the sky:

- **RA:** the home mark in the middle of the RA ring lines up with the
  indicator on the RA motor mount;
- **DEC:** the two sprockets of the DEC wheel line up with the RA ring, so the
  DEC assembly sits at 90° to it.

![Step 6: holding Set Home, the bar filling](img/wizard-phone/07_set_home.png){width=270}

**What you do:**

1. Pick a rate: **4** or **5** to get close, **1** or **2** for the last few
   millimetres.
2. Hold the arrows until both marks line up. The mount moves only while you
   hold. The red **STOP** in the middle of the pad stops it.
3. Hold **Hold 3 s to Set Home** for **3 seconds**: the bar fills ("Keep
   holding…"). A tap does nothing, so that you can't set Home by accident.
4. Tap **Next ›**.

**What happens:** the step reads **Home is set.**, the status line reads
**Home set**, and step 6 reads "set at" and the time.

**If something is wrong:**

- *You lifted your finger too early:* hold it again for the full 3 seconds.
- *You set Home at the wrong place:* line the marks up again and hold it
  again. The last one counts.

## Step 7: Calibrate the steppers (optional)

**Why:** checks the steps per degree with the marks on the mount. You only
need this once, or when GOTOs keep falling short or going too far.

*Not yet tried on a real mount.*

![Step 7: an RA measurement, with Skip this axis and Apply](img/wizard-phone/08_calibrate_measured.png){width=270}

**What you do**, for **RA** first (from Home to the **+1 h** mark on the RA
ring, 15°), then for **DEC** (from Home to the next strut, down, 45°):

1. With the axis at Home, tap **Start here**.
2. Choose **Fast** and hold **Move +** (or **Move −**) to get close to the
   mark. Switch to **Slow (to stop on the mark)** to stop exactly on it.
3. Read **Measured**: the steps per degree measured, how far it is from the
   board's current value (in %), and that current value.
4. Tap **Apply** to write the measured value to the board, or **Skip this
   axis** to keep the current one.
5. Tap **Return to Home**: the axis moves back by the steps it counted.

The DEC card becomes available once RA is applied or skipped.

**What happens:** **Apply** asks for confirmation first, because the value is
written to the board's memory and kept after power-off. For RA, it also sets
the tracking speed.

![The confirmation before a value is written to the board](img/wizard-phone/08c_confirm_write.png){width=270}

When both axes are applied or skipped, step 7 shows the outcome (for example
"RA applied, DEC skipped"), and **Next ›** becomes available.

**If something is wrong:**

- *A red note says "More than 1% off":* the difference comes from a
  configuration problem (pulley teeth, microstepping, stepper driver) rather
  than something to calibrate. Don't apply it: check the firmware
  configuration instead. (The screenshot shows this note, because the
  simulated mount was not moved to a real mark.)

## Step 8: DEC limits (optional)

**Why:** the DEC limits stop the mount from turning so far that the camera
hits it. They are kept on the board: once they are right, you only need to
check them, with the camera mounted the way you will use it.

![Step 8: DEC 5.7° below Home, with the limit buttons](img/wizard-phone/09_dec_limits.png){width=270}

**What you do:**

1. Jog DEC with **N** / **S** (the pad has only these two here), **Fast** to
   get close, then **Slow (to stop near the limit)**, until the camera is close
   to touching anything. Then back off a little.
2. Tap **Upper limit here** or **Lower limit here**. Only the button for the
   side of Home you are on is available: the upper limit on the positive side,
   the lower one on the negative side.
3. Do the same the other way.
4. Tap **Return to Home**, then **The limits are right**, then **Next ›**.

**What happens:** **DEC from Home** shows how far DEC has moved, and **Limits
on the board** shows the current limits and which Dec range they leave
reachable. Setting a limit asks for confirmation first, because it is written
to the board's memory. **Reset upper** and **Reset lower** put a limit back to
the firmware's default. Step 8 then shows the limits (for example
"−40.0° / 40.0° from home").

At a limit, the board silently ignores a jog that would go further. The app
spots it: the blocked arrow shows **⚠ LIMIT**, the phone beeps, and the
status line turns amber.

## Step 9: Polar align, 3-point run (optional)

**Why:** lines the mount's RA axis up with the pole. Better polar alignment
means less drift in long exposures. You need the guide camera (OAG), the
index files and a clear sky. Without them, tap **Skip (no camera)**.

![Step 9: the camera connected, with its preview and settings](img/wizard-phone/10_polar_camera.png){width=270}

**What you do:**

1. Connect the camera: tap **USB Camera** (Android asks for the camera
   permission the first time). **Mock** is the simulated camera.
2. Under **Camera Settings**, set **Exposure** and **Gain** until the preview
   shows stars (turn **Exposure Mode** off to set the exposure yourself).
3. Tap **Point DEC 30° from the pole**. Near the pole, the three pictures
   would be too close together.
4. Check that this part of the sky is clear, and that the mount can turn 60°
   in RA without catching a cable.
5. Tap **Start 3-point run**, and wait.
6. Make the corrections shown: nut **A** (the rear one) by the turns shown,
   **CW** or **CCW**, for the altitude; the front feet **B** and **C** by the
   mm shown, **E** or **W**, for the azimuth.
7. Run again until the error is small. With **Go back to the start
   position after the run** ticked (the default), the mount goes back by
   itself when a run ends; otherwise tap **Back to start position** first.
8. Tap **Aligned ▶**, then **Next ›**.

![Step 9: the 3-point run, ready to start](img/wizard-phone/10b_polar_run.png){width=270}

**What happens:** the mount takes a picture, turns in RA, takes another, and
turns again for the third. The track under the button follows the run, from
**Pole** to **Point 1**, **Point 2** and **Point 3**. Each picture is
plate-solved. From the three solves, the app works out where the RA axis
really points, and shows how far, and which way, to turn each knob. **STOP**
cancels the run and every motion; so does leaving the step.

**If something is wrong:**

- *The panel says the index files aren't downloaded:* tap **Download index
  files (624 MB)**, or use **Board → Plate-solving index files**. Better to do
  this at home, before the night.
- *Start 3-point run stays greyed out:* the line under **3-point run** says
  what is missing (camera, index files, Home).
- *Start asks "Start the 3-point run here?":* the mount is still where the
  last run ended, and starting there would turn RA another 60°. **Go back to
  the start position and start** is usually what you want; **Start here**
  runs from where the mount is; **Cancel** does nothing.
- *One of the three points never solves* (a tree, a cloud, a roof in that
  part of the sky): tap **Start position +5° RA**, once or more, and run
  again. Each tap moves the start, and the mount, 5° further along RA.
- *A picture can't be solved:* check that the preview shows stars (no clouds,
  lens cap off, focus), try a longer **Exposure**, and run again. A solve that
  finds nothing is retried by itself. If the message says the search stopped
  at its time limit and the phone is slow, raise **Solve time limit** under
  **Board → Plate-solving index files**.

## Step 10: Refine the calibration (optional)

**Why:** measures the steps per degree on the sky, much more precisely than
the marks of step 7. The board sets its tracking speed from the RA value, so
0.1 % off makes the stars drift about 50″ an hour. Needs the camera and a
clear sky.

*Not yet tried on a real mount.*

![Step 10: GOTO the calibration position, and the Step calibration card](img/wizard-phone/11_refine_calibration.png){width=270}

**What you do:**

1. Connect the camera if it isn't still connected from step 9.
2. Tap **GOTO the calibration position**. It is low on the meridian (the line
   under the button gives its Dec): RA can't be measured above Dec 60°.
3. Check that the preview shows stars.
4. Tap **Calibrate RA**. The app solves a picture, moves the axis by the
   **Jog** count (2000 steps to start with), solves again, and divides. A
   larger count measures more precisely.
5. Compare the result with the board's value, then tap **Apply**, or **Skip
   RA**.
6. Do the same with **Calibrate DEC**, then **Apply** or **Skip DEC**.
7. Tap **Next ›**.

**What happens:** **Apply** asks for confirmation before it writes the value
to the board's memory. Tracking stays on during the run, and goes back off
afterwards if it was off. When both axes are done or skipped, step 10 shows
the outcome.

**If something is wrong:**

- *A change above 1 % from the board's value:* it comes from a configuration
  problem (pulley teeth, microstepping, stepper driver), not something to
  calibrate. Don't apply it.
- *In the southern hemisphere:* the GOTO button stays greyed out. Point the
  mount below Dec −60° yourself.

## Step 11: Sync on a star, start tracking (optional)

**Why:** tells the board what it is looking at, so that your first GOTO lands
where it should, and starts tracking.

*Not yet tried on a real mount.*

![Step 11: the bright stars that are up now](img/wizard-phone/12_sync_star.png){width=270}

**What you do:**

1. Under **Star**, pick a bright star you can recognize. The list shows the
   bright stars more than 15° up right now, highest first, with their
   altitude. **Refresh** updates it.
2. Choose **Coarse** and point the mount at the star by eye with the arrows.
3. Choose **Fine** and centre the star in your main camera's live view.
4. Tap **Sync on** (the star's name).
5. Tap **Start tracking** if the mount isn't tracking yet.
6. Tap **Done**, then **Next ›**.

![Step 11: synced on Arcturus, tracking](img/wizard-phone/12b_synced.png){width=270}

**What happens:** nothing here is a GOTO: the mount moves only with the
arrows. **Sync** tells the board that it points at the star. The line under
the buttons reads, for example, "Synced on Arcturus. Tracking.", and **Done**
becomes available. Step 11 reads "on Arcturus, tracking".

**If something is wrong:**

- *"No bright star from the list is more than 15° up right now":* wait, or
  check the location (step 5). You can skip the step and sync later from the
  **Target** tab (**Calibrate (sync) to target**).

## Step 12: Summary

**Why:** a review of what was done, and of what the board keeps.

![Step 12: Summary, with each step's outcome](img/wizard-phone/13_summary.png){width=270}

**What you see:**

- each step, with ✓ for done or ↷ for skipped, and its outcome;
- what was sent to the board by steps 7, 8 and 10 (the steps per degree and
  the DEC limits you applied);
- what lasts: the board keeps the location, the steps per degree and the DEC
  limits in its memory. **Set Home, the time and tracking last only until you
  disconnect**: reconnecting restarts the board.

**What you do:** tap **Finish**.

**What happens:** the wizard closes, and the app is ready. Next time, the
wizard starts again at step 1.

> **Do not disconnect** while you take pictures. Reconnecting restarts the
> board, and you would need to set Home again. The screen stays on while the
> app is connected.

---

## Leaving and coming back

- **✕ Close** (or Android's Back) closes the wizard and remembers the step you
  were on, even after you close the app. **Setup** reopens it there; at
  startup, the offer has a **Resume** button.
- A reopened wizard checks the mount again rather than trusting what it saved.
  If the mount was disconnected in between, it goes back to **Connect** first,
  since reconnecting restarts the board and loses the time and Set Home.
- Leaving step 9 or 10 while a run is going stops the run.

## If the connection is lost

If the cable comes loose or the mount loses power, the status line reads
**○ Not connected**, and the steps that need the mount say so at the top
("This step needs the mount connected (Connect) first.").

1. Fix the cable or the power.
2. Go back to **Connect** (tap **Step n of 12 ▾**, then **3. Connect**), and
   connect again.
3. Reconnecting restarts the board: do **Time & location** and **Set Home**
   again before you go on.
