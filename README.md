# Starglass-

Plug in your console, press Start, and play it full screen on your desktop. 

Starglass adds a game library, picture tuning, a local AI assistant with voice chat, music, and one-click sharing to Discord or your phone.

## Features

- **Capture player.** Pick your capture card and sound source, press Start. Full screen, or a window with `F`.
- **Console presets.** Choose Xbox One, One S, One X, Series S, Series X, PlayStation, Switch and more. Starglass sets a recommended quality and frame rate, which you can change. It picks the closest mode your card offers.
- **Picture controls.** Brightness, contrast, saturation, gamma and scaling, plus **Sharpening** (Off, Light, Strong). Sharpening is a contrast-adaptive shader on the live picture, so it adds no delay. It is not an AI upscaler: no detail is invented. Screenshots save the card's raw picture.
- **Library.** Add games by hand, or import what is installed in Steam and Lutris. Click a game to launch it.
- **Ask Starglass.** Ask a local Ollama model about games from the bar on the Library page. Attach a picture with a vision model such as llava.
- **Talk.** Two-way voice chat: speak, pause, and Starglass answers aloud, then listens again.
- **Music.** Play your own files and web links such as YouTube, with a queue, favorites and shuffle.
- **Sharing.** Screenshots, clips and replays can go to a Discord channel (webhook) or a paired phone (KDE Connect).
- **Remote control.** Trigger actions from outside the app with `starglass --do ...`.

## Install

Needs Python 3.10+ (3.12 recommended) and an internet connection the first time. No sudo.

```sh
unzip starglass.zip
cd starglass
sh install.sh
```

Then open **Starglass** from your app menu, or run `~/.local/bin/starglass`.

The installer creates a private Python environment, installs Qt (PySide6), the voice engines (Kokoro, Piper, sherpa-onnx, faster-whisper) and yt-dlp, and adds a menu entry. Run it again to update.

On Debian or Ubuntu you may need the venv package first:

```sh
sudo apt install python3-venv python3.12-venv
```

### Uninstall

```sh
sh install.sh --uninstall
```

Your settings and screenshots stay.

## Using it

Starglass opens full screen on the Library page after a short start-up screen (Esc or a click skips it). Switch between **Library** and **Capture** in the sidebar.

| Key | Action |
| --- | --- |
| `Esc` | Close settings, then stop the picture, then quit |
| `F` | Toggle full screen and window |

Volume is on the bottom control bar, with Mute beside it.

To try the app without a card:

```sh
~/.local/bin/starglass --test-pattern
```

### Library

Press **Import** to pull in Steam and Lutris games, or add one by hand. The list lives in `~/.config/starglass/library.json`.

### Ask and Talk

Start Ollama and pull a model first. The **Voice** button reads typed answers aloud (on Linux this needs speech-dispatcher: `sudo apt install speech-dispatcher`). The sound-bars button, or `/talk`, starts a voice chat. **Send now** ends your turn early, **Skip** cuts an answer short, and `Esc` ends the chat. A microphone is required. Addresses and microphone choice are in **Settings > General**. Past chats are saved to `~/.config/starglass/chats.json` and listed under **Chats**.

### Music

Add files or folders, paste a link, or type a song name to search. Right-click a track for the queue. Music pauses during voice chat and capture. Links use yt-dlp: if they stop working, run `install.sh` again to update it. Only play what you are allowed to. The list is kept in `~/.config/starglass/music.json`.

### Slash commands

In the Ask bar:

| Command | What it does |
| --- | --- |
| `/new`, `/clear` | Start or clear a chat |
| `/model [name]` | Show or switch the model |
| `/voice [on\|off]`, `/read` | Voice answers |
| `/talk` | Start voice chat |
| `/bg [name]` | Change the background (default, black, charcoal, graphite, stars, aurora, nebula, sunset, sunrise, rose, golden, coral, lavender, sky, mint, mesh, image) |
| `/help` | List commands |

Music: `/play [link\|number\|name]`, `/pause`, `/resume`, `/stop`, `/skip`, `/back`, `/queue [add <track>\|clear]`, `/fav`, `/block`, `/shuffle [favorites\|off]`, `/library`, `/vol [0-100]`.

## Voice server

`starglass_server.py` starts with Starglass and stops when it closes. It provides:

- speech to text on port **5051** (Moonshine, else faster-whisper)
- speech on port **5050** (Piper, else Kokoro)
- Ollama, started if it is installed and not already running (it stays running afterwards)

The first run downloads the speech models (a few hundred MB at most) into `~/VEO-x`, so voice chat is ready once that finishes. Messages are written to `~/.config/starglass/server.log`. To run without it:

```sh
~/.local/bin/starglass --no-server
```

## Sharing and remote control

Control a running Starglass from a terminal, a hotkey, or a KDE Connect command:

```sh
starglass --do screenshot   # also: replay, record, send, vertical
```

The command channel is a local socket reachable only by your user.

**Discord:** paste a webhook URL in Settings. A webhook can only post to one channel and cannot read anything, but treat the URL like a password.

**Phone:** with KDE Connect (or GSConnect) paired, Starglass can send files to your phone using `kdeconnect-cli`.

## Files

| What | Where |
| --- | --- |
| Settings | `~/.config/starglass/` |
| Screenshots | `~/Pictures/Starglass` |
| Voice models | `~/VEO-x` |
| App and environment | `~/.local/share/starglass` |

## Troubleshooting

If the window does not open, run `~/.local/bin/starglass` in a terminal and read the message. On an X11 desktop, Qt may need one system package:

```sh
sudo apt install libxcb-cursor0      # Debian/Ubuntu
sudo dnf install xcb-util-cursor     # Fedora
sudo pacman -S xcb-util-cursor       # Arch
```

If the Discord page is blank, start with `STARGLASS_WEB_SAFE=1`. Crashes and Qt warnings are logged to `~/.config/starglass/crash.log`.

## Credits

Starglass adapts its feature set, capture card notes and source setup tips from [protoHDMIcapture](https://github.com/mattiasbrandt/protoHDMIcapture) by Mattias Brandt, used under its MIT license option. See `NOTICE.txt`.
