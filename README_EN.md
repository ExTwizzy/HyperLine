<div align="center">

# ⚡ HyperLine

**A Windows optimizer, cleaner and privacy tool, all in a single file.**

![Version](https://img.shields.io/badge/version-1.4-white?style=for-the-badge&labelColor=222224)
![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?style=for-the-badge&logo=windows11&logoColor=white)
![GUI](https://img.shields.io/badge/GUI-CustomTkinter-2B2B2E?style=for-the-badge)

*Create by **EX$TONY***

</div>

---

## 📖 What is HyperLine?

HyperLine is an app with a modern dark interface (switchable to light) that gathers **160 toggles and actions** for optimizing Windows in one place: system cleanup, performance, privacy, telemetry, services, networking, personalization and removal of unwanted apps. On top of that it includes a program installer (winget), a Microsoft apps manager, an uninstaller, hardware information and system tools.

The whole program is **one `.py` file**: no installer and no extra assets (the logo is embedded in the code).

> **Note:** the app's user interface is currently in **Polish**.

> The project grew from version **1.0 (named WinForge)** to **1.4 (HyperLine)**. The full changelog is below.

<!-- 📸 Add screenshots here, e.g.:
<p align="center"><img src="screenshots/overview.png" width="800"></p>
-->

---

## ✨ Key features

| | |
|---|---|
| 🧹 **Cleanup** | temp files, Prefetch, Windows Update cache, Recycle Bin, thumbnails, logs, WinSxS, SFC, DISM, disk optimization |
| 🚀 **Performance** | *Ultimate Performance* power plan, hibernation, visual effects, Game Mode, Game DVR, MMCSS, indexing, SysMain |
| 🔒 **Privacy** | telemetry, Cortana, Copilot, Recall, activity history, advertising ID, location, Bing in Start |
| 📡 **Telemetry** | 20 toggles, including blocking Microsoft spy domains in the `hosts` file |
| 🌐 **Network** | DNS flush, Winsock / TCP/IP reset, Cloudflare / Google DNS, TCP autotuning, ECN, QoS reservation |
| 🎨 **Personalization** | taskbar and app theme, transparency, compact Explorer, snap layouts |
| ⚙️ **Services** | 33 Windows service groups switched on/off with one click |
| 🛠️ **System** | HPET, MPO, IPv6/Teredo, Defender, firewall, reserved storage, updates, power plan |
| 🗑️ **Debloat** | Xbox, Clipchamp, Teams, Skype, OneDrive, Weather, News, Solitaire and more |
| 📦 **Installer (winget)** | 34 popular programs installable from a single list |
| 🪟 **Microsoft apps** | 59 apps, install and uninstall |
| 💽 **Drivers & tools** | 19 trusted tools (NVIDIA App, AMD Adrenalin, Autoruns, Rufus, HWiNFO, OCCT…) |
| 🖥️ **System information** | hardware details and live CPU/RAM load |
| 🧰 **System tools** | restore points, registry backup, CompactOS, memory cleanup |

---

## 🧭 Tabs (v1.4)

```
Overview
├─ Cleanup · Performance · Privacy · Telemetry · Network
├─ Tweaks · Personalization · Services · System · Debloat
├─ Microsoft apps · Installer (winget) · Uninstall
├─ Drivers & tools
├─ System information · System tools
└─ Console · Settings
```

Shortcuts: **Ctrl + 1…9** switch between consecutive tabs.

### Toggles per category

| Category | v1.0 | v1.4 |
|---|:---:|:---:|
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

---

## 🛡️ Safety

- Every toggle has a **risk level** (low / medium / high). For medium and high the program asks for confirmation.
- Toggles work as **on / off** switches and their state is read back from the system, so changes can be reverted.
- The **self-test** (`Settings → Check toggles`) switches every safe toggle on and off, verifies that the change really happened in the system, and then restores your previous state. Results are written to the Console.
- **Restore point** and **registry backup** (HKCU, HKLM\SOFTWARE, HKLM\SYSTEM → `.reg` files in Documents) are available in the *System tools* tab.
- On non-Windows systems the program starts in **demo mode** and changes nothing.

> ⚠️ **Use at your own risk.** Create a restore point and a registry backup before making bigger changes. Options marked "high" (e.g. Defender, firewall, UAC, update services) can affect the security of your system.

---

## 🚀 Installation and usage

```bash
pip install customtkinter
python HyperLine.py
```

- Requires **Python 3.9+** and **Windows 10 / 11**.
- Most changes need **administrator privileges**. The *Overview* screen has a "Run as administrator" button.
- App settings are stored in `~/.hyperline/settings.json` and downloaded icons in `~/.hyperline/icons`.

---

## 📜 Changelog

### v1.4: glass, icons and window polish
- New, **lighter dark theme palette** (graphite background, a separate color for cards and lists, darker side menu).
- Window background drawn as a **glass (Acrylic) effect**. The splash logo is embedded in the file, and Pillow removes its dark background so the mark and text look good on the blurred backdrop.
- **Default window opacity of 95%**.
- **Reworked app icons**: the program scans icon sources of installed programs, loads them from local files, and falls back to the official website's favicon when none are found.
- The window starts invisible and appears only after the whole interface has been laid out (no flicker on startup).
- Removed the custom title bar from v1.3 (manual dragging and resizing), which means less code and more stable window behavior.

### v1.3: glass-style window
- **Frameless window** with a custom title bar (colored close / minimize / maximize buttons).
- Custom **dragging and resizing**, with the previous size restored when dragging a maximized window.
- **Acrylic background blur** (`enable_blur` / `apply_acrylic`) and **rounded window corners**.
- Forced **taskbar button** despite the frameless window.
- **Real icons** extracted from `.exe` / `.ico` / `.dll` files (e.g. from `DisplayIcon` in the registry) for installed programs.

### v1.2: the HyperLine name, logos and reliability
- **Renamed: WinForge → HyperLine** (data folder `~/.hyperline`).
- **App logos** (`IconStore`): Appx icons, official website favicons cached locally, and initials badges as a fallback.
- **Toggle self-test** and a **"Refresh states from system"** button.
- After changes the program **broadcasts a settings-change notification** and, when needed, **restarts Explorer** so tweaks take effect immediately.
- Separated, more reliable **restore point creation** (enables disk protection and lifts the "1 point per 24 h" limit).
- Visual effects presets (performance / default).
- **Window opacity** setting.

### v1.1: major expansion
- **+94 new toggles** and **4 new categories**: Telemetry, Personalization, Services, System.
- **Microsoft spy domain blocking** via the `hosts` file (with an unblock option).
- **Microsoft apps**: install and uninstall 59 apps (also via winget / Store).
- **Program uninstaller** with search.
- **Drivers & tools**: a list of 19 entries with links or winget installation.
- **System information**: motherboard, BIOS, CPU, GPU (with VRAM), disks, audio, network and **live CPU and RAM monitoring**.
- **System tools**: restore point, enabling/disabling System Restore, memory cleanup, **CompactOS**, **registry backup**.
- Explorer settings: **taskbar position**, navigation pane items (Gallery / Home).
- **Animations** for transitions and startup, with an option to disable them.

### v1.0: project start (WinForge)
- Core of the program: **66 toggles** in 6 categories (Cleanup, Performance, Privacy, Network, Tweaks, Debloat).
- Installer for **34 programs** via winget.
- **Overview** screen showing privilege status and active settings.
- **Console** logging all operations.
- Splash screen, light / dark theme, window opacity.
- Confirmation dialogs for risky operations, automatic privilege elevation.
- Demo mode outside of Windows.

---

## 🧱 Tech stack

- **Python** + **CustomTkinter** (UI)
- **Pillow** (icon and logo handling, installed together with CustomTkinter)
- Windows registry (`winreg`), PowerShell, `powercfg`, `bcdedit`, `winget`, WinAPI via `ctypes`

---

## 🤝 Contributing

Found a bug or have an idea for a new tweak? Open an **Issue** or send a **Pull Request**. When reporting a bug, include your Windows version, your HyperLine version and a snippet of the log from the *Console* tab.

---

<div align="center">

**HyperLine** · Create by **EX$TONY**

</div>
