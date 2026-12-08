DropDeck keeps its own copy of every preset you import, in packs, and recognises each preset by what is in the file rather than its name. A preset's favourite, tags, play history, speed results and thumbnail stay with it even if it is renamed or moved.

## Importing more presets

- Click **+** next to *Library* and choose **Import presets…**, or
- drag a folder of presets onto the DropDeck window.

Either way the import opens in the welcome window and works as in [Getting started](Getting-started): survey, name the pack, copy, then offer to move the originals to the Trash. Any folder of `.milk` or `.prjm` files works, subfolders included.

## The library list

The list on the left of the library picks what the tiles show. Drag the line between the list and the tiles to make it wider or narrower. In a narrow window it stops where the toolbar above the tiles would no longer fit.

| Row | Shows |
| --- | --- |
| All presets | Everything in the library |
| Favourites | Starred presets |
| Cue list | Your running order, with saved playlists indented under it |
| Recently played | The last 300 presets played, newest first |
| Needs attention | Presets that need you to look: kept out of Auto with Skip, failed to load, crashed or froze, stay black in Preview, or marked heavy (too slow in Preview or live while the Mac was cool and nothing else slowed it). While it is open, a row under it for each reason that has presets: **Skipped**, **Can't render**, **Stays black**, **Heavy** |
| Unchecked | Presets still waiting for their check |
| Folders | Each pack, with its subfolders folding open underneath |

Right-click a pack for **Rescan** (reads the library from disk again), **Reveal** or **Delete pack…**, and a subfolder for **Delete folder…**.

## The toolbar

| Control | What it does |
| --- | --- |
| Search | Matches every word you type against preset names and folders · ⌘F |
| Preset Filters | Narrows the list by look, motion and tags; see [Preset Filters](Preset-Filters-and-similar-looks) |
| Sort | Name, Folder, Recommended, Most played, Most held, Recently played, Lightest first, Slowest first, Beat strength or Shuffle |
| Detail | How much each tile shows: Minimal (names only), Standard (colour dots, motion icons and a tag line) or Detailed (adds chips for motion, beat, driver, detail, darkness and your tags) |
| Thumbnail size | A slider, shown when there is room. Pinching on the trackpad over the tiles works too |
| Speed filter | All presets, Hide slow, or Smooth only |
| Count | How many presets are shown |
| Check… | **Check shown** (what each preset in this list needs), **Check colours** (presets whose colours are out of date) or **Check all** (the whole library), on this Mac, and **Live checks**; see [Checking presets](Checking-presets) |

**Sorting notes.** *Recommended* favours favourites, presets you hold and presets you play often, and sinks presets pulled early, skipped or broken. *Lightest first* sorts by how hard a preset works your Mac. *Slowest first* sorts by pace. *Beat strength* puts presets that lock to the beat first. Unchecked presets go last in the tag-based sorts. *Shuffle* gives a random order; pick it again for a new one.

## Tiles

Each tile shows the preset's thumbnail and name, and as much of its tags as *Detail* allows. Badges mark a tile **PREVIEW** or **LIVE**, and **heavy** or **too slow** when the check found it slow on this Mac. At the top left, a purple star marks a favourite and ⚠ a preset that is skipped or failed; at the bottom left sit the flash and missing-texture marks. A preset still being checked says *checking…*; one that can't render says *can't render*.

Rest the mouse on a tile to see it **playing live** in the thumbnail (turn this off with **Hover preview** in Setup), with a card of its tags: LOOK, MOTION, MUSIC, SPEED, FILE, PLAYED, NOTE (its warnings), TAGS, and where the tags came from.

![Tiles at Detail: Detailed, with the card of the tile under the mouse](images/tiles-detailed.jpg)

## Working with a preset

| Do this | To |
| --- | --- |
| Click | Cue it in Preview |
| Double-click | Cue it and take it live |
| Arrow keys | Move through presets |
| Return | Cue the selected preset |
| S | Favourite or unfavourite the selected preset |
| I | Open everything about it in the Info tab |

The right-click menu has: **Cue** · **Take** · **Favourite** · **Remove**, Move up, Move down (in a list) · **Add to ›** (the cue list, each playlist, then **Create playlist**, a new playlist holding that preset) · **Find similar** · **Skip** / **Allow** · **Clear warning** · **Tags** (quick tags and More tags…) · **Check again** · **Redo thumbnail** · **Reveal** · **Delete…**.

**Double-click PROGRAM** to jump the library to the live preset: it is selected and scrolled to in the list you are in, or in All presets when your list, search or filters don't have it.

## Favourites and your own tags

- **Favourites**: right-click › Favourite, press **S** on a selected preset, or **F** (or the FAVOURITE button) for the live one. Favouriting the live one says so in a message (*Favourited: …* or *Unfavourited: …*), whether from the Mac, the phone or MIDI.
- **Custom tags** are hashtags you add yourself. Four quick tags come ready: **#Intro**, **#Peak**, **#Chill** and **#Closer** (rename them in the Info tab's **Quick tags**). Toggle them from the right-click menu's *Tags*; add new ones in the Info tab. Custom tags appear in Preset Filters, and MIDI can toggle quick tags on the live preset.

## The cue list and playlists

The **cue list** is your running order for the night. Right-click presets and choose **Add to › Cue list**; reorder them with Move up and Move down. Auto can play from it.

- To keep it, type a **Name** in the CUE LIST strip above the list and click **Save** (or right-click *Cue list* › **Save as…**); **Clear** empties it (so does right-click › **Clear cue list**). Saved playlists sit under the cue list.
- A playlist you show has a PLAYLIST strip above it: its name (type to rename it), how many presets it has, **Load** (replace the cue list with it), **Add** (after the cue list), **Update** (from the cue list) and **Delete…**, which asks **Delete** or **Keep**. Right-click a playlist in the list for **Load**, **Add**, **Update** or **Delete playlist**.
- **+ › Create playlist** makes an empty one; then right-click presets and choose *Add to ›* and the playlist.
- **+ › Make playlist** and **Add all** (to a playlist you pick) take every preset the library shows right now, in order, whatever narrowed it: a search, filters, a look or similar looks.

## Deleting presets

Right-click a preset and choose **Delete…**, or a pack or folder and choose **Delete pack…** / **Delete folder…**. After you confirm, the files go to the Trash, their favourites, tags and plays are forgotten, they leave the cue list and playlists, and future imports skip them (unless you tick *Restore*). What's live keeps playing until the next take. **Skip** is the gentler choice for a preset you just don't want Auto to play.

## Coming from an older DropDeck

Older versions read preset folders where they were. The first launch of a newer version moves those folders into the library, one pack each, bringing favourites, tags, thumbnails, the cue list and playlists along; the original folders are left as they were. A folder it can't find is left out: import it when it's back and its details return with it.
