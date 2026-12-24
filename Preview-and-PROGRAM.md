Every change of preset goes through the two monitors at the top of the console. You cue a preset into **PREVIEW**, which only you see, then take it to **PROGRAM**, which the audience sees, with the buttons between them.

## Cueing a preset

- Click a tile, or select it with the arrow keys and press **Return**. It loads into Preview, dimmed and saying *Loading…* until it is ready.
- Double-click a tile to cue it and take it as soon as it has loaded.
- Right-click a tile and choose **Cue** or **Take**.
- With MIDI, **Cue next**, **Cue previous** and **Cue random** step through what the library shows.

With the output off, clicking a preset auditions it in Preview, whose badge says *Output off*; it stays there when the output starts again.

## Preview's speed check

While a preset waits in Preview, DropDeck times it: the badge says *Checking*, then *Preset too slow* if it can't keep up. It is then marked heavy, and Auto cues another in its place, at once or as soon as Auto is switched on. See [Speed badges](Checking-presets#speed-badges-heavy-and-too-slow).

## Taking it live

Press **TAKE** or **Space**, or double-click PREVIEW. How a take plays is set at the top of the **Auto** tab:

| Setting | What it does |
| --- | --- |
| Transition | How Preview blends into PROGRAM: Morph, Plasma, Circle, Sweep, Warp, Zoom blur, Crossfade, Cut, Black dip, Additive glow, Wipe, Luma burn, Zoom, Dissolve or Iris. Hover one in the list to see what it does. Default Morph. |
| Length | How long the blend takes; dimmed for Cut. 0.25 to 64 beats, or 0.1 to 30 seconds; default 8 beats. |
| Start | When the take starts: Now, or the next Beat, Bar or Phrase. Default Beat. |

While a take waits for its beat, TAKE says *WAITING* and counts down, and Preview's badge says *Next preset in 2.0 beats*: press TAKE again to go now, or click **cancel**. Cue another preset meanwhile and TAKE goes with that one, as soon as it is ready. While it mixes, PROGRAM says how far the T-bar has got (*MIXING 40%*); press TAKE again (*finish*) to finish at once. Auto can pick a transition at random; see [Auto](Auto).

![A take waiting for the phrase: TAKE says WAITING, and Preview's badge counts down](images/take-waiting.jpg)

When the take is through, the two swap: the preset that was live waits in Preview, marked *Previous*, and TAKE swaps back. **CUT** (or **X**) switches at once, still on the beat, bar or phrase Start sets.

## The T-bar

The T-bar beside TAKE fades Preview in by hand: drag it to the other end. It follows every take, easing in and out with TAKE's fill, so it rests at the end the next take starts from, and grabbing it during a take hands you the fade from where it is. A take pressed elsewhere (a key, MIDI, the phone) while you hold the T-bar takes it out of your hand. Let go part way and the mix holds there until you move it or press TAKE.

## HOLD and FAVOURITE

- **HOLD** (or **H**) keeps what's live: Auto won't change it, and calls off a change it had planned, until you press HOLD again. TAKE and CUT still work. PROGRAM shows *HELD* meanwhile. With nothing live there is nothing to hold, and a message says so.
- **FAVOURITE** (or **F**) stars the live preset, as the library's star does, and a message says so.

Right-click either for **Learn MIDI shortcut…** or **Unmap**; map other controls in [MIDI](MIDI-and-the-X-Touch-Mini).

## MASTER and FADE

**MASTER** is the output's level; double-click it for full. **FADE** (or **B**) fades the output to black, and back when pressed again, over the **Blackout fade** time in the [Display tab](Display-tab). PROGRAM shows *BLACKOUT* meanwhile. If the output restarts during a blackout, it comes back black.

## PROGRAM's menu

Right-click PROGRAM for **Favourite**, **Skip** or **Allow**, **Find similar**, and **Reveal**, which shows the preset's file in Finder. Double-click PROGRAM to find the live preset in the library, in your list or else in All presets. While a layer is selected in the Overlays tab, PROGRAM shows its handles instead; see [Overlays and pads](Overlays-and-pads).

## BREAKDOWN and DROP

Two buttons above TAKE for the music's big moments:

- **BREAKDOWN** (or **Z**) morphs to a calm, gently moving preset, starting on the beat, bar or phrase Start sets, and holds it. Meanwhile a preset for the drop loads into Preview, so DROP is instant.
- **DROP** (or **C**) cuts at once to a lively preset that follows the beat.

Pressed during a mix, either ends the mix there and goes on. One whose preset hasn't loaded after 8 seconds is called off, and a message says so.

| BREAKDOWN playing | DROP playing |
| --- | --- |
| <img src="images/breakdown.jpg" width="283" alt="BREAKDOWN playing: blue fills the button, which says until drop"> | <img src="images/drop.jpg" width="283" alt="DROP playing: the button lit orange, saying how many bars are left"> |

Each button's second line gives its length, then what is left (*5 beats left*), *until drop* or *end*.

### What they pick

Both pick from the whole library, whatever list Auto plays from, but only checked presets Auto may play: none skipped, broken, too heavy or left out by the Auto tab's **Exclude** switches. Neither takes a preset that stands still, is one flat colour, goes black or is missing a texture.

- BREAKDOWN: slow or medium pace and never flashes, the calmest first.
- DROP: medium or fast pace and follows the beat, the liveliest first.

Each takes one close in look to what is live and not played lately. When nothing fits, a message says so and the show carries on: check more presets, or exclude less.

### How long they last

Set in the Auto tab, under **Breakdown** and **Drop**:

| Setting | What it does |
| --- | --- |
| Morph (Breakdown) | How long the morph to the calm preset takes. 1 to 64 beats; default 8. |
| Length (Breakdown) | 1 to 128 seconds, beats, bars or phrases, *manual* (until pressed again) or *until drop*. Default *until drop*. |
| Length (Drop) | 1 to 128 seconds, beats, bars or phrases, or *manual*. Default 8 bars. |

Beats, bars and phrases count from the beat it was pressed on.

### When they end

Press BREAKDOWN again to end a breakdown; DROP ends one set to *until drop*. Pressed during a drop, DROP starts another, or ends one set to *manual*. TAKE, CUT or a double-click on a tile ends either.

Then the show carries on: Auto, if on, takes its next preset at once; with Auto off, the preset live before comes back, and Preview gets back what it held. With HOLD on, what's live stays. While either plays, Auto waits. Both are on MIDI and the phone's Live tab.

### Their light effects

Each has its own light effects, one picked at random each time, playing while the moment lasts. Once the rig has a fixture, the Auto tab has a **Light effect** row under each: its switch turns them on, and **Set up…** opens the Lights window to choose them. They start as Twinkle for Breakdown and Random strobe for Drop, switched off. See [Light FX and strobes](Light-FX-and-strobes).

## The caption

<img src="images/caption.jpg" width="375" alt="PROGRAM with the preset's name above it and its caption opened out below: the colours and the look beside their icons">

The caption gives the preset's name above PREVIEW and PROGRAM, and icons for its tags below them. Rest the mouse on the icons for their words: the look, movement, music and warnings, then speed, file, plays, custom tags, pack and where the tags came from. A heartbeat beside the icons shows DropDeck is watching the preset; see [Watching in Preview and live](Checking-presets#watching-in-preview-and-live).
