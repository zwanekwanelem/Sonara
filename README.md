# SONARA 0.2.2

SONARA is an offline-first, album-centred personal music library.

## 0.2.2 reliability update
- Store imported audio as Blob objects in IndexedDB rather than keeping full ArrayBuffers in the live app memory.
- Migrate existing ArrayBuffer-based tracks to Blob records when the library is read; the database name stays `sonora-db` and the schema advances from version 1 to version 2.
- Render artist and folder track rows only when a group is opened, avoiding thousands of hidden DOM elements in large libraries.
- Process imports sequentially with progress feedback, duplicate detection and an import lock to prevent overlapping imports.
- Scan a user-selected music folder recursively, remember its directory handle, and rescan automatically when Chrome still grants read permission.
- Group tracks into albums based on clear album-folder names; generic roots such as Music, Audio and Downloads are not treated as albums.
- Skip embedded-art extraction for audio files larger than 64 MB to avoid large temporary memory allocations. Audio itself still imports and plays.

## Folder access on Android
A browser app cannot silently search every folder on the phone. The user must choose a folder and grant access. Chrome may ask for access again after a browser restart. If permission is already available, SONARA can rescan the saved folder when it opens. For unrestricted system-wide media discovery, SONARA would need a native Android implementation using Android's media permissions/API.

## Existing features retained
- SONARA branding and BEYOND THE SOUND. tagline.
- Home sections for Playlists, Collections, Albums and Artists.
- Bottom navigation for Home, Library, Rotations and Playlists.
- Twelve accent presets plus custom HEX selection.
- Album, artist, folder, import, playback, artwork and rotation flows.

## Storage compatibility
The IndexedDB database name remains `sonora-db`. The version upgrade adds a `sources` store for the saved folder handle and migrates legacy track payloads without intentionally clearing existing albums or tracks. Do not clear browser storage when updating. Keep original audio files as backups.

## Current scope note
The Playlists destination is present as a planned feature surface; playlist creation and management are not implemented in this build yet. Favorites and listening-history collections are also visual entry points pending their underlying data features.

Open `index.html` in a modern browser, or serve the folder over HTTPS/localhost for installable PWA and service-worker behaviour.
