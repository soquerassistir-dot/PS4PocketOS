# PS4 Pocket OS

![Status](https://img.shields.io/badge/STATUS-In_Development-orange?style=for-the-badge)
![License](https://img.shields.io/badge/PROJECT-Open_Source-brightgreen?style=for-the-badge)
![Platform](https://img.shields.io/badge/TARGET-ARMv7-blue?style=for-the-badge)
![Graphics](https://img.shields.io/badge/GRAPHICS-OpenGL_ES_2.0-purple?style=for-the-badge)
![Build](https://img.shields.io/badge/DESKTOP-Windows-informational?style=for-the-badge)
![Stage](https://img.shields.io/badge/STAGE-Experimental-lightgrey?style=for-the-badge)

**A PlayStation 4-inspired operating system experience for low-end hardware.**

PS4 Pocket OS is an experimental operating system project focused on bringing a console-like experience to affordable hardware, particularly the Game Stick Lite 4K M8 powered by the Rockchip RK3032.

The goal is to create more than a visual theme. We want a complete, interactive environment with a custom graphical shell, user profiles, game library, settings, emulator integration, and an online ecosystem.

The project takes inspiration from the PlayStation 4 interface while maintaining its own identity, architecture, and services.

> **Project status:** Early development. The graphical shell and underlying system are being developed progressively. Hardware compatibility and performance must be verified on the actual target device.

---

## Vision

PS4 Pocket OS aims to transform a small, inexpensive retro gaming device into a more complete console-like platform.

The experience should feel modern, responsive, and visually rich without overwhelming the limited hardware.

Our priorities are:

- A polished console-style interface.
- Smooth animations and transitions.
- Efficient memory and CPU usage.
- Multiple local user profiles.
- Game library and emulator integration.
- A dedicated online ecosystem.
- Expandability without sacrificing performance.

## Interface

The graphical shell is inspired by the PlayStation 4 home experience.

Planned interface elements include:

- Animated blue backgrounds and dynamic waves.
- Horizontal game carousel.
- Game covers and selection animations.
- Top status bar.
- Game library.
- User profiles and avatars.
- Settings and system menus.
- Recently played games and favorites.
- In-game Quick Menu.

The interface should retain its visual personality even on low-end hardware.

### Animation and Performance

Performance does not mean removing every visual effect.

PS4 Pocket OS intends to use lightweight rendering techniques, optimized textures, controlled animation rates, and optional graphical effects.

The desktop development build can offer additional visual effects, while the target device will use optimized rendering settings.

---

## Planned Features

### 1. Graphical Shell
- Console-inspired home screen.
- Animated backgrounds.
- Horizontal navigation.
- Library and settings interfaces.
- Smooth transitions and selection effects.

### 2. User Profiles
- Multiple local accounts.
- Custom usernames and avatars.
- Individual preferences.
- Per-user game history.
- Favorites and profile settings.

### 3. Game Library
- Game cover management.
- Recently played games.
- Favorites.
- Emulator integration.
- Game metadata.

### 4. Quick Menu
An in-game overlay designed to provide system functions without unnecessarily terminating the running emulator.

Planned options:

- Return to game.
- Switch user.
- Save and load states where supported.
- Take screenshots.
- Controller settings.
- Close game.

### 5. Pocket Network
A dedicated online ecosystem for PS4 Pocket OS.

Planned services:

- Online accounts.
- Friends.
- User profiles.
- Activity and messages.
- Achievements and trophies.
- Cloud save synchronization.

Pocket Network is an independent project service and is not affiliated with or connected to Sony PlayStation Network.

### 6. Pocket Play
An experimental game streaming initiative.

Potential integrations include PC game streaming and compatible cloud gaming services.

Actual availability will depend on hardware decoding, network capabilities, memory usage, and software compatibility.

### 7. System Management
- System settings.
- Controller configuration.
- Display and audio settings.
- Storage management.
- System updates.
- Recovery mechanisms.

---

## Target Hardware

The initial target is the Game Stick Lite 4K M8 family.

| Component | Target |
|---|---|
| SoC | Rockchip RK3032 |
| CPU | ARM Cortex-A7 |
| GPU | Mali-400 MP |
| Architecture | ARMv7 |
| RAM | Approximately 256 MB DDR3 |
| Original OS | Embedded Linux |
| Graphics target | OpenGL ES 2.0 |

Some hardware specifications are based on community reverse-engineering and still require direct verification.

PS4 Pocket OS is not intended to run the original PlayStation 4 operating system or execute native PS4 games.

---

## Technology

The project is being developed with a lightweight architecture.

Technologies under consideration or evaluation:

- **C++** — Core application and system components.
- **SDL2** — Windowing, input, and rendering support.
- **OpenGL ES 2.0** — Graphics rendering for the target GPU.
- **Buildroot** — Embedded Linux root filesystem.
- **RetroArch** — Emulator frontend.
- **JSON** — Lightweight local configuration and profile data.

The desktop development environment will initially use Windows, while the intended embedded target is Linux on ARMv7.

The Windows build and the embedded Linux build will be separate targets sharing the same core architecture wherever practical.

---

## Development Roadmap

### Phase 1 — Graphical Shell
- [ ] Project structure.
- [ ] Windows development build.
- [ ] Home screen.
- [ ] Animated background.
- [ ] Game carousel.
- [ ] Keyboard and controller navigation.
- [ ] Quick Menu.
- [ ] Settings interface.

### Phase 2 — Local System
- [ ] User profiles.
- [ ] Persistent profile data.
- [ ] Game library.
- [ ] Favorites and history.
- [ ] Emulator integration.
- [ ] Per-user settings.

### Phase 3 — Embedded Port
- [ ] ARMv7 compilation.
- [ ] SDL2 and graphics integration.
- [ ] Mali-400 compatibility.
- [ ] Memory optimization.
- [ ] Controller support.
- [ ] Testing on the actual Game Stick.

### Phase 4 — Pocket Network
- [ ] Account system.
- [ ] Authentication.
- [ ] Friends and profiles.
- [ ] Activity system.
- [ ] Achievements.
- [ ] Cloud saves.

### Phase 5 — Advanced Features
- [ ] Pocket Play experiments.
- [ ] USB Wi-Fi support.
- [ ] Bluetooth controller support.
- [ ] OTA updates.
- [ ] Recovery environment.
- [ ] Further performance optimization.

Roadmap items are goals, not claims of completed functionality.

---

## Design Philosophy

PS4 Pocket OS follows three main principles:

**1. Visual Quality**

A lightweight system should not have to look outdated. Animations, transitions, and visual details are important parts of the experience.

**2. Performance**

Every graphical effect and background service must justify its resource consumption. Memory and CPU usage must be considered from the beginning.

**3. Expandability**

The system should be modular. New features, emulators, services, and interface components should be added without turning the entire operating system into a collection of hardcoded solutions.

---

## Project Safety

Development and testing should use a separate experimental microSD card.

The original Game Stick firmware and original microSD card must remain untouched.

Hardware compatibility must be established through testing rather than assumptions.

---

## Disclaimer

PS4 Pocket OS is an independent, community-oriented experimental project.

It is not developed, sponsored, endorsed, or supported by Sony Interactive Entertainment.

PlayStation and PS4 are trademarks of Sony Interactive Entertainment. The project uses them only to describe its design inspiration.

---

## Contributing

Contributions, technical research, hardware testing, optimization ideas, and development assistance are welcome.

The long-term objective is to build a functional, extensible, and visually impressive console-like operating environment for hardware that was never designed to run something like this.

**Small hardware. Big ambitions.**
