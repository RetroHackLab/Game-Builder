# 🎮 Game Builder — by RetroHackLab

![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20macOS-blue?style=flat-square)
![Shell](https://img.shields.io/badge/Shell-Bash%20%2F%20Unix-4EAA25?style=flat-square&logo=gnu-bash&logoColor=white)
![Language](https://img.shields.io/badge/Code-C%20%7C%20C%2B%2B-00599C?style=flat-square&logo=c%2B%2B&logoColor=white)
![Targets](https://img.shields.io/badge/Targets-PC%20(Win%207%2B)%20%7C%20PS3%20(PSL1GHT)-purple?style=flat-square)
![Open Source](https://img.shields.io/badge/Open%20Source-RetroHackLab-orange?style=flat-square)

> 🚀 **An open-source, Unix-first (`Linux` & `macOS`) shell toolkit to scaffold 3D game projects, generate C/C++ player controllers, and prepare PC (`.exe`) or PlayStation 3 (`PSL1GHT`) builds directly from your terminal.**

---

## ✨ Features

* 🛠️ **Instant Project Scaffolding (`Preparation.sh`):** Creates a structured workspace (`./yourgame`), customizes asset and level folders by genre (**Action**, **Horror**, **Adventure**), and saves age ratings (**+7**, **+12**, **+16**, **Mature +17**, **+18**, **ESRB**) and lot tags to `game.conf`.
* 🕹️ **3D Player C/C++ Generator (`Binary.sh`):** Generates modular C (`player3d.h`, `player3d.c`) and C++ (`main.cpp`) starter code for 3D position, yaw/pitch look, directional movement, and jump physics alongside a ready-to-use `Makefile`.
* 🎯 **Multi-Platform Build Setup (`Compatible.sh`):**
  * 🖥️ **PC (Windows 7+):** Cross-compiles a static Windows `.exe` via `mingw-w64`.
  * 🎮 **PlayStation 3 (Homebrew):** Clones the official `PSL1GHT` SDK repository and outputs step-by-step PS3 ELF/SELF/PKG build instructions.
* ⚡ **Lightweight & Terminal-First:** Zero heavy IDE bloat—runs natively on Linux, macOS, and WSL2.

---

## 📁 Repository Structure

```text
game-builder/
├── 📜 Preparation.sh      # Interactive project, genre, rating & lot setup
├── ⚙️ Binary.sh           # C/C++ 3D player source & Makefile generator
├── 🔄 Compatible.sh       # PC (.exe) cross-compiler & PS3 PSL1GHT setup
├── 📖 README.md           # Project documentation
├── 🤝 CONTRIBUTING.md     # Contribution guidelines
└── 🤖 AI_POLICY.md        # AI usage & disclosure policy
