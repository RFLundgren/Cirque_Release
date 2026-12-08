# Cirque Privacy Note

Cirque is a self-hosted music client for Navidrome/Subsonic servers.

## Data Cirque Stores On The Device

Cirque stores the information needed to connect to your server:

- Server URL and port
- Connection profile name
- Username
- Navidrome/Subsonic token and salt
- Playback and display preferences
- Recent searches
- Offline download metadata
- Playback queue state
- Downloaded audio files that you choose to save for offline playback
- Lyrics found for songs you have played

Cirque does not store your server password directly after a successful save. It stores the token and salt needed for Navidrome/Subsonic authentication.

## Data Sent To Your Server

Cirque sends requests to the Navidrome/Subsonic server that you configure. Those requests include normal music-client actions such as browsing, searching, streaming, downloading, starring, playlist editing, and scrobbling play progress.

## Optional Online Lookups

- Lyrics: when your server has no lyrics for a song, Cirque asks LRCLIB (lrclib.net), sending only the song's title, artist, album and length. Results are kept on the device. Turn this off with `Online lyrics lookup` in `Settings` > `Display`.
- AutoEQ import downloads headphone correction profiles from the AutoEQ project on GitHub, only when you use it.

Your listening history and personal details are not sent to these services.

## Donations

Donation links open Stripe-hosted checkout pages in your browser. Stripe processes that transaction. Cirque does not receive payment card details.

## Third Parties

Cirque does not include analytics, advertising, or tracking SDKs.

Cirque uses open-source Android libraries listed in `THIRD_PARTY_NOTICES.md`.

## Offline Downloads

Downloaded music is stored in Cirque's app-private storage area. Removing the app may remove those files. Use the in-app Downloads controls to remove downloaded albums and playlists when you no longer need them.

## Current Build Status

Cirque supports Android phones, tablets, Android Auto and Android TV. Tablet layouts and Android TV polish are still in progress.
