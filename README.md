<p align="center">
  <img src="assets/app_logo.png" alt="rbx-multipro v1.0 beta logo" width="128" height="128" />
</p>

<h1 align="center">rbx-multipro v1.0 beta</h1>

<p align="center">
  Windows multi-instance Roblox fleet manager built with C++20, WebView2/Win32, Rust, x86-64 ASM, and Python telemetry tools.
</p>

<p align="center">
  <a href="https://github.com/khoi828/RBx-MultiPro/releases"><img src="https://img.shields.io/badge/release-v1.0--beta-10B981" alt="Release v1.0 beta" /></a>
  <img src="https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0078D6" alt="Platform" />
  <img src="https://img.shields.io/badge/stack-C%2B%2B20%20%7C%20Rust%20%7C%20ASM%20%7C%20Python-2563EB" alt="Stack" />
  <img src="https://img.shields.io/badge/license-See%20LICENSE-64748B" alt="License" />
</p>

---

## Releases

- **Latest release:** `v1.0 beta` — [Download from GitHub Releases](https://github.com/khoi828/RBx-MultiPro/releases)
- **Status:** No release asset is currently published on GitHub (`No releases published` on the repository page).
- **Files to attach when publishing a release:**
  - `rbx-multi-pro.exe` (Windows x64 executable)
  - `WebView2Loader.dll` (placed beside `rbx-multi-pro.exe` for the HTML5 WebView2 UI)
  - Optional: `assets/app.ico` (used for desktop/Start Menu shortcuts)

### Quick Start (Binary)

1. Download the latest release zip from [Releases](https://github.com/khoi828/RBx-MultiPro/releases) and extract it to a writable folder (avoid `C:\Program Files`).
2. Keep `WebView2Loader.dll` in the same folder as `rbx-multi-pro.exe`.
3. Ensure **Microsoft Edge WebView2 Runtime** is installed (pre-installed on Windows 11 and most Windows 10 systems). If missing, the app automatically falls back to its native Win32 interface.
4. Run `rbx-multi-pro.exe`.

> **SmartScreen / Defender note:** Because this is an unsigned beta binary, Windows SmartScreen may show an *"Unknown publisher"* prompt on first launch. Always verify you downloaded it from this repository or build from source.

---

## Why Images Appear Broken on GitHub (and How to Fix It)

Currently on [`khoi828/RBx-MultiPro`](https://github.com/khoi828/RBx-MultiPro) (`main` branch), only two files exist in the repository root: `LICENSE` and `README.md`.

Because this README uses relative paths (`assets/app_logo.png` and `assets/screenshots/*.png`), GitHub tries to load them from:

```text
https://github.com/khoi828/RBx-MultiPro/raw/main/assets/app_logo.png
https://github.com/khoi828/RBx-MultiPro/raw/main/assets/screenshots/control_center.png
https://github.com/khoi828/RBx-MultiPro/raw/main/assets/screenshots/accounts.png
https://github.com/khoi828/RBx-MultiPro/raw/main/assets/screenshots/optimizer.png
https://github.com/khoi828/RBx-MultiPro/raw/main/assets/screenshots/bootstrappers.png
```

Since the `assets/` folder has not been uploaded to `main`, all 5 requests return **HTTP 404**, so GitHub displays a **broken image icon with underlined alt text** instead of the logo and screenshots (the Shields.io badges still work because they load from external URLs via `camo.githubusercontent.com`).

### Fix Option 1 — Upload `assets/` via Git (Recommended)

Run from your local project folder (`D:\rbx-multi-pro`):

```powershell
git init
git remote add origin https://github.com/khoi828/RBx-MultiPro.git
git fetch origin
git checkout -B main origin/main
git add assets/ README.md
git commit -m "Add logo and interface screenshots"
git push -u origin main
```

(If you also want the source code on GitHub, add `src/`, `rust_core/src/`, `rust_core/Cargo.toml`, `rust_core/Cargo.lock`, `tools/`, `build.ps1`, `CMakeLists.txt` — **never** add `rbx_accounts.db`, `rbx_multi_config.ini`, or logs.)

### Fix Option 2 — Upload via GitHub Web UI

1. Open `https://github.com/khoi828/RBx-MultiPro`.
2. Click **Add file → Upload files**.
3. Drag and drop the entire `assets` folder (preserving `assets/app_logo.png` and `assets/screenshots/*.png` with exact lowercase filenames — GitHub paths are case-sensitive).
4. Click **Commit changes** directly to `main`.

### Fix Option 3 — Drag-and-Drop Directly into `README.md`

Edit `README.md` on GitHub and drag each PNG from File Explorer directly into the Markdown editor. GitHub will upload them to `user-attachments` and generate permanent absolute URLs automatically.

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

- **Multi-Instance Unlock** — holds the singleton mutex lock so multiple Roblox clients can run concurrently without closing existing windows.
- **Encrypted Account Vault (DPAPI)** — stores `.ROBLOSECURITY` tokens locally in `rbx_accounts.db` encrypted with Windows `CryptProtectData` (tied to your Windows user profile) using atomic `.tmp` + `MoveFileExW` writes.
- **8GB Adaptive Optimizer** — tracks physical RAM, pagefile commit growth, and per-tab working set; supports a 300 MB/tab working-set cap, OS Job Object CPU throttling, EcoQoS/idle priority, auto-mute background audio (WASAPI), micro-window tiling, and pulsed freeze/thaw.
- **Crash Watchdog** — monitors active PIDs and automatically schedules relaunches once RAM stabilizes.
- **Anti-AFK Keep-Alive** — sends periodic background input (<20 min) to prevent idle kicks.
- **Bootstrapper & FastFlag Integration** — auto-detects Fishstrap, Bloxstrap, or the official Roblox client (Global & VNG editions) and performs safe FastFlag merging via the Rust core.
- **Bilingual WebView2 SPA + Native Win32 Fallback** — English / Vietnamese UI with live font scaling (`85%`–`135%`) and clean fallback if WebView2 Runtime is unavailable.
- **Diagnostics & Telemetry Dashboard** — logs CSV performance samples, exports diagnostic snapshots, and generates a standalone HTML analytics dashboard using Python 3 stdlib only.

---

## Architecture

| Layer | Path | Purpose |
| --- | --- | --- |
| C++20 / Win32 / WebView2 | `src/` | UI host (`ui.cpp`, `webview_host.cpp`, `webview_ui_html.cpp`), process engine (`engine.cpp`), DPAPI/WinHTTP auth (`auth.cpp`), storage (`storage.cpp`), watchdog (`watchdog.cpp`), bootstrapper (`bootstrapper.cpp`), diagnostics (`diagnostics.cpp`) |
| Rust staticlib | `rust_core/src/lib.rs` | Memory-safe FFI (`catch_unwind`, bounds-checked slices) for FastFlag parsing and fleet health scoring |
| x86-64 ASM | `src/fast_asm.S` | Low-overhead Win64 ABI helper routines |
| Python 3 tools | `tools/` | Multi-res `.ico`/PNG logo generator (`generate_icon.py`) and telemetry CSV-to-HTML analyzer (`analyze_telemetry.py`) |

---

## Build from Source (Windows x64)

### Requirements

- Windows 10/11 (x64)
- MinGW-w64 `g++` (C++20) and `windres`
- Rust toolchain (`cargo`)
- Python 3 + Pillow (for `tools/generate_icon.py`)
- Microsoft Edge WebView2 Runtime (optional at build time; needed at runtime for the HTML5 UI)

### Compile

```powershell
powershell -ExecutionPolicy Bypass -File .\build.ps1
```

Build pipeline steps:
1. Generates `assets/app.ico` and `assets/app_logo.png`
2. Compiles `src/app.rc` (version info & icon) into `app_res.o`
3. Builds the Rust static library (`rust_core/target/release/librbx_rust_core.a`)
4. Assembles `src/fast_asm.S`, compiles all C++20 modules with `-O3 -Wall -Wextra`, and links `rbx-multi-pro.exe`
5. Syntax-checks `tools/analyze_telemetry.py` and `tools/generate_icon.py`

### Telemetry Analyzer

```powershell
python tools\analyze_telemetry.py .
```

Pass `--no-open` to generate `rbx_telemetry_dashboard.html` without automatically opening a browser.

---

## Security, Privacy & `.gitignore`

- Account tokens are encrypted with Windows DPAPI tied to your current Windows account and never uploaded anywhere.
- **Do not commit** `rbx_accounts.db`, `rbx_multi_config.ini`, or exported diagnostic logs/CSVs to a public repository.
- Recommended `.gitignore`:

```gitignore
# Local secrets & user config
rbx_accounts.db
rbx_multi_config.ini
rbx_telemetry_dashboard.html
*.log
*.csv
*.tmp

# Build outputs
rust_core/target/
build/
app_res.o
tools/__pycache__/
```

---

## Known Beta Notes

- Version: **v1.0 beta** (executable filename remains `rbx-multi-pro.exe`).
- Edge-case fixes in `src/engine.cpp` (handle reset on `ERROR_ALREADY_EXISTS`, `GetProcessMemoryInfo` checks, `SetProcessWorkingSetSizeEx` tracking, `focus_instance` suspend flag, integer-overflow cast, `restore_fflag_backup` error checks) and `src/watchdog.cpp` (pruning `history_`/`pending_`, `ERROR_ACCESS_DENIED` liveness check) are documented and pending patch.
- On `https://github.com/khoi828/RBx-MultiPro`, source folders (`src/`, `rust_core/`, `tools/`) and `assets/` have not yet been pushed alongside `README.md`.
