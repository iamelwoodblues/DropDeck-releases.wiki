Everything DropDeck keeps lives in four places in your user Library. Back up the Application Support folder to keep your presets, tags, favourites and settings.

| What | Where |
| --- | --- |
| Settings: output, look, Auto, audio, the cue list, playlists, saved looks, overlays, pads, FX buttons, MIDI mappings and the phone remote | `~/Library/Application Support/DropDeck/settings.json` |
| Favourites, your tags, tag corrections, play counts, holds and speed results | `~/Library/Application Support/DropDeck/library.sqlite` |
| Imported presets, a folder per pack | `~/Library/Application Support/DropDeck/Presets/` |
| Their textures, a folder per pack | `~/Library/Application Support/DropDeck/Textures/` |
| Thumbnails | `~/Library/Caches/DropDeck/thumbs/` |
| Logs | `~/Library/Logs/DropDeck/` |

- Right-click a pack › **Reveal in Finder** to open its folder.
- The Performance panel's **Open log folder** opens the logs. Numbers and technical detail go to the log rather than to on-screen messages, so the log is the place to look when something goes wrong.
- Each preset's record is keyed by a fingerprint of the file's contents, which also names its thumbnail. Renaming or moving a preset file keeps its details; editing it keeps your own data but measures it again.
- The database is written every couple of seconds, only the rows that changed.
- Upgrading from an older DropDeck converts the old `presets.json` and keeps it as `presets-before-sqlite.json`; an even older file is kept as `presets-v1-backup.json`.
- Thumbnails are a cache: DropDeck makes them again if they go.

The app itself never downloads anything. The phone remote is off until you switch it on, and only phones on the same network with the pairing code can use it.
