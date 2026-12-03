# SONARA 0.2.1

SONARA is an offline-first, album-centred personal music library.

## 0.2.1 clean package update
- Removed the nested 0.1 foundation ZIP to prevent opening the wrong build.
- Removed the legacy slide-out navigation; the four-item bottom navigation is the primary navigation.
- Added header search for albums, artists and tracks already in the local library.
- Changed the top-right control to an account/settings icon.

## 0.2 visual update
- Refreshed monochrome SONARA header and BEYOND THE SOUND. tagline.
- New homepage with Playlists, Collections, Albums and Artists sections.
- Persistent bottom navigation for Home, Library, Rotations and Playlists.
- Expanded accent palette to the twelve agreed presets, plus custom HEX selection.
- Existing album, artist, folder, import, playback, artwork and rotation flows retained.

## Storage compatibility
The existing IndexedDB database name and version are unchanged: `sonora-db`, version `1`. Existing local library data remains in the same browser profile. Do not clear browser storage when updating. Keep original audio files as backups.

## Current scope note
The Playlists destination is present as a planned feature surface; playlist creation and management are not implemented in this build yet. Favorites and listening-history collections are also visual entry points pending their underlying data features.

Open `index.html` in a modern browser, or serve the folder over HTTPS/localhost for installable PWA and service-worker behaviour.
