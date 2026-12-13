---
title: "Setting up your OpenAstroTracker with the desktop app"
weight: 1
date: 2026-12-11
cardTag: "Desktop app"
cardTitle: "Mount setup"
description: "From carrying the mount outside to your first exposures"
thumbnail: "img/mainscreen.png"
---

This guide takes you from carrying the mount outside to taking your first
exposures, using the OpenAstroTracker desktop app. Follow the steps in order.
Most of them only take a few minutes once you have done them a couple of times.

It assumes your mount is built and calibrated, and that you have checked its
motor directions as described on the
[OpenAstroTech wiki](https://wiki.openastrotech.com/en/OpenAstroTracker/Usage).
The wiki also has photos of the mount in its home position, which are worth
looking at before step 4.

Steps are written for the northern hemisphere. Differences for the southern
hemisphere are noted where they matter.

> **Not everything here has been tested under the stars yet.** The steps marked
> *Not yet tested on a real mount* were checked against the app's simulated
> mount only. Try them carefully, and keep a hand near the **Stop** button.

## What you need

- The mount on a stable, roughly level surface, with a clear view of the sky
- Mains or battery power for the mount, and a USB cable to your computer
- The desktop app ([installation instructions](https://framagit.org/openastrotracker_stuff/oatcontrol_xplatform/-/blob/main/README.md#installation))
- A compass, and a spirit level or a phone level app
- Your main camera, and whatever software you normally use to control it
- Optionally, for plate-solved polar alignment: an OpenAstroGuider (OAG)
  camera, or, on Linux or macOS, a DSLR on a lens, connected by USB

**What the app does not do:** it does not control your main camera (except to
take polar-alignment pictures, if you use your DSLR for that), and it does
not autoguide. Keep using your usual camera software or an intervalometer for
framing, focusing and taking pictures.

## The setup wizard

The app can walk you through steps 1 to 6 and 8 below, one at a time. It
offers to at startup, and the **Setup wizard** button at the bottom of the
dashboard opens it at any time. [The setup wizard guide](../setup-wizard-desktop/)
walks through each step with screenshots.

> *Not yet tested on a real mount.* The wizard was checked against the
> app's simulated mount only. Keep a hand near **Stop**.

Each step is a card. The current one shows its instructions and only the
controls it needs; done steps fold into one line saying what was done, and
**edit** reopens them. **Stop** is at the top right on every step, and
**Space** presses it. The arrow keys move the mount on the steps that have
a jog pad.

1. **Point the mount north** and **Level side to side**: done by hand,
   then **I've done this**.
2. **Connect**: pick the port and press **Connect**.
3. **Check the motor directions** (optional): standing behind the mount,
   hold each arrow and say which way the axis turned. ▲ should raise the
   camera lens; ▶ (East) should turn the RA ring clockwise
   (counterclockwise in the southern hemisphere). A wrong answer shows the
   fix: `DEC_INVERT_DIR` or `RA_INVERT_DIR` in the firmware's
   configuration, or the stepper's wiring.
4. **Time & location**: check your location, then **Apply to the board**
   to give the board this computer's time and location.
5. **Set Home**: pick a **Rate**, hold the arrows until the home marks line up, then
   hold **Set Home** for 3 seconds. The wizard moves on by itself.
6. **Calibrate the steppers** (optional): RA, then DEC, as in
   "Check your steps per degree" below. **Apply** asks before it writes to
   the board, and **Return to Home** moves the axis back by the steps it
   counted.
7. **DEC limits** (optional): jog DEC to where the camera must stop, then
   **Set the upper limit here** or **Set the lower limit here** (only the
   one for the side you are on is available).
8. **Polar align** (optional if you have no guide camera or DSLR): connect the
   camera, **Point DEC 30° away from the pole**, then
   **Start 3-point run**, adjust, and run again until the error is small.
   The mount goes back to the start after each run (**Go back to the start
   position after the run**, checked by default; otherwise **Back to 3-point
   run start position**). If a point won't solve, **Start position +5° RA**
   moves the start along RA.
9. **Refine the calibration (plate solving)** (optional, needs the camera
   and a clear sky): the steps per degree measured on the sky, much more
   precisely than with the marks in step 6. The board sets its tracking
   speed from the RA value, so 0.1 % off drifts about 50″ an hour. Press
   **GOTO the calibration position** (low on the meridian: RA can't be
   measured above Dec 60°), then **Calibrate RA** and **Calibrate DEC**, as
   in "With the OAG camera" below (a DSLR works too). Apply each result or skip it. A change above
   1 % from the board's value means a configuration problem, not something
   to calibrate. *Not yet tested on a real mount.*
10. **Check the tracking** (optional, needs the guide camera; northern
   hemisphere only): press **GOTO test position**, pick a duration and press
   **Run**. The app points just east of the meridian, syncs the mount on its
   first picture (so your first GOTO lands where it should), then tracks
   while it solves a picture every 10 seconds. The result tells how far the
   axis is from the pole, how accurately RA tracks, and how far the GOTO from
   Home landed. If the 3-point run was skipped, it suggests a second run
   **Low in the east** for the altitude error. Nothing is written to the
   board. See "Method B" below for what each line means.
11. **Summary**: what was sent to the board, and what lasts only until you
    disconnect.

**Exit to app** closes the wizard and keeps your place: it reopens at the
same step. If the mount was disconnected in between, it goes back to
**Connect** first, since reconnecting restarts the board.

## Before your first night

Do these once, indoors, while you have an internet connection.

1. **Download the plate-solving files.** On the dashboard, press **Polar Align**,
   then **Plate Solve**, then **Download index files**. It is a 624 MB download.
   You only need this if you plate-solve, with an OAG camera or a DSLR.
2. **Save your location.** Back on the dashboard, press **Edit** in the Location
   panel, enter your latitude, longitude and altitude, and press
   **Save and Update**. The Sun / Moon panel then shows you when it gets dark and
   when the Moon rises and sets.
3. **Choose the Night theme.** Press **Theme** at the top right and pick
   **Night**. It uses only red, which protects your night vision.
4. **Review the settings.** Press **App settings** (bottom of the dashboard;
   these are stored on this computer, not on the mount):
   - Under Mount, leave **Keep tracking as it was after a move** on (the
     default). The mount starts tracking by itself whenever a move stops; this
     switches it back off if it was off, after jogs, Home and the polar
     alignment moves. It makes step 4 easier.
   - Under Mount, leave **Start tracking upon connection** at **No** (the
     default). Tracking is then off after every connection, until you turn it
     on in step 9.
   - Under Logs, optionally choose a **Log Directory**, so that each
     session is recorded in case something needs investigating. Two logs are
     kept: the **Board log** (every command sent to the mount, written only
     when a directory is set) and the **App log** (what you did and what the
     app answered, always written: in that directory, else in the app's data
     folder). Both open from the dashboard's buttons of the same name, and the
     App log's last two lines are always shown at the bottom of the window.

   Then connect the mount (see step 3 below) and open **Board settings**: under
   Calibration, check that RA and DEC Steps per Degree are your mount's values.
   Also check that each motor turns the right way: the wizard's **Check the
   motor directions** step walks you through it.
5. **Practice in daylight.** Run through steps 3, 4 and 5 once with the camera off
   the mount. It is much easier to learn the jog controls when you can see
   everything.

## Each session

### Step 1: Roughly align the mount with a compass

The aim is to get close enough for the fine alignment in step 6 to work.

1. Put the mount down with its single rear foot toward the south and its two front
   feet toward the north. In the southern hemisphere, turn it around: rear foot
   north, front feet south.
2. Use your compass to line the mount up with true north. A compass points to
   magnetic north, so correct for the magnetic declination at your location. Hold
   the compass away from the mount, tripods and other metal, which will throw it
   off.
3. Using the rear M14 screw, set the mount's tilt to about your latitude. A phone
   inclinometer app is good enough at this stage.

### Step 2: Level the mount

Level the mount from side to side only, by turning the two front screws until
the front extrusion is level.

Do not try to level it from front to back. That tilt is set by the rear screw,
and is part of polar alignment.

If leveling moved the mount, check that it still points north.

### Step 3: Connect, then check the time and location

1. Turn on the power to the mount, then plug in the USB cable.
2. Press **Connect** at the top right of the app.
3. Select your mount's serial port in the list, and press **Connect**.
   If it isn't listed, press **Rescan**.
4. If the app finds that the mount and your computer disagree, it shows them side
   by side. Choose **Keep this computer's value** for each row, as long as your
   computer's clock and saved location are correct. Then press
   **Apply and continue**.

**Expect a large time difference.** The board has no lasting clock, and it
restarts every time you connect. It wakes up thinking the date is 1 January 2021,
even if it stayed powered.

**Polaris HA may keep showing a difference.** That is also normal. The value is
sent to the board once, but can't be confirmed by reading it back.

When the dialog closes, check the following:

- The **Connected** indicator at the top is lit.
- The Lat and Lon in the Location panel are your location.
- In the Time panel, the Local and UTC times are correct. These come from your
  computer, so make sure its clock and time zone are right.

Tracking is off at this point: the board starts tracking by itself when it
restarts, and the app switches it off right after connecting. To change this,
see **Start tracking upon connection** in App settings.

### Step 4: Set the Home position

> **You must do this after every connection, even if the mount has not moved.**
> The board restarts when you connect and then assumes it is at home, wherever it
> really is. Its DEC limits are measured from that position, so a mount that
> skips this step can drive the camera into itself.
>
> Until you finish this step, an amber message reads
> **Jog to the home marks, then Set Home**, and the Slew!, Home, Park and
> Calibrate controls are unavailable.

Home is a position of the mount's mechanics, and has nothing to do with where
the sky is:

- **RA:** the home mark in the middle of the RA ring lines up with the indicator
  on the RA motor mount.
- **DEC:** the two sprockets of the DEC wheel line up with the RA ring, so that
  the DEC assembly sits at 90° to the RA ring.

1. If the **Tracking** button is lit, hold it for 3 seconds to turn tracking off.
   This stops the RA ring creeping while you line it up. If you turned off
   **Keep tracking as it was after a move**, tracking will come back after each
   jog. In that case, hold **Set Home** (3 seconds) promptly once the marks line up.
2. Pick a jog speed with the **Rate** buttons. **1** is the slowest and **5** the
   fastest. Start low, especially near the marks.
3. Press and hold the arrows on the Jog pad until both marks line up. The arrow
   keys on your keyboard do the same thing. The mount moves only while you hold
   the button or key down.
4. Hold **Set Home** for 3 seconds.

After a couple of seconds the amber message disappears and **Slew!** becomes
available.

### Step 5: Set or check the DEC limits

The DEC limits stop the mount from turning so far that the camera hits the mount.
They are stored on the board, so once they are right you only need to check them.
Check them with the camera mounted the way you will use it, because a bigger
camera or lens may need tighter limits.

1. Press **Board settings** and find the **Site, Time & Park** panel.
2. Read the **DEC Limits (from home)** row.

Limits are measured in degrees from the home position. A positive number moves
away from the pole toward the equator. A negative number goes the other way,
past the pole. As you type a value, the line below the box shows which declination
it corresponds to.

If you need to change a limit, there are two ways.

**Move to the limit (best the first time):**

1. Go back to the dashboard with **Back to control panel**, and pick Rate **1** or
   **2**.
2. Jog DEC slowly until the camera is close to touching anything, then back off a
   little. Watch the mount closely, and let go at once if anything looks tight.
3. Look at **DEC Stepper** in the Telemetry panel. A positive number means this is
   your upper limit, and a negative number means it is your lower limit.
4. In Board settings, press **Use Current** on the matching row, and confirm.
5. Repeat in the other direction, then jog back to the home marks.

**Type the value:** enter the number in **Set DEC Upper Limit** or
**Set DEC Lower Limit**, check the line below it, press **Set**, and confirm.

**Clear** puts that limit back to the firmware's default.

> **Slew! does not warn you about the limits.** Before every slew, look at the
> Mount Position chart on the dashboard. The bold cross is your target, and the
> cross-hatched area is sky the mount cannot reach. Do not slew to a target in the
> hatched area.

### Step 6: Polar align precisely

This is the most important step for sharp stars. Both methods in the app use the
OAG camera, and plate solving also works with a DSLR on Linux or macOS (see
[With a DSLR](#with-a-dslr-instead-of-the-oag-linux-and-macos) below). Start with plate
solving: it measures both errors in about a minute.
The drift check is slower and measures one error per run, but it is an
independent check.

Press **Polar Align** on the dashboard to open the page. Moving the mount here
does not affect Set Home, but do not disconnect.

#### Method A: Plate solving (needs an OAG camera or a DSLR)

The app takes three pictures with the RA axis in different positions, and
calculates where the mount's axis really points.

1. Press **Plate Solve**.
2. In the Camera panel, select your camera under **Device**, and press
   **Connect**. The live preview starts by itself. (With a DSLR, read
   [With a DSLR](#with-a-dslr-instead-of-the-oag-linux-and-macos) first.)
3. Using the Jog pad, move DEC about 30° away from the pole, so that the dashboard's
   Current Position reads a Dec of around +60°. Near the pole the three pictures
   would be too close together to use.
4. Check that this part of the sky is clear, and that the mount can turn 60° in RA
   with no cable caught.
5. Turn off **Auto**, and adjust exposure and gain until you can see stars. Start
   with an exposure of about 1 second. A preview labelled
   `[FLAT — check exposure]` shows no usable detail.
6. Check **Pixel scale**. It shows the value the solver will expect and where it
   comes from: the OAG optics at 1920 × 1080 (3.29″/px), a scale measured by an
   earlier solve, or "not known yet" at a smaller resolution, in which case the
   first solve measures it (slower). Nothing to set. Leave the other settings
   as they are.
7. Press **Start 3-point run**, and wait. The three points fill in as it goes.
   **Abort** cancels the run.
8. Read the **altitude** and **azimuth** lines of the result (in the Result box at
   the bottom of the Plate Solve panel), and make the corrections on the mount.
   A is the rear corner (away from the pole), B and C the two front corners.
   - **Altitude:** turn the M14 nut on A by the turns shown, **CW** (clockwise:
     raises A, lowers the axis) or **CCW** (counterclockwise: lowers A, raises
     the axis).
   - **Azimuth:** move the two front feet B and C sideways by the mm shown, **E**
     or **W**, pivoting the whole mount around A.

   These directions were confirmed on a real mount in the northern hemisphere:
   four runs took the error from 8° to 0.03°. Expect a few runs, each with
   smaller corrections.
9. Press **Start 3-point run** again, and repeat until the `total` error is small.

Two cautions about these numbers:

- **The directions are confirmed for the northern hemisphere only.** In the
  southern hemisphere, make a small move first, run again, and see whether the
  error got smaller. If it got bigger, go the other way, and remember that
  direction.
- **The turn count and the distance are estimates.** They assume the standard
  mount dimensions. Running again tells you how far you really are.

Make sure the front stays level as you make these adjustments.

#### With a DSLR instead of the OAG (Linux and macOS)

The 3-point run works the same with a DSLR on a lens, for example the camera
you take your pictures with. The app takes one picture per point instead of
watching a live preview. Linux and macOS (on macOS, only when running the
app from source for now: the `.dmg` doesn't carry the camera libraries yet).

On a Mac:

- Install the camera libraries with Homebrew:
  `brew install libgphoto2 libraw`. The Device list says what is missing.
- macOS's camera service (behind Image Capture and Photos) takes a camera as
  soon as it is plugged in, and **Connect** then says the camera is busy.
  Quit Image Capture and Photos, and in Image Capture set this camera to open
  **No application**. If it is still busy, press **Free the camera**: it stops
  that service (macOS restarts it on its own) and connects again.

Before the night:

- The app needs **libgphoto2**, which most Linux desktops already have. If it
  is missing, the Device list says what to install (Debian and Ubuntu:
  `sudo apt install libgphoto2-6t64`, or `libgphoto2-6` on older releases).
- Set the camera's mode dial to **M** (manual), the lens to **MF** (manual
  focus) and focus it on a bright star or a distant light. A camera on
  autofocus may refuse to take a picture in the dark. Turn off the camera's
  auto power-off, or it falls asleep between pictures.

On the night:

1. Plug the camera into the computer and turn it on. If the file manager
   shows it as a drive, eject it there: while the file manager holds the
   camera, **Connect** says another program has it.
2. In the Camera panel, select the camera (`<model> (DSLR)`) under **Device**
   and press **Connect**.
3. The first time, the app offers to download the wide-field index files
   (1.4 MB): a DSLR sees a much wider sky than the OAG. Accept.
4. Choose **ISO** and **Shutter speed**. Start with ISO 1600 and 2 s on a 50 mm
   lens. Press **Take a picture** to check that stars show.
5. **Lens focal length**: leave it on "from the lens" when the lens reports
   its focal length (most autofocus lenses do). For a manual lens, enter it:
   otherwise the first solve has to measure the pixel scale, which is slower.
   The **Pixel scale** line shows what the solver will expect. If a solve
   measures a scale more than 10 % away from it, the app says **Lens settings
   look wrong** and gives the focal length that would match: check the value
   you entered (or enter one, for an adapted lens that reports a wrong one).
6. Carry on from step 3 of Method A. **Plate solve** under the picture solves
   the last picture; **Take a picture** takes a new one.

While it is connected, the app sets the camera to keep pictures in its memory,
not on the card. **Picture format** chooses RAW or JPEG, whatever the camera
is set to. Keep **RAW (recommended)**: the solver finds fainter stars in it.
JPEG is about a second faster per picture. RAW pictures are read with LibRaw
(`sudo apt install libraw23t64`, Fedora: `sudo dnf install LibRaw`), and the
line under the picture says **RAW**. Without LibRaw the Camera panel says so,
RAW is greyed out, and the camera takes JPEGs. **Disconnect** puts the
camera's own settings back. Disconnect before you start your exposures with your usual camera
software, which can't reach the camera while the app holds it.

The drift check (Method B) and the setup wizard's **Check the tracking** need
the OAG camera: with a DSLR they would take a picture every 10 seconds.

#### Method B: Drift check (with the OAG camera)

The mount tracks a star field for a few minutes while the app solves a frame
every 10 seconds. If the mount's axis isn't on the pole, the field slowly drifts
north or south, and the speed of that drift gives the error. Northern hemisphere
only, for now.

The setup wizard's **Check the tracking** step is the same run, with the
GOTO done for you.

1. Press **Drift**. Connect the camera as for plate solving.
2. Jog or slew to a star field near the **meridian** (due south) and near the
   celestial equator (Dec within ±15°). **Pointing** should read "measures the
   azimuth error and the tracking rate".
3. Pick a duration and press **Start drift check**. Each duration button's
   tooltip gives the precision to expect: **5m** measures the azimuth to about
   ±0.7′. The plot fills in as it goes (dots: Dec, squares: east), and in the
   live preview a cross marks where the image centre was at the start.
   **Stop** ends the run early and keeps what it measured.
4. Read the **Result**, one line per check, marked ✓ (good), ~ (fair) or ✗
   (redo):
   - **Polar alignment**, with the **azimuth** error and how far to move B and
     C, **E** or **W**. The **altitude** comes from your last 3-point run, if
     you made one.
   - **Tracking rate**: how fast or slow the RA axis turns, in %. Above about
     0.05 %, the **speed factor** line gives the value that would cancel it.
     The app doesn't change it for you.
   - **Frame scatter**, **Jumps** (a sudden step: belt slip, a snagged cable),
     and **Periodic error** if the run was long enough to see it.
   - **Trail per exposure** and **Field rotation**: what the main camera would
     see from this drift.
5. For the altitude without a 3-point run, go low in the **east** (hour angle
   around −4 h, at least 20° up). **Pointing** should read "measures the
   altitude error". Run again: the two runs are combined, and the result gives
   the turns of nut A, **CW** or **CCW**.
6. Repeat until the errors are small. For a small error, run longer: the drift is
   slow (about 0.26″/min per arcminute of error on the meridian).

![Polar Align page in Drift mode: the solved guider frame with star names and
the RA/Dec grid, the Drift Check panel with its duration buttons, the drift
plot and the result](img/drift.png)

> *Not yet tested on a real mount.*

### Step 7: Fit, frame and focus the main camera

1. If it isn't already on, attach the main camera, pointing along the rail as
   closely as you can.
2. Check that no cable can snag as the mount turns.
3. Focus on a bright star, using your camera software.

If adding the camera changes what the mount can reach, go back to step 5.

### Step 8: Sync on a first star

Don't count on the first slew being accurate: the board's sense of where the sky
is can be far off until you have told it what it's looking at. Tell it now, by
pointing at a known star by hand.

> *Not yet tested on a real mount.*

1. On the dashboard, press **Choose Target…**, pick a bright star you can recognize
   in the sky, and press **Select**. Stars below the horizon are struck through, and
   stars less than 15° above it are greyed out. Do **not** press **Slew!** yet.
2. Using the Jog pad, point the mount at that star by eye. Start with a high Rate.
3. Center the star in your main camera's live view, using a low Rate.
4. Press **Calibrate →**.
5. Check that Current Position now shows the star's coordinates, matching the
   target.
6. Test it: choose another bright star close by, check it on the chart, and press
   **Slew!**. It should land near the star. Stay ready to press **Stop** or Space.

If the test slew heads somewhere unexpected, press **Stop**, and repeat this step
with a closer star.

### Step 9: Go to your target and start tracking

1. Press **Choose Target…**, or type the RA and Dec into Target Coordinates.
2. Look at the Mount Position chart: the target must be outside the hatched area.
3. Press **Slew!** (or S on the keyboard) and watch the mount move. It will not
   always take the short way round. Near the limits, about 5 to 7 hours from the
   meridian, it may swing almost 180° in RA and flip DEC to reach a target that's
   only slightly further along. This is normal, but it is a good moment to look at
   your cables.
4. Take a test shot, and center the target using the Jog pad at Rate **1** or **2**.
5. Once the target is centered, press **Calibrate →**. Target Coordinates still
   hold the object you slewed to, so this tells the board it is now exactly on it.
6. Check that the **Tracking** button is lit and the **SIDEREAL** badge shows at
   the top right. If not, press **Tracking** once.

#### Check the pointing (with the OAG camera or a DSLR)

The board only counts motor steps. If a belt or pulley slips, Current Position
keeps showing where the mount thinks it points, not where it does. The
**Position Check** panel, under Current Position, checks it with a plate solve.
It is greyed out until the camera (OAG or DSLR) and the mount are connected, Home is set
and the index files are there.

1. Right after step 8 or 9, press **Check reported position (plate solve)**. The
   first check after Set Home or a sync is the *reference*: a healthy mount is
   already a little off (up to about 1°), and the reference records that.
2. Check again later, for example after each GOTO. Switch on **Auto-check after
   GOTO** to have it done for you. Each result shows the time, the error in RA
   and Dec, and how much it changed since the reference:
   - green: within the usual margin;
   - amber: larger than usual: check again, and look at the belt it names if it
     grows;
   - red: the belt or pulley on the named axis has probably slipped.
3. After a red result, check the belts. Then press **Sync to solve** to give the
   board the solved position, or redo Set Home and step 8.

### Step 10: Take your pictures

Start your exposures with your usual camera software. While it runs:

- **Do not disconnect.** Reconnecting restarts the board, so you would have to go
  back to the home marks and redo steps 3, 4 and 8.
- Watch the Sun / Moon panel for dawn and moonrise. The Tracking Session panel shows
  how long the mount has been tracking.
- A single click can't stop a session by accident: stopping **Tracking** and
  **Disconnect** each take a 3-second press. The button fills up while you hold
  it; let go early to cancel.

### Step 11: End the session

1. Finish your last exposure.
2. Press **Park** on the Jog pad, and wait for the mount to stop moving.
3. If **Tracking** is still lit, hold it for 3 seconds.
4. Hold **Disconnect** for 3 seconds.
5. Turn off the power, then cover or pack up the mount.

## Optional: Check your steps per degree

If stars drift steadily or GOTOs consistently fall short or overshoot, your
calibration may be off. There are two ways to check it.

### By measurement

This is the method from the OAT wiki. It needs no camera, only the marks on
the mount: the +1 h mark on the RA ring, and the struts on the DEC axis.

> *Not yet tested on a real mount.*

1. Jog to the home marks and press **Set Home**. Open **Board settings** and find
   **Steps / Degree by measurement** in the Calibration panel.
2. Pick **RA** (15°: Home to the +1 h mark) or **DEC** (−45°: Home to the next
   strut, down). Press **Start here**. This also turns tracking off, so it
   can't turn the RA axis behind the count.
3. Hold **Move +** or **Move −**; the mount moves only while you hold it. Use a
   fast **Rate** first, then rate 1 or 2 to stop exactly on the mark.
4. Read **Measured**: the steps the board counted divided by the angle, with
   the % change from the current value. Above 1%, check the configuration
   (pulley teeth, microstepping, driver) instead of calibrating. Otherwise
   press **Apply**. This changes a value stored on the board.

### With the OAG camera

This doesn't need precise polar alignment.

> *Not yet tested on a real mount.*

1. Open **Polar Align**, press **Step Calibration**, and connect the camera.
2. For RA, point near the celestial equator first: the app refuses beyond
   Dec ±60°, and a polar-alignment error weighs more the higher you point. DEC
   can be measured anywhere.
3. Set **Jog steps** so that the field moves a couple of degrees (the default,
   2000, is a reasonable start), press **Calibrate RA** or **Calibrate DEC**, and
   wait. The app keeps tracking on during the run, and turns it back off
   afterwards if it was off.
4. Compare **Current** with **Measured**. If you trust the result, press **Apply**.
   Above 1 %, check the configuration (pulley teeth, microstepping, driver)
   rather than calibrating it away.
   This changes a value stored on the board.

## Quick checklist

1. Rear foot south. Line up with a compass. Tilt to your latitude.
2. Level side to side with the two front screws.
3. Power, USB, **Connect**. Keep the computer's time and location.
4. Jog to the home marks, then **Set Home**.
5. Check the DEC limits.
6. Polar align: Plate Solve, then Drift to check it.
7. Fit, frame and focus the main camera.
8. Jog to a bright star, center it, **Calibrate →**.
9. Check the chart, **Slew!**, center, confirm **Tracking** is on.
10. Take pictures. Do not disconnect.
11. **Park**, Tracking off, **Disconnect**, power off.

## Troubleshooting

| What you see | What to do |
|---|---|
| **Slew!** is greyed out, or a message says it is blocked until Set Home | The mount needs step 4. This comes back after every connection. |
| The amber home message came back during a session | The mount disconnected or was reconnected. Jog to the home marks and press **Set Home**, then redo step 8. Your polar alignment is still good if the mount was not moved. |
| Your mount isn't in the Connect list | Check the USB cable, and press **Rescan**. On Linux, your user must be allowed to use serial ports. See the [installation instructions](https://framagit.org/openastrotracker_stuff/oatcontrol_xplatform/-/blob/main/README.md#linux). |
| Connection fails, or values look wrong right after connecting | Check the mount's power supply. A weak supply can make the board much slower to start. Disconnect, then try again. |
| A large time difference appears at every connect | This is normal. See step 3. |
| Polaris HA still differs after applying | This is normal. Press **Continue anyway** when it is offered. |
| The Sidereal (onboard) time doesn't match Sidereal (true) | This is a known problem with the board's own calculation. The app uses Sidereal (true) for its chart. |
| Polaris HA (onboard) is a few minutes off Polaris HA (true) | The board uses a simpler position for Polaris. Use Polaris HA (true). |
| The preview is black or white, or shows `[FLAT — check exposure]` | Change exposure and gain. A completely flat picture can mean the sensor is saturated. |
| A solve fails | Check that you can see stars in focus, that the sky is clear, and that the sky is in the index files' range. A solve that finds nothing is already retried by itself, without the mount position and then without the pixel scale. For a camera or lens the app can't measure, set the pixel scale in **App settings**. If the message ends with "within the … s limit" and the computer is slow (a Raspberry Pi), raise **Time limit** in App settings › Plate solving. |
| The result says the points are too close | Jog further from the pole (step 6), or increase **RA step between points**. |
| Plate solving says it needs index files | Press **Download index files**, or use **Change…** (in the Plate Solve panel or App settings) to point it at a folder with your own copy. |
| Steps per degree or DEC limits suddenly look like defaults | A factory reset puts the firmware's defaults back. Set your own values again (step 5 and Board settings → Calibration). |
| Targets land off-center, more and more through the night | A belt or pulley may be slipping. Use the Position Check (step 9) to see which axis. |
| The mount is moving when it shouldn't be | Press **Stop**, or Space on the dashboard. |

## Keyboard shortcuts

These work on the dashboard, unless you are typing in a field. Press Enter or Esc
to leave a field.

| Key | Action |
|---|---|
| Arrow keys | Jog while held down |
| Space | Stop |
| C | Connect, or Disconnect (hold for 3 seconds) |
| B | Board settings |
| Alt+A | App settings |
| S | Slew! |

## See also

- [OpenAstroTech wiki: Usage](https://wiki.openastrotech.com/en/OpenAstroTracker/Usage),
  including photos of the home position
- [OpenAstroTech wiki: Polar Alignment](https://wiki.openastrotech.com/Knowledge/PolarAlignment)
- [Keyboard shortcuts in detail](https://framagit.org/openastrotracker_stuff/oatcontrol_xplatform/-/blob/main/coat_ui/desktop/KEYBOARD.md)
