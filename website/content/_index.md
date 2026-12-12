---
title: Home
---

## OpenAstrophoto stuff

This is the home page for a set of various utilities I wrote to support my beginnings in astrophotography.

|Utility&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;||
|---|---|
|**oatcontrol_xplatform**|an OATcontrol-like app for macOS, Linux and Android|
|**libcoat**|a generic SDK to control the the OAT mount using the USB LX200 protocol.<br/>Use to build your own application, like oatcontrol_xplatform|
|**basic_dslr_capture**|a app to control a DSLR with USB.<br/>It uses the official EDSDK for Canon camera and the generic libgphoto2 for other makes|
|**astroberry_wifi**|support of the wifi USB dongle for astroberry.<br/>Use it to access internet while using the onboard wifi to connect to the astroberry.<br/>Avoid using a portable router|
|oatcontrol_py|An unmaintained pure Python version of _oatcontrol_xplatform_ <br/>(pySerial, Textual, tkinter)|

These are independent side projects, not official OpenAstroTech software.
All the source code is on Framagit, in the
[openastrotracker_stuff](https://framagit.org/openastrotracker_stuff) group.

## 🔭 OATcontrol: a simple OpenAstroTech mounts control app (almost a non-Windows OATcontrol)

caveat emptor : This a preview version, a work-in-progress... no garantee it works ...

|oatcontrol_xplatform|version|files|comments|
|---|---|---|---|
|README.md||[README.md](https://framagit.org/openastrotracker_stuff/oatcontrol_xplatform/-/blob/main/README.md?ref_type=heads)|
|macOS (Apple silicon)|0.0.6|[.dmg](https://github.com/pbarthelemy/openastrotracker_and_more/releases/download/0.0.6/OpenAstroTracker-0.0.6-macos-arm64.dmg)|tested Appe Silicon only|
|Linux |0.0.6|[AppImage](https://github.com/pbarthelemy/openastrotracker_and_more/releases/download/0.0.6/OpenAstroTracker-0.0.6-x86_64.AppImage),[.deb](https://github.com/pbarthelemy/openastrotracker_and_more/releases/download/0.0.6/coat-ui-desktop_0.0.6_amd64.deb),[.rpm](https://github.com/pbarthelemy/openastrotracker_and_more/releases/download/0.0.6/coat-ui-desktop-0.0.6-1.x86_64.rpm)|tested on Linux Mint 22.3|
|Android|0.0.6|[.apk (sideload)](https://github.com/pbarthelemy/openastrotracker_and_more/releases/download/0.0.6/oatcontrol-0.0.6-release.apk)||
|Windows|0.0.6|[setup](https://github.com/pbarthelemy/openastrotracker_and_more/releases/download/0.0.6/OpenAstroTracker-0.0.6-windows-x64-setup.exe), [portable .zip](https://github.com/pbarthelemy/openastrotracker_and_more/releases/download/0.0.6/OpenAstroTracker-0.0.6-windows-x64-portable.zip)||

User guides:

- [Setting up your OpenAstroTracker with the desktop app](docs/setup-mount-desktop/): from carrying the mount outside to your first exposures
- [The setup wizard (desktop app)](docs/setup-wizard-desktop/): each wizard step, with screenshots

source code (gitlab repo): [oatcontrol_xplatform on framagit.org](https://framagit.org/openastrotracker_stuff/oatcontrol_xplatform)

- It can be seen as a cross-platfrom equivalent of the [OATControl](https://github.com/OpenAstroTech/OpenAstroTracker-Desktop) from OpenAstroTech
- It is not a like for like, drop-in replacement of OATcontrol
- It works on macOS, Linux and Android (and Windows too)
- It is aimed at beginners, it is not meant to another full-fledged kStars/Ekos
- What is missing compared to OATcontrol:
  - astroguiding 
  - connection via ASCOM (or INDI)
  - support for all accesories (I do no have autoPA, autoHome, etc. to test)
  - the ability to flash the firmware
  - years of tests and fine-tuning
  - many more...
- What is added compared to OATcontrol:
  - a step-by-step wizard to help beginners
  - aided manual PA ("turn the rear screw 1.5 turn clockwise", "pivot the mount 5mm East")  
  - plate solving (when using the OAG)
  - It is very early in development: there are still probably plenty of stupid bugs (most noticably, I can not test the installation of the packages on "clean" machines)

[![The desktop app, Dark theme](https://framagit.org/openastrotracker_stuff/oatcontrol_xplatform/-/raw/main/user_docs/img/mainscreen.png)](https://framagit.org/openastrotracker_stuff/oatcontrol_xplatform)

### 📟 [coat_lib](https://framagit.org/openastrotracker_stuff/coat_lib)

You want to write an application to control OpenAStroTech mounts using the LX200 protocol over USB (not via INDI nor ASCOM)?

This generic library is an option. it is written in C, so it will be easy to use it in any language, depending of you UI framework of choice. Python, Lua and FreePascal bindings are included to help you (or your AI) write new ones. Basic examples are also provided.

|platform|version|comments|
|---|---|---|
|README.md||[README.md](https://framagit.org/openastrotracker_stuff/coat_lib/-/blob/main/README.md?ref_type=heads)|
|Windows|0.0.6|[SDK .zip](https://github.com/pbarthelemy/openastrotracker_and_more/releases/download/0.0.6/coat-core-sdk-0.0.6-windows-x64.zip)|
|Linux|0.0.6|[SDK tar.gz](https://github.com/pbarthelemy/openastrotracker_and_more/releases/download/0.0.6/coat-core-sdk-0.0.6-linux-x86_64.tar.gz)|
|Android|0.0.6|[SDK .aar](https://github.com/pbarthelemy/openastrotracker_and_more/releases/download/0.0.6/coat-board-0.0.6-release.aar)|

The libraries behind those apps, under the LGPL so you can build your own
front-end:

- **coat_core**: a small, portable C11 library that drives an OAT over its
  serial protocol (Meade LX200 plus the OAT extensions), with a simulated
  mount for testing without hardware, and a command-line REPL (`coat_repl`).
- **Bindings** for Python (with an asyncio API), Lua 5.4 and Android (Kotlin).
- **coat_utils**: OpenAstroGuider capture, polar alignment and plate solving,
  and Sun/Moon ephemeris.


### [oatcontrol_py](https://framagit.org/openastrotracker_stuff/oatcontrol_py)

The original, unmaintained, pure-Python UI (Textual, tkinter) for the OAT over USB serial.
It still works, needs only `pyserial` and `textual`, and has a simulated
mount (`oatctl --mock`). New features go to oatcontrol_xplatform first.

## Cameras

### [indi-openastroguider](https://framagit.org/openastrotracker_stuff/indi-openastroguider)

An INDI driver for the OpenAstroGuider (OAG) guide camera, so it appears as
`OpenAstroGuider` in KStars/Ekos and PHD2 without setting up the generic
V4L2 driver by hand. It supports exposures longer than the 500 ms UVC limit
and the standard gain property. Status: proof of concept, Linux only.

### 📷 [basic_dslr_capture](https://framagit.org/openastrotracker_stuff/basic_dslr_capture)

A simple remote for a DSLR or mirrorless camera over USB (libgphoto2 or
Canon EDSDK): live preview, ISO, shutter, aperture and focus, capture, and
save with renaming. It runs on macOS, Linux and Windows (Canon only on
Windows). For the field, a headless bridge runs on a Raspberry Pi and an
Android app drives it over Bluetooth.

## Raspberry Pi

### [astroberry_wifi](https://framagit.org/openastrotracker_stuff/astroberry_wifi)

A terminal tool for Astroberry on a Raspberry Pi 4 or 5. It adds internet
access through a USB WiFi dongle while the Pi's own access point keeps
running for remote access, and manages everything over SSH.


## Contributing

Bug reports, questions and merge requests are welcome in each project's
issue tracker on Framagit. Some of the code and documentation was written
with AI assistance; each project says so where it applies.
