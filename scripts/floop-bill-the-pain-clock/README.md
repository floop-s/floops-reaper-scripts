# Floop Bill The Pain Clock

![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg) ![Version](https://img.shields.io/badge/Version-1.1.0-green) ![ReaPack](https://img.shields.io/badge/ReaPack-Install-blueviolet)

**Background time tracking for REAPER projects, designed for billing and project management.**

## Overview

**Floop Bill The Pain Clock** is a time-tracking and billing utility that runs as a persistent background process inside REAPER. It monitors the time spent on your REAPER projects, completely decoupled from the graphical interface, ensuring time is tracked even if you close the UI. 

The tool features native Idle Detection, automatically halting tracking if you step away, and interacts with REAPER's transport status to manage tracking states dynamically.

## Screenshot

<p align="center"> 
  <a href="https://raw.githubusercontent.com/floop-s/floops-reaper-scripts/main/assets/floop-bill-the-pain-clock.png" target="_blank">
    <img src="https://raw.githubusercontent.com/floop-s/floops-reaper-scripts/main/assets/floop-bill-the-pain-clock.png" width="700" alt="Floop Bill The Pain Clock Interface">
  </a>
</p>



## Key Features

*   **Background Daemon**: Time is counted in the background via a lightweight process. The ImGui UI can be closed at any time without halting the timers.
*   **Dynamic Theme Engine**: The UI seamlessly reads your active REAPER theme colors and adapts its palette automatically for a cohesive look.
*   **Opt-in Tracking**: Tracking doesn't start automatically. You explicitly click "Start Tracking" per project.
*   **Auto Tracking Sync**: Optionally links with REAPER's transport so hitting "Record" automatically switches your active timer phase to "Tracking".
*   **6-Phase Breakdown**: Categorize your time across specific tasks: Setup/Prep, Tracking, Editing, Mixing, Mastering, and Revisions.
*   **Idle Detection**: The clock pauses automatically after 5 minutes of total inactivity (no mouse, no keyboard). If REAPER is actively playing or recording, the clock continues counting regardless.
*   **Session Chronology**: Closing and reopening a project automatically breaks your time into chronological "Sessions." You can add post-notes to each session.
*   **Data Safety**: Features a customizable Autosave Interval to prevent data loss, plus robust options to auto-start the UI or cleanly uninstall the background daemon.
*   **CSV Export**: Generate billing reports showing grand totals, phase breakdowns, and individual session notes.
*   **Custom Shortcuts**: Assign keyboard shortcuts to jump between phases or trigger a "Global Pause" across all projects.

## Installation

### Prerequisites
Install the following dependencies via ReaPack, then **restart REAPER**:
*   **ReaImGui** (v0.10.2+)
*   **js_ReaScriptAPI** (Required for the CSV file save dialog)

### Method 1: ReaPack (Recommended)
1.  **Add the Repository**:
    *   Open **Extensions > ReaPack > Import Repositories**.
    *   Paste this URL and click **OK**:
        `https://github.com/floop-s/floops-reaper-scripts/raw/main/index.xml`
2.  **Install the Script**:
    *   Open **Extensions > ReaPack > Browse Packages**.
    *   Search for `Floop Bill The Pain Clock`, right-click > **Install**, and click **Apply**.
3.  **First Launch**:
    *   Run `floop-bill-the-pain-clock.lua` from the Action List. You will be prompted to enable the background Daemon on startup. **Restart REAPER** to finalize the Daemon installation.

### Method 2: Manual Installation
1.  Open **REAPER > Options > Show REAPER resource path in explorer/finder**.
2.  Open the `Scripts` folder (you can create a dedicated subfolder, e.g. `Floop Bill The Pain Clock`) and copy **both** files into the same folder:
    *   `floop-bill-the-pain-clock.lua`
    *   `floop-bill-the-pain-clock-daemon.lua`
3.  In REAPER, open the **Action List** (`?`), click **New action > Load ReaScript...**, and select `floop-bill-the-pain-clock.lua`.
4.  Run the script from the Action List, accept the prompt to enable the background Daemon on startup, and **restart REAPER** to finalize the setup.




## Changelog

### v1.1.0
* **Data Safety**: Fixed session loss on save, added flush on pause/exit, and made opt-in tracking non-invasive.
* **Timing Accuracy**: Prevented phantom time jumps across tab switches, sleep/stalls, and reopened projects.
* **Theme Engine V2**: Added full Dark/Light REAPER theme support with contrast guarantees and live theme switching.
* **UI & Export**: Added live `Status` indicator, disabled shortcuts while typing in modals, and fixed `.RPP`/`.CSV` export matching.
* **Daemon & IPC**: Added multi-command IPC queue, fixed duplicate startup prompts, and reduced background CPU usage.

### v1.0.0
* Initial Release 


## Support
If this script saves you time and helps you bill accurately, a coffee is always appreciated!

[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20Development-orange?style=flat-square&logo=ko-fi)](https://ko-fi.com/floopsreaperscripts)
