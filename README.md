<p align="center">
  <img src="icon.png" width="120" alt="ME-1 Offline Editor">
</p>

<h1 align="center">ME-1 Offline Editor</h1>

<p align="center">
  Free offline editor and 1:1 emulator for the Allen &amp; Heath ME-1 personal mixer.
</p>

<p align="center">
  Build your monitor mixes on a computer, see exactly what the musician will see, then carry them to the stage on a USB stick.
</p>

---

> Unofficial tool. Not affiliated with, or endorsed by, Allen &amp; Heath.

## Download

Get the installer for your system from the [**Releases**](https://github.com/MacLak01/ME-1-Offline-Editor/releases/latest) page.

| System | Installer |
| --- | --- |
| Windows | `.msi` or `.exe` |
| macOS | `.dmg` |
| Linux | `.AppImage` or `.deb` |

The app updates itself: on start it checks for a new version and asks before installing.

**First launch**

- **macOS:** the first run is blocked as "unidentified developer". Open System Settings, go to Privacy &amp; Security, scroll to the note about the app and click Open Anyway, then confirm. (On older macOS, right clicking the app and choosing Open also works.) The app is free and is not signed with a paid Apple certificate.
- **Windows:** SmartScreen may warn. Click More info, then Run anyway.

## What it is

A faithful virtual ME-1: the same front panel, 128x64 OLED display, keys, encoder and menus as the hardware. Everything works the way it does on the device, so you can prepare a whole show without the mixer in front of you and hand a finished config to the band before soundcheck.

## Features

- 1:1 emulator of the ME-1 panel, OLED display and full menu system
- Opens and saves `.ME1` configurations (USB folder `ME1CFG`) and presets (folder `ME-1PST`), byte for byte
- Console source list: name the inputs coming from your desk, mark stereo pairs and what is sent to the ME-1 (kept in the app, never written into the device file)
- Levels, EQ, limiter and groups that match the device's own steps
- Works offline. No account and nothing to set up; the only network use is checking this repository for updates on start.

## How it works

1. Build or open a configuration in the editor.
2. Save it as a `.ME1` file onto a USB stick (configs in `ME1CFG`, presets in `ME-1PST`).
3. Plug the stick into the ME-1 and recall it.

## Updates

Signed automatic updates. The app checks this repository on start, verifies the update's cryptographic signature, and asks before installing. You can also download any version manually from Releases.

## Support

The app is free and always will be. If it saves you time, you can leave a tip here: [buy me a coffee](https://cuplink.to/jm-m-akustik). It is voluntary and never unlocks anything.

## Report a bug

Open an issue on the [Issues](https://github.com/MacLak01/ME-1-Offline-Editor/issues) page. Please include your system, the app version (Options > About) and the ME-1 firmware version.

## License

Freeware. Free to use; modification, reverse engineering and resale are not allowed. See [LICENSE.txt](LICENSE.txt).

Copyright (c) 2026 JM and M-Akustik.
