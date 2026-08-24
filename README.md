# Cirque Desktop Release

Cirque Desktop is a Windows music client for Navidrome and compatible Subsonic API servers. This repository is the public distribution point for the desktop installer builds, release notes, and user help.

Cirque Desktop is distributed for testing and evaluation.

## Current Download

- x64 installer: [downloads/Cirque.Desktop.v1.0.41.win-x64.Setup.exe](downloads/Cirque.Desktop.v1.0.41.win-x64.Setup.exe)
- ARM64 installer: [downloads/Cirque.Desktop.v1.0.41.win-arm64.Setup.exe](downloads/Cirque.Desktop.v1.0.41.win-arm64.Setup.exe)
- Version: `1.0.41`
- Package type: per-user Windows installer
- Supported architectures: `win-x64`, `win-arm64`
- Minimum OS: Windows 10 version 2004 / build 19041 or later

The installers do not require Administrator rights. They install per-user under `%LocalAppData%\Programs\Cirque Desktop`.

## What Cirque Desktop Does

- Connects to Navidrome with saved Local, VPN/Tailscale, Domain/HTTPS, and Custom connection profiles
- Streams music from standard Navidrome servers with queue persistence, resume, shuffle, repeat, and saved playback state
- Supports downloads, offline playback, mini-player mode, tray playback, and Windows media transport controls
- Includes podcasts and physical folder browsing where the connected server exposes those experimental endpoints
- Includes AI Tags, My Tags, skipped-track indicators, and richer drill-in dashboards where supported by the connected server
- Renders Pulse overview and story recap surfaces when compatible Pulse snapshots are available
- Includes desktop DSP/audio-profile features such as EQ, dynamics, stereo shaping, and AutoEQ import

## Device Compatibility

Cirque Desktop is built for Windows and supports:

- Windows x64 PCs
- Windows ARM64 PCs

Desktop-specific capabilities include:

- Resizable windowed UI with saved layout
- System tray integration and background playback
- Compact floating mini-player
- Windows media key and SMTC support

## Server Compatibility

Cirque Desktop works with standard Navidrome for the core Subsonic music-client experience. Some newer areas are shown only when the connected server advertises the matching experimental endpoints or plugin data.

### Works With Standard Navidrome

- Connection profiles and server switching
- Albums, artists, songs, playlists, favorites, search, playback, queue, shuffle, repeat, and resume
- Background playback, downloads, and offline playback
- Themes, settings, and persisted desktop layout

### Requires Navidrome Experimental Or Companion Plugins

These areas are optional. Cirque Desktop probes the server and hides unsupported sections instead of exposing broken UI.

Important: not every experimental feature is available in every `navidrome-experimental` build. The `stable` tag is the safer checkpoint. The `develop` tag is where newer work appears first.

| Feature | Server channel | What Cirque Desktop uses it for |
| --- | --- | --- |
| Podcasts | `stable` and `develop` | Podcast browsing, episode playback, and podcast source attribution where supported |
| Physical folder browsing | `stable` and `develop` | Folder roots, folder browsing, visible-track playback, and folder ZIP download |
| Enhanced scrobble attribution | Base attribution on `stable` and `develop`; richer breakdowns on `develop` | Pulse source/device/origin/playback-mode context |
| Pulse insights | Navidrome with plugin support plus the Pulse plugin | Weekly, monthly, and yearly recap overview and story surfaces |
| User-defined song tagging | `develop` only | My Tags and tag-based library workflows |
| AI Genre / AI Mood / My Tags dashboards | `develop` only | Server-backed AI Tags and My Tags dashboards |
| Skip / auto-pass disliked songs | `develop` only | Skipped-track indicators and skip-aware detail screens |

Experimental repositories:

- Navidrome experimental fork: [RFLundgren/navidrome_experimental](https://github.com/RFLundgren/navidrome_experimental)
- AI auto tagging plugin: [RFLundgren/AI-auto-tagging-plugin](https://github.com/RFLundgren/AI-auto-tagging-plugin)
- AI mood playlists plugin: [RFLundgren/AI-Mood-Playlists-Plugin](https://github.com/RFLundgren/AI-Mood-Playlists-Plugin)
- Pulse plugin and insight system: [RFLundgren/pulse](https://github.com/RFLundgren/pulse)

## Pulse Notes

Pulse is not part of the normal Subsonic API. It requires a Navidrome build with plugin support plus the Pulse plugin itself. Cirque Desktop reads generated Pulse snapshot payloads and renders them as overview cards and story-style recap screens.

Pulse can provide weekly, monthly, and yearly recaps including listening totals, top artists, tracks, albums, genres, sessions, diversity, playback origin, source/device attribution, streamed/downloaded breakdowns, and richer source/origin signatures where the server and plugin stack provide those fields.

Standard Navidrome ignores Cirque Desktop's additive attribution hints. Compatible `navidrome-experimental` and Pulse plugin builds are required before those richer source/origin recap sections appear.

## Installation

1. Download the installer that matches your PC architecture:
   - `Cirque.Desktop.v1.0.41.win-x64.Setup.exe` for Intel/AMD Windows PCs
   - `Cirque.Desktop.v1.0.41.win-arm64.Setup.exe` for ARM64 Windows PCs
2. Run the installer.
3. Complete the install wizard.
4. Launch Cirque Desktop and complete connection setup.

Updating is done by running a newer installer over the existing installation. Your saved connections, queue state, settings, and downloads remain under `%LocalAppData%\CirqueDesktop`.

## First Test Checklist

1. Install Cirque Desktop.
2. Open the app.
3. Add a connection profile for your server.
4. Use `Test Connection` before saving.
5. Confirm Library loads albums, artists, songs, and playlists.
6. Start playback and confirm Windows media controls and tray playback work.
7. Download a small album or playlist and confirm it appears under Downloads.
8. If using the experimental server stack, confirm Podcasts, Folders, AI Tags, My Tags, skipped-track indicators, and Pulse appear only where your server supports them.

## Documentation

- Full user help: [HELP.md](HELP.md)
- Release notes: [RELEASE_NOTES.md](RELEASE_NOTES.md)
- Privacy note: [PRIVACY.md](PRIVACY.md)
- Third-party notices: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)
- Checksums: [SHA256SUMS.txt](SHA256SUMS.txt)
- Desktop source repository: [RFLundgren/Cirque-Desktop](https://github.com/RFLundgren/Cirque-Desktop)

## Feedback

When reporting problems, include:

- Cirque Desktop version
- Windows version
- Device architecture (`x64` or `ARM64`)
- Server version
- Connection type
- Whether you are using standard Navidrome or the experimental fork
