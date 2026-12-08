# Aion 2 Smart Macro & OCR Tool

A tool for Aion 2 that reads your **character class** and **skill preset** from the screen (using image signatures) and runs **customizable macros** that loop while you hold a hotkey, or that you start and stop with a single press.

Version 1.4.0 · Windows 10/11 · Single executable (`Aion2Macro.exe`), nothing else to install

---

## Table of contents

1. [Read this first: risk of account action](#1-read-this-first-risk-of-account-action)
2. [What it does](#2-what-it-does)
3. [Requirements and installation](#3-requirements-and-installation)
4. [Where your settings are stored](#4-where-your-settings-are-stored)
5. [Quick start (10 minutes)](#5-quick-start-10-minutes)
6. [The main menu](#6-the-main-menu)
7. [Target window](#7-target-window)
8. [Detection (class and preset)](#8-detection-class-and-preset)
9. [Macros](#9-macros)
10. [Overlay](#10-overlay)
11. [System hotkeys](#11-system-hotkeys)
12. [Profiles](#12-profiles)
13. [Tray menu](#13-tray-menu)
14. [Troubleshooting](#14-troubleshooting)
15. [Known limitations](#15-known-limitations)
16. [File reference](#16-file-reference)
17. [Test status](#17-test-status)

---

## 1. Read this first: risk of account action

NCSOFT's global Code of Conduct prohibits third-party programs, including macros. There were several waves of account restrictions in October and November 2026. **Using this program can cost you your account.** The Korean service has an official "Skill Macro" feature (hold a key, delay per step); check whether your client offers it before using anything external.

This program has **no feature to hide itself from anti-cheat**, and none will be added. It only sends keystrokes through Windows, like any other macro program. You use it at your own risk.

---

## 2. What it does

- **Reads the screen** to find out which class you are playing and which skill preset (1, 2 or 3) is active.
- **Runs the right macro** for that class and preset when you press a hotkey.
- **Two ways to run a macro:**
  - **Hold:** the macro loops while you keep the hotkey pressed and stops when you release it.
  - **Toggle:** press once to start the loop, press again to stop.
- **Fully customizable macros:** one key, several keys at once, or an ordered sequence of steps, each with its own timings.
- **Overlay** that shows the detected class, preset and macro state in real time.
- **Target window** protection: macros only fire while the Aion 2 window is in focus.
- **Profiles** to save and switch between complete setups.

---

## 3. Requirements and installation

**You need:**

- Windows 10 or 11
- `Aion2Macro.exe` (everything is inside it: no extra software or libraries)
- Aion 2 in **windowed** or **borderless windowed** mode. In exclusive fullscreen the screen capture may come out black and detection will not work.

**Install:**

1. Put `Aion2Macro.exe` in any folder you like, for example `Aion2 Macro`. You can move or rename that folder later; your settings are not stored there (see the next section).
2. Double-click `Aion2Macro.exe`. The main menu opens and a tray icon appears.
3. If the game runs as administrator, the macro program must too. Right-click the tray icon and choose **Restart as administrator** (or right-click the `.exe` and choose *Run as administrator*). Without this, Windows ignores the keys sent to an elevated window.
4. If your antivirus complains, see [Troubleshooting](#14-troubleshooting).

There is no installer and no uninstaller. To remove the program, delete the `.exe` and, if you want, the settings folder `%APPDATA%\Aion2Macro`.

---

## 4. Where your settings are stored

Your settings live in **`%APPDATA%\Aion2Macro`** (usually `C:\Users\<you>\AppData\Roaming\Aion2Macro`), **not** next to the program. You can rename or move the program folder at any time without losing anything.

| Item | Location |
|---|---|
| Current configuration | `%APPDATA%\Aion2Macro\aion2_config.ini` |
| Backup of the previous save | `%APPDATA%\Aion2Macro\aion2_config.ini.bak` |
| Saved profiles | `%APPDATA%\Aion2Macro\Profiles\*.ini` |
| Error log (only if something fails) | `%APPDATA%\Aion2Macro\aion2_error.log` |

**First run after updating:** if no configuration exists yet, the program looks for an older `aion2_config.ini` next to the program, in neighboring folders, and one level below Documents and Desktop, and imports the newest one it finds. A message on screen tells you where it came from.

**Lost configuration?** Find your old `aion2_config.ini` (check the old folder name) and use the tray menu **Import configuration...** to load it. To open the settings folder quickly, use the tray menu **Open settings folder**.

Editing an `.ini` next to the program has no effect; the file in `%APPDATA%\Aion2Macro` is the one that counts.

---

## 5. Quick start (10 minutes)

1. **Open the game** (windowed or borderless) and start `Aion2Macro.exe`.
2. **Target window:** open the menu (**F10**) > **Target window**. The program usually finds `AION2.exe` by itself. If not, select the Aion 2 window in the list and press **Confirm**.
3. **Detection regions:** open **Detection** and press **Select region** next to *Class*. Drag a rectangle around the area where your class icon appears. Do the same for *Skill preset* around the preset number.
4. **Capture signatures:** in the class list, select your class, choose **Class icon** under *Edit*, and press **Capture (drag)**. Drag tightly around the icon. Then pick **Preset 1**, put the game in preset 1 and capture the number. Repeat for presets 2 and 3.
5. **Test:** press **Test detection**. It should report your class and preset.
6. **Create a macro:** open **Macros** > **New**. Record a hotkey, choose class and preset, add steps, press **Save**.
7. **Try it first in Notepad:** set Notepad as the target window and watch the keys appear before using it in the game.

No signatures yet? Use **Force class** and **Force preset** in the Detection window to test macros without any screen reading.

---

## 6. The main menu

Open it with **F10** (default), the tray icon, or by running the program again.

| Button | What it does |
|---|---|
| 🎯 Target window | Choose and validate the game window |
| 👁️ Detection | Screen regions, signatures per class, detection options |
| 🎮 Macros | Create, edit, duplicate, enable or delete macros |
| 🖥️ Overlay | Position, size, opacity, orientation and visibility |
| 📦 Profiles | Save and load complete configurations |
| ⌨️ Hotkeys | Change the menu, suspend and overlay hotkeys |
| ⏯️ Suspend | Pause or resume all macros |
| 🔲 Show/hide | Show or hide the overlay |
| ❌ Exit | Close the program |

The status lines show the target window state, the detected **Class** and **Preset**, and the current **State** (Ready, Suspended, or the macro that is running).

---

## 7. Target window

Macros fire **only while the target window is in focus**. They stop by themselves if the game loses focus, so no key is ever sent to another program.

- **Automatic search:** when the program starts, it looks for `AION2.exe` (or any `aion*.exe` that has a window). If the game is not open yet, it keeps trying every 3 seconds until it appears. It never overrides an executable you picked yourself if that executable is not an Aion one.
- **🔎 Auto:** forces a new search for the game.
- **Manual:** select a window in the list and press **Confirm** (or double-click it). The list shows title, executable and PID. Press **Refresh** after opening the game.
- **🧪 Validate current:** tells you whether the window is found and whether it is in focus.

Window states: ✅ *Focused*, 🟡 *Found (not focused)*, ❌ *Not found* / *No window selected*.

---

## 8. Detection (class and preset)

Detection compares small parts of the screen with image **signatures** made with FindText. Each class has its own **class icon** signature and its own **Preset 1, 2 and 3** signatures.

### 8.1 Screen regions

Two regions, stored relative to the game window (so they survive moving the window):

- **Class:** the area where the class icon appears.
- **Skill preset:** the area where the preset number appears.

Press **Select region**, then drag with the left mouse button. The program brings the game to the front, hides its own windows during the selection, and restores everything afterwards. Keep regions small, but leave a little margin around what you want to read.

### 8.2 Signatures per class

The list shows each class with a ✔ where a signature exists (✔ followed by a number means several signatures).

1. Select a class in the list.
2. Under **Edit**, choose what you are capturing: **Class icon**, **Preset 1**, **Preset 2** or **Preset 3**.
3. Make the game show exactly that state (that class, that preset).
4. Press **📸 Capture (drag)** and drag tightly around the icon or number.

The program checks that the captured image is actually found inside the configured region and tells you if it is not (enlarge the region or capture inside it).

**Capture mode**

| Mode | Use it when |
|---|---|
| Gray (automatic threshold) | Default. Works for most icons and numbers. |
| Outline (gray difference) | The gray mode fails or confuses similar shapes. |

**Add to existing:** adds the new capture to the current signature instead of replacing it. Useful when the same item looks slightly different in different situations.

**Other buttons**

- **💾 Save text:** stores the text in the box as the signature. You can paste text copied from FindText's own window (including `Text:="..."` lines); only the signatures are extracted. Emptying the box and saving removes the signature.
- **🔍 Open FindText:** opens FindText's own capture tool for advanced captures (for example color mode).
- **➕ New class / ✏️ Rename class / 🗑️ Remove class:** manage the class list. Renaming also updates macros and forced settings that use that class. Removing a class disables macros tied to it.
- **📋 Copy this class's presets to classes without presets:** if the preset numbers look the same for every class, capture them once and copy.

### 8.3 Options

| Option | Meaning |
|---|---|
| Interval (ms, 0 = hotkey only) | How often the game is scanned while it is in focus. Minimum effective value is 100 ms. `0` scans only when a macro hotkey is pressed. |
| Tolerance (0 to 0.4) | How different from the signature the screen may be. Typical values are 0.05 to 0.2. Lower it if presets 1/2/3 get mixed up. |
| Keep last detected value | If a reading fails, keep the previous result. The overlay marks it with `*`. |
| Force class / Force preset | Skip detection and use a fixed value. Handy for testing. |

Press **🧪 Test detection** to see the result and how long it took, and **✅ Save options** to apply the options.

### 8.4 Tips

- Signatures depend on **resolution and UI scale**. If you change either, capture again.
- Do not let the overlay cover the reading regions (the program hides it during captures, but not during normal use).
- Capture in the same conditions you will play in (same window size, same brightness).

---

## 9. Macros

Open **Macros** from the main menu. The list shows whether each macro is active, its name, hotkey, mode, class, preset and number of steps.

**Buttons:** **New**, **Edit** (or double-click), **Duplicate** (the copy starts disabled), **On/Off**, **Delete**.

### 9.1 The macro editor

| Field | Meaning |
|---|---|
| Name | Any name you like |
| Active | Whether the macro can run |
| Hotkey | The key that triggers the macro. Press **⏺ Record** and then press the key (or key combination). Esc cancels. |
| Original key also passes through | The hotkey's own key is still sent to the game as well |
| Class | `Any` or a specific class |
| Preset | `Any`, 1, 2 or 3 (only available after choosing a class, since presets belong to a class) |
| Mode | **Hold** or **Toggle** (see below) |
| Pause between cycles | Delay, in ms, after the last step before the sequence starts again |

**Hold mode:** the sequence loops while you hold the hotkey and stops when you release it.

**Toggle mode:** press the hotkey once to start the loop and again to stop it. Holding the key down does not flip it back and forth; only the first press counts. A Toggle macro also stops if the game loses focus, if you suspend the macros, or if you start another macro.

### 9.2 Steps

The **Sequence** runs in order and loops. Each step has:

| Column | Meaning |
|---|---|
| Action | What to do (table below) |
| Keys | One or more key names separated by spaces |
| Hold (ms) | For *Tap*, how long the keys stay pressed |
| Delay after (ms) | Wait after this step before the next one |

| Action | Effect |
|---|---|
| Tap | Presses and releases. Several keys separated by spaces are pressed together. |
| Hold | Presses and keeps the key down between steps |
| Release | Releases keys that were held |
| Wait | Only waits for the delay |

Everything still held is released automatically when the macro ends.

Use **➕ Add** to append a step, select a step and press **✔ Update** to change it, **➖ Remove** to delete it. **⏺ Key** records a key for the Keys box.

**Key names** are written like this: `1`, `q`, `F1`, `Space`, `Tab`, `LShift`, `LButton`, `RButton`, `XButton1`, `Numpad1`, and so on. The editor warns about unknown names.

### 9.3 Example

A simple rotation on a class's preset 1 that presses skills 1 and 2 over and over:

| # | Action | Keys | Hold (ms) | Delay after (ms) |
|---|---|---|---|---|
| 1 | Tap | `1` | 30 | 120 |
| 2 | Tap | `2` | 30 | 120 |

with *Pause between cycles* = 100 ms, *Mode* = Hold, and the hotkey set to a mouse side button.

### 9.4 How the right macro is chosen

- When a hotkey is pressed, the program reads the screen (only if some macro on that hotkey depends on class or preset), then picks the **most specific** matching macro: class + preset first, then class only, then any.
- The same hotkey can be used by several macros, for example one per class.
- If no macro fits the current class and preset, the original key is passed to the game.
- The context is read at the moment you press the key. If you change preset, release and press again.
- The mouse wheel cannot be held, so it cannot be used as a Hold hotkey.
- You cannot use a system hotkey (menu, suspend, overlay) as a macro hotkey.

---

## 10. Overlay

A small always-on-top box with three cells: **Class**, **Preset** and **Macro** (Ready, Suspended, or the name of the running macro). A `*` after a value means the reading failed and the last value is being kept.

Open **Overlay** to configure:

| Setting | Meaning |
|---|---|
| Position X / Y | Screen position |
| Width / Height / Font size | Size of the box and its text |
| Opacity | 40 to 255 (higher is more opaque) |
| Color (hex) | Background color, six hex digits (for example `0d0d1a`) |
| Orientation | Vertical or horizontal |
| Toggle hotkey | Show or hide the overlay (default **Home**) |
| Overlay visible | Master on/off |
| Only while the game is focused | Hides the overlay when you switch to another window |
| 🖱️ Move with mouse / 📌 Lock position | Drag the overlay with the mouse, then lock it |

Press **✅ Apply and save** to confirm.

The overlay ignores mouse clicks during normal use, so it never gets in the way of the game.

---

## 11. System hotkeys

Open **Hotkeys** from the main menu to change them:

| Action | Default |
|---|---|
| Open menu | **F10** |
| Suspend / resume all macros | **F12** |
| Show / hide overlay | **Home** |

System hotkeys work even when the game is not focused. They must differ from every macro hotkey.

---

## 12. Profiles

A profile stores **everything**: target window, signatures, hotkeys, macros and overlay settings.

- **Save:** type a name and press **Save** (you are asked before overwriting).
- **Load:** select a profile and press **Load**. This replaces your current configuration, so save it first if you want to keep it.
- **Delete:** removes the profile file.

Profiles are plain `.ini` files in `%APPDATA%\Aion2Macro\Profiles`. You can copy them between computers or share them.

---

## 13. Tray menu

Right-click the tray icon (it may be under the `^` arrow in the Windows 11 taskbar):

- **Open menu**
- **Suspend macros**
- **Show/hide overlay**
- **Restart as administrator**
- **Open settings folder**
- **Import configuration...** (load any `aion2_config.ini`)
- **Exit**

Every window of the program has its own taskbar button while it is open. When all windows are closed, only the tray icon remains.

---

## 14. Troubleshooting

| Problem | What to try |
|---|---|
| Nothing happens when I press the hotkey | Check that the target window is **focused** (main menu shows ✅ Focused), the macro is **Active**, macros are not suspended, and the hotkey is not used by a system hotkey. |
| The game ignores the keys | Run the program as administrator if the game does. Also confirm the keys exist in the game's own keybindings. |
| Class or preset is not recognized | Use **Test detection**. Re-capture the signatures, enlarge or reposition the region, raise the tolerance a little, or try *Outline* capture mode. |
| Presets 1, 2 and 3 get mixed up | Lower the tolerance and capture tighter around the number. |
| Capture comes out black or empty | Use windowed or borderless mode instead of exclusive fullscreen. |
| Detection stopped working after changing resolution or UI scale | Capture the signatures again. |
| The hotkey recorder gives a strange key | Use **⏺ Record** and press only the key you want. Esc cancels. |
| My configuration disappeared | See [section 4](#4-where-your-settings-are-stored) and use **Import configuration...**. |
| An error message appeared | Look at `%APPDATA%\Aion2Macro\aion2_error.log` and include it when reporting the problem. |
| The overlay is not visible | It only shows while the game is focused if that option is on. Press **Home** to toggle it, or turn the option off. |
| Antivirus flags the `.exe` | Programs that send keystrokes are often flagged by mistake. Add an exception for the folder that holds `Aion2Macro.exe`, or download the file again from where you got it. |

---

## 15. Known limitations

- **The game must be in focus.** Keys are sent through Windows input. Sending input to a background window (`PostMessage`, `ControlSend`) does not work with this game, because it reads the keyboard through DirectInput. This tool does not inject into the game process and will not.
- Detection depends on resolution, UI scale and the in-game look of the icons.
- Exclusive fullscreen may break screen capture.
- The program is a macro helper, not a rotation optimizer: it repeats the sequence you define.

---

## 16. File reference

| File | Purpose |
|---|---|
| `Aion2Macro.exe` | The program (the only file you need to keep) |
| `%APPDATA%\Aion2Macro\aion2_config.ini` | Current configuration |
| `%APPDATA%\Aion2Macro\aion2_config.ini.bak` | Previous version of the configuration |
| `%APPDATA%\Aion2Macro\Profiles\*.ini` | Saved profiles |
| `%APPDATA%\Aion2Macro\aion2_error.log` | Error log |

---

## 17. Test status

Verified under Wine with a simulated screen-reading library: configuration loading and migration, per-class presets, macro selection, Hold and Toggle loops, stop conditions, all configuration windows, the automatic game search, the overlay under stress, the error log and the settings backup.

**Not verified on a real Windows PC with the game:** real screen detection, physical key capture, and how the game client reacts to the keys. Test in a safe place first, and report anything that does not behave as described here.
