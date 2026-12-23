# Cirque Release Notes

## 0.1.220

The biggest Cirque release so far: Sonic Radio, Chromecast, remote control of your other devices, a smart playlist editor, word-by-word lyrics, live gigs, band news, and playing the music files on your phone. Many of these are new and have had little testing on real phones, so please report anything odd.

### Discover

- **Sonic Radio:** choose `Sonic Radio` in any song's menu to play songs that *sound* like it, or `Sonic Radio: More Like This` on Now Playing (`Sonic Radio` on Android TV) to keep the current song and refill Up Next.
- **Journey:** choose `Start Journey Here` on one song and `End Journey Here` on another. Cirque plays about 25 songs that move gradually from the first sound to the second.
- `Settings` > `Sonic Radio & Journey` sets the length: 25, 50 or 100 songs, or `Continuous`, which keeps adding more.
- Both need a sound analysis plugin such as [AudioMuse-AI](https://github.com/NeptuneHub/AudioMuse-AI-NV-plugin) on your server.

### Play It Anywhere

- **Chromecast:** a cast button on Now Playing sends the music to a Chromecast, Google or Nest speaker, Android TV or speaker group. Your phone is the remote, including the notification, lock screen and volume buttons. When casting stops, the song comes back to the phone at the same place, paused.
- **Cirque Connect remote control:** see what your other devices are playing and control them: previous, play or pause, next, seek and volume. They can control this one too. Needs a Navidrome Experimental server from December 2026 or later.

### Playlists And Lyrics

- **Smart playlist editor:** `New Smart Playlist` in `Library` > `Playlists` makes a playlist that fills itself from rules, with groups, a sort order, a limit and a live preview. `Edit Rules` changes one you own, and Smart Mix Builder can hand its choices over. Needs a Navidrome Experimental server from December 2026 or later.
- **Word-by-word lyrics:** the current line lights up word by word when the lyrics have a time for every word. Cirque now also asks LRCLIB about songs whose server lyrics have no word times. `Settings` > `Display` turns word lighting or all online lookups off.
- **Find a song by its words:** type a line you remember in `Search`. Needs a Navidrome Experimental server from December 2026 or later.

### News From Your Artists

- **Latest** on artist pages shows announced and new releases, and who joined or left the band in the last two years. Needs the [New Releases plugin](https://github.com/RFLundgren/navidrome-new-releases); lineup changes need version 0.2.0 or later of it.
- **Live Gigs:** upcoming gigs by the artists in your library, near home, in one country, across Europe or everywhere, with ticket links. Shown on Home, artist pages and a page of their own. `Settings` > `Live Gigs` sets how many months ahead to show. Needs the Live Gigs plugin on your server. Concert data by [JamBase](https://www.jambase.com).

### Music On Your Phone

- **Music files on this phone:** turn on `Music On This Phone` in `Settings` > `Offline & Downloads` (off by default) to play FLAC, MP3, M4A, OGG, Opus, WAV and AIFF files stored on the phone, by album, artist or song. Nothing about them is sent to your server.
- **No server needed:** with no server saved, Cirque opens on the phone's music by itself. Connect one at any time. Removing your only server asks first and keeps your downloads.

### Also New And Fixed

- AI Tags and My Tags cards show how many songs and albums carry each tag, on a Navidrome Experimental server from December 2026 or later.
- **Fixed:** Cirque could read another plugin's data playlist, such as the New Releases one, in place of your Pulse recap.

### Help, Privacy And Permissions

- New Help guides for all of the above, including Control Another Device, Casting To Chromecast, Smart Playlists, Live Gigs and Music Files On This Phone.
- Cirque asks for `Music and audio` access only when you choose to play the files on your phone.
- Casting uses the Google Cast SDK. The privacy policy explains what a speaker is given when you cast.
- Casting, Live Gigs, New Releases, the smart playlist editor, Journey, lyrics and music files on the device are not on Android TV.

## 0.1.219

This release adds Cirque Connect, New Releases and album tiles in Recently Played.

### Cirque Connect

- **Resume on another device:** while Cirque plays, it saves the queue, the current song and the position to your server. Open Cirque on another device signed in to the same server and user (your TV, or Cirque Desktop on your PC) and a `Resume from` bar offers to carry on at the same song and second. This uses the server's standard play queue, so it works on any Navidrome server. Opening Cirque never overwrites the queue another device left.
- **Continue on another device:** on a Navidrome Experimental server with Cirque Connect, `Now Playing` has `Continue On Another Device` (`Continue On` on Android TV). Pick a device that has Cirque open and it takes over at the same point while this one pauses. On a phone, Cirque must be on screen to receive.
- `Settings` > `Cirque Connect` turns both off and sets the name your other devices see for this one. Podcast episodes and internet radio are not synced.

### New Releases

- With the [New Releases plugin](https://github.com/RFLundgren/navidrome-new-releases) on your server, Home shows `New from your artists`: albums by artists in your library released in the last few weeks, and announced ones. Tap one to open the artist.
- Artist pages show `Missing albums`, the albums and EPs you don't have. Tap one to see it on MusicBrainz.
- `Settings` > `New Releases` switches each one off and lists artists the plugin skipped because their MusicBrainz ID is missing or unknown. Nothing appears on servers without the plugin.

### Recently Played

- Songs played in a row from one album now fold into a single album tile on Home; tap it to open the album. Single songs stay as song tiles, `View History` still lists every song, and the history keeps the last 100 plays.

### Help And Privacy

- New Help sections for Resume On Another Device, Continue On Another Device and New Releases. The privacy policy now covers what Cirque Connect sends to your server.

## 0.1.218

This release adds internet radio stations, Artist Radio and Song Radio, playlist groups and a set of lyrics, resume and direct-USB improvements since 0.1.205. It has not been through the same long hardware testing as 0.1.205's FLAC bit-perfect playback, so please report anything odd.

### Playlist Groups

- On a Navidrome Experimental server that has playlist groups, `Library` > `Playlists` shows your playlists in collapsible groups with a count, then `Not in a group`, then `Shared with me` for other people's playlists. A `Grouped` switch turns it off, your open and closed choices are remembered, and the search box also matches group names.
- Choose `Move to group...` on a playlist (the three-dot menu in Library or inside the playlist) to file it, or `No group` to take it out. The box suggests the groups you already have.
- Saving the queue, an artist, genre or favourites mix, a Smart Mix, or creating a playlist from `Add to playlist` has a `Group` box. A saved queue starts in `Queues`, an artist mix in `Radio` and a genre mix in `Genres`; change these in `Settings` > `Playlist Groups`.
- Plugins such as AI Mood Playlists and AI Daily Mixes (0.4.0 or later) file their playlists in a group too, and keep a playlist in whichever group you move it to. Nothing changes on other servers: no group options appear.

### Internet Radio Stations

- A `Radios` tab plays the internet radio stations saved on your server (in Navidrome, under Radios in its web interface). It only appears when your server has stations. Each station shows its artwork, name and stream host, with Play and Website buttons; Next and Previous change station.
- Stations play live from their own address (`.pls`, `.m3u` and `.asx` links are followed). The Playing screen shows LIVE, seeking is off, and a station that drops stays put with `Press Play to reconnect`. Stations always use standard playback, are not scrobbled and have no lyrics or favourites.

### Radio, Queue And Playlists

- **Artist Radio and Song Radio:** start a mix from an artist or a song, like the Radio button in Navidrome's web player.
- **Clear the queue or a playlist:** `Up Next` has a `Clear` menu with `Clear Queue` and `Clear All But Current Song`. Playlists you own can be emptied with `Clear` (or `Clear All Songs...` in Library); the playlist and its name stay on your server. This can't be undone.
- **Resume where you left off:** Cirque picks up the song you were on after a restart.

### Playing Screen And Lyrics

- **About the artist:** tap the artist's name on the Playing screen for their photo and biography, with a `Go to artist page` button. On Android TV use the new `Artist` button.
- **Lyrics:** a `Lyrics` button on the mini-player opens the Playing screen with lyrics in view. Scrolling the lyrics yourself no longer fights the panel, and the line being sung is larger, bold and in the accent colour, with lines already sung dimmed.

### Direct USB

- **Queue keeps playing:** fixed the queue stopping after each song (seen with Artist Radio and downloaded songs) when Bit-perfect USB is on. With no DAC plugged in Cirque no longer tries direct USB, and a song direct USB cannot carry on to plays on standard playback instead of waiting for you to press play.
- **Steadier streaming:** a dropped connection mid-song now reconnects up to five times over about 15 seconds instead of three times in 3 seconds. Each dropout and reconnect adds a line to the diagnostics log.
- **True position:** the song position comes from the audio the DAC has actually played, so the seek bar, lyrics highlight and resume point stay in step with what you hear.

### Help, Privacy And Builds

- New Help sections for Internet Radio Stations, Playlist Groups and a Glossary, plus troubleshooters for a radio station that won't play and for music that breaks up over direct USB. The privacy policy now covers internet radio and Artist Radio.
- The Android TV launcher banner was added. A Google Play build with no donation links now exists alongside this GitHub APK; the two share the same app ID and signing key.

## 0.1.205

This release builds on 0.1.198's bit-perfect USB playback with more formats, DAC hardware volume, loudness levelling and quality badges, and adds lyrics, a visualiser and a home-screen widget.

FLAC bit-perfect playback is unchanged from 0.1.198 and tested on a FiiO BTR17. The other items below are new and have not been through the same hardware testing yet, so please report anything odd.

### Bit-Perfect USB

- **More formats:** ALAC (Apple Lossless), WAV (including RF64 and extensible) and AIFF now play bit-perfect over direct USB, streamed in `Original` mode or downloaded.
- **Lossy songs over direct USB:** MP3, AAC, Opus, Vorbis and `Transcode MP3` streams can also play over direct USB, decoded on the phone, so a mixed queue never switches output. They are not bit-perfect and show no tick. Turn it off with `Lossy songs over direct USB` in `Settings` > `Playback`.
- **DAC hardware volume:** while direct USB plays, the phone's volume keys and a new slider on the Playing screen set the DAC's own volume, so the samples stay untouched. Cirque remembers the level for each DAC, starts a new DAC at a moderate level, and puts the DAC back as it found it when direct USB stops. Navigation prompts turn the DAC down instead of changing the audio.
- **More DACs:** direct USB reads each DAC's own descriptors to choose its interface, format and clock, and supports USB Audio Class 1 DACs. A song at a sample rate the DAC cannot play goes straight to standard playback.

### Loudness Levelling

- Track and Album levelling in `Settings` > `Playback`, using the ReplayGain values Navidrome reports, with a preamp. Over bit-perfect USB it works through the DAC's own volume; standard playback turns loud songs down. Downloads keep their ReplayGain values.

### Quality Badges

- Songs show a quality badge such as `FLAC 24/96`, `DSD64` or `MP3 320` in Library, Search, playlists, artist pages and on Android TV, coloured by tier: DSD, Hi-Res, 24-bit or CD. Albums show their tier.
- With bit-perfect USB on, badges get a tick when the song will play bit-perfect on the plugged-in DAC, Album Detail marks albums where every song does, and Library has a `Bit-perfect only` filter. `Settings` > `Playback` shows the DAC's sample rates, bit depths and volume range.
- The Playing screen shows what reaches the output: `24/96 · Bit-perfect` with a tick, `24/96 → 16-bit` when standard playback reduces the file, or `FLAC → MP3 192` when the server converted the stream.

### Playing Screen And Widget

- **Lyrics:** a Lyrics panel reads lyrics from your Navidrome server first (read only), then asks LRCLIB (lrclib.net) when the server has none, sending only the song's title, artist, album and length. Timed lyrics scroll with the song and highlight the current line; tap a line to jump there. Each song is looked up once and kept on the phone. `Settings` > `Display` can hide lyrics completely or keep them server-only.
- **Visualiser:** spectrum bars over the artwork and an ambient background of blurred artwork that moves with the music. They only read a copy of the audio, so bit-perfect output is unchanged. Choose in `Settings` > `Display`.
- **Home-screen widget:** a Now Playing widget with artwork, title and controls. It works during bit-perfect USB playback and restarts the last queue when Cirque is closed.

### Fixes

- Playing no longer says `Direct USB unavailable` after the DAC was unplugged, or on later songs after one song could not start over USB.
- Downloads always fetch the original file, so a server-side bitrate limit can no longer convert them, and they keep their format details for badges offline.

### Privacy

- The only new outside connection is the optional LRCLIB lyrics lookup described above. See [PRIVACY.md](PRIVACY.md).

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
