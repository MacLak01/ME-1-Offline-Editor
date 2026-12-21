<div align="center">

<img src="icon.png" width="120" alt="ME-1 Offline Editor">

# ME-1 Offline Editor

**Free offline editor and 1:1 emulator for the Allen &amp; Heath ME-1 personal mixer.**

Build your monitor mixes on a computer, see exactly what the musician will see, then carry them to the stage on a USB stick.

<p>
  <img src="https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/macOS-000000?style=for-the-badge&logo=apple&logoColor=white" alt="macOS">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux">
</p>

<p>
  <img src="https://img.shields.io/badge/license-Freeware-f59e0b?style=flat-square" alt="Freeware">
  <img src="https://img.shields.io/badge/built%20with-Tauri-24C8DB?style=flat-square&logo=tauri&logoColor=white" alt="Built with Tauri">
  <img src="https://img.shields.io/badge/updates-signed%20%26%20automatic-f59e0b?style=flat-square" alt="Signed automatic updates">
</p>

### [&#8595;&nbsp; Download the latest release &raquo;](https://github.com/MacLak01/ME-1-Offline-Editor/releases/latest)

<br>

<img src="screenshot.png" width="860" alt="ME-1 Offline Editor emulator">

</div>

---

> Unofficial tool. Not affiliated with, or endorsed by, Allen &amp; Heath.

## &#8595; Download

Grab the installer for your system from the [**Releases**](https://github.com/MacLak01/ME-1-Offline-Editor/releases/latest) page.

| System | Installer |
| :-- | :-- |
| **Windows** | `.msi` or `.exe` |
| **macOS** | `.dmg` |
| **Linux** | `.AppImage` or `.deb` |

The app updates itself: on start it checks for a new version and asks before installing.

**First launch**

- **macOS:** the first run is blocked as "unidentified developer". Open System Settings, go to Privacy &amp; Security, scroll to the note about the app and click **Open Anyway**, then confirm. (On older macOS, right clicking the app and choosing Open also works.) The app is free and is not signed with a paid Apple certificate.
- **Windows:** SmartScreen may warn. Click **More info**, then **Run anyway**.

## &#9733; What it is

A faithful virtual ME-1: the same front panel, 128&times;64 OLED display, keys, encoder and menus as the hardware. Everything behaves the way it does on the device, so you can prepare a whole show without the mixer in front of you and hand a finished config to the band before soundcheck.

## &#9881; Features

- 1:1 emulator of the ME-1 panel, OLED display and full menu system
- Opens and saves `.ME1` configurations (USB folder `ME1CFG`) and presets (folder `ME-1PST`), byte for byte
- Console source list: name the inputs from your desk, mark stereo pairs and what is sent to the ME-1 (kept in the app, never written into the device file)
- Levels, EQ, limiter and groups that match the device's own steps
- Works offline. No account and nothing to set up; the only network use is checking this repository for updates on start.

## &#9654; How it works

1. Build or open a configuration in the editor.
2. Save it as a `.ME1` file onto a USB stick (configs in `ME1CFG`, presets in `ME-1PST`).
3. Plug the stick into the ME-1 and recall it.

## &#8635; Updates

Signed automatic updates. The app checks this repository on start, verifies the update's cryptographic signature, and asks before installing. You can also download any version manually from Releases.

## &#9749; Support

The app is free and always will be. If it saves you time, you can leave a tip here: **[buy me a coffee](https://cuplink.to/jm-m-akustik)**. It is voluntary and never unlocks anything.

## &#128027; Report a bug

Open an issue on the [Issues](https://github.com/MacLak01/ME-1-Offline-Editor/issues) page. Please include your system, the app version (Options &rsaquo; About) and the ME-1 firmware version.

## &#128196; License

Freeware. Free to use; modification, reverse engineering and resale are not allowed. See [LICENSE.txt](LICENSE.txt).

<div align="center">
<sub>Copyright &copy; 2026 JM and M-Akustik &middot; Made for monitor engineers who build the show before the show.</sub>
</div>
