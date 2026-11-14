DropDeck **checks** every preset on your Mac: it plays it briefly to a test beat, times it, and tags what it looks like. The results drive the tile badges, the filters, the sorts, the hover card and what Auto will play. A preset not measured yet is marked *not checked yet*.

## When the check runs

| Situation | How it runs |
| --- | --- |
| Output on | Gently in the background, for thumbnails and problems. While a preset is live it holds off, unless **Setup › Check presets while live** is ticked (off by default, giving the show the whole Mac). Presets on screen in the library still get thumbnails |
| Output off (STOP OUTPUT) | At full speed, one checker per performance core |
| You ask | **Check…** in the library toolbar: *Check this list* or *Check all presets*. Or right-click a preset › **Check again** |

The status bar shows *Checking 1,204 of 9,800 · about 3 min left* with **pause** and **Stop**. With the output off, PROGRAM shows the same progress. Before a gig, stop the output and let it check the whole library.

## What a check does

Each preset plays to a built-in test beat, first at double speed, then at normal speed, then through a breakdown without drums, and with the drums again. While one preset is being timed it has the machine to itself, so timings are fair. From that run DropDeck measures:

- **Speed** at your output resolution: the time per frame on this Mac.
- **Colours**: how much of the picture each hue takes over the run.
- **Brightness** and how often it dips dark or blacks out.
- **Motion**: zoom, spin and drift, read as tunnel, zoom out, spin, spiral, drift, kaleidoscope, warp or still; plus pace and detail.
- **Beat**: how strongly it follows the kick and hi-hats, and how it changes between drums and breakdown.
- **Flashing**, with a photosensitivity-style flash count.

## Speed badges: heavy and too slow

Two presets play at once during a transition, so each gets a share of the frame budget.

| Badge | Means | What DropDeck does |
| --- | --- | --- |
| *(none)*, smooth | Fits comfortably | Plays at full resolution |
| **heavy** | Over 45% of the frame budget at full resolution | Plays at a lower resolution ("plays at 70%") when *Adaptive resolution* is on. **Avoid heavy presets** keeps it out of Auto |
| **too slow** | Over 90% of the budget even at half resolution | Skipped by Auto; hidden by the *Hide too slow* filter |

A preset can also become heavy live: if it runs slowly on the output, DropDeck says so and marks it.

**Reviewing heavy presets.** *Setup › Library › Review N heavy presets…* lists them with their render scale, frame time and why they were flagged. Tick some (*Tick 100% and above*, *Tick all*, *Tick none*), then **Check N again** to measure them afresh, or **Unflag without checking** to trust them now; they are flagged again if they still struggle.

## Presets that fail

| Health | Meaning |
| --- | --- |
| Fails to load | The visuals engine refused the file |
| Crashed when played | It crashed a checker, the hover preview or the output |
| Froze when played | It hung the renderer |

Failed presets go to **Needs attention** and Auto skips them. If a preset takes the output down, DropDeck names it, won't use it again, and restarts the output.

## Tags

Every checked preset gets these tags:

| Tag | Values |
| --- | --- |
| Colours | Up to three dots on a tile (the strongest), plus a rainbow dot for four or more hues or a preset that runs through the spectrum |
| Brightness | very dark, dark, light |
| Darkness | Stays lit, Dips dark, Blacks out |
| Motion | Tunnel, Zoom out, Spin, Spiral, Drift, Kaleidoscope, Warp, Still |
| Pace | Slow, Medium, Fast |
| Detail | Minimal, Balanced, Busy |
| Beat | Strong beat, Loose beat, Ignores beat |
| Driven by | Bass, Hi-hats, Overall level, Mixed |
| Flashes | No flashes, Some flashes, Strong flashes (shown as an amber or red bolt, and ⚠ on the phone) |
| Textures | A slashed-picture mark when a texture the preset needs is missing |

DropDeck shows only what the tags hold; it never guesses.

## Three stages: check, Preview, live

After the check, each preset is **watched** twice more for about eight seconds, once each, while music plays and nothing is laid over it:

1. **In Preview**, once it has waited there about six seconds (a preset's first seconds aren't its usual look). It needs Preview drawing at least 24 pictures a second, which the default half-rate Preview does at a 60 fps output, and no look changes or picture-altering effects.
2. **Live**, with no transition, strobe, overlays or pads. Live has the last word.

A small **heartbeat** beside the icons under PREVIEW or PROGRAM shows a watch is running.

- **Colours are pooled** from the check and every watch, so a slowly cycling preset shows every colour it passes through. Every colour with a real share counts for the colour filter; four or more hues make it a rainbow.
- For brightness, darkness and flashing, the check stays the reference. A watch overrides it only when it clearly disagrees (the far side of dark or light, clearly more flashing, or going dark), and a watch never takes a warning away.
- What Preview saw stands until the preset has been live; live is then judged against the check, not Preview.
- Motion and beat tags always stay the check's.
- A preset the check never measured gets its colours, brightness and flashing from the watches.

The hover card's SOURCE row says where the tags came from: quick check, older check, watched in Preview, watched live, refined in Preview and live, and whether any were corrected by hand.

## The hover card

Rest the mouse on the icons under PREVIEW or PROGRAM. They spread open into rows: LOOK, MOTION, MUSIC and the warnings first, then SPEED, FILE, PLAYED, NOTE, TAGS, PACK and SOURCE. When there is more than fits, it pans along, and it folds away a moment after you move off.

## The Info tab

Select a preset and press **I** (or right-click › Tags › More tags…) to see everything about it in the side panel's **Info** tab:

- **Cue**, **Take now**, **Favourite** and **Check again** buttons.
- **Your tags**: toggle them, or type a **New tag** and click **Add**.
- **Tags**: Brightness, Motion, Pace, Detail, Beat, Driven by, Flashes and Darkness, each a dropdown. Pick a value to correct a tag; it sticks. *As measured* undoes it, and **Undo all corrections** undoes them all.
- **Measurements**: the raw numbers behind the tags.
- **Speed on this Mac**, **File** (with its textures, and any that are missing), and **Played** (plays, holds, pulled early, last played).
- **Quick tags**: the numbered tags you reach from the right-click menu, the phone and MIDI.

## Skip in Auto, and warnings

- **Skip in Auto** (right-click a preset, or the menu on PROGRAM) keeps a preset out of Auto without deleting it. It moves to *Needs attention*. **Allow in Auto** brings it back.
- **Clear warning** clears a preset's skip, heavy mark and failure, so Auto tries it again.
