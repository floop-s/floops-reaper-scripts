<div align="center">

# Floop's REAPER Scripts

**Free, open-source Lua scripts and JSFX plugins for REAPER**

<br>

[![Website](https://img.shields.io/badge/Website-floop--reaper--scripts-0a7cff?style=for-the-badge&logo=googlechrome&logoColor=white)](https://floratarantino.com/floop-reaper-scripts)
[![Install with ReaPack](https://img.shields.io/badge/Install-ReaPack-7b42bc?style=for-the-badge)](#installation)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue?style=for-the-badge)](LICENSE)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-ff5e5b?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/floopsreaperscripts)

</div>

This repository contains Lua scripts and JSFX plugins for REAPER: modular master metering, vocal cleanup (de-esser, de-plosive, breath remover), groove extraction, live looping, track notes, saturation, compression, and transient shaping.

> To install with ReaPack, add this URL in *Extensions → ReaPack → Import repositories*:
> ```
> https://github.com/floop-s/floops-reaper-scripts/raw/main/index.xml
> ```

---

## Floop Master Control (Modular)

**One JSFX, up to 9 slots, any combination of analysis modules** — peak/LUFS meter, VU, spectrum, spectrogram, phase scope, correlation, stereo field, oscilloscope and monitoring. Swap modules per slot without stacking multiple FX instances. No dependencies: drop it on your master and go.

<p align="center">
  <img src="https://raw.githubusercontent.com/floop-s/floops-reaper-scripts/main/assets/floop-master-control-modular-def.png" height="460" alt="Floop Master Control Modular – modular metering suite for REAPER">
  &nbsp;
  <img src="https://raw.githubusercontent.com/floop-s/floops-reaper-scripts/main/assets/floop-master-control-modular-custom-menu.png" height="460" alt="Master Control Modular – module selection menu">
  &nbsp;
  <img src="https://raw.githubusercontent.com/floop-s/floops-reaper-scripts/main/assets/floop-master-control-modular-embedded.png" height="460" alt="Master Control Modular – embedded in the mixer">
</p>

**[Full documentation](effects/floop-master-control-mod)**

---

## Contents

- [Vocal & Dialogue Editing](#vocal--dialogue-editing)
- [Workflow & Utilities](#workflow--utilities)
- [Music Tools](#music-tools)
- [Audio Processing (JSFX)](#audio-processing-jsfx)
- [Installation](#installation)
- [Compatibility](#compatibility)
- [Feedback & Support](#feedback--support)

---

## Vocal & Dialogue Editing

### [Floop Hunter Framework](scripts/floop-hunter-framework)
Detects sibilance, plosives, and breaths and writes editable volume automation directly on the track envelope.
Requires: ReaImGui, SWS.

<p align="center"><img src="https://raw.githubusercontent.com/floop-s/floops-reaper-scripts/main/assets/floop-hunter-framework-ess.png" width="640" alt="Floop Hunter Framework"></p>

### [Floop Ess Hunter](scripts/floop-ess-hunter)
Standalone de-esser version of the Hunter: detects "s", "sh", and "ch" events and lowers them with envelope points.
Requires: ReaImGui, SWS.

<p align="center"><img src="https://raw.githubusercontent.com/floop-s/floops-reaper-scripts/main/assets/floop-ess-hunter-interface.png" width="640" alt="Floop Ess Hunter"></p>

---

## Workflow & Utilities

### [Floop Scratchpad](scripts/floop-scratchpad)
Notes attached to individual tracks, stored inside the `.rpp` project file, with optional embedded TCP/MCP display.
Requires: ReaImGui 0.10.2+.

<p align="center"><img src="https://raw.githubusercontent.com/floop-s/floops-reaper-scripts/main/assets/floop-scratchpad-v2.png" width="640" alt="Floop Scratchpad"></p>

### [Floop Search](scripts/floop-search)
Floating keyboard-first search bar for track navigation and filtering without the mouse.
Requires: ReaImGui 0.10.2+, SWS.

<p align="center"><img src="https://raw.githubusercontent.com/floop-s/floops-reaper-scripts/main/assets/floop-search-v1.0.0-s1.png" width="640" alt="Floop Search"></p>

### [Floop Sheet Reader](scripts/floop-sheet-reader)
Open PDFs and images (sheet music, lyrics, notes) inside a dockable REAPER window.
Requires: ReaImGui, SWS (Windows only).

<p align="center"><img src="https://raw.githubusercontent.com/floop-s/floops-reaper-scripts/main/assets/floop-sheet-reader-s1-v2.1.0.png" width="640" alt="Floop Sheet Reader"></p>

### [Floop Bill The Pain Clock](scripts/floop-bill-the-pain-clock)
Background time tracking per project with idle detection, built for client billing.
Requires: ReaImGui 0.10.2+.

<p align="center"><img src="https://raw.githubusercontent.com/floop-s/floops-reaper-scripts/main/assets/floop-bill-the-pain-clock.png" width="640" alt="Floop Bill The Pain Clock"></p>

### [Floop Key & BPM Sniffer](scripts/floop-key-bpm-sniffer)
Detects musical key and tempo of selected audio items.
Requires: ReaImGui.

<p align="center"><img src="https://raw.githubusercontent.com/floop-s/floops-reaper-scripts/main/assets/floop-key-bpm-sniffer-big.png" width="640" alt="Floop Key & BPM Sniffer"></p>

### [Floop Time-Based Effects Calculator](scripts/floop-useless-time-based-effects-calculator)
Calculates delay times, reverb pre-delay/decay, and compressor release synced to project BPM.
Requires: ReaImGui 0.10.2+.

<p align="center"><img src="https://raw.githubusercontent.com/floop-s/floops-reaper-scripts/main/assets/floop-useless-time-calculator-v1.1.0.png" width="640" alt="Floop Time-Based Effects Calculator"></p>

---

## Music Tools

### [Floop Groove-A-Thor](scripts/floop-groove-a-thor)
Groove extraction, transfer, and generation between audio and MIDI.
Requires: ReaImGui.

<p align="center"><img src="https://raw.githubusercontent.com/floop-s/floops-reaper-scripts/main/assets/floop-groove-a-thor.png" width="640" alt="Floop Groove-A-Thor"></p>

### [Floopa Station](scripts/floopa-station)
5-track live looper with count-in, beat counter, auto-loop, and micro-fades.
Requires: ReaImGui 0.10.2+, SWS.

<p align="center"><img src="https://raw.githubusercontent.com/floop-s/floops-reaper-scripts/main/assets/floopa-station-v1.1.0.png" width="640" alt="Floopa Station"></p>

### [Floop Studio Trainer](scripts/floop-studio-trainer)
Instrument practice looper with automatic BPM increments after each set of repetitions.
Requires: ReaImGui 0.10.2+.

<p align="center"><img src="https://raw.githubusercontent.com/floop-s/floops-reaper-scripts/main/assets/floop-studio-trainer-v1.1.png" width="640" alt="Floop Studio Trainer"></p>

---

## Audio Processing (JSFX)

### [Floop Chrominator](effects/floop-chrominator)
Stereo analog-style saturator with five modes (Soft, Even, Clip, Warm, Odd).

<p align="center"><img src="https://raw.githubusercontent.com/floop-s/floops-reaper-scripts/main/assets/floop-chrominator-2.png" width="640" alt="Floop Chrominator"></p>

### [Floop Multiband Transient Shaper](effects/floop-multiband-transient-shaper)
3-band transient shaper with independent attack, sustain, and gain, up to 8x oversampling.

<p align="center"><img src="https://raw.githubusercontent.com/floop-s/floops-reaper-scripts/main/assets/floop-multiband-transient-shaper-interface.png" width="640" alt="Floop Multiband Transient Shaper"></p>

### [Vert-ish VCA Compressor](effects/floop-vert-ish)
VCA-style bus compressor with dual-mono or linked operation, saturation, and oversampling.

<p align="center"><img src="https://raw.githubusercontent.com/floop-s/floops-reaper-scripts/main/assets/floop-vert-ish-v1.0.0.png" width="640" alt="Vert-ish VCA Compressor"></p>

### [Floop Master Control](effects/floop-master-control)
Original all-in-one version: true peak, LUFS, spectrum, and phase in a single plugin. (For the newer modular version, see [Floop Master Control (Modular)](#floop-master-control-modular) above.)

---

## Repository Structure

- `scripts/` - Lua scripts
- `effects/` - JSFX effects

Each tool is contained in its own folder and includes its source file (`.lua` or `.jsfx`) and a dedicated `README.md` with usage details.

---

## Installation

### ReaPack (recommended)

1. Open REAPER
2. Go to **Extensions → ReaPack → Import Repositories**
3. Add:

```
https://github.com/floop-s/floops-reaper-scripts/raw/main/index.xml
```

4. Install tools from the ReaPack browser

Most Lua scripts require **ReaImGui** (*ReaScript binding for Dear ImGui* from ReaPack), and some require the [SWS Extension](https://www.sws-extension.org).

### Manual installation

1. Download a [Release](https://github.com/floop-s/floops-reaper-scripts/releases) or clone the repository
2. Open REAPER → **Options → Show REAPER resource path**
3. Copy files into:
   - `.lua` → `Scripts/`
   - `.jsfx` → `Effects/`
4. Refresh REAPER (Actions List for scripts, `F5` in the FX browser for JSFX)

---

## Compatibility

- Primary platform: Windows (tested)
- macOS / Linux: partially supported, not fully tested

---

## Feedback & Support

ReaPack doesn't tell me who uses what, so feedback is genuinely helpful.

- **Found a bug?** [Open an issue](https://github.com/floop-s/floops-reaper-scripts/issues/new) and include your REAPER version, OS, and tool version.
- **Idea or question?** Use [Discussions](https://github.com/floop-s/floops-reaper-scripts/discussions).

The project is maintained in spare time. Tools are provided as-is, and responses are not guaranteed.

If useful, support is appreciated:

[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20Development-orange?style=flat-square&logo=ko-fi)](https://ko-fi.com/floopsreaperscripts)

---

## License

GPLv3 - see [LICENSE](LICENSE) file for details.
