---
title: "Setting up your OpenAstroTracker with the Android app"
weight: 3
date: 2026-12-12
cardTag: "Android"
cardTitle: "Mount setup"
description: "From carrying the mount outside to your first exposures, on a phone or a tablet"
thumbnail: "img/android-control-connected.png"
---

This guide takes you from carrying the mount outside to taking your first
exposures, using the OpenAstroTracker app on an Android phone or tablet.
Follow the steps in order. The app shows this guide under
**Board → Help**, and it works without a network connection.

It assumes your mount is built and calibrated, and that you have checked its
motor directions as described on the
[OpenAstroTech wiki](https://wiki.openastrotech.com/en/OpenAstroTracker/Usage).
The wiki also has photos of the mount in its home position, which are worth
looking at before step 4.

Steps are written for the northern hemisphere. Differences for the southern
hemisphere are noted where they matter.

> **The Android app has not run on a real mount yet.** Everything here was
> checked against the app's simulator only. Try each step carefully, and
> keep a finger near **STOP**.

The screenshots were taken with the simulator, in the **Dark** theme, on an
emulated Pixel 8 Pro and Pixel Tablet; the positions and numbers in them are
examples.

## What you need

- The mount on a stable, roughly level surface, with a clear view of the sky
- Mains or battery power for the mount
- A USB-OTG cable (or adapter) from the phone to the mount's USB port
- The app ([installation](https://framagit.org/openastrotracker_stuff/oatcontrol_xplatform/-/blob/main/README.md#android))
- Your main camera, and whatever you normally use to control it
- Optionally, an OpenAstroGuider (OAG) camera, for plate-solved polar
  alignment; a second OTG port or a powered hub if you use both at once
- Or, instead of the OAG camera, a Canon EOS DSLR on a USB-C OTG cable
  (see [With a Canon DSLR](#with-a-canon-dslr))

**What the app does not do:** it does not take your pictures of the night (a
Canon DSLR is only used for polar alignment and the tracking test), and it does
not autoguide.

## How the app works

![The Control tab on a phone, connected and tracking](img/android-control-connected.png){width=270}

- Five tabs at the bottom: **Control**, **Target**, **Sky**, **Guider** and
  **Board**. On a tablet, Control, Target and Sky share one screen, and the
  tabs are in a rail on the left (see [On a tablet](#on-a-tablet)).
- The top bar shows the connection: tap it to connect; **hold** it for
  3 seconds to disconnect. **Setup** opens the setup wizard. On the right,
  **Tracking** or **Not tracking**; a red **STOP** replaces it whenever the
  mount moves.
- **Jogs are press-and-hold.** The mount moves only while your finger is on
  an arrow. Lifting it, sliding off, or leaving the app stops the axis. The
  rates go from **1 Guide** to **5 Max**.
- **Stopping tracking** also takes a 3-second hold ("Tracking — hold to
  stop"), so a stray tap can't end a session.
- Anything stored on the board (calibration, DEC limits, park position)
  asks for a confirmation first.
- The **Night** theme (the default) uses only red, to protect your night
  vision, and dims the screen. **Board → App settings** changes it (**Dark**,
  **Light**, **Night (red only)**).

![The Control tab in the Night theme](img/android-night.png){width=270}

### On a tablet

![The tablet's Control screen: jog pad, sky chart and target, time and location](img/android-tablet-main.png)

On a tablet, the **Control** screen holds the position and jog pad, the sky
chart with the target, and the time, location and session panels. **Guider**
and **Board** are in the rail on the left.

## The setup wizard

This page sets the mount up from the app's own screens (**Control**,
**Guider**, **Board**), using its features yourself, in the order that works
best. The app also has a **setup wizard** that takes you through the same
setup one step at a time, until the mount is tracking and ready for your
first pictures. **Setup** in the top bar opens it, and it offers itself at
startup (**Board → App settings** turns that offer off). To use the wizard,
follow its guide instead:
[the wizard on a phone](../setup-wizard-android-phone/) or
[the wizard on a tablet](../setup-wizard-android-tablet/). Come back here for
the rest of the night.

## Before your first night

Do these once, indoors, with an internet connection.

1. **Download the plate-solving files** if you have an OAG camera. The app
   offers this at startup; you can also use **Board → Plate-solving index
   files**. It is a 624 MB download (36 files), kept in the app's own
   storage.

   ![Board → Plate-solving index files, all 36 files there](img/android-index-files.png){width=270}

2. **Save your location.** On the **Sky** tab (on a tablet, the **Location**
   panel of the Control screen), press **Edit location**, then **Use phone
   location** (or type it), and **Save and Update**.

   ![The Site location sheet](img/android-location-sheet.png){width=270}

3. **Check the board's settings.** Connect (step 3 below), open **Board →
   Calibration** and check that RA and DEC steps / degree are your mount's
   values.

   ![Board → Calibration](img/android-calibration.png){width=270}

4. **Practise in daylight.** Run through steps 3, 4 and 5 once with the
   camera off the mount, or run the setup wizard with **Simulator (no
   hardware)**.

The board starts tracking when it boots. The app switches it off as it
connects, so jogging to the home marks isn't fought by tracking: **Board →
App settings → Start tracking upon connection** (Yes, No or Use board
setting) changes that; leave it at **No**, the default.

![Board → App settings](img/android-app-settings.png){width=270}

## Each session

### Step 1: Roughly align the mount with a compass

1. Put the mount down with its single rear foot toward the south and its two
   front feet toward the north (the other way round in the southern
   hemisphere).
2. Line it up with true north. On a phone, the setup wizard's **Point the
   mount north** step turns it into a compass that corrects for the magnetic declination: lay
   it on the mount's rail, away from tripods and other metal.
3. With the rear M14 screw, set the tilt to about your latitude. The same
   wizard step shows it, as a level.

### Step 2: Level the mount

Level the mount from side to side only, with the two front screws. Don't level
it front to back: that tilt is part of polar alignment.

### Step 3: Connect, then check the time and location

1. Turn on the mount's power, then plug the phone in with the OTG cable.
2. Tap **Connect** in the top bar and choose **OAT board over USB**.
   Android asks for permission the first time. Connecting takes a few
   seconds, because the board restarts when the port opens.

   ![The Connect sheet](img/android-connect-sheet.png){width=270}

3. If the board and the phone disagree, the app shows them side by side.
   Keep the phone's values, and press **Apply**.

   ![The board disagrees with this phone: Apply](img/android-reconcile.png){width=270}

**Expect a large time difference.** The board restarts every time you
connect, and wakes up with a default date years in the past. The **Time** and
**Location** switches in the Connect sheet choose what is compared.

### Step 4: Set the Home position

> **You must do this after every connection.** The board assumes it is at
> home when it restarts, wherever it really is, and its DEC limits are
> measured from there. Until you do it, an amber banner reads
> **Jog to the home marks, then Set Home** (**why?** explains), and Slew,
> Home, Park and Calibrate are unavailable.

![The amber banner after connecting](img/android-home-banner.png){width=270}

- **RA:** the home mark on the RA ring lines up with the indicator on the RA
  motor mount.
- **DEC:** the DEC assembly sits at 90° to the RA ring.

1. Tracking is off after connecting (see "Before your first night"). If you
   changed that setting, or tracking is on, hold the tracking button on the
   **Control** tab for 3 seconds to stop it.
2. Pick a slow rate (**1** or **2**) near the marks.
3. Hold the arrows until both marks line up.
4. Press **Set Home** and confirm. (In the setup wizard, **Set Home** is a
   3-second hold instead.)

![Set Home here? Cancel or Set Home](img/android-sethome-confirm.png){width=270}

### Step 5: Set or check the DEC limits

The DEC limits stop the camera from hitting the mount. They are stored on the
board. Check them with the camera mounted as you will use it. The setup
wizard's **DEC limits** step does this with its own pad; outside it:

1. Open **Board → DEC limits**. The limits are in degrees from home, and the
   section shows which Dec range they leave reachable.
2. To set one where the mount is: jog DEC slowly until the camera is close
   to touching anything, back off a little, then press **Current** on the
   matching limit and confirm. **Set…** types a value instead, and **Clear**
   puts the firmware's default back.

![Board → DEC limits](img/android-dec-limits.png){width=270}

At a limit the board silently ignores a jog that would go further. The app
spots it: the blocked arrow shows **⚠ LIMIT**, the phone beeps, and a
message says why. In the setup wizard, the status line under the progress
bar turns amber.

![A jog stopped at the lower DEC limit](img/android-limit.png){width=270}

> **Slew does not stop you at the limits.** Before every slew, look at the
> sky chart on the **Target** tab: the cross is your target, the circle is
> where the mount points, and the hatched sky is out of reach.

![The Target tab: the target in the hatched, out-of-reach sky](img/android-target.png){width=270}

### Step 6: Polar align precisely (needs an OAG camera or a Canon DSLR)

The app takes three pictures with the RA axis turned between them, and works
out where the mount's axis really points. The setup wizard's **Polar align ·
3-point run** step runs the same thing.

> *Not yet tested on a real mount.*

1. Open **Guider → Polar align**, and connect the camera (**USB Camera**).
2. Press **Point DEC 30° from the pole**. Near the pole the three pictures
   would be too close together.
3. Adjust exposure and gain until stars show (start around 1 second).
   **Solve once** checks that a picture solves; the star names and the grid
   are drawn over the preview.
4. Press **Start 3-point run**, and wait. **Abort** or **STOP** cancels it.
   **RA step** (30° to start with) sets how far RA turns between pictures.
5. The mount stays at point 3, and the **Live adjustment** card shows the
   error, updated every few seconds. Make the corrections while watching it:
   nut **A** (the rear one), **CW** or **CCW**, for the altitude; the front
   feet **B** and **C**, **E** or **W**, for the azimuth. Don't move RA or
   DEC meanwhile. The phone beeps once when the total is within the target
   (set in **Board → Polar alignment**). One reading can be off, so wait for
   2 or 3 in a row within the target.
6. Tap **Check with a run** to confirm: it runs back from where the mount
   is, turning RA the other way. **Done adjusting** ends the live numbers
   without a run.

![Guider → Polar align with the camera connected: the preview and the 3-point run](img/android-polar-align-run.png){width=270}

The directions were confirmed on a real mount in the northern hemisphere
(with the desktop app, which uses the same maths). In the southern
hemisphere, make a small move first and check that the error gets smaller.

#### With a Canon DSLR

> *Tried on the emulator with the simulated DSLR only; not yet with a real
> camera on a phone.*

A Canon EOS can take the OAG camera's place, through the phone's USB port
(no Canon software needed). Every frame the run needs is a picture.

1. Set the mode dial to **M** and the lens to manual focus, and focus on a
   star first. Close any other app that opens the camera (a gallery or a
   photo-transfer app).
2. Plug the camera into the phone with a USB-C OTG cable, switch it on, and
   in **Guider** press **DSLR (USB)**. Allow the app to use the camera.
3. The camera card shows the **Shutter** and **ISO** lists the camera
   offers (up to 30 s; no Bulb). Start around 2 s at ISO 1600, and press
   **Take a picture** to check that stars show.
4. While connected, the camera saves JPEGs to the phone instead of RAW;
   its own setting is put back when you disconnect.
5. The pixel scale comes from the picture (the lens's focal length and the
   sensor's pixel size). A manual or adapted lens records no focal length:
   set it in **Board → Polar alignment → DSLR lens focal length**.

Unplugging the camera while connected disconnects it with a message; the
mount stays connected.

### Step 7: Fit, frame and focus the main camera

Attach the main camera, check that no cable can snag, and focus on a bright
star with your camera software. If the camera changes what the mount can
reach, go back to step 5.

### Step 8: Sync on a first star

> *Not yet tested on a real mount.*

The setup wizard's **Sync on a star, start tracking** step lists the bright
stars that are up and does this with its own pad. Outside it:

1. On the **Target** tab, press **Choose from catalog…** and pick a bright
   star you can recognise. Don't slew yet.
2. Jog the mount onto that star by eye, then centre it in the main camera at
   a slow rate.
3. Press **Calibrate (sync) to target**.
4. Test it: pick another bright star nearby, check it on the sky chart, and
   press **Slew**. Keep a finger near **STOP**.

![The Target tab: Slew and Calibrate (sync) to target](img/android-target-slew.png){width=270}

### Step 9: Go to your target and start tracking

1. Choose your target from the catalogue, or set its RA and Dec.
2. Check the sky chart: the cross must be outside the hatched sky.
3. Press **Slew** and confirm. Near the limits the mount may swing a long way
   round; watch your cables.
4. Centre the target at rate 1 or 2, then press **Calibrate (sync) to
   target**.
5. Check that the top bar says **Tracking**. If not, start it on the
   **Control** tab.

### Step 10: Take your pictures

Start your exposures. While they run, **don't disconnect**: reconnecting
restarts the board, and you would have to redo steps 3, 4 and 8. The screen
stays on while the app is connected. The **Sky** tab shows the time, the
location and how long the session has been tracking.

![The Sky tab: time, location and session](img/android-sky.png){width=270}

### Step 11: End the session

1. Press **Park** on the **Control** tab and wait for the mount to stop.
2. Hold the tracking button for 3 seconds if tracking is still on.
3. Hold the connection chip for 3 seconds to disconnect.
4. Turn off the power.

## Optional: Check the tracking

> *Tried on the emulator with the mocks only; not yet on the sky.*

The setup wizard's **Check the tracking** step (and **Guider → Drift**)
solves a picture every 10 seconds for a few minutes while the mount tracks,
and says from the drift how well the mount is polar aligned and how
accurately RA tracks. Northern hemisphere only, for now.

1. In the wizard, choose **On the meridian** (azimuth and tracking rate) or
   **Low in the east** (altitude), and press **GOTO test position**.
2. Pick a duration (longer is more precise) and press **Run**. The first
   picture syncs the mount. **Stop** keeps what was measured so far.
3. The result card gives the polar error with its uncertainty, the
   tracking rate, the frame scatter, any jumps (belt slips, a snagged
   cable) and the trail per exposure. A second run at the other position
   is assessed with the first; the 3-point run's result fills in what one
   position can't measure.

With a DSLR the pictures come as often as the camera allows (its shutter,
the download and the decode): the card says how many pictures a run will
take before you start, since each is a shutter actuation.

## Optional: Check your steps per degree

### By measurement

The setup wizard's **Check the steps per degree** step first checks the
board's values: it turns each axis by a known angle from Home (RA to the
+1 h mark, DEC to the next strut) and you say whether it stopped on its mark.
If one didn't, it measures it: you jog the axis between the two marks and it
divides the steps the board counted by that angle.

### With the OAG camera

> *Not yet tested on a real mount.*

The setup wizard's **Refine the calibration (plate solving)** step, after
the polar alignment, runs the same card: **GOTO the calibration position**
points low on the meridian, then calibrate RA and DEC and apply or skip
each. The board sets its tracking speed from the RA value, so 0.1 % off
drifts about 50″ an hour. Outside the wizard:

1. Open **Guider → Polar align**, connect the camera, and find the
   **Step calibration** card.
2. For RA, point near the celestial equator first: the app refuses beyond
   Dec ±60°, and a polar-alignment error weighs more the higher you point.
   DEC can be measured anywhere.
3. Set **Jog** so the field moves a couple of degrees (2000 steps is a good
   start), then press **Calibrate RA** or **Calibrate DEC**, and wait. The
   app keeps tracking on during the run, and turns it back off afterwards if
   it was off.
4. Compare **Current** with **Measured**. Above 1 %, check the configuration
   (pulley teeth, microstepping, driver) rather than calibrating it away.
   Otherwise press **Apply**: this changes a value stored on the board.

## Help and logs

**Board → Help** opens this guide (**Mount setup guide**) and the project's
**README**, without a network connection.

![Board → Help](img/android-help-section.png){width=270}

**Board → Logs** keeps an app log per run and a board log per connection,
and the errors. If something goes wrong, **Share** them (or **Share all
three**) with whoever helps you. They stay on the phone unless you share
them.

![Board → Logs](img/android-logs.png){width=270}

## Troubleshooting

| What you see | What to do |
|---|---|
| Slew is greyed out, or a message says Set Home first | The mount needs step 4. This comes back after every connection. |
| The amber home banner came back during a session | The mount disconnected. Redo steps 4 and 8; the polar alignment is still good if the mount didn't move. |
| **OAT board over USB** finds nothing, or connecting fails | The Connect sheet says why, at its top. Check the OTG cable and the mount's power, and accept Android's permission request. |
| **USB Camera** doesn't connect | The Guider's message says why: no camera found, the camera didn't open, or the permission was refused. Check the cable, and accept Android's permission request. |
| A large time difference at every connect | Normal. See step 3. |
| A jog does nothing, with **⚠ LIMIT** on the arrow | DEC is at a limit. Jog the other way, or change the limit (step 5). |
| A solve fails | Check that stars show and are in focus, and that the sky is clear. A solve that finds nothing is retried by itself. Check Board → Plate-solving index files. If the message says the search stopped at its time limit and the phone is slow, raise **Solve time limit** there. |
| The app closed unexpectedly | At the next start it offers to share the error. Please do. |
| The mount is moving when it shouldn't | Press **STOP**. |

## See also

- [The setup wizard on a phone](../setup-wizard-android-phone/) and
  [on a tablet](../setup-wizard-android-tablet/)
- [The project's README](https://framagit.org/openastrotracker_stuff/oatcontrol_xplatform/-/blob/main/README.md)
- [OpenAstroTech wiki: Usage](https://wiki.openastrotech.com/en/OpenAstroTracker/Usage)
- [OpenAstroTech wiki: Polar Alignment](https://wiki.openastrotech.com/Knowledge/PolarAlignment)
