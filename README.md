# DInput8 SDL Wrapper

A drop-in `dinput8.dll` proxy that presents an [SDL3](https://libsdl.org/) gamepad to a game as a regular DirectInput joystick. Use it to get modern controller support (Xbox, PlayStation, Switch, and anything SDL knows about, with hotplugging and rumble) in games that only speak DirectInput 8.

Keyboard and mouse always pass straight through to the real DirectInput; only joystick/gamepad devices are replaced.

## Features

- SDL3 gamepad exposed to the game as a DirectInput 8 gamepad (6 axes, up to 32 buttons, 1 POV hat)
- Works with both the ANSI (`IDirectInput8A`) and Unicode (`IDirectInput8W`) interfaces
- Real joystick/gamepad devices can be hidden so the game only sees the SDL pad
- Fully remappable axes and buttons through an INI file (including triggers as axes or buttons, axis inversion, deadzone)
- Rumble through DirectInput force feedback (constant, ramp, square, sine, triangle), with strength and per-motor weights
- Controller otplugging support: the virtual pad can be reported even when no controller is connected
- Fixed VID/PID reported to the game, so saved in-game controller settings survive switching physical pads
- Supports buffered (`GetDeviceData`) and immediate (`GetDeviceState`) input
- `gamecontrollerdb.txt` support for controllers SDL doesn't map out of the box
- Optional log file for troubleshooting

## Installation

1. Build the DLL (see [Building](#building)), or grab a prebuilt one that matches your game's bitness.
2. Copy `dinput8.dll`, `SDL3.dll` (same bitness) and `dinput8_sdl.ini` into the game's folder, next to the game's `.exe`. If you built with `DINPUT8_FETCH_SDL3=ON`, SDL3 is linked in statically and `SDL3.dll` is not needed.
3. (Optional) Put a `gamecontrollerdb.txt` there too.
4. Launch the game.

To uninstall, delete `dinput8.dll` (and the ini/log files) from the game folder.

> **Bitness matters.** The DLL must match the game executable: use a 32-bit (`Win32`) build for 32-bit games and a 64-bit (`x64`) build for 64-bit games.

## Configuration

All settings live in `dinput8_sdl.ini` next to `dinput8.dll`. Every key is optional; a missing file or key falls back to the built-in default. The effective settings are echoed at the top of `dinput8_sdl.log` when logging is enabled.

### `[General]`

| Key | Default | Description |
| --- | --- | --- |
| `Log` | `0` in the shipped ini (`1` if the file/key is missing) | Write `dinput8_sdl.log` next to the DLL (rewritten every run) |
| `HideRealPads` | `1` | Hide real joystick/gamepad devices from the game |
| `AlwaysPresent` | `1` | Report the virtual pad even when no controller is connected (needed for hotplugging) |
| `PadIndex` | `0` | Which SDL gamepad to use (falls back to 0 if out of range) |
| `ProductName` | `SDL Gamepad` | Device name the game sees |
| `VendorID` | `045E` | USB vendor ID (hex) reported to the game |
| `ProductID` | `028E` | USB product ID (hex) reported to the game (default is an Xbox 360 pad) |

### `[Input]`

| Key | Default | Description |
| --- | --- | --- |
| `StickDeadzone` | `8` | Stick deadzone in percent (0-90) |
| `TriggerThreshold` | `30` | Pull distance (percent) at which a trigger counts as a button press |
| `DPadAsPOV` | `1` | Report the d-pad as a POV hat; set `0` to map it to buttons instead |

### `[Axes]`

The game sees 6 axes in DirectInput order: X, Y, Z, Rx, Ry, Rz (`Axis0`-`Axis5`).

Sources: `LeftX`, `LeftY`, `RightX`, `RightY`, `LeftTrigger`, `RightTrigger`, `Triggers` (combined: left pushes up, right pushes down, like an Xbox 360 pad through DirectInput), `None`.

`Invert0`-`Invert5` = `1` flips the matching axis.

### `[Buttons]`

Up to 32 buttons (`Button0`-`Button31`); the game sees them as buttons 1..N.

Sources: `A`, `B`, `X`, `Y`, `Back`, `Start`, `Guide`, `LeftStick`, `RightStick`, `LeftShoulder`, `RightShoulder`, `DPadUp`, `DPadDown`, `DPadLeft`, `DPadRight`, `Misc1`, `Touchpad`, `LeftTrigger`, `RightTrigger` (trigger as button), `None`.

`A/B/X/Y` follow Xbox positions (A = bottom, B = right, X = left, Y = top), so on PlayStation pads A = Cross, B = Circle, X = Square, Y = Triangle.

`ButtonCount` = `0` means automatic (highest assigned button), otherwise the count is forced.

### `[Rumble]`

| Key | Default | Description |
| --- | --- | --- |
| `Enabled` | `1` | `0` = don't advertise force feedback to the game |
| `Strength` | `100` | Overall strength in percent (0-200, capped at full power) |
| `LowMotor` | `100` | Low-frequency motor weight in percent (0-200) |
| `HighMotor` | `100` | High-frequency motor weight in percent (0-200) |

## Custom controller mappings

If SDL sees a controller but has no gamepad mapping for it, the log lists its GUID. Add a line for that GUID to `gamecontrollerdb.txt`. The wrapper looks for this file in:

1. the folder containing `dinput8.dll`
2. the game executable's folder
3. the current working directory

The first one found is given to SDL before initialisation; others are layered on top. (The `SDL_GAMECONTROLLERCONFIG_FILE` environment variable takes priority if set.)

## Building

Requirements: Windows, CMake 3.20+, and a C++17 compiler (MSVC recommended; MinGW also works). The DirectX headers (`dinput.h`) and `dxguid` come with the Windows SDK / MinGW-w64.

By default the project links against the prebuilt **SDL3 VC development package** (`SDL3-devel-<version>-VC`) as a shared library. Extract it to `ThirdParty/SDL3-VC` so it looks like this:

```
ThirdParty/SDL3-VC/
├── cmake/        (SDL3Config.cmake)
├── include/SDL3/
└── lib/
    ├── x64/      (SDL3.lib, SDL3.dll)
    └── x86/      (SDL3.lib, SDL3.dll)
```

If it lives elsewhere, pass `-DDINPUT8_SDL3_DIR=<path>`. After building, `SDL3.dll` is copied next to `dinput8.dll`.

```bat
:: 32-bit (for 32-bit games)
cmake -S . -B build32 -A Win32
cmake --build build32 --config Release

:: 64-bit (for 64-bit games)
cmake -S . -B build64 -A x64
cmake --build build64 --config Release
```

The output is `dinput8.dll`, `SDL3.dll` and a copy of `dinput8_sdl.ini` in the build output folder (e.g. `build32/Release/`).

### CMake options

| Option | Default | Description |
| --- | --- | --- |
| `DINPUT8_FETCH_SDL3` | `OFF` | `OFF`: use the SDL3-VC package in `DINPUT8_SDL3_DIR` as a shared library and copy `SDL3.dll` next to the proxy. `ON`: download SDL3 and link it statically, producing a single `dinput8.dll` |
| `DINPUT8_SDL3_DIR` | `ThirdParty/SDL3-VC` | Root of the extracted SDL3 VC development package |
| `DINPUT8_SDL3_TAG` | `release-3.2.0` | SDL3 git tag to fetch when `DINPUT8_FETCH_SDL3=ON` (any 3.2.x or newer release tag) |
| `DINPUT8_INSTALL_DIR` | *(empty)* | If set, copy `dinput8.dll` to this folder after each build |
| `DINPUT8_INI_FILE` | `dinput8_sdl.ini` | Config file copied next to the DLL after building |

## How it works

The game loads this `dinput8.dll` instead of the system one. `DirectInput8Create` forwards to the real DLL in the Windows system directory and, when called by the game executable itself, wraps the returned `IDirectInput8A` or `IDirectInput8W` interface (whichever the game asked for):

- Device enumeration filters out real joysticks/gamepads (if `HideRealPads=1`) and adds one virtual gamepad.
- Creating that device returns a fake `IDirectInputDevice8A` fed by SDL3 gamepad state and rumble.
- Calls from other modules (for example SDL's own enumeration code in `SDL3.dll`) see the real, unfiltered DirectInput.

## Limitations

- Games that use a custom data format with `SetDataFormat` must request `DIJOYSTATE` or `DIJOYSTATE2` sized state; other sizes are rejected.
- SDL has a single rumble slot, so with several force-feedback effects playing at once, the most recently started one wins.
- The virtual device always has 6 axes and 1 POV hat.

## Project layout

```
.
├── CMakeLists.txt
├── dinput8_sdl.ini        # default configuration
├── ThirdParty/
│   └── SDL3-VC/           # SDL3 VC development package
└── src/
    ├── dinput8_sdl3.cpp   # the proxy
    └── dinput8.def        # exports DirectInput8Create
```

## Troubleshooting

- **Nothing happens / pad not detected:** set `Log=1` in the ini, run the game once, and check `dinput8_sdl.log`.
- **"joystick present but not a mapped gamepad":** add the GUID from the log to `gamecontrollerdb.txt`.
- **Game ignores the DLL:** check that the DLL's bitness matches the game and that it sits next to the game `.exe`.
- **Game fails to start or the DLL won't load:** `SDL3.dll` (same bitness as the game) must be next to `dinput8.dll`.
- **Wrong buttons:** remap them in `[Buttons]`/`[Axes]`.
- **Game reports no controller at startup:** keep `AlwaysPresent=1`.

## Credits

Built on [SDL3](https://libsdl.org/) (zlib license).
