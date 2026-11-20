**Auto** is DropDeck's auto-pilot: it keeps the next preset waiting in Preview and takes it on the beat every so many beats, bars or phrases. Switch it on with **MANUAL | AUTO** in the top bar, or press **A**. Its settings live in the side panel's **Auto** tab.

## How Auto runs

1. It picks the next preset from its list and cues it into Preview (the top bar says *Preparing next…*).
2. It waits until that preset has shown it renders fast enough in Preview (*Checking next…*). With *Blackouts* kept out, it also waits for a picture: nothing goes live while Preview is black.
3. When the live preset has been on for the hold time, it takes Preview on the next bar or phrase line (*Mixing…*). The top bar counts down meanwhile: *Next in 12 beats*.
4. If Preview wasn't ready in time, it waits for the next bar rather than firing off the beat.

At the start of a show, with nothing live, it takes straight away. With the output off, Auto pauses (the top bar says *Paused*). While BREAKDOWN or DROP plays, Auto waits, and the top bar says *Breakdown* or *Drop*.

- **Click a preset** while Auto is on to choose what's next; Auto takes it at the usual time.
- **Cue another** picks a different preset for Preview.
- **HOLD** (or **H**) keeps what's live: Auto leaves it until you release it. The next preset still gets ready in Preview, and the top bar says *Held*.
- TAKE and CUT still work any time.

## The Auto tab

The tab starts with how presets change, for TAKE as well as Auto:

| Setting | What it does | Default |
| --- | --- | --- |
| Transition, Length, Start | How TAKE (and Auto) blends Preview in, how long it takes, and when it starts; see [Taking it live](Preview-and-PROGRAM#taking-it-live) | Morph, 8 beats, Beat |
| Random transitions | On: Auto picks each change's transition from a set you tick. Off: Auto uses the Transition above | Off (set: Morph, Plasma, Circle, Sweep, Zoom blur, Warp, Luma burn) |
| Breakdown: Morph, Length, Light effect | How long BREAKDOWN's morph takes; how long it lasts (1 to 128 seconds, beats, bars or phrases, manual, or until drop); its own light effect (shown once tubes are set up: a switch named after the effect, and **Set up…**) | 8 beats, until drop, Twinkle off |
| Drop: Length, Light effect | How long DROP lasts (1 to 128 seconds, beats, bars or phrases, or manual); its own light effect | 8 bars, Random strobe off |

Then Auto's own:

| Setting | What it does | Default |
| --- | --- | --- |
| Interval | How long each preset stays: a number of beats, bars, phrases or seconds | 8 bars |
| No beat | How long each preset stays when there's no steady beat | 30 s |
| Order | Shuffle, Random, In order or Flow (below) | Shuffle |
| From | Browser view, All presets, Favourites or Cue list | Browser view |
| Drop cuts | Changes on the beat when the bass returns, if the live preset has been on at least 4 seconds. Its tip counts drops so far | Off |
| Avoid heavy | Skips presets too slow for this Mac | On |
| Match music | Calm presets in breakdowns, punchy ones (strong on the beat, or fast) around drops | Off |
| Exclude | Flashing, Missing textures, Blackouts (black or nearly black presets, and any that stay black in Preview) | All off |

**Browser view** means Auto plays whatever the library shows: a folder, a playlist, a search, Favourites, Preset Filters or a saved look. Change the library and Auto follows.

## Order

| Order | How it picks |
| --- | --- |
| Shuffle | Every preset once, in a random order |
| Random | Any preset, any time, but not one played lately |
| In order | Down the list, one after another |
| Flow | Presets close in look and energy to the last one, with no repeats until all have played |

**Flow** works like a DJ blending tracks into a set. Each pick looks and feels close to the preset before it: colours, brightness, movement, and how much it changes, flickers and follows the beat. It picks among the four nearest, the nearest likeliest, so it still varies. No preset repeats until every preset Auto can play has played; then a new pass begins. *Match music* still counts in Flow.

## What Auto never plays

- Presets marked **Skip**, and presets that failed to load, crashed or froze.
- While *Avoid heavy* is on (as it is at first): **too slow** presets, presets marked heavy as they played, and, without *Adaptive resolution*, **heavy** ones that won't fit at the chosen render scale.
- Whatever *Exclude* names.
- A preset that stays black in Preview, when Blackouts are kept out: until you quit the first time, and until it is checked again the second (see [Presets that stay black](Checking-presets#presets-that-stay-black)).

If nothing is left to play, DropDeck says so: pick another list or allow skipped presets.
