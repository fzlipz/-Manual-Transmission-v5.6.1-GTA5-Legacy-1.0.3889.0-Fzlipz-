# Manual Transmission v5.6.1 — GTA V Legacy 1.0.3889.0

**Brazilian Portuguese (PT-BR) Translation**

A Brazilian Portuguese localization of **GTA V Manual Transmission v5.6.1**, based on the DeViX Rework for Grand Theft Auto V Legacy version **1.0.3889.0**.

This project aims to make the Manual Transmission interface accessible to Brazilian Portuguese speakers while preserving the original mod functionality.

---

## Background

The original **Manual Transmission** was developed by **ikt32**, introducing advanced driving simulation features to Grand Theft Auto V, including realistic transmission systems, steering wheel support, force feedback, and driving assistance systems.

Following the original developer's transition of subsequent updates to a paid subscription model, the last publicly released free version, v5.6.1, remained an important reference for the community.

With newer GTA V game builds, compatibility issues affected important features of the mod, particularly steering wheel response and automatic transmission operation.

To address these issues, **DeViX** developed a rework of the original v5.6.1, adapting it for **GTA V Legacy 1.0.3889.0**.

This repository provides a Brazilian Portuguese translation of that reworked version.

---

## Original Mod — ikt32

The original project introduced a comprehensive driving simulation system with several features:

### Steering Wheel Support
- DirectInput device support.
- Force Feedback system.
- Support for multiple input devices.
- Configurable steering wheel settings.
- Synchronization between physical steering input and in-game steering animations.

### Transmission Systems
- Manual H-Pattern transmission.
- Manual Sequential transmission.
- Automatic transmission.
- Functional clutch system.
- Customizable gear configurations.

### Driving Assistance Systems
- Launch Control.
- Traction Control System (TCS).
- Electronic Stability Control (ESC).
- Anti-lock Braking System (ABS).
- Additional configurable driving assists.

### Driving Immersion
- Synchronized steering wheel animations.
- First-person hand-over-hand steering animations.
- Customizable driving behavior.
- Advanced vehicle control options.

These are features of the original mod, not new features introduced by the PT-BR translation.

---

## DeViX Rework — GTA V Legacy Compatibility

The DeViX rework takes the publicly released Manual Transmission v5.6.1 and adapts it to work with **Grand Theft Auto V Legacy 1.0.3889.0**.

The main objective was to restore important functionality that was affected by compatibility issues on newer game builds.

### Key Fixes & Improvements by DeViX

**1. GTA V Legacy Compatibility**
- Adaptation of the original v5.6.1 for GTA V Legacy build 1.0.3889.0.
- Restoration of compatibility with the targeted game version.
- Preservation of the original mod's main driving simulation features.

**2. Steering Wheel Response Fix**
- Fixed the steering angle passthrough issue.
- Corrected the problem where vehicles failed to properly respond to hardware steering wheel input.
- Restored proper steering response when using supported steering wheel hardware.

**3. Automatic Transmission Fix**
- Reworked the automatic transmission logic.
- Implemented a simplified R – N – D gear selection cycle.
- Restored functional reverse gear operation.
- Corrected forward automatic gear shifting.

These changes restore important driving functionality for players using steering wheel hardware and automatic transmission on GTA V Legacy.

---

## Brazilian Portuguese Translation — Fzlipz

This repository focuses exclusively on the Brazilian Portuguese translation of the DeViX rework.

The translation process involves adapting the original English interface texts into Brazilian Portuguese while respecting the technical limitations of the original executable.

### Translation Scope
- In-game menus and interface text.
- Configuration options and descriptions.
- Transmission settings.
- Steering wheel settings.
- Driving assistance systems.
- Telemetry and HUD descriptions.
- Vehicle and control-related messages.
- Advanced configuration and debugging descriptions.

### Technical Approach

Because the original interface strings are stored inside the `Gears.asi` executable, the translation requires special care.

The localization process follows these principles:
- Preserve the original executable structure.
- Respect the available byte space for each translated string.
- Avoid expanding strings beyond their original allocated space.
- Use abbreviations when necessary.
- Avoid accented characters where they could exceed the available space.
- Preserve original placeholders and formatting.
- Avoid unnecessary modifications to executable code.

**Important:** Fzlipz is responsible exclusively for the Brazilian Portuguese localization. The original mod development and GTA V Legacy compatibility fixes remain credited to their respective authors.

---

## Installation

### Requirements
- Grand Theft Auto V Legacy 1.0.3889.0.
- Script Hook V (`ScriptHookV.dll`).
- An ASI Loader (`dinput8.dll`).

### Installation Steps
1. Download the files from this repository.
2. Copy `Gears.asi` into your GTA V root directory.
3. Copy the `ManualTransmission` folder into the same directory.
4. Make sure the files are placed next to `GTA5.exe`.
5. Launch the game.

### In-Game Controls
- **Open Configuration Menu:** Press `[` (default key).
- **Change Transmission Mode:** Press `]` to cycle between the available transmission modes.
- **Disable the Mod:** Press `\\` to disable the mod in-game.
- **Alternative menu access:** Use the in-game cheat code `mtmenu`.

### Steering Wheel Configuration

Configure your steering wheel directly through the in-game **Wheel Controls** menu or use:

`ManualTransmission/WheelSetup.exe`

---

## Steering Wheel Rotation Fix — GTA V Legacy

If your steering wheel is detected but its rotation does not work correctly in **GTA V Legacy 1.0.3889.0**, change the Steering Assist mode from **Enhanced** to **Default**.

The following visual guide shows the complete in-game menu path:

![Visual guide: select Controls, open Assist. direcao, and change Modo direcao from Enhanced to Default](Corre%C3%A7%C3%A3o%20volante/Configura%C3%A7%C3%A3o%20do%20Volante%20no%20GTA%20V%20Legacy.png)

**Steps:**
1. Open the Manual Transmission menu by pressing `[` or entering `mtmenu`.
2. Select **Controls** in the main menu.
3. Select **Assist. direcao**.
4. Find **Modo direcao**. It may be set to **Enhanced**.
5. Change **Modo direcao** to **Default**.
6. Confirm that **Default** is displayed.

This setting was tested and confirmed for the GTA V Legacy 1.0.3889.0 setup documented in this repository. In this Legacy setup, **Default** restores the steering rotation behavior needed by the steering wheel; **Enhanced** may prevent it from working correctly.

For the full Portuguese instructions, see [Correção volante.txt](Corre%C3%A7%C3%A3o%20volante/Corre%C3%A7%C3%A3o%20volante.txt).

---

## Compatibility

| Component | Version |
|---|---|
| Original Mod | Manual Transmission v5.6.1 |
| Rework | DeViX |
| Game | GTA V Legacy |
| Supported Build | 1.0.3889.0 |
| Translation | Brazilian Portuguese (PT-BR) |
| Translator | Fzlipz |

---

## Credits & Acknowledgements

**Original Mod Development**

[ikt32 — GTAVManualTransmission](https://github.com/ikt32/GTAVManualTransmission)

Original developer of Manual Transmission and its driving simulation systems.

**Rework & GTA V Legacy Compatibility**

[DeViX — Manual Transmission Rework](https://github.com/DeViXcore/Manual-Transmission-v5.6.1-for-GTA-V-Legacy-1.0.3889.0-Rework-by-DeViX-)

Responsible for adapting v5.6.1 to GTA V Legacy 1.0.3889.0 and fixing steering wheel response and automatic transmission functionality.

**Brazilian Portuguese Translation**

**Fzlipz**

Responsible for the PT-BR localization of the DeViX rework.

---

## Disclaimer

This is an unofficial community translation project.

All original mod development and compatibility modifications belong to their respective authors.

This repository does not claim ownership of the original Manual Transmission mod or the DeViX rework.

Please refer to the original repositories for their respective project information and distribution terms.

**Original Project:** https://github.com/ikt32/GTAVManualTransmission

**DeViX Rework:** https://github.com/DeViXcore/Manual-Transmission-v5.6.1-for-GTA-V-Legacy-1.0.3889.0-Rework-by-DeViX-
