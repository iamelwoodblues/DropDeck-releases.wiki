You need an Apple Silicon Mac on macOS 13 or later, a second display (optional), and a folder of MilkDrop presets. DropDeck comes with no presets; the welcome screen points to a free pack.

## Install

1. Download `DropDeck-<version>-macOS-AppleSilicon.zip` from the [latest release](https://github.com/iamelwoodblues/DropDeck-releases/releases/latest).
2. Unzip it and drag **DropDeck** to Applications.
3. Open it. DropDeck isn't notarised yet, so macOS refuses the first time. Go to **System Settings › Privacy & Security** and click **Open Anyway** (on macOS 13 and 14 you can Control-click the app and choose **Open**). After that it opens normally.

## The welcome screen

The welcome screen opens each time DropDeck starts, until you tick **Never show**. It has three parts:

- **Get presets** (**Add presets** once your library has some): **Download ↗** opens [Cream of the Crop](https://github.com/projectM-visualizer/presets-cream-of-the-crop), about 9,800 free presets, and three steps say what to do: download (Code › Download ZIP), unzip, import.
- **Drop folder**, a dashed box you drop a folder on (it reads *Release* while you drag one over it), or click **Choose folder…**. DropDeck keeps its own copy, so the download can go to the Trash afterwards.
- **Basics**: Cue, Take, or go Auto.

Tick **Never show** to stop it opening. Bring it back from **Setup › App › Show welcome** or from the help window.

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
| A file named like a preset or texture but larger than 64 MB | Skipped, and counted as a file that couldn't be read |
| Presets you deleted before | Left out, unless you tick **Restore** |

Name the pack (default "Imported presets") and click **Import**. Each copy is read back and checked. When it finishes, DropDeck offers **Trash originals**: only files now safely in your library go; anything else in that folder stays. New presets are checked while you work.

## First start

- **Allow microphone access** when macOS asks, so the visuals can hear the music. (A camera asks the first time you use one.) For *Mac audio*, macOS asks for screen and system audio recording permission instead.
- DropDeck makes thumbnails and checks presets while you work, holding off while a preset is live. Click **STOP OUTPUT** (top right) to check much faster.

## Your first show

1. Plug in the second display. The output goes full screen there automatically. With one display it plays in a window behind the controls.
2. Click a preset to **cue** it in Preview. Only you see Preview.
3. Press **Space** (or click **TAKE**) to blend it onto PROGRAM on the beat.
4. Or click **AUTO** and DropDeck changes presets by itself on the bar or phrase.
5. Press **?** any time for the main shortcuts.
