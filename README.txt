SONARA 0.3.27 — Rotation album quick editing

- Mini-player remains visible across the app except Accounts Centre and settings subpages.
- Existing playback controls, queue access and saved library data are preserved.
- Service-worker shell cache version updated for normal deployment refresh.

SONARA 0.3.11 — Final library, player and settings polish

- Add the currently playing track to an existing or newly created playlist from the main player menu.
- Add Alphabetical and Date added sorting to Tracks and Singles; sort choices persist.
- Rename Unsorted Tracks to Singles beneath Albums.
- Open Settings categories as dedicated pages with a back control.
- Synchronise settings indicators with saved appearance and accessibility choices.
- Add profile actions for editing the current profile or creating another.
- Keep search controls visible while results scroll.
- Queue drag-and-drop reordering remains available through dedicated handles.

Built from the accepted SONARA 0.3.10 baseline. Existing IndexedDB database version and saved user data are preserved.


Version 0.3.12: Multiple artist credits
Track artists and album artists are now separate multi-artist credits. Artist pages show shared albums for every credited album artist and tracks for every credited track artist. Enter multiple names separated by commas in the edit track details screen. Existing library records remain compatible.


Version 0.3.13: Album grouping correction
Album identity is now determined by the album title and the set of album artists, independent of track artist credits and artist ordering. Songs with different track artists are kept together in the same matching album. Existing album and track records are preserved.


Version 0.3.14: Album library and track-order updates
Empty albums are hidden from album listings, home album rails, search, artist discographies and rotation pickers without deleting their records. Album detail pages support hold-and-drag track ordering and restoring the original sequence. The existing database schema and stored music are preserved.


SONARA 0.3.16
In-app experience refinement: album details editor, album and artist discography sorting, blurred live search for artists/albums/tracks, playing equalizer indicator, page transitions, responsive landscape/wide-screen player layout, and non-destructive collection removal. Existing local music and IndexedDB data are preserved.


Version 0.3.16: refined full-player spacing; redesigned Genres around R&B, Hip-Hop, Pop and Other; removed album-card overflow menus while retaining the menu inside opened albums. Legacy Beyond category entries are displayed under Other.


SONARA 0.3.19 — Player layout and navigation
- Fixed top and bottom player headers with a flexible shared middle stage for artwork and the full queue.
- Artwork is independently sized within the available middle stage; queue content scrolls through the same full region.
- Android/browser Back and the in-player back arrow close the full player to the mini-player before app-page navigation.
- Existing playback, queue, artwork, and library data structures are preserved.


Version 0.3.27: Albums inside Rotations now open a dedicated album screen. From there, tracks can be played, shuffled, queued, reordered, and restored to original order; album options provide artwork and metadata editing.
\nSONARA 0.4.2 — Player bottom layout refinement\n- Raise the complete lower player control group slightly as a single unit on portrait screens.\n- Preserve internal control spacing, artwork dimensions, playback logic, and stored library data.\n- Service-worker cache version updated to 0.4.2.\n

SONARA 0.4.4 — Player artwork position
- Raise the artwork slightly within the existing visual area without changing its size.
- Preserve the 0.4.3 bottom control spacing and internal control layout.
- No playback, library, database, or stored-data changes.
- Service-worker cache version updated to 0.4.4.


SONARA 0.4.5 — Navigation stability

- Mini-player playback controls no longer trigger full-player navigation. Only the artwork and track information open the full player; the queue control opens the queue intentionally.
- Saving edited track details returns to the context where editing began. It refreshes the originating album only when the editor was opened from that album, avoiding stale current-album navigation.
- No database schema, IndexedDB identity, or stored music data changes.


SONARA 0.4.7 — Per-play listening threshold correction

- Each new playback of a track starts a fresh 20-second listening threshold.
- Repeat-one restarts also begin a fresh threshold, so each completed replay can earn its own listening count after 20 seconds.
- Pausing and resuming preserves elapsed listening time; seeking does not count toward the threshold.
- Use elapsed playback time rather than audio timeupdate position deltas, avoiding under-counting when browser update events are spaced farther apart.
- No database schema, IndexedDB identity, library records, or stored music data changes.
- Service-worker cache version updated to 0.4.7.
