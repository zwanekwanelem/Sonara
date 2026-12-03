# SONORA 0.1.2

A personal, album-first music library.

## What's new
- Pure-black interface with white typography and a user-selectable accent colour.
- Artwork-aware player tint and waveform-style seek display.
- Small artwork thumbnails beside individual tracks.
- Embedded cover-art extraction for common MP3/ID3, M4A/MP4 and FLAC metadata.
- Folder scanning with a song-selection step before import.
- Multiple individual-file import remains available.
- Metadata remains optional and editable after import.

## Updating
Replace `index.html`, `app.js`, `style.css`, `manifest.json`, and `sw.js` in the repository root and commit. Keep the existing repository and browser storage.

## Local data
SONORA continues using IndexedDB database `sonora-db`, version `1`. Browser data clearing can erase the local library. Keep original audio files as backups.
