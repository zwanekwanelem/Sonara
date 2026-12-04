SONARA 0.2.2 — STABILITY UPDATE

This build reduces memory pressure during imports and library browsing, adds safer sequential imports, and supports connecting a music folder for rescanning.

The IndexedDB database name remains sonora-db. Its version advances to 2 to add saved folder access and migrate older track data to Blob storage. Existing albums and tracks are retained. Do not clear browser storage when updating.

For automatic folder rescanning, open SONARA from its HTTPS website in Chrome and choose a music folder once. Chrome may request folder permission again after a browser restart. A browser app cannot silently scan the entire phone.

Open index.html in a modern browser, or serve this folder over HTTPS/localhost for installable PWA behaviour. Playlist creation is not implemented yet; the Playlists page is still a placeholder.
