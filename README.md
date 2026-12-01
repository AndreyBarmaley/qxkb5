# QXKB5

Lightweight X11 keyboard layout indicator and switcher for the system tray, built with C++, Qt (Qt5/Qt6), and XCB.

Unlike legacy indicators that rely on Xlib or periodic polling, **QXKB5** listens directly to X11/XKB events via a dedicated `xcb` event loop, resulting in minimal CPU and memory overhead.

## Features

* **Per-Window Layout Memory:** Automatically remembers and restores keyboard layouts based on window `WM_CLASS`.
* **Flexible Window Modes:**
  * `normal` — remembers the last active layout used in the window.
  * `first` — switches to a preferred default layout when the window is focused, while still allowing manual switching.
  * `fixed` — strictly locks a specific layout for the window (e.g., always English in a terminal) and prevents accidental switching.
* **Customizable Tray Icon:**
  * **Text Mode:** Renders layout codes (`en`, `ru`, etc.) with customizable font, text color, and background (solid or transparent).
  * **Picture Mode:** Uses built-in country/language flags or custom `.png` icons from a user-defined directory.
* **Window Title Indicator:** Optionally appends the active layout label directly to the focused window's title bar (e.g., `%{title} [%{label}]`).
* **Startup XKB & Xmodmap Integration:** Automatically applies custom `setxkbmap` rules and loads `/etc/X11/Xmodmap` or `~/.Xmodmap` on launch and keyboard reconnection.
* **Audio Feedback:** Optional click sound notification when switching layouts.
* **Global JSON Configuration:** Supports passing a pre-configured JSON file via CLI (`--config`) alongside persistent local user settings.

## Screenshots

![Main Settings](https://user-images.githubusercontent.com/8620726/153600547-b1033df9-2a63-4a2d-a5f2-7855c8b2c6db.png)  
![Window Rules](https://user-images.githubusercontent.com/8620726/153603553-34ff0e44-e7b2-47b4-b673-b7c3d4067bd8.png)  

## Dependencies

* C++17 compiler (GCC / Clang)
* Qt 5 or Qt 6 (`Core`, `Gui`, `Widgets`, `Multimedia`)
* `libxcb`, `libxcb-xkb`, `libxkbcommon`, `libxkbcommon-x11`

## Build & Run

```bash
git clone https://github.com
cd qxkb5
qmake
make
./qxkb5
```

### Command-Line Options

```text
Usage: qxkb5 [options]
Xkb switcher based on xcb and Qt

Options:
  -h, --help            Displays help on commandline options.
  -v, --version         Displays version information.
  -c, --config <file>   Load global configuration file (JSON format).
```

### Example Global Config (`config.json`)

```json
{
  "debug": false,
  "startup:cmd": "setxkbmap -layout \"us,ru(winkeys)\" -option \"\" -option grp:caps_toggle,grp_led:scroll",
  "background:transparent": false,
  "background:color": "#191970",
  "text:color": "#FFFFFF",
  "label:font": "Arial, 16",
  "picture:mode": false,
  "sound": true,
  "title:change": false,
  "title:format": "%{title} [%{label}]",
  "windows:skip": ["qxkb5", "Conky"]
}
```

## License

This project is licensed under the **GNU General Public License v3.0 (GPLv3)**.
