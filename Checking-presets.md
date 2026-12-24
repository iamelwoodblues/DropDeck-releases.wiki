DropDeck **checks** every preset on your Mac: it plays it for a moment to a test beat, times it, and tags what it looks like. The results drive the badges, the filters, the sorts, the captions and what Auto plays. A preset the check hasn't reached yet is *unchecked*.

## When the check runs

- **While you work**, one preset at a time. While something is live, only with **Live checks** on (in **Check…** and **Setup › Library**; default on), and it gives way to the show: it waits during a transition, while the picture stutters, a camera is live or the Mac is hot, and doesn't time speed.
- **For the tiles on screen**, first: a tile with no thumbnail is checked next, with **Live checks** off too. While something is live it gives way to the show in the same way.
- **With the output off**, at full speed, timing speed too. While the Mac is hot (HEAT red), it waits for it to cool before timing.
- **When you ask**: **Check…** in the library's toolbar, or right-click › **Check again**.

The status bar shows *Checking 1,204 of 9,800 · about 3 min left*, with pause and, for a check you asked for, **Stop**. It says *Cooling* while it waits for the Mac.

## What each preset needs

- **Unchecked**: never checked.
- **Colours**: checked by an older DropDeck. Only its colours are read again, unless it has been played.
- **Speed at this size**: not yet timed at your output size. A change between 720p, 1080p, 1440p and 4K needs a new timing, taken with the output off.

**Check…** has **Check shown** (what each shown preset needs), **Check colours** (when some need it) and **Check all**.

## What the check finds

| Tag | Values |
| --- | --- |
| Colours | Up to three dots on a tile, and a rainbow dot for four or more colours |
| Brightness, Darkness | very dark, dark or light; Stays lit, Dips dark or Blacks out |
| Motion, Pace, Detail | The ways it moves; Slow, Medium or Fast; Minimal, Balanced or Busy |
| Beat, Reacts to | Strong beat, Loose beat or Ignores beat; what it follows most: Bass, Hi-hats, Overall level or Mixed |
| Flashes | Some or Strong, as an amber or red bolt (⚠ on the phone) |
| Textures | A slashed-picture mark when a texture it needs is missing |

Correct any tag in the [Info tab](The-preset-library#the-info-tab).

## Speed badges: heavy and too slow

During a transition two presets play at once, so each must fit in about half of each frame's time.

| Badge | Means | What DropDeck does |
| --- | --- | --- |
| *heavy* | Too slow for full resolution beside another preset | Plays at a lower resolution (*plays at 70%*) with **Adaptive resolution** on. With it off, **Avoid heavy** keeps it out of Auto if it won't fit at the render scale |
| *too slow* | Too slow even at half resolution | Kept out of Auto while **Avoid heavy** is on (default on); hidden by *Hide slow* |

The SPEED row in a preset's card also says whether a lower resolution would help, *spiky* when some frames take much longer than the rest, and *slow to load*. For a preset that didn't play when it was checked, it says *can't render* instead, and a note in the card and on the **Info** tab says why (*load fails*, *crashed* or *froze*). Adaptive resolution and render scale are in [Output and the Setup tab](Output-and-the-Setup-tab); Avoid heavy is in [Auto](Auto).

A preset that runs slowly live or in Preview is marked heavy too, and a message says so; but while a camera is live, the check runs or the Mac is warm (HEAT amber or red), every preset is slower, so it is only skipped until you quit.

## The Heavy presets window

**Setup › Library › Review *n* heavy presets…** opens **Heavy presets**: each heavy preset with its render scale, frame time and why it was marked. Tick some (**Tick ≥100%**, **Tick all**, **Tick none**), then:

- **Check again** (*Check 3 again*) times them afresh with the output off.
- **Clear** clears their heavy marks; ones still too slow are marked again.

## Presets that stay black

A preset black in Preview for 3 seconds, while music plays and nothing changes the picture, gets a strike; with **Exclude › Blackouts** on in the Auto tab, Auto skips it until you quit. A second strike, on another cue, moves it to *Needs attention › Stays black* until it is checked again. If it shows a picture in Preview at any time, its strikes are forgotten; **Check shown** in that list, **Clear warning** or **Check again** clears them too.

## Presets that fail

A preset that won't load (*Load fails*), crashes a check, the hover preview or the output (*Crashed*), or freezes the output (*Froze*) goes to *Needs attention › Can't render*, and Auto skips it. A check that crashes or hangs is tried once more by itself before it counts. If four presets in a row crash their checks, checking pauses: the Mac may be short of memory or its graphics may have failed. Press play in the status bar to go on. If a preset takes the output down, a message names it, DropDeck won't use it again, and the output restarts. **Check again** checks it afresh.

## Watching in Preview and live

After its check, DropDeck watches each preset for about eight seconds twice, to refine its colours, brightness and flashing: in Preview, once it has waited there about six seconds, and then live, which has the last word. A heartbeat beside the caption's icons shows a watch is running.

A watch counts only while music plays and nothing else changes the picture: no transition, FX other than Strobe, Display effect, layer, pad or test picture. Watches need **Monitor fps** of 30 or more, and Preview's watch needs Preview at full rate (see **Half-rate Preview** in [Output and the Setup tab](Output-and-the-Setup-tab)).

Colours gather over the check and every watch; a watch changes brightness or flashing only when it clearly disagrees. Tags you corrected always stand.

The caption's source words, and a tile card's last line, say where a preset's tags came from: *quick check* (with *too slow to judge motion* or *showed black* when that happened), *older check*, *watched in Preview* or *watched live*, *refined in Preview*, *refined live* or both, and *some corrected by hand*.
