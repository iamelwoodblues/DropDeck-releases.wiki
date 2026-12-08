Every change of preset goes through two monitors: you **cue** a preset into PREVIEW, which only you see, then **take** it to PROGRAM, which the audience sees. A take blends with a transition and starts on the next beat by default.

## Cueing a preset

- **Click** a preset tile, or select it with the arrow keys and press **Return**. It loads into Preview; while it loads, the picture dims and says Loading….
- **Double-click** a tile to cue it and take it as soon as it has loaded (Preview's badge says *Loading* meanwhile).
- Right-click a tile and choose **Cue** or **Take**.
- From MIDI: **Cue next**, **Cue previous** and **Cue random** step through what the library shows.

When the output is off, clicking a preset **auditions** it in Preview instead; it stays in Preview when the output starts again.

Preview also times the waiting preset: its badge says *checking…*, then *⚠ TOO SLOW 23 ms* if it can't keep up. A preset that is too slow there is marked heavy, and with Auto on, Auto cues another. While a camera layer or pad is on the output, the check is running, or the Mac is warm (HEAT amber or red), every preset runs slower, so one found too slow then is only skipped until you quit, not marked heavy, and its speed is taken again later.

## Taking it live

Press **TAKE** or **Space**, or double-click PREVIEW. How it takes is set at the top of the side panel's **Auto** tab:

| Setting | Choices | Default |
| --- | --- | --- |
| Transition | 15 kinds, below | Morph |
| Length | 0.25 to 64 beats, or 0.1 to 30 seconds (dimmed for Cut, which has none) | 8 beats |
| Start | Now, Beat, Bar or Phrase: when the take starts | Beat |

At rest, TAKE's second line gives the transition's length in seconds, or *cut*. While a take waits for its beat, TAKE turns amber and says **WAITING** with a countdown; press it again to go now, or click **cancel** on the button. While it mixes, pink slides across TAKE and PROGRAM glows; press TAKE again to finish at once (its second line says *finish*). Preview's badge says *Taking in 2.0 beats* while it waits, and PROGRAM's says *MIXING 40%* while it mixes.

![A take waiting for the bar: TAKE says WAITING, and Preview's badge counts the beats](images/take-waiting.jpg)

![A take mixing: pink slides across TAKE, the T-bar follows it and PROGRAM glows](images/take-mixing.jpg)

When the take is through, the two swap: the new preset is live, and the one that was live waits in Preview, marked **Previous**. Press TAKE again to swap back.

**CUT** (or **X**) switches instantly, still on the Start boundary.

## BREAKDOWN and DROP

Two buttons above TAKE for the music's big moments. Both choose from the **whole library**, whatever list Auto plays from (a playlist, Favourites or the cue list never narrows them), by Auto's rules (nothing kept out of Auto with Skip, nothing broken or too heavy, and the Auto tab's **Exclude** switches), and only from presets that have been checked, since they go by what the check found. Neither takes a preset that stands still, is one flat colour (minimal detail), goes black or is missing a texture.

- **BREAKDOWN** takes a **slow or medium** preset that **never flashes**, and of those the 100 **calmest**: those nearest a gentle drift (neither still nor hurrying), with the least flashing and flicker, and those that don't pump on the beat first.
- **DROP** takes a **medium or fast** preset that **follows the beat**, and of those the 100 most **thrilling**: those that follow the kick and hi-hat most closely and move most with the drums, with the most to see (pace, fine detail, flashes), and those strong on the beat first.

All of this comes from the check's numbers, and your corrections to a preset's tags count (a movement or pace you set means it moves). When only one or two are strong on the beat (or calm without pumping), the best of the rest join them, so the same one doesn't play every time. Among the 100, DROP takes one of the four nearest in look to what is live, leaving out the last 12 played; BREAKDOWN, whose calm presets look much alike, takes one of the 16 nearest, leaving out the last 24 played, so it varies more over a long set. Either plays one played lately only when nothing else fits. When nothing in the library fits, it says so and the show carries on as it was: check more presets, or exclude less in the Auto tab. (With *Flashing* ticked under the Auto tab's Exclude, DROP leaves out presets that flash.)

- **BREAKDOWN** (or **Z**) morphs to a calm preset over its **Morph**, starting on the take's Start boundary, and holds it for its **Length**. Meanwhile the drop's preset is loaded into Preview, so DROP is instant; if Preview finds it too slow or it stays black there, another takes its place. Press BREAKDOWN again to end it early. Its blue slides across the button, as TAKE's pink does (over its length, or over the morph when it waits for the drop or a press), and stays; it breathes slowly, counts down (*5 beats left*) or says *until drop* or *end*, and when it is over the blue fades away gently.
- **DROP** (or **C**) cuts at once to a lively preset that follows the beat and plays it for its **Length**. It flashes when pressed, its orange slides across the button over its length, its glow punches on every beat, it counts down (*3 bars left*) and bursts when it is over. Pressed again it starts another drop, or, when its length is *manual*, ends.

| BREAKDOWN playing | DROP playing |
| --- | --- |
| <img src="images/breakdown.jpg" width="300" alt="BREAKDOWN playing: blue slides across the button, which says until drop"> | <img src="images/drop.jpg" width="300" alt="DROP playing: the button glows orange and says 7 bars left"> |

At rest, each button's second line gives its length (*8 bars*), and *Loading…* while its preset loads. With the output off, pressing either says *Output is off: press START OUTPUT to go live.*

**How long each lasts** (its **Length** row in the Auto tab, 1 to 128): **seconds**, **beats**, **bars** or **phrases**, counted from the beat it was pressed on (seconds from the press itself); **manual**; or, for BREAKDOWN, **until drop** (DROP ends it). At first a breakdown morphs over 8 beats and lasts until the drop, and a drop lasts 8 bars.

When either is over (its length has run, or it was pressed again) the show carries on as it was: with **Auto on**, Auto takes its next preset at once (after a drop, the one it had waiting, right on the beat; after a breakdown, a fresh pick, since Preview held the drop's); with **Auto off**, the preset that was live before the breakdown (or the drop) comes back with the usual transition, and the preset you had in Preview goes back there. With **HOLD** on, what's live stays.

Each has **light effects of its own**, apart from the sixteen Light FX buttons: one of them, picked at random each time, plays for as long as its moment lasts. Switch them on in the Auto tab (its **Light effect** row, shown once tubes are set up; the switch is labelled with the effect's name, or with how many it picks from), and click **Set up…** to choose the effect and set it up in the Lights window's Light FX page, where the two sit under the sixteen buttons with the same settings a button has (everything but how it plays and for how long, which its moment decides, and MIDI). They start as a Twinkle for Breakdown and a Random strobe for Drop, switched off.

Auto waits while either plays (the top bar says *Breakdown* or *Drop*). Taking something else meanwhile (TAKE, CUT, a double-click) ends it there. Both can be mapped to MIDI, and both are on the phone's Live tab.

## Transitions

| Transition | What you see |
| --- | --- |
| Morph | Morphs the current picture into the new preset. The most natural |
| Plasma | Flows in through cloudy noise |
| Circle | A soft circle grows or shrinks between the two |
| Sweep | A soft edge passes across at a random angle |
| Warp | The old picture stretches away as the new one stretches in |
| Zoom blur | A radial blur carries the old picture into the new |
| Crossfade | A plain blend of the two pictures |
| Cut | Switches instantly. Best on a beat or bar |
| Black dip | Fades out to black, then fades the new one in |
| Additive glow | Adds the two together for a bright, glowing blend |
| Wipe | A soft edge sweeps across from left to right |
| Luma burn | The new preset burns in through its brightest parts first |
| Zoom | The new preset zooms in from the centre |
| Dissolve | The new preset appears through random speckles |
| Iris | A circle opens from the centre to show the new preset |

Auto can pick a transition at random from a set you choose; see [Auto](Auto).

## The T-bar

The T-bar beside TAKE fades Preview in by hand: drag it to the other end. It follows every take too, down on one and back up on the next, so it always rests at the end the next take starts from. Grabbing it mid-take hands the running fade over to your hand. Let go part way and the mix holds there; TAKE then finishes it from where it is. Let go within 5% of an end and it goes the rest of the way. A Cut setting fades as a Crossfade on the T-bar.

## HOLD and FAVOURITE

- **HOLD** (or **H**) keeps what's live: Auto won't change it until you press it again, and it calls off a change Auto had already scheduled. TAKE and CUT still work. It reads **HOLDING** and glows while on, and PROGRAM shows HELD.
- **FAVOURITE** (or **F**) stars the live preset, the same star as in the library; once starred it reads **FAVOURITED**.

Right-click HOLD or FAVOURITE to learn a MIDI shortcut for it (**Learn MIDI shortcut…**, **Unmap**); map the others in the Control tab.

## MASTER and blackout

- **MASTER** is the output level. Double-click it for full.
- **FADE** (or **B**) is the blackout: a fade to black, and back when pressed again, taking as long as **Blackout fade** in the Display tab. The master fader slides down as the output fades out and up again as it returns. PROGRAM shows BLACKOUT meanwhile.

## What DropDeck learns from your takes

Each take counts a play and sets the preset's last-played time. Holding a preset counts as held, once per play. Taking a preset off by hand within 8 seconds of putting it live counts as **pulled early**. These feed the Most played, Most held and Recently played sorts, and the Recommended sort.
