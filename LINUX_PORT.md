# Linux port plan

Goal: replace Voxa's Windows-only parts with Linux ones. The UI, history, dictionary, snippets, modes and prompts carry over.

**First target:** GNOME and KDE on Wayland, shipped as a `.deb`. Tested so far only on Ubuntu 26.04 with GNOME 50.

## What replaces what

| Feature | Windows now | Linux |
|---|---|---|
| Hold-to-talk key | Keyboard hook | GlobalShortcuts desktop portal |
| Recording | `winmm` | Existing `webMic()` in `index.html` |
| Paste and Enter | `keybd_event` | Small C helper using `/dev/uinput` |
| Clipboard | WinForms | Electron `clipboard` |
| Recording pill | WinForms window | Small Electron window |
| Command Mode selection | Simulated Ctrl+C | Primary selection (highlighted text) |
| Groq calls | `curl` through a shell | `fetch` in the main process |
| Installer | NSIS `.exe` | `.deb` |

## Design choices

- **Portal instead of reading `/dev/input`.** Raw keyboard access would let any program the user runs log keystrokes.
- **Paste with Shift+Insert.** Ctrl+V does not paste in most Linux terminals. Voxa sets both the clipboard and the primary selection first. Ctrl+V stays available as a setting.
- **No simulated Ctrl+C for Command Mode.** It could stop a program running in a terminal. Voxa must clear its own text from the primary selection after pasting, so Command Mode does not pick it up.
- **Run through XWayland.** GNOME does not let native Wayland apps position an always-on-top window.

## Phase 0: prove the risky parts

| Check | Result |
|---|---|
| Portal reports hold, tap and double-tap while another app is focused | Works |
| Pill shows without taking focus | Works |
| Background app can set the clipboard and primary selection | Works, read back from both X11 and Wayland |
| Shift+Insert pastes in a terminal, VS Code, Chrome, Firefox and LibreOffice | Not tested yet |

### Copilot key notes

- The tested keyboard sends `Shift+Super+F23` and reports real press and release times.
- The keyboard layout names it `XF86Assistant`, which GTK 4.22 cannot parse, so binding it by that name saves an empty shortcut.
- Requesting `SHIFT+LOGO+XF86TouchpadOff` works. It is the same physical key, and GNOME shows it as `Shift+Super+TouchpadOff`.
- GNOME repeats `Activated` while the key is held. Only the first one before `Deactivated` counts as a press.

## Next phases

1. **Get it running.** Move platform code out of `index.html` into separate modules and narrow the shell access in `preload.js`.
2. **Recording and transcription.** Use `webMic()` with the window hidden, list microphones with `enumerateDevices()`, replace `curl` (it exposes the Groq key in the process list), and fix the local Whisper default path.
3. **Hotkey.** Port hold, double-tap lock, tap to stop and the 10-minute limit.
4. **Paste.** Finish the `uinput` helper and add a udev rule for the logged-in user. The rule lets that user's programs simulate typing, but not read keys. If paste fails, leave the text on the clipboard and say so.
5. **Desktop integration.** Live mic levels in the pill, working notifications, start at login, and private permissions on `~/.voxa`.
6. **Package and release.** Build the `.deb`, test it on a clean Ubuntu VM with the default AppArmor settings, update the website, and remove the Windows code.

AppImage, Fedora, Sway, Hyprland and X11 are out of scope for the first version.
