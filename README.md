# SONARA 0.2.7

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
- IndexedDB database name remains `sonora-db`; schema advances from version 3 to version 4.
- Adds `profiles` and `profileData` stores without deleting or recreating existing stores.
- Existing playlists and rotations are assigned to the default experience during migration. Existing favourites, album favourites, play counts, and artist presentation settings are migrated into the default profile data.
- Shared albums, tracks, audio blobs, metadata, and folder source records remain in their existing stores.
- No database reset or music-library reimport is required.
