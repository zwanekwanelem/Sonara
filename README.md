# SONARA 0.2.3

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
- The Playlists destination is a planned feature surface; playlist creation and management are not implemented in this build yet.

## Storage compatibility
The IndexedDB database name remains `sonora-db`, with schema version 2. Existing albums and tracks are retained. Do not clear browser storage when updating. Keep original audio files as backups.

Open `index.html` in a modern browser, or serve the folder over HTTPS/localhost for installable PWA and service-worker behaviour.
