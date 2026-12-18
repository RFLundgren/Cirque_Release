# Cirque Android Release

Cirque is a native Android music player for self-hosted Navidrome libraries, and one of very few Android players that can play your music **bit-perfect** to a USB DAC. This repository is the public distribution point for the release APK, installation notes, user help, and release notes.

## Bit-Perfect Playback On Android

Android normally sends every app's audio through its own mixer, which resamples and reprocesses it before your DAC hears it. Cirque bypasses that: with a USB DAC plugged in, it drives the DAC over its own USB audio driver, so the DAC receives exactly the samples in your files.

- **Untouched audio:** FLAC, ALAC (Apple Lossless), WAV and AIFF, streamed from Navidrome in original quality or played from downloads, at 16, 24 and 32-bit, straight to the DAC.
- **Volume without touching the samples:** the volume keys and a Playing-screen slider set the DAC's own hardware volume, and ReplayGain levelling and navigation-prompt ducking use it too.
- **You can see it:** quality badges show each song's format and tick the songs that will play bit-perfect on the DAC you have plugged in, with a `Bit-perfect only` filter, and the Playing screen shows `24/96 · Bit-perfect` while it does.
- **Proven, not promised:** `Settings` > `Diagnostics` > `Bit-perfect check` compares every song sent to the DAC with the FLAC file's own fingerprint and marks it `BIT-PERFECT`.
- **A real player, not a demo:** gapless albums, one USB session across songs, seeking, the notification, lock screen and Android Auto controls, calls and navigation prompts, and a clean stop when the DAC is unplugged.
- **Cirque's own code:** the USB transport and decoding were written from scratch for Cirque. Only libFLAC (BSD licence) is bundled.

FLAC bit-perfect playback is tested on a FiiO BTR17 at 44.1/16, 48/16 and 96/24. ALAC, WAV, AIFF, DAC volume and levelling are new in 0.1.205 and have not been through the same hardware testing yet, so please report anything odd.

Cirque is closed-source and currently distributed directly for testing. It targets Android phone, tablet, Android Auto, and Android TV use, with one shared playback core and a growing set of device-specific interface refinements.

## Current Download

- APK: [downloads/cirque-0.1.219.apk](downloads/cirque-0.1.219.apk)
- Version: `0.1.219`
- Package: `com.cirque.music`
- Build type: signed release APK
- Minimum Android version: Android 8.0 / API 26

If Android warns that the app came from an unknown source, allow installation from your browser or file manager, then install the APK again.

## What Cirque Does

- Connects to your own Navidrome server with saved connection profiles for Local, VPN/Tailscale, domain/HTTPS, and fully custom setups
- Streams in original quality or MP3 transcode mode
- Supports background playback, lock-screen controls, Bluetooth media buttons, queue save/restore, and scrobbling
- Downloads albums and playlists for offline playback with storage limits, retry support, and Smart Sync
- Includes Android Auto support for safe in-car browsing and playback
- Includes Android TV support with a dedicated D-pad interface, TV Home, TV Library, TV Playing, QR-based phone-to-TV profile transfer, TV Pulse, and a dark listening screen
- Plays FLAC, ALAC, WAV and AIFF bit-perfect to a USB DAC, bypassing Android's mixer, with a built-in check that proves each FLAC arrived unchanged
- Shows lyrics on the Playing screen (from your server, or LRCLIB when it has none), a spectrum and ambient visualiser, and a Now Playing home-screen widget
- Plays the internet radio stations saved on your Navidrome server, with Artist Radio and Song Radio and a biography popup for the playing artist
- Carries on listening across your devices with Cirque Connect: resume the queue another device left, or send what is playing to your TV or PC
- Shows new and missing albums from your artists with the New Releases server plugin
- Sorts playlists into collapsible groups on a Navidrome Experimental server that has playlist groups, and files saved queues, mixes and plugin playlists in groups for you
- Includes software DSP audio profiles with EQ, dynamics, route-based profile assignment, A/B bypass, meters, AutoEQ import, and room-measurement support
- Supports Pulse recaps where the server/plugin stack exposes them
- Supports Podcasts, Folders, AI Tags, and My Tags where the connected server exposes the required experimental endpoints

## Current Release Highlights

Version `0.1.219` adds Cirque Connect, New Releases and album tiles in Recently Played:

- **Resume on another device:** Cirque saves your queue and position to your server, and offers `Resume from` on your other devices. Works on any Navidrome server.
- **Continue on another device:** on a Navidrome Experimental server with Cirque Connect, send what's playing from Now Playing to another device that has Cirque open.
- **New Releases:** with the New Releases plugin on your server, `New from your artists` on Home and `Missing albums` on artist pages.
- **Recently Played:** songs played in a row from one album fold into one album tile.

See [RELEASE_NOTES.md](RELEASE_NOTES.md) for details.

### Previously, in 0.1.218

Version `0.1.218` adds internet radio, Artist and Song Radio, playlist groups and a run of lyrics and direct-USB fixes since 0.1.205:

- **Internet radio stations:** a Radios tab plays the stations saved on your Navidrome server, live, with Next and Previous to change station.
- **Artist Radio and Song Radio:** start a mix from an artist or song, like the Radio button in Navidrome's web player.
- **Playlist groups:** on a Navidrome Experimental server that has them, Library > Playlists shows collapsible groups, a Group box appears when you save a queue or mix, and Move to group files a playlist. Nothing changes on other servers.
- **Queue and playlists:** Clear Queue, Clear All But Current Song, and Clear All Songs for a playlist you own.
- **Lyrics and artist:** a Lyrics button on the mini-player, steadier lyrics scrolling, a Windows-style highlighted line, and a popup with the artist's photo and biography from the Playing screen.
- **Direct USB:** the queue keeps playing between songs, the song position follows the audio the DAC has actually played, and a dropped connection reconnects instead of ending the song.
- **Resume:** Cirque picks up the song you were on after a restart.

### Previously, in 0.1.205

Version `0.1.205` builds on the bit-perfect playback of 0.1.198:

- **More bit-perfect formats:** ALAC (Apple Lossless), WAV and AIFF. MP3, AAC, Opus and Vorbis can also play over direct USB (not bit-perfect) so a mixed queue never switches output.
- **DAC hardware volume:** the volume keys and a Playing-screen slider set the DAC's own volume, so playback stays bit-perfect. Navigation prompts duck the DAC instead of the audio.
- **Loudness levelling:** Track or Album ReplayGain, applied through the DAC's own volume over USB.
- **Quality badges:** each song's format (for example FLAC 24/96), a tick on songs that will play bit-perfect on your DAC, a `Bit-perfect only` filter, and `24/96 · Bit-perfect` on the Playing screen.
- **Playing screen:** lyrics (from your server, or LRCLIB when it has none; can be hidden in Settings), a spectrum and ambient visualiser, and a Now Playing home-screen widget.

See [RELEASE_NOTES.md](RELEASE_NOTES.md) for details.

### Previously, in 0.1.198

Version `0.1.198` added bit-perfect USB DAC playback and the podcast and Pulse work since 0.1.161.

- **Bit-perfect USB DAC playback** (opt-in, `Settings` > `Playback` > `Bit-perfect USB`): original FLAC streams and downloads go straight to a compatible USB DAC, bypassing Android's mixer, at 16, 24 or 32-bit. It's gapless, keeps one USB session across songs, and supports all the usual controls, the notification, lock screen and Android Auto. It stops cleanly when the DAC is unplugged.
- **Proof it is bit-perfect:** `Settings` > `Diagnostics` > `Bit-perfect check` compares each song sent to the DAC with the FLAC file's own fingerprint and marks it `BIT-PERFECT`.
- **Cirque's own audio code:** the USB transport and FLAC decoding were written from scratch for Cirque. Only libFLAC (BSD licence) is bundled.
- **Pulse and podcasts:** a Podcast Story page, episode details, downloaded podcast plays counted, and better played/resume reporting.
- **Android Auto:** more reliable compact artwork and automatic recovery from stale sources.

## Cirque Connect: Carry On Listening On Another Device

New in 0.1.219. Start an album on your phone, then pick it up on your TV or PC at the same song and second.

- **Resume from another device:** while Cirque plays, it saves the queue, the current song and the position to your server (about every 30 seconds, and whenever you pause, skip or seek). Open Cirque on another device signed in to the same server and user, such as Cirque on your TV or [Cirque Desktop](https://github.com/RFLundgren/Cirque_Desktop_Release) on your PC. A `Resume from` bar names the other device, the song and the position; tap `Resume` to carry on, or `X` to dismiss it. This uses the server's standard play queue, so it works on **any Navidrome server**. Opening Cirque never overwrites the queue another device left.
- **Continue On:** on a Navidrome Experimental server (`develop`) with the Cirque Connect extension, open `Now Playing` and tap `Continue On Another Device` (`Continue On` on Android TV). Pick a device that has Cirque open, and it starts the same queue at the same point while this one pauses. A phone is listed while Cirque is on screen; music keeps playing when you leave it, but the phone stops being listed.
- **Settings:** `Settings` > `Cirque Connect` turns sync and Continue On off and sets the name your other devices see for this one. The Continue On switch only appears when the server supports it.
- Podcast episodes and internet radio are not synced.

## New Releases: New And Missing Albums From Your Artists

New in 0.1.219. Needs the [New Releases plugin](https://github.com/RFLundgren/navidrome-new-releases) on your server, which checks MusicBrainz once a week for every artist in your library.

- **New from your artists** on Home: albums released in the last few weeks and announced ones, marked `Upcoming` or `In library`. Tap one to open the artist.
- **Missing albums** on artist pages: the albums and EPs you don't have. Tap one to see it on MusicBrainz.
- **Settings** > **New Releases** switches the Home card and the artist rows on or off, and lists artists the plugin skipped because they have no MusicBrainz artist ID in their tags, or one MusicBrainz doesn't know. Tag them with MusicBrainz Picard and rescan to include them.
- On servers without the plugin nothing appears and the settings page stays hidden.

## Recently Played Grouped By Album

New in 0.1.219. Songs you played in a row from one album fold into one album tile in Recently Played on Home; tap it to open the album. Single songs stay as song tiles, `View History` still lists every song, and the history keeps the last 100 plays.

## Bit-Perfect USB Notes

- It needs a USB DAC that Android exposes as a USB Audio Class device. It's tested on a FiiO BTR17.
- Bit-perfect needs `Original` streaming mode or downloaded files in FLAC, ALAC, WAV or AIFF. MP3, AAC, Opus, Vorbis and transcoded streams can still play over direct USB, decoded on the phone, but are not bit-perfect.
- DSD, multichannel and floating-point files use standard playback.
- Audio Profiles (EQ and effects) are switched off while bit-perfect USB is on.
- Bluetooth, Android Auto audio output and the phone speaker are not part of this route.

## Device Compatibility

Cirque currently supports these device types:

- Android phones: primary day-to-day experience
- Android tablets: supported with shared app behaviour and ongoing layout polish
- Android Auto: supported for safe browsing and playback controls, including playlists and downloads
- Android TV: supported for living-room playback with TV-specific Home, Library, Playing, Pulse, Search, Settings, and setup-transfer flows

Android Auto and Android TV both use host-controlled or remote-driven layouts, so they do not always expose every phone/tablet interaction in the same way.

## Server Compatibility

Cirque works with standard Navidrome for the core Subsonic-style music client experience. Some newer areas are shown only when the connected server advertises the matching experimental endpoints or plugin data.

### Works With Standard Navidrome

- Connection profiles and server switching
- Albums, artists, songs, playlists, favorites, search, playback, queue, shuffle, repeat, and resume
- Background playback and Android system media controls
- Offline album and playlist downloads to the phone/tablet
- Android Auto core browsing/playback and downloaded collection playback
- Themes, accent colours, display settings, and audio profiles
- Cirque Connect: Resume from another device

### Requires Navidrome Experimental Or Companion Plugins

These areas are optional. Cirque probes the server and hides unsupported sections instead of exposing broken UI.

Important: not every experimental feature is available in every navidrome-experimental build. The `stable` tag is the safer checkpoint. The `develop` tag is where newer work appears first.

| Feature | Server channel | What Cirque uses it for |
| --- | --- | --- |
| Podcasts | `stable` and `develop` | Podcast browsing, episode playback, server-side podcast state, and podcast playlist workflows where supported |
| Physical folder browsing | `stable` and `develop` | Folders section for navigating and playing by disk layout |
| Enhanced scrobble attribution | Base attribution on `stable` and `develop`; newer breakdown cards require `develop` | Richer Pulse source/device/origin/playback-mode context |
| Pulse insights | Navidrome with plugin support plus the Pulse plugin | Weekly, monthly, and yearly recaps including listening, diversity, source, tag, podcast, and comparison insight cards where available |
| User-defined song tagging | `develop` only | My Tags and tag-based browsing/filtering |
| AI Genre / AI Mood / My Tags dashboards | `develop` only | Library dashboards and server-backed tag browsing |
| On-demand plugin actions | `develop` only | Manual plugin/server actions where supported |
| Skip / auto-pass disliked songs | `develop` only | Skipped-track indicators and automatic skip behaviour |
| Genre exploration and genre merging | `develop` only | Richer genre browsing and cleaner server genre data |
| Playlist groups | `develop` only | Grouped Playlists list, Move to group, and a group box when saving |
| Cirque Connect: Continue On | `develop` only | Sending what's playing to another open Cirque app |
| New Releases | Navidrome with plugin task queues and actions (such as `develop`) plus the New Releases plugin | New from your artists on Home and Missing albums on artist pages |

Experimental repositories:

- Navidrome experimental fork: [RFLundgren/navidrome_experimental](https://github.com/RFLundgren/navidrome_experimental)
- AI auto tagging plugin: [RFLundgren/AI-auto-tagging-plugin](https://github.com/RFLundgren/AI-auto-tagging-plugin)
- AI mood playlists plugin: [RFLundgren/AI-Mood-Playlists-Plugin](https://github.com/RFLundgren/AI-Mood-Playlists-Plugin)
- Pulse plugin and insight system: [RFLundgren/pulse](https://github.com/RFLundgren/pulse)
- New Releases plugin: [RFLundgren/navidrome-new-releases](https://github.com/RFLundgren/navidrome-new-releases)

## Pulse Notes

Pulse is not part of the normal Subsonic API. It requires a Navidrome build with plugin support plus the Pulse plugin itself. Cirque reads the generated `Pulse-Data` snapshot payload and renders it as Overview and Story recap pages.

Pulse can provide weekly, monthly, and yearly recaps including top artists, tracks, albums, genres, moods, listening habits, sessions, streaks, diversity, recency, podcast insight fields, AI/My Tag patterns, comparison insights, source/device attribution, playback-origin attribution, streamed/downloaded breakdowns, and source/origin signatures where the server/plugin stack provides those fields.

Standard Navidrome ignores Cirque's additive attribution hints. Compatible navidrome-experimental and Pulse plugin builds are required before those extra source/origin cards appear.

## Installation

1. Download the current APK from this repository.
2. On your Android device, open Android settings and allow installs from your browser or file manager if prompted.
3. Open the APK and install it.
4. Open Cirque and complete the connection setup.

Updating is done by installing the newer APK over the existing app. Your saved connections, queue state, and downloads are preserved.

## First Test Checklist

1. Install the APK.
2. Open Cirque.
3. Add or import a connection profile.
4. Tap `Test Connection` before saving.
5. Confirm Library loads albums, artists, songs, and playlists.
6. Start playback and confirm Android notification controls appear.
7. If using downloads, download a small playlist or album and confirm it appears in Library > Downloads.
8. If using Android Auto, test normal playback, playlist playback, and reconnect resume.
9. If using Android TV, test Home, Library, Playing, Settings, and QR-based setup transfer.
10. If using the experimental server stack, confirm Podcasts, Folders, AI Tags, My Tags, skipped-track indicators, and Pulse appear only where your server supports them.

## Documentation

- Full user help: [HELP.md](HELP.md)
- Release notes: [RELEASE_NOTES.md](RELEASE_NOTES.md)
- Privacy note: [PRIVACY.md](PRIVACY.md)
- Third-party notices: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)
- Checksums: [SHA256SUMS.txt](SHA256SUMS.txt)

## Feedback

When reporting problems, include:

- Cirque version
- Android device model
- Android version
- Server version
- Connection type
- Whether you are using standard Navidrome or the experimental fork
- Whether the problem occurs on phone, tablet, Android Auto, or Android TV
