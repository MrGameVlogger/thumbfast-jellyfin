# thumbfast-jellyfin

## Project

- Drop-in replacement for thumbfast with Jellyfin Trickplay support
- Based on thumbfast by po5: https://github.com/po5/thumbfast
- License: MPL-2.0 (same as upstream)

## Key files

- `thumbfast-jellyfin.lua`: main script
- `thumbfast.conf`: default config for Jellyfin users
- `CHANGELOG.md`: version history
- `CONTRIBUTING.md`: contribution guidelines

## Dependencies

- `curl`: for API requests to the Jellyfin server
- `ffmpeg`: for converting Trickplay tiles to BGRA format
- Both are resolved at startup by `find_binary`, which probes the common
  install locations per OS (Homebrew, MacPorts, Nix, Snap, pkgsrc, `/usr/bin`;
  winget, Scoop, Chocolatey, `C:\ffmpeg\bin`, `System32`) and then falls back
  to PATH. `curl_path` and `ffmpeg_path` in `thumbfast.conf` override the probe

## How it works

1. On file load, detects Jellyfin streams by URL pattern (`/Videos/{id}/stream` with `ApiKey=`/`api_key=`)
2. Fetches Trickplay metadata from the Jellyfin API (`/Users/Me` then `/Users/{id}/Items/{id}`). `/Users` is only the legacy fallback: it returns every user to any caller, so `users[1]` can be the wrong one
3. Parses both Trickplay dictionary shapes: Jellyfin 12+ sends `{itemId: {width: info}}`, ≤10.9 sends `{width: [info]}`. The nested shape silently yielded "No Trickplay data" for every item until v1.1.3
4. Downloads all tile images from `/Videos/{id}/Trickplay/{width}/{index}.jpg`
5. Concatenates into one flat BGRA file (per jf-mpv-osc README optimization)
6. Caches locally in `/tmp/thumbfast-jellyfin-cache/`
7. Displays thumbnails via offset arithmetic
8. Speaks both OSC protocols: the classic thumbfast script-messages
   (`thumbfast-info`/`thumb`/`clear`) and mpv 0.42's OSC Preview API
   (`user-data/osc/draw-preview`, including the ASS border decoration)

## Important notes

- Uses `run_subprocess` helper for macOS PATH compatibility (curl and ffmpeg
  resolved at startup by `find_binary`, common install locations first)
- Server base URL is the stream URL prefix before `/Videos/`. It works for root-hosted (`http://host:8096`) and subpath (`http://host/jellyfin`) servers
- User lookup uses `/Users/Me` (works for non-admin/multi-user servers), falling back to `/Users`
- Tile downloads and ffmpeg conversions run asynchronously; a process-global load generation cancels in-flight work on file change (never per-instance, since a fresh mpv would collide with mapped files of the previous generation)
- Cached strips are validated against their recorded frame count before use (a short file would SIGBUS mpv's mmap on seek) and the cache is bounded by `cache_max_mb` (oldest first, tracked in `index.txt`)
- Cache key: `{itemId}_{scaledW}x{scaledH}_{tilesX}x{tilesY}.bgra`
- HiDPI scaling: dimensions multiplied by `display-hidpi-scale` property
- Falls back to normal thumbfast subprocess for non-Jellyfin content (also for
  Jellyfin items without Trickplay data)
- `tls_verify`/`cacert` options cover curl requests and the fallback worker;
  the worker runs `--no-config`, so mpv.conf TLS settings never reach it
- Decode-worker option names are version-probed at startup: `--load-console` /
  `--hwdec-software-fallback` on mpv 0.40+, the deprecated legacy names on
  older workers (renamed upstream in 0.40; the aliases will eventually go)

## Upstream sync

- `backup/thumbfast-upstream.lua` in the mpv-config repo is the verified upstream copy (kept out of its `scripts/` dir, since mpv attempts to load every file there)
- Check https://github.com/po5/thumbfast for updates
- Local modifications: Jellyfin Trickplay support (the Trickplay section) plus
  its async pipeline, strip cache, and hardening; OSC Preview API support
  (`user-data/osc/draw-preview` + display-size override in the draw paths);
  TLS options (`tls_verify`/`cacert`); decode-worker option-name version probe;
  cross-platform curl/ffmpeg discovery (`find_binary`, `curl_path`/`ffmpeg_path`).
  The worker's demuxer args are otherwise upstream's, unchanged

## Releases

Every change to the script gets a release. The mpv-config vendor and
standalone users pin these.

1. Add a `CHANGELOG.md` section (Keep a Changelog format)
2. Open a PR and merge it (squash)
3. `gh release create vX.Y.Z --repo MrGameVlogger/thumbfast-jellyfin --title "vX.Y.Z" --notes-file <changelog-section> thumbfast-jellyfin.lua thumbfast.conf`
   The release mints the tag at main; a bare `git tag vX.Y.Z` fails in
   non-interactive terminals (use `git tag -a vX.Y.Z -m "vX.Y.Z"` if you
   must tag first)
4. Sync the vendored copy: `mpv-config`'s `scripts/thumbfast.lua` must stay
   byte-identical (PR there + bump its version pin + `git -C ~/.config/mpv pull`)
   - New script-opts must also be documented in mpv-config's
     `script-opts/thumbfast.conf` comments (at their defaults; never touch
     user-tuned values). The conf is user-owned and outside the byte-identical
     contract, so it drifts silently otherwise. `mp.options.read_options`
     falls back to script defaults for missing keys and nothing breaks. The
     knobs just go undocumented (this is how `cache_max_mb` was missed).

- Tag format: `v1.0.0`, `v1.1.0`, etc.
- Include `thumbfast-jellyfin.lua` and `thumbfast.conf` in each release
- Semantic versioning: patch for fixes, minor for features, major for breaking changes

## Related projects

- https://github.com/po5/thumbfast: original thumbnailer
- https://github.com/MrGameVlogger/jf-mpv-osc: Jellyfin-styled OSC (uses thumbfast; this script provides its seek previews)
- https://github.com/MrGameVlogger/jellyfin-mpv-play: Jellyfin client for mpv
