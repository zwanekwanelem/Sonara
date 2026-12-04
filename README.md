# SONARA 0.2.4.2

SONARA is an offline-first, album-centred personal music library.

## 0.2.4.2 patch
- Expanded the queue to fill the full upper player region, removing the artwork-shaped border.
- Kept the existing player controls, queue behaviour, and navigation history from 0.2.4.1.
- Removed album-tile overflow menus; album options are available on the opened album page.
- Kept albums in a clean two-column square-art grid and simplified album metadata separators.
- Reworked Artists into circular artist tiles and profile/discography pages with editable profile and cover images.
- Added a personal Top 10 based on saved track play counts, while keeping the full catalogue available.
- Refreshed the Playlists navigation icon.

## Storage compatibility
This patch keeps IndexedDB database `sonora-db` at schema version 2. Track play counts are added to existing track records. Artist profile and cover images are stored in this browser's localStorage. Do not clear browser site data when updating.
