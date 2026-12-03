SONORA — FOUNDATION 0.1

A mobile-first, installable web-app prototype for an album-centred personal music library.

WHAT WORKS
- Mobile-first home, library, album detail, rotations and settings screens.
- Import multiple local audio files into an album.
- Store audio blobs, album data and rotations in IndexedDB on the device/browser.
- Play imported audio, play albums and play a rotation's tracks in album order.
- Filter library by R&B, Hip-Hop and Beyond.
- Optional album artwork on import.

HOW TO RUN
The easiest route is to host this folder on a static HTTPS host (for example, a GitHub Pages site or another static host), then open the site in Chrome on Android and use Chrome menu > Add to Home screen / Install app.

IMPORTANT
- This is a PWA prototype, not a signed native Android APK.
- Local audio is copied into browser storage. Browser storage can be cleared by Android/Chrome; back-up/export is not implemented yet.
- Audio codec support depends on the Android browser/device.
- Artwork editing, individual track artwork, metadata editing after import, robust backup/restore, file re-linking and native SD-card folder scanning are not implemented yet.
- Offline shell caching is included, but offline audio depends on the imported IndexedDB records remaining available.
