## 0.3.2 — Home Collections Scope Fix
- Removed Favourite albums from the Home Collections rail; it remains available in Playlists > My Collections.
- Kept the other Home collection shortcuts and their existing destinations unchanged.
- No database changes or user-data resets.

## 0.3.1 — Home Collections Navigation
- Replaced the static Home collection shortcuts with the same five data-driven collections used on the Playlists page.
- Reused the exact collection SVG icon definitions and matching collection colour treatments.
- Home collection cards open their corresponding dedicated collection pages.
- Added Favourite albums to Home Collections for parity with the Playlists collection rail.
- Updated the service-worker cache version. No database schema or stored user data changes.

## 0.3.0 — Unified Player Icon Update

- Introduces a consistent rounded icon family for the expanded player and mini-player.
- Shuffle and repeat states are communicated by their symbols rather than accent-colour changes.
- Playback controls remain neutral; only the played progress segment and seek indicator adapt to album artwork.
- Mini-player uses scaled-down player controls and the same queue symbol as the expanded player.
- No database schema changes or library data reset.

# SONARA 0.3.0

## 0.3.0 — Album menu tap fix
- Bound the album options button directly when the album detail screen is rendered, rather than relying on the generic dynamic-button binder.
- Kept the menu actions and album artwork behaviour unchanged.
- Bumped the service-worker cache so the patched JavaScript is fetched on update.

## 0.2.8 — Album Artwork Update

## 0.2.8 — Album Artwork Update
- Moved the album navigation arrow and three-dot options menu onto one shared top row.
- Added album artwork replacement from the album options menu.
- Preserved PNG transparency and JPEG image data without recompressing artwork.
- Added explicit track-artwork overrides and a Use album artwork reset action.
- New imports retain embedded artwork and use the album image as the default artwork when available.
- Album artwork changes propagate to tracks inheriting album artwork, library views, search results, and player artwork.
- Fixed the album track indicator so selecting another song immediately updates the highlighted current track.
- Kept album and track artwork in the shared library, independent of the active profile.

## 0.2.7 — Accounts & Accessibility
- Added local multi-user profiles with unique 4–30 character display names and optional profile pictures.
- Added a default guest experience with no registration barrier, a three-playlist limit, and account prompts for restricted customisation.
- Added account switching, profile editing, inactive-account deletion safeguards, and persistent active-account selection.
- Added a first-account choice to transfer existing personal data or start fresh.
- Separated profile-owned playlists, favourites, album favourites, listening counts, artist presentation artwork, rotations, and appearance/accessibility preferences.
- Kept imported audio, album metadata/artwork, track metadata/artwork, and connected music-folder source shared across profiles.
- Added Accounts Centre categories for Settings, Accessibility, Appearance, Data & Storage, and Privacy.
- Added per-account accent colours, font family choices, font size/weight, contrast, reduced motion, and larger touch targets.
- Kept SONARA's universal dark theme and consistent interface shapes, icons, and layout.
- Online registration and synchronisation remain out of scope.

## Storage compatibility
- IndexedDB database name remains `sonora-db`; schema remains version 4 (no database reset or schema migration is required for 0.2.8).
- Adds `profiles` and `profileData` stores without deleting or recreating existing stores.
- Existing playlists and rotations are assigned to the default experience during migration. Existing favourites, album favourites, play counts, and artist presentation settings are migrated into the default profile data.
- Shared albums, tracks, audio blobs, metadata, and folder source records remain in their existing stores.
- No database reset or music-library reimport is required.

## 0.3.0 — Playlists and Collections
- Reworked the Playlists page with a horizontal My Collections rail and a vertical My Playlists list.
- Added dedicated functional pages for Favourites, Favourite albums, Recently Played, Recently Added and Most Played.
- Collections use consistent rounded SVG iconography and retain profile-specific listening/favourite data.
- Existing playlist creation, artwork, ordering and playback behaviour retained.
