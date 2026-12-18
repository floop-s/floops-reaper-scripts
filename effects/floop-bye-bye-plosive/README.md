# Floop Bye-Bye Plosive

![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg) ![Version](https://img.shields.io/badge/Version-1.0.0-green) ![ReaPack](https://img.shields.io/badge/ReaPack-Install-blueviolet)

**A dynamic vocal plosive suppressor for REAPER.**


## Overview

**Floop Bye-Bye Plosive** is a free JSFX plugin for REAPER that automatically reduces unwanted low-frequency bursts caused by vocal plosives, especially **P** and **B** sounds.
It helps control microphone pops without unnecessarily reducing the natural body and warmth of your voice.
With adjustable detection, lookahead, and frequency control, you can fine-tune the reduction to suit different voices and recording conditions.

## Screenshots

<p align="center">
  <a href="https://raw.githubusercontent.com/floop-s/floops-reaper-scripts/main/assets/floop-bye-bye-plosive-v1.png" target="_blank">
    <img src="https://raw.githubusercontent.com/floop-s/floops-reaper-scripts/main/assets/floop-bye-bye-plosive-v1.png" width="700" style="border: 1px solid #27a086ff;" alt="Floop Bye-Bye Plosive">
  </a>
</p>

## Key Features

*   **Intelligent Plosive Detection**: Detects sudden low-frequency bursts and distinguishes them from normal vocal energy.
*   **Transparent When Idle**: Remains completely neutral when no plosive reduction is needed.
*   **Adjustable Reduction**: Control sensitivity, ratio, attack, release, and frequency cutoff to match your voice.
*   **12 / 24 dB Shelf Slope**: Choose between two attenuation slopes for gentle or steeper low-frequency control.
*   **Lookahead with Automatic PDC**: Anticipates incoming plosive bursts while automatically reporting delay compensation to REAPER.
*   **Real-Time Spectrum Display**: Visualize the signal, cutoff frequency, live shelf response curve, and gain reduction.
*   **Delta Listen**: Audition the signal being removed to hear exactly what the plugin is attenuating.
*   **Smooth Bypass**: Compare processed and unprocessed audio without abrupt switching clicks.
*   **High-DPI Support**: Scales cleanly on HiDPI Windows and macOS Retina displays.

## Requirements

*   **REAPER v7.0** or later.
*   No external dependencies.

## Compatibility

*   **DAW**: REAPER 7.x and later.
*   **Operating Systems**: Windows, macOS, and Linux.

## Installation

The recommended installation method is **ReaPack**, which also makes future updates easier.

### Method 1: ReaPack (Recommended)

1.  **Add the Repository**:
    *   Open **Extensions > ReaPack > Import Repositories...**
    *   Paste the following repository URL:
        `https://github.com/floop-s/floops-reaper-scripts/raw/main/index.xml`
    *   Click **OK**.

2.  **Install the Plugin**:
    *   Open **Extensions > ReaPack > Browse Packages**.
    *   Search for `Floop Bye-Bye Plosive`.
    *   Right-click the package and select **Install**.
    *   Click **Apply**.

The plugin is now available in REAPER's **FX Browser**.

### Method 2: Manual Installation

1.  Download `floop-bye-bye-plosive.jsfx` from the [GitHub Releases](https://github.com/floop-s/floops-reaper-scripts/releases) page.
2.  Open REAPER and select **Options > Show REAPER resource path in explorer/finder...**
3.  Copy the JSFX file into the `Effects/` folder (you can also use a subfolder such as `Effects/floop-s/`).
4.  Open the **FX Browser** and refresh the plugin list using `F5` or **FX > Scan for new plugins**.
5.  Search for **Floop Bye-Bye Plosive** and add it to your track.

## How to Use

1.  **Insert the plugin** on a vocal track, preferably before compression and other dynamics processing.
2.  **Set the Cutoff** (`80–240 Hz`) using the **Cutoff** knob or by dragging the vertical guide directly on the spectrum analyzer. Double-click the guide to reset it to `140 Hz`.
3.  **Adjust Sensitivity and Ratio** until the plugin reacts to plosive bursts without unnecessarily affecting normal speech:
    *   **Sensitivity**: `-18` to `+18 dB`
    *   **Ratio**: `1:1` to `12:1`
4.  **Fine-tune the response** using **Attack** (`1–20 ms`), **Release** (`15–150 ms`), and **Slope** (`12 dB` or `24 dB`).
5.  **Use Delta Listen (`DLT`)** to hear only the signal being removed, verifying that the plugin targets unwanted plosive energy rather than vocal body.
6.  **Compare with Bypass (`BYP`)** to evaluate the effect against the original signal.
7.  **Adjust Lookahead** (`0–30 ms`) if needed.
    *   *Note: Stop REAPER's transport before changing Lookahead, as this setting updates the plugin's reported PDC delay compensation.*

### Getting the Best Results

Every voice and microphone setup is different. Start with moderate settings and increase the reduction only as much as necessary. The goal is to control unwanted plosive bursts while keeping the voice sounding natural.

## Technical Details

For users interested in the DSP implementation:

| Component | Implementation |
| :--- | :--- |
| **Detection** | Multi-band low-frequency (`75–160 Hz`) and sub-fundamental (`<55 Hz`) energy analysis with transient flux weighting and a `300–3000 Hz` vocal formant reference. |
| **Low-Shelf Filter** | Cytomic-style Zero-Delay Feedback (ZDF) state-variable filter with static Butterworth poles. |
| **Idle Transparency** | Exact zero-snap modulation keeps processing neutral with zero phase shift when inactive. |
| **Slope Selection** | Single-stage `12 dB/oct` or cascaded `24 dB/oct` low-shelf with clickless `8 ms` cross-stage morphing. |
| **Lookahead** | `0–30 ms` decoupled lookahead with bounded pre-opening via an $O(1)$ monotonic deque. |
| **Delay Compensation** | Automatic stereo PDC reporting to REAPER. |
| **Spectrum Analyzer** | 4096-point Hann-windowed FFT with `+4.5 dB/oct` tilt, draggable cutoff guide, and live Butterworth shelf curve. |
| **Gain Reduction Meter** | `50 ms` peak-hold display. |
| **Crossfading** | Smooth `10 ms` transitions for Delta Listen (`DLT`) and Bypass (`BYP`). |

## Changelog

### v1.0.0
*   Initial release.

## Support Development

If you find my scripts useful and want to support their development, you can buy me a coffee on Ko-fi:

[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20Development-orange?style=flat-square&logo=ko-fi)](https://ko-fi.com/floopsreaperscripts)

## Author

Developed by **Flora Tarantino**  
Project home: [https://www.floratarantino.com/floop-reaper-scripts/](https://www.floratarantino.com/floop-reaper-scripts/)

## License

Licensed under the **GNU General Public License v3.0 (GPL-3.0)**  
See the `LICENSE.txt` file in the main repository for details.
