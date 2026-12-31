# Sonic.Exe: Nightmare Beginning — Nintendo Switch Port
<p align="center">
  <img width="256" height="256" alt="coverja" src="https://github.com/user-attachments/assets/55f7f67c-8228-48e6-987c-87425242ff11" />
</p>

An unofficial port of the fan-made game **Sonic.Exe: Nightmare Beginning** for modded Nintendo Switch consoles (Atmosphere) based on the **gmrunner** engine.

The port is based on resources from the Android version, adapted for stable operation on the Nintendo Switch while retaining the original touchscreen controls and supporting physical buttons.

---

## Port Features
* **Dual Control:** Both the physical buttons on the Joy-Con and Pro Controller and an adapted touchscreen interface with on-screen buttons work.
* **Adapted Assets:** Assets from the Android build have been reconfigured for compatibility with `gmrunner` on the Switch.
* **Modes:** Supports both handheld and docked modes.

---

## Installation

Manual installation via `gmrunner`
> **Note:** A standard, unmodified Android APK file will not work “out of the box”—it requires the adapted resources from this repository to run.

1. Download the latest version of the **gmrunner** engine for Nintendo Switch (`gmrunner.nro`).
2. Create a folder named `/switch/SonicExeNightmareBeginning/` on your SD card and place `gmrunner.nro` inside it.
3. Download the adapted resource files from this repository (or extract them from the APK using the changes from the project) and copy them to the same folder next to the `.nro` file.

## Running on Nintendo Switch
> **Important:** Do not run the port through the standard applet mode (via the “Album” menu), or the game may crash due to insufficient RAM.

1. Open the **Homebrew Menu** via **Title Override** (hold down the **R** button while launching any installed game).
2. Select **Sonic.Exe: Nightmare Beginning** from the list and launch it.
3. Or you can install my NSP file for this 

## Acknowledgments
* **JaizKoys** — for creating the original game *Sonic.Exe: Nightmare Beginning*.
* The developers at **gmrunner** — for the engine that allows GameMaker games to run on Nintendo Switch.
