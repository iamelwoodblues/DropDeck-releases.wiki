The library fills the lower part of the console: the list on its left picks which presets the tiles show, and the toolbar above them searches, sorts and filters. DropDeck keeps its own copy of every preset, in packs, and knows each by what is in the file, so its favourite, tags, plays and thumbnail stay with it if it is renamed or moved.

## Importing more presets

Click **+** beside *Library* and choose **Import presets…**, or drag a folder onto the window. The import runs as in [Importing your first presets](Getting-started#importing-your-first-presets).

## The library list

It holds **All presets**, **Favourites**, the **Cue list** with your playlists under it, **Recently played** (the last 300), **Needs attention** (with a row for each reason: *Skipped*, *Can't render*, *Stays black*, *Heavy*), **Unchecked**, and **Folders**: each pack and its subfolders.

Right-click a pack for **Rescan** (read it from disk again), **Reveal** or **Delete pack…**, and a subfolder for **Delete folder…**. Drag the line beside the list to resize it. If the pack or folder shown goes from the library, All presets is shown.

## The toolbar

| Control | What it does |
| --- | --- |
| Search | Matches the words you type against preset names and folders, with or without their accents and underscores · ⌘F |
| Sort | The tiles' order; default Name. See [Sorting](#sorting) |
| Detail | How much a tile shows: the name, a line of tags, or chips as well. Default Standard |
| Thumbnail size | Shown when there is room; pinching over the tiles works too |
| Preset Filters | See [Preset Filters and similar looks](Preset-Filters-and-similar-looks) |
| Speed filter | *Hide slow* hides presets too slow for this Mac, *Smooth only* heavy ones too. It starts on *Hide slow*. **Needs attention** ignores it, so heavy presets can be found there |
| **Check…** | Checks presets, and holds the **Live checks** switch. See [Checking presets](Checking-presets) |

The number beside **Check…** is how many presets are shown. The numbers in the list at the left count every preset, whatever the filters hide.

When the filters hide every preset in a list, the library says *All hidden*: **Clear** lets the Preset Filters go, and the speed filter too if it hides them all.

## Sorting

- *Recommended* favours favourites and presets you hold or play often, and sinks ones pulled early, skipped or broken.
- *Most played*, *Most held* and *Recently played* come from your takes. A take counts a play, holding a preset counts once a play, and taking it off by hand within 8 seconds counts as *pulled early*.
- *Lightest first* sorts by how hard a preset works your Mac, *Slowest first* by pace, and *Beat strength* puts presets that lock to the beat first.
- *Shuffle* gives a random order, kept when DropDeck is closed; pick it again for a new one.

Unchecked presets go last in the orders that use tags.

## Tiles

![Tiles at Detail: Detailed, with the card of the tile under the mouse](images/tiles-detailed.jpg)

Badges mark a tile *PREVIEW* or *LIVE*, and *heavy* or *too slow*. At the top left, a purple star marks a favourite and ⚠ a preset skipped or failed; at the bottom left are the marks for flashing, a missing texture and Stays black.

Rest the mouse on a tile and the preset plays in its thumbnail (**Hover preview** in [Setup](Output-and-the-Setup-tab) turns this off), with a card of its tags, warnings, plays and where its tags came from.

## Working with a preset

Click a tile to cue it; double-click to take it too. The arrow keys move through the tiles, **Return** cues, **S** favourites and **I** opens the Info tab; the selection stays on its preset when the list reorders. The right-click menu also has:

- **Remove**, **Move up** and **Move down**, in the cue list or a playlist.
- **Add to ›** the cue list, a playlist, or **Create playlist** with this preset in it.
- **Find similar**; see [Find similar](Preset-Filters-and-similar-looks#find-similar).
- **Skip** or **Allow**, and **Clear warning**; see [Skip, Allow and warnings](#skip-allow-and-warnings).
- **Tags ›**: the quick tags and your custom tags, and **More tags…**.
- **Check again**, **Redo thumbnail**, **Reveal** (shows the file in Finder) and **Delete…**.

## Favourites and custom tags

- Favourite a preset with right-click › **Favourite** or **S**, or the live one with **F** or **FAVOURITE**.
- **Custom tags** are hashtags you add. Four quick tags come ready, *#Intro*, *#Peak*, *#Chill* and *#Closer*, in the right-click menu's **Tags**, on the phone and on MIDI. Add more in the Info tab. Custom tags show in Preset Filters.

## The cue list and playlists

The **cue list** is your running order for the night: right-click presets › **Add to › Cue list**, and reorder them with **Move up** and **Move down**. Auto can play from it.

- To keep it, type a **Name** in the *CUE LIST* strip above the tiles and click **Save**. **Clear** empties it.
- An open playlist's *PLAYLIST* strip renames it, and has **Load** (replace the cue list with it), **Add** (add it after the cue list), **Update** (replace it with the cue list) and **Delete…**. Right-click a playlist in the list for the same.
- **+ › Create playlist** makes an empty one. **+ › Make playlist** and **+ › Add all** take the presets shown now, in order, whatever narrowed them.

Each holds a preset once. When the library is read, presets whose files have gone leave the cue list and the playlists, and the log says how many; those on a disk that isn't connected stay.

## The Info tab

Select a preset and press **I** (or right-click › **Tags › More tags…**) for everything about it in the side panel's **Info** tab:

- **Cue**, **Take**, **Favourite** and **Check again**.
- **Custom tags**: switch them, or type a **Tag** and click **Add**.
- **Tags**: a dropdown for each. Pick a value to correct a tag for good; *As measured* undoes one, **Undo corrections** all of them.
- **Speed**, **File** and **Played**. File names any missing textures: add the folder they are in under **Setup › Library › Texture folders** (see [Output and the Setup tab](Output-and-the-Setup-tab)).
- **Quick tags**: type in a field to rename one.

## Skip, Allow and warnings

- **Skip**, in a preset's menu or PROGRAM's, keeps it out of Auto without deleting it; it moves to *Needs attention › Skipped*. **Allow** lets Auto pick it again.
- **Clear warning** clears a preset's skip, heavy mark, failure and Stays black, so Auto can pick it again.

## Deleting presets

**Delete…**, **Delete pack…** and **Delete folder…** ask first. The files go to the Trash (a pack's textures too, except those a preset of another pack draws with), their favourites, tags and plays are forgotten, they leave the cue list and playlists, and imports skip them unless you tick **Restore**. To keep a preset out of Auto only, use **Skip**. Deleting a playlist asks first too, and its presets stay in the library.
