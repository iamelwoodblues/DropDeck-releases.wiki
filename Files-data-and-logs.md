This page lists where DropDeck keeps your presets, settings and logs, how to back them up, move them or remove them, and what DropDeck sends over the network. Everything lives in three folders in your user Library.

## Where DropDeck keeps things

| What | Where |
| --- | --- |
| Settings: output, Display, Auto, audio, the cue list, playlists, saved looks, layers, pads, FX buttons, MIDI mappings, the phone remote and the lights (rig, Light FX, BREAKDOWN's and DROP's light effects) | `~/Library/Application Support/DropDeck/settings.json` |
| Favourites, your tags and tag corrections, plays, holds and speed results | `~/Library/Application Support/DropDeck/library.sqlite` |
| Imported presets, a folder for each pack | `~/Library/Application Support/DropDeck/Presets/` |
| Their textures, a folder for each pack | `~/Library/Application Support/DropDeck/Textures/` |
| Fixture types made or imported, and a copy of each GDTF file read | `~/Library/Application Support/DropDeck/Fixtures/` |
| Thumbnails | `~/Library/Caches/DropDeck/thumbs/` |
| Text layers, drawn as pictures | `~/Library/Caches/DropDeck/overlays/` |
| A downloaded update, and the version the last one replaced | `~/Library/Caches/DropDeck/Updates/` (the replaced version in `previous/`) |
| Logs | `~/Library/Logs/DropDeck/` |

- To open your user Library, hold Option in Finder's **Go** menu and choose **Library**.
- Right-click a pack in the library list › **Reveal** to open its folder.
- DropDeck knows each preset by what is in its file. A renamed or moved preset keeps its favourite, tags and plays; an edited one keeps your own data and is checked again.
- A setting that can't be read goes back to its default at the next start and the rest stay as they were. A message says so, and the file as it was is kept beside it as `settings.broken.json`.
- The caches can go: DropDeck makes thumbnails and text layers again when it needs them.
- Pictures on pads and layers, and texture folders you added, stay where they are on your Mac. DropDeck reads them there.

## Log files

Each part of DropDeck writes its own log in `~/Library/Logs/DropDeck/`:

| File | Written by |
| --- | --- |
| `console.log` | The controls, with the lights, MIDI and the phone remote |
| `engine.log` | The output |
| `thumbnailer.log` | The preset check |
| `previewer.log` | Hover previews |
| `updater.log` | Installing an update |

A log past 4 MB starts afresh the next time that part starts, and the old one is kept beside it as `.old.log` (`console.old.log`). **Open logs** in the [Performance panel](Performance-panel-and-messages) opens the folder. The logs also note slow frames and the Mac's heat, minute by minute, which helps when you [ask for help](Troubleshooting#getting-help).

## Backing up

Your presets, tags, favourites, settings and fixture types are all in `~/Library/Application Support/DropDeck`. Time Machine backs it up with the rest of your user folder. To copy it by hand, quit DropDeck first, so the library is written in full, then copy the folder. The caches and logs don't need backing up.

Back up the pictures your pads and layers use, and any texture folders you added, as well: they stay where you keep them.

## Moving to another Mac

Migration Assistant moves DropDeck's folders with your user account. To move them by hand:

1. Quit DropDeck on both Macs.
2. Install DropDeck on the new Mac (see [Getting started](Getting-started)).
3. Copy `~/Library/Application Support/DropDeck` from the old Mac to the same place on the new one. If DropDeck has run there already, replace its folder.
4. Copy the pictures your pads and layers use, and any texture folders you added, to the same places, or pick them again in DropDeck.
5. Open DropDeck. macOS asks again for the microphone, the camera and the local network: allow them.
6. Scan the phone remote's QR code again, and if the fixtures don't answer, choose the network port again on the Lights window's Connection page.

Thumbnails aren't moved; DropDeck makes them again.

## Starting afresh

To start as a new install while keeping your old setup:

1. Quit DropDeck.
2. Rename `~/Library/Application Support/DropDeck`, for example to `DropDeck old`.
3. Open DropDeck. It starts empty, with the welcome screen.

To go back, quit DropDeck, remove the new folder and give the old one its name again. To see the welcome screen without losing anything, use **Show welcome** in Setup › App.

## Uninstalling DropDeck

1. Quit DropDeck and drag it from Applications to the Trash.
2. To remove your presets, settings and logs as well, move these folders to the Trash: `~/Library/Application Support/DropDeck`, `~/Library/Caches/DropDeck` and `~/Library/Logs/DropDeck`.

DropDeck's switches in **System Settings › Privacy & Security** stay until you turn them off.

## Coming from an older DropDeck

Older versions read preset folders where they were. The first launch of a newer version moves those folders into the library, one pack each, bringing favourites, tags, thumbnails, the cue list and playlists along; the original folders are left as they were. A folder it can't find is left out: import it when it's back and its details return with it.

## Privacy

- DropDeck has no account and sends nothing about you, your library or your show.
- Looking for an update asks GitHub for the latest release. The request carries DropDeck's version number and nothing else. **Update alerts** in Setup › Updates turns looking off, and an update downloads only when you press **Update**.
- The sound is read live to follow the beat. It is never recorded.
- A camera's pictures are never saved. They go to the output and to the small pictures in the Overlays tab and on the pads, and nowhere else. **Remove background** runs on the Mac.
- The phone remote is off until you switch it on. It answers only the Mac itself and phones on the Mac's own network that have the pairing code, which is never sent over the network, and its page loads nothing from anywhere else.
- The lights send only through the network port you choose.
- The logs stay on your Mac. They name your presets, folders and network ports, so read them before you share them.
