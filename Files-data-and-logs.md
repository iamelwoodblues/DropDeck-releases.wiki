Everything DropDeck keeps lives in three folders in your user Library: `Application Support/DropDeck`, `Caches/DropDeck` and `Logs/DropDeck`. Back up the Application Support folder to keep your presets, tags, favourites and settings.

| What | Where |
| --- | --- |
| Settings: output, Display, Auto, audio, the cue list, playlists, saved looks, overlays, pads, FX buttons, MIDI mappings, the phone remote, and the lights (rig, tuning, Light FX, BREAKDOWN and DROP light effects) | `~/Library/Application Support/DropDeck/settings.json` |
| Favourites, your tags, tag corrections, play counts, holds and speed results | `~/Library/Application Support/DropDeck/library.sqlite` |
| Imported presets, a folder per pack | `~/Library/Application Support/DropDeck/Presets/` |
| Their textures, a folder per pack | `~/Library/Application Support/DropDeck/Textures/` |
| Fixture types made or imported (`library.json`), and a copy of each GDTF file read | `~/Library/Application Support/DropDeck/Fixtures/` |
| Thumbnails | `~/Library/Caches/DropDeck/thumbs/` |
| Rendered text layers | `~/Library/Caches/DropDeck/overlays/` |
| A downloaded update, and the version the last one replaced | `~/Library/Caches/DropDeck/Updates/` (the replaced version in `previous/`) |
| Logs | `~/Library/Logs/DropDeck/` |

- Right-click a pack › **Reveal** to open its folder.
- The Performance panel's **Open logs** opens the logs. Numbers and technical detail go to the log rather than to on-screen messages, so the log is the place to look when something goes wrong.
- **Lag in the controls shows in `console.log` in two ways.** A `slow frame` line (at most one in ten seconds, only for a frame over 40 ms) names the parts of that frame that took the time: `monitors`, `browser` and, inside it, `browser.refresh_view`, `browser.sidebar`, `browser.bars` and `browser.grid`, with "N more since the last line" for those it left out. And once a minute a `controls over the last minute` line sums up every frame: how long frames took to make, and the gaps between one frame's start and the next's, typically, at the 99th percentile and worst, with how many gaps went over 25 and 40 ms. A frame that was quick to make but late to arrive (waiting for the GPU or the screen) shows only in the gaps. A minute with fewer than 120 frames (a hidden window) has no line, and a gap over a second counts as "rested", not as a hitch. A rebuild of the library's list that takes 100 ms or more gets a `browser list rebuilt` line saying what changed (the library, the database, the search, a filter…), so a freeze can be traced to its cause.
- **Heat shows in `console.log` too**, even while the controls are hidden: a `heat` line when macOS's heat state changes (Nominal, Fair, Serious, Critical; from Serious up it is a warning, as the Mac then slows itself down), and once a minute a `heat over the last minute` line with the hottest state, the chip's average and top temperature, the hottest sensor, the battery and the CPU use of the controls and the output. Set them beside `slow frame` lines in `engine.log` to see whether the Mac was too hot. A preset found slow while the Mac was warm (Fair or hotter) ends its line with `Mac warm, not marked`, and a `preset check:` line says when the check starts and stops waiting for the Mac to cool (from Serious up).
- Each preset's record is keyed by a fingerprint of the file's contents, which also names its thumbnail. Renaming or moving a preset file keeps its details; editing it keeps your own data but measures it again.
- The database is written every couple of seconds, only the rows that changed.
- Upgrading from an older DropDeck converts the old `presets.json` and keeps it as `presets-before-sqlite.json`; an even older file is kept as `presets-v1-backup.json`.
- Thumbnails are a cache: DropDeck makes them again if they go.

A camera's pictures are never saved: they go to the output and to small pictures in the editor, and nowhere else. The app itself downloads nothing but its own updates, and only when you say so; looking for one asks GitHub for the latest release and sends nothing about you or your library. The phone remote is off until you switch it on, and only phones on the Mac's own network with the pairing code can use it; its page loads nothing from anywhere else.
