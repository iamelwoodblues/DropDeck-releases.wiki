You need an Apple Silicon Mac on macOS 13 or later, a second display (optional), and a folder of MilkDrop presets. DropDeck comes with no presets; the welcome screen points to a free pack.

## Install

1. Download `DropDeck-<version>-macOS-AppleSilicon.zip` from the [latest release](https://github.com/iamelwoodblues/DropDeck-releases/releases/latest).
2. Unzip it and drag **DropDeck** to Applications.
3. Open it. DropDeck isn't notarised yet, so macOS refuses the first time. Go to **System Settings › Privacy & Security** and click **Open Anyway** (on macOS 13 and 14 you can Control-click the app and choose **Open**). After that it opens normally.

## The welcome screen

The welcome screen opens on first launch. It has three parts:

- **Get your presets** links to [Cream of the Crop](https://github.com/projectM-visualizer/presets-cream-of-the-crop), about 9,800 free presets, with three steps: download (Code › Download ZIP), unzip, import.
- **Drop a folder of presets here**, a dashed box you drop a folder on, or click **Choose folder…**. DropDeck keeps its own copy, so the download can go to the Trash afterwards.
- **How it works**: Cue, Take, or go Auto.

Tick **Don't show this again** to skip it. Bring it back from **Setup › App › Show the welcome screen** or from the help window.

## Importing your first presets

The import runs inside the welcome window, one step after another. It first surveys the folder and shows what it found:

| Found | What happens |
| --- | --- |
| New presets | Copied into a pack you name, keeping their subfolders |
| Presets already in your library | Skipped. A preset counts as the same when its contents match, whatever it is called |
| Same name, different contents | Imported as "Name (2)" |
| Duplicates within the folder | Counted once |
| New textures | Copied with the pack |
| Files only stored online (iCloud Drive, OneDrive) | Skipped: download them in Finder, then import again |
| Presets you deleted before | Left out, unless you tick **Bring them back** |

Name the pack (default "Imported presets") and click **Import**. Each copy is read back and checked. When it finishes, DropDeck offers **Move originals to the Trash**: only files now safely in your library go; anything else in that folder stays. New presets are checked in the background.

## First start

- **Allow microphone access** when macOS asks, so the visuals can hear the music. For *This Mac's audio*, macOS asks for screen and system audio recording permission instead.
- DropDeck makes thumbnails and checks every preset in the background. Click **STOP OUTPUT** (top right) to let it check much faster.

## Your first show

1. Plug in the second display. The output goes full screen there automatically. With one display it plays in a window behind the controls.
2. Click a preset to **cue** it in Preview. Only you see Preview.
3. Press **Space** (or click **TAKE**) to blend it onto PROGRAM on the beat.
4. Or click **AUTO** and DropDeck changes presets by itself on the bar or phrase.
5. Press **?** any time to see every shortcut.
