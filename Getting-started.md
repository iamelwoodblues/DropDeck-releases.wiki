This page takes you from the download to your first show.

## Requirements

- A Mac with Apple Silicon on macOS 26 or later.
- A second display, projector or TV for the output. Without one, the output plays in a window.
- Sound for DropDeck to hear: a microphone or an audio interface, or *Mac audio*, whatever the Mac itself plays.
- A folder of MilkDrop presets. DropDeck comes with none; the welcome screen points to a free pack.
- If you want them: a MIDI controller, a phone on the same Wi-Fi, and DMX fixtures (DMX is the signal stage lights use) with an Art-Net or sACN node; see [Lights](Lights).

## Install

1. Download `DropDeck-<version>-macOS-AppleSilicon.zip` from the [latest release](https://github.com/iamelwoodblues/DropDeck-releases/releases/latest).
2. Unzip it and drag **DropDeck** to Applications.
3. Open it. DropDeck isn't notarised by Apple yet, so macOS refuses the first time: go to **System Settings › Privacy & Security** and click **Open Anyway**. After that it opens normally.

DropDeck updates itself from GitHub, as long as it is in Applications or another folder you can change. When a newer DropDeck is out, it says so as it starts, or lights **UPDATE** in the status bar; see [Updates](Output-and-the-Setup-tab#updates).

## The welcome screen

<img src="images/welcome.jpg" width="760" alt="The welcome window: Get presets, the Drop folder area and Basics">

The welcome screen opens each time DropDeck starts until you tick **Never show**. **Setup › App › Show welcome**, or **Show welcome** in the Help window, brings it back.

- **Get presets** (**Add presets** once you have some): **Download ↗** opens [Cream of the Crop](https://github.com/projectM-visualizer/presets-cream-of-the-crop), a free pack of about 9,800 presets, and three steps say how to download, unzip and import it.
- **Drop folder**: drop a folder there, or click **Choose folder…**. DropDeck keeps its own copy, so the download can go to the Trash afterwards.
- **Basics**: Cue, Take, or go Auto.

## Importing your first presets

The import runs inside the welcome window. It first looks through the folder and says what it found:

| Found | What happens |
| --- | --- |
| New presets, and new textures (pictures presets use) | Copied into a pack you name, keeping their subfolders. Given the name of a pack you have, they join it; DropDeck warns you first |
| Other pictures: photos, screenshots | Listed by name and left where they are, never copied or moved to the Trash |
| Presets already in your library, whatever they are called | Skipped |
| Textures another pack already has | Added to this pack as well, taking no more room on the disk |
| Same name, different contents | Imported as "Name (2)" |
| Files only stored online (iCloud Drive, OneDrive) | Skipped: download them in Finder, then import again |
| Files larger than 64 MB | Skipped, as files that couldn't be read |
| Presets you deleted before | Left out, unless you tick **Restore** |

Each pack keeps its own textures, and its presets draw with those first. Two packs can have different pictures under one name.

A picture counts as a texture when a preset in the folder names it, when it sits in the same folder as a preset, or when it is in a folder with "texture" in its name. A Photos library in the folder is never looked into.

Name the pack and click **Import**. DropDeck verifies each copy against the original. Then **Trash originals** moves to the Trash only the files now safely in your library; **Keep** leaves them.

## First start

- **Allow microphone access** when macOS asks, so DropDeck can hear the music. For *Mac audio*, it asks for Screen & System Audio Recording instead.
- macOS may also ask the first time you use a camera, the lights (local network) or the phone remote (incoming connections). Click **Allow**.
- DropDeck makes thumbnails and checks presets while you work, also while something is live (**Live checks**, default on). **STOP OUTPUT** checks much faster: before a gig, stop the output and let it check the whole library. See [Checking presets](Checking-presets).

## Your first show

1. Plug in the second display. The output goes full screen there; with one display it plays in a window behind the controls.
2. Click a preset to cue it in **Preview**, which only you see.
3. Press **Space**, or click **TAKE**, to blend it into PROGRAM on the beat.
4. Or click **AUTO**, and DropDeck changes presets by itself.
5. Press **?** for the main shortcuts, or see [Keyboard shortcuts](Keyboard-shortcuts).
