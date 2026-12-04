# SONARA 0.2.4.3

## 0.2.4.3 patch
- Removed implicit comma separators from generated HTML collections across Home, Library, playlists, rotations, and track/album lists.
- Kept album tiles in a consistent two-column grid on phones.
- Stabilised the artist library grid so artist tiles occupy predictable grid cells.
- Updated artist pages to use a Facebook-style cover/profile layout, with the circular profile image overlapping the lower-left edge of the cover.
- Preserved the existing artist cover and profile photo editing controls.
- Kept the existing navigation icons, player, queue, and playback behaviour.
- Kept IndexedDB database name `sonora-db` and schema version 2 for existing library compatibility.

## Installation
Replace the deployed app files with the contents of `Sonara-main`. Do not clear browser storage or site data; your music library is stored locally in IndexedDB.

This patch has been checked for JavaScript syntax, HTML parsing, and ZIP integrity. Live Android playback and visual testing still need to be performed on-device.
