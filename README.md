<p align="center">
  <img src="assets/app_logo.png" alt="rbx-multipro v1.0 beta logo" width="128" height="128" />
</p>

<h1 align="center">rbx-multipro v1.0 beta</h1>

<p align="center">
  Windows multi-instance fleet manager built with C++20, WebView2/Win32, Rust, x86-64 ASM, and Python telemetry tools.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0078D6" alt="Platform" />
  <img src="https://img.shields.io/badge/version-v1.0%20beta-10B981" alt="Version" />
  <img src="https://img.shields.io/badge/stack-C%2B%2B20%20%7C%20Rust%20%7C%20ASM%20%7C%20Python-2563EB" alt="Stack" />
</p>

---

## Screenshots

### Control Center
![Control Center](assets/screenshots/control_center.png)

### All Accounts (DPAPI)
![All Accounts](assets/screenshots/accounts.png)

### 8GB Optimizer
![8GB Optimizer](assets/screenshots/optimizer.png)

### Fishstrap / Bootstrappers
![Fishstrap and Bootstrappers](assets/screenshots/bootstrappers.png)

---

## Features

- **Multi-instance unlock** — holds the singleton mutex lock so multiple Roblox clients can run side by side.
- **DPAPI account storage** — encrypts saved account cookies locally using Windows DPAPI (`rbx_accounts.db`) with atomic `.tmp` + `MoveFileExW` writes.
- **RAM & 8GB fleet optimizer** — monitors working set / pagefile commit, enforces per-tab memory caps, and trims idle instances.
- **Crash watchdog** — tracks active PIDs and supports automatic relaunch policies.
- **Bootstrapper integration** — auto-detects and syncs FastFlags with Fishstrap, Bloxstrap, or the official Roblox client (Global & VNG editions).
- **WebView2 SPA + Win32 fallback** — bilingual UI (English / Vietnamese) with live font scaling (85%–135%).
- **Diagnostics & telemetry** — exports CSV samples, diagnostic snapshots, and an HTML telemetry dashboard via Python 3 stdlib.

---

## Architecture

| Layer | Path | Purpose |
| --- | --- | --- |
| C++20 / Win32 / WebView2 | `src/` | UI host, process engine, DPAPI/WinHTTP auth, storage, watchdog, bootstrapper, diagnostics |
| Rust staticlib | `rust_core/src/lib.rs` | Memory-safe FFI for FastFlag parsing and fleet health scoring |
| x86-64 ASM | `src/fast_asm.S` | Low-overhead Win64 ABI helper routines |
| Python 3 tools | `tools/` | Icon generator (`generate_icon.py`) and telemetry analyzer (`analyze_telemetry.py`) |

---

## Build from Source (Windows x64)

### Requirements

- Windows 10/11 (x64)
- MinGW-w64 `g++` (C++20) & `windres`
- Rust toolchain (`cargo`)
- Python 3 + Pillow (for `tools/generate_icon.py`)
- Microsoft Edge WebView2 Runtime (for the HTML5 UI; falls back to native Win32 if unavailable)

### Compile

```powershell
powershell -ExecutionPolicy Bypass -File .\build.ps1
```

This script generates `assets/app.ico` and `assets/app_logo.png`, compiles `src/app.rc`, builds the Rust staticlib (`rust_core`), links everything into `rbx-multi-pro.exe`, stages `WebView2Loader.dll` if found, and syntax-checks the Python tools.

### Telemetry Analyzer

```powershell
python tools\analyze_telemetry.py .
```

Pass `--no-open` to generate `rbx_telemetry_dashboard.html` without opening a browser.

---

## Security & Notes

- Credentials are encrypted with Windows DPAPI tied to your current Windows user profile.
- **Do not commit** `rbx_accounts.db`, `rbx_multi_config.ini`, or any exported diagnostic logs to GitHub.
- Recommended `.gitignore` entries:
  ```gitignore
  rbx_accounts.db
  rbx_multi_config.ini
  rbx_telemetry_dashboard.html
  *.log
  *.csv
  *.tmp
  rust_core/target/
  build/
  app_res.o
  ```
- This is a **v1.0 beta** build. Some edge-case fixes in `src/engine.cpp` and `src/watchdog.cpp` are still pending review.

