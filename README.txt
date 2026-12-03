SONORA 0.1.2
Your music, your way.

This update refines the interface with a pure-black foundation, white typography and a selectable accent colour. Album artwork remains unchanged. The expanded player uses colours sampled from the current track or album artwork and includes an artwork-coloured waveform-style seek display.

IMPORTING
- Import individual audio files (multiple selection is supported).
- Choose a folder to scan its supported audio files and subfolders, then select which tracks to import.
- Artist, album, category and artwork are optional. A selected audio file is enough to import.
- Track details and artwork can be edited later.
- Embedded artwork extraction is supported for common ID3/MP3, MP4/M4A and FLAC picture metadata when present and readable.

DATA
The existing IndexedDB database name and version are unchanged (sonora-db, version 1). Imported tracks, albums and rotations remain stored locally in the browser. Do not clear browser storage when updating. Keep original music files as a backup.

PUBLISHING
Replace index.html, app.js, style.css, manifest.json and sw.js in the repository root, then commit the changes. GitHub Pages will publish the update.
