# thumbfast-jellyfin

[![License: MPL-2.0](https://img.shields.io/badge/License-MPL_2.0-blue.svg)](LICENSE)
[![mpv](https://img.shields.io/badge/mpv-v0.38.0+-green.svg)](https://mpv.io/)
![Platform](https://img.shields.io/badge/platform-linux%20%7C%20macos%20%7C%20windows-lightgrey.svg)
[![GitHub release](https://img.shields.io/github/v/release/MrGameVlogger/thumbfast-jellyfin)](https://github.com/MrGameVlogger/thumbfast-jellyfin/releases)

A drop-in replacement for [thumbfast](https://github.com/po5/thumbfast) that fetches pre-generated thumbnails from Jellyfin's Trickplay API instead of spawning a subprocess for local thumbnail generation.

**Fork of [po5/thumbfast](https://github.com/po5/thumbfast).** Adds Jellyfin Trickplay support and stays fully compatible with the original script.

## Features

- **Instant thumbnails.** Fetches pre-generated Trickplay tiles from the Jellyfin server
- **No subprocess overhead.** Video is never decoded locally to make thumbnails
- **HiDPI support.** Thumbnail dimensions are multiplied by the display scale factor
- **Aspect ratio preservation.** Thumbnails match the Trickplay tile's ratio (16:9 or the original)
- **Fallback support.** Non-Jellyfin content uses the normal thumbfast subprocess
- **Drop-in replacement.** Works with any thumbfast-compatible OSC

## Requirements

- [mpv](https://mpv.io/) v0.38.0 or later
- [curl](https://curl.se/) (usually pre-installed on most systems)
- [ffmpeg](https://ffmpeg.org/)
- Jellyfin server with Trickplay enabled
- Any thumbfast-compatible OSC (see UI support below)

`curl` and `ffmpeg` are resolved at startup. The script probes the install
locations for your OS, then falls back to PATH. Set `curl_path` or
`ffmpeg_path` in `thumbfast.conf` if yours lives somewhere unusual.

## Installation

### 1. Back up the original thumbfast

```bash
cp ~/.config/mpv/scripts/thumbfast.lua ~/.config/mpv/scripts/thumbfast-upstream.lua
```

### 2. Install thumbfast-jellyfin

Download `thumbfast-jellyfin.lua` and place it in your mpv scripts directory as `thumbfast.lua`.

**Default locations:**

- Linux/macOS: `~/.config/mpv/scripts/`
- Windows: `%APPDATA%\mpv\scripts\`

### 3. Configure (optional)

Copy `thumbfast.conf` to your mpv script-opts directory.

**Default locations:**

- Linux/macOS: `~/.config/mpv/script-opts/`
- Windows: `%APPDATA%\mpv\script-opts\`

## UI support

thumbfast-jellyfin is compatible with any OSC that supports the original thumbfast:

- **mpv 0.42+ stock [osc.lua](https://mpv.io):** supported natively through the OSC Preview API
- [jf-mpv-osc](https://github.com/MrGameVlogger/jf-mpv-osc) (fork of [iwalton3/jf-mpv-osc](https://github.com/iwalton3/jf-mpv-osc)): Jellyfin-styled OSC with Material icons, action sheets, and a skip intro button. This script provides its seek previews
- [uosc](https://github.com/tomasklaen/uosc)
- [ModernX](https://github.com/cyl0/ModernX)
- [progressbar](https://github.com/torque/mpv-progressbar)
- [tethys](https://github.com/Zren/mpv-osc-tethys)
- [modern](https://github.com/maoiscat/mpv-osc-modern/tree/with.thumbfast)
- [oscc](https://github.com/longtermfree/oscc)
- [mfpbar](https://codeberg.org/NRK/mpv-toolbox/src/branch/master/mfpbar)
- [osc.lua](https://github.com/po5/thumbfast/blob/vanilla-osc/player/lua/osc.lua) (vanilla UI fork, for mpv < 0.42)

Both OSC communication protocols are supported at the same time: the classic
thumbfast script-messages (`thumbfast-info`/`thumb`/`clear`) and the mpv 0.42
OSC Preview API (`user-data/osc/draw-preview`).

For the vanilla mpv UI on mpv 0.42+, the built-in `osc.lua` works out of the
box. On older mpv, use the [osc.lua fork](https://github.com/po5/thumbfast/blob/vanilla-osc/player/lua/osc.lua) from the original thumbfast repo.

> **Only one thumbnailer script:** the mpv docs warn against enabling multiple
> thumbnailer scripts at once (the Preview API expects a single one). Keep only
> thumbfast-jellyfin installed. If you also have upstream `thumbfast.lua` or
> another thumbnailer, remove it.

## Jellyfin clients

thumbfast-jellyfin is designed for any mpv setup that plays content from a Jellyfin server. It works especially well with:

- **[Jellyfin MPV Play](https://github.com/MrGameVlogger/jellyfin-mpv-play):** native macOS/Windows/Linux client that launches mpv as a separate process. thumbfast-jellyfin provides instant thumbnails for the seekbar.
- **[jellyfin-mpv-shim](https://github.com/jellyfin/jellyfin-mpv-shim):** Python-based Jellyfin client. thumbfast-jellyfin works alongside it to provide Trickplay thumbnails.

## mpv frontends

[ImPlay](https://tsl0922.github.io/ImPlay/) is auto-detected, but if you encounter issues, set `mpv_path=ImPlay` in `script-opts/thumbfast.conf`.

[mpv.net](https://github.com/mpvnet-player/mpv.net) is directly supported since v7. No special configuration is required.

Other frontends and older versions of mpv.net will need [standalone mpv](https://mpv.io/installation/) accessible within PATH. The easiest way is to copy the standalone mpv files into your frontend's installation folder.

## macOS notes

If your mpv install is an app bundle (for example, stolendata builds), the script will work, but the Dock icon may shake when the first thumbnail is generated. To fix this, make sure the app is in your Applications folder, then run:

```bash
sudo ln -s /Applications/mpv.app/Contents/MacOS/mpv /usr/local/mpv
```

If you installed mpv via [Homebrew](https://brew.sh/), this does not happen.

## Configuration

Configure via `script-opts/thumbfast.conf`:

```ini
# Socket path (leave empty for auto)
socket=

# Thumbnail path (leave empty for auto)
thumbnail=

# Maximum thumbnail generation size in pixels (scaled down to fit)
# Values are scaled when hidpi is enabled
max_height=225
max_width=400

# Scale factor for thumbnail display size (requires mpv 0.38+)
# Note that this is lower quality than increasing max_height and max_width
scale_factor=1

# Apply tone-mapping, no to disable
tone_mapping=auto

# Overlay id
overlay_id=42

# Spawn thumbnailer on file load for faster initial thumbnails
spawn_first=yes

# Close thumbnailer process after an inactivity period in seconds, 0 to disable
quit_after_inactivity=0

# Enable on network playback
network=yes

# Enable on audio playback
audio=no

# Enable hardware decoding
hwdec=yes

# Windows only: use native Windows API to write to pipe (requires LuaJIT)
direct_io=no

# Custom path to the mpv executable
mpv_path=mpv

# Cache limit in MB for downloaded Trickplay strips (oldest evicted first)
cache_max_mb=2048

# Verify TLS certificates (curl requests and the fallback thumbnail worker)
# Set to no for self-signed certificates
tls_verify=yes

# Custom CA certificate (or bundle) to trust instead of disabling verification
cacert=
```

> **Note:** since mpv 0.42, `lua-settings/` is no longer read for script config.
> If you have an old `lua-settings/thumbfast.lua`, move it to
> `script-opts/thumbfast.conf`.

### Option details

| Option                  | Default   | Description                                                         |
| ----------------------- | --------- | ------------------------------------------------------------------- |
| `socket`                | auto      | Socket path for IPC communication                                   |
| `thumbnail`             | auto      | Path for temporary thumbnail file                                   |
| `max_height`            | 225       | Maximum thumbnail height (scaled by HiDPI)                          |
| `max_width`             | 400       | Maximum thumbnail width (scaled by HiDPI)                           |
| `scale_factor`          | 1         | Display scale factor (lower quality than increasing max dimensions) |
| `tone_mapping`          | auto      | Tone-mapping for HDR content (`no` to disable)                      |
| `overlay_id`            | 42        | Overlay ID for thumbnails                                           |
| `spawn_first`           | yes       | Spawn thumbnailer on file load                                      |
| `quit_after_inactivity` | 0         | Seconds before closing thumbnailer (0 = disabled)                   |
| `network`               | yes       | Enable for network streams                                          |
| `audio`                 | no        | Enable for audio files                                              |
| `hwdec`                 | yes       | Enable hardware decoding                                            |
| `direct_io`             | no        | Windows: direct pipe writing (requires LuaJIT)                      |
| `mpv_path`              | mpv       | Path to mpv executable                                              |
| `cache_max_mb`          | 2048      | Cache limit for Trickplay strips (oldest evicted first)             |
| `tls_verify`            | yes       | Verify TLS certificates (set `no` for self-signed servers)          |
| `cacert`                | _(empty)_ | Custom CA certificate/bundle path (alternative to `tls_verify=no`)  |

## Jellyfin setup

### Enable Trickplay

1. Open the Jellyfin dashboard
2. Open **Libraries** and select your library
3. Enable **Trickplay**
4. In **Scheduled Tasks**, run **Generate Trickplay Images**

### Verify Trickplay is working

1. Open a video in the Jellyfin web UI
2. Hover over the seekbar
3. You should see thumbnail previews

## How it works

1. On file load, the script detects Jellyfin streams by URL pattern (`/Videos/{id}/stream?api_key={key}`)
2. It fetches Trickplay metadata from the Jellyfin API (`/Users/{id}/Items/{id}`)
3. It downloads tile images (JPEG grids of thumbnails) from `/Videos/{id}/Trickplay/{width}/{index}.jpg`
4. It converts the tiles to BGRA with ffmpeg and scales them to the display size
5. It displays the thumbnails through mpv's overlay API
6. For non-Jellyfin content, it falls back to the normal thumbfast subprocess

## Troubleshooting

### Thumbnails not appearing

1. Check if Trickplay is enabled on your Jellyfin server
2. Verify Trickplay images have been generated for your media
3. Check the mpv log for `[thumbfast]` messages:
   ```bash
   grep -i "thumbfast\|trickplay" ~/.config/mpv/mpv.log
   ```

### Wrong dimensions

The script automatically calculates dimensions based on:

- `max_width` and `max_height` from `thumbfast.conf`
- Display HiDPI scale factor
- Original Trickplay tile aspect ratio

### ffmpeg not found

The script probes the common install locations before falling back to PATH:
Homebrew, MacPorts, Nix and Snap on Unix-like systems, and winget, Scoop,
Chocolatey and `C:\ffmpeg\bin` on Windows. If it still fails, install ffmpeg
or point `ffmpeg_path` in `thumbfast.conf` at the executable.

- **Linux:** `sudo apt install ffmpeg` or `sudo dnf install ffmpeg`
- **macOS:** `brew install ffmpeg`
- **Windows:** `winget install Gyan.FFmpeg`, or download from [ffmpeg.org](https://ffmpeg.org/)

### curl not found

curl is included by default on most systems, and the script probes the same
install locations as for ffmpeg. If it still fails, install curl or point
`curl_path` in `thumbfast.conf` at the executable.

- **Linux:** `sudo apt install curl` or `sudo dnf install curl`
- **macOS:** `xcode-select --install`
- **Windows:** Included in Windows 10 1803 and later, at `C:\Windows\System32\curl.exe`

### Self-signed HTTPS servers (TLS errors)

Since mpv 0.42, TLS certificates are verified by default for stream playback
as well. For a Jellyfin server behind a self-signed certificate:

1. In `mpv.conf`, add `--tls-verify=no` (or `--tls-ca-file=/path/to/ca.pem`) so
   mpv can open the video stream
2. In `script-opts/thumbfast.conf`, set `tls_verify=no` (or point `cacert=` at
   your CA certificate) so this script can reach the Jellyfin API

`cacert` is the better option when you control the certificate, since it keeps
verification enabled.

## For UI developers

The example code in this section is [CC0 (public domain)](https://creativecommons.org/share-your-work/public-domain/cc0/).

### thumbfast state variable

Declare near the top of your script:

```lua
local thumbfast = {
    width = 0,
    height = 0,
    disabled = true,
    available = false
}
```

### State setter

Register near the end of your script:

```lua
mp.register_script_message("thumbfast-info", function(json)
    local data = utils.parse_json(json)
    if type(data) ~= "table" or not data.width or not data.height then
        msg.error("thumbfast-info: received json didn't produce a table with thumbnail information")
    else
        thumbfast = data
    end
end)
```

### Request thumbnails

When the user hovers over the seekbar:

```lua
if not thumbfast.disabled then
    mp.commandv("script-message-to", "thumbfast", "thumb",
        hovered_seconds,  -- time in seconds
        thumb_x,          -- x position
        thumb_y           -- y position
    )
end
```

### Clear thumbnails

When the user leaves the seekbar:

```lua
if thumbfast.available then
    mp.commandv("script-message-to", "thumbfast", "clear")
end
```

### OSC Preview API (mpv 0.42+)

mpv 0.42's built-in OSC uses a different, standardized channel: it writes
requests to the `user-data/osc/draw-preview` property instead of sending
script-messages. thumbfast-jellyfin implements this API too, so custom OSCs
can use either protocol (or both) without conflicts.

The property is set to a table with `x`, `y` (top-left draw position), `w`,
`h` (display size), `hover-sec` (timestamp) and an optional `ass` string (a
decoration such as a border, rendered alongside the thumbnail). Set the
property to `nil` to clear the thumbnail. See mpv's `osc.rst` ("OSC Preview
API") for the full contract. Only one thumbnailer script should be active
when using this API.

## Differences from upstream

| Feature                    | thumbfast         | thumbfast-jellyfin |
| -------------------------- | ----------------- | ------------------ |
| Local thumbnail generation | ✅                | ✅ (fallback)      |
| Jellyfin Trickplay support | ❌                | ✅                 |
| HiDPI-aware dimensions     | ✅                | ✅                 |
| Aspect ratio preservation  | N/A               | ✅                 |
| Network stream support     | Optional (config) | Automatic          |

## License

This project is licensed under the Mozilla Public License 2.0. See the [LICENSE](LICENSE) file for details.

This is a fork of [thumbfast](https://github.com/po5/thumbfast) by [po5](https://github.com/po5), which is also licensed under MPL-2.0.

## Credits

- [thumbfast](https://github.com/po5/thumbfast) by [po5](https://github.com/po5): the original thumbnailer script
- [Jellyfin](https://jellyfin.org/): the Trickplay API
- [mpv](https://mpv.io/): the media player

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a pull request
