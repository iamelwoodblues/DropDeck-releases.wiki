DropDeck **checks** every preset on your Mac: it plays it briefly to a test beat, times it, and tags what it looks like. The results drive the tile badges, the filters, the sorts, the captions and tile cards, and what Auto will play. A preset not measured yet is marked *unchecked*.

## When the check runs

| Situation | How it runs |
| --- | --- |
| Output on | Gently, one preset at a time, while you work. While a preset is live it carries on only with **Live checks** ticked (in the **Check…** menu and *Setup › Library*; on for a new install), and gives way to the show: it waits while a transition runs, the picture stutters or drops frames, a camera is on the output, or the Mac is hot enough to slow itself down, and it never times speed during the show. Presets on screen in the library still get thumbnails |
| Output off (STOP OUTPUT) | At full speed, one checker per performance core, timing speed too. While the Mac is hot enough to slow itself down (HEAT red), it times nothing: it waits for the Mac to cool, so a timing taken hot doesn't stand, and presets on screen get their thumbnails without one |
| You ask | **Check…** in the library toolbar: *Check shown*, *Check colours* or *Check all*. Or right-click a preset › **Check again** |

The status bar shows *Checking 1,204 of 9,800 · about 3 min left* with a pause button, and **Stop** for a check you asked for; paused, it reads *Checking paused · 1,204 of 9,800*, and while it waits for the Mac to cool, *Cooling · 1,204 of 9,800*. With the output off, PROGRAM shows the same progress. Before a gig, stop the output and let it check the whole library.

## What each preset needs

One rule decides what the check has still to do, and the lists, the counts, the status bar and the log all use it:

- **Unchecked**: never checked.
- **Colours**: checked before 0.4.2, when the colour reading changed; its other tags stand, and only its colours are read again (about half the work of a check). A preset you have played has had its colours read from the screen already, so it needs nothing.
- **Speed at this size**: timed at another output size, or not yet. A result stays good for sizes within a third of its own pixels (a window a few pixels off the projector's size keeps it); 720p, 1080p, 1440p and 4K are each timed again, with the output off.

**Check…** gathers them: *Check shown* does whatever each preset in the list needs, *Check colours (N)* reads the colours of every preset that needs it, and *Check all* does the whole library. A preset that needs nothing is passed over.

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
| **heavy** | Over 45% of the frame budget at full resolution | Plays at a lower resolution ("plays at 70%") when *Adaptive resolution* is on. Without it, **Avoid heavy** keeps it out of Auto if it won't fit at the chosen render scale |
| **too slow** | Over 90% of the budget even at half resolution | Kept out of Auto while **Avoid heavy** is on (as it is at first); hidden by the *Hide slow* filter |

A preset can also become heavy as it plays: if it runs slowly on the output or in Preview, DropDeck says so and marks it, and **Avoid heavy** then keeps it out of Auto. While Preview times a preset, the check's own work waits, so the timing is the preset's own. While a camera is on the output, or the Mac is warm (HEAT amber or red), it is only skipped until you quit and timed again later, since either slows every preset: a warm room leaves no lasting marks. A mark made at another output size counts as a speed to take again, not as heavy.

**Reviewing heavy presets.** *Needs attention › Heavy* lists them, and *Setup › Library › Review N heavy presets…* shows them with their render scale, frame time and why they were flagged. Tick some (*Tick ≥100%*, *Tick all*, *Tick none*), then **Check N again** to time them afresh (with the output off; until then they keep their old timing and play), or **Unflag** to trust them now; they are marked heavy again if they still run slowly.

## Presets that stay black

A preset that stays black in Preview for 3 seconds, while music plays and nothing changes the picture (no Freeze, no Display change), gets a strike, and with *Exclude › Blackouts* on, Auto skips it until you quit. A second strike, on another cue, keeps it out until it is checked again: it moves to *Needs attention › Stays black*, and its tile has a black screen mark. If it shows a picture in Preview at any time (cue it by hand to see), its strikes are forgotten. *Check shown* in *Stays black* (or **Clear warning**, or **Check again**) clears them too, so Preview judges it afresh when it is next cued.

## Presets that fail

| Health | Meaning |
| --- | --- |
| Load fails | DropDeck couldn't load the file |
| Crashed | It crashed a checker, the hover preview or the output |
| Froze | It froze the output |

Failed presets go to **Needs attention › Can't render** and Auto skips them. If a preset takes the output down, DropDeck names it, won't use it again, and restarts the output. *Check shown* there (or **Check again**) checks them afresh from scratch.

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
| Driver | Bass, Hi-hats, Overall level, Mixed |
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

The caption's *source* words, and the last line of a tile's card, say where the tags came from: quick check, older check, watched in Preview, watched live, refined in Preview, refined live or refined in Preview and live, and whether any were corrected by hand.

## The caption

Rest the mouse on the icons under PREVIEW or PROGRAM. They spread apart in one line with their words: the look, movement, music and any warnings first, then speed, file, played, your tags, pack and source. When the line is wider than the picture it pans to and fro; it folds away a moment after you move off.

<img src="images/caption.jpg" width="380" alt="PROGRAM's caption opened out: the preset's colours, movement and pace beside their icons">

## The Info tab

Select a preset and press **I** (or right-click › Tags › More tags…) to see everything about it in the side panel's **Info** tab:

- **Cue**, **Take**, **Favourite** and **Check again** buttons.
- **Custom tags**: toggle them, or type a **Tag** and click **Add**.
- **Tags**: Brightness, Motion, Pace, Detail, Beat, Driver, Flashes and Darkness, each a dropdown. Pick a value to correct a tag; it sticks. *As measured* undoes it, and **Undo corrections** undoes them all.
- **Measurements**: the raw numbers behind the tags.
- **Speed**, **File** (with its textures, and any that are missing), and **Played** (plays, holds, pulled early, last played).
- **Quick tags**: the four numbered tags you reach from the right-click menu, the phone and MIDI. Type in a field to rename one.

## Skip, Allow and warnings

- **Skip** (right-click a preset, or the menu on PROGRAM) keeps a preset out of Auto without deleting it. It moves to *Needs attention*. **Allow**, in the same two menus, brings it back.
- **Clear warning** clears a preset's skip, heavy mark and failure, so Auto tries it again.
