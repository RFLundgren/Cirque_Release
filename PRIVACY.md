# Cirque Privacy Policy

Last updated: 19 December 2026

Cirque is a music player for Navidrome and other Subsonic-compatible servers that you run yourself. Cirque has no accounts of its own, no ads, no analytics and no tracking. The developer does not receive any of your data.

This policy covers both the Google Play build and the GitHub build of Cirque.

## Data Cirque Stores On The Device

Cirque stores the information it needs to connect to your server and to work offline:

- Server URL and port
- Connection profile name
- Username
- Navidrome/Subsonic token and salt
- Playback and display preferences, and audio profiles
- Recent searches
- Offline download metadata
- Playback queue state
- Downloaded audio files that you choose to save for offline playback
- Lyrics found for songs you have played

Cirque does not store your server password after a successful save. It stores the token and salt used for Navidrome/Subsonic authentication.

## Data Sent To Your Server

Cirque sends requests to the server that you configure. Those requests include normal music-client actions such as browsing, searching, streaming, downloading, starring, playlist editing, and scrobbling play progress. That server is run by you or by someone you choose, and its own privacy terms apply.

Cirque Connect saves your play queue (songs, current song and position) to your server while you play, together with the name you give this device in `Settings` > `Cirque Connect`, so your other devices can resume it. On a server with Continue On, Cirque also keeps a connection open to your server while it is on screen, sending a random device ID and that name so your other devices can list it. With remote control, Cirque also tells your server what it is playing (song, artist, album, position and media volume) so your other devices can show and control it, and keeps the connection open while music plays in the background and for 10 minutes after; the server keeps this in memory only and only your own devices see it. Both can be turned off in `Settings` > `Cirque Connect`, and nothing goes anywhere but your server.

New Releases cards are read from your server. The New Releases plugin on your server contacts MusicBrainz; Cirque itself only opens a MusicBrainz page in your browser when you tap a missing album.

Live Gigs are read from your server too. The Live Gigs plugin on your server contacts JamBase; Cirque itself only opens a ticket or JamBase page in your browser when you tap a link.

Artist Radio and Song Radio only ask your server for similar songs. Your server may look up similar artists online (for example on Last.fm) using its own settings; Cirque itself contacts no other service for radio.

## Internet Radio Stations

When you play an internet radio station from the Radios tab, Cirque connects straight to that station's own server (the stream address saved on your Navidrome server), not through Navidrome. Like any web radio player, the station's server sees your IP address, and its own privacy terms apply. If the address is a playlist link (.pls, .m3u or .asx), Cirque reads it from the same server to find the stream. Nothing is contacted until you play a station. Stations are not scrobbled.

## Chromecast

When you tap the cast button, Cirque uses Google Play services (the Google Cast SDK) to find Chromecast, Google and Nest speakers, Android TVs and speaker groups on your Wi-Fi. When you pick one, Cirque gives it the song's stream address on your own server, which includes your login token, together with the song's title, artist, album and cover art address, so the speaker can fetch and show them itself. The speaker and Google Play services handle that under Google's own privacy terms. Nothing is sent to a speaker until you pick one. Turn casting off in `Settings` > `Playback` > `Chromecast`.

## Optional Online Lookups

- Lyrics: when your server has no lyrics for a song, or none with a time for each word, Cirque asks LRCLIB (lrclib.net), sending only the song's title, artist, album and length. Results are kept on the device. Turn this off with `Online lyrics lookup` in `Settings` > `Display`. LRCLIB's own privacy terms apply to that request.
- AutoEQ import downloads public headphone correction profiles from the AutoEQ project on GitHub, only when you use it.

Your listening history and personal details are not sent to these services.

## Microphone

Room measurement in Audio Profiles uses the microphone, only after you start a measurement and grant permission. The recording is analysed on the device and is never sent anywhere.

## Music Files On Your Phone

Library > On This Phone reads the music files stored on your phone (permission: Music and audio), only after you allow it. The list, the tags and the files stay on the device. Nothing about them is sent to your server or anywhere else.

## Diagnostics

Diagnostics logs and support bundles stay on the device. They leave it only if you choose to share them yourself, for example through the Android share sheet.

## Donations (GitHub build only)

In the GitHub build, donation links open Stripe-hosted checkout pages in your browser. Stripe processes that transaction, and Cirque does not receive payment card details. The Google Play build has no donation links.

## Third Parties

Cirque does not include analytics, advertising, crash reporting or tracking SDKs. It uses open-source Android libraries listed in `THIRD_PARTY_NOTICES.md`, and the Google Cast SDK from Google Play services for Chromecast, which is used only when you cast.

## Deleting Your Data

Everything Cirque stores is on your device. To delete it, remove a saved connection in `Settings`, delete downloads in the Downloads controls, clear Cirque's storage in Android's app settings, or uninstall Cirque. Data on your own server is managed on that server.

## Children

Cirque is not directed at children.

## Changes

If this policy changes, the new version is published at the same address with a new date.

## Contact

Questions about this policy: SUPPORT_EMAIL_HERE
