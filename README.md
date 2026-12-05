# 🩺 RobRun-CrashLogDiagnostics

<div align="center">

### A C++20 Windows Event Log, WER crash dump, GPU TDR reset, and missing runtime DLL analyzer with sanitized diagnostic bundle export.

<p>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/Linux-experimental-FCC624?logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Vulkan-1.3-AC162C?logo=vulkan&logoColor=white" alt="Vulkan">
  <img src="https://img.shields.io/badge/C%2B%2B-20-00599C?logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/status-active%20development-yellow?style=flat-square" alt="Status">
</p>

<img width="100%" alt="RobRun-CrashLogDiagnostics" src="https://i.postimg.cc/sXmCMPkp/banner.png" />

</div>

<p align="center">
  <a href="../../releases/latest/download/RobRun-CrashDiag.zip">
    <img src="https://img.shields.io/badge/⬇️%20DOWNLOAD%20ROBRUN--CRASHDIAG.ZIP-Windows%20x64%20(Latest)-2EA44F?style=for-the-badge" alt="Download RobRun-CrashDiag.zip">
  </a>
</p>

<p align="center">
  <a href="../../releases/latest/download/RobRun-CrashDiag.zip"><b>Direct Download: RobRun-CrashDiag.zip (Windows x64)</b></a> ·
  <a href="../../releases">All Releases</a> ·
  <a href="../../issues">Report an Issue</a>
</p>

> **Built for ROB RUN (RobRun / Rob Run) by Kefir on Windows 10 & 11 (Steam).** Random desktop crashes right after a Kefir latest update usually trace back to stale shader pipelines, TDR timeouts, or missing runtimes. CrashLogDiagnostics pinpoints the exact fault in seconds. 100% external & anti-cheat safe (**Easy Anti-Cheat & TPM 2.0 compatible** — zero game binary modification, zero memory hooks, automatic stock backup).

> **Stop guessing why a game closed silently to desktop.** Reads Windows Error Reporting (`WER`), `nvlddmkm`/`amdkmdag` GPU TDR resets, and `0xC0000005` / `0xC000007B` fault codes in plain English.

---

## 💻 System requirements

| | Minimum | Recommended |
|---|---|---|
| **OS** | Windows 10 64-bit (22H2) | Windows 11 64-bit (24H2 / 25H2+) |
| **CPU** | 4 cores, x86-64 | 6+ cores, AVX2 |
| **GPU** | DirectX 11 | DirectX 12 |
| **RAM** | 8 GB | 16 GB |
| **Storage** | 50 MB free | NVMe SSD |
| **Drivers** | Latest GPU driver | Latest GPU driver |

> [!TIP]
> **Run `RobRun-CrashDiag.exe` right after a crash to desktop.** It automatically captures the newest Application Error (`Event ID 1000`) and Display Warning (`Event ID 4101`) timestamps.

## Quick start

1. **Grab** the newest `RobRun-CrashDiag.zip` from [Releases](../../releases/latest/download/RobRun-CrashDiag.zip).
2. **Unpack** to a short, clean path — e.g. `C:\Tools\RobRun-CrashDiag`. Avoid spaces and special characters.
3. **Verify Windows 10/11 x64 runtime** — keep your GPU and OS drivers current.
4. **Close ROB RUN** if running on Steam, then launch `RobRun-CrashDiag.exe` as needed and apply your preset.

The very first run initializes local configuration profiles and diagnostic caches. Subsequent launches load instantaneously from disk.

> [!NOTE]
> **Windows SmartScreen:** Because this is an independent open-source C++20 utility without a commercial EV certificate, Windows SmartScreen may show *"Windows protected your PC"* on first run. Click **More info → Run anyway** after verifying the release archive on [Releases](../../releases).

## Configuration

All config lives in `config/` next to `RobRun-CrashDiag.exe`.

```text
RobRun-CrashLogDiagnostics/
├── RobRun-CrashDiag.exe
├── config/
│   ├── global.toml          # default runtime settings
│   └── profiles/
│       └── diag.toml        # RobRun profile overrides
├── cache/
├── logs/
└── docs/
```

Example `config/profiles/diag.toml`:

```toml
[diagnostics]
scan_wer_reports  = true
scan_gpu_tdr      = true
check_vcredist    = true
sanitize_username = true

[debug]
log_level         = "info"       # error | warn | info | debug
```

## 🎮 Controls & Shortcuts

| Action | Keyboard | Quick Action |
|---|---|---|
| Toggle overlay / status | `F1` | Tray Menu -> Status |
| Export diagnostic snapshot | `F12` | Save JSON/LOG Report |
| Refresh active telemetry | `F5` | Re-scan System State |
| Restore stock Windows defaults | `Ctrl + R` | 1-Click Rollback |
| Quit | `Alt + F4` | Tray Menu -> Exit |

## Troubleshooting

<details>
<summary><b>Application won't start / permission prompt</b></summary>

- Extract the entire archive (`RobRun-CrashDiag.zip`) before running `RobRun-CrashDiag.exe` — do not launch from inside a temporary ZIP preview.
- Run as **Administrator** when applying system-wide registry, network adapter, or process affinity rules.
- Run with `log_level = "debug"`, then attach `logs/latest.log` to an issue.

</details>

<details>
<summary><b>Settings reset after a Windows 11 cumulative update</b></summary>

- Major Windows 11 feature updates can reset display, power, or network policies back to defaults.
- Re-launch `RobRun-CrashDiag.exe` and apply your `config/profiles/diag.toml` preset again.

</details>

<details>
<summary><b>How to revert all changes back to stock Windows defaults</b></summary>

- Every module creates an automatic `.reg` or `.bin` backup before writing changes.
- Press `Ctrl + R` or click **Restore Stock Defaults** inside `RobRun-CrashDiag.exe` to revert cleanly.

</details>

## Architecture

```mermaid
flowchart LR
    EVT[Windows Event Log & WER] --> PRS[C++20 Fault Code Decoder]
    GPU[DXGI & Vulkan Capability Check] --> PRS
    PRS --> SAN[Username & Path Sanitizer]
    SAN --> ZIP[Support Diagnostic Report ZIP]
```

| Module | Responsibility |
|---|---|
| `core/` | C++20 runtime scheduler, backup manager & TOML loader |
| `system/` | Win32 telemetry, hardware & registry inspection |
| `render/` | Low-overhead status UI & layered overlay |
| `launcher/` | Profile presets, rollback & diagnostic exporter |

## Roadmap

- [x] C++20 runtime core and CI builds
- [x] RobRun `config/profiles/diag.toml` preset profile
- [x] Automatic backup snapshot before applying system changes
- [x] 1-click rollback to stock Windows defaults
- [ ] Expanded multi-monitor & handheld PC profile presets
- [ ] Automated post-Windows-Update verification check

Track progress in the [issue tracker](../../issues) and [releases page](../../releases).

## Contributing

PRs are welcome — please keep generic system utilities in separate commits from profile presets.

1. Fork the repo and branch off: `git checkout -b feature/my-change`
2. Add or update tests where applicable.
3. Open a PR explaining **what** changed and **how you tested it**.

## Reporting issues

Use the issue tracker and include:

- release version (`robrun-diag-v1.2`),
- CPU, GPU, and Windows 10/11 build version,
- your `config/profiles/diag.toml` and `logs/latest.log`.

> [!IMPORTANT]
> Do not post private serial keys, personal tokens, or copyrighted files in issues or discussions.

## Credits

- **[Microsoft Win32 & DirectX Documentation](https://learn.microsoft.com/en-us/windows/win32/)** — Windows system, graphics, and networking APIs
- **[Khronos Vulkan & ImGui](https://www.vulkan.org/)** — Hardware-accelerated overlay and telemetry rendering

## 🔍 ROB RUN Search Topics & Keywords (2026)

ROB RUN, RobRun, Rob Run, ROB-RUN, RobRun 2026, ROB RUN 2026, ROB RUN PC, ROB RUN Steam, ROB RUN Kefir, ROB RUN gameplay, ROB RUN Looty Bay, ROB RUN online, ROB RUN Windows, ROB RUN latest update, ROB RUN money farming, ROB RUN stamina guide, ROB RUN loot guide, ROB RUN best loot locations, ROB RUN money guide, ROB RUN beginner guide, ROB RUN radar guide, ROB RUN weapons guide, ROB RUN tips and tricks, ROB RUN solo farming, ROB RUN FPS fix, ROB RUN performance optimization, ROB RUN stuttering fix, ROB RUN lag fix, ROB RUN crash fix, ROB RUN best settings, ROB RUN low FPS, ROB RUN PC utilities, ROB RUN connection error, ROB RUN troubleshooting, ROB RUN system requirements

---

**If this project helps you, consider giving it a ⭐**
