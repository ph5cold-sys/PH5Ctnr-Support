<div align="center">

<br>

<p>
  <img src="assets/ph5ctnr-logo.png" alt="PH5Ctnr" width="52" height="52" />&nbsp;&nbsp;<picture><source media="(prefers-color-scheme: light)" srcset="assets/hero-title-light.svg" /><img src="assets/hero-title.svg" alt="PH5Ctnr" height="52" /></picture>
</p>

<img src="assets/title-changelog.svg" alt="Changelog" width="340" />

<br>

Every release, in plain language.<br>
New features, improvements, and bug fixes — newest first.

<br>

<img src="assets/spec-os.svg" alt="Windows 10+ and macOS 11+" height="26" />&nbsp;&nbsp;<img src="assets/spec-cpu.svg" alt="Intel and Apple Silicon" height="26" />&nbsp;&nbsp;<img src="assets/spec-formats.svg" alt="VST3 and AU" height="26" />

<br>

<a href="README.md"><img src="assets/link-repository.svg" alt="Support Home" height="23" /></a>&nbsp;&nbsp;
<a href="https://github.com/ph5cold-sys/PH5Ctnr-Support/issues"><img src="assets/link-issue-tracker.svg" alt="Issue Tracker" height="23" /></a>&nbsp;&nbsp;
<a href="https://ph5cold.top/ph5ctnr/ph5ctnr.html"><img src="assets/link-website.svg" alt="Visit ph5cold.top" height="23" /></a>

</div>

---

<details open>
<summary><strong>v1.1.1</strong> — December 19, 2026 <em>(Latest)</em></summary>

<br>

### New Features
- **Parallel Instrument Layering (`PH5Ctnr-In`)**: Hosted virtual instruments in `PH5Ctnr-In` now layer and mix additively in parallel, with per-slot MIDI routing so earlier instruments do not consume MIDI events intended for subsequent slots, plus mono-to-stereo upmixing. (`PH5Ctnr-Fx` continues serial processing.)
- **Full Mode & Strip Mode for `PH5Ctnr-In`**: `PH5Ctnr-In` now supports both **Full Mode** (with the Organizer) and **Strip Mode**, matching `PH5Ctnr-Fx`, with a toggle button to switch between views anytime.
- **Standby Mode for Multi-Instance Performance**: Only one open plugin window per edition (`PH5Ctnr-Fx` or `PH5Ctnr-In`) stays visually active at a time; other open instances automatically enter **Standby Mode** to reduce memory and GPU usage, with a one-click **Activate** button to switch focus.
- **Multi-Slot Selection & Batch Actions**: Added **Shift+Click** (contiguous range) and **Cmd+Click** (macOS) / **Ctrl+Click** (Windows) multi-slot selection in the Container, with batch **Bypass / Un-Bypass**, **Disable / Enable**, **Replace**, and **Remove Selected** actions from the right-click menu.
- **Missing Plugin Notice & Live Rescan Recovery**: Clicking an unavailable container slot opens a **Plugin Unavailable** notice with a **Rescan Plugins** button. After rescanning, missing slots automatically load and restore their saved state without reloading the project.
- **DAW Keyboard & Transport Forwarding (macOS & Windows)**: Pressing the Spacebar or other DAW transport/shortcut keys while a hosted plugin window is focused now forwards cleanly to your DAW (including macOS VST3 support in **Bitwig Studio**) without losing focus on the plugin window or triggering repeated toggles, while leaving text fields inside hosted plugins unaffected.
- **Expanded DAW Track Name & Color Syncing**:
  - Added track name and color syncing for **PreSonus Studio One** and **Fender Studio Pro** across both `PH5Ctnr-Fx` and `PH5Ctnr-In` (VST3 and AU on macOS and Windows), plus persistent manual **Color Palette** colors in Studio One AU (`PH5Ctnr-In`).
  - Added **FL Studio** Channel Rack and Mixer insert name/color syncing across `PH5Ctnr-Fx` and `PH5Ctnr-In` (VST3 and AU on macOS and Windows), manual **Color Palette** support for FL Studio AU, and an in-window **FL Studio Track Sync Notice**.
  - Upgraded **Universal Audio LUNA** track and bus color syncing across macOS and Windows, and cleaned up automatic insert suffixes in track names.
- **Separate FX & Instrument Presets with Cross-Platform & Cross-Format Recall**: Container presets (`.ph5ctnr`) are now separated by plugin edition with themed incompatibility notices on import. Saved plugin chains load reliably across **macOS and Windows**, automatically converting supported plugin settings when falling back between **AU** and **VST3** formats (always preferring the original format when installed).
- **Default Container Preset**: Added a **Default** option under the Container menu (`...` → `User` → `Default`) to clear all loaded container plugin slots in one click.
- **One-Time Code Sign-In**: Signing in via `ph5cold.top` now displays a one-time verification code directly in the About panel with click-to-copy support.
- **macOS DMG Installer**: Added a branded `.dmg` installer package alongside the `.pkg` distribution for macOS.

### Improvements
- **Edition Naming (`PH5Ctnr-Fx` & `PH5Ctnr-In`)**: Renamed the effect and instrument plugins to **`PH5Ctnr-Fx`** and **`PH5Ctnr-In`** with dedicated header titles.
- **Typography & High-DPI Rendering**: Improved cross-platform typography and high-DPI scaling for sharper text, icons, logos, and slots at every zoom level.
- **Streamlined Container Slot Interaction**: Single-clicking a container slot selects it (highlighted with a green outline, or grey when bypassed/disabled), **double-clicking** opens its hosted plugin window, and right-clicking an empty slot opens the **Add** plugin menu directly.
- **Shared Theme Sync**: Switching between Light and Dark themes now syncs automatically across open plugin instances.
- **Preset Save Overlay Theming**: Updated the **Save Preset** dialog (text field, placeholder text, and buttons) to adapt cleanly to both Light and Dark themes.
- **Cleaner Track Labels**: Automatically strips redundant plugin/brand prefixes from DAW-reported track names in the Organizer.
- **Standard VST3 Color Accuracy**: Fixed RGB channel ordering for standard VST3 hosts (Ableton Live, Cubase, Bitwig Studio, Reaper, Studio One, and Fender Studio Pro) while preserving proper color mapping in FL Studio.
- **Reliable Per-Edition Preset Storage**: Separated FX and Instrument user preset storage on Windows and macOS so saving presets works reliably without elevated permissions.
- **Overlay & Window Polish**: Replaced native preset-mismatch popups with a themed in-window **Incompatible Preset** notice, improved button text contrast and centered the **Logout** button in the About panel, and ensured all overlays expand cleanly from Strip Mode and restore it on close.

### Bug Fixes
- **Cross-Format AU ↔ VST3 Preset Recall**: Fixed AU-saved presets and projects resetting to default settings when loaded as VST3 on Windows (and fixed VST3 ↔ AU fallback on macOS), ensuring supported plugin settings transfer safely without crashes.
- **FL Studio Typing-to-Piano Stuck Notes (`PH5Ctnr-In`)**: Fixed stuck notes when using FL Studio's typing-keyboard-to-piano feature with `PH5Ctnr-In` or hosted plugin windows open on macOS and Windows.
- **Studio One AU & FL Studio AU Sync Persistence**: Fixed manual Color Palette selections in Studio One AU (`PH5Ctnr-In`) not persisting across project saves/reopens, and prevented FL Studio mixer insert labels from overwriting Channel Rack names in FL Studio AU (`PH5Ctnr-In`).
- **Container Slot Reordering**: Fixed slot state and plugin details staying properly paired when swapping container slots.
- **Orphaned Track Slot Cleanup**: Automatically clears stale track entries from the Organizer after a plugin instance is removed.
- **Cold-Start AU Validation**: Fixed a startup crash that could occur during initial Audio Unit (AU) validation on macOS.
- **Overlay Layout & Resize Performance**: Fixed window sizing and panel centering when opening overlays from Strip Mode or custom zoom levels, and eliminated lag while resizing with an overlay open.
- **Plugin Scanner Diagnostics & Stability**: Improved plugin scanner reliability across DAW hosts and added a non-blocking, themed in-window notice if plugin scanning cannot run during a rescan.
- **Shutdown Stability**: Fixed edge-case stability issues when closing plugin instances.

</details>

---

<details>
<summary><strong>v1.1.0</strong> — September 18, 2026</summary>

<br>

### New Features
- **PH5Ctnr-Inst (Instrument Edition)**: Introduced a dedicated **PH5Ctnr-Inst** plugin (VST3 & AU on macOS; VST3 on Windows) with MIDI input support and instrument-only plugin filtering, available alongside the standard **PH5Ctnr** FX plugin.
- **Strip Mode**: Added a compact Strip Mode toggle (the green arrow button at the bottom of the Container) that collapses the interface to the Container rack alone for saving screen space, and automatically expands when opening the About/License panel.
- **Container Presets (Save, Load & Import)**: Added the Container preset menu (`...`) with **Save as**, **Import**, and a **User** submenu (`.ph5ctnr`) to save, recall, and share full container chains across tracks and projects.
- **Integrated Background Plugin Scanner**: Replaced the legacy scan popup with a built-in background scanner featuring an animated refresh icon, live progress bar, and crash-isolated scanning so problematic third-party plugins cannot crash your DAW. Right-click the scan button for **Clear All Plugins** and **Rescan All Plugins** actions.
- **Resizable Window & Persistent Zoom**: Added a bottom-right resize handle with proportional aspect-ratio scaling in both Full and Strip modes, preserving your preferred window size across sessions.
- **Account Sync Across Instances**: Signing in or logging out in one PH5Ctnr instance now syncs automatically across all other open instances.

### Improvements
- **In-Plugin Update Notifications**: Improved automatic update checking and update prompt handling.
- **Windows & macOS Installer Packaging**: Updated installers on both platforms to bundle both `PH5Ctnr` (FX) and `PH5Ctnr-Inst` (Instrument).

### Bug Fixes
- **Unique FX & Instrument Identifiers**: Fixed a duplicate plugin ID that could cause DAWs to overwrite `PH5Ctnr` (FX) with `PH5Ctnr-Inst`.
- **VST3 Preset & Parameter Recall**: Fixed VST3 hosted plugin parameter saving so plugin states restore reliably in presets and DAW projects, and ensured the UI updates after loading plugins.
- **Strip Mode Hit Areas & Alignment**: Fixed the clickable bounds for the title/About button and refined theme icon symmetry in Strip Mode.
- **Sign-In Persistence**: Improved automatic sign-in renewal reliability.

</details>

---

<div align="center">

<br>

<sub>Need help or found a bug? <a href="https://github.com/ph5cold-sys/PH5Ctnr-Support/issues/new?template=bug_report.yml">Report an issue</a> · <a href="mailto:support@ph5cold.top">support@ph5cold.top</a></sub>

<br><br>

<p>
  <a href="https://ph5cold.top"><img src="assets/ph5cold-logo.png" alt="PH5Cold" width="180" /></a><br>
  <sub>© 2026 PH5Cold. All rights reserved.</sub>
</p>

</div>
