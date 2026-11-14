Every change of preset goes through two monitors: you **cue** a preset into PREVIEW, which only you see, then **take** it to PROGRAM, which the audience sees. A take blends with a transition and starts on the next beat by default.

## Cueing a preset

- **Click** a preset tile, or select it with the arrow keys and press **Return**. It loads into Preview; while it loads, the picture dims and says Loading….
- **Double-click** a tile to cue it and take it as soon as it has loaded (Loading · then takes).
- Right-click a tile and choose **Cue** or **Take now**.
- From MIDI: **Cue next**, **Cue previous** and **Cue random** step through what the library shows.

When the output is off, clicking a preset **auditions** it in Preview instead; it becomes the cued preset when the output starts again.

## Taking it live

Press **TAKE**, or **Space**. The take column decides how:

| Setting | Choices | Default |
| --- | --- | --- |
| TRANSITION | 15 kinds, below | Morph |
| LENGTH | A number of beats or seconds (dimmed for Cut, which has none) | 8 beats |
| ON | Now, Beat, Bar or Phrase: when the take starts | Beat |

While a take waits for its beat, TAKE turns amber and says **WAITING** with a countdown; press it again to go now, or click **cancel** on the button. While it mixes, pink slides across TAKE and PROGRAM glows; press TAKE again to finish at once (press to finish). The badge on the picture says Taking in 2.0 beats, or MIXING 40%.

When the take is through, the two swap: the new preset is live, and the one that was live waits in Preview, marked **Previous preset**. Press TAKE again to swap back.

**CUT** (or **X**) switches instantly, still on the ON boundary.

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
| Dip to black | Fades out to black, then fades the new one in |
| Additive glow | Adds the two together for a bright, glowing blend |
| Wipe | A soft edge sweeps across from left to right |
| Luma burn | The new preset burns in through its brightest parts first |
| Zoom | The new preset zooms in from the centre |
| Dissolve | The new preset appears through random speckles |
| Iris | A circle opens from the centre to show the new preset |

Auto can pick a transition at random from a set you choose; see [Auto](Auto).

## The T-bar

The T-bar beside TAKE fades Preview in by hand: drag it to the other end. It follows every take too, down on one and back up on the next, so it always rests at the end the next take starts from. Grabbing it mid-take hands the running fade over to your hand. A Cut setting fades as a Crossfade on the T-bar.

## HOLD and FAVOURITE

- **HOLD** (or **H**) keeps what's live: Auto won't change it until you press it again, and it calls off a change Auto had already scheduled. TAKE and CUT still work. It glows while holding, and PROGRAM shows HELD.
- **FAVOURITE** (or **F**) stars the live preset, the same star as in the library.

Right-click TAKE, CUT, HOLD or FAVOURITE to learn a MIDI shortcut for it.

## MASTER and blackout

- **MASTER** is the output level. Double-click it for full.
- **FADE** (or **B**) is the blackout: a fade to black, and back when pressed again, taking as long as **Blackout fade** in the Display tab. The master fader slides down as the output fades out and up again as it returns. PROGRAM shows BLACKOUT meanwhile.

## What DropDeck learns from your takes

Each take counts a play and sets the preset's last-played time. Holding a preset counts as held, once per play. Taking a preset off by hand within 8 seconds of putting it live counts as **pulled early**. These feed the Most played, Most held and Recently played sorts, and the Recommended sort.
