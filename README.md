<div align="center">

<img src="screenshots/banner.svg" alt="ME-1 Offline Editor" width="100%" />

**[Download](https://github.com/MacLak01/ME-1-Offline-Editor/releases/latest)** · [Quick start](#quick-start) · [Features](#features) · [A typical gig](#a-typical-gig) · [Po polsku](#po-polsku)

![Windows](https://img.shields.io/badge/Windows-1a1a1c?logoColor=ffb43c)
![macOS](https://img.shields.io/badge/macOS-1a1a1c?logo=apple&logoColor=ffb43c)
![Linux](https://img.shields.io/badge/Linux-1a1a1c?logo=linux&logoColor=ffb43c)
![Works offline](https://img.shields.io/badge/works-offline-ffb43c?labelColor=1a1a1c)
![Price: free](https://img.shields.io/badge/price-free-ffb43c?labelColor=1a1a1c)

</div>

<p align="center">
  <img src="screenshots/tour.gif" alt="Quick tour: setting levels, balance, solo and mute, master EQ, storing a preset, menus, console list, light theme" width="90%" />
</p>

ME-1 Offline Editor is a free desktop app that puts the Allen & Heath ME-1 personal mixer on your computer. You get the same front panel, the same display and the same menus, and you can open and save the unit's own files.

Setting up an ME-1 normally means standing in front of it. With a full band that is a lot of keys to assign and name, usually in the last quiet minutes before soundcheck. Here you do it at home, in the van or at the hotel, save it to a USB stick and load it on the real unit.

> [!NOTE]
> This is an unofficial tool. It is not made, endorsed or supported by Allen & Heath. Always check the result on the real ME-1 before the show.

## Quick start

1. [Download](#download) and install the app.
2. Click **New**, or **Open** a config exported from your ME-1.
3. Set up the keys, groups and mix on the panel.
4. Click **Save**, and **Export presets** if you use them.
5. Copy the files to a USB stick, plug it into the ME-1 and load them from its menu.

| Files | Folder on the USB stick |
| --- | --- |
| Configs | `ME1CFG` |
| Presets | `ME-1PST` |

## Features

### The panel

- All 16 keys, the Level/Pan encoder, Shift functions and the display, laid out like on the unit.
- Level, pan, mute, solo and Trim All.
- Each key can hold a channel, a group or another source, with its own name.
- Master EQ with a sweepable mid band, and a limiter.
- Works with a mouse, a trackpad or only the keyboard. Press `/` to see all the keys.

<p align="center"><img src="screenshots/mix.png" alt="The ME-1 panel with a band's channel names on the keys" width="85%" /></p>

### The menus

The display is drawn pixel by pixel at the unit's 128×64 resolution, so what you learn here you can use on the hardware.

<table>
  <tr>
    <td><img src="screenshots/screen-master.png" alt="Master EQ and limiter screen" /></td>
    <td><img src="screenshots/screen-store.png" alt="Store preset screen" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Master EQ and limiter</sub></td>
    <td align="center"><sub>Storing a preset</sub></td>
  </tr>
  <tr>
    <td><img src="screenshots/screen-menu.png" alt="Setup menu" /></td>
    <td><img src="screenshots/screen-keysetup.png" alt="Key Setup screen" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Setup menu</sub></td>
    <td align="center"><sub>Key Setup: source, name and preset mode</sub></td>
  </tr>
</table>

### The console list

- All 40 sources your mixer sends to the ME-1, in one list.
- Name them as on the desk, link stereo pairs and untick what the ME-1 does not receive.
- See which key each source is on.
- Export the list and use it again for the next show.

<p align="center"><img src="screenshots/console.png" alt="Console list with channel names, stereo links and key assignments" width="85%" /></p>

> [!TIP]
> This list is a planning aid and stays in the app. On the real unit the channel names and stereo links come from the mixer, so they are not written to the `.ME1` file.

### Files and presets

- Opens and saves `.ME1` configs.
- Stores and recalls up to 16 presets, and imports or exports them as files.
- Keeps your unsaved work. If the app closes by accident, it offers to restore it.

### Studio and Stage

A light theme for a bright room and a dark one for backstage. The app can also follow your system.

<p align="center"><img src="screenshots/themes.png" alt="Dark Stage theme and light Studio theme" width="85%" /></p>

## A typical gig

| When | Who | In the app |
| --- | --- | --- |
| A week before | Monitor engineer | Types the input list into the console view and links the stereo pairs. |
| Two days before | Monitor engineer | Assigns keys, builds a drum group and saves a config for each musician. |
| On the way | Drummer | Tries the emulator to learn where Solo, Trim All and the presets are. |
| Load-in | Crew | Loads the configs from a USB stick, one per ME-1. |
| Soundcheck | Everyone | Fine-tunes the mix, because the basics are already there. |

## Download

Get the latest version from [**Releases**](https://github.com/MacLak01/ME-1-Offline-Editor/releases/latest).

| System | File |
| --- | --- |
| Windows | `.exe` or `.msi` |
| macOS, Apple Silicon (M1 and newer) | `.dmg` with `aarch64` in the name |
| macOS, Intel | `.dmg` with `x64` in the name |
| Linux | `.AppImage`, `.deb` or `.rpm` |

<details>
<summary><b>Your system shows a warning the first time?</b></summary>

<br>

The app is free and has no paid Apple or Microsoft certificate, so the system does not recognize the publisher.

- **Windows:** in the SmartScreen window click **More info**, then **Run anyway**.
- **macOS:** try to open the app once, then go to **System Settings → Privacy & Security** and click **Open Anyway**.

Download it only from this page.

</details>

## Updates and privacy

- The app works without internet. When it is online, it checks this repository for a new version at start and asks before installing.
- Every update is signed, and the app verifies the signature first.
- No account, no ads, no tracking. Your files stay on your computer.

## Found a bug?

Does something behave differently than on the real ME-1? [Open an issue](https://github.com/MacLak01/ME-1-Offline-Editor/issues) and add:

- what you did and what you expected,
- what happened instead (a photo of the real display helps a lot),
- app version, system and ME-1 firmware. **Options → About → Copy details** collects them for you.

If the problem is with a file, attach the `.ME1` too. Issues are public, so check that it has nothing private in it. The editor was built against firmware V1.17.

## Saving up for a DiGiCo

The app is complete and free, with no trial and no Pro version. If it saves you time before a show, you can [buy me a coffee](https://cuplink.to/jm-m-akustik). It unlocks no features, but it does unlock my will to keep it updated. :)

## Po polsku

**ME-1 Offline Editor** to darmowa aplikacja na Windows, macOS i Linux, która przenosi osobisty mikser odsłuchowy Allen & Heath ME-1 na ekran komputera. Przyciski, nazwy, grupy, miks i presety przygotujesz jeszcze przed wyjazdem, a potem przeniesiesz na urządzenie pendrive'em.

1. Pobierz instalator z [**Releases**](https://github.com/MacLak01/ME-1-Offline-Editor/releases/latest).
2. Otwórz konfigurację z ME-1 albo zacznij od nowej.
3. Zapisz pliki na pendrive: konfiguracje do folderu `ME1CFG`, presety do `ME-1PST`.
4. Wczytaj je na ME-1 i sprawdź przed koncertem.

Interfejs jest po angielsku. Błędy możesz zgłaszać po polsku w [Issues](https://github.com/MacLak01/ME-1-Offline-Editor/issues).

## License

Freeware. Use it for free, also on paid gigs, and share the unmodified installer with anyone. Modifying, decompiling and reselling are not allowed. See [LICENSE.txt](LICENSE.txt).

Copyright (c) 2026 JM and M-Akustik. "Allen & Heath", "ME-1" and "DiGiCo" are trademarks of their owners.
