## Version 0.3.29 — Dedicated search page and recent searches

- Search opens as a full in-app page with a centered, wide search field at the top.
- Search results are grouped into Artists, Albums and Tracks, with clear artwork and labels.
- Artist and album results open their dedicated detail pages; track results play the selected track in its album context.
- Matching includes artist names across albums and tracks, and album names across their tracks.
- Recent searches are saved locally, shown before typing, can be selected to search again, and can be cleared.
- Existing search matching and playback behaviour are retained; no music database or IndexedDB schema changes.

## Version 0.3.28 — Live rotation album collage

- Rotation cards and detail headers preview up to the four most recently added albums.
- Collage automatically reflects additions/removals and adapts its layout for one, two, three or four albums.
- Existing rotation ordering, navigation and playback behaviour remain unchanged.

## Version 0.3.27 — Rotation album quick editing

- Keep the mini-player visible across Home, Library, Playlists, Rotations, Collections and all detail pages.
- Hide the mini-player only on the Accounts Centre and its settings subpages.
- Preserve existing mini-player controls, playback behaviour, queue access and saved library data.
- Update the service-worker shell cache version so the new interface is fetched without clearing browser data.
## 0.3.11 — Final library, player and settings polish

- Add the currently playing track to an existing or newly created playlist from the main player menu.
- Add Alphabetical and Date added sorting to Tracks and Singles; sort choices persist.
- Rename Unsorted Tracks to Singles beneath Albums.
- Open Settings categories as dedicated pages with a back control.
- Synchronise settings indicators with saved appearance and accessibility choices.
- Add profile actions for editing the current profile or creating another.
- Keep search controls visible while results scroll.
- Queue drag-and-drop reordering remains available through dedicated handles.

## 0.3.10 — Rotation layout polish and contextual drag handles

- Dedicated rotation detail pages with album artwork and visible Play control.
- Three-dot rotation menu for adding/removing albums and deleting a rotation.
- Drag-and-drop album ordering within each rotation.
- Long-press the dedicated handle to reorder playlist songs; tap/hold elsewhere does not start a drag.
- The same handle-based interaction is used for reordering upcoming queue tracks.
- Rotation playback follows saved album order and original track order with shuffle off; shuffle applies across the entire rotation.
- Existing local music, profile data and saved collections are preserved.


## Version 0.3.12 — Multiple artist credits

- Track artist credits now support multiple artists.
- Album artist credits are stored separately and support multiple equally credited artists.
- Artist pages include tracks credited to that artist and albums credited to that artist.
- Existing single-artist records remain compatible; no database version change is required.
- Artist names in the edit form are entered as comma-separated values.


Version 0.3.13: Album grouping correction
Album identity is now determined by the album title and the set of album artists, independent of track artist credits and artist ordering. Songs with different track artists are kept together in the same matching album. Existing album and track records are preserved.


## Version 0.3.14 — Album library and track-order updates

- Empty albums are hidden from album library views, home album rails, search results, artist discographies and rotation album pickers. Album records are retained in storage; hiding an empty album does not delete it.
- Album detail pages support custom track ordering using the same hold-and-drag handle interaction used elsewhere.
- Each album stores its own track order, independently of track artist credits.
- Restore original order returns tracks to their initial library/import sequence recorded when the album is first opened after this update.
- Existing database schema and music files are preserved.


## Version 0.3.16 — In-app experience refinement

- Add a dedicated album details editor for album title, album artist, release year and genre. Album title, artist and genre updates are applied across the album's tracks; release year is stored with the album.
- Add alphabetical / recently-added album sorting and release-year / alphabetical artist discography sorting.
- Improve the search overlay with a blurred view of the current page and live artist, album and track matches.
- Add a live equalizer indicator at the end of the currently playing track row.
- Add page transition motion and improve player sizing for landscape and wider screens.
- Allow tracks to be removed from applicable collections without deleting the underlying audio track.
- Preserve existing IndexedDB stores and local music data.


Version 0.3.16: refined full-player spacing; redesigned Genres around R&B, Hip-Hop, Pop and Other; removed album-card overflow menus while retaining the menu inside opened albums. Legacy Beyond category entries are displayed under Other.


## Version 0.3.19 — Player layout and navigation
- The Now Playing screen now uses fixed top and bottom control headers with a flexible shared middle stage for artwork and the full queue.
- Artwork remains independently sized within the available middle stage; queue content scrolls through the same full region.
- Android/browser Back and the in-player back arrow now close the full player to the mini-player before navigating through app pages.
- Existing playback, queue, artwork, and library data structures are preserved.


Version 0.3.27: Albums inside Rotations now open a dedicated album screen. From there, tracks can be played, shuffled, queued, reordered, and restored to original order; album options provide artwork and metadata editing.
