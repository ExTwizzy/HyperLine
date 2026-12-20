<div align="center">

<!-- Optional: custom transparent PNG logo -->
<!-- <img src="assets/logo.png" width="76" alt="HyperLine Logo"> -->

# HyperLine

**A minimalist Windows 10/11 optimizer, cleaner and privacy tool in a single EXE file**
<br>
<sub>Create by <b>EX$TONY</b> &nbsp;·&nbsp; v1.5</sub>

<br>

<!-- Language switcher -->
<a href="README.md"><img src="https://img.shields.io/badge/PL-27272a?style=for-the-badge&logoColor=white" alt="PL"></a>
<a href="README.en.md"><img src="https://img.shields.io/badge/EN-0a0a0a?style=for-the-badge&logoColor=white" alt="EN"></a>

<br><br>

<!-- Main screenshot (drop a rounded PNG into assets/) -->
<img src="assets/preview.png" alt="HyperLine UI Preview" width="840">

<br><br>

<!-- Dynamic badges (monochrome, for-the-badge) -->
<img src="https://img.shields.io/badge/RELEASE-v1.5-fafafa?style=for-the-badge&labelColor=0a0a0a" alt="Release">
<img src="https://img.shields.io/github/downloads/TWOJ_NICK/TWOJE_REPO/total?style=for-the-badge&label=DOWNLOADS&color=fafafa&labelColor=0a0a0a" alt="Downloads">
<img src="https://img.shields.io/github/stars/TWOJ_NICK/TWOJE_REPO?style=for-the-badge&label=STARS&color=fafafa&labelColor=0a0a0a" alt="Stars">
<img src="https://img.shields.io/github/forks/TWOJ_NICK/TWOJE_REPO?style=for-the-badge&label=FORKS&color=fafafa&labelColor=0a0a0a" alt="Forks">
<img src="https://img.shields.io/badge/PLATFORM-WINDOWS%2010%2F11-27272a?style=for-the-badge&labelColor=0a0a0a" alt="Platform">

<br><br>

<!-- Download button -->
<a href="https://github.com/TWOJ_NICK/TWOJE_REPO/releases/latest">
  <img src="https://img.shields.io/badge/%E2%AC%87%20%20DOWNLOAD%20NOW-fafafa?style=for-the-badge&color=fafafa&labelColor=0a0a0a" height="34" alt="Download Now">
</a>

</div>

---

### 📖 What is HyperLine?

HyperLine gathers **160 toggles and actions** for optimizing Windows in one place: system cleanup, performance, privacy, telemetry, services, networking, personalization and removal of unwanted apps. On top of that, it includes a program installer (`winget`), a Microsoft apps manager, an uninstaller, hardware information and system tools.

The whole program is a **single `.exe` file** — no installer and no extra assets (the logo is embedded in the app). The interface is available in both **English** and **Polish**, featuring dark and light themes with Acrylic transparency.

> The project grew from version **1.0 (named WinForge)** to **1.5 (HyperLine)**.

---

### ✨ Key features

| Module | Features |
| :--- | :--- |
| **Cleanup** | `%TEMP%` files, Prefetch, Windows Update cache, Recycle Bin, thumbnails, logs, WinSxS, `SFC`, `DISM`, disk optimization (`TRIM` / defrag). |
| **Performance** | *Ultimate Performance* power plan, hibernation, visual effects, Game Mode, Game DVR, MMCSS, indexing, SysMain. |
| **Privacy** | Telemetry, Cortana, Copilot, Recall, activity history, advertising ID, location, Bing in Start, widgets. |
| **Telemetry** | 20 toggles, including blocking Microsoft spy domains in the `hosts` file, plus NVIDIA, Intel, Office and Edge telemetry. |
| **Network** | DNS flush, Winsock / TCP/IP reset, Cloudflare / Google / DHCP DNS, TCP autotuning, ECN, QoS reservation. |
| **Personalization** | Taskbar and app theme, transparency, compact Explorer, snap layouts, system colors, mouse and keyboard sliders. |
| **Services** | 33 Windows service groups switched on/off with one click. |
| **System** | HPET, MPO, IPv6/Teredo, Defender, firewall, reserved storage, updates, power plan, CompactOS. |
| **Debloat** | Xbox, Clipchamp, Teams, Skype, OneDrive, Weather, News, Solitaire and more UWP apps. |
| **Installer (`winget`)** | 34 popular programs (7-Zip, VS Code, Discord, Brave, OBS, etc.) installable from a single list. |
| **Microsoft apps** | 59 apps — install and uninstall (including via `winget` / Store). |
| **Drivers & tools** | 19 trusted tools (NVIDIA App, AMD Adrenalin, Autoruns, Rufus, HWiNFO, OCCT…). |
| **System information** | Hardware details (CPU, GPU with VRAM, disks, motherboard, BIOS, network) and live CPU/RAM load. |
| **System tools** | Restore points, registry backup (`.reg`), CompactOS, memory and icon cache cleanup. |

---

### 🧭 Tabs (v1.5)

```text
Overview
├─ Optimization: Performance · Privacy · System
├─ Apps: Microsoft apps · Installer (winget) · Uninstall · Drivers & tools
└─ System: System information · System tools · Console · Settings
```

Shortcuts: **Ctrl + 1…9** switch between consecutive tabs.

<details>
<summary><b>📊 Toggles per category (v1.0 → v1.5)</b></summary>
<br>

| Category | v1.0 | v1.5 |
| :--- | :---: | :---: |
| Cleanup | 11 | 11 |
| Performance | 10 | 10 |
| Privacy | 13 | 13 |
| Network | 9 | 9 |
| Tweaks | 15 | 15 |
| Debloat | 8 | 8 |
| **Telemetry** | – | **20** |
| **Personalization** | – | **20** |
| **Services** | – | **33** |
| **System** | – | **21** |
| **Total** | **66** | **160** |

</details>

---

### 🚀 Getting started

> **Requirements:** Windows 10 or Windows 11 and administrator privileges (for `HKLM` and service changes).

1. Download the latest **`HyperLine.exe`** from [Releases](https://github.com/TWOJ_NICK/TWOJE_REPO/releases/latest).
2. Run the `.exe` file — the app will automatically prompt for administrator privileges.
3. *(Optional)* No Python installation or extra dependencies required.

---

### 🛡️ Safety

- Every toggle has a **risk level** (`LOW` / `MEDIUM` / `HIGH`). For medium and high the program asks for confirmation.
- Toggles work as **on / off** switches and their state is read back from the system, so changes can be reverted.
- The **self-test** (`Settings → Test that the switches work`) switches every safe toggle on and off, verifies that the change really happened in the system, and then restores your previous state. Results are written to the *Console*.
- **Restore point** and **registry backup** (`HKCU`, `HKLM\SOFTWARE`, `HKLM\SYSTEM` → `.reg` files in *Documents*) are available in the *System tools* tab.

> ⚠️ **Use at your own risk.** Create a restore point and a registry backup before making bigger changes. Options marked "HIGH" (e.g. Defender, firewall, UAC, update services) can affect the security of your system.

---

### 📜 Changelog

#### v1.5: bilingual UI, cleaner navigation and polish
- Added **interface language selection (English / Polski)** in *Settings* (persisted between launches, with a quick restart button).
- Reorganized the side menu: optimization categories are now grouped into **3 clean tabs** (*Performance*, *Privacy*, *System*).
- Added a **new app / taskbar icon** generated from the embedded logo (HyperLine star).
- Added **Windows version and edition detection** (automatically hides options unavailable on the current build, such as Recall or the classic context menu).
- Improved **`winget` handling** (auto-detection and repair attempt if missing from PATH).
- Added reset-to-default buttons on mouse and keyboard sliders.
- Official release distributed as a **standalone `.exe` file**.

#### v1.4: glass, icons and window polish
- New, **lighter dark theme palette** (graphite background, a separate color for cards and lists, darker side menu).
- Window background drawn as a **glass (Acrylic) effect**. The splash logo is embedded in the file, and Pillow removes its dark background so the mark and text look good on the blurred backdrop.
- **Default window opacity of 95%**.
- **Reworked app icons**: scans icon sources of installed programs, loads them from local files, and falls back to the official website's favicon when none are found.
- The window starts invisible and appears only after the whole interface has been laid out (no flicker on startup).
- Removed the custom title bar from v1.3 for less code and more stable window behavior.

#### v1.3: glass-style window
- **Frameless window** with a custom title bar (colored close / minimize / maximize buttons).
- Custom **dragging and resizing**, with the previous size restored when dragging a maximized window.
- **Acrylic background blur** (`enable_blur` / `apply_acrylic`) and **rounded window corners**.
- Forced **taskbar button** despite the frameless window.
- **Real icons** extracted from `.exe` / `.ico` / `.dll` files (e.g. from `DisplayIcon` in the registry).

#### v1.2: the HyperLine name, logos and reliability
- **Renamed: WinForge → HyperLine** (data folder `~/.hyperline`).
- **App logos** (`IconStore`): Appx icons, official website favicons cached locally, and initials badges as a fallback.
- **Toggle self-test** and a **"Refresh states from system"** button.
- After changes the program **broadcasts a settings-change notification** and, when needed, **restarts Explorer** so tweaks take effect immediately.
- Separated, more reliable **restore point creation** (enables disk protection and lifts the "1 point per 24 h" limit).
- Visual effects presets (performance / default) and **window opacity** setting.

#### v1.1: major expansion
- **+94 new toggles** and **4 new categories**: Telemetry, Personalization, Services, System.
- **Microsoft spy domain blocking** via the `hosts` file (with an unblock option).
- **Microsoft apps**: install and uninstall 59 apps (also via `winget` / Store).
- **Program uninstaller** with search.
- **Drivers & tools**: a list of 19 entries with links or `winget` installation.
- **System information**: motherboard, BIOS, CPU, GPU (with VRAM), disks, audio, network and **live CPU and RAM monitoring**.
- **System tools**: restore point, enabling/disabling System Restore, memory cleanup, **CompactOS**, **registry backup**.
- Explorer settings: **taskbar position**, navigation pane items (Gallery / Home).
- **Animations** for transitions and startup, with an option to disable them.

#### v1.0: project start (WinForge)
- Core of the program: **66 toggles** in 6 categories (Cleanup, Performance, Privacy, Network, Tweaks, Debloat).
- Installer for **34 programs** via `winget`.
- **Overview** screen showing privilege status and active settings.
- **Console** logging all operations.
- Splash screen, light / dark theme, window opacity.
- Confirmation dialogs for risky operations, automatic privilege elevation.
- Demo mode outside of Windows.

---

### 🤝 Contributing

Found a bug or have an idea for a new tweak? Open an **Issue** or send a **Pull Request**. When reporting a bug, include your Windows version, your HyperLine version and a snippet of the log from the *Console* tab.

---

<div align="center">

**HyperLine** · Create by **EX$TONY**

</div>