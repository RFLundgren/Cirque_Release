# Cirque Release Notes

## 0.1.198

This release adds bit-perfect USB DAC playback and brings the public APK up to date with everything since 0.1.161.

### Bit-Perfect USB DAC Playback (new)

- Opt-in in `Settings` > `Playback` > `Bit-perfect USB`. Original FLAC streams and downloaded FLAC files go straight to a compatible USB DAC, bypassing Android's mixer, so the DAC receives the file's exact samples (stereo 16, 24 and 32-bit).
- Cirque's own USB transport and FLAC decoding, written from scratch. No GPL code is included.
- One USB session across songs, re-opened only when the sample rate or bit depth changes. Albums play gaplessly, and the song shown changes when you actually hear it.
- Play, pause, seek, next, previous (the 3-second rule), notification, lock screen and Android Auto controls all work on the USB route. Calls pause it, navigation prompts briefly lower it, and unplugging the DAC stops it cleanly without falling back to the phone speaker.
- About ten seconds of buffering. A connection that drops after a long pause reconnects and carries on from the same point.
- The player shows the format actually sent to the DAC, for example `FLAC 24-bit / 96.0 kHz • Direct USB`.
- Built-in proof: `Settings` > `Diagnostics` > `Bit-perfect check` lists every song played over USB from start to end as `BIT-PERFECT` after comparing what was sent with the FLAC's own fingerprint (or with Android's FLAC decoder when the file has none). It also shows the USB underrun count.
- Streams and downloads can be mixed in one queue. Songs that cannot go bit-perfect (MP3, transcodes) use standard playback, and the next FLAC returns to USB.
- Audio Profiles are switched off while bit-perfect USB is on, because any processing would change the samples.
- Tested on a FiiO BTR17 at 44.1/16, 48/16 and 96/24, including unplugging, rapid skipping, long pauses and multi-hour playback.

### Podcasts And Pulse

- Pulse now has a Podcast Story page and individual episode details, downloaded podcast plays count toward Pulse, and Listening Style reflects real data.
- Podcast played status, listened state, resume and completion reporting were improved.

### Android Auto And Downloads

- Android Auto compact artwork is more reliable, and stale sources recover automatically.
- Active playlist rows in Downloads line up correctly.
- Sleep Timer's End of current track also works during bit-perfect USB playback.
## 0.1.161

This release refreshes the public APK in the `Cirque_Release` repository and brings the distribution docs back into line with the actual current app.

### Major Areas In This Build

- Android TV parity work across Home, Library, Search, Settings, setup transfer, and Playing
- Android TV Playing redesign with a dedicated footer mini-player dock, slimmer queue rows, stronger queue follow, and dark listening mode
- Pulse Story pages reworked to carry more of the recap detail instead of leaving most information in Overview
- Donationware prompt flow on phone/tablet Home with cooldown logic and delayed permanent opt-out
- Android Auto/playback persistence hardening for disconnect/reconnect scenarios, especially long podcast sessions and downloaded playlist sessions
- Queue restore now refreshes remote stream URLs from the active connection, reducing stale source-not-found playback failures after returning to an older queue

### Platform Notes

- Android Auto remains host-controlled, so some compact layouts may still omit artwork even when Cirque provides it
- Android TV is actively supported, but ongoing polish still focuses on real-device focus/navigation tuning and visual density
- Standard Navidrome continues to support the core app; Podcasts, Folders, AI Tags, My Tags, skipped-track indicators, and some Pulse insight cards still depend on the matching experimental server/plugin stack

## 0.1.132

- Playback queue snapshots now persist on more playback-state transitions, which improves resume after Android Auto/Bluetooth disconnects.
- Restored playback queues now rebuild remote stream URLs from the current active connection instead of replaying stale saved URLs.

## 0.1.131

- Donation reminder flow introduced on phone/tablet Home after meaningful use.
- Not now now applies a cooldown and permanent opt-out is intentionally delayed until later reminder appearances.

## 0.1.129

- Pulse Story pages now carry substantially more recap detail.
- Story chapters for tracks, albums, genres, sources, and closing cards are denser and more informative.

## 0.1.128

- Android TV Playing moved to a clearer two-region layout.
- TV footer mini-player dock added.
- Queue rows were slimmed back down and queue focus handoff was hardened.

## 0.1.114

- Android TV focus ownership, connection transfer, accent-following highlight, and exit behaviour were significantly improved.

## 0.1.101

- Earlier public release repository refresh with Android Auto queue persistence, Android TV dark listening screen, and Pulse/source-attribution support improvements.
