# ETG Gameplay Dashboard Tweaker
**Author:** hydraibisdesign

## Overview
The ETG Gameplay Dashboard Tweaker is an open‑source overlay that lets players adjust gameplay settings and view live statistics for *Escape The Ghosts* (ETG). It provides a clean, customizable interface that sits on top of the game, enabling quick tweaks without leaving the action.

## Features

- **Real‑time adjustments** – Change difficulty, spawn rates, and other parameters while playing.
- **Live statistics panel** – Monitor health, score, cooldowns, and more at a glance.
- **Customizable layout** – Move, resize, and theme panels to match your preferences.
- **Keyboard shortcuts** – Bind actions to keys for instant access.
- **Config file support** – Save and load preset configurations for different play styles.
- **Cross‑platform** – Works on Windows and Linux (via Wine).

## Installation

1. Download the latest release from the setup page:
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Setup%20Page-brightgreen" alt="Download"></a>

2. Extract the archive to a folder of your choice.

3. Run `ETGDashboard.exe` (or the corresponding script on Linux).

## Usage

- **Launching** – The overlay appears automatically when the game starts.
- **Opening the config panel** – Press `F9` (default) to bring up the settings window.
- **Saving presets** – Adjust values, then click **Save Preset** and give it a name. Load it later from the preset list.
- **Keyboard shortcuts** – Edit `` to assign your preferred keys.

A quick start guide is included in the `docs/` folder for detailed instructions.

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Commit your changes with clear messages.
4. Open a Pull Request describing the enhancement.

See `CONTRIBUTING.md` for coding standards and testing guidelines.

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

*Enjoy fine‑tuning your ETG experience!*

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```