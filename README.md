# KKManager‑ReShade‑Companion

**Author:** AshKingExpiate

**Category:** Games – Trainers & Mods

**Domain:** gaming‑utilities

---

## Overview

KKManager‑ReShade‑Companion is an open‑source helper that works alongside **KKManager** to simplify the handling of ReShade configurations and profiles. It lets you switch visual presets, adjust shader settings, and keep everything organized per‑game, improving your gaming experience without the hassle of manual file edits.

---

## Features

- **Profile Management** – Create, save, and switch between multiple ReShade profiles per title.
- **Seamless KKManager Integration** – Detects KKManager installations automatically and adds ReShade options to its interface.
- **In‑Game Overlay** – Quick‑access overlay to toggle shaders, adjust intensity, and preview changes while playing.
- **Settings Sync** – Export and import profile bundles to share with friends or across devices.
- **Windows Compatibility** – Works with modern Windows 10/11 builds.
- **Open‑Source** – Licensed under MIT, contributions are welcome.

---

## Installation

1. Download the latest release from the **Setup Page**:
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Extract the archive to a folder of your choice.

3. Run **KKManager‑ReShade‑Companion.exe** – the program will locate your KKManager installation automatically.

4. Follow the on‑screen prompts to create your first ReShade profile.

---

## Usage

### Creating a Profile

1. Open the companion application.
2. Click **New Profile** and give it a descriptive name.
3. Select the game executable you want to associate with the profile.
4. Choose the desired ReShade shaders and set their default parameters.
5. Click **Save** – the profile is now listed under the selected game.

### Switching Profiles In‑Game

- Press **F9** (default) to bring up the overlay.
- Use the arrow keys or mouse to select a different profile.
- Changes apply instantly without restarting the game.

### Export / Import

- **Export:** Right‑click a profile → **Export Bundle** → choose a destination folder.
- **Import:** Drag a previously exported bundle onto the main window or use **Import Bundle** from the menu.

---

## Contributing

Contributions are encouraged! Please:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Commit your changes with clear messages.
4. Open a pull request describing the improvement.

See the `CONTRIBUTING.md` file for detailed guidelines.

---

## License

This project is licensed under the **MIT License**. See the `LICENSE` file for full details.

---

## Support

If you encounter any issues or have questions, please open an **Issue** on GitHub.

Happy gaming!

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```