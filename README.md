# SONARA 0.2.6

## 0.2.6 update
- Added personal playlist creation, including optional song selection and custom artwork.
- Added dedicated playlist pages with Play, Shuffle, playlist favourites, artwork changes, song management and sorting.
- Added manual custom ordering with direct move-up / move-down controls.
- Added Date Added, Alphabetical and Artist sorting with reversible direction.
- Added track-menu support for adding songs to playlists.
- Added a Home Playlists rail, capped at six and prioritising favourites, then playlist play count.
- Capped Home Albums and Artists rails at six, prioritised by listening activity.
- Added playlist play counts and persistent playlist favourites.

## Storage compatibility
- IndexedDB database name remains `sonora-db`.
- IndexedDB schema advances from version 2 to version 3 solely to add a `playlists` object store.
- Existing `albums`, `tracks`, `rotations` and `sources` stores are preserved; no reset or data migration is performed.
- Existing local music and metadata remain in the same browser origin and profile.
