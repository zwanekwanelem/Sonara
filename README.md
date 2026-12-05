# SONARA 0.2.5

## 0.2.5 update
- Removed the redundant Library heading and moved the library tabs directly below the SONARA header.
- Moved All / R&B / Hip-Hop / Beyond category filtering into the Genres tab.
- Home Albums and Artists “See all” links now open their respective Library tabs.
- Home artist tiles now open the selected artist and display the artist profile artwork.
- Artist artwork changes refresh the Home artist rail as well as the Artists library.
- Playback indicator refreshes no longer navigate away from the current page when tracks change.
- Updated the service-worker cache version for the release.

## Storage compatibility
- IndexedDB database name remains `sonora-db`.
- IndexedDB schema remains version 2.
- No database reset or migration is introduced.
- Existing local music and metadata are intended to remain in the same browser origin and profile.
