# 🎮 Pacman Game – C Programming Project

![C](https://img.shields.io/badge/language-C-blue)
![Raylib](https://img.shields.io/badge/raylib-5.0-green)
![License](https://img.shields.io/badge/license-MIT-orange)
![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey)

![Pacman Gameplay](screenshots/gameplay.png)

A classic Pacman clone written in **C** using the **Raylib** library. 

---

## ✨ Game Features

### 🎮 Core Gameplay

- Navigate Pacman through mazes, eat all dots to win.
- Avoid ghosts – they chase you with unique behaviors.
- Special items appear randomly and grant bonuses.

### 🍎 Items & Power-Ups

| Item         | Icon | Effect                                                                           |
| ------------ | ---- | -------------------------------------------------------------------------------- |
| **Apple**    | 🍎    | Grants an **extra life** (heart).                                                |
| **Cherry**   | 🍒    | Pacman can **eat ghosts** for a short time; each ghost eaten gives bonus points. |
| **Pepper**   | 🌶️   | Temporarily **increases Pacman's speed**.                                        |
| **Mushroom** | 🍄    | **Reduces health** – lose one life.                                              |

### 👻 Ghosts

- **7 ghost types** (Blinky, Pinky, Inky, Clyde, Berrypie, Rocky, Snowwhite).
- 3 different **movement patterns**.
- When you eat a Cherry, ghosts turn **blue** and can be eaten for extra points.

### 🧩 Difficulty Levels

Three difficulty modes (**Easy, Normal, Hard**) affect:

- **Ghost speed** – faster on higher difficulties.
- **Number of ghosts** – more ghosts appear.
- **Maximum lives** – the maximum number of lives you can have is lower on harder difficulties.
- **Item spawn rates** – frequency of special items.
- **Map layout** – each difficulty uses a different predefined map.

### 📊 High Scores

- Top **10 scores** are saved **per difficulty level**.
- Scores persist across game sessions – stored in the user's system folder:
  - **Windows**: `%APPDATA%\Pacman\rank.txt`
  - **Linux/macOS**: `~/.local/share/pacman/rank.txt`
- You can **clear the scores** from the scoreboard screen (press `Delete`).

---

## 🧠 Implementation Highlights

- **Ghost pathfinding:** a distance field is computed over the grid toward a target tile, and each ghost steps to the neighbor closest to it.
- **Behaviors:** ghosts chase Pacman, wander to random targets, or return to base after being eaten.
- **Modular design:** map, player, ghost, menu, drawing and score logic live in separate C modules.


## 🚀 Building From Source

### Prerequisites

- **CMake** 3.15 or higher
- **A C compiler with C23 support** — this project targets the C23 standard, so you'll need a recent toolchain: GCC 13+, Clang 16+, or MSVC from Visual Studio 2022 17.8+. Older compilers will fail to configure/build with an "unknown standard" or similar error — update your compiler if you hit this.
- **Raylib 5.0**, installed so CMake's `find_package(raylib CONFIG)` can find it (see below)
- **Python 3** (for the asset-embedding script)

### Installing Raylib

`find_package(raylib REQUIRED CONFIG)` needs a Raylib build that was installed with CMake config files, not just a random `.dll`/`.so` sitting somewhere. The easiest reliable way per platform:

**Windows (vcpkg):**
```bash
git clone https://github.com/microsoft/vcpkg
.\vcpkg\bootstrap-vcpkg.bat
.\vcpkg\vcpkg install raylib:x64-windows-static
```
Using the `-static` triplet matters — it's what avoids ending up with an exe that depends on `raylib.dll` at runtime (see Troubleshooting below).

**macOS (Homebrew):**
```bash
brew install raylib
```

**Linux:**
Your distro's package (e.g. `apt install libraylib-dev`) may be too old or missing CMake config files. If `find_package` fails, build Raylib from source and install it:
```bash
git clone https://github.com/raysan5/raylib.git
cd raylib && mkdir build && cd build
cmake .. -DBUILD_SHARED_LIBS=OFF -DCMAKE_BUILD_TYPE=Release
cmake --build .
sudo cmake --install .
```

### Build Steps

```bash
# 1. Clone the repository
git clone https://github.com/mreza127/pacman-game.git
cd pacman-game

# 2. Generate embedded asset files
python scripts/embed_assets.py

# 3. Configure with CMake
mkdir build && cd build
cmake .. -DBUILD_SHARED_LIBS=OFF -DCMAKE_BUILD_TYPE=Release
# On Windows with vcpkg, add:
#   -DCMAKE_TOOLCHAIN_FILE=<path-to-vcpkg>/scripts/buildsystems/vcpkg.cmake -DVCPKG_TARGET_TRIPLET=x64-windows-static

# 4. Build
cmake --build . --config Release
```

The executable will be at:

- `build/Release/Pacman.exe` on **Windows**
- `build/Pacman` on **Linux / macOS**

---

## 🕹️ How to Play

| Key            | Action                                       |
| -------------- | --------------------------------------------- |
| **Arrow keys** | Move Pacman up, down, left, right            |
| **M**          | Return to the main menu                      |
| **Delete**     | Clear all high scores (on scoreboard screen) |
| **ESC**        | Exit the game while playing                  |

---

## 📸 Screenshots

| Main Menu | Gameplay | Scoreboard |
| --- | --- | --- |
| ![Menu](screenshots/menu.png) | ![Game](screenshots/gameplay.png) | ![Scores](screenshots/scoreboard.png) |

---

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

Enjoy the game, and feel free to contribute or report issues! 🎮
