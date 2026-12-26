# TapeScribe

A retro cassette-deck web interface for VLC's built-in Lua HTTP server, built for transcribing music from a phone or tablet while keeping your computer free for notation software (like MuseScore).

**Current version:** `v0.2.0`

## Features

- Big, touch-friendly cassette deck controls: **REW 3s**, **PLAY/PAUSE**, **FF 3s**, **STOP**, and **MARK / CUE**
- Playback speed toggles: **0.5x**, **0.75x**, **1.0x**, and **2.0x**
- Hold **REW 3s** / **FF 3s** for **8x** shuttle rewind/forward
- Click/tap the cassette to flip controls between left- and right-hand layout
- Animated reels, tape counter, and progress bar
- Manual deck zoom (`−` / `%` reset / `+`, saved in `localStorage`) and compact landscape layout for phones
- Single self-contained HTML file with no external dependencies

## Quick Start

1. Enable VLC's HTTP interface:
   - Open VLC Preferences → **Show All** → **Interface → Main interfaces** and check **Web**.
   - Under **Interface → Main interfaces → Lua → Lua HTTP**, set a **Password**.
2. Copy `tapescribe.html` and `requests/tapescribe.json` into VLC's `lua/http/` directory (keep `tapescribe.json` inside the `requests/` subfolder for 0.1s mark/cue precision):
   - **macOS:** `/Applications/VLC.app/Contents/MacOS/share/lua/http/`
   - **Windows:** `C:\Program Files\VideoLAN\VLC\lua\http\`
   - **Linux:** `/usr/share/vlc/lua/http/`
3. Restart VLC and open `http://<your-computer-ip>:8080/tapescribe.html` on your phone, tablet, or browser.
4. Log in with an empty username and the password you set in step 1.

## License

TBD
