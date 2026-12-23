# Cirque Android Release

Cirque is a native Android music player for self-hosted Navidrome libraries, and one of very few Android players that can play your music **bit-perfect** to a USB DAC. It also plays the music files on your phone, with or without a server. For Windows, see [Cirque Desktop](https://github.com/RFLundgren/Cirque_Desktop_Release). This repository is the public distribution point for the release APK, installation notes, user help, and release notes.

## What Cirque gives you

| | |
|---|---|
| **Bit-perfect USB audio** | Your FLAC, ALAC, WAV and AIFF files sent to a USB DAC exactly as they are, past Android's mixer, with proof |
| **Your whole library, anywhere** | Phone, tablet, Android Auto and Android TV, streaming in original quality or offline from downloads |
| **Carry on on another device** | Cirque Connect resumes your queue on another phone, TV or PC, hands it over, and lets any device control another |
| **Chromecast** | Cast to Google and Nest speakers, Chromecasts, Android TVs and speaker groups |
| **Music discovery** | Sonic Radio and Journey (songs that *sound* alike), Artist and Song Radio, Smart Mixes, smart playlists and internet radio |
| **News from your artists** | New and missing albums, lineup changes, and upcoming gigs with ticket links |
| **Lyrics** | Synced lyrics that light up word by word, and search for a song by a line you remember |
| **Pulse** | Weekly, monthly and yearly recaps of your listening, as a dashboard or a shareable story |
| **Sound shaping** | A full DSP chain with EQ, dynamics, crossfeed, reverb, AutoEQ import and room measurement, per output device |
| **Works without a server too** | Plays the music files stored on your phone |
| **Private** | No ads, no analytics, no tracking, no account |

Some of these need a plugin on your server or the [Navidrome Experimental](https://github.com/RFLundgren/navidrome_experimental) server. [Server Feature Visibility](#server-feature-visibility) says which. Cirque hides what your server can't do.

## Bit-Perfect Playback On Android

Android normally sends every app's audio through its own mixer, which resamples and reprocesses it before your DAC hears it. Cirque bypasses that: with a USB DAC plugged in, it drives the DAC over its own USB audio driver, so the DAC receives exactly the samples in your files.

- **Untouched audio:** FLAC, ALAC (Apple Lossless), WAV and AIFF, streamed from Navidrome in original quality or played from downloads, at 16, 24 and 32-bit, straight to the DAC.
- **Volume without touching the samples:** the volume keys and a Playing-screen slider set the DAC's own hardware volume, and ReplayGain levelling and navigation-prompt ducking use it too.
- **You can see it:** quality badges show each song's format and tick the songs that will play bit-perfect on the DAC you have plugged in, with a `Bit-perfect only` filter, and the Playing screen shows `24/96 · Bit-perfect` while it does.
- **Proven, not promised:** `Settings` > `Diagnostics` > `Bit-perfect check` compares every song sent to the DAC with the FLAC file's own fingerprint and marks it `BIT-PERFECT`.
- **A real player, not a demo:** gapless albums, one USB session across songs, seeking, the notification, lock screen and Android Auto controls, calls and navigation prompts, and a clean stop when the DAC is unplugged.
- **Cirque's own code:** the USB transport and decoding were written from scratch for Cirque. Only libFLAC (BSD licence) is bundled.

FLAC bit-perfect playback is tested on a FiiO BTR17 at 44.1/16, 48/16 and 96/24. ALAC, WAV, AIFF, DAC volume and levelling have not been through the same hardware testing yet, so please report anything odd.

Cirque is closed-source and currently distributed directly for testing. It targets Android phone, tablet, Android Auto, and Android TV use, with one shared playback core and a growing set of device-specific interface refinements.

## Current Download

- APK: [downloads/cirque-0.1.220.apk](downloads/cirque-0.1.220.apk)
- Version: `0.1.220`
- Package: `com.cirque.music`
- Build type: signed release APK
- Minimum Android version: Android 8.0 / API 26

If Android warns that the app came from an unknown source, allow installation from your browser or file manager, then install the APK again.

## New in 0.1.220

- **Sonic Radio and Journey:** queues of songs that sound alike, and a path from one song's sound to another's
- **Chromecast:** cast from Now Playing, with the phone as the remote
- **Cirque Connect remote control:** see and control what your other devices are playing
- **Smart playlist editor:** playlists that fill themselves from rules, with a live preview
- **Word-by-word lyrics**, and **finding a song by a line of its lyrics**
- **Live Gigs:** upcoming gigs by your artists, near you or anywhere
- **Latest** on artist pages: new and announced releases, and band lineup changes
- **Music files on this phone**, and **using Cirque without a server**
- **Song and album counts** on AI Tags and My Tags cards
- **Fixed:** Cirque could read another plugin's data playlist in place of your Pulse recap

## Features

### Core Playback
- Stream your Navidrome library in original quality or transcoded MP3
- Background playback with lock-screen and notification media controls
- Bluetooth headphone button support
- Scrobbling to Navidrome (which forwards to Last.fm if configured)
- Offline play count sync - listens recorded while offline are submitted when your server is next reachable
- Sleep timer - pause after 15/30/45/60 minutes or at the end of the current track
- Resume where you left off - after Cirque is closed or the phone restarts, it comes back on the same song at the same position, paused
- Lyrics on the Playing screen: from your Navidrome server first, then LRCLIB when the server has none or none timed word by word; timed lyrics scroll with the song (pausing for 4 s while you scroll them yourself) and lines can be tapped to seek. Can be hidden, or kept server-only, in Settings
- Word-by-word lyrics, like karaoke, when the lyrics have a time for every word
- Find a song by a line of its lyrics in Search (Navidrome Experimental servers from December 2026 or later)
- A Lyrics button on the mini-player opens Playing straight at the lyrics
- Spectrum-bar and ambient-artwork visualiser on the Playing screen (reads a copy of the audio, so bit-perfect output is unchanged)
- Now Playing home-screen widget
- Tap the artist name on the Playing screen for the artist's photo and biography, with a link to their page

### Bit-Perfect USB DAC Playback
- Opt-in direct USB output: original FLAC, ALAC, WAV and AIFF streams and downloads go straight to a compatible USB DAC, bypassing Android's mixer, so the DAC receives the file's exact samples (stereo 16/24/32-bit)
- MP3, AAC, Opus and Vorbis can also play over direct USB (decoded on the phone, not bit-perfect), so a mixed queue never switches output; this can be turned off
- DAC hardware volume: the volume keys and a Playing-screen slider set the DAC's own volume, remembered per DAC, so playback stays bit-perfect
- Loudness levelling (Track or Album ReplayGain from Navidrome) through the DAC's volume over USB, and by turning loud songs down on standard playback
- Quality badges (for example FLAC 24/96, coloured by tier) across Library, Search and playlists, with a tick on songs that will play bit-perfect on the plugged-in DAC and a `Bit-perfect only` Library filter
- Reads each DAC's own USB descriptors to pick its interface, formats and clock; USB Audio Class 1 and 2
- One USB session across tracks - re-opened only on a sample-rate or bit-depth change; gapless albums, with the song shown changing when it is actually heard
- Pause/resume, seeking, the 3-second previous rule, and correct play/pause state and position in the notification, lock screen, and Android Auto
- Streams and downloads mix in one queue; ineligible songs (DSD, multichannel, floating-point WAV) use standard playback and the next eligible song returns to USB
- Audio focus (calls pause and resume it, other apps pause it, navigation prompts duck it), clean stop on DAC unplug, resume at the saved position after a restart, and scrobbling
- Audio Profiles are switched off while it is enabled, so nothing alters the samples
- Built-in proof: every song played from start to end is fingerprinted as it goes to the DAC and compared with the FLAC's own MD5 (or with Android's FLAC decoder when the file has none); results are in Settings > Diagnostics > Bit-perfect check
- About ten seconds of buffering, and dropped streams reconnect at the same byte (up to five tries over about 15 s) instead of restarting the song; each dropout is logged with buffer level, download speed and the speed the song needs
- Cirque's own clean-room USB transport and FLAC decoding over libFLAC (BSD); no GPL code
- USB test tone, open/close stress test, format inspection and interface probes live in Settings > Diagnostics

### Browsing & Library
- Browse by Albums, Artists, Songs, Genres, Playlists, Favorites, Podcasts, Folders, AI Tags, and My Tags where supported
- AI Tags and My Tags cards show how many songs and albums carry each tag (needs a navidrome-experimental `develop` build from December 2026 or later)
- List or Grid layout per section, each remembered independently
- Pull-to-refresh on all library screens
- Text filter on any library section
- Recently Played history with full history view and clear. Songs played in a row from one album fold into one album tile on Home (tap it to open the album); single songs stay as song tiles, and the history keeps the last 100 plays
- Jump Back In card on Home to resume a paused queue

### Cirque Connect (carry on listening on another device)
- **Resume from another device** - while Cirque plays, it saves the queue, the current song and the position to your server (about every 30 seconds, and when you pause, skip or seek). Open Cirque on another device signed in to the same server and user (your TV, or Cirque Desktop on your PC) and a **Resume from** bar names the other device, the song and the position. Tap **Resume** to carry on at the same song and second. Uses the server's standard play queue (`savePlayQueue` / `getPlayQueue`), so it works on **any Navidrome server**. Opening Cirque never overwrites the queue another device left
- **Continue On** - on a Navidrome Experimental server with the `cirqueConnect` extension, Now Playing has **Continue On Another Device** (**Continue On** on Android TV). Pick a device that has Cirque open, and it takes over at the same point while this one pauses. A phone is listed while Cirque is on screen
- **Remote control** (new in 0.1.220) - on a server with `cirqueConnect` version 2, Now Playing's **Your Devices** (**Devices** on TV) lists what every open device is playing and has **Control**: previous, play or pause, next, seek and volume. A **Playing on** bar offers the same when another device plays and this one doesn't. Other devices can control this one too; a phone stays reachable while music plays in the background and for 10 minutes after it stops
- **Settings > Cirque Connect** - turns sync, Continue On and remote control off, and sets the name your other devices see for this one. The Continue On and remote control switches only show when the server supports them
- Podcast episodes and internet radio are not synced

### Music Files On This Phone
- **Library > On This Phone** - plays the FLAC, MP3, M4A, OGG, Opus, WAV and AIFF files stored on the phone, with or without a server and in Offline Mode
- Off by default: turn it on with **Music On This Phone** in **Settings > Offline & Downloads**
- Browse by album, artist or song
- **No server at all?** Cirque opens on the phone's music by itself and hides what needs a server; connect one at any time with **Connect A Server** or in **Settings > Connection**
- Same player and queue as server songs; with a USB DAC and Direct USB, FLAC, WAV and AIFF reach the DAC bit-perfect
- Nothing about these files is sent to the server (no scrobbles, favourites or saved queue)

### Chromecast
- **Cast button on Now Playing** - pick a Chromecast, Google or Nest speaker or display, Android TV or speaker group on your Wi-Fi. The speaker streams straight from your Navidrome server, with title, artist, album and cover art on screen
- **Phone as the remote** - play, pause, skip, seek, queue changes and the volume buttons all control the speaker, also from the notification and lock screen
- **Clean hand-back** - Stop Casting, or losing the speaker, brings the song back to the phone at the same place, paused
- Downloads are streamed from the server when cast; formats Cast devices can't play (WMA, ALAC, DSD, above 96 kHz) are sent as MP3 320
- **Settings > Playback > Chromecast** turns it off. Needs Google Play services, and the speaker must be able to reach your server address

### Sonic Radio and Journey
- Needs a sound analysis plugin such as [AudioMuse-AI](https://github.com/NeptuneHub/AudioMuse-AI-NV-plugin) enabled on your server, which makes Navidrome advertise the `sonicSimilarity` extension
- **Sonic Radio** in any song's menu - that song plays first, then songs that *sound* like it (Song Radio goes by similar artists; this goes by the audio itself)
- **Sonic Radio: More Like This** on Now Playing (**Sonic Radio** on Android TV) - keeps the current song and refills Up Next with songs that sound like it
- **Journey** - choose **Start Journey Here** on one song and **End Journey Here** on another, and Cirque plays a path of about 25 songs that moves gradually from the first song's sound to the second's
- **Settings > Sonic Radio & Journey** - turns them off, and sets the Sonic Radio length: 25, 50 or 100 songs, or **Continuous**, which adds 25 more whenever three or fewer are left
- Songs the plugin hasn't analysed yet say so. Without the plugin nothing appears and the settings page stays hidden

### New Releases
- Needs the [New Releases plugin](https://github.com/RFLundgren/navidrome-new-releases) on your server, which checks MusicBrainz once a week for every artist in your library
- **New from your artists** on Home - albums released in the last few weeks and announced ones, marked Upcoming or In library. Tap one to open the artist
- **Latest** on artist pages (new in 0.1.220) - the artist's announced and new releases, and who joined or left the band in the last two years. Lineup changes need plugin v0.2.0 or later
- **Missing albums** on artist pages - the albums and EPs you don't have. Tap one to see it on MusicBrainz
- **Settings > New Releases** - switches the Home card and artist rows on or off, and lists artists the plugin skipped (no MusicBrainz artist ID in their tags, or one MusicBrainz doesn't know)
- Without the plugin nothing appears and the settings page stays hidden

### Live Gigs
- Needs the [Live Gigs plugin](https://github.com/RFLundgren/navidrome-live-gigs) on your server, which asks JamBase once a day for gigs by the artists in your library
- **Live Gigs** in Home's Quick Actions - gigs near home, in one country, in Europe or everywhere, with search and ticket links
- **Home** shows the next gigs near you or in your country, and **artist pages** show each artist's next gigs
- **Settings > Live Gigs** - switches each part on or off, sets how many months ahead to show (1 to 6, or everything the server has) and lists artists the plugin skipped. Without the plugin nothing appears
- Phones and tablets only, not Android TV. Concert data by [JamBase](https://www.jambase.com)

### Search
- Full search across artists, genres, albums, and tracks
- Recent searches saved and replayable
- Genre search opens the Library genre drill-down

### Queue & Playlists
- Full Up Next queue with reorder, remove, and jump
- **Clear the queue or a playlist** - Clear Queue (stays empty after a restart) or Clear All But Current Song in Up Next, and Clear on a playlist (or Clear All Songs... in its Library menu) to empty it on the server while keeping the playlist and its name
- Shuffle and Repeat (off / all / one)
- Save the current queue as a Navidrome playlist
- **Playlist groups** (on a Navidrome Experimental server that has them) - Library > Playlists sorts your playlists into collapsible groups with counts, then "Not in a group" and "Shared with me", with a Grouped switch. **Move to group...** on a playlist's menu files it (suggesting your existing groups), and the Save Queue, artist, genre, favourites and Smart Mix saves and Add to playlist have a group box. New queue saves start in `Queues`, artist mixes in `Radio` and genre mixes in `Genres`, changeable under Settings > Playlist Groups. On other servers nothing changes
- **Smart playlist editor** (new in 0.1.220, phones and tablets, on a Navidrome Experimental server that supports it) - make and change playlists that fill themselves from rules, with groups, sort, limit, live preview and edit as text. Smart Mix Builder can hand its choices to it
- Drag-reorder tracks inside a playlist, saved back to the server
- Per-track and per-album playlist add from any song menu

### Radio & Smart Mixes
- **Internet radio stations (Radios tab)** - plays the stations saved on your server (Navidrome: Radios in its web UI), shown only when the server has some. Station cards with artwork, Play and Website; Next/Previous change station; live playback (LIVE, no seeking, Pause then Play reconnects, stays on a station that drops); .pls/.m3u/.asx links followed and HLS supported; always standard output; not scrobbled. Separate from Artist Radio / Song Radio
- **Artist Radio** and **Song Radio** - up to 100 songs from your library, the artist's own mixed with similar artists' (Navidrome's getSimilarSongs; falls back to the artist's own songs when the server has few)
- **Smart Mix Builder** on Home - combine genre rules, artist rules, Favorites, Recently Added, and Avoid Repeats
- **Genre Mix** - random tracks from a chosen genre
- **Artist Mix** - tracks from an artist's discography, spread across albums
- **Favorites Mix** - tracks from your starred songs and albums
- All mixes support Play Now, Add To Queue, or Save As Playlist
- Mix sizes: 25, 50, or 100 tracks

### Offline Downloads
- Download albums and playlists to app-private storage for offline listening
- Wi-Fi only or Wi-Fi + mobile data download policy
- Configurable storage limit with usage and largest-collection breakdown
- Retry Failed Tracks for partial downloads - only missing tracks are re-downloaded
- Smart Sync - keep a selected album or playlist up to date with a delta sync
- Downloads prefer local files automatically during normal playback when available
- Android Auto download-first browsing option

### Audio Profiles (Software DSP)
A full software signal chain runs inside Cirque's audio pipeline - no hardware effects API, works identically on every device. Profiles are off while Bit-Perfect USB playback is enabled.

**Signal chain:** Preamp -> Noise Gate -> Dynamic EQ (10 bands) -> Compressor -> Harmonic Exciter -> Stereo Width -> Crossfeed -> Convolution Reverb -> Brick-wall Limiter

| Stage | What it does |
|---|---|
| **Preamp** | Overall gain before any processing |
| **Noise Gate** | Silences background noise below a set threshold |
| **Dynamic EQ** | 10-band parametric EQ with optional per-band frequency-selective compression |
| **Compressor** | Evens out dynamics; soft knee, RMS detection, makeup gain |
| **Harmonic Exciter** | Adds upper-harmonic presence and detail |
| **Stereo Width** | M/S-based stereo image control (narrows to mono, widens beyond unity) |
| **Crossfeed** | Reduces headphone listening fatigue via natural inter-channel blending |
| **Convolution Reverb** | Load any WAV impulse response file to apply a real acoustic space |
| **Limiter** | Automatic brick-wall protection when positive gain is present |

Profiles are named and assigned to output routes - Speaker, Wired, Any Bluetooth, or specific Bluetooth device names. The right profile applies automatically when a device is connected.

**Also includes:**
- Interactive EQ canvas with draggable handles and a live frequency curve
- Real-time Input / Gain Reduction / Output level meters during playback
- 10 built-in presets (Flat Reference, Warm, Bright, Bass Boost, V-Shape, Late Night, Podcast, and more)
- AutoEQ import - fetch measured headphone correction profiles by model name
- Room Measurement - pink noise mic capture with automatic correction profile generation
- A/B Bypass for instant processed/unprocessed comparison
- Profile import/export (JSON)

### Personalisation
- Always Dark / Always Light / Follow System themes
- Six preset accent colours: Emerald, Ocean, Sunset, Amethyst, Monochrome, Rose
- Custom hue-based accent with a slider
- Control strip position: Left, Right, Top, or Bottom
- Configurable Home shortcut chips and Downloads filter chips

### Pulse (your listening, wrapped)
Weekly, monthly and yearly listening recaps, powered by the optional [Navidrome Pulse plugin](https://github.com/RFLundgren/pulse). Cirque reads the recap the plugin writes for *you* and shows it two ways:

- **Overview** - a scrolling dashboard of recap cards
- **Story** - a full-screen, swipeable recap, one chapter per card, with **Share** to save or send any card as an image

See [Pulse](#pulse-your-listening-wrapped) below for everything it shows.

### Android Auto
- Browse Albums, Artists, Songs, Genres, Playlists, and Downloads from your car's display
- Downloads-first browsing option for offline-heavy car use
- Explicit Play and Play Shuffled actions for playlists and downloaded collections
- Queue, position, shuffle, and repeat state restored on reconnect through the long-lived playback service
- Resume persistence is hardened for disconnect/reconnect events, including long podcast episodes and downloaded podcast playlists
- Saved playback queues refresh remote stream URLs from the active connection on restore, reducing stale source-not-found failures after returning to older queues
- Artwork metadata is supplied to Android Auto, including compact embedded artwork across active playback, restored queues, and media-browser items where possible

### Android TV
- Dedicated TV interface with large focusable controls and D-pad navigation
- Home with Quick Actions for Library, Search, Pulse, Now Playing, Smart Mix Builder, and Settings
- Library browsing for Albums, Artists, Songs, Genres, Playlists, Favorites, AI Tags, My Tags, Podcasts, and Folders where supported, without making phone-style Downloads a primary TV path
- Album, Artist, and Playlist detail screens built for remote navigation, with add-to-queue actions, playlist Play Shuffled, artist Add Mix To Queue, Favourite/Unfavourite actions, current-track context, and skipped-track indicators where supported
- Dedicated Playing screen with a header layout plus footer mini-player dock, transport controls, current-track favourite, server-gated skip/unskip, shuffle/repeat, D-pad queue Up/Down/Remove, Sleep Timer, Dark Screen mode, audio-profile quick switch, A/B Bypass, and skipped-track indicators where supported
- TV-friendly Pulse Overview and Story modes, including a living-room recap intro, remote Previous / Next story navigation, source/device attribution callouts, and denser story chapters that now carry more of the recap detail instead of leaving most of it in Overview
- TV-aware Search and Settings screens, including remote-oriented search copy and a TV-focused Settings hub that hides phone-only Offline & Downloads management
- Local phone-to-TV setup transfer: TV shows a short-lived QR code plus pairing URL/code, phone/tablet sends a selected saved Cirque profile over the local network, and the TV saves/tests it without transferring the raw password. The full beginner walkthrough is in Help > Android TV Setup Transfer.
- Cirque Connect on TV: the **Resume from** and **Playing on** bars on Home, and **Devices** (Continue On and remote control) on the Playing screen
- Paged Help viewer navigable entirely with the remote

## Pulse: your listening, wrapped

Pulse is a Navidrome plugin that records your listening and turns it into recaps. **Cirque is where you read them.** Everything is computed on your own server from your real scrobbles - no accounts, no cloud, nothing shared with anyone.

### What you will see

**Story mode** - 13 chapters you swipe through (14 when the period includes podcasts), each shareable as an image:

| Chapter | What it tells you |
|---|---|
| **Summary** | Your headline numbers and a narrative of the period |
| **Listening Time** | Total minutes and your daily average |
| **Listening Rhythm** | Your peak day and favourite time of day, with the dayparts you play in |
| **Where You Listened** | Phone, tablet, Android Auto, Android TV, Windows desktop - and how each play started |
| **Sessions** | How many sit-downs you had, how long they ran and your longest one |
| **Streak** | Your longest run of consecutive listening days |
| **Variety** | A 0-100 score for how broad or narrow your taste was |
| **Genres** | Your top genres, with AI Tag and My Tag context where available |
| **Top Artist, Top Tracks, Top Albums** | Your most-played, with play counts and artwork |
| **Podcast Listening** | Your top channel and your most recently listened episodes - *only shown when you actually listened to podcasts* |
| **Listening Style & Persona** | A headline such as *"Deep Purple Explorer"* with a five-trait radar - Exploration, Loyalty, Diversity, Intensity and Consistency |
| **Repeat Favorite** | The one track you couldn't stop playing, with a seven-day frequency chart |

**Overview mode** adds deeper cards when the plugin provides the data: Podcast Listening (episodes, minutes, top channels, **the individual episodes by title, channel and date**, which player you used and what time of day), Podcast By Time, AI Listening Themes, Your Tag Patterns, Time-Based Patterns (mood and tag by time of day), Source By Content, and Compared With Previous Period.

### Made for everyone on your server

With Pulse plugin **v1.4.0 or later**, every user with listening history gets their **own private recap**. Cirque finds it by name in *your* playlist list, so you always see your own listening and never anyone else's. Nothing to configure in Cirque.

### Your clock, not UTC

Set the plugin's **Time Zone** (for example `Australia/Sydney`) and your peak day, favourite time of day and week/month/year boundaries follow your local time, including daylight saving. If it is left blank the plugin counts in UTC, and daytime listening in distant time zones can show up as a "Night" peak.

### Offline listening still counts

Cirque reports a play to your server once you have listened past the halfway point of a track. If you are offline - on a flight, in a tunnel, or playing downloads - the play is **queued on your phone and submitted when you are back online**, with its real play time. Each report also tells Pulse:

- **Which device** played it (`nd_source`: phone, tablet, Android Auto, Android TV)
- **Where it started** (`origin`: album, artist, playlist, search, smart mix, queue or radio)
- **Whether it was streamed or downloaded** (`playbackMode`)

Standard Navidrome ignores these extra parameters. Podcast episodes you play offline are queued and submitted the same way, but they are only counted if your server accepts podcast episodes on `scrobble.view` ([navidrome-experimental PR #39](https://github.com/RFLundgren/navidrome_experimental/pull/39)).

### Setting it up

1. Install the [Pulse plugin](https://github.com/RFLundgren/pulse) on your Navidrome server and set its **Time Zone**.
2. In Cirque open **Settings -> Pulse**, choose Weekly, Monthly and/or Yearly recaps, and tap **Refresh Status**.
3. When *Pulse plugin detected* appears, tap **Open Latest Pulse**. A recap card also appears on Home when a new one is ready.
4. Pulse starts collecting from the moment it is installed - it cannot import older history - so play some music and give the plugin's five-minute scheduler a moment.

> **Good to know:** plays recorded before a client started sending device, origin and mode details stay "unknown" permanently. Cirque lists "unknown" last and never lets it headline a card while any real value exists. On Android TV, Pulse Overview and Story are remote-friendly and sharing is hidden.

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

## Server Feature Visibility

Cirque works with standard Navidrome for core music playback. Some Cirque screens only appear when the connected server exposes the matching navidrome-experimental endpoint or Pulse plugin data. If a feature is not supported by the server, Cirque hides it instead of showing a broken page.

| Cirque feature | Standard Navidrome | navidrome-experimental / plugin requirement |
|---|---:|---|
| Albums, Artists, Songs, Playlists, Favorites, Search, playback, queue, scrobbling, artwork | Yes | Not required |
| Radios tab (internet radio stations) | Yes, when stations are saved under Radios | Not required |
| Cirque Connect: Resume from another device | Yes | Not required (standard play queue) |
| Cirque Connect: Continue On | No | navidrome-experimental `develop` (the server advertises the `cirqueConnect` OpenSubsonic extension) |
| Cirque Connect: remote control | No | navidrome-experimental `develop` from December 2026 (`cirqueConnect` version 2) |
| Sonic Radio, More Like This and Journey | No | A sound analysis plugin such as [AudioMuse-AI](https://github.com/NeptuneHub/AudioMuse-AI-NV-plugin) v8+ enabled on Navidrome 0.62+ or navidrome-experimental (the server advertises the `sonicSimilarity` OpenSubsonic extension) |
| New from your artists (Home), Latest and Missing albums (artist pages) | Needs the plugin | The [New Releases plugin](https://github.com/RFLundgren/navidrome-new-releases) v0.1.0+ (v0.2.0+ for lineup changes), on a Navidrome with plugin task queues and actions such as navidrome-experimental `develop` |
| Live Gigs | Needs the plugin | The [Live Gigs plugin](https://github.com/RFLundgren/navidrome-live-gigs) v0.2.0+ with your own JamBase API key, on a Navidrome with plugin task queues and actions such as navidrome-experimental `develop` |
| Chromecast casting | Yes | Not required (the speaker must be able to reach the server address) |
| Offline album/playlist downloads to the phone | Yes | Not required |
| Android Auto core browsing/playback and downloaded playlist playback | Yes | Not required |
| Themes, custom accent colours, display settings, audio profiles, EQ/DSP | Yes | Not required |
| Podcasts | No | navidrome-experimental `stable` or `develop` podcast support |
| Physical Folders | No | navidrome-experimental `stable` or `develop` folder browsing support |
| Skip / auto-pass disliked songs and dimmed skipped-track indicators | No | navidrome-experimental `develop` skip support |
| Playlist groups (grouped Playlists list, Move to group, group box when saving) | No | navidrome-experimental `develop` playlist groups (the server advertises the `playlistGroups` OpenSubsonic extension). Plugins such as AI Mood Playlists v0.4.0+ and AI Daily Mixes v0.4.0+ file their playlists in groups |
| Find a song by its lyrics (Search) | No | navidrome-experimental `develop` from December 2026 (the server advertises the `lyricsSearch` OpenSubsonic extension) |
| Word-by-word lyrics | Yes, with word times from LRCLIB | Not required. Word times from your own lyrics files need navidrome-experimental `develop` from December 2026 |
| Music files on this phone, and using Cirque without a server | Yes | Not required |
| Smart playlist editor (New Smart Playlist, Edit Rules, Make A Smart Playlist) | No | navidrome-experimental `develop` from December 2026 (the server advertises the `smartPlaylists` OpenSubsonic extension) |
| AI Genre / AI Mood dashboards | No | navidrome-experimental `develop` tag dashboards plus compatible tagging data |
| My Tags dashboard | No | navidrome-experimental `develop` user-defined song tags |
| Song and album counts on AI Tags and My Tags cards | No | navidrome-experimental `develop` from December 2026 (`withCounts` on `getAllUserTags` / `getAllMyTags`); older builds show the plain label |
| Pulse basic recaps, persona, listening rhythm and story chapters | No | Navidrome plugin support plus the Pulse plugin (v1.1.3+ for the real persona headline) |
| Pulse recap for each user on the server | No | Pulse plugin v1.4.0+, with the extra users allowed in the plugin's settings |
| Pulse podcast cards, Podcast story chapter and per-episode list | No | A server with podcast support plus Pulse plugin v1.1.4+ for the episode list |
| Pulse AI tag, My Tag, comparison, source/device, origin, streamed/downloaded, and source/origin cards | No | Compatible Pulse plugin snapshots; newer attribution cards require navidrome-experimental `develop` |
| Downloaded (offline) podcast plays counting toward Pulse | No | A navidrome-experimental build that accepts podcast episodes on `scrobble.view` ([PR #39](https://github.com/RFLundgren/navidrome_experimental/pull/39)) |

The `stable` navidrome-experimental tag is the safer checkpoint. The `develop` tag is where newer features appear first, so a Cirque screen may exist in the app but remain hidden until the server and plugin versions expose the required data.

Server and plugin repositories:

- Navidrome experimental fork: [RFLundgren/navidrome_experimental](https://github.com/RFLundgren/navidrome_experimental)
- AI auto tagging plugin: [RFLundgren/AI-auto-tagging-plugin](https://github.com/RFLundgren/AI-auto-tagging-plugin)
- AI mood playlists plugin: [RFLundgren/AI-Mood-Playlists-Plugin](https://github.com/RFLundgren/AI-Mood-Playlists-Plugin)
- Pulse plugin and insight system: [RFLundgren/pulse](https://github.com/RFLundgren/pulse)
- New Releases plugin: [RFLundgren/navidrome-new-releases](https://github.com/RFLundgren/navidrome-new-releases)
- AI daily mixes plugin: [RFLundgren/AI_Daily_Mixes_Plugin](https://github.com/RFLundgren/AI_Daily_Mixes_Plugin)

Download the Live Gigs plugin from its [releases page](https://github.com/RFLundgren/navidrome-live-gigs/releases). Until it is installed on your server, Cirque keeps Live Gigs hidden.

## Connection Types

| Type | When to use |
|---|---|
| **Local** | Phone and Navidrome on the same home Wi-Fi |
| **Tailscale / VPN** | Connecting through Tailscale, WireGuard, or another VPN |
| **Domain / HTTPS** | Public domain or HTTPS reverse proxy |
| **Custom** | Exact address, port, and protocol - no auto-detection |

Each type can have its own saved profile. Cirque can automatically switch between Local and Tailscale/VPN profiles based on the current network.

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

## Privacy

Cirque does not include advertising, analytics, or tracking SDKs of any kind.

- Connects to the Navidrome server you configure
- Stores your server address, login token (not your password), preferences, queue state, and downloaded files on-device
- Optional online lookups: song title, artist, album and length go to LRCLIB when your server has no lyrics or none with word times (can be turned off), and AutoEQ import downloads from GitHub when you use it
- Internet radio stations play straight from each station's own server, which sees your IP address (only when you play one)
- Chromecast: when you cast, the speaker you pick is given the song's stream address on your server (with your login token) plus the song details, so it can fetch the music itself. Speakers are found through Google Play services; nothing is sent until you pick one
- Your listening history and personal details are never sent to any third party
- Donation links open Stripe-hosted checkout pages in the browser

See [PRIVACY.md](PRIVACY.md) for the full privacy note and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for open-source credits.

## Feedback

When reporting problems, include:

- Cirque version
- Android device model
- Android version
- Server version
- Connection type
- Whether you are using standard Navidrome or the experimental fork
- Whether the problem occurs on phone, tablet, Android Auto, or Android TV
