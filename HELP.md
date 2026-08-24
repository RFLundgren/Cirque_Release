# Cirque Desktop Help

Cirque Desktop is a Windows music client for Navidrome and compatible Subsonic API servers. This guide is written as a practical user manual: find the topic you need, follow the steps, then use the checks at the end of the section if something does not behave as expected.

The guide is grouped by task: setup, settings, audio, library, playback, downloads, support, and troubleshooting.

## Index

### Getting Started

1. [What Cirque Desktop Supports](#what-cirque-desktop-supports)
2. [Before You Connect](#before-you-connect)
3. [First Run Setup](#first-run-setup)
4. [Connection Types](#connection-types)
5. [Settings And Saved Connections](#settings-and-saved-connections)
6. [Display And Themes](#display-and-themes)
7. [Privacy And Licenses](#privacy-and-licenses)

### Pulse

8. [Pulse - Quick Start](#pulse---quick-start)
9. [Pulse](#pulse)

### Audio Profiles

10. [Audio Profiles - Quick Start](#audio-profiles---quick-start)
11. [Audio Profiles - Overview And Routing](#audio-profiles---overview-and-routing)
12. [Audio Profiles - Parametric EQ](#audio-profiles---parametric-eq)
13. [Audio Profiles - Dynamic EQ](#audio-profiles---dynamic-eq)
14. [Audio Profiles - Gate And Compressor](#audio-profiles---gate-and-compressor)
15. [Audio Profiles - Exciter Width And Crossfeed](#audio-profiles---exciter-width-and-crossfeed)
16. [Audio Profiles - Convolution Reverb](#audio-profiles---convolution-reverb)
17. [Audio Profiles - Presets And AutoEQ](#audio-profiles---presets-and-autoeq)

### Home And Library

18. [Offline Mode](#offline-mode)
19. [Home](#home)
20. [Library Albums](#library-albums)
21. [Library Artists](#library-artists)
22. [Library Songs](#library-songs)
23. [Library Genres](#library-genres)
24. [Library Folders](#library-folders)
25. [Library Playlists](#library-playlists)
26. [Starring And Favorites](#starring-and-favorites)
27. [Library Downloads](#library-downloads)
28. [Search](#search)
29. [Album Detail And Starting Playback](#album-detail-and-starting-playback)

### Playback

30. [Mini-Player](#mini-player)
31. [Playing Screen](#playing-screen)
32. [Queue Shuffle And Repeat](#queue-shuffle-and-repeat)
33. [Streaming Quality](#streaming-quality)
34. [Background Playback And System Controls](#background-playback-and-system-controls)
35. [Listening History Sync](#listening-history-sync)
36. [Bluetooth And Windows Audio Outputs](#bluetooth-and-windows-audio-outputs)

### Smart Mixes And Support

37. [Smart Mixes And Playlists](#smart-mixes-and-playlists)
38. [Download Network And Storage Settings](#download-network-and-storage-settings)
39. [Keyboard Shortcuts](#keyboard-shortcuts)
40. [System Tray](#system-tray)
41. [Support Cirque](#support-cirque)
42. [Release Notes](#release-notes)
43. [Troubleshooting](#troubleshooting)
44. [Glossary](#glossary)
45. [What Is Still Planned](#what-is-still-planned)

---

## What Cirque Desktop Supports

Cirque Desktop connects to your own Navidrome server and lets you browse, search, queue, play, download, and manage your music library from Windows. It does not connect to a streaming subscription service.

### How to use it

1. Open Cirque Desktop.
2. Save at least one connection to your Navidrome or compatible Subsonic server.
3. Use the navigation strip to move between `Home`, `Search`, `Library`, `Now Playing`, `Help`, `Pulse`, and `Settings`.
4. Open albums, artists, songs, playlists, downloads, and favorites directly from cards, lists, or context menus.
5. Use the mini-player or Playing screen to control queue, shuffle, repeat, and transport.

### Notes

- Cirque Desktop is built around your personal server library.
- Playback queue, recent searches, display preferences, audio profiles, and download state are stored locally on this Windows device.
- Downloads are supported for albums, playlists, and tracks.
- Smart Mixes are supported from Home, Genres, Favorites, and Artist detail.
- Pulse recaps are supported when the optional Navidrome Pulse plugin is installed.
- Audio Profiles support EQ, dynamics, stereo shaping, reverb, presets, local AutoEQ import, and route assignment when the `NAudio DSP` engine is selected.

[Back to Index](#index)

---

## Before You Connect

Cirque Desktop needs a reachable Navidrome or compatible Subsonic API server before it can show your music.

### How to use it

1. Confirm your Navidrome server is already running.
2. Gather the server address, port, protocol, username, and password.
3. Decide whether the connection is local, VPN/Tailscale, public HTTPS domain, or custom.
4. Test the address in a normal web browser first if you are unsure.

### Notes

- Typical local Navidrome setups use `http` on port `4533`.
- Typical reverse-proxy setups use `https` on port `443`.
- You can paste a full URL into the address field and Cirque will split it into address, port, and protocol when possible.
- Windows desktop connectivity depends on the active network route, local firewall rules, and server reachability.

### If something is wrong

- If the server does not load in your browser, fix that first before troubleshooting Cirque.
- If you use Tailscale or another VPN, connect it before testing the profile.
- If the address works in a browser but not in Cirque, check the saved port, protocol, and password.

[Back to Index](#index)

---

## First Run Setup

First Run Setup appears when Cirque Desktop has no saved server profile.

### How to use it

1. Open Cirque Desktop.
2. Choose the connection type.
3. Enter the server address.
4. Confirm the port.
5. Choose `http` or `https`.
6. Enter your username.
7. Enter your password.
8. Click `Test Connection`.
9. Read the success or error result.
10. Click `Test and Save` or `Save Profile` when the connection works.

### Notes

- Desktop uses explicit connection types and saved profiles for long-term connection management.
- Auto-detect is available for local setups and fills the editor only. It does not save or switch profiles until you confirm.
- The same `Settings > Connection` page is also the long-term connection management surface after first run.

### If something is wrong

- If test fails, confirm the same address opens in a browser on the same Windows machine.
- If test succeeds but nothing loads later, re-open the profile and confirm you saved the correct password.
- If the server changed address, port, or protocol, update those values before saving again.

[Back to Index](#index)

---

## Connection Types

Connection type tells Cirque Desktop how to treat the address you enter and which saved profile should be preferred during automation.

### How to use it

1. Open `Settings`.
2. Click `Connection`.
3. Choose one of the connection types:
   - `Local / LAN`
   - `Tailscale / VPN`
   - `Domain / HTTPS`
   - `Custom`
4. Enter the address, port, protocol, username, and password for that profile.
5. Click `Test Connection`.
6. Save the profile when it succeeds.

### Notes

- `Local / LAN` is for a server on the same network as the Windows PC.
- `Tailscale / VPN` is for private mesh or VPN routes such as Tailscale, WireGuard, or MagicDNS.
- `Domain / HTTPS` is for public domain or reverse-proxy access, usually on port `443`.
- `Custom` exists for unusual cases that do not match the standard patterns.
- You can keep multiple saved profiles and let automation choose the first reachable one in this order:
  1. `Local / LAN`
  2. `Tailscale / VPN`
  3. `Domain / HTTPS`
  4. `Custom`

### If something is wrong

- If `Local / LAN` auto-detect does not find anything, enter the address manually.
- If a VPN profile works only sometimes, confirm the VPN is fully connected before running connection automation.
- If a public domain works in a browser but not in Cirque, verify the profile is saved as `https` and the correct public port.

[Back to Index](#index)

---

## Settings And Saved Connections

Settings is organised into focused pages so you can find what you need quickly. Connection is where you add and manage server profiles. The other pages cover playback quality, offline use, display, Pulse, audio profiles, support, and diagnostics.

### How to use it

1. Open `Settings`.
2. Click `Connection` to add, test, save, load, update, or delete server profiles.
3. Click `Playback` to change streaming mode, crossfade, manual skip behavior, and playback engine.
4. Click `Offline & Downloads` to manage Offline Mode, network policy, storage limit, repair actions, and download location.
5. Click `Display` to manage theme, accent color, navigation strip position, chip visibility, sidebar width, and artwork cache.
6. Click `Pulse` to refresh or review recap behavior when the plugin is installed.
7. Click `Audio Profiles` to create, assign, import, and compare listening profiles.
8. Click `Genre Groups` to merge raw genres into cleaner local display groups.
9. Click `About & Support` to open diagnostics, release notes, support tools, and donation options.

### Notes

- Saved profiles remain available across restarts.
- Deleting a saved profile also removes its protected stored credential.
- Automation is opt-in. It does not switch profiles unless you enable it.
- Offline fallback is separate from connection automation and only triggers if you enabled that behavior.
- Navigation strip position, sidebar width, chip visibility, Offline Mode, diagnostics verbosity, and other user preferences persist across restart.

### If something is wrong

- If no saved profile appears, go back to `Settings > Connection` and save one explicitly.
- If you changed your Navidrome password, re-enter the new password in the profile and save again.
- If automation chose the wrong profile, review the saved types and run `Run Automation Now` again after fixing them.

[Back to Index](#index)

---

## Display And Themes

Display controls the visual look and layout of Cirque Desktop.

### How to use it

1. Open `Settings`.
2. Click `Display`.
3. Choose the theme mode:
   - `Always Dark`
   - `Always Light`
   - `Follow Windows`
4. Choose an accent preset or set a custom hue.
5. Move the navigation strip to the `Left`, `Right`, `Top`, or `Bottom`.
6. Show or hide Home shortcut chips, Library chips, and Downloads filter chips.
7. Resize the left navigation panel if you want more or less room, then leave it where you want it.
8. Review `Artwork Cache` and refresh or clear it if needed.

### Notes

- Theme and accent changes apply immediately.
- Navigation strip position changes apply immediately.
- Sidebar width is restored automatically when the app reopens.
- At least one Home shortcut chip and one Downloads filter chip remain enabled so those screens stay usable.
- Clearing the artwork cache does not delete any music. It only removes locally cached artwork files.

### If something is wrong

- If a theme change does not look right, switch away and back again to force a visible comparison.
- If artwork seems stale or mismatched, clear the artwork cache and reopen the affected screen.
- If the navigation rail is on the top or bottom, the compact server-health indicator is hidden to preserve space.

[Back to Index](#index)

---

## Privacy And Licenses

Cirque Desktop does not include advertising or third-party analytics. It connects only to the server you configure and stores its working data locally on your Windows device.

### How to use it

1. Open `Settings`.
2. Click `About & Support`.
3. Read the privacy and support information there.

### Notes

- Cirque stores connection profiles, queue state, recent searches, download state, audio profile settings, and other app preferences locally.
- Protected credentials are stored locally for the saved profiles you create.
- Diagnostics remain local unless you explicitly export a support bundle.
- Donation checkout happens in Stripe-hosted pages in your normal browser, not inside Cirque.

### If something is wrong

- If you plan to share a support bundle, review it before sending it anywhere.
- If you want to clear local support status or cached artwork, use the explicit settings actions instead of deleting files manually.

[Back to Index](#index)

---

## Pulse - Quick Start

Pulse is the optional listening recap feature backed by the Navidrome Pulse plugin.

### How to use it

1. Install and enable the Navidrome Pulse plugin on your server.
2. Open `Settings`.
3. Click `Pulse`.
4. Enable the recap periods you want Cirque to check.
5. Open the `Pulse` page from navigation.
6. Click `Refresh`.
7. Open `Overview` or `Story` mode when recap data is available.

### Notes

- Pulse is optional. Normal browsing and playback do not depend on it.
- Navigating to Pulse opens directly on the `Overview` dashboard by default.
- Home can show a Pulse card when recap data is available.
- Story mode features a complete 13-slide recap reel with dedicated visual histograms for Listening Persona traits (5-axis radar chart + 5 trait progress bars) and Repeat Obsession timelines (daily frequency spike chart + 3D spinning vinyl record animation).
- Story mode uses bottom detail cards for habit metrics and track stats, eliminating internal panel scrollbars.
- Weekly, monthly, and yearly behavior depends on the plugin having already produced data.
- When the active server and Pulse plugin support playback attribution, Pulse can also show `Where You Listened`, `Playback Origins`, `Playback Modes`, `Source By Content`, and `Source x Origin Matrix` sections using friendly labels such as `Windows Desktop`, `Phone`, `Android Auto`, `Album`, `Playlist`, `Search`, `Smart Mix`, `Queue`, `Downloaded`, and `Streamed`.

### If something is wrong

- If Pulse is unavailable, confirm the plugin is installed and the server is reachable.
- If no recap appears yet, the plugin may still be collecting enough listening data.

[Back to Index](#index)

---

## Pulse

Pulse shows plugin-backed weekly, monthly, and yearly listening recaps.

### How to use it

1. Open `Pulse` from the navigation strip.
2. Choose `Weekly`, `Monthly`, or `Yearly`.
3. Click `Refresh`.
4. Use `Overview` for the full recap.
5. Use `Story` for simplified card-style reading.

### Notes

- Cirque can show summary totals, top artists, top tracks, top genres, plugin-provided listening-shape metrics, and source-attribution sections when the plugin emits them.
- `Overview` opens by default for instant access to metrics, period filters, and social sharing.
- `Story` mode presents full 13-slide recap chapters with dedicated radar and frequency histogram visualizers on slides 12 and 13.
- `Where You Listened` shows overall source-tagged playback breakdown.
- `Source By Content` shows which source led different content types, such as music or podcasts, when the plugin provides those details.
- The Home card can be dismissed without removing the recap itself.
- Pulse system playlists remain hidden from the normal playlist library.

### If something is wrong

- If `Refresh` reports a connection problem, test the active saved profile in `Settings > Connection`.
- If Pulse content appears out of date, refresh it again after the plugin finishes its next server-side run.

[Back to Index](#index)

---

## Audio Profiles - Quick Start

If you have never used EQ or audio processing before, start here. The goal is to get one working profile on desktop in a few minutes, then adjust the details later.

### How to use it

1. Open `Settings`.
2. Click `Playback`.
3. Change `Playback Engine` to `NAudio DSP`.
4. Restart Cirque Desktop.
5. Open `Settings` again.
6. Click `Audio Profiles`.
7. Click `New`.
8. Enter a profile name.
9. Enable the profile.
10. Click `Assign Current Route` if you want the profile tied to the current Windows output device.
11. Start with one of these:
    - built-in preset
    - local AutoEQ import
    - small manual EQ adjustment
12. Play music while adjusting the controls.
13. Click `Save Profile` when the profile sounds right.

### Notes

- `Windows MediaPlayer` remains the recommended default desktop engine for stability, SMTC integration, and crossfade behavior.
- `NAudio DSP` is the advanced optional engine used for the full Audio Profiles DSP path.
- Slider changes preview immediately while playback is running. Saving persists them.

### If something is wrong

- If profile changes do nothing, confirm you restarted after selecting `NAudio DSP`.
- If the wrong profile applied, open that profile and check its route assignments.
- If you want a simple starting point, use a preset or local AutoEQ import instead of building a curve manually.

[Back to Index](#index)

---

## Audio Profiles - Overview And Routing

Audio Profiles are named listening profiles that can apply automatically based on the active Windows output route.

### How to use it

1. Open `Settings`.
2. Click `Audio Profiles`.
3. Select or create a profile.
4. Adjust the processing tabs you want to use.
5. Click `Refresh Route` to read the current Windows output.
6. Click `Assign Current Route` to bind the profile to that route.
7. Optionally mark another profile as the default fallback.
8. Save the profile.

### Notes

- Desktop route classification now separates speaker, wired/headset, generic Bluetooth, named Bluetooth devices, HDMI/display audio, and USB-style external outputs using Windows device metadata and heuristics.
- Matching order is:
  1. exact Bluetooth route match
  2. generic Bluetooth match
  3. wired/headset match
  4. speaker match
  5. selected active profile
  6. default profile
  7. first enabled profile
- The profile editor is split into focused areas so you can edit the current profile directly instead of recreating it.

### If something is wrong

- If the wrong profile keeps applying, remove the incorrect route assignment and save again.
- If Bluetooth route matching is too broad, use a specific Bluetooth name assignment instead of generic Bluetooth.
- If a profile sounds right but does not persist, confirm you clicked `Save Profile` after testing.

[Back to Index](#index)

---

## Audio Profiles - Parametric EQ

EQ changes tonal balance by boosting or cutting specific frequency bands.

### How to use it

1. Open `Settings > Audio Profiles`.
2. Select the profile you want to edit.
3. Open the EQ section.
4. Adjust the gain slider for each band you want to change.
5. Leave bands you do not need at `0.0 dB`.
6. Use `Preamp / Output Trim` if the overall profile needs more or less level.
7. Use `Reset EQ` if you want to return the EQ section to flat.

### Notes

- Desktop currently exposes a 10-band EQ layout for the guarded DSP engine.
- Small changes are usually better than extreme changes.
- If you apply several positive boosts, lower preamp or enable limiter protection to avoid clipping.

### If something is wrong

- If the sound becomes harsh or distorted, reduce high-frequency boosts and lower preamp.
- If the sound becomes muddy, reduce heavy low-mid boosts before adding more treble.

[Back to Index](#index)

---

## Audio Profiles - Dynamic EQ

Dynamic EQ changes how much a band is boosted or cut only when the signal in that range becomes strong enough.

### How to use it

1. Open `Settings > Audio Profiles`.
2. Select a band you want to make dynamic.
3. Turn on `Dynamic`.
4. Adjust `Threshold`.
5. Adjust `Ratio`.
6. Play familiar music and compare with `A/B Compare`.

### Notes

- Dynamic EQ is useful when you want a band to react only on louder content.
- Threshold controls when the dynamic action starts.
- Ratio controls how strongly the dynamic action responds after the threshold is crossed.
- Desktop now shows threshold and ratio in separate full-width rows so they are easier to adjust accurately.

### If something is wrong

- If you hear no change, lower the threshold so the band reacts more often.
- If the effect feels too aggressive, reduce the ratio.

[Back to Index](#index)

---

## Audio Profiles - Gate And Compressor

Gate and compressor control dynamics rather than tone.

### How to use it

1. Open `Settings > Audio Profiles`.
2. Open the Dynamics section.
3. Enable the gate only if you need to suppress low-level noise or hiss.
4. Enable the compressor if you want loud sections tamed and quieter sections more consistent.
5. Adjust the controls while music is playing.
6. Compare with `A/B Compare`.

### Notes

- Gate is usually a specialist tool. Most users will leave it off.
- Compressor is more broadly useful for leveling playback between tracks or listening late at night.
- Strong compression can reduce impact and openness if overused.

### If something is wrong

- If playback sounds flattened or lifeless, reduce compression.
- If quiet detail disappears, the gate may be set too aggressively.

[Back to Index](#index)

---

## Audio Profiles - Exciter Width And Crossfeed

These tools shape presence and stereo presentation.

### How to use it

1. Open `Settings > Audio Profiles`.
2. Open the shaping section.
3. Increase `Exciter` slightly if you want more perceived sparkle or edge.
4. Adjust `Stereo Width` if you want a wider or narrower presentation.
5. Use `Crossfeed` mainly for headphone listening if hard left/right separation feels unnatural.
6. Compare with `A/B Compare`.

### Notes

- Small adjustments usually work better than extreme settings.
- Width and crossfeed affect how the stereo field feels, not just frequency balance.
- Crossfeed is often most useful with older hard-panned recordings on headphones.

### If something is wrong

- If the sound becomes fatiguing, reduce exciter first.
- If the stereo image becomes vague, reduce width or crossfeed.

[Back to Index](#index)

---

## Audio Profiles - Convolution Reverb

Desktop supports a guarded reverb stage with wet mix and optional impulse-response file selection.

### How to use it

1. Open `Settings > Audio Profiles`.
2. Select the profile you want to edit.
3. Open the reverb section.
4. Enable reverb.
5. Adjust `Wet Mix`.
6. Optionally choose an impulse-response file.
7. If you do not select a file, use the built-in small-room fallback.
8. Compare the result with `A/B Compare`.

### Notes

- Reverb is easy to overdo. Start small.
- The built-in fallback is intended as a quick test path when you do not yet have your own IR files.
- Desktop does not implement room-measurement capture or auto-generated room correction at this stage.

### If something is wrong

- If the result feels washed out, lower wet mix.
- If selecting a file has no effect, confirm the profile is active and `NAudio DSP` is the selected playback engine.

[Back to Index](#index)

---

## Audio Profiles - Presets And AutoEQ

Desktop supports built-in presets, local AutoEQ text import, and local AutoEQ repository browsing.

### How to use it

1. Open `Settings > Audio Profiles`.
2. Use a built-in preset if you want a quick starting shape.
3. Use `Import AutoEQ` if you already have an AutoEQ-style file.
4. Use `Choose Folder` in the local AutoEQ repository area if you want to browse many local preset files.
5. Filter the list if the folder contains many presets.
6. Import the selected preset into a new profile.
7. Fine-tune it and save.

### Notes

- Built-in starting shapes include options such as `Flat`, `Bass Lift`, `Vocal Focus`, `Late Night`, `Bright Detail`, and `Warm Speakers`.
- AutoEQ import maps the file onto desktop's 10-band EQ layout and imports preamp when present.
- Desktop supports local repository browsing only. Online repository browsing is not part of the current parity target.

### If something is wrong

- If an imported preset sounds extreme, reduce preamp and compare against flat.
- If the file does not import cleanly, try a standard AutoEQ text export or a simpler Equalizer APO-style file.

[Back to Index](#index)

---

## Offline Mode

Offline Mode switches library browsing to local downloaded music instead of the live server library.

### How to use it

1. Open `Settings`.
2. Click `Offline & Downloads`.
3. Turn `Offline Mode` on.
4. Open `Library`.
5. Use the Downloads-focused offline library.
6. Turn `Offline Mode` off when you want to browse the live server again.

### Notes

- Offline Mode is saved across restart on desktop.
- It does not move files. It changes which library surface Cirque shows.
- Home may show an offline state when Offline Mode is active.

### If something is wrong

- If only Downloads appears and you expected the live server, turn Offline Mode off.
- If a downloaded album is missing offline, confirm the download actually completed first.

[Back to Index](#index)

---

## Home

Home is the main landing screen for shelves, quick actions, recently played, and optional Pulse recap entry points.

### How to use it

1. Open `Home`.
2. Use `Quick Actions` to jump to `Library`, `Search`, `Offline Downloads`, or `Smart Mix Builder`.
3. Open items directly by clicking their cards.
4. Drag or click-scroll horizontal shelves with the mouse.
5. Use `Recently Played` to resume or reopen recent listening.
6. Use the `Refresh` button to reload the shelves.

### Notes

- Home shelves are horizontal and intentionally hide visible scroll bars for a cleaner desktop presentation.
- Mouse wheel input is reserved for vertical page scrolling. Horizontal shelf movement uses click-drag or direct horizontal interactions.
- Artwork is cached locally for faster shelf loading.
- The right-hand context panel was removed; item cards now open their actual detail screens directly.

### If something is wrong

- If shelves do not load, test the active saved connection in `Settings > Connection`.
- If items click but nothing opens, refresh Home and confirm the connection is still active.
- If artwork is missing repeatedly, refresh or clear the artwork cache in Display settings.

[Back to Index](#index)

---

## Library Albums

Library Albums shows all albums available from the current live server library or from offline downloads when Offline Mode is enabled.

### How to use it

1. Open `Library`.
2. Click `Albums`.
3. Switch between `Grid` and `List` if you want a different layout.
4. Use the filter box to narrow the results.
5. Click an album card to open the album detail page.
6. Right-click the album for album actions.

### Notes

- Album cards are direct navigation targets now. You do not need a separate open button.
- Favorite state is shown in relevant album surfaces when the album is already starred.
- Album artwork is cached locally after first load.

### If something is wrong

- If the filter returns nothing, clear it and confirm albums exist in Navidrome.
- If cards look stale, refresh the library or clear the artwork cache.

[Back to Index](#index)

---

## Library Artists

Library Artists shows all artists from the active library.

### How to use it

1. Open `Library`.
2. Click `Artists`.
3. Switch between `Grid` and `List` if you prefer.
4. Use the filter box to narrow the results.
5. Click an artist card to open Artist detail.
6. Use the artist page to browse albums, tracks, similar artists, or artist-based Smart Mix entry points.

### Notes

- Artist cards are direct navigation targets.
- Artist detail includes the artist mix entry point.
- Some artist metadata depends on Navidrome-side integrations such as Last.fm-backed content.

### If something is wrong

- If similar artists or about text are missing, confirm the server-side integration exists.
- If no artists appear, test the connection and refresh the library.

[Back to Index](#index)

---

## Library Songs

Library Songs shows tracks from the live library or offline library, depending on the current mode.

### How to use it

1. Open `Library`.
2. Click `Songs`.
3. Use the filter box to narrow the song list.
4. Click a song row or card to start playback or open the relevant context action path.
5. Right-click a song for track actions such as favorite, playlist operations, download, or remove from playlist when applicable.

### Notes

- Song rows can use album artwork where available so songs do not feel visually empty.
- Context actions differ slightly depending on whether the song is in a normal library surface, playlist surface, or downloads surface.

### If something is wrong

- If a song plays but no metadata appears, check whether Navidrome itself has the track metadata.
- If the wrong album art appears, clear artwork cache and reopen the list.

[Back to Index](#index)

---

## Library Genres

Genres let you browse or mix music by genre, including optional local Genre Groups.

### How to use it

1. Open `Library`.
2. Click `Genres`.
3. Use the filter box to narrow the list.
4. Click a genre to browse that genre.
5. Use `Genre Mix` from the card or context menu to open Smart Mix with that genre prefilled.
6. Open `Settings > Genre Groups` if you want to merge several raw genres into one display label.

### Notes

- Genre Groups are a Cirque-only presentation layer. They do not retag your source library.
- Smart Mix expands a grouped genre back to all mapped raw genres when building the mix.

### If something is wrong

- If the raw genre list is empty in settings, use `Load Genres`.
- If there are too many genres to scan manually, use the genre search box in `Genre Groups`.

[Back to Index](#index)

---

## Library AI Tags And My Tags

AI Tags and My Tags are optional library sections backed by newer Navidrome builds. Cirque Desktop hides these chips entirely when the active server does not expose the corresponding feature.

### How to use it

1. Open Library.
2. Click AI Tags or My Tags when those chips are visible.
3. For AI Tags, open a category such as Genre, Language, or Mood first, then choose a tag.
4. For My Tags, open a tag directly.
5. Use Prev and Next for large tagged-song result sets.
6. Review the range summary at the top of the page, for example Showing 101-200 of 512 songs for alternative.
7. Use the Back action to step from songs back to the selected tag list or AI category list.

### Notes

- AI Tags and My Tags only appear when the connected server reports support for them.
- Large tagged-song results are paged so the desktop app does not try to render every matching song at once.
- If the server does not provide a true total for a paged section, Cirque shows a conservative range such as Showing 1-24 of 24+ albums rather than inventing an exact total.
- Tagged-song rows support the same play, favorite, and add-to-playlist actions used in the main Songs section.

### If something is wrong

- If AI Tags or My Tags are missing, confirm the active Navidrome build actually supports those endpoints and that the feature is enabled server-side.
- If the chip is visible but a tag list is empty, refresh the library and confirm the same tags appear in the server web client.
- If the first page loads but paging looks stuck, confirm whether the summary range changes after clicking Next.

[Back to Index](#index)

---
## Library Folders

Library Folders appears only when the active server exposes physical folder browsing. It lets you browse folder roots, step into subfolders one level at a time, play visible tracks from the current folder level, and download either the whole current folder branch or only selected child folders.

### How to use it

1. Open `Folders` when it is visible in the left navigation.
2. Click `Open` on a folder row to step into that folder.
3. Use `Back To Folder` to move up one level.
4. Use `Play Visible`, `Shuffle Visible`, or `Add Visible` when the current level contains tracks.
5. Use `Download ZIP` to save the current folder branch as one ZIP file.
6. On folder-heavy levels such as an artist directory full of album folders, tick only the folders you want and use `Download Selected`.

### Notes

- Desktop currently mirrors the Android first-pass folder scope: Subsonic-only browsing, one level at a time, with no native-REST recursive queue actions yet.
- The folder list can contain both subfolders and tracks in one mixed view.
- `Download Selected` saves one ZIP per checked folder into the destination folder you choose.
- `Download ZIP` saves the entire currently open folder branch, which may be much broader than one album if you are still at an artist or library level.
- Unsupported servers hide `Folders` completely instead of showing a dead screen.

### If something is wrong

- If `Folders` is missing, confirm the connected Navidrome build actually supports physical folder browsing.
- If `Open` does nothing, refresh the page and confirm the same folder opens in the server web client.
- If you only want a few album folders, use the checkboxes and `Download Selected` instead of `Download ZIP`.
- If a folder opens but no items appear, confirm the server has indexed content in that physical folder and that the current user can see it.

[Back to Index](#index)

---

## Library Playlists

Playlists shows server playlists and lets you open, play, rename, download, sync, or delete them.

### How to use it

1. Open `Library`.
2. Click `Playlists`.
3. Click a playlist to open playlist detail.
4. Use playlist actions such as:
   - `Play`
   - `Rename`
   - `Download`
   - `Enable Smart Sync`
   - `Delete`
5. Use track-level actions inside the playlist to play, favorite, add to playlist, or remove from the current playlist.

### Notes

- Playlist track action buttons were aligned for consistent desktop layout.
- Smart Sync for playlists focuses on queuing missing or failed tracks rather than acting as a full scheduled sync engine.

### If something is wrong

- If rename or delete fails, confirm the server is reachable and the profile credentials are still valid.
- If download fails for only some tracks, use the repair/retry tools in Downloads settings.

[Back to Index](#index)

---

## Starring And Favorites

Favorites is the combined starred content surface for albums, artists, and songs.

### How to use it

1. Open `Library`.
2. Click `Favorites`.
3. Choose the area you want to view:
   - `Albums`
   - `Artists`
   - `Songs`
4. Choose `List` or `Grid` where available.
5. Use the remove-from-favorites action to unstar items directly from the favorites surface.

### Notes

- Favorite state is shown on album detail and other relevant surfaces when an item is already starred.
- Favorites Mix is available as a Smart Mix entry point.

### If something is wrong

- If a star action has no visible effect, confirm the server is reachable and the profile is signed in.
- If favorites counts look stale, refresh the library or reopen the page after the star change completes.

[Back to Index](#index)

---

## Library Downloads

Library Downloads shows everything saved locally for offline listening.

### How to use it

1. Open `Library`.
2. Click `Downloads`.
3. Use the filter chips to narrow by status or type.
4. Switch between `List` and `Grid` where supported.
5. Open downloaded items directly from the list.
6. Use repair actions if downloads are incomplete or missing.

### Notes

- Downloaded music can be played locally without reaching the server.
- Desktop tracks download progress with byte-based progress when the server provides size information.
- If a file goes missing from disk but the manifest entry still exists, repair tools can recover or clean it up.

### If something is wrong

- If Downloads is empty, you need to download something first.
- If an item is marked complete but the file is gone, use `Retry Missing Files` or `Remove Orphan Entries`.

[Back to Index](#index)

---

## Search

Search finds artists, albums, and songs across the current server library.

### How to use it

1. Open `Search`.
2. Enter a search term.
3. Review grouped results for artists, albums, and songs.
4. Click a result to open it or start playback, depending on the item type and action.

### Notes

- Search results use a clear information hierarchy: artwork, main title, secondary metadata, and cleaner spacing.
- Search uses the active connection profile and current server library.

### If something is wrong

- If all searches return nothing, confirm the connection is active and the server library contains the expected content.
- If some artwork is missing in results, refresh or clear artwork cache.

[Back to Index](#index)

---

## Album Detail And Starting Playback

Album detail is the main launch point for album playback, downloads, favorites, playlist actions, and smart sync.

### How to use it

1. Open any album from Home, Search, Library, Favorites, or another surface.
2. Review artwork, artist, year, and track list.
3. Click `Play Album` to start the full album.
4. Use album actions such as:
   - `Favorite Album`
   - `Add Album To Playlist`
   - `Download Album`
   - `Enable Smart Sync`
5. Use track-level actions for favorite, add to playlist, and remove from playlist when applicable.

### Notes

- Album playback now queues the full album instead of playing only the first track.
- Favorite state is shown on the album page if the album is already starred.
- Clicking the album itself opens album detail directly; the old side panel workflow was removed.

### If something is wrong

- If only one track plays, check whether the queue was populated correctly and confirm the track list exists on the album page.
- If track streaming errors mention server-side file paths or unsupported responses, confirm the Navidrome server can stream the file through its own web interface too.

[Back to Index](#index)

---

## Mini-Player

The mini-player is the persistent compact playback bar.

### How to use it

1. Start playback.
2. Use the mini-player controls for play, pause, next, previous, seek, and open-now-playing.
3. Click the resume/play control to continue playback from pause.

### Notes

- Resume behavior was fixed so the Home resume action and mini-player transport use the actual playback state correctly.
- The mini-player stays available while you move between screens.

### If something is wrong

- If the mini-player shows a track but playback does not resume, reopen the queue and confirm the current item is still present.
- If metadata updates lag during heavy crossfade transitions, audio is usually still correct even if the Windows media overlay trails briefly.

[Back to Index](#index)

---

## Playing Screen

Playing is the full-screen playback surface for transport, queue context, and active track details.

### How to use it

1. Start playback.
2. Open `Now Playing`.
3. Use the full transport controls.
4. Review current track, album, artist, artwork, and queue controls.
5. Use favorite, queue, and navigation actions from the playing context.

### Notes

- The Playing screen is the main place to review the active queue position and playback state.
- Crossfade and SMTC behavior are described separately in the playback sections below.

### If something is wrong

- If the Playing screen looks out of sync with the queue, reopen the queue after the current transition completes.
- If the progress bar seems momentarily wrong during crossfade, that is the known SMTC progress limitation rather than an audio failure.

[Back to Index](#index)

---

## Queue Shuffle And Repeat

Queue controls let you inspect, reorder, and continue the current listening session.

### How to use it

1. Start playback from an album, playlist, song, favorite, or Smart Mix.
2. Open `Now Playing`.
3. Open the queue.
4. Reorder or inspect items as needed.
5. Toggle `Shuffle` or `Repeat`.
6. Continue playback from the queue.

### Notes

- Queue state is persisted locally and restored on restart when the app closes normally.
- Playback actions from albums, playlists, and Smart Mixes feed into the same queue system.

### If something is wrong

- If the queue disappears after a crash or forced close, the last persisted save may have been skipped.
- If shuffle or repeat looks wrong, toggle it off and on once to confirm the visible state matches the playback state.

[Back to Index](#index)

---

## Streaming Quality

Streaming mode controls what Cirque asks the server to send.

### How to use it

1. Open `Settings`.
2. Click `Playback`.
3. Choose either:
   - `Original`
   - `Transcode MP3`
4. Test playback again on the same track if you are troubleshooting.

### Notes

- `Original` is the default and usually the best choice when your server and network are healthy.
- `Transcode MP3` is useful when the original format fails or the network is weaker.
- Desktop crossfade uses two overlapping streams with equal-power fades.
- Manual skip behavior can remain instant or use fade-in, depending on the playback setting.

### If something is wrong

- If some formats fail in `Original`, switch to `Transcode MP3` and test again.
- If crossfade sounds wrong after seeking manually, remember that manual seek cancels any in-progress fade state and returns playback to normal.

[Back to Index](#index)

---

## Background Playback And System Controls

Cirque Desktop integrates with Windows System Media Transport Controls.

### How to use it

1. Start playback in Cirque.
2. Use your keyboard media keys, lock screen controls, taskbar thumbnail controls, or Windows media overlay.
3. Confirm those controls affect Cirque playback even when the window is not focused.

### Notes

- Windows media keys, taskbar thumbnail controls, and lock screen media integration are supported.
- The Windows overlay can show track title, artist, album, and artwork.
- `Windows MediaPlayer` remains the recommended desktop default because its Windows integration is the most stable overall.

### If something is wrong

- If media keys do not affect Cirque, another media app may currently own the active Windows media session.
- If artwork is missing from the overlay, confirm the server actually provided artwork for the track.

[Back to Index](#index)

---

## Listening History Sync

Cirque Desktop updates Navidrome listening history during normal playback and also survives offline sessions.

### How to use it

1. Play a track normally.
2. Let it pass the listening threshold.
3. Keep using Cirque normally.
4. Reconnect later if you listened offline or the server was unavailable.

### Notes

- Cirque sends a `Now Playing` update when a track starts.
- It queues a listening-history submission after the track passes roughly half its duration.
- Failed or offline scrobbles are stored locally and retried later.
- Desktop now tags normal music scrobbles with `nd_source=windows_desktop` when the server build understands that optional field.
- Remote podcast episode playback also includes the same `nd_source=windows_desktop` hint, while local/offline files do not.
- Saved queue and resume state preserve the playback source so restored playback can still scrobble with the correct source later.
- This is local device queueing for Navidrome listening history, not external Last.fm or ListenBrainz integration.

### If something is wrong

- If Navidrome `Recently Played` is missing tracks, check diagnostics for scrobble queue or flush failures.
- If you changed profiles or servers before pending history flushed, the old pending entries may not be accepted by the new active server.

[Back to Index](#index)

---

## Bluetooth And Windows Audio Outputs

Desktop audio routing depends on Windows output devices rather than a mobile Bluetooth stack.

### How to use it

1. Connect or switch the Windows output you want to use.
2. Open `Settings > Audio Profiles`.
3. Click `Refresh Route`.
4. Review the detected route.
5. Assign it to a profile if needed.

### Notes

- Desktop route detection now uses Windows output metadata and heuristics to classify Bluetooth, USB DAC or interface devices, HDMI/display outputs, wired outputs, and speakers.
- Windows itself still controls the underlying codec, buffer path, and output selection.

### If something is wrong

- If a device is classified too broadly, assign a specific route or Bluetooth name instead of relying on the generic type.
- If switching outputs does not change the assigned profile immediately, refresh the route manually once and save the corrected assignment.

[Back to Index](#index)

---

## Smart Mixes And Playlists

Smart Mixes build instant playable mixes from your library rules, and can also save the result as a server playlist.

### How to use it

1. Open one of the Smart Mix entry points:
   - `Home > Smart Mix Builder`
   - `Library > Genres > Genre Mix`
   - `Artist Detail > Artist Mix`
   - `Library > Favorites > Favorites Mix`
2. Choose mix size such as `25`, `50`, or `100`.
3. Add genre, artist, favorites, recently-added, or avoid-repeats rules as needed.
4. Choose:
   - `Play Now`
   - `Add To Queue`
   - `Save As Playlist`

### Notes

- All Smart Mix entry points feed into the same builder with the relevant filters prefilled.
- Genre Groups automatically expand back to the mapped raw genres when used inside a mix.
- Duplicates are removed automatically where possible.

### If something is wrong

- If a mix seems empty, confirm the chosen filters actually match content on the current server.
- If saving the mix as a playlist fails, confirm the server is reachable and the profile credentials are valid.

[Back to Index](#index)

---

## Download Network And Storage Settings

Offline and Downloads controls how Cirque Desktop downloads music and how much local storage it may use.

### How to use it

1. Open `Settings`.
2. Click `Offline & Downloads`.
3. Choose the network policy:
   - `Wi-Fi only`
   - `Wi-Fi and metered`
4. Review or change the download folder.
5. Set the storage limit.
6. Use the repair tools if needed:
   - `Retry Failed`
   - `Retry Waiting`
   - `Retry Missing Files`
   - `Remove Orphan Entries`

### Notes

- `Wi-Fi only` is enforced on desktop using Windows network-cost information.
- Desktop enforces the storage limit both before queueing and again during transfer as a second guard.
- A recommended storage limit is suggested based on current free space.
- Storage breakdown can identify the largest local collections.

### If something is wrong

- If downloads are blocked, check whether the current network is metered and whether the policy allows it.
- If downloads stop because of storage, remove content or increase the storage limit.
- If completed entries exist without files, run `Retry Missing Files` or `Remove Orphan Entries`.

[Back to Index](#index)

---

## Keyboard Shortcuts

Desktop supports keyboard-driven navigation and playback.

### How to use it

1. Use `Tab` and `Shift+Tab` to move focus.
2. Use `Enter` or `Space` to activate the focused control.
3. Use standard playback keys where available on your keyboard.

### Notes

- Windows media keys integrate through SMTC, not only through focused in-app controls.
- Some shortcut behavior depends on which control currently has focus.

### If something is wrong

- If a key press does nothing, check whether focus is currently inside a text field.
- If media keys affect another app, make Cirque the active media app again by interacting with playback once.

[Back to Index](#index)

---

## System Tray

Cirque Desktop can remain available from the Windows notification area.

### How to use it

1. Minimize the app.
2. Use the tray icon to reopen or control playback.
3. Right-click the icon for tray actions.

### Notes

- Tray actions include play/pause, next track, open window, and exit.
- `Minimize to tray` can be enabled from `Settings > Display`.

### If something is wrong

- If you do not see the tray icon, check the Windows hidden-icons area.
- If minimizing still leaves the app in the taskbar, confirm `Minimize to tray` is enabled.

[Back to Index](#index)

---

## Support Cirque

Cirque is free to use. No features are locked behind donations. Support is optional and helps keep the project alive.

### How to use it

1. Open `Settings`.
2. Click `About & Support`.
3. Open `Support Cirque`.
4. Choose one of the Stripe-hosted options:
   - `Coffee - A$5`
   - `Lunch - A$10`
   - `Your choice`
5. Complete payment in your normal browser.

### Notes

- Cirque never collects or stores card details.
- Donation verification is a courtesy-only local thank-you state on this Windows device.
- Verified support uses a signed return token after the hosted Stripe success flow.
- Home can also show a normal `Support Cirque` reminder card after meaningful use: 14+ days since first meaningful playback, 7+ active-use days, and 20+ started tracks.
- `Not Now` hides that Home reminder for 60 days.
- `Don't Ask Again` only appears after the reminder has surfaced at least 3 times on this device.
- Features do not unlock or change after donating.

### If something is wrong

- If the Stripe page opens, the support link itself is working.
- If desktop does not show verified support afterward, the hosted verification endpoint or desktop public-key configuration may not yet be set up for that build.

[Back to Index](#index)

---

## Release Notes

Release Notes are intentionally separate from Help so this guide stays focused on everyday tasks rather than internal change history.

### How to use it

1. Open `Settings`.
2. Click `About & Support`.
3. Open `Release Notes`.

### Notes

- Help explains how to use the app.
- Release Notes explain what changed between versions.

[Back to Index](#index)

---

## Troubleshooting

Most problems on desktop fall into one of these groups: connection, playback, downloads, artwork, or local state.

### How to use it

1. Open `Settings > Connection` and test the active profile.
2. Confirm the same address works in a browser on the same PC.
3. If playback fails, switch between `Original` and `Transcode MP3`.
4. If only offline content appears, check `Offline Mode`.
5. If downloads are stuck, review the network policy, storage limit, and repair actions.
6. If the problem persists, open `Settings > About & Support > Diagnostics`.
7. Turn on verbose diagnostics only when you need deeper troubleshooting.
8. Reproduce the problem.
9. Export a support bundle if needed.

### Notes

- Desktop diagnostics now cover more migration, download, help-loading, and infrastructure failures than earlier builds.
- Artwork problems are often server-side metadata problems rather than Cirque rendering failures.
- Database migration now checks schema state explicitly instead of silently assuming column changes succeeded.

### If something is wrong

- Connection succeeds but content is missing: refresh the affected page and confirm the content exists in Navidrome itself.
- Playback stops after one track: confirm the queue contains more than one item and the server can stream the next track through its own web interface.
- Download retries never progress: confirm the current network policy allows the active Windows connection.
- The app fails on startup after an update: reopen it once more and then inspect diagnostics if the issue repeats.

[Back to Index](#index)

---

## Glossary

**Navidrome**  
An open-source self-hosted music server for your own library.

**Subsonic API**  
The API Cirque uses to talk to Navidrome and compatible servers.

**Reverse Proxy**  
A public-facing web server such as Caddy, Nginx, or Traefik that forwards external HTTPS traffic to Navidrome.

**Tailscale / VPN**  
A private network path used to reach your server securely without exposing it directly to the public internet.

**SMTC**  
Windows System Media Transport Controls: the Windows media overlay, hardware media key integration, taskbar media controls, and lock-screen media session.

**AutoEQ**  
A popular community format for headphone EQ correction presets.

**Impulse Response (IR)**  
A captured room, cabinet, or effect response file used by convolution reverb processing.

[Back to Index](#index)

---

## What Is Still Planned

Some items remain outside the current desktop parity target or are still planned for future work.

### Notes

- Lyrics are still planned.
- Track ratings are still planned.
- Optional external scrobbling such as Last.fm or ListenBrainz is still planned.
- Desktop playback attribution is already implemented for Navidrome-compatible server builds that support `nd_source`, `nd_origin`, and `nd_playback_mode` for music playback, with podcast playback remaining source-only by design.
- Folder browsing is already implemented for supported servers, but recursive whole-tree folder queue actions beyond the current visible level are still planned.
- Room-measurement capture and measurement-driven room correction are not part of the current desktop parity target.
- Online AutoEQ repository browsing is not part of the current desktop parity target.
- Full custom theme editing and theme import/export are still planned.
- Windows Jump List support is still planned.
- MSIX installer and update packaging are still planned.

[Back to Index](#index)




