# Cirque Help

Cirque is an Android music client for Navidrome and compatible Subsonic API servers. This guide is written as a practical user manual: find the thing you want to do, follow the steps, then use the checks at the end of the section if something does not work.

Cirque now supports phone, tablet, Android Auto, and Android TV from one shared playback core. Some sections of this guide are still naturally phone-first because touch workflows remain denser, but Android Auto and Android TV are both active supported experiences rather than side experiments.

## Index

1. [Confirm You Are On The Right Build](#confirm-you-are-on-the-right-build)
2. [Before You Connect](#before-you-connect)
3. [First Run Setup](#first-run-setup)
4. [Connection Types](#connection-types)
5. [Settings And Saved Connections](#settings-and-saved-connections)
6. [Offline Mode](#offline-mode)
7. [Home](#home)
8. [Library Albums](#library-albums)
9. [Library Artists](#library-artists)
10. [Library Songs](#library-songs)
11. [Library Playlists](#library-playlists)
12. [Library Favorites](#library-favorites)
13. [Library Downloads](#library-downloads)
14. [Use Cirque Without A Server](#use-cirque-without-a-server)
15. [Music Files On This Phone](#music-files-on-this-phone)
16. [Skip / Dislike Songs](#skip--dislike-songs)
17. [Library AI Tags And My Tags](#library-ai-tags-and-my-tags)
18. [Library Podcasts](#library-podcasts)
19. [Library Folders](#library-folders)
20. [Search](#search)
21. [Album Detail And Starting Playback](#album-detail-and-starting-playback)
22. [Mini-Player](#mini-player)
23. [Playing Screen](#playing-screen)
24. [Queue, Shuffle, And Repeat](#queue-shuffle-and-repeat)
25. [Resume On Another Device](#resume-on-another-device)
26. [Continue On Another Device](#continue-on-another-device)
27. [Control Another Device](#control-another-device)
28. [Casting To Chromecast](#casting-to-chromecast)
29. [Radio](#radio)
30. [Sonic Radio And Journey](#sonic-radio-and-journey)
31. [Internet Radio Stations](#internet-radio-stations)
32. [Download Network And Storage Settings](#download-network-and-storage-settings)
33. [Streaming Quality](#streaming-quality)
34. [Bit-Perfect USB Playback](#bit-perfect-usb-playback)
35. [Loudness Levelling](#loudness-levelling)
36. [Audio Quality Badges](#audio-quality-badges)
37. [Background Playback And System Controls](#background-playback-and-system-controls)
38. [Bluetooth Audio](#bluetooth-audio)
39. [Pulse](#pulse)
40. [Donationware](#donationware)
41. [Troubleshooting](#troubleshooting)
42. [Privacy And Online Lookups](#privacy-and-online-lookups)
43. [Glossary](#glossary)
44. [What Is Still Planned](#what-is-still-planned)
45. [Project Tracking](#project-tracking)

## Confirm You Are On The Right Build

Use this section after installing a new APK, especially if a feature appears to be missing.

### How to check

1. Open Cirque.
2. Open `Settings`.
3. Find `About`.
4. Confirm the app name is `Cirque`.
5. Confirm the package is `com.cirque.music`.
6. Confirm the version shown in About matches the newest APK you installed.

### Current release APK (when built from source)

```text
app/build/outputs/apk/github/release/cirque-release.apk
```

### Note

- The old prototype used a different package. If Android still shows the old app, uninstall `com.navidromestreamer`.
- The current build is primarily phone-focused, with Android Auto and Android TV support also available for playback-focused testing.

## Before You Connect

Cirque needs a reachable Navidrome or Subsonic-compatible server before it can show your music.

### You need

- An Android phone.
- A running Navidrome server or compatible Subsonic API server.
- The server address, such as an IP address, hostname, MagicDNS name, or domain.
- The server port. Standard Navidrome is usually `4533`.
- The protocol: `HTTP` or `HTTPS`.
- Your Navidrome username.
- Your Navidrome password.
- Network access from the phone to the server.

### Common examples

Local Navidrome server:

```text
Address: 192.168.1.50
Port: 4533
Protocol: HTTP
```

Tailscale server:

```text
Address: 100.100.100.50
Port: 4533
Protocol: HTTP
```

HTTPS reverse proxy:

```text
Address: music.example.com
Port: 443
Protocol: HTTPS
```

You can paste a full URL into the Address field. Cirque will split it into address, port, and HTTP/HTTPS.

Examples:

```text
http://192.168.1.50:4533
https://music.example.com
https://music.example.com:8443
```

## First Run Setup

On a phone, tap `Connect A Server` on the first screen, or open `Settings` > `Connection`. On Android TV, First Run Setup appears automatically when no server is saved. No server? See [Use Cirque Without A Server](#use-cirque-without-a-server).

### How to use it

1. Open Cirque.
2. Read the phone-focused build notice.
3. Choose the connection type before entering the address.
4. Use `Local` if the phone and server are on the same Wi-Fi.
5. Use `Tailscale/VPN` if the phone reaches the server through Tailscale, MagicDNS, WireGuard, or another VPN.
6. Use `Domain/HTTPS` if you use a reverse proxy or public domain.
7. Use `Custom` if you know the exact address, port, and protocol.
8. Enter the server Address.
9. Check Port. The default is `4533`.
10. Select `HTTP` or `HTTPS`. The active chip is highlighted.
11. Enter your username.
12. Enter your password.
13. Choose `Original` or `Transcode MP3` streaming.
14. Tap `Test Connection`.
15. Read the success or error dialog.
16. Tap `Test and Save` when the connection works.

### Auto-detect during setup

Use `Auto-detect Server` only when all of these are true:

- Connection type is `Local`.
- Your phone is on the same Wi-Fi as the server.
- Navidrome is reachable on the port shown in the Port field.
- The selected `HTTP` or `HTTPS` option matches the local server.

Auto-detect scans the current local subnet using the selected port and protocol. It does not search Tailscale, VPN, public domains, reverse proxy names, or custom internet routes.

### If setup fails

- Confirm the server opens in the phone browser.
- Confirm Tailscale or the VPN is connected before testing a VPN address.
- Confirm the port is correct.
- Confirm the HTTP/HTTPS selection matches the address you use in a browser.
- Re-enter the password carefully and test again.

## Connection Types

Connection type controls how Cirque tests and saves your server details.

### Local

Use `Local` for a server on the same Wi-Fi network.

Steps:

1. Select `Local`.
2. Tap `Auto-detect Server`, or type the local IP address manually.
3. Leave Port as `4533` unless your Navidrome server uses a different port.
4. Select `HTTP` for a normal local Navidrome server, or `HTTPS` if your local server is configured for TLS.
5. Enter username and password.
6. Tap `Test Connection`.
7. Save when successful.

### Tailscale/VPN

Use `Tailscale/VPN` when the phone reaches Navidrome through a private network.

Steps:

1. Connect Tailscale or your VPN on the phone.
2. Select `Tailscale/VPN`.
3. Enter the Tailscale IP, MagicDNS name, VPN hostname, or VPN IP.
4. Leave Port as `4533` unless your server uses another port.
5. Select `HTTP` unless you configured TLS for that private address.
6. Enter username and password.
7. Tap `Test Connection`.
8. Save when successful.

Examples:

```text
music-server
music-server.tailnet-name.ts.net
100.100.100.50
```

### Domain/HTTPS

Use `Domain/HTTPS` for a public domain or reverse proxy.

Steps:

1. Select `Domain/HTTPS`.
2. Enter the domain, for example `music.example.com`.
3. Select `HTTPS`.
4. Use Port `443` for normal HTTPS, or the custom port your proxy uses.
5. Enter username and password.
6. Tap `Test Connection`.
7. Save when successful.

### Custom

Use `Custom` when you want Cirque to test exactly what you enter.

Steps:

1. Select `Custom`.
2. Enter the exact address.
3. Enter the exact port.
4. Select the exact protocol.
5. Enter username and password.
6. Tap `Test Connection`.
7. Save when successful.

### Saved profiles

Cirque now supports desktop-style named saved profiles. Each saved profile stores its own connection type, address, port, HTTP/HTTPS choice, username, and secure login token.

How to use profiles:

1. Open `Settings`.
2. Tap `Connection`.
3. Under `Saved Profiles`, tap an existing profile to make it active, or tap `New Profile` to create another one.
4. Enter a profile name such as `Production`, `Test`, `Travel VPN`, or `Local Backup`.
5. Choose the connection type that fits that profile: `Local`, `Tailscale/VPN`, `Domain/HTTPS`, or `Custom`.
6. Enter the server details.
7. Tap `Test and Save`.
8. Return later and tap any saved profile to switch to it.

For Domain/HTTPS, paste the browser URL into Address when you are unsure. Cirque uses that manual hint to fill the domain, port, and HTTPS choice.

## Settings And Saved Connections

Settings opens as a menu of focused pages instead of one long form. Use it to update connection details, change streaming mode, turn Offline Mode on or off, control downloads, change display chips, review planned features, read About, and access donation links.

Connection also includes automatic profile selection. You can choose which saved profile Cirque should use for home network, away network / Tailscale, and mobile fallback.

### Settings pages

- `Connection`: server profiles, address, port, username, password, test, save, and clear.
- `Playback`: streaming mode and the `Bit-perfect USB` (Prefer direct USB DAC) switch.
- `Offline & Downloads`: Offline Mode, download network protection, storage limit, and download location.
- `Display`: Home shortcut chips, Downloads filter chips, AI Tags category visibility, theme, accent, and control-strip position.
- `Future Features`: disabled placeholders for features that may be built later.
- `Audio Profiles`: EQ and effect presets. Greyed out while `Bit-perfect USB` is on, because
  processing would change the audio.
- `About & Support`: version, package, current device support, licenses, and donationware links.
- `Sonic Radio & Journey`: turns Sonic Radio and Journey on or off and sets the Sonic Radio length. Shown only when your server offers sound similarity.
- `Diagnostics`: troubleshooting logs, support bundles, and the USB DAC checks, probes and test
  tone.

### Update the saved connection

1. Open `Settings`.
2. Tap `Connection`.
3. Select the saved profile you want to edit.
4. Change the profile name, connection type, Address, Port, HTTP/HTTPS, Username, or Password as needed.
5. Enter the password if you changed any connection detail and Cirque cannot reuse the saved credentials.
6. Tap `Test Connection`.
7. Tap `Update and Save` when the test works.

### Clear the current profile

1. Open `Settings`.
2. Tap `Connection`.
3. Select the saved profile you want to remove.
4. Tap `Clear Current Profile`.
5. Cirque removes that saved profile.
6. If another profile exists, Cirque makes another saved profile active. If no profiles remain, the app returns to setup.

### Password behavior

Cirque does not store the raw password. When you save, Cirque stores token/salt credentials for the Subsonic API.

This means:

- The password field is blank after saving.
- A blank password field after saving is expected.
- You do not need to re-enter the password every time you open Cirque.
- You do need to re-enter the password when changing or recreating the connection.

### Offline Mode

1. Open `Settings`.
2. Tap `Offline & Downloads`.
3. Find `Offline Mode`.
4. Tap `Offline Downloads` to use downloaded albums and playlists only.
5. Tap `Online Library` to return to normal server browsing and streaming.

When Offline Mode is on, Home does not try to load server shelves and Library opens directly to downloaded music. This is useful when travelling, using airplane mode, or when your server is temporarily unreachable.

### Display options

1. Open `Settings`.
2. Tap `Display`.
3. Under `Home chips`, select the shortcut chips you want to see on Home.
4. Under `Downloads chips`, select the filters you want to see in `Library` > `Downloads`.
5. Under `AI Tag categories`, choose whether `Genre`, `Language`, and `Mood` appear inside the AI Tags submenu.
6. Leave only the chips you use. For example, keep only `Playlists` under Downloads if you only want downloaded playlists visible there.

At least one chip stays enabled in each group so Home, Downloads, and AI Tags remain usable.

### Download protection

1. Open `Settings`.
2. Tap `Offline & Downloads`.
3. Find `Downloads`.
4. Choose `Wi-Fi only` if you do not want album or playlist downloads to use phone data.
5. Choose `Wi-Fi + phone data` only if you are comfortable using mobile data for downloads.
6. Review the recommended storage limit.
7. Change `Download storage limit in MB` if you want Cirque to allow more or less download storage.
8. Tap `Use recommended` if you want Cirque to return to its calculated default.

Cirque calculates the default from storage currently available to the app. The default is deliberately conservative so downloads do not unexpectedly fill the phone.

## Home

Home is the quick browsing screen. It loads shelves that are useful for starting playback quickly.

### How to use it

1. Open `Home`.
2. Wait for the loading indicator to finish.
3. Confirm the status reads `Connected: <profile>`, for example `Connected: Tailscale/VPN`.
4. Swipe down from the top of Home whenever you want to reload the Home shelves without leaving Home.
5. Browse `Recently Added`.
6. Browse `Random Albums`.
7. Browse `A-Z Albums`.
8. Tap an album tile to open Album Detail.
9. Use the `Library` chip for structured browsing.
10. Use the `Offline Downloads` chip to go straight to albums and playlists available for offline playback.
11. Use the `Search` chip to find a specific artist, album, or track.

### Note

- Artwork appears when Navidrome provides cover art.
- If artwork is missing, Cirque shows a letter placeholder.
- Home does not show the raw server URL during normal connected state.
- The Home shortcut chips wrap onto extra lines when the phone screen is too narrow.
- When Offline Mode is on, Home shows an offline message instead of contacting the server.
- `Recently Played` folds songs played in a row from one album into one album tile. Tap it to open the album. `View History` still lists every song, and the history keeps the last 100 plays.

### New Releases

With the New Releases plugin on your server, Cirque shows what your artists have released and what you're missing. The plugin checks MusicBrainz once a week.

1. On Home, `New from your artists` lists albums released in the last few weeks and announced ones, marked `Upcoming` or `In library`. Tap one to open the artist.
2. On an artist page, `Latest` shows the artist's announced and new releases, and who joined or left the band in the last two years (plugin 0.2.0 or later). `Until` means the last date they were in the band; MusicBrainz doesn't say why.
3. `Missing albums` lists the albums and EPs you don't have. Tap one to see it on MusicBrainz.
4. `Settings` > `New Releases` switches the Home card, Latest and Missing albums on or off, and lists artists the plugin skipped: ones with no MusicBrainz artist ID in their tags, and ones whose ID MusicBrainz doesn't know. Tag them with MusicBrainz Picard and rescan to include them.

Nothing appears on servers without the plugin, and the `New Releases` settings page stays hidden.

### Live Gigs

With the Live Gigs plugin on your server, Cirque shows upcoming gigs by the artists in your library. The plugin asks JamBase once a day.

1. On Home, tap `Live Gigs` in Quick Actions. Choose near home, `Everywhere (all tours)`, `Europe` or one country, and search by artist, venue or city.
2. Tap `Tickets` or `Details` to open the page in your browser. Tap an artist to open their page.
3. Home shows the next gigs near you, or in your country when there are none nearby. Artist pages show each artist's next gigs, with `See All` for the rest.
4. `Settings` > `Live Gigs` switches the page, the Home card and the artist pages on or off, sets how far ahead to show (the next 1 to 6 months, or everything the server has), and lists artists the plugin skipped.

Whoever runs the server enters a JamBase key and a home city on the plugin's page in Navidrome. Nothing appears on servers without the plugin. Live Gigs is on phones and tablets, not on Android TV. Concert data by JamBase.

## Library Albums

Library Albums gives you a larger album browsing view than Home.

### How to use it

1. Open `Library`.
2. Tap `Albums`.
3. Swipe down from the top of Library whenever you want to reload the current Library section.
4. Choose a sort: `A-Z`, `Recently Added`, or `Random`.
5. Choose `List` or `Grid`.
6. Tap an album.
7. On Album Detail, tap `Play Album` or choose a track.

### Sort choices

- `A-Z` sorts by album name.
- `Recently Added` shows newer albums first.
- `Random` asks Navidrome for a random selection.

### Layout choices

- `List` shows compact rows.
- `Grid` shows larger album tiles.
- Albums remembers its own List/Grid setting after restarting the app.
- Library chips wrap onto extra lines when needed, and the selected chip is highlighted instead of adding `Active` text.

## Library Artists

Library Artists lets you browse artists and open Artist Detail.

### How to use it

1. Open `Library`.
2. Tap `Artists`.
3. Choose `List` or `Grid`.
4. Tap an artist.
5. Review albums by that artist.
6. Tap an album to open Album Detail.

### Note

- Artists remembers its own List/Grid setting separately from Albums.
- Artist Detail currently focuses on albums.
- Artist top tracks are not built yet.

## Library Songs

Library Songs loads playable tracks from Navidrome so you can start listening without first choosing an album.

### How to use it

1. Open `Library`.
2. Tap `Songs`.
3. Choose `List` or `Grid`.
4. Tap a song to start playback from the Songs queue.
5. Use the mini-player for quick control.
6. Open `Playing` for seek, shuffle, repeat, and queue controls.

### Note

- Songs uses a live server-provided song list.
- Song title, artist, album, artwork, and duration appear when Navidrome provides them.
- Songs remembers its own List/Grid setting separately from Albums, Artists, Playlists, and Favorites.
- Next and previous follow the Songs queue after playback starts from this section.
- Use the vertical three-dot song menu to add a song to a new or existing playlist.

### If songs do not appear

1. Confirm Navidrome has tracks.
2. Open `Settings`.
3. Tap `Test Connection`.
4. Retry Songs.
5. If a row has limited metadata, check what Navidrome shows for that track.

## Library Playlists

Library Playlists loads your Navidrome playlists and opens a playlist detail screen with playable tracks.

### How to use it

1. Open `Library`.
2. Tap `Playlists`.
3. Choose `List` or `Grid`.
4. Tap a playlist.
5. Tap `Play Playlist` to start from the first track, or tap a specific track.
6. Open `Playing` to view and edit the queue created from that playlist.

### Playlist Detail

- Playlist Detail shows the playlist track list.
- The current playlist track is highlighted while it is playing.
- The mini-player remains visible at the bottom of Playlist Detail.
- Track durations appear when Navidrome provides them.
- Playlists remembers its own List/Grid setting.
- Use the vertical three-dot menu on a playlist track to add it to another playlist or remove it from the current playlist.

### Playlist groups

On a Navidrome Experimental server that has playlist groups, Library > Playlists shows your playlists in collapsible groups, then `Not in a group`, then `Shared with me` for other people's playlists.

1. Tap a group name to open or close it. Your choice is remembered. Turn the `Grouped` chip off for one plain list. The search box also matches group names.
2. To file a playlist, tap its three-dot menu (in Library or inside the playlist), choose `Move to group...`, type or pick a group and tap `Move`. `No group` takes it out of its group.
3. Saving the queue, an artist, genre or favourites mix, a Smart Mix, or creating a playlist from Add to playlist has a `Group` box. A saved queue starts in `Queues`, an artist mix in `Radio` and a genre mix in `Genres`; change them under `Settings` > `Playlist Groups`.

Groups belong to the playlist's owner. Playlists shared with you stay in `Shared with me` and ignore their group. A group name can be up to 100 characters and cannot contain `/`. Plugins that build playlists (AI Mood Playlists and AI Daily Mixes, 0.4.0 or later) file new playlists in a group but never move one you have re-filed. Nothing changes on a server without playlist groups.

### Smart playlists

A smart playlist fills itself from rules and stays up to date as your library, ratings and plays change. The editor appears on phones and tablets, on Navidrome Experimental servers that support it.

1. In Library > Playlists tap `New Smart Playlist`. To change an existing one, open it and tap `Edit Rules`, or choose `Edit rules...` from its three-dot menu.
2. Give it a name, then tap `Add Rule` and pick a field, a condition and a value. Choose whether songs must match `all` or `any` of the rules; `Add Group` adds a set of rules with its own `all` or `any`.
3. Choose the sort order and, if you like, a limit. The bottom line shows how many songs match, and `Preview` lists the first of them.
4. Tap `Save`.

To start from a mix, make your choices in Home > Smart Mix Builder and tap `Make A Smart Playlist`. `Edit As Text` shows the same rules as an `.nsp` file; rules the editor has no controls for are kept as they are.

A playlist that comes from an `.nsp` file on the server shows a warning, because the next library scan puts the file's rules back. Turn off Auto-import for it on Navidrome's web page to keep your changes. You can only edit smart playlists you own, unless you are an administrator of the server.

### Clear a playlist

1. Open the playlist and tap `Clear` (or, in Library, open the playlist's three-dot menu and choose `Clear All Songs...`).
2. Tap `Yes, Clear` to confirm.

Every song is removed from the playlist on your server. The playlist and its name stay. This can't be undone. Only playlists you own can be changed; if the server refuses, Cirque shows the server's message. The playlist reloads afterwards.

### If playlists do not appear

1. Confirm playlists exist in Navidrome for the same user account.
2. Open `Settings`.
3. Tap `Test Connection`.
4. Retry Playlists.
5. If a playlist opens empty, check the playlist contents in Navidrome.

## Library Favorites

Library Favorites loads starred artists, albums, and songs from Navidrome.

### How to use it

1. Open `Library`.
2. Tap `Favorites`.
3. Choose `List` or `Grid`.
4. Tap a favorite artist to open Artist Detail.
5. Tap a favorite album to open Album Detail.
6. Tap a favorite song to start playback from the favorite songs queue.

### Note

- Favorites reflects what is starred in Navidrome.
- Favorites may contain a mix of artists, albums, and songs.
- Favorites remembers its own List/Grid setting.
- Next and previous follow the favorite songs queue after playback starts from a favorite song.
- Favorite song rows include the vertical three-dot song menu for adding that song to a playlist.

### If favorites do not appear

1. Star an artist, album, or song in Navidrome.
2. Return to Cirque.
3. Open `Library`.
4. Tap `Favorites`.
5. Tap `Retry` if the screen is still empty.

## Library Downloads

Library Downloads lists albums and playlists you have saved to this phone. It is the first-pass offline library for Cirque.

### How to download music

1. Connect to your Navidrome server.
2. Download an album from an album three-dot menu, or download a playlist from a playlist three-dot menu.
3. Keep Cirque open until the progress message says the download completed.
4. Read the completion message if you want the exact destination folder.

### How to play offline

1. Open `Library`.
2. Tap `Downloads`.
3. Choose `All`, `Albums`, `Artists`, `Songs`, or `Playlists`.
4. Read the status line. It shows the app-private storage location when downloaded items are present.
5. Tap a downloaded album or playlist.
6. Cirque builds a queue from the local files and starts playback.
7. To confirm offline playback, disconnect from the server network or enable airplane mode after the download has completed, then play from `Library` > `Downloads`.

From Home, tap `Offline Downloads` to open this same page directly.

You can also turn on `Settings` > `Offline Mode` > `Offline Downloads`. With Offline Mode on, tapping the main `Library` tab opens Downloads directly.

### How to remove downloads

1. Open `Library`.
2. Tap `Downloads`.
3. Find the downloaded album or playlist.
4. Tap `Remove`.
5. Cirque deletes the local files for that downloaded item.

### Note

- Downloads are stored under Cirque's app-private Music downloads folder, normally `Android/data/com.cirque.music/files/Music/Cirque Downloads`.
- Android removes app-private downloads if Cirque is uninstalled.
- Removing a download does not delete the album, playlist, or track from Navidrome.
- Downloaded playback uses local file URLs, so the server is not needed after the download is complete.
- Downloads is offline-only. Its filters never load the live Navidrome library.
- Albums and Playlists show downloaded collections.
- Artists is built from the artist metadata on downloaded tracks.
- Songs shows the downloaded tracks themselves.
- If a downloaded track has no artist metadata, it may not appear under Artists.
- Tap `Show full Library` when you want to leave Downloads and return to the live Library sections. This button is hidden while Offline Mode is on; turn Offline Mode off in Settings first.
- Swipe down from the top of Downloads to rescan the local download list.

### If downloads do not appear or play

1. Confirm the original download finished successfully.
2. Return to `Library`.
3. Tap `Downloads`.
4. Tap `Retry` if the list is empty.
5. If a downloaded item still does not play offline, remove it and download it again while connected to the server.

## Use Cirque Without A Server

Play the music stored on your phone with no Navidrome server at all.

### How to use it

1. Open Cirque. With no server saved, it opens on your phone's music. There is nothing to choose.
2. Tap `Allow Access To Music` and allow Music and audio.
3. Browse by `Albums`, `Artists` or `Songs` and tap a song to play it.

### Note

- Home, Search and the pages that need a server are hidden.
- A saved server that is switched off or can't be reached changes nothing: Cirque only works this way when no server is saved.
- To stop using a server, open `Settings` > `Connection` and tap `Clear Current Profile`. Cirque asks first. When it was your only server, Cirque switches to the music on this phone:
  - Your downloads are kept, under `Library` > `Downloads`.
  - Songs in the queue that aren't downloaded are taken out.
  - Plays that haven't reached the server yet are kept, and sent if you connect the same server and user again.
  - To connect it again you need its address, your username and your password.
- To add a server later, open `Settings` > `Connection`. Once it is saved, everything comes back and your phone's music stays under `Library` > `On This Phone`.
- Android TV needs a server, so it doesn't offer this.

## Music Files On This Phone

Cirque can play the music files already stored on your phone, not just songs from your server. It works with no server connection and in Offline Mode.

### How to use it

1. Open `Settings` > `Offline & Downloads` and set `Music On This Phone` to `On`. It is off until you turn it on.
2. Open `Library` and tap `On This Phone` (the last section chip). In Downloads, tap `Music On This Phone`.
3. The first time, tap `Allow Access To Music` and allow Music and audio.
4. Choose `Albums`, `Artists` or `Songs`. Tap an album or artist to open it, and `Back` to return. The search box searches the list you are looking at, so choose `Songs` to find a song by its title.
5. Tap a song to play it; the queue becomes the songs in the list, so Next carries on down the list. `Shuffle All` plays everything in the list in random order. The menu on a song, album or artist has `Play` and `Add to queue`.
6. Pull down to refresh after copying new files to the phone.

### Note

- Cirque plays FLAC, MP3, M4A, AAC, OGG, Opus, WAV and AIFF files. They come from Android's media library, so files in the Music, Download and other shared folders appear; files in an app's private folder do not.
- The songs play through the same player, queue and Now Playing as server songs.
- Bit-perfect: with a USB DAC attached and Direct USB on, FLAC, WAV and AIFF files go to the DAC untouched, exactly like downloads. Keep the app volume at 100%.
- These files stay on the phone: nothing about them is sent to your server. They are not scrobbled, can't be favourites, aren't part of Cirque Connect's saved queue, have no lyrics, and Sonic Radio and casting don't work on them.
- Android TV doesn't show this section.

### If songs do not appear

1. Check that Cirque is allowed to read Music and audio in the phone's app settings.
2. Check the files are a supported type.
3. Files copied very recently may take a moment to reach Android's media library. Pull down to refresh.

## Skip / Dislike Songs

Skip / Dislike Songs is a server-specific feature supported by navidrome-experimental and Cirque. Standard Navidrome does not expose this feature, so Cirque hides Skip / Unskip actions unless the connected server confirms support. When available, it lets you mark individual songs so Cirque avoids auto-playing them while still allowing you to play them deliberately when you choose.

### How to use it

1. Open a song's three-dot menu from `Library`, `Search`, `Album Detail`, `Artist Detail`, `Playlist Detail`, or another song list.
2. Tap `Skip song` to flag that song on the server for your account.
3. The song row is greyed out and shows a small `Skipped` chip so it is obvious that the song is currently skipped.
4. Tap the song directly if you still want to hear it on purpose.
5. Open the same menu later and tap `Unskip song` to restore normal auto-play behaviour.

### What Cirque does with skipped songs

- Cirque filters skipped songs out when it builds a fresh queue.
- If you explicitly tap a skipped song to start playback, Cirque still lets that one track play.
- Cirque re-checks skip state again when playback advances, so a song you skip after it was already queued can still be bypassed before it starts.
- Skip is per-user, not global. Another user can keep a different skip list on the same server.

### Important note

This is not a standard Subsonic or OpenSubsonic feature. It only works against server builds that implement the navidrome-experimental `skip` and `unskip` endpoints. Generic Subsonic clients will usually ignore it.

### If it does not work

1. If Skip song is missing from the song menu, the connected server has not confirmed support for this fork-specific feature. Standard Navidrome hides this action.
2. If another client ignores skipped songs, that client probably has not implemented this fork-specific feature yet.
3. If you want to hear a skipped song anyway, tap it directly. Skip blocks auto-play, not deliberate manual play.

## Library AI Tags And My Tags

Library AI Tags and My Tags appear only when the connected server supports the relevant Cirque-compatible tag endpoints. Standard Navidrome does not expose these endpoints, so Cirque hides these sections completely on standard servers.

### How to use it

1. Open `Library`.
2. Tap `AI Tags` or `My Tags` if either section is visible.
3. Use `Filter current section` to narrow the visible tag list.
4. Tap a tag to see songs carrying that exact tag.
5. Tap a song to play from the visible tagged-song list.
6. Tap `Back to Tags` to return to the tag list.
7. Pull down to refresh the current tag view.

### Notes

- AI Tags are read from the fork-specific Subsonic AI tag endpoints used by the AI auto-tagging workflow. Cirque splits AI Tags into Genre, Language, and Mood by the server tag prefixes `genre:`, `language:`, and `mood:`.
- My Tags are read from the fork-specific Subsonic My Tags endpoints and show tags manually added by the current user in navidrome-experimental.
- Cirque probes the server before showing each tag section. If the matching endpoint is missing or returns an error, that section is hidden.
- The current Android view lists tag names and lets you browse the songs behind each tag. Prefixes are hidden in the UI, so `mood:Chill` appears as `Chill` under Mood. Tag entries use the same deterministic gradient artwork style as Library Genres, with the tag name shown inside the gradient tile so the list is easier to scan visually. Under each name the card shows how many songs carry the tag and how many albums (an album counts when at least half its songs have the tag), the same numbers as the web page's AI Tags and My Tags pages. The counts need a Navidrome Experimental server from December 2026 or later (`getAllUserTags` / `getAllMyTags` with `withCounts=true`); older servers show the plain `AI tag` or `My tag` label.
- AI Tags and My Tags are separate on the server. A tag can exist in one section without appearing in the other.

### If AI Tags or My Tags is missing

1. Confirm you are connected to a server build that includes the AI tag Subsonic endpoints.
2. Confirm the current user has AI tags on the server.
3. Pull down to refresh Library after switching connection profiles or server builds.
4. If you are using standard Navidrome, this is expected: AI Tags and My Tags remain hidden.
## Library Podcasts

Library Podcasts appears only when the connected server supports the Subsonic podcast extension. If the server does not support it, Cirque hides the Podcasts section completely.

### How to use it

1. Open `Library`.
2. Tap `Podcasts` if it is visible.
3. Tap a podcast channel to open its episodes.
4. Tap an episode to start playback.
5. Use the episode three-dot menu when you want more actions.
6. Pull down to refresh the channel or podcast list.

### Episode actions

- `Download to phone` saves the episode into Cirque's normal app-private offline storage on this device.
- `Download episode on server` sends the server's podcast-download request. This is a server-side cache/download action, not the phone download itself.
- `Add to playlist` appears when the server reports that the episode is already downloaded and usable as a normal playable item.
- `Mark as listened` and `Mark as unplayed` update the current user's server-side episode state when the connected Navidrome build supports those endpoints.

### Episode status lines

- `Server: Not downloaded yet` means the server knows about the episode but has not downloaded or cached it yet.
- `Server: Downloading` means the server reports that its own podcast download is in progress.
- `Server: Downloaded` means the server reports the episode as downloaded and ready.
- `Server: Stream only / not downloaded` means the server is exposing it as streamable content without a completed downloaded cache entry.
- `Downloading to phone` and `Downloaded to phone` refer to Cirque's local offline copy on your device, separate from the server state.
- Played 15 Jan 2026 appears when the server supplies a played timestamp for the current user. When available, Cirque also shows the episode play count. Episodes resume from the server bookmark when unfinished. Cirque reports progress while playing and also saves the position when you pause, leave playback, or close the app.

### Notes

- Cirque briefly auto-refreshes the current podcast channel after you request a server-side download so the row status can update without leaving and re-entering the screen.
- Some custom Navidrome podcast builds return incomplete bulk podcast payloads. Cirque uses fallback loading so an individual channel may still work even if the full podcast response is incomplete.
- Podcast playback uses the same normal playback path as music playback. There is no separate podcast player.

### If Podcasts is missing or not updating

1. Confirm the connected server actually supports the podcast extension.
2. Pull down to refresh the Podcasts view.
3. If you requested `Download episode on server`, give the server a moment to update its own state and then refresh again.
4. If episode rows look incomplete, confirm the channel and episode metadata are visible on the server side.

## Library Folders

Library Folders appears only when the connected server supports physical folder browsing. If the server does not support it, Cirque hides the Folders section completely.

### How to use it

1. Open `Library`.
2. Tap `Folders` if it is visible.
3. Tap a folder root to open it.
4. Tap a subfolder to go deeper.
5. Tap a track to start playback from the visible folder level.
6. Pull down to refresh the current folder view.

### Notes

- The current Android implementation is intentionally one level at a time.
- Folder rows can contain both subfolders and tracks.
- Track playback works like normal music playback once the track is visible in the current folder.
- Recursive whole-tree actions such as full-tree `Play All`, full-tree `Shuffle`, and `Add entire folder tree to playlist` are not built yet.

### If Folders is missing or empty

1. Confirm the server build actually supports physical folder browsing.
2. Confirm the indexed music really exists in that server folder path.
3. Confirm the current user has permission to see that content.
4. Pull down to refresh the current folder view.

## Search

Search finds artists, albums, and tracks.

### How to use it

1. Open `Search`.
2. Type an artist, album, or track name.
3. Wait for results.
4. Read results in this order: Artists, Albums, Tracks.
5. Tap an artist to open Artist Detail.
6. Tap an album to open Album Detail.
7. Tap `Play` on a track to start playback from the Tracks results.
8. Use the clear icon in the search box to remove the current text.
9. When the search box is empty, tap a recent search to run it again.
10. Tap `Clear` beside Recent Searches to remove the recent search list.
11. Swipe down from the top of Search to rerun the current search without changing the text.
12. To find a song by its words, type a line you remember. The `Lyrics` list at the bottom shows songs
    with a line like it, best match first. A few wrong words are fine.

### Note

- Recent searches are saved only after a search returns results.
- The `Lyrics` list needs a Navidrome Experimental server from December 2026 or later. It covers lyrics
  in your music files and in lyrics files next to them, not lyrics Cirque found online.
- Starting a track from Search creates a queue from the Tracks results.
- Next and previous follow the Tracks results queue after playback starts.
- Search track rows include the vertical three-dot song menu for adding that song to a playlist.

### If search has no results

- Try an exact name from Navidrome.
- Confirm the saved connection works in Settings.
- Confirm the phone can reach the server.

## Album Detail And Starting Playback

Album Detail shows the tracks for one album and starts album playback.

### How to use it

1. Open an album from Home, Library, Artist Detail, or Search.
2. Tap `Play Album` to start at track one.
3. Tap a specific track row to start at that track.
4. Watch the mini-player appear at the bottom of the screen.
5. Open `Playing` for full controls and queue editing.
6. Use the vertical three-dot menu on a track row to add that track to a playlist.
7. Use the vertical three-dot menu near the album controls to add the full album to a playlist.
8. Use the album menu to download the full album to Cirque's app-private Music downloads.

### Note

- If you start from a middle track, Cirque still builds the full album queue.
- The current track is highlighted.
- Under the album name, a quality badge shows the album's tier and, when every song matches,
  its format, for example `Hi-Res` `FLAC 24/96`. See [Audio Quality Badges](#audio-quality-badges).
- Track numbers and durations appear when the server provides them.

### Add a song to a playlist

1. Find a song in Album Detail, Playlist Detail, Library Songs, Library Favorites, or Search Tracks.
2. Tap the vertical three-dot menu on the song row.
3. Tap `Add to playlist`.
4. To create a new playlist, enter a new playlist name and tap `Create Playlist`.
5. To use an existing playlist, find it in the Existing playlists list and tap `Add`.
6. Read the success or error message.

The existing playlist option appends the selected song to the playlist on Navidrome.

### Add an album to a playlist

1. Find an album on Home, Library Albums, Artist Detail, Search Albums, or Album Detail.
2. Tap the vertical three-dot menu on the album tile, album row, or Album Detail header.
3. Tap `Add album to playlist`.
4. To create a new playlist from the album, enter a new playlist name and tap `Create Playlist from Album`.
5. To add the album to an existing playlist, find the playlist in the Existing playlists list and tap `Add`.
6. Read the success or error message.

Cirque adds the album tracks in album order. The existing playlist option appends those tracks after the playlist's current tracks.

### Download an album

1. Find an album on Home, Library Albums, Artist Detail, Search Albums, or Album Detail.
2. Tap the vertical three-dot menu on the album tile, album row, or Album Detail header.
3. Tap `Download album`.
4. Confirm the number of tracks shown.
5. Tap `Download`.
6. Wait for the progress and completion message.

Album files are saved under Cirque's app-private Music downloads on the phone. Android does not need a broad storage permission for this location. After the download completes, open `Library` > `Downloads` to play the album offline or remove the local files.

### Download a playlist

1. Open `Library`.
2. Tap `Playlists`.
3. Tap the vertical three-dot menu on a playlist row or grid item, or open Playlist Detail and use the playlist menu near the title.
4. Tap `Download playlist`.
5. Confirm the number of tracks shown.
6. Tap `Download`.
7. Wait for the progress and completion message.

Playlist files are saved under Cirque's app-private Music downloads on the phone. After the download completes, open `Library` > `Downloads` to play the playlist offline or remove the local files.

### Remove a track from a playlist

1. Open `Library`.
2. Tap `Playlists`.
3. Open the playlist you want to edit.
4. Tap the vertical three-dot menu on the track row.
5. Tap `Remove from playlist`.
6. Confirm `Remove`.
7. Wait for the playlist to reload.

Cirque removes the selected occurrence of the track. If the same song appears more than once in the playlist, only the selected row is removed.

## Mini-Player

The mini-player is the compact control bar at the bottom of the app.

### How to use it

1. Tap play/pause to pause or resume.
2. Tap stop to stop playback and clear the active queue.
3. Tap artwork or track text to open Playing.
4. Swipe right for next track.
5. Swipe left for previous track.

### Note

- The mini-player shows artwork, title, subtitle, loading state, and progress when available.
- It avoids showing raw server URLs in normal connected state.

### Lyrics button

When lyrics are on (`Settings` > `Display`), the mini-player has a `Lyrics` button. It opens
Playing with the Lyrics panel open and scrolled into view. It is phone-only, like lyrics.

## Playing Screen

Playing is the full playback control screen.

### How to use it

1. Open `Playing` from the bottom navigation, or tap the mini-player artwork/text.
2. Use play/pause to pause or resume.
3. Use stop to stop playback and clear the active queue.
4. Use previous and next to move through the queue.
5. Drag the seek slider to move within the current track.
6. Use elapsed and remaining time to understand track position.
7. Swipe right for next track.
8. Swipe left for previous track.
9. Scroll to `Up Next` to work with the queue.
10. Check the quality badge under the song title to see whether playback is bit-perfect,
    converted or transcoded. See [Audio Quality Badges](#audio-quality-badges).

### About the artist

Tap the artist's name under the song title (on Android TV, the `Artist` button) to see the
artist's photo and biography without leaving the song. `Go to artist page` opens their page, and
Back returns to Playing. `Close`, Back or a tap outside closes the popup. The biography comes from
your server, which usually gets it from Last.fm; if it has none, the popup says so. Playback and
the queue are not touched.

### Visualiser

- Spectrum bars move with the music over the bottom of the artwork, and an ambient background
  fills the screen with a blurred version of the artwork that breathes with the loudness.
- Choose `Spectrum bars`, `Ambient background`, `Both` or `Off` under `Playing screen visualiser`
  in `Settings` > `Display`. `Both` is the default.
- They only read a copy of the audio, so playback is unchanged, including Bit-perfect USB, where
  they read the audio waiting in the USB buffer rather than tapping the stream to the DAC.
- They pause with the music and stop while Playing is closed. The blur needs Android 12 or
  later; older phones get a fainter wash. Not on Android TV yet.

### Lyrics

- The `Lyrics` panel under the controls shows the song's lyrics. Tap its heading to hide or
  show it.
- Cirque asks your server first. It only reads: nothing on the server or in your music files is
  changed. Lyrics embedded in a file or in a `.lrc` beside it appear once Navidrome has them.
- If the server has none, or its lyrics have no word times, Cirque asks LRCLIB (lrclib.net), a free
  lyrics database, sending only the song's title, artist, album and length.
- When the lyrics have a time for every word, the current line lights up word by word, like karaoke.
  Your server's lyrics show straight away; an online version with word times replaces them a moment
  later, and only if its words and length match your song. Many songs have no word times anywhere, and
  follow the song line by line.
- Timed lyrics scroll with the song and highlight the current line: it is larger, bold and in the
  accent colour, lines already sung are dimmed, and lines still to come are a little brighter, as in
  Cirque Desktop. Tap a line to jump there. Untimed lyrics are shown as plain text.
- Scroll the lyrics yourself to read ahead or back: following pauses, and 4 seconds after you
  stop scrolling the panel glides back to the current line. Tapping a line, or coming back to
  Playing, follows again at once.
- Results, including "no lyrics found", are kept on the phone so each song is looked up once.
  `Look again` asks again.
- To remove the panel completely, tap `Hide lyrics` in `Settings` > `Display`. With lyrics off,
  Cirque does not look lyrics up anywhere.
- Tap `Light up whole lines only` in `Settings` > `Display` to turn word-by-word lyrics off. Songs that
  already have lyrics are then not looked up online.
- Turn off `Online lyrics lookup` to use only your server's lyrics, or `Clear kept lyrics`, in
  `Settings` > `Display`.

### Note

- Stop clears the current queue.
- Previous and next follow the current queue, shuffle, and repeat settings.
- Album, playlist, search track-result, Songs, and Favorites playback build queues.
- Song row menus can add one song to a new or existing playlist without replacing the current queue.
- Album menus can add a full album to a new or existing playlist without replacing the current queue.
- Album and playlist menus can download their tracks to Cirque's app-private Music downloads.
- Playlist track menus can remove the selected track from the current playlist.
- On Android TV, Playing includes a `Dark Screen` button that blanks the TV while music continues. Press any remote button or click/tap the screen to return to the normal Playing view.
- On Android TV, the Playing screen keeps a dedicated footer mini-player with timing and progress, and the queue sits above it instead of scrolling underneath it.
- On Android TV, starting playback from TV Home, TV Album Detail, TV Playlist Detail, or TV Artist Detail jumps straight to the Playing screen.
- On Android TV, pressing Down from the mini-player returns focus to the currently playing queue row rather than the first row in the queue.
- On Android TV, `Exit` closes Cirque without intentionally clearing the saved queue, so resume can still work when the app is opened again later.

## Queue, Shuffle, And Repeat

The `Up Next` queue appears on the Playing screen.

### Queue editing

1. Start an album or playlist.
2. Open `Playing`.
3. Scroll to `Up Next`.
4. Tap a queue item to jump to it.
5. Tap `Up` to move an item earlier.
6. Tap `Down` to move an item later.
7. Tap `Remove` to remove an item.
8. Type a playlist name under `Save Queue`.
9. Tap `Save Queue as Playlist` to save the current queue back to Navidrome.

If you remove the only remaining item, playback stops and the queue is cleared.

### Clear the queue

1. Open `Playing` and scroll to `Up Next`.
2. Tap `Clear` (on Android TV, use the buttons above the queue).
3. Choose `Clear Queue` to remove everything and stop playback, or `Clear All But Current Song` to keep only the song playing (it carries on).

`Clear Queue` saves the empty queue, so it does not come back the next time Cirque starts. Clearing the queue only changes this device; it never changes a playlist on your server.

### Cirque remembers the song and position

If you close Cirque, Android stops it in the background, or the phone restarts, Cirque comes back on the same song at the same point, paused, with your queue, shuffle and repeat settings. Press play to carry on. The first time the song plays again, a short message says where it picked up, for example "Carrying on from 2:41, where you left off."

- It never jumps back to the first song of the queue, whether the song was playing or paused when Cirque stopped.
- A song you had only just started (under 3 seconds), or had nearly finished, starts from the beginning.
- If the whole queue had finished, it starts again from the first song.
- Podcast episodes keep using their server bookmark.

### Save queue as playlist

1. Start playback from an album, playlist, search result, Songs, or Favorites.
2. Open `Playing`.
3. Scroll to `Save Queue`.
4. Enter a playlist name.
5. Tap `Save Queue as Playlist`.
6. Wait for the success or error message.

The saved playlist is created on the connected Navidrome server for the current account. Internet radio stations in the queue are left out; if the queue holds only stations, Cirque says `Radio stations can't be saved in a playlist.`

### Shuffle

1. Open `Playing`.
2. Tap `Shuffle Off`.
3. Confirm it changes to `Shuffle On`.
4. Tap again to turn shuffle off.

### Repeat

1. Open `Playing`.
2. Tap `Repeat Off`.
3. Tap again for `Repeat All`.
4. Tap again for `Repeat One`.
5. Tap again to return to `Repeat Off`.

### Queue restore

Cirque saves queue items, current index, approximate position, shuffle, and repeat. If playback is recreated, Cirque restores the queue. Position restore is approximate because it is saved periodically.

## Resume On Another Device

Cirque Connect lets you carry on listening on another device. Start an album on your phone, then open Cirque on your PC or TV and pick up at the same song and second.

### How to use it

1. Play something in Cirque on one device, for example your phone.
2. Pause it, or just leave it playing.
3. Open Cirque on another device signed in to the same server and user, for example Cirque on your TV or Cirque Desktop on your PC.
4. A bar appears at the top saying **Resume from** and the other device's name, with the song and position.
5. Tap **Resume** to load the whole queue and continue from that point. Tap **X** to dismiss it.

### Notes

- While Cirque plays, it saves the queue, the current song and the position to your server about every 30 seconds, and whenever you pause, skip or seek.
- This uses the server's standard play queue, so it works on any Navidrome server.
- Opening Cirque never overwrites the queue another device left; Cirque saves only after you start playing there.
- Podcast episodes and internet radio are not synced.
- On Android TV the bar appears on Home.
- **Settings > Cirque Connect** turns sync off and sets the name your other devices see for this one.
- The offer appears only for queues saved in the last 7 days, and not when this device is already at the same song and position.

## Continue On Another Device

Send what's playing to another of your devices in one step. The other device carries on at the same song and second, and this one pauses.

### How to use it

1. Open Cirque on the device you want to listen on, for example Cirque Desktop on your PC or Cirque on your TV. Leave it open.
2. On the device that is playing, open **Now Playing**.
3. Tap **Continue On Another Device**. On a TV, choose **Continue On**. (On a server with remote control the button is **Your Devices: Continue On or Control**, and **Devices** on a TV.)
4. Pick the device from the list (with remote control, choose **Continue On** under it).
5. The other device starts the same queue at the same point, and this one pauses.

### Notes

- This needs a server with the Cirque Connect extension (Navidrome Experimental). On other servers the button stays hidden, and Resume On Another Device still works.
- A device is listed while Cirque is open on it. On a phone, Cirque must be on screen to receive; music keeps playing when you leave it, but the phone stops being listed.
- Podcast episodes and internet radio can't be sent.
- **Settings > Cirque Connect** turns Continue On off for this device and sets the name your other devices see.
- If a device is missing from the list, open Cirque on it and wait a few seconds.

## Control Another Device

Use Cirque as the remote for your PC, TV or another phone: see what it is playing, and play, pause, skip, seek and change its volume from here. Your other devices can control this one the same way.

### How to use it

1. Open Cirque on the other device (or Cirque Desktop on your PC) and play something.
2. If nothing is playing on this device, a **Playing on** bar appears with the device's name and the song. Tap **Control**. On a TV the bar is on Home.
3. Or open **Now Playing**, tap **Your Devices: Continue On or Control** (**Devices** on a TV), and choose **Control** under the device. The list shows what each device is playing.
4. The remote shows the song and cover, previous, play or pause, next, a seek bar and a volume slider. On a TV, use **Back 15 s**, **Forward 15 s** and **Volume −** / **Volume +**.
5. Tap **Close** to put the remote away. The device keeps playing.

### Notes

- This needs a Navidrome Experimental server with Cirque Connect remote control (December 2026 or later). On other servers nothing appears.
- This phone stays reachable while Cirque is on screen, while music plays in the background, and for 10 minutes after it stops, so your other devices can pause and resume it.
- Volume changes this device's media volume. Cirque Desktop's volume belongs to Windows, so it has no volume slider.
- **Settings > Cirque Connect > Remote control** turns this off: this device then neither controls nor can be controlled. Continue On must be on.
- If a device is missing from the list, open Cirque on it and wait a few seconds.

## Casting To Chromecast

Play your music on a Chromecast, a Google or Nest speaker or display, an Android TV with Chromecast built in, or a speaker group. The speaker streams straight from your Navidrome server and your phone becomes the remote.

### How to use it

1. Open **Now Playing** and tap the cast button to the left of the song title.
2. Pick a speaker, TV or speaker group. Cirque lists the ones on the same Wi-Fi as your phone.
3. The queue and the place in the song move to the speaker, and it carries on playing (or waits, if you had paused).
4. Play, pause, skip, seek, the queue and Sonic Radio now control the speaker, and so do the notification, the lock screen and Android Auto. The phone's volume buttons turn the speaker up and down, and Now Playing shows a speaker volume slider and a mute button.
5. To stop, tap the cast button and choose **Stop Casting**. The song comes back to your phone at the same place, paused. Press play to carry on here.

### Notes

- The speaker shows the song title, artist, album and cover art.
- The speaker fetches the music from your server itself, so it must be able to reach the server address Cirque uses. A local address (for example `192.168.x.x`) works at home. A Tailscale or other VPN address only works if the speaker can reach it too.
- Downloaded songs are streamed from the server when cast, because the speaker can't read files on your phone.
- Formats Chromecast devices can't play (such as WMA, ALAC and DSD) and files above 96 kHz are sent as MP3 at 320 kbps. Other songs play as the original file, unless **Streaming Quality** is set to Transcode MP3. Bit-perfect USB, audio profiles and loudness levelling only apply to playback on the phone.
- Long queues go to the speaker about 30 songs at a time, and more are added as it plays, so Up Next can show fewer songs than the full queue while casting. The rest come back when casting stops.
- If the speaker is switched off or the Wi-Fi drops, casting ends and the song comes back to your phone, paused. If you close Cirque while it is casting, the speaker keeps playing and Cirque picks it up again when you reopen it.
- **Settings > Playback > Chromecast** turns casting off and hides the button. Casting needs Google Play services, and the button does not appear on Android TV.

### If casting does not work

- The cast button is missing: check **Settings > Playback > Chromecast**. Devices without Google Play services can't cast.
- No speakers are listed: make sure the phone and the speaker are on the same Wi-Fi, and that the speaker appears in the Google Home app.
- The speaker connects but nothing plays: it can't reach your server. Use a server address the speaker can reach, such as the server's local address.

## Radio

Artist Radio and Song Radio build a queue of up to 100 songs from your own library: the artist's songs mixed with songs by similar artists. Starting a radio replaces the current queue.

### How to use it

1. Artist Radio: open an artist's page and tap `Artist Radio`, or choose `Artist Radio` from an artist's menu in Library.
2. Song Radio: open the menu (three dots) on any song row, in Songs, Search, an album, a playlist or an artist's top tracks, and choose `Song Radio`. That song plays first.
3. Wait for it to start. You can leave the screen while it loads. `Up Next` then shows the queue as `<artist> Radio` or `<song> Radio`.

### How it works

- Navidrome works out which artists are similar using Last.fm-style similar-artist data that it looks up itself. Cirque only asks your server; it does not contact any other service for radio.
- The first radio for an artist can take up to a minute while your server looks up similar artists online. Later radios for the same artist start quickly.
- If your server has fewer than 10 similar songs, the radio adds more of the artist's own songs, shuffled, and says so. If the server takes longer than 90 seconds, the radio plays the artist's own songs instead.
- Starting another radio while one is loading replaces the first one.
- Radio needs your server, so it is hidden in Offline Mode.
- On Android TV, `Artist Radio` is on the artist page.

### If radio only plays one artist

Your server has no similar-artist data for that artist. Navidrome needs a Last.fm API key (`ND_LASTFM_APIKEY`) or another similar-artist source configured, and the similar artists must be in your library.

Artist Radio and Song Radio are mixes of your own songs. They are not the same as the internet radio stations on the Radios tab; see [Internet Radio Stations](#internet-radio-stations).

## Sonic Radio And Journey

On a server with a sound analysis plugin such as [AudioMuse-AI](https://github.com/NeptuneHub/AudioMuse-AI-NV-plugin), Sonic Radio plays songs that sound like a song, and Journey plays a path of songs that moves gradually from one song's sound to another's. Song Radio goes by similar artists; these go by the sound itself.

### How to use it

1. Sonic Radio: open the menu (three dots) on any song row and choose `Sonic Radio`. That song plays first, then songs that sound like it.
2. From Now Playing: tap `Sonic Radio: More Like This` (`Sonic Radio` on a TV). The current song keeps playing and Up Next is replaced with songs that sound like it.
3. Journey: open one song's menu and choose `Start Journey Here`. Then open another song's menu, anywhere in the app, and choose `End Journey Here`. Cirque plays the first song, a path of about 25 songs between them, and the second song last.
4. To change the start, choose `Start Journey Here Instead` on another song. To give up, choose `Cancel Journey`.

### Settings

`Settings > Sonic Radio & Journey` turns both off on this device and sets how many songs Sonic Radio queues: `25`, `50` (the default) or `100`, or `Continuous`. Continuous adds up to 25 more songs that sound like the last one whenever three or fewer are left, and stops when you play something else.

### Notes

- These only appear when your server offers sound similarity (the OpenSubsonic `sonicSimilarity` extension), which Navidrome does while a sound analysis plugin is enabled and loaded. Without it the menu items, the Now Playing button and the settings page stay hidden.
- The plugin has to analyse each song first. Until it has, that song has no matches and Cirque says so. While your server is still analysing your library, results get better as it goes.
- They need your server, so they are hidden in Offline Mode. On Android TV, Sonic Radio is on Now Playing; Journey is in song menus on phones and tablets.

### If Sonic Radio is missing

In Navidrome's web page, open your user menu > `Plugins` and check that the sound analysis plugin is switched on, shows no error, and points at your analysis server. Then open Cirque's Settings again.

## Internet Radio Stations

The `Radios` tab plays the internet radio stations saved on your server: live streams from the stations' own servers.

### How to use it

1. Add stations on the server: in Navidrome's web interface, open `Radios` and add each station's stream URL (and, if you like, its home page).
2. Open the `Radios` tab ("Internet radio stations saved on your server"). Each card shows the station's artwork (or a letter), its name and the stream's host name.
3. Tap a card or its `Play` button. The station playing now has an accent border.
4. Tap `Website` to open the station's home page (shown only when it has one).
5. Use Next and Previous (in Cirque, the notification, headphone buttons or Android Auto) to change station.
6. Tap `Refresh` to reload the list from the server.

### How it works

- The Radios tab only appears when your server lists at least one station. Cirque checks whenever it connects and when you switch server, so a server without stations never shows an empty page.
- If `Refresh` finds no stations left, the tab is hidden and Cirque goes to Home. A hidden tab can't be refreshed: stations added later appear the next time Cirque connects or restarts.
- Playing a station replaces the queue with every station on the page, in the same order, titled `Internet radio`.
- Stations are live: Playing shows `LIVE` instead of the time left, the seek bar is off and seeking is ignored everywhere. Elapsed time still counts up.
- Pause then Play reconnects, so you hear the station live.
- If a station stops sending audio, Cirque stays on it and says `The station stopped sending audio. Press Play to reconnect.` It does not move on by itself.
- Stations always play through standard playback (never Bit-perfect USB), and never come back at a saved position after a restart.
- Stations play from their own address, not through your server. Links ending in `.pls`, `.m3u` or `.asx` are read for their first stream; `.m3u8` (HLS) plays directly.
- Stations are not scrobbled or added to Recently played, have no lyrics or artist page, and can't be favourited, skip-marked, downloaded or saved in a playlist.
- Radio stations need an internet connection, so they do not play in Offline Mode.

## Download Network And Storage Settings

Cirque can protect against accidental mobile-data downloads and excessive local storage use.

### Network rule

`Wi-Fi only` is the default. With this setting, Cirque starts downloads only when Android reports the active network as Wi-Fi or Ethernet. If the phone is on mobile data, the download is blocked with a clear message.

`Wi-Fi + phone data` allows downloads on either Wi-Fi or mobile data. Use this only if your phone plan and data allowance are suitable.

### Storage limit

The storage limit is the maximum app-private download storage Cirque should use for downloaded albums and playlists.

How to change it:

1. Open `Settings`.
2. Tap `Offline & Downloads`.
3. Find `Downloads`.
4. Review `Used`, `Limit`, and `Available on device`.
5. Enter a new limit in MB.
6. Start the download again.

### Note

- Cirque stores downloads in its app-private Music folder.
- Android removes this app-private storage if Cirque is uninstalled.
- The storage limit is checked before and during downloads.
- If the limit is reached, remove downloaded items from `Library` > `Downloads` or increase the limit in Settings.
- The available-space number comes from Android storage available to Cirque, not a separate public Downloads folder.

## Streaming Quality

Streaming mode controls what Cirque asks Navidrome to send.

### Original

Use `Original` when you want the source file from Navidrome.

Recommended for:

- Best quality.
- Home Wi-Fi.
- Wired audio.
- High-quality Bluetooth.
- Avoiding unnecessary server-side transcoding.

### Transcode MP3

Use `Transcode MP3` when you want Navidrome to send 192 kbps MP3.

Useful for:

- Slower networks.
- Compatibility with source formats that do not play reliably.
- Reducing bandwidth.

Transcoding may increase startup delay because the server may need to convert the file.

Bit-perfect USB needs `Original`: transcoded MP3 streams are never sent bit-perfect and use
standard playback.

### How to change streaming mode

1. Open `Settings`.
2. Tap `Playback`.
3. Find `Streaming`.
4. Tap `Original` or `Transcode MP3`.
5. Confirm the active button is highlighted and says `Active`.

## Bit-Perfect USB Playback

With a compatible USB DAC, Cirque can play original FLAC, ALAC (Apple Lossless), WAV and AIFF
streams and downloads straight to the DAC, bypassing Android's mixer, so the DAC receives the file's exact samples. It
is opt-in.

1. Connect the USB DAC to the phone with its normal adapter or powered hub.
2. Open `Settings` then `Playback`, and enable `Prefer direct USB DAC` under `Bit-perfect USB`.
3. Play a stereo FLAC, ALAC, WAV or AIFF song: an original-quality stream (`Original` streaming
   mode) or a download, including offline. The first time, allow the
   Android USB prompt. The player shows `Preparing Direct USB`, then the format and `Direct USB`.
   Pressing pause or skipping while it says `Preparing` also stays on direct USB.
4. Use the controls as usual. Play and pause keep the DAC connection open. Next, previous,
   picking a song and seeking (dragging the progress bar) all stay on direct USB. Previous more
   than 3 seconds into a song restarts it. The notification, lock screen and Android Auto show
   the real playing/paused state and position.
5. Albums play gaplessly, and the song shown changes when the new song is actually heard. The DAC connection is only re-opened when the next song has a different
   sample rate or bit depth, after the current song has finished playing.

How it behaves:

- Audio profiles (EQ, compressor, crossfeed and the other effects) are off while `Prefer direct
  USB DAC` is on, because any processing would change the audio. This also applies to songs that
  fall back to standard playback.
- Phone calls pause direct USB and it resumes afterwards; another music app starting pauses it
  (and it stays paused). Navigation prompts briefly turn the DAC's own volume down when it has
  one, so the output stays bit-perfect; on a DAC without one, Cirque lowers the audio instead
  and it is bit-perfect again as soon as the prompt ends.
- Unplugging the DAC stops direct USB without playing anything through the phone speaker.
- After the app restarts, pressing play resumes over direct USB at the saved position.
- Plays over direct USB are scrobbled, and "sleep after this track" works the same as on
  standard playback.
- Streams and downloads can be mixed in one queue and share the same USB session. If a
  downloaded file has gone missing, Cirque plays the original file from the server instead when
  it is reachable.
- Lossy songs (MP3, AAC, Opus, Vorbis) and streams in `Transcode MP3` mode also play over
  direct USB, decoded on the phone, so a mixed queue never switches output. They are not
  bit-perfect (the Playing screen shows no tick), and mono files play on both channels. Seeking
  in a `Transcode MP3` stream restarts the song, because the server cannot jump within a
  transcode. Turn this off with `Lossy songs over direct USB` in `Settings` > `Playback`.
- Songs that are not eligible (floating-point WAV, more than two channels, unusual bit depths,
  or lossy songs with the setting above off) play through standard Android playback instead, and a later eligible song returns to direct USB. If a FLAC cannot start on the DAC,
  Cirque reports `Direct USB unavailable` rather than switching that FLAC to the speaker.
- Bluetooth, Android Auto audio output and the phone speaker are not part of this route.
- The Playing screen shows `24/96 · Bit-perfect` with a tick while the DAC receives the file's
  exact samples, checked against the format actually being sent. See
  [Audio Quality Badges](#audio-quality-badges). The mini-player shows the format sent to the
  DAC, for example `FLAC 24-bit / 96.0 kHz • Direct USB`.
- About ten seconds of audio is buffered, so a slow start of the next streamed song does not
  cause a gap. If the connection drops (for example after a long pause or a Wi-Fi blip), Cirque
  reconnects and continues from the same point instead of restarting the song, trying up to five
  times with growing waits (about 15 seconds in all).

### DAC volume

Most USB DACs have their own volume control that the phone can set. While direct USB plays,
Cirque uses it:

- The phone's volume keys, the system volume panel and the slider under the quality badge on
  the Playing screen set the DAC's own volume. The samples are not changed, so playback stays
  bit-perfect. The slider shows the level sent to the DAC, for example `DAC volume −24.0 dB`.
- Cirque remembers the level for each DAC. The first time it meets a DAC it keeps the DAC's
  current level, but never starts louder than 20 dB below the DAC's maximum.
- Turning the volume all the way down mutes the DAC.
- When direct USB stops (for example a song that plays through standard playback, or turning
  Bit-perfect USB off), Cirque puts the DAC's volume back as it found it.
- A DAC that offers no volume control the app can use keeps working as before: use the DAC's
  own buttons. `Settings` > `Playback` says which kind your DAC is.
- To leave the DAC's volume alone, tap `Leave the DAC volume alone` in `Settings` >
  `Playback`. This takes effect the next time direct USB starts.

### Which songs will play bit-perfect

With `Prefer direct USB DAC` on and a DAC plugged in, song quality badges show a check mark
when the song will play bit-perfect on that DAC: an original FLAC, ALAC, WAV or AIFF (streamed in `Original` mode,
or downloaded unconverted), stereo, at a sample rate and bit depth the DAC plays. In Album
Detail the album's badge gets the check mark when every song qualifies.

- Library shows a `Bit-perfect only` chip under the filter box. It hides songs that would not
  play bit-perfect; albums, artists and other rows stay. Playing from the filtered list queues
  only those songs.
- Cirque learns a DAC's formats the first time it plays direct USB, or straight away with
  `Read DAC formats` in `Settings` > `Playback` (this briefly takes the DAC from Android, so do it
  while nothing is playing). `Settings` > `Playback` then lists the DAC's rates, bit depths and
  volume range.
- Once Cirque knows the DAC's formats, a song at a rate the DAC cannot play goes to standard
  playback straight away instead of trying direct USB first.
- If a DAC will not list its sample rates, Cirque remembers each rate it has played, and Settings
  says `(played so far)`.

### Checking that playback is bit-perfect

Every FLAC song that plays over direct USB from its start to its end is checked while it plays:
Cirque fingerprints exactly what it sends to the DAC and compares it with the fingerprint stored
inside the FLAC file. ALAC, WAV and AIFF files store no fingerprint, so they are not listed. To
see the results:

1. Open `Settings` > `Diagnostics` and scroll to `USB DAC`.
2. Tap `Bit-perfect check`.
3. Each finished song is listed as `BIT-PERFECT`, with its format and length. Songs you seeked in
   or started part-way through are not listed, because only a whole song can be compared.

If a FLAC file has no stored fingerprint, the check downloads the same file again and decodes it
with Android's own FLAC decoder, then compares the two (shown as `cross-checked with Android's own
FLAC decoder`). It checks the three newest such songs each time. The check also shows the current
USB session's underrun count, which should stay at 0, and a summary of the last session that
closed. If you have a downloaded FLAC, it also checks that file directly.

### USB DAC diagnostics

`Settings` > `Diagnostics` > `USB DAC` also has:

- `Refresh USB DAC check` and `Read USB DAC formats`: detection and format inspection. Run
  `Read USB DAC formats` once to grant Cirque USB access.
- `USB test tone`: 10 seconds of a quiet 1 kHz tone at 44.1 kHz/16-bit, 48 kHz/16-bit and
  96 kHz/24-bit. Stop playback and turn the volume down first.
- `USB 20x open/close`: opens and closes the USB connection 20 times with a short tone.
- Control-interface and playback-alternate probes, and `Play current Navidrome FLAC over USB DAC`.

If the player says `Direct USB unavailable`, enable diagnostics there and look for the `usb-dac`
entries.

### Music breaks up or keeps pausing

The buffer covers a short dip in the connection, but not one that is slower than the song all the
time. A 24/96 FLAC needs about 350 KB/s and a CD-quality FLAC about 110 KB/s. The diagnostics log
has one `Audio dropout` line per dropout, with the buffer level, the download speed and what the
song needs, and a `Stream connection lost` line for each reconnect. On a slow link, download the
album first, move closer to the Wi-Fi router, or use `Transcode MP3`.

The song position comes from the music the DAC has actually played, so during a dropout it waits
for the music: the seek bar, the lyrics and the point Cirque resumes from stay in step with what
you hear.

If direct USB cannot carry on to the next song (for example the DAC will not switch to its sample
rate), that song plays through standard playback instead of the queue stopping; the route under
the title says which. With no USB DAC plugged in, Cirque does not try direct USB at all.

## Loudness Levelling

Loudness levelling evens out the volume between songs, so a quiet album does not follow a loud
one. It uses the ReplayGain values your Navidrome server reports for each song (scanned from
the files' ReplayGain tags).

### How to turn it on

1. Open `Settings` then `Playback`.
2. Under `Loudness levelling`, tap `Track` or `Album`.
   - `Track`: every song plays at about the same loudness. Best for shuffle and playlists.
   - `Album`: whole albums are levelled, keeping the quiet and loud songs within an album as the
     artist meant. A song without an album value uses its track value.
3. Optionally move `Preamp` to raise or lower every levelled song.

### How it works

- With `Prefer direct USB DAC` and a DAC volume (see [DAC volume](#dac-volume)), levelling
  changes the DAC's own volume at each song change, so the samples stay untouched and the
  Playing screen still shows `Bit-perfect`. The slider line shows it, for example
  `DAC volume −27.2 dB · levelled −3.2 dB (track)`. It changes when the next song is actually
  heard, not when it starts loading.
- On a DAC without a volume control, direct USB plays without levelling, because changing the
  samples would no longer be bit-perfect.
- Standard playback turns songs down with the player's volume. It cannot turn a song up past
  full level, so if quiet songs stay quiet, lower the `Preamp` (for example to −6 dB) to give
  them room. With a DAC volume the same limit is the DAC's maximum, and the slider line says
  `DAC limit reached` when a song wanted more.
- Songs without ReplayGain tags play unchanged (the preamp does not apply to them), and the
  slider line says `no ReplayGain tags`.
- Downloads keep their ReplayGain values, so levelling also works offline.
- Navidrome must have ReplayGain values for your files. If none of your songs are levelled,
  run a ReplayGain scan on the files (for example with foobar2000, beets or MusicBrainz Picard
  plugins) and rescan the library in Navidrome.

## Audio Quality Badges

Cirque labels songs and albums with the quality of the file, and the Playing screen shows what
actually reaches your headphones or DAC.

### Song badges

Song rows in Library, Search, playlists, artist pages and downloads show a small badge such as
`FLAC 24/96`, `DSD64` or `MP3 320`. The colour follows the quality, but the text always says it:

- Purple: DSD.
- Gold, `Hi-Res`: lossless above 48 kHz, for example `FLAC 24/96`.
- Blue, `24-bit`: lossless 24-bit at 44.1 or 48 kHz, for example `FLAC 24/48`.
- Green, `CD`: other lossless files, for example `FLAC 16/44.1`.
- Plain: lossy files such as MP3 or AAC, with their bitrate.

### Album badges

- Albums in Home, Library, Search and artist pages show their tier (`Hi-Res`, `24-bit`, `CD` or
  `DSD`) when your Navidrome server reports it. An album's tier is that of its lowest track, and
  an album with any lossy track has no tier. Older servers do not report album tiers, so those
  albums show no badge.
- Album Detail works the tier out from the album's songs on any server. When every song has the
  same format it shows it once, for example `Hi-Res` `FLAC 24/96`. When the songs differ it says
  `Mixed resolutions` and each song row shows its own badge.

### Playing screen

Under the song title, a badge shows what reaches the output:

- `24/96 · Bit-perfect` (filled, with a tick): Bit-perfect USB is sending the file's exact
  samples to the DAC at the file's own sample rate and bit depth. This is checked against what
  is actually being sent, not just the setting.
- `24/96 → 16-bit` or `24/96 → 16/48` (outline): the original file, changed on the phone.
  Standard Android playback hands out 16-bit audio, so files above 16-bit show this unless they
  play over Bit-perfect USB.
- `24/96 · volume lowered`: Bit-perfect USB on a DAC without a volume control, while a
  navigation prompt briefly lowers the audio. The tick returns when the prompt ends. With a DAC
  volume the prompt turns the DAC down instead and the tick stays.
- A check mark on a song's quality badge in lists means it will play bit-perfect on the DAC that
  is plugged in. See [Which songs will play bit-perfect](#which-songs-will-play-bit-perfect).
- `FLAC → MP3 192` (grey): the server sent a converted stream (`Transcode MP3` mode, or the MP3
  retry for a file that would not play), or the download is a converted copy.
- Just the file's badge, such as `FLAC 16/44.1`: standard playback, where Android's mixer
  cannot be read back, so Cirque makes no claim.

The badge updates on every song change, when the DAC is plugged in or unplugged, and when
playback falls back to standard playback. Podcast episodes have no badge.

### Notes

- Badges need the server to send the songs' sample rate and bit depth. Navidrome leaves these
  out for client names listed in its `Subsonic.LegacyClients` setting, so `Cirque` must not be
  on that list.
- Downloads keep the quality they were saved with. Downloads always ask the server for the
  original file. Downloads saved by older Cirque versions get their badge the next time Smart
  Sync refreshes them, when the saved file is the original.
- A CD rip that was upsampled to 24/96 shows as `Hi-Res`: the badge describes the file, and
  cannot tell how it was made.

## Background Playback And System Controls

Cirque uses a Media3 service-backed player. This allows playback to continue outside the foreground screen and provides the foundation for Android media controls.

### How to test it

1. Start playback in Cirque.
2. Leave the app.
3. Confirm playback continues.
4. Pull down notifications and look for media controls.
5. Lock the phone and check lock-screen controls.
6. Try play, pause, next, and previous from system controls.
7. Disconnect headphones or Bluetooth and confirm playback pauses.

### During Bit-perfect USB playback

- The notification, lock screen and Android Auto show the real playing or paused state and the
  USB position. Play, pause, seek, next and previous all stay on direct USB.
- Phone calls pause direct USB and it resumes afterwards. Another music app starting pauses it.
  Navigation prompts briefly lower its volume.
- The volume keys set the DAC's own volume when it has one; the system volume panel shows it as
  a separate volume. See [DAC volume](#dac-volume).
- Unplugging the DAC stops direct USB without playing through the phone speaker.

### Home-screen widget

1. Touch and hold an empty spot on the home screen and tap `Widgets`.
2. Find `Cirque` and drag `Now Playing` onto the home screen.
3. Resize it: wide shows the artwork, title and artist; narrow shows the title and buttons.

- Previous, play/pause and next work like the notification buttons, including during
  Bit-perfect USB playback. Tap anywhere else on the widget to open Cirque.
- With Cirque closed, play on the widget starts the last saved queue again.

### Android Auto artwork

- Cirque sends track artwork to Android Auto through Android's media metadata system.
- Cirque now also embeds a small downscaled artwork image in playback metadata where possible, so compact split-screen cards do not have to rely only on fetching the cover from the server.
- Android Auto still controls the final layout. Some car screens may hide artwork in the smallest split-screen tile even when Cirque has supplied it.

### If controls are missing

- Allow notification permission if Android asks.
- Start playback from inside Cirque first.
- Check Android battery restrictions for Cirque.
- Re-test after reinstalling the latest APK.

## Bluetooth Audio

Cirque uses Android's normal media audio path. Android, the phone hardware, and the audio device negotiate the Bluetooth codec.

### How to get best quality

1. Set Streaming to `Original`.
2. Use headphones or speakers that support the codec you want.
3. Play a track in Cirque.
4. Use Android Developer Options if you want to inspect the negotiated codec.

Common codecs include SBC, AAC, aptX, aptX HD, aptX Adaptive, LDAC, and LC3 / LE Audio.

Cirque does not need its own Bluetooth codec switch.

## Pulse

Pulse is an optional listening-recap feature powered by the Navidrome Pulse plugin. It is not part of standard Navidrome or the normal Subsonic API. Cirque hides Pulse when the Pulse data playlist is missing or when the plugin has not generated a usable snapshot yet.

### What Pulse can show

Pulse can show weekly, monthly, and yearly recaps, depending on what periods are enabled in Settings > Pulse and what the plugin has generated.

Current Cirque Pulse cards can include:

- total listening minutes and plays
- top artists, tracks, albums, genres, and moods
- listening habits such as peak day, favourite time, weekday/weekend split, dayparts, and active hours; the breakdown numbers are total listening minutes, not play counts or percentages
- listening shape such as variety score, repeat ratio, and top artist/album/genre concentration
- library recency, including newer additions versus long-owned tracks
- session counts, average session length, longest session, and days listened
- podcast listening when the plugin provides podcast episode/minute data
- top podcast channels when the plugin provides channel counts
- podcast player breakdown when Pulse v0.1.6 or newer provides named-player counts
- podcast by time-of-day when the plugin provides `podcast_by_daypart`
- AI tag and My Tag breakdowns when the plugin provides tag play counts
- mood, AI tag, and My Tag by time-of-day cards when the plugin provides grouped daypart fields
- source/device breakdown when the plugin provides `source_breakdown` or the older `sources` map
- playback-origin breakdown when the plugin provides `origin_breakdown`
- streamed/downloaded breakdown when the plugin provides `playback_mode_breakdown`
- source/origin signature patterns when the plugin provides `source_origin_matrix`
- source by content type when the plugin provides `source_by_content_type`
- comparison insights when Cirque can read the previous snapshot for the same period

### Podcast and tag insight behavior

Podcast, podcast player, daypart, source/origin/playback-mode, source/content, AI tag, and My Tag cards are conditional. They appear only when the Pulse snapshot contains the relevant fields. If you run an older Pulse plugin, these cards remain hidden rather than showing blank sections. Cirque now sends lightweight playback-attribution hints on music scrobbles: `nd_source` for Phone, Android Auto, Android TV, or Tablet; `nd_origin` for album, artist, playlist, search, smart mix, queue, or radio starts; and `nd_playback_mode` for streamed versus downloaded playback. Remote podcast episode streams append `nd_source` to the stream URL. Standard Navidrome ignores these extra values; navidrome-experimental `develop` and a compatible Pulse plugin must read them before source, origin, or playback-mode cards can show. These newer Pulse attribution cards are not available in the current `stable` navidrome-experimental channel. Pulse Story is no longer just the lightweight companion to Overview: the story cards now carry richer stats and narrative context for time, sessions, streaks, genres, sources, and the final recap chapter.

Podcast Listening compares podcast time with total listening time, shows episode count, formats podcast minutes as hours/minutes, lists top podcast channels, can show podcast players such as Car, Phone, or Desktop, and can show podcast listening by time of day when the plugin provides those counts.

AI Listening Themes and Your Tag Patterns use the same ranked item shape as moods and genres. They turn tag counts into readable summaries instead of only listing raw numbers. Newer Pulse snapshots can also show how moods, AI tags, and My Tags change across morning, afternoon, evening, and night.

### Comparison insights

When the Pulse payload contains a previous snapshot for the same period type, Cirque adds a comparison card. It can compare listening time, podcast time, mood changes, variety score, and leading tag changes. If there is no previous snapshot, the comparison card is hidden.

### If Pulse is missing

1. Confirm the Pulse plugin is installed and enabled on the Navidrome server.
2. Confirm the plugin has written the `Pulse-Data` playlist.
3. Play music and wait for the plugin scheduler to generate a snapshot.
4. Use Demo Data in the plugin if you need an immediate display test.
5. Refresh Pulse in Cirque.
## Donationware

Cirque is donationware. Donations are optional and support development.

### Donation links

- $5 - Buy me a coffee: https://paypal.me/RFLundgren/5?app=cirque
- $10 - Buy me lunch: https://paypal.me/RFLundgren/10?app=cirque
- You decide, any amount: https://paypal.me/RFLundgren?app=cirque

### Note

The `app=cirque` parameter is a best-effort attribution hint. PayPal may ignore or remove custom parameters, so attribution still needs real-world verification.

## Troubleshooting

### Albums do not appear

1. Open Settings.
2. Confirm the saved connection says `Connection saved`.
3. Tap `Test Connection` if you changed server details.
4. Open the same address, port, and HTTP/HTTPS combination in the phone browser.
5. Confirm Navidrome has albums.
6. Return to Home or Library.

### Auto-detect does not find the server

1. Confirm the phone and server are on the same Wi-Fi.
2. Confirm the Port field matches the local Navidrome port.
3. Confirm the selected `HTTP` or `HTTPS` option matches the local server.
4. Confirm local access is not blocked by firewall rules.
5. Use manual entry for Tailscale, VPN, domains, reverse proxies, internet-hosted servers, or routes outside the current local subnet.

### Password disappears after saving

This is expected. Cirque stores token/salt credentials, not the raw password. Re-enter the password only when changing or recreating the connection.

### Feature seems missing after installing

1. Confirm the launcher app says `Cirque`.
2. Confirm About shows package `com.cirque.music`.
3. Confirm About shows the expected version.
4. Restart Cirque.
5. If the old prototype is installed, uninstall `com.navidromestreamer`.

### Playback does not start

1. Confirm the saved connection works.
2. Try another track or album.
3. Set Streaming to `Original`.
4. If Original fails, try `Transcode MP3`.
5. Confirm the phone has network access to the server.

### Download is blocked

1. Open `Settings`.
2. Tap `Offline & Downloads`.
3. Find `Downloads`.
4. If the message mentions Wi-Fi, connect to Wi-Fi or choose `Wi-Fi + phone data`.
5. If the message mentions storage, remove downloaded albums/playlists or increase the storage limit.
6. Try the download again.

### Library only shows Downloads

1. Open `Settings`.
2. Find `Offline Mode`.
3. Select `Online Library`.
4. Return to `Library`.

If Offline Mode is enabled, Library intentionally opens to Downloads and does not load live server sections.

### Queue looks wrong

1. Tap stop.
2. Start the album again.
3. Open Playing.
4. Confirm `Up Next` shows the expected album tracks.
5. Use `Up`, `Down`, and `Remove` to adjust the queue.

### Lyrics do not appear

1. If there is no Lyrics panel, tap `Show lyrics` in `Settings` > `Display`. If the panel is
   there but closed, tap its heading.
2. `No lyrics found` means the server had none and LRCLIB has no match, or `Online lyrics
   lookup` is off in `Settings` > `Display`.
3. Check the song's title and artist tags, then tap `Look again`. A no-match result is kept for
   a week before Cirque asks again by itself.

### Radio only plays one artist

1. Radio uses your server's similar-artist data. With none, the radio fills up with the artist's own songs and says so.
2. Ask whoever runs your Navidrome server to set up a Last.fm API key (`ND_LASTFM_APIKEY`) or another similar-artist source.
3. Similar artists only play if they are in your library.
4. If the first radio for an artist took longer than 90 seconds, try again later.

### A radio station won't play

1. Try the station's stream URL in a browser or VLC. If it does not play there either, the station is down or has moved: update it under `Radios` in Navidrome.
2. Turn off Offline Mode in `Settings` > `Offline & Downloads`.
3. If the station stopped with `Press Play to reconnect`, press Play.
4. If the Radios tab is missing, save at least one station under `Radios` in Navidrome, then reconnect or restart Cirque.
5. Some stations only stream to certain countries (geo-blocked).

### Artwork does not appear

1. Confirm artwork appears in Navidrome.
2. Confirm the phone can reach the server.
3. Try another album.
4. If artwork is missing, Cirque should show a letter fallback.

## Privacy And Online Lookups

- Cirque has no advertising, analytics or tracking. It talks to the Navidrome server you
  configure, and your listening history and personal details are never sent anywhere else.
- Lyrics: when your server has none for a song, or none with word times, Cirque asks LRCLIB (lrclib.net), sending only
  the song's title, artist, album and length. Turn it off with `Online lyrics lookup` in
  `Settings` > `Display`.
- AutoEQ import downloads headphone correction profiles from the AutoEQ project on GitHub, only
  when you use it.
- Artist Radio and Song Radio only ask your server. Your server may look up similar artists
  online (for example on Last.fm) using its own settings; Cirque contacts no new service.
- Internet radio stations play straight from each station's own server (not through Navidrome), so
  that server sees your IP address, as with any web radio player. Nothing is contacted until you
  play a station.
- Chromecast: casting uses Google Play services to find speakers on your Wi-Fi. While you cast,
  the speaker is given the song's stream address on your server (which includes your login
  token), plus the title, artist, album and cover art, so it can fetch the music itself. Nothing
  is sent until you pick a speaker. Turn it off in `Settings` > `Playback` > `Chromecast`.
- Donation links open Stripe-hosted checkout pages in your browser.

## Glossary

- **Internet radio station (Radios):** a live web radio stream saved on your server (in Navidrome, under Radios). Plays from the station's own server on the Radios tab.
- **Artist Radio / Song Radio:** a queue of up to 100 songs from your own library, built from an artist or a song and similar artists.
- **Up Next (queue):** what plays next on this device. Clearing it never changes a playlist on your server.
- **Playlist:** a list of songs saved on your server, shared with your other devices and apps.
- **Smart Mix:** a queue or playlist generated from rules such as genre, artist, decade or favourites.
- **Bit-perfect:** the DAC receives the music file's exact samples, untouched by Android or Cirque.
- **Offline Mode:** Cirque plays only what is downloaded and does not contact your server.
- **Scrobble:** a note to your server that you played a song, used for play counts and Pulse.

## What Is Still Planned

Phone work still planned:

- Friendlier error messages.
- Notification and lock-screen polish.
- Direct USB for DSD and multichannel files.
- Lyrics and the visualiser on Android TV.
- Release packaging.
- Podcast settings are still not built yet:
  - newest episodes count
  - show newest feed
  - episode sort order
- Recursive folder actions are still not built:
  - full-tree `Play All`
  - full-tree `Shuffle`
  - `Add entire folder tree to playlist`

Future device work:

- Tablet-specific layouts.
- Android Auto expansion for Podcasts and Folders.
- Android TV still has ongoing real-hardware polish work around focus edge cases and visual-density tuning, but the main TV shell, Home, Library, Playing, setup transfer, and TV detail actions are now in place.

## Project Tracking

Project tracking now lives in:

- `planned-roadmap.md`: active short-form roadmap for current Android work.
- In-app `Release Notes`: user-facing summary of completed changes by version.

Update the roadmap and release notes after meaningful build or test cycles.
