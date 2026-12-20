# Floop Master Control (Modular)

![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg) ![Version](https://img.shields.io/badge/Version-1.2.1-green) ![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)

Modular master monitoring and analysis suite for REAPER (JSFX).

## Overview

Floop Master Control (Modular) is a rewrite of the original Floop Master Control, built around a slot-based modular UI designed to work both as a floating window and **embedded in REAPER's MCP** (Master track mixer strip).

You get up to 9 independent UI slots (default layout is 6 slots). Each slot can host one analysis or monitoring module, and you can swap modules without stacking multiple FX instances. The package also includes **Floop Master Control View**, a horizontal second-screen viewer linked automatically to the main plugin.

## Overview & Media


<p align="center">
  <a href="https://raw.githubusercontent.com/floop-s/floops-reaper-scripts/main/assets/floop-master-control-modular-def.png" target="_blank">
    <img src="https://raw.githubusercontent.com/floop-s/floops-reaper-scripts/main/assets/floop-master-control-modular-def.png" height="210" style="border: 1px solid #27a086ff;" alt="Default layout">
  </a>
  <a href="https://raw.githubusercontent.com/floop-s/floops-reaper-scripts/main/assets/floop-master-control-modular-empty.png" target="_blank">
    <img src="https://raw.githubusercontent.com/floop-s/floops-reaper-scripts/main/assets/floop-master-control-modular-empty.png" height="210" style="border: 1px solid #27a086ff;" alt="Empty layout">
  </a>
  <a href="https://raw.githubusercontent.com/floop-s/floops-reaper-scripts/main/assets/floop-master-control-modular-custom-menu.png" target="_blank">
    <img src="https://raw.githubusercontent.com/floop-s/floops-reaper-scripts/main/assets/floop-master-control-modular-custom-menu.png" height="210" style="border: 1px solid #27a086ff;" alt="Custom menu">
  </a>
  <a href="https://raw.githubusercontent.com/floop-s/floops-reaper-scripts/main/assets/floop-master-control-modular-embedded.png" target="_blank">
    <img src="https://raw.githubusercontent.com/floop-s/floops-reaper-scripts/main/assets/floop-master-control-modular-embedded.png" height="210" style="border: 1px solid #27a086ff;" alt="Embedded">
  </a>
</p>

## Modules

- True Peak & LUFS Meter (TP + LUFS-S + LUFS-I)
- Spectrum Analyzer (Mid/Side, temporal averaging, smoothing, hold/freeze)
- Phase Correlation
- Multi-band Phase
- Stereo Analyzer (Goniometer)
- Oscilloscope
- Spectrogram
- Monitor Control (Dim, Solo Mid/Side, Low/Mid/High focus)
- VU Meter

## Requirements

- **REAPER v7.5x** or later.
- No external dependencies.
- **Operating Systems**: Windows, macOS, and Linux.

## Installation

The recommended installation method is **ReaPack**, which installs both **Floop Master Control (Modular)** and **Floop Master Control View** together and keeps them updated.

### Method 1: ReaPack (Recommended)

1. **Add the Repository**:
   - Open **Extensions > ReaPack > Import Repositories...**
   - Paste the repository URL:
     `https://github.com/floop-s/floops-reaper-scripts/raw/main/index.xml`
   - Click **OK**.
2. **Install the Package**:
   - Open **Extensions > ReaPack > Browse Packages**.
   - Search for `Floop Master Control (Modular)`.
   - Right-click the package and select **Install**.
   - Click **Apply**.

Both **Floop Master Control (Modular)** and **Floop Master Control View** are now available in REAPER's **FX Browser**.

### Method 2: Manual Installation

1. Download the release archive from the [GitHub Releases](https://github.com/floop-s/floops-reaper-scripts/releases) page and extract it.
2. Open REAPER and select **Options > Show REAPER resource path in explorer/finder...**
3. Copy the entire `floop-master-control-mod/` folder (containing `floop-master-control-mod.jsfx`, `floop-master-control-view.jsfx`, and the `modules/` subfolder) into `Effects/`.
4. Open the **FX Browser** and refresh the plugin list using `F5` or **FX > Scan for new plugins**.
5. Search for **Floop Master Control (Modular)** (and optionally **Floop Master Control View** for a second monitor) and add it to your Master track.

## Usage

### MCP Embedded UI

- Insert **Floop Master Control (Modular)** on the Master track.
- Right-click the plugin in the FX chain (or Master MCP) and enable **Show embedded UI in MCP** to keep all active analyzers visible directly in the mixer strip.

### Slot workflow

- Each slot has a + button that opens the module picker for that slot.
- Use + ADD MODULE at the bottom to populate the first empty slot.
- The UI starts with 6 slots by default; add more slots as needed up to 9.
- Slot selection is instant; modules are pre-initialized to avoid dynamic loading complexity.

### Global controls

- Config (C): toggles parameter sliders (click to view the native parameter list for MIDI learning).
- Most analysis settings (limits, smoothing, modes) are global to the instance and apply to all slots using that module.

### MIDI/Automation mapping

All module parameters (such as True Peak Limits, Dim levels, Monitor crossover frequencies, and Monitor modes including Band Focus Low/Mid/High) are exposed as native REAPER sliders. You can map them to external hardware controllers using REAPER's standard "MIDI Learn" or use them in track envelopes for automation.

### Second-screen View (Floop Master Control View)

- The package also includes **Floop Master Control View**, a read-only horizontal second-screen viewer.
- Load it on any track or in the Monitoring FX chain: it automatically links to a live **Floop Master Control (Modular)** instance via `gmem` (up to 8 instances supported).
- Use the `ID` selector in the top-left header to switch between multiple Master instances, and `GRID: 3x3 / AUTO` in the top-right header to toggle between the fixed 3x3 grid and an adaptive grid sized to active slots.
- Hovering over the Spectrum Analyzer in the View displays the read-only frequency/level crosshair without altering Master parameters.

### Module interactions

- **True Peak & LUFS Meter**
  - Click `MAX` to reset true peak maximum.
  - Click `LUFS-S` or `INT` to reset loudness history.
  - Thresholds (`TP Limit`, `LUFS-S Target`) are set via Config (`C`).
  - When transport is stopped: `TP` shows `-inf` and `LUFS-S` shows `--.-`.
- **Spectrum Analyzer**
  - `Slope` slider (when wide enough): tilt from `0` to `6 dB/oct` (drag; right-click cycles `0 / 3 / 4.5`).
  - `ST / M/S`: true stereo energy vs Mid/Side display mode.
  - `ms` slider: temporal averaging (`50..5000 ms`, drag; right-click cycles presets).
  - `1/3..1/24`: octave smoothing (drag; right-click cycles presets).
  - `H`: Left-click to hold peaks; Right-click to toggle the peak line.
  - `F`: freeze display.
  - Left-click on graph: reset peaks (and held trace when `H` is active).
  - Drag vertically on the left axis: adjust floor offset (`V`), right-click to reset.
  - Hover: frequency + level tooltip (including floor offset `V`).
- **Oscilloscope**
  - `L / R`: toggle channels.
  - Mouse wheel: zoom time scale.
- **Spectrogram**
  - Mouse wheel (over the module): adjust scroll speed.
  - Resizing preserves the image history (no blank frame on resize).
- **VU Meter**
  - AES-17 calibrated (`-18 dBFS` default; adjustable in Config `C`).
  - Mouse wheel: adjust Rise Time (`RT`).
  - Left-click + drag vertically: adjust Overshoot (`OS`).
  - Right-click: reset `RT` and `OS` to default values.
  - `RT` and `OS` values are always shown in the bottom-right corner.
- **Monitor Control**
  - `NORMAL` (resets mode and Band Focus, bit-exact passthrough), `SOLO MID`, `SOLO SIDE`.
  - `DIM`: Left-click to toggle; Right-click + drag vertically (or use Config `C`) to adjust attenuation.
  - `LOW / MID / HIGH`: arbitrary band-focus combinations via additive LR4 crossovers (draggable `LOW Hz` / `HIGH Hz` bars shown when space permits, or set via Config `C`).
- **Multi-band Phase**
  - Log-frequency display with octave smoothing; gated at very low energy to avoid noisy readings.

## Compatibility

Floop Master Control (Modular) is derived from the original Floop Master Control, but the two plugins are kept as separate effects to avoid project conflicts.

- Floop Master Control (original): kept for compatibility and may receive occasional maintenance updates.
- Floop Master Control (Modular): the actively developed version.

## Performance notes

- CPU use scales with the number of active slots and the chosen modules.
- FFT-based modules (Spectrum Analyzer, Spectrogram, Multi-band Phase) typically cost more than time-domain meters and controls.

## Changelog

### v1.2.1

- **Floop Master Control View**: keeps the layout visible in `Idle` state (`ID X (Idle)`) instead of clearing to `Master not found` when REAPER loses focus or closes the audio device.

### v1.2.0

- **New — Floop Master Control View**: horizontal second-screen viewer linked via `gmem` (up to 8 Master instances, auto-link, `ID` selector, `GRID: 3x3 / AUTO` toggle, minimum cell bounds, read-only Spectrum crosshair).
- **Spectrum & Spectrogram**: `ST` mode and Spectrogram now display true stereo energy instead of Mid-only (wide, hard-panned, and *SOLO SIDE* signals read accurately; `M/S` unchanged). Spectrum FFT moved to the audio thread.
- **Monitor Control**: click-free crossfade on mode and Band Focus switching; bit-exact passthrough in Normal mode.
- **VU Meter**: AES-17 calibration (reads 3 dB higher), redesigned dial with collision-free labels, stable needle when adjusting RT/OS, always-visible readout.
- **True Peak & LUFS**: lower true-peak CPU, sample-rate-independent release, clean LUFS-S restart on seek, narrow-MCP anti-overlap layout.
- **UI & Fixes**: Spectrum slider drag/click-through and overflow fixes, selective per-slot reset, Oscilloscope labels inside bounds, centered empty state, native slider sync, cross-OS font and cleanup.

### v1.1.0

- **Monitor Module**: Added support for arbitrary multi-band selections (e.g., LOW + HIGH) via perfectly flat Linkwitz-Riley 4th order (LR4) additive routing.
- **Fix**: Added 1-pole lowpass smoothing to monitor gain to prevent audio clicks when toggling DIM.

### v1.0.0

- Initial release of the modular rewrite (slot-based architecture).

## Support Development

If you find my scripts useful and want to support their development, you can buy me a coffee on Ko-fi:

[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20Development-orange?style=flat-square&logo=ko-fi)](https://ko-fi.com/floopsreaperscripts)

## Author

Developed by Flora Tarantino  
Project home: https://www.floratarantino.com/floop-reaper-scripts/

## Credits

Inspired by A. Lunedì's master workflow

## License

Licensed under the GNU General Public License v3.0 (GPL-3.0).  
See the main repository for details.
