# Clawdmeter — LilyGo T4-S3 fork

Personal fork of [HermannBjorgvin/Clawdmeter](https://github.com/HermannBjorgvin/Clawdmeter), running on a [LilyGo T4-S3 AMOLED](https://www.lilygo.cc/products/t4-s3). Adds T4-S3 hardware support (a pull request is open upstream), a clock screensaver that activates after 30 minutes of idle Claude usage, and a dark muted-red AMOLED theme throughout.

Clawdmeter is a small ESP32 dashboard for your desk that tracks Claude Code usage and pairs over Bluetooth. The splash screen plays pixel-art Clawd animations that get busier as your usage rate climbs. Physical buttons send Space and Shift+Tab over BLE HID for Claude Code's voice mode and mode-toggle shortcuts.

|              Usage meter              |              Clawd animation screen              |
| :-----------------------------------: | :----------------------------------------------: |
| ![Usage meter](assets/demo.jpeg) | ![Clawd animation screen](assets/demo.gif) |

The Clawd animations come from [claudepix](https://claudepix.vercel.app), [@amaanbuilds](https://x.com/amaanbuilds)'s library of pixel-art Clawd sprites, check it out, it's lovely.

## What's different from upstream

- **LilyGo T4-S3 AMOLED** — 2.41" RM690B0 display, 600×450 landscape, CHSC5816 touch, SY6970 charger. A [pull request is open upstream](https://github.com/HermannBjorgvin/Clawdmeter/pulls) to merge the hardware HAL.
- **Clock screensaver** — after 30 minutes of unchanged Claude usage the display switches to a date/time screen. The text moves to a new position every 5 minutes to prevent AMOLED burn-in. Tap to dismiss and return to the usage view. Automatically returns to the usage view when your stats start changing again.
- **Dark muted-red AMOLED theme** — near-black background with brick-red usage text and usage bars that graduate from muted green (0–50%) through amber (51–75%) to dark red (75%+). No neons; all tones are deliberately dim to be easy on the eyes in a dark room. The screensaver clock is a deeper, darker red so it's never distracting at night.

## Screens

|              Usage view               |           Clock — active            |       Clock — shifted zone       |
| :-----------------------------------: | :---------------------------------: | :------------------------------: |
| ![Usage](screenshots/usage.png)       | ![Clock](screenshots/timeclock.png) | ![Screensaver](screenshots/clock.png) |
| Session (5h) + weekly (7d) bars       | Activates after 30 min idle         | Text shifts to a new zone every 5 min |

**Usage view** — shows session (5-hour window) and weekly (7-day window) utilization. Bar color scales with load: muted forest green (0–50%), muted golden amber (51–75%), muted dark red (75%+). At 90%+ the bar pulses to draw attention.

**Clock screensaver** — after 30 minutes of no change in your Claude usage the screen goes dark red clock. The time and date shift to a new position every 5 minutes across a 3×2 grid of screen zones to prevent AMOLED burn-in. Tapping returns directly to the usage view; the screensaver also exits automatically when your Claude usage shifts by 1 percentage point or more.

The device also has a splash screen with Clawd pixel-art animations that plays on boot. Tap anywhere to switch to the usage view; the PWR button cycles animations while the splash is up. **Hold the power button for 3 seconds then release to enter pairing mode** — clears the saved Bluetooth bond and re-advertises. The firmware auto-rotates animations every 20 s within the current usage-rate group.

## Hardware

### This fork — primary board

- [LilyGo T4-S3](https://www.lilygo.cc/products/t4-s3) — 2.41" RM690B0 AMOLED, 600×450 landscape, QSPI, CHSC5816 touch

### Also supported (inherited from upstream)

- [Waveshare ESP32-S3-Touch-AMOLED-2.16](https://www.waveshare.com/esp32-s3-touch-amoled-2.16.htm?&aff_id=149786)
- [Waveshare ESP32-C6-Touch-AMOLED-2.16](https://www.waveshare.com/esp32-c6-touch-amoled-2.16.htm?&aff_id=149786)
- [Waveshare ESP32-S3-Touch-AMOLED-1.8](https://www.waveshare.com/esp32-s3-touch-amoled-1.8.htm?&aff_id=149786)

**Porting to another board:** the firmware is a thin HAL with per-board folders under `firmware/src/boards/`. Drop in a new folder and a new PlatformIO env — `main.cpp`, `ui.cpp`, and `splash.cpp` never need to change. See [`docs/porting/adding-a-board.md`](docs/porting/adding-a-board.md) for the walk-through and [`docs/porting/hal-contract.md`](docs/porting/hal-contract.md) for the interfaces a port must implement.

## Prerequisites

- Linux (tested on Ubuntu), macOS, or Windows 10/11
- [PlatformIO CLI](https://docs.platformio.org/en/latest/core/installation/index.html)
- Linux: `curl`, `bluetoothctl`, `busctl` (BlueZ Bluetooth stack)
- macOS: `python3` (the installer sets up a venv with `bleak` and `httpx`)
- Windows: `python3` 3.11+ (the installer sets up a venv with `bleak`, `httpx`, and `pystray`)
- Claude Code with an active subscription

## macOS installation

The macOS host pieces — Python daemon, LaunchAgent, and flash helper — were ported by [Chris Davidson (@lorddavidson)](https://github.com/lorddavidson). Thanks Chris!

### Flash the firmware

```bash
./flash-mac.sh waveshare_amoled_216                       # auto-detects /dev/cu.usbmodem*
./flash-mac.sh waveshare_amoled_18  /dev/cu.usbmodem1101  # or pass an explicit USB serial port
```

The board env name is required. Run `./flash-mac.sh` with no args to see the available envs (scraped from `firmware/platformio.ini`).

### Pair the device

After flashing, open **System Settings → Bluetooth** and click *Connect* next to "Clawdmeter". The daemon will discover it on its next scan (~30 s).

### Install the daemon

The daemon reads your Claude OAuth token from the macOS Keychain (service `Claude Code-credentials`), polls usage every 60 s, and pushes it to the display over BLE.

```bash
./install-mac.sh
```

The installer creates a Python venv in `daemon/.venv/`, installs `bleak` and `httpx`, renders a LaunchAgent into `~/Library/LaunchAgents/com.user.claude-usage-daemon.plist`, and loads it. The first run is launched interactively so macOS prompts for Bluetooth permission.

Useful commands:

```bash
launchctl list | grep claude-usage                                          # check it's running
tail -F ~/Library/Logs/claude-usage-daemon.out.log                          # live logs
launchctl unload ~/Library/LaunchAgents/com.user.claude-usage-daemon.plist  # stop
launchctl load -w ~/Library/LaunchAgents/com.user.claude-usage-daemon.plist # start
```

## Linux installation

### Flash the firmware

```bash
./flash.sh waveshare_amoled_216                  # defaults to /dev/ttyACM0
./flash.sh waveshare_amoled_18  /dev/ttyACM1     # or pass an explicit USB serial port
```

The board env name is required. Run `./flash.sh` with no args to see the available envs (scraped from `firmware/platformio.ini`).

### Pair the device

After flashing, the device advertises as "Clawdmeter". Pair it once:

```bash
# Scan for the device
bluetoothctl scan le

# When "Clawdmeter" appears, pair and trust it
bluetoothctl pair F4:12:FA:C0:8F:E5    # use your device's MAC
bluetoothctl trust F4:12:FA:C0:8F:E5
```

To re-pair later, hold the power button for 3 seconds then release — the device clears its saved bond and re-advertises.

### Install the daemon

The daemon polls your Claude usage every 60 seconds and sends it to the display over BLE.

```bash
./install.sh
systemctl --user start claude-usage-daemon
```

Check status: `systemctl --user status claude-usage-daemon`

View logs: `journalctl --user -u claude-usage-daemon -f`

## Windows installation

Runs natively on Windows — no WSL required. A system-tray app polls your usage and pushes it over BLE, and starts automatically at login.

### Prerequisites

- **Native Windows** (not WSL).
- **Python 3.11+** from [python.org](https://www.python.org/downloads/) — check *"Add python.exe to PATH"* during install.
- **Claude Code** installed, with `claude login` completed. The token is read from `%USERPROFILE%\.claude\.credentials.json` (falling back to `%LOCALAPPDATA%\Claude\` then `%APPDATA%\Claude\`).
- The repo on a **native Windows path** (e.g. `%USERPROFILE%\Clawdmeter`), **not** a `\\wsl$` share — the installer refuses a WSL path.

### Flash the firmware

```powershell
pio run -d firmware -e lilygo_t4_s3         -t upload --upload-port COM5   # LilyGo T4-S3 AMOLED
pio run -d firmware -e waveshare_amoled_216 -t upload --upload-port COM5   # Waveshare 2.16"
```

If esptool prints a `UnicodeEncodeError`, set UTF-8 mode first:

```powershell
$env:PYTHONUTF8 = "1"; $env:PYTHONIOENCODING = "utf-8"
pio run -d firmware -e lilygo_t4_s3 -t upload --upload-port COM5
```

Run `pio run -d firmware` with no env to see all available board envs.

Alternatively, flash the pre-built binary from `releases/lilygo_t4_s3/`:

```powershell
# Full factory image (bootloader + partitions + app) — use this for a first flash
esptool.py --chip esp32s3 --port COM5 --baud 921600 write_flash 0x0 releases/lilygo_t4_s3/firmware.factory.bin

# App-only — use this for updates after the first flash
esptool.py --chip esp32s3 --port COM5 --baud 921600 write_flash 0x10000 releases/lilygo_t4_s3/firmware.bin
```

### Pair the device

The device is a bonded BLE HID keyboard, so pair it once: **Settings → Bluetooth & devices → Add device → Bluetooth**, then select "Clawdmeter". Pairing is **required** — it enables the physical buttons and keeps a persistent connection (the device keeps showing your last-synced usage even after the daemon quits). To undo, use **Remove device** (this disables the buttons).

### Install the daemon (recommended)

From the repo root in PowerShell:

```powershell
powershell -ExecutionPolicy Bypass -File install-windows.ps1
```

This creates a venv, installs `bleak`/`httpx`/`pystray`/`Pillow` from the in-repo requirements (no internet downloads), registers a per-user login-autostart entry (`HKCU\…\Run`, no admin needed), and launches the tray app headlessly (no console window).

### Run manually instead (optional)

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1        # if blocked: Set-ExecutionPolicy -Scope CurrentUser RemoteSigned, then retry
pip install -r daemon\requirements-windows.txt
python daemon\claude_usage_daemon_windows.py        # runs in the foreground; Ctrl+C to stop
```

### Tray icon and menu

The icon's corner bubble shows state — **green** Connected, **amber** Scanning, **red** Error — and hovering shows the status (`Connected · last update HH:MM`). A notification fires once when it enters Error (e.g. an expired token). Right-click for the menu:

- **Status header** — live state + last sync time.
- **Start at login** — toggle autostart on/off.
- **Quit** — stops the daemon cleanly; leaves the Windows pairing intact (device keeps its last reading).

### Logs and troubleshooting

```powershell
Get-Content $env:LOCALAPPDATA\Clawdmeter\daemon.log -Tail 30        # view logs
reg delete "HKCU\Software\Microsoft\Windows\CurrentVersion\Run" /v Clawdmeter /f   # remove autostart
```

| Symptom | Fix |
|---------|-----|
| `Device not found` | Power on the device; make sure it's in range and paired. |
| `token expired` toast / `API HTTP 401` | Re-run `claude login`, then restart the daemon. |
| `Connection failed` | Toggle Windows Bluetooth off/on in Settings. |
| `Warning: running under Linux/WSL` | Run from a native PowerShell window, not a WSL shell. |

## How it works

1. The daemon reads your Claude Code OAuth token — from the macOS Keychain (service `Claude Code-credentials`) on macOS, or from `~/.claude/.credentials.json` on Linux (`%USERPROFILE%\.claude\.credentials.json` on Windows).
2. It makes a minimal API call to `api.anthropic.com/v1/messages` — one token of Haiku, basically free.
3. The usage numbers come straight out of the response headers (`anthropic-ratelimit-unified-5h-utilization` and friends).
4. The daemon connects to the ESP32 over BLE and writes a JSON payload to the GATT RX characteristic every 60 seconds.
5. The firmware parses it and updates the LVGL dashboard.
6. The firmware also tracks the rate of change of session % over a 5-minute window and picks splash animations from the matching mood group.
7. After 30 minutes of unchanged usage stats the daemon sends `"idle": true` and the device switches to the clock screensaver. The firmware also tracks idle locally — if BLE drops it will still engage the screensaver on its own timer.
8. The two side buttons (where present) are independent of all of this — they send Space and Shift+Tab as BLE HID keyboard input to the paired host directly.

## Physical buttons

Button layout is board-dependent. The LilyGo T4-S3 has one button; the Waveshare boards have three.

**LilyGo T4-S3**

| Button  | GPIO   | Function                                                 |
| ------- | ------ | -------------------------------------------------------- |
| **BOOT**| GPIO 0 | Hold to send Space (Claude Code voice-mode push-to-talk) |

**Waveshare AMOLED-2.16 / 1.8**

| Button           | GPIO         | Function                                                     |
| ---------------- | ------------ | ------------------------------------------------------------ |
| **Left**         | GPIO 0       | Hold to send Space (Claude Code voice-mode push-to-talk)     |
| **Middle** (PWR) | AXP2101 PKEY | On splash: cycle animations. Hold 3s + release: pairing mode |
| **Right**        | GPIO 18      | Press to send Shift+Tab (Claude Code mode toggle)            |

Space and Shift+Tab go out as standard BLE HID keyboard reports, so they trigger in whatever window has focus on the paired host — not just Claude Code.

## BLE protocol

The device advertises a custom GATT service alongside the standard HID keyboard service:

|                            | UUID                                   |
| -------------------------- | -------------------------------------- |
| **Data Service**           | `4c41555a-4465-7669-6365-000000000001` |
| RX Characteristic (write)  | `4c41555a-4465-7669-6365-000000000002` |
| TX Characteristic (notify) | `4c41555a-4465-7669-6365-000000000003` |
| **HID Service**            | `00001812-0000-1000-8000-00805f9b34fb` |

JSON payload format (written to RX):

```json
{ "s": 45, "sr": 120, "w": 28, "wr": 7200, "st": "allowed", "ok": true, "idle": false, "t": 1749641234 }
```

| Field | Type | Description |
|-------|------|-------------|
| `s`    | int  | Session (5h) utilization % |
| `sr`   | int  | Minutes until session resets |
| `w`    | int  | Weekly (7d) utilization % |
| `wr`   | int  | Minutes until weekly resets |
| `st`   | str  | Status string (`"allowed"` / `"limited"`) |
| `ok`   | bool | API call succeeded |
| `idle` | bool | `true` after 30+ minutes of unchanged usage — triggers the clock screensaver |
| `t`    | int  | Unix timestamp adjusted for local timezone — syncs the ESP32 RTC so the clock screen shows correct local time |

## Recompiling fonts

The `firmware/src/font_*.c` files are pre-compiled LVGL bitmap fonts.

```bash
npm install -g lv_font_conv
```

Generate each one (one at a time — `lv_font_conv` doesn't like loop-driven invocations) with `--no-compress` (required for LVGL 9):

```bash
# Styrene B — the only font actively used in the UI (titles, clock, labels, small text)
for size in 48 28 24 20; do
  lv_font_conv --font assets/StyreneB-Regular.otf -r 0x20-0x7E \
    --size $size --format lvgl --bpp 4 --no-compress \
    -o firmware/src/font_styrene_${size}.c --lv-include "lvgl.h"
done

# Tiempos Text — compiled into the binary but not currently referenced by the UI.
# Regenerate if you re-introduce it for a different screen layout.
lv_font_conv --font assets/TiemposText-400-Regular.otf -r 0x20-0x7E \
  --size 56 --format lvgl --bpp 4 --no-compress \
  -o firmware/src/font_tiempos_56.c --lv-include "lvgl.h"

# DejaVu Sans Mono — compiled in but not currently referenced by the UI.
lv_font_conv --font assets/DejaVuSansMono.ttf \
  -r 0x20-0x7E,0xB7,0x2026,0x2722,0x2733,0x2736,0x273B,0x273D \
  --size 32 --format lvgl --bpp 4 --no-compress \
  -o firmware/src/font_mono_32.c --lv-include "lvgl.h"
```

**Important:** `lv_font_conv` v1.5.3 outputs LVGL 8 format. Each generated file must be patched for LVGL 9 compatibility:

1. Remove `#if LVGL_VERSION_MAJOR >= 8` guards around `font_dsc` and the font struct
2. Remove the `.cache` field from `font_dsc`
3. Add `.release_glyph = NULL`, `.kerning = 0`, `.static_bitmap = 0` to the font struct
4. Add `.fallback = NULL`, `.user_data = NULL` to the font struct

Without these patches, fonts compile but render as invisible.

### CJK support

`firmware/src/font_cjk_16.c` covers the full CJK Unified Ideographs basic
block (U+4E00–U+9FFF, ~20k glyphs) plus ASCII, CJK punctuation, and
halfwidth/fullwidth forms. Generated from [Noto Sans CJK SC](https://github.com/notofonts/noto-cjk)
(SIL OFL 1.1) at 16px, 2bpp:

```bash
lv_font_conv --font NotoSansCJKsc-Regular.otf --size 16 --bpp 2 \
  --no-compress --format lvgl --lv-include 'lvgl.h' \
  -r '0x20-0x7E,0xB7,0x2014,0x2018-0x2019,0x201C-0x201D,0x2026,0x3000-0x303F,0x4E00-0x9FFF,0xFF00-0xFFEF' \
  -o firmware/src/font_cjk_16.c
```

Then apply the four LVGL 9 patches above. Because the font has >65k of
glyph bitmap data, the build needs `-DLV_FONT_FMT_TXT_LARGE=1` in
`platformio.ini` build flags so font descriptor offsets switch from
16-bit to 32-bit.

## Converting Lucide icons

The UI uses a small set of [Lucide](https://lucide.dev) icons (bluetooth + battery states) converted to RGB565 / RGB565A8 C arrays for LVGL.

```bash
node tools/png_to_lvgl.js assets/icon_bluetooth_48.png icon_bluetooth_data ICON_BLUETOOTH_WIDTH ICON_BLUETOOTH_HEIGHT
```

Default tint is white (`0xFFFFFF`); Lucide PNGs ship as black-on-transparent and would render invisible against the dark UI without it. Pass `--no-tint` for pre-coloured artwork like the logo. Battery icons use RGB565A8 (alpha plane) so they blend cleanly over the splash; the rest are baked RGB565 over the panel colour. Paste the converter output into `firmware/src/icons.h`.

## Splash animations

The animations come from [claudepix.vercel.app](https://claudepix.vercel.app),
a library of Clawd sprites. `tools/scrape_claudepix.js` evaluates the
site's JavaScript in a Node VM to pull out frame data and palettes, then
`tools/convert_to_c.js` turns everything into RGB565 C arrays and writes
`firmware/src/splash_animations.h`.

To re-pull (e.g. when the source library updates):

```bash
node tools/scrape_claudepix.js
node tools/convert_to_c.js
pio run -d firmware -t upload
```

See `tools/README.md` for details.

## Credits

- Original project by [HermannBjorgvin](https://github.com/HermannBjorgvin/Clawdmeter).
- Pixel-art Clawd animation by [@amaanbuilds](https://x.com/amaanbuilds), sourced from [claudepix.vercel.app](https://claudepix.vercel.app). Frame data and palettes scraped + converted by the tooling in `tools/`.
- Lucide icon set ([lucide.dev](https://lucide.dev), MIT) for bluetooth and battery UI glyphs.
- Anthropic brand fonts (Tiempos Text, Styrene B) — see licensing warning below.
- [LilyGo-AMOLED-Series](https://github.com/Xinyuan-LilyGO/LilyGo-AMOLED-Series) — LilyGo's Arduino library for the T4-S3 AMOLED display (RM690B0 / QSPI).
- [kennygarreau/v1g2-t4s3](https://github.com/kennygarreau/v1g2-t4s3) — reference project for the LilyGo T4-S3 with LVGL.
- [DuvenProjects/EV-Charger](https://github.com/DuvenProjects/EV-Charger) — another T4-S3 LVGL project used for display-init reference.
- macOS port by [Chris Davidson (@lorddavidson)](https://github.com/lorddavidson).

## Get the hardware

> **Affiliate disclosure:** The link below is an Amazon affiliate link. If you buy through it, I earn a small commission at no extra cost to you.

If you want to build this yourself, you need the same board this project was designed and tested on:

**[LILYGO T4-S3 ESP32-S3 2.41-inch AMOLED](https://amzn.to/44boJb8)**

This is the exact model — 2.41" RM690B0 AMOLED, ESP32-S3, CHSC5816 touch — that the firmware targets. The other supported boards (Waveshare variants) are inherited from upstream; the T4-S3 is what this fork is built for.

## Licensing gray area warning

The software in this repository uses and adheres to the Anthropic brand guidelines and uses the same proprietary fonts that Anthropic has a license for but this software uses without permission as well as using assets from Anthropic such as the copyrighted Clawd mascot so even though the code in this repo is non-proprietary I will not license it myself under a copyleft license since this repo includes proprietary fonts and copyrighted assets. Please be aware of this if you fork or copy the code from this repo. **You have been warned!**
