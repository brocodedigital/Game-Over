# Game Over

**Game Over** turns up to 4 Android phones into low-latency virtual **Xbox 360** or **DualShock 4** controllers on Windows over Wi-Fi, an offline Mobile Hotspot, or USB tethering—with full two-way layout sync, customizable on-screen controls, 240 Hz tactile physics, and per-game PC remapping profiles.

---

## Download

Get the latest official installers from **[GitHub Releases](https://github.com/brocodedigital/Game-Over/releases/latest)**:

- **Windows PC Installer:** [`GameOver-Windows-Setup.exe`](https://github.com/brocodedigital/Game-Over/releases/latest/download/GameOver-Windows-Setup.exe) *(Windows 10/11 64-bit; automatically installs ViGEmBus if missing)*
- **Android App APK:** [`GameOver-Android.apk`](https://github.com/brocodedigital/Game-Over/releases/latest/download/GameOver-Android.apk) *(Android 7.0+; also bundled with the PC installer at `{app}\Android\GameOver-Android.apk`)*

> **No APK install needed for quick testing:** Game Over also includes a built-in browser controller (`http://<PC-IP>:47080`) accessible from any device on the same network.

---

## Requirements

- **PC:** Windows 10 or Windows 11 (64-bit) + **ViGEmBus** virtual controller driver *(automatically detected and installed by `GameOver-Windows-Setup.exe`)*
- **Phone:** Android 7.0 or newer with **`GameOver-Android.apk`** installed *(or a modern mobile browser for web fallback)*
- **Connection:** Same Wi-Fi network, **Windows Mobile Hotspot** *(works offline with no internet required)*, Android Hotspot, or **Android USB tethering**

---

## Quick Start

1. **Install on PC:** Download and run [`GameOver-Windows-Setup.exe`](https://github.com/brocodedigital/Game-Over/releases/latest/download/GameOver-Windows-Setup.exe). Setup installs **Game Over**, configures the **ViGEmBus** driver if needed, and bundles `GameOver-Android.apk` under `{app}\Android\GameOver-Android.apk`.
2. **Install on Android:** Download [`GameOver-Android.apk`](https://github.com/brocodedigital/Game-Over/releases/latest/download/GameOver-Android.apk) directly to your phone—or copy `{app}\Android\GameOver-Android.apk` from your PC—and install it *(allow "Install unknown apps" if prompted)*.
3. **Start the PC Receiver:** Launch **Game Over** on Windows and click **START RECEIVER** *(starts off by default for security)*.
4. **Connect Your Phone:**
   - **Wi-Fi / Offline Hotspot:** Keep both PC and phone on the same Wi-Fi network or turn on **Windows Mobile Hotspot** *(no internet access needed)*. Open **Game Over** on Android and it auto-discovers and connects to your PC.
   - **USB Tethering:** Plug your phone into your PC via USB and enable **USB tethering** in Android Settings; the app automatically routes traffic over the wired link.
   - **Manual / Browser Fallback:** If auto-discovery is blocked, use **Settings → Auto-search PC**, enter the IP shown under **CONNECT** into **Settings → PC address**, or open `http://<PC-IP>:47080` in your phone's browser.

---

## Features

### PC Virtual Controller Studio
- **1–4 Player Local Co-Op:** Connect up to 4 phones simultaneously (`P1`–`P4`), or toggle **Multiplayer: up to 4 phones** / **Single player only** in the **PLAYERS** panel.
- **Xbox 360 (XInput) & DualShock 4 Compatibility:** Each player can independently emulate an **Xbox 360** or **DualShock 4** controller. Virtual controllers plug into Windows only while connected and unplug cleanly on disconnect or stop.
- **Two-Way PC ↔ Mobile Layout Sync:** Switching **Xbox 360** / **DualShock 4** in the PC header (all players) or **X360 ⇄ DS4** on a player row immediately switches the connected Android or browser controller layout—and switching on the phone syncs back to the PC *(with unsaved-changes protection if the mobile Layout Editor is open)*.
- **Optional Pairing PIN & Security:** Edit your PC display name and toggle **PIN off** / **PIN on** under **THIS PC** to require a numeric pairing PIN before phones can connect.
- **Pad Tester & Per-Game Remapping Profiles:**
  - Open **Pad Tester** *(standalone window with `Player` selector, `Auto` / `Xbox 360` / `DualShock 4` diagram, and `Always on Top`)* to inspect live inputs.
  - Create per-game remapping profiles (`+ New`, `Reset`, `Copy to all`) across **Analog Axes (6)**, **Buttons (16)**, and **Custom Buttons (6)**.
  - Use **Center axes**, **Test rumble**, **Firewall**, and **Events** *(connection log + `Open log file`)* from the footer bar. *(Note: **Xbox 360**, **DualShock 4**, **Pad Tester**, **Center axes**, and **Test rumble** remain disabled until at least one device is connected; **Firewall** and **Events** are always enabled.)*

### Android Controller App (`GameOver-Android.apk`)
- **Free-Placement Customize Editor:** Tap **Customize** on the phone for a zero-jump, full-stage editor with a floating flippable toolbar (`▲`/`▼`):
  - **Free Placement & Alignment:** Drag controls anywhere inside the stage without pushing neighbors, aided by grid and magnetic alignment guides.
  - **Box-Select & Group Controls:** Drag on empty space to marquee box-select multiple controls, or open **Select Group** for quick cluster presets, **Multi-Select Mode**, **Select All**, and **Clear Selection**.
  - **50%–200% Scaling & Custom Outputs:** Resize individual controls or selected groups from **50% to 200%**, rename labels, remap outputs *(including `LT/RT full pull` or `Nothing`)*, hide/restore buttons, add up to 6 custom buttons, or reset per-button / full layouts *(saved separately for Xbox 360 and DualShock 4)*.
- **240 Hz Tactile Physics, Haptics & Audio:**
  - **Controls:** **Update rate** (`60` / `120` / `240 Hz`), **Gyro look**, **Swipe look**, **Stick snap-back**, and **Invert right Y**.
  - **Feel & Audio:** **Feel** (`Off` / `Light` / `Standard` / `Firm` 240 Hz spring, detent, rim, and ratchet physics), **Vibration** + **Haptic style** (`Soft` / `Crisp` / `Heavy`), synthesized **Sound** + **Sound style** (`Soft mechanical` / `Crisp arcade` / `Subtle pop`), **Game rumble** *(two-motor PC rumble)*, and **Test feel**.
- **Built-In Connection Diagnostics:** Live ping/RTT, p95 latency, and Wi-Fi band/signal readout inside **Settings → CONNECTION**.

---

## Steam Setup Tips

- **Xbox 360 mode** works out of the box in virtually all Windows and Steam games with the lowest input latency.
- **DualShock 4 mode in Steam:**
  1. Open **Steam → Settings → Controller**.
  2. Enable **PlayStation Configuration Support**.
  3. Close other virtual controller utilities *(such as DS4Windows)* if running.

---

## Troubleshooting

- **Phone cannot find PC:**
  1. Confirm **START RECEIVER** is active on the PC.
  2. Ensure both devices are on the same non-guest Wi-Fi network *(AP/client isolation disabled)* and set the Windows network profile to **Private**.
  3. Click **Firewall** in the Game Over footer *(requires Administrator permission)* to allow Game Over through Windows Defender Firewall.
  4. On Android, tap **Settings → Auto-search PC**, enter the IP shown under **CONNECT** into **Settings → PC address**, or switch to an **offline Windows Mobile Hotspot** / **USB tethering**.
- **Lag or input delay:**
  - Prefer **5 GHz Wi-Fi** over 2.4 GHz, wire your PC via Ethernet if available, and disable **Battery Saver** on Android.
  - For wired, interference-free play, connect via USB and enable **USB tethering** on Android.
- **Offline Mobile Hotspot (no internet):**
  - Turn on **Mobile Hotspot** in Windows Settings and connect your phone to it—no internet connection is required. Game Over automatically binds to hotspot and tether network interfaces so cellular data does not hijack local discovery.
- **`ViGEmBus` error or missing driver:**
  - Re-run `GameOver-Windows-Setup.exe` to repair the driver, or install [ViGEmBus v1.22.0](https://github.com/nefarius/ViGEmBus/releases/tag/v1.22.0) and restart **Game Over**.

---

## Licenses & Trademark Disclaimer

- **Game Over** is released as **freeware** (binary distribution; source code is private).
- Required open-source notices and licenses for bundled third-party components (ViGEmBus, ViGEmClient, vgamepad, Pillow/FreeType, OpenSSL, Python, Tcl/Tk, PyInstaller, Inno Setup) are included in [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt).
- *Microsoft*, *Windows*, *Xbox*, and *Xbox 360* are trademarks of Microsoft Corporation. *Sony*, *PlayStation*, and *DualShock* are trademarks of Sony Interactive Entertainment Inc. *Valve* and *Steam* are trademarks of Valve Corporation. *Google* and *Android* are trademarks of Google LLC. Game Over is an independent utility and is not affiliated with, sponsored by, or endorsed by Microsoft Corporation, Sony Interactive Entertainment Inc., Valve Corporation, Google LLC, or Nefarius Software Solutions e.U.
