**Auto** runs the show by itself: it keeps the next preset waiting in Preview and takes it live on the beat, every so many beats, bars or phrases. Switch it on with **MANUAL | AUTO** in the top bar, or **A**, and set it up in the side panel's **Auto** tab.

## How Auto runs

1. Auto cues the next preset in Preview (*Preparing next…*) and waits until it plays smoothly there (*Checking next…*). With **Blackouts** excluded, it also waits for a picture.
2. Once the live preset has played for the **Interval**, Auto takes Preview on the next bar or phrase (*Mixing…*). The top bar counts down to it: *Next in 12 beats*.
3. If Preview isn't ready in time, Auto waits for the next bar.

With nothing live, Auto takes at once. It pauses while the output is off (*Paused*) and waits while BREAKDOWN or DROP plays.

- Click a preset to choose what comes next; Auto takes it at the usual time. One chosen during a mix loads once the mix ends, and Auto keeps it. Auto replaces a choice only if it hasn't loaded 5 seconds after it could start.
- **Cue another**, at the foot of the tab, picks a different preset for Preview.
- **HOLD** (**H**) keeps the live preset until you release it (*Held*).
- **TAKE** and **CUT** work at any time.

## Transitions, Breakdown and Drop

The tab starts with **Transition**, **Length** and **Start**, which TAKE uses too. [Preview and PROGRAM](Preview-and-PROGRAM) explains them, and what BREAKDOWN and DROP do.

| Setting | What it does |
| --- | --- |
| Random transitions | Auto picks each change's transition from the ones you tick; TAKE keeps the Transition. Default off. |

Under **Breakdown** and **Drop**, the tab sets how long each moment lasts and, once the rig has fixtures, its **Light effect**. [BREAKDOWN and DROP](Preview-and-PROGRAM#breakdown-and-drop) explains each setting.

## Interval and list

| Setting | What it does |
| --- | --- |
| Interval | How often Auto changes. 1 to 64 beats, bars or phrases, from one take to the next; or 2 to 600 seconds, from the end of the transition. Default 8 bars. |
| No beat | How long each preset plays without a steady beat. 5 to 180 s; default 30 s. |
| Order | How Auto picks; see [Auto orders](#auto-orders). Default *Shuffle*. |
| From | *Browser view*, *All presets*, *Favourites* or *Cue list*. Default *Browser view*. |

*Browser view* plays whatever the library shows, with its folder, playlist, search, Preset Filters and speed filter, and follows it as it changes; an empty view plays every preset. The other lists ignore the library's filters, so the speed filter (*Smooth only*, say) keeps heavy presets out of Auto only with *Browser view*.

## Drops, heavy presets and Exclude

Three switches follow **From**, then **Exclude**.

| Setting | What it does |
| --- | --- |
| Drop cuts | Takes the next preset on the beat when the bass returns, if the live one has played 4 seconds. Default off. |
| Avoid heavy | Skips presets too slow for this Mac. Default on. |
| Match music | Picks calm presets in breakdowns, and punchy ones (strong on the beat, or fast) around drops. Default off. |
| Exclude | Keeps out *Flashing* presets, those with *Missing textures*, and *Blackouts*: presets that are black or stay black in Preview. Default all off. |

## Auto orders

| Order | How it picks |
| --- | --- |
| Shuffle | Every preset once, in a random order |
| Random | Any preset, but none played lately |
| In order | Down the list, then from the top again |
| Flow | Presets close in look and energy to the one before, none twice until all have played |

**In order** keeps its place through BREAKDOWN, DROP and presets you take from outside the list. Taking one in the list by hand moves its place there. A list sorted by plays (*Recently played*, *Most played*) is followed in the order it had when Auto began, since each take reorders it.

**Flow** keeps the show smooth: each pick is near the last in colour, brightness, movement, flicker and beat. It picks among the four nearest, so the set still varies. *Match music* counts in Flow too.

**Shuffle** and **Flow** carry on when their list changes, as *Recently played* and *Most played* do with each take: presets that have played wait until the rest have, and ones that join the list get their turn.

## What Auto never plays

- Presets marked **Skip**, and presets that failed to load, crashed or froze.
- With **Avoid heavy** on: **too slow** presets, presets marked heavy while they played, and, with **Adaptive resolution** off, **heavy** ones that can't keep up at the render scale.
- Whatever **Exclude** names; **Blackouts** leaves out [presets that stay black](Checking-presets#presets-that-stay-black).

If nothing is left to play, DropDeck says so: pick another list, or allow presets you skipped.
