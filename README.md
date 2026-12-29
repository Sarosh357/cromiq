<p align="center">
  <img src="docs/assets/banner.png" alt="Cromiq" width="100%" />
</p>
<p align="center">
  <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="MIT License" />
  <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11-0078D6.svg" alt="Windows 10/11" />
  <img src="https://img.shields.io/badge/C%2B%2B-20-00599C.svg" alt="C++20" />
</p>

**cromiq** is a lightweight, open-source display color, vibrance, and per-game profile manager for Windows desktops and hybrid-GPU laptops.

> **Status:** Early development. Zero game-process injection—display adjustments happen strictly at the OS and GPU driver level.

---

## Planned Features (v1.0)

- **Per-Monitor Tone & Eye Care (1D LUT):** Independent gamma, brightness, Kelvin warm filter, and screen dullness per display via `SetDeviceGammaRamp`.
- **Vibrance & 300% Saturation:** Hardware Digital Vibrance via **NVAPI** (NVIDIA) and **ADLX** (AMD) routed per monitor using DXGI, plus universal 5×5 color-matrix saturation via the Windows Magnification API.
- **Night Vision & Colorblind Modes:** Shadow-lift black equalizer curve and Protanopia / Deuteranopia / Tritanopia color-vision presets.
- **Per-Game Profiles & Hotkeys:** Event-driven `.exe` foreground detection (`SetWinEventHook`) and OS-managed global hotkeys (`RegisterHotKey`) with 0% idle CPU usage.
- **Crash-Safe Restore:** Automatic RAII snapshot and restoration of original monitor LUTs and driver vibrance on exit or crash.

---

## Architecture

- **Core Daemon:** Native C++20 (`DXGI`, `WIL`, `NVAPI`, `ADLX`, `Win32`).
- **UI:** Lazy-loaded Microsoft Edge **WebView2** (React + TypeScript + Tailwind) that unloads from RAM when minimized to the system tray.
- **Design Decisions:** Documented in [`docs/adr/`](docs/adr/).

---

## Build Instructions

### Prerequisites

- Windows 10/11 (x64)
- Visual Studio 2022 Build Tools (MSVC v143 + Windows SDK)
- CMake 3.25+, Ninja, and `vcpkg` (`VCPKG_ROOT` set in environment)

### Compile

```powershell
cmake --preset windows-debug
cmake --build --preset windows-debug
```
