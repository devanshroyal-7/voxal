# Voxa: free voice dictation for Windows

**Hold a key. Speak. Let go.** Clean text lands wherever your cursor is.
Use it for essays, code, and talking to your AI. You speak about 3x faster than you type.

> **Linux port in progress.** This fork is moving Voxa from Windows to Linux, starting with GNOME and KDE on Wayland.
> There is no Linux build yet, and the code here is still the Windows version. See [Linux port](#linux-port) for status.

## [⬇ Download for Windows](https://github.com/bennettc1213/voxa/releases/latest)

Click the link, then download **Voxa-Windows.zip** under *Assets*.

## Features

Hold to talk · Hands-free (double-tap to lock) · Auto clean-up · Backtrack ("2, actually 3") · Smart lists · Voice commands ("new line", "press enter") · Command Mode ("Hey Voxa, make this formal") · Styles · Dictionary · Snippets · Any language · Mic picker · Usage bar

## Setup (2 minutes)

1. **Unzip** the download and open `Voxa.exe`.
   If Windows shows a blue warning, click **More info**, then **Run anyway**. It shows because the app isn't code-signed.
2. **Paste a free Groq key** into Settings. Get one at [console.groq.com/keys](https://console.groq.com/keys).
3. **Pick your talk key.** Click the Talk key box and press the key you want. That key stops typing while it's bound, so choose one you never use.
4. **Hold the key, speak, release.** Your text pastes at the blinking cursor in any app.

Closing the window keeps Voxa running in the system tray. Right-click the tray icon to quit.

## Linux port

Target: a `.deb` for Ubuntu, with the same hold-to-talk and double-tap controls as Windows.

| Piece | Linux approach | Status |
|---|---|---|
| Talk key | GlobalShortcuts desktop portal | Prototype works on GNOME 50, including the Copilot key |
| Recording pill | Electron window through XWayland | Prototype shows without taking focus |
| Clipboard | Electron clipboard | Prototype works from the background |
| Paste | Virtual keyboard through `/dev/uinput` | Not tested yet |
| Recording, Groq calls, packaging | See the plan | Not started |

Prototypes are not in this repo yet. The full plan and test results are in [LINUX_PORT.md](LINUX_PORT.md).

## Privacy

Voxa runs on your PC. Audio is sent to Groq only to be transcribed, using your own key.

## Build it yourself

```
npm install
npm start          # run
npm run dist       # build (run on Windows)
```
