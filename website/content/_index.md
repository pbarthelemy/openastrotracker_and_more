---
title: Home
---

## OpenAstroTracker stuff

Open-source tools for the [OpenAstroTracker](https://openastrotech.com/) (OAT)
mount and for small astrophotography setups. They run on Linux, macOS and
Android, and most of them also run on Windows.

## OATcontrol: a simple OpenAstro

|oatcontrol_xplatform|version|files|comments|
|---|---|---|---|
|macOS (Apple silicon)|0.0.6|||
|Linux |0.0.6|[AppImage 0.0.6](https://github.com/pbarthelemy/openastrotracker_and_more/releases/download/0.0.6/OpenAstroTracker-0.0.6-x86_64.AppImage),[.deb 0.0.6](https://github.com/pbarthelemy/openastrotracker_and_more/releases/download/0.0.6/coat-ui-desktop_0.0.6_amd64.deb),[.rpm 0.0.6](https://github.com/pbarthelemy/openastrotracker_and_more/releases/download/0.0.6/coat-ui-desktop-0.0.6-1.x86_64.rpm)|tested on Linux Mint 22.3 - Cinnamon 64-bit |
|Android|0.0.6|[.apk (sideload)](https://github.com/pbarthelemy/openastrotracker_and_more/releases/download/0.0.6/oatcontrol-0.0.6-release.apk)||
|Windows|0.0.6|[setup](https://github.com/pbarthelemy/openastrotracker_and_more/releases/download/0.0.6/OpenAstroTracker-0.0.6-windows-x64-setup.exe), [portable .zip](https://github.com/pbarthelemy/openastrotracker_and_more/releases/download/0.0.6/OpenAstroTracker-0.0.6-windows-x64-portable.zip)|

|platform|version|comments|
|---|---|---|
|Windows|0.0.6|[SDK .zip](https://github.com/pbarthelemy/openastrotracker_and_more/releases/download/0.0.6/coat-core-sdk-0.0.6-windows-x64.zip)|
|Linux|0.0.6|[SDK tar.gz](https://github.com/pbarthelemy/openastrotracker_and_more/releases/download/0.0.6/coat-core-sdk-0.0.6-linux-x86_64.tar.gz)|
|Android|0.0.6|[SDK .aar](https://github.com/pbarthelemy/openastrotracker_and_more/releases/download/0.0.6/coat-board-0.0.6-release.aar)|

These are independent side projects, not official OpenAstroTech software.
All the source code is on Framagit, in the
[openastrotracker_stuff](https://framagit.org/openastrotracker_stuff) group.

[![The desktop app, Dark theme](https://framagit.org/openastrotracker_stuff/oatcontrol_xplatform/-/raw/main/user_docs/img/mainscreen.png)](https://framagit.org/openastrotracker_stuff/oatcontrol_xplatform)

## Mount control

### [oatcontrol_xplatform](https://framagit.org/openastrotracker_stuff/oatcontrol_xplatform)

Desktop (PySide6) and Android apps for testing an OAT mount and running
simple astrophotography sessions. They are a cross-platform cousin of the
official [OATControl](https://github.com/OpenAstroTech/OpenAstroTracker-Desktop),
not a replacement for it or for KStars/Ekos. They also connect to the
OpenAstroGuider, help with polar alignment (plate solving and a drift check),
and show the sky. Start here if you want an app to use.

### [coat_lib](https://framagit.org/openastrotracker_stuff/coat_lib)

The libraries behind those apps, under the LGPL so you can build your own
front-end:

- **coat_core**: a small, portable C11 library that drives an OAT over its
  serial protocol (Meade LX200 plus the OAT extensions), with a simulated
  mount for testing without hardware, and a command-line REPL (`coat_repl`).
- **Bindings** for Python (with an asyncio API), Lua 5.4 and Android (Kotlin).
- **coat_utils**: OpenAstroGuider capture, polar alignment and plate solving,
  and Sun/Moon ephemeris.

Prebuilt SDK packages (`.deb`, `.rpm`, `.tar.gz`, macOS and Windows) are
attached to the releases.

### [oatcontrol_py](https://framagit.org/openastrotracker_stuff/oatcontrol_py)

The original pure-Python terminal UI (Textual) for the OAT over USB serial.
It still works, needs only `pyserial` and `textual`, and has a simulated
mount (`oatctl --mock`). New features go to oatcontrol_xplatform first.

## Cameras

### [indi-openastroguider](https://framagit.org/openastrotracker_stuff/indi-openastroguider)

An INDI driver for the OpenAstroGuider (OAG) guide camera, so it appears as
`OpenAstroGuider` in KStars/Ekos and PHD2 without setting up the generic
V4L2 driver by hand. It supports exposures longer than the 500 ms UVC limit
and the standard gain property. Status: proof of concept, Linux only.

### [basic_dslr_capture](https://framagit.org/openastrotracker_stuff/basic_dslr_capture)

A simple remote for a DSLR or mirrorless camera over USB (libgphoto2 or
Canon EDSDK): live preview, ISO, shutter, aperture and focus, capture, and
save with renaming. It runs on macOS, Linux and Windows (Canon only on
Windows). For the field, a headless bridge runs on a Raspberry Pi and an
Android app drives it over Bluetooth.

## Raspberry Pi

### [astroberry_wifi](https://framagit.org/openastrotracker_stuff/astroberry_wifi)

A terminal tool for Astroberry on a Raspberry Pi 4 or 5. It adds internet
access through a USB WiFi dongle while the Pi's own access point keeps
running, and manages everything over SSH. A version without the `dialog`
library works on a stock Astroberry.

## Contributing

Bug reports, questions and merge requests are welcome in each project's
issue tracker on Framagit. Some of the code and documentation was written
with AI assistance; each project says so where it applies.
