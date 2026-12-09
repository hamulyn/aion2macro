# Aion2Macro Next

A Windows macro tool for **Aion 2** with screen-based class and skill preset detection, an in-game status overlay, and light and dark themes.

> [!WARNING]
> ## Created for Unpacked NCG Client. Never use this on Vanilla.
> **Use at your own risk. NCSOFT prohibits macro programs in Aion 2 and has been banning accounts.** Using this tool can get your account suspended permanently, whether the game is focused or not. This project has no feature to hide itself from anti-cheat, and none will be added. It is not affiliated with or endorsed by NCSOFT.

## Contents
- [Features](#features)
- [Installation](#installation)
- [Quick start](#quick-start)
- [The main window](#the-main-window)
- [Macros](#macros)
- [Class and preset detection](#class-and-preset-detection)
- [Game window and background input](#game-window-and-background-input)
- [Overlay and hotkeys](#overlay-and-hotkeys)
- [Profiles, appearance and tray](#profiles-appearance-and-tray)
- [Troubleshooting](#troubleshooting)

## Features
- Macros that loop while you hold a key, or toggle on and off.
- A different rotation on the same key for each class and skill preset.
- Class and preset detection from icons on screen.
- Click-through overlay showing class, preset and macro state.
- Optional, experimental keyboard input while the game is in the background.
- Profiles in JSON, light and dark mode, minimize to system tray.

## Installation
There is no installer. The program is a single file.

**Requirements:** Windows 10 or 11, 64-bit. Nothing else needs to be installed.

1. Download `Aion2MacroNext.exe`.
2. Put it in a folder of its own where you can write, such as a folder in Documents. Log files are created next to it.
3. Run it.

The file is not digitally signed, so Windows may warn you about an unknown publisher the first time. Only run copies you got from the official download page of this project.

## Quick start
1. Start the game in **Windowed** or **Borderless** mode. The overlay and screen reading may not work in exclusive fullscreen.
2. Open Aion2Macro Next.
3. On the **Game** page, pick the Aion 2 window from the list.
4. On the **Macros** page, select the example macro, or click **+ New macro**.
5. Set a **Trigger key** (for example `XButton1`, a mouse side button).
6. Add the steps of your rotation.
7. Turn on **Macro enabled**.
8. Go to the game and hold the trigger key.

The first macro can use class `*` and preset `*`, so you do not need to set up detection to try it.

## The main window
**Top bar** (always visible)

| Item | Meaning |
|---|---|
| Game | `Focused`, `In background` or `Not found` |
| Class / Preset | What was detected. A `*` after the value means the last reading failed and the previous value is being kept |
| Macro | `Ready`, `Suspended` or the name of the running macro |
| Light / Dark mode | Switches the theme |
| Suspend macros | Stops everything until you resume |

Everything you change is saved automatically. Changing a macro or detection setting stops any running macro.

**Side menu:** Macros, Detection, Game, Overlay and hotkeys, Program, Help. The macro list shows the class, preset and repeat mode of each macro.

## Macros

### Settings
| Setting | What it does |
|---|---|
| Name | Shown in the list and on the overlay |
| Trigger key | The key that starts the macro. Click **● Record**, or type it |
| Class | `*` for any class, or one specific class |
| Preset | `*` for any preset, or 1, 2, 3 |
| Repeat mode | **While the key is held** or **Toggle on and off with the key** |
| Pause between cycles (ms) | Wait before the rotation starts again |
| Macro enabled | Only enabled macros respond |
| Key also reaches the game | The game receives the trigger key too |

**Repeat modes**
- **While the key is held:** loops as long as you hold the trigger and stops when you release it.
- **Toggle:** press once to start, press again to stop. It also stops when the game loses focus.

**Same key, different rotations:** several macros can share a trigger key. When you press it, the most specific match runs: class + preset first, then class only, then preset only, then `*`. If none matches, the key is passed on normally.

### Steps
Steps run from top to bottom.

| Action | Meaning |
|---|---|
| Tap | Press, hold for **Hold (ms)**, release |
| Hold down | Press and keep pressed |
| Release | Release a key pressed earlier |
| Wait | Do nothing, only wait |

**After (ms)** is the delay after the step. Put several keys in one step, separated by spaces, to press them together. When a macro stops, every key it was holding is released.

Example: a three-skill rotation

| Action | Keys | Hold (ms) | After (ms) |
|---|---|---|---|
| Tap | `1` | 30 | 120 |
| Tap | `2` | 30 | 120 |
| Tap | `LShift 3` | 30 | 250 |

### Key names
| Type | Names |
|---|---|
| Letters and numbers | `a`, `q`, `1`, `9` |
| Function keys | `F1` … `F12` |
| Common keys | `Space`, `Tab`, `Enter`, `Escape`, `Backspace`, `CapsLock` |
| Navigation | `Up`, `Down`, `Left`, `Right`, `Home`, `End`, `PgUp`, `PgDn`, `Insert`, `Delete` |
| Modifiers | `LShift`, `RShift`, `LCtrl`, `RCtrl`, `LAlt`, `RAlt` |
| Numpad | `Numpad0` … `Numpad9`, `NumpadAdd`, `NumpadSub`, `NumpadEnter` |
| Mouse | `LButton`, `RButton`, `MButton`, `XButton1`, `XButton2`, `WheelUp`, `WheelDown` |

For trigger keys, add `^` for Ctrl, `!` for Alt, `+` for Shift and `#` for Win. Example: `^q` is Ctrl+Q. The mouse wheel cannot be a trigger.

## Class and preset detection
You only need this if your macros are tied to a class or preset. The program compares small icons on screen with the ones you captured.

**1. Where to look**
- Click **Select class region** and drag a box around the area where the class icon appears.
- Click **Select preset region** and do the same for the preset icon.

Leave a few pixels of margin around the icon.

**2. Icons**

Each class needs four images: the **class icon** and the icons of **preset 1, 2 and 3**.

- Select a class in the list on the left.
- Click **Capture** next to **Class icon** and drag tightly over the icon in the game.
- Switch to skill preset 1 in the game and click **Capture** next to **Preset 1 icon**. Do the same for presets 2 and 3.
- If the preset icons look the same for every class, use **Copy presets to others**.

Under each class name the list shows what is already captured, for example `✓ Icon` and `✓ Presets 3/3`. **Clear** removes an image.

Preset images belong to a class, so preset detection only works when the class is detected or forced.

**3. Settings and test**
| Setting | What it does |
|---|---|
| Capture mode | **Gray** for most icons, **Outline** when the background changes |
| Read every (ms) | How often the screen is read. `0` reads only when you press a trigger |
| Tolerance | Higher accepts more differences. Too high can confuse classes |
| Force class / preset | Skips detection and uses a fixed value |
| Keep the last value | Keeps the previous result when a reading fails |

Click **Test detection** to see what is recognized.

> Captures depend on resolution, UI scale and graphics settings (including HDR). Capture again after changing any of them.

## Game window and background input
**Game window:** pick it from the list. By default the program looks for `AION2.exe`. Macros only act while that window is focused, unless background input is on.

**Administrator:** if the game runs as administrator, use **Restart as administrator**, otherwise Windows blocks the keys.

**Background input (experimental)**

Turn on **Send keys to the game even when it is not focused**.

- It uses window messages (`PostMessage`), which the game may ignore.
- Keyboard only. Mouse clicks are not sent in the background.
- Only **While the key is held** macros: keep holding the trigger while you use the other window. Toggle macros stop when the game loses focus.
- Taps are held for at least 60 ms in background.
- While you type in a text field of this program, triggers are ignored.
- Screen reading in the background may return a black image, and does not work with the game minimized. The last detected value is kept.

> [!CAUTION]
> In background mode, only the game hotkeys **Space** and **1 to 8** were tested and work. Other keys may be ignored by the game.

To check it, use **Send once to the game** with a harmless key while your character is somewhere safe. If nothing happens, the game ignores background input.

## Overlay and hotkeys
The overlay shows class, preset and macro state on top of the game. It ignores mouse clicks.

While a macro runs in background the overlay is always shown, even if you hid it or chose to show it only with the game focused.

To move or resize it, turn on **Move and resize with the mouse**. Drag the middle to move it, or one of the four corners to resize it, then turn the option off. The overlay never gets smaller than its text. You can also type the size, and change font, opacity, background color (with a color wheel), orientation, and show it only while the game is focused.

| Default hotkey | Action |
|---|---|
| `F10` | Show or minimize the program window |
| `F12` | Suspend or resume macros |
| `Home` | Show or hide the overlay |

## Profiles, appearance and tray
- **Open profile / Save profile as:** keep one JSON file per character or setup.
- **Import AHK INI:** loads settings from the older AutoHotkey version.
- **Export rotations as text:** a readable summary of your macros.
- **Dark mode:** on the first run it follows your Windows theme.
- **Minimize to the system tray:** click the tray icon to reopen, right-click for the menu. The **X** button closes the program.

Settings are saved automatically in `%APPDATA%\Aion2Macro\`.

## Troubleshooting
| Problem | What to try |
|---|---|
| Nothing happens when pressing the trigger | Check that the macro is enabled, the status is not `Suspended` and the game is not `Not found` |
| Works elsewhere but not in game | Restart as administrator. Try longer **Hold** and **After** values |
| `No macro for class ? / preset ?` | Detection failed. Use **Test detection**, or set the macro to `*` |
| Wrong class or preset | Lower the tolerance, shrink the region, capture again |
| Captured image not found | Enlarge the region so the whole icon is inside it |
| Every key is sent twice | Another macro tool, such as the old AHK script, is running |
| A macro does not start or stops by itself | Read the bottom bar and `activity.log`, next to the `.exe` |
| The program closes or shows an error | Check `error.log` next to the `.exe` |

When opening an issue, include your Windows version, the game's display mode and resolution, and `error.log` if you have it. Check logs for personal paths before posting.

## Credits
The image signature format comes from [FindText](https://www.autohotkey.com/boards/viewtopic.php?f=83&t=116471) by FeiYue. The matcher here is an independent implementation compatible with its color and gray modes.
