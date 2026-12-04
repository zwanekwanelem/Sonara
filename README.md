# SONARA 0.2.4.1

SONARA is an offline-first, album-centred personal music library.

## 0.2.3 — Library and navigation update
- Replaces the four bottom-navigation glyphs with the approved outlined Home, Library, Playlist and record-style Rotation icons, using a consistent rounded stroke.
- Sets the navigation order to Home, Library, Playlists, Rotations.
- Keeps the SONARA wordmark and tagline on the four primary pages and hides the header on subpages.
- Rebuilds Library navigation with five horizontal categories: Tracks, Albums, Artists, Genres and Folders.
- Adds swipe navigation between Library categories, with a purple active indicator and short panel transitions.
- Moves the Library add action into the header's three-dot menu. Add music opens a bottom sheet with Choose tracks and Choose folder.
- Individual audio files can be imported without artist, album, genre or artwork metadata. Those details remain editable later.

## Stability and import behaviour retained
- Stores imported audio as Blob objects in IndexedDB rather than keeping full ArrayBuffers in live app memory.
- Migrates existing ArrayBuffer-based tracks to Blob records when the library is read; the database name remains `sonora-db` and schema version remains 2.
- Processes imports sequentially with progress feedback, duplicate detection and an import lock to prevent overlapping imports.
- Recursively scans a user-selected music folder, remembers its directory handle, and rescans automatically when Chrome still grants read permission.
- Groups tracks into albums based on clear album-folder names; generic roots such as Music, Audio and Downloads are not treated as albums.
- Skips embedded-art extraction for audio files larger than 64 MB to avoid large temporary memory allocations. Audio itself still imports and plays.
- Preserves album artwork, track editing, playback, rotations, accent choices and the existing IndexedDB database.

## Folder access on Android
A browser app cannot silently search every folder on the phone. The user must choose a folder and grant access. Chrome may ask for access again after a browser restart. If permission is already available, SONARA can rescan the saved folder when it opens. For unrestricted system-wide media discovery, SONARA would need a native Android implementation using Android's media permissions/API.

## Existing scope
- SONARA branding and BEYOND THE SOUND. tagline.
- Home sections for Playlists, Collections, Albums and Artists.
- Twelve accent presets plus custom HEX selection.
- The Playlists destination includes the functional Favourites collection. Custom playlist creation and management remain planned.

## Storage compatibility
The IndexedDB database name remains `sonora-db`, with schema version 2. Existing albums and tracks are retained. Do not clear browser storage when updating. Keep original audio files as backups.

Open `index.html` in a modern browser, or serve the folder over HTTPS/localhost for installable PWA and service-worker behaviour.


## 0.2.4.1 — Player and listening controls
- Reworks the expanded player around album artwork, a thin seek bar and five playback controls.
- Adds persistent repeat modes: Off, Repeat All and Repeat Current Track. The selected mode is saved locally until changed.
- Adds shuffle of upcoming tracks while keeping the current track in place; favourited tracks receive a higher chance of appearing earlier. Turning shuffle off restores the normal queue order.
- Adds an interactive queue view with track selection, Play Next, removal and drag reordering.
- Adds a minimal artwork-tinted mini-player with Previous, Play/Pause, Next and Queue controls, without a progress bar.
- Adds a persistent Favourites collection; the player heart adds or removes the current track.
- Indicates the currently playing track in track lists using the selected SONARA accent.

### 0.2.4.1 refinements
- Enlarges the expanded-player playback controls, simplifies the favourite heart and places the repeat-one numeral inside the repeat icon.
- Makes the queue occupy the artwork area, keeping track details, seek bar and controls in place; adds a queue options menu.
- Closes track and album context menus when the user taps outside them.
- Adds album context actions: Play next, Add to queue, Add to playlist (currently the Favourites playlist), album favourites, Change artwork and View details.
- Album favourites are stored on album records and shown separately from favourite tracks. Album artwork changes update the album-level artwork; tracks with their own embedded artwork continue to display that track artwork.
- Uses one back-arrow design and returns through the previous in-app page history.
- Removes comma-style separators from track and queue metadata; album and artist details use a quiet middle-dot separator.

## Data compatibility
- Keeps the IndexedDB database name `sonora-db` and schema version 2 from 0.2.3.
- Favourites are stored as a property on each existing track record; no database reset or replacement is performed.
- The existing album, track, rotation and source stores are retained. Do not clear browser storage when updating.
