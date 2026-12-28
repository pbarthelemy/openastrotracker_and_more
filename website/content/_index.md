---
title: Home
---

## OpenAstrophoto stuff

This is the home page for a set of various utilities I wrote to support my beginnings in astrophotography.

|Utility&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;||
|---|---|
|**oatcontrol_xplatform**|an OATcontrol-like app for macOS, Linux and Android|
|**libcoat**|a generic SDK to control the the OAT mount using the USB LX200 protocol.<br/>Use to build your own application, like oatcontrol_xplatform|
|**SCRAP - Simple Camera Remote for AstroPhoto**|a app to control a DSLR with USB.<br/>It uses the official EDSDK for Canon camera and the generic libgphoto2 for other makes|
|**astroberry_wifi**|support of the wifi USB dongle for astroberry.<br/>Use it to access internet while using the onboard wifi to connect to the astroberry.<br/>Avoid using a portable router|
|oatcontrol_py|An unmaintained pure Python version of _oatcontrol_xplatform_ <br/>(pySerial, Textual, tkinter)|

These are independent side projects, not official OpenAstroTech software.
All the source code is on Framagit, in the
[openastrotracker_stuff](https://framagit.org/openastrotracker_stuff) group.

## 🔭 OATcontrol: a simple OpenAstroTech mounts control app (almost a non-Windows OATcontrol)

caveat emptor : This a preview version, a work-in-progress... no garantee it works ...

This is a Linux, MacOS and Android front-end for OpenAstroTech monts, focused (but not limited) on the OpenAstroTracker and beginners. It is aimed at replacing kStars/Ekos.

|oatcontrol_xplatform|version|files|comments|
|---|---|---|---|
|README.md||[README.md](https://framagit.org/openastrotracker_stuff/oatcontrol_xplatform/-/blob/main/README.md?ref_type=heads)|
|macOS (Apple silicon)|0.0.10|[.dmg](https://github.com/pbarthelemy/openastrotracker_and_more/releases/download/0.0.10/OpenAstroTracker-0.0.10-macos-arm64.dmg)|tested Appe Silicon only|
|Linux |0.0.10|[AppImage](https://github.com/pbarthelemy/openastrotracker_and_more/releases/download/0.0.10/OpenAstroTracker-0.0.10-x86_64.AppImage),[.deb](https://github.com/pbarthelemy/openastrotracker_and_more/releases/download/0.0.10/coat-ui-desktop_0.0.10_amd64.deb),[.rpm](https://github.com/pbarthelemy/openastrotracker_and_more/releases/download/0.0.10/coat-ui-desktop-0.0.10-1.x86_64.rpm)|tested on Linux Mint 22.3|
|Android|0.0.10|[.apk (sideload)](https://github.com/pbarthelemy/openastrotracker_and_more/releases/download/0.0.10/oatcontrol-0.0.10-release.apk)||
|Windows|0.0.10|[setup](https://github.com/pbarthelemy/openastrotracker_and_more/releases/download/0.0.10/OpenAstroTracker-0.0.10-windows-x64-setup.exe), [portable .zip](https://github.com/pbarthelemy/openastrotracker_and_more/releases/download/0.0.10/OpenAstroTracker-0.0.10-windows-x64-portable.zip)||

User guides (version 0.0.10):

{{< guide-cards >}}

source code (gitlab repo): [oatcontrol_xplatform on framagit.org](https://framagit.org/openastrotracker_stuff/oatcontrol_xplatform)

- It can be seen as a cross-platfrom equivalent of the [OATControl](https://github.com/OpenAstroTech/OpenAstroTracker-Desktop) from OpenAstroTech
- It is not a like for like, drop-in replacement of OATcontrol
- It works on macOS, Linux and Android (and Windows too)
- It is aimed at beginners, it is not meant to another full-fledged kStars/Ekos
- What is missing compared to OATcontrol:
  - astroguiding
  - connection via ASCOM
  - support for all accesories (I do no have autoPA, autoHome, etc. to test)
  - the ability to flash the firmware
  - years of tests and fine-tuning
  - many more...
- What is added compared to OATcontrol:
  - a step-by-step wizard to help beginners
  - aided manual PA ("turn the rear screw 1.5 turn clockwise", "pivot the mount 5mm East")  
  - plate solving (when using the OAG or a DSLR)
  - It is very early in development: there are still probably plenty of stupid bugs (most noticably, I can not test the installation of the packages on "clean" machines)

[![The desktop app, Dark theme](https://framagit.org/openastrotracker_stuff/oatcontrol_xplatform/-/raw/main/user_docs/img/mainscreen.png)](https://framagit.org/openastrotracker_stuff/oatcontrol_xplatform)

### 📟 [coat_lib](https://framagit.org/openastrotracker_stuff/coat_lib)

You want to write an application to control OpenAStroTech mounts using the LX200 protocol over USB (not via INDI nor ASCOM)?

This generic library is an option for you. it is written in C, so it will be easy to use it from any language, depending on your UI framework of choice. Python, Lua and FreePascal bindings are included to help you (or your AI) write new ones. Basic examples are also provided.

|platform|version|comments|
|---|---|---|
|README.md||[README.md](https://framagit.org/openastrotracker_stuff/coat_lib/-/blob/main/README.md?ref_type=heads)|
|Windows|0.0.10|[SDK .zip](https://github.com/pbarthelemy/openastrotracker_and_more/releases/download/0.0.10/coat-core-sdk-0.0.10-windows-x64.zip)|
|Linux|0.0.10|[SDK tar.gz](https://github.com/pbarthelemy/openastrotracker_and_more/releases/download/0.0.10/coat-core-sdk-0.0.10-linux-x86_64.tar.gz)|
|macOS (Apple silicon)|0.0.10|[SDK tar.gz](https://github.com/pbarthelemy/openastrotracker_and_more/releases/download/0.0.10/coat-core-sdk-0.0.10-macos-arm64.tar.gz)|
|Android|0.0.10|[SDK .aar](https://github.com/pbarthelemy/openastrotracker_and_more/releases/download/0.0.10/coat-board-0.0.10-release.aar)|

The libraries behind those apps, under the LGPL so you can build your own
front-end:

- **coat_core**: a small, portable C11 library that drives an OAT over its
  serial protocol (Meade LX200 plus the OAT extensions), with a simulated
  mount for testing without hardware, and a command-line REPL (`coat_repl`).
- **Bindings** for Python (with an asyncio API), Lua 5.4, FreePascal/Lazarus and Android (Kotlin).
- **coat_utils**: OpenAstroGuider capture, polar alignment and plate solving,
  and Sun/Moon ephemeris.

### 🐍 [oatcontrol_py](https://framagit.org/openastrotracker_stuff/oatcontrol_py)

source code (gitlab repo): [oatcontrol_py on framagit.org](https://framagit.org/openastrotracker_stuff/oatcontrol_py)

The original, unmaintained, pure-Python UI (Textual, tkinter) for the OAT over USB serial.
It still works, needs only `pyserial` and `textual`. New features go to oatcontrol_xplatform only.

## Cameras

### 📷 [SCRAP (Simple Camera Remote for AstroPhoto)](https://framagit.org/openastrotracker_stuff/basic_dslr_capture)

source code (gitlab repo): [basic_dslr_capture on framagit.org](https://framagit.org/openastrotracker_stuff/basic_dslr_capture)

A simple remote for a DSLR or mirrorless camera over USB (libgphoto2, PTP,
Canon EDSDK, INDI): live preview, ISO, shutter, aperture and focus, capture, and
save with renaming. The only "advanced" feature is a helper for focusing with a Bahtinov filter. It runs on macOS, Linux and Windows. For the field, a headless bridge runs on a Raspberry Pi and an
Android app drives it over Bluetooth.

### 🎯 [indi-openastroguider](https://framagit.org/openastrotracker_stuff/indi-openastroguider)

source code (gitlab repo): [indi-openastroguider on framagit.org](https://framagit.org/openastrotracker_stuff/indi-openastroguider)

An INDI driver for the OpenAstroGuider (OAG) guide camera, so it appears as
`OpenAstroGuider` in KStars/Ekos and PHD2 without setting up the generic
V4L2 driver by hand. It supports exposures longer than the 500 ms UVC limit
and the standard gain property. Status: proof of concept, Linux only.


## Raspberry Pi

### 📶 [astroberry_wifi](https://framagit.org/openastrotracker_stuff/astroberry_wifi)

source code (gitlab repo): [astroberry_wifi on framagit.org](https://framagit.org/openastrotracker_stuff/astroberry_wifi)

A terminal tool for Astroberry on a Raspberry Pi 4 or 5. It adds internet
access through a USB WiFi dongle while the Pi's own access point keeps
running for remote access, and manages everything over SSH.

## Acknowledgements

- This set of projects is meant as a cross-platform equivalent of [OATControl](https://github.com/OpenAstroTech/OpenAstroTracker-Desktop/releases) created by [ClutchplateDude](https://github.com/ClutchplateDude) et al. .
  - it was used as documentation for the board commands (alongside the [MeadeProtocol.hpp](https://github.com/OpenAstroTech/OpenAstroTracker-Firmware/blob/develop/src/core/meade/MeadeProtocol.hpp) for the firmware)
  - its UI was used as a starting point for the desktop UI
- A few of the projects include the following libraries or data files:
  - Plate solving library : [StellarSolver](https://github.com/rlancaste/stellarsolver) by rlancaste et al.
  - Plate solving data : [astrometry.net](https://github.com/astrometry/astrometry.net)
  - Coordinate transformation library : [wcslib](https://www.atnf.csiro.au/computing/software/wcs/wcslib/intro.html) by the [Australia Telescope National Facility](https://www.atnf.csiro.au/)
  - JPEG decoding for DSLR pictures : [stb_image](https://github.com/nothings/stb) by Sean Barrett (public domain / MIT)
- On Linux, DSLRs are driven through [libgphoto2](http://www.gphoto.org/) (LGPL), and their RAW pictures read with [LibRaw](https://www.libraw.org/) (LGPL-2.1 or CDDL-1.0), which the app loads from the system when they are installed; neither is bundled.
  - insights on the OpenAstroGuider from [sonix_imx290 ASCOM driver](https://github.com/intercipere/sonix_imx290) by Fabian Uehleke were used.
- Special thanks to the open-source community for building the tools that made this project possible.

Please note there are other non-Windows software  available to control an OAT.
I know of [OAT_CONFIG](https://github.com/samplerax/OAT_CONFIG).
Other implementations, with much larger scope, include kStars/Ekos and several commercial applications.

## Contributing

Bug reports, questions and merge requests are welcome in each project's
issue tracker on Framagit. Some of the code and documentation was written
with AI assistance; each project says so where it applies.
