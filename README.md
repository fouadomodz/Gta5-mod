
[README.md](https://github.com/user-attachments/files/36266648/README.md)
# Gta5-mod# FOUADO.JAILBREAK — GTA-style Mod Menu UI Prototype

A standalone C++20 cyberpunk-blue menu shell with controller-only navigation.
This project is deliberately **not connected to GTA V**: it does not read or
write game memory, inject code, patch executables, bypass platform security,
or alter online gameplay. The labels are UI demonstration placeholders only.

## Scope and platform note

The included build targets desktop systems with SDL2 so the UI and controller
behavior can be compiled and tested immediately. It is not a PS4 ELF/package
and cannot be deployed to a PS4 as-is. Authorized PS4 homebrew development
requires a compatible, legally obtained SDK/toolchain and platform-specific
input, graphics, packaging, and signing work. This repository intentionally
does not include exploit, jailbreak, game-injection, or anti-cheat bypass steps.

## Features

- C++20, CMake, SDL2
- D-pad navigation
- A / Cross: activate selected demo option
- B / Circle: back/status
- Start / Options: hide or show menu
- Left/right D-pad: change category
- Cyberpunk blue palette and grid layout
- Controller hot-plug detection through SDL game-controller events
- No external font or asset dependency

Button naming depends on SDL's controller mapping. On some controllers SDL
maps the physical Cross button to `SDL_CONTROLLER_BUTTON_A`; verify the mapping
for your device.

## Project layout

```text
fouado_gta_menu_prototype/
├── CMakeLists.txt
├── README.md
├── include/
│   ├── app.hpp
│   ├── controller.hpp
│   ├── menu.hpp
│   ├── renderer.hpp
│   └── types.hpp
├── src/
│   ├── app.cpp
│   ├── controller.cpp
│   ├── main.cpp
│   ├── menu.cpp
│   └── renderer.cpp
└── tests/
    └── MANUAL_TEST_PLAN.md
```

## Build (desktop prototype)

Requirements:
- CMake 3.20+
- C++20 compiler (GCC 11+, Clang 13+, or recent MSVC)
- SDL2 development package with CMake config files

### Linux (Debian/Ubuntu)

```bash
sudo apt install build-essential cmake libsdl2-dev
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
./build/fouado_menu
```

### Windows (vcpkg example)

```powershell
vcpkg install sdl2:x64-windows
cmake -S . -B build -DCMAKE_TOOLCHAIN_FILE="$env:VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake"
cmake --build build --config Release
.\build\Release\fouado_menu.exe
```

### macOS (Homebrew)

```bash
brew install cmake sdl2
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
./build/fouado_menu
```

## Controls

| Input | Action |
|---|---|
| D-pad Up / Down | Select item |
| D-pad Left / Right | Change category |
| A / Cross (SDL mapping) | Toggle selected demo option |
| B / Circle (SDL mapping) | Back / status |
| Start / Options (SDL mapping) | Hide or show menu |
| Window close | Exit |

## Architecture

- `Controller`: translates SDL controller events into application actions.
- `Menu`: owns categories, selection, and UI-only toggle state.
- `Renderer`: draws the interface using SDL's 2D renderer and a tiny built-in
  bitmap font.
- `App`: owns the event loop and connects controller, menu, and renderer.

## Testing

See `tests/MANUAL_TEST_PLAN.md`. There are no game integration tests because
there is no game integration layer in this safe standalone prototype.

## Extending responsibly

Keep game-independent UI logic separate from any future authorized sandbox
plugin. Any platform-specific backend should be documented, permissioned, and
tested independently. Do not use this prototype to interfere with online
services or other players.
