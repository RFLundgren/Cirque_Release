# Cirque Desktop Release Notes

Recent fixes, behavior changes, and release-history notes for Cirque Desktop. This document is linked from Settings > About & Support so the main Help file can stay focused on day-to-day tasks.

## Recent Fixes And Changes

Issues that have been fixed in recent builds, newest first. Useful if you experienced a problem in an earlier version and want to confirm it has been addressed.

### 1.0.41

**Pulse default navigation changed to Overview**
Pulse navigation now opens directly on the Overview dashboard by default rather than Story mode, providing immediate access to your complete period recaps, charts, and detailed metrics.

**Pulse Story bottom card layout redesigned**
Listening Style and Repeat Favorite story slides now utilize the 3 bottom detail cards to display key habit breakdowns, badges, and track statistics. Internal card scrollbars and text truncation have been eliminated.

**Dedicated visual histograms added for Listening Persona and Repeat Obsession**
Slide 12 (Listening Style / Persona) now features a dedicated 5-Axis Radar Chart paired with 5 horizontal trait progress histograms (Exploration, Loyalty, Diversity, Intensity, Consistency). Slide 13 (Repeat Favorite / Obsession) features a vertical daily playback frequency histogram showing obsession listening spikes across the week alongside the 3D spinning vinyl record animation.

**Pulse hero panel un-nesting fix**
Fixed an issue where the right-side visual hero panels for Persona & Obsession (Panels 11 & 12) were nested inside the Podcast panel container, causing the right visual cards to be collapsed when podcasts were inactive. Both panels are now top-level hero panels.

### 1.0.40

**Pulse story recap expanded**
Pulse Story is no longer just a thin companion to Overview. Desktop story mode now carries fuller recap chapters for summary, listening time, sessions, source/origin context, top album, top track, listening style, repeat favorite, and a closing card so the story view feels complete on its own.

**Home support reminder added**
Desktop now mirrors Android's respectful support reminder approach. The Home screen can surface a normal Support Cirque card only after meaningful use has been reached, using on-device thresholds of 14+ days since first meaningful playback, 7+ active days, and 20+ started tracks. Not Now hides the card for 60 days, Don't Ask Again only appears from the third surfaced reminder onward, and verified support suppresses the card on that PC.
### 1.0.39

**Desktop folders moved from placeholder to real browser**
Desktop `Folders` is now a real Subsonic-backed folder browser instead of the earlier capability-gated placeholder page. Supported Navidrome builds can now show folder roots, step into subfolders one level at a time, render mixed folder/track rows from the current directory payload, and play visible tracks directly from the current folder view.

**Folder actions expanded for real-world browsing**
The desktop folder screen now supports `Play Visible`, `Shuffle Visible`, `Add Visible`, `Download ZIP` for the current folder branch, and `Download Selected` for checked folder rows such as a subset of album folders inside an artist directory. That means you no longer have to download an entire artist branch when you only want a few album folders.

### 1.0.38

**AI Tags and My Tags library sections added**
Desktop now surfaces optional `AI Tags` and `My Tags` chips in `Library` when the active Navidrome build exposes those server features. Unsupported or disabled servers hide those chips completely instead of showing empty placeholders.

**AI/My tag browsing, paging, and range summaries fixed**
Desktop can now drill into AI/My tag categories and tags, load tagged songs from newer Navidrome builds, and page large results instead of rendering the entire set at once. Library summaries now use clearer range copy such as `Showing 101-200 of 512 songs for alternative`, and mouse-wheel scrolling works correctly on the tag-song screens.

### 1.0.37

**Desktop source attribution added**
Cirque Desktop now sends `nd_source=windows_desktop` with standard music scrobbles and remote podcast stream requests when the active Navidrome build supports that optional hint. Pending/offline scrobbles preserve the source value locally, and restored queue playback keeps the source metadata so resumed listening still reports consistently.

**Pulse source cards added**
Pulse now parses `source_breakdown`, legacy `sources`, and `source_by_content_type` from plugin snapshots. When those fields are present, the Pulse overview and story surfaces can show `Where You Listened` and `Source By Content` sections using friendly labels such as `Windows Desktop`, `Phone`, and `Android Auto`. Older Pulse payloads continue to work and simply omit those sections.

### 1.0.36

**Verified Stripe donation return handling added**
Desktop no longer stops at opening outbound Stripe links. It now registers `cirque://` and `cirque-desktop://` donation return handlers, verifies a signed RS256 success token locally, and stores a courtesy-only verified support status on the device after a successful return. Invalid, expired, missing, or tampered tokens are rejected cleanly and never unlock or change features.

**Support status is now visible in Settings**
`Settings > About & Support > Support Cirque` now shows the current verified support status, the local return-handler status, and a `Clear Local Status` action for removing the stored courtesy flag from the current PC.

**Audio Profiles desktop engine policy clarified**
`Windows MediaPlayer` remains the recommended desktop default for stability, SMTC, and crossfade behavior. `NAudio DSP` is now positioned as the advanced optional engine for Audio Profiles sample-level DSP rather than a pending replacement for the default playback path.

**Windows route detection hardened**
Audio route classification now recognizes more common Windows output names for Bluetooth headphones, USB DACs/interfaces, wired outputs, HDMI/display audio, and speakers, improving automatic Audio Profile assignment on real-world device names.

### 1.0.35

**Connection automation and profile switching completed**
`Settings > Connection` now supports real multi-profile management instead of a single saved endpoint. Desktop can store Local/LAN, Tailscale/VPN, Domain/HTTPS, and Custom profiles, reuse protected credentials, show the active profile, and load or delete saved profiles directly from the settings page.

**Automatic profile selection added**
Desktop now has an opt-in `Automation Enabled` switch plus optional `Offline Fallback`. When enabled, desktop tests saved profiles in Local, VPN, Domain, then Custom order and switches to the first reachable profile. Automation and discovery decisions are logged to Diagnostics without writing passwords or tokens.

### 1.0.34

**Smart Mix entry-point parity completed**
Smart Mix is no longer just a Home-only builder. Desktop now exposes context-aware entry points for `Genre Mix` in `Library > Genres`, `Artist Mix` in `Artist Detail`, and `Favorites Mix` in `Library > Favorites`. Each path opens the same Smart Mix builder with the right filters pre-filled, so `Play Now`, `Add To Queue`, `Save As Playlist`, and `Genre Groups` expansion behave consistently everywhere.

**Download storage cap and repair actions added**
`Settings > Offline & Downloads` now enforces a configurable download storage limit in MB, shows a recommended default based on available free space, and surfaces the largest downloaded collections so it is clearer what is using disk space. Desktop also now exposes explicit repair actions for `Retry Failed`, `Retry Waiting`, `Retry Missing Files`, and `Remove Orphan Entries`, bringing the download recovery flow much closer to Android.

### 1.0.33

**Navidrome listening-history sync added**
Cirque now sends a `Now Playing` update when a track starts, queues a scrobble-worthy play after roughly 50% playback, and stores failed submissions locally when the server is offline or unreachable. Pending scrobbles flush in order when playback resumes later with a working connection, so downloaded/offline listening can still update Navidrome `Recently Played` after reconnecting.

### 1.0.32

**Audio Profiles DSP backend work started**
Audio Profiles now have a playback-engine boundary, a guarded NAudio DSP proof engine, Windows route capture, route-based profile resolution, and `Refresh Route` / `Assign Current Route` actions. The DSP chain now includes foundations for preamp, limiter, EQ filters, gate, compressor, stereo width, and crossfeed. The default playback engine remains the stable Windows MediaPlayer path until NAudio is validated against real Navidrome streams, formats, devices, seeking, track endings, SMTC, and crossfade behavior.

**Audio Profiles controls exposed**
The Audio Profiles editor now exposes configurable controls for gate, compressor, stereo width, and crossfeed. These settings save with the profile and are applied by the guarded NAudio DSP engine when launched with `CIRQUE_AUDIO_ENGINE=naudio`.

**Audio Profiles live preview fixed**
Audio Profile editor changes now preview immediately during playback instead of waiting for `Save Profile`. The page also shows which playback engine is active so it is clear when DSP sliders can affect sound. The default Windows MediaPlayer path only supports output trim; launch with `CIRQUE_AUDIO_ENGINE=naudio` to test sample-level DSP.

**Audio Profiles EQ controls added**
The Audio Profiles editor now includes a 10-band equalizer. Each band has enable/disable and gain controls, and changes preview immediately when the NAudio DSP engine is active.

**Audio Profiles live EQ crash fixed**
Changing EQ sliders during NAudio playback no longer crashes with `Collection was modified`. The DSP chain now swaps processing state atomically so the audio thread always reads a stable filter set while the UI updates profile settings.

**Audio Profiles harmonic exciter added**
The guarded NAudio DSP path now includes a harmonic exciter stage after the compressor. Settings > Audio Profiles exposes amount, frequency, and drive controls in the Presence / Stereo section.

**Audio Profiles Dynamic EQ added**
Each Equalizer row now has optional Dynamic processing with threshold and ratio controls. The guarded NAudio DSP path applies per-band gain reduction when a monitored band crosses its threshold, and the settings preview live when `CIRQUE_AUDIO_ENGINE=naudio` is active.

**Audio Profiles convolution/reverb added**
Settings > Audio Profiles now includes a guarded Convolution / Reverb section with enable, wet mix, and impulse-response file selection. The NAudio DSP path applies the selected response when available, or a built-in small room response when no file is selected.

**NAudio DSP validation setting added**
Settings > Playback now exposes a playback-engine choice. Use Windows MediaPlayer for the stable default path, or choose NAudio DSP and restart Cirque to validate Audio Profiles sample-level DSP without editing Visual Studio environment variables. The `CIRQUE_AUDIO_ENGINE=naudio` override still works for developer launches.

**Audio Profiles AutoEQ import added**
Settings > Audio Profiles now includes `Import AutoEQ`. It imports AutoEQ-style text files, carries `Preamp` when present, maps the imported response onto the desktop 10-band EQ layout, and creates a new editable Audio Profile.

**Audio Profiles presets and A/B compare added**
Settings > Audio Profiles now includes built-in presets, `Reset EQ`, `Reset Profile`, and an `A/B Compare` action that temporarily bypasses the current profile without changing the saved global bypass setting.

**Local AutoEQ repository browser added**
Settings > Audio Profiles now lets you choose a local AutoEQ folder, filter the available `.txt` and `.cfg` files, and import the selected preset directly into a new Audio Profile.

### 1.0.31

**Local server auto-detect foundation added**
`Settings > Connection` now has an `Auto-detect Server` action for Local/LAN setup. It scans common local Navidrome/Subsonic ports, optionally validates the current username/password, fills the connection editor with the best candidate, and records discovery activity in Diagnostics. It does not save or switch profiles automatically; click `Test Connection` and `Save Profile` when the detected endpoint is correct.

### 1.0.30

**Audio Profiles foundation added**
`Settings > Audio Profiles` now provides local profile persistence, create/edit/duplicate/delete, default profile selection, bypass, JSON import/export, and a first playback stage: preamp/output trim. The current Windows media backend applies that trim as player output gain; real parametric EQ, compressor, AutoEQ, convolution, and route assignment remain planned until the desktop playback engine supports sample-level DSP.

### 1.0.29

**Pulse Home card, Story mode, and parser coverage added**
Pulse now has a dismissible Home recap card when `Settings > Pulse > Show Pulse on Home` is enabled and a ready snapshot exists. The card opens the matching Pulse period and can be dismissed per snapshot. The Pulse page also has `Overview` and `Story` modes, so the same plugin data can be read either as detailed metrics or as simplified recap cards. The Pulse payload parser now has automated tests for ready, collecting, and invalid payload states.

### 1.0.28

**Pulse Desktop MVP added**
Cirque Desktop now has a Pulse screen and `Settings > Pulse` controls for weekly, monthly, and yearly recap periods. When the optional Navidrome Pulse plugin writes a `Pulse-Data` playlist, the desktop app can load the selected recap and show the summary, listening time, plays, top artists, top tracks, top genres, and listening-shape metrics that are present in the plugin payload. Pulse is optional and does not affect normal browsing, playback, playlists, or downloads.

### 1.0.27

**Genre Groups added for cleaner desktop browsing and Smart Mix filters**
`Settings > Genre Groups` now lets you map several raw Navidrome genres into one Cirque display genre, such as `Hip Hop` including `Hip Hop`, `Hip-Hop`, and `Rap`. The grouped display appears in `Library > Genres` and genre search results, while Smart Mix expands the group back to all mapped raw genres when it asks the server for tracks. This is an app-side view only; it does not change tags or Navidrome metadata.

### 1.0.26

**Changing the download folder now offers to move existing files**
Previously, picking a new download folder in `Settings > Offline & Downloads` would silently leave all downloaded files in the old location. The downloads list would still show them as completed but they would fail to play. Now, if there are completed files in the current folder, a dialog appears before the change is applied: "Move X files to the new location?" Choosing **Yes** moves every file and updates the database paths in one step. Choosing **No** applies the new folder path and leaves the files where they are (useful if you have already moved the folder manually). Choosing **Cancel** aborts the folder change entirely. Any files that cannot be moved are reported in a follow-up dialog; details go to Diagnostics.

### 1.0.25

**Manual skip now starts at full volume when crossfade is enabled**
With crossfade turned on, pressing Next or Previous used to fade the new track in from silence â€” the same path taken by automatic track-end transitions. The two cases are now separate. Manual skips (Next, Previous, clicking a queue row, or using media keys) start at full volume by default. The automatic crossfade path (triggered when the current track nears its end) still fades both streams simultaneously as before. The default can be changed in `Settings > Playback > Manual Skip`: choose **Instant (recommended)** or **Fade in** to restore the old behaviour.

### 1.0.24

**Downloads now run up to three tracks in parallel**
Previously the download queue processed one track at a time, which meant a slow or large track held up everything behind it. Up to three tracks now download simultaneously. Each runs in its own background task with its own database connection; progress, error handling, and network-policy gating all work the same as before, just concurrently. Queue order still controls which items get started first when new slots open.

### 1.0.23

**Audio crossfade could stutter if the UI was busy at the moment a fade started**
The crossfade volume timer ran on the WPF UI thread. On slower machines, scrolling a large library list or loading artwork at the same moment a crossfade fired could cause the volume envelope to step unevenly â€” audible as a brief stutter at the track boundary. The fade timer now runs on a background thread completely independent of UI rendering. Audio playback itself was never affected; only the smoothness of the volume curve.

### 1.0.22

**Automated test suite added**
A `Cirque.Tests` project (xUnit) now ships with the solution. 20 tests cover the database migration engine, the server health state machine, and the artwork cache key logic. Run `dotnet test` from the solution root to execute them. This is an internal quality gate â€” no user-visible behaviour changed.

### 1.0.21

**No way to reorder playlist tracks from the desktop**
Playlist tracks could only be reordered using Navidrome's own web UI. The playlist detail view now has â–² and â–¼ buttons on every track row. Tapping either button moves the track one position and saves the new order to the server immediately. The change is reflected in the list with no page reload required.

### 1.0.20

**Queue size was invisible unless you opened Now Playing**
The mini-player bar showed artwork, track title, and transport controls, but gave no indication of how many tracks were queued. A compact queue count chip (e.g. â˜° (5)) now appears in the mini-player controls area whenever a queue is active. Clicking it navigates directly to Now Playing where the full queue list is shown.

### 1.0.19

**Library scroll position reset when switching between sections**
Switching from Albums to Artists (or any other chip) and back would return the list to the top rather than where you left off. The root cause was a single shared scroll container for all sections: when a section hid, its layout height dropped to zero, shrinking the scroll range and clamping your position. Each section now independently remembers its scroll offset, restored immediately when you return to it.

### 1.0.18

**Search returned no results without any feedback**
When a search query matched nothing, all result sections stayed hidden and no message appeared, making it impossible to tell whether the search had completed or failed. A centered "No results / Try a different search term or check your connection." message now appears whenever a completed search returns zero results across all categories.

### 1.0.17

**Connection settings gave no warning about unsaved changes**
Editing server address, port, username, or any other connection field gave no indication that a "Save Profile" click was still required to persist the changes. An amber "You have unsaved changes â€” click Save Profile to apply." banner now appears above the action buttons as soon as any field is modified, and disappears after a successful save.

### 1.0.16

**Server health status label wrapped when nav rail was narrow**
Dragging the navigation rail splitter to a narrow width caused the health status label to wrap onto two lines, breaking the indicator layout. The label now truncates cleanly with an ellipsis.

### 1.0.15

**Keyboard shortcuts silently did nothing**
All six section shortcuts (Ctrl+H through Ctrl+Q) were bound to a command that did not exist (`NavigateCommand`). WPF silently discards bindings that can't resolve, so the keys appeared to register but had no effect. All shortcuts now correctly bind to `OpenSectionCommand`.

### 1.0.14

**Download status bar progress was always indeterminate**
The download bar's `ProgressBar` bound to `IsDownloadOverallIndeterminate` and `DownloadOverallProgress`, neither of which existed on `MainWindowViewModel`. The bar was always indeterminate regardless of actual state. Both properties now exist: the bar shows as indeterminate while downloads are active (we track count, not byte progress) and hidden when the queue is empty.

### 1.0.13

**Mini-player appeared on cold start with no active track**
`PlaybackSpikeViewModel` initialized `SourceUrl` to a SoundHelix test URL from development. `HasTrack` evaluated that URL as a signal that a track was loaded, so the mini-player briefly appeared on startup before real state was applied. `SourceUrl` now initializes to empty; `HasTrack` only responds to real playback state (`IsLoaded`, `IsPlaying`, and `CurrentTrackTitle`).

### 1.0.12

**Light theme: confirm and delete buttons showed unreadable colours; diagnostics log invisible**
Playlist confirm/remove buttons used hardcoded dark-red (`#FF8B2A2A`) and magenta (`#FFE91E63`) backgrounds that were visually jarring and could fail contrast checks in light mode. The diagnostics log in Settings used a hardcoded near-black background (`#FF0A0D10`) with hardcoded light-gray text â€” invisible in light theme. All three are now theme-aware: confirm/delete buttons use `DangerBrush` (dark red in dark theme, clearer red in light theme); the log box uses `LogPanelBrush` and `LogTextBrush`. The Library section nav chip "selected" state also used `Foreground="White"`, which was unreadable on the pale-green `NavSelectedBrush` in light theme â€” fixed to use `TextBrush`.

### 1.0.11

**No way to export diagnostic information for support**
There was no way to package diagnostic logs for troubleshooting without manually navigating the diagnostics viewer and copying text. `Settings > About & Support > Diagnostics` now has a **Create Support Bundle** button. Clicking it gathers the 500 most recent diagnostic events, all stored app settings, OS and .NET runtime details, and a manifest file, then writes them into a single ZIP archive and opens a Save As dialog. No passwords or server credentials are included â€” those are held in the Windows credential store and are never written to the settings database.

### 1.0.10

**No shell-level indicator of server or network state**
The app gave no visible signal at the shell level about whether Cirque was connected to your server, offline, or waiting for a network. You had to navigate to Settings or notice missing data to discover the problem. A compact status indicator now sits at the bottom of the navigation rail (hidden when the rail is positioned at the top or bottom of the window). It shows a colored dot and a short label:

- **Connected** (green) â€” the server responded successfully
- **Offline mode** (blue) â€” Offline Mode is active in Settings
- **Waiting for network** (amber) â€” one or more downloads are paused waiting for an unmetered connection
- **Server unreachable** (red) â€” the last server request failed with a network error
- **Auth failure** (red) â€” the server rejected the connection with an authentication error
- **Not connected** (gray) â€” no server contact has been made yet this session

The indicator updates automatically when you load home data, run a connection test, toggle Offline Mode, or when download states change.

### 1.0.9

**No way to see or clear the artwork cache**
Album and artist artwork was cached locally to `%LocalAppData%\CirqueDesktop\ArtworkCache` with no user-visible controls. `Settings > Display > Artwork Cache` now shows the current disk cache size (file count and total megabytes). A **Refresh** button recalculates the size on demand. A **Clear Cache** button deletes all cached artwork files and clears the in-memory bitmap store. Artwork refills automatically the next time you browse albums, artists, or playlists.

### 1.0.8

**In-app help rendered with the legacy IE engine**
The Help screen used the WPF `WebBrowser` control, which runs the Internet Explorer rendering engine. This caused CSS compatibility gaps â€” some layout and typography rules were silently ignored â€” and the page could not fully match the app theme. Help now uses WebView2 (Chromium), the same engine as Microsoft Edge. All CSS renders correctly, theme colours match, and anchor scrolling within the help document is smooth and reliable.

### 1.0.7

**Offline Mode banner was always visible regardless of the setting**
The "Offline" banner shown at the top of every screen was permanently displayed, even when Offline Mode was disabled. The banner's visibility binding could not resolve its source property, and WPF's default `Visibility` value is `Visible`, so the banner appeared unconditionally. The property is now correctly wired to the Offline Mode setting and the banner only appears when Offline Mode is actually active.

### 1.0.6

**Crossfade did not overlap two audio streams**
Earlier builds implemented crossfade as a single-stream volume fade: when the crossfade window opened, Cirque waited for the current track to end, then faded the new track in from silence on the same audio channel. The streams never overlapped. Crossfade is now a true two-stream implementation â€” when the crossfade window opens, Cirque immediately starts the next track on a second audio channel at volume zero and fades both streams simultaneously using equal-power curves (outgoing track uses a cosine fade, incoming track uses a sine fade). Both songs are audible during the transition window. Pausing during a crossfade pauses both streams in sync; resuming restarts both. Seeking or manually skipping cancels the crossfade cleanly.

### 1.0.5

**Home Resume Play did not always resume playback**
The `Resume Play` button on Home could do nothing after a restart or after restoring a queue because it only asked the loaded media player to resume. If the queue was restored but the stream had not been loaded yet, there was nothing for the backend to resume. Home now uses the same robust play path as the mini-player: it resumes a loaded paused stream when possible, or starts the current restored queue item when the backend is not loaded yet.

**Wi-Fi only download policy was visible but not enforced**
The Offline & Downloads page offered `Wi-Fi only` and `Any network`, but earlier builds did not block downloads on metered or costed Windows connections. `Wi-Fi only` is now enforced by the background download processor. Queued downloads remain pending while Windows reports a metered, roaming, over-limit, unavailable, or otherwise costed connection, and the bottom download bar shows `Waiting for an unmetered network.` The selected policy is saved across restarts.

**Server interruptions marked downloads as failed immediately**
Temporary download interruptions, such as the server being unreachable, network timeouts, or transient server errors, used to mark tracks as `Failed`. These tracks now move into `WaitingForNetwork`, stay in the active download queue, and retry automatically. Permanent HTTP errors, such as unauthorized or missing files, still fail so the problem is visible.

**Navigation strip position reset after restart**
Changing the navigation strip to Left, Right, Top, or Bottom applied only for the current session in earlier builds. Cirque now saves the selected navigation position and restores it automatically the next time the app opens.

**Display chip visibility reset after restart**
Home shortcut chips, Library section chips, and Downloads filter chips could be hidden for the current session, but the choices reset on restart. These display choices are now saved and restored automatically.

**Offline Mode reset after restart**
Offline Mode used to apply only for the current session. Cirque now saves the setting, restores it on launch, and shows a visible banner while Offline Mode is active so the app state is clear before you browse or play music.

**Diagnostics toggle did not have defined behavior**
The diagnostics checkbox previously suggested that all event logging could be turned on or off, but basic local diagnostics were always recorded. The setting is now defined as `Verbose diagnostics`: basic support logs remain local and always available, while debug-level events are recorded only when verbose mode is enabled. The verbose choice is saved across restarts.

**Original-format downloads used the wrong file extension**
Downloaded files previously always used `.mp3` even when the server returned FLAC, AAC, OGG, or another original audio format. Cirque now chooses the local file extension from the response filename, response content type, or stream URL, with `.mp3` only as a final fallback.

**Database migration errors could be hidden**
Older builds added download metadata columns by attempting the migration and ignoring any error, assuming the column already existed. Cirque now checks the SQLite table schema before adding columns and logs real migration failures to local diagnostics instead of treating them as success.

**Important best-effort failures were silent**
Several background and UI guard paths used to ignore errors completely. Cirque now records local diagnostics for failures such as download file deletion, download processor shutdown, failed download-state persistence, help loading, recent search/history loading, Smart Mix preference saves, layout saves, startup errors after diagnostics are available, and repeated artwork cache failures.

**Download progress bars jumped from 0 to 100**
Download progress used to stay at 0 while a track was downloading and jump to 100 only after completion. Cirque now reads the response stream in chunks and updates progress as bytes are written when the server provides `Content-Length`. Album and playlist download groups now show aggregate progress, and active transfers show speed and ETA where that can be calculated. If the server or proxy does not report a size, the app still shows the active transfer state and marks completion when the file finishes.

**No way to change the accent colour**
The app was always green. Six named presets (Emerald, Ocean, Sunset, Amethyst, Monochrome, Rose) are now available in `Settings > Display > Accent Colour`. A custom hue slider lets you pick any colour in the spectrum. Selecting a preset or moving the slider updates the entire app instantly â€” buttons, navigation highlights, selected queue items, and all other accent surfaces. The choice persists across restarts and works with both dark and light theme.

### 1.0.4

**No light theme or system theme following**
The app was always dark with no way to switch. Three theme modes are now available in `Settings > Display > Theme`: Always Dark, Always Light, and Follow Windows. Follow Windows matches the Windows system theme and switches in real time when you change it. The chosen mode persists across restarts.

### 1.0.3

**Mini-player bar disappeared after restarting with a paused track**
If you paused a track and closed the app, the mini-player bar at the bottom was not shown on the next launch even though the queue was correctly restored. The bar now appears immediately on startup whenever a track is ready to play, even if the media player has not yet loaded it.

**Clicking Play in Now Playing did nothing after restarting**
After a restart with a previously paused track restored, pressing Play (or the play/pause button) had no effect. The media player had not loaded the track yet so the resume path was silently skipped. Play now detects this state and starts the track fresh from the beginning.

**No compact floating mini-player**
There was no way to keep playback visible and controllable while working in other apps without keeping the full main window open. Clicking **â§‰** in the mini-player bar (or pressing `Ctrl + M`) now opens a compact floating window (430 Ã— 116 px) that shows artwork, track title, artist, a progress bar, and Previous / Play-Pause / Next / Stop controls. The window can be dragged freely, pinned always-on-top with the **âŠ•** button, and restored back to the main window with the **â§‰** button. Screen position and pin state persist across restarts.

### 1.0.2

**Streaming quality selection reset to Original on every restart**
The selected streaming mode (Original, Transcode MP3 320/192/128kbps) was not saved between sessions. Cirque now persists the chosen streaming quality and restores it automatically on launch.

**Settings buttons did not clearly show which option was selected**
The active selection in Settings pages (Connection mode, Transport, Streaming Quality, Navigation position, Crossfade, and all chip toggles) was displayed with only a subtle background change that was nearly identical to the hover state. Selected buttons now fill solid green with dark text, making the active choice immediately obvious at a glance.

### 1.0.1

**No system tray icon or minimize-to-tray option**
Cirque had no presence in the Windows notification area and no way to keep running in the background without occupying the taskbar. A tray icon is now always visible while the app is open, showing the current track in its tooltip and providing a right-click menu with Play/Pause, Next Track, Open Cirque, and Exit. An optional **Minimize to tray** toggle in `Settings > Display > Window behaviour` hides the window from the taskbar on minimize and lets you restore it by double-clicking the tray icon.

**No way to reorder the queue or drag cards to enqueue**
The Now Playing queue could only be reordered using Up and Down buttons, one step at a time. Album and playlist cards had no drag behaviour. The Up/Down buttons have been replaced with a drag grip handle (â ¿) on each queue row â€” drag any row to its new position and release to drop. Album cards from any shelf can now be dragged onto the mini-player bar to add them to the queue; playlist cards replace the queue and start playing. The mini-player border highlights when a compatible card is held over it.

**No way to delete individual downloads or clear the download history**
Library > Downloads had no delete capability â€” there was no way to remove a specific track, album, or playlist from local storage, and no way to clear stale or unwanted records from the download database. Each card and row in every chip view now has a **Delete** button that removes the item and deletes the file from disk. A **Clear All** button in the section header removes everything with a confirmation prompt.

**Download status bar disappeared after restarting while downloads were in progress**
If Cirque was closed while tracks were still downloading, the persistent download bar was not shown on the next launch even though the downloads resumed automatically. On startup Cirque now reads the database for any tracks still in a Pending or Downloading state and restores the status bar immediately, so you can always see that a download is running.

**Library > Downloads showed all tracks in every chip view**
The Albums, Artists, Playlists, and Songs chips in Library > Downloads were decorative â€” clicking them did nothing and all downloaded tracks were always shown in a single flat list. Each chip now shows a dedicated grouped view: Albums shows one card per downloaded album with a completion count; Artists groups across all download types by artist; Playlists shows only playlist downloads; Songs shows the flat per-track list with live progress bars.

**Smart Mix toggles reset to defaults every session**
The Include Favorites, Include Recently Added, and Avoid Repeats toggles in the Smart Mix Builder reverted to their default values each time the app was restarted. These settings are now saved to disk whenever you change them and loaded automatically at startup.

### 1.0.0

**App crash on startup after updating to a newer build**
Adding new features sometimes requires a new database table. Cirque previously crashed on startup when the local database was missing a table introduced in a newer build, because `EnsureCreated` does not add tables to an existing database. A `DatabaseMigrator` now runs at startup and explicitly creates any missing tables without touching existing data. Existing installations upgrade silently without data loss.

**Queue not restoring after restart**
The playback queue is now stored in a local SQLite database rather than a JSON file. Your queue â€” including the current track, position, shuffle state, and repeat mode â€” persists correctly across app restarts and system reboots.

**Cover art missing on the Jump Back In card**
The Jump Back In card on Home now uses the same authenticated image caching as the rest of the app. Cover art displays correctly when resuming a session, including for tracks accessed via a reverse proxy or VPN.

**App instability when switching tracks rapidly**
Background playback task handling has been improved. Rapid track skipping and queue modifications are now processed more reliably without corrupting queue state.

**Smart Mix and overlay state not resetting when navigating away**
Detail views (Album, Artist, Playlist), the Smart Mix builder, and playlist pickers now reset correctly when you navigate to a different section.

**Download option was disabled on album and playlist context menus**
The Download action in the Album and Playlist right-click menus was always greyed out unless the detail view was already open. Fixed â€” Download now works from any context menu regardless of whether the detail view has been loaded.

**Playlist cards had no right-click context menu**
Playlist cards in Library > Playlists showed no context menu on right-click. A full context menu is now available with Open Detail, Play Playlist, Smart Sync, Download, Rename, and Delete.

**No feedback when clicking Download**
Clicking Download queued tracks silently with no visible confirmation. Context menu commands also failed to fire in some scenarios due to a WPF popup binding issue. All context menus now use a `BindingProxy` which works correctly from popup scope. A persistent status bar at the very bottom of the window now appears immediately when a download is initiated, stays visible across all screens while tracks are downloading, and includes a **View Downloads** shortcut to `Library > Downloads`.

**No way to change the download folder**
Downloaded tracks were always saved to a fixed location inside the Windows user data folder. Settings > Offline & Downloads now includes a Download Folder section with a **Change Folder...** picker and an **Open in Explorer** shortcut. The chosen path persists across app restarts.

**Library > Downloads showed nothing when switching to the Downloads section**
Clicking the Downloads chip in Library never triggered a data load because the section-switching logic omitted `Downloads` from its list of sections that need loading. Fixed â€” switching to Downloads now fetches the full download list from the local database, the same as any other Library section.

**Settings > Offline & Downloads Storage section showed hardcoded zeros**
The Collections and Total Tracks figures in Settings were static placeholder text that never updated. They are now live values computed from the local download database each time the page is opened, counting only completed downloads.

[Back to Index](#index)

---








